# Changelog

## 0.19.0 - 2027-01-01

- Align Remote Instance with Toposync 0.19.0. Update the external server separately.

## 0.18.0 - 2026-12-31

- Align Remote Instance with Toposync 0.18.0. Update the external server separately.

## 0.17.0 - 2026-12-27

- Align the Remote Instance add-on with Toposync 0.17.0. Update the external server separately.

## 0.16.1 - 2026-12-15

- Align the Remote add-on with Toposync 0.16.1.

## 0.16.0 - 2026-12-15

- Align the Remote add-on with Toposync 0.16.0.

## 0.15.1 - 2026-12-14

- Trust a verified public PEM file from the app's own configuration folder with `trusted_certificate`. HTTPS verification stays enabled. Existing installations keep system trust by default.
- When moving from a locally built proxy, follow the migration steps in Documentation before retiring the old panel.

## 0.15.0 - 2026-12-14

- Align the Remote Instance add-on with Toposync 0.15.0.

## 0.14.0 - 2026-12-12

- Align the Remote Instance add-on with Toposync 0.14.0.

## 0.13.0 - 2026-12-12

- Update the Toposync icon and align the Remote Instance add-on with Toposync 0.13.0.
- Update the external Toposync instance separately.

## 0.12.0 - 2026-12-06

- Align the Remote Instance add-on with Toposync 0.12.0. The add-on does not update the external Toposync instance.

## 0.11.0 - 2026-10-24

- Align the Remote Instance add-on version with Toposync and the Full Application add-on.
- Retain authenticated ingress, verified HTTPS, streaming and WebSocket forwarding. This release does not install or upgrade the external Toposync server.

## 0.1.2 - 2026-10-18

- Correct the Toposync brand spelling in the store, documentation, translations and connection errors.
- Shorten the sidebar title to Toposync Remote; the store name remains Toposync Remote Instance.

## 0.1.1 - 2026-10-17

- Use absolute setup-guide links so English and Portuguese documentation opens from the Home Assistant store and Documentation tab.

## 0.1.0 - 2026-10-17

- Add an ingress-only proxy for a remote Toposync instance on amd64 and aarch64.
- Require authenticated ingress proxy support, preserve Home Assistant user identity and retain direct Toposync login.
- Forward files, HLS, streaming responses and WebSockets with verified HTTPS.
- Distinguish the remote instance from the full application in the store and sidebar.
- Translate configuration and connection errors into English and Portuguese.
- Support HTTPS virtual hosts and give actionable startup errors without exposing option values.
