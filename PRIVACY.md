# Privacy Policy — ondwave

**ondwave** is built by **Fokk Labs** with zero telemetry.

## 1. Data We Do Not Collect

- We **do not** collect, log, store, or sell your browsing history, search queries, IP addresses, bookmarks, or downloaded files.
- We **do not** include ad SDKs, analytics trackers, or crash-reporting telemetry.

## 2. On-Device Storage

- Tabs, history, bookmarks, offline pages, Vault credentials, and userscripts stay on your device.
- Private tabs use isolated storage and are cleared when closed.

## 3. Network Connections

ondwave connects to the network only when you use a feature that needs it:

- **Web browsing:** Connects to the sites you visit, or through your selected ondwave Veil or Smart-Cloak route.
- **Oryn AI:** Sends only the query and page context needed to answer you.
- **Update checks:** Checks `version.json` and public release metadata on `github.com/fokk-labs/ondwave` for new versions.
- **Live Sports / node manifest:** Fetches public score feeds or signed relay manifests when enabled.

## 4. Device-Wide Veil (Android VpnService)

When you enable **Device-Wide Veil**, ondwave uses Android's `VpnService` to make a local encrypted tunnel for DNS tracker blocking and optional ondwave Veil routing. No traffic is logged or inspected by Fokk Labs.

---

Website: [ondwave.com](https://ondwave.com)
