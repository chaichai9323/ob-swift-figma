# Core Workflow

Read this reference for every task.

## File Prefix — Before Task Execution

Before copying folders, reading Figma, editing Swift/project files, or dispatching agents, locate the project root and app source directory and inspect the opening settings in its working `OBFigma.md`. Prefer `<root>/OB-Task-Doc/OBFigma.md`. If it is absent, look for the legacy `OBFigma.md` in the onboarding module under the app source directory. Use the active module's legacy queue if there are several.

1. Resolve the choice in this order. Use an explicit choice in the current request, then the prefix recorded in the working `OBFigma.md`, then the choice already made for this project in the current conversation.
2. If the choice is still unknown, ask once: “这次 OB 文件使用什么前缀？不填写则沿用默认命名（例如填写 `Focus`，目录为 `FocusOB`）。” Wait for the answer before dependent work. A blank answer, selecting default, or explicitly proceeding without a prefix selects default naming.
3. Trim an explicit prefix and accept `[A-Za-z_][A-Za-z0-9_]*`. Confirm the intended value with the user if a value is invalid or the document has conflicting values and the current request supplies no choice. Track whether the choice is explicit even when its value is `General`. Set `obModule` to the explicit prefix plus `OB`, or `GeneralOB` in default mode.
4. Record the explicit choice or default mode, the resolved module, and the app source path in task context. Pass them to every page agent.

## Persist the Prefix in OBFigma.md

Use a single opening settings line, for example `OB 文件前缀: Focus`, before the first BaseCell or page heading. Read only standalone settings lines, allowing an optional Markdown list marker. The value is the prefix without the appended `OB`. Ignore template comments and settings mentioned inside page blocks. An absent or empty setting supplies no prefix.

After choosing the target module and locating or creating the working queue in preflight, the parent inserts the line for an explicit prefix before starting implementation. Reuse a matching line on retries and in new conversations. Replace the previous line when the user explicitly changes the prefix, or remove it when the user explicitly returns to default naming. Preserve the surrounding opening settings, page blocks, and status markers. Use the working project document for writes. A prefix change applies to later additions. Any migration of existing code follows the separate migration request rule below.

## Naming Map

`General` is the canonical bundled-template prefix. Resolve `General*` scaffold names, paths, code examples, and asset namespaces in routed references using the selected module. Default naming uses the template scaffold and namespace, along with `OB<Page>VC` for new page controllers. An explicit prefix uses `<Prefix>OB<Page>VC` for new controllers as described in [page-implementation.md](page-implementation.md).

When copying `assets/GeneralOB`, rename the destination folder to `<obPrefix>OB`. Recursively rename template-owned filenames and type declarations whose names start with `General`, replacing that leading prefix with `obPrefix`. Update every reference to those renamed types, including extensions, inheritance, initializers, generic types, and static/shared accesses. Preserve relative subdirectories and Swift suffixes such as `+Data` and `+VC`.

For `obPrefix = Focus`:

| Template | Destination |
|---|---|
| `GeneralOB/` | `FocusOB/` |
| `GeneralOBPage.swift`, `GeneralOBPage` | `FocusOBPage.swift`, `FocusOBPage` |
| `GeneralOBPage+Data.swift`, `GeneralOBPage+VC.swift` | `FocusOBPage+Data.swift`, `FocusOBPage+VC.swift` |
| `DataModel/GeneralOBData.swift`, `GeneralOBData` | `DataModel/FocusOBData.swift`, `FocusOBData` |
| `GeneralOBPageData`, `GeneralOBPageItem`, `GeneralOBBaseCell` | `FocusOBPageData`, `FocusOBPageItem`, `FocusOBBaseCell` |
| `GeneralOBVC`, `GeneralOBCollectionVC`, `GeneralOBCollectionSectionVC` | `FocusOBVC`, `FocusOBCollectionVC`, `FocusOBCollectionSectionVC` |
| `Common/GeneralOBCircleProgress.swift`, `GeneralOBCircleProgress` | `Common/FocusOBCircleProgress.swift`, `FocusOBCircleProgress` |
| `Common/GeneralLinkLabel.swift`, its declared `GeneralLinkTextView` | `Common/FocusLinkLabel.swift`, `FocusLinkTextView` |

