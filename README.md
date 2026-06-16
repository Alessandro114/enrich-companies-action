# Enrich Companies — GitHub Action

Enrich a CSV file with company data from **250M+ business records** — revenue, employees, credit score, and financial data from 50+ countries.

## Usage

```yaml
- uses: Alessandro114/enrich-companies-action@v1
  with:
    input: leads.csv
    output: enriched.csv
```

### Full example

```yaml
name: Enrich company data
on:
  push:
    paths:
      - '**.csv'

jobs:
  enrich:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Alessandro114/enrich-companies-action@v1
        with:
          input: data/companies.csv
          output: data/enriched.csv
          country: IT

      - uses: actions/upload-artifact@v4
        with:
          name: enriched-data
          path: data/enriched.csv
```

### With auto-commit

```yaml
      - uses: Alessandro114/enrich-companies-action@v1
        with:
          input: leads.csv
          output: leads-enriched.csv

      - uses: stefanzweifel/git-auto-commit-action@v5
        with:
          commit_message: "Enrich company data"
          file_pattern: leads-enriched.csv
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `input` | Yes | | Path to input CSV file |
| `output` | No | `enriched.csv` | Path to output CSV file |
| `name-column` | No | auto-detect | Column containing company names |
| `country-column` | No | auto-detect | Column containing country codes |
| `country` | No | | Default country filter (ISO code) |

## What gets added

16 columns: `score_revenue`, `score_employees`, `score_score`, `score_grade`, `score_country`, `score_city`, `score_sector_desc`, `vat_number`, `legal_form`, `status`, `founded`, `website`, `phone`, `email`, `postal_code`, `score_id`

## Data coverage

- **250M+ companies** across 50+ countries
- Sources: official government business registries
- Free tier: 50 lookups/month per GitHub Actions runner

## Related

- [enrich-companies (npm)](https://www.npmjs.com/package/enrich-companies) — CLI tool
- [enrich-companies (PyPI)](https://pypi.org/project/enrich-companies/) — Python CLI
- [scala-mcp-server](https://www.npmjs.com/package/scala-mcp-server) — MCP server for AI agents
- [company-lookup](https://www.npmjs.com/package/company-lookup) — Terminal company lookup
- [Score Company Lookup](https://chromewebstore.google.com/detail/score-company-lookup/) — Chrome extension

## License

MIT
