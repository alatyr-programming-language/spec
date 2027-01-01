# Alatyr Language Specification

## Chapter — Functions, Parameters, and ABI

> **Status — draft (under review).** This chapter is a draft and is not yet
> accepted; the specification as a whole is under development. See the status note
> at the top of the Overview chapter.

This chapter defines **functions** as values, **parameter directions** and how
results are produced by one output-place model (via anonymous `-> T` or named `out`),
**passing modes** and their ABI
lowering, **defaults** and **named arguments**, **variadics**, and the **ABI** model.
It builds on the Memory chapter (places, mutability, pointers, function-value
representations §6), the Type-System chapter (types are values), the
Comptime-and-Generics chapter (comptime parameters, monomorphization), and the
Declarations chapter (the `fn` introducer).

Requirement keywords (**MUST**, **MUST NOT**, **SHOULD**, **MAY**) follow RFC 2119
(Overview §6). This chapter gives the **concrete syntactic forms** it introduces as
grammar fragments (§9); the *consolidated* EBNF is assembled in the Grammar chapter.

---

### 1. Functions are values

#### 1.1 The `fn` introducer

A function is a **value**, written with the `fn(…) { … }` introducer (Declarations
§1.3) and bound by an ordinary declaration:

```
add := fn(a : u64, b : u64) -> u64 { a + b }
```

There is no `function` declaration keyword; `fn(…){…}` is a value-expression like
`struct{…}` (Declarations §1.3).

#### 1.2 Representations

A function value's runtime representation is defined in the Memory chapter §6
and is **chosen by what it captures**, never hidden:

- **non-capturing** → a **code pointer** (zero cost, indirect call);
- **capturing, statically known** → a **static closure** (a concrete anonymous
  aggregate of captures + the function), **monomorphized**, direct/inlinable;
- **type-erased** → a **`dyn`** fat value (code pointer + explicit environment
  pointer), indirect call, environment in explicit storage — never a hidden box (I3)
  (the type `dyn fn(T…)->R`, built by `dyn_over` over explicit storage — §1.6, FN-11).

#### 1.3 Generic functions

A function with **comptime parameters** is generic and **monomorphized** per
comptime-argument set (Comptime §3): zero-cost, no runtime dispatch. A `T : type`
parameter is comptime by nature (no `comptime` marker needed); a non-`type` comptime
parameter is marked (`comptime N : usize`) (Comptime §1.3).

#### 1.4 Overloading by signature (FN-7)

A name MAY be bound to **more than one function value** in the same scope when the
bindings differ in their **parameter signature** — the ordered list of value-parameter
types. The bindings form an **overload set**. This is the single exception to the
one-binding-per-name rule (Declarations §6.2): rebinding a name to a **non-function**,
or to a function with the **same** parameter signature, remains a redefinition error.

A call `f(args)` resolves to the overload whose value parameters **accept the argument
types** — **exactly one** must match (zero → unresolved-call error; more than one →
ambiguous-call error). Resolution is by the **argument types only**; the result / `out`
types do not participate (a call site is resolved without knowing its result type). UFCS
method dispatch `recv.m(args)` (MOD-3) is the same resolution keyed on the receiver — the
first value parameter — and composes with it. When that first parameter is a **scoped
reference** `ptr([mut] R)` and the receiver has type `R`, the receiver is passed **by
its address** (**auto-ref**, MOD-3): `recv.m(args)` ≡ `m(ptr(recv), args)` (a non-owning value-expression
receiver at a read-only `ptr(R)` slot passes the address of a caller-owned temporary, and an owning one
there is ill-formed, Memory §1.6) — the way a
method **borrows** its receiver (reads it without consuming, for an owning receiver; Memory
§5.9). A by-value first parameter is matched and passed unchanged. The **dual** (**auto-deref**,
OP-5) applies when the receiver is already a pointer `ptr([mut] R)` and the resolved method's
first parameter is the pointee `R`: the receiver is dereferenced, `recv.m(args)` ≡
`m(deref(recv), args)`. The coercion is resolved **exact match → auto-ref → auto-deref**, one
level (Type System §4.5), so a method whose slot is `ptr(R)` matches a pointer receiver
**as-is** and is preferred over reaching it by auto-deref.

Each overload lowers to a **distinct symbol** — its name **mangled by the parameter
signature** — transparently (I1/I3), like a monomorphized generic instance (Comptime §3);
there is **no runtime dispatch** (I2). Overloading exists for **distinct concrete
functions that share a role**: the Iterator protocol's per-type `iter` / `next`
(Stdlib appendix §2.4), a type's own structural `eq` / `hash`.

A name MAY combine **one generic definition** with concrete overloads — the
**generic-default + concrete-override** pattern the structural derives rely on (`eq` / `lt` /
`hash`: a single generic structural default `fn(T : type, in a : T, in b : T)`, plus a type's
own concrete `eq(in a : K, in b : K)`; Stdlib appendix §2.6). Resolution prefers the **more specific**
definition: a call whose arguments are **exactly accepted by a concrete overload** resolves to
that concrete symbol; **only when no concrete overload matches** does the **generic** apply
(monomorphized at the inferred type). The generic is thus the **fallback default**, a concrete
overload the **per-type override** — `eq(K, …)` / `a == b` on a `K` with a concrete `eq` calls
the override, on any other type the structural default. (Among the **concrete** overloads the
exactly-one-match rule still holds; the generic never causes ambiguity — it is consulted only
on concrete-miss. This is the sole mixing allowed: a name still may not bind two functions of
the *same* concrete signature, nor two generic definitions.) For an **owning** `T` the comparison
relations borrow their operands (Stdlib appendix §2.6, MEM-13): the one generic default is
instantiated at `T`, the operands' type, and the instance takes each operand by its address —
no second generic definition.

**The base prelude's functions take part.** A module-level function named like a base-prelude
function joins that name's overload set rather than shadowing it, and a bare call of the name
resolves over the program's functions and the prelude's together (Declarations §6.1). The rules
above apply to that set unchanged: a program function with the same parameter signature as a
concrete prelude function, or a second generic definition of the name, is a redefinition error;
a concrete program function beside a generic prelude one is a per-type override — which is how a
type declares its own `eq` while `==` on every other type keeps the structural default. (FN-15.)

**The one site this permission does not license.** A heterogeneous binding is admissible for **every**
pair of types, pointer↔integer included: the declaration `eq(in a : ptr(T), in b : usize)` is legal, and
this mechanism may select it. What is refused is the **comparison site**, not the binding — the grant
attaches to the operand pair at the site, whatever overload set exists (Memory §4.5, MEM-10). So the
binding may exist and be selected by this mechanism, and `p == 0` in checked code is **still** refused: the
grant is the site's, and neither the declaration nor its body can supply it. This is a rule about where a
relation may be **used**, not about which relation resolves — the resolution mechanism above is unchanged,
and must not be cited as the refuser of that site.

*(Rejected: overloading on the **result** type — a call would not be resolvable in
isolation, breaking left-to-right typing; an explicit per-type **dispatch table** value —
redundant with the symbol the compiler already mangles, and not zero-cost at the call
site. Generic monomorphization already mints per-instance symbols; overloading reuses
that mechanism for distinct concrete bodies rather than introducing a parallel one, OP-1.)*

#### 1.5 The function-value type (FN-10)

The **type** of a **non-capturing** function value — a top-level function or a
non-capturing lambda — is written, in **type position**,

```
fn(T0, T1, …) -> R
```

the **bodyless** signature: `fn`, a parenthesized list of parameter **types**, and an
optional `-> R` result. It is distinguished from the `fn(…){…}` **value**-expression
(§1.1) by the **absence of a `{ … }` block**, and from a type-returning generic function
by appearing where a **type** is expected. Its **representation is one machine word — a
code address** (Memory §1.2 / §6.1): a value of this type is **bound, passed, returned,
stored** (in a struct, array, or tuple field), and **called** `f(args)` — one **indirect
call**, with no environment and no allocation (I2/I3). Taking a top-level function or a
non-capturing lambda **of the target's default convention** yields such a value; taking
one of any other convention is ill-formed (below).

