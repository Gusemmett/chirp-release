# Chirp releases

The built software of [Chirp](https://docs.emmettrobotics.com), the synchronised global-shutter camera for motion capture and robotics. This repository holds only releases: the host programs and the camera images. The source is not here.

A new release comes from each nightly build. The newest is always at [Releases → Latest](../../releases/latest).

## Documentation

The full documentation is at **<https://docs.emmettrobotics.com>**.

| Page | What |
| --- | --- |
| [Install the host software](https://docs.emmettrobotics.com/start/install.html) | The install script, its settings, and the update. |
| [The software](https://docs.emmettrobotics.com/start/software.html) | The programs, the data path and the rules of all commands. |
| [First run with no camera](https://docs.emmettrobotics.com/start/first-run.html) | The demo with emulated cameras, step by step. |
| [Update the cameras](https://docs.emmettrobotics.com/operate/update.html) | Put a new camera image on the cameras. |
| [CLI commands](https://docs.emmettrobotics.com/reference/cli.html) | Each command of `chirp`, with its JSON output. |
| [HTTP API](https://docs.emmettrobotics.com/reference/http-api.html) | The API of the daemon. |
| [Fault codes](https://docs.emmettrobotics.com/operate/faults.html) | What to do at each fault code. |

## Install the host software

macOS (Apple silicon or Intel) or Linux (x86_64 or arm64, glibc 2.31 or newer):

```sh
curl -fsSL https://github.com/Gusemmett/chirp-release/releases/latest/download/install.sh | sh
```

The script puts `chirp`, `chirp-mocap`, `chirpd` and the web UI in `~/.local/chirp`, and adds `~/.local/chirp/bin` to the PATH in your shell profile. Run it again to update. Set `CHIRP_INSTALL=<dir>` for another directory, `CHIRP_VERSION=<tag>` for one release, and `CHIRP_NO_MODIFY_PATH=1` to keep your profile as it is.

Try it with no camera: `chirp-mocap demo` (8 emulated cameras, 10 s, a score). Or start the daemon and open the web UI:

```sh
chirp daemon
# in a browser: http://127.0.0.1:8700/ui/
```

## The files of a release

| File | What |
| --- | --- |
| `install.sh` | The install script above. |
| `chirp-host-<os>-<arch>.tar.gz` | The host programs: `chirp/bin/` (`chirp`, `chirp-mocap`, `chirpd`), `chirp/ui/` (the web UI), `chirp/apps/` (the application packages) and `chirp/scenes/` (the emulator scenes of `chirp-mocap demo`). |
| `image-revc-<version>.chirp` | The camera update image. `chirp cam update <camera> --latest` and `chirp cell update --latest` download it from here, with no GitHub account. |
| `chirp-ab-card-revc-<commit>.img.zst` | The SD card image of the camera. Write it with `zstd -dc <file> \| sudo dd of=<card> bs=4M conv=fsync`. |
| `chirp-sd_card-revc-<commit>.img.zst` | The single-slot SD card image (bring-up only). |
| `manifest-rev-c.txt` | The checksums of the files in the camera image. |
| `SHA256SUMS` | The SHA-256 of each file of the release. |

This README is written by the nightly build. Change `tools/ci/release-README.md` in the source repository, not this file.
