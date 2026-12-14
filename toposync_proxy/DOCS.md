# Toposync Remote Instance — Setup

[Guia em português](https://github.com/toposync/toposync-homeassistant-addon/blob/main/toposync_proxy/DOCS.pt-BR.md)

This add-on connects to Toposync already installed elsewhere. It does not install the application, copy its data or manage its updates. You do not need the full application add-on. “Remote” also includes another virtual machine on the same physical host.

## Prepare the remote Toposync server

Use Toposync **0.10.0 or newer**, containing the authenticated ingress proxy endpoint `/api/auth/ingress-proxy`. The add-on checks this contract before forwarding each request, including WebSocket connections. A version number alone does not establish support; a build without the endpoint or without the token configuration is rejected.

Before enabling hybrid authentication, open Toposync directly over a protected connection and create a local owner account. Keep this account for recovery when Home Assistant is unavailable. Hybrid mode disables first-time account creation through direct access.

Generate a dedicated proxy credential on a trusted computer:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(48))'
```

Treat the output as a password. Configure the remote Toposync process or container with:

```yaml
environment:
  TOPOSYNC_AUTH_MODE: home_assistant_hybrid
  TOPOSYNC_AUTH_INGRESS_PROXY_TOKEN: "${TOPOSYNC_INGRESS_PROXY_TOKEN}"
  TOPOSYNC_AUTH_INGRESS_TRUSTED_IPS: "${TOPOSYNC_INGRESS_PROXY_SOURCE}"
  TOPOSYNC_STREAMING_HLS_PUBLIC_MODE: proxy
  FORWARDED_ALLOW_IPS: ""
```

`TOPOSYNC_INGRESS_PROXY_TOKEN` is the generated credential. `TOPOSYNC_INGRESS_PROXY_SOURCE` is the exact peer address observed by Toposync for this proxy connection, which may be the Home Assistant host, a Docker gateway, or a local HTTPS reverse proxy after network translation. Use only the addresses needed by this deployment, comma-separated; do not use `*` or an entire network. Token validation remains required even when several clients share that peer address.

`FORWARDED_ALLOW_IPS: ""` prevents Uvicorn from replacing the connection's peer address with a client-supplied forwarded address. If another HTTPS reverse proxy sits before Toposync, it must route the configured remote hostname to Toposync and preserve `X-Forwarded-Host`, `X-Forwarded-Proto`, the three Home Assistant identity headers, `X-Ingress-Path`, and `X-Toposync-Ingress-Token`, and must not log credentials or signed media queries. Configure that proxy's own trust boundary deliberately. Restrict backend network access to the intended entry points.

The Home Assistant panel is administrator-only. Ingress identities receive the existing Toposync `owner` role by default; they are not a copy of Home Assistant's permission model. This release does not provide individual role mapping or support opening the panel to non-administrators.

## Configure the add-on

In the add-on store, install **Toposync Remote Instance** from this repository. Open **Configuration**, fill in the two required fields below, and save before starting. Both fields start empty because the address and credential belong to your deployment.

| Option | Description |
| --- | --- |
| **Remote instance address** (`server_url`) | The server origin, for example `https://toposync.example.com:8443`. Toposync must be served at `/`. No username, password, additional path, query or fragment. |
| **Remote instance access token** (`proxy_token`) | The same dedicated credential configured in `TOPOSYNC_AUTH_INGRESS_PROXY_TOKEN`; 32–256 letters, digits, underscores or hyphens. |
| **Local trust certificate** (`trusted_certificate`) | Optional public PEM filename, for example `local-ca.pem`, in this add-on’s dedicated configuration folder. Empty uses only system authorities. |
| **Allow HTTP over an encrypted private tunnel** (`allow_http`) | Default `false`. Enable only when HTTP travels through an existing encrypted private tunnel. An ordinary local network does not encrypt this credential. |

Use an address reachable **from the add-on**, not just from your browser. `localhost` refers to the proxy container, not another virtual machine or the Docker host. Running both virtual machines on the same physical server does not change this rule.

HTTPS verifies the chain, expiration and server name. System certificate authorities remain trusted when a local certificate is configured. There is no option to disable verification. For an existing private encrypted tunnel, HTTP is available through the explicit `allow_http` option.

### Local certificates without a custom image

The browser-to-Home-Assistant connection and the add-on-to-Toposync connection are separate TLS connections. A certificate trusted by your browser is not automatically trusted inside the add-on. Configure the remote HTTPS hostname so it resolves **inside the add-on container** and matches the certificate’s subject alternative name; a public domain is not required.

1. Obtain the public certificate of your local certificate authority, or the public self-signed server certificate, through a trusted channel. Verify its fingerprint independently. Never copy a private key or automatically trust a certificate retrieved from an unverified connection.
2. Using an existing file-management tool that exposes application configuration folders, put `local-ca.pem` in this add-on’s own folder under `/app_configs/<installed-addon-slug>/` (older installations expose `/addon_configs/<installed-addon-slug>/`). Use the installed slug shown by Home Assistant, including its repository prefix. This folder is mounted read-only as `/config` inside the proxy. It is not Home Assistant’s main configuration folder.
3. Set **Local trust certificate** to `local-ca.pem`, save and restart the add-on. Only a filename is accepted: no absolute paths, subdirectories or symbolic links. The file must contain only public PEM certificate blocks, at most 1 MiB. Multiple certificate blocks are allowed for an intentional trust transition.
4. Open the panel. Keep the dedicated proxy token, trusted peer address and Home Assistant identity configuration unchanged; trusting a certificate does not grant application access.

