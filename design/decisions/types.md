# Decisions — Types, layout, branding, construction

**Why the language is the way it is** for the type system. Each entry records the
*rationale* and the *rejected alternatives*; the normative *what* lives in the spec
(linked per entry), the *how* in the compiler. IDs are theme-prefixed (`TYP-N`) and
**append-only** — assigned in articulation order, never renumbered (a later sub-theme
appends higher numbers, it does not shift these). The `provenance:` line records what an
entry refines and where it lands in `spec/`.

---

## Kernel, branding, construction

### TYP-1. Types are values; one comptime logic
*spec: Types §1, §5*

**Why.** A separate machinery for generics, constraints, "traits", and type identity
would multiply the language. Instead there is **one comptime logic**: `type` is an
ordinary value; a **generic is a comptime function** from values (types included) to a
type; functions are derived types; constraints/"traits" are **comptime predicates over
types**, not separate machinery. Every type **decomposes into the data blocks of the
machine model**. This single foundation lets the stdlib build the whole derived type
vocabulary in ordinary library code (TYP-5) rather than as privileged compiler entities.

### TYP-2. The kernel is raw `bitsN`; `u`/`i`/`f` are interpretations
*spec: Types §2, §3*

**Why.** The kernel must be exactly the *assembler-level* vocabulary and nothing more, so
that codegen stays transparent (I1) and the cost of every type is visible. The kernel
primitive is therefore a **raw block of bits `bitsN`** at **native widths only**
(`bits8/16/32/64`, the set chosen by the target, I6) — a block has no arithmetic, only
interpretation-independent operations (bitwise, shift/rotate, bit-equality, load/store,
`bitcast`). `uN`/`iN`/`fN` are **numeric interpretations** of one block, defined in the
prelude on top of the kernel: a single name (`u64`), a target-dependent realization, a
visible cost. **Signedness lives in the operations, not the storage** (LLVM `iN`
precedent): which instruction the operator body selects (`divq` vs `idivq`, `setb` vs
`setl`) *is* the signedness, so the compiler holds **no built-in numeric/signedness
table** — `bitcast` is identity on the block, zero-cost by construction. What the compiler
does know is the closed **checked-guard family** (CG-8/CG-13): *which* operations of the
built-in interpretations are guarded (overflow, division by zero, `MIN / -1`, over-width
shift, bounds, narrowing, …) so that it can emit the guard at the operation site — not the
arithmetic, which stays in the operator bodies. The
interpretation a brand *names* also fixes its ABI register class (an `fN` → floating-point
regs), keyed on the named interpretation, **not** on peeling to the `bitsN` base (peeling
`fN` to `bitsN` would mis-class a float as an integer). Widths wider than native are
**derived** as multi-word library values via the prelude type-function **`uint(N)`** (v1:
`N` a positive multiple of 64, `N/64` little-endian words — TYP-10); sub-native and
non-multiple-of-64 (partial-top-word) widths are additive (TYP-10). So the kernel stays
minimal while the surface is uniform. Consequence: the stdlib is the kernel's first and most demanding consumer,
which forces the construction machinery (TYP-5) to be genuinely expressive.

**Rejected.** Putting basic `u`/`i` into the kernel too (less clean — V2); numbers as the
kernel without a raw block (V3); a `brand`-carried numeric-domain descriptor the compiler
reads (keeps operator lowering inside the compiler — rejected in favor of library
operators).

### TYP-3. Layout primitives — a finite, complete, closed set
*spec: Types §5, §6*

**Why.** Memory layout needs primitives that are **complete for machine memory** yet
closed, so there is no research-level risk of open user-defined layout kinds. The set is
fixed: scalar leaves (`bitsN`) + product (struct/tuple) + sum (tagged enum) + array + raw
union — all further shapes come from **composition + comptime**, not new primitives. The
layout *rules* are chosen for **predictability** (I1): struct/tuple fields in declaration
order with **no auto-reorder** and standard padding; this default already coincides with
the platform C struct layout, which removes the need for a "match a named ABI" type lever
(see TYP-7). One general enum rule governs the tag (smallest fitting `uN`, discriminants
from 0 in declaration order, **placed first at offset `0`** with the payload after it —
the position is fixed, since §8's closed lever set contains nothing that moves it and only
`@repr(T)` pins its *type*; an earlier wording said the position "MAY be overridden",
which named a capability with no surface); a **zero-variant** enum is **ill-formed** (uninhabited — the
named bottom type `Never` is the language's only uninhabited type, so an empty `enum {}` would
be a redundant entity, OP-1). Niche folding is via the constructive `niche` lever, so
`Option` is **unprivileged** — `Option(ptr)` is pointer-width zero-cost because the
pointer supplies a null niche, not because `Option` is special. The positional `.N`
projection is **tuple-only**: arrays use `a[i]` (a `.0` would merely duplicate `a[0]`,
OP-1), and an enum payload is reached by `match` because a positional `e.N` would be
unsound across variants (I11). A raw union (untagged, all members at offset 0) is kept
distinct from a tagged enum; its complete payload, construction, layout, projection,
and definitely-active contract is TYP-11.

### TYP-4. Branding — separate nominal identity over a shared layout
*spec: Types §4.1, §5*

**Why.** Type identity is **nominal by declaration**: each named declaration is a
distinct type even with a coinciding layout, so distinct concepts (`u64` vs `i64` vs
`Meters`) cannot be silently confused. **Branding** is the single primitive that mints
such separate nominal identity over a *shared* layout (`u64`/`i64` are brands over
`bits64`; `Meters` is a brand over `u64`) — this is exactly what TYP-2 relies on to build
the numeric interpretations as library brands. **Structural identity is reserved for
anonymous layouts** (tuples, unnamed blocks), where there is no name to be nominal by.

### TYP-5. Construction machinery — constructors are comptime functions; operators are library functions
*spec: Types §5, §10*

