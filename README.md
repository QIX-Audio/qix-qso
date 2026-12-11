<p align="center">
  <a href="https://qix.audio"><img src="https://raw.githubusercontent.com/QIX-Audio/.github/main/assets/qix-logo.png" alt="QIX — Factory of Sound" width="120" height="120"></a>
</p>

<h1 align="center">QIX Sound Object</h1>

<p align="center">Open Sound Object format specification, cross-platform C++ reference SDK and developer tooling.</p>

> [!IMPORTANT]
> **DEVELOPMENT STATUS: UNDER PREPARATION**
>
> This repository establishes the public project structure. The technical specification and reference implementation have not yet been released.

## Development Status

| | |
|---|---|
| Status | Under preparation |
| Specification | Not yet released |
| Reference implementation | Not yet released |
| Releases | None |

There is currently nothing to install, build or download from this repository.

## Project Overview

The QIX Sound Object (QSO) is a planned open container format for portable, editable and reusable musical entities.

A Sound Object is intended to keep the parts of a musical idea together that conventional production workflows store separately: musical performance, multi-track structure, sound synthesis state, audio resources, signal processing, automation, spatial trajectories and semantic metadata.

This repository will host the QSO format specification and a cross-platform C++ reference SDK (`libqso`) with accompanying developer tools, once they are ready for publication.

## Design Objectives

- **Portability.** A Sound Object should remain usable when it moves between applications, platforms and devices.
- **Editability.** Musical structure and synthesis state should be preserved, not only rendered audio.
- **Independent implementations.** The specification should be implementable without QIX software.
- **Robustness.** Readers should be able to validate untrusted files safely and reject malformed input.
- **Minimal dependencies.** The reference SDK should be easy to embed in third-party products.

## Planned Deliverables

- QSO format specification
- libqso C++ reference SDK
- Container reader and writer
- Schema definitions
- Validation tools
- Command-line tools
- Conformance tests
- Example Sound Objects

All deliverables are planned. None of them has been released yet.

## Target Platforms

Windows, macOS and Linux on x86-64 and AArch64 (planned).

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the planned phases and the intended repository structure.

## License

Public reference implementations in this repository are intended to be released under the [Apache License, Version 2.0](LICENSE). See also [NOTICE](NOTICE).

The license applies only to material explicitly published in this repository under that license. Commercial QIX products, proprietary AI models, training datasets and internal source code are not covered. The Apache License does not grant permission to use QIX trade names or brand identifiers.

## Contributing

The project is not yet accepting code contributions, because the specification and reference implementation have not been published. Please read the organization-wide [contributing guidelines](https://github.com/QIX-Audio/.github/blob/main/CONTRIBUTING.md), [code of conduct](https://github.com/QIX-Audio/.github/blob/main/CODE_OF_CONDUCT.md), [security policy](https://github.com/QIX-Audio/.github/blob/main/SECURITY.md) and [support information](https://github.com/QIX-Audio/.github/blob/main/SUPPORT.md).

Questions and feedback on the planned direction are welcome through this repository's issue tracker.

## Related QIX Repositories

- [Universal Sound Synthesis Language](https://github.com/QIX-Audio/qix-ussl) (`qix-ussl`)
- [QIX Sound Object Player](https://github.com/QIX-Audio/qix-qso-player) (`qix-qso-player`)
- [QIX DAW Bridge](https://github.com/QIX-Audio/qix-daw-bridge) (`qix-daw-bridge`)
- [QIX USSL MCP Server](https://github.com/QIX-Audio/qix-ussl-mcp) (`qix-ussl-mcp`)
- [QIX Music AI API SDK](https://github.com/QIX-Audio/qix-api-sdk) (`qix-api-sdk`)
- [QIX Developer Examples](https://github.com/QIX-Audio/qix-examples) (`qix-examples`)
- [QIX organization profile](https://github.com/QIX-Audio)

## QIX Website

[qix.audio](https://qix.audio) — QIX — Factory of Sound
