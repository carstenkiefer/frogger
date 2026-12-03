# 🐸 FROGGER

*Face Recognition On Gnome – Made in Germany*

Windows-Hello-style face authentication for Linux: log in, unlock the screen,
and authorise `sudo`, `su` and polkit prompts with your face – on devices with
an **infrared camera**, with a liveness check so that **a photo alone can never
log you in**.

> **Status: alpha.** Field-tested on two laptops (Lenovo Yoga with a strobing
> IR emitter on Ubuntu 26.04, an older Yoga with a constant emitter on
> Ubuntu 24.04), with and without glasses; packaging and installation are
> tested in CI on more distributions. Not yet validated on a broad range of
> IR cameras ([test procedure](docs/HARDWARE-TESTING.md)) – reports from other
> hardware are very welcome. Do not rely on it as the only safeguard yet; the
> password always keeps working. What comes next: [roadmap](docs/ROADMAP.md).

## Highlights

* **IR + blink liveness.** Screens are invisible to IR cameras; printed photos
  cannot blink. See [SECURITY.md](SECURITY.md) for the full threat model.
* **Enrollment you can follow with your eyes closed.** Live steps that wait
  until the camera has seen them, hints ("come closer", "too dark"), sounds,
  and spoken prompts with an optional voice package. `frogger refine` adds
  samples later, e.g. with glasses.
* **GNOME: next to the password field (experimental).** With the
  `frogger-gnome` extension, recognition runs in parallel to the password
  field on the lock and login screen, like a fingerprint reader.
* **No face login from remote sessions.** Locality is derived from
  systemd-logind for the requesting process – SSH users can't ride on your
  face.
* **Safe defaults for fleets.** Devices without an IR camera are refused unless
  an administrator explicitly allows it (`policy.allow_insecure_rgb`), and
  `policy.sensitive_device` forbids it altogether.
