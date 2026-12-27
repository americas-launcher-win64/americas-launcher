# Changelog

All notable changes to Americas Launcher. This mirror tracks the 3.5.x and 3.6.x release line.

## 3.6.2 (26.12.2026)

- **LMB:** after an update LMB's setup runs again on the next launch, fixing "The update changed larp_runtime.dll".
- **Coroq:** can be uninstalled from its Launch Game card and from Settings > Storage, keeping saves, data and mods if chosen (thanks @SPIN0ZAi, PR #1265).
- **Vodka Continued:** its pipeline / shared cache has its own row with Delete Cache in Settings > Storage (thanks @SPIN0ZAi, PR #1265).

## 3.6.1 (26.12.2026)

- **LMB:** Larp More Better v0.9.0 releases install; v0.9.0 needs LMB's Native Setup once.
- **Darner:** new Runtime button with Get DLSS Runtime, Get FSR Runtime and Get SDL3 (Controller Support).
- **VIctory - Bogdy (AMD):** NVIDIA releases are no longer offered as updates or versions.

## 3.6.0 (25.12.2026)

- **Coroq:** new runner on Launch Game, started directly with your Game Executable, with a 7-page Game Settings window and saves in `%LOCALAPPDATA%\coroq\data`.
- **Darner:** moved from Other Runners to Launch Game; Game Settings edits `settings.ini`.
- **Vodka Continued:** stream budget and VRAM limit settings in a wider two-column Game Settings window.
- **Launcher:** installing and updating runners works when the launcher data folder is moved to another drive and linked back.

## 3.5.9 (24.12.2026)

- **Vodka:** card says the project has stopped; last version is 0.9.2. Downloads use the `git.gtahub.st` mirror.
- **Larp More Better:** DLSS 5 Neural Rendering model in the runtime list.
- **Larp-AMD:** saved variables are passed to the game at launch.

## 3.5.8 (23.12.2026)

- **Vodka:** hardened releases, update retries and player data retention.
- **Launcher updates:** fall back to `git.gtahub.st` when GitHub is unreachable or returns 451.
- **Controller:** native DualSense navigation.
- **Mods:** Exit Game card on the Mods page.

Older release notes: [americas-launcher-win64/americas-launcher-releases](https://github.com/americas-launcher-win64/americas-launcher-releases).
