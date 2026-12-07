# Global Phase 3 Oncology and Biotech Clinical Trial Registry GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Clinical Trials and MedTech Sponsor Directory** (613,819 total rows across global clinical trial sponsors, biopharma phases, and medical device studies on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=global-clinical-trial-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global Phase 3 Oncology and Biotech Clinical Trial Registry GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `nct_id`, `status`, `phase`, `sponsor`, `sponsor_class`, `condition`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/global-clinical-trial-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/global-clinical-trial-v2-lists
* Pricing comparison (FDA 510k Medical Device Clearances Guide 2026): https://specstream.ai/download-fda-510k-medical-device-clearances-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
