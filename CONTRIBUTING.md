# Contributing

Thanks for helping keep the PopNow AI Price Index accurate and transparent.

## Reporting a price discrepancy

If a listed price, credit conversion, or source URL looks wrong or outdated:

1. Open an issue at [github.com/popnow-ai/ai-price-index/issues](https://github.com/popnow-ai/ai-price-index/issues).
2. Include the issue period (for example, `2026-12`), `config_id`, platform, the public pricing page `source_url`, the date you checked it, and the exact listed price or credit rate.
3. Only public self-serve list prices readable without logging in are eligible; promotional discounts, introductory offers, bonus credits, and negotiated enterprise quotes are excluded.

## Frozen snapshots and verification

Published monthly snapshots under `data/` are frozen once released and recorded with their SHA-256 hashes in `manifest.json`. Any post-publication correction is documented under `corrections` in `manifest.json`.

You can verify snapshot integrity locally:

```bash
node -e '
  const crypto = require("node:crypto");
  const fs = require("node:fs");
  const manifest = JSON.parse(fs.readFileSync("manifest.json", "utf8"));
  for (const entry of manifest.periods) {
    const raw = fs.readFileSync(`data/${entry.period}.json`);
    const hash = crypto.createHash("sha256").update(raw).digest("hex");
    if (hash !== entry.sha256) throw new Error(`SHA-256 mismatch for ${entry.period}`);
    console.log(`${entry.period}: OK (${hash})`);
  }
'
```

## License and citation

All dataset files and charts are licensed under [CC BY 4.0](LICENSE). See [CITATION.cff](CITATION.cff) for citation metadata.

For questions about PopNow pricing or products, contact [support@popnow.ai](mailto:support@popnow.ai).
