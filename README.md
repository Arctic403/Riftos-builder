## Current — RDA-2027.01F.3 manual Recovery candidate (2027-01-01)

Build exact RiftOS source_ref `707d3ca09fd49450c152d20d72b1df825c09118c` with instrumentation=true and publish=true. Source and signed-DEX validation now require backup-only manual Recovery and reject retired embedded restore buttons. These gates intentionally reject older Host refs with the obsolete UI; use the historical Builder revision for historical builds. Python/Bash execution, Host compilation, signing receipt and physical ARM32 qualification remain pending. No signing, workflow or toolchain changes. Preserve Build 830 evidence and existing rollback artifacts.

Validator SHA-256: `31fcc6a9342c52a3a37af783cb4ec672657face45a28efaa6a72a2256edf25d9`.
APK verifier SHA-256: `056424e37a40f14dca954f17abf24d3c70e54545e4f49b3852ca959c2e23ffda`.

## Historical RHC.02F.12D.14 — physical V25 restart recovery passed (2027-01-01)

Host Build 830 exact source 23a3f58a2fb2342f4cddef4f3fc7e239e1af81c5; physical ARM32 ordinary regression 192/192 PASS, log ~/rhc12d11-ordinary-830.log SHA-256 a7090f9750daaea8a476d7a276038b7a65e20a422e656abd2f5594134456774c. V24 exposed expired epoch recovery deadlock. V25 explicitly acknowledges exact stale identity, retains UNKNOWN evidence and requires fresh Host epoch before retirement; no automatic replay. Physical acknowledgement and fresh job shell-job-459ccab2-bcfa-4317-a259-a6920748a6b8 completed with stdout 13:restart-final, exit 0, retained result; blocking before acknowledgement user-confirmed PASS. 34/34 equivalent static assertions PASS (standalone Node script not executed). Receipt RiftComponents/tests/shell-v25-terminal-qualification-receipt.json SHA-256 911434d84817751e29b64cbf38a4c411fe62488881b64d95f5ef768950416a59. V25 DEX SHA-256 96bf4d14f35b397a4d1b0e5a861f2de41a286e59b6baf5b7433e2fccf6eadf40; manifest bba0cbfc370024923d9e7e7fb447f365a84983dec8f105a378b68fa86092d187. Preserve Core 0.6.44, V24 recovery backup, Builder V13, Host 827 rollback. Storage failure injection, independent persisted history inspection, independent APK signing and source/artifact receipt reconciliation remain open. No genuine quarantine without separate approval. Resume documentation/Project Records closure then asynchronous compiler/script adapter design; probe-only restriction remains in force.

## Historical RHC.02F.12D.10V — instrumentation correction verified in source (2027-01-01)

Build 829 physical ARM32 preflight passed. Ordinary instrumentation reported 193 tests, one failure, zero errors: all 192 intended tests passed including seven lifecycle methods; legacy runner discovered non-public synthetic testQueuedCancellationDoesNotExecuteOrResurrect$lambda$1. Regression gate remains FAIL. Original log ~/rhc12d9-ordinary-829.log SHA-256 bd66b12dc5949aeef387807529e994c4f1568a3c018ba788e4f1b17c5658be7b; job 69086fd6-0dfb-43e1-83fa-918a5e835df9; diagnostic job 06c04f98-9d5c-4500-a31b-d5937d0d23a6. Replaced FIFO sentinel lambda with explicit Runnable object, preserved all seven methods and production source SHA d1f15c1faba481d55bbe63fcc9b6ff92e3c441d7060e9781a80f6205d6b09b52. Corrected test SHA 17863c4ad68f191a2007921ad822aff927b6c459189d4cef0cd43c6c94824b5a; Project Records generation 79 revision 2c6602db9dcdd47c11b72feb25b90f11e4ca68e0dc99ab079c80323a06de159b. Resume publication, exact-ref rebuild with instrumentation, physical ARM32 192-test regression and separate actual V5 Host restart. Build 827 remains rollback; no production promotion, no genuine quarantine without separate approval. Preserve Core 0.6.44, Shell V24, Builder V13.