* **Pure Rust, free models.** Inference with [tract](https://github.com/sonos/tract)
  (no C++ runtime), models from the OpenCV Zoo (YuNet: MIT, SFace: Apache-2.0)
  – commercially usable, unlike InsightFace or dlib's 68-point model
  ([THIRD_PARTY.md](THIRD_PARTY.md)).
* **16 languages**: English, Deutsch, Français, Español, Português, 日本語,
  中文, 한국어, हिन्दी, Kiswahili, Русский, العربية, Bahasa Indonesia, Bahasa
  Melayu, Ikinyarwanda, Runyankore – chosen from
  `LANGUAGE`/`LC_ALL`/`LC_MESSAGES`/`LANG` of the caller (Runyankore has no
  glibc locale: use `LANGUAGE=nyn`).
* **Depth cameras (experimental):** with an Intel RealSense or another V4L2
  depth camera (`Z16`), `camera.depth.mode = "auto"` additionally rejects
  flat faces; `"required"` demands depth confirmation. Off by default until
  validated on real hardware.
* **SSH, securely:** confirm every use of your SSH keys with your face on
  the laptop (`frogger ssh enable`, `ssh-add -c`), including `sudo` on
  servers via `pam_ssh_agent_auth` – see [docs/SSH.md](docs/SSH.md).
* **Face data sealed to the TPM** (systemd ≥ 254): templates are encrypted
  with a key that only this device's TPM 2.0 chip can unlock.
* **Virtual cameras refused.** v4l2loopback and similar devices, into which
  any program could feed images, are never used by default.
* **Signed package repository** for Debian/Ubuntu and Fedora/RHEL (amd64 and
  arm64), plus `.tar.gz` and an Arch `PKGBUILD` – built and install-tested in
  CI. IR emitters of known cameras are switched on without extra tools.

## Supported systems

| | Status |
|---|---|
| Ubuntu 26.04 LTS (GNOME 50, sudo-rs) / Kubuntu 26.04 (Plasma 6.6) | primary target, `.deb` |
| Debian 13 "trixie" (GNOME 48 / Plasma 6.3) | primary target, `.deb` |
| Fedora, RHEL / AlmaLinux / Rocky 10 | `.rpm`, PAM set up manually (authselect) |
| Arch Linux and derivatives | `PKGBUILD` in `packaging/arch` |
| Ubuntu 24.04 LTS (GNOME 46) | tested on hardware, `.deb` (systemd 255: TPM sealing works since 0.2.3) |
| Debian 12, Ubuntu 22.04, RHEL 9 and derivatives | best effort: packages install and run (tested in CI); [Howdy](https://github.com/boltgolt/howdy) is an established alternative there |
| Other glibc distributions (Gentoo, Void, Slackware, …) | generic `.tar.gz` with `install.sh` / `uninstall.sh` |
| musl-based (Alpine), NixOS | not supported yet |
| CPU | amd64 (x86-64 baseline) and arm64; binaries need glibc ≥ 2.34 |
| Cameras | V4L2/UVC devices (GREY, Y8I, Y10, Y12, Y16, YUYV, UYVY, NV12/NV21, YU12/YV12, MJPG), IR emitters that are always on or strobe, combined RGB+IR laptop cameras. MIPI/IPU6 IR cameras would need a V4L2 bridge such as v4l2loopback, which is refused by default because any program can feed images into it (`policy.allow_virtual_camera`, testing only). |

## Installation

### Package repository (recommended)

FROGGER and the optional voice packages are available from a signed package
repository, so updates arrive with the normal system updates. The
repository always contains the newest release (currently pre-releases).

**Debian / Ubuntu** (amd64, arm64):

```bash
sudo install -d -m 755 /etc/apt/keyrings
```

```bash
curl -fsSL https://carstenkiefer.github.io/frogger/frogger.asc | sudo tee /etc/apt/keyrings/frogger.asc >/dev/null
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/frogger.asc] https://carstenkiefer.github.io/frogger/apt stable main" | sudo tee /etc/apt/sources.list.d/frogger.list
```

```bash
sudo apt update && sudo apt install frogger
```

**Fedora / RHEL** (x86_64, aarch64):

```bash
sudo curl -fsSLo /etc/yum.repos.d/frogger.repo https://carstenkiefer.github.io/frogger/frogger.repo
```

```bash
sudo dnf install frogger
```

dnf asks once to import the signing key. Its fingerprint:

```
6B55 E50D 98F5 7B69 C2E2  E0AE 8FDA ECCA 9C4D 3D6C
```

Compare it with `gpg --show-keys /etc/apt/keyrings/frogger.asc` (Debian/Ubuntu)
or the prompt of dnf before you trust the key.

Spoken prompts (optional, see below): `frogger-voice-de`,
`frogger-voice-en`, … or all freely licensed languages at once with
`frogger-voices-free`.

### Manual download

Alternatively download the package for your architecture from the
[releases](https://github.com/carstenkiefer/frogger/releases) (or the CI
artifacts) and run:

```bash
sudo apt install ./frogger_*_amd64.deb
```

```bash
sudo dnf install ./frogger-*.x86_64.rpm
```

### Setup

```bash
sudo frogger setup
```

`setup` checks the cameras, explains whether the device is suitable, pins the
camera, enables the PAM integration (`pam-auth-update` on Debian/Ubuntu) and
enrolls the invoking user. Enrollment takes 15–30 seconds: look at the
camera, turn your head slightly to both sides, close your eyes for about two
seconds when asked, then **blink slowly** once to verify. Each step waits
until the camera has seen it and repeats the prompt if necessary; a system
sound tells you when to open your eyes again (`--no-sound` turns the sounds
off).

**Spoken prompts (optional):** with your eyes closed you cannot read the
terminal. Install the voice package for your language from
[frogger-voices](https://github.com/carstenkiefer/frogger-voices)
(`frogger-voice-de`, `frogger-voice-en`, …) and FROGGER speaks the
enrollment prompts instead. They are pre-recorded clips – no speech engine
runs on your machine – and live in a separate repository because some of
them have their own licenses. `frogger doctor` shows whether a voice is
installed.

**IR emitter.** Many IR cameras only switch their emitter on after a
vendor-specific UVC command. FROGGER sends it by itself for camera models in
its database (`/usr/share/frogger/ir-emitters.toml`). If `frogger doctor`
reports a dark image for your camera, configure it once with
[linux-enable-ir-emitter](https://github.com/EmixamPP/linux-enable-ir-emitter)
and import the result (the daemon applies it itself afterwards):

```bash
sudo frogger emitter import ~/.config/linux-enable-ir-emitter.toml
```

Then please share it, so that the camera works for everyone without setup –
the output contains only the USB id, the laptop model and the control values:

```bash
frogger emitter export
```

and paste it into a [new issue](https://github.com/carstenkiefer/frogger/issues/new?template=ir-emitter.yml).
The database only takes entries confirmed on real hardware.

### Fedora / RHEL notes

PAM is configured with `authselect` there; create a custom profile and add
`auth [success=end default=ignore] pam_frogger.so` at the top of the `auth`
section of `system-auth` (`frogger pam enable` prints the exact steps).

### Arch Linux

```bash
cd packaging/arch && makepkg -si
```

### Other distributions (generic archive)

```bash
tar xzf frogger-*-amd64-linux.tar.gz
```

```bash
sudo ./frogger-*-amd64-linux/install.sh
```

The installer finds the PAM module directory of the distribution, creates the
`frogger` system user and enables the socket. Remove everything again with
`sudo /usr/share/frogger/uninstall.sh`.

## Tips for reliable recognition

* **Blink slowly.** Liveness requires an open → closed → open eye movement.
  Many laptop IR cameras deliver only 15 frames per second, and emitters that
  strobe light only every second frame – a quick blink (100–150 ms) can fall
  between two usable frames. A slow, deliberate blink (≈ ½ s) is always
  seen. `frogger doctor` shows the measured frame rate of your camera.
* **Distance and posture:** sit at your usual working distance (40–70 cm)
  and look at the screen; enroll in the same position you usually work in.
* **Glasses:** if you usually wear glasses, add samples with them:
  `sudo frogger refine --label glasses` (field test: the similarity with
  glasses rose from 0.48–0.71 to 0.62–0.88). Strong reflections of the IR
  emitter can hide the eyes; if enrollment reports that open and closed eyes
  cannot be told apart, tilt the glasses slightly or enroll without them.
* **Not now?** Look away: when no face is seen for 2 seconds, FROGGER gives
  up and the password prompt appears.
* **Diagnosis:** `frogger test` prints similarity and liveness statistics;
  failed attempts are also logged (`journalctl -u frogger`).

## Usage

| Command | Purpose |
|---|---|
| `frogger doctor` | Cameras, IR detection, policy, daemon and PAM status |
| `sudo frogger setup` | Guided setup |
| `sudo frogger enroll [user]` | (Re-)enroll a face |
| `sudo frogger refine [user] [--label glasses]` | Add samples later – e.g. with glasses, in other light – without starting over |
| `sudo frogger doctor --record FILE` | Record a measurement trace (no images) for a bug report |
| `frogger test` | Try recognition, print similarity scores |
| `frogger list` / `frogger remove` | Manage your face data |
| `sudo frogger pam enable\|disable` | Toggle the PAM integration |
| `sudo frogger gnome enable\|disable` | Face login next to the password field (GNOME extension, package `frogger-gnome`) |

## Desktop integration

**GNOME (GDM + lock screen).** GDM runs only its built-in services
(`gdm-password`, `gdm-fingerprint`, `gdm-smartcard`) and has no slot for an
additional face service. FROGGER therefore runs inside `gdm-password` (via
`common-auth`): select your user / wake the lock screen, look at the camera,
blink slowly – done. If recognition fails, the password prompt appears – after
at most 4 seconds (`auth.service_timeouts`), or after 2 seconds if nobody looks
at the camera (`auth.no_face_timeout_secs`). The first login after boot always
asks for the password so that the GNOME Keyring is unlocked
(`require_password_for_first_login`).

**Experimental:** with the GNOME Shell extension, face recognition runs
*next to* the password field, like a fingerprint reader – the password field
is usable at all times (GNOME 46–50):

```bash
sudo apt install frogger-gnome
```

```bash
sudo frogger gnome enable
```

Log out and in once afterwards. Details and test steps:
[docs/GNOME-SHELL.md](docs/GNOME-SHELL.md).

**KDE Plasma.** SDDM and the lock screen use `common-auth` as well. Plasma
6.3/6.6 starts the PAM conversation of the lock screen when you press Enter on
the empty password field. Plasma ≥ 6.8 has a dedicated, opt-in face
authenticator slot (PAM service `kde-face`). It does *not* contain face
recognition itself – it calls whatever PAM module is configured.
`frogger pam enable` installs `/etc/pam.d/kde-face` for it; enable "Face" in
the lock screen settings.

**Terminal.** `sudo`, `sudo-rs`, `su` and `pkexec` show the prompts from the
PAM conversation ("look at the camera and blink slowly once"). Over SSH, face
authentication is skipped.

## Configuration

`/etc/frogger/config.toml` – see the documented
[example](packaging/config.toml). All keys have secure defaults; unknown keys
are rejected. Fleet policy:

```toml
[policy]
allow_insecure_rgb = false   # default: no face login without IR camera
sensitive_device = true      # forces IR + blink, forbids RGB
```

## Architecture

```
 sudo / su / pkexec / gdm / sddm / kscreenlocker / GNOME extension (gdm-frogger)
        │  libpam
        ▼
 pam_frogger.so ── JSON lines over /run/frogger/frogger.sock ──► froggerd
 (thin client, no ML,            (SO_PEERCRED identity)          │ runs as user "frogger", sandboxed
  relays messages)                                               │ camera (V4L2) → YuNet → align → SFace
                                                                 │ eye calibration → blink challenge
 frogger (CLI) ─────────────────────────────────────────────────►│ templates in /var/lib/frogger
```

| Crate | |
|---|---|
| `frogger-proto` | wire protocol |
| `frogger-i18n` | message catalogs (`i18n/*.toml`, compiled in) |
| `frogger-core` | camera, vision pipeline, liveness (`auth.rs`), locality (`session.rs`), storage |
| `froggerd` | daemon |
| `frogger-cli` | `frogger` command |
| `pam-frogger` | `pam_frogger.so` |

## Building

```bash
sudo apt install build-essential libpam0g-dev libclang-dev
cargo build --release --workspace
cargo test --workspace
packaging/fetch-models.sh                         # downloads + verifies models
packaging/build-packages.sh amd64 target/release  # needs dpkg-deb, rpmbuild
```

Releases and the package repository: [docs/RELEASING.md](docs/RELEASING.md).

## Packaging decisions

* **deb + rpm**: built natively on GitHub's amd64 and arm64 runners with only
  `dpkg-deb`/`rpmbuild`; every package is installed and smoke-tested in Debian
  13, Ubuntu 26.04 and Fedora containers. To save runner time this happens
  for pull requests, release tags and manual runs ("Run workflow"); plain
  pushes to `main` only run lint and tests, docs-only changes nothing. Tags
  `v*` publish a release with `SHA256SUMS`; the signed APT/DNF repository on
  GitHub Pages follows automatically ([docs/RELEASING.md](docs/RELEASING.md)).
* **No Flatpak / Snap.** FROGGER consists of a PAM module loaded by `sudo`,
  GDM and SDDM, a privileged system service and changes to `/etc/pam.d`.
  Flatpak is designed for sandboxed desktop apps and cannot install any of
  that; a Snap would require classic confinement (manual store review) and
  would still have to inject a module from `/snap` into the host's PAM
  stacks. Neither is sensible for an authentication component.
* **No x86-64-v3 build needed.** Debian 13 and Ubuntu 26.04 default to the
  x86-64 baseline (Ubuntu's amd64v3 archive variant is opt-in). The packages
  target the baseline so they run on every amd64 CPU; the inference engine
  detects AVX2/FMA (and NEON on arm64) at runtime and uses optimised kernels
  anyway. A v3-only build would exclude older and low-end CPUs for no
  measurable gain.

## Translations

Catalogs live in [`i18n/`](i18n). Add a language by copying `en.toml`,
translating the values (keep `{placeholders}`) and registering it in
`crates/frogger-i18n/src/lib.rs`; `cargo test -p frogger-i18n` checks
completeness. Native-speaker review of the existing catalogs is very welcome.
The spoken prompts are maintained in
[frogger-voices](https://github.com/carstenkiefer/frogger-voices) – feedback on
the voices and recordings by native speakers are welcome there.

## License

MIT OR Apache-2.0. Models: see [THIRD_PARTY.md](THIRD_PARTY.md).