- A parameter entry is an optional **direction** (`in` — the default — / `out` / `in out`,
  §2.1) followed by a **type**, with **no name**: `fn(u64, u64) -> u64` is the all-`in`
  common case, `fn(in out [u8]) -> Status` an in-place one, and `fn(u64, out u64)` types a
  function with a named-`out` result. Two function values share a type only when their
  parameter directions and types **and** their result match — directions drive the ABI
  (§4), so they are part of the type.
- `-> R` is **optional**: present, the function projects an anonymous output `R`; absent,
  it is a **procedure** (no result), mirroring the optional `->` on a `fn-sig` (§3.5). A
  named-`out` result is typed by an `out`-directed parameter entry.
- `fn(T…)->R` is the concrete **code-pointer type**; it is **not** the generic *callable*
  constraint (§7 / FN-6 — a comptime structural predicate that also admits **static
  closures** for monomorphization). The two coexist: this type stores a homogeneous code
  pointer, the predicate abstracts over any callable. Storing a heterogeneous set of
  **capturing** closures under one type is the type-erased **`dyn`** (§1.6; FN-11), built
  over this signature.

**A function value has the target's default convention (FN-10).** The type carries
directions, types, and result, but **no** calling convention (`@abi` on a type is
ill-formed, Type System §8). A function value may therefore be taken **only** of a function
whose selector is the **target's default convention** — the `Conv(abi)` that the ABI
appendix §2 computes for the target, which is the convention the prelude `c` names there.
A function qualifies when it is declared with no `@abi`, with `@abi(c)`, or with
`@abi(name)` where `name` is the prelude name the ABI appendix §2 gives that same convention
on that target (`sysv` on `x86_64` Linux, `win64` on `Machine.Windows`, `lp64d` on a
`riscv64` target with `d`, …). The default convention lowers every passing mode of §4 —
`out`, `in out`, slices, several named `out`s — against that one `Abi` value, so all of
these spellings mean one and the same lowering.

- Taking a function value of a function with **any other selector** is a located
  **Semantic** diagnostic naming the function and its selector: `@abi(naked)`,
  `@abi(entry)`, `@abi(syscall)`, a user-defined `Abi(...)` value (§6.3) — by name, never
  by comparing its fields with the default — or a prelude convention that is not the
  target's default (`sysv` on a `Machine.Windows` target, `lp64` on a `riscv64` target with
  `d`). "Taking" is every use that yields a value of a `fn(T…) -> R` type: naming the
  function in value position to bind, pass, return, store, or call it indirectly, and
  `dyn_over` over a static closure whose function carries such a selector (§1.6).
- An **`@extern`** function (Modules §7.1) follows the same rule: `@abi(c)` (or no `@abi`)
  names the target's default convention wherever `c` exists, so a non-variadic
  `@extern @abi(c)` function — e.g. a C callback such as `cmp := @extern @abi(c) fn(in a :
  ptr(u8), in b : ptr(u8)) -> i32` — may be taken as a `fn(ptr(u8), ptr(u8)) -> i32` value,
  whose word is the external symbol's address. A C-variadic `@extern` (§7.3) has no fn-type
  and cannot be taken as a value.
- On a target whose default selector is **not** a convention — `Container.com`, whose
  default is `naked` (ABI appendix §2(b)) — there is no default convention, and no function
  value can be taken and no `dyn` built.
- **Not** a function value: a callable passed through the generic **callable**
  constraint (above; e.g. a `@require` predicate, Type System §8.1) is specialized and
  called **directly** with its declared convention; and a function's name used as the
  **symbol operand** of a raw instruction (`call` / `jmp`, Assembly §2; per-arch appendix)
  is not a value. That raw surface — the symbol as an instruction operand, or its address
  formed into a register by an instruction, and a raw `call` / `jmp` (Control Flow §2.3) —
  is how low-level code transfers to a `naked`, `entry`, `syscall`, or other non-default
  function; the convention at that transfer is the programmer's, as for any raw code.

Every indirect call through a function value therefore uses the target's default
convention, by construction (§6.2). *(Deferred, additive: a calling convention carried in the
type, e.g. `@abi(X) fn(T…) -> R` — every v1 function type then keeps meaning "default
convention", so no program breaks; FN-10.)*

**Required-type predicates.** The Type System §8.1 contract
`@require(pred) U` uses that generic callable-interface rule, requiring the post-
specialization interface `fn(in U) -> bool`. Whether the source is a named binding or an
inline function literal is orthogonal to representation: a non-capturing predicate is a
value of the concrete function type above, while one with comptime-known captures is a
static closure whose concrete type is monomorphized. Both are called with the predicate's
declared conventional ABI. Runtime captures and `dyn fn` are rejected for this use, so
the call has no hidden environment argument.

#### 1.6 Type-erased `dyn` closures (FN-11)

When **different capturing closures** must share **one** runtime type — stored together,
dispatched dynamically — the type-erased **`dyn`** form is used. Its type is written

```
dyn fn(T0, T1, …) -> R
```

the **`dyn` keyword** prefixing a function-value type (§1.5). Its representation is a
**two-word fat pair** `{code, env}` — a code pointer plus a pointer to the captured
environment (Memory §6.3). Visible cost: **two words + one indirect call**. `dyn` is a
**keyword type-constructor** (it switches the representation from a thin code pointer to the
fat pair), **not** an `@`-attribute (which is compile-time only, never a representation).

- **Explicit storage (I3).** The environment lives in **explicit, user-provided storage** —
  a user place, a region/arena slot, or an allocation — that the `dyn` value **borrows**;
  **never** a hidden heap box (this differs deliberately from a `Box<dyn>`-style hidden
  allocation). The `dyn` value is bounded by that storage's extent and checked by the
  **escape rule** (Memory §5.3.1): it MUST NOT outlive its env storage. A **stack** env
  makes the `dyn` scoped to the frame; an **arena/allocation** env lets it live as long as
  that region (and be stored where the region outlives). No new lifetime discipline is added.
- **Construction — `dyn_over`.** The prelude word-function `dyn_over(ptr(store))` (a
  builtin; the name echoes `arena_over`, Memory §5.4) pairs a **static closure** held in a
  **named place** `store` (Memory §6.2) with that place as its environment, yielding
  `{code = <the adapter monomorphized for `store`'s type>, env = ptr(store)}`, typed
  `dyn <store's call signature>` and assignable to a compatible `dyn fn(T…)->R`. The storage
  is **explicit in the source** (`store` and its address), so its location and lifetime are
  recoverable from the package (I3). The `code` adapter is a compiler-synthesized monomorphic
  wrapper (a documented lowering, I1). The address of `store` is an **ordinary address-of**:
  Memory §4.4 binds it with **no carve-out for this builtin**, so the written form is
  limited by the place — `ptr(mut store)` is admissible **only** over a writable one,
  while `ptr(store)` is admissible over any place, mutable or not (Memory §4.4 permits a
  read-only pointer to a mutable place) — and taking the `mut` form over a place whose
  AND-path is not writable (Memory §3.3) is ill-formed here exactly as it is anywhere
  else. `ptr(store)` is the **canonical** spelling: Memory §4.4 admits it over every place,
  so it is the one form that never depends on the place's mutability, and the `mut`
  qualifier appears only where the program made the store place writable. Either way the
  adapter only reads `env`: a static closure's capture slots are immutable (Memory §6.2;
  MEM-14), and a `ptr(mut store)` env does not make them writable (Memory §3.3).
- **Call.** `d(args)` — the ordinary postfix call (§3.2) — lowers, for a `dyn`-typed callee,
  to an **indirect call through `code`** passing `env` as the leading environment pointer to
  the adapter. Nothing is hidden (I3).
- **Convention.** The `code` adapter has the **target's default convention**, like every
  function value (§1.5), so the indirect call through it is defined by that convention.
  `dyn_over` over a static closure whose function is declared with any other selector
  (`@abi(naked)` / `@abi(entry)` / `@abi(syscall)` / a user `Abi(...)` / a non-default
  prelude convention) is the same located **Semantic** diagnostic as §1.5.

```
store := fn(x : u64) -> u64 { x + base }          # a static closure; explicit env storage (a named place)
d : dyn fn(u64) -> u64 = dyn_over(ptr(store))      # erase: {code, env = ptr(store)}; d borrows `store`
r := d(3)                                          # indirect call through the fat pair
```

---

### 2. Parameters and directions

#### 2.1 The three directions

Every parameter has a **direction**:

| Direction | Meaning |
|-----------|---------|
| `in` (default) | an **input**; the callee reads it |
| `out` | a **place the callee writes** the result into |
| `in out` | the **caller's place**, read **and** written **in place** |

An unmarked parameter is `in`. A direction composes the existing axes: a parameter
is a **place** (Memory §1) with a **mutability** (Memory §3), passed by an **ABI**
lowering (§4, §6); `out`/`in out` denote the caller's place by reference.

#### 2.2 Why directions instead of a return type

Multiple results, large in-place updates, and "fill the caller's buffer" are all
expressed **explicitly** through `out` / `in out` — there is **no hidden
return-via-pointer** (I1/I3). Explicit by-reference input is just an ordinary
pointer parameter (`in p : ptr(T)`); there is **no** separate by-reference *mode*
modifier (§4.1).

#### 2.3 Argument binding at the call

What a parameter takes at a call site follows from its **direction**:

- an **`in`** parameter is bound by a **value argument** — any value-expression
  (Memory §1.6) — positional or named (§5), or by its default (§5.1);
- an **`in out`** parameter is bound by a **place argument** — a place-expression
  the callee reads and writes **in place**. It is **required**: it can be neither
  projected nor defaulted, because there is an existing value to update;
- an **`out`** parameter is bound **either** by a **place argument** (the callee
  writes the result into the caller's place) **or** by **projection** (§3.2) — the
  `out` is omitted from the argument list and becomes (part of) the call's value in
  expression position.

A **place argument** (for `out` / `in out`) MUST be a **mutable** place (Memory §3)
of the matching type; it may be passed positionally or named, exactly like a value
argument (§5). Each `out` / `in out` parameter is bound **exactly once** — by a place
argument or, for `out` only, by projection — never both. If **any** `out` is
projected, the call MUST appear in **expression / binding position** so its value is
consumed; if **every** `out` / `in out` is bound by a place (or there are none), the
call MAY stand as a **statement**.

```
r := add(2, 3)                 # add(in, in) -> u64: the result projects → r
(q, rem) := divmod(10, 3)      # two named outs → destructured projection
divmod(10, 3, qp, remp)        # same fn: the two outs bound to mutable places qp, remp
swap(a, b)                     # swap(in out x, in out y): a, b are mutable places, updated in place
fill(buf)                      # fill(out buf : [u8]): buf is a mutable place, written in place
```

Whether an argument must be a **value** or a **place** is set by the matched
parameter's **direction**, not by the argument's syntax — the call grammar is
uniform (§9), and this is a **static-semantic** rule. Passing a non-place (e.g. a
literal) to an `out` / `in out`, or an insufficiently-mutable place, is ill-formed.

---

### 3. Results — one output-place model

#### 3.1 A result is an anonymous projected output or named `out`

A function declares its result with the **same output-place mechanism** in one of two
surface forms, **never both**:

- a **single anonymous projected output** as **`-> T`** after the parameter list
  (`add := fn(a : u64, b : u64) -> u64 { a + b }`). `->` is the convenient anonymous
  surface for the one-result case: body-expression and `return expr` fill this output,
  and calls project it into expression position. `->` **excludes** named `out`-results
  but **composes** with `in` / `in out` (e.g. `fn(in out buf : [u8]) -> Status`), so the
  parameter list is **uniform** — every entry is `name : type`;
- one or more **named `out r : T`** parameters, the same output-place mechanism with
  source-visible output names, written in the body by assignment.

The result is therefore **visible in the signature** either way; there is no silent
contract change (a footgun avoided). There is **no** anonymous `out T` form — the
anonymous surface is `-> T`, and named/multiple results use `out`.

#### 3.2 Expression projection

When a call appears in **expression position**, its result is **projected** into that
position:

- a **`-> T`** anonymous output (or a **single named `out`**) projects to a **value**:
  `r := add(2, 3)`;
- **several** named `out`s project to a **destructuring** `(t₁, …, tₙ) := call`: the target
  count MUST equal the call's `out` count, and the **i-th target binds the i-th `out` in
  signature order** (positional; Grammar §3.2) — e.g. `(q, rem) := divmod(10, 3)`;
- composition works through projection: `f(g(x))`.

#### 3.3 Body-expression sugar

For a **`-> T`** anonymous output, a body that **is** an expression — `{ expr }` — fills it (sugar
for `{ return expr }`). With **named** `out`s, the results are written in the body by
assignment. A function with **no** result whose body ends in a value-expression is
**ill-formed** (no silent result); a value it does not want is discarded explicitly with
`_ := expr` (Grammar §3.1; SYN-9): `fn() { _ := format(std::io::stdout, "hi\n") }`. A final `if` with an
`else`, or a final `match`, whose non-diverging arms all yield a value is a value-expression
too; the discard is written on it or as the last element of each arm
(`if c { _ := format(std::io::stdout, "a") } else { _ := format(std::io::stdout, "b") }`). An `if` without `else` yields no value (Control Flow §4), so a body ending in
one does not end in a value-expression.

#### 3.4 `return`

- With a **`-> T`** anonymous output, `return expr` fills it and exits — for early returns / guard
  clauses, on a par with the fall-through final expression.
- With **named** `out`s, `return` carries **no** value (the `out`s are written in the
  body); a bare `return` just exits.
- With **no** result, `return expr` is **ill-formed** (nothing to fill).

#### 3.5 Procedures

A function with **no result** (no `-> T`, no `out`) yields nothing; using such a call in
value position is ill-formed. `defer` actions run on **every** normal exit, including each
`return` (Memory §5.8).

---

### 4. Passing modes and ABI lowering

#### 4.1 The value model is logically by-value

A parameter is logically a **value**; the **passing mode** is a **documented,
per-target ABI lowering** (I1, not hidden):

- `in`, **small** → **by value** in register(s);
- `in`, **large aggregate** → **by reference to a copy** (so the callee cannot mutate
  the caller's value; the copy's cost is visible, I1);
- `out` / `in out` → **by reference to the caller's place**; a **small `out`** is
  returned in register(s) and projected (§3.2).

For an **owning** value (Memory §5.9, an `@owning` type), there is **no copy** — it is
non-copyable — so passing it `in` is a **move**: ownership transfers into the callee and
the source is invalidated (Memory §5.9 / MEM-2). The lowering is unchanged (small → by
value in register(s); large → by reference); only the static *consume* semantics differ.
`in out` remains a mutable borrow and `ptr` a scoped borrow — neither consumes.

A checked `@require` constructor predicate is one concrete use of ordinary `in`
passing: the preserved constructor result and the predicate's logical by-value argument
are distinct, with small/large aggregate lowering fixed by the ABI appendix §6. Because
an owning `in U` would move rather than copy, v1 rejects an owning immediate underlying
`U` for `@require` (Type System §8.1).

There is **no** by-reference *mode* modifier: to pass an explicit pointer, declare a
pointer parameter (`in p : ptr(T)`, §2.2).

A raw union is an aggregate for every passing mode. Its selected ABI classifies the
**declared union type and complete layout**, never the compile-time active-member fact;
small register carriers or a large by-reference copy preserve all `U.size()` object bytes,
including padding. Active-member facts are not part of a signature or ABI: an incoming
parameter and a normally returned union are active-unknown in checked code (Type System
§6.3/TYP-11).

#### 4.2 Predictability

The size threshold and the specific registers are the **target ABI's** (§6); the
lowering rule is **documented and deterministic**, so the cost of each call is
predictable (I1). No copies occur beyond this documented lowering (I3).

---

### 5. Defaults and named arguments

#### 5.1 Defaults

An `in` parameter MAY carry a **default** (`in x : u64 = 0`): when the argument is
omitted at the call, the default expression is supplied, and it is **visible in the
signature**. `out` and `in out` parameters have **no** defaults (a result place must
be provided).

**Names in a default (FN-21).** A default expression is resolved **where the function is
declared**, never in the caller's scope. It sees the **parameters declared before** its
own, comptime type-parameters included, and the names of the scope the function is declared in,
which those parameters shadow (Declarations §6.1). It sees neither its own parameter nor a later
one, a type-parameter included. A name that no parameter it sees binds resolves as it does at the
function's declaration, outside the parameter list (Declarations §5, §6.1), the base prelude's
functions included; a name that nothing resolves there is unbound. An earlier parameter named in a default has the value it has
in this call, whether that value was written, elided (§5.5) or itself supplied by a default
(§5.4).

```
size0 : u64 = 2
f := fn(a : u64, size0 : u64 = size0) -> u64 { a + size0 }    # the module's `size0`
g := fn(a : u64, b : u64 = a + 1) -> u64 { a + b }            # the earlier parameter
h := fn(T : type, v : T, n : usize = size(T)) -> usize { n }  # the type-parameter
k := fn(a : u64 = b, b : u64) -> u64 { a + b }                # ill-formed: `b` is unbound

f(40)             # 42
g(4)              # 9
```

#### 5.2 Named arguments

Arguments MAY be **named** at the call: `f(x = 1, y = 2)`. This is the **same `=`
label mechanism** as struct construction (Type System §9.3): order-independent and
combinable with defaults (omit an argument that has a default; name the rest).

#### 5.3 Mixing positional and named

Positional and named arguments may be combined per the Grammar rules (positional
arguments bind by position, then named arguments bind by name); an argument MUST NOT
be given both positionally and by name. An elided allocator parameter takes no position;
which parameter a short call omits when it could be either the allocator or a defaulted
one is §5.5.

**A named allocator beside a variadic (FN-19).** When the callee has one allocator parameter
`a` (§5.5) and a trailing variadic parameter (§7), and `a` is named at the call, `a` takes no
position either: the positional arguments bind as in §5.5's elided reading — the *i*-th binds
the *i*-th parameter that is neither `a` nor an inferable type-parameter (§5.5; FN-17), so they
skip `a`, and the surplus goes to the variadic one. An inferable type-parameter takes no position
and is inferred (Comptime §3.3): such a call has no type-writing binding (§5.5), so a call meant
to write an inferable type-parameter is bound by its count like any other. With
`render := fn(fmt : str, a : ptr(mut Arena), args : ...)`, `render("{}", x, a = ptr(mut ar))`
binds `fmt = "{}"`, `a = ptr(mut ar)` and `args = (x)`. Every other named parameter keeps its
position, and so does a named `a` of a callee with no variadic parameter: a positional argument
that reaches it gives it twice, the error above.

#### 5.4 Evaluation order

Argument expressions are evaluated **left-to-right in the order written at the call
site**, independently of any named→positional reordering (§5.3) — that reordering fixes
only which parameter each argument binds to, never **when** it is evaluated. There is
**no** implicit reordering of side effects (I1/I3); a different evaluation order is
obtained explicitly, by binding arguments to temporaries in the desired order
beforehand.

A **supplied default** (§5.1) is evaluated **after every written argument**, whichever
parameters those bind; several supplied defaults are evaluated in the **declaration order of
their parameters** (FN-20).

```
mut N : u64 = 0
tick := fn() -> u64 { N = N + 1 ; N }
f := fn(a : u64 = tick(), b : u64) -> u64 { a * 10 + b }

f(b = tick())     # 21: the written argument first (b = 1), then a's default (a = 2)
```

#### 5.5 Allocator elision — the ambient allocator (MEM-5)

An **allocator parameter** is an `in` parameter (an unmarked parameter is `in`, §2.1) whose
type is **`ptr(mut X)`**, where `X` is one of:

- the library protocol **`alloc`** itself (Memory §5.2.1; Stdlib appendix §5.1) —
  `in a : ptr(mut alloc)`;
- a comptime type-parameter of the same function constrained by `alloc` — the **generic
  spelling** `(A : alloc, in a : ptr(mut A))`;
- a **concrete** type that satisfies `alloc` — `in a : ptr(mut Arena)`.

No other parameter is one (MEM-15). All three are elidable at a call, and within the body each
**is** the ambient (step (2) below). Allocation mutates the allocator through the pointer, so
an immutable `ptr(X)` is never an allocator parameter: `get`'s `in a : ptr(Arena)` (Memory
§5.4) is ordinary and always passed explicitly.

