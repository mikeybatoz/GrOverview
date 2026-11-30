# GrOverview

GrOverview is a Home Assistant application for plant records, measured rooms, linked sensors and equipment workflows. Its connector runs inside Home Assistant; the UI runs through authenticated add-on ingress. The installation does not require HACS or a separate Node-RED runtime for the application's own journal, monitoring or native dosing workflow.

## Development capability snapshot

The current source and owner's deployed build are **0.21.2-beta.12**. The public Home Assistant installer still serves **0.21.2-beta.5**, so features added after beta.5 are not available from that installer until the beta.12 image and public repository metadata are published.

See [the feature guide](DOCS.md), [release changes](CHANGELOG.md), [public installer](https://github.com/mikeybatoz/GrOverview) and private [release status](../RELEASE-STATUS.md). Hardware features depend on the Home Assistant integration, adapter and model they use. Camera vision requires a configured image-capable service; photo observations do not establish a diagnosis.

Not included in this grow-focused build: Rescue Journal animal workflows, Emporia/BGE billing and tariff comparisons, or an MRP module for inventory, purchasing and tax expenses. The measured room model does not simulate airflow or diagnose mold and plant disease.
