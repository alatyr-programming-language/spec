# Decisions — Functions, parameters, ABI

**Why the language is the way it is** for declarations, functions, their results and
parameters, function-values, overloading, foreign linkage, and the ABI. Each entry records
the *rationale* and the *rejected alternatives*; the normative *what* lives in the spec
(linked per entry), the *how* in the compiler. IDs are theme-prefixed (`FN-N`) and
**append-only** — assigned in articulation order, never renumbered. The `provenance:` line
records what an entry refines and where it lands in `spec/`.

---

## Declarations

### FN-1. One declaration form — types and functions are values
*spec: Declarations §1*

**Why.** Because types and functions are themselves values (a type is a comptime value, a
function is a code-pointer value), declarations need no per-kind keyword. There is a single
form `[modifiers] name : type = value` (with `name := value` for inference and `name : type`
for the no-initializer case). `struct{…}` / `enum{…}` / `union{…}` / `fn(…){…}` are
**value-expressions** — literals of types and functions — placed on the right-hand side, so
a binding to a type, an alias/brand, a function, a generic type (a type-returning function),
or a constant is all the *same* mechanism. There is no special declaration grammar: one
kernel, minimum keywords.

**Rejected.** Variant 2 — sugar keywords (`fn` / `struct` / `let` / `const` / `type`): a
clean kernel was preferred, and any such sugar is purely *additive*, not load-bearing.

### FN-2. Scope, shadowing, order — clarity over convenience
*spec: Declarations §6*

**Why.** Names obey lexical block scope (block, function, module/file, comptime block), an
inner scope sees the outer. Cross-scope **shadowing is allowed** (an inner name shadows an
outer within its bounds), but **same-scope re-declaration is forbidden** — there must be no
duplicate names and no implicit winner. There is no separate `const`: a "constant" is just a
`comptime`-binding, because phase (comptime) and mutability (immutable-by-default) are
orthogonal axes — keeping keywords to a minimum. Declaration **order** splits by level:
module/top-level is **order-independent** (mutual recursion without forward declarations);
local/in-block is **order-dependent** (visible from the point of declaration, which definite
assignment needs). Module scopes nest along the **module tree**, not the text, so an
ancestor module's names are in scope in a descendant, file-defined or inline, and shadowing
replaces the whole name, overload set and all (MOD-16). The base prelude is not an
enclosing scope: a module-level function named like a prelude function joins its overload set
rather than shadowing it (FN-15).

**Rejected.** Same-scope shadowing (Rust-style) — rejected for the sake of clarity.

### FN-3. Declaration placement + export-name mirroring
*spec: Declarations §6–§7, Functions §1; Types §8.1*

**Why.** Module level and function level admit different things, and the split follows from
what each can safely hold. At **module level** (order-independent, exportable via `pub`):
bindings of *values* — types, functions, naked-functions (code with no frame/ABI/return, the
entry-point / pure-asm case that replaced the former `label{}` blocks), modules,
comptime-constants, ABI values, import/re-export bindings, and static data initialized
**only by comptime constants** (or uninit/zero). **Forbidden at module level:** free
statements and runtime-computed static initialization — to avoid the static-init-order
fiasco and to keep nothing hidden; runtime initialization of globals is done by explicit
init-functions. Modules may be declared only at module level; types/functions/constants/code
may appear at both. **Name mirroring:** the exported symbol is the *spelling from the
declaration* qualified by the module path (`::`→`__`, C-compatible), so the linker name is
predictable from source; overloads add the deterministic signature suffix (FN-7). A library's
`pub` surface is auto-exported; non-`pub` names need not become symbols. `@export` /
`@export("name")` give an exact linker name for entry points and C-interop.

A checked module-level `@require` construction follows that same rule (TYP-12): its
predicate executes once in the comptime evaluator, false is a Semantic diagnostic, and
true contributes only the resulting static bytes, never a runtime initializer.

**Rejected.** A separate `@symbol(name)` attribute for the linker name — folded into
`@export` / `@export("name")` (one attribute carries both the export and its exact name).

---

## Functions, parameters, results

### FN-4. A function's result — one output-place model, `-> T` or named `out`
*spec: Functions §3, §4*

**Why.** A result is *not* a second mechanism beside parameters — it is the same
**output-place** model (places + mutability + pointers + ABI). Parameters carry directions:
`in` (default input), `out` (a place the callee writes), `in out` (the caller's place read
and written in place). Large aggregates, multiple results, and in-place update are therefore
all **explicit**, with no hidden return-via-pointer. The result then has exactly two surface
spellings of that one model, never both at once: **`-> T`** — the single anonymous projected
output, the convenient surface for the common one-result case (`r := add(2,3)`,
body-expression, `return expr` all fill it); it excludes named `out` but composes with
`in`/`in out` so the parameter list stays **uniform** (every entry is `name : type`). And
**named `out r : T`** (one or more) — the same output-place with source-visible names,
written by assignment and projected by signature order into a destructuring or onto caller
places. Composition `f(g(x))` works via that projection. One model, assembler-honest,
composable.

**Rejected.** An anonymous `out T` mixed into the parameter list (the earlier form) — it
made the list non-uniform (a bare `out T` beside `name : T`) and forced an `out T` vs
`out r : T` disambiguation; `-> T` is cleaner for the single anonymous case and leaves `out`
for the named/multiple/in-place cases. A *second semantic result mechanism* — rejected:
`-> T` is only the anonymous-projected spelling of the same output-place model.

### FN-5. Functions / ABI core — ABI is a value; modes, defaults, named args, variadics
*spec: Functions §4, §5, §6; Types §8.1; ABI appendix (150)*

**Why.** Four design choices keep the call surface transparent and the cost visible.
**(1) ABI is a comptime value** — a description of the convention (argument/return
registers, who saves, alignment), defaulted from the target/env, overridable per-site with
`@abi(value)`, and user-definable as ordinary struct construction over the appendix ABI
schema; the prelude supplies `c`/`sysv`/`syscall`/… as values. Treating the ABI as data, not
a fixed compiler fact, is what lets conventions be specified and extended without guessing.
**(2) Passing modes are a documented per-target lowering, not a hidden mechanism** — a small
`in` goes by-value in a register, a large aggregate by-ref to a copy; `out`/`in out` go
by-ref to the caller's place. The value is *logically* by-value; an explicit by-ref is just a
pointer parameter, so there is no separate "mode modifier". **(3) Defaults and named
arguments reuse existing mechanisms** — `in`-parameter defaults are visible in the signature
(the omitted expression is supplied at the call site); named arguments use the *same* `=`
label mechanism as struct construction, giving order-independence that combines with
defaults; and argument expressions **evaluate left-to-right in call-site source order** so
that named→positional reordering affects binding, not evaluation (nothing hidden), the supplied
defaults following the written arguments in parameter order (FN-20) and seeing the parameters
declared before their own (FN-21); a short
call that could omit either an elided allocator or a defaulted parameter is refused (FN-16), so is
one whose trailing variadic could take the allocator's argument, where the allocator is named
instead (FN-19), and the callee's signature decides which comptime type-parameters a call writes
(FN-17). **(4)
Variadics** are a single trailing-rest parameter, with the comptime-variadic (`args : ...`,
a monomorphized heterogeneous comptime tuple) as the main form, a typed rest (`args : ...T`)
for the homogeneous runtime-slice case, and the C-variadic reserved for FFI under an
`@abi(c)` context (and forbidden in checked code). A comptime-variadic's pack name is not a value: it
appears only as a `comptime for` collection (FN-14) or forwarded whole as the trailing argument to
another comptime-variadic (FN-18).

TYP-12 applies the ordinary `in` rule literally to a checked `@require` predicate while
preserving the constructor result: one distinct logical by-value argument, classified as
usual (large aggregate = one caller-owned copy). An owning immediate `U` is rejected
rather than copied or consumed.

### FN-6. Function-values and closures — zero-cost-or-explicit, three levels
*spec: Functions §1, §7; Memory §6; Types §8.1*