## Historical RHC.02F.12D.9 — published candidate awaiting physical qualification (2027-01-01)

Host candidate published to Arctic403/RiftOS main at 9ac377bc865c2c864cb43ca220864d3e75fc5906, 12 changes in one atomic push; RiftGit clean. Project Records publication metadata reconciled at generation 75, revision 5b14d4fcf8ae8f9f8add3946f8a58974afda95a31c581525c3d0cf85ed1c425f, tree c1d2c85f4573beb3f4591b9c87bc2541979bc13e0ef314af4fdc9ce043b77840. User running GitHub RiftOS Private Build Worker with exact source_ref above, instrumentation=true, publish=true; build outcome not yet verified. Install both APKs, confirm ARM32 and runner, run seven lifecycle methods and ordinary 192-test suite, retain receipts and SHA-256 evidence; actual V5 Host restart remains separate. Source review passed, compile/device qualification pending. Build 827 remains rollback (193/193 executed); preserve Core 0.6.44, Shell V24, Builder V13. No genuine quarantine without separate approval; no duplicate build or push. Host source SHA d1f15c1faba481d55bbe63fcc9b6ff92e3c441d7060e9781a80f6205d6b09b52; lifecycle source SHA dd2d98babf083b1add43ff3d8579f80c53dd1a4bd3ac8740c2894cbd51571521. This documentation-only checkpoint postdates the published build input.

## Historical RHC.02F.12D.1 — Build 827 physical qualification and next audit (2026-12-31)

Build 827 (armeabi-v7a, SM-A136W) physical qualification: ordinary 189/189 (19 classes including four policy tests), isolated cold-start 1/1, ordered synthetic restart 3/3 including force-stop and retirement; total 193/193 executed. Published candidate 031cf21d930fc822d65de5e2e5be0ec5c89354b0; installed runner confirmed. User confirms in-place update; successful instrumentation establishes device signing compatibility, not independent certificate fingerprint equality. Installed APK hashes captured; GitHub artifact/source receipt comparison remains pending, apksigner unavailable on PATH. User accepts device compatibility evidence to continue development, not a claim of cryptographic parity. Preserve Build 827, Core 0.6.44, Shell V24, Builder V13 and rollback. Resume RHC.02F.12D.1 read-only audit of actual worker cancellation, producer paging and V5 restart; no genuine quarantine test without separate approval. No rebuild required for documentation. See HOST_VALIDATION.md for exact evidence.

## Historical RHC.02F.12C — qualification suite separation candidate (2026-12-31)

Original lifecycle 4/4 PASS remains valid; unfiltered suite 191/194 exposed a test-only cache alias and ordered restart fixture issue. Canonical cache fixture corrected; ordered restart 3/3 PASS. New test-only RiftQualificationRunner defaults to 19 ordinary classes, isolates cold-start and individual native methods, with Gradle inventory guard and four policy tests. Source and historical receipt hashes independently verified; see /D:/Workspace/RiftOS-main/docs/HOST_VALIDATION.md and docs/NATIVE_EXECUTION_PROBE.md for exact evidence. Candidate compilation, APK signing/hash verification and physical ARM32 suite pending; RHC.02F.12D not yet resumed. No production runtime change or component rebuild required for this source patch.

## Historical RHC.02F.12C — physical ARM32 instrumentation PASS (2026-12-31)

Host Build 825 (0.11.11-relay-client, target SDK36, armeabi-v7a) installed per user and verified via ADB package metadata. Physical SM-A136W connected; com.riftos.app.test/android.test.InstrumentationTestRunner detected. Provider preflight job 8588c10b-1712-4cb4-8fd7-4b9c5dccc81f exit 0. Original lifecycle job 483824ae-114b-4564-afe0-810a804ccb86 completed exit 0, termuxError -1, all four named tests status 0, OK (4 tests), runner time 0.1s. MCP disconnected during instrumentation; recovered original result without rerun. Receipt /D:/Workspace/RHC02F12C-lifecycle-receipt.json SHA-256 0fd36c254b9e4b1f78c13cf823c4dec0d9616192997aecad2bfa192c14150c05 independently verified. Queued cancellation, stale epoch/identity isolation, completed cancellation, injected UTF-8 paging and synthetic running cancellation intent passed. Actual live-worker interruption, producer-generated multi-page output and real V5 Host restart recovery remain unqualified. APK signer/hash receipts not independently collected in this pass. Resume RHC.02F.12D — audit remaining lifecycle coverage before patching; preserve current Host, Core, V24/V13 and rollback. Prior RHC sections below are historical. No duplicate build or execution.

