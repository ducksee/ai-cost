# AI Cost Metadata

Public JSON catalogs for AI provider and model pricing metadata.

## Files

- `model_metadata_catalog.json` — model aliases, provider mapping, token pricing, and sparse multi-dimensional `pricing` IR (context tiers, service tiers, cache TTLs, region/reasoning rates).
- `provider_metadata_catalog.json` — provider aliases and display metadata.
- `one_api_prices.json` — MartialBE one-api compatible flat ratio export.
- `pricing_conformance_tests.json` — cross-language golden test vectors for the `pricing` IR calculator.
- `metadata_manifest.json` — published file hashes, schema versions, and counts.

## Stable Raw URLs

```text
https://raw.githubusercontent.com/ducksee/ai-cost/main/model_metadata_catalog.json
https://raw.githubusercontent.com/ducksee/ai-cost/main/provider_metadata_catalog.json
https://raw.githubusercontent.com/ducksee/ai-cost/main/pricing_conformance_tests.json
https://raw.githubusercontent.com/ducksee/ai-cost/main/metadata_manifest.json
```

The generation scripts are intentionally kept outside this public repository.
