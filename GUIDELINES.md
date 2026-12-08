# C++ Engineering Guidelines

## Normative terminology

- **MUST** — Mandatory requirement.
- **MUST NOT** — Mandatory prohibition.
- **SHOULD** — Preferred practice; deviations require justification.
- **SHOULD NOT** — Discouraged practice; exceptions require justification.
- **MAY** — Permitted practice when appropriate.

Rule identifiers are permanent. Existing rules must not be renumbered, and removed identifiers must not be reassigned.

# 1. Philosophy (PHL)

## 1.1. Abstraction and reasoning

MUST [PHL-01.01] Recognize that abstractions, interfaces, and constraints shape how developers reason about software.

MUST [PHL-01.02] Justify every abstraction by its semantic, structural, or computational value.

MUST [PHL-01.03] Aim to reduce complexity rather than redistribute or conceal it.

MUST [PHL-01.04] Consider the cognitive, runtime, compile-time, and maintenance costs of engineering decisions.

SHOULD [PHL-01.05] Favor established computer science concepts over project-specific inventions.

SHOULD [PHL-01.06] Favor semantic expressiveness over syntactic simplicity.

SHOULD [PHL-01.07] Favor a small number of powerful concepts over numerous specialized mechanisms.

MAY [PHL-01.08] Employ advanced techniques when their benefits justify their complexity and their semantics remain discoverable.

## 1.2. Engineering priorities

MUST [PHL-02.01] Preserve correctness and safety.

MUST [PHL-02.02] Treat performance and maintainability as fundamental design concerns.

SHOULD [PHL-02.03] Prioritize safety, loose coupling, composability, and efficiency over extensibility.

SHOULD [PHL-02.04] Favor evolvability over speculative extensibility.

SHOULD [PHL-02.05] Design for dominant use cases and execution paths.

SHOULD [PHL-02.06] Provide secondary mechanisms for exceptional requirements rather than burdening the common case.

SHOULD [PHL-02.07] Favor long-term engineering efficiency over short-term implementation convenience.

MAY [PHL-02.08] Sacrifice a lower-priority property when doing so produces a demonstrable higher-priority benefit without violating mandatory requirements.

# 2. Design principles (DSN)

## 2.1. Abstraction and modularity

MUST [DSN-01.01] Define abstractions around meaningful domain or computational concepts.

MUST [DSN-01.02] Provide clear semantic contracts at module boundaries.

MUST [DSN-01.03] Target zero-cost abstractions by avoiding unnecessary runtime overhead relative to equivalent implementations providing the same guarantees.

SHOULD [DSN-01.04] Favor deep modules with small, cohesive interfaces.

SHOULD [DSN-01.05] Encapsulate implementation complexity and design decisions.

SHOULD [DSN-01.06] Minimize coupling and the knowledge required to use an interface correctly.

SHOULD [DSN-01.07] Favor composition over inheritance.

SHOULD [DSN-01.08] Favor concrete implementations over speculative generalization.

SHOULD [DSN-01.09] Avoid shallow wrappers, redundant forwarding layers, and unnecessary indirection.

MAY [DSN-01.10] Introduce an abstraction solely for safety or semantic correctness when its cost is justified.

## 2.2. Functional and value-oriented design

MUST [DSN-02.01] Make observable side effects explicit through interface semantics.

SHOULD [DSN-02.02] Favor value semantics over reference and identity semantics.

SHOULD [DSN-02.03] Favor pure functions and explicit data transformations.

SHOULD [DSN-02.04] Favor stateless operations over stateful objects.

SHOULD [DSN-02.05] Favor immutable values over mutable shared state.

SHOULD [DSN-02.06] Favor deterministic behavior.

SHOULD [DSN-02.07] Favor idempotent operations where repetition is semantically meaningful.

SHOULD [DSN-02.08] Separate computation from external effects.

SHOULD [DSN-02.09] Favor explicit state transitions over implicit state mutation.

MAY [DSN-02.10] Use controlled mutation when it improves efficiency without compromising semantic clarity.

## 2.3. Type-driven design

MUST [DSN-03.01] Preserve domain invariants at abstraction boundaries.

SHOULD [DSN-03.02] Make invalid states unrepresentable through the type system.

SHOULD [DSN-03.03] Represent domain concepts using meaningful types rather than undifferentiated primitives.

SHOULD [DSN-03.04] Favor algebraic data types for representing alternatives and composite values.

SHOULD [DSN-03.05] Favor static polymorphism when variability is known at compile time.

