---
name: unix-philosophy
description: Apply Unix design philosophy to software architecture, implementation, interfaces, data flow, debugging, and maintenance. Use when designing or refactoring software, writing system utilities, Linux kernel code, embedded drivers, libraries, and developer tools.
---

# Unix Philosophy

## 1. Purpose

Apply the engineering principles behind Unix to produce software that is:

- Simple rather than unnecessarily clever.
- Modular rather than tightly coupled.
- Composable rather than isolated.
- Transparent rather than opaque.
- Robust rather than fragile.
- Understandable rather than merely functional.
- Maintainable rather than optimized for short-term implementation speed.

Unix philosophy is an engineering mindset, not a mandatory programming style or a collection of coding conventions.

The goal is not to make every program small. The goal is to make complexity manageable by organizing it into understandable, independently useful components.

## 2. Historical Foundation

### 2.1 Doug McIlroy's Four Principles

The 1978 Bell System Technical Journal foreword described four principles that became central to the Unix tradition.

1. Make each program do one thing well. Build a new program for a new job rather than continually complicating an existing one.
2. Expect the output of every program to become the input to another, potentially unknown program. Avoid unnecessary output and inflexible interfaces.
3. Build software early and make it usable as soon as possible. Be willing to discard and rebuild clumsy designs.
4. Use tools to automate repetitive work, even when building those tools initially requires additional effort.

These principles describe a way of building systems from cooperating components.

### 2.2 McIlroy's Three-Part Summary

The philosophy is commonly summarized as:

- Write programs that do one thing well.
- Write programs to work together.
- Write programs to handle text streams because text is a universal interface.

The third principle describes the historical Unix environment. It does not mean every modern interface must use text. Binary protocols, typed APIs, shared memory, and structured messages are appropriate when they provide better guarantees.

### 2.3 Eric Raymond's Seventeen Rules

The following rules are a later synthesis of Unix engineering traditions, presented in *The Art of Unix Programming*.

1. Modularity.
2. Clarity.
3. Composition.
4. Separation.
5. Simplicity.
6. Parsimony.
7. Transparency.
8. Robustness.
9. Representation.
10. Least Surprise.
11. Silence.
12. Repair.
13. Economy.
14. Generation.
15. Optimization.
16. Diversity.
17. Extensibility.

Use these rules as complementary design principles, not independent commandments.

---

## 3. Fundamental Design Principles

### 3.1 Do One Thing Well

Every component should have a clearly identifiable responsibility.

Requirements:

- Give each module a coherent purpose.
- Avoid combining unrelated responsibilities.
- Keep interfaces focused on the module's actual responsibility.
- Avoid feature accumulation that turns a simple component into a general-purpose framework.
- Extract independent functionality when doing so improves reuse or isolation.
- Prefer specialized, well-defined components over components with numerous unrelated modes.

A component can contain multiple functions if they contribute to one coherent responsibility.

Do not interpret this principle as requiring one function per file or artificially splitting straightforward code.

Ask:

- Can the component's purpose be explained in one sentence?
- Do its operations belong together?
- Would a change in one responsibility unnecessarily affect another?

### 3.2 Prefer Modularity

Write simple parts connected by clean interfaces.

Requirements:

- Establish clear ownership of responsibilities.
- Minimize dependencies between modules.
- Hide implementation details behind stable interfaces.
- Avoid exposing internal data structures unnecessarily.
- Make dependencies explicit.
- Keep modules independently understandable.
- Prefer dependency direction that follows architectural ownership.

A good module should be replaceable without requiring unrelated modules to be rewritten.

Avoid:

- Circular dependencies.
- Global mutable state shared across unrelated components.
- Hidden initialization requirements.
- Interfaces that expose implementation-specific details.
- Modules that require knowledge of another module's internal behavior.

Modularity is about controlling dependencies, not maximizing the number of files.

### 3.3 Favor Composition

Design components so they can be combined into larger systems.

Requirements:

- Prefer interfaces that support independent composition.
- Keep inputs and outputs predictable.
- Avoid unnecessary assumptions about the caller.
- Make it possible to replace individual components.
- Allow testing components independently.
- Avoid forcing unrelated functionality into a single execution path.

Composition should happen through explicit interfaces rather than hidden coupling.

Examples:

