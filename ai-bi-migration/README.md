# AI/BI Migration

Assets and utilities supporting migration of Tableau and Power BI reports to Databricks AI/BI.

## Overview

This category holds solutions used during AI/BI migration engagements — converting existing
BI estates (Tableau workbooks, Power BI semantic models and reports) into Databricks AI/BI
dashboards, Unity Catalog metric views, and Genie spaces.

Migration is primarily driven through Genie Code (`/importBI`). The assets here support that
workflow: assessment of an existing report portfolio, conversion helpers, and post-migration
review of the generated metric views and dashboards.

## Structure

```
ai-bi-migration/
└── README.md
```

Projects will be added as subdirectories. Each subdirectory should contain its own `README.md`
describing purpose, prerequisites, and usage.

## Contributing

Follow the repository [contribution guidelines](../CONTRIBUTING.md). In particular:

- Use lowercase-with-hyphens naming for directories and files.
- Include a `README.md` in every project directory.
- Use synthetic data only — no customer data, PII, or proprietary information.
- No credentials, tokens, or passwords in committed code.
- Acknowledge any third-party licenses.

## Related

- [`data-warehousing/pbi-aibi-converter`](../data-warehousing/pbi-aibi-converter) — Power BI to AI/BI converter, deployable as a Databricks App.
- [`data-warehousing/dbrx-business-semantics`](../data-warehousing/dbrx-business-semantics) — business semantics and metric view patterns.

## Support

Reach out to the Regional SMEs (AMER, APJ, EMEA) listed in the repository
[README](../README.md) for guidance on AI/BI migration engagements.