SHOULD [DSN-03.06] Express generic requirements through concepts.

SHOULD [DSN-03.07] Favor compile-time validation over runtime validation where possible.

MAY [DSN-03.08] Use dynamic polymorphism or type erasure when runtime variability, compilation boundaries, or binary compatibility justify them.

## 2.4. Performance and data orientation

MUST [DSN-04.01] Consider the execution and memory characteristics of an abstraction.

MUST [DSN-04.02] Preserve correctness across both common and exceptional execution paths.

SHOULD [DSN-04.03] Design data representations around actual access patterns.

SHOULD [DSN-04.04] Optimize dominant execution paths before exceptional paths.

SHOULD [DSN-04.05] Favor predictable execution and memory behavior.

SHOULD [DSN-04.06] Minimize allocations, indirection, synchronization, and unnecessary data movement.

SHOULD [DSN-04.07] Favor data locality and cache-efficient representations.

SHOULD [DSN-04.08] Validate non-obvious performance decisions through measurement.

MAY [DSN-04.09] Specialize implementations for demonstrated performance-critical requirements.

# 3. Engineering rules (ENG)

## 3.1. Ownership and lifetime

MUST [ENG-01.01] Assign every owned resource an identifiable owner.

MUST [ENG-01.02] Make ownership transfer and borrowing explicit.

MUST [ENG-01.03] Ensure borrowed resources remain valid throughout their use.

MUST NOT [ENG-01.04] Introduce shared ownership.

MUST NOT [ENG-01.05] Retain borrowed resources beyond their established lifetime.

SHOULD [ENG-01.06] Manage resource lifetimes through RAII.

SHOULD [ENG-01.07] Favor direct value ownership over dynamic allocation.

SHOULD [ENG-01.08] Favor exclusive ownership when dynamic allocation is necessary.

SHOULD [ENG-01.09] Distinguish mutable borrowing from immutable borrowing.

MAY [ENG-01.10] Use explicit resource lifecycle management when RAII cannot adequately express the required lifecycle.

## 3.2. State and concurrency

MUST [ENG-02.01] Define the ownership and synchronization model of mutable state.

MUST [ENG-02.02] Prevent data races.

MUST [ENG-02.03] Make thread-safety guarantees explicit at relevant interface boundaries.

SHOULD [ENG-02.04] Minimize the scope and lifetime of mutable state.

SHOULD [ENG-02.05] Isolate stateful operations from pure computations.

SHOULD [ENG-02.06] Favor isolated ownership, message passing, and immutable shared access over shared mutable state.

SHOULD [ENG-02.07] Avoid hidden global state and implicit dependencies.

MAY [ENG-02.08] Introduce shared mutable access when its synchronization and lifetime guarantees are explicit.

## 3.3. Error handling and contracts

MUST [ENG-03.01] Define failure semantics for fallible operations.

MUST [ENG-03.02] Distinguish recoverable failures from programming errors.

MUST [ENG-03.03] Preserve resource safety and relevant invariants when operations fail.

MUST NOT [ENG-03.04] Silently discard meaningful failures.

SHOULD [ENG-03.05] Represent expected failures through explicit, typed results.

SHOULD [ENG-03.06] Express programming errors through contracts and invariant checks.

SHOULD [ENG-03.07] Validate external data at trust boundaries.

SHOULD [ENG-03.08] Avoid redundant validation when established invariants already guarantee correctness.

MAY [ENG-03.09] Use exceptions when they provide appropriate failure propagation and satisfy execution constraints.

## 3.4. Dependencies and interfaces

MUST [ENG-04.01] Expose only the functionality and information required by consumers.

MUST [ENG-04.02] Justify external dependencies by their long-term engineering value.

MUST [ENG-04.03] Document non-obvious ownership, lifetime, complexity, and concurrency guarantees.

SHOULD [ENG-04.04] Minimize public and transitive dependencies.

SHOULD [ENG-04.05] Favor cohesive operations over getter and setter proliferation.

SHOULD [ENG-04.06] Avoid exposing implementation details through public interfaces.

SHOULD [ENG-04.07] Avoid interfaces designed exclusively for hypothetical future requirements.

SHOULD [ENG-04.08] Favor replaceable implementations over predefined extension mechanisms.

MAY [ENG-04.09] Expose lower-level interfaces when consumers have legitimate specialized requirements.

## 3.5. Verification and maintainability

MUST [ENG-05.01] Verify critical invariants and behavioral contracts.