## Historical RHC.02F.12B — published instrumentation candidate (2026-12-31)

Resume **RHC.02F.12C — manual GitHub instrumentation build receipt and physical ARM32 qualification**. Host main `add2dbd6bdac3448d2a9c951c1ef38f15ccbbddc` published atomically (three files); native Git status confirmed clean before this documentation pass. User handles RiftOS Private Build Worker with exact source_ref above, instrumentation=true, publish=true. Build result not observed. Existing SDK36 workflow signs both APKs and verifies signer parity. Four lifecycle fixtures published, not compiled or executed. See /D:/Workspace/RiftOS-main/docs/RIFTSHELL_LOCAL_TERMINAL_HANDOFF.md. Prior Host `56437d9aa2943acf5e520fc255b656e61b4c8764`, Core 0.6.44, Shell V24 and Builder V13 installed; preserve Host rollback, V23 and V12. Static/simulated 53/53 PASS; graphical probe/list/completed cancellation/reopen passed per user evidence. Native compiler/script adapters and actual active-worker cancellation/producer paging/V5 restart qualification pending. Earlier RHC checkpoints are historical. No duplicate push, external rebuild or uninstall.



GitHub Builder conditional async terminal source and signed DEX checks added; source marker parity verified, full execution pending manual worker. No workflow or signing changes.

## 2026-11-12 — Native RiftShell file-transfer release gates

The native RiftOS Host now supports Core-approved `tool file import|export|status|cancel` commands, so MCP can transfer full Blockbench models without tapping the graphical RiftShell terminal. The existing Builder **already** checks out the requested RiftOS commit and compiles the updated `RiftNativeShell.kt`; no dependency, workflow, build configuration, or Core/Shell payload change is needed.

This Builder patch expands its existing mandatory `test-native-shell-tools.py` preflight to verify all four file commands route to the **selected external Core** with validated IDs, bounded public RiftFS paths and no duplicate Binder or permission shortcut. It also adds final signed-APK DEX checks for all four Core opcodes plus native help text, and extends builder contract coverage to enforce those gates.

The user still manually triggers `RiftOS Private Build Worker` with `source_ref=cb18d2d66d6a785c3c1501fe8891a284db0d021a` (or later compatible RiftOS main), then installs the same-signer APK. Nothing is auto-built, installed, staged, activated, or tested on-device by this update.

---

# RiftOS Builder — manually triggered signed Android host APK

## 2026-12-31 — RHC.02E.12A Builder correction

Host 8c32a0f675b57874f504c17cb407740df414e7a3 failed pre-compilation native shell source validation because the legacy supported-op assertion required adjacent command names. The terminal entries interrupted that sequence. Check each required command independently; retain existing dispatch and security checks. Corrected script SHA-256 70806ab1b80408bc6a3346e9782bc6e029cf79032bada61ab392f28b80670b75. Static inspection of four validators found no further matching adjacency dependency. Execution and APK qualification pending; no Host change required.

## 2026-12-31 — RHC.02E terminal probe candidate

Conditional source checks require router/dispatcher markers and both regression sources when the terminal router is present. Signed APK checks require its class, probe schema and fixture marker. Historical Host refs without the router remain supported. Three script SHA-256 readbacks and 11 Host marker assertions passed; Python/Bash suite execution, Kotlin compilation, signed APK and physical ARM32 qualification remain pending. No workflow or signing changes. Host Records revision 6c20b7e17d3d826172b5956b28836dcaca388829c2f1452a0a16dd68af08a2a4 is a source candidate, not a deployed build.

## 2026-11-12 — Fix false-positive Android package permission preflight

