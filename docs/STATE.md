# Tandem OS on Thorch: state

Last updated: 2026-12-12 (planning only; nothing below is built or tested yet).

## Goal
1. Slot the Thorch fork into os/ so os/ builds a custom distro image ("Tandem
   OS") with Thorch under the hood instead of ArmadaOS.
2. Port Tandem (tandem/) to run on Thorch.
3. Port the useful Armada QoL configs/settings/packages along with Tandem.

## Repo facts (read from the code)
- tandem/: the launcher (Python; native Qt UI or Firefox kiosk; per-game bottom
  screen decks; ports; updater). VERSION 2.0.0. Mostly OS-neutral.
- os/: ArmadaOS-specific image builder (bootc/OCI Containerfile,
  patch-armada-img.sh, firstboot service, hw-ready, suspend-guard, sysctl,
  udev rules, tmpfiles, power-profiles.conf, flash-thor.sh).
- About 70 Armada references in tandem/ (tandem.py, thor.py, thor_perf.py,
  thor_storage.py, setup.py, thor_pro.py, battlenet.py, tandem-launch,
  gamescope-own, session-override, install.sh, UI settings views).
- Tandem runs as the client of Armada's gamescope game-mode session, with a
  second gamescope for the bottom screen (armada-run-bottom,
  armada-bottom-env, armada-bottom-gamescope.service).

## Why a new session model is needed
Thorch's "SteamOS mode" keeps Plasma/KWin as the real session and nests
gamescope on top (stated in thorch-steamos-mode). The user dislikes that:
Plasma keeps running and uses resources. Tandem on Thorch should be its own
session without Plasma. How Armada drives two screens from gamescope without
fighting over DRM master is NOT understood yet; Thorch's gamescope patches do
not cover multi-output. UNVERIFIED.

## Planned architecture
os/
  thorch/                  git submodule: the Thorch fork, pinned commit
  packages/
    tandem/                launcher package (PKGBUILD)
    tandem-os-session/     SDDM session running Tandem, no Plasma shell
    tandem-os-tuning/      sysctl, udev, tmpfiles, zram, wifi, power/fan
  manifest.tandem.json     Thorch image profile + the three above, minus Plasma
  tandem-os.conf           overrides (default session, user, branding)
  build-image.sh           wrapper: stage packages into thorch, build, xz, sha256
  flash-thor.sh            keep (generic)
Remove: Containerfile, patch-armada-img.sh, bootc/OSTree/armada-user paths.

Thorch build facts: make sync/kernel/packages/build; scripts/build-image.sh
assembles a GPT raw image (FAT32 THORCH boot + btrfs THORCH_ROOT) from the Arch
ARM rootfs plus packages in manifests/packages.json (image profile). Config in
config/thorch.conf (THORCH_DEFAULT_SESSION, THORCH_IMAGE_PACKAGES, ...). The
manifest validator requires every package dir to be listed in the manifest; a
second manifest via --manifest may work (UNVERIFIED). Full builds need the Arch
build server (QEMU/chroot).

## Armada to Thorch mapping
- armada-run-bottom -> thorch-run-bottom (KWin script moves a window to DSI-1)
- armada-bottom-env / second gamescope -> not needed under KWin
- org.armada.Power / armada-powerd -> thorch-hardwarectl (profiles eco,
  balanced, performance, max), thorch-fancontrol
- armada-rgb -> thorch-rgb
- steamos-session-select -> thorch-sessionctl / thorch-switch-session
- armada-game-launch, controller-type, Armada Store catalog, HyperDrive
  game-tweaks.json -> no equivalent found; rewrite or drop
- suspend-guard, hw-ready -> diff against Thorch suspend handling first
- Port as-is (generic): 99-toravo-perf.conf (sysctl), 99-toravo-tmpfiles.conf
  (MGLRU/THP), lz4 zram, wifi powersave=3, mitigations=off via
  thorch-bls-deploy
- Port with checks: 99-toravo-hw.rules (wheel write access to fan, charge
  limit, devfreq); check against Thorch's own udev rules for clashes
- power-profiles.conf and fan curves: translate into thorch-hardwarectl profiles

## Open decisions
- Compositor for the Plasma-free session: KWin without plasmashell (preferred
  start) vs labwc/cage. Measure first: free -m and ps -eo pid,rss,pcpu,comm
  --sort=-rss on the current Plasma session, saved to ~/mem_baseline.log.
- Submodule vs vendored Thorch.

## Next steps
1. Add the Thorch fork as os/thorch (submodule, pinned).
2. Create the platform adapter module in tandem/ (armada and thorch backends)
   and move every Armada reference behind it.
3. Write tandem-os-session and prove it boots on a Thor.
4. Write tandem-os-tuning from the Armada configs.
5. Write os/build-image.sh and build on the build server.
