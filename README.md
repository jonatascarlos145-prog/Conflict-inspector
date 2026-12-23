# Conflict Inspector

Minecraft 1.20.1 · Forge · Java 17  
Mod ID: `conflictinspector` · Source release: 0.1.0

Conflict Inspector is a passive diagnostic prototype. It records observable gameplay/entity events and performs read-only metadata inspection of mod JARs. It is designed not to repair, disable, replace, or modify other mods.

## Source

The complete Gradle project for version 0.1.0 is available in [ConflictInspector-0.1.0-source.tar.gz](./ConflictInspector-0.1.0-source.tar.gz). Extract the archive to inspect the Java sources, Forge metadata, Gradle build files, and detailed README.

## Build

GitHub Actions extracts the source archive, builds with Java 17/Gradle, and publishes the resulting JAR as a workflow artifact when the build succeeds.

## Important status

The source project has not yet been fully compiled or tested in Minecraft. The CI build is the next verification step. Do not install the source archive as a mod; only use a JAR produced by a successful build, and test it on a backup copy of the modpack/world first.

## Scope and limitations

This release records only information exposed through Forge events and the instrumented vanilla Mob#setTarget path. Custom NPC frameworks may require dedicated adapters. Static JAR metadata and duplicate class candidates are diagnostic clues, not proof of a runtime conflict.