The manual worker build for Host commit `e61a083206a3` (Actions run
`43307407352`) stopped in `Validate RiftOS Builder scripts`, before
Gradle, reporting that broad Android package discovery was forbidden.
The Host manifest **did not** request this permission: a comment contained
the words `QUERY_ALL_PACKAGES`, which the Builder's raw substring scan
mistook for a declaration.

Source validation now parses the manifest XML and rejects only an actual
`android.permission.QUERY_ALL_PACKAGES` `uses-permission` declaration
(including SDK-specific forms). Builder regression tests execute the exact
predicate against comment-only, valid, forbidden, and malformed XML
fixtures. All existing Blockbench and signed-APK checks remain intact.

User re-runs the manual `RiftOS Private Build Worker` with
`source_ref=main`. No build, signing, installation, external Core/Shell
selection, or release publication is performed by this source correction.

---

## 2026-11-12 — Blockbench Mobile Accessibility & screenshot Host gate

The RiftOS Host source at `Arctic403/RiftOS` now has a fixed
`targetApp=blockbench-mobile` Local Agent UI authority, allowing RiftOS
Accessibility to foreground, inspect and control the separate Blockbench Mobile
APK. It also adds Android Accessibility `takeScreenshot`, with a bounded
base64 JPEG response. **The RiftOS Builder requires its own update too**,
so that manual Host builds cannot succeed without this integration.

The `RiftOS Private Build Worker` still checks out the exact requested
RiftOS source commit. This Builder revision adds:
- Source preflight checks for the named Blockbench target, narrow package
  visibility, new Accessibility XML metadata, native screenshot code, and
  Local Agent batch/MCP operation routing.
- Post-sign APK checks that the compiled Android manifest contains the
  Blockbench package query; the compiled Accessibility XML includes both
  Blockbench and `canTakeScreenshot=true`; and the signed DEX includes
  fixed-target dispatch and screenshot-result code.
- Builder contract tests requiring both sets of checks, preventing regressions
  where source passes but the release artifact drops the capability.

Build remains a **user-triggered** GitHub Actions workflow. No build is
automatically started, APK installed, or Core/Shell DEX selected by the
Builder. This Host APK update is separate from the already-selected external
Core v0.6.24 and external Shell. An Android Accessibility service toggle may
be needed after manual Host APK installation to activate its new screenshot
capability. Actual device screenshots/foregrounding are not qualified until
that manually installed Host is tested.

Use the `RiftOS Private Build Worker` workflow with
`source_ref=e61a083206a3db8d8d1707842cc0331a79f0eebc` (or later
compatible RiftOS main). If preflight or signed-APK verification fails,
inspect the worker logs and don't install the artifact.

---



## 2026-11-11 — Opt-in temporary Generic Tool trust

The Host APK's native `tool trust start|status|stop` commands are now
covered by the **manual** RiftOS worker's source preflight and final
signed-DEX checks. These commands send manager requests to **external
Core v0.6.22**; the Host itself does not store the trust, grant tool
permissions, or directly invoke Android Binder.

Core v0.6.22 is separately compiled in the user-owned External Core &
Shell Builder RAPP from
`/D:/Workspace/RiftComponents/compile-core-v0622.json`. Both the
updated signed Host APK and external Core v0.6.22 are required to use
temporary trust. External graphical Shell and RiftBench companion APK
remain unchanged. The trust session requires one explicit approval,
lasts up to 15 minutes, covers only specifically selected operations
(which may mutate data), and is revocable. No workflow auto-runs or
installs/picks independent components.

## 2026-11-11 — Native RiftShell Generic Tool CLI host build gate

The host-owned native `RiftNativeShell.kt` adds a bounded `tool list` /
`tool call` command pair. Commands forward complete provider JSON through
the **selected external Core**; the Core continues to own saved grants,
provider signer pinning, approved operation scopes and per-call consent.
This requires an updated RiftOS **host APK**, NOT an external Core/Shell
DEX rebuild or RiftBench reinstall.