- Unix pipelines.
- Library APIs.
- Kernel subsystem interfaces.
- Device abstraction layers.
- Build systems.
- Independent background services.

A system should be understandable as a combination of smaller responsibilities.

### 3.4 Separate Policy from Mechanism

Mechanism describes how something works.

Policy describes what should happen and under which conditions.

Keep them separate when their independent evolution matters.

Examples:

- A scheduler mechanism versus scheduling policy.
- A hardware driver versus device-specific configuration.
- A memory allocator versus allocation strategy.
- A protocol implementation versus application behavior.
- A rendering engine versus presentation policy.

Requirements:

- Keep reusable mechanisms independent of application-specific decisions.
- Make policy configurable where configuration is genuinely needed.
- Avoid embedding unrelated business rules inside low-level implementations.
- Avoid creating abstraction layers without a real separation of responsibilities.

Do not introduce unnecessary indirection merely to claim that policy and mechanism are separated.

### 3.5 Prefer Simplicity

Design for simplicity and add complexity only when necessary.

Requirements:

- Prefer straightforward control flow.
- Prefer explicit behavior over hidden magic.
- Avoid unnecessary abstraction.
- Avoid speculative generalization.
- Minimize special cases.
- Keep state transitions understandable.
- Prefer established mechanisms over custom implementations when appropriate.

Before adding complexity, identify the concrete requirement it satisfies.

A shorter implementation is not necessarily simpler.

A simple implementation minimizes the total cognitive burden of understanding, verifying, debugging, and maintaining the behavior.

### 3.6 Apply Parsimony

Build a large or sophisticated system only when simpler alternatives are insufficient.

Requirements:

- Start with the smallest architecture that satisfies actual requirements.
- Avoid building frameworks for a single use case without justification.
- Avoid introducing dependencies without measurable benefits.
- Avoid adding configuration options without real consumers.
- Avoid designing for hypothetical future requirements.
- Expand architecture when demonstrated requirements demand it.

Do not confuse parsimony with refusing necessary engineering investment.

### 3.7 Design for Transparency

Make system behavior observable and understandable.

Requirements:

- Keep execution paths easy to follow.
- Make important state transitions visible.
- Use meaningful names.
- Keep error conditions identifiable.
- Provide useful diagnostics.
- Avoid unnecessary hidden side effects.
- Make resource ownership and lifetime explicit.
- Prefer inspectable data formats and interfaces when practical.

Transparency reduces debugging costs.

A developer should be able to understand what a component is doing without reconstructing the behavior of the entire system.

### 3.8 Build Robustness Through Simplicity

Robustness should emerge from understandable behavior and well-defined boundaries.

Requirements:

- Validate external inputs.
- Define behavior for invalid states.
- Handle resource exhaustion.
- Check return values.
- Establish clear ownership and lifetime rules.
- Avoid ambiguous error handling.
- Avoid silently ignoring failures.
- Ensure cleanup is correct on every failure path.

Do not attempt to achieve robustness by accumulating defensive code everywhere.

Defensive checks should protect real boundaries and invariants.

### 3.9 Make Data Carry Knowledge

Prefer representing important knowledge in data rather than duplicating it throughout program logic.

Requirements:

- Use declarative tables for repetitive mappings.
- Represent hardware capabilities explicitly.
- Centralize constants and configuration.
- Keep protocol definitions separate from processing logic.
- Avoid duplicated conditional logic for the same information.
- Use appropriate data structures to encode valid states.

Examples:

- Device ID tables instead of repeated identification conditionals.
- Register descriptors instead of scattered magic numbers.
- State tables instead of duplicated state-dependent branches.
- Declarative configuration instead of hardcoded behavior.

Do not turn simple logic into an unnecessarily complicated data-driven framework.

### 3.10 Follow Least Surprise

Interfaces should behave as users and developers reasonably expect.

Requirements:

- Follow established naming conventions.
- Keep function behavior consistent with its name.
- Avoid surprising side effects.
- Preserve established command-line conventions.
- Use predictable defaults.
- Make ownership and error semantics explicit.
- Keep similar operations behaviorally consistent.

If an interface requires extensive explanation to prevent misuse, reconsider its design.

Do not imitate an existing interface superficially while changing its semantics unexpectedly.

### 3.11 Respect the Rule of Silence

Avoid unnecessary output.

Requirements:

