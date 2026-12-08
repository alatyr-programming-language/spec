# Alatyr Language Specification

## Appendix — Prelude and standard library

> **Status — draft (under review).** This appendix is a draft and is not yet
> accepted; the specification as a whole is under development. See the status note
> at the top of the Overview chapter.

This appendix fixes the **normative v1 definitions** the Stdlib chapter defers
to "the Stdlib appendix" (Stdlib §6): the **core protocols**, the **base-tier
type operations** (`Option` / `Result` / slice `[T]` / `str` / `bool` / `char`), the
**built-in catalog** (each built-in's signature and contract), the **allocator
protocol** and provided allocator surface(s), the **alloc-tier** types, and the **std** surface.
The Stdlib chapter is normative for the **tiers** (§1), **DCE** (§2), **built-in
structure** (§3), **runtime-builtin semantics** (§4), and the **`@alloc` model** (§5);
this appendix enumerates the definitions those sections promise.

These definitions are **ordinary library code** written with the construction machinery
(Type System §5) and the comptime protocols (Comptime §6.2) — the language eats its own
dogfood (Type System §7). Their **cost is visible** (I2); none is privileged syntax.
The set here is the **curated v1** set; **"additive" (FND-6) governs only future growth**,
not whether v1 is specified (Overview §6).

---

### 1. Conventions

- Definitions use the language's own surface: a function value `name := fn(…) { … }`, a
  generic type `Name := fn(T : type) -> type { … }` (SYN-5), results via anonymous projected `-> T` or named `out`
  (Functions §3), and protocols as comptime predicates `fn(type) bool` (Comptime §6.2).
- Operations are shown in **UFCS** form (`x.len()` ≡ `len(x)`; TYP-5). Receiver direction
  is explicit: `in self` (read), `in out self` (mutate); a read of an **owning** type takes
  `ptr(Self)` instead, since `in` would move it (Memory §5.9).
- A **tier** tag — base / alloc / std (Stdlib §1) — is given per group. Base-tier items
  are freestanding and need no allocator.
- `ptr(mut bits8)` is the raw byte-pointer type (Memory §4.1); `usize` is the
  pointer-width unsigned interpretation (Type System §7).

---

### 2. Core protocols (comptime shapes)

A protocol is a **structural** comptime predicate (Comptime §6.2): a type satisfies it
by **providing the listed operations** (checked with `resolves`/`compiles`), not by
naming it. The load-bearing protocols:

#### 2.1 `Truthy` — conditions (`if` / `while` / `and` / `or` / `not`)

A type is **truthy** if it provides `is_true(in self) -> bool`. `bool` satisfies it by
identity. Conditions (Control Flow §4) other than a pattern condition `e is P` (Control
Flow §4.1) and the logical operators (Control Flow §8) take a truthy operand.

The **numeric scalars** (`bitsN`/`uN`/`iN`/`fN`) and `char` **do not** provide `is_true`
and are therefore **not truthy**: a numeric condition is written with a comparison that
yields `bool` — `if n != 0 { … }`, not `if n { … }` (the latter is ill-formed). This
keeps `bool` distinct from the integers (Type System §7) and removes the C `if (n)`
footgun; the truthiness of an integer is never implicit.

#### 2.2 `Tryable` — the `?` operator (Control Flow §8.2)

A type is **tryable** if it both **decomposes** into **success** / **failure** and can
**reconstruct** a failure (the latter so `?` can rebuild the *enclosing* function's failure
when its type differs from the operand's — CF-10):

```
is_success(in self) -> bool        # is this the continue case?
success_value(in self) -> S        # the unwrapped value on success
failure_value(in self) -> F        # the failure payload on failure
from_failure(in f : F) -> Self     # construct the failure case carrying f (the inverse of failure_value);
                                    #   Self = the tryable type itself
```

`expr?` evaluates to `success_value` and continues on success; on failure it converts
`failure_value` into the enclosing function's `out` failure type by a **declared** conversion
`OutErr(failure_value)` (the `T(v)` lattice — matching types pass directly, a declared conversion is
applied, else a compile error; declared-and-visible, not a hidden `From`, I8), then **wraps** that
failure into the enclosing tryable via its **`from_failure`**, and early-exits (running `defer`s, Memory
§5.8). Three cases of the wrap (all the same rule — build the enclosing tryable's failure):
**(a)** when the enclosing return is the operand's **own** type, `?` returns the operand verbatim (no
rebuild — an impl fast path); **(b)** `Option(T)` / `Result(T, E)` use their **built-in** failure
constructors (`None` / `Err`) — their `from_failure` need not be written; **(c)** a **user** tryable
returned from a function whose `?`-operand is a **different** tryable is rebuilt by the enclosing type's
`from_failure`, selected by that (known) return type. `Option(T)` and `Result(T, E)` satisfy the protocol
(§3.3/§3.4) — by **shape**, not by name; a user type satisfies it by providing all four operations.

#### 2.3 `Optional` — "a value or empty" (iteration)

A type is **optional** if it decomposes into **present (a value)** / **absent**:

```
is_present(in self) -> bool        # is there a value?
value(in self) -> T                # the value, when present
```

The absent branch carries **no** payload — the distinction from `Tryable` is **error-with-data**
(tryable's failure) vs **bare absence** (optional). `Option(T)` satisfies it (`Some` = present,
`None` = absent) **and** `Tryable`; `Result(T, E)` satisfies only `Tryable`. `for` (§2.4) depends on
this **shape**, not on the name `Option`.

#### 2.4 `Iterator` — `for x in …` (Control Flow §6)

A type is an **iterator** if it provides `next(in out self) -> Opt` where `Opt` satisfies the
**optional** shape (§2.3) — a **present** result yields the value and continues, **absent** ends the
loop. A type is **iterable** if it provides `iter(in self) -> I` where `I` is an iterator **or is
itself iterable** — in particular a container whose `iter` returns a **slice `[T]`** (e.g. `Vec`)
is iterable: `for` iterates the returned slice directly (the built-in counted loop), so no `next`
iterator is required. Ranges (`a..b`, `a..=b`), slices `[T]`, and arrays satisfy iterable from the
prelude; a range yields its element type, the common type of its bounds (Control Flow §6; CF-13).
An **owning** iterable (`Vec(T)`, §6; MEM-12) takes `self` of `iter` by scoped reference
(`in self : ptr(Self)`), since passing an owning value `in` consumes it (Memory §5.9), as an owning
allocator takes `mechanism`'s (§5.1). `for x in e` applies `iter` to `e` as a UFCS receiver,
`e.iter()`, with auto-ref (Control Flow §6; CF-11), so `for x in v` borrows `v`, and
`for x in make_vec()` is ill-formed (Memory §1.6). What `iter` yields over an owning element is
open, spec#96. (`Option(Item)` satisfies
optional, but `for` depends on the **shape**, not the name.) Iterator **adapters**
(`map` / `filter` / `fold` / `zip` / `enumerate` / …) compose on this protocol and are
**additive** (FND-6) — v1 fixes the `next` / `iter` shape and `for`.

#### 2.5 `alloc` — `@alloc(value)` (§5)

A type is an **allocator** if it provides the allocation shape of §5 and declares the
**lifetime mechanism** it supplies (scoped/region/generational/manual; Memory §5.2),
which fixes the reference representation of `@alloc(it)` allocations.

#### 2.6 `Eq` / `Ord` / `Hash` — equality, ordering, hashing (derived structurally)

The comparison operator-functions (`==` `!=` `<` `<=` `>` `>=`, eager → `bool`; Control
Flow §8 / OP-2) and `HashMap` keys (§6) rest on operations the prelude **derives
structurally** over `typeinfo(T)` (Comptime §5.3), so a type provides them **by
default** and may **override** per type (TYP-5). The derive walks each kind by its `typeinfo`
shape: a **struct**'s fields via `a.(f)` (Comptime §5.4), an **array**'s elements by index,
and an **enum**'s variants via the comptime variant pattern `T.(v)` in a `comptime
for`-unrolled `match` (Comptime §5.5 / CT-9) — a scalar leaf compares directly, and a
**`Pointer`** leaf (`typeinfo` kind `Pointer{pointee, mutable}`, §4.1; not a `ScalarKind`
member) compares **by its address bits**, which is the only thing a pointer has. The read that gets
those bits **is** a `bitcast`, and it **is** granted — but the grant sits in the **generated body**, not
at the user's call site: the derive expands to library code that spells `unchecked bitcast(usize, …)`
over the leaf, so `hash(p)` and `p == q` written in checked code need **no** grant of their own while
every confined crossing they reach is granted where it is spelled. That is how the same stdlib already
handles a pointer at library level — `Option::get` matches `typeinfo(T)` for `Pointer(_)` and then
spells its crossings as explicit `unchecked bitcast` (`lib/base/option.al`) — and the derives follow the
same shape rather than inventing a second way to reach an address. §4.5's grant governs *naming* the
integer in **the author's** source: a `bitcast` to `usize`, an explicit comparison with one, pointer
arithmetic on one. The pointer stays an **opaque key** to a checked caller — equal pointers hash alike,
different pointers need not. What stays confined is the author's explicit read, and it stays confined
**inside a hand-written impl too**: a `Hash` impl that writes `bitcast(usize, self)` outside
`unchecked { … }` is ill-formed exactly as it would be in a function body, and legal and hardware-defined
inside one. The rule is about the spelling, not about where the spelling sits — which is also why the
derived arm cannot be spelled `u64(self)` over a pointer: `T(value)` preserves a value or re-brands it,
and reading address bits out of a pointer is **reinterpret**, whose only form is `bitcast` (Type System
§4.4). So the derives are library code over
`typeinfo` for every type, and the `Pointer` leaf is the one arm that must carry its own grant: it holds
no *general* structural-comparison knowledge, and it supplies
exactly this arm. A heterogeneous site never reaches a derive, because
`eq` is homogeneous (`eq(in a : T, in b : T)`) and the site is refused at the comparison itself, by MEM-9's
grant rule read together with MEM-10's rule about the **operand pair at the site** (Memory §4.5) — not by an
ordering between that refusal and overload resolution, which MEM-10 retracts as the wrong instrument: an
ordering between two rules is invisible to a second implementation. So §4.5's confinement needs no
structural rule of its own here. The signatures below are the **conformance
shape** — what satisfies `Eq` / `Ord` / `Hash` **for a given type `T`**:

- **`Eq`** — `eq(in a : T, in b : T) -> bool` (backs `==` / `!=`); default = componentwise
  field equality.
- **`Ord`** — `lt(in a : T, in b : T) -> bool` (backs `<`; `>` / `<=` / `>=` derive from
  `lt` and `eq`); default = lexicographic by declaration order.
- **`Hash`** — `hash(in self : T) -> u64`, **consistent with `Eq`** (equal values hash
  equally); default folds the field hashes. A `HashMap` key satisfies `Eq` **and** `Hash`.

**An owning operand is borrowed (MEM-13).** For an **owning** `T` (Memory §5.9) the comparison
relations **borrow** their operands. At a comparison site over `T` — `==` `!=` `<` `<=` `>` `>=`
over two `T` operands or `hash` over one, as an operator or as the call `eq(a, b)` / `lt(a, b)` /
`hash(a)` — each operand is passed **by its address**, as a method receiver's auto-ref is (Type
System §4.5). The operands are read, not consumed, and the caller still owns both afterwards.
Each operand is therefore a place: an owning value-expression there is **ill-formed**, as at a
read-only receiver slot (Memory §1.6), and is bound first (`t := make_string()`, then `t == s`).
This adds no second generic definition (FN-7): the structural default stays the one generic
`eq` / `lt` / `hash`, and at a site over an owning `T` it is instantiated at `T`, the operands'
type. That instance takes each operand as a `ptr(T)` and reads through it: the struct arm
projects each field through the address (auto-deref, Type System §4.5), the array arm indexes
through it (auto-deref, Type System §6.4), and the owning-container arm reads the container
through it as a receiver; an owning field or element it compares is a comparison site in turn, so
it is borrowed too. The enum arm over a borrowed operand (an enum owning through a payload, such
as `Option(String)`) is open, spec#128. The `ptr(T) × ptr(T)`
pair the borrow produces is **not a pointer comparison** under the pair rule (Memory §4.5,
MEM-10): the site's pair is its operands as written, `T × T`, and the addresses are only how they
reach the relation, so the `Pointer` arm is not reached. A pair of pointers the author writes
(`ptr(s) == ptr(t)`) is a pointer comparison and compares addresses. How a concrete `eq` / `lt` /
`hash` is declared over an owning type, as an override or a heterogeneous pair, is open,
spec#126.

**The view arm (STD-4).** A slice `[T]` (§3.5, the library pair `{ ptr, len }`) and `str`
(§3.6; `typeinfo` kind `Str{}`, Comptime §5.1) are not walked by the `typeinfo` shape (nor
are the owning containers below, STD-6): their default `eq` / `lt` / `hash` are the **content** rules of §3.5 and
§3.6, never a descent into the `{ ptr, len }` pair. That holds wherever the walk meets a view —
as the operand of `==` or `<`, or as a field, element or component of an aggregate being
walked — so a view never reaches the `Pointer` arm above. The arm is keyed on the prelude's
own `Slice` and `str` types (a `[mut T]` view included), not on a shape: an author's struct that happens to hold a
pointer and a length is not a view and keeps the field walk.

**The owning containers take the same arm (STD-6).** The alloc-tier **`Vec(T)`** and **`String`**
(§6) are not views, but their fields include a data pointer, so the plain field walk would reach the
`Pointer` leaf and compare **buffer addresses** — the trap the view arm exists to avoid. Their default
`eq` / `lt` / `hash` are therefore the **content** rules too: a `Vec(T)` compares as the `[T]` of its
`len` elements (§3.5), a `String` as the `str` of its bytes (§3.6) — capacity, allocator and buffer
address take no part. (Both are `@owning`, §6, so their operands are borrowed, above.) Like the
view arm, this one is keyed on the prelude's own `Vec` and `String` types, wherever the walk meets them (as an operand, or as a field, element or component); it is an
arm of the structural default rather than a per-type override, because FN-7 admits one generic
definition per name and `Vec(T)` is generic. The arm exists exactly when the alloc tier does:
under `no_alloc` there is no `Vec`, `String` or `HashMap` for it to meet, and the base-tier signature of
`eq` / `lt` / `hash` names no alloc-tier type, so it is no tier inversion (Stdlib §1).

**`HashMap(K, V)` takes the arm for equality only (STD-9).** The third owning container of §6
holds a pointer to its table, so the plain walk would compare table addresses; a map has no
element order, so its content is the set of its entries. Its default **`eq`** is content
equality: `a == b` holds when `a.len() == b.len()` and, for every entry `(k, v)` of `a`, `b`
holds a value `w` under a key equal to `k` (by `K`'s `eq`) with `eq(v, w)` — capacity,
allocator, table address and iteration order take no part; `!=` is its negation. `==` over a
`HashMap(K, V)` therefore **requires** `V`'s `eq` (the lookup uses `K`'s `eq` and `hash`, which
every `HashMap` already requires). **`lt` and `hash` over a `HashMap` are ill-formed**: a `<` /
`<=` / `>` / `>=` or a `hash` whose operand is a `HashMap`, or whose structural walk reaches one
as a field, element or component, is a **Semantic diagnostic at that site** — never an answer by
address. The refusal is the structural default's: the default `lt` / `hash` has no body for a
`HashMap`, so `resolves(lt, …)` / `resolves(hash, …)` is false for it and for a type whose walk
reaches one. A containing type that provides its own concrete `lt` / `hash` (the override of
this section) is not walked, so the refusal does not reach it; whether a concrete `lt` / `hash`
declared over a `HashMap` type itself lifts the refusal is open, spec#102. So a `HashMap` cannot
be a `HashMap` key, nor can a type whose walk reaches one without its own `hash`: such a `K`
fails §6's requirement at the `HashMap(K, V)` that names it. The order in which `V`'s `eq` is
called over the entries, and whether the comparison stops at the first mismatch, are open,
spec#103.

**Where the arm lives (STD-8).** The owning-container arm (STD-6, STD-9) is part of the
**compiler-provided prelude** (Stdlib §1), which is built **per translation unit with that unit's
limits**: for a unit where the alloc tier is present, the default `eq` / `lt` / `hash` body the
unit sees includes this arm and names the alloc-tier `Vec`, `String` and `HashMap`; for a unit
without it (`no_alloc`, or no allocator), the body has no such arm and names nothing absent. No
language construct tests for a tier: the selection is the toolchain building the prelude a unit
is given, as it already omits the `alloc` root for that unit (Stdlib §1). The arm remains prelude
code over `typeinfo`, not a compiler-internal comparison. Whether a unit without the alloc tier
may use, and so compare, a type from another unit whose layout reaches an alloc-tier type — where
its body would have no arm to meet it — is open, spec#101.

A comparison site resolves over its **operand pair**, not over a name (Memory §4.5, MEM-10): it is
**well-formed at the site** when a comparison relation is **declared** for that pair — or when the pair is
the compiler-known **pointer↔integer** pair and the site sits inside an `unchecked` grant, where the
compiler-known operator relation of Memory §4.5 **stands in for a declaration**: no author-declared `eq`
is needed there, and none is possible, since `eq`'s parameters are the author's own types. **What such a
declaration's body must spell** is its own crossing, not the operator again: writing `a == b` inside
`eq(in a : ptr(T), in b : usize)` re-enters this same pair — `==` is backed by `eq`, so the occurrence
resolves back into the overload set and the body recurses — so the body converts inside its own grant,
`bitcast(usize, a) == b`, which is a same-type `usize × usize` pair, legal there and terminating. Same-type pairs
take the structural default below. A **heterogeneous** pair of the author's own types is declared when the author provides a
concrete `eq(in a : A, in b : B) -> bool` (likewise `lt`) — **structural** in exactly the sense of every
other protocol in this appendix (§2: satisfied by *providing* the operation, not by naming an interface),
and **additive** (FND-6): nothing that resolves today stops resolving. The one pair no declaration can make
**well-formed at the site** in checked code is **pointer↔integer**: the grant attaches to the operand types at the site
whatever relation exists (Memory §4.5). A relation over that pair may be **declared**, even by a body whose
comparison sits inside its own `unchecked { … }`, and the site still needs its own enclosing grant — the
requirement is a property of the operand types at the site, not of where a function body places a block. So
`eq(in a : ptr(T), in b : usize)` never makes `p == 0` legal in checked code; inside a grant both are
**legal**, and what is hardware-defined there is the fabricated address the operand holds (Memory §1.4),
never the comparison, which is determined by the two `usize` values it is given (Memory §4.5).

The **default** is a single **generic** prelude function — `eq := fn(T : type, in a : T,
in b : T) -> bool` (likewise `lt` / `hash`), with the comptime type parameter `T` **inferred
from the operands** (TYP-1/CT-2; Comptime §5.4 shows the struct arm of the body; the view arm
and the owning-container arm above take a slice, `str`, `Vec(T)`, `String` or — for `eq` —
`HashMap(K, V)` before it) — so `a == b` applies it without
naming `T`. (The conformance shape above is that generic instantiated at one `T`; there is
no implicit-type-parameter form — every generic names `T : type`, Functions §1.4.) A type
**overrides** the structural default by defining its own **concrete** `eq` / `lt` / `hash`
for itself (e.g. `eq := fn(in a : Money, in b : Money) -> bool { … }`): overload resolution
(FN-7) prefers the **more specific** concrete definition over the generic default at a call
on that type. The module-level `eq` joins the prelude's `eq` overload set rather than shadowing
it, so `==` on every other type still reaches the default (Declarations §6.1; FN-15).
Derivation is **comptime + monomorphized** → zero-cost and fully erased (I2/I7), no RTTI;
satisfaction is structural (`resolves(eq, …)`, …), not by name. The v1 derived core is
`eq` / `lt` / `hash`, and the prelude ships the **v1 `Ord` consumers** over it:

- **`min`** / **`max`** — `min(in a : T, in b : T) -> T` / `max(…) -> T` (base); a tie
  returns the **first** argument.
- **`clamp`** — `clamp(in x : T, in lo : T, in hi : T) -> T` (base); requires `lo <= hi`.
  That check is an operand-domain check like division by zero, not program logic: it is made
  under `comptime if verify.checked` and a violation (`lt(hi, lo)`) fails through **`trap()`**
  (§4.1; CG-13), never `panic`. The result is `lo` if `lt(x, lo)`, else `hi` if `lt(hi, x)`,
  else `x` — so inside `unchecked`, where the check is dropped, a `lo > hi` call still has
  this one defined result.
- in-place **`sort`** on a mutable slice `[mut T]` (§3.5).

Broader structural derives (`clone`, a three-way total-order `compare`, a streaming
`Hasher`, serialization) build the **same** way and are **additive** (FND-6).

#### 2.7 `Writer` — a byte sink (output)

A type is a **writer** if it provides:

```
write(in out self, in bytes : [u8]) -> Result(usize, E)   # bytes accepted, or the writer's own failure
```

returning the number of bytes consumed (a **short write is legal** — the caller loops) or a failure
of the writer's **own error type `E`**. Per tier discipline (Stdlib §1), `E` is the implementer's
error, of the **writer's tier or below** — there is **no** protocol-fixed error type (a fixed
std-tier `IoError` here would be a tier inversion for a lower-tier sink, STD-2): the std byte streams
`stdout` / `stderr` and `File` (§7, std) fail with the std-tier **`IoError`**, while an **in-memory
buffer** (`String`, alloc) fails with the base-tier **`AllocError`** (§5.1) — its only
real failure is exhausting its allocator (`OutOfMemory`). A `Writer` is the **sink** output composes
against: formatting, serialization, and logging target *any* writer rather than a fixed stream, and
compose **generically over `E`**. `?`-propagation works because the result is `Tryable` (§2.2) for
every `E`; the structural predicate is "`write` returns `Result(usize, _)`".

The v1 commitment is the **protocol shape** plus a **minimal, alloc-free rendering layer**: the
std renders a **scalar** to its textual bytes and writes them to any `Writer` (or into a
caller-provided `[mut u8]` buffer, returning the byte count) — an **integer** in **base-10** (a
leading `-` for a negative two's-complement value, minimal digits, `0` for zero), a **`bool`** as
`true`/`false`, a **`char`** as its UTF-8 bytes. Output **composes by sequential writes** (write
the label, then the value, then a newline) — no allocation and no format string, so it works on a
freestanding target. This is the layer that lets a program print a **computed** value (TOOL-5 note:
distinct from a compile-time-known string, which is just a literal).

**The `{}` template is v1** (STD-1), over that layer, through the comptime-variadic of Functions
§7.1 (itself v1):
- **`format(w, "…", args…)`** with a **comptime-checked** template — writes to any `Writer` `w`.
  It is **base tier**, injected unqualified with the base prelude: it neither allocates nor reaches
  the OS, the two things that place an item in the alloc or std tier (Stdlib §1), and it rides the
  alloc-free layer above, so it exists on a freestanding target too (STD-1).
  Its template is the argument of its **first fixed parameter of type `str`** (the trigger of
  Functions §7.1; the writer `w` before it is not a `str`). The template is a **comptime string literal**, or a
  forwarded template parameter that counts as one (Functions §7.1; FN-18):
  `{}` is a **hole** (filled, in order, by the trailing arguments, each rendered by the v1 hole
  set below); `{{` and `}}` are **escapes** for a literal `{` and `}`; a lone `{` or
  `}` is a **comptime error**. The number of `{}` holes **MUST equal** the argument count — a
  mismatch is a comptime error (never a silently empty hole or a dropped argument). Any other non-literal
  template is never split: a non-literal in the template's place is rendered as one fragment
  and the call stays valid (Functions §7.1, FN-13).

  **The v1 hole set (STD-7).** An argument — and a non-literal `str` in the template's place —
  renders by its type: an **integer** type (`uN` / `iN`, `usize` / `isize`, `uint(N)`; Type
  System §3, §7 — `bitsN` is not one, §2) in base-10 by the scalar layer above; a **`bool`** as
  `true` / `false`; a **`char`** as its UTF-8 bytes; a **`str`** as its bytes, unchanged; a
  **float** type as the **shortest** decimal that reads back to the same value (its exact text —
  notation, a tie among shortest candidates, an integral value, `NaN` / `Infinity` / `-0.0` — is
  open, spec#75). An argument of **any other type** — a struct, an enum, a slice, a pointer,
  `String` — is a **comptime error** at that argument; the additive `Display` protocol below is
  what widens this set. Whether a user brand or `@require` type over one of the types above
  (Type System §5.4, §8.1) is in the set is open, spec#99.

  **Result and failure (STD-7).** `format(w, t, args…)` returns **`Result(usize, E)`**, `E`
  being `w`'s own write error (above). The call renders the fragments in order — the template's
  literal segments and the rendered arguments, or for a non-literal template the fragment and
  then the arguments (Functions §7.1) — and writes **each fragment completely**: after a short
  write it calls `w.write` again with the unconsumed remainder, until none remains (a writer
  that keeps returning `Ok(0)` keeps being called). Which `write` calls carry the fragments —
  whether an empty fragment makes a call, and whether fragments may be joined into one call —
  is open, spec#100. It **stops at the first failed write** and returns that `Err` unchanged,
  writing nothing after it; when every write succeeds it returns `Ok(n)`, `n` the total number
  of bytes written. The failure is a value the caller sees: it handles it, propagates it with
  `?` (§2.2), or, when `E` is not owning, lets it be discarded as a non-final statement of a block
  (Grammar §3.1); a result over an owning `E` is consumed like any owning value (Memory §5.9). As the final
  element of the body of a function with no result the call is a value-expression, so that
  body is ill-formed (Functions §3.3): the result is discarded there explicitly
  (`_ := format(w, "…")`, Grammar §3.1) or bound. A writer returning `Ok(k)` beyond the slice it
  was given, and a total past `usize`, are open (spec#82). The hole set is `format`'s: the
  template trigger of Functions §7.1 itself restricts no argument type;
- **`print("…", args…)`** is **`format` to standard output that returns no value**:
  `print(t, args…)` writes what `format(stdout, t, args…)` writes (the std stream of §7;
  `args…` is meta-notation for the pack's elements; a program forwards a pack by its name,
  `format(stdout, t, args)`, Functions §7.1, FN-18), with the same template
  rules — its first fixed parameter is the `str` template — the same hole set, and the same
  writes in the same order. It has **no result** (Functions §3.5), so it is a statement
  anywhere a call is, the final element of a procedure body included:
  `main := fn() { print("hello\n") }` is well-formed. **Where `format(stdout, …)` would return
  `Err`, `print` fails through `trap()`** (§4.1; CG-13) at that write, in **every** verification
  mode: there is no value to return the failure in, so `unchecked` does not drop it, as for
  `@alloc` exhaustion (§5.2.1). The bytes written before the failed write stay written.
  The **fallible form is `format(stdout, t, args…)` itself**, which returns
  `Result(usize, IoError)` and stops at the first failed write (above); there is no separate
  fallible `print` (STD-7). It is **hosted only**: it is a
  **std-tier** facility (§7), so it does not exist under `freestanding` (Stdlib §1).

The other conveniences over this shape are **additive** (FND-6), each gated on a capability the
minimal layer does not need — adding them changes neither the protocol shape nor the minimal layer:
- **`write_all`** (loop until the whole slice is consumed) — rides the shape directly;
- a **`Display`** protocol + a **structural derive** rendering an aggregate field-by-field — needs
  **`typeinfo`** field introspection (Comptime §5);
- **`format(…) -> String`** (rendering into a returned growable string instead of a sink) — needs
  the **`alloc` tier** (§6).

---

### 3. Base-tier types

**Checked prelude operations and `unchecked` (CG-13, CT-11).** The checked operators and
conversions of the **built-in** numeric interpretations — `+` `-` `*` (overflow), `/` `%`
(division by zero, `MIN / -1`; `%` exists over the integer interpretations only, Concurrency §7.8, OP-11),
narrowing conversions, array/slice indexing and
sub-slicing bounds, a `str` index's bounds (which include its code-point boundary, §3.6) — are
guarded by the **compiler at the operation site** (Concurrency
§6.1); their prelude operator bodies carry **no** guard. So `unchecked (a + b)` **wraps**
and `unchecked xs[i]` **skips the bounds check** because the compiler drops the family
inside the scope (Concurrency §6.2 / CG-7), not because the operator body observes the
mode. The prelude's **library-defined** checked operations — `uint(N)` arithmetic (Type
System §7), `char(n)`'s code-point check (§3.2), a container's own bounds check — are
**mode-polymorphic** library functions (Type System §4.5 / CT-11): the check sits in
`comptime if verify.checked { … }`, comptime-present in a checked context and
comptime-absent inside `unchecked`. This is a **convention of the prelude**, relied on by
users: a checked operation from the prelude responds to `unchecked` (the every-mode traps — `@alloc`
exhaustion, §5.2.1, the release of a `Vec` of an owning `T` or of a `HashMap` with an owning `K`
or `V`, §6, a failed write of `print`,
§2.7, and the growth of `push` / `push_str` / `HashMap`'s `insert` and `replace` on allocation
failure, §6 — are not checked
operations in this sense). A library check that
mirrors a member of the built-in family fails through **`trap()`** (§4.1), never `panic`:
a library-defined numeric type's overflow or division/remainder by zero, `char(n)`'s
conversion check, and a container's bounds check — `Vec` indexing (§6), the arena's `get`
(§5.2.1) — so `xs[10]` fails identically for an array, a slice
and a `Vec` (Stdlib §4.1; CG-13). `panic` stays for ordinary library logic: an explicit
`assert`, `unwrap` on `None` / `Err` (§3.3, §3.4). A
*user-defined* function is **mode-opaque** unless it itself reads `verify.checked` — a
caller's `unchecked` does not reach into it (CG-7); a library that wants its own checked
operation to be `unchecked`-responsive opts in the same way the prelude does (`comptime
if verify.checked { … }`).

#### 3.1 `bool` (base)

The two-valued type (`false` = 0, `true` = 1; Type System §7) — a prelude **brand**
over `bits8` (`bool := brand(bits8)`, TYP-2/TYP-4; the kernel carries no built-in two-valued
type). Result of comparisons; operand of `and`/`or`/`not` (Control Flow §8). Satisfies
`Truthy`. Does **not** arithmetically interconvert with integers implicitly. As a brand that
marks a scalar interpretation, its `typeinfo` reifies as `Scalar{bits = 8, kind = Bool, owning = false}` (§4.1,
not a `Brand`), on which a structural derive dispatches by `kind` (e.g. `fmt` renders `true`/`false`).

`bool` is **outside the numeric conversion lattice** (Type System §4.2), so no
bool↔integer transition is a *lattice* `T(value)` conversion and none is **implicit**.
Such a conversion is instead a **library conversion-constructor** (`@convert`, Type
System §4.6) — always explicit, the library author fixing its meaning (the old
ambiguity is thus resolved *by choice*, not by the language):

- **Truth value from a number:** the canonical, allocation-free spelling stays the
  comparison `n != 0` (which yields `bool`). A library *may* expose an explicit
  `@convert` to `bool`, but it must commit to one meaning — a *checked narrow* (`5 ∉
  {0,1} ⇒ trap`) or a *truthiness fold* (`5 != 0`) — and a `bool(n)` site at which
  more than one in-scope `@convert` to `bool` accepts the operand is an ambiguity error
  (Type System §4.6; TYP-19); `n != 0` stays the recommended idiom.
- **Integer from a bool:** the direct spelling stays `if b { 1 } else { 0 }`. Since
  `b` is unambiguously `0`/`1`, a library may also expose `@convert`s such as `u64(b)`;
  the base tier ships the **idiom**, not the conversions — the language no longer
  forbids them (TYP-6), it leaves the choice to the library.

#### 3.2 `char` (base)

A Unicode code point — a prelude **brand** over `u32` (`char := brand(u32)`, TYP-2/TYP-4;
the kernel carries no built-in code-point type). Conversions to/from `u32` are explicit
(`u32(c)` — the zero-cost brand/numeric crossing; `char(n)` — a **library conversion-
constructor** (`@convert`, §4.6) whose code-point validity check (≤ 0x10FFFF, not a
surrogate; I11) is library code, dropped under `unchecked` per the verification mode
(CT-11), that fails through `trap()` like the built-in narrowing guard (§4.1)). `char` is **not** a byte. As a brand that marks a scalar interpretation, its `typeinfo`
reifies as `Scalar{bits = 32, kind = Char, owning = false}` (§4.1, not a `Brand`), on which a structural derive
dispatches by `kind` (e.g. `fmt` renders it UTF-8).

Classification predicates (curated v1 — the **ASCII** tests a lexer/parser needs; each
reads the code point via `u32(c)` and tests an ASCII range):

```
is_digit(in c : char) -> bool         # '0'–'9'
is_alpha(in c : char) -> bool         # 'a'–'z' or 'A'–'Z'
is_alnum(in c : char) -> bool         # is_alpha or is_digit
is_whitespace(in c : char) -> bool    # space, tab, newline, CR, VT, FF
is_hex_digit(in c : char) -> bool     # '0'–'9', 'a'–'f', or 'A'–'F'
to_lower(in c : char) -> char         # ASCII 'A'–'Z' → 'a'–'z'; other code points unchanged
to_upper(in c : char) -> char         # ASCII 'a'–'z' → 'A'–'Z'; other code points unchanged
hex_value(in c : char) -> Option(u32) # '0'–'9'/'a'–'f'/'A'–'F' → 0–15, else None
```

These are ordinary base-tier library functions, not intrinsics. **Unicode-general**
classification (the full property tables) is **additive** (FND-6) — deliberately not in
v1: ASCII covers the v1 compiler's own source text.

#### 3.3 `Option(T)` (base)

```alatyr
Option := fn(T : type) -> type { enum { None, Some(T) } }      # niche-optimized where T provides one (Type System §7)
```

Operations (curated v1): `Some(v)` / `None` constructors; `is_some` / `is_none`;
`unwrap(in self) -> T` (a `None` is a **defined-failure** `panic`, §4, never UB);
`unwrap_or(in self, in default : T) -> T`; `map` / `and_then` (monomorphized);
`get(in self) -> Option(ptr(T))` for in-place access. **Satisfies `Tryable`**
(success = `Some`, failure = `None`); `x?` on an `Option` requires the function's `out`
to be `Option`-compatible (Functions §3).

#### 3.4 `Result(T, E)` (base)

```alatyr
Result := fn(T : type, E : type) -> type { enum { Ok(T), Err(E) } }
```

Operations (curated v1): `Ok(v)` / `Err(e)`; `is_ok` / `is_err`; `unwrap` (an `Err` →
`panic`, §4) / `unwrap_or`; `map` / `map_err` / `and_then`; `ok(in self) -> Option(T)`.
**Satisfies `Tryable`** (success = `Ok`, failure = `Err`); a mismatched `Err` at a `?` site is converted
by a **declared** conversion `OutErr(e)` (§2.2).

#### 3.5 Slice `[T]` (base)

A **pointer + length** pair over a contiguous run of `T` (Type System §7; the layout is
that library pair, not a primitive).

```alatyr
Slice := fn(T : type) -> type { struct { ptr : ptr(T), len : usize } }   # spelled [T]
```

Operations (curated v1): `len(in self) -> usize`; indexing `self[i]` (**bounds-checked**;
out-of-range traps, I11 — the index operator's **compiler-emitted** built-in read for a
slice/array, OP-3 / Type System §4.5); sub-slicing `self[a..b]` (bounds-checked; the
built-in `index_range`) — the index and each bound are of any unsigned integer type, a signed one
ill-formed (Type System §6.4; OP-12); `first` / `last`
→ `Option(...)`; `iter` (satisfies `Iterator`, §2.4, yielding `ptr` or value per
mutability); on a **mutable** slice `[mut T]`, in-place `sort()` — by `Ord` (`lt`, §2.6),
**O(n log n) worst-case**, **not guaranteed stable**, with **no allocation** (an
introsort-class algorithm; a quadratic worst case is **non-conforming**, and the bound is
worst-case so it holds on adversarial input — available under `no_alloc`). (A
**stable** sort and `sort_by` / key-comparator variants are **additive**, FND-6.) A mutable
slice is `[mut T]` (element mutability via the pointer, Memory §4.1).

**Comparison over `[T]` is by content** (STD-4; the view arm of §2.6): `a == b` holds when
the lengths are equal and every pair of elements at the same index is equal by `T`'s own
`eq`; `<` is the **lexicographic** order by `T`'s `lt` (the first unequal pair decides; a
proper prefix is less) — precisely, `a < b` when at the first index `i` where
`eq(a[i], b[i])` fails, `lt(a[i], b[i])` holds; or, when no such index exists below the
shorter length, when `a` is the shorter. Each pair goes through `T`'s `eq` / `lt`, never a
bytewise compare of the two runs, which would be wrong for a float element (`NaN`, `-0.0`) or a padded one. The
pointer and the length are the *representation*: comparing them would make equality depend
on where a value happens to live, so the derive does not descend into the pair. The cost is
**O(n)** in the shorter length, stated here because the operator hides it. `hash` over `[T]`
folds the element hashes in order, so equal contents hash alike. Two empty slices are equal.
A caller who wants identity compares `a.ptr == b.ptr` (and the lengths) explicitly — a
pointer comparison, legal in checked code (Memory §4.5).

#### 3.6 `str` (base)

A slice of **UTF-8 bytes** (`[u8]`) with the **validated-UTF-8 invariant** (Type System
§7; Grammar §2.4). Every slice operation of §3.5 and the pair's fields `.ptr` / `.len` apply
to a `str` as to that `[u8]` (TYP-21), so `len` / `.len` counts **bytes**, as for any `[u8]`, and
`.ptr` is a `ptr(u8)`; where this section gives a `str` its own rule, that rule stands (the scalar
index below). The range index `s[a..b]` is not defined by this: its result type and its checks stay
open (spec#78). Length is also reported with **explicit units**
(byte ≠ code point is named, not hidden):

```
byte_len(in self) -> usize             # O(1)
codepoint_count(in self) -> usize      # O(n)
chars(in self) -> CharIter             # iterate code points (Iterator, §2.4)
bytes(in self) -> [u8]                 # the underlying bytes
str_at(in p : ptr(u8), in n : usize) -> str   # raw view: the `n` bytes at `p` (raw inverse of `bytes`; a call requires `unchecked`)
```

Indexing by **byte** offset, `s[i] : u8`, is the **built-in slice read** over the `str`'s
bytes plus a **code-point-boundary check** (OP-9); its index is of any unsigned integer type, a
signed one ill-formed, as for every built-in index (Type System §6.4; OP-12). Its bounds guard requires `i < s.byte_len()`
**and** that byte `i` begin a code point — it is not a UTF-8 continuation byte, `(b & 0xC0) !=
0x80` — so an out-of-range or mid-code-point index traps (I11). The boundary condition is part
of that one bounds guard, the compiler's, emitted at the operation site like any built-in
index's (Concurrency §6.1; CG-13), so `unchecked s[i]` drops it whole, and at comptime its
failure is a diagnostic (Comptime §2.6). Like a `[u8]` element, `s[i]` is a **place** (Memory
§1.6), read-only because its bytes are `[u8]`, not `[mut u8]` (Memory §4.4): `ptr(s[0])` is well-formed and yields a
`ptr(u8)`, and a store `s[i] = b` is ill-formed.
A growable string is `String` (alloc tier, §6).

**Comparison over `str` is by content** (STD-4): it is §3.5's rule at `T = u8` — `a == b`
holds when the two have equal byte length and equal bytes, `<` is the lexicographic order over
those bytes, and `hash` folds them. Two distinct views of the same bytes — a literal and a
computed `str`, say — are `==` while their `ptr`s differ. The cost is **O(n)**, stated here
because the operator hides it. A caller who wants the views compared compares
`bytes(a).ptr` (and the lengths), as for `[T]`.

`str_at(p, n)` is the **raw inverse of `bytes`**: it pairs a byte pointer with a length as a
`str` view (`ptr(u8) → [u8] → str`) in one step, so a scanner walking a byte buffer (a lexer
reading `base + off`, a byte offset on a `ptr(u8)`, Memory §4.5) names a lexeme without building
the slice by hand. Its address is a `ptr(u8)`; an integer address is first made one with
`bitcast(ptr(u8), a)` (Memory §4.5; STD-14). It is a **raw operation: a call to it requires an enclosing
`unchecked`** (`unchecked expr` or `unchecked { … }`, CG-7) and is ill-formed in checked code and
under `no_unchecked` — the caller vouches that the `n` bytes at `p` are valid UTF-8 and outlive the
view (the view aliases the storage, no copy), facts nothing in the call can check, so in checked
code it would read memory nothing vouches for and admit bytes that are not UTF-8 as a `str` (I11).
A call reads `s := unchecked str_at(base + off, len)` with `base : ptr(u8)`. A view that breaks either fact has **hardware-defined**
behavior when read, never UB (I11). The function's body builds the view once; it does not
make its call checked — `unchecked` is non-transitive (CG-7), so the obligation stays with the
caller.

#### 3.7 `Never` (base)

The **bottom type** (the named divergence type fixed by CF-7): it has **no value**, so an
expression of type `Never` cannot produce one — it only **diverges**. It is the result
type of `panic` / `exit` (§4.2), of `trap` (§4.1), and of any function that never returns, **including an
`@extern` one** (`abort := @extern fn() -> Never`) — so no separate `@noreturn`
attribute is needed (OP-1: nothing expressible by `-> Never` is re-introduced). A
`Never` result is a **terminator** for flow analysis (definite-assignment and
block-value rules treat code after it as unreachable, Control Flow §9; Grammar §3.1).
`Never` is **not** `Option`/`Result`'s failure type — it is the type of *no result at
all*.

---

### 4. Built-in catalog

Built-ins are **prelude identifiers** (no `@`, not keywords; Stdlib §3) — flat
singletons (pointer ops `ptr` / `deref`, layout word-functions `T.size()` / `T.align()`),
or members of the prelude modules `atomic` / `volatile` reached by `::`. There is **no**
`mem` module: addressing/layout are flat word-functions, and the addressing operand `at`
lives on the arch surface (Assembly §4). Two kinds.

#### 4.1 Compiler intrinsics (cannot be written in the language)

| Built-in | Signature (UFCS receiver where applicable) | Contract |
|----------|--------------------------------------------|----------|
| `typeinfo`  | `typeinfo(comptime T : type) -> TypeInfo`            | comptime type introspection; no RTTI (Comptime §5) |
| `bitcast`   | `bitcast(comptime T : type, in v : U) -> T`          | reinterpret bits; **equal width** required (Type System §4.4); in **either direction** a raw operation, `unchecked` only (Memory §4.5) — to a pointer type it fabricates a pointer from an integer, from a pointer type it reads the address out as an integer |
| `size`   | `T.size() -> usize` (prefix `size(comptime T : type)`) | size in bytes; compiler-folded over the machine model (Memory §4.3) |
| `align`  | `T.align() -> usize` (prefix `align(comptime T : type)`) | alignment in bytes; compiler-folded (layout = machine model, I6) |
| `ptr`   | `ptr(place) -> ptr([mut] T)`                 | take an address (Memory §4.3); on a *type* `ptr(T)` / `ptr(mut T)` it is the pointer **type** (`mut` on the pointee), on a *place* its address — UFCS `place.ptr()` |
| `deref`    | `deref(in p : ptr([mut] T)) -> T`               | load, or a **place** when assigned (UFCS `p.deref()`); the place's write permission follows `p`'s pointee mutability — `ptr(mut T)` is assignable, `ptr(T)` read-only (Memory §4.3/§4.4) |
| `resolves`  | `resolves(callee, comptime args) -> bool`            | does this call type-resolve? (comptime; Comptime §6.1) |
| `compiles`  | `compiles(comptime expr) -> bool`                    | does `expr` typecheck? (not evaluated) |
| `embed`     | `embed(comptime path : str) -> [u8; N]`              | reproducible file embed → byte array (Comptime §2.4) |
| `forget`    | `forget(in v : T)`                                    | discharge linearity without release (Memory §5.9) |
| `typeof`    | `typeof(in v : T) -> type`                            | comptime: the **static type** of `v` as a `type` value (no RTTI; distinct from `typeinfo`, which is introspection *data*) |
| `trap`      | `trap() -> Never`                                     | the language's **direct inline trap**: emits exactly the per-arch checked-failure instruction (per-arch appendix §2) — the **same** instruction as a failed built-in checked guard (CG-13); no message, no hook, no OS exit, no unwinding; identical in every context (hosted, `freestanding`, bare); **not** admitted under `no_abstractions` (Assembly §1.1 — write the instruction itself). The failure a library-defined numeric type uses for a check that mirrors the built-in family (Stdlib §4.1) |

(The per-arch **instruction** intrinsics are also compiler intrinsics, but belong to the
Assembly per-domain family of §4.3, and the `atomic` / `volatile` operations, `fence` and
`fma` are enumerated with their family in §4.4 — none is relisted here, so the partition
stays exact.)

`typeinfo`'s result type **`TypeInfo`** is a base-prelude type — a comptime-only tagged
enum (no RTTI is emitted; Comptime §5.1/§5.2):

```alatyr
TypeInfo := enum {
  Scalar  ( struct { bits : usize, kind : ScalarKind, owning : bool } )     # width + numeric interpretation
  Struct  ( struct { fields : [Field], owning : bool } )
  Enum    ( struct { variants : [Variant], owning : bool } )
  Union   ( struct { variants : [Variant], owning : bool } )                # raw members use Variant.payload; no active-member RTTI/tag (TYP-11)
  Array   ( struct { elem : type, n : usize, owning : bool } )
  Pointer ( struct { pointee : type, mutable : bool, owning : bool } )      # ptr(T) / ptr(mut T)
  Function( struct { params : [Param], results : [Param], owning : bool } ) # by direction (Functions §3)
  Brand   ( struct { underlying : type, marker : str, owning : bool } )     # nominal brand (Type System §5.4); marker = the brand's name
  Str     ( struct { owning : bool } )                                      # the `str` validated-UTF-8 byte view (§3.6) — an opaque base type, no introspectable structure
}
Field   := struct { name : str, type : type, offset : usize, mutable : bool }
ScalarKind := enum { Bits, Uint, Int, Float, Bool, Char }   # a scalar leaf's numeric interpretation
Variant := struct { name : str, payload : Option(type) }   # the variant's whole payload as one type: `None` for a unit variant, the component type for one positional component, the **tuple** of component types for several positional ones (`Add(Expr, Expr)` → `Some((Expr, Expr))`), the **anonymous struct** of the fields for named components (`Bare(arch : Arch, env : Env = Env.none)` → `Some(struct { arch : Arch, env : Env = Env.none })`; TYP-18) — bound whole by the comptime variant pattern `T.(v)(p)` (CT-9; Comptime §5.5)
Param   := struct { name : str, type : type, dir : ParamDir }
ParamDir := enum { dir_in, dir_out, dir_in_out }   # the parameter directions (Functions §3)
```

(`ParamDir`'s variants are spelled `dir_in`/`dir_out`/`dir_in_out` rather than
`in`/`out`/`in_out` because the lowercase `in`/`out` are keywords (SYN-2) — a bare `in`
variant would collide with the keyword.)

**How a brand reifies (TYP-2/TYP-4/CT-6).** A brand whose name marks a **scalar interpretation** —
the prelude `uN`/`iN`/`fN`/`usize`/`isize`/`bool`/`char` — reifies as `Scalar{bits, kind}`, its
`kind` naming the interpretation (`Uint`/`Int`/`Float`/`Bool`/`Char`); the compiler keeps no
per-brand knowledge beyond that kind. A **user** nominal brand (`Meters := brand(u64)`, TYP-4)
reifies as `Brand{underlying, marker}`, `marker` the brand's name as a **`str`** — on which a
library consumer dispatches (`m == "Meters"`) or recurses on `underlying`. (So `typeinfo(bool)`
is `Scalar{bits = 8, kind = Bool, owning = false}`, not a `Brand`; `typeinfo(Meters)` is
`Brand{underlying = u64, marker = "Meters", owning = false}`.) `marker` is a `str`, never a `type` — a derive matches it against a string
literal.

**Whether a type is owning (STD-12).** Every case carries `owning : bool`, `true` exactly when `T` is
owning by Memory §5.9 — declared `@owning`, or owning by contagion — and `false` otherwise. The
compiler fills it from the classification its linearity checker makes, per instantiation, so
`typeinfo(T).owning` is a comptime `bool` and `comptime if typeinfo(T).owning { … }` emits nothing
for the arm not taken (I2). It is the predicate a collection's own code reads to treat an owning
element differently: the prelude's `Vec(T)` guards its release check with it (§6), and an author's
collection can do the same. (With §6's `Fd := @owning struct { fd : i32 }`, `typeinfo(Fd).owning`
and `typeinfo(Vec(u8)).owning` are `true`; `typeinfo(u8).owning` and `typeinfo(ptr(Fd)).owning` are
`false`, a pointer never being owning.)

A `TypeInfo` value is inspected by ordinary comptime code (`match`, iteration); size and
alignment are derivable from it (and also via `T.size()`/`T.align()`). It is fully erased
before runtime (I7). Exposing user **comptime annotations** on a field — for library
derives such as serialization renames — is **additive** (FND-6; CT-6): v1 `Field` carries
exactly `{ name, type, offset, mutable }`.

#### 4.2 Ordinary prelude functions

| Built-in | Signature | Contract |
|----------|-----------|----------|
| `panic`  | `panic(in msg : str) -> Never` | defined failure (never UB); no unwinding; hosted = stderr + exit, freestanding = hook or trap (Stdlib §4) |
| `exit`   | `exit(in code : usize) -> Never` | hosted = OS exit; freestanding = trap/hook (Stdlib §4); code per §100 (the chapter governs the appendix) |
| `assert` | `assert(in cond : bool)`        | runtime → `panic` when false; in a comptime context → **compile error** (Stdlib §4.3); always emitted at runtime |
| `get`    | `get(in a : ptr(Arena), in h : Handle(T)) -> scoped ptr(mut T)` | region-handle access: bounds-checks `h` against `a` under `comptime if verify.checked` (out-of-range → `trap()`, §4.1, never `panic`; CG-13); borrows the arena, does not consume it; the result is a **`scoped` second-class return** (Memory §5.3.1), **transient** in checked code (used within its full expression, never named) — the escape checker's generic rule, **no** built-in arena contract, **no** lifetime variable. An ordinary prelude function, not a compiler intrinsic (MEM-3). §5.2.1; Memory §5.4 |

`panic` and `exit` — and the intrinsic `trap` (§4.1) — **diverge**: their result type is **`Never`** (§3.7), the bottom
type, which has no value — so control does not return and a call is a **terminator** for
flow analysis (like `return`; definite-assignment and block-value rules treat the
following code as unreachable, Control Flow §9; Grammar §3.1). (`Never` is the named
divergence type fixed by CF-7; an `@extern` function that never returns is declared
`-> Never`, so no `@noreturn` attribute is needed — §3.7.)

`assert` has **no result type** (no `->`): it is a **statement-level effector** — a
`bool`-guarded `panic`, run for effect — so, unlike `panic`/`exit`, it is **not** `-> Never`
(on a true condition control falls through and continues). It does **not** yield a value and
**may not appear in value position** (there is no unit type to produce; Types §6); a call is an
ordinary statement. On a false condition it diverges through `panic` (a `Never` terminator);
when `cond` is a comptime-known constant the check folds (a comptime-false `assert` is a
compile error, §4.3).

#### 4.3 Per-domain built-ins (defined in their feature chapters)

The **full built-in catalog** (Stdlib §6) is the core built-ins above **plus** the
per-domain families whose contracts are **normative in their feature chapters** — they
are listed here for completeness, not redefined (the Concurrency families' names and
signatures are the one enumeration held here, §4.4):

- **Assembly** (Assembly §4, §7): `asm(template : str, operands…)` (raw GAS escape,
  requires an `unchecked` grant) and `at(base=, index=, scale=, disp=, offset=)` (the
  addressing operand on the **arch surface** — in scope for the chosen target, qualified
  `<arch>::at(…)` outside an arch gate); the per-arch **instruction** intrinsics and
  **operand decorators** (per-arch appendix).
- **Concurrency, overflow and float** (Concurrency §2–§4, §6.3, §7.3, §7.7): the
  `atomic` module, `fence`, the `volatile` module, the overflow policy families, `fma` and
  `saturating_convert`. Their **semantics** are normative in the Concurrency chapter; their
  **enumerated v1 names and signatures** are §4.4 below — the data, as for any family.
- **Functions** (Functions §1.6; FN-11): **`dyn_over(ptr([mut] store)) -> dyn fn(…) -> R`** —
  erases a static closure held in a named place into the `{code, env}` fat pair.
- **Bit shift / rotate** (Types §2.2, §3.2; OP-6): the **named** operation-functions
  `shl` / `shr` / `rotl` / `rotr`, each `op(in v : T, in n : usize) -> T` for `T` a
  `bitsN`/`uN`/`iN` — call/UFCS form (no glyph). `shr` selects logical (`uN`/`bitsN`) vs
  arithmetic (`iN`) by the operand's interpretation; an over-width shift (`n ≥ N`) traps
  (Concurrency §6, I11), rotation is total (count `mod N`). The glyph operators
  `+ - * / % & | ^ ~` and the comparisons stay covered by Types §4.5/§5.3 (not relisted);
  of the built-in interpretations, `%` is over the integer ones only, and with an `f32` /
  `f64` operand is ill-formed (Concurrency §7.8, OP-11).

So the catalog is **partitioned**, not duplicated: §4.1/§4.2 here are normative; the
families above are normative in the cited chapters, and §4.4 enumerates the names and
signatures of the Concurrency-chapter families; together they are the complete v1
built-in set.

#### 4.4 Concurrency, overflow and float built-ins (the enumerated v1 set)

The meaning of each operation is the Concurrency chapter's (cited per group); this
section fixes **which** operations exist, their **names**, and their **signatures**. A
name not listed here is not part of v1 (additive, FND-6). All are base-tier.

**Atomics** (Concurrency §2) — compiler intrinsics in the prelude module `atomic`
(qualified UFCS `p.atomic::load(ord)`). `T` is an **atomic-capable type**: an integer
type — an interpretation `uN` / `iN` (with `usize` / `isize`) or the multiword `uint(N)`
(so `u128`) — a pointer type `ptr(U)` / `ptr(mut U)`, or an optional pointer
`Option(ptr(U))` / `Option(ptr(mut U))`, whose width `T.size() × 8` is an atomic-capable
width of the selected target's features (per-arch appendix §2, atomic-widths); any other
`T`, or an unavailable width, is a compile error. The optional pointer has exactly the
pointer's representation — `None` is the all-zero niche (Memory §4.2, Type System §6.2) —
so it is the same atomic access, and a lock-free structure tests "no node" by `match`, not
by a raw `ptr == 0`. `I` is an atomic-capable **integer** type (neither kind of pointer
has atomic arithmetic). Every `ord` is
`comptime`; its legal values per operation are Concurrency §2.

```
atomic::load(in p : ptr(mut T), comptime ord : Ordering) -> T
atomic::store(in p : ptr(mut T), in v : T, comptime ord : Ordering)
atomic::swap(in p : ptr(mut T), in v : T, comptime ord : Ordering) -> T            # the old value
atomic::cas_strong(in p : ptr(mut T), in expected : T, in new : T,
                   comptime ok_ord : Ordering, comptime fail_ord : Ordering) -> (T, bool)
atomic::cas_weak(in p : ptr(mut T), in expected : T, in new : T,
                 comptime ok_ord : Ordering, comptime fail_ord : Ordering) -> (T, bool)
atomic::fetch_add(in p : ptr(mut I), in v : I, comptime ord : Ordering) -> I       # the old value
atomic::fetch_sub(in p : ptr(mut I), in v : I, comptime ord : Ordering) -> I
atomic::fetch_and(in p : ptr(mut I), in v : I, comptime ord : Ordering) -> I
atomic::fetch_or(in p : ptr(mut I), in v : I, comptime ord : Ordering) -> I
atomic::fetch_xor(in p : ptr(mut I), in v : I, comptime ord : Ordering) -> I
fence(comptime ord : Ordering)                                                     # a flat prelude intrinsic, not in `atomic`
Ordering                                                                           # the comptime prelude enum; its five values and their legality: Concurrency §2
```

CAS compares `deref(p)` with `expected` by **bit-equality** and returns the value it read
with whether the exchange happened. `fetch_add` / `fetch_sub` **wrap** (two's-complement,
the stored value is `old ± v` modulo `2^N`) and never trap, in checked code and inside
`unchecked` alike; `fetch_and` / `fetch_or` / `fetch_xor` are bitwise. The access requires
**natural atomic alignment** — the address a multiple of `T.size()` — per Concurrency §2.

**`volatile`** (Concurrency §4) — compiler intrinsics in the prelude module `volatile`. `T`
is a scalar (`bitsN`, `uN` / `iN` / `fN`, `usize` / `isize`, `bool`, `char`) or pointer type
of a native load/store width of the target, so each call is exactly one access:

```
volatile::load(in p : ptr(T)) -> T             # a ptr(mut T) coerces (Memory §4.4)
volatile::store(in p : ptr(mut T), in v : T)
```

**Overflow policy families** (Concurrency §6.3) — ordinary prelude functions. Each family
member is `<policy>_<op>`, for exactly the operations of the checked-overflow set
(Concurrency §6.1), on the operand types that can overflow:

| `<op>` | Operands | Defined for | Overflows when |
|--------|----------|-------------|----------------|
| `add` | `(in a : T, in b : T)` | `uN`, `iN` | the mathematical `a + b` is outside `T` |
| `sub` | `(in a : T, in b : T)` | `uN`, `iN` | the mathematical `a − b` is outside `T` |
| `mul` | `(in a : T, in b : T)` | `uN`, `iN` | the mathematical `a × b` is outside `T` |
| `neg` | `(in a : T)`           | `iN`       | `a == MIN` |
| `div` | `(in a : T, in b : T)` | `iN`       | `a == MIN` and `b == -1` |

Here `uN` / `iN` are the built-in interpretations at every width the target provides
(with `usize` / `isize`). The four policies fix the result type and the result on
overflow; without overflow every member returns the exact result:

| Policy | Result type | On overflow | `<policy>_div(a, 0)` |
|--------|-------------|-------------|----------------------|
| `wrapping_<op>`    | `T`            | the two's-complement result modulo `2^N` (`wrapping_neg(MIN)` and `wrapping_div(MIN, -1)` are `MIN`) | traps |
| `saturating_<op>`  | `T`            | the nearest bound, `T`'s `MIN` or `MAX` (`saturating_neg(MIN)` and `saturating_div(MIN, -1)` are `MAX`) | traps |
| `checked_<op>`     | `Option(T)`    | `None` (otherwise `Some(result)`) | `None` |
| `overflowing_<op>` | `(T, bool)`    | `(the wrapping result, true)` (otherwise `(result, false)`) | traps |

So the v1 set is exactly 4 × 5 names — `wrapping_add` … `overflowing_div` — with `neg` and
`div` absent for `uN`. A division by zero is **not** overflow: `wrapping_div`,
`saturating_div` and `overflowing_div` fail it by the division-by-zero guard, a trap, while
`checked_div` reports it as `None` — the `checked_` family reports every failure as `None`
and never traps (Concurrency §6.3). Every entry of the table holds in checked code and
inside `unchecked` alike. `%`, shifts and rotations have no policy
members (`MIN % -1` yields `0` and cannot overflow; an over-width shift is its own guard,
OP-6).

**Float** (Concurrency §7.3, §7.7):

```
fma(in a : F, in b : F, in c : F) -> F                       # compiler intrinsic; F ∈ { f32, f64 }
saturating_convert(comptime T : type, in v : F) -> T         # ordinary prelude function; F ∈ { f32, f64 }, T a uN / iN (usize / isize)
```

`fma` is `a × b + c` computed exactly and **rounded once** (round-to-nearest-even).
`saturating_convert(T, v)` (UFCS `v.saturating_convert(T)`, the argument order of
`bitcast`) rounds toward zero like `T(v)`, then clamps to `T`'s `MIN` / `MAX`; `NaN` maps
to `0`, `±Infinity` to `MAX` / `MIN`; it never traps and is mode-opaque. It shares the
`saturating` prefix but is a conversion, not one of the 20 overflow-policy members above.

**Float constants** (Grammar §2.4; Concurrency §7.4, §7.5) — prelude constants, not
literals and not keywords:

| Constant | Type | `f32` bits | `f64` bits |
|----------|------|-----------|-----------|
| `NaN`      | contextual | `0x7FC00000` | `0x7FF8000000000000` |
| `Infinity` | contextual | `0x7F800000` | `0x7FF0000000000000` |

Each takes its type **as an untyped floating-point literal does** (Type System §9.1): from
context, which MUST be a floating-point type (`n : u64 = NaN` is a compile error, as is
`n : u64 = 1.0`), and with **no** context the documented default `f64`. `NaN` is the
canonical **quiet** NaN — positive sign, quiet bit set, zero payload; `Infinity` is positive
infinity, and `-Infinity` is the ordinary unary minus applied to it (the sign bit flipped).
`Infinity` is a named value, not a literal out of range, so it is not caught by Type System
§9.1's "never a silent infinity" rule. Comparisons follow IEEE 754 (Concurrency §7.5): `NaN ==
NaN` is `false`, so a NaN test is `x != x`, and the bit pattern above is what `bitcast`
observes, not what `==` compares.

---

### 5. Allocators and the allocator protocol

#### 5.1 The protocol

A value is an **allocator** (usable as `@alloc(value)`, Memory §2.4; Stdlib §5) if its
type provides:

```
mechanism(in self) -> Mechanism          # comptime accessor; Mechanism := enum { region, generational, manual }
allocate(in out self, comptime T : type, in size : usize, in align : usize) -> Result(Ref(typeof(self), T), AllocError)
free(in out self, comptime T : type, in r : Ref(typeof(self), T), in size : usize, in align : usize)
```

The reference is **typed by the mechanism**, not always a byte pointer (MEM-1 — the mechanism
is reflected in the reference type; Memory §5.2). `Ref(A, T)` is a comptime type-function
that reads allocator type `A`'s `mechanism()` and yields the representation that mechanism
gives a `T`:

```
Ref := fn(A : type, T : type) -> type    # region → Handle(T) ; generational → GenRef(T) (additive) ; manual → a raw unchecked pointer type (additive — NOT ptr(T), which is always-valid/non-null/checked, Memory §4.1)
```

So a **direct** (recoverable) `a.allocate(T, size, align)?` already yields the mechanism's
reference — e.g. `Handle(T)` for a region — with **no** separate "form the reference"
step; `@alloc` (Memory §2.4) is the trapping convenience over the same call. `free` takes
that same reference back. (`scoped` is not allocator-managed, so it has no `Ref` case.)
Only the **region** case is concrete in v1; `GenRef(T)` and the `manual` **raw unchecked
pointer type** are **additive** (specified with their providers, §5.2 / reports). Crucially
the manual case is **not** `ptr(T)` — that type is always-valid, non-null and checked
(Memory §4.1), whereas a manual reference is a raw, `unchecked`-only pointer (Memory §5.2),
so its distinct type is what records the `unchecked` requirement (MEM-1); pinning that spelling
waits until the manual provider is built (OP-1 — not introduced before needed).

The comptime accessor `mechanism` is how the allocator **declares the lifetime mechanism**
it supplies — a UFCS function returning a comptime-known value, alongside `allocate`/`free`
(the UFCS model has no member-constant slot); `@alloc(self)` evaluates it to pick the
reference representation (MEM-4), so a new mechanism is additive (FND-6). An **owning** allocator
(every `Arena`, §5.2.1) takes `self` of `mechanism` by scoped reference (`in self : ptr(A)`), since
passing an owning value `in` consumes it (Memory §5.9); UFCS auto-ref makes `a.mechanism()` read the
same either way. The mechanism fixes
the **reference representation and per-access cost** of `@alloc(self)` allocations (Memory §5.2):

| Mechanism      | Reference representation | Temporal safety                    | Per-access cost |
|----------------|--------------------------|------------------------------------|-----------------|
| `region`/arena | a **handle** (index)     | checked against the owning arena   | a handle check  |
| `generational` | fat (pointer + generation)| generation compared on deref; stale → trap | one comparison |
| `manual`       | raw pointer              | none; **`unchecked`-only**         | zero; hardware-defined |

(`scoped` — the default, a static stack lifetime — is **not** allocator-managed; it
needs no `@alloc`. Memory §5.2.) A user allocator "just works" by providing the shape
above and a mechanism. If that mechanism is `manual`, using its `allocate`/`free` result
or `@alloc(value)` over it requires an enclosing `unchecked` grant and is rejected under
`no_unchecked` (the raw-pointer escape, Memory §5.2 / §5.6 rule 5). **`AllocError`** is a
base-prelude enum with a **closed v1 set**:

```
AllocError := enum { OutOfMemory, BadAlignment, SizeTooLarge }
```

`OutOfMemory` — no capacity for the request; `BadAlignment` — the requested alignment is
invalid or unsupported (e.g. not a power of two); `SizeTooLarge` — the size (after
alignment rounding) exceeds the allocator/implementation limit or overflows `usize`. The
`no_alloc` limit forbids `@alloc` entirely (Stdlib §5.3).

The protocol above is named **`alloc`**. A function takes an allocator as an `in` pointer to a
mutable allocator — `in a : ptr(mut alloc)`, generically `(A : alloc, in a : ptr(mut A))`, or
with a concrete allocator type that satisfies this protocol, `in a : ptr(mut Arena)` (the first
two monomorphized per concrete type; never `in out`, Functions §5.1/§2.2). Within the
body that parameter **is** the function's ambient allocator, and at a call site it is
**elidable** (Functions §5.5): the omitted argument is filled from the caller's ambient,
established by the prelude form **`alloc::with(ar) { … }`** (MEM-5 / Memory §5.2.1). This is a
convenience over passing the allocator explicitly, not a hidden default — the ambient is an
explicit lexical binding, and an allocating site with no resolvable ambient is a compile error.
With a concrete allocator type, an elided argument must have exactly that type, `ptr(mut Arena)`;
an immutable `ptr(Arena)` is not an allocator parameter (Functions §5.5; MEM-15).

#### 5.2 Provided allocators

In v1 exactly one allocator **provider surface** is fully specified:

- **`arena`** — a region/arena allocator surface (`@alloc(arena)`), freed in bulk at region
  end; its v1 surface — `Arena` / `Handle(T)` / `arena_over` / `get` / `close` — is §5.2.1 (MEM-3).

An explicit `@alloc(value)` is required **per site**, on **every** target: v1 has **no
zero-config default provider** and **no** package-wide `allocator` manifest field (deferred,
additive — Manifest §3.7). The region allocator is constructed over a **caller-supplied
buffer** (`arena_over`, §5.2.1), so there is nothing to install implicitly, and a hosted
heap provider is not yet specified. The **`alloc::with` ambient** (MEM-5) does not change this:
it lets a function's allocator argument be elided within an **explicit lexical scope**, but
the scope (and its allocator binding) is written in the source — it is neither zero-config nor
a manifest default.

The following are **additive** (FND-6) — reserved provider names whose surfaces are specified
when first built, each fixing its concrete types, `mechanism` accessor, allocate/free
behavior, reference representation, and finalization rules (MEM-4 fixes the shared shape):

- **`gen`** — a generational allocator (a stale-reference deref traps, Memory §5.5);
- **`manual`** — a raw allocator (`unchecked`; no temporal safety);
- **`system`** — on a hosted target, a heap over the platform `malloc`/`free` (requires an
  allocator-bearing OS).

##### 5.2.1 The region mechanism — `Arena` and `Handle(T)` (v1 surface, MEM-3)

The region mechanism is two ordinary library types plus a prelude access function — the
language adds only the meaning of `@alloc` (Memory §2.4 / §5.4):

```
Handle := fn(T : type) -> type { ... }   # an index into its arena; copyable, not owning. Distinct per T because a
                                         # type-function result is nominal by (function, args) (Type System §4.1),
                                         # though the layout (usize) does not mention T.
Arena  := @owning struct { ... }         # the bump allocator: an owning (linear) value, Memory §5.9
mechanism(in self : ptr(Arena)) -> Mechanism { return Mechanism.region }   # the comptime accessor (§5.1)
# the protocol allocate/free (§5.1), typed by the region mechanism → Handle(T):
allocate(in out self : Arena, comptime T : type, in size : usize, in align : usize) -> Result(Handle(T), AllocError)
free(in out self : Arena, comptime T : type, in h : Handle(T), in size : usize, in align : usize)   # no-op; bulk close

# construct over a caller-supplied buffer (freestanding; no OS) — a raw operation: the call
# requires an enclosing `unchecked` (the caller vouches that `buf` outlives the arena), below:
arena_over(in buf : ptr(mut bits8), in cap : usize) -> Arena
# access: exchange handle + arena for a scoped pointer, bounds-checked (out-of-range → trap(), §4.1):
# `get` is an ordinary prelude function with a second-class return (Memory §5.3.1);
# the result is scoped to the call site, with no arena-specific compiler contract.
get(in a : ptr(Arena), in h : Handle(T)) -> scoped ptr(mut T)
# bulk reclamation; consumes the arena (Memory §5.9):
close(in self : Arena)
```

`@alloc(a) x := init` (Memory §2.4) bumps `a`, writes `init`, and binds `x : Handle(T)`;
`OutOfMemory` (any `AllocError` from the underlying `allocate`) fails through the direct inline
trap — exactly `trap()` (§4.1; CG-13), never `panic`, in every verification mode: there is no
value to bind, so `unchecked` does not drop it (the recoverable path is `a.allocate(T, …)?`
directly, §5.1, which already yields `Handle(T)`). `Arena.free(…)`
is a **no-op** — storage is reclaimed in bulk by `close`.

**`arena_over` is a raw operation over a caller buffer: a call requires an enclosing `unchecked`**
(`unchecked expr` or `unchecked { … }`, CG-7) — **except over a static buffer, which is checked**
(below). The `Arena` it returns keeps the address of `buf` inside an owning value that may be moved,
returned, or stored, while the escape rule (Memory §5.3.1) is local and unparameterized — it cannot tie
the result to `buf`'s scope without a lifetime variable (MEM-1). So the one fact the checker cannot see —
**`buf` outlives the arena, up to its `close`** — is asserted by the author at the call, visibly:
`a := unchecked arena_over(ptr(mut buf), cap)`. Everything after construction stays checked
(`get`'s bounds check, the transient result, the arena's linearity). A violation (the arena used after
`buf`'s scope ended) has **hardware-defined** behavior — it reads or writes whatever now occupies that
storage — never UB (I11).

**The static-buffer exception.** A call is **well-formed in checked code** when `buf` is a pointer to
a **static place**: the operand is `ptr(mut X)` / `ptr(X)` of a binding declared `@static`, or of a
field or element of such a binding, at the point of the call. The check is **syntactic** — it reads the
storage class of the named place, never a dataflow fact — so it stays local and decidable (I1, FND-3):
a `@static` place lives for the whole program, so no handle or view derived from it can outlive its
buffer, and the fact the author would have to vouch for is guaranteed by the declaration. Any other
operand (a local, a parameter, a heap block) requires `unchecked`. This exception is what keeps a
`freestanding` program over a static pool writable in checked code (PRIN-2 — v1 is complete now;
forcing the bare-metal path into `unchecked` for basic allocation would not be).

The OS-backed arena calls `arena_over` inside its own library code over pages it owns, so its users
write no `unchecked`.

**Every `Arena` is an owning value** (`@owning`, MEM-2), like an open file — including the
caller-buffer arena from `arena_over` and a `@static` fixed-pool arena. What it owns is its
**exclusive right** to allocate from and reclaim its storage, not the buffer: copying the cursor
would duplicate that right (two cursors handing out one address), even though the buffer belongs
to the caller. So an `Arena` cannot be implicitly copied (`b := a` moves it), and it is **consumed
exactly once** — by `close(in self : Arena)` or by `forget` (Memory §5.9); a use after `close` and
a missing `close` are compile-time errors of the linearity checker, at no run-time cost.
Allocation (`allocate`/`free`, `in out self`) and `get` (`in a : ptr(Arena)`) borrow it without
consuming it. A **`@static`** fixed-pool arena carries **no** finalize obligation and is never
consumed (Memory §5.9 — "own forever"): it allocates for the whole program. The scoped result of
`get` is **transient** in checked code (Memory §5.3.1/§5.4): `deref(get(ptr(a), h)).x = 5` is
well-formed, `p := get(ptr(a), h)` is not (it is, inside `unchecked { … }`). The arena is always
an explicit argument, by address — no ambient arena, no auto-address-of in a free call (Memory §5.4).
An **OS-backed** arena additionally holds its `mmap`'d pages, so it is a **distinct `@owning`
type** (MEM-2) that holds an `Arena` over those pages; its release (`munmap`) **consumes** it,
closing the inner `Arena` and unmapping the pages, so the pages are released exactly once. Mixing a handle with the wrong arena
is a logic error, not UB (the access stays in-bounds of a live arena); an arena MAY carry
an identity tag to promote it to a trap (additive). The `generational` and `manual`
**mechanisms** are v1 protocol cases of the fixed menu (the `Mechanism` enum, §5.1; Memory
§5.2); what is **additive** is their concrete **provider surfaces** (the `gen` / `manual`
allocators), specified when first built (MEM-4 fixes the shared shape).

---

### 6. alloc-tier types

Available **only given an allocator** (Stdlib §1); forbidden under `no_alloc`. Each is
**region-backed** (MEM-16): its constructors take the allocator as `a : ptr(mut Arena)`, a concrete
allocator parameter, elidable from the ambient (Functions §5.5; MEM-15), and its storage lies in
that arena; its growth cost is visible (I2). A container over any other allocator — a user
allocator, or a future `gen` / `system` one (§5.2) — is not expressible in v1; an allocator-generic
form (`Vec(T, A)`) is additive (I10). Each type is declared **`@owning(Mechanism.region)`** (Memory
§5.9): non-copyable, and **region-owning** — droppable without `free`, its buffer returning when
the arena is closed — unless one of its type arguments is owning (below).

- **`Vec(T)`** — a growable contiguous sequence, **`@owning(Mechanism.region)`** for every `T`
  (below; MEM-12, MEM-16).
  v1 operations: `new` / `with_capacity(n)` / the release `free`;
  `len` / `capacity` / `is_empty`; `push(v)` (no result) / `try_push(v)` → `Result(usize, AllocError)` /
  `pop` → `Option(T)`;
  `get(i)` → `Option(...)` / indexing `self[i]` (bounds-checked, traps) / `set(i, v)`;
  sub-slice `self[a..b]` → `[T]`; `iter` (Iterator); `clear` / `truncate(n)` / `reserve(n)`;
  the element exchanges `replace(i, x)` → `T` / `swap(i, j)` and the scoped element
  references `at_ptr(i)` → `scoped ptr(T)` / `at_mut(i)` → `scoped ptr(mut T)` (below).
  Reallocation cost is visible (I2). The two reads the rest of this entry builds on:

  ```alatyr
  len(in self : ptr(Vec(T))) -> usize               # the number of live elements
  at(in self : ptr(Vec(T)), in i : usize) -> T      # the bounds-checked by-value read behind self[i]
  ```

  The indexing surface is the **index operator** (OP-3 /
  Type System §4.5): `self[i]` is `self.at(i)` (the bounds-checked trapping read — `Vec`'s
  established named read `at`, distinct from `get`'s `Option`; no separate `index` shim, OP-1),
  `self[i] = v` is `self.index_set(i, v)`, `self[i] ⊕= x` is `self.index_set(j, self.at(j) ⊕ x)`
  with `self` and `i` each evaluated once (`j` holds `i`; Memory §1.6, OP-7), and `self[a..b]` is
  `self.index_range(a, b)`. So
  the `[]` notation is uniform with a built-in array's, dispatched to `Vec`'s own functions.
  The bounds check of `at`, `index_set`, `index_range` and `set` (and of the four operations
  below) is made under `comptime if
  verify.checked` (dropped under `unchecked`, §3) and fails through **`trap()`** (§4.1),
  never `panic` — so `v[10]` fails exactly as a built-in array's `xs[10]` does (CG-13).

  **Element exchange and scoped element references (STD-10).** Four operations reach an
  element without copying it out or overwriting it unseen, for every `T`:

  ```alatyr
  replace(in self : ptr(mut Vec(T)), in i : usize, in x : T) -> T      # stores x at i, returns the old element
  swap(in self : ptr(mut Vec(T)), in i : usize, in j : usize)          # exchanges the elements at i and j
  at_ptr(in self : ptr(Vec(T)), in i : usize) -> scoped ptr(T)         # a read-only reference to element i
  at_mut(in self : ptr(mut Vec(T)), in i : usize) -> scoped ptr(mut T) # a writable reference to element i
  ```

  Each is bounds-checked like `at` (every index it takes, under `comptime if verify.checked`,
  failing through `trap()`); `swap(i, i)` leaves the vector unchanged. `replace` takes `x` `in`
  (for an owning `T`, a move) and hands the old element to the caller as its result (a move
  too, Memory §5.9). `at_ptr` / `at_mut` are **`scoped` results** (Memory §5.3.1), the
  pattern of the arena's `get` (Memory §5.4): in checked code the reference is transient — used
  within the full expression of the call (dereferenced, field-accessed, or passed to a
  callee) and never named — and the vector is a borrowed place frozen there, so no `push`,
  `pop` or reallocation in the same full expression can leave it dangling. UFCS auto-ref
  supplies the address: `v.at_mut(i)` ≡ `at_mut(ptr(mut v), i)` and `v.swap(i, j)` ≡
  `swap(ptr(mut v), i, j)`, which need `v` a mutable place. For a copyable `T` the four add
  to the forms above and change none of them.

  **An owning element (STD-10).** `T` MAY be an **owning** type (`@owning`, or an aggregate
  containing one; Memory §5.9): with `Fd := @owning struct { fd : i32 }`, `Vec(Fd)` is
  well-formed, and so is `Vec(Arena)` (§5.2.1). Since an owning value is
  non-copyable and consumed exactly once, the operations that would copy an element out by
  value or overwrite one without consuming it are **ill-formed** for an owning `T` — a
  Semantic diagnostic located at the use (the index expression or the call) and naming the
  operation that fits it, `at_ptr` for a read, `at_mut`, `replace` or `swap` for a write. The
  refusal is a rule keyed on the prelude's own `Vec`, as STD-6's comparison arm is, so no copy and no release happens that
  the source does not name (I3):

  - the by-value read `at(i)` / `self[i]`, and so a read through it (`self[i].f`);
  - the overwriting `index_set(i, v)` / `self[i] = v`, and `set(i, v)`, the same store;
  - the compound `self[i] ⊕= x` (OP-7: it reads the element by value and overwrites it) and
    OP-8's explicit form `mut e := self[i]; e.f = x; self[i] = e`.

  The explicit forms are the operations above: `old := v.replace(i, x)` (then consume `old`),
  `v.swap(i, j)`, `deref(v.at_ptr(i)).fd` (for `v : Vec(Fd)`) to read part of an element, and
  `deref(v.at_mut(i)).fd = 3` or a call taking the element by `ptr(mut T)` (`vv.at_mut(i).push(x)`
  for `vv : Vec(Vec(U))`) to change it in place. `pop` → `Option(T)` moves the last element
  out and stays well-formed. A whole-element move out of, or store over, the referent of
  `at_ptr` / `at_mut` is the general question of an owning place reached through a pointer,
  open as spec#97, and so is a whole-element move or store through the sub-slice
  `self[a..b]` → `[T]`, whose elements are places reached through a view. `Vec(T)` is itself
  owning for every `T`; with an owning `T` it is strictly owning and released by `free` (below;
  MEM-12, MEM-16).

  **Releasing a `Vec` of an owning `T` (STD-11).** For an owning `T`, `free`, `clear` and
  `truncate(n)` require the elements they would discard to be **gone** already: the caller drains
  them with `pop`, consuming each one explicitly. If any is still held — `len() != 0` for `free`
  and `clear`, `len() > n` for `truncate(n)` — the operation fails through **`trap()`** (§4.1) in
  **every** verification mode: `unchecked` does not drop this check, as it does not drop
  `@alloc` exhaustion (§5.2.1). With none held, `free` returns the buffer
  and `clear` / `truncate(n)` leave the vector as it is. For a non-owning `T` the three work
  unconditionally. Whether `T` is owning is decided at comptime, per instantiation, by
  `typeinfo(T).owning` (§4.1; STD-12): the three guard the check with `comptime if
  typeinfo(T).owning`, so for a non-owning `T` — `Vec(u8).free()` — no check is emitted (I2). So a
  `Vec(Fd)` is released by popping each element and consuming it, then calling `v.free()` on the
  empty vector. An owning `T` of either kind (Memory §5.9) makes the `Vec` strictly owning
  (MEM-16), so the drain and the `free` are both required: `Vec(String)` is drained like `Vec(Fd)`. What else an owning `T` needs is open:
  `try_push`'s failure path (the moved-in element on `Err`) and `get` /
  `iter`, spec#96.
- **`String`** — a growable UTF-8 buffer (the alloc-tier counterpart of `str`),
  **`@owning(Mechanism.region)`** with no type argument, so always region-owning (below; MEM-12,
  MEM-16). v1 operations: `new` / `with_capacity(n)` / `from_str(s)` / the release
  `free`; `push(c: char)` / `push_str(s)` (no result) and `try_push(c)` / `try_push_str(s)` (each →
  `Result(usize, AllocError)`); `byte_len` / `is_empty`; `as_str` → `str` / `chars`
  (Iterator) / `clear`. Maintains the UTF-8 invariant.
- **`HashMap(K, V)`** — a hash map, **`@owning(Mechanism.region)`** (below; MEM-16). v1
  operations: `new` / `with_capacity(n)` / the release `free`;
  `insert(k, v)` (no result; ill-formed for an owning `V`, below) /
  `replace(k, v)` → `Option(V)` (the displaced value, `None` for a new key) /
  `try_insert(k, v)` → `Result(Option(V), AllocError)` /
  `get(k)` → `Option(...)` /
  `remove(k)` → `Option(V)` / `contains(k)` → `bool`; `len` / `is_empty` / `iter` / `clear`.
  Requires `K` to satisfy the **`Hash` and `Eq`** protocols (§2.6). `==` / `!=` over a
  `HashMap` compare its entries (below; STD-9); `<` and `hash` over one are ill-formed.

These operation sets are the **closed v1 surface** of each type; a further method is a
versioned addition (FND-6), not silent growth. Apart from the growth below, a fallible
operation returns `Result` (no hidden failure, I11/I3); an allocation failure surfaces as
`AllocError` (§5.1).

**Growth traps; the growing mutators have a `try_` sibling that returns the failure (STD-13).** The growing mutators `push`
(`Vec`, `String`), `push_str`, and `HashMap`'s `insert` and `replace` do not return an allocation
failure: when the allocator cannot supply the storage they grow into, they fail through
**`trap()`** (§4.1) in **every** verification mode, as `@alloc` exhaustion does (§5.2.1) — the
failure is a defined trap, not an unchecked state, so `unchecked` does not drop it. `push`,
`push_str` and `insert` return **nothing**; `insert` over a key already present replaces its value
and drops the old one. **`replace(k, v)`** stores `v` like `insert` and returns the value it
displaced, `Option(V)` — `None` when `k` was new — which the caller consumes like any result. (It
is `HashMap`'s; `Vec`'s `replace(i, x)` above exchanges an element in place and does not grow.)
Because an owning value is never released unnamed (Memory §5.9; MEM-2), **`insert` on a
`HashMap(K, V)` whose `V` is owning is ill-formed**: a located Semantic diagnostic at the call
that points to `replace(k, v)`, which hands the displaced value to the caller. Each has a
**fallible sibling** that returns the failure instead, with the same arguments and the result
`Result(…, AllocError)` (§5.1; no hidden failure, I11/I3): `try_push`, `try_push_str`, and
`try_insert`, the one sibling of both `insert` and `replace`. Because the language has **no unit type** (Grammar §3.1),
`try_push` / `try_push_str` carry a **`usize` count** in their `Ok` arm — the new length
(matching the count convention of `Writer.write` → `Result(usize, …)`, §2.7) — and
`try_insert`'s `Ok` arm is the value it replaced, `Option(V)` (`None` for a new key); this fixes the success types unambiguously for an
independent implementation (FND-3).

**`Vec(T)`, `String` and `HashMap(K, V)` are owning and region-backed (MEM-12, MEM-16).** Each is
declared **`@owning(Mechanism.region)`** (Memory §5.9), `Vec(T)` for every `T`: a value of any of
them is non-copyable (`b := a` moves it), and a use after a move or after `free` is a compile-time
error of the linearity checker. **`free`** — `free(in self : Vec(T))`, `free(in self : String)`,
`free(in self : HashMap(K, V))`, each with no result — consumes the container and hands its buffer
to the arena's protocol `free` (§5.1), which for an `Arena` is a no-op (§5.2.1): it reclaims no
storage before the arena's `close`. The obligation depends on the instance:

- **region-owning** — `String`, and a `Vec(T)` or `HashMap(K, V)` none of whose type arguments is
  owning (`Vec(u8)`, `HashMap(str, u64)`): it carries no finalize obligation and MAY be dropped
  unconsumed, its buffer returning when the arena is closed; `free`, a transfer or `forget` consume
  it as for any owning value, with the same observable effect as the drop;
- **strictly owning** — a `Vec(T)` with an owning `T`, a `HashMap(K, V)` with an owning `K` or `V`
  (`Vec(Fd)`, `Vec(String)`, `HashMap(u64, String)`): it is consumed exactly once on every normal
  exit path, as an `Arena` is (§5.2.1), and a missing consume is a located diagnostic of the
  linearity checker; it is released by draining the owning elements, then `free` (STD-11, above).

For a `HashMap(K, V)` with an owning `K` or `V`, `free` and `clear` follow STD-11's rule: while an
entry is held, each fails through **`trap()`** (§4.1) in **every** verification mode, guarded by
`comptime if typeinfo(K).owning or typeinfo(V).owning`. With an owning `V` the caller drains the map
with `remove`, consuming each value; with an owning `K` no v1 operation hands a key back, so how such a
map is drained is open (spec#226). A `HashMap` with neither owning frees and clears unconditionally.

Every other operation
that takes a receiver borrows it — by `ptr(Self)` for a read, `in out` or `ptr(mut Self)` for a change
(Memory §5.9; §1) — so `v.len()` reads `v` without consuming it. A type with a `Vec`, `String` or
`HashMap` field is owning by contagion, and region-owning when all its owning fields are (Memory §5.9). A call on an owning **value-expression** at a
read-only receiver slot gets no temporary and is **ill-formed** (Memory §1.6): `make_vec().len()`
is written `v := make_vec(); n := v.len(); v.free()`. For a `Vec(T)` whose `T` is owning — now
including `Vec(String)` and `Vec(Vec(U))` — the owning-element rules above (STD-10) apply, and
`free` requires the vector drained first (STD-11).

**Comparison over `Vec(T)` and `String` is by content** (STD-6; §2.6's arm for the owning
containers). `a == b` over two `Vec(T)`s holds when their lengths are equal and their elements
are pairwise equal by `T`'s `eq`; `<` is the lexicographic order by `T`'s `lt`; `hash` folds the
element hashes in order — exactly §3.5's rule over the `len` live elements. So `==` over
`Vec(T)` **requires** `T`'s `eq`, `<` requires `T`'s `eq` and `lt` (§3.5), and `hash` requires `T`'s `hash` —
each element pair goes through `T`'s own relation, never a bytewise compare, as for `[T]`. Over `String` it is
§3.6's rule over its UTF-8 bytes, so a `String` equals another with the same text whatever their
buffers, capacities or allocators. The cost is **O(n)** (in the shorter length for `==` and
`<`, in its own length for `hash`), stated here because the operator hides it. A caller who wants identity compares the **data pointers**
explicitly — `v[0..v.len()].ptr` for a `Vec`, `bytes(s.as_str()).ptr` for a `String` (and the
lengths) — an ordinary pointer comparison, legal in checked code (Memory §4.5). Both containers
are owning (above), so `==` / `<` / `hash` borrow them and the element relations borrow an owning
element (§2.6, MEM-13): `s == t` reads both strings and consumes neither.

**Equality over `HashMap(K, V)` is by content; ordering and hashing are refused** (STD-9; §2.6).
`a == b` holds when the lengths are equal and every key of `a` maps in `b` to a value equal to
its own by `V`'s `eq` — so `==` **requires** `V`'s `eq`. The cost is **O(n)** expected: one
lookup in `b` per entry of `a`, each degrading with collisions as any lookup does. `<` / `<=` /
`>` / `>=` and `hash` over a `HashMap`, directly or reached through an aggregate's walk, are a
Semantic diagnostic at the site.

---

### 7. std tier

Explicitly imported (Stdlib §1); forbidden under `freestanding`. The v1 std surface:

- **process** — `args(allocator) → [str]`; `env(allocator, name) → Option(str)` /
  `set_env(name, val)`; `exit(code)` (diverging, also §4.2); `abort()`. **`args`/`env` take an
  allocator** (STD-3): the OS delivers the command line / environment as a transient byte image, and
  returning owned `[str]`/`str` from it needs storage — under the no-implicit-allocator model (MEM-4)
  that storage is an explicit **allocator argument**, and the returned views are **region-backed**
  (MEM-1), valid for the allocator's extent (the caller owns and frees it, as for any container). The
  strings are *not* `@static`/process-static: that would need a lifetime outside MEM-1's menu and a
  fragile capture of the OS stack layout. `set_env` mutates an in-memory environment (a follow-up).
  **They require an entry that carries the state** (FN-12): the command line and environment are
  reachable only from the process entry, so `args`/`env` are available when the program's entry is
  `@abi(entry)` (the prologue records the state; ABI appendix §3.3) or when `startup = libc` (libc's
  start-up does). Calling them in a program whose entry is `@abi(naked)` under `startup = raw` is a
  **Semantic** diagnostic naming that entry — never a silent empty result.
- **I/O** — `stdin` / `stdout` / `stderr` byte streams (`read(buf)` / `write(buf)` /
  `flush()`; `stdout` / `stderr` and `File` satisfy the **`Writer`** protocol, §2.7);
  **`print("…", args…)`** — `format(stdout, "…", args…)` with no result, trapping on a failed
  write (§2.7);
  files: `open(path, mode) → Result(File, IoError)`, then `File.read(buf)` /
  `File.write(buf)` / `File.seek(pos)` / `File.close()`;
- **time** — `now() → Instant` (wall clock); `monotonic() → Instant` (steady, for
  durations); `Instant.elapsed() → Duration`. No hidden global clock.

All std calls that can fail return `Result(…, IoError)` (no hidden failure, I11/I3), except
`print`, which traps instead and whose fallible form is `format(stdout, …)` (§2.7; STD-7).
**`IoError`** is the error of the **std-tier byte streams** (`stdout`/`stderr`/`File`) when they
satisfy `Writer` (§2.7) — it is *not* the `Writer` protocol's fixed error: a lower-tier sink supplies
its own tier-appropriate error (an in-memory buffer fails with the base-tier `AllocError`; tier
discipline, Stdlib §1 / STD-2). `IoError` is a std-tier enum with a **closed v1 set**:

```
IoError := enum {
  NotFound, PermissionDenied, AlreadyExists, InvalidInput, UnexpectedEof,
  Interrupted, WouldBlock, BrokenPipe, TimedOut, ConnectionRefused,
  Other(i32),                              # any other failure; carries the raw OS code
}
```

The set is **closed in v1**: a failure not separately classified maps to **`Other(i32)`**
(the raw `errno` / `GetLastError`), **not** to a new variant — so an exhaustive `match`
stays valid across the frozen version (a new named variant would be a versioned, breaking
change — Overview §6; FND-6). `TimedOut` and `ConnectionRefused` are included ahead of the
networking surface (additive), though the v1 std surface is process / file / I/O / time only.

---

### 8. Conformance

A conforming implementation MUST:

1. provide the **core protocols** of §2 (`Truthy`, `Tryable`, `Optional`, `Iterator`,
   `alloc`, `Eq`/`Ord`/`Hash`, `Writer`) as structural comptime predicates (Comptime
   §6.2) — make `bool` truthy, `Option`/`Result` tryable, ranges/slices/arrays iterable,
   the std byte streams writers (§2.7), **derive `eq`/`lt`/`hash` structurally** over
   `typeinfo`, overridable per type, with a slice or `str` compared by content (§2.6's
   view arm, §3.5/§3.6) and a `Vec(T)` or `String` likewise (§2.6, §6;
   STD-6), an owning operand borrowed by its address and never consumed, and an owning
   value-expression operand rejected (§2.6; MEM-13), a `HashMap` by its entries for `==` / `!=` with `<` and `hash` over it rejected at
   the site (STD-9), and provide the v1 `Ord` consumers `min` / `max` /
   `clamp` and in-place slice `sort` (§2.6/§3.5);
2. provide the **base-tier types** of §3 — `bool`, `char`, `Option(T)`, `Result(T, E)`,
   slice `[T]`, `str`, and **`Never`** (the bottom/divergence type, CF-7) — with the
   enumerated operations, **bounds/UTF-8/validity checks trapping** as defined failures
   (never UB, I11) — a library-code check that mirrors the built-in guard family failing
   through `trap()`, never `panic` (§3) — and visible cost (I2), rejecting a call to `str_at`
   outside an `unchecked` grant (and under `no_unchecked`, §3.6);
3. provide the **built-in catalog** of §4 with each built-in's signature and contract —
   compiler intrinsics (§4.1) and ordinary prelude functions (§4.2), with `panic`/`exit`/`trap`
   returning **`Never`**, `trap` emitting exactly the per-arch checked-failure instruction
   (CG-13), and `assert` per Stdlib §4.3 (always emitted at runtime;
   compile error in a comptime context) — and honor the **per-domain families** (§4.3)
   normative in their feature chapters (Assembly `asm`/`at`/instructions; Functions
   `dyn_over`), and exactly the enumerated Concurrency families of §4.4 — `atomic::*`,
   `fence`, `volatile::*`, the 20 overflow policy functions, `fma`, `saturating_convert`,
   the constants `NaN` / `Infinity` —
   the catalog being **partitioned** between this appendix and those chapters, not
   duplicated;
4. accept any value satisfying the **allocator protocol** of §5 as `@alloc(value)`,
   represent references per its declared lifetime mechanism (region/generational/manual),
   require an `unchecked` grant for `manual`-mechanism allocation/reference use and for a call
   to `arena_over` (§5.2.1) (each rejected under `no_unchecked`), keep `scoped` non-allocating, and forbid `@alloc` under `no_alloc`;
5. provide the **alloc-tier** types of §6 only given an allocator (forbidden under
   `no_alloc`), their bounds checks failing through `trap()` (§6), `Vec(T)` admitting an owning
   `T` with its by-value read, overwriting store and OP-7/OP-8 forms then ill-formed and its
   element exchanges and scoped element references provided (§6; STD-10), `Vec(T)`, `String` and
   `HashMap(K, V)` region-backed — constructed over a `ptr(mut Arena)` only and declared
   `@owning(Mechanism.region)`, non-copyable, droppable without `free` unless a type argument is owning,
   and released by a `free` with no result that reclaims nothing before the arena's `close` (§6;
   MEM-12, MEM-16) — `free` / `clear` over a `HashMap` with an owning `K` or `V` trapping in every
   verification mode while an entry is held (§6; MEM-16), `free` / `clear` / `truncate` over a `Vec` of an
   owning `T` trapping in every verification mode while an element they would discard is held
   (§6; STD-11) and that check guarded by `typeinfo(T).owning`, absent for a non-owning `T` (§4.1, §6;
   STD-12), `push` / `push_str` / `insert` returning nothing and `HashMap`'s `replace` returning
   the displaced `Option(V)`, all four trapping on allocation failure in every verification mode,
   `insert` over an owning `V` rejected with a located Semantic diagnostic, and their `try_push` / `try_push_str` / `try_insert` siblings returning
   `Result(…, AllocError)` (§6; STD-13), and the **std** surface
   of §7 only when imported (forbidden under `freestanding`), with all fallible std
   operations but `print` returning `Result` (no hidden failure), and `format` / `print` per
   §2.7 — the comptime-checked template, the v1 hole set (any other type a comptime error),
   `format`'s `Result(usize, E)` that writes each fragment completely and stops at the first
   failed write, and `print` with no result, making `format(stdout, …)`'s writes and failing
   through `trap()` in every verification mode where that call would return `Err` (STD-5,
   STD-7);
6. treat every definition here as **required v1 content** — additive (FND-6) only for
   future growth, not optional (Stdlib §6; Overview §6) — and charge **zero binary
   cost** for unused prelude items (monomorphization + the normative reachability rule of
   Modules §6.4; a linker GC pass is additional, not contractual — Stdlib §2).