This Builder update adds `scripts/test-native-shell-tools.py` to the
manual `workflow_dispatch` source-validation stage and pre-Gradle build
checks. It verifies the CLI command route, response limits, safe JSON input
boundaries, and absence of a direct Binder path. The source validator checks
the new command's presence and the documented fixture; the signed-APK
smoke gate checks for `tool-call`, `tool-list`, `tool list` and Core
request-schema strings inside actual packaged DEX.

**User-controlled build:** After BOTH `Arctic403/RiftOS` and
`Arctic403/Riftos-builder` main branches are pushed, open the
`RiftOS Private Build Worker` GitHub Actions workflow and manually run
`workflow_dispatch` with `source_ref=main` (or the specific freshly
pushed RiftOS commit). No automatic workflow run, installation, Core/Shell
selection or Recovery mutation is introduced by these source changes.
If a new command fails source validation, Kotlin compilation, signer
validation or on-device consent, treat that as a failure and inspect the
worker's private logs before manual installation.

## 2026-10-21 — Signed APK metadata digest regression

The first full Gradle release attempt against RiftOS `f80ec1cc4b93fb367bc5f398a1b9e531f27d3fc4` completed **109 Gradle tasks**, including host Kotlin compilation and `:app:testReleaseUnitTest`, and produced an aligned signed APK. The final APK smoke gate rejected `androidJarSha256` due to an escaped shell variable (`\${sha_key}`) in the grep regular expression; this did **not** establish a bad packaged SHA or an Android compilation failure.

The Builder-only verifier now expands `${sha_key}` while retaining full SHA-256 metadata validation against both extracted JAR assets. Builder contract tests execute the extracted verifier digest guard in Bash with four synthetic cases: valid, missing, malformed, and duplicate keys. No signed-APK smoke success, installed-host qualification or device functionality is claimed until the next user-triggered full Builder completes.

---

## AGP 9 release-unit-test task parity

The worker requires `:app:testReleaseUnitTest` to execute 20 JVM archive/classpath/DEX publication tests before signing. Under Android Gradle Plugin 9, only the selected test build type (usually debug) gets a unit-test task by default. The release Gradle invocation explicitly supplies `-Pandroid.onlyEnableUnitTestForTheTestedBuildType=false` to register the release test variant. Do not replace this with `testDebugUnitTest`, an empty placeholder task, or a skipped-test override; the worker validates the real release XML test receipt.

This Builder-only correction follows a user-manual worker failure where source preflight and initial Gradle source validation passed but Gradle could not find `:app:testReleaseUnitTest`. No change to the RiftOS source commit or manual worker/install ownership.

---

## 2026-10-21 — Generic JVM dependency / DEX integrity parity

RiftOS source `main` at **`f80ec1cc4b93fb367bc5f398a1b9e531f27d3fc4`** contains the new generic JVM dependency inputs and the stricter host implementation. This Builder revision expands its source and final signed APK checks to cover:

- `RiftJvmDexService` and its archive normalization, exact compiler classpath and recoverable DEX publication classes, plus host ownership of managed Kotlin/D8.
- Source-pinned **Android SDK 36** and **Kotlin stdlib 2.4.10**, with the **actual packaged** `toolchain.properties` SHA-256 values independently matched to the two signed APK JAR assets.
- A release Gradle `:app:testReleaseUnitTest` execution gate and XML receipt for **at least 20 successful, non-skipped JVM JUnit tests**, before signing and final artifact validation.
- Signed-DEX presence for the generic JVM service, JAR helper, strict classpath policy, DEX publisher, and new versioned dependency response markers.

All checks remain **generic**: no QuickJS, Rift++, or other language/provider implementation is embedded in the host APK or its release requirements. No independent Core/Shell selection or Recovery mutation is performed by the worker. The user manually triggers the worker, installs verified APKs, and conducts runtime tests. These Builder source changes alone are not a successful Android compile or release.

For reproducibility, select `source_ref=main` only when RiftOS main still resolves to the SHA above, or use that exact commit as the requested source ref. On failure, inspect the **first** Builder gate failure and private logs before considering further patches.

---



This project is the **standalone RiftOS Android host APK Builder**, not the independent Core/Shell Component Builder RAPP. It builds the checked-out `Arctic403/RiftOS` Android host, validates its host-only source and the final signed artifact, and publishes build output only when the user triggers the private workflow.

