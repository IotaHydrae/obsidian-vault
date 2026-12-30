---
description: Engineering standards for writing and maintaining Python
  code, scripts, test tools, and automation in software and
  embedded/Linux projects.
name: developer-python
---

# Python Engineering Standards

## 1. Purpose

Write Python that is correct, readable, maintainable, testable, and
proportionate to the problem.

A script is not disposable merely because it is short or used only by
developers. Test tools, flashing utilities, serial helpers, build
scripts, and CI automation are part of the project and must be
understandable by the next person who maintains them.

Passing once is not the definition of done. Code must also have clear
responsibilities, predictable behavior, useful failure modes, and an
appropriate level of testing.

## 2. Core Principles

Apply these principles in order:

1.  **Clarity over cleverness.** Prefer straightforward control flow and
    explicit names over compact expressions, clever tricks, or
    unnecessary metaprogramming.
2.  **Design before implementation.** Identify responsibilities, inputs,
    outputs, state, and failure modes before adding substantial code.
3.  **One clear responsibility.** Each function, class, and module
    should have a coherent purpose.
4.  **Explicit over implicit.** Pass dependencies and configuration
    explicitly. Avoid hidden state, ambient context, and surprising side
    effects.
5.  **Consistency over novelty.** Follow the conventions already
    established by the repository unless there is a concrete reason to
    change them.
6.  **Simple, not simplistic.** Use the smallest design that handles the
    real requirements. Do not introduce abstractions without a
    demonstrated need.
7.  **Maintainability is a deliverable.** Do not stop when the happy
    path works.

## 3. Understand the Existing Project First

Before creating or substantially modifying Python code:

-   Inspect the repository structure and relevant existing modules.
-   Read nearby scripts and tests to understand local conventions.
-   Check `pyproject.toml`, dependency files, formatter/linter
    configuration, and supported Python versions.
-   Reuse existing utilities and abstractions when they are appropriate.
-   Identify how the script is invoked, where it runs, and who consumes
    its output.
-   Do not introduce a second implementation of functionality that
    already exists.

Do not assume that a standalone script should become a package, or that
an existing package should be bypassed with a new one-off script.

When repository conventions conflict with this guide, preserve the
repository convention unless it is demonstrably harmful. Explain
material deviations.

## 4. Design Before Coding

For non-trivial work, briefly establish:

-   **Responsibility:** What does this program or module own?
-   **Inputs:** CLI arguments, configuration, files, devices,
    environment, or network endpoints.
-   **Outputs:** Return values, files, logs, exit codes, or external
    side effects.
-   **State:** What state exists, who owns it, and how long it lives?
-   **Failures:** Which operations can fail, how are failures
    represented, and can they be retried?
-   **Boundaries:** Which parts contain business logic, and which parts
    interact with the operating system or hardware?

Use this design to decide module and function boundaries before
implementation. Do not write a large monolithic file and attempt to
reorganize it only after it becomes difficult to understand.

For a small, genuinely simple script, a short design is enough. Do not
create design documents for their own sake.

## 5. Functions and Classes

### Functions

-   Give each function one coherent responsibility.
-   Use descriptive verbs and domain-specific names.
-   Keep functions short enough that their purpose and control flow are
    easy to follow.
-   Prefer explicit parameters and return values over global state.
-   Avoid long parameter lists; introduce a small configuration or
    result object when it materially improves clarity.
-   Avoid boolean flags that make one function perform several unrelated
    behaviors.
-   Keep I/O and side effects visible in the function name or interface.
-   Return meaningful values. Do not print from low-level functions
    unless printing is their explicit responsibility.
-   Avoid deeply nested conditionals; use guard clauses where they
    improve readability.
-   Do not split code into many tiny functions when doing so obscures
    rather than clarifies the flow.

### Classes

Use a class when it represents a meaningful object with identity, state,
lifecycle, or a cohesive set of operations.

Do not create a class merely to group unrelated functions or to imitate
patterns from other languages. A module with functions is often the
better design for stateless utilities.

Use `dataclass` for simple structured data when appropriate. Do not turn
every dictionary into a class automatically.

