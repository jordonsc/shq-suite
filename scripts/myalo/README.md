# Myaló job scripts

Scripts that Myaló job definitions run in a clean checkout of shq-suite on a Linux runner. They build. They
never flash, upload or reach a device or anything on the estate's LAN.

## `firmware`

    scripts/myalo/firmware --project <dir> --env <platformio env>

The `firmware` job (cache key `shq-firmware`, the global `python` toolchain) runs this script. For example,
`--project somfy-sdn --env um_tinyc6`.

- **Builds one environment:** `pio run -d <dir> -e <env>` and nothing else. It refuses (exit 2) a directory
  outside the repository or one without `platformio.ini`, an env the ini does not declare, any `-t` / `--target`
  argument, and any other argument. It never runs `upload`, `uploadfs`, `monitor` or any other target.
- **PlatformIO Core is pinned** (`PIO_VERSION` in the script). It is installed once into a venv under
  `$HOME/.myalo-firmware/`, the job's cache, which is kept between jobs that share the cache key. It is reused
  while that version runs. `PLATFORMIO_CORE_DIR` is `$HOME/.platformio`, so platforms, compilers and
  libraries are downloaded once. The packages are installed (`pio pkg install`) before the build, so a
  download failure is not mistaken for a broken build.
- **Outputs** go to `$MYALO_SCRATCH/firmware/`, the job's artefact `firmware`: `firmware.bin`, plus
  `bootloader.bin` and `partitions.bin` where the build produces them, and `size.txt`, which holds
  PlatformIO's RAM/flash summary. When `$MYALO_OUTPUT` is set, the script also writes the job outputs
  `firmware.ram_pct`, `firmware.flash_pct`, `firmware.platformio_cache` (`warm` or `cold`) and
  `firmware.seconds`. Logs go to `$MYALO_SCRATCH/firmware-logs/`.
- **Exit codes:** 0 built; 1 the build failed (a compile or link error, a package, version or board that
  `platformio.ini` names but that does not exist, or no image or size summary); 2 refused arguments;
  100 environment fault (python, pip, a platform or package download, a missing command).
- **Heartbeat:** a `firmware: still …` line every 30 s while PlatformIO installs, downloads or builds.
- **Parallelism:** the build runs `-j 4`, the definition's vCPU. The runner's sandbox neither enforces nor
  reports the vCPU, and PlatformIO would otherwise start one compiler per host core. `FIRMWARE_JOBS`
  overrides the 4. It is never more than `nproc` or a cgroup v2 CPU quota.
- **Reads no secret.** It reaches only PyPI and PlatformIO's package servers, plus the platform URL that a
  project's `platformio.ini` names (the pioarduino releases on GitHub).

To bump PlatformIO, change `PIO_VERSION`. The next job installs the new version beside the old one.
