# Glossary

Canonical terms, so that terminology doesn't drift between chapters. Expanded as work progresses.

- **Limits** — orthogonal opt-in restrictions of a unit (FND-10; there is no tier ladder). One language: raw
  assembly constructs + structured + comptime coexist; limits *forbid*: `no_abstractions`
  (only 1:1 GAS), `no_alloc`, `freestanding`, `no_comptime`, `no_opt` (un-optimized output, CG-5), … Combined freely. Declared:
  manifest `limits:` (package ceiling) + in-file `@limits(...)` (stricter). One extension `.al`.

- **`no_abstractions`** — the limit restricting a translation unit to **only the 1:1 assembly
  surface** (Assembly §1.1; CG-12): every emitted runtime instruction is one the programmer
  wrote, 1-to-1 with GAS. **Admits** instruction intrinsics + `asm`, operands (registers /
  immediates / `at(…)` memory / labels / decorations), raw transfer (native — no grant here),
  data definitions, the ABI-framed-or-naked function frame over local operands with a returned
  destination, and **comptime** (erased, so exempt — a constant expression such as `-16` included,
  CG-17). **Forbids** (compile error) the *structured abstractions*: the library value-operators
  (`+`/`-`/`*`/…) at a run-time operator site, structured control flow
  (`if`/`while`/`for`/`match`/…), `?`, calls to non-instruction functions, structured data
  access (`s.f`, enum `match`, `a[i]`, slices), and `ptr`/`deref` + pointer arithmetic — each
  re-expressed via an intrinsic, labels + raw transfer, or an `at(…)` operand. Binds the unit's
  own source (FND-12), orthogonal to the `checked`/`unchecked` axis (CG-6).

- **Capability** (*capability*) — a tracked ability forbidden by a limit: allocation, IO, panic,
  writing unchecked operations, OS-dependence. (Future per-function effects — the same vocabulary;
  thread-safety `Send`/`Sync` are **library-level** type-capabilities — comptime predicates over
  `typeinfo` with a nominal brand opt-out, not a language mechanism — additive, CC-5.)