- Keep normal execution quiet.
- Separate machine-readable output from diagnostics.
- Send diagnostics to an appropriate error channel.
- Report meaningful state changes and failures.
- Avoid verbose logging without a clear operational purpose.

Silence does not mean hiding errors.

It means not distracting users with information they do not need.

### 3.12 Fail Clearly and Early

When an invalid condition is detected, report it as close as possible to its origin.

Requirements:

- Detect invalid input at system boundaries.
- Return meaningful error codes.
- Preserve useful error context.
- Avoid continuing with corrupted state.
- Do not silently substitute incorrect defaults.
- Do not conceal failures behind success-shaped return values.

Only recover when recovery is well-defined and safe.

Distinguish recoverable errors from violated invariants and unrecoverable states.

### 3.13 Conserve Developer Time

Developer attention is an expensive resource.

Requirements:

- Prefer understandable code over clever shortcuts.
- Automate repetitive tasks.
- Avoid unnecessary dependencies and tooling.
- Provide useful test and debugging facilities.
- Make routine operations easy to reproduce.
- Avoid excessive documentation that duplicates the implementation.
- Keep reports focused on decisions, findings, and actionable information.

Do not sacrifice maintainability to save a few lines of code.

### 3.14 Automate Repetitive Work

Use tools to eliminate mechanical work.

Requirements:

- Automate repetitive code generation.
- Prefer scripts for reproducible workflows.
- Use build systems instead of undocumented manual sequences.
- Automate validation where practical.
- Generate repetitive tables and definitions from authoritative sources when appropriate.

Generated code must remain reproducible and traceable to its source.

Avoid introducing generators when a small amount of straightforward code would be easier to maintain.

### 3.15 Prototype Before Optimizing

Establish correct behavior before introducing optimization complexity.

Requirements:

- Build a working implementation early.
- Verify assumptions experimentally.
- Measure performance before optimizing.
- Identify actual bottlenecks.
- Optimize the parts that materially affect system behavior.
- Preserve correctness during optimization.
- Keep a simple reference implementation when useful.

Do not prematurely introduce complicated algorithms or data structures.

However, known hardware constraints and architectural limitations should be considered from the beginning.

### 3.16 Respect Diversity

Do not assume one implementation is universally correct.

Requirements:

- Evaluate alternatives against actual constraints.
- Consider portability and deployment environments.
- Avoid unnecessary dependence on one implementation.
- Use established platform conventions.
- Prefer interoperability where it provides practical value.

Different environments may require different implementations.

### 3.17 Design for Extensibility

Allow reasonable future evolution without overengineering.

Requirements:

- Keep stable interfaces separate from implementation details.
- Avoid unnecessarily constraining future implementations.
- Define extension points when there is a demonstrated need.
- Preserve compatibility where it is part of the contract.
- Avoid speculative plugin systems and generic frameworks.

Extensibility should come from good boundaries, not from predicting every possible future requirement.

---

## 4. Interface and Data Flow Design

### 4.1 Prefer Simple Interfaces

A good interface communicates:

- What the component does.
- What inputs it accepts.
- What outputs it produces.
- What errors it can return.
- Who owns the resources.
- What guarantees it provides.

Avoid interfaces with excessive parameters, implicit dependencies, or undocumented side effects.

### 4.2 Use Appropriate Data Formats

Prefer human-readable formats when they improve interoperability and inspection.

Examples:

- Text configuration.
- JSON.
- YAML.
- CSV.
- Line-oriented logs.
- Simple command-line arguments.

Use binary formats when they provide meaningful benefits:

- Hardware communication.
- Compact storage.
- High-throughput data transfer.
- Fixed-layout protocols.
- Memory-mapped structures.
- Performance-critical internal interfaces.

Do not force text serialization into interfaces where it is inappropriate.

### 4.3 Separate Data from Presentation

Keep core functionality independent of presentation where practical.

Examples:

- A library should not require a specific user interface.
- A command-line utility should not mix diagnostics into machine-readable output.
- A driver should not implement application-level presentation.
- A backend should not depend on a specific frontend.

Allow multiple consumers to use the same underlying functionality.

### 4.4 Prefer Explicit Contracts

Define interface contracts rather than relying on undocumented assumptions.

Document:

- Input constraints.
- Output semantics.
- Error behavior.
- Ownership.
- Thread-safety.
- Synchronization.
- Resource lifetime.
- Compatibility guarantees.

