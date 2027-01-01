# Changelog

## 0.19.0 - 2027-01-01

- Install Toposync Streaming 0.19.0 with shared flow filters, detector timing and reduced camera processing overhead.
- Back up add-on data before updating. The manual migration for legacy `frigate.*` camera operators still applies.

## 0.18.0 - 2026-12-31

- Install Toposync Streaming 0.18.0 with camera event operators, representative frames and faster home views.
- Back up the add-on data before upgrading. Update dedicated processing servers separately.
- If your flows use legacy `frigate.*` camera operators, [migrate a copy of the configuration](https://github.com/toposync/toposync/blob/toposync-v0.18.0/docs/migracao-operadores-camera.md) before updating. The store does not migrate those flows.

## 0.17.0 - 2026-12-27

- Install Toposync Streaming 0.17.0, with mapped PTZ targeting and continuity across cameras.
- Back up the add-on data before upgrading. Update dedicated processing servers separately.

## 0.16.1 - 2026-12-15

- Install Toposync Streaming 0.16.1.

## 0.16.0 - 2026-12-15

- Install Toposync Streaming 0.16.0.

## 0.15.1 - 2026-12-14

- Install Toposync Streaming 0.15.1.

## 0.15.0 - 2026-12-14

- Install Toposync Streaming 0.15.0 with Automatic person detection for newly added cameras and improved notification photo framing.

## 0.14.0 - 2026-12-12

- Install toposync-streaming 0.14.0, including improved guided camera setup and notification photos that survive a restart.

## 0.13.0 - 2026-12-12

- Install toposync-streaming 0.13.0, with guided camera setup, mapped line-crossing alerts, and improved gesture and panorama handling.
- Update the Toposync icon and include the CPU detection runtime and build tools.

## 0.12.0 - 2026-12-06

- Install toposync-streaming 0.12.0, with installation recovery, authenticated playback, camera navigation and identity curation improvements.
- Back up application data before updating. Upgrade separately installed processing servers separately.

## 0.11.0 - 2026-10-24

- Install toposync-streaming 0.11.0 with passive pipeline inspection, visual sensors, automatic activity history and image sequence playback.
- Include updated camera tracking, streaming fallback and privacy controls.
- Align the application and both add-ons at 0.11.0. Back up application data before upgrading; separately installed processing servers must be updated separately.

## 0.10.1 - 2026-10-18

- Correct the Toposync brand spelling in the store, sidebar, documentation and translations.
- Keep the installed application pinned to `toposync-streaming==0.10.0`; this patch only updates add-on metadata and documentation.

## 0.10.0 - 2026-10-17

- Rename the store and sidebar entry to Toposync Full Application to distinguish it from Toposync Remote Instance.
- Add English and Brazilian Portuguese network descriptions and installation guidance.
- Install `toposync-streaming==0.10.0`, including authenticated remote ingress support and HLS preference for remote connections. Existing full add-on authentication remains unchanged.

## 0.9.0 - 2026-10-16

- Install `toposync-streaming==0.9.0`, keeping the add-on and application versions aligned.
- Include the new PTZ Attention extension in the application bundle.
- Include panoramic region filters, geographic maps, Vision improvements, and updated pipeline and notification interfaces.
- Physical PTZ attention requires explicit configuration and qualification; updating the add-on does not authorize camera movement.
- Back up the data directory before upgrading. Previous attention profiles require explicit review before migration to panoramic profiles.
- Pipeline graphs require schema version 2; export and migrate version 1 graphs before upgrading.
