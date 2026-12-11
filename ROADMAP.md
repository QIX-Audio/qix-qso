# Roadmap — QIX Sound Object

**Development status: under preparation.** This roadmap describes intentions, not commitments or release dates. It will be updated as work is published.

## Phase 0 — Public project structure (current)

- [x] Public repository with documentation placeholders
- [x] License and notice files
- [ ] Publication of the first technical documents

## Planned deliverables

- [ ] QSO format specification
- [ ] libqso C++ reference SDK
- [ ] Container reader and writer
- [ ] Schema definitions
- [ ] Validation tools
- [ ] Command-line tools
- [ ] Conformance tests
- [ ] Example Sound Objects

## Phases after Phase 0

1. **Specification and design documents.** Publish the design for public review.
2. **Reference implementation.** Publish an initial reference implementation with tests.
3. **Continuous integration.** Add build and test workflows together with buildable code.
4. **Initial release.** Tag the first release once the material is complete and reviewed.

## Planned repository structure

The following structure describes the **intended future layout** of this repository. None of these directories exist yet.

```text
qix-qso/
├── specification/
├── schemas/
├── include/
│   └── qso/
├── src/
│   ├── container/
│   ├── model/
│   ├── serialization/
│   ├── validation/
│   └── integrity/
├── tools/
│   ├── qso-inspect/
│   ├── qso-validate/
│   ├── qso-extract/
│   ├── qso-pack/
│   └── qso-convert/
├── examples/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── conformance/
│   ├── malformed/
│   └── fuzz/
└── .github/
    └── workflows/
```

| Path | Planned purpose |
|---|---|
| `specification/` | QSO format specification documents |
| `schemas/` | Machine-readable schema definitions |
| `include/qso/` | Public C++ headers of the `libqso` reference SDK |
| `src/container/` | Container reader and writer |
| `src/model/` | In-memory Sound Object model |
| `src/serialization/` | Serialization and deserialization |
| `src/validation/` | Structural and semantic validation |
| `src/integrity/` | Integrity checks for container contents |
| `tools/` | Command-line tools: inspect, validate, extract, pack and convert |
| `examples/` | Example Sound Objects and SDK usage examples |
| `tests/` | Unit, integration, conformance, malformed-input and fuzz tests |
| `.github/workflows/` | Continuous integration, added together with buildable code |

## Planned target architecture

| Aspect | Target |
|---|---|
| Language | C++20 |
| Build system | CMake |
| Operating systems | Windows, macOS, Linux |
| CPU architectures | x86-64, AArch64 |
| Dependencies | Minimal external dependencies |

This is the planned architecture. The SDK has not been implemented in this repository and no part of it has been released.
