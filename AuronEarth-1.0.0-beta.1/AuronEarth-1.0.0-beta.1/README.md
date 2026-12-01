# AuronEarth 1.0.0-beta.1

Includes all previous public-interface and hydrology patches. Fixes the stale global-biome loader result and the missing biome-readiness prerequisite during world creation. No terrain, hydrology, biome-selection rules or dataset bytes changed.

## Install

1. Stop Paper normally. Back up your existing AuronEarth.jar, plugins/AuronEarth and worlds.
2. Replace plugins/AuronEarth.jar with this package's plugins/AuronEarth.jar. Keep only one AuronEarth JAR. Keep world.data, configuration and all generation locks/world files.
3. Start Paper. Run `/earth download`. A matching local world.data is verified without another download. The biome atlas is refreshed and awaited in the background before the command reports ready.
4. Run `/earth create 500` or `/earth create 1000`. If earth already exists, choose an unused optional name such as `/earth create 500 earth_test`. Do not delete existing worlds or locks to force creation.

The normal restart in step 1 is needed to replace a plugin JAR. Future successful dataset installations/verifications should not need another restart just to refresh biome data.

Dataset URL remains https://github.com/GAMERPROQ2010/AuronEarth/releases/download/data-v1/world.data
SHA-256 remains 78faa60573d6bacd36bc3d4798080ddd7e1a457eed1e104bd0d40809f70d4e54.

## The reported timeout

The supplied stack trace is a handled preparation failure in GlobalBiomes.bind. Being called through CraftScheduler does not establish a long main-thread stall. This patch fixes the demonstrated initialization failure; it does NOT claim to diagnose or resolve an independent player timeout. WorldCreator and required Bukkit/Paper operations remain on the main thread.

If a disconnect recurs after this fix, capture console lines around its time, especially `Can't keep up`, `server has not responded`, watchdog thread dumps and the disconnect reason. No timeout limits were raised to hide a stall.

See READINESS-TESTS.md and reports/ for completed checks. This beta packages the existing readiness-fixed build. No additional native Paper or client tests were performed; the documented testing limits remain in effect.

## Build from source

Extract AuronEarth-source.zip. With JDK 25 and installed Paper 26.2 server/API libraries:

```powershell
./build-offline.ps1 -PaperServerJar 'C:/server/versions/26.2/paper-26.2.jar'
./test-offline.ps1 -PaperServerJar 'C:/server/versions/26.2/paper-26.2.jar' -DataDirectory 'C:/server/plugins/AuronEarth'
```

No build dependency downloads or automatic runtime network requests were added. The existing administrative download permission, SHA/format validation, HTTPS restrictions, retry/resume and offline generation remain intact.
