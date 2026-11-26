# Privacy Policy — FokkNox Browser

**FokkNox Browser** is built by **Fokk Labs** around a strict zero-telemetry architecture.

## 1. Data We Do Not Collect
- We **do not** collect, log, store, or sell your browsing history, search queries, IP addresses, bookmarks, or downloaded files.
- We **do not** include third-party advertising SDKs, analytics trackers, or crash-reporting telemetry SDKs.

## 2. On-Device Storage
- Tabs, history, bookmarks, offline pages, Sovereign Vault credentials, and userscripts are stored locally on your device.
- Incognito / Private tabs use isolated storage and are cleared when closed.

## 3. Network Connections
FokkNox only initiates external network connections when you explicitly use a feature that requires one:
- **Web browsing:** Connects to the websites you visit (or through your selected Fokk Mesh / Smart-Cloak route).
- **Fokk AI:** Sends only the active query and selected page context required to generate your requested answer.
- **Update checks:** Periodically checks `version.json` and public release metadata on `github.com/fokk-labs/fokknox` to notify you of new versions.
- **Live Sports / Node Manifest:** Fetches public live score feeds or signed relay node manifests when enabled.

## 4. Device-Wide Mesh (Android `VpnService`)
When you explicitly enable **Device-Wide Mesh**, FokkNox uses Android's `VpnService` to establish a local encrypted tunnel for DNS tracker blocking and optional Fokk Mesh routing. No traffic is logged or inspected by Fokk Labs.
