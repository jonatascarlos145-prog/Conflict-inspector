# Conflict Inspector

**Minecraft 1.20.1 · Forge 47.x · Java 17**  
**Mod ID:** `conflictinspector`

Conflict Inspector is a passive diagnostic mod. Its 0.3.0 development branch expands generic coverage across Forge mods without requiring a per-mod compatibility list.

## Compatibility improvements in 0.3.0
- Enumerates all mods Forge reports as loaded.
- Audits top-level mod JARs and bounded nested JARs.
- Reads common mod metadata, declared dependencies, manifests, and Mixin configuration files.
- Reports duplicate class entries as candidates, not confirmed conflicts.
- Observes custom event classes posted through Forge's shared EventBus and coalesces repeated observations.
- Retains gameplay, player, entity, and target-change diagnostics.

## Important scope
“Universal” here means **mod-agnostic within the supported Forge 1.20.1 runtime** for the shared APIs and archive structures described above. It is not a guarantee for every mod, loader, Minecraft version, private event bus, custom callback system, asynchronous operation, direct bytecode modification, or internal state that Forge does not expose. Some systems may still need dedicated adapters.

The mod is observational only. It does not repair, disable, replace, or change other mods or entity behavior. Duplicate classes and candidate stack frames are investigation leads, not proof of causation.

## Build and validation
GitHub Actions applies the 0.3.0 source patch to the 0.2.0 source project, builds with Java 17 and Gradle 8.8, and checks that `pack.mcmeta` is included in the JAR. The generated JAR and patched source are published as workflow artifacts after a successful build.

No in-game validation on a large modpack has been completed yet. Treat this as a development build and test it first on a backup instance/world.