MUST [ENG-05.02] Document the rationale behind non-obvious engineering decisions.

MUST [ENG-05.03] Justify deviations from SHOULD and SHOULD NOT guidelines.

SHOULD [ENG-05.04] Test observable behavior rather than implementation details.

SHOULD [ENG-05.05] Favor property-based testing where meaningful properties can be expressed.

SHOULD [ENG-05.06] Use automated static analysis and runtime sanitizers.

SHOULD [ENG-05.07] Benchmark performance-critical operations under representative workloads.

SHOULD [ENG-05.08] Remove obsolete abstractions and unnecessary complexity.

MAY [ENG-05.09] Introduce specialized verification techniques when conventional testing is insufficient.

# 4. C++ idioms (CPP)

## 4.1. Values and types

SHOULD [CPP-01.01] Use value types with well-defined copy and move semantics.

SHOULD [CPP-01.02] Follow the Rule of Zero.

SHOULD [CPP-01.03] Use strong types to distinguish semantically different values.

SHOULD [CPP-01.04] Use `enum class` for closed sets of named alternatives.

SHOULD [CPP-01.05] Use `std::variant` for closed heterogeneous alternatives.

SHOULD [CPP-01.06] Use `std::optional` to represent meaningful absence.

SHOULD [CPP-01.07] Use `std::expected` to represent recoverable failures.

MUST [CPP-01.08] Qualify function parameters and local values as `const` whenever mutation is unnecessary. Top-level const qualification of by-value parameters applies to function definitions rather than interface-only declarations.

SHOULD [CPP-01.09] Use `[[nodiscard]]` when discarding a result is likely to constitute misuse.

MAY [CPP-01.10] Use phantom types, tagged types, and typestate patterns to encode additional guarantees.

SHOULD [CPP-01.11] Qualify non-mutating member functions as `const`.

MUST [CPP-01.12] Order constructor member initializers according to member declaration order.

## 4.2. Ownership and borrowing

MUST NOT [CPP-02.01] Use `std::shared_ptr` or `std::weak_ptr` as part of the project's ownership model.

MUST NOT [CPP-02.02] Use owning raw pointers.

SHOULD [CPP-02.03] Use `std::unique_ptr` for exclusively owned dynamically allocated objects.

SHOULD [CPP-02.04] Use references for mandatory, non-owning access to individual objects.

SHOULD [CPP-02.05] Use raw pointers for nullable, non-owning access to individual objects.

SHOULD [CPP-02.06] Use `std::span` for borrowed contiguous sequences.

SHOULD [CPP-02.07] Use `std::string_view` for borrowed character sequences.

SHOULD [CPP-02.08] Use move semantics to express ownership transfer.

MAY [CPP-02.09] Use custom handles, arenas, pools, and allocators when their ownership and lifetime semantics are explicit.

MUST [CPP-02.10] Use immutable borrowing by default. Mutable references, pointers, and views must express an intentional capability to modify borrowed objects.

## 4.3. Functions and composition

SHOULD [CPP-03.01] Favor free functions when operations do not require privileged access to object internals.

SHOULD [CPP-03.02] Favor explicit inputs and outputs over hidden dependencies.

SHOULD [CPP-03.03] Favor returning values over output parameters.

SHOULD [CPP-03.04] Favor standard algorithms over manually implemented equivalent operations.

SHOULD [CPP-03.05] Favor ranges and views when they improve composition without introducing unacceptable costs or lifetime risks.

SHOULD [CPP-03.06] Use lambdas for local behavior and composition.

SHOULD [CPP-03.07] Favor templates and concepts for compile-time callable abstraction.

SHOULD [CPP-03.08] Avoid type-erased callables on critical execution paths unless their cost is acceptable.

MAY [CPP-03.09] Use explicit loops when they provide clearer semantics or better execution characteristics.

MAY [CPP-03.10] Use in-place transformations when returning new values would introduce unnecessary costs.

## 4.4. Compile-time programming

SHOULD [CPP-04.01] Use `constexpr` for operations that can meaningfully support compile-time evaluation.

SHOULD [CPP-04.02] Use `consteval` when evaluation is required to occur at compile time.

SHOULD [CPP-04.03] Use concepts to express template requirements.

SHOULD [CPP-04.04] Use `static_assert` to enforce compile-time invariants.

SHOULD [CPP-04.05] Favor compile-time dispatch over runtime dispatch when appropriate.

SHOULD [CPP-04.06] Favor readable generic programming over elaborate template metaprogramming.