**Why.** Because the stdlib itself builds `u/i/f`, `usize`, `char`, `Vec`, `Option` over
the kernel (TYP-2), the construction machinery must be expressive enough to be the
language's own dogfood — which validates it. So the surface syntax **unfolds into the
layout constructors**, and the constructors are **callable in comptime** as
type-producing functions (`fn Vec(T: type) type { return struct{…} }`, TYP-1).
**Operators are sugar over overloadable library functions** (builtins, OP-1), uniform for
the kernel and for derived types: a native operator's one-instruction body uses the
instruction intrinsic as a statement (destination-first) and the compiler **inlines** it
to that single instruction (I2 zero-cost), so the kernel keeps **no** built-in numeric
knowledge — the arithmetic and its signedness are entirely in the operator bodies. The one
exception is deliberately narrow: the compiler knows the closed checked-guard family
(CG-8/CG-13) — which built-in operations are guarded — and emits those guards at the
operation site; an operator body carries none. A library-defined type's own checks are
library code (CT-11).

**Rejected.** A `brand`-carried numeric-domain descriptor the compiler reads to lower
operators — it keeps operator lowering inside the compiler instead of in the library.

### TYP-6. Conversions — a lattice of explicit classes; only widening is implicit
*spec: Types §4*

**Why.** Open user-defined implicit coercions (C++ style) are a footgun and explode spec
complexity, so conversions form a fixed **lattice of classes** (reinterpret / widen /
narrow / numeric / brand), and the implicit↔explicit line is **tied to the limits**:
under `no_abstractions` nothing is implicit; otherwise **only lossless,
meaning-preserving widening** is implicit, and narrow/numeric/reinterpret/brand are
**always explicit**. The explicit form is uniform — `T(value)` — and **`bitcast` is a
distinct operation, not a spelling of `T(value)`**: `f32(x)` is a numeric conversion that
preserves the *value* and emits an instruction, while `bitcast(f32, x)` preserves the
*bits* and costs ~0 instructions (so the costs stay visible, I1/I2). User-declared
conversions plug into the **same `T(value)` form** via a function marked **`@convert`**
(single source parameter, target = its qualified return type), resolved by ordinary
in-scope name resolution — never a global registry or an orphan rule. The marker is the
**attribute, not the binding name**, so two conversions to one target can coexist and
foreign/deeply-nested targets are expressible. A `@convert` is always explicit and cannot
override a builtin lattice class **other than brand**, where a matching in-scope
`@convert` precedes the crossing (TYP-14); multiple matches at a site are an ambiguity
error, whatever their sources (FND-3, no guessing; TYP-19). This is what lets the language **privilege no `bool`↔integer convention**:
that conversion becomes a library `@convert` (the author fixing checked-narrow vs
truthiness-fold by choice), while the base tier still ships the idioms (`n != 0`, `if b
{1} else {0}`), not the conversions.

TYP-12 adds one non-lattice constructor dispatch before `@convert`: for a required target
`R = require(U, pred)`, an argument assignable to the immediate `U` selects the contract
gate. A non-`U` source may still select a **direct** `@convert S`→`R`, but dispatch never
composes `S`→`U` with the gate and a competing `@convert U`→`R` cannot override it.

**Rejected.** Open user-defined implicit coercions (C++ footgun); literal suffixes like
`5u8` (would work only for a privileged set, against uniform `T(v)` — see TYP-8);
return-type-directed selection of any plain `(S) -> T` as a silent conversion (implicit,
un-greppable, breaks I3); binding-name-equals-target as the `@convert` marker (fragile for
foreign/qualified/same-simple-name targets); the name `parse` for the conversion builtin
(conversions are `T(v)` / `bitcast` / `@convert`, not a `parse` function). *Note:* the earlier flat prohibition on
`bool(n)` was dropped by TYP-6 — the language now privileges no such conversion.

### TYP-7. Layout control — closed per-site levers, not `@abi`
*spec: Types §8*

**Why.** Any layout must be constructible **by hand and visibly** (it is part of the type
contract, I1/I3), so the levers are a **closed** explicit set of overrides on the TYP-3
defaults: `@packed`, `@align(N)`, `@offset(N)` (MMIO/register maps; overlapping fields are
union-like), and per-field/type `@endian(big|little)` for wire formats. Because the
default struct rule already coincides with the platform C layout (TYP-3), **no type-level
"match a named ABI" lever is needed** — `@abi` is reserved for *calling conventions* on
functions, **not** type layout in v1. These levers also illustrate the general modifier
classification: a small **fixed core of role-changing keywords** (`pub`, `mut`,
`comptime`, `unchecked`) vs an **open set of representation/conformance `@`-attributes**
(storage, allocation, layout, external ABI) — interface/role as keywords, representation
as attributes.

**Rejected.** `@abi(c) struct{…}` as a data-layout (C-layout) lever — dropped: the `Abi`
value schema carries only calling-convention fields, so it had no meaning an
implementation could lower without guessing (a FND-3 gap). A type-layout ABI is additive
(FND-6) once a data-layout schema is specified.

### TYP-8. Value construction — context-typed literals, explicit defaults, definite assignment
*spec: Types §9*

**Why.** Literals are **comptime numbers typed from context** (capacity checked at
compile time, out-of-range is an error, I11), with a documented default when there is no
context — refined via the uniform constructor `T(v)` or an annotation rather than
**suffixes** (which would privilege a fixed set, against uniformity). Aggregate
constructors fill the bytes by the layout recipe (TYP-3) and also run in comptime.
Crucially, **the language imposes no implicit default/zero-init on an uninitialized
binding** (it never silently makes an omitted value) — but a documented operation may
write fixed representation bytes, as the raw-union constructor explicitly clears its
backing storage before component stores (TYP-11). **Programmer-declared defaults are
explicit and visible**: a struct field
or array element may carry a type-level default, applied *at construction* when omitted,
never auto-on-declaration. Reading uninitialized storage is forbidden (I11), enforced by
**field-sensitive definite-assignment analysis** (definitely-assigned = assigned on every
control-flow path; a diverging arm contributes none); partial init is permitted, a
declared default counts as initialization, and `uninit` is the explicit opt-out.

**Rejected.** Literal suffixes (`5u8`) — privilege a set, against the uniform `T(v)`
form. Implicit language-imposed zero/default initialization of a binding — the language
does not invent an omitted value; this is distinct from an explicit constructor's
documented representation writes (TYP-11).

