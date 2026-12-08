# Alatyr

**A systems programming language whose ceiling of expressiveness equals the assembler's —
with abstractions that stay transparent in code generation.**

![spec version 1.15.0](https://img.shields.io/badge/spec-1.15.0-blue)
![status: draft under review](https://img.shields.io/badge/status-draft%20under%20review-orange)
![license CC BY 4.0 / Apache-2.0](https://img.shields.io/badge/license-CC%20BY%204.0%20%2F%20Apache--2.0-green)

This repository is the **specification** of Alatyr. It is not a compiler, and it contains
no implementation code: the reference toolchain and the standard library are developed in
a [sibling repository](#the-alatyr-repositories) and are built *against* this text. What
is maintained here is a living, versioned, normative document, held to one bar:

> **Two independent toolchains built strictly to this specification produce compatible
> results without guessing.**

That bar (`FND-3`) is why the repository looks the way it
does: every rule has a recorded reason, every term has one definition, and a
contradiction between two files is a defect to be fixed rather than a matter of opinion.

---

## Status

**Version `1.15.0` — the Alatyr v1 specification, under review. Not accepted.**

Revision 1.15.0 records fourteen normative decisions. A built-in index is of any unsigned integer
type, and a signed one is ill-formed (OP-12). A range iterated by `for` or `comptime for` yields the
common type of its bounds, a literal bound taking the other bound's type, so `for i in 0..n` over
`n : usize` indexes and `for i in 0..3 { a[i] }` does not (CF-13). `%` is an integer operation only
(OP-11). Pointer arithmetic counts bytes (MEM-17), and `str_at` takes its address as `ptr(u8)`
(STD-14). A store evaluates its place before its right-hand side (OP-13). `bitcast` between a pointer
and a floating-point type is ill-formed (TYP-20). An integer constant expression's `/`, `%` and
bitwise operators agree with the signed run-time operators (CT-16). A `str` is a `[u8]` for every
slice operation and for `.ptr` / `.len` (TYP-21). A contextual keyword is not a valid module stem
(MOD-18). A short call whose trailing variadic could take the allocator's argument is ill-formed,
and the allocator may be named (FN-19). The entry forms stay as in 1.14.0, and an entry declaration
of another form is a located diagnostic under `startup = libc` as under `raw` (TOOL-31). And two
`fmt` layouts: a value-position `comptime if` and a `comptime match` always wrap (TOOL-32), as does a
member chain with a comment inside it (TOOL-33).

Revision 1.14.0 records ten normative decisions. It revises 1.13.0's MEM-15 and FN-17, which
made the library's ambient-allocator idiom ill-formed; 1.13.0 is not to be pinned or targeted. An
allocator parameter is an `in` `ptr(mut X)` with `X` the protocol `alloc`, an `A : alloc`, or a
concrete allocator type, and all three are elidable (MEM-15). The callee's signature decides which
comptime type-parameters a short call writes: one that occurs in no runtime parameter's type is
always written, so `vec::with_capacity(u32, n)` is well-formed (FN-17). A generic variant
constructor takes its type arguments from the slot it fills, so `return Option.None` is well-formed
(CT-15). An `if` or `while` condition may be a pattern test, `e is P` (CF-12). The entry
declaration carries `@abi(entry)` implicitly, and `entry` defaults to `"main"` (TOOL-31). `print`
returns nothing and traps if its write fails (STD-7). `push`, `push_str` and `insert` trap on
allocation failure and return nothing, `HashMap.replace` returns the displaced value, and `try_*`
siblings return the failure (STD-13). `Vec`, `String` and `HashMap` are region-backed: non-copyable,
but dropped without `free` unless a type argument is owning (MEM-16). A comptime-variadic's pack
may be forwarded as the whole trailing argument (FN-18). And `fmt` writes a value-`if` or `match`
whose every branch is a single expression on one line when it fits (TOOL-23, TOOL-24).

Revision 1.13.0 records five normative decisions. An allocator parameter is exactly an `in`
parameter of type `ptr(mut alloc)` or `ptr(mut A)` with `A : alloc`; one of a concrete allocator
type is an ordinary parameter (MEM-15). In a short call, comptime type-parameters are left to
inference, and a call that writes a type-parameter writes the allocator too (FN-17). A source file
or directory that maps to a module path segment must have an identifier stem that is not a keyword
or a reserved word (MOD-17). And two `fmt` layouts: an overflowing member chain breaks before
each `.` (TOOL-29), and `fmt` never breaks a line at a range's `..` or `..=` (TOOL-30).

Revision 1.12.0 records one normative decision. `fmt` breaks an overflowing binary-operator chain
after each operator, so the operator ends the line and the next operand continues it (TOOL-28). A
line beginning with `-` does not continue the previous one (SYN-12), and the old break-before layout
made `fmt` change a program's meaning.

Revision 1.11.0 records eight normative decisions. Module scopes nest along the module tree, so
an ancestor's names are in scope unqualified in a descendant (MOD-16). A module-level function
named like a base-prelude function joins its overload set instead of shadowing it (FN-15). A short
call that could omit either an elided allocator or a defaulted parameter is ill-formed (FN-16). A
line continues the previous one exactly when its first token is on Grammar §2.6's closed list of
continuing tokens (SYN-12). And four narrower rules: a built-in element store evaluates its
right-hand side before the bounds check (OP-10), a static closure's captures are read-only
(MEM-14), a comptime-variadic's pack name is not a value (FN-14), and `dyn_over` takes the address
form the place admits (FN-11).

Revision 1.10.0 records three normative decisions. `not` is a unary prefix that binds tighter
than a comparison, so a negated comparison is written `not (a < b)` (SYN-11). On a directly
driven non-ISA backend (WASM), `target.os` and `target.env` match no variant, as `target.arch`
and `target.container` already did (TOOL-27). And `typeinfo(T)` reports whether `T` is owning,
which guards the `Vec` release check at comptime (STD-12).

Revision 1.9.0 records 36 normative decisions taken while the compiler work exposed gaps
and contradictions (see `CHANGELOG.md`). The largest groups: **constant expressions** are
comptime by their form and evaluated exactly, then checked against their context
(CT-13, CT-14), and an assembly immediate is checked by the arch table's encodability
data (CG-18); **owning containers** — `String` and `Vec(T)` are `@owning`, released by an
explicit `free`, compared by content through borrowed operands, iterated by a borrowing
`for` (MEM-12, MEM-13, STD-6, STD-10, STD-11, CF-11); **indexing** on a library aggregate —
compound assignment is defined sugar, a write into its element is refused (OP-7, OP-8);
**explicit discard** `_ := expr` (SYN-9, SYN-10); and the `{}` template, `format` and
`print` as v1 surface (STD-5, STD-7). Cases a decision leaves open are marked in the text
and filed with the label `latent`.

Revision 1.8.0 closes two holes 1.7.0 left open, both found by measurement and
independent review rather than by reading. A `@convert` is now the operation its site
denotes **checked or `unchecked` alike** — 1.7.0 skipped it under `unchecked`, which for
a source type outside the numeric lattice left the site with no operation at all, so
`unchecked u64(b)` compiled checked and refused unchecked; the guard is instead library
code under `comptime if verify.checked`, comptime-absent where `unchecked` asks (TYP-14).
And an alias is **transparent to visibility**: it names an entity, so every use through
it is judged against that entity, never against the spelled head — closing the one-line
route by which a private sibling module's members were reachable and ran (MOD-15).

Revision 1.7.0 answers a conversion the text answered twice, and answers it once: an in-scope
`@convert` now fires **before** the builtin brand crossing, so `char(n)` runs the prelude's
code-point guard instead of silently reinterpreting `u32`. Inside an `unchecked` scope the
conversion is **still selected** — its guard is library code under `comptime if
verify.checked`, so it is comptime-absent there and the body costs nothing; `unchecked`
drops a guard inside the operation a site denotes and never substitutes another one
(Types §4.6, TYP-14). It also lets an implementation still in development name a **target revision** with its
known deviations published, rather than claim a conformance it does not have (Overview §6).

Revision 1.6.0 replaces a mechanism 1.5.0 had invented with one the language already has: the
derived `Pointer` arm is **granted library code** — it expands to `unchecked bitcast(usize, …)`
inside the generated body, exactly as `Option::get` already spells its pointer crossings — so every
confined crossing is named and granted where it is written, while a checked `hash(p)` still needs no
grant of the author's own. Nothing observable to a user moves; Type System §4.4's rule that
`bitcast` is the only reinterpret form now holds without an unnamed exception.

Revision 1.5.0 names a mechanism the text had left unnamed and resolves one collision it answered
twice: the derived walk over a `Pointer` leaf is a **compiler-known step**, not a library spelling —
every source spelling that reads address bits out of a pointer is `bitcast`, which Memory §4.5
confines, and the reference implementation's `u64(v)` fallthrough has no class in the conversion
lattice — and a heterogeneous binding over `ptr`↔`usize` is **admissible and selectable** while the
**comparison site** remains refused, so Functions §1.4 no longer contradicts itself about whether the
declaration is legal. A declared relation's body must now spell its own crossing inside its own
grant, which closes an infinite recursion the previous text permitted.

Revision 1.4.0 resolves a collision inside 1.3.0 and states a premise it was resting on:
Stdlib appendix §2.6 refused the very site Memory §4.5 allows — a comparison inside an
`unchecked` grant, where no author-declared relation can exist — and now names the
compiler-known operator relation as standing in for a declaration there; and Memory §4.5
says what a grant covers, namely the expression it is written on and not a sibling
subexpression of the same statement. The measured cost of 1.3.0 is corrected from 17 sites in
11 fixtures to 14 in 8, and four citations were fixed.

Revision 1.3.0 closes the gap between detecting a pointer/integer crossing and refusing
it: a pointer meeting an integer is now the same capability as fabricating one, so
`p == 0` with `p : ptr(T)` is ill-formed outside an `unchecked` grant and tests the
pointer's own-width representation inside one (Memory §4.5; MEM-9), and a comparison
resolves over its **operand pair**, with the grant attaching to the pair rather than to
an ordering before overload resolution (Stdlib appendix §2.6, Functions §1.4; MEM-10).
The integer↔pointer confinement now runs in **both** directions, which closes the
`bitcast(usize, p) == 0` bypass.

Revision 1.2.0 closes two gaps the reference implementation exposed: the signedness of
unary `−` over an unsigned operand, and who may open an `unchecked` scope (CC-8, CC-9).
Both were silent — the cross-backend counter could not say which backend was wrong.

Revision 1.1.0 resolves the 2026-10-23 coherence audit: one checked-guard model with a
single failure mechanism, arenas as owning values, function values at the default ABI, a
complete built-in catalogue, `@abi(syscall)` rejected on macOS, and the grammar gaps closed.

The version number is not a maturity claim: `1` is the version of the *language* this
document specifies, and `1.0.0` is the first published revision of that text. How far
along the text is, is what this section and the per-chapter `Status` lines are for.

All 14 narrative chapters and all 4 appendices are written. The invariants `I1–I11` are
recorded, the design decisions are organized by theme under stable IDs, and every open
question from the design phase is closed. Every chapter carries
`Status — draft (under review)`.

What that means in practice:

- **The language is fully specified, not sketched.** v1 is enumerated down to the ABI
  tables and the per-architecture data; "additive growth" governs the *future*, and was
  never a licence to leave v1 vague.
- **The reference implementation is in development**, in the sibling
  [`compiler`](https://github.com/alatyr-programming-language/compiler) repository, which
  carries the standard library with it. It has not yet been
  run against the whole of this text, so nothing here is implementation-validated: the
  code fragments in the chapters illustrate the rules, they are not tested programs.
  Implementation experience is exactly what the review phase is waiting for — it flows
  back here as refinements.
- **The text can still change anywhere.** While the `-draft` suffix is present, the
  between-release additivity guarantee in `CHANGELOG.md` does not yet hold; pre-v1
  decisions are refined in place.
- **Review is the work in progress**, and the most useful contribution is a precisely
  located contradiction or gap. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## What Alatyr is

**Niche.** Operating-system kernels, firmware, bootloaders, bare-metal and embedded
targets, drivers, hypervisors, allocators, codecs, cryptography, DSP and vector kernels,
and performance hot paths — anywhere a programmer would otherwise drop to C or to hand
assembly, but wants stronger abstractions without giving up control. Secondarily,
application code that values predictability and the absence of hidden cost.

**Ceiling.** Everything expressible in the target backend's lowest form — GAS for a
register ISA, WAT for WASM — is expressible in Alatyr (`CG-4`). Raw instructions, labels
and jumps, structured constructs, and compile-time metaprogramming all belong to *one*
language and may be mixed freely in a single translation unit.

**Backends.** Codegen is per backend and goes through the backend's own lowest form: GAS
text, then `as` + `ld`, for the register ISAs — **not LLVM** — with a structured/VM
backend such as WASM (→ WAT) as an additive one. Six v1 architectures: `x86_64`, `i386`,
`aarch64`, `aarch32`, `riscv64`, `riscv32`, over a closed supported-target set.

**Influences.** Zig, Rust, Ada, D, C.

### What it deliberately is not

No LLVM or opaque optimizing backend; no managed runtime, GC, implicit refcounting, or
RTTI; no hidden control flow and no implicit destructors (cleanup is explicit `defer`);
no undefined behavior, not even admitted; no borrow checker or mutable-XOR-shared
discipline; no hidden portable virtual machine of its own. Full list with reasoning:
[`spec/00-overview.md`](spec/00-overview.md) §5.

---

## What it looks like

A declaration is one form — a name bound to whatever its right-hand side evaluates to.
There is no separate keyword per kind of thing:

```
Point   := struct { x : u64, y : u64 }
Meters  := brand(u64)
add     := fn(a : u64, b : u64) -> u64 { a + b }
Run     := fn(T : type) -> type { struct { ptr : ptr(T), len : usize } }
comptime PI : f64 = 3.14159
mut count : u64 = 0
```

`fn(…){…}` is a value-expression exactly as `struct{…}` is; a generic is just a function
with comptime parameters, monomorphized per argument set. Three modifiers, on three
orthogonal axes: `pub` (visibility), `mut` (mutability), `comptime` (phase).

Configuration is the manifest — written in the language's own lexis and grammar and
evaluated as pure, host-independent comptime data, not a foreign format. The file
`package.al` **is** the package-root module, so manifest and code can live in one file:

```
app := Package(
  version = "0.3.0",
  targets = [
    Target(machine = Machine.Bare(arch = Arch.aarch64),
           kind = Kind.executable, entry = "_start", output = "tiny-kernel",
           features = ["sve"]),
  ],
  limits  = [Limit.freestanding, Limit.no_alloc],
)
```

*(Both fragments are taken from the specification —
[`spec/40-declarations.md`](spec/40-declarations.md) §1.3 and
[`spec/140-appendix-manifest.md`](spec/140-appendix-manifest.md) §6.)*

---

## The design in brief

- **One language, orthogonal limits — no tier ladder** (`PRIN-7`, `FND-9`/`FND-10`).
  Guarantees are opted into per translation unit through independent limits —
  `no_abstractions`, `no_alloc`, `freestanding`, `no_unchecked`, `no_comptime`, `no_opt` —
  declared in the manifest as a package-wide ceiling and tightened, never loosened, per
  file. "Assembly only" is not a lower tier of the language; it is the `no_abstractions`
  limit.
- **No undefined behavior** (`I11`). Operations are `checked` by default: correct, or a
  deterministic trap. Inside an `unchecked` scope they are **hardware-defined** — never
  "whatever suits the compiler". The verification axis is `checked`/`unchecked`, not
  safe/unsafe, and `unchecked` is a *scoped mode* (`unchecked expr`, `unchecked { … }`),
  not a property of a declaration. `no_unchecked` is the transitive prohibition.
- **Transparent, zero-cost abstraction** (`I1`, `I2`). Every construct lowers to the
  backend's lowest form by documented rules that are themselves normative content of this
  specification; a construct never bypasses lower constructs to emit machine code
  directly, and an abstraction never costs more than the code it replaces.
- **Nothing hidden** (`I3`). No hidden allocation, no hidden control flow, no hidden
  boxing. A function value's representation follows from what it captures: a code pointer
  when it captures nothing, a monomorphized static closure when captures are statically
  known, an explicit `dyn` fat value over storage you named when it is type-erased.
- **Types are comptime functions** over the machine model. The kernel is raw `bitsN`
  blocks; `u`/`i`/`f` are interpretations of them; generics are monomorphization;
  constraints are comptime predicates. Compile-time values are erased (`I7`).
- **Memory:** immutability by default; linear owning values with explicit `defer`; a menu
  of lifetime mechanisms — scoped references, regions, generational handles — selected at
  the `@alloc(value)` site (`MEM-3`/`MEM-4`). No package-wide default allocator in v1.
- **One output-place model.** A result is either a single anonymous projected `-> T` or a
  named `out`. Pointers are `ptr(T)`; pointer operations are the flat word-functions
  `ptr` / `deref`, with layout via `T.size()` / `T.align()`.
- **Operators are library functions, not keywords** (`PRIN-1`, `OP-1`). Reserved words
  are spent only on what cannot be a function. `+`, `==`, `bitcast`, `panic`, `assert`
  are prelude built-ins, overridable per type, and UFCS gives `f(a, b)` ≡ `a.f(b)` for
  free. `@` is for attributes only — never for intrinsics.
- **Tooling is specified, not left to the implementation.** The manifest, the codegen
  pipeline, reproducible builds, diagnostics, and cross-toolchain behavior are normative
  on a par with the language semantics (chapters `90`, `120`; appendices `140`, `150`,
  `170`).

The 11 invariants — `I1` codegen transparency, `I2` zero-cost, `I3` nothing hidden, `I4`
completeness of the lower level, `I5` one language + limits, `I6` machine model as the
foundation of types, `I7` comptime erasure, `I8` explicitness of loss, `I9` locality of
the unit's contract, `I10` completeness of the expressive surface, `I11` no UB — are in
[`design/invariants.md`](design/invariants.md). **Where a chapter conflicts with an
invariant, the invariant governs and the chapter is a defect.**

---

## Reading the specification

Chapters are loosely coupled and cross-reference each other by anchor. File numbers are
`filename × 10` for natural sort; **the order of presentation is the one below**, per
Overview §7 — not literally by file number.

| # | Chapter | What it settles |
|---|---------|-----------------|
| [00](spec/00-overview.md) | Overview | Thesis, niche, model, **invariants (normative)**, non-goals, **conformance** |
| [10](spec/10-memory.md) | Memory model | Values, places, bindings, addresses; storage; mutability; pointers; lifetimes; closures; copy/move and linearity |
| [20](spec/20-types.md) | Type system | The `bitsN` kernel and numeric interpretations; type construction; aggregates and layout |
| [30](spec/30-comptime.md) | Comptime and generics | The comptime/runtime boundary; monomorphization; constraints as predicates; introspection |
| [40](spec/40-declarations.md) | Declarations and bindings | The unified `name : type = value` form; scope, shadowing, order |
| [50](spec/50-functions.md) | Functions, parameters, ABI | Parameter directions and result projection; calling conventions; passing modes; defaults, named args, variadics |
| [60](spec/60-control-flow.md) | Control flow | Raw labels and jumps; `if`/`match`/loops/`break`/`continue`/`return`; exhaustiveness |
| [70](spec/70-modules.md) | Modules, visibility, packages | The module tree; `pub`; import and re-export by declaration; mangling |
| [80](spec/80-assembly.md) | Assembly correspondence | The instruction model; operands and registers; data definitions; the architecture matrix |
| [90](spec/90-codegen.md) | Codegen and lowering | The pipeline; lowering rules as the `I1` contract; determinism; GAS emission; containers |
| [100](spec/100-stdlib.md) | Standard library and built-ins | Prelude tiers; intrinsics; `panic` / `exit` / `assert`; allocators |
| [110](spec/110-concurrency.md) | Concurrency, overflow, float | Atomics, fences, `volatile`; integer-overflow semantics; floating-point determinism |
| [120](spec/120-tooling.md) | Tooling | Manifest schema; the CLI; diagnostics; cross toolchains; reproducible builds |
| [130](spec/130-grammar.md) | Grammar | The complete EBNF and lexis |
| [140](spec/140-appendix-manifest.md) | Appendix — manifest | The manifest schema's enumerated v1 content |
| [150](spec/150-appendix-abi.md) | Appendix — ABI | ABI per target |
| [160](spec/160-appendix-stdlib.md) | Appendix — prelude/stdlib | The enumerated prelude and standard library |
| [170](spec/170-appendix-arch.md) | Appendix — per-arch | Tables for all six architectures; the closed supported-target set |

A **feature chapter is normative for the semantics** of its area; the **Grammar chapter is
normative for syntax**. Where form and meaning diverge, the feature chapter governs the
meaning. Enumerated v1 *data* lives in the appendices; the *schema* for it lives in the
narrative chapter that owns it.

**Suggested paths.** To evaluate the language: Overview, then Memory, then Types. To
implement it: Overview §6 (conformance), Grammar, Codegen, then the appendices. To argue
with a decision: find its theme entry in `design/decisions/` first — the alternative you
have in mind is usually recorded there under `Rejected:`.

---

## Repository layout

```
spec/                      the normative specification — 14 chapters + 4 appendices
design/
  invariants.md            I1–I11 — the supreme norm
  decisions/               why the spec is this way, by theme, under stable IDs
    principles.md            cross-cutting priorities (PRIN-*)
    README.md                navigation across the themes
    memory.md types.md …     one file per area (MEM-*, TYP-*, FN-*, CG-*, TOOL-*, …)
  glossary.md              canonical terms — one definition each
  aspects-map.md           per-aspect status and the deferred (additive) growth list
AGENTS.md                  orientation and process canon (CLAUDE.md is a symlink to it)
.agents/skills/            repo-specific agent skills (coherence audit, spec checkpoint)
CONTRIBUTING.md            how to file a defect or a gap, and the PR checklist
CHANGELOG.md               the versioning policy and the release history
CODE_OF_CONDUCT.md         Contributor Covenant 2.1
LICENSE                    the dual-licensing notice (+ the two full licence texts)
.github/                   issue templates (defect / gap / proposal) and the PR checklist
```

### Sources of truth, in priority order

On any conflict the **higher** source governs, and the lower one is a defect to fix — not
a second opinion to balance.

1. `design/invariants.md` — the invariants `I1–I11`
2. `spec/` — the normative specification
3. `design/decisions/` — the recorded decisions and their rejected alternatives
4. `design/glossary.md` — canonical terms
5. `design/aspects-map.md` — the aspect map and status

This README mirrors those sources; it never replaces them.

**Decision IDs.** Decisions are theme-prefixed and append-only (`MEM-3`, `CG-4`,
`FND-3`, …), one file per theme, indexed by
[`design/decisions/README.md`](design/decisions/README.md). An ID is never reused,
shifted, or repurposed; a decision that changes is superseded by a new entry.

---

## The Alatyr repositories

| Repository | What it holds | Status |
|---|---|---|
| [`spec`](https://github.com/alatyr-programming-language/spec) (this one) | The normative specification and the design record behind it | `1.15.0` — under review |
| [`compiler`](https://github.com/alatyr-programming-language/compiler) | The reference toolchain — front end, lowering, GAS / WAT emission, the CLI — together with the prelude and standard library specified in chapter [100](spec/100-stdlib.md) and appendix [160](spec/160-appendix-stdlib.md) | In development |

The direction of authority runs one way and does not reverse: **the toolchain conforms to
the specification, never the other way round.** When the implementation disagrees with
this text, that is a bug in the toolchain — or, just as often, a defect or a gap here. In
the second case it is fixed *here*, as a recorded decision with its reasoning, and only
then followed downstream. An implementation detail never becomes normative by having been
shipped.

That feedback loop is the reason this specification is called *living*: it does not stop
when the compiler works.

---

## For implementers

Conformance is defined by [`spec/00-overview.md`](spec/00-overview.md) §6, and it is a
factual claim about behavior — no licence grants it, and the reference toolchain does not
confer it either: an independent implementation is conforming when it matches *this text*,
not when it matches the reference. Three things worth knowing before you start:

- The specification is a **draft under review**. Cite the revision you built against
  (`1.15.0`) — or, until you conform to one, name it as your **target revision** and publish
  your known deviations (Overview §6) — and expect the text to move under you: during
  review, MINOR is the digit that bumps whenever a norm changes. The leading `1` is the
  *language* version, not a claim that the text is settled — see `CHANGELOG.md`.
- If you have to guess, that is a **bug in this repository**, not in your reading. File
  it as an underspecification gap with the case where two conforming implementations
  would diverge — that report is worth more here than a patch.
- Reports from a second implementation are the most valuable kind the review phase can
  get, precisely because the reference toolchain and this text are written by the same
  people and can share a blind spot.

Code fragments may be lifted into a test suite or conformance corpus under Apache-2.0
without carrying an attribution notice; see [Licensing](#license).

---

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md). The short version:

- **Decide first, record second** — contentious design forks are argued to convergence
  before any text changes.
- **One decision = one commit** — a normative change updates every affected source of
  truth in the same commit. That cross-cutting pass is what holds coherence together.
- **Minimalism** (`PRIN-1`) — does this give something beyond what existing mechanisms
  express, or merely save a name? If the latter, it is rejected.
- **No implementation code, build, or tests** in this repository.

Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## License

Dual, because the repository holds two kinds of material at once:

- **The specification text** — all prose, tables, grammar productions, and normative
  rules — is **[CC BY 4.0](LICENSE-CC-BY-4.0)**. Quote it, translate it, build on it,
  commercially or not, with attribution.
- **Code fragments** — Alatyr examples, manifests, assembly and WAT listings — are
  additionally **[Apache-2.0](LICENSE-APACHE-2.0)**, so an implementation can lift them
  into its own sources with no attribution notice riding along, and with an explicit
  patent grant.

Full terms, including how the two interact and what is *not* licensed (the project's
names): [`LICENSE`](LICENSE).

---

## The name

**Alatyr** (Cyrillic *Алатырь*) is the cornerstone of Slavic myth — the immovable stone
at the centre of the world, from which everything else is measured. It is a fitting name
for a language whose premise is that the machine underneath is never abstracted away. The
source extension is `.al`.