**A concrete pointee.** When `X` is a concrete type, the argument an elision supplies (steps
(1)–(3) below) MUST have type `ptr(mut X)`. Otherwise the call is ill-formed: a located
Semantic diagnostic naming the parameter's type and the type of the argument the elision
supplies. No conversion applies; the caller passes the allocator explicitly instead.

```
fa := fn(in ar : ptr(mut alloc)) -> u64 { 0 }              # allocator parameter (protocol)
fg := fn(A : alloc, in ar : ptr(mut A)) -> u64 { 0 }       # allocator parameter (generic)
fc := fn(ar : ptr(mut Arena)) -> u64 { 0 }                 # allocator parameter (concrete; `in` by default)
fr := fn(in ar : ptr(Arena)) -> u64 { 0 }                  # ordinary parameter: not `mut`

alloc::with(amb) {          # amb : Arena
  x := fa()                 # ar = ptr(mut amb)
  y := fg()                 # ar = ptr(mut amb), A = Arena
  z := fc()                 # ar = ptr(mut amb)
  r := fr()                 # ill-formed: missing argument `ar`
  w := fc(ptr(mut amb))     # explicit
}

alloc::with(bp) {           # bp : Bump, a user type that satisfies `alloc`
  z := fc()                 # ill-formed: `ar` is ptr(mut Arena), the ambient supplies ptr(mut Bump)
}
```

An allocator parameter gains, beyond
ordinary defaults, the right to be **elided**: when omitted at the call, it is filled from
the caller's **ambient allocator** rather than from a `§5.1` default expression. The two
mechanisms are distinct and ordered — an elided allocator resolves as: **(1)** the nearest
enclosing `alloc::with` scope (Memory §5), **(2)** the enclosing function's own allocator
parameter (within a function body an allocator parameter **is** the ambient), **(3)** a §5.1
default if the parameter declares one, otherwise **(4)** a **compile error** ("allocator
required"). There is **no** silent fallback to a hidden heap (I3). Because the parameter is
**declared in the signature** and the ambient is a **named binding in scope**, the elision
is determinate from the closed package (CG-11), not hidden.

Whatever fills an omitted allocator argument names an **existing place that outlives the
call** (Memory §5.2.1). Steps (1)–(2) name a binding in scope; a §5.1 default on an allocator
parameter (step 3) MUST be `ptr(mut P)` with `P` a place of **static** storage (Memory
§5.2.1), and any other default expression — one that would
create an allocator for the call — is **ill-formed**. There is **no** call-site temporary
allocator: a fresh owning `Arena` would need a `close` no source line writes. Temporary memory
is a local arena, `defer close(a)`, and `alloc::with(a) { … }` or an explicit argument (Memory
§5.2.1). An elided argument is a use of the ambient place: if that place is consumed on a path
reaching the call (`alloc::with(a) { close(a) ; f() }`), the call is a linearity error (Memory
§5.9).

**`A` when a generic-spelled allocator parameter is elided.** The omitted argument is the one
steps (1)–(3) supply — `ptr(mut Q)` for the place `Q` an `alloc::with` names, the enclosing
function's allocator parameter itself, or the §5.1 default `ptr(mut P)` — and it counts among
the runtime arguments from which Comptime §3.3 infers comptime type-parameters, exactly as if it
were written as `a`'s argument. `A` is therefore the concrete type of the allocator the elision
supplies — for the enclosing function's allocator parameter, the concrete allocator type of the
caller's instance (the protocol and generic spellings are monomorphized per concrete type,
Stdlib appendix §5.1) — and the callee is monomorphized at it. `A` occurs in `a`'s type, so it
is inferable and takes no position in such a call (FN-17, below).

**Which parameter a short call omits (FN-16).** A free call `f(…)` whose callee has one
allocator parameter `a`, not named at the call, has two **readings**. Which of the callee's
comptime type-parameters take a position in them is decided by its signature alone (FN-17):

- a type-parameter that occurs in the type of at least one runtime parameter of the callee
  (one that is neither a type-parameter nor marked `comptime`, Comptime §1.1–§1.3) — `a`
  included, so `A` of the generic spelling — is **inferable**: it takes no position and is
  left to inference (Comptime §3.3);
- a type-parameter that occurs in no runtime parameter's type — only in the `->` result, say — is
  **non-inferable**: it takes its position among the parameters, in declaration order, and the
  call writes it there.