### Function size and complexity

There is no universal line limit. Treat long functions, many branches,
multiple levels of nesting, and mixed I/O/business logic as review
signals. Refactor when doing so makes responsibilities or control flow
clearer---not to satisfy an arbitrary number.

## 6. Modules and Project Structure

-   Group code by responsibility, not by arbitrary line count.
-   Keep hardware/OS interaction separate from test logic and result
    evaluation when the complexity warrants it.
-   Avoid both extremes: one giant file and a package fragmented into
    many trivial files.
-   Keep module dependencies understandable and preferably
    one-directional.
-   Avoid circular imports and import-time work.
-   Do not open devices, connect to hosts, parse arguments, or start
    tests merely because a module was imported.
-   Put executable entry-point behavior behind
    `if __name__ == "__main__":`.
-   Keep public interfaces small and intentional.
-   Add `__init__.py` and package structure only when useful for the
    project.

A possible structure for a growing hardware test tool:

``` text
hardware_test/
    __init__.py
    __main__.py
    cli.py          # argument parsing and command dispatch
    config.py       # configuration loading and validation
    device.py       # device connection and lifecycle
    runner.py       # test orchestration
    results.py      # result models and serialization
    tests/
        test_results.py
        test_runner.py
```

This is an example, not a mandatory template. A 60-line script does not
need this structure.

## 7. Naming, Formatting, and Comments

-   Follow PEP 8 and the repository's established naming conventions.
-   Use `snake_case` for functions, variables, and modules; `PascalCase`
    for classes; and `UPPER_SNAKE_CASE` for constants.
-   Choose names that communicate meaning and units. Prefer
    `timeout_seconds` over `timeout` when ambiguity is possible.
-   Avoid vague names such as `data`, `info`, `obj`, `do_work`, or
    `handle` when a domain-specific name is available.
-   Use consistent formatting; do not manually align code in ways that
    create noisy diffs.
-   Write comments to explain intent, constraints, non-obvious
    decisions, or hardware quirks---not to narrate each line.
-   Keep comments accurate when code changes. Delete obsolete comments.
-   Do not add large explanatory comment blocks that restate the
    implementation or compensate for unclear code.

Readable code should explain the normal path through its structure and
names. Comments are supplementary, not a substitute for design.

## 8. Types and Data Structures

-   Add type annotations to public functions, important internal
    interfaces, and non-obvious data structures.
-   Prefer concrete types over `Any`. Use `Any` only at genuine dynamic
    boundaries and contain it there.
-   Use `Protocol` or abstract interfaces only when multiple
    implementations or a real substitution boundary justify them.
-   Use `TypedDict`, dataclasses, enums, or named tuples when they make
    data shape and meaning clearer.
-   Avoid passing loosely structured dictionaries through many layers.
-   Do not add elaborate generic type machinery to simple scripts.
-   Validate untrusted or external data at the boundary rather than
    assuming its shape.
-   Keep units explicit in names or types where mistakes would matter.

Type annotations should clarify contracts. They are not decoration and
should not become a second, more complicated implementation of the
program.

## 9. Configuration and CLI Design

-   Keep configuration separate from operational logic.
-   Define defaults in one clear place.
-   Validate configuration once, near the input boundary, and report
    actionable errors.
-   Do not scatter hard-coded ports, paths, timeouts, baud rates, or
    retry counts throughout the code.
-   Prefer command-line arguments for values users reasonably need to
    change.
-   Use environment variables only when they fit the deployment model;
    document them.
-   Use `argparse` for ordinary command-line tools unless the repository
    already uses another CLI framework.
-   Provide useful `--help` text, sensible exit codes, and clear error
    messages.
-   Do not build a complex configuration framework for a handful of
    stable options.

Avoid hidden fallback behavior. If a default can select the wrong
physical device or cause destructive operations, require explicit user
input.

## 10. Errors, Exceptions, and Resource Lifecycles

-   Catch only exceptions that can be handled meaningfully at that
    level.
-   Never use a bare `except:` for routine control flow.
-   Do not silently swallow exceptions.
-   Preserve diagnostic context when translating an exception; use
    exception chaining with `raise ... from exc` where appropriate.