The dedicated configuration mount requires a Supervisor with public add-on configuration support, introduced in November 2023. The manifest uses `addon_config`, also accepted as the older alias of `app_config` by current Supervisor. It never mounts all application folders or Home Assistant’s configuration. See [Home Assistant configuration](https://contributors.home-assistant.io/apps/reference/configuration/#folders) and [the dedicated-folder introduction](https://developers.home-assistant.io/blog/2023/11/06/public-addon-config/).

At each start, the proxy validates the chosen file and builds `/run/nginx/trusted-certificates.pem` from system authorities plus the configured public certificates. The file stays outside the image, so image updates retain your configuration without a custom build. Nginx still verifies [upstream TLS](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_trusted_certificate).

For renewal under the same authority, update the server’s certificate and complete chain normally. For a new authority or a renewed self-signed certificate, update the PEM file through the trusted channel and restart the add-on. During a planned authority transition, the PEM may temporarily contain both public authorities; remove the retired authority after the server switches and restart again. Expired server certificates and wrong hostnames remain rejected.

An invalid file stops startup with a `trusted_certificate` error. Correct or restore that file and restart. Clearing the option restores system-only trust and works only if the server is trusted by that store. Keep direct local Toposync access for recovery; never bypass TLS to recover panel access. Include the dedicated configuration folder in the add-on backup and verify the file after restoration.

Start the add-on, select **Open Web UI**, and optionally enable **Show in sidebar**. Its sidebar entry is **Toposync Remote**, distinct from **Toposync Full Application**. Configuration labels follow the Home Assistant language (English or Brazilian Portuguese); connection errors follow the browser’s primary language (Portuguese or English fallback). Home Assistant does not support translating the add-on name or sidebar title through these translation files, so both names remain in English. No host ports need to be published. The proxy accepts interface requests only from the Supervisor at `172.30.32.2`, with a valid Ingress path and user identity. It does not need Supervisor or Home Assistant API access. Home Assistant authorization headers and cookies are not forwarded; only Toposync session cookies are retained, with cookie paths restricted to the Ingress prefix.

### Moving from a local build to the store

Check that the store version exposes `trusted_certificate`. The official 0.15.0 release lacks this option. Keep direct owner access and back up the old app, its options and the remote server separately. Install the repository version as a separate app and use **its** configuration folder. Copy only the public certificate in PEM format with a `.pem` name. Verify its SHA-256 fingerprint independently. Enter the dedicated credential privately. For an IP address, the tested certificate has both IP and DNS entries for that address. Prefer a resolvable DNS name covered by the certificate. An HTTP origin cannot use this field.

Stop the local proxy before starting the store app. Check the panel after a restart, replace old bookmarks and verify the repository in the store. If the panel fails, stop the new proxy and restart the old one with its original settings. Keep the local copy until access and recovery have been verified.

## Files and live video

HTTP requests, query strings, signed HLS URLs, uploads, downloads, byte ranges and WebSockets are forwarded. Uploads are limited to 1 GiB; active streams have a one-hour inactivity timeout. No application response cache is enabled. Absolute and relative redirects retain the Ingress prefix.

Use HLS for video inside Home Assistant. RTSP and WebRTC media transport require their own network configuration and are not tunneled by this HTTP add-on. The browser should reach HLS through Home Assistant, without needing direct access to the Ubuntu address. Validate live camera playback on the actual installation before relying on remote viewing.

## Errors and recovery

- **Access denied:** verify the matching proxy credential, allowed source address and current Home Assistant user. Reopen the panel after signing in to Home Assistant. Missing identity is never replaced with a default user.
- **Connection unavailable:** check the server URL, network, DNS, HTTPS certificate and authenticated ingress proxy support. A server without the required endpoint is rejected.
- **Configuration error in the add-on log:** the message names the invalid field and its requirement. Correct it in Configuration, save and restart. File access or malformed configuration produces a separate message. Option values are deliberately excluded from errors.

DNS is resolved during requests and refreshed after 30 seconds. The proxy starts even when the destination is unavailable and reconnects when it returns. The container health check tests only the local proxy, so a stopped Ubuntu server does not cause restart loops.

Request and Nginx error logs are disabled to avoid recording session credentials or signed URLs. The browser messages provide the basic connection/authentication diagnosis. Inspect the external server's protected diagnostics when more detail is needed, without enabling request logs that expose credentials.

Rotate the credential by changing it on the external server and in the add-on options, then restarting the affected services. Access through the panel will be unavailable while the values differ; direct Toposync login remains available. Back up the add-on options securely: the backup contains the credential.

Stopping, updating or uninstalling this proxy does not stop Toposync pipelines or remove external data. Back up the remote Toposync data separately. Configure the Toposync Home Assistant extension with its own Home Assistant URL and API credential; the proxy does not export the Supervisor token or configure entities. Samba, GPU setup and media servers remain part of the external deployment.
