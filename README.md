# Antioch Municipal Commercial Building Permits CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Commercial Building Permit v2 Directory** (1,388,727 total rows across US municipal commercial and industrial building permit lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Antioch Municipal Commercial Building Permits"
```

## Sample Schema

Columns: `permit_number`, `metro_label`, `state_name`, `country_name`, `type_label`, `work_type`, `status_label`, `value_display`, `issued_date`, `contractor`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-building-permit-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
