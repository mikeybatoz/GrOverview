# GrOverview

**Plants, spaces and live readings — inside Home Assistant.**

Journal a plant once. Connect it to its room and planter. Keep photos, care events and sensor history together.

**Built by mikeybatoz with extensive assistance from OpenAI Codex.** The foundation was mikeybatoz's existing Home Assistant growing system, AC Infinity reverse-engineering work, Bluelab data collection and BLE6 Node-RED dosing workflows. Codex helped turn that established work and the owner's requirements into this application through code implementation, refactoring, documentation and testing. Third-party projects retain their own credit and licenses.

[![Install GrOverview in Home Assistant](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=572737a2_growerview&repository_url=https%3A%2F%2Fgithub.com%2Fmikeybatoz%2FGrOverview)

[Install GrOverview](https://my.home-assistant.io/redirect/supervisor_app/?app=572737a2_growerview&repository_url=https%3A%2F%2Fgithub.com%2Fmikeybatoz%2FGrOverview) · [Add the repository only](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmikeybatoz%2FGrOverview)

**Experimental beta · 0.21.2-beta.5 · ARM64 and AMD64 · Home Assistant OS**

This is the official installer and support repository. Application development is private. Prebuilt images are downloaded from GitHub Container Registry; Home Assistant does not compile the application on your Pi.

## Install

1. Make a full Home Assistant backup.
2. Click **Install GrOverview** above. If My Home Assistant asks, enter your own Home Assistant address. Confirm adding the GrOverview repository if prompted.
3. On the **GrOverview** app page, select **Install**, then **Start** and **Open Web UI**. The link opens its page; it does not install or restart anything without your action.
4. Select **Install connector & check configuration**, then **Restart Home Assistant** when the check passes. The included connector supplies HA entities, Bluetooth/USB access and recording. No HACS installation is needed.
5. Leave **dosing_locked** enabled. Add your rooms, link sensors and assign plants to their planters.

Installation needs Home Assistant OS with Supervisor, Core 2026.11 or newer, and an administrator account. Home Assistant Container alone has no add-on store. Read [setup, backup and migration details](growerview/DOCS.md) before upgrading an existing installation.

**Manual fallback:** use [Add the repository only](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmikeybatoz%2FGrOverview), or open **Settings → Apps → Install app → ⋮ → Repositories** and add `https://github.com/mikeybatoz/GrOverview`. Then find **GrOverview** and select **Install**. Older HA versions call this **Add-ons → Add-on Store**. If My Home Assistant opens the wrong server, change the instance address at [my.home-assistant.io](https://my.home-assistant.io/).

## Update an existing installation

1. Keep dosing locked off and make a full backup including **Home Assistant and GrOverview**.
2. Open **Settings → Apps → GrOverview → Update** (or **Add-ons** on older versions). If needed, select **Check for updates** on the Apps page.
3. Select **Open Web UI → Update connector & check configuration**.
4. After the check passes, select **Restart Home Assistant** and wait for the journal to reopen.

Your existing journal, photos, sensor history, room/bed links, device settings, pump calibrations and saved recipes stay in place. Do not uninstall or create a new journal. App auto-updates still require the connector/restart step. Cloud journals retain their account/library; a fully offline backup requires downloading the cloud journal first. See [update and backup details](growerview/DOCS.md#updating-without-starting-over).

## What the current development build can do

This feature summary describes the current beta.12 development build. The installer above still downloads beta.5; features added after beta.5 will become installable after their image is published.

| Area | Capabilities |
| --- | --- |
| Plant records | Individual plant IDs, clone relationships, growth stages and history, shared care events, photos, measurements, voice dictation in supported browsers and archiving without deleting records. |
| Rooms and placement | Room/bed designer, assigned plants, equipment and sensor positions, drag/drop plant and light placement, and a rotatable 3D measured-room view. |
| Phone room mapping | Photograph a flat surface, mark a measured rectangle and equipment positions, enter the missing third coordinate, review and apply. Phone drafts recover after reload; the source photo and applied positions join the room journal. |
| Plant Sense and cameras | Scheduled eight-hour snapshots, immediate processing queue for manually added photos, tag-to-plant matching, per-plant crops, visual meter regions and reviewable journal proposals when camera transport and image service are configured. |
| Readings and guidance | Linked Home Assistant and ESPHome sensors, charts and history, lux-to-DLI estimates with saved conversion, bed canopy surveys and stage-based DLI/CO₂/VPD comparisons. Temperature/humidity adjustment guidance uses fresh readings and the user's saved bounds. |
| Lighting workflow | Driver/outlet assignment, watt and estimated intensity cards, driver minimum/maximum calibration, bring-online walkthrough, fixed-load allowances, service issues, position swaps, and persistent per-bed nine-point maps reachable from the GL outlet cards. Available power meters and suitable light readings are required. |
| AC Infinity | Native supported Bluetooth discovery, controller readings, saved profiles and supported controls/settings through Home Assistant Bluetooth or a proxy. |
| Govee | API-key setup through the separate Govee Cloud Integration, available cloud gateway devices, compatible existing BLE entities and leak monitoring/clearing/notifications. Device model, reporting and an HA notification service affect availability. |
| Bluelab | USB serial receiver selection, parsing, reconnect and Home Assistant sensor/entity links; optional Edenic connection. The receiver must be attached to the Home Assistant host and released by other serial software. |
| Power and HVAC | Home Assistant power/outlet readings, eWeLink/SonoffLAN schedules where supported, Broadlink IR learning and supported model profiles. One-way IR commands cannot confirm the appliance state. |
| Reservoirs and dosing | Custom pump/nutrient setup, calibration, recipes, amount sliders, Veg/Flower profiles, previews, unit display and manual/automatic dosing logic inspired by the BLE6 workflow. GrOverview does not need Node-RED for its own dosing engine. Dosing is locked off by default. |
| Cloud and recovery | Optional Google Drive or personal OneDrive journal records, photos and sensor history, with local working cache, retries and recovery controls. Home Assistant still hosts the app, device credentials and connector. |
| Diagnostics | Dedicated issue, stale/missing sensor, camera and connection views; device features depend on upstream integrations and hardware. |

## Integration and beta limits

- GrOverview runs inside Home Assistant OS through Supervisor ingress and its bundled Home Assistant connector. No HACS is required. Upgrading the app image still requires updating the connector and restarting Home Assistant.
- Govee cloud devices require the separate [Govee Cloud Integration](https://github.com/lasswellt/govee-homeassistant); GrOverview uses its API-key setup and does not request a Govee account password. BLE, MQTT and RF sources are distinct routes. Battery data appears only when a source reports it.
- Wyze camera transport and Plant Sense image analysis are not bundled. The camera schedule/journal workflows need a supported camera feed and, for visual analysis, an image-capable service. Local or cloud image findings are observations, not confirmed diagnoses.
- DLI from lux is an estimate based on a selected conversion factor and photoperiod. A nine-point survey is only complete after nine valid measurements. The room model does not simulate airflow or diagnose mold/disease.
- This grow-focused beta does not include Rescue Journal animal workflows, Emporia/BGE bill and tariff comparison, or an MRP module for inventory, purchasing and tax expenses.
- Power schedules and controls depend on the connected Home Assistant integration, supported device/model, online status and available entities. A device appearing in a list does not prove every command or reading works on its hardware.
- The dosing lock blocks GrOverview pump commands; independent Home Assistant automations, old panels, vendor apps and separate Node-RED flows remain outside its control. Keep those disabled until commissioning is complete.
- A cloud-connected journal is backed by that user's selected Google Drive or personal OneDrive library. Local device settings/credentials remain in Home Assistant. For a fully local backup, download all cloud history and photos first.

## Validation evidence

The beta.5 image's historical automated checks and isolated-PC update/recovery evidence are recorded below and in [release notes](growerview/CHANGELOG.md). They do not imply that beta.12 has been packaged, passed the publication workflow, or works with every physical device. Beta.12 remains a development snapshot until the multi-architecture image and public installer are published.

## Get help

[Installation guide](growerview/DOCS.md) · [Changes](growerview/CHANGELOG.md) · [Report a problem](https://github.com/mikeybatoz/GrOverview/issues/new/choose)

Please include your add-on version, HA version, device model and steps to reproduce. Remove passwords, API keys, tokens, photographs and other private records from logs before sharing them.

## Use and ownership

Official releases are free to install for personal and internal organizational use under the [GrOverview license](LICENSE). Redistribution, resale, rebranding and hosted services using the original code need written permission. Share the official installation link instead. This is not an open-source release; third-party components keep their [own licenses](THIRD-PARTY.md).

GrOverview is an independent project and is not affiliated with or endorsed by Home Assistant or the equipment manufacturers.