-   Distinguish operational errors (device missing, timeout, permission
    denied) from a test assertion failure.
-   Do not report every failure as a generic `False`.
-   Let unexpected programming errors surface rather than disguising
    them as ordinary test failures.
-   Use context managers (`with`) for files, serial ports, locks, and
    other resources when supported.
-   Make cleanup behavior explicit, including on exceptions and
    cancellation.
-   Do not rely on garbage collection or process exit to release
    hardware resources.
-   Retry only operations that are safe to retry. Bound retries and use
    an explicit timeout or deadline.
-   Include the operation and relevant resource in error messages, but
    avoid dumping secrets or excessive raw data.

For hardware tools, distinguish at least these outcomes where relevant:

-   Test assertion failed: the device responded, but behavior did not
    meet the expectation.
-   Transport failure: serial, USB, SSH, or network communication
    failed.
-   Setup failure: prerequisites, permissions, firmware, or
    configuration were invalid.
-   Timeout: an expected event did not occur before the deadline.
-   Internal error: an unexpected software defect occurred.

Do not collapse these categories into one PASS/FAIL boolean if
downstream automation needs to act differently.

## 11. Logging and Output

-   Use the `logging` module for reusable tools and non-trivial
    automation.
-   Configure logging at the application entry point, not when importing
    a library module.
-   Use appropriate levels: `debug` for diagnostics, `info` for normal
    progress, `warning` for recoverable problems, and `error` for failed
    operations.
-   Keep machine-readable output (JSON, JUnit XML, etc.) separate from
    human-readable logs.
-   Send diagnostics to stderr when stdout is intended for piping or
    machine-readable output.
-   Do not use `print()` as a substitute for structured logging
    throughout a growing application.
-   Avoid logging the same exception at every layer.
-   Make logs concise, contextual, and useful for reproducing failures.

## 12. Hardware and Test Automation

Hardware scripts need stronger lifecycle and failure handling than
ordinary local scripts.

-   Make device selection explicit and verify the selected device before
    destructive actions.
-   Use bounded waits and deadlines instead of arbitrary fixed sleeps
    where possible.
-   Poll for observable state transitions when the interface provides
    them.
-   Account for disconnects, partial reads/writes, stale data, device
    re-enumeration, and interrupted operations.
-   Separate transport mechanics from test-case expectations.
-   Make each test report what was expected, what was observed, and why
    it failed.
-   Ensure cleanup runs after both success and failure.
-   Avoid assuming that a command was accepted merely because it was
    written to a serial port or socket.
-   Make destructive operations---flashing, erasing, resetting, power
    cycling---explicit and guarded.
-   Ensure PASS means the complete acceptance condition was met, not
    merely that a process exited with code zero.
-   Keep test results deterministic and suitable for CI or another agent
    to consume.

A useful pattern is to separate device transport, test orchestration,
assertions, and result reporting. Use that separation when the project
has enough complexity to benefit from it.

## 13. Dependencies and Portability

-   Prefer the Python standard library when it is sufficient.
-   Reuse dependencies already present in the project.
-   Add a third-party dependency only when its value justifies
    installation, maintenance, and compatibility costs.
-   Do not introduce a framework to solve a problem that a small
    standard-library implementation handles clearly.
-   Check the supported Python version before using newer language or
    library features.
-   Avoid platform-specific assumptions unless the tool is explicitly
    platform-specific.
-   Make external executable requirements explicit and check them with
    actionable errors.
-   Do not shell out when a safe, suitable Python API exists; when
    subprocesses are needed, use argument lists rather than interpolated
    shell commands.
-   Set subprocess timeouts, check return codes, and capture output
    intentionally.
-   Never use `shell=True` with untrusted or externally supplied input.

## 14. Testing and Verification

Choose tests based on risk and behavior, not on a desire to maximize
test count.

-   Unit-test pure logic without requiring physical hardware.
-   Mock or fake hardware boundaries for ordinary automated tests.
-   Keep hardware-in-the-loop tests separate and clearly marked.
-   Test success paths, expected failures, timeouts, malformed input,
    and cleanup behavior.