MAY [CPP-04.07] Use policy-based design, CRTP, expression templates, and other advanced techniques when their benefits are justified.

## 4.5. Memory and execution

MUST NOT [CPP-05.01] Introduce operations whose execution bounds are incompatible with strict timing guarantees.

SHOULD [CPP-05.02] Favor contiguous storage when compatible with access patterns.

SHOULD [CPP-05.03] Favor `std::array` for fixed-size collections.

SHOULD [CPP-05.04] Favor `std::vector` for general-purpose dynamically sized contiguous collections.

SHOULD [CPP-05.05] Reserve or preallocate storage when capacity requirements are known.

SHOULD [CPP-05.06] Avoid unnecessary allocation and deallocation on hot paths.

SHOULD [CPP-05.07] Avoid unnecessary copies, materialization, and intermediate allocations.

SHOULD [CPP-05.08] Use `noexcept` when a non-throwing guarantee is semantically valid.

SHOULD [CPP-05.09] Favor batching when it reduces per-operation overhead.

MAY [CPP-05.10] Use structure-of-arrays layouts, SIMD, specialized allocators, and cache-aware algorithms when justified by workload characteristics.

## 4.6. Expressiveness and discoverability

MUST [CPP-06.01] Use terminology consistent with the semantics of the represented concept.

MUST [CPP-06.02] Identify non-obvious constraints and advanced implementation techniques.

SHOULD [CPP-06.03] Favor established algorithmic and mathematical terminology.

SHOULD [CPP-06.04] Favor names that express intent rather than implementation mechanics.

SHOULD [CPP-06.05] Make units, coordinate systems, and other domain distinctions explicit.

SHOULD [CPP-06.06] Favor self-explanatory interfaces over explanatory comments.

SHOULD [CPP-06.07] Use comments to explain rationale, guarantees, and non-obvious constraints.

SHOULD [CPP-06.08] Avoid unnecessary macros, implicit conversions, and hidden control flow.

MAY [CPP-06.09] Use advanced language features when they provide a clearer or more efficient representation of the underlying concept.

# 5. Coding style (STY)

## 5.1. Naming conventions

MUST [STY-01.01] Use English for identifiers, comments, and technical documentation.

MUST [STY-01.02] Use `PascalCase` for types, concepts, and template type parameters.

MUST [STY-01.03] Use `camelCase` for functions, variables, and enumerators.

MUST [STY-01.04] Use `UPPER_SNAKE_CASE` for macros.

MUST [STY-01.05] Prefix private non-static data members with `m_`, followed by a `camelCase` identifier.

SHOULD [STY-01.06] Use nouns for types and values, and verbs for operations.

SHOULD [STY-01.07] Use predicates or adjectival names for boolean values and queries.

SHOULD [STY-01.08] Use consistent terminology for equivalent concepts throughout a project.

SHOULD NOT [STY-01.09] Encode implementation types or ownership mechanisms into identifier prefixes.

SHOULD NOT [STY-01.10] Use generic suffixes such as `Manager`, `Handler`, `Helper`, or `Utils` when a more precise concept exists.

MAY [STY-01.11] Use conventional mathematical notation and abbreviations within appropriately limited contexts.

MUST [STY-01.12] Use `snake_case` for namespaces.

MUST [STY-01.13] Use `UPPER_SNAKE_CASE` for named constants, including `constexpr` variables. Ordinary immutable local values and parameters retain `camelCase`.

## 5.2. Formatting

MUST [STY-02.01] Use the project-wide `clang-format` configuration based on the Microsoft formatting profile as the authoritative formatting specification.

MUST [STY-02.02] Use two spaces for indentation.

MUST [STY-02.03] Use spaces rather than tabs for indentation.

MUST [STY-02.04] Use UTF-8 encoding and LF line endings.

MUST [STY-02.05] Terminate source files with a newline.

MUST [STY-02.06] Use Allman brace placement for structural blocks, including namespaces, types, functions, lambdas, and control statements.

MUST [STY-02.07] Use braces for control statement bodies, including single-statement bodies.

MUST [STY-02.08] Configure a column limit of 160 characters.

SHOULD [STY-02.09] Use blank lines to separate semantic groups rather than individual statements.

SHOULD NOT [STY-02.10] Manually align declarations or expressions using variable amounts of whitespace.

MUST [STY-02.11] Indent the contents of all namespaces.

MUST [STY-02.12] Use a consistent clang-format version across development and CI environments.

