# Cause and actual verification

## Cause found in the source

GlobalBiomes.prepare stored a CompletableFuture at startup. If no matching atlas was available then, that future completed exceptionally and remained cached. The download/verification callback only called initializeGeography when the regional bootstrap generator was null. An existing generator could therefore leave the failed biome-loader future unchanged after a valid world.data had been installed.

Independently, full-world prepareCombinedSpawn awaited geographic tile preparation but not the biome-loader future. It could schedule main-thread binding while the atlas was still loading or while the old failure remained. The user's trace reaches that exact GlobalBiomes.bind guard. It does not contain a watchdog stall trace or timing evidence establishing the cause of the player's timeout.

## Small readiness fix

- Add local-only readiness helpers which reuse successful/in-flight loads and retry failed/cancelled ones.
- After an explicit dataset verification/install, refresh and await the biome atlas on the download worker regardless of whether a generator already exists. Only report ready after initialization succeeds. Reset ready before a new verification, so failed checks cannot leave a stale ready flag.
- Initialization reuses the successful/in-flight loader instead of resetting it after the worker has already waited.
- Full-world tile preparation also awaits atlas readiness on its existing background future before scheduling main-thread binding.
- Do not allow another explicit dataset check/download while world preparation/restoration is active, avoiding a conflicting loader refresh.
- Decoder errors report biome preparation failure rather than an unrelated GitHub connection error.

No guessed climate data, synchronous main-thread atlas wait, terrain changes, new framework or new runtime dependency. Existing loaded worlds retain their bound immutable atlas; generation locks and hashes remain authoritative.

## Tests

13 focused assertions use the real geographic atlas decoder: failed startup with no file; subsequent local installation and automatic recovery; successful future reuse; explicit refresh after a stale failure; forced refresh of earlier successful work; cancelled-load recovery; in-flight future reuse without caller blocking; background waiting; completion/failure propagation; retry after failure. They use temporary local atlas ZIPs and controlled futures, not a Paper server simulation.

The full offline suite also covers existing hydrology, ocean-floor, legacy-lock, classifier, dataset installer, configuration and message tests. Final raw output is in reports/offline-tests.log. Geographic sampling output is compared byte-for-byte with the preceding hydrology patch.

Binary audit permits changes only to AuronEarthPlugin.class, DatasetDownload.class, GlobalBiomes.class and plugin.yml; there are no added or removed JAR entries. All other classes/resources, including the actual biome selectors' supporting classes, hydrology, terrain, vegetation, source dataset, public permissions/configuration and geographic API, are preserved. GlobalBiomes changes are confined to preparation/readiness helpers; its classification code is unchanged.

No live Paper/client timeout, full command lifecycle or Multiverse test was performed for this patch. Previously blocked telemetry/outbound access was not authorized or bypassed. The regression fixtures demonstrate the loader/readiness behavior, not successful in-game performance or a diagnosed timeout fix.