**Why.** A function should cost what it looks like it costs, and any captured environment
must be visible — never a hidden box. So a non-capturing function is simply a code-pointer
(pointer width, its type spelled `fn(T…)->R` — FN-10), a zero-cost indirect call, and capturing is graded into three levels, each
either zero-cost or explicit: (1) the bare code-pointer; (2) a **static closure** — a value
of a concrete type (an anonymous aggregate of captures plus a known function) whose
environment lives where declared (stack/region, visible, no hidden allocation), called
directly/inlined, and monomorphized by generics → zero-cost with no `dyn` until asked for;
(3) **type-erased `dyn`** — opt-in, a fat value (code-pointer + environment-pointer) whose
environment lives in *explicit* storage (region/arena/heap), an indirect call with visible
cost. Captures are by value by default (a copy into the environment, so the closure is
independent); an explicit reference capture makes the closure scoped and unable to escape.
A capture slot is immutable, so a capture is read-only in the body and outer state changes
through a captured pointer (MEM-14).
"Callable" as a generic constraint is just a comptime-structural predicate — no special
function trait.

For an `@require` predicate (TYP-12), that callable constraint is exactly the
post-specialization interface `fn(in U) -> bool`: naming is orthogonal to representation,
so both non-capturing function values and static closures are admitted whether named or
inline, but every capture must be comptime-known and specialized away. Runtime captures
and `dyn fn` are rejected, leaving no hidden environment argument.

### FN-7. Overloading by signature — the minimal carve-out protocols need
*spec: Functions §1.4, §10; Declarations §6.2*

**Why.** A function is a value bound by name, and same-scope re-declaration is normally an
error — but a *protocol realized by free functions* needs each participating type to supply
its own implementation under a **shared name** (the iterator protocol's `iter`/`next` per
type, a type's structural `eq`/`hash`). With one-binding-per-name a second `iter` is both a
redefinition error and, worse, a symbol collision (the symbol is the name verbatim). So a
name **may** bind several function values in one scope when they differ in their ordered
value-parameter signature — an overload set, the *only* exception to one-binding-per-name. A
call resolves by **argument types only** (results/`out` do not participate, so a call is
resolved without knowing its result type), with **exactly one** match required; each overload
lowers to a **distinct symbol** mangled by the parameter signature — transparently, with no
runtime dispatch, exactly as monomorphization mints per-instance symbols. UFCS method
dispatch is the same resolution keyed on the receiver. A name may also combine **one generic
definition** with concrete overloads (the generic-default + concrete-override pattern the
structural derives need): resolution prefers the *more specific* — a concrete match wins, and
only on concrete-miss does the generic apply (monomorphized at the inferred type). That is
the *only* mixing allowed; two same-concrete-signature functions, or two generic definitions,
remain forbidden. The base prelude's functions of a name take part in the set a bare call of it
resolves over, so a module-level function named like one joins it under these rules (FN-15).

**Rejected.** Overloading on the **result** type — a call could not be resolved in isolation,
breaking left-to-right typing. An explicit per-type **dispatch-table** value — redundant with
the symbol the compiler already mangles, and not zero-cost at the call site. A new
**`overload` keyword/attribute** — the signature distinction is already visible, so a marker
only adds ceremony.

---

## Foreign linkage and ABI

### FN-8. FFI — importing external symbols via `@extern`
*spec: Functions §1.5, §6; Modules §7.1; ABI appendix (150)*

**Why.** Calling foreign code needs only the symbol's contract, not its body. So an
`@extern` declaration (a linkage-cluster *attribute*, not a keyword) gives a signature plus
ABI with no body — telling the compiler the symbol is external, to be called with this
ABI/signature and resolved at link time. The external name defaults to the declared name
(by the same mirroring as FN-3) or is set exactly with `@extern("name")` for differing or
foreign-mangled (e.g. C++) symbols; `@export("…")` is reserved for *our* exports, never for
import, keeping the two directions distinct. `@abi(c)` is the common denominator of FFI —
other languages are reached through the C ABI, C++ via mangled-name import. Linking itself
(static/dynamic libraries, paths, flags) is driven by the **manifest** — where the
static-vs-dynamic choice is a first-class **per-library link mode** (MOD-9), not an opaque
flag — and relocation/TLS
operands appear at the asm level as per-arch UFCS decorators (`sym.plt()`, `sym.gotpcrel()`,
…) that *lower to* the GAS spellings rather than being surface syntax — so there is no
`@`/`:`/`%` in the source. Header/bindgen import is left to future tooling.

An `@extern` binding is a function for FN-10 like any other: a non-variadic `@extern` whose
selector is the target's default convention (`@abi(c)` — `c` names the default wherever it
exists — or no `@abi`) may be taken as a function value, its word the external symbol's
address; any other selector is FN-10's diagnostic, and a C-variadic `@extern` has no fn-type.
So a C callback (a `qsort` comparator, a signal handler) is passed as a value with no wrapper.
*Superseded:* "an `@extern` cannot be used as a first-class function value" (Modules §7.1) —
the ban had no reason once FN-10 fixed the convention of every function value: the foreign
symbol's address is a code address of exactly that convention. *Rejected:* a wrapper function
around each foreign callee (a hidden extra frame for nothing, I2).

### FN-9. ABI per-target — the convention is data, total over supported targets
*spec: Functions §6; ABI appendix (150)*

**Why.** The ABI-as-value choice (FN-5) is only implementable without guessing if the
*data* it reads is fully pinned. So the appendix fixes the **`Abi` schema** (the argument/
return registers, callee/caller-saved sets, stack alignment and growth direction, red zone,
shadow space, aggregate-by-value cutoff, the syscall number register, varargs variant, …) —
data against which the passing modes of FN-5 are lowered — and the **default-ABI as a total
function of `arch+os+env+features`** in three steps (per-arch base, container/OS exceptions,
the FP subvariant from env/features). Totality is deliberately scoped to the **supported
targets** (the canonical triples), not the whole Cartesian product: an unsupported
combination is a Config diagnostic, never an improvised convention. `@abi(…)` takes an ABI
*value by name* — **string shortcuts are rejected** (strings remain only for external/linker
symbol names like `@extern("…")`/`@export("…")`), and the selector is `Conv(Abi) | Naked`,
where `naked` is a *sentinel* "no-lowering" mode (not a convention, fills no schema). A
naked function therefore has no Alatyr-level interface: it declares **no parameters and no
result**, is **not callable** from Alatyr code, and is **not** a function value (FN-10); it is
reached only by a raw `call` / `jmp` (its symbol as an instruction operand), as the entry, or
by the hardware, and its frameless body has no stack slots (locals `@reg(name)`-pinned).
*Rejected:* parameters or a result on a naked function, or an Alatyr call to one — with no
convention, the compiler could only guess where the arguments go (FND-3), or the text would
promise a lowering that "no lowering" denies (I1). The
schema carries defaults so per-target tables list only differences. The **syscall ABI** is a
bodyless declaration (the trap is the implementation, like `@extern`, and only under
`unchecked`) with a fixed positional parameter→register mapping and register-width
integer/pointer operands only — its result is `isize` because the Linux convention returns
**`−errno`** in the result register, so a signed register-width value is the natural carrier;
it is specified per-arch for Linux plus FreeBSD, while
Windows and macOS (neither has a stable public syscall ABI) and freestanding/unlisted OSes
reject it with a located diagnostic — further OSes being additive. Windows and macOS are
treated alike: their syscall numbers change between OS releases without notice, and the
platform's own interface — through which entry and exit already go (ABI appendix §3.3) — is
its library (`kernel32`, `libSystem`), reached by `@extern` / `@abi(c)`. A convention over
numbers the platform does not promise would be a version-coupled, silently breakable surface
(I1/I3). Completeness (I4) is untouched: the raw trap (`syscall()` / `svc(0x80)`) stays
writable as an instruction intrinsic under `unchecked`. **Rejected:** allowing a version-coupled direct
syscall on macOS (silent breakage on an OS update; a second path beside `libSystem`).

---

## Function-value types and type erasure

### FN-10. The function-value type — `fn(T…) -> R` (a code-pointer type)
*spec: Functions §1.5, §6.2; Grammar §3.3, §3.6*

