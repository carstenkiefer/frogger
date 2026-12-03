# Roadmap

Plans, not promises – priorities change with field-test results. Security
fixes always come first.

## Done

**0.4.0**
* **GNOME Shell extension** (experimental): `frogger-gnome` runs face
  recognition in parallel to the password field on the lock screen and in
  GDM (PAM service `gdm-frogger`, two retries per prompt) – see
  [GNOME-SHELL.md](GNOME-SHELL.md). Installs and activates on GNOME 46
  (Ubuntu 24.04); the field test of unlocking on GNOME 46 and 50 is
  pending.
* **Camera database of IR emitter controls** (`ir-emitters.toml`): known
  cameras need no linux-enable-ir-emitter. It starts empty – there is no
  public collection of confirmed values – and grows from
  `frogger emitter export` reports.
* Signed APT/DNF package repository on GitHub Pages.

**0.3.0**
* Spoken enrollment prompts from optional voice packages
  ([frogger-voices](https://github.com/carstenkiefer/frogger-voices)).
* Live hints during enrollment ("come closer", "keep your face centred",
  "too dark") and `frogger refine` (add samples later, e.g. with glasses).
* The camera stops as soon as the PAM client disconnects (also Ctrl+C in
  sudo).
* `frogger doctor --record`: measurement traces without images.
* Virtual cameras (v4l2loopback etc.) are refused; threat model in
  SECURITY.md.

## 0.5

**Liveness hardening** (no new models)
* **Head-turn parallax (active, optional):** during a head turn the nose
  tip moves differently from the plane of eyes and mouth corners; a flat
  print cannot produce this. Field data (one laptop, three recordings):
  residual 0.10–0.18 eye distances for a real head turn vs. 0.02–0.06
  noise. Without a head turn there is no signal, so this becomes an optional
  challenge (`liveness.mode = "blink+turn"`, automatic on sensitive
  devices), not a passive check. Targets the "print with cut-out eyes"
  attack. Needs traces of moved and bent prints before the threshold is
  fixed.
* **Emitter shading check:** compare lit and unlit frames of a strobing
  emitter; a 3D face shows distance falloff and shading (nose tip brighter
  than cheeks), a print is nearly uniform. Only after real-world traces
  show it separates reliably (another project measured a related approach
  and rejected it).
* **Random challenge as fallback** (turn head) when the passive checks are
  inconclusive, instead of failing.
* ~~Corneal glint check~~ (dropped for now): on a 640×360 IR camera the eye
  is only a few pixels large and no corneal glint is measurable (traces:
  peak 5 grey levels above the eye region); glasses produce strong
  reflections that say nothing about liveness. Revisit for higher-resolution
  cameras.

**Test data** (see [policy](#test-data-policy))
* Liveness checks operate on recorded measurements (`doctor --record`), so
  regression tests run on traces without images.
* First synthetic sequences (freely licensed 3D heads under simulated IR
  light, plus the same heads as flat prints).

**Desktop**
* GNOME extension: field test on GNOME 46 and 50; optional
  confirmation after recognition (unlock only after a key press).
* Talk to the GDM developers about a native face slot (like `kde-face` in
  Plasma 6.8), which would make the extension unnecessary.

**Voices**
* The voices CI checks completeness against the prompts of a given FROGGER
  version; recordings by native speakers replace the generated clips,
  starting with the languages whose clips are licensed for non-commercial
  use only (Meta MMS).

## Later

* **Attention option** (like Face ID): unlock only with open eyes looking at
  the screen – protects against holding the laptop up to a sleeping person.
  Candidate models: MediaPipe iris landmarks or the OpenVINO gaze model
  (both Apache-2.0), to be validated on IR images.
* Optional TPM PCR 7 (Secure Boot state) binding of the template key, with
  re-sealing guidance for firmware updates.
* Duress gesture (e.g. keeping the eyes closed) that refuses the match and
  disables face login until the next password login.

## Not planned

* Pretrained anti-spoofing CNNs: mostly trained on RGB, generalise poorly
  to unknown IR hardware, and their training data is usually licensed for
  non-commercial use only.
* Pulse detection from video (rPPG): needs 5–10 s, too slow for a login.
* Storing the user's password to unlock the keyring: face login must never
  reveal the password.

## Test data policy

* **No real face images or recordings in this repository** – not even of
  maintainers with consent. Face images are biometric data (GDPR Art. 9),
  cannot be removed from Git history, and public IR images of a person are
  exactly the material needed for an IR-print attack against them.
* The repository contains **derived measurements** (JSON/CSV) from which no
  face can be reconstructed, and **synthetic** data with a free license.
* Raw recordings stay local or in private, encrypted storage with documented
  consent; only measurements extracted from them are published.
* Public anti-spoofing research datasets are used locally only and only if
  their license permits it; they are never redistributed.
* Printed photos used for attack tests are shredded afterwards.