In both readings the positional arguments bind the non-inferable type-parameters and the
runtime parameters, in declaration order:

- the **written** reading — `a` takes its position, and the *i*-th positional argument binds
  the *i*-th parameter that is not an inferable type-parameter (§5.3);
- the **elided** reading — `a` is elided and takes no position, and the *i*-th positional
  argument binds the *i*-th parameter that is neither `a` nor an inferable type-parameter.

A reading is **viable** when every positional argument binds a parameter (a trailing variadic
parameter takes the surplus, §7, and is always bound, possibly to no arguments — none when the
call forwards a pack into it, §7.1), no parameter
is bound both positionally and by name (§5.3), and every parameter it leaves unbound may be
omitted: an `in` parameter with a default (§5.1), an `out` parameter by projection (§2.3), an
inferable type-parameter, left to inference (Comptime §3.3), or `a` itself, resolved by steps
(1)–(4) above. A non-inferable type-parameter is never omitted. The readings depend on the
parameter list, the number of positional arguments and the names of the named ones — never on
the argument types or on whether an argument is a type or a value, and never on whether an
ambient is in scope, so a call means the same inside and outside `alloc::with`. For a callee
with an inferable type-parameter, the rules below choose the binding only when its
type-writing binding (FN-17, below) is not viable:

- If exactly one reading is viable, it is the call's binding. If both are viable and bind
  every argument to the same parameter — the positional arguments do not reach `a`'s
  position — they are one binding, with `a` elided. If neither is viable, the call is
  ill-formed.
- If both are viable, bind differently, and the written reading omits an `in` parameter with
  a default that the elided reading binds, the call is **ill-formed**: a located Semantic
  diagnostic naming both candidates, `a` and that defaulted parameter. The caller writes the
  default explicitly to pass the allocator, or names the defaulted argument to take the
  allocator from the ambient.
- If both are viable, bind differently, and the elided reading gives the trailing variadic
  parameter (§7) more arguments than the written reading does — the variadic takes the
  difference — the call is **ill-formed** (FN-19): a located Semantic diagnostic naming both
  candidates, `a` and the variadic parameter. The caller names the allocator, beside the
  positional arguments (§5.3), whether it passes another allocator or the ambient itself.

```
dk := fn(ar : ptr(mut alloc), k : u64 = 7) -> u64 { k }

alloc::with(amb) {
  v := dk(ptr(mut other))      # ill-formed: is `ar` or `k` omitted? (FN-16)
  w := dk(ptr(mut other), 7)   # written reading only: ar = ptr(mut other), k = 7
  x := dk(k = 42)              # elided: ar = ptr(mut amb), k = 42
  y := dk()                    # elided: ar = ptr(mut amb), k = 7
}
```