**Why.** FN-6 graded function values into three representations — bare code-pointer,
static closure, `dyn` — and Functions §1.2 fixed the non-capturing case as a pointer-width
**code pointer**. But the grammar had **no type spelling** for a function value:
`type-atom` admitted `ident` / `path` / the aggregate literals / `T(...)` / `ptr(...)` /
`brand(...)`, and `fn` was a **value** introducer only (`fn-value ::= fn-sig block`). So a
program could not annotate a binding, parameter, or struct/array/tuple field as "a function
of signature S" — a callable could travel only through generic monomorphization (a
`T : type` parameter). That blocks **storing** a function value in a data structure, and it
is the missing prerequisite for the type-erased `dyn` (FN-11), which must name a function
signature to erase over. This entry adds the type (a FND-3 gap: a representation was fixed
with no way to write it).

The type of a **non-capturing** function or non-capturing lambda is written **`fn(T0, T1,
…) -> R`** in **type position** — the bodyless signature, with no `{ … }` block (which is
exactly what distinguishes it from the `fn(…){…}` value-expression of §1.1). Its
**representation is one machine word — a code address** (I1/I2): a value of this type can
be **bound, passed, returned, stored** (in structs, arrays, tuples), and **called**
(`f(args)` = one indirect call), with **no** environment and **no** allocation. Taking a
top-level function or a non-capturing lambda yields such a value. It fits the one-language /
no-magic model: an ordinary type (no tier), `@`-free (it is a type, not an attribute),
visible cost (one word + one indirect call).

Sub-choices (resolved the Alatyr-consistent way — FND-3, no guessing):
- **Parameter directions are part of the type.** A parameter entry is an optional direction
  (`in` default / `out` / `in out`) followed by a **type**, with **no name** (a type needs
  no parameter names): `fn(u64, u64) -> u64` is the all-`in` common case,
  `fn(u64, out u64)` types a function with a named-`out` result. Two function values share
  a type only when their directions, parameter types, and result all match — directions
  drive the ABI (FN-4/FN-5), so they belong to the type.
- **`-> R` is optional** — present projects an anonymous output `R`; absent is a
  **procedure** (no result), mirroring the optional `->` on a `fn-sig` (Functions §3.5). A
  named-`out` result is expressed by an `out`-directed parameter entry.
- **This is not the generic *callable* constraint.** `fn(T…)->R` is a concrete one-word
  code-pointer *type*; the generic-`callable` predicate (FN-6) is a comptime structural
  check that also admits **static closures** for monomorphization. The two coexist — the
  fn-type stores a homogeneous code pointer, the predicate abstracts over any callable.
- **A function value has the target's default convention.** The type carries no calling
  convention (`@abi` on a type is forbidden, TYP-7), so an indirect call through a value
  taken of an `@abi(naked)` / `@abi(entry)` / `@abi(syscall)` / user-`Abi(...)` function
  was undefined. A function value — of `fn(T…)->R`, and the `code` of a `dyn` (FN-11) — may
  therefore be taken **only** of a function whose selector is the target's default
  convention (ABI appendix §2, the one `c` names): no `@abi`, `@abi(c)`, or `@abi(name)`
  with the prelude name of that same convention on that target. Any other selector — the
  sentinels, `syscall`, a user `Abi(...)` (by name, never by field comparison), a
  non-default prelude convention such as `sysv` on Windows — is a located Semantic
  diagnostic; on `Container.com` (default `naked`) no function value exists at all. So every
  indirect call uses the default convention by construction, and Functions §6.2 reads: a
  direct call uses the callee's declared convention, an indirect call the default. The
  default convention lowers Alatyr's own passing modes (`out`, `in out`, slices) against
  the same `Abi` value whatever the spelling, so "default" and `c` never diverge where both
  exist. A callable specialized through the generic callable constraint (a `@require`
  predicate, TYP-12) is called directly and is unaffected. Low-level code reaches a
  non-default function through the existing raw surface — its symbol as an instruction
  operand and a raw `call` / `jmp` (Assembly §2; Control Flow §2.3).
- **Deferred, additive:** the convention **in the type** (e.g. `@abi(X) fn(T…)->R`). It
  passes the PRIN-2/FND-6 test — added later, every existing function type keeps meaning
  "default convention", so no v1 program changes meaning or stops compiling.

**Rejected.** The convention in the type **now** — new syntax, lifting the type-target
`@abi` ban, and a wider type identity, all for a rare case the raw surface already serves
(PRIN-1); it stays available as additive growth. Calling a non-default function through a
value **silently with the default convention** — hidden wrong behaviour that compiles (I1/
I11); the diagnostic makes the limit visible instead.
Reusing the named `fn-sig` (with parameter *names*) as the type — a type has
no use for names, and printing them invites the reader to think they are significant. An
`@`-attribute spelling — `@` is **compile-time attributes only** and never denotes a
runtime representation (the code-pointer word *is* a representation), so a keyword-headed
type form is the correct vehicle. A pointer-to-function spelling `ptr(fn …)` — a function
value already **is** a code address (Memory §4 / §1.2), and wrapping it in `ptr(T)` would
imply a further data-dereference that code does not have (Types §7, the raw-code-address
discussion).

### FN-11. The `dyn` type-erased closure — `dyn fn(T…) -> R` over explicit storage
*spec: Functions §1.6, §10; Memory §6.3, §5.3.1; Grammar §2.3, §3.3, §3.6 · owner decision
  2026-11-16, spec#152*

**Why.** FN-6 named the third function-value level — a **type-erased `dyn`**, a fat value
`{code, env}` that lets **different capturing closures share one runtime type** (uniform
storage, dynamic dispatch) — and Memory §6.3 / Functions §1.2 fixed its **representation**
(a code pointer + an environment pointer, environment in explicit storage, an indirect
call). But the **surface was undefined**: `dyn` was not a lexeme, the grammar had **no**
`dyn` type spelling, no construction form, and no call form — so §6.3 was a representation
clause an implementer could not realize without **inventing** syntax (a FND-3 gap that
blocked storing heterogeneous closures at all). This entry pins the surface, building on the
function-value type (FN-10).

**Type.** `dyn fn(T0, T1, …) -> R` — the **`dyn` keyword** prefixing a function-value type
(FN-10). Its representation is a **two-word fat pair** `{code, env}`: a code pointer plus a
pointer to the captured environment. Visible cost: two words + one indirect call. `dyn` is
a **keyword type-constructor** (like `ptr` / `struct`), **not** an `@`-attribute — it
changes the **runtime representation** (a fat pointer + dynamic dispatch), and `@` is
compile-time attributes only (never a runtime representation), so a keyword is the correct
vehicle.

**Explicit storage (I3).** The environment lives in **explicit, user-provided storage** — a
user place, a region/arena slot, or an allocation the `dyn` value **borrows** — **never** an
implicit heap box (this deliberately differs from a `Box<dyn>`-style hidden allocation). The
`dyn` value's validity is **bounded by that storage's extent** and enforced by the
**existing escape / second-class machinery** (Memory §5.3.1): the `dyn` is a borrow of its
env storage and MUST NOT escape it — a **stack** env makes the `dyn` scoped to the frame; an
**arena/allocation** env lets it live as long as that region (and be stored where the region
outlives). No new lifetime discipline is introduced.