- **Verification: `checked` / `unchecked` / `no_unchecked`** (CG-6) — the axis "is there a built-in check", the name
  is about the *mechanism*, not about "safety" (our default is weaker than Rust's `safe`: races are hardware-defined,
  there is no borrow-checker). **`checked`** — the fixed unnamed default (not overridable by the manifest):
  the operation is provably correct or deterministically traps (I11). **`unchecked`** — a bare keyword,
  a **scoped verification mode** (CG-7, parallel to `comptime`): within the scope — `unchecked expr` (one
  expression) or `unchecked { … }` (a block) — the **checked-guard family is dropped** (arithmetic wraps,
  indexing skips the bounds check, narrowing truncates, float→int and div0/shift/alignment faults are
  hardware-defined; never UB, I11) **and** the genuinely-raw operations (pointer arithmetic,
  int↔ptr in either direction (fabricating a pointer from an integer, and reading one out as `usize` —
  Memory §4.5), a pointer compared with an integer, a raw-union member read not proven definitely active / an `uninit` read, raw
  transfer, `asm`, a call to `arena_over` or `str_at`) become writeable; in an `unchecked { … }` block a `scoped` call result may
  also be bound to a local (Memory §5.3.1). Granularity is the author's choice (one line or a
  block); the scope is always lexically visible. **No re-entry / no `checked` keyword**
  (symmetry with phase: no
  `runtime` from inside `comptime`). **`no_unchecked`** — a limit
  transitively forbidding the word `unchecked` from appearing (an audit promise). Don't confuse: `unchecked` = local
  narrowing (keyword), `no_unchecked` = a ban on narrowing (limit). Symmetry with phase: unnamed default · exception marker
  · banning limit (phase: runtime / `comptime` / `no_comptime`). The mode is **non-transitive by default** (it does not
  reach into a called function's body) but is an **observable comptime fact** — `verify.checked` (CT-11) — readable through
  `when` / `comptime if`, see below.
- **`verify.checked` / mode-polymorphic / mode-opaque function** (CT-11) — the verification mode is a **comptime-known
  fact** exposed as the comptime boolean **`verify.checked`** (true in a checked context, false inside an `unchecked`
  scope; the scope *sets* the mode, `verify.checked` only *reads* it — not re-entry). A function whose body reads it
  (`comptime if verify.checked { <guard> }`) is **mode-polymorphic**: instantiated per the verification mode of the call site
  (≤ 2 variants, the unused one DCE'd, zero-cost). A function that does not read it is **mode-opaque** — its verification
  is fixed at definition and a caller's `unchecked` does not alter it. This is how **library code** (a library-defined
  numeric type such as `uint(N)`, a checked conversion, a container) drops its **own** check inside `unchecked` (the check is
  comptime-absent in the unchecked instantiation) without the compiler recognizing it. It is **not** the mechanism of the
  built-in checked-guard family, which the compiler emits at the operation site and drops itself (CG-13).
- **`trap()`** (CG-13) — the prelude intrinsic `trap() -> Never`: exactly the language's **direct inline trap** (the per-arch
  checked-failure instruction, per-arch appendix §2), the same instruction a failed built-in guard executes; no message, no
  hook, no OS exit, no unwinding, identical in every context — but **not** admitted under `no_abstractions`, where the
  instruction (`ud2` / `brk #0` / `udf #0` / `ebreak`) is written directly (CG-12). A library check that mirrors the built-in family fails through
  it, never through `panic` — a library-defined numeric type's overflow or division by zero, and a library container's
  bounds check (`Vec` indexing, the arena's `get`), so `xs[10]` fails alike for an array and a
  `Vec`; `clamp` with `lo > hi`; and, in every mode, an `@alloc` that cannot allocate, `free` / `clear` /
  `truncate` on a `Vec` of an owning `T` still holding an element they would discard (STD-11), `free` / `clear` on a
  `HashMap` with an owning key or value type still holding an entry (MEM-16), `push` / `push_str` /
  `HashMap`'s `insert` and `replace` that cannot grow (STD-13), and `print` whose write fails (STD-7). `panic` is the failure of
  ordinary library logic (an explicit assertion, `unwrap` on `None`).

- **Raw union / member payload / definitely active** (TYP-11) — a **raw union** is an
  untagged overlap of named members, all at offset `0`, with no hidden discriminant or
  run-time active-member metadata. A member has exactly one **payload**: `()` for zero
  components, the component type for one, and an anonymous tuple `(T0, T1, ...)` for two
  or more, using ordinary tuple layout/projection. A **trackable union place** is a binding
  root or fixed non-pointer subobject path; pointer-derived/dynamic places are active-unknown.
  Such a place, or a union value expression carrying the same analysis facts, is
  **definitely active as `m`** when the fixed compile-time dataflow analysis proves it
  definitely initialized and proves every reaching path activated `m`; checked `u.m`
  requires those facts, while `unchecked u.m` permits raw reinterpretation.
  Construction is type-qualified (`U.m(args)`); whole-member assignment is `u.m = payload`;
  `u.m(args)` is UFCS, not a union write.

- **`@inline`** (CG-10) — a function attribute declaring the function **substituted at its direct call sites**:
  the body is spliced in (each argument bound to a fresh local as needed), so **no `call`** is emitted and the
  function has **no standalone symbol** unless its address is taken or it is `@export`ed (an out-of-line copy is then
  emitted too). Inlinability is thus **declared, not inferred from body shape** (replaces the implicit
  one-instruction-body heuristic) — the native operators (TYP-2) carry it. Ill-formed on a recursive function. Distinct
  from `@abi(value)` (which sets the calling convention of a *still-called* function); the two compose
  (`@inline @abi(c)` — inlined at direct calls, C-ABI for the out-of-line copy).

- **`@require(pred) U` / required type / constructor gate** (TYP-12) — the type-function
  `require(U, pred)`, producing a **distinct, layout-identical** type `R`. `pred` is a
  comptime-known callable specialized to `fn(in U) -> bool`; v1 permits only non-owning
  `U` and only comptime captures (erased by specialization). In checked `R(v)`, `v` is
  evaluated once, `pred` is invoked once through the ordinary ABI on a distinct logical
  by-value argument while the result is preserved, false emits the target's direct inline
  trap, and true delivers `R`. `unchecked R(v)` omits the argument copy, call, branch, and
  trap. The gate is explicit `U`→`R`, never an implicit conversion; a required aggregate
  is built as `R(U(...))`, cannot be partially initialized or component-mutated in checked
  code, and may be replaced whole by another `R` (`unchecked` bypasses only the contract,
  not ordinary field immutability). Within `R(v)` dispatch, a source not assignable to
  `U` may use only an ordinary **direct** `@convert` to `R`; dispatch never composes a
  conversion to `U` with the gate. Repeated decorators nest nearest-first.

- **`?` (try / propagation)** (CF-8) — a postfix control operator: `x?` yields the successful value, or
  exits the function early with a failure (`None`/`Err`), running the `defer`s (MEM-1). Sugar over `match`+return, without
  exceptions/unwinding; zero-cost, visible. Dispatched via the **comptime "tryable" protocol** (the form, not the names
  `Option`/`Result`); those merely implement the protocol in the prelude. Contract: the function's result (`-> T` or named `out`) is a compatible tryable type;
  failure conversion is via a **declared** conversion `OutErr(err)` applied by `?` (the `T(v)` lattice;
  declared-and-visible, not a hidden `From`, I8; auto-application off under `no_abstractions`). The converted
  failure is then **wrapped** into the enclosing tryable — `Option`/`Result` by their built-in `None`/`Err`, a
  **user** tryable by its **`from_failure`** constructor (the fourth `Tryable` operation, CF-10), the same-type
  case returning the operand verbatim.

- **Pattern condition (`is`)** (CF-12) — an `if` / `while` condition `e is P`: `if e is P { A } else { B }`
  is `match e { P => { A }; _ => { B } }`, and `while e is P { A }` is
  `loop { match e { P => { A }; _ => { break } } }`. `P` must be refutable; its bindings are in scope in `A`
  only. `is` is a contextual keyword; `e is P` is not an expression and does not combine with
  `and` / `or` / `not` (Control Flow §4.1, §6). `match` stays the general form.

- **Protocol (comptime form)** — a structural contract by which a language construct works with a type, **not**
  depending on its name: a condition requires *truthy* (`bool` and types providing `is_true`; numeric scalars are **not** truthy — write `n != 0`; a pattern condition `e is P` matches instead, CF-12), `?` requires *tryable* (`Option`/`Result` and
  user-defined), `for`/iteration requires an *iterator* (a `next` yielding an *optional* shape — present/absent, no error payload; ranges/slices/arrays and user-defined),
  the comparison operators and `HashMap` keys require *eq*/*ord*/*hash* (derived structurally over `typeinfo`, overridable; a slice or `str` compares by content, STD-4, and so do `Vec(T)` and `String`, STD-6, and a `HashMap` for `==` only, STD-9), and output targets a *writer* (a byte sink, whose `write` returns the writer's **own** tier-appropriate error — `IoError` for a std stream, `AllocError` for an in-memory buffer; never a protocol-fixed error, STD-2) — STD-1.
  Implemented via predicates/`resolves` (CT-4/CT-6); the prelude supplies the canonical types (CF-8).

- **Overload set / overloading by signature** (FN-7) — several **function values** bound to the **same name** in one
  scope, distinguished by their **parameter signature** (the ordered value-parameter types). A call resolves to the
  unique overload whose parameters accept the argument types (zero → unresolved, more than one → ambiguous; both are
  errors); each overload lowers to a **distinct signature-mangled symbol** with no runtime dispatch (I1/I2/I3). The one
  exception to one-binding-per-name (Declarations §6.2); lets a free-function protocol (the *iterator*'s `iter`/`next`,
  a type's `eq`/`hash`) supply per-type implementations under a shared name. A name MAY combine **one generic
  definition** with concrete overloads — the derive `generic-default + concrete-override` pattern — with resolution
  preferring an exactly-matching **concrete** overload and falling back to the **generic** (monomorphized) only on
  concrete-miss; otherwise a generic function is monomorphized, not overloaded. UFCS method dispatch (MOD-3) is the same
  resolution keyed on the receiver. The base prelude's functions of a name take part beside the program's: a
  module-level function named like one joins its set rather than shadowing it (FN-15).

- **Receiver/access coercion — auto-ref / auto-deref** (MOD-3 / OP-5) — the one-level adjustment, between a value
  and a pointer to it, applied to the operand of a **value-access position**: a UFCS method receiver (the operand of
  `for x in e` included, `iter`'s receiver, CF-11), a field `a.field`, an index `a[i]`. **Auto-ref** lifts a value to a scoped reference when the position wants
  `ptr([mut] R)` and the operand is `R` (`a` → `ptr(a)` — how a method borrows its receiver without
  consuming it; a non-owning value-expression at a read-only `ptr(R)` slot passes the address of a
  caller-owned temporary, MEM-11, and an owning one there is ill-formed, MEM-12). **Auto-deref**, its dual, lowers a pointer to its pointee when the position wants `R` and the
  operand is `ptr([mut] R)` (`p` → `deref(p)` — `p.field` ≡ `deref(p).field`, likewise for `[i]` and a
  method receiver). Resolved **exact match → auto-ref → auto-deref**, applied **exactly one level** (a
  pointer-to-pointer derefs once; further needs explicit `deref`, so deref depth is never hidden, I3). Both are
  **borrow/read** paths — neither moves or consumes an owning value. A type-directed postfix coercion (Type System
  §4.5): it borrows no operator glyph and adds no grammar.

- **Translation unit** — a separate source file. The carrier of the local limits contract (FND-11/FND-10).

- **Machine model** — facts about the target, fixed at configuration: bit widths, the storage model
  (registers, or an operand stack + locals on a structured/VM backend), endianness, available
  ISA/backend features. Input for the type system (CG-4).

- **`Machine` variant** (TOOL-18) — how a manifest states the platform: `Target.machine` is a variant of
  the `Machine` enum — `Linux(arch, env, startup)` / `Freebsd` / `Windows(arch, subsystem, startup)` /
  `Macos(arch, startup)` / `Android(arch, api, startup)` / `Bare(arch, env)` / `Com` — each carrying **only** the fields that platform
  has, so an inapplicable field (a PE `subsystem` off PE, a `startup` on a freestanding target) cannot be
  written rather than being diagnosed. There is no `os`/`container`/`endian` field: those are **`target.*`
  projections** of the variant (`target.os`, `target.container`, `target.endian`), which is why the
  familiar gates (`when target.os == Os.none`) keep their spelling. The **supported targets** are
  `(variant, arch)` pairs (per-arch appendix §1); an additive non-ISA backend (WASM) arrives as a new
  variant with no container projection (CG-14). `code_size` and `arm_mode` stay on `Target` — they are
  arch-specific codegen knobs, not platform facts.

- **Backend** — the lowering target. **Register-ISA** backends emit GAS (`as`+`ld`); a **structured/VM**
  backend (e.g. WASM) emits its own form (WAT → `wasm`). The **portable core** (types, functions/ABI,
  structured control flow, data, comptime) lowers to every backend; raw assembly-correspondence
  (registers, raw transfer, `asm`, code-point labels) is a **target-capability**, present only where the
  backend supports it. Register-ISA + GAS are v1; other backends are additive (FND-6/CG-4).

- **Data block** (*data block*) — a layout of bytes/words of the target's native bit width; the final form
  into which any type is laid out.

- **`bitsN`** — a core primitive: a raw block of N bits without interpretation (native widths `bits8/16/32/64`).
  Operations only interpretation-independent (bitwise, shift/rotate, bit-equality, move, `bitcast`).
  The numeric types `uN`/`iN`/`fN` — interpretations of this block, defined in the prelude (TYP-2).

- **`uint(N)` / multiword value** (TYP-10) — `uint(N)` is the **prelude type-function** for fixed-width
  unsigned integers **wider** than native: for a comptime `N` a **positive multiple of 64**, an unsigned
  integer stored as a **multiword** value — `N/64` machine words, **little-endian** (word 0 least-significant).
  `u128 ≡ uint(128)`. A **library recipe**, not a kernel/builtin type (TYP-2): its `+`/`-`/`*`/`/`/`%` and
  comparison are library operator-functions over the words (ripple-carry / schoolbook / long-division /
  hi-to-lo unsigned compare), with **visible** cost (`N/64` words). This is the library value that makes a
  non-native width (`u64` on a 32-bit target, a `usize` decomposition) an ordinary value, never a backend
  register pair. Non-multiple-of-64 (partial-top-word) widths, sub-native widths, and signed `int(N)` are
  **additive** (deferred, TYP-10).

- **Type** — a recipe for laying out a value into data blocks. At the upper levels — a comptime value,
  computed by a function over the machine model.

- **Type identity** — the rule "when two types are one and the same". Preliminary decision: nominal
  by declaration; structural only for anonymous/derived layouts.

- **Branding** (*newtype*) — a comptime primitive minting a fresh nominal identity on top of
  a shared layout. wrap/unwrap explicit, zero-cost.

- **Pointer** — the type `ptr(T)` (immutable pointee) / `ptr(mut T)` (mutable); MEM-8. The pointer
  operations are flat prelude word-functions: `ptr(x)` (address of a place), `deref(p)` (dereference) — there is no `mem` module (MEM-7).

- **bitcast** (reinterpretation, reinterpret) — treating the same bits as another type. ~0
  instructions, changes the meaning; always explicit and "loud". Builtin (OP-1): `bitcast(T, x)` ≡ `x.bitcast(T)`.

- **Conversion** — the transition of a value between types with possible emission of instructions. Classes:
  *widen* (widening, lossless), *narrow* (truncation, lossy), *numeric* (domain change, e.g. int↔float
  by value). The syntax of an explicit conversion — calling the type as a function: `u64(x)`. A user type joins
  this form with a **conversion-constructor**: a function marked `@convert`, single source parameter, target
  return type, dispatched at the `T(v)` site by ordinary name resolution (Type System §4.6, TYP-6).

- **Lowering** (*lowering*) — transformation of an upper-level construct into a lower-level equivalent
  by a documented rule.

- **Observable behavior** — what a conforming implementation MUST preserve: results, traps, and the order
  of observable effects (`volatile`/`atomic`/IO). Optimization and placement may differ between
  implementations only where observable behavior does not (CG-5).

- **Semantically-preserving optimization** (CG-5) — a compiler transform that lowers **cost** without
  changing observable behavior; licensed by the absence of UB (I11), so the documented lowering rule is a
  cost **ceiling** (I1), not an exact prediction outside `no_abstractions`. Behavior-changing transforms
  (float fast-math, …) are **opt-in** and visible (CG-9), never default. Knobs: `no_abstractions` (byte-exact
  floor), `no_opt` (un-optimized), and the profile's non-semantic optimization level.

- **escape to assembly** — raw assembly is available **everywhere inline** (FND-9); there is no separate
  `snippet` construct (removed in CF-6). A function/named raw region without a frame/ABI/return = `@abi(naked) fn`
  — no parameters, no result, not callable from Alatyr code, not a function value; reached by raw `call`/`jmp` only
  (FN-5/CF-6; the entry form wherever no platform entry contract exists — `Os.none`,
  `Container.com`, and under `no_abstractions` — see **Entry point**).

- **Label** (*label*) — an **attribute `@label(name)`** naming a place in code (CF-4; not an introducer), **two kinds**:
  **code-point** (`@label(n) <instruction>`) — a `jmp` target; the name in value position = a **raw code address** =
  a pointer-width raw block (`bits64` on the target; `bitsN` — a meta-family, in source a concrete width;
  there is no separate type; jump tables `[bits64; N]`; a `jmp` target, NOT callable; not opaque — ordinary bitsN-operations;
  intra-activation); **structured** (`@label(n) loop/while/for/block`) — a target **only** for `break n`/`continue n`
  (`continue` — loop only), **not a value, without an address**. Code has no address-of operation (the name of a code entity
  is the address — code has no "value to load", unlike a data place → `ptr(T)`). **Taking the address and
  storing it — ordinary bits** (not unchecked); a **raw control-transfer** (`jmp`/branch, direct OR indirect)
  in **structured code** requires `unchecked` (it bypasses §9, lexically CG-6), under `no_abstractions` — native.
  **Scope — function-scope
  (C-style):** the name is unique and visible throughout the function (forward+backward), there is no block-shadowing of labels; a shared
  namespace with bindings (a label name ≠ a binding name in the function). The value of a labeled loop → into an ordinary binding.

- **Comptime value** — a value known and computed at compile time; `type` — one of
  such values.

- **Constant expression** (CT-13) — a scalar literal, or scalar literals combined (with parentheses) by
  the built-in scalar operators, unary `-` included: `-16`, `0 - 1`, `(1 + 2) * 4`. **Comptime by its
  form** — a rule about the text, not phase inference (CT-13). An integer one is computed over exact
  integers and only its result is checked against the context type like a literal (`-1 : u8` rejected,
  `-128 : i8` accepted), `unchecked` changing nothing (`unchecked (0 - 1)` is the constant expression `0 - 1`); a floating-point one is evaluated per operation in
  its context's IEEE format (Comptime §1.1; CT-14). Where an immediate is accepted it is an immediate.

- **Slot (of a generic variant constructor)** (CT-15) — the declared type a value fills: a binding's
  annotation or a field's default, an assignment's place, a parameter or component at a call or
  constructor, the function's declared result at `return` and at the body's tail — reached through
  parentheses, a block's tail and the value arms of `if`/`match`. A variant constructor written through
  an unapplied type-function (`Option.None`) takes its type arguments from it; with no slot, from its
  arguments; otherwise it is a diagnostic (Comptime §3.3). A parameter typed by a callee type-parameter
  the call has not written is not a slot, nor is a parameter of an overload set (Functions §1.4).

- **Encodable set** (CG-18) — the values an instruction form encodes in an immediate slot or an
  integer `at(…)` field, given per architecture by the arch table: a signed or unsigned range, a bitmask
  pattern or a rotated immediate (`disp` −2³¹ … 2³¹−1 and `movb`'s immediate −128 … 127 on x86_64). An
  immediate there takes the native signed integer as its context type, and the set alone decides whether
  its value is encodable (Assembly §5).

- **Pinned binding / reserved register** (CG-19) — a binding with `@reg(name)` is *pinned*: it **is** the
  register `name` as an operand (naked body, instruction intrinsic, `asm(…)`); a bare-`@reg` binding is not
  a register operand. A register a function's source names (an intrinsic or `asm(…)` operand, `@reg(name)`)
  is *reserved*, with every register sharing storage with it (`al` → `rax`, `ymm3` → `xmm3`): that
  function's placement puts nothing else in it (Assembly §6). Across a call, in a comptime-removed branch,
  and from an `@inline` body, open — spec#93.

- **Value introducer** (*introducer*) — surface syntax for writing a value-literal on the
  RHS of a declaration: `struct/enum/union{}` (type-literals), `fn(){}` (a function), `mod{}`
  (a module) (FN-1/SYN-6). An **ABI** value is **not** an introducer — it is an ordinary `Abi`
  struct value, built `Abi(...)` (FN-5/SYN-6). **Admission criterion (SYN-6):** an
  introducer is admitted **iff** it denotes a genuinely distinct *kind of value-literal*
  not expressible as an ordinary call/expression — never merely to shorten or annotate a
  function of a particular result type. Consequences: a **generic type** is an ordinary
  type-returning function `fn(…) -> type`, **not** an introducer (the removed `type(…)`
  introducer was sugar for it); a **predicate** `fn(K) bool` and a **lever/attribute**
  `fn(K) K` get their role from the **consumption slot** (`when`/`@`), not an introducer
  (CT-5, CT-10). `type` is a keyword for the **kind of types** (`T : type`), not an introducer.

— *Memory model vocabulary (MEM-6):*

- **Value** (*value*) — a typed datum; without identity, location, scope.

- **Place** (*place*, storage location) — the storage location of a value; has a type, storage class,
  mutability, lifetime. Addressable only if resident in memory.

- **Field projection** (*field projection*) — `a.(f)`: access the field of aggregate `a` named by a **comptime**
  value `f` (a `Field` from `typeinfo`, or its `str` name), resolved at comptime to the named access `a.<f.name>`
  — same place/type/permission, identical emitted code (TYP-9; Comptime §5.4). The form that lets a structural derive
  read the field it is iterating. Distinct from UFCS `a.f(args)` (which begins with an ident/path, not `(`).

- **Comptime variant pattern** (*comptime variant pattern*) — `T.(v)`: the **enum** dual of field projection, in
  **pattern** position. Inside a `comptime for v in typeinfo(T).variants` it resolves at comptime to the concrete
  variant pattern `T.<v.name>` (`v` a `Variant`, or its `str` name); `T.(v)(p)` binds the matched variant's **whole
  payload** as one value `p` (a tuple when several positional components, the anonymous struct of the fields when
  named, TYP-18). With `comptime for` admitted in **match-arm** position
  (one arm per variant ⇒ exhaustive), it lets a structural derive compare an enum value of generic `T` — the form that
  makes `eq`/`lt`/`hash` library code over `typeinfo` for **every** type (CT-9; Comptime §5.5).

- **Compound assignment** (*compound assignment*) — `place ⊕= expr`: sugar for `place = place ⊕ expr` with the
  place evaluated **once** (OP-2; Memory §1.6); on a library aggregate's index `a[i] ⊕= expr` is
  `index_set(a, j, at(a, j) ⊕ expr)`, with `a` and `i` each evaluated once (`j` holds `i`; OP-7). `⊕` ranges
  over the binary glyph operators `+ - * / % & | ^`; it is a statement, not an expression, and inherits its
  overload from the operator-function `⊕` (no separate hook).

- **Binding** (*binding*) — the association of a name with a place; the carrier of scope.

- **Discard** (SYN-9) — the statement `_ := expr`: evaluates `expr` for effect and binds nothing. The
  lone `_` is not a name — it cannot be bound or read and may repeat in one scope; it is otherwise only
  the wildcard pattern. A block ending in a discard has no value (Grammar §3.1; Functions §3.3).

- **Address** (*address*, pointer) — a pointer-width value designating a place-in-memory.

- **Storage class** — where a place lives: register / stack / static / allocator-managed
  (colloquially "heap"; the spec uses *allocator-managed*, Memory §2.1).

- **Extent** (*extent*) — how long a place is valid. Distinct from scope (of a name).

- **Scope** (*scope*) — where in the source a binding name is accessible.

- **place-expression / value-expression** — classification: a place yields a place (variable; field, tuple
  component or array index of a place, a pointer base auto-dereffed first; index on a slice or `str` (read-only); dereference — except a path into a library aggregate's
  element through its index, OP-8), a value yields a value (literal; arithmetic; by-value call — including an
  index on a library aggregate, `at(a, i)`; a field, tuple component or array index of a value; taking an
  address) (Memory §1.6). A store into a value-expression is ill-formed (`f().x = 1`); a non-owning
  value-expression in a read-only `ptr(R)` receiver slot is materialized in a caller-owned temporary to the
  end of the full expression (MEM-11), and an owning one there is ill-formed (MEM-12).

- **Library aggregate** — an indexable type whose index operator is not the compiler-known one of an array or
  slice but resolves to its own source-level `at`/`index_set`/`index_range` (`Vec(T)`; Types §4.5, OP-3). An index on it
  is a value-expression (the by-value call `at(a, i)`); `a[i] = v` and `a[i] ⊕= rhs` are the writes to its element (OP-7), and
  a store into the element's own storage through the index is refused (OP-8); for a `Vec(T)` of an owning `T`, the read and both writes
  are ill-formed too, and its element is exchanged (`replace`/`swap`) or lent (`scoped` `at_ptr`/`at_mut`) (STD-10).

- **Mutability** — permission to write into a place, bound to the path to it (binding/field/pointer),
  not to the value. Immutable by default; `mut` — opt-in. Effective permission = AND over the whole path.

— *Lifetime (MEM-1):*

- **Lifetime mechanism** — the way of managing a place's validity. The **language** has **one**
  reference — the **scoped** (second-class) reference; the longer-lived mechanisms
  (region(arena) / generational / manual) are **library allocator providers** over one
  **allocator-reference** protocol (MEM-1), selected via `@alloc(value)` (STD-1; except
  scoped — does not allocate); the provider comes from the allocator value's type and hands
  out a first-class reference token (for a region, `Handle(T)`, a number), not a language
  reference family.

- **Region** (*region*, arena) — a named unit of allocation-and-lifetime; references into it
  do not outlive it; freed in bulk. Every v1 `Arena` (caller-buffer, `@static` pool, OS-backed)
  is an **owning value** (MEM-2/MEM-3): it owns the exclusive right to allocate from and reclaim
  its storage, so it is non-copyable and consumed exactly once by `close(in self)` or `forget`
  (a `@static` arena never).

- **Ambient allocator** (*ambient*, `alloc::with`) — the allocator in effect for elided allocator
  arguments in a region (MEM-5). Established/overridden by the prelude form `alloc::with(ar) { … }`
  (a layer-1 convention; the outermost one, in `main`, is the program default — there is **no**
  manifest or process-static global). An elided allocator resolves to: nearest `alloc::with` → the
  enclosing function's own allocator parameter → a `§5.1` default → else a compile error. Always a
  **named binding in scope** (no reflective `current()` accessor).

- **Allocator parameter** — an `in` parameter of type `ptr(mut X)` (a pointer to a mutable
  allocator; never `in out`, Functions §5.1/§2.2), `X` being the library protocol **`alloc`**
  (`in a : ptr(mut alloc)`), a comptime type-parameter `A : alloc` (`(A : alloc, in a : ptr(mut A))`),
  or a concrete type that satisfies `alloc` (`a : ptr(mut Arena)`). Distinguished by type alone;
  within the body it **is** the ambient allocator, and at a call site it is **elidable** from the
  ambient (Functions §5.5); with a concrete `X` the elided argument must have type `ptr(mut X)`. An
  immutable `ptr(Arena)` is not one (MEM-15).
  Shapes: **A** none / **B** required (escaping producers) / **C**
  B + a §5.1 default naming a static allocator place (never a value created for the call; temporary
  memory is a local arena + `defer close`). MEM-4/MEM-5.

- **Inferable / non-inferable type-parameter** — of a callee with an allocator parameter: a comptime
  type-parameter that occurs in the type of at least one runtime parameter is **inferable** (never
  written in FN-16's readings or beside the named allocator of a variadic callee (FN-19), takes no
  position, inferred, Comptime §3.3); one that occurs in no runtime parameter's type (e.g. only in
  the `->` result) is **non-inferable** (written in every call, at its position). A call that writes
  the allocator by position may also write the inferable ones, through the **type-writing binding**.
  Functions §5.5; FN-17.

- **Handle / index** — a key value (a number) into an arena; not a pointer, hence without the lifetime problem;
  validity is checked on access against the owning arena. For long-lived links (graphs and the like). v1
  surface (MEM-3): the ordinary library type `Handle(T)` (a number, no region name; distinct per `T` because a
  type-function result is nominal by (function, args), Type System §4.1); `@alloc(a) x := init`
  binds it; the value is read by `get(ptr(a), h)` (the arena an explicit argument, by address) — an **ordinary function** with a `scoped` (second-class)
  return (MEM-3), bounds-checked → a scoped pointer, **transient** in checked code (used within its full
  expression, never named) — never by dereferencing the handle itself.

- **Second-class reference** (*scoped*) — a reference that cannot be stored beyond, or returned upward
  past, its scope/region; zero-cost, checked statically (the escape rule, Memory §5.3.1). May appear as a
  **parameter** (a scoped borrow the callee cannot leak) and, via the **`scoped` result qualifier**
  (MEM-3), as a **second-class return** — a result the *caller* may use at the call site but not store or
  re-escape (how `get` is an ordinary function, not a privileged intrinsic). In checked code such a result
  is **transient**: used within the full expression of the call (deref, field/element access, pass down),
  never bound to a name, stored, or captured, and the call's `in out` / pointer-borrowed places are frozen
  in that expression; inside `unchecked { … }` it may be bound to a local (Memory §5.3.1). The marker is local and
  unparameterized (it never binds the result's scope to a particular argument), so there are no lifetime
  variables (MEM-1).

- **`defer`** — explicit deferred cleanup: visible in the source, executed on exit from the scope (not hidden
  control flow, per I3). A replacement for implicit RAII-Drop.

- **Closure** — a function + captured environment. *Static* — a concrete type (an aggregate of captures +
  function), zero-cost, monomorphized. *Type-erased (dyn)* — a fat value (a code pointer +
  a pointer-to-environment), the environment in explicit storage (MEM-1), an indirect call. Capture by value by default.
  The capture slots are immutable: a captured name is read-only in the body, and a write to it, or its use as an
  `out` / `in out` argument or under `ptr(mut …)`, is ill-formed; outer state changes through a captured pointer
  (Memory §6.2, §6.4; MEM-14).

- **Function-value type** — `fn(T0, T1, …) -> R` (FN-10): the **type** of a **non-capturing** function value
  (a top-level function or non-capturing lambda), written in **type position** as the **bodyless** signature
  (parameter **types** with optional directions `in`/`out`/`in out`, **no names**, **no** `{…}` block; `-> R`
  optional — its absence types a procedure). **Representation: one machine word — a code address**; a value of
  this type is bound / passed / returned / **stored** (struct/array/tuple field) and **called** `f(args)` (one
  indirect call, no environment, no allocation). Distinct from the `fn(…){…}` value-expression (which has a
  block) and from the generic *callable* constraint (a comptime predicate that also admits static closures).
  The type names **no calling convention**: a function value (and a `dyn`'s `code`) can be taken only of a
  function with the **target's default convention** (no `@abi`, `@abi(c)`, or that convention's own prelude
  name) — an `@extern @abi(c)` function included, unless C-variadic — so an indirect call always uses the default; any other selector is a Semantic diagnostic (Functions
  §1.5/§6.2). A convention in the type is deferred, additive (FN-10).

- **`dyn` closure surface / `dyn_over`** — `dyn fn(T0, T1, …) -> R` (FN-11): the **type-erased** closure type
  — the `dyn` **keyword** prefixing a function-value type — a **two-word `{code, env}` fat pair** (a code
  pointer + an environment pointer) that lets **different capturing closures share one runtime type**. `dyn`
  is a **type-constructor keyword** (it switches the representation), not an `@`-attribute. The environment
  lives in **explicit user-provided storage** the `dyn` value **borrows** — never a hidden heap box (I3) — and
  its validity is bounded by that storage's extent, checked by the **escape rule** (Memory §5.3.1).
  **Construction:** the prelude word-function **`dyn_over(ptr(store))`** over a named place `store` holding
  a static closure (Memory §6.2) — the address an ordinary address-of, so Memory §4.4 decides the form
  (`ptr(mut store)` only over a writable place). **Call:** `d(args)` — indirect through `code`, passing
  `env`. Visible cost: two words + one indirect call. Deliberately unlike a `Box<dyn>` (no hidden allocation).

- **Pack** — the trailing arguments a comptime-variadic parameter `args : ...` collects (Functions §7.1).
  Its name is **not a value**: it appears only as the collection of a `comptime for` (FN-14) or **forwarded** —
  the last positional argument of a call to a comptime-variadic, where it is the callee's whole pack, as written (FN-18);
  any other use is ill-formed. A template parameter forwarded beside the pack counts as its call's literal (FN-18).
  `args…` in the chapters is meta-notation, not source.

- **Owning value** — a value-"ticket" behind a real resource (file/region/piece of heap) — an OS
  object or an exclusive right over storage (an arena's right to allocate and reclaim, MEM-2).
  A type is owning iff it carries the **`@owning`** marker or is an aggregate transitively
  containing an owning field (contagion); a bare pointer/handle is **not** owning (MEM-2). The
  prelude's `Arena`, `Vec(T)`, `String` and `HashMap(K, V)` are owning (MEM-3, MEM-12, MEM-16). Non-copyable; passed (move, the source is invalidated); a borrow via `ptr` does not consume.
  **Region-owning** (MEM-16): a type declared `@owning(Mechanism.region)` none of whose type arguments is owning, or an
  aggregate whose owning fields are all region-owning — it owns only region storage, carries no finalize obligation and may
  be dropped unconsumed (`String`, `Vec(u8)`). Every other owning type is **strictly owning**: consumed exactly once
  (`Arena`, `Vec(Fd)`, `Vec(String)`).

- **Move / consume** (*move*) — transfer of ownership; the source becomes invalid. Only for
  owning values (for copyable ones — a copy). An owning value is consumed by being passed to
  an **`in`** parameter, returned, or used to fill an `out`; `in out` / `ptr` borrow,
  not consume (MEM-2).

- **Linearity (strict)** — a strictly owning value must be consumed/passed exactly once on each
  path of normal exit (catches double-free, use-after-free and leaks). `defer` consumes on all
  exits. `forget(x)` — an explicit valve for a deliberate leak. A region-owning value is consumed at
  most once and may be dropped (MEM-16).

— *Configuration (CT-10):*

- **Lever** — a primitive of the **fixed core set** the codegen honors for **layout/representation**, each with a
  documented lowering rule (CT-10): `repr`/`align`/`packed`/`offset`/`endian`/`niche`. Closed (the programmer
  adds no new honored codegen behavior, I10); composed **openly** by comptime functions.
  `require` (the explicit checked constructor gate, TYP-12) is a **comptime-function
  attribute**, not a machine lever; `brand` (TYP-4) is an ordinary comptime
  type-constructor call, not an attribute or a lever.

- **Effector** — a comptime function that composes levers, applied to a construct as `@name(args)`
  (≡ `construct.name(args)`); prelude and library effectors are indistinguishable (CT-10, OP-1). `@` is
  compile-time and **never wraps an expression** (CG-6); runtime operation effects are ordinary builtin
  calls (`atomic::load`, CC-2), not `@`. A `fn(type) bool` effector-shape is a **predicate** (`when`/`comptime if`).

— *Stdlib types & analyses (terms used normatively across the spec):*

- **`Never`** (*bottom type*) — the named divergence type (CF-7): it has **no value**, so an
  expression of type `Never` only **diverges**. The result type of `panic`/`exit`/`trap` and of any
  non-returning function (incl. an `@extern` one) — so no separate `@noreturn` is needed (OP-1).
  A `Never` result is a **flow terminator** (code after it is unreachable; Control Flow §9). It is
  a named type, not a keyword/symbol (CF-7/STD-1 — clarity over terseness).

- **`str` / `String`** — `str` is a **slice of UTF-8 bytes** (`[u8]`, Types §7 / Stdlib appendix §3.6): a
  `{ptr, byte-length}` view; its byte length is **not** its code-point count, and indexing is by
  byte (the built-in slice read plus the code-point-boundary check, a read-only place, OP-9; an
  out-of-range or mid-code-point index fails through `trap()` like an array index, CG-13);
  `==`/`<` compare its bytes, not the view (STD-4); every slice operation and the fields `.ptr` /
  `.len` apply to it as a `[u8]`, so `s.len` counts bytes, except the range index, which is open (TYP-21;
  spec#78). `String` is the
  **alloc-tier growable owned** UTF-8 buffer (Stdlib §6) — the counterpart that *grows*; `str` is a borrowed view.
  `String`, like `Vec(T)`, is **`@owning(Mechanism.region)`** (non-copyable; MEM-12) and always region-owning, so it
  may be dropped without `free`, its buffer returning when the arena closes (MEM-16). Its growth
  (`push`/`push_str`, like `Vec`'s `push` and `HashMap`'s `insert`) returns nothing and traps on allocation
  failure; the `try_` sibling returns `Result(…, AllocError)` (STD-13).
  `==`/`<` over `String` compare its text too, never its buffer address (STD-6).

- **Range** — the value `a..b` (**half-open**, `a ≤ x < b`) or `a..=b` (**inclusive**); used in
  slicing (`s[lo..hi]`, open-ended `s[lo..]`/`s[..hi]`/`s[..]`) and `match` patterns (Control
  Flow §5.4). `..=` is what reaches a type's maximum (`0..=255`). Iterated by `for` / `comptime for`,
  it yields its **element type**, the common type of its bounds: a literal bound takes the other's
  type (`0..n`, `n : usize`, yields `usize`), two literal bounds the native signed default (CF-13).

- **`embed`** — the comptime builtin `embed(comptime path : str) -> [u8; N]`: a **reproducible**
  compile-time file embed into a byte array (Comptime §2.4).

- **Link mode** (MOD-9) — the per-library property choosing how an external (C/system) library is
  linked: **`static`** (the default — the `.a` archive is **absorbed** into the binary) or
  **`dynamic`** (the `.so`/`.dll` is **referenced**, resolved by the OS loader at run time). A
  first-class manifest field (`Lib := struct { name : str, link : LinkMode = LinkMode.static }`,
  manifest appendix §3.5), **not** an opaque `linker_flags` string. The produced binary is **fully
  static** unless some linked library (directly or transitively) is `dynamic`, which makes the
  binary dynamic (Modules §7.5). Distinct from the output **`Kind`** (executable/static_lib/
  shared_lib), which is what the package *itself* produces, not how it *consumes* an external.

- **Startup mode** (TOOL-12) — the per-target choice of whether the platform's **start-up files**
  and **libc** are linked: **`raw`** (the default — none of them; the process entry is the symbol
  `Target.entry` names, and the library reaches the OS through `@abi(syscall)` on ELF, through the
  platform library on PE/Mach-O, ABI appendix §3.3) or **`libc`** (they
  are linked and **own** the process entry, so `entry` is not applicable and the program supplies the
  function start-up calls — `main` on ELF/Mach-O). Distinct from the triple's **`env`** (`gnu`/`musl`/
  `msvc`/…), which is an **ABI** parameter and *not* an instruction to link libc; and distinct from
  **hosted vs freestanding** (a property of `os`). `Os.none` admits only `raw`.

- **Entry point** (TOOL-12; FN-12) — the declaration a process starts in, named by `Target.entry` as
  an **Alatyr path** (default `"main"`, the root module's), never as a raw linker symbol: the
  toolchain derives the symbol that declaration emits (Modules §6.1 / `@export("exact")`) and states
  it to the linker explicitly. Its frame is written either by hand — **`@abi(naked)`**, the applicable form
  on `Os.none`/`Container.com` and under `no_abstractions` — or by the compiler's **per-target entry
  prologue**, `@abi(entry)` (ABI appendix §3.3), which captures the platform's entry state into the
  documented `alatyr_entry_state` static (so `args`/`env` work), calls the body, and terminates the
  process with its result. Wherever `@abi(entry)` applies, the entry declaration carries it **without
  writing it**, and `@abi(naked)` opts out (TOOL-31). Under `startup = libc` neither applies: the platform's start-up calls a
  function the program supplies by exact name (`main`, or the `subsystem` form on PE).

- **Manifest handle** (TOOL-3; TOOL-15) — the **binding name** of the package's single `Package`
  value (`mylib := Package(…)`), under which source reads the manifest's own declared fields as
  comptime data (`mylib.version`, `mylib.targets`; Tooling §2.7). It is an **ordinary root-module
  declaration**: non-`pub`, therefore visible to **every module of the package** by down-tree privacy
  and to nothing outside it — unlike `target.*`/`build.*`, which configuration publishes
  unconditionally. `pub` on it is a Config diagnostic (its type lives in the configuration prelude), so
  metadata is published by re-exporting fields. It emits **no symbol**, and it shares the root scope
  with `source_dir`'s child modules, so a same-named module is a duplicate-name error (Modules §5). It
  is also the **base of the artifact name** (see below) — there is no `Package.name`.

- **Artifact name** (TOOL-11) — the produced file's name: a **base** plus a **`kind`×`container`
  affix** (`app` → `app` / `app.exe`, `libapp.a` / `app.lib`, …). The base is the **manifest
  binding's name** (`app := Package(…)`) — there is no `Package.name` — or, for a manifest-less
  invocation, the root file's stem. An explicit `Target.output` is taken **verbatim** (no affix
  added) and is a file **name**, not a path; the location is `target_dir`, overridden per artifact by
  `-o`.

- **Hermetic build** (MOD-9) — a build that links **only `static`** libraries: **self-contained**
  (no runtime interpreter, no `.so` dependency) and **byte-for-byte reproducible** with the archive
  pinned by the lockfile (the reproducibility guarantee, Tooling §6.2 / TOOL-1, holds end to end).
  The **default** binary mode. A build with **any `dynamic`** library is **non-hermetic** — its
  runtime behavior depends on the host's installed library — a status **determinable from the
  manifest** that the toolchain **surfaces** (a Config note, Tooling §2.5), keeping the guarantee's
  scope explicit (I3).
- **Per-module compilation** (TOOL-6) — the build model where each **module** compiles independently to
  its own `.s`/`.o` in a per-module arena, then a deterministic link produces the artifact. Bounds compile
  memory to one module (not the whole tree), enables parallelism, and is the substrate for incrementality.
- **Module interface** (TOOL-6) — everything a *dependent* module can observe about a module: exported
  signatures, struct/enum **layout** (offsets/size/align — part of the ABI under `@packed`/`@offset`/
  `@align`/`@repr`), generic signatures + demanded instantiations, `@inline` bodies, and comptime-observable
  facts. Hashed as ONE **interface hash** — the unit of incremental invalidation.
- **Interface hash** (TOOL-6) — the single content hash of a module's interface. A module `M`'s cache key
  is `hash(M's source + the transitive interface hashes of M's dependencies)`; when it is unchanged, `M`'s
  cached `.o` is reused.
- **Output-neutral cache** (TOOL-6) — the `.cache/` content-addressable `.s`/`.o` store is a **local,
  disposable** speed artifact (gitignored, never shipped) whose hard invariant is that a **cached** build is
  **byte-identical** to a clean (`rm -rf .cache/`) build — the cache may only make a build *faster*, never
  change its *output*. Reproducibility comes from the lockfile + source (TOOL-1/MOD-7), orthogonally.

- **`uninit`** — the explicit opt-out for **uninitialized storage** (Types §9): in checked code a
  read of `uninit` storage is forbidden (definite-assignment); writing then reading is required.

- **`forget`** — the prelude builtin `forget(in v : T)`: **discharge a linearity obligation
  without releasing** the resource (a deliberate leak valve; Memory §5.9 / MEM-2). Consumes the
  value for the linearity checker without running its release.

- **Definite assignment** — the safety analysis that **every read of a binding is provably
  preceded by an assignment on all paths** (Control Flow §9; Types §9): reading uninitialized
  storage is ill-formed (unless via `uninit`). A `Never`-typed terminator makes following code
  unreachable for this analysis.

- **Escape rule (second-class flow discipline)** — the static analysis enforcing that a **scoped**
  reference does not outlive its scope (Memory §5.3.1; MEM-1/MEM-3): a `scoped ptr` (e.g. a `get`
  result, or a scoped parameter) may be dereferenced and passed further down, but **not** stored
  where it outlives the call, returned (unless the result is itself `scoped`), assigned to an
  `out`, or captured in an outliving closure; a `scoped` **result** is moreover transient in checked
  code (never named; its call's borrowed places frozen in the full expression). Local and unparameterized — no lifetime variable, no
  cross-function inference.

- **Data race** — two unsynchronized accesses to the same location with at least one a write
  (Concurrency §5). A data race has **hardware-defined** behavior, **never** UB (I11) — a torn or
  stale value, not "whatever suits the compiler"; race-freedom is obtained **by construction**
  (single-threaded by default; sharing only via the synchronized surface).

- **Memory ordering** — the `Ordering` comptime prelude enum (`relaxed`/`acquire`/`release`/…) that
  parameterizes an atomic operation (Concurrency §2): atomicity is a property of the **operation**,
  not the type. (The atomic surface beyond the v1 primitives is additive, CC-2.)

- **Atomic operation** (CC-2) — a prelude intrinsic of the `atomic` module (`load`/`store`/`swap`/
  `cas_strong`/`cas_weak`/`fetch_add`/`fetch_sub`/`fetch_and`/`fetch_or`/`fetch_xor`; Stdlib appendix §4.4)
  on a `ptr(mut T)`, `T` an integer, pointer or `Option(ptr(U))` type of an atomic-capable width (per-arch
  appendix §2; `fetch_*`: integers only). The
  address must be naturally aligned (guarded in checked code); `fetch_add`/`fetch_sub` wrap, never trap.

- **Overflow policy operation** (CG-8) — one of the 20 prelude functions `<policy>_<op>`: policy ∈
  `wrapping` (→ `T`, two's-complement) / `saturating` (→ `T`, clamped) / `checked` (→ `Option(T)`) /
  `overflowing` (→ `(T, bool)`); op ∈ `add`/`sub`/`mul` on `uN`/`iN`, `neg`/`div` on `iN` — exactly the
  checked-overflow set (Concurrency §6.3; Stdlib appendix §4.4). Mode-opaque: the same result in checked code
  and inside `unchecked`. The `checked_` family never traps: `checked_div(a, 0)` is `None`; the other `*_div`
  trap on a zero divisor.

- **`fma` / `saturating_convert`** (CG-9) — `fma(a, b, c)`: the fused multiply-add on `f32`/`f64`, rounded
  once; a correctly-rounded software routine where the target has no fused instruction (Concurrency §7.3).
  `saturating_convert(T, f)`: float→integer rounding toward zero, clamped to `T`'s range, `NaN` → `0`, never
  trapping (Concurrency §7.7). Both in the Stdlib appendix §4.4.

- **`NaN` / `Infinity`** — the float prelude constants (Grammar §2.4; not literals, not keywords), typed
  as an untyped float literal (context, else `f64`; Types §9.1). `NaN` is the canonical quiet NaN (positive,
  zero payload: `f32` `0x7FC00000`, `f64` `0x7FF8000000000000`); `Infinity` is +∞ (`0x7F800000` /
  `0x7FF0000000000000`), `-Infinity` its unary minus. `NaN == NaN` is `false` (Concurrency §7.5). Stdlib
  appendix §4.4.

- **`v1` (the language version)** — the **first version of the language**: the feature set this
  document defines — the six architectures, the closed supported-target set, the enumerated
  prelude/stdlib and per-target ABIs. It is an **epoch of the language**, not a range of document
  revisions and not a SemVer constraint. Every `1.*.*` revision of this document specifies `v1`
  (the MAJOR digit *is* the language version); a later language version would be `v2`, which
  `I10`/`PRIN-2` make unlikely, since growth within `v1` is additive. Program validity is
  guaranteed across the whole of `1.*.*`; **conformance is not** — a conformance claim cites a
  revision, never `v1` (Overview §6, FND-13).

- **Revision** — a published version of *this document*, `MAJOR.MINOR.PATCH` (e.g. `1.9.0`). MAJOR
  is the language version above; MINOR marks a normative revision of the text (a gap closed, a
  collision resolved); PATCH is editorial. Distinct from **maturity** (`draft (under review)` /
  `accepted`), which is carried by each chapter's Status line and never by the number.

- **Target revision** — the revision an implementation that does not yet conform to any revision is
  **answerable to**, cited together with its published **known deviations** from it. It is not a
  conformance claim, and a deviation is a defect, never a permission (Overview §6, FND-13, TOOL-21).

- **Declared** vs **well-formed at the site** — the two things a comparison rule can be about, kept apart
  because conflating them reverses the answer. A relation is **declared** for a pair of types when a
  signature exists for it: the structural default for a same-type pair, or an author's concrete
  `eq(in a : A, in b : B) -> bool` for a heterogeneous one (Stdlib appendix §2.6). A comparison is
  **well-formed at the site** when that declared relation may actually be used at that occurrence, which
  is a property of the **operand types at the site** and of the grants enclosing it — never of what is
  declared somewhere. The distinction exists because exactly one pair separates them: **pointer↔integer**
  may be declared by anyone, in any scope, and is still not well-formed at the site in checked code; it
  requires an enclosing `unchecked` grant there (Memory §4.5, MEM-9; the grant attaches to the pair at
  the site, not to the declaration — MEM-10). Every other pair is well-formed at a site once its relation
  is declared — which speaks of the relation only: other rules still bear on the site, and a declared
  operation is not thereby well-formed where the raw set confines it (a raw-union member read not proven
  definitely active, an `uninit` read — Grammar §3.7) or where scope and visibility refuse it.
  **Established** is the word the MEM-10 decision record uses for **declared**; it names nothing further,
  and it is not **well-formed at the site** — the two hold or fail together only for same-type pairs.