`dk(42)` is the same ill-formed shape outside any `alloc::with`. With
`g := fn(ar : ptr(mut alloc), x : u64, k : u64 = 7) { … }`, `g(5)` has only the elided reading
(the written one leaves `x` unbound) and `g(p, 5, 7)` only the written one, while `g(p, 5)`
is ill-formed; `g(p, 5, 7)` or `g(ar = p, x = 5)` says the written intent and `g(p, k = 5)`
the elided one. Where both readings are viable and differ otherwise — the written reading
omits an `out` — and for a callee with several allocator parameters, the binding is not
settled here (spec#175); nor is the receiver call `recv.f(…)` (spec#176). Naming the allocator
beside positional arguments to a callee with no variadic parameter, `dk(5, ar = p)`, gives `ar`
twice and is §5.3's error.

With a trailing variadic, the written arguments decide by their count and names alone:

```
render := fn(fmt : str, a : ptr(mut Arena), args : ...) -> String { … }

alloc::with(ar) {                           # ar : Arena
  s := render("{}", x)                      # ill-formed: `a = x`, or `x` in the pack? (FN-19)
  t := render("{}", ptr(mut ar), x)         # ill-formed: the same shape, one argument more
  u := render("{}", x, a = ptr(mut ar))     # named: fmt = "{}", a = ptr(mut ar), args = (x)
  v := render("done\n")                     # elided: fmt = "done\n", a = ptr(mut ar), args = ()
}
```

`render("{}", x)` has the written reading `a = x`, `args = ()` and the elided reading
`args = (x)`; `render("{}", ptr(mut ar), x)` has `a = ptr(mut ar)`, `args = (x)` and
`args = (ptr(mut ar), x)`. The readings never look at the argument types, nor at the template's
hole count, so the second call is the first one's shape. `render("done\n")` binds alike in both
readings, with `a` elided. A **forwarded pack** (§7.1; FN-18) is the callee's whole pack and
takes no position, so it never takes the difference: the readings are formed over the arguments
written before it. The forward `render(fmt, args)` binds `fmt` and elides `a` (both readings
bind alike), and `render(fmt, ptr(mut ar), args)` has only the written reading. A named
allocator stands before the forwarded pack, `render(fmt, a = ptr(mut ar), args)`; after it,
`render(fmt, args, a = ptr(mut ar))`, the pack is not last, which §7.1 refuses.

**Comptime type-parameters in a short call (FN-17).** Whether a call writes a comptime
type-parameter is decided by the callee's signature, never by the call. A non-inferable one is
written in every call, at its position, and the allocator may still be elided beside it. An
inferable one is never written in a call that elides `a`. A call may write the inferable
type-parameters only together with `a`, written by position. Such a call has the callee's
**type-writing binding**:
the *i*-th positional argument binds the *i*-th parameter, every type-parameter included, as
`max(u64, a, b)` does (Comptime §3.3). It is viable when it is viable in the sense above, binds
every type-parameter, and binds `a` — `a` is never omitted from it. It is the call's binding when
it is viable and neither reading is. A call that names `a` beside a trailing variadic has none
(§5.3). Where an inferable type-parameter cannot be determined at a call, because every runtime
parameter it occurs in is omitted (a default, an `out` by projection), the caller writes it
through the type-writing binding, and so writes the allocator too.

The library's container constructors take a concrete allocator, and their element type occurs
only in the `->` result, so it is non-inferable:

```
with_capacity := fn(T : type, a : ptr(mut Arena), cap : usize) -> Vec(T) { … }   # imported as vec::with_capacity

alloc::with(ar) {                                 # ar : Arena
  v := vec::with_capacity(u32, n)                 # elided: T = u32, a = ptr(mut ar), cap = n
  w := vec::with_capacity(u32, ptr(mut ar), n)    # written: T = u32, a = ptr(mut ar), cap = n
  x := vec::with_capacity(n)                      # ill-formed: no binding is viable; T is written
}
```

`vec::with_capacity(u32, n)` has only the elided reading: the written one binds `T = u32`,
`a = n` and leaves `cap` unbound. `vec::with_capacity(n)` has none: both readings bind `T = n`
and leave `cap` unbound. With no inferable type-parameter, the type-writing binding is the
written reading. A callee whose type-parameters all occur in its runtime parameters infers them:

```
push := fn(T : type, in ar : ptr(mut alloc), v : ptr(mut Vec(T)), x : T) { … }

alloc::with(amb) {
  push(ptr(mut v), 5)                    # elided: ar = ptr(mut amb), v = ptr(mut v), x = 5; T inferred
  push(ptr(mut a), ptr(mut v), 5)        # written: ar = ptr(mut a), v = ptr(mut v), x = 5; T inferred
  push(u64, ptr(mut a), ptr(mut v), 5)   # type-writing: T = u64, ar = ptr(mut a)
  push(u64, ptr(mut v), 5)               # ill-formed: written reading, ar = u64
}
```

The count alone settles each line. `push(ptr(mut v), 5)` has only the elided reading: the
written one binds `ar = ptr(mut v)`, `v = 5` and leaves `x` unbound, and the type-writing
binding leaves `v` and `x` unbound. `push(u64, ptr(mut v), 5)` is not an elided call with `T`
written, because `T` is inferable and no such call exists. Its only viable binding is the
written reading, which binds the type `u64` to `ar`, so the call is ill-formed.

Where the type-writing binding and one of FN-16's readings are both viable, the binding is not
settled here (spec#206). That needs a callee with a parameter
a call may omit: with `f := fn(A : alloc, in a : ptr(mut A), k : u64 = 7) { … }`, `f(Arena, p)`
fits both `A = Arena, a = p` and the written reading `a = Arena, k = p`. By contrast, `f()` is
elided, and `f(p)` is FN-16's ill-formed shape, since the type-writing binding would leave `a`
unbound. No binding writes only some of the inferable type-parameters. A call meant that way is
bound by its count like any other, and it is ill-formed unless the count fits one of the
bindings above. Whether such a call gets a binding of its own is spec#206's question. Nor is a
short call settled here when the callee has a comptime parameter that is not a type, which
Comptime §3.3 never infers and which is neither a type-parameter nor a runtime parameter
(spec#208), nor a call that names a type-parameter, `push(ptr(mut v), 5, T = u64)` (spec#206).

**UFCS interaction.** An elided allocator parameter does **not** participate in receiver
binding: `recv.f(…)` binds `recv` to the first **written** (non-elided) parameter, and the
allocator is supplied by the ambient; the fully explicit form is the free call `f(a, …)`.

---

### 6. ABI

#### 6.1 An ABI is a comptime value

An **ABI** is a **comptime value** describing a calling convention: which registers
carry arguments and results, who saves what, and alignment. Being a value, it is
nameable, passable, and selectable per site (Comptime §1).

#### 6.2 Default and override

The **default** ABI comes from the **target / environment** fixed at configuration. A
per-site override uses the **`@abi(value)`** attribute (decisions TYP-7/SYN-7) on a
**function** (the override site is the function declaration, not the call — `@` never
wraps a call expression, CG-6): it sets the **calling convention** (`@abi(c)`,
`@abi(syscall)`). A **direct** call — to a function named at the call site — uses the
callee's **declared** convention (its `@abi`, or the default when it has none). An
**indirect** call — through a value of a `fn(T…) -> R` or `dyn fn(T…) -> R` type — uses the
**target's default convention**: a function value can be taken only of a function with that
convention (§1.5, §1.6; FN-10), so the convention is never missing and never guessed (I1/I11).
`@abi` is a calling-convention attribute only; a **type's data layout** is fixed by the
default plus the closed layout levers (Type System §8), **not** by `@abi`.

#### 6.3 Provided and user-defined ABIs

The prelude provides `c` / `sysv` / `syscall` / … as ABI **values**. A user-defined
convention is an ordinary **`Abi`** value (the appendix §1 schema), built by **struct
construction** like any other struct value: `MyConv := Abi(name = "...",
int_arg_regs = [...], ...)` (an ordinary value declaration, Declarations §1.3).

#### 6.4 Naked functions — and the process entry

`@abi(naked)` declares a function with **no compiler-generated frame, prologue,
epilogue, or return sequence** — the body is exactly what is emitted. It is for entry
points, interrupt handlers, and trampolines, where the programmer supplies the
machine-level frame/return directly (typically with assembly-correspondence
constructs).

Because no convention places anything, a naked function has **no Alatyr-level interface**:

- it declares **no parameters and no result** — its form is exactly `fn() { … }` (no `-> T`,
  no `out`); whatever it receives or leaves in registers or memory is its body's business,
  written with the assembly surface;
- it is **not callable from Alatyr code**: a call `f(…)` (direct, or by UFCS) to an
  `@abi(naked)` function is a located **Semantic** diagnostic — there is no convention by
  which to place arguments or find a return;
- it **cannot be taken as a function value** (§1.5; FN-10) or as a `dyn`'s code (§1.6);
- it is reached **only by a raw transfer**: its symbol as the operand of a raw `call` /
  `jmp` instruction or of an address-forming instruction, from an assembly-surface body
  (Assembly §2; Control Flow §2.3), by the linker as the entry (`Target.entry`, ABI appendix
  §3.3), or by the hardware (a vector table, an interrupt) — and the contract at that
  transfer is the programmer's.
- having no frame, its body has **no stack slots**: a local binding in it must be pinned to a
  named register (`@reg(name)`, Memory §2.6) — which makes it that register as an operand
  (Assembly §6) — or be comptime (erased).

On `Container.com`, whose default selector is `naked` (ABI appendix §2(b)), these rules apply
to every function declared without `@abi`; a function meant to be called from Alatyr code
there declares a user-defined `Abi(...)` convention (§6.3).

**`@abi(entry)`** is the third selector alongside a convention and `naked` (ABI appendix
§3.1; FN-12): it marks **the process entry** and emits the **per-target entry
prologue/epilogue** (ABI appendix §3.3) — capture the platform's entry state, record it
for `args`/`env` in the documented `alatyr_entry_state` static (emitted only when those
are reachable), establish a frame, call the body, terminate the process with its result.
The declared form is `fn()` or `fn() -> i32` — **no parameters**: the entry state is a
per-target fact the prologue captures, so one source form is portable across containers.
It is **not applicable** on `Os.none`, `Container.com`, under `startup = libc`, under
`Limit.no_abstractions` (ABI appendix §3.3), or in a
build whose `kind` is neither `executable` nor `object`; `@abi(naked)` is the entry form
where no platform contract exists. Which declaration *is* the entry is named by the
manifest's `Target.entry` (Tooling §2.2) — independently of which selector it carries, and
an `@abi(entry)` function it does not name is ill-formed (ABI appendix §3.3). Wherever
`@abi(entry)` applies, the declaration `Target.entry` names carries it **without writing
it**, so `main := fn() -> i32 { … }` needs no `exit`; `@abi(naked)` opts out (ABI appendix
§3.3; TOOL-31).

---

### 7. Variadics

#### 7.1 Comptime variadic — the primary form

Spelled as a trailing parameter **`name : ...`** (a bare rest, **no** element type —
comptime by nature, like a `T : type` parameter, §9). Trailing arguments are collected
into a **comptime tuple**: the function is **monomorphized** over their types, so it is
**type-safe and heterogeneous**, and the body walks them with `comptime for`
(Comptime §8.3). This is the primary, checked-code variadic.

**The pack name is not a value (FN-14, FN-18).** The parameter's name (`args` in `args : ...`)
is the **pack**'s name — the trailing arguments the parameter takes — and it MAY appear in the body in exactly two
positions: as the collection of a `comptime for` (Comptime §8.3) — `comptime for a in args { … }`,
or a `for` over it that is already comptime inside a comptime context (Comptime §8.4) — and as a
**forwarded pack** (below). **Every other use of the name is ill-formed**, with a located
Semantic diagnostic at that use: as an operand or in any other expression, bound to a name
(`t := args`), stored, returned, or as a call argument other than a forwarded pack. The element a
`comptime for` binds is used like any other value: inside the loop `inner(a)` is a call with one
argument. `args…` with an ellipsis, in this chapter and in the Stdlib appendix
(`print(t, args…)` writes what `format(stdout, t, args…)` writes, §2.7), is meta-notation for "the
pack's elements, in order", not source text.

**Forwarding a pack (FN-18).** A function's own pack name MAY be written as the **last
positional argument** of a call whose callee is a comptime-variadic, with no argument after it
and no other pack in the call. It is ill-formed, with a located Semantic diagnostic, as a named
argument, before another argument, or to a callee that is not a comptime-variadic (a slice
variadic, §7.2, a C variadic, §7.3, or a function with no variadic parameter). Where the callee's
name binds an overload set (§1.4), the call resolves among its comptime-variadic members only, and
it is ill-formed, with a located Semantic diagnostic, unless exactly one member is
comptime-variadic. The forwarded pack is **the callee's whole pack** — all the trailing
arguments its variadic parameter takes (above): its elements are the arguments **as written** at
the call that built it, in order and with their types and values, and they never bind a fixed
parameter. The arguments written before it bind the callee's other parameters by §5.3 and §5.5,
and the pack takes no position among them. With `accum := fn(base : u64 = 40, rest : ...)`, `accum(args)`
takes `base`'s default; to `fn(base : u64, rest : ...)` the same call is ill-formed (`base`
missing), whatever the pack holds.

```
log := fn(fmt : str, args : ...) { print(fmt, args) }

log("x = {}\n", 5)      # prints x = 5: print's call is templated by log's literal
```

**Format-template shape (the specified trigger).** When a comptime-variadic has a fixed
parameter of type `str`, its **first fixed parameter of type `str`** — wherever it stands
among the fixed parameters, so `format(w, "…", args…)` with a leading writer `w` is covered
— is the template parameter; when its argument is a **comptime string literal**, that literal
is a `{}`-**template**: it is split on `{}` holes and **interleaved** with the remaining
(pack) arguments — the pack the body walks becomes `[seg0, arg0, seg1, …, segN]`, each
piece a value the body receives — `format` and `print` render each by the v1 hole set
(Stdlib appendix §2.7; STD-7). This is the **single, normative
trigger** that `format` and `print` use (Stdlib appendix §2.7) and that **any** user-defined
comptime-variadic with a fixed `str` parameter inherits — a documented rule, **not** a hidden reinterpretation
(I3). `{{`/`}}` escape a literal brace; a lone `{`/`}`, and a hole-count ≠ argument-count
mismatch, are **comptime errors**; a **non-literal** argument in the template's place — other than a
forwarded template parameter (below; FN-18) — is **not** a template,
and **the call is still valid** (FN-13): with no template there are no holes to
interleave, so for a value `s` in the template's place the pack the body walks is `[s, arg0, …, argN]`:
`s` is **one fragment** — `format` / `print` render it as its bytes (Stdlib appendix §2.7) — and
the remaining arguments follow it in their own order. `print(s, 1)` where `s` is a
computed `str` therefore prints `s` and then `1`; it is not a comptime error, and the
statement is never dropped — deleting a call because its template argument was not a literal
would discard an effect the author wrote, against I3.
What stays forbidden is the *template* reading of a non-literal: no hole-splitting, no
`{{`/`}}` unescaping, no hole-count check, because there is no literal to split. Since such
a call has this v1 meaning, a later revision cannot make a non-literal a template without
changing a valid program's output (I10).
A comptime-variadic that must take a `str` *without* templating therefore takes it in a
fixed parameter after its first `str` one, or in the pack (or passes a runtime, non-literal
value).

**A forwarded template (FN-18).** A call is also templated when the argument to the callee's
template parameter is the forwarding function's **own template parameter**, that function's
call was templated, and the same call **forwards that function's pack**. The parameter then
counts as the original literal, and the template is applied to the forwarded elements; by
induction the literal reaches any depth of forwarding. In every other case the parameter is a
non-literal (FN-13): inside `log` above, `print(fmt)` prints `fmt`'s bytes, braces included, and
`print(fmt, 1)` prints them followed by `1`. The template is **applied only where a pack is
walked**: a body that walks its pack sees the interleaved `[seg0, arg0, …, segN]`, while a
forwarded pack carries the elements as written (`args` in `log` is `(5)`). The comptime checks — a
lone `{` or `}`, a hole count that differs from the argument count — are made at **every**
templated call, the original and each forwarding one: a call templated by a forwarded template
parameter repeats the original's checks over the same literal and elements, and a forwarding call
with a literal of its own is checked over that literal and the forwarded elements. One that fails at a forwarding call
is located there and names the call that built the pack and the call that gave the literal.

#### 7.2 Slice variadic — the homogeneous case

For a **homogeneous** variadic, a trailing parameter **`name : ...T`** (a rest with a
concrete element type `T`) receives the arguments gathered into one runtime slice `[T]`.

#### 7.3 C variadic — FFI only

A **C variadic** exists only for FFI: spelled as the bare trailing-rest **`name : ...`**
(no element type) in an **`@abi(c)`** function — the `@abi(c)` context is what selects
the C form over the comptime tuple (§7.1). It is writable only inside an **`unchecked`
grant** (decisions FN-5/CG-6), **forbidden** in checked code (I11). It is for interop with
C functions such as `printf`.

---

### 8. Lowering

- A **call** lowers per the function's ABI (§6; an indirect call through a function
  value by the target's default, §6.2): arguments are placed in
  registers/stack per the convention (§4), `out` / `in out` as references to the
  caller's places, and the result is projected (§3.2).
- A **generic** function is **monomorphized** (Comptime §3.4): each comptime-argument
  set yields one concrete function; no comptime parameter survives to run time.
- **Defaults** are supplied at the **call site** (the default expression is evaluated
  there, §5.1, after the written arguments, §5.4); **named arguments** are reordered to
  positional at compile time (§5.2).
- No call introduces hidden control flow, allocation, or copies beyond the documented
  ABI lowering (§4; I3); `defer` runs on all normal exits (§3.5).

---

### 9. Syntax (grammar fragments)

The forms this chapter introduces are given here as **grammar fragments**; the
**consolidated EBNF** is assembled in the Grammar chapter, and these fragments
conform to the declaration and expression grammar of the Declarations, Type-System,
and Comptime chapters. Nonterminals not defined here (`ident`, `type-expr`, `expr`,
`block`, `when-clause`, `arg-list`) come from those chapters.

```ebnf
(* a function value = a signature + a body (Declarations §1.3) *)
fn-value     ::= fn-sig block
fn-sig       ::= "fn" "(" [ param-list ] ")" [ "->" type-expr ] [ when-clause ]  (* -> T = single anonymous projected output (§3.1) *)

(* the function-value TYPE (§1.5, FN-10) — the bodyless signature in TYPE position, no names, no block *)
fn-type      ::= "fn" "(" [ fn-type-param { ("," | newline) fn-type-param } ] ")" [ "->" type-expr ]
fn-type-param ::= [ "in" | "out" | "in" "out" ] type-expr    (* direction (default in) + type, no name *)
(* the type-erased dyn closure TYPE (§1.6, FN-11) — `dyn` keyword over a fn-type; a {code, env} fat pair *)
dyn-type     ::= "dyn" fn-type
(* construction (§1.6) is the prelude word-function `dyn_over(ptr(store))` — a builtin, no grammar (OP-1);
   the address form follows Memory §4.4 (`ptr(mut store)` only over a writable place); the call
   `d(args)` is the ordinary postfix call (§3.2). *)
param-list   ::= variadic-param
               | param { ("," | newline) param } [ ("," | newline) variadic-param ]  (* at most one variadic, last; may be the sole parameter (§7) *)
param        ::= in-param | place-param
in-param     ::= [ "in" ] [ "comptime" ] ident ":" type-expr [ "=" expr ]   (* default allowed (§5.1) *)
place-param  ::= ( "out" | "in" "out" ) ident ":" type-expr                 (* named out / in-place; no default; no comptime *)
variadic-param ::= [ "in" ] ident ":" "..." [ type-expr ]   (* trailing-rest (§7): `...T` slice / `...` comptime tuple / `...` under @abi(c) C-variadic *)
(* a T : type parameter is comptime by nature — no `comptime` marker (Comptime §1.3) *)
(* `-> T` (single anonymous projected output) excludes named `out`-results; it composes with `in`/`in out` *)

(* results — anonymous projected `-> T` or named `out`s in the signature (§3) *)
return-stmt  ::= "return" [ expr ]                    (* expr only with a single anonymous projected output (§3.4) *)

(* calls, defaults, named arguments (§3.2, §5) *)
call         ::= callee "(" [ call-args ] ")"
call-args    ::= arg { ("," | newline) arg }
arg          ::= expr                                 (* positional *)
               | ident "=" expr                       (* named — same `=` as struct ctor (§5.2) *)

(* ABI (§6) *)
abi-attr     ::= "@abi" "(" expr ")"                  (* on a function: calling convention; the value is an `Abi` (§6.3), `naked`, or `entry` *)
```

Normative notes:

- `fn-sig` is the **body-less signature**; a function value is `fn-sig` + a `block`.
  The same `fn-sig` is reused (without a body) by an `@extern` declaration (Modules
  §7).
- `fn-type` (§1.5) is the **type** of a non-capturing function value — the bodyless
  signature in **type position** (a `type-atom`, Grammar §3.3), carrying parameter
  **types** (with optional directions) but **no names** and **no block**. In a type
  position `fn(` unambiguously begins `fn-type` (`fn` is a keyword, so it is never a
  generic instantiation `ident(...)`); a `{ … }` block after the signature makes it the
  `fn-value` expression (§1.1) instead. Its value is one code-address word (Memory §1.2).
- A function's result uses one output-place model: **either** an anonymous projected `-> T`
  **or** named `out`s in the signature — never both (§3.1); `->` composes with
  `in`/`in out`. A `-> T` output is filled by a body-expression or `return expr`
  (§3.3–3.4). There is **no** anonymous `out T` form.
- The grammar admits a **default** (`= expr`) and the `comptime` marker **only** on
  an `in`-parameter, by construction; `out` / `in out` parameters can carry neither
  (§5.1). (No separate static rule is needed to forbid them.)
- The `arg` production is **uniform**: whether a given argument must be a
  **value-expression** (for `in`) or a **mutable place-expression** (for `out` /
  `in out`) is fixed by the matched parameter's **direction** as a static-semantic
  rule (§2.3), not by the grammar.
- A named argument uses the struct-construction `=` mechanism (§5.2), binds `in`
  values and `out`/`in out` places alike (§2.3), and MUST NOT also be passed
  positionally (§5.3).
- The **variadic** surface form is fixed in the Grammar chapter; semantically the
  three forms are comptime-tuple (primary), slice (homogeneous), and C-variadic
  (FFI, `unchecked`-grant only) (§7).
- `@abi(...)` selects the **calling convention** on a **function** declaration (a direct
  call uses the callee's declared convention, an indirect call through a function value
  the target's default — the only convention a function value can have, §1.5; `@` never
  wraps a call expression, CG-6); it is
  **not** a type-layout lever in v1 (type layout is the default plus the closed levers,
  Type System §8) (§6.2).

---

### 10. Conformance (normative summary)

A conforming implementation MUST:

1. treat a function as an ordinary value written with the `fn(…){…}` introducer, and
   represent it (code pointer / static closure / `dyn`) per Memory §6 with no
   hidden boxing (§1; I3); admit the **function-value type** `fn(T…) -> R` in type
   position — the bodyless signature (directions + types, no names) — as a one-word
   code-pointer type that a non-capturing value inhabits, storable and indirectly
   callable (§1.5; FN-10); admit a function value — of either type — **only** of a function
   with the target's default convention, rejecting with a located Semantic diagnostic one
   taken of an `@abi(naked)` / `@abi(entry)` / `@abi(syscall)` / user-`Abi(...)` /
   non-default-convention function, or any on a target whose default selector is `naked`
   (§1.5, §1.6; FN-10); admit the **type-erased** closure type `dyn fn(T…) -> R`
   (the `dyn` keyword over a fn-type) as a two-word `{code, env}` fat pair, construct it
   with the prelude `dyn_over(ptr(store))` over a **named place** holding a static
   closure — the address of that place an ordinary address-of, so `ptr(mut store)` is
   admissible only over a writable one (Memory §4.4) — with the environment in explicit
   storage, never a hidden box, call it `d(args)` as an
   indirect call through `code` passing `env`, and bound its validity by its env storage's
   extent via the escape rule (§1.6; FN-11; Memory §5.3.1 / §6.3; I3);
2. monomorphize generic functions over comptime arguments, with no runtime dispatch
   and no surviving comptime parameter (§1.3, §8; Comptime §3);
3. support the parameter directions `in` (default) / `out` / `in out` with no
   separate by-reference mode (explicit by-ref is a pointer parameter); bind each
   `in` to a value argument (or its default), each `in out` to a required mutable
   place argument, and each `out` to **either** a mutable place argument **or**
   projection — exactly once, projected only in expression position — rejecting a
   non-place or insufficiently-mutable argument to `out`/`in out` (§2);
4. produce results through **either** anonymous projected `-> T` **or** named `out`s (never
   both; `->` composes with `in`/`in out`), project a `-> T` / single `out` to a value and
   several named `out`s to a destructuring, fill a `-> T` by a body-expression or
   `return expr`, and reject a value body / `return expr` where there is no result (§3);
5. lower passing modes by the documented per-target ABI (small `in` by value, large
   `in` by reference to a copy, `out`/`in out` by reference to the caller's place),
   with no copies beyond that lowering; for a checked `@require` predicate, preserve the
   constructor result while supplying one distinct logical by-value `in U` argument, and
   reject an owning immediate `U` rather than copying or consuming it (§4; Type System
   §8.1; I1/I3);
6. permit defaults only on `in` parameters (visible in the signature, evaluated at
   the call site after every written argument, in parameter order, §5.4; FN-20), resolve a
   default's names where the function is declared, with the parameters
   declared before the default's own, comptime type-parameters included, in scope and no other
   parameter (§5.1; FN-21),
   and permit named arguments via the struct-construction `=` mechanism,
   rejecting an argument given both positionally and by name (§5); treat as an allocator
   parameter exactly an `in` parameter of type `ptr(mut X)` with `X` the protocol `alloc`, a
   comptime type-parameter `A : alloc` of the same function, or a concrete type that satisfies
   `alloc` — never an immutable `ptr(X)` — elide each from the ambient, and treat each as the
   ambient within the body; when a generic-spelled one is elided, infer `A` from the argument
   the elision supplies, and when a concrete-typed one is elided, reject with a located
   Semantic diagnostic naming both types an elided argument whose type is not `ptr(mut X)`
   (§5.5; MEM-15); and bind a short free call to a callee with one allocator parameter by its
   written and elided readings, in both of which an inferable type-parameter (one occurring in
   a runtime parameter's type) takes no position and is inferred and a non-inferable one takes
   its position and is written, rejecting with a located Semantic diagnostic that names both
   parameters a call whose two viable readings differ in whether the allocator or a defaulted
   parameter is omitted — by the parameter list and the argument count and names alone, never
   by the argument types or kinds or the ambient (§5.5; FN-16) — rejecting the same way, naming
   the allocator and the variadic parameter, a call whose two viable readings differ in that the
   elided one gives a trailing variadic parameter more arguments, and binding the positional
   arguments of a call that names the allocator, to a callee with one allocator parameter and a
   trailing variadic parameter, as the elided reading binds them, with no type-writing binding
   and every other named parameter keeping its position (§5.3, §5.5; FN-19) — and, for a callee
   with an inferable type-parameter, take its type-writing binding (positional arguments bound to
   the parameters in order, every type-parameter and the allocator bound) when that binding is
   viable and neither reading is, never eliding the allocator in it, and apply FN-16's and FN-19's
   rules only when that binding is not viable — not settled are a call where it and a reading are
   both viable and a call that names a type-parameter (spec#206), and a callee that also has a
   comptime parameter that is not a type (spec#208) (§5.5; FN-17);
7. treat an ABI as a comptime value, default it from the target, allow per-site
   `@abi(value)` selecting the calling convention on a function, provide the prelude
   ABI values and accept a user-defined `Abi(...)` value, and support `@abi(naked)` —
   declaring no parameters and no result, rejecting a call to it from Alatyr code and its
   use as a function value (§6.4) — and `@abi(entry)`, implicit on the declaration
   `Target.entry` names wherever it applies (§6.4; TOOL-31); lower a direct call by the callee's declared convention and an indirect
   call through a function value by the target's default convention (§6; ABI appendix
   §3.1, §3.3);
8. provide comptime-tuple variadics (primary), slice variadics (homogeneous), and
   C-variadics only under `@abi(c)` within an `unchecked` grant — forbidden in
   checked code (§7; I11); and reject, with a located Semantic diagnostic, any use of a
   comptime-variadic's pack name other than as the collection of a `comptime for` or as a
   forwarded pack — the last positional argument of a call to a comptime-variadic, bound to
   the callee's whole pack as written, a forwarded template parameter counting as its call's
   literal only beside the pack (§7.1; FN-14, FN-18);
9. run `defer` actions on every normal exit including `return`, and introduce no
   hidden control flow, allocation, or copies in calls (§8; I3);
10. permit a name to bind several function values that differ in **parameter
    signature** (an overload set), resolve each call to the unique overload whose value
    parameters accept the argument types — rejecting a zero-match (unresolved) or
    multi-match (ambiguous) call — and lower each overload to a distinct,
    signature-mangled symbol with no runtime dispatch; treat a same-signature or
    function-vs-non-function rebinding as a redefinition error; and allow **one generic
    definition** to coexist with concrete overloads of the name (the derive
    `generic-default + concrete-override` pattern), preferring an exactly-matching
    **concrete** overload and falling back to the **generic** only on concrete-miss
    (§1.4; FN-7; I1/I2/I3); count the base prelude's functions of a name in the overload set a
    bare call of it resolves over, so a module-level function named like one joins that set
    under these same rules instead of shadowing it (§1.4; Declarations §6.1; FN-15).