**Construction — `dyn_over`.** A prelude word-function (a builtin, OP-1; the name echoes
`arena_over`, MEM-3 — "*X* over caller-provided storage"): `dyn_over(ptr(store))`, where
`store` is a **named place** holding a **static closure** (Memory §6.2 — a concrete
aggregate of captures + the known function). It yields the fat pair
`{code = <the adapter monomorphized for `store`'s concrete type>, env = ptr(store)}`, typed
`dyn <store's call signature>` and assignable to a compatible `dyn fn(T…)->R` binding. The
**storage is explicit in the syntax** (the named place and its address `ptr(store)`), so
the environment's location and lifetime are recoverable from the closed package
(I3 / MEM-5's closed-package reading). The `code` adapter is a compiler-synthesized
monomorphic wrapper — a documented, transparent lowering (I1); the env-pointer mutability
flows from the `ptr(…)` / `ptr(mut …)` form, and **Memory §4.4 decides which form the
place admits**: the builtin takes an ordinary address-of, with no carve-out from monotonic
permissions, so `ptr(mut store)` over an immutable `store` is ill-formed there as it is
anywhere else, while `ptr(store)` is admissible over any place — Memory §4.4 permits a
read-only pointer to a mutable place. `ptr(store)` is therefore the **canonical** spelling:
Memory §4.4 admits it over every place, so it is the one form that never depends on the
place's mutability. `ptr(mut store)` is admissible only over a writable place, where the
program chose a writable env. Either way the adapter only reads `env`: the capture slots
are immutable (MEM-14, spec#154), and a writable env does not make them writable.

*Refined 2026-11-16 (spec#152, owner decision): the canonical spelling was `ptr(mut store)`
here and in every chapter that cited it — the Stdlib appendix alone spelled `ptr([mut] store)`,
which this makes exact — and the Functions §1.6 example declared `store := fn(…)` (immutable
under Memory §3.1) beside it, taking `ptr(mut …)` to a place Memory §4.4 says yields only
`ptr(T)`. The spelling moves to `ptr(store)`; Memory §4.4 stays unconditional. Rejected:
keeping `ptr(mut store)` and declaring the example's store `mut` — that makes the marker
boilerplate the callee dictates rather than a fact the program chose, and Memory §3.1's
opt-in is meant to say the program made this writable; note the rejection is of making `mut`
*mandatory* there, not of writing it over a genuinely `mut store`, which Memory §4.4 permits
and this keeps; and carving `dyn_over` out of Memory §4.4 — a MUST-level exception for one
builtin invites the next.*

**Call — `d(args)`.** The ordinary postfix call (Grammar §3.4), no new form: for a
`dyn`-typed callee it lowers to an **indirect call through `code`**, passing `env` as the
leading environment pointer to the adapter — two-word cost, one indirect call, nothing
hidden (I3). The adapter has the target's **default convention**, and `dyn_over` over a
static closure whose function carries any other selector is the FN-10 diagnostic — the
same rule for the same reason: the type names no convention.

Fits: I3 (explicit storage, no hidden box), one language (an ordinary type, no tier),
visible cost. **Resolves the §6.3 SPEC-BLOCKED gap** (representation was decided, surface was
not).

**Rejected.** A `Box<dyn>`-style **implicit heap allocation** of the environment — hides an
allocation (I3) and forces an allocator where none is wanted. A `dyn(fn(A)->B)` prelude
**type-function** (parsed via `type-atom "(" args ")"`) instead of a `dyn`-keyword prefix —
it would read as an ordinary generic instantiation yet denote a distinct runtime
representation (fat vs thin), blurring the code-pointer/fat-pair distinction the cost model
must keep visible; the keyword makes the representation switch **loud**. An `@dyn` attribute
— `@` is compile-time attributes only, never a runtime representation. Deriving the env
storage implicitly (a hidden box, or a compiler-chosen arena) — against I3; the storage is
named by the programmer.

### FN-12. `@abi(entry)` — the platform entry prologue is a selector, not a hidden crt0
*provenance: refines FN-5/FN-9 (ABI is a value; per-target conventions) and TOOL-12 (`startup =
raw` owns the process entry) · spec: ABI appendix §3.1, §3.3; Manifest appendix §3.2; Stdlib
appendix §7*

**Why.** Under the default `startup = raw` (TOOL-12) nothing runs before the entry function, and the
per-platform entry contracts do not resemble each other: on ELF the kernel leaves `argc`, `argv`, `envp`
and `auxv` **on the stack** and there is nowhere to return to; on PE the loader passes **nothing** and the
command line must be fetched (`GetCommandLineW`) while exit goes through `ExitProcess`; on Mach-O `dyld`
calls the entry **like a function** with `argc, argv, envp, apple[]` in registers and uses its return value
as the exit status. So "write `_start` yourself" means writing three different programs, and the library's
`args`/`env` (Stdlib appendix §7) are unimplementable in the general case because a `naked` entry drops the
state that carries them. The alternative — a stdlib-supplied crt0 linked in silently — is exactly the hidden
code I3 forbids, and it would make every program pay for a runtime it may not want.

**The rule.** A third **ABI selector** joins `Conv(abi)` and `Naked`:

```alatyr
AbiSelector := enum { Conv( Abi ), Naked, Entry }
```

`@abi(entry)` marks a function as **the process entry** and makes the compiler emit the **per-target entry
prologue/epilogue** enumerated normatively in the ABI appendix (§3.3): recover the platform's entry state,
record it where `args`/`env` can read it, establish a call-ready frame, call the body, and terminate the
process with its result. The function is written as an **ordinary** function that declares **no
parameters** — `fn()` or `fn() -> i32`, whose result is the process exit status — because the entry state is
a per-target fact the prologue captures rather than an argument list that would differ per platform. One
source form therefore works across ELF, PE and Mach-O, and what the prologue does is documented per target
rather than inferred (I1: the cost and the shape are predictable from the source plus the table). What it
records is a **named, documented static**, emitted only when `args`/`env` are reachable, so the cost is
visible and zero when unused (I2/I3).

The selector is **opt-in and visible at the declaration** (*amended by TOOL-31:* on the declaration
`Target.entry` names it is implicit wherever it applies, and `@abi(naked)` opts out): `@abi(naked)` remains available and remains the
right choice for freestanding entries, where the reset vector, the stack pointer and the linker script are
the programmer's business and no generic prologue could be correct. Because `@abi(entry)` is what saves the
entry state, `args`/`env` are available exactly when the program's entry carries it — an `@abi(entry)` entry
or `startup = libc`; calling them otherwise is a Semantic diagnostic naming the entry, not a silent empty
result.

**Rejected.** A stdlib-linked crt0 that calls a magic `main` — hidden code in the artifact (I3), and it
forces a runtime on programs that want none; it also re-creates the `_start`/`main` name coupling TOOL-12
removed. (*Amended by TOOL-31:* `main` is now the default `entry` name; what stays rejected is the
stdlib crt0, since the prologue `@abi(entry)` emits is per-target and documented, not a linked runtime.) Leaving every entry `naked` and dropping `args`/`env` to additive — the platform state is available
only at entry, so dropping the prologue drops the capability permanently, and each program would re-derive
three platform contracts by hand. A dedicated `@entry` **attribute** instead of an ABI selector — the thing
being selected *is* a lowering mode for a function's frame and return, which is precisely what `@abi`
already selects (`naked` is one); a second attribute for the same axis is the duplication OP-1 rejects.

### FN-13. A non-literal template argument to a comptime-variadic is a valid call, rendered as one fragment — compiler#1443
*provenance: refines FN-5 (variadics) and the `{}` template trigger of Functions §7.1 ·
  spec: Functions §7.1; Stdlib appendix §2.7*

**Question.** §7.1 says the template trigger is a **literal** argument to the first fixed `str`
parameter (the parameter is named by type since STD-5), and that
"a non-literal first argument is **not** a template (outside v1)". It does not say whether
the **call** is then valid. `print(s, 1)` with `s` computed: ill-formed, or a call that
simply does not template? One fixture sat on the gap, and the compiler's existing behaviour
was to refuse.

**Decision.** **The call is valid.** With no template there are no holes to interleave, so
the pack the body walks is `[s, arg0, …, argN]`: the leading value is **one fragment** — `format` / `print` render
it as its bytes by the v1 hole set (Stdlib appendix §2.7; STD-7) — and the remaining arguments follow it in their own order. A
user-defined comptime-variadic therefore sees one pack of fragments in both cases. What stays forbidden
is the *template reading*: no hole-splitting, no `{{`/`}}` unescaping, no hole-count check —
there is no literal to split. §7.1 states both halves, because the sentence "is not a
template" was being read as "is not callable".

**Rejected.** *Refusing the call with a diagnostic.* It is the smaller change and keeps the
existing diagnostic, and it hides nothing. It was rejected because it makes an ordinary
program ill-formed when the call has one obvious meaning: printing a computed string is
what authors write, and "is not a template" never meant "is not callable". (What I3 forbids
is the earlier compiler's behaviour, which dropped the call with no diagnostic. Both options
end that.)

**Consequences.** §7.1 gains the sentence, and Stdlib appendix §2.7 (which said "a
non-literal template is outside v1") now says a non-literal is never split and points at it. The compiler fixture `reject_variadic_print_nonliteral`
(`print(t)` with `t : str = "hi\n"`, then `return 7`) becomes a positive one: it prints `t`'s
bytes and exits with 7, rather than being refused. The rule is uniform for any
comptime-variadic with a fixed `str` parameter, so no per-function exception is introduced, and the
existing advice in the same paragraph stays valid as advice about *templating*: a `str` taken
in a fixed parameter after the first `str` one, in the pack, or passed as a runtime value, is
not split. A runtime value in the template's place becomes the pack's first fragment, as decided
above.

**Refined (FN-18).** A function's own template parameter, passed beside its forwarded pack when that
function's call was templated, counts as the literal (Functions §7.1). Every other non-literal in the
template's place stays untemplated, as above.

### FN-14. A comptime-variadic's pack name is not a value — spec#155
*provenance: refines FN-5 (variadics) · spec: Functions §7.1, §10 item 8; Comptime §8.3; Stdlib
  appendix §2.7 · owner decision 2026-11-16, spec#155*

**Question.** Functions §7.1 said the trailing arguments of `args : ...` are collected into a comptime
tuple that the body walks with `comptime for`, and nothing about the name `args` anywhere else. So
`outer := fn(args : ...) -> u64 { inner(args) }` had three readings: the pack **spreads** into `inner`'s
pack (A), it is **one** tuple argument (B), or the name is **not a value** and the use is ill-formed
(C). The compiler ran the program to 0 or 20, matching none of them (compiler#1698).

**Decision (owner, 2026-11-16).** **C.** The pack name MAY appear only as the collection of a `comptime
for` (a `for` already comptime in a comptime context included). Every other use — a call argument such
as `inner(args)`, an operand or any other expression, a binding, a store, a return — is ill-formed, with
a located Semantic diagnostic at the use. The elements the loop binds are values and are used freely.
`args…` with an ellipsis in the chapters (`print(t, args…)` writes what `format(stdout, t, args…)` writes) is
meta-notation, not a forwarding a program can write.

**Why.** The pack is a compile-time list of arguments, not data the program holds: walking it is the
one thing §7.1 defined, and C keeps it to that. It is the narrowest answer and the only one that can
grow: spreading (A) can be added later without breaking any v1 program (I10), because every program it
would give a meaning to is ill-formed under C. A or B, once chosen, could not be swapped for the other.

**Rejected.**
- *B — the pack name is one tuple argument.* Forwarding becomes inexpressible (a generic wrapper cannot
  re-spell its callers' arguments), and the natural `inner(args)` fails with a type error inside
  `inner` — a tuple added to a number — far from the call that caused it.
- *A — the pack spreads.* A pack name would behave unlike a comptime tuple of equal contents passed the
  same way (a named tuple `t` stays one argument in `inner(t)`), and mixed forms (`inner(args, x)`,
  `inner(x, args)`) need rules of their own. It remains a possible future extension, compatible under
  I10 for the reason above.

**Superseded in part (FN-18, owner decisions 2026-12-02 and 2026-12-03).** The pack name MAY also be forwarded, as the
last positional argument of a call to a comptime-variadic, where it is the callee's whole pack. Every
other use stays ill-formed.

### FN-15. A module-level function named like a base-prelude function joins its overload set — spec#166
*provenance: refines FN-2 (scope, cross-scope shadowing), FN-7 (overload sets) and SYN-2 (built-ins
  are prelude names); completes MOD-16 · spec: Declarations §6.1, §10 item 7; Functions §1.4, §10
  item 10; Stdlib §1; Modules §8; Grammar §2.3; Stdlib appendix §2.6 · owner decision 2026-11-22,
  spec#166*

**Question.** SYN-2 makes the built-ins (`len`, `eq`, `lt`, `hash`, `bitcast`, `shl`, …) ordinary
identifiers, so a program may declare one at module level, and Stdlib §1 injects the base prelude
unqualified. Nothing said into which scope. If the prelude is an enclosing scope, a module-level `len`
**shadows** the prelude's; if not, it **joins** the prelude's overload set. The readings part on a call
the program's function does not accept — `len := fn(x : u64) -> u64 { x }` beside `len(xs)` on a slice
is ill-formed under the first and the prelude's `len` under the second — and on an identical signature.
Functions §1.4 and Stdlib appendix §2.6 already relied on the second for `eq` / `lt` / `hash` without
stating it as the prelude's scope (found by compiler#1434).

**Decision (owner, 2026-11-22).** The base prelude is **not** an enclosing scope. A module-level function
declaration named like a base-prelude function **joins** that name's overload set; it does not shadow
the prelude function. Built-in functions always take part in resolving a bare call of their name beside
the program's declarations: where the name resolves to a module scope's function bindings, the
module's own or an ancestor's (MOD-16), the prelude's functions of the name join them; where no scope
binds it, the prelude's functions resolve it alone. The joined set obeys FN-7 as one scope's set does.
Overload identity is FN-7's **parameter signature**, the ordered list of value-parameter types, so a
program function whose parameter signature equals a concrete prelude function's is **ill-formed**, a
redefinition error located at the program's declaration, not a replacement (`panic := fn(in msg : str)
-> Never { … }`). Because FN-7 admits one generic definition per name, so is a program's generic
definition of a name the prelude defines generically. A concrete program function beside a generic
prelude one is FN-7's generic-default + concrete-override, so a type's own `eq` serves `==` on that type
while every other type keeps the structural default. A module-level non-function binding of such a name,
a binding of one in an inner scope, and a qualified path to one are not settled here (spec#173).

**Why.** It is the only reading consistent with MOD-16 without an exception. MOD-16 makes cross-scope
shadowing hide the whole name. Were the prelude the outermost scope, a module declaring `eq` for `Money`
would lose `==` on every other type, and the structural derives of Stdlib appendix §2.6 and Functions
§1.4 would need an `eq` / `lt` / `hash` exception, two rules where one serves. It keeps SYN-2 whole:
built-ins stay ordinary names a program may use. It satisfies I3: which function a call selects is
visible from the signatures in the program and the prelude catalog, by the one FN-7 rule.

**Rejected.**
- *A — the prelude is the outermost scope, and a program declaration shadows it.* By MOD-16 a shadowing
  binding hides the whole name, so declaring `eq` for `Money` would hide the structural `eq` from every
  other type in that module; keeping the derives working would need an exception for `eq` / `lt` /
  `hash`.
- *C — declaring a base-prelude name is forbidden.* It contradicts SYN-2, under which built-ins are
  ordinary names and not reserved words, and it breaks the per-type `eq` / `hash` override the derives
  rest on.

**Consequences.** Declarations §6.1 states the rule and replaces its open marker; Functions §1.4 says the
prelude's functions take part; Stdlib §1, Modules §8, Grammar §2.3 and Stdlib appendix §2.6 point to it;
both conformance lists follow. MOD-16's note that the prelude question is separate now points here.

### FN-16. A short call that could omit either the allocator or a defaulted parameter is ill-formed — spec#171
*provenance: refines FN-5 (defaults, named arguments) and MEM-5 (allocator elision), which each
  let a call omit an argument but never said which one a call omits when both apply · spec:
  Functions §5.3, §5.5, §10 item 6 · owner decision 2026-11-22, spec#171*

**Question.** Positional arguments bind by position (Functions §5.3); an allocator parameter may be
elided and filled from the ambient (§5.5), and the UFCS note there says an elided one takes no
position; a defaulted `in` parameter may be omitted (§5.1). With
`dk := fn(ar : ptr(mut alloc), k : u64 = 7) -> u64 { k }`, does `dk(ptr(mut other))` inside
`alloc::with(amb)` bind `ar = ptr(mut other), k = 7`, or elide `ar` and bind `k = ptr(mut other)`?
Both readings bind every parameter, so the meaning and the well-formedness of the call hang on the
answer. The compiler read it both ways at once: `dk(42)` outside `alloc::with` ran 7, and the call
inside ran 131, the ambient's address read as `k` (compiler#1831, compiler#1822).

**Options.**
- **A.** Refuse the call whose omitted argument could be either.
- **B.** Elision first: with an ambient in scope, the written arguments skip the allocator.
- **C.** Position first: the allocator is omitted only when the arguments do not reach its position.

**Decision (owner, 2026-11-22).** **A.** A free call to a callee with one allocator parameter `a`,
not named at the call, and no comptime type-parameter has a **written** reading (`a` takes its
position) and an **elided** reading (`a` takes none, and the positional arguments bind the other
parameters in order). A reading is viable when its arguments all bind (a trailing variadic is always
bound, possibly to no arguments), nothing is bound twice, and each parameter it leaves unbound may
be omitted (a default, an `out` by projection, or `a`). One viable reading is the binding; two that
bind alike — the arguments stop before `a` — are one binding with `a` elided. When both are viable,
bind differently, and the written reading omits a defaulted `in` parameter the elided reading binds,
the call is ill-formed, with a located Semantic diagnostic that names `a` and that parameter. The
readings depend only on the parameter list and on the count and names of the arguments — never on
their types or on whether an ambient is in scope. Both intents stay expressible: write the default
(`dk(ptr(mut other), 7)`) to pass the allocator, or name the defaulted argument (`dk(k = 42)`) to
take the ambient.

**Why.** No guess (I1, I3, FND-3): when the source does not say which argument it omits, a reader
cannot predict the binding, and two implementations would differ. Deciding by count and names, not
by types or the ambient, keeps the classification readable from the signature and the call and the
same in every scope. A refusal is the one answer that can grow: B or C can be adopted later without
breaking a program, because every call either would give a meaning to is ill-formed now (I10).

**Rejected.**
- *B — elision first.* The same call would mean different things inside and outside
  `alloc::with`, and an allocator passed explicitly inside one silently binds the next parameter:
  measured in the compiler as 131 and 251 instead of 7 (compiler#1831, compiler#1845).
- *C — strictly positional.* An allocator first in the parameter list — the §5.5 library
  convention, `f(a, …)` the fully explicit form — could never be elided while any later parameter
  has a default.

**Not settled here.** Readings that differ in an `out`, a callee with several allocator parameters
(spec#175), and the receiver call `recv.f(…)` (spec#176). Readings that differ through a trailing
variadic are FN-19. How the readings extend to a callee with a comptime type-parameter is FN-17
(spec#201); which parameter types are allocator parameters is MEM-15 (spec#177).

### FN-17. The callee's signature decides which type-parameters a short call writes — spec#201
*provenance: extends FN-16 (whose readings were scoped to a callee with no comptime type-parameter)
  and reads MEM-15, whose generic spelling `(A : alloc, in a : ptr(mut A))` infers `A` from the
  elided argument · spec: Functions §5.5, §10 item 6; Comptime §3.3 · owner decision 2026-12-02,
  spec#201; revised by the owner 2026-12-02 (revision 1.14.0)*

**Question.** A comptime type-parameter may be written at the call (`max(u64, a, b)`) or left to
inference (`max(a, b)`, Comptime §3.3); it is neither a written argument nor one of the parameters
FN-16 lets a call omit. For `push := fn(T : type, in ar : ptr(mut alloc), v : ptr(mut Vec(T)), x : T)`
and `with_capacity := fn(T : type, a : ptr(mut Arena), cap : usize) -> Vec(T)`, does `T` take a
position in FN-16's readings, and how many readings do `push(ptr(mut v), 5)` and
`with_capacity(u32, n)` have? Without an answer, no short call to a generic callee is defined.

**Options.**
- **(a)** Every type-parameter is inference-only in an elided call; a call that writes one writes the
  allocator too.
- **(b)** Type-parameters and the allocator are each written or omitted independently (up to four
  readings).
- **(c)** No elision for a callee with a comptime type-parameter other than `A`.
- **(d)** The signature decides: a type-parameter that occurs in a runtime parameter's type is
  inferred in both readings; one that occurs in none is written in every call, at its position.

**Decision (owner, 2026-12-02, revised the same day).** **(d).** Whether a call writes a comptime
type-parameter is decided by the callee's signature alone:
- a type-parameter that occurs in the type of at least one runtime parameter — `A` included, inferred
  from the supplied ambient (MEM-15) — is **inferable**: in both of FN-16's readings it is not
  written and takes no position;
- a type-parameter that occurs in no runtime parameter's type — only in the `->` result, say — is
  **non-inferable**: every call writes it positionally, in declaration order, at its position among
  the parameters, and in the elided reading the allocator still takes no position.

FN-16's readings therefore count the non-inferable type-parameters plus the runtime parameters, and
never depend on the argument types or kinds, nor on whether an ambient is in scope.
`with_capacity(u32, n)` binds `T = u32`, elides `a` and binds `cap = n`; `push(ptr(mut v), 5)`
elides `ar` and infers `T`. A call that writes the allocator may also write the inferable
type-parameters: its **type-writing binding** binds the positional arguments to the parameters in
order, every type-parameter and `a` included — `push(u64, ptr(mut a), ptr(mut v), 5)`,
`map(u64, u64, ptr(mut ar), s, f)`. It is viable when it meets a reading's viability test, binds
every type-parameter and binds `a`; it is the call's binding when it is viable and neither reading is,
and FN-16's rules choose when it is not viable. `push(u64, ptr(mut v), 5)` has the written reading
only, which binds `ar = u64`, so the call is ill-formed. A call that names `a` beside a trailing
variadic has no type-writing binding (FN-19).

**Why.** The library is written this way. Every container constructor in the compiler's
`lib/alloc/` and `lib/std/channel.al` has the shape `fn(T : type, a : ptr(mut Arena), cap : usize)
-> Vec(T)`, with `T` only in the `->` result, and every benchmark and test writes
`alloc::with(ar) { v := vec::with_capacity(u32, n) }`. That is the most frequent allocating call in
the code base, so it decides (PRIN-4). A type-parameter that only the `->` result mentions cannot be
inferred, so writing it is no choice the call makes, and the readings stay readable from the
signature and the argument count. The type-writing binding is kept, as decided with this revision,
because the tests already write `alloc::vec::map(u64, u64, ptr(ar), s, f)` and
`alloc::vec::filter(u64, ptr(ar), s, gt2)` (quoted as written; whether `ptr(ar)` gives
`ptr(mut Arena)` is spec#216), and the fully explicit form stays expressible (I1, CG-11).

**Superseded.** Revision 1.13.0 decided **(a)**: every type-parameter was inference-only in an
elided call. With 1.13.0's MEM-15, writing `u32` forced writing the allocator, so the main library
idiom became ill-formed, against PRIN-4. The owner revised it before any compiler pinned 1.13.0.

**Rejected.**
- *(a) inference-only type-parameters in an elided call (1.13.0).* It makes the main library idiom
  `vec::with_capacity(u32, n)` ill-formed: `T` occurs only in the `->` result, so it can never be
  inferred, and writing it forced the allocator.
- *(b) written or omitted independently.* It is a harder rule with more ill-formed calls, and telling
  a written type from a value needs the argument's kind, which FN-16 avoids on purpose.
- *(c) no elision for a generic callee.* It cuts the ambient allocator off from the library
  containers (`Vec(T)`, `HashMap`).

**Not settled here.** A call where the type-writing binding and one of FN-16's readings are both
viable — with `f := fn(A : alloc, in a : ptr(mut A), k : u64 = 7)`, `f(Arena, p)` fits `A = Arena,
a = p` and the written reading `a = Arena, k = p` (spec#206). No binding writes only some of the
inferable type-parameters: such a call is bound by count like any other and is ill-formed unless the
count fits a binding above; whether it gets one of its own is spec#206's. Nor is a callee with a
comptime parameter that is not a type, which is neither a type-parameter nor a runtime parameter
(spec#208), nor a call that names a type-parameter, `push(ptr(mut v), 5, T = u64)` (spec#206).

### FN-18. A comptime-variadic's pack may be forwarded, as written, as the whole trailing argument (spec#175)
*provenance: supersedes FN-14 in part (a pack name was only a `comptime for` collection) by its
  option A, narrowed; refines FN-13 and Functions §7.1's template trigger for a forwarded template;
  reads FN-16 and spec#175 item 2 · spec: Functions §5.5, §7.1, §10 item 8; Comptime §8.3; Stdlib
  appendix §2.7 · owner decisions 2026-12-02 (forwarding) and 2026-12-03 (its details)*

**Question.** FN-14 made the pack name not a value, so a function could not pass its trailing
arguments on: `log := fn(fmt : str, args : ...) { print(fmt, args) }` was ill-formed, and a wrapper
over `print` or `format` had to walk the pack itself and re-implement the rendering. FN-14 recorded
spreading (its option A) as a compatible later extension. What a forwarded pack binds, and whether
the template a call was given reaches the function the pack is forwarded to, were never defined.

**Decision (owner, 2026-12-02; details 2026-12-03).** **`log := fn(fmt : str, args : ...) { print(fmt, args) }` is
well-formed, and `log("x = {}\n", 5)` prints `x = 5`.** Forwarding passes the arguments as written;
the format template (Functions §7.1) is applied only where a function walks the pack. A template
parameter whose own call was templated counts as the template literal when, and only when, it is
passed together with the forwarded pack; `print(fmt)` alone inside `log` is not reinterpreted, so no
program valid today changes meaning. A pack may appear only as the whole trailing argument to a
comptime-variadic callee.

**Derived (not the owner's wording).**
- *Where the name may stand.* Besides a `comptime for` collection, a function's own pack name MAY be
  the **last positional argument** of a call whose callee is a comptime-variadic (§7.1), with nothing
  after it and no other pack in the call. Everything else FN-14 refused stays refused: an operand, a
  binding, a store, a return, a named argument, a pack before another argument, and a pack passed to a
  callee that is not comptime-variadic (a slice variadic, §7.2, a C variadic, §7.3, or a fixed-arity
  function).
- *What it binds.* "The whole trailing argument" is read as the argument to the callee's variadic
  parameter — the "trailing arguments" Functions §7.1 says the pack names: the forwarded elements are
  exactly the callee's pack, in order, and never bind a fixed parameter. The arguments written before
  the pack bind the callee's other parameters by §5.3 and §5.5, and the pack takes no position among
  them. So `accum(args)` to
  `accum := fn(base : u64 = 40, rest : ...)` takes `base`'s default, and the same call to
  `fn(base : u64, rest : ...)` is ill-formed (missing `base`) whatever the pack holds.
- *"As written".* The elements are the arguments of the call that built the pack, with their types
  and values. They are not the segments a template split into: inside `log`, `args` is `(5)`. Were
  they the segments, the forwarding call's template would split a second time, and a callee that
  walks its pack would see `[seg0, seg0, arg0, …]`; the elements as written leave one split, at the
  one place the pack is walked.
- *An overloaded callee.* A pack has no single type for FN-7's resolution, so to a name that binds
  an overload set the call resolves among its comptime-variadic members only and is ill-formed unless
  exactly one member is comptime-variadic. Admitting more is additive.
- *The template.* A call is templated when the argument to the callee's template parameter (the
  first fixed `str` one, §7.1) is a comptime string literal, as before, or when it is the forwarding
  function's own template parameter, that function's call was templated, and the same call forwards
  that function's pack. The template is then the original literal, applied to the forwarded elements.
  By induction the literal reaches any depth of forwarding. In every other case FN-13 governs: in
  `print(fmt)`, `print(fmt, 1)` or `print(s, args)` with `s` another `str`, the value is one fragment
  and is not split.
- *Applied where walked; checked at every templated call.* A body that walks its pack with
  `comptime for` sees the interleaved `[seg0, arg0, …, segN]`, as today. A body that forwards passes
  the elements as written. The comptime checks (a lone `{` or `}`, a hole count that differs from the
  argument count) are made at every templated call, the original one and each forwarding one, so a
  call ill-formed today stays ill-formed. A call templated by a forwarded template parameter repeats
  the original's checks over the same literal and elements; a forwarding call with a literal of its
  own (`print("[{}] {}", args)`) is checked over that literal and the forwarded elements. A failure found at a forwarding call is located there and names the call
  that built the pack and the call that gave the literal.

**spec#175 item 2.** A forwarded pack takes no position, so it is never the "difference" a trailing
variadic could take. FN-16's readings are formed over the arguments written before it.
`format(fmt, args)` to `alloc::fmt::format(fmt : str, a : ptr(mut Arena), args : ...)` binds `fmt`
and elides `a` (both readings bind alike). `format(fmt, ptr(mut ar), args)` has only the written
reading, since the elided one leaves `ptr(mut ar)` with no fixed parameter to bind. For trailing
arguments written out, `format("{}", x)`, item 2 is FN-19: the call is ill-formed, and the
allocator is passed by name.

**Why.** A wrapper that adds context to `print` or builds on `format` is the commonest variadic
program, and under FN-14 it had to duplicate the callee's walk. The compiler's own `std::fmt::print`
(`lib/std/fmt.al:104-123`) re-walks its pack with `alloc::fmt::display` instead of calling `format`.
FN-14 kept spreading open exactly for this, and the narrow form taken (one pack, last, into a pack)
gives meaning only to programs that were ill-formed (I10). Keeping the template on the literal, rather
than on any `str` value, means a reader sees from the call which string is split (I3). FN-13's
untemplated reading of a non-literal is unchanged, so no valid program changes output.

**Real code under the decision.**
```alatyr
# lib/std/fmt.al:104-116, before: print re-walks its pack itself
pub print := fn(fmt : str, args : ...) {
  …
      mut sb := alloc::strbuf::strbuf(ptr(ar), 64)
      comptime for x in args {
        rr := alloc::fmt::display(x, sb)
        alloc::fmt::trap_oom(rr)
      }
  …
}
# after: it can forward, and the template reaches format as the literal
      mut sb := alloc::fmt::format(fmt, ptr(mut ar), args)
```

**Rejected.** *A forwarded `fmt` is always a template* (any `str` parameter passed beside a pack):
`log2 := fn(s : str, args : ...) { print(s, args) }` with `s` computed would split a runtime string,
against FN-13. *The pack spreads anywhere* (`inner(args, x)`, two packs): mixed forms need binding
rules of their own, and they stay additive. *A pack may bind fixed parameters*: the binding would
depend on the pack's length per instantiation, and it would reopen spec#175 item 2 for every
forward.

**Supersedes FN-14 in part.** FN-14's rule stands except for the one position above.

### FN-19. A variadic that could take the allocator's argument makes a short call ill-formed; the allocator is named — spec#175
*provenance: refines FN-16, which left readings that differ through a variadic open, and FN-5's
  named arguments (Functions §5.3's binding of a named argument), for a callee with one allocator
  parameter and a trailing variadic parameter; reads FN-18, which settled the forwarded pack
  · spec: Functions §5.3, §5.5, §10 item 6 · owner decisions 2026-12-08, spec#175 item 2 (the
  refusal, then the named allocator)*

**Question.** `alloc::fmt::format := fn(fmt : str, a : ptr(mut Arena), args : ...)` has an
allocator parameter (MEM-15) and a trailing comptime-variadic. Inside `alloc::with(ar)`, the call
`format("{}", x)` fits FN-16's written reading (`a = x`, `args = ()`) and its elided reading
(`a` from the ambient, `args = (x)`). Which binds, or is the call ill-formed? The compiler accepted
the call at `check` and failed at link (compiler#1980).

**Options.**
- **1.** Ill-formed when both readings are viable and bind differently, as FN-16 does for a
  defaulted parameter.
- **2.** The elided reading wins: every trailing argument goes to the pack.
- **3.** The written reading wins.

Recording option 1 showed that it removed both explicit forms it listed. The readings never look
at the argument types, so `format("{}", ptr(mut ar), x)` (`a = ptr(mut ar)`, `args = (x)`, or
`args = (ptr(mut ar), x)`) is the same ambiguous shape. And §5.3 bound positional arguments before
named ones, so in `format("{}", x, a = ptr(mut ar))` the `x` took `a`'s position and `a` was given
twice. The allocator could then be passed only through a forwarding wrapper (FN-18). The ways out
were: **A**, let the allocator be named beside positional arguments; **B**, refuse only when the
written reading gives the pack nothing, and let the written reading bind otherwise; **C**, accept
the forwarding wrapper as the only route.

**Decision (owner, 2026-12-08).** **Option 1, with A.**
- *The refusal.* A short call to a callee with one allocator parameter `a` and a trailing variadic
  parameter, whose two readings are both viable, bind differently and differ in that the elided
  reading gives the variadic parameter more arguments than the written one — the variadic takes the
  difference — is ill-formed, with a located Semantic diagnostic naming `a` and the variadic
  parameter.
- *The named allocator.* When such a callee's `a` is named at the call, it takes no position: the
  positional arguments skip `a`, fill the parameters before the variadic one in declaration order,
  and the surplus goes to the variadic one. `format("{}", x, a = ptr(mut ar))` binds `fmt = "{}"`,
  `a = ptr(mut ar)`, `args = (x)`.

**Derived (not the owner's wording).**
- *"Takes the difference", exactly.* The elided reading has one parameter fewer to fill. When the
  positional arguments fill every parameter before the variadic one in the written reading, they
  fill all of those but `a` in the elided reading with one argument left over, so the variadic gets
  exactly one argument more there. When they do not, neither reading gives it any, and the readings
  differ, if at all, in a parameter the written reading leaves unbound: a default (FN-16's refusal)
  or an `out` (spec#175 item 1, not settled here).
- *Only `a` skips, and only beside a variadic.* Every other named parameter keeps its position, and
  so does a named allocator of a callee with no variadic parameter: `dk(5, ar = p)` stays §5.3's
  error, and there the allocator is written positionally (`dk(p, 5)`). A skip for every named
  parameter would reach FN-16's elided reading too: `f(p, k = 3)` to
  `fn(a : ptr(mut alloc), k : u64, rest : ...)` has today only the written reading (the elided one
  binds `k` twice); with that skip, the elided reading would put `p` in the pack, and a well-formed
  call would become ill-formed (I10).
- *What decides.* The parameter list and the count and names of the arguments, as in FN-16: never
  the argument types, the ambient, or the template's hole count. `format("{}", x)` is refused even
  though its written reading would also fail the hole count.
- *Type-parameters beside a named `a`.* The positional arguments bind as in FN-16's elided reading:
  the *i*-th binds the *i*-th parameter that is neither `a` nor an inferable type-parameter (FN-17).
  An inferable one takes no position and is inferred; a non-inferable one is written at its
  position, as in every call. Such a call has no type-writing binding (FN-17), so a call meant to
  write an inferable one beside a named `a`, `h(u64, 5, a = p)` to
  `h := fn(T : type, x : T, a : ptr(mut alloc), args : ...)`, is bound by its count like any other:
  `x = u64`, `args = (5)`, ill-formed on `x`'s type. Whether it gets a binding of its own joins
  spec#206's question, as for FN-17's partly written type-parameters.
- *A forwarded pack* is unchanged (FN-18): it takes no position, so neither reading gives the
  variadic parameter a written argument and the refusal never applies to `format(fmt, args)` or
  `format(fmt, ptr(mut ar), args)`. A named allocator stands before the forwarded pack,
  `format(fmt, a = ptr(mut ar), args)`, since nothing may follow the pack (Functions §7.1).

**Why.** No guess (I1, I3, FND-3): the call does not say whether its first trailing argument is the
allocator or the pack's first element, so a reader cannot tell and two implementations would
differ. It is FN-16's rule, so every call whose two readings both fit and differ gets one answer.
A refusal can be relaxed later, to option 2 say, without breaking a program (I10). The named form
keeps the explicit allocator expressible (I1, CG-11): without it, a callee such as `format` could
take an explicit allocator with trailing arguments only through a wrapper. Naming is the existing
§5.2 mechanism, so nothing new is introduced (PRIN-1); the extension is the one position a named
`a` no longer takes. The cost, accepted: inside `alloc::with`, the short `format("{}", x)` is not
available; the call names the ambient, `a = ptr(mut ar)`.

**Real code under the decision.** No `format(` call with trailing arguments exists in the
compiler's `lib/`, `test/` or `src/`, or in `benchmarks/` (`origin/main`, 2026-12-08); the forward
in `lib/std/fmt.al` (FN-18) is unaffected. One library doc comment writes the form this decision
refuses:
```alatyr
## `s := format("x = {}, y = {}\n", ar, x, y)` …               # lib/alloc/fmt.al:161: ill-formed, both readings fit
## `s := format("x = {}, y = {}\n", x, y, a = ptr(mut ar))` …  # the named form
```

**Rejected.**
- *2 — elided wins.* `format("{}", ptr(mut ar), x)` would put the allocator into the pack, and it
  treats a variadic differently from FN-16's defaulted case. It stays open as a later relaxation.
- *3 — written wins.* `format("{}", x)` would make `x` the allocator, so a variadic callee could
  never have its allocator elided once it had trailing arguments.
- *B — refuse only an empty written pack.* `format("{} {}", x, y)` would bind `a = x` and fail on
  its type, so the meaning would depend on the count of trailing arguments.
- *C — only through a forwarding wrapper.* The explicit form would need a wrapper function, against
  I1 and CG-11.

**Not settled here.** spec#175 items 1 (readings that differ in an `out` by projection) and 3 (a
callee with several allocator parameters), and the receiver call `recv.f(…)` (spec#176).

### FN-20. Supplied defaults are evaluated after the written arguments, in parameter order — spec#290
*spec: Functions §5.4, §8, §10 item 6*
*provenance: refines FN-5 (defaults, named arguments, evaluation order), which left the order of a
supplied default open.*

**Context.** §5.1 supplies an omitted argument's default and §5.4 orders the written arguments;
neither said when a supplied default runs relative to them. In a named call the two readings differ:
with `f := fn(a : u64 = tick(), b : u64)`, `f(b = tick())` runs either `b`'s argument or `a`'s
default first.

**Decision (owner, 2027-01-01).** Every written argument is evaluated first, in the order written
(FN-5); then the supplied defaults, in the declaration order of their parameters.

**Why.** The written part keeps the order the reader sees, and a positional and a named call follow
one rule (I1, I3). It gives one answer whatever order the named arguments are written in, and every
written argument has its value before any default runs.

**Real code under the decision.** The compiler's `lib/` and `src/` and `benchmarks/` declare no
parameter default (compiler `67c31d660`), and its tests mostly use number literals, whose evaluation
order cannot be observed.

**Rejected.** *The default in its parameter's place* — with named arguments written in another order
(`f(c = …, a = …)`, `b` omitted) it has no obvious place between them.

**Not settled here.** The evaluation order of a struct literal's field expressions (spec#286).

### FN-21. A default sees the earlier parameters, type-parameters included, and the declaring scope — spec#291
*spec: Functions §5.1, §10 item 6; Declarations §5*
*provenance: refines FN-5 (defaults) and FN-2 (scope), neither of which said what a default sees.*

**Context.** §5.1 did not say which names a default expression sees: its own parameter, the other
parameters, the type-parameters, or only the module's names.

**Decision (owner, 2027-01-01).** A default is resolved where the function is declared. It sees the
parameters declared before its own, comptime type-parameters included, and the names of the scope
the function is declared in. It does not see its own parameter or a later one, so in
`f := fn(a : u64, size0 : u64 = size0)` the default is the module's `size0`.

**Why.** A default that depends on an earlier argument (`b : u64 = a + 1`, a length taken from a
view) or on the type (`n : usize = size(T)`) is what a caller wants to omit, and what it depends on
is visible in the signature (PRIN-3, PRIN-4). It is well-defined because FN-20 gives every written
argument its value before any default runs and runs the defaults in parameter order: an earlier
parameter always has its value, its own default included. Order-dependence among parameters is the
rule local declarations already have (FN-2).

**Real code under the decision.** No parameter default exists in the compiler's `lib/` and `src/` or
in `benchmarks/` (compiler `67c31d660`), so the forms are weighed by use to come:
```alatyr
g := fn(a : u64, b : u64 = a + 1) -> u64 { a + b }            # g(4) is 9
h := fn(T : type, v : T, n : usize = size(T)) -> usize { n }
```

**Rejected.**
- *The type-parameters and the module's names only* — a default that depends on another argument
  would need an overload or a computation in the body.
- *The module's names only* — a generic function could not have a default that depends on its type.
