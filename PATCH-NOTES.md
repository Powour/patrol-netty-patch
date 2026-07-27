# patrol 4.6.1 — Powour Android server-engine patch (E-012 / PWR-1457)

This is a **patched snapshot of the published `patrol` 4.6.1 package** (Apache-2.0, © LeanCode — original `LICENSE` retained), used by the Powour app via a pubspec `dependency_override` while the upstream fix lands.

## Why

On **Android**, Patrol's embedded HTTP server (http4k on the **ktor-CIO** engine) drops keep-alive POST request bodies on the ART runtime, so `configure()` reads an empty body → `NullPointerException` in `MobileAutomatorServer.kt` → `configure() failed / 501`. Root-caused empirically: a plain `curl` reproduces it on-device, while the same http4k/ktor-CIO stack reads the identical request fine on the desktop JVM (so it's ktor-CIO-on-Android specifically, not Dart/Flutter, not our app). iOS is unaffected (Swift server).

## The change (vs published 4.6.1)

Swap the http4k server engine **KtorCIO → Netty**, which boots on ART (NIO transport) and reads keep-alive bodies correctly:

- `android/build.gradle`: `http4k-server-ktorcio` → `http4k-server-netty`
- `android/src/main/kotlin/pl/leancode/patrol/PatrolServer.kt`: `import org.http4k.server.Netty` + `.asServer(Netty(port))`

**Consumer requirement:** Netty's jars carry duplicate `META-INF` resources, so the consuming app must add a packaging exclude (`META-INF/INDEX.LIST`, `META-INF/io.netty.versions.properties`). This is the same conflict that made Patrol drop Netty in upstream PR #1709 — solved here at the app's packaging layer.

Verified: `harness_smoke_test` and `patrol_mcp` both pass on the Android emulator with this patch.

## Lifecycle

Interim. The clean fix is an upstream PR to make the server engine configurable (default KtorCIO, opt-in Netty); when that lands and releases, drop this override and bump `patrol`.

**If you need a newer Patrol before the upstream PR lands:** the override pins the app to this snapshot, so it won't pull newer Patrol versions on its own — regenerate the snapshot. This repo is a flat snapshot of the *published* package (not a monorepo fork, so deps resolve cleanly), so: take the new published `patrol` version, re-apply the two edits under "The change" above, push to a new branch/tag, and repoint the app's `dependency_override` ref at it (the app currently pins `ref: main`). Do **not** patch Patrol in pub-cache — that's lost on the next `pub get`.

**Alternative delivery — vendor instead of a separate repo.** This separate `git:` override is one of two shapes. The other is to *vendor* the patched package inside the consuming app (copy it to e.g. `powour-app/third_party/patrol/` and use a `path:` override). Trade-off: vendoring keeps everything in one repo, but the app repo then carries a full copy of the package source and has to be re-patched by hand on every upstream Patrol bump. We chose the separate repo to keep the app clean. Same patch either way.

**This repo is public, and needs to stay that way** (PWR-1716). It was originally private, which broke every `powour-app` CI job: `flutter pub get` cannot clone a private repo without a credential, so the `dependency_override` failed to resolve and `unit-tests` and `build` died before running anything. Making it public was chosen over a CI deploy key precisely to avoid a credential that has to be rotated and that silently breaks for any developer who hasn't configured it. Nothing here is Powour-proprietary — it is a snapshot of the Apache-2.0 `patrol` package with a two-line engine swap — so if you are tempted to flip it back to private, move `powour-app` to a vendored `path:` override in the same change, or you will break its CI.
