# RLVa Wiki

Welcome to the RLVa Wiki — a comprehensive documentation resource for **RLVa**, the extended reimplementation of the RestrainedLove API (RLV) for Second Life.

## What is RLVa?

RLVa is an extended implementation of the RLV protocol written by **Kitty Barnett** for the [Catznip viewer](https://wiki.catznip.com/). It provides all standard RLV functionality plus additional features unique to the Catznip codebase.

While the original RLV is maintained by Marine Kelley and used by viewers like RestrainedLove, Cool VL Viewer, and Kokua, RLVa is used by **Catznip, Alchemy, Black Dragon, Firestorm, Genesis, and Singularity**.

## Key Features

- **Full RLV compatibility** — All standard RLV commands work
- **Extended camera controls** — Focus, eye offset, textures, and more
- **Overlay & sphere effects** — Visual effects unique to RLVa
- **Enhanced inventory management** — Shared folders, outfit control
- **Relay system** — For collaborative restraints and roleplay devices

## Quick Start

1. [Enable RLVa in your viewer](getting-started/enabling-rlva.md)
2. Learn the [command syntax](command-reference/version-checking.md)
3. Browse the [complete command reference](command-reference/version-checking.md)

## Viewer Support

| Viewer | Implementation |
|--------|---------------|
| Catznip | RLVa (primary) |
| Firestorm | RLVa |
| Alchemy | RLVa |
| Black Dragon | RLVa |
| Genesis | RLVa |
| Singularity | RLVa |
| RestrainedLove | RLV |
| Cool VL Viewer | RLV |
| Kokua | RLV |

## Source Code Verification

!!! info "Verified Against Source"
    This wiki has been cross-referenced against two viewer codebases. Command registrations are **identical** between both — same commands, same flags, same behavior.

    | Viewer | Version | RLVa Version | Source |
    |--------|---------|-------------|--------|
    | Firestorm | 7.2.5.81383 | 2.4.2 | [GitHub](https://github.com/FirestormViewer/phoenix-firestorm) |
    | Alchemy | 7.1.9.2516-beta | 2.5.0 | [GitHub](https://github.com/AlchemyViewer/Alchemy) |

    Commands marked as **EXPERIMENTAL** (🧪) require the `RLVaExperimentalCommands` debug setting to be enabled. Other viewers or versions may differ.

## Sources

This documentation is compiled from:

- [Catznip Wiki](https://wiki.catznip.com/) — Official RLVa documentation
- [KittyBarnett/rlva-docs](https://github.com/KittyBarnett/rlva-docs) — Command specifications
- [Second Life Wiki](https://wiki.secondlife.com/) — RLV API reference
- [Rhet0rica's RLVa Protocol](https://wiki.secondlife.com/wiki/User:Rhet0rica_Resident/RLVa_Protocol) — Comprehensive command table

---

*This is a community-maintained documentation site. For official support, visit the [Catznip Discord](https://discord.gg/rxKQMG7).*