Also resolve template-owned strings and resource references, such as `GeneralOB/check_select`, `GeneralOB` page identifiers, `GeneralOBData.json`, asset catalog namespaces, and project/group/source-list paths. Keep their declarations and lookups consistent. The scaffold copy preserves bundled names without the template prefix, such as `OBDemoVC` and `OBBaseViewController`. Limit the transformation to template-owned names and their references.

Keep bundled `assets/GeneralOB` unchanged; transform the copied destination only. Reuse an existing scaffold under the resolved module path. Do not copy a second `GeneralOB` alongside it. If an existing scaffold uses a different prefix and the target module is ambiguous, ask which module this task should use before copying. Renaming existing application code requires an explicit migration request. For an incomplete matching scaffold, copy and transform missing files only, preserving existing files and user changes.

## Preflight

After resolving the prefix, before reading Figma, editing Swift, or changing queue markers (substitute the naming map in every path below):

1. Resolve the engineering-project root and app source directory. In the common `Root/AppName.xcodeproj` plus `Root/AppName/` layout, the app source directory is `Root/AppName/`.
2. Ensure `<root>/OB-Task-Doc` exists. If there is no working queue, use bundled `assets/OB-Task-Doc/OBFigma.md` to create the primary queue. Keep an active legacy queue in use when the primary file is absent. Keep task documents out of `.xcodeproj`, targets, build phases, and Copy Bundle Resources. Stop if the required bundled scaffold is missing or incomplete.
3. Ensure the app source directory contains all of:
   - `GeneralOB/GeneralOBCollectionVC.swift`
   - `GeneralOB/GeneralOBPage.swift`
   - `GeneralOB/GeneralOBPage+Data.swift`
   - `GeneralOB/GeneralOBPage+VC.swift`
   - `GeneralOB/GeneralOBVC.swift`
   - `GeneralOB/DataModel`
   - `GeneralOB/Pages`
   These are minimum anchors, not the full inventory: enumerate every bundled file under `assets/GeneralOB`, apply the naming map to its relative path, and verify the destination contains every mapped file, including individual DataModel files and Common helpers.
4. If any resolved scaffold path is absent, copy bundled `assets/GeneralOB` into `<appSource>/<obModule>` using the naming map above, not beside `.xcodeproj`. Add every copied Swift file under its renamed filename/path to the primary app target's Compile Sources or the repository's generated source list. For XcodeGen or Tuist, edit the generator config and follow the repository's regeneration convention. Do not create stubs.
5. Re-run the full mapped inventory checks and verify target membership before continuing. For a custom prefix, search the copied destination and its project/source-list entries for stale template filenames/types, including `GeneralOB`, `GeneralLinkLabel`, and `GeneralLinkTextView`; inspect every match and fix template-owned leftovers. Check that renamed declarations, references, file paths, asset namespaces, and lookups agree.
6. Apply the resolved prefix setting to the working `OBFigma.md` as described above before reading Figma or dispatching pages.

## Project Fit

Inspect the project before editing:

- nearby GeneralOB pages with the same UI or interaction pattern
- `GeneralOBPage`, `pageData`, `page.vc`, `GeneralOBData`, and navigation wiring
- `GeneralOBCollectionVC`, `GeneralOBCollectionSectionVC`, `OBSleepVC`, and cell hooks when relevant
- local helpers and dependencies such as SnapKit, `cx390`, `UIColor("#...")`, `cornerRadius`, Components, OOGFontKit, and OOGMacroKits
- the workspace/project, primary scheme, app target, and project-generation source of truth
- `git status --short` and the relevant diff so unrelated user changes remain untouched and unstaged

Reuse existing architecture and conventions. This skill owns UIKit GeneralOB onboarding implementation; do not introduce SwiftUI, a parallel onboarding framework, or unrelated refactors. If a direct Figma request has no node id and the target is ambiguous, ask for the node-specific URL before implementation.

Record the chosen prefix/module, whether each preflight resource already existed or was copied, its resolved location, rename checks, and how app-target membership was verified.
