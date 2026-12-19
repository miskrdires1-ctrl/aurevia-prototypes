# AUREVIA — Early Mobile Prototypes

These are the first two Android prototypes built before the project was branded **AUREVIA**. Both were debug-signed standalone menu/ordering apps (package `com.hotelorder.app`, version 0.1.0) and were later superseded by **AUREVIA MOBILE v1.1** in [miskrdires1-ctrl/aurevia](https://github.com/miskrdires1-ctrl/aurevia), which is wired to the live NestJS API.

| Prototype | App label | APK | Date | Notes |
| --- | --- | --- | --- | --- |
| HotelOrder v1.0 | HotelOrder | `HotelOrder-v1.0-debug.apk` (25.7 MB) | 2026-12-15 | First hotel/restaurant menu + order prototype |
| RobustaCoffee v1.0 | Robusta Coffee | `RobustaCoffee-v1.0-debug.apk` (27.7 MB) | 2026-12-16 | Rebranded variant styled after a coffee-house menu experience |

Both APKs are attached to the [prototypes-v1.0 release](https://github.com/miskrdires1-ctrl/aurevia-prototypes/releases). The prototype source tree was folded into the AUREVIA codebase; only the binaries are kept here.

## Install

These are **debug-signed** APKs (Android 7.0+ / minSdk 24, target SDK 36). Enable "Install unknown apps" for your file manager or browser, then open the APK.

## What came next

- **AUREVIA** — NestJS + Prisma + PostgreSQL API, Next.js 15 web console (overview, menu, orders, kitchen display, tables & QR, POS, finance, reports, platform console), tokenised guest ordering app, and the Kotlin/Compose staff Android app: https://github.com/miskrdires1-ctrl/aurevia
