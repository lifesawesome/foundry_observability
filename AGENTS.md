# Refund observability demo

- This is a notebook-driven Foundry prompt agent, not a hosted agent.
- Reuse the configured project, deployment and linked Application Insights.
- Only create uniquely named `refund-observability-demo-*` agents. Do not modify other agents or infrastructure.
- Refund execution must remain a synthetic local ledger; never connect real payment systems.
- The baseline intentionally injects a tenfold amount defect. Label it clearly; never use its instructions or unguarded ledger in production.
- Keep authorization outside model-controlled arguments. Enforce exact amount, invoice, approval and duplicate checks before ledger writes.
- Keep message-content capture off by default. Never print tokens or telemetry connection strings.
- Keep each workshop notebook self-contained: application functions are visible definition cells, defined once per notebook, not imported from local helper modules.
- Generate the hosted container entry point from tagged notebook cells. Do not maintain a second handwritten runtime implementation.
- Execute the affected notebook to validate changes. Keep the workshop free of separate test suites.

If you are in VS Code, read the vscode-microsoft-foundry skill first.