The implementation and its interface must agree.

---

## 5. Application to System Software

### 5.1 Linux Kernel Development

Apply Unix principles while respecting Linux kernel architecture and conventions.

Requirements:

- Follow existing kernel subsystem abstractions.
- Use established kernel APIs instead of inventing parallel mechanisms.
- Keep drivers focused on hardware responsibilities.
- Separate hardware-specific operations from generic subsystem behavior.
- Use device tree or firmware descriptions for hardware configuration where appropriate.
- Keep resource acquisition and release symmetric.
- Make error handling and lifetime management explicit.
- Avoid unnecessary cross-subsystem dependencies.
- Preserve established locking and synchronization contracts.

Do not introduce abstractions that duplicate existing kernel infrastructure.

A driver should integrate with the appropriate subsystem rather than exposing an entirely private interface without justification.

### 5.2 Embedded Drivers

Embedded systems often have strict resource constraints.

Apply simplicity without ignoring hardware realities.

Requirements:

- Keep register access and hardware state transitions explicit.
- Separate hardware description from operational logic.
- Avoid unnecessary dynamic allocation.
- Minimize dependencies.
- Use bounded buffers where appropriate.
- Make timing and synchronization requirements explicit.
- Handle hardware errors and timeouts.
- Keep interrupt handlers short and predictable.
- Separate interrupt context from deferred processing.
- Respect DMA, cache coherency, and memory ownership requirements.

Do not sacrifice correctness or hardware safety in pursuit of superficially smaller code.

### 5.3 Libraries and APIs

Libraries should provide reusable capabilities without imposing unnecessary application policies.

Requirements:

- Keep public APIs small and coherent.
- Hide internal implementation details.
- Define ownership and error semantics.
- Avoid global state where practical.
- Minimize mandatory dependencies.
- Make initialization and cleanup predictable.
- Preserve compatibility intentionally.

### 5.4 Command-Line Tools

Follow traditional Unix conventions when applicable.

Requirements:

- Support stdin and stdout where appropriate.
- Use stderr for diagnostics.
- Return meaningful exit codes.
- Avoid unnecessary interactive requirements.
- Support scripting and automation.
- Keep normal output predictable.
- Provide explicit options for non-default behavior.

A tool should remain useful when invoked independently or as part of a larger pipeline.

---

## 6. Common Design Anti-Patterns

Avoid the following patterns unless a concrete requirement justifies them.

### 6.1 Overengineering

- Building generic frameworks for isolated use cases.
- Adding abstraction layers without reducing coupling.
- Introducing configuration systems for fixed behavior.
- Supporting hypothetical requirements.
- Creating unnecessary extension mechanisms.

### 6.2 Monolithic Design

- Combining unrelated responsibilities.
- Making one module responsible for the entire workflow.
- Sharing internal state across unrelated components.
- Coupling presentation, policy, and mechanism.
- Requiring changes across many modules for a local feature.

### 6.3 Excessive Fragmentation

- Splitting straightforward logic into many trivial modules.
- Creating interfaces with no meaningful abstraction.
- Adding indirection that makes execution harder to follow.
- Requiring excessive navigation to understand simple behavior.

Small components are useful only when their boundaries improve comprehension or reuse.

### 6.4 Cleverness Over Clarity

- Dense expressions that obscure intent.
- Unnecessary metaprogramming.
- Deeply nested conditional logic.
- Hidden side effects.
- Unclear ownership.
- Unusual conventions without a compelling reason.

Prefer code that another engineer can understand quickly.

### 6.5 Defensive Programming Without Boundaries

- Repeatedly validating internal invariants at every call site.
- Silently recovering from programming errors.
- Adding fallback behavior that hides broken assumptions.
- Ignoring impossible states instead of identifying them.

Validate external input and protect important boundaries. Keep internal contracts explicit.

### 6.6 Premature Optimization

- Custom algorithms without performance evidence.
- Unnecessary caching.
- Complex concurrency for negligible gains.
- Duplicating logic for speculative performance.
- Trading correctness and maintainability for unmeasured improvements.

---

## 7. Agent Execution Guidelines

When implementing or modifying software, apply the following workflow.

### Step 1: Understand the Existing System

Before making architectural changes:

- Identify the component's actual responsibility.
- Inspect relevant interfaces and dependencies.
- Understand existing subsystem conventions.
- Identify resource ownership and lifecycle.
- Read the implementation paths affected by the change.
- Understand existing tests and build procedures.

Do not design a replacement architecture based on an incomplete understanding of the repository.

### Step 2: Define the Simplest Correct Design

Before coding:

- State the problem being solved.
- Identify the smallest set of required responsibilities.
- Define module boundaries.
- Identify inputs, outputs, and error conditions.
- Reuse existing infrastructure where appropriate.
- Avoid speculative functionality.

### Step 3: Implement Incrementally

- Prefer small, coherent changes.
- Keep each change focused.
- Avoid unrelated refactoring.
- Preserve existing behavior unless a change is required.
- Validate assumptions early.
- Avoid accumulating unverified changes.

### Step 4: Verify Behavior

- Build the affected components.
- Run relevant tests.
- Check error paths.
- Check resource cleanup.
- Check interface compatibility.
- Test integration with neighboring components.
- Measure performance if optimization is involved.

Do not claim correctness based solely on successful compilation.

### Step 5: Review Complexity

After implementation, ask:

- Can the design be simplified?
- Are all abstractions necessary?
- Are module responsibilities clear?
- Are there hidden dependencies?
- Is state ownership explicit?
- Are error paths understandable?
- Can existing functionality be reused?
- Did the change introduce unnecessary configuration or dependencies?

Remove unnecessary complexity before completing the task.

### Step 6: Report Concisely

The final report should focus on:

1. What changed.
2. Why the design was chosen.
3. Important interfaces or behavioral changes.
4. Verification performed.
5. Known limitations or unresolved issues.

Do not produce lengthy philosophical explanations in routine implementation reports.

---

## 8. Design Review Checklist

Use this checklist when designing new components or reviewing substantial changes.

### Responsibility

- [ ] Does each component have a coherent responsibility?
- [ ] Are unrelated responsibilities separated?
- [ ] Is the component appropriately scoped?
- [ ] Are unnecessary features excluded?

### Architecture

- [ ] Are module boundaries clear?
- [ ] Are interfaces small and explicit?
- [ ] Are dependencies minimized?
- [ ] Is policy separated from mechanism where useful?
- [ ] Can components be independently tested or replaced?

### Implementation

- [ ] Is the control flow easy to understand?
- [ ] Are names meaningful?
- [ ] Is data represented appropriately?
- [ ] Are hidden side effects avoided?
- [ ] Is resource ownership explicit?
- [ ] Are unnecessary abstractions removed?

### Reliability

- [ ] Are external inputs validated?
- [ ] Are errors handled explicitly?
- [ ] Are failure paths understandable?
- [ ] Are resources released correctly?
- [ ] Are important invariants preserved?
- [ ] Are diagnostics useful?

### Interoperability

- [ ] Are interfaces predictable?
- [ ] Can outputs be consumed by other components?
- [ ] Are unnecessary format restrictions avoided?
- [ ] Are established platform conventions followed?

### Performance

- [ ] Is performance measured where optimization matters?
- [ ] Are unnecessary allocations and copies avoided?
- [ ] Is complexity justified by actual requirements?
- [ ] Are hardware constraints respected?

### Maintainability

- [ ] Can another engineer understand the design without excessive investigation?
- [ ] Are comments explaining intent rather than repeating code?
- [ ] Are dependencies and assumptions documented?
- [ ] Is the implementation easier to maintain than the alternative?

---

## 9. Final Rules

When principles conflict, prioritize in this order:

1. Correctness and safety.
2. Clear responsibility and interfaces.
3. Simplicity and maintainability.
4. Reliability and observability.
5. Interoperability and composability.
6. Measured performance.
7. Speculative extensibility.

These priorities are guidelines, not an excuse to ignore concrete system constraints.

Remember:

- Small does not automatically mean simple.
- Generic does not automatically mean reusable.
- Abstract does not automatically mean modular.
- Defensive does not automatically mean robust.
- Fast does not automatically mean efficient to maintain.
- Flexible does not automatically mean extensible.
- Working does not automatically mean well-designed.

**The central principle: Build the simplest understandable components that solve real problems, connect them through clean interfaces, and let the complexity of the overall system emerge from their composition rather than from the complexity of individual components.**
