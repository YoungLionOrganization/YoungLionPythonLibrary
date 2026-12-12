# YoungLionPythonLibrary · architecture

Inspected [454356655c](https://github.com/YoungLionOrganization/YoungLionPythonLibrary/commit/454356655cc180209b8edcd2bf44224f20a3807b) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

Python callers enter through YoungLion exports. Data models and file helpers expose the public API while selected operations cross into the CPython native module. Wheels deliver both layers.

**Local references** — [COMPATIBILITY.md](COMPATIBILITY.md), [docs/architecture.md](docs/architecture.md), [NATIVE_BUILD.md](NATIVE_BUILD.md).

**Verification entry point** — Use the native build guide, focused pytest modules and tools/check_stub_coverage.py against an installed wheel.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Public imports

[src/YoungLion/__init__.py](src/YoungLion/__init__.py) · [src/YoungLion/DataModel](src/YoungLion/DataModel)

Existing callers rely on stable import paths even when internal types move.

### 1.1 Baseline

Import the documented DDM, File and search symbols in a clean environment.

### 1.2 Boundary case

Exercise a DDM subclass clone and compare its type and independent mutable state.

## 2. Native ownership

[src/YoungLion/_native.cpp](src/YoungLion/_native.cpp) · [tests/test_native_core.py](tests/test_native_core.py)

The extension owns CPython reference handling across the native boundary.

### 2.1 Baseline

Compare representative collection results with Python fixtures.

### 2.2 Boundary case

Repeat failed conversions and verify the interpreter remains usable without retained objects.

## 3. Wheel delivery

[tools/validate_release_bundle.py](tools/validate_release_bundle.py) · [tests/test_release_automation.py](tests/test_release_automation.py)

Wheel repair can relocate native libraries. A source checkout can mask a missing packaged file.

### 3.1 Baseline

Install a repaired wheel outside the checkout and load the extension.

### 3.2 Boundary case

Remove a required native payload in a disposable fixture and confirm validation fails.
