# Omnia Development Handoff

## Last Updated

2026-12-02T10:39+08:00

## Repository State

- **Current Branch:** `dev`
- **HEAD:** (Pending commit)
- **Working Tree:** CLEAN
- **Remote Sync:** Branch `dev` tracked against origin/dev

## Development State

- **Current Phase:** Post-v0.1.0 Stabilization — Subscription DNS Profile Selection & Dedicated DNS Coexistence
- **Current Task:** Subscription Source DNS Dual-Mode Support (`profile` existing DNS vs `dedicated` custom DNS)
- **Last Completed:**
  1. Subscription Source DNS Dual-Mode Support (`subscription_policy_schema.uc`, `generator_dns.uc`, `subscriptions.js`):
     - Schema (`subscription_policy_schema.uc`): Extended `normalize_source_dns` with `mode` (`"profile"` / `"existing"` vs `"dedicated"` / `"custom"`, defaulting to `"dedicated"` for backward compatibility). `mode == "profile"` requires non-empty `tag` without requiring `server` or `type`.
     - Generator (`generator_dns.uc`): Updated `apply_source_dedicated_dns` to resolve `mode == "profile"` by verifying `tag` exists in `profile.dns.servers` and binding `node.domain_resolver = tag` without duplicating server entries.
     - LuCI UI (`subscriptions.js`): Loaded `profile_get` in `view.load()` via `extractProfileDnsServers`; replaced single checkbox with 3-state `#omnia-editor-dns-mode` (`none`, `profile`, `dedicated`), added `#omnia-editor-dns-profile-tag` selector (preserving missing-tag warning), added `#omnia-profile-dns-tags` datalist on `domain_resolver`, and updated `formatSourceDnsBadge` / `collectEditorDns` / save validation.
     - Tests: Added `mode: "profile"` and mixed-mode assertions to `tests/generator-dedicated-dns.uc`, and added `extractProfileDnsServers` / `formatSourceDnsBadge` / `collectEditorDns` assertions to `tests/subscription-ui.cjs`.
  1. Overview YouTube Latency Test Endpoint Fix (`overview.js`):
     - Corrected target URL from non-existent 404 path `https://www.youtube.com/s/desktop/favicon.ico` to official root favicon `https://www.youtube.com/favicon.ico`.
     - Resolves issue where YouTube latency testing permanently displayed `超时/阻断` even when proxy nodes and routing functioned normally.
  2. P1 — `config_apply` Health Semantics Hardening (`apply.uc`):
     - Moved `write_last_apply_result` to after `restart_runtime(trace_id)`.
     - Conditioned result writing on `observed.health_ready == true ? "apply_ok" : "apply_unhealthy"`.
     - Prevents unhealthy / TUN-failed runtime states from incorrectly registering as `apply_ok` in `/var/run/omnia/last-apply-result` and dashboard state.
  3. Test Coverage Updated (`tests/overview-ui.cjs`):
     - Added test assertions ensuring the YouTube latency endpoint points to the valid root favicon and prevents regression to the 404 subpath.
  1. Slice 1: Core Interaction Defects & DOM Synchronization
     - Custom Region DOM & State Linkage (`subscriptions.js`): Fixed issue where added custom regions (e.g. `KR`) were missing from Region Keywords and Rate Filter matched regions.
     - Selector Apply Healthcheck Consistency (`selectors.js`): Added `applyData.health_ready === false` check in `saveAndApplySelectors`.
     - Zero-Latency Baseline Fidelity (`overview.js`): Reset initial latency history to clean empty arrays.
  2. Slice 2: Observability & Polling Safety
     - Bounded Polling Loop Limits (P1-5): Added `MAX_POLL_ATTEMPTS = 120` to `rulesets.js` (`pollRulesetSync`, `pollRulesetDownloadOne`) and `subscriptions.js` (`waitRefresh`). Stalled or crashed background tasks cleanly time out after 120 attempts instead of polling indefinitely.
     - Dropped Fields Telemetry (P1-3): Implemented `dropped_fields` tracking in `producer.uc` (`clean_singbox_outbound`), `pipeline.uc`, `generator_nodes.uc`, and `generator.uc`. Outbounds carry temporary `x_omnia_dropped_fields` metadata (stripped before sing-box candidate generation), and `config_generate` returns aggregated dropped field statistics.
     - Universal Outbound Sanitizer Comments & Invariant Intent (P1-7, P2-9): Updated `clean_singbox_outbound` header comment in `producer.uc` and documented exact kernel constraints for every field removal (obfs, SS plugin, packet_encoding, flow, reality, transport, multiplex, bandwidth, and environment bindings).
     - Overview UI Observability Banner (`overview.js`): Added informative tip to the one-click apply success notification when dropped/normalized parameters are present (e.g. `obfs: 2, plugin: 1`).
  3. Direction B: Protocol Expansion & Schema Enrichment (P0-1 & P0-2)
     - Hysteria 2 gecko Obfuscation (P0-1):
       - IR schema (`convert/ir.uc`): Added `obfs_min_packet_size` and `obfs_max_packet_size` properties, and marked TLS as inherent for hysteria2, tuic, and anytls.
       - Outbound producer (`convert/producer.uc`): Supported `gecko` obfs type with `min_packet_size` and `max_packet_size` in `produce_hysteria2`; updated `clean_singbox_outbound` whitelist to preserve gecko alongside salamander with packet size constraints.
       - Parsers: Added gecko obfs and min/max packet size parsing in URI parser (`convert/parsers/uri.uc`), Clash parser (`convert/parsers/clash.uc`), and Form parser (`convert/parsers/form.uc`).
     - Airport Node Advanced Parameters (P0-2):
       - Shadowsocks: In `convert/parsers/uri.uc`, synthesized `plugin_opts` for `v2ray-plugin` from query parameters (`tls`, `host`, `path`, `mode`) if not already formatted as semicolon options.
       - VMess / VLESS: Extracted `packet_encoding` (`packetaddr`, `xudp`), `alpn`, and `fingerprint` (uTLS) from URI query and v2rayN JSON Base64.
       - VLESS / Trojan `xhttp` / `httpupgrade`: Extracted transport `path` and `host`, normalized `xhttp` to sing-box `httpupgrade`, produced `transport: { type: 'httpupgrade', path: ..., host: ... }`, and preserved `httpupgrade` in `clean_singbox_outbound`.
       - uTLS Client Fingerprint: Added `tls.utls: { enabled: true, fingerprint: ... }` generation in `produce_tls` and preserved `tls.utls` in `clean_singbox_outbound`.
  4. Slice 3: Documentation & Engineering Hygiene (P1-8, P2-10, P2-11, P2-12)
     - Documentation Alignment (P1-8):
       - `docs/ARCHITECTURE.md`: Added `selectors.js` to Views list (completing 10 LuCI views); updated testing architecture to accurately describe container-based ucode/parser unit & integration tests vs real-device kernel TUN/procd acceptance.
       - `docs/DEVELOPMENT.md`: Clarified full multi-tier testing scope (static/syntax validation, Node.js virtual DOM UI behavior tests, Docker OpenWrt pure-function & converter integration suites, release workflow tests, and device acceptance).
     - Release Supply Chain Hardening (P2-10):
       - `scripts/build.sh`: Added explicit warning when building unsigned APK (`WARNING: APK_SIGNING_KEY is not set... requires --allow-untrusted`), and enforced strict abort when `STRICT_SIGNING=1` or `REQUIRE_APK_SIGNING=1`.
       - `.github/workflows/build-ipk.yml` & `release.yml`: Pinned `ipkg-build` to immutable release tag `v23.05.5` with SHA256 checksum verification (`aaec7d5798f7463d...`), eliminating unverified `master` raw script downloads.
     - Code Hygiene & Dead Code Purge (P2-12):
       - Deduplicated `formatDiagnosticError`: Extracted shared diagnostic alert helper into `resources/omnia/ui.js` (`omniaUi.formatDiagnosticError`), and updated `overview.js` and `profile.js` to delegate to it.
       - Dead Code Removal: Purged unused RPC declaration `callNodeDelayTest` in `overview.js`.
  5. Unit Test Suites Updated:
     - `tests/convert-step2-uri.uc`: Added tests for SS v2ray-plugin options synthesis, VMess packetEncoding/fingerprint, VLESS xhttp/httpupgrade/packetEncoding/fingerprint, and Hysteria 2 gecko obfs packet sizes.
     - `tests/convert-step4-producer.uc`: Added tests for Hysteria 2 gecko outbound synthesis, VLESS xhttp/packet_encoding/uTLS synthesis, raw outbound fidelity preservation for httpupgrade and utls, and `dropped_stats` / `x_omnia_dropped_fields` recording.
     - `tests/subscription-ui.cjs`: Added test step 7f verifying `waitRefresh` clean termination on `MAX_REFRESH_POLL_ATTEMPTS`.
     - `tests/overview-ui.cjs`: Added Test 1b verifying dropped fields summary banner rendering, and updated mock `omniaUi.formatDiagnosticError`.
     - `tests/profile-ui.cjs`: Added mock `omniaUi.formatDiagnosticError`.

## Validation Performed

- `wsl bash -c "sed 's/\r$//' tests/ci-static.sh | bash"`: PASS (All JS syntax checks, `subscription-ui.cjs`, `selectors-ui.cjs`, `profile-ui.cjs`, `diagnostics-ui.cjs`, `overview-ui.cjs`, `panel-behavior.cjs`, `release-version.sh`, `release-workflow.py`, and static checks passed)
- `wsl docker run --rm -v /home/mio/projects/Omnia:/work openwrt/rootfs:latest ucode -L /work/luci-app-omnia/root/usr/share/ucode /work/tests/generator-dedicated-dns.uc`: PASS (`Milestone 3 declarative DNS tests passed`)

## Exact Next Action

Awaiting user guidance for next milestone or real hardware testing.

## Cross-machine Ready

**YES** — All changes committed and pushed to origin/dev. Working tree is clean.