### TYP-9. Comptime field projection — `a.(f)` reads a field by descriptor
*spec: Types §6.1 (unchanged); Comptime §5.4*

**Why.** The v1 structural derives (`Eq`/`Ord`/`Hash`) were declared as **library code
over `typeinfo(T).fields`**, yet the only field-access form was `a.ident` — a *source
literal* name — so a derive iterating the field list **could not read the corresponding
field** of a runtime value. That is a FND-3 gap (declared-but-inexpressible). `a.(f)`
bridges it minimally: it projects the field identified by a comptime descriptor (a `Field`
or its `str` name), **resolved at comptime** to the named access `a.<f.name>` — the same
place, type, and per-field write permission, emitting **identical** code to `a.name`
(zero-cost, I2; no runtime by-name lookup, no RTTI, I3). It composes the existing
`.`-postfix with the comptime universe — **no new keyword** (OP-1) — so the structural
derives become ordinary library code.

**Rejected.** A `mem::field(in p, comptime f)` pointer-flavored builtin — reads every
field through a raw address, markedly more verbose at each derive site. Field-by-index
`a.{i}` — positional, less legible than by-name and redundant with the descriptor, which
already carries its `name`.

### TYP-10. `uint(N)` — fixed-width multiword unsigned integers (multiples of 64)
*spec: Types §7*

**Why.** TYP-2 fixed that widths wider than native are **library recipes** (not kernel
types) and named the prelude type-function `uint(N)` as their producer — but left `N`'s
admissible set and the multiword value's **representation** and **operations**
unspecified, so two implementations could not agree on what `uint(192)` *is*, nor on how
its `+` / `/` / `<` behave (a FND-3 gap). This entry pins the v1 form. `uint(N)` is a
**prelude type-function**: given a comptime `N` that is a **positive multiple of 64**, it
yields an unsigned integer stored as a **library multiword value of exactly `N/64` machine
words, little-endian** (word 0 = least significant) — the same recipe the wider-than-native
named integer already carries, so **`u128` ≡ `uint(128)`**. It is a **library recipe in the
prelude, not a kernel/builtin type** (TYP-2 — the kernel is raw `bitsN` at native widths
only, and every wider width must carry visible cost): a `uint(N)` value visibly occupies
`N/64` words. Its arithmetic and comparison are **library operator-functions** (OP-1)
generated from the word count, so the compiler holds **no** multiword numeric knowledge:
ripple-carry `+` / `-` (`O(words)`), schoolbook `*` keeping the low `N` bits (`O(words²)`),
binary long-division `/` / `%` (`O(words²)`), and a hi-word-to-lo-word lexicographic
**unsigned** comparison (`O(words)`). Their checks — overflow of `+` / `-` / `*`, division
or remainder by zero — are library code under `comptime if verify.checked` (CT-11) and fail
through `trap()`, the built-in guard's own instruction, so a `uint(256)` fails exactly as a
`u64` does (CG-13). This is the concrete library multiword value TYP-2/TYP-10
demand so that a non-native width (`u64` on a 32-bit target, a `usize` decomposition) is an
ordinary `{word…}` value — **never** backend register-pair magic (the words are visible,
I1/I3).

