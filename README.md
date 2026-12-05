# Axis Kuhlii Manifest (`ak-17.0`)

Android 17 (`android-17.0.0_r1`, trunk-stable target release `cp2a`) source manifest for **Axis Kuhlii OS**, built with a minimal-fork architecture on top of **LineageOS `lineage-24.0`**.

---

## Architecture

- **Branches:** `master` (default) and `ak-17.0` (Android 17 release branch, kept in sync with `master`)
- **Upstream Base:** `LineageOS/android` (`lineage-24.0`, tracking `refs/tags/android-17.0.0_r1`)
- **Minimal-Fork Policy:** Introduces zero forks of upstream AOSP frameworks or SoC HALs. Only `android` (`axis_kuhlii_manifest`) and `vendor/axis_kuhlii` (`axis_kuhlii_vendor`) are layered via `snippets/aosp_removals.xml` and `snippets/axis_kuhlii.xml`. Device-specific trees (such as `device_xiaomi_ginkgo`) opt in cleanly via `.repo/local_manifests/`.

---

## Synchronizing Source

Create a build workspace (recommended: 64-bit Linux, >=32–64 GB RAM, >=400–500 GB SSD) and sync using shallow history:

```bash
mkdir -p axis_kuhlii && cd axis_kuhlii
repo init -u https://github.com/axiskuhlii/axis_kuhlii_manifest.git -b ak-17.0 --git-lfs
repo sync -c --no-clone-bundle --no-tags --depth=1 -j$(nproc --all)
```

---

## Attribution & License

- Base manifest and Android Open Source Project components are licensed under the **Apache License 2.0** (and respective upstream project licenses).
- Upstream LineageOS manifest baseline from [`LineageOS/android`](https://github.com/LineageOS/android) (`lineage-24.0`).
- Axis Kuhlii additions (`snippets/aosp_removals.xml`, `snippets/axis_kuhlii.xml`) are licensed under `Apache-2.0`.