## Ownership and external-only Core/Shell boundary

- **RiftOS host repo**: `/D:/Workspace/RiftOS-main` — Android manifest/processes, host ABI, external DEX component loading, protected install/Recovery, Android binder/security, MCP relay client, Local Agent/Accessibility, RiftFS/workspace, generic RAPP/platform services and browser/tool support.
- **Independent Core/Shell and their TODOs/tests**: `/D:/Workspace/RiftComponents` — separate source, independent DEX/manifest recipes, separate Core & Shell Builder RAPP, user-controlled stage/install/select.
- **This Builder**: `/D:/Workspace/Riftos-builder-main` — workflow, exact-source verification, Gradle host source checks, package/sign/artifact verification.

On the 2026-10-15 device checkpoint, external Core v0.6.9 and Shell V10 were selected. **That does not qualify any future host APK build**. The current unbuilt source candidate removes embedded Core and graphical Shell implementations, MainActivity and alternate graphical proof Activities. Builder rejects these removed classes in source and signed DEX. E0/E1/C1 milestone test narratives remain retired. External component TODOs belong in RiftComponents.

## Manual user workflow

1. User triggers **RiftOS Private Build Worker** via `workflow_dispatch`, with `source_ref` an exact RiftOS branch/tag/commit (default `main`).
2. Worker checks out the exact private source SHA and refuses dirty tree drift.
3. `scripts/validate-platform-source.py` verifies **APK host ownership only**: mandatory Gradle Kotlin inventory, component ABI/verification/Recovery, Android manifest, MCP, Local Agent, RiftFS/workspace, FileProvider and security boundaries.
4. Gradle runs `:app:verifyRiftOsAndroidSources` and `:app:validateRiftBrowserWebViewOwnership`, then `:app:assembleRelease` with clean native intermediates.
5. The worker aligns the unsigned APK, signs with its private identity, verifies the signature, and runs `scripts/verify-riftos-apk.sh` on the **actual signed APK**.
6. User downloads/installs/tests the APK. Build success does not auto-stage a new independent Core/Shell, change Recovery, or grant new runtime permissions.

## What final APK validation still checks

- Correct package, SDK/security manifest and packaged Android processes/entrypoints.
- DEX presence for every mandatory Kotlin owner derived from Gradle, plus verified absence of retired embedded Core and graphical Shell implementations.
- Current protected component/Recovery, host IPC/ABI and generic capability classes.
- MCP, Local Agent/Accessibility, RiftFS/workspace, native build services, Android installer/FileProvider and correctly packaged browser assets.
- Android arm64-v8a and armeabi-v7a native assets, exact source SHA where embedded, no unsafe/duplicate ZIP entries, no leaked source/signing material or retired web/CLI payloads.
- Release identity, alignment, signature and source-to-asset correspondence.

Legacy embedded Core/Shell roadmaps and feature-specific proof strings are retired; absence of the embedded code is now a mandatory signed-APK release gate. Future external Core/Shell requirements and TODOs go to RiftComponents. **Do not delete the host's security checks, external ABI/IPC, MCP command executor or manual Recovery.**

## Files

- `.github/workflows/riftos-worker.yml` — user-manual private Android host worker.
- `scripts/riftos-build.sh` — exact source → host validation → Gradle build → sign → signed APK proof.
- `scripts/validate-platform-source.py` — current host-only source contract.
- `scripts/verify-riftos-apk.sh` — final signed APK and mandatory DEX owner inspection.
- `scripts/test-builder-contracts.py` — Builder contract consistency checks.
- `scripts/resolve-apk-xml-resource.py` — checks Android XML resources in actual APK.
- `.github/workflows/managed-compiler-worker.yml` — separate managed compiler task; it does not activate Core/Shell revisions.

**Deployment policy:** You manually trigger the host build; use the Core & Shell Builder RAPP yourself for separate component compile/stage/install/selection. An assistant may edit, audit and push source through RiftOS MCP/native RiftGit but may not operate either deployment without permission.