# Student Evidence Checklist

- [x] Ubuntu Server VM information and authorised lab scope recorded
- [x] SSH keys and Linux workstation connection demonstrated
- [x] SSH port forwarding to loopback-only lab status endpoint demonstrated
- [x] Baseline evidence SHA-256 hashes and chain of custody recorded
- [x] Image analysis and benign re-encoding comparison documented
- [x] Audio analysis and difference windows documented
- [x] Video metadata and manipulated frame analysis documented
- [x] Local hash-manifest integrity and C2PA trust distinction explained
- [x] At least three limitations and two potential false positives discussed
- [ ] Final PDF forensic report and GitHub repository with no sensitive data

## Evidence locations

- Hash inventory: results/hash_inventory.csv
- Chain of custody: worksheets/Chain_of_Custody.csv
- Media analysis matrix: worksheets/Media_Analysis_Matrix.csv
- Image comparison summary: results/image_comparison_summary.csv
- Audio metrics: results/audio_metrics.json
- Video metrics: results/video_metrics.json
- Provenance findings: results/provenance_findings.txt
- Threshold comparison: results/threshold_comparison.csv
- Screenshots: evidence/screenshots/
- Screenshot inventory: evidence/screenshot_inventory.csv
- Lab outputs: evidence/lab_outputs/

## Verification note

The supplied media are synthetic training examples. Pixel differences, audio differences,
frame differences, missing metadata and hash matches are not, individually, proof of
AI generation, deepfake manipulation, authorship or authenticity. The supplied JSON
training manifest is a local hash manifest, not a signed C2PA credential.
