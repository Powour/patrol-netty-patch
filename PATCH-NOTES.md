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