-   Avoid tests that pass only because of arbitrary timing or the
    developer's machine state.
-   Make tests independent and repeatable.
-   Do not weaken or delete meaningful tests merely to make a change
    pass.
-   Run the repository's existing test and quality checks after changes.
-   Report exactly what was run and what was not run; never imply
    hardware validation occurred when only mocks were used.

## 15. Tooling

Use the project's configured tools first. For a new or unconfigured
Python project, a lightweight baseline is:

-   **Ruff:** linting and formatting.
-   **Pyright** or **Mypy:** static type checking when type checking
    provides value.
-   **Pytest:** automated tests.
-   **Coverage.py:** coverage measurement when coverage information is
    useful.

Do not add every tool automatically. Keep configuration small,
consistent, and checked into the repository when appropriate.

A typical Ruff invocation:

``` bash
ruff check .
ruff format --check .
```

A typical test invocation:

``` bash
python -m pytest
```

Run type checking using the command and configuration selected by the
project. Fix meaningful findings; do not silence rules broadly or add
blanket ignores to obtain a clean report.

## 16. Anti-Patterns to Avoid

Do not:

-   Put CLI parsing, device I/O, test logic, reporting, and cleanup into
    one large function.
-   Add features by repeatedly appending branches to an already
    overloaded module.
-   Use global mutable state to connect unrelated functions.
-   Pass unstructured dictionaries everywhere when a stable data model
    is clearer.
-   Catch `Exception` at every layer and return `False`.
-   Use `except: pass`, unexplained magic numbers, or arbitrary sleeps
    as synchronization.
-   Duplicate existing helpers or create parallel configuration sources.
-   Add classes, factories, registries, plugins, or dependency-injection
    frameworks without a real need.
-   Write one-line compressed code that makes control flow harder to
    inspect.
-   Add comments that repeat the code or long comments that obscure a
    simple implementation.
-   Add speculative compatibility layers for environments that are not
    requirements.
-   Claim tests passed when they were not run, or claim hardware
    behavior was verified without hardware evidence.

## 17. Required Self-Review Before Delivery

Before declaring Python work complete, review the change as a
maintainer---not merely as its author.

### Design and readability

-   [ ] Are responsibilities and module boundaries clear?
-   [ ] Can a reader follow the main execution path without tracing many
    layers?
-   [ ] Are names, interfaces, and data structures meaningful and
    consistent?
-   [ ] Is any function doing unrelated work or carrying too much state?
-   [ ] Is the abstraction level appropriate to the actual complexity?

### Correctness and robustness

-   [ ] Are inputs and configuration validated at the boundary?
-   [ ] Are exceptions specific, visible, and actionable?
-   [ ] Are resources released on success and failure?
-   [ ] Are timeouts, retries, and external side effects bounded?
-   [ ] Are hardware and transport failures distinguishable from test
    failures?

### Verification

-   [ ] Have relevant tests and repository checks been run?
-   [ ] Are new failure paths tested where practical?
-   [ ] Are formatting, lint, and type checks consistent with project
    policy?
-   [ ] Does the report accurately state what was and was not verified?

### Scope

-   [ ] Were unnecessary dependencies and abstractions avoided?
-   [ ] Were unrelated files and existing conventions left untouched?
-   [ ] Is documentation limited to information a maintainer actually
    needs?

If a check is not applicable, do not manufacture work to satisfy it. If
a check cannot be performed, state the limitation clearly.

## 18. Completion Standard

A Python change is complete only when:

1.  It meets the requested behavior.
2.  Its structure and interfaces are understandable.
3.  Its errors and side effects are handled deliberately.
4.  It follows the repository's conventions and appropriate quality
    checks.
5.  Relevant tests have been run, or unperformed verification is
    explicitly disclosed.
6.  The implementation is no more complex than the requirements justify.

When choosing between a shorter implementation and a clearer one, prefer
clarity unless the additional structure has no meaningful benefit.

**The goal is not to make every script look like a large application.
The goal is to make every script as simple as possible, but no simpler
than its responsibilities allow.**
