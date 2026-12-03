# Container companion

This is the separate, explicitly requested hosted-agent companion. Existing
root notebooks remain prompt-agent demos. Read the microsoft-foundry skill
before changing hosting or deployment, and its VS Code enhancement in VS Code.

- Use the existing Foundry project, registry, model and Application Insights.
- Do not create connections, change roles or provision infrastructure.
- Deployment is gated until an authorized owner supplies the registry link and
  image-pull permissions. Current repository state is not a deployed hosted demo.
- Only create uniquely named `refund-observability-demo-*` hosted agents.
- The runtime owns telemetry export; never configure another provider/exporter.
- Full message capture is off. Never print tokens or connection strings.
- Keep independent authorization and the synthetic ledger. No real payment APIs.
- Local application execution is not proof of Docker or remote trace ingestion.
- All runtime methods are defined in the hosted notebook. Its export cell generates
  `generated/main.py`; do not maintain a second handwritten runtime implementation.
