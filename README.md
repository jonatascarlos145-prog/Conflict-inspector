# Conflict Inspector

Minecraft 1.20.1 · Forge · Java 17  
Mod ID: `conflictinspector` · Source release: 0.2.0

Conflict Inspector is a passive diagnostic tool. It observes gameplay/entity events and performs read-only metadata inspection of mod JARs. It does not repair, disable, replace, or change other mods or entity behavior.

## 0.2.0 improvements

- Resolve player UUIDs using the authenticated GameProfile UUID when an entity UUID is the all-zero sentinel; raw and resolved values plus provenance are retained.
- Separate command diagnostics from player activity records.
- Coalesce repeated command and target-change observations into counts over a short time window to reduce log volume without losing frequency.
- Bound the event writer queue and aggregation buffer; report dropped records in the audit summary.
- Capture stack-frame evidence and probable ModLauncher caller metadata for target changes. Candidate attribution is evidence for investigation, not proof that a mod caused the behavior.
- Preserve observational-only behavior.

## Source

The complete Gradle project for version 0.2.0 is available in [ConflictInspector-0.2.0-source.tar.gz](./ConflictInspector-0.2.0-source.tar.gz). The archive contains source code, not an installable mod JAR.

## Build

GitHub Actions builds with Java 17/Gradle, checks that `pack.mcmeta` is present in the output JAR, and publishes the JAR as a workflow artifact when the build succeeds.

## Validation status

The CI pipeline for the previous 0.1.0 project succeeded. Version 0.2.0 must pass its own CI build before its JAR is considered ready. No in-game validation has been performed yet. Test on a backup copy of the modpack/world first.

## Scope and limitations

The mod observes events exposed through Forge and an instrumented vanilla `Mob#setTarget` path. Custom NPC frameworks may require dedicated adapters. Stack traces may not identify every caller, especially when mods dispatch behavior asynchronously or through indirect event systems. Static JAR metadata, duplicate class candidates, and candidate caller frames are diagnostic clues, not proof of a runtime conflict.
