# Bijin Continuity

**Keep Bijin faces when equipment or AI plugins win the same actor.**

AI-generated source and documentation for Skyrim Special Edition.

Bijin Continuity starts with the winning NPC, then restores Bijin’s face and body dimensions together. It covers face morph, face parts, distant model, hair color, head parts, head texture, height, texture lighting, tint layers and weight. It preserves equipment, spells, factions, scripts and AI. Only actors present in the enabled `Bijin AIO.esp` are considered.

A later supported mod must win the actor. Every selected field in each competing record must match either Bijin or the pre-Bijin baseline. If any field represents a third look, the patcher leaves the entire face alone. It similarly skips unknown actor overrides, changed race, sex or skin, templates and deletions. Matching FaceGen meshes and tints still need to win file conflicts; the patcher does not create, identify or reorder them. Alternate Bijin packages with different ESP names need a separate review.

The appearance field selection draws on [Face Fixer](https://github.com/Synthesis-Collective/facefixer) by JD Smith. Its [MIT notice](THIRD-PARTY-NOTICES.md) is included. The original mods supply all records, meshes and textures.

## Supported mods

[Supported mods, plugin names and author files](SUPPORTED-MODS.md)

Reference versions identify the linked author files. Other versions with the same plugin names still undergo the same record checks.

## Install and check

1. Install the source mods with their author-listed dependencies and follow their asset and plugin ordering instructions. Install the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) and [Synthesis](https://github.com/Mutagen-Modding/Synthesis/releases).
2. In Synthesis select Skyrim Special Edition and add this repository as a Git patcher, or open its local solution. Select `BijinContinuity/BijinContinuity.csproj`. Use the pinned project dependencies (Mutagen Skyrim 0.53.1 and Synthesis 0.35.5). Run once after your source plugins so their overrides are visible. Keep any existing author compatibility patches in place.
3. Generate into a separate output. The standalone plugin is ESL-flagged and adds no new FormIDs. Shared output groups retain their own format. Check the patch log and inspect the face fields and unchanged gameplay data in xEdit. Visit affected NPCs and check their face color, neck seams and hair. A zero-change run is a valid result.

To build the source separately run `dotnet build BijinContinuity.sln -c Release`. The code targets the Skyrim Special Edition record format. Compilation and record comparisons cannot establish appearance, quest or AI behavior in game. Keep a backup of your last generated output before replacing it.

## Verification

Offline Release compilation and a read-only check using overlapping actors in Bijin AIO and AI Overhaul produced one in-memory override in the selected source pair. Empty inputs, a changed winner and an unknown intervening NPC editor were also checked. The comparison used a reduced plugin order and wrote no game files. Behavior in a full load order and in-game appearance remain to be tested.

## Contributors

- [ShadowPandah](https://github.com/ShadowPandah) chose the compatibility goals and maintains this project.
- [OpenAI Codex](https://github.com/codex) contributed the AI-generated implementation, documentation and checks.

The linked mods and upstream tools belong to their respective authors.
