# AICS-204 Case Findings

## Case identification
- Student ID: AICDF-26-16779
- Case ID: AICS204-TRAINING-CASE-01
- Date: 5 December 2026 (WAT)
- Analyst: SHAMSU WADA
- Evidence source: Supplied ICDFA AICS-204 synthetic training package.
- Environment: Ubuntu Server 26.04.1 LTS, VMware NAT, Kali Linux workstation.

## Evidence inventory and preservation
- Evidence directory: casefiles/
- Inventory: results/hash_inventory.csv
- Chain of custody: worksheets/Chain_of_Custody.csv
- Evidence files inventoried: 9
- Original archive SHA-256: 73caa4f1c5e301cdb1a327ef2c0e2d2bf5028fcc200666fce9345d13a9800561
- Archive transfer hash matched; all 42 archive entries passed unzip integrity testing.
- Original evidence files were retained; analysis outputs were stored separately.
- All 9 evidence hashes and file sizes independently matched the inventory.

## Tools and examination methods
Python 3, SHA-256, sha256sum, ExifTool, FFmpeg/ffprobe, Pillow and supplied laboratory scripts.

Commands included:
- sha256sum casefiles/image_reference.png
- exiftool casefiles/image_reference.png
- ffprobe -v error -show_streams casefiles/audio_reference.wav
- ffprobe -v error -show_format -show_streams casefiles/video_reference.mp4
- python labtools/provenance_check.py
- python -m unittest discover -s tests -v

## Image findings — E01
- Reference: casefiles/image_reference.png
- SHA-256: 746d8a6050aa4d0a9d7c7e8261fccef18e54e91b4406057ec3bd137bb84f4189
- Resolution: 800 × 480.
- No camera make/model or GPS metadata was observed.
- Mean pixel differences: edited comparison 3.607; benign adjustment 4.9614; JPEG recompression 1.3119.
- The benign adjustment produced a higher difference than the edited comparison.
- Pixel differences and missing metadata do not prove AI generation or manipulation.

## Audio findings — E02
- Reference: casefiles/audio_reference.wav
- SHA-256: d72ba7c99418eacd46100c64326498f0e2161d60f0ea9d9cb9b319823dfad162
- WAV PCM, 16-bit, mono, 16000 Hz, 3 seconds.
- Differences occurred between 1.50 and 2.25 seconds.
- Largest RMS difference: 0.292973 at 1.75 seconds.
- The difference does not prove voice cloning or AI generation.

## Video findings — E03
- Reference: casefiles/video_reference.mp4
- SHA-256: 2baa0764d43d5986db32ed5d9d41d3c90fb972210226450480af63fd31762ebe
- H.264, 800 × 480, 6 fps, 6 seconds.
- 36 reference frames and 36 query frames; 35 corresponding frames differed.
- Frame differences do not independently prove deepfake manipulation.

## Provenance findings
- The local JSON training manifest passed verification for all 9 records.
- The independent image reference hash matched.
- The JSON manifest is not a signed C2PA credential.
- No C2PA signature verification was performed because suitable C2PA tooling was unavailable.
- Hash matching supports integrity comparison, not authorship or source authenticity.

## Synthetic validation results
- Threshold 0.30: precision 0.5556, recall 0.8333, FPR 0.6667, accuracy 0.5833.
- Threshold 0.50: precision 0.6667, recall 0.6667, FPR 0.3333, accuracy 0.6667.
- Threshold 0.75: precision 1.0000, recall 0.3333, FPR 0.0000, accuracy 0.6667.
- These results apply only to the supplied 12-row synthetic fixture, not real-world detector performance.

## Limitations and alternative explanations
1. Pixel differences cannot identify the cause of image changes.
2. Missing metadata is not proof of manipulation.
3. Audio differences do not establish voice cloning.
4. Video frame differences do not establish deepfake generation.
5. Hash matches do not prove authorship or authenticity.
6. The synthetic validation fixture is too small to support real-world performance claims.
7. Benign image adjustment produced a higher pixel difference than the edited comparison.
8. JPEG recompression produced a non-zero difference.
9. Encoding, compression, alignment and ordinary editing can produce false positives.

## Confidence and conclusion
- Image: Limited confidence that pixel values differ; cause undetermined.
- Audio: Limited confidence in the measured difference interval; cause undetermined.
- Video: Limited confidence in the frame differences; cause undetermined.
- Provenance: High confidence that 9 hashes matched the supplied local manifest; no conclusion about publisher authenticity or C2PA credentials.

Overall conclusion: The examination documented technical differences and verified the supplied local hash manifest. The available evidence is insufficient to conclude that any examined media was AI-generated, a deepfake, maliciously manipulated or authentic.

## Recommendations
- Preserve original files and recorded hashes.
- Obtain independently authenticated source files and acquisition records.
- Corroborate findings using contextual and independent evidence.
- Record tools, versions, commands and outputs.
- Use a suitable verifier if signed C2PA credentials become available.# AICS-204 Case Findings Template

- Student ID:
- Case ID:
- Date, time (WAT) and analyst:
- Evidence source and authorization:
- Original filename, hash, size:
- Acquisition and storage:
- Preservation actions and tools:
- Hypothesis and alternative explanations:
- Examination steps and exact commands:
- Observed metadata and artifacts:
- Reference comparison evidence:
- Synthetic media indicators and counter-indicators:
- Reliability and false-positive considerations:
- Confidence level (with rationale):
- Conclusion: original, edited, inconclusive or insufficient evidence:
- Escalation and recommended verification:
