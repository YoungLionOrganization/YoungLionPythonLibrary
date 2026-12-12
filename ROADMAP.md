# YoungLionPythonLibrary · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Freeze the public import and subclass matrix. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Move only measured hot paths behind the native API and synchronize stubs. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Qualify repaired wheels in isolated interpreters. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `454356655c`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Public imports — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Import the documented DDM, File and search symbols in a clean environment. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Exercise a DDM subclass clone and compare its type and independent mutable state. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Native ownership — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Compare representative collection results with Python fixtures. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Repeat failed conversions and verify the interpreter remains usable without retained objects. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Wheel delivery — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Install a repaired wheel outside the checkout and load the extension. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Remove a required native payload in a disposable fixture and confirm validation fails. [Evidence criteria](ARCHITECTURE.md#L53-L55)
