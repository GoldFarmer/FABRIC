# FABRIC acceptance criteria

This record evaluates the current Kiro requirements, design, and implemented behavior. It replaces the stale reference to a non-existent external “Section 11” checklist.

## Outcome

**Release candidate — package built; Wardrobe and Virtual Atelier changes tested in game.** The
release package itself and the configuration without WEAVE have not been tested in game. WEAVE
JSON synchronization has no public completion event, so FABRIC cannot immediately reconcile cache
state after that external operation; exact Inventory IDs may also differ after sync.

| Area | Acceptance criterion | Result | Evidence |
| --- | --- | --- | --- |
| Association identity | Wardrobe and catalog cards use `TweakDBID` record identity; Backpack and stash use complete `ItemID` identity. | Partial | Wardrobe and Virtual Atelier marker and tooltip behavior were confirmed in-game with WEAVE; the revised behavior without WEAVE and exact Inventory matching after WEAVE sync have not been retested. |
| Cache correctness | Full rebuilds produce exact-item and record-level associations, reject invalid identities, validate each rebuilt outfit against both indexes, and retry once on inconsistency. | Pass | `FabricService` coordinates `FabricOutfitReader` and `FabricUsageIndex` through full rebuilds only; normal game testing completed successfully. |
| Lifecycle refresh | The cache performs a full rebuild after player attachment and after confirmed Wardrobe save or delete actions. | Pass | In-game testing confirmed accurate counts following save/delete confirmation and popup closure. |
| Wardrobe indicators | Associated Wardrobe cards show a marker and unused or unbound cards do not retain a prior marker. | Pass | Card refresh clears persistent virtualized-widget state before an absent item can be displayed. |
| Backpack and stash indicators | Associated owned inventory cards show a marker using exact item identity. | Pass | In-game Backpack and stash validation completed. |
| Virtual Atelier indicators | Catalog cards show a marker when their record is associated with a saved outfit. | Pass | In-game Virtual Atelier validation completed after record-level lookup was introduced. |
| Tooltip augmentation | Existing item tooltips retain their native content and include an `Outfits:` section for associated items; unsupported payloads hide any prior FABRIC section. | Pass | Wardrobe, inventory, and Virtual Atelier tooltip behavior validated in-game; reused tooltip state is reset safely. |
| Marker presentation | Marker icon, color, and corner are configurable through Mod Settings when available and fall back to shipped defaults otherwise. | Pass | In-game Mod Settings changes validated; guarded fallback path statically audited. |
| Required dependency handling | Missing Equipment-EX leaves FABRIC in a safe empty state and displays a one-time in-game explanation. | Pass | Guarded fallback and notification path statically audited against the Equipment-EX integration. |
| Optional dependency handling | Missing Mod Settings or WEAVE does not prevent FABRIC from loading. | Pass | All optional integration references are guarded; FABRIC has no runtime dependency on WEAVE implementation files. |
| WEAVE synchronization | A WEAVE JSON synchronization is reflected immediately. | Documented limitation | WEAVE exposes no public post-sync event. FABRIC reflects the change at the next supported rebuild boundary; see [WEAVE sync limitations](weave-sync-limitations.md). |
| Performance guardrails | Card rendering uses cached constant-time lookups and does not scan outfits, poll, or rebuild during rendering. | Pass | Structural audit of the card and tooltip paths completed; manual FPS profiling was intentionally excluded from the release scope. |
| Logging and diagnostics | Runtime diagnostics are routed through `FabricLog` and preserve useful error context in debug builds without adding a release dependency. | Pass | Debug defaults to TRACE through ERROR and uses the `FTLog` backend; Release uses a generated no-op backend with no native logging calls and compiles without `Logs.reds`. |
| Package verification | Debug and Release archives contain the required FABRIC service, build profile, and selected logging backend. | Pass | `tools\package.ps1` extracts each archive, verifies the generated files, and rejects a release archive containing native logging calls. |
| Documentation and disclosure | Shipped and publication-facing materials document dependencies, known WEAVE limitations, licensing, development assistance, and the canonical source. | Pass | The shipped README, Nexus listing, and standalone Nexus description point to the canonical GitHub repository; implementation behavior is recorded in this acceptance document and the smoke-test checklist. |

## Release boundary

This acceptance pass covers behavior, compatibility, packaging, deployment, and the completed
in-game release test. A future release requires a new package, deployment, and smoke-test record
for the changed build.
