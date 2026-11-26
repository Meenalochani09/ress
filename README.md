# ResQLink – Tamil Nadu Statewide Disaster Response Prototype

## GitHub / Vercel deployment
1. Extract this ZIP.
2. Upload the files and folders inside `ResQLink` to the root of your GitHub repository.
3. Import the repository into Vercel using Framework Preset `Other`, Build Command blank, Output Directory `.`.

## Statewide location coverage
- The offline gazetteer contains entries for all 38 Tamil Nadu districts, including district headquarters and the supplied locality rows.
- `data/gazetteer_all_tn.csv` is the editable source; `data/gazetteer_all_tn.json` is used by the serverless extraction API. Keep both synchronized when adding localities.
- District headquarters coordinates are approximate prototype map pins, not verified door-level geocodes. Unknown localities are flagged for officer verification instead of being silently assigned to Chennai.
- The preloaded incident queue, household registry, ward map, and relief stock examples remain Chennai demo data. Other districts show an empty demo queue until a report is submitted; this does not mean there are no real incidents.

## Voice and AI features
- Tamil / English browser speech input and read-aloud support.
- `/api/extract` performs district-aware matching against the 38-district gazetteer and a rule-based urgency extraction.
- Optional `ANTHROPIC_API_KEY` can be configured in Vercel if supported by your existing API workflow.

## Prototype notice
This is a demonstration system, not an official emergency dispatch service. Location pins and sample cases must be validated before operational use. In a real emergency, contact the official emergency services.