## 5.3. Declaration style

MUST [STY-03.01] Use west-const qualification.

MUST [STY-03.02] Surround pointer and reference declarators (`*`, `&`, `&&`) with spaces wherever syntactically applicable.

MUST [STY-03.03] Declare no more than one variable per declaration.

MUST [STY-03.04] Initialize variables before their first use.

SHOULD [STY-03.05] Declare variables in the smallest practical scope.

SHOULD [STY-03.07] Use `auto` when type deduction preserves semantic clarity.

SHOULD [STY-03.08] Use explicit types when the type communicates essential domain information or controls conversions.

SHOULD [STY-03.09] Use leading return types whenever possible.

SHOULD [STY-03.10] Use brace initialization when its overload-resolution semantics match the intended construction.

SHOULD NOT [STY-03.11] Use C-style casts.

SHOULD NOT [STY-03.12] Use implicit narrowing conversions.

MAY [STY-03.13] Use trailing return types when required by the language or when they materially simplify dependent type expressions.

MUST [STY-03.14] Place constructor initializer lists on separate lines, with a leading colon for the first initializer and leading commas for subsequent initializers.

MUST [STY-03.15] Align constructor initializer separators vertically.

## 5.4. Control flow and expressions

SHOULD [STY-04.01] Favor early returns and guard clauses over deeply nested conditional structures.

SHOULD [STY-04.02] Favor direct expressions over unnecessary temporary state.

SHOULD [STY-04.03] Introduce named intermediate values when they clarify non-obvious expressions.

SHOULD [STY-04.04] Use range-based loops when iteration does not require explicit indexing.

SHOULD [STY-04.05] Use structured bindings when decomposing meaningful product types.

SHOULD [STY-04.06] Keep boolean expressions readable and free from unrelated side effects.

SHOULD [STY-04.07] Use conditional expressions for simple value selection.

SHOULD NOT [STY-04.08] Use nested conditional expressions when they obscure control flow.

SHOULD NOT [STY-04.09] Use boolean parameters when a named alternative or dedicated type better expresses the operation.

MAY [STY-04.10] Use immediately invoked lambdas to initialize values through multi-statement computations.

## 5.5. Source organization

MUST [STY-05.01] Use self-contained headers.

MUST [STY-05.02] Include required declarations directly rather than relying on transitive includes.

MUST [STY-05.03] Prevent repeated header inclusion using `#pragma once`.

MUST NOT [STY-05.04] Introduce namespace-wide `using` directives into public headers.

SHOULD [STY-05.05] Use `.hpp` for C++ headers and `.cpp` for C++ implementation files.

SHOULD [STY-05.06] Organize files around cohesive concepts rather than individual classes or functions.

SHOULD [STY-05.07] Separate public interfaces from private implementation details.

SHOULD [STY-05.08] Organize declarations in the order most useful to consumers.

SHOULD [STY-05.09] Place public interfaces before private implementation details within class declarations.

SHOULD [STY-05.10] Use namespaces to represent meaningful architectural or domain boundaries.

SHOULD [STY-05.11] Use anonymous namespaces for translation-unit-local implementation details.

SHOULD NOT [STY-05.12] Introduce namespaces or files solely to mirror incidental implementation structure.

## 5.6. Comments and documentation

MUST [STY-06.01] Keep comments consistent with the behavior and guarantees of the code.

MUST [STY-06.02] Document public contracts that cannot be adequately expressed through the type system.

SHOULD [STY-06.03] Explain why a decision exists rather than restating what the code does.

SHOULD [STY-06.04] Document non-obvious mathematical, algorithmic, and domain assumptions.

SHOULD [STY-06.05] Identify advanced techniques using their established names to facilitate discovery.

SHOULD [STY-06.06] Reference relevant guideline identifiers when documenting intentional deviations.

SHOULD NOT [STY-06.07] Retain commented-out implementations.

SHOULD NOT [STY-06.08] Add documentation that merely duplicates declarations.

MAY [STY-06.09] Reference external specifications, academic publications, and established algorithms when they provide relevant context.

# References

- C++ Core Guidelines — https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
- Clang-format style options — https://clang.llvm.org/docs/ClangFormatStyleOptions.html
- Clang-tidy checks — https://clang.llvm.org/extra/clang-tidy/checks/list.html
- RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels.
- RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words.
- John Ousterhout — A Philosophy of Software Design.

External references provide supporting guidance. The project-specific rules defined in this document take precedence.
