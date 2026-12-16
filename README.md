# ICDFA AICS-204 — Generative AI Threats & Deepfake Forensics

## Project Overview

This project documents the ICDFA AICS-204 practical laboratory assessment. It covers controlled examinations of synthetic image, audio and video examples, evidence integrity, provenance awareness and validation exercises.

The work was conducted on an Ubuntu Server virtual machine, with Kali Linux used as a separate workstation for SSH access and file transfer.

## Safety and Scope

- All supplied media are synthetic training examples.
- Detector scores are instructor-authored teaching data, not results from a functioning deepfake detection model.
- No real-world deepfake attribution or authorship determination is claimed.
- Original evidence files were preserved during examination.
- A hash match confirms correspondence with a reference hash; it does not prove authenticity or authorship.
- The status service binds to 127.0.0.1:8765 and must not be exposed to the internet.

## Laboratory Environment

| Component | Configuration |
|---|---|
| Server OS | Ubuntu 26.04.1 LTS |
| Workstation | Kali Linux |
| CPU | 2 vCPU |
| Memory | 4.5 GiB |
| Virtual disk | 40 GB |
| Python | 3.14.4 |
| Pillow | 12.3.0 |
| FFmpeg | 8.0.1 |
| ExifTool | 13.50 |
| Network | VMware NAT |
| SSH | Key-based authentication |

## Project Structure

- `casefiles/` — synthetic examination media and training manifest.
- `evidence/screenshots/` — captured laboratory screenshots.
- `evidence/lab_outputs/` — copies of analysis outputs.
- `evidence/screenshot_inventory.csv` — screenshot inventory.
- `labtools/` — Python laboratory scripts.
- `references/` — study references.
- `results/` — original analysis outputs.
- `tests/` — automated laboratory tests.
- `worksheets/` — chain-of-custody and findings worksheets.

## Lab 1 — Environment and Evidence Integrity

- Prepared the Ubuntu Server virtual machine.
- Configured SSH access from Kali Linux.
- Tested a loopback-only status service through an SSH tunnel.
- Transferred and verified the supplied casefiles archive.
- Created a SHA-256 inventory of nine evidence files.
- Independently verified all nine inventory records.
- Recorded evidence handling in the chain-of-custody worksheet.

## Lab 2 — Image Forensics

Image metadata, dimensions and available properties were examined. The reference image was compared with an edited image, a benign adjustment and a clean JPEG recompression.

| Comparison | Mean absolute pixel difference |
|---|---:|
| Edited image | 3.607 |
| Benign adjustment | 4.9614 |
| Clean recompression | 1.3119 |

The benign adjustment produced a higher difference score than the supplied edited image. Pixel differences and compression residuals cannot independently establish AI generation or malicious manipulation.

## Lab 3 — Audio and Video Forensics

### Audio

Both WAV files were confirmed as 16 kHz, mono, 16-bit audio with a duration of three seconds. A 0.25-second window comparison identified non-zero differences in the 1.50–2.25-second interval. The largest reported difference was 0.292973 at 1.75 seconds.

### Video

The supplied videos were examined as H.264 files at 800 × 480 resolution, 6 frames per second and six seconds in duration. The comparison reported 36 reference frames, 36 query frames and 35 different corresponding frames.

These results identify differences in the supplied synthetic examples. They do not prove AI generation or identify an author.

## Lab 4 — Provenance and Validation

The local SHA-256 provenance check compared nine evidence records against the supplied training manifest. All nine records passed.

The JSON training manifest is not a signed C2PA Content Credential. Local hash verification does not authenticate a publisher, establish authorship or validate a C2PA signature.

The supplied synthetic validation fixture produced these results:

| Threshold | TP | FP | TN | FN | Precision | Recall | FPR | Accuracy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.30 | 5 | 4 | 2 | 1 | 0.5556 | 0.8333 | 0.6667 | 0.5833 |
| 0.50 | 4 | 2 | 4 | 2 | 0.6667 | 0.6667 | 0.3333 | 0.6667 |
| 0.75 | 2 | 0 | 6 | 4 | 1.0000 | 0.3333 | 0.0000 | 0.6667 |

These figures describe only the supplied instructor-authored synthetic scores, not a real-world deepfake detector.

## Verification

The final automated test run completed with five tests passing. The provenance check passed all nine records.

Run the following commands from the project directory:

    python -m unittest discover -s tests -v
    python labtools/provenance_check.py

