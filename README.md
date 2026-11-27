# NMS Versions

Windows build-to-version mappings for No Man’s Sky, starting with Forsaken 7.10.

## Public endpoints

| File | Contents |
|---|---|
| [nms-versions.json](https://witchmonster.github.io/NMS-Versions/nms-versions.json) | Windows EXE build-to-version mappings |
| [ewa-nms-compatibility.json](https://witchmonster.github.io/NMS-Versions/ewa-compatibility/183877/ewa-nms-compatibility.json) | Reviewed assessments for exact game builds and admitted baselines |

## Sources

- **Version mappings:** [GOG’s public Windows build metadata](https://content-system.gog.com/products/1446213994/os/windows/builds?generation=2).
- **Release notes:** [Hello Games](https://www.nomanssky.com/release-log/).

For example, `7.13_Forsaken_184271` identifies version **7.13**, update **Forsaken** and inferred EXE build **184271**. This does not establish identical binaries across stores.

## Catalog contract

The schema 2 catalog preserves two-component versions in `builds[]`. Three-component versions use the optional `exactBuilds` object, keyed by the full executable build string. Each row carries the original `version`, `family` and `gogPublishedAt`, plus `notesUrl` when a retained source establishes it.

The catalog owner adds a complete, human-curated `displayName` to known builds in either collection. For example, build `186923` has display name **Holiday Expeditions 7.15.1**, version `7.15.1` and GOG family `HolidayExpeditions2026`. Consumers display the name as supplied. A newly discovered build may lack a curated name, in which case the app can show its executable build number. A display name has no effect on build identity or compatibility.

## Maintenance

- The foreground collector creates a private Windows mapping proposal and preserves historical entries and curated display names by exact executable build. To collect against the current catalog, run `python -B collect.py --output target/proposals/nms-versions-proposal.json`. Keep the printed local history input and proposal digests with the evidence for CTO. The history digest covers the working-file bytes and can differ from the public Git blob when line endings differ. A publication decision uses the exact public Git predecessor. Foreground collection supplies no Steam verdict or authority to replace the public catalog.
- On the ordinary Jenkins path, a positively classified official PC patch within the published release family can publish only with a verified compatible verdict for the exact Steam build and a clean scoped public diff. Named releases, ambiguous or missing evidence and catalog-only changes stay as proposals for the user's decision. The collectors leave new builds unlabeled until the catalog owner adds an approved display name.
- The scanner generates assessments for exact game identities and admitted app baselines. Engineering resolves scanner, coverage and publication failures. The release reviewer independently verifies the reviewed source, recorded result and actual delivery.
- Unavailable or incomplete game files remain pending for later scheduled runs. Unchanged results preserve the public files and create no unnecessary assessment, commit or push.
- The maintained publisher verifies both actual Pages JSON endpoints after pushing. Authentication may require an explicit Pages build; a successful push alone does not prove public delivery.

## Limits

Windows only. Unknown builds remain unmapped. Version identity alone does not establish compatibility.
