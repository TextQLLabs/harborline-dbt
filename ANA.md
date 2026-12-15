# Harborline dbt modeling context

This repository holds a synthetic insurance dbt reference project and its factory
demo workflow. Start with [README.md](README.md), then read
[docs/factory_workflow.md](docs/factory_workflow.md) for modeling requests.

- Raw source: BigQuery `textql-demo.pc_insurance_loss_ratio`, connector **32366**
  in **TQL Liberty Mutual** (org `4c1c46e8-b003-4d63-b37d-c0071822f696`).
- [docs/source_schema.json](docs/source_schema.json) records inspected columns.
  Verify the live schema before extending models.
- Read the existing SQL in `models/` and the test definitions before generating
  new models. [AGENTS.md](AGENTS.md) records the modeling rules.
- Keep the reference pipeline intact. Daily, CDC, and legacy inputs are reserved
  for requested demo extensions.
- Model files contain dbt Jinja. An ontology attachment does not establish that
  their output tables exist; confirm a successful warehouse build first.
- The monthly mart groups current balances by loss month. The payment ledger
  and claim master's reported paid balances are separate measures.
