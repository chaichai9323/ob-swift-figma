# Assets And Verification

Read this reference for asset work and before accepting any implementation.

## Assets

Export in a format and scale supported by both Figma and the project; SVG is valid when supported. Preserve transparency where required.

- Use the onboarding asset catalog in the app target. If the project keeps onboarding assets in the app's shared `Assets.xcassets`, use that catalog.
- Put page assets under `Assets.xcassets/<obModule>/<page>/`. An explicit `Focus` prefix uses `FocusOB`. Default mode uses the existing `GeneralOB` namespace and naming conventions.
- Enable `"provides-namespace": true` in the `properties` of both `<obModule>/Contents.json` and `<page>/Contents.json`. Reference each image as `<obModule>/<page>/<assetName>`, such as `FocusOB/welcome/hero`. Keep descriptive image-set names inside the namespace.
- Keep existing root assets only when genuinely shared. Do not overwrite same-named assets unless explicitly requested.
- Figma list icons are required assets; never replace them with system symbols. Preserve inherited `GeneralOBBaseCell.checkIcon` images.
- Shared onboarding assets such as the BaseCell back button use the same module namespace directly, for example `FocusOB/icon_back`. Follow [basecell.md](basecell.md) for the back button's sizes.

## Per-Page Acceptance

Each page agent verifies without `xcodebuild`:

- **Source:** verify the VC filename, class and page factory use the resolved naming rule, and check imports, localization and the one-to-one page-case/pageData mapping. Check for forbidden reload, page-local `makeSelect*`, `contentMode`, system-symbol fallback, or unrelated changes.
- **Project:** new Swift files are in the app target/source list. Verify namespace JSON and asset lookups agree with the selected prefix or default, and announcement reference-only files remain outside the target.
- **Visual:** compare the rendered page at the relevant device size with every Figma state; inspect title/subtitle stacking, safe areas, small screens, iPad behavior, long localization, tall-page scrolling, fixed continue button, disabled/selected states, touch targets, and blank assets.
- **Interaction:** exercise navigation chrome, continue-button state, links, selection restore/save, multi-select behavior, and every announcement constraint.

When relevant, additionally confirm:

- `CollectionSection` uses `GeneralOBCollectionSectionVC`, the exact `OBSleepVC` cell-hook order, and real `sectionDetail` expansion data.
- BaseCell changed only its allowed shared targets; unselected treatment is in `baseView`, selected container treatment is in `selectedBaseView`, and `GeneralOBVC.nextButton` owns the shared bottom-button style.
- `sips -g pixelWidth -g pixelHeight -g format` or equivalent reports `icon_back@2x.png` as PNG 88x88 and `icon_back@3x.png` as PNG 132x132, with correct JSON scales and `GeneralOB/icon_back` lookup.
- Option selection uses `GeneralOBData`; external list initialization uses `vc.makeSelectIndexes([])` for empty state; non-list selection uses no `makeSelect*` helper.
- Radius `99`/`999` became half-height, circular progress uses the required configuration, and privacy/terms links open both QACheck URLs.

Inspect `git status --short` and diffs before staging. A page agent commits only its assigned files. Never claim pixel-perfect fidelity without an actual render-to-Figma comparison.

## Final Gate

After all page commits are integrated or explicitly blocked, the parent performs cross-page checks and runs exactly one workspace/project scheme `xcodebuild ... build`. Do not run per-page builds.

The final response reports preflight results; BaseCell present/absent handling; parsed concurrency and batches; each page's status, attempts, commit, states, announcement compliance, changed files, page mapping, chrome, imports/localization, selection/data/cell behavior, assets, and source/project/visual/interaction evidence; conflict resolution; blockers; and the single final build result. State visual limits honestly.