**Out of scope (additive, deferred).** Non-multiple-of-64 widths — an arbitrary `N` with a
**partial top word** — and their masking / carry / overflow semantics (the earlier
`u3` / `u100` sketch), **sub-native** widths (a byte-plus-mask `u3`), and the **signed**
multiword `int(N)` (two's-complement wider integers, the signed counterpart of this recipe)
are **not** v1: each needs its partial-word or sign rules pinned before it meets the FND-3
bar. All are addable without breaking v1 programs (I10 / FND-6). This scope boundary is
recorded so the deferral is deliberate, not an omission.

**Rejected.** Putting multiword integers in the kernel / compiler (against TYP-2 — the
kernel is native `bitsN` only, and hiding the word count would hide cost, I1). A backend
register-pair primitive for wider-than-native widths (an un-greppable representation — the
whole point of the library value is that the constituent words are visible, I1/I3).
Admitting **arbitrary** `N` in v1 without the partial-top-word semantics (would not meet
FND-3 — the mask / carry / overflow rules would be left to the implementer to guess).

### TYP-11. Raw-union members have one payload; 2+ components form an anonymous tuple
*spec: Types §6.3, §9.3–§9.4, §11; Grammar §3.3–§3.4; Memory §5.9; Functions §4; ABI appendix
§6*

**Why.** The grammar admitted any number of components in a raw-union member while the
type chapter and OP-4 defined only one payload type and even gave a write spelling
(`u.m(v)`) that the grammar classifies as UFCS. That left construction, projection,
padding, constants, copying, and active-member legality to each implementation — a direct
FND-3 blocker. The least-surprising completion reuses the already-specified enum/
`Variant.payload` model: zero components have unit payload `()`, one has `T`, and two or
more have **one anonymous tuple payload** `(T0, T1, ...)`, with ordinary tuple order,
offsets, alignment, padding, identity, and `.N` projections. Different members overlap at
offset `0`; union alignment is the maximum payload alignment and size is the aligned
maximum payload size. The zero-field tuple's value spelling is `()`, making whole-member
assignment to a zero-component member expressible. No tag or active-member byte exists.

Construction is the existing **type-qualified member constructor** (`U.none`, `U.word(x)`,
`U.pair(x, y)`), with positional left-to-right arguments, never a value-call;
`u.m(args)` remains UFCS. Whole-member assignment (`u.m = payload`) evaluates the RHS
before clearing and activates a mutable place. Both operations clear the complete union
storage then copy each component's complete representation in order, leaving padding
introduced by the member tuple and the union tail at zero. Runtime, comptime, and static
materialization therefore share one reproducible operation and visible cost ceiling.
Whole-union copy is exactly `U.size()` bytes and carries no hidden metadata.

With no tag, checked access cannot be a runtime test. A fixed dataflow analysis tracks
only roots and fixed non-pointer subobject paths, extends ordinary definite assignment with
an orthogonal exact-member/unknown fact, and permits `u.m` only when its base is a
trackable place or value expression that is initialized and exact-`m`. Unequal merges,
pointer-derived places, ABI/function boundaries, mutable aliases, and mutable-static entry
are active-unknown. `unchecked`
admits inactive/uninitialized reinterpretation with hardware-defined results (I11). This
is deliberately conservative and identical across implementations rather than allowing
implementation-defined proof strength. Raw unions also reject duplicate member names,
empty declarations, zero-component `m()`, named constructor arguments, member modifiers,
discriminants, an `@owning` root or transitive owning payload, and union-level
`@repr`/`@packed`/`@offset`/`@endian`/`@niche`; `@align` is their sole union-level layout
lever. ABI classification uses the declared union layout, never the active member.

**Rejected.** Treating each component as an independently overlapping member — it loses the
declared member grouping and contradicts `Variant.payload`. A hidden discriminant or runtime
active-member check — violates I2/I3 and turns a raw union into a tagged enum. Making every
read legal in checked code — contradicts CG-7's raw-operation boundary. Requiring every read
to be `unchecked` even immediately after a visible activation — unnecessarily discards the
existing definite-assignment mechanism. `u.m(args)` as a special write — collides with the
language-wide UFCS rule; whole-member assignment and the type-qualified constructor already
express it. Leaving padding unspecified — makes inactive unchecked reads and static bytes
implementation-defined, below FND-3.

### TYP-12. `require` is an explicit constructor gate with an ordinary predicate call
*provenance: refines CT-10/TYP-5/TYP-6/TYP-8/MEM-2/FN-3/FN-5/FN-6 · spec: Types §4.1, §4.6,
§8.1, §9.4; Memory §5.9, §6.4; Comptime §3.1;
Declarations §7.1; Functions §1.5, §4.1; Codegen §4; ABI appendix §6; per-arch appendix §2*

**Why.** The earlier validity-contract sketch fixed the intent — a checked construction
must reject a value for which the predicate is false — but did not fix enough mechanics
for two implementations to agree on aggregate values, copies, callable identity,
mutation, stacking, or global construction. `require(U, pred)` is therefore a **type
constructor whose only injected behavior occurs at its explicit `R(u)` gate**. It yields
a distinct, layout-identical, ownership-neutral type `R` over a non-owning `U`; after
specialization, `pred` is a comptime-known callable with exactly the ordinary interface
`fn(in U) -> bool`.
Named and inline callables obey the same signature, capture, call, and failure rules;
their source spelling does not affect lowering. Callable identity *does* remain part of
the type-function instantiation, so separately written lambdas are not equated by body
comparison.

**The gate.** In checked runtime code, `R(v)` evaluates `v` exactly once into the result
representation, invokes `pred` exactly once through its ordinary conventional ABI on a
**distinct logical by-value argument**, and delivers the preserved result only after
`pred` returns true. A false result emits the target's per-architecture **direct inline
trap**, not `panic`, `assert`, a hook, or unwinding. The ordinary ABI fixes the cost:
small aggregates are copied into their classified argument register/stack slots; large
aggregates get one full byte-copy into the ABI's caller-owned argument temporary and a
pointer to that copy. This is the documented unoptimized cost ceiling (I1); a
semantics-preserving optimization may coalesce storage or inline the call only when it
does not duplicate, reorder, or observably erase the predicate evaluation. In
`unchecked`, the whole predicate path — argument copy, call, branch, and trap — is absent;
only the once-evaluated value is delivered. Checked comptime construction runs the same
predicate once in the evaluator and rejects false at the construction site; module-level
initialization therefore emits no runtime initializer.

**Identity, compatibility, and aggregates.** `R` is identified by the immediate
underlying type `U`, the callable identity, and its comptime capture values. The layout,
size, alignment, and ABI field classification are exactly `U`'s, but `U` and `R` are not
assignment-compatible. The built-in contract constructor accepts one expression
assignable to the **immediate** `U`; it is never implicit, never inherited as
`R(field = ...)`, and never searches conversion chains. Build an aggregate `U` first,
then write `R(u)`. The gate takes precedence over a competing `@convert U`→`R`; when a
source `S` is not assignable to `U`, an ordinary direct `@convert S`→`R` may still match,
but its body must construct `R` and the compiler does not compose `S`→`U` with the gate.
A checked `R` place cannot be initialized field-by-field or mutated through a component
place, because either would bypass the complete-value gate; it may be replaced whole by
another `R`. `unchecked` is the explicit contract escape for component mutation otherwise
permitted by `U`'s mutability, and `bitcast` remains the explicit raw-bit escape.

**Conservative v1 boundaries.** An owning `U` is rejected: preserving the result while
also passing an ordinary by-value predicate argument would duplicate or consume an owning
value, contradicting MEM-2. Predicate captures must be comptime-known and are specialized
away; a runtime capture or `dyn fn` environment is rejected, so the runtime call has no
hidden environment argument. Repeated `@require` decorators are nested nearest-first:
`@require(p) @require(q) T` is `require(require(T, q), p)`; each predicate takes its
immediate underlying type and each explicit constructor gate runs exactly once, so
constructing from `T` is written as `Outer(Inner(t))` rather than via an implicit flattened
chain.

**Rejected.** Lowering false through `assert`/`panic` (adds target- and limits-dependent
IO/hooks instead of the fixed checked trap); permitting owning underlying values (no
coherent preserve-and-copy rule); runtime closure captures (a hidden environment argument);
an implicit `U`→`R` coercion or conversion-chain search (hidden meaning change, I8/I3);
field-by-field construction or checked component mutation of `R` (bypasses the gate);
predicate-body equivalence for type identity (requires undecidable semantic comparison);
flattening stacked requirements (loses the immediate-underlying signature and ordering).

### TYP-13. A float-spelled literal is a float literal — never an integer initializer
*provenance: refines TYP-1/TYP-4 (§9.1 literal typing) · spec: Types §9.1, §9.2; Grammar §2.4;
  Declarations §3.2, §3.4*

**Why.** §9.1 fixed integer-literal typing (inferred from context, representability
checked, no silent wrap) but said nothing about the float literal's context type. That
left one shape genuinely open: `x : u64 = 1.0`, whose *value* is integral even though its
*spelling* is a float. An implementation could read "the literal takes its type from
context" as licence to accept it (and one does, silently), while another rejects it —
identical source, two answers, below the FND-3 bar. Any rule that accepts it must also
answer where acceptance stops (`1.0e3`? `1.5`? a comptime float that happens to be
integral?), and every such boundary is a fresh place for two implementations to differ.

**The rule.** A float-spelled literal is a floating-point literal, full stop: its context
type must be a floating-point type, so `x : u64 = 1.0` and `x : u64 = 1.5` are equally
diagnostics — the integer is written `1`. The converse direction stays open in the useful
case: an integer literal in a float context is accepted when it is **exactly**
representable in that format, and is a diagnostic when it is not (`x : f32 = 16777217`),
which is the same representability check §9.1 already applies to integers. Rounding a
decimal float literal to the nearest binary value is representation, not loss; a literal
outside the format's finite range is an error rather than a silent infinity. The prelude
constants `NaN` and `Infinity` are typed by this same rule — a floating-point context, else
`f64` — and `Infinity` is a named value, not an out-of-range literal (CG-9). With no context at
all, a float literal takes the documented default `f64`; Declarations §3.4 states the same
default beside the integer one (spec#33, a wording fix: its parenthetical had named only the
native signed integer, which read literally gave `x := 1.5` an integer type).

**Rejected.** Accepting an integral-valued float literal in an integer context — one
character (`.0`) then decides nothing, the spelling stops carrying information, and the
accept/reject boundary has to be redrawn for exponents, comptime-computed floats and
narrowing. Rejecting integer literals in float contexts — `x : f64 = 1` is the common,
unambiguous case and forcing `1.0` buys nothing. Silent truncation or rounding of a float
literal to an integer type — a silent value change, contradicting I11 and §9.1's
no-silent-wrap rule.

---

### TYP-14. `@convert` precedence over the brand crossing — spec#22
*provenance: refines TYP-2/TYP-4 (branding) and TYP-6 (§4.6 conversion-constructors),
  on CT-11 (mode-polymorphic library checks) · spec: Types §4.2, §4.6, §5.4, §7, §12;
  Stdlib appendix §3.2, Stdlib chapter §4.1*

**Question.** `char := brand(u32)` (§4.2, Stdlib appendix §3.2), and the prelude declares
`to_char := @convert fn(n : u32) -> char`. §4.6's dispatch put the **builtin lattice**
before the **in-scope `@convert`**, and §4.2 calls a brand crossing over the same numeric
domain **zero-cost**. Read together, `char(n)` was the brand crossing: the conversion's
body never ran, so the code-point guard never fired and `char(1114112)` answered
`1114112` silently. Which clause wins — and is the guard free or paid?

**Decision.** **Option 1, as amended by its own `(CT-11)` parenthetical.** An in-scope
`@convert` whose return type is `T` and whose parameter accepts `typeof(v)` is the
operation a single-argument `T(v)` **denotes**, ahead of the builtin brand crossing, at
every site — checked or `unchecked` alike. §4.2's "cost: zero" states what the crossing
*costs*; a cost statement does not settle which operation a site denotes, so §4.2's
intro, its brand row, §5.4's bullet and §12 item 5 now say so. The guard is free where
it must be: it is library code under `comptime if verify.checked` (§4.5, CT-11), so
inside an `unchecked` scope it is comptime-absent and the body is an identity crossing
that costs nothing — exactly what Stdlib appendix §3.2 said before this decision was
written down. `unchecked` **drops a guard inside** the operation the site denotes; it
never **substitutes another operation**: each guarded operation takes its
hardware-defined behaviour, the same operation and never another (CG-7), and the guard is
absent by CT-11 — letting a caller's scope pick a different operation would change a
value from outside the site (I1, I11). Dispatch terminates: step (2) does not re-select
the conversion whose body is being compiled, and inside that body `T(v)` over the
directly-branded type resolves at step (3) to the **brand** crossing — still `T(v)`,
since `bitcast` is reinterpret's only form and this is not reinterpret (§4.4).

**Why.** I2 says a construct's cost is its body's cost: a guard the author wrote runs
when the author asked for the conversion, and a silently-skipped guard is a wrong value
with no location (I11). Keeping the conversion selected under `unchecked` rather than
swapping in the crossing is what makes the decision safe: the first draft of this entry
made dispatch take the crossing under `unchecked`, and independent review showed that
breaks a source type outside the numeric lattice — for `to_u64 : bool -> u64`, step (3)
cannot match `bool`→`u64`, so `unchecked u64(b)` resolved to **nothing** and a program
that compiled checked refused unchecked. CT-11 already gives the prelude the mechanism to
be free when unchecked, so nothing is invented here (PRIN-1).

**Rejected.**
- *(2) The brand path wins; the guard moves into the compiler.* Puts a language rule in
  the toolchain for what the library already expresses, and still leaves every *other*
  branded target unguarded — the defect is general, the fix would not be.
- *(3) `char(n)` is ambiguous whenever both apply,* as §4.6 already rules for a one-field
  aggregate against a `@convert`. Makes the common case refuse: a prelude conversion every
  call site means would need a named spelling everywhere.
- *(the first wording of option 1: dispatch takes the crossing under `unchecked`).*
  Rejected on review, not by the owner: it substitutes an operation by caller scope, and
  for a non-lattice source type it leaves the site with no operation at all.

**Consequences.** §4.6's dispatch order, its eligibility sentence and its "never the
lattice" clause are amended in place, together with §4.2's intro and brand row, §5.4's
brand bullet, §12 item 5 and §7's `char` line (a brand over `u32`, not an alias). The
stdlib's `to_char` becomes **`pub`** — an unimportable conversion is in scope for no one,
so option 1 would be inert otherwise — and its guard becomes **`trap()`**, not `panic`:
Stdlib chapter §4.1 requires a library check that mirrors a member of the built-in guard
family to fail through `trap()` and never through `panic`, and appendix §3.2 names
`char(n)`'s conversion check among them, while `panic` stays for ordinary library logic
(an explicit `assert`, `unwrap` on `None` / `Err`). Compiler work follows in compiler#364
(the guard never firing) and the 20 `REFUSED` cells of compiler#1244's container matrix;
both bind only once the pin moves to the release that carries this text.

---

### TYP-15. An enum variant constructor takes no argument beyond its declared components — compiler#1443
*provenance: extends TYP-5/TYP-8 (construction) and carries TYP-11's arity rule, stated in
  §6.3 for raw unions, to enum variants · spec: Types §9.3; Grammar §3.4*

**Question.** `Pay.B(7, 8, 9)` where `B(u64, u64)` declares two components, and `E.N(5)`
where `N` declares none. Types §6.3 (TYP-11) fixes the arity rule for **a raw-union member**
constructor, and Grammar §3.4 restates it ("exactly its declared component count"). Types §9.4 forbids an implicit,
language-imposed default, which argues against the *too-few* direction but names no
constructor arity. Nothing states either direction for an enum variant: the sentence that
would rule it names raw unions, and the enum bullet in §9.3 lists the constructor form
without an arity rule. Three compiler fixtures (`issue513_variant_arity_too_many`,
`_one_surplus`, `_nullary_surplus`) sat on the surplus gap — the too-few direction is
exercised by `_too_few`, `_one_empty` and `_generic_too_few` — and the compiler silently
dropped the written argument.

**Decision.** **An enum variant constructor takes no argument beyond its declared components,
and, for components declared positionally, exactly their count in declaration order** (for
components declared by name, the binding is TYP-17's). A surplus argument is a Semantic diagnostic, never
discarded; for positional components so is omitting one, and so is supplying one argument
where the variant declares several (unless the variant's single component *is* that tuple).
The rule sits in Types §9.3 beside the enum bullet and is restated in Grammar §3.4, where
the union-only wording sat. It does **not** import §6.3's other raw-union prohibitions
(named arguments, `m()`) by itself. Those two questions — whether a variant may declare named,
defaulted components, as the manifest appendix's `Machine` does, and whether `E.N()` spells a
parenthesis-less `E.N` — were filed as spec#36 and are decided by TYP-17: named components
are admitted and bind by name as a struct's fields do, and `E.N()` is ill-formed.

**Rejected.** *Permitting surplus arguments and discarding them, on the ground that the rule
was named only for unions.* Rejected on I3 and FND-3: an argument the author wrote that the
compiler quietly ignores is a hidden operation, and a second implementation would have to guess
whether the surplus binds, drops, or errors — the exact guessing the bar forbids. The
asymmetry that produced the gap (a rule stated once, for one of two sibling constructs) is a
specification defect, not a licence: §6.3's rule is about arity at a constructor, and an enum
variant constructor is a constructor.

**Consequences.** §9.3's enum bullet and Grammar §3.4 carry the sentence, and the
`variant-ctor` comments in Grammar §3.4 and Types §11 point at §9.3. The three fixtures become
refusals the spec mandates, so their headers may cite §9.3 without qualification — unlike the
rest of the #1443 cluster, where the refusal is a known deviation (CG-15). Compiler work: a check-level diagnostic at the variant
constructor, which is a widening of an existing arity check rather than a new mechanism.

---

### TYP-16. A bare literal binding takes the documented literal default — spec#25
*provenance: refines TYP-8 (context-typed literals, documented default) on TYP-6 (the
  conversion lattice) · spec: Declarations §3.2, §3.4; Types §9.1, §4.2, §4.3; Memory §5.3.1*

**Question.** Declarations §3.2 said a `value` whose type is not determinable on its own,
"e.g. a bare integer literal with no context", MUST be annotated — so `x := 5` was
ill-formed. Declarations §3.4 and Types §9.1 said an integer literal with no context takes the
documented default, the target's native signed integer — so `x := 5` was well-formed. Two
answers to one question, below the FND-3 bar; and the answer decides what an implementation
refuses at a site like `mut i := 0` followed by `f(i)` with `f` taking `usize`.

**Decision (owner, 2026-11-07).** **The documented default stands** (Declarations §3.4 and
Types §9.1 unchanged). A bare integer literal is determinable on its own, so `x := 5` is
well-formed and `x` is the target's native signed integer. §3.2's example now reads "a
literal that needs a non-default type", which is what §3.4 already requires to be annotated
or constructed. The consequence is stated in §3.2: inference is local, so later uses never
revisit the type; `mut i := 0` is the native signed integer (`i64` on a 64-bit target), and
using it where `usize` is expected is a signed→unsigned **numeric** conversion, never
implicit (Types §4.2, §4.3; I8) — the site writes `usize(i)`, or the binding is annotated
`mut i : usize = 0`. Memory §5.3.1's escape example, which used `x := 0` inside a function
returning `ptr(u64)`, now annotates `x : u64` so it shows only the error it is about.

**Why.** The default is a defined, documented convenience: I3 is met because the
specification states it, and the explicit form (`x : T = 5`, `T(5)`) stays expressible
(I1, CG-11). Two chapters already said it; §3.2's parenthetical was the outlier.

**Rejected.**
- *Annotate every bare literal binding* (drop the default for bindings). The default is
  still needed wherever else a literal has no context, so the rule would split in two for
  no gain (PRIN-1).
- *Infer the binding's type from its first use* (`mut i := 0` becomes `usize` because `i`
  is later passed to a `usize` parameter). Action at a distance: the type of a binding would
  depend on lines below it, against §3.2's local inference, and which use counts as "first"
  would need its own rules that the specification does not have.

---

### TYP-17. Variant components may take the struct field form; a nullary variant has one spelling — spec#36
*provenance: extends TYP-5/TYP-8 (construction, declared defaults) and TYP-15 (variant
  constructor arity) to named variant components; carries TYP-11's `m()` rule to enum variants;
  makes TOOL-18's `Machine` declaration expressible · spec: Types §6.2, §9.3, §9.4; Grammar §3.3,
  §3.4; manifest appendix §3.1 (and every `Machine.Com` site)*

**Question.** The manifest appendix's prelude `Machine` enum (TOOL-18) declares variants with
**named, defaulted components** — `Linux(arch : Arch, env : Env = ‹arch-default›, …)` — and
constructs them by name with defaults omitted (`Machine.Bare(arch = Arch.aarch64)`), but
Grammar §3.3's `variant` production admitted only positional component types and Types
§6.2/§9.3 defined no named or defaulted component: the language could not produce the
declaration its own appendix requires. Separately, for a variant declared without
parentheses, nothing said whether `E.N()` spells `E.N` (a raw-union member's `m()` is a
diagnostic, §6.3), and the appendix wrote `Com ( )` / `Machine.Com()`.

**Decision (owner, 2026-11-08).** **A variant's components take the struct field form
`ident : type-expr [= expr]`, and the variant is constructed by name, a defaulted component
omittable, exactly as a struct constructor; positional components stay valid. A nullary
variant has one spelling, without parentheses: declared `N`, constructed `E.N`; `E.N()` is
ill-formed, as for a raw-union member.** Two consequences of "the struct field form … exactly as
a struct constructor", not separate decisions: one variant's components are all positional or
all named — the two forms are the tuple and the struct shapes, and a variant takes one of
them — and a named-component variant takes **named** arguments only (a struct constructor has
no positional form); TYP-15's surplus rule applies unchanged (no argument without a component to
bind). The manifest's `Com ( )` becomes `Com` and `Machine.Com()` becomes `Machine.Com` in every
chapter, appendix and decision.

**Why.** The manifest is the most visible v1 surface, and the struct field form with defaults
already exists (Types §9.3/§9.4), so admitting it in a variant adds a place where an existing
form is accepted, not a mechanism (PRIN-1). A default is still a value the author wrote in the
declaration, so §9.4's "no language-imposed default" holds. One spelling for a nullary variant
keeps enum variants and raw-union members under the same rule, and gives a reader and a second
implementation one form to expect (FND-3).

**Rejected.**
- *Rewrite `Machine` with positional variants and a struct payload* (`Linux(LinuxTarget)`): no
  language change, but every manifest example and TOOL-18 changes and each construction gains a
  nested constructor — the cost lands on the most-written v1 surface.
- *Accept `E.N()` as a second spelling of `E.N`* (what the compiler did, fixture
  `issue513_variant_arity_nullary_control`): two spellings for one value, and an asymmetry with
  raw-union members for no gain.

**Not decided here** (filed as spec#44, decided by TYP-18): the payload type a named-component
variant presents to `typeinfo` and `T.(v)(p)`; how a pattern binds named components; and whether
`E.N()` is a valid **pattern**.

**Consequences.** Grammar §3.3 gains `variant-components` / `variant-field` and drops the empty
parentheses from `variant`; Grammar §3.4 and Types §9.3 state the named binding and the `T.V()`
diagnostic; Types §6.2 describes the three component forms and §9.4 the component default. The
compiler accepts `E.N()` today; that becomes a refusal the spec mandates.

### TYP-18. A named-component variant's payload is the anonymous struct of its fields; patterns bind by name, a subset — spec#44
*provenance: follows TYP-17 (named variant components) and refines CT-9's faithful
  `Variant.payload` and CF-2's destructuring patterns · spec: Types §6.2; Comptime §5.1, §5.5;
  Control Flow §5.2; Grammar §3.5; Stdlib appendix §4.1*

**Question.** TYP-17 settled how a named-component variant is declared and constructed, not the
other side. `Variant.payload` was `None`, the component type, or the tuple of component types, so
`Linux(arch : Arch, env : Env = …)` read as payload `(Arch, Env)`, its names and defaults lost to
`typeinfo` and `T.(v)(p)`. Nothing said whether a pattern binds named components by name,
positionally or both, or may omit some (the same omission question was open for struct
destructuring), nor whether `E.N()` is a pattern for a nullary variant.

**Decision (owner, 2026-11-08).** (1) The payload of a named-component variant is the
**anonymous struct of those fields** — names, types, defaults and declaration order as declared;
`Variant.payload` is `Some(struct { … })`, and `T.(v)(p)` binds that struct. Positional
payloads are unchanged; the layout is the same either way (§6.1). (2) A pattern binds named
components **by name only** and may list a **subset**; unlisted components are ignored. The
same subset rule applies to struct destructuring. (3) `E.N()` is ill-formed as a pattern too.
Consequences, not separate decisions: a positional pattern argument against named components
or a struct is ill-formed (by name only; a struct constructor has no positional form, TYP-17), and a name that names no component, or is listed
twice, is a Semantic diagnostic (there is nothing to bind, as TYP-15 refuses a surplus
constructor argument).

**Why.** TYP-17 made these components struct fields, so the payload is the struct of them, as a
positional payload is the tuple of its components: a generic derive or serializer sees the names
(`p.arch`), and nothing moves in memory. A by-name subset pattern mirrors the constructor, which
omits defaulted components, and keeps every existing pattern valid when a component is added
(I10 additivity). One spelling for a nullary variant in patterns matches TYP-17's constructor.

**Rejected.** *Keep the tuple payload* — introspection loses the names the declaration gave.
*Every component listed* (`_` for the rest) — a pattern breaks whenever a defaulted component is
added. *By name or positionally* — two spellings, and positional order over named fields is the
coupling the named form exists to avoid. *`E.N()` accepted as a pattern only* — two spellings.

**Left open.** Whether the by-name list may be empty and the arity rules of positional patterns
(a bare variant pattern for a variant with components, the sub-pattern count): spec#68. Whether
`typeinfo`'s `Field` reflects a default: spec#69. Whether field names and defaults take part in
an anonymous struct's identity (Types §4.1): spec#79.

---

### TYP-19. More than one `@convert` accepting the operand is an ambiguity error, whatever the sources — spec#122
*provenance: refines TYP-6 (§4.6 conversion-constructors) and TYP-14 (dispatch before the brand
  crossing), on Declarations §3.4 (a literal takes its type from the target parameter) · spec:
  Types §4.6*

**Question.** §4.6's dispatch step (2) selects "the **one** in-scope `@convert`" to `T` whose
parameter accepts `typeof(v)`, and the ambiguity rule covered only two conversions matching the
same (source, target). Two conversions to `T` from **different** sources can both accept one
operand — most simply an untyped literal, which takes its type from the parameter (Declarations
§3.4): with `@convert`s to `B := brand(u64)` from `u32` and from `u64`, both accept `42`. Is
`B(42)` ill-formed, or does the missing "one" fall through to step (3), the brand crossing, so
that neither conversion runs?

**Decision (owner, 2026-11-09).** A site where **more than one** in-scope `@convert` to `T`
accepts `typeof(v)` is an **ambiguity error**, whatever the conversions' sources; it never falls
through to step (3). An untyped literal is accepted by **every** candidate whose parameter can
represent it (Declarations §3.4). The explicit form stays expressible: `B(u64(42))`, or an
annotated local (I1, CG-11).

**Why.** One rule for struct and brand targets and no guessing (FND-3). A conversion to a brand is
where a guard lives (TYP-14); a site that names two guards must not silently run neither.

**Rejected.** *No unique accepting conversion falls through to step (3)* — a brand with two
guarded conversions would be built with neither guard and no diagnostic, against TYP-14's purpose
and close to an I11 silent value; the struct case would still fail, with a less helpful
diagnostic. *An untyped literal takes its default type before the parameters are asked* —
contradicts Declarations §3.4 ("the target place/parameter"), makes `P(20)` with a single `u64`
conversion ill-formed, and sends brand literals to the crossing as the previous option does.

### TYP-20. `bitcast` between a pointer and a floating-point type is ill-formed — spec#169
*provenance: refines TYP-6's reinterpret class (Types §4.4); reads the grant-only integer↔pointer
  crossing (Memory §4.5) · spec: Type System §4.4, §12 item 5*

**Question.** Types §4.4 allowed `bitcast` between types of equal bit-width and named only
pointer↔integer as a crossing that needs an `unchecked` grant. Whether `bitcast` between a pointer and
a float of the same width (`bitcast(f64, p)`, `bitcast(ptr(u8), x)` with `x : f64`) is well-formed, and
under what grant, was not said; `check` accepted `unchecked bitcast(ptr(S), x)` with `x : f64`
(compiler#1789) and the IR keeps it refused (compiler#1862).

**Decision (owner, 2026-12-08).** **Ill-formed** (the brief's option 1), in either direction, at any
width and inside a grant too. The two-step form stays: `bitcast(f64, unchecked bitcast(usize, p))` on a 64-bit target.

**Why.** Nothing in real code needs it: at compiler and benchmarks `origin/main` (2026-12-08 brief),
`bitcast\(f(32|64),` matches 2 lines, both from an integer (`lib/std/serialize.al:161`,
`test/issue1747_bitcast_equal_width_ok.al:5`), and no line casts between a pointer and a float in
either direction. The explicit form stays expressible with the operations already defined (PRIN-1,
CG-11), and the refusal can be relaxed later without breaking programs (I10).

**Rejected.** *Well-formed under an `unchecked` grant, like pointer↔integer* — an address read as a
float gives the same knowledge as one read as an integer, but it adds a second spelling of a crossing
already expressible through `usize`, with no real use.

### TYP-21. A `str` is a `[u8]` for every slice operation and for the fields `.ptr` / `.len` — spec#174
*provenance: refines Types §7's "`str` — a slice of UTF-8 bytes (`[u8]`)" and SYN-3's explicit
  length units; reads OP-9 and STD-4 · spec: Type System §7; Stdlib appendix §3.6*

**Question.** Types §7 declares `str` a slice of UTF-8 bytes, while Stdlib appendix §3.6 gives `str` its
own list (`byte_len`, `codepoint_count`, `chars`, `bytes`, `str_at`), says length is reported "with
explicit units", and spells identity through `bytes(a).ptr`. Whether the slice operations of §3.5
(`len`, `first`, `last`, `iter`, sub-slicing) and the pair's fields `.ptr` / `.len` apply to a `str` was
not said in one place; the IR builder refused `s.ptr` (compiler#1863 shape (b), 54 `src/` functions at
0.7.0) while the checker accepted both fields.

**Decision (owner, 2026-12-08).** **A `str` is a `[u8]` for every slice operation and field** (the
brief's option 1). `s.len` / `s.len()` is the length in bytes and `s.ptr` the address of the first byte;
`first`, `last` and `iter` work over bytes; `byte_len` stays as the spelling that names its unit. Not
settled here: what a sub-slice `s[a..b]` is. The brief left open whether it must end on code points,
as the scalar index must (OP-9), and spec#78 asks that together with its result type, so the chapters
leave the whole `str` range index to spec#78 rather than read it as `[u8]`'s.

**Why.** Types §7 already declares the fact: a byte length is declared and visible in the type, not
hidden (PRIN-3, PRIN-4). Every line of real code stays as written — measured at compiler `206a7636` and
benchmarks `f042420`, on names declared `: str`: `s.len` 18–57 library, 37 test and 355–500 `src/`
sites; `s.len()` 13–18 test sites; `s.ptr` 2–10 library, 2 test and 57–84 `src/` sites; the library's
own `byte_len` is written `return s.len`. One representation, one set of operations, and the explicit
`byte_len` / `bytes(s)` forms stay expressible (I1, CG-11).

**Rejected.** *Only §3.6's own list* — every length names its unit, but roughly 480–710 lines break,
most in the compiler's `src/`, the library's `byte_len` could not be written as it is, the typical
`while i < s.len {` and `unchecked bitcast(usize, s.ptr)` become longer spellings of the same fact, and
compiler#1863's 54 functions would wait on the `bytes` lowering (compiler#1861). *The pair's fields
apply, the slice operations do not* — `s.len` well-formed but `s.len()` not, although UFCS makes
`x.len()` ≡ `len(x)` for every other slice: one name with two answers, and the tests that write
`s.len()` break.
