# Upstream merge report

## Source and ancestry

- Upstream repository: `Rafael-Ikaros/Component_Manager`
- Upstream target: `master` at `9ddc18b6613e05413b28bc9f6fbea32440fe0328` (the uploaded `Component_Manager-upstream.zip` matches this commit)
- Fork source: `BH2VSQ/Component_Manager` at `4f1f5cea44dcae8f2961a82344e39ab5e4a98dcc` (Rev.6.8)
- Common ancestor: `87e58e0a573eed4a3ed1460864857bfd280ee2f5`
- Divergence before merge: fork 52 commits ahead; upstream 29 commits ahead; 32 file paths changed on both sides.

## Merged content

1. Started from the Rev.6.8 working source and incorporated upstream changes that did not overlap with local changes, plus upstream-only source/resource/test files that are independent of the typed-inventory routes.
2. Integrated the upstream appearance subsystem: `AppearancePreferenceStore`, system/light/dark mode, teal/blue/sand accent palette, theme composition locals, `MainActivity` application, bilingual resources, and appearance preference/theme tests. Added Appearance, Theme, and Accent as a nested settings route while keeping the local Quote Pricing settings page.
3. Restored Android `applicationId` to `com.componentvault.android`; `namespace` remains unchanged. Updated Release package verification, release APK asset name (`component-vault-android-release.apk`), update parser/downloader, issue URL, README links, and active release documentation to `Rafael-Ikaros/Component_Manager`.
4. Preserved the local version line (`versionCode=35`, `versionName=0.8.0`) and the existing signing configuration; release workflow still requires signing secrets and verifies the APK signature.
5. Added upstream appearance mode and accent preferences to the existing Settings route, and merged language-aware sync summaries plus the upstream sync connection regression tests.

## Deliberate compatibility decisions

- Kept local typed inventory and warehouse-tree implementations for `InventoryRepository`, `InventorySyncService`, `InventoryUiState`, `InventoryStateProjector`, `InventoryViewModel`, inventory forms, import/backup screens, app shell, and route composition. These contain the local filament/parts inventory, category/package leaf routing, typed movements/low-stock data, `.pack` backup/restore and associated migration semantics.
- Kept local RFID, spool inventory, quote calculator/workspace, project-set storage/read-only protection, receipt PNG and steganographic verification files/tests.
- Did not reintroduce upstream `DefaultImportLocationSetting.kt` or the old global default/remember-last import-location preference. In this branch those preferences are retired because typed inventory determines the correct warehouse leaf from item type/package or filament brand/material.
- The upstream UI redesign and interaction changes in the 32 shared/conflicting paths were not blindly copied over local typed workflows. This merge integrates upstream non-conflicting UI/features and the independent appearance feature, but it is not a complete port of every V2 screen layout from upstream. A reviewer should treat those shared screens as intentionally compatibility-preserving local implementations. The upstream-only `InventoryPhaseOneUiTest` was not carried over because it asserts the unported V2 row/overflow layout; the existing fork UI test suite remains in place.
- Restoring `applicationId` from the fork-specific `com.bh2vsq.componentmanager` to the upstream `com.componentvault.android` changes Android's application identity. Android will not upgrade the fork-specific installation in place or transfer its private app data automatically. Before installing this build, export an inventory `.pack` backup from the old app and import it after installing the upstream-package build. The old app can remain installed until the new installation has been verified.

## Validation

- Confirmed uploaded upstream archive commit equals the current upstream `master` commit.
- Confirmed the fork source tree matches the fork GitHub `master` tree at Rev.6.8 before merging.
- XML validation: 129 resource XML files parsed; duplicate resource names in `values*` folders: 0.
- Kotlin parser pass over app main and test sources: no syntax/structural diagnostics. This is not a substitute for Gradle type-checking or Android compilation.
- Python `compileall` passed for server, updater and deployment modules. Available focused tests: 33 passed; 7 container tests could not execute because Docker is not installed. Server integration test collection could not complete because the environment lacks `xlrd`.
- Full Android compilation and unit tests remain unverified: the Gradle wrapper needs Gradle 8.11.1, but this environment cannot resolve `services.gradle.org` to download it.

## PR target

The source ZIP is a merged working tree based on the Rev.6.8 fork snapshot with upstream changes applied. The patch is generated against upstream `9ddc18b6613e05413b28bc9f6fbea32440fe0328`; apply it on a clean checkout of that exact upstream commit before creating a PR branch.
