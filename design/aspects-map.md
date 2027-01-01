# Aspects map

The **design** order followed dependencies (from semantic cores to syntax); the order of presentation
in the book will be fixed when writing. Status: `[ ]` not started · `[~]` in progress · `[x]` designed.

---

## Status (high level)
**DESIGN PASS COMPLETE — all aspects 0–14 covered + cross-cutting (concurrency/overflow/float).**

The full decision rationale lives by theme in **`decisions/`** — see
**`decisions/README.md`** for the index. This map tracks only **aspect/chapter status**
and **deferred (additive) growth**.

---

## Aspects

- `[x]` **0. Composition / limits.** FND-10/FND-9: single language, unified grammar/AST; **no tier ladder** —
  restrictions via **orthogonal limits** (`no_abstractions`/`no_alloc`/`freestanding`/…); single `.al`;
  manifest ceiling + in-file stricter. `no_abstractions`'s precise 1:1 allow-list is **CG-12** (Assembly §1.1).
  (FND-9, FND-12, FND-11, FND-10, CG-12)
- `[x]` **1. Language manifesto.** FND-4, FND-5: thesis, niche, pillars (I1–I11), non-goals (1–10).
- `[x]` **2. Invariants and contracts.** I1–I11 (see invariants.md).
- `[x]` **3. Execution and memory model.** Subnodes: vocabulary (MEM-6), storage classes (MEM-7), mutability
  (MEM-7), pointers (MEM-8, refined by MEM-9 and MEM-10; `p + n` / `p - n` is a byte offset with `n`
  unsigned, and `n + p` / `p - q` are ill-formed, MEM-17), keystone "storage+lifetime" — **one language reference (scoped) + a library
  allocator-provider menu over first-class reference tokens** via `@alloc(value)` (MEM-1/STD-1, reframed by MEM-3; `get` ordinary via a
  `scoped` second-class return, transient in checked code; every `Arena` an owning value consumed by `close`;
  `arena_over` over a caller buffer an `unchecked` call, except over a `@static` place, which is checked),
  closures (FN-6), copy/move+linearity (MEM-2); a value-expression in a read-only `ptr(R)` receiver slot gets a
  caller-owned temporary to the end of the full expression, and a field, tuple component or array index of a
  value-expression is a value-expression, so `f().x = 1` is ill-formed (MEM-11); an owning value-expression there gets no temporary and the call is
  ill-formed, and `Vec(T)`, `String` and `HashMap(K, V)` are `@owning(Mechanism.region)` over a `ptr(mut Arena)` only:
  non-copyable, dropped without `free` unless a type argument is owning, and then released by an explicit `free`
  (MEM-12, MEM-16; over an owning element `free`/`clear`/`truncate` trap unless drained, STD-11;
  `for x in v` borrows `v`, CF-11); the comparison relations borrow an
  owning operand (MEM-13; open: spec#126, #128); a static closure's capture slots are immutable, so a capture is
  read-only in the closure body (MEM-14); an allocator parameter is an `in` `ptr(mut X)` with `X` the
  protocol `alloc`, an `A : alloc`, or a concrete allocator type such as `Arena`, all elidable, a concrete
  one only with an elided argument of exactly its type (MEM-15; its `A` is inferred when it is elided,
  FN-17). Joint detailing is complete.
- `[x]` **4. Type system.** Foundations TYP-1–CT-2; detailing TYP-2–TYP-15, TYP-17–TYP-21 (TYP-16, the
  literal default, is under aspect 5)
  (`bitsN` core + interpretations u/i/f,
  construction machinery, aggregates, layout control, value construction, `uint(N)` multiword unsigned
  integers at multiples of 64 — `u128 ≡ uint(128)`, TYP-10; raw-union members have one
  zero/single/anonymous-tuple payload with fixed construction, layout, copy, comptime/static,
  and definitely-active access rules, TYP-11; a float-spelled literal is never an integer
  initializer, TYP-13; an in-scope `@convert` precedes the brand crossing it guards,
  TYP-14; more than one in-scope `@convert` accepting the operand is an ambiguity error,
  TYP-19; an enum variant constructor takes no argument beyond its declared components (exactly
  their count when positional), TYP-15; a variant's
  components may take the struct field form, constructed by name with defaults omittable, and a nullary
  variant is spelled `N` only, never `N()`, TYP-17; a named-component variant's payload is the anonymous
  struct of its fields, and a pattern binds named components and struct fields by name, any subset, TYP-18).
  A `bitcast` between a pointer and a floating-point type is ill-formed; it goes through `usize` (TYP-20).
  A `str` is a `[u8]` for every slice operation but the open range index (spec#78) and for `.ptr` / `.len`,
  so `s.len` counts bytes (TYP-21).
  `@require` is the explicit non-owning-underlying constructor gate with an ordinary ABI
  predicate call (TYP-12).
- `[x]` **5. Declarations and bindings.** Unified form `name:type=value` (FN-1), scope/shadowing/order,
  no `const` (FN-2); a bare integer literal binding `x := 5` takes the documented literal default, the
  target's native signed integer, and a later use never re-types it (TYP-16); a bare float literal takes
  `f64` (TYP-13).
- `[x]` **6. Functions / parameters / ABI.** Result via one output-place model: anonymous projected `-> T` or named `out`, with `in`/`in out` directions + projection (FN-4),
  function values (FN-6) + the function-value **type** `fn(T…)->R` (FN-10; a function value has the target's
  default convention — direct calls use the declared one, indirect calls the default) + the type-erased **`dyn fn(T…)->R`**
  closure surface (`dyn` keyword + `dyn_over` over explicit storage, FN-11 — resolves the §6.3 dyn spec gap),
  overloading by signature (FN-7; a module-level function named like a base-prelude function joins its
  overload set rather than shadowing it, FN-15), ABI=comptime value + passing modes + defaults/named + variadics (FN-5;
  a non-literal argument in a comptime-variadic's template place — its first fixed `str` parameter — is a valid,
  untemplated call, FN-13/STD-5; a comptime-variadic's pack name is not a value, only a `comptime for`
  collection, FN-14, or forwarded whole as the trailing argument to a comptime-variadic, a template
  parameter forwarded beside it counting as its call's literal, FN-18; a short call that could omit
  either an elided allocator or a defaulted parameter is ill-formed, FN-16, and so is one whose
  trailing variadic could take the allocator's argument, the allocator being named beside the
  positional arguments instead, FN-19; the callee's signature decides which comptime type-parameters a short call
  writes — one only the `->` result mentions is written in every call, one a runtime parameter's
  type mentions is inferred, and written only together with the allocator, by position, FN-17;
  supplied defaults are evaluated after the written arguments, in parameter order, FN-20, and see the
  parameters declared before their own, type-parameters included, and the declaring scope, FN-21).
- `[x]` **7. Control flow.** Raw asm (labels/jumps) + structured (if/match/loop/while/for/
  break/return) in a single language (CF-1/FND-9); match exhaustive; safety via MEM-2/TYP-8; `for x in e`
  applies `iter` to `e` as a receiver with auto-ref, so it borrows an owning `e` (CF-11); `if e is P` /
  `while e is P` test one pattern, defined as a `match` (CF-12); a range's element type is the common
  type of its bounds, a literal bound taking the other's type, two literal bounds the native signed
  default (CF-13).
- `[x]` **8. Modules / visibility / packages.** Single tree (files-by-path + `mod{}`; a scanned file or
  directory stem must be an identifier that is no keyword or reserved word, contextual keywords included,
  else the package is ill-formed, MOD-17, MOD-18), private+`pub`-chain
  (down-tree privacy) with module scopes nested along the tree, so an ancestor's names are in scope
  unqualified in a descendant and a descendant's own binding shadows them (MOD-16),
  import/reexport = declaration `name := path` (`use` removed, MOD-4), dep local namespace names (MOD-14),
  no duplicates (MOD-8/MOD-4). FFI/linking manifest model specified: per-library **link mode**
  (`static`/`dynamic`, static default) → hermetic-static default binary, non-hermetic status
  manifest-determinable + toolchain-surfaced (MOD-9).
- `[x]` **9. Comptime and generics.** Boundary (CT-7; a constant expression — literals
  combined by the built-in scalar operators, `-16`, `0 - 1` — is comptime by its form, CT-13; an integer one is
  computed exactly and its result checked like a literal, `-1 : u8` rejected and `-128 : i8` accepted, `unchecked`
  changing nothing, a floating-point one per operation in its IEEE format, CT-14; its `/`, `%` and `& | ^ ~` give the signed
  run-time operators' answers, `-7 / 2` = −3, `~7` = −8, CT-16; open: spec#86, #87, #88), generics (CT-3; a variant constructor written through an unapplied type-function, `Option.None`, takes its type arguments from the slot it fills, CT-15), constraint-predicates (CT-4),
  comptime execution (CT-8), introspection (CT-6; every `TypeInfo` case carries `owning`, whether `T` is owning, STD-12) + comptime field projection `a.(f)` (TYP-9) + comptime
  variant matching `T.(v)` (CT-9 — together making the v1 structural derives ordinary library code over
  `typeinfo` for **every** type, struct/array/enum, with no comparison built into the compiler's checker or
  code generator — the derives are prelude code, and the owning-container arm that names alloc-tier types lives
  in the compiler-provided prelude built per translation unit with its limits, STD-8; a slice or `str`
  compares by content through the derive's view arm, STD-4, and so do the owning `Vec(T)` and `String`, STD-6;
  a `HashMap` compares its entries for `==`, and `<` / `hash` over it are ill-formed, STD-9;
  open: spec#101, #102, #103),
  `when`-guard (CT-5), operators (OP-2; bit shift/rotate `shl`/`shr`/`rotl`/`rotr` = named call/UFCS ops, OP-6;
  `a[i] ⊕= rhs` on a library aggregate = `index_set(a, j, at(a, j) ⊕ rhs)`, `a` and `i` each evaluated once, OP-7;
  a write into the element through it, `a[i].f = x`, is refused, OP-8; a `str` index is the built-in slice read
  plus the code-point-boundary check, a read-only place, so `ptr(s[0])` is well-formed, OP-9;
  a built-in element store `xs[i] = v` evaluates the base, the index, then `v`, then the bounds check, OP-10;
  every store `place = rhs` evaluates the place first — its base, indices and dereferences, each index
  check at its own site — then `rhs`, OP-13;
  `f32` / `f64` have no `%`, and `%` with a floating-point operand is ill-formed, OP-11;
  a built-in array/slice/`str` index, and each array/slice range bound, is of any unsigned integer type, a signed one
  ill-formed with a diagnostic suggesting `: usize`, OP-12).
- `[x]` **10. Assembly correspondence.** Instruction intrinsics/1:1 (CG-2); checked-guards emitted at the operation site, never by an intrinsic (CG-13); operands/registers/
  `at()` (arch surface)/UFCS-SIMD (CG-2), data (`[u8;N]`/embed) + data-driven arches (CG-2); an operand is an ordinary
  expression, so `movq(rbx, 0 - 1)` in an ABI-framed function is well-formed where its operator is admitted (its
  operand an immediate, a constant expression being comptime, CT-13) and an implementation's refusal to lower it is a known deviation, not a
  specified rejection (CG-15); that register materialization is the instruction intrinsics' only — `asm(…)` emits exactly
  its template, and an operand of it not already of a §5 kind is a specified compile error (CG-16); an immediate slot and an
  integer `at(…)` field take the native signed integer as context, the exact value then checked against the slot's
  encodable set in the arch table alone (signed or unsigned range, bitmask pattern, rotated immediate) (CG-18); a `@reg(name)` binding is a register operand
  (naked body, intrinsic, `asm`), a bare-`@reg` one is not and `asm(…)` rejects it, and a register the source names is
  reserved from that function's placement (CG-19; across a call, in removed branches and from `@inline` bodies open, spec#93);
  under `no_abstractions` a constant expression (`disp = -16`) is admitted, the value-operators being forbidden only at a
  run-time operator site (CG-17). Content — additive data.
- `[x]` **11. Codegen / lowering / GAS.** Pipeline structured→backend-specific assembly-correspondence→backend emission
  (GAS→as→ld for register-ISA backends); lowering rules = contract I1;
  determinism; centralized emission; containers by target (CG-1).
- `[x]` **12. Standard library / built-ins.** Prelude tiering (base/alloc/std) + auto-DCE;
  intrinsics vs builtins; panic/exit/assert, `trap()` (CG-13); allocators `@alloc(value)` (STD-1); the
  Concurrency families (atomics, `volatile`, the 20 overflow policy functions, `fma`, `saturating_convert`, the constants
  `NaN`/`Infinity`) enumerated by name and signature in the appendix (STD-1/CC-2/CG-8/CG-9); output: the
  `{}` template `format(w, "…", args…)` over any `Writer` and `print` as `format` to standard output, hosted only
  (STD-5); `format` returns `Result(usize, E)`, writing every fragment and stopping at the first failure, `print`
  returns nothing and traps in every mode on a failed write, its fallible form being `format(stdout, …)`, and a
  hole renders integers, `bool`, `char`, `str` and floats (shortest round-trip), any other type a comptime error
  (STD-7); `Vec(T)` admits an owning `T`, whose element is exchanged (`replace`/`swap`) or lent
  (`scoped` `at_ptr`/`at_mut`), never read by value or overwritten (STD-10; `Vec(T)`, `String` and `HashMap(K, V)` themselves are `@owning(Mechanism.region)`: dropped without `free` unless a type argument is owning, and then released by `free`, MEM-12, MEM-16; the rest of the owning
  case is spec#96, #126, #128; `free`/`clear`/`truncate` over an owning element trap unless the
  vector is drained, STD-11, a check guarded at comptime by `typeinfo(T).owning`, so absent for a non-owning `T`, STD-12;
  a store through a pointer to an owning place spec#97); `push`/`push_str`/`insert` return nothing and trap on
  allocation failure (`insert` ill-formed over an owning `V`), `HashMap`'s `replace` traps likewise and returns
  the displaced `Option(V)`, their `try_` siblings return `Result(…, AllocError)` (STD-13);
  `str_at` takes its address as `ptr(u8)`, a raw call still requiring `unchecked` (STD-14).
- `[x]` **13. Tooling.** Manifest schema (configuration→build-plan), CLI, diagnostics (stage+span),
  cross-toolchain + reproducible builds (TOOL-1), the `@test` construct + `alatyr test` runner (TOOL-5),
  per-module compilation + the output-neutral content-addressable cache / incremental build (TOOL-6).
  Build defaults: the artifact name — the manifest binding plus the `kind`×`container` affix (TOOL-11);
  the entry point as an Alatyr path + the `startup` mode `raw`/`libc` (TOOL-12) with the per-target
  entry prologue `@abi(entry)` (FN-12), implicit on the entry declaration, default `main` (TOOL-31); fixed project paths + the `target_dir` layout + CLI-only
  relocation (TOOL-13); upward manifest discovery + the manifest-less invocation (TOOL-14); and symbol
  emission per artifact `kind` with `target.kind` visible to source (MOD-13), and the manifest handle's
  status — package-wide by down-tree privacy, never `pub`, clashing with a same-named module (TOOL-15).
  A dependency carries **one** local namespace name, `Dependency.name`, with `alias` removed (MOD-14);
  vendoring — and with it `vendor_dir`/`--vendor-dir` — is deferred post-v1 (TOOL-16); the configuration
  prelude splits into manifest-only structures and source-visible enums, `target.*` is a closed set, and
  `check` is defined (TOOL-17). The **platform is a `Machine` variant**, not a bag of sometimes-applicable
  `Target` fields — `os`/`container`/`endian`/`subsystem`/`env` become projections, the supported set is
  `(variant, arch)` pairs, and a non-ISA backend is a new variant (TOOL-18). **Android** is such a variant,
  carrying the API level (TOOL-19). The toolchain's output contract is the **build plan** (`--plan` /
  `alatyr plan`); distribution packaging (`.deb`, APK, …) is deliberately **not** a `Kind` and not a
  command — an external tool, or a future `publish`, consumes the plan (TOOL-20). The CLI reports on
  itself through the **introspection** pair `help`/`version`, valid outside a package, with `version`
  reporting the specification revision — conformed to, or a target revision with its published
  deviations (FND-13) — and a bare invocation failing with help on stderr (TOOL-21); an
  **unrecognised argument** is an invocation-level Config diagnostic, never a source path (TOOL-14);
  **output verbosity** may not affect a build (TOOL-22); `fmt` lays out a `match` whose arm bodies are all
  single expressions on one line when it fits and every other `match` one arm per line (TOOL-23), and a
  value-`if` whose branches are all single expressions likewise, every other one wrapped (TOOL-24),
  while a value-position `comptime if` and a `comptime match` are always wrapped (TOOL-32); a
  list or operator chain holding an always multi-line element is wrapped one element per line
  (TOOL-25); an overflowing binary-operator chain breaks after each operator, the operator ending the
  line (TOOL-28); an overflowing member chain breaks before each `.`, the receiver on the first line
  (TOOL-29), and always when a comment stands inside it (TOOL-33); a range is never broken at
  `..` or `..=` (TOOL-30); a trailing comment on a line `fmt` expands trails the first output line
  (TOOL-26); and on a directly driven non-ISA backend `target.os`/`target.env` match no variant,
  like `target.arch` (TOOL-27).
- `[x]` **14. Lexis and grammar.** Lexis (SYN-1), separators (SYN-4; `match` arms by newline or `;`
  only, no comma after an arm, SYN-8; a line continues when its first token cannot begin a
  statement, from a closed list, SYN-12), declarations/expressions (SYN-5), the explicit discard `_ := expr`,
  the lone `_` not a name (SYN-9), a deferred action with a value ill-formed (SYN-10), `not` binds tighter than a comparison (SYN-11),
  attributes `@` — flat syntax + a **family taxonomy** (storage/layout/contract/abi/codegen/linkage/build/
  control/test) for docs & diagnostics, no `@family.name` (SYN-7/3B; isolation via the diagnostic, which names
  the family), control/blocks (CF-1), memory word-functions `ptr`/`deref`/`size`/`align` (MEM-7), `snippet`-removed/`@label`-labels (CF-6/CF-4).
  14.7 EBNF = assembly in the spec while writing.

## Cross-cutting refinements

Cross-cutting decisions — concurrency (`decisions/concurrency.md`), overflow / float / the
verification mode (`decisions/codegen.md`) — are articulated in `decisions/`.

## Deferred (additive future, FND-6) — NOT design gaps, but content/growth
- Instruction sets/arches (CG-2), additional stdlib types/functions beyond the closed v1 surfaces (STD-1), further atomic
  operand types (`bool`, `bitsN`, floats) and policy functions for `uint(N)` (CC-2/CG-8), refcount mechanism
  (MEM-1), **`uint(N)` at non-multiple-of-64 widths** (a partial top word + its mask/carry/overflow rules),
  **sub-native** widths (byte-plus-mask), and **signed** multiword `int(N)` (v1 pins `uint(N)` at multiples of
  64 only, TYP-10), per-function effects/effect polymorphism (FND-11), sugar keywords `fn`/`struct` (FN-1),
  a **calling convention in the function-value type** (`@abi(X) fn(T…)->R`; v1 function values have the
  target's default convention, FN-10), bindgen
  (FN-8), dependency **version constraints + a registry/resolver** (v1 selects by path / git ref only, MOD-7),
  **multi-package workspaces** (no `members` field in v1 — several packages in one repository are wired by
  ordinary path dependencies, TOOL-9),
  `Send`/`Sync` library predicates (CC-5), a **volatile-qualified pointer** `ptr(volatile T)` (CC-2),
  **non-GAS backends** (WASM/WAT, …; the abstraction is fixed by CG-4, the backend itself is additive),
  **prelude convenience catalogs** over the v1 protocol shapes (STD-1): iterator adapters
  (`map`/`filter`/…), `Display`+derive (gated on `typeinfo`) / `format->String` (gated on alloc) / `write_all` over `Writer` — *the minimal alloc-free scalar rendering, the `{}` template `format(w, …)` and the hosted `print` are v1 (STD-5), with a closed v1 hole set that `Display` would widen (STD-7)*, broader structural derives
  (`clone`/three-way `compare`/streaming `Hasher`/serialization), field-level `typeinfo` annotations.
  Implementation details: the `gen` provider surface (its generational-ref representation) + the OS-backed region provider (contracts set by MEM-1; the
  region/handle v1 surface is now specified by **MEM-3** — `Handle(T)`, `@alloc`→handle/trap, access via `get`).
  **Allocator providers:** v1 has the **`arena`** provider surface only (region mechanism, §5.2.1/MEM-3);
  **`gen`/`manual`/`system` are additive** (surfaces specified when first built). There is **no package-wide
  `allocator` manifest field in v1** (deferred/additive — no zero-config default provider; `arena_over` needs a
  caller buffer); allocation is **per-site `@alloc(value)`** on every target. The alloc-tier containers are
  over a `ptr(mut Arena)` only in v1; **allocator-generic containers** (`Vec(T, A)`) and **further
  `@owning(Mechanism.…)` arguments** (other mechanisms' droppable values) are additive (MEM-16).
  A **place-returning index operation** (`index_ptr`) for a library aggregate, which would make `a[i].f = x`
  expressible in place — it needs its own rule for the pointer across a reallocation (OP-8).
  A **named float-remainder function** (`f32` / `f64` have no `%` in v1, OP-11).
  Cache fingerprints (TOOL-4). **Vendoring** — a vendored `DepSource` surface, its lockfile check, its place
  in MOD-10's source identity, and the `vendor_dir`/`--vendor-dir` pair withdrawn from v1 with it (TOOL-16).
  All addable without breakage (FND-6).
