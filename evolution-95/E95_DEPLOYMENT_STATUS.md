# E95 — deployment status

- **Runtime: not deployed.** The E95 cognitive configuration is not active in any production path. No gateway runtime, MCPGate policy, billing, DNS, customer data or model weights were changed.
- **Static evidence: deployed.** The E95 bundle is live at
  https://clawx.click/evidence/e95-recursive-intelligence-2026-11-18/ and
  https://cainstudio.online/proof/bundle/e95-recursive-intelligence-2026-11-18/.
  The front-of-site E95 panel is live on cainstudio.online, mcpgate.online, clawx.click and both
  investor portals; changelog entries are live.
- **Hugging Face Space: source updated, upload BLOCKED.** `integrations/huggingface-space/static/e95.html`
  and the `E95-HF` banner are committed. No `HF_TOKEN` / `HUGGING_FACE_HUB_TOKEN` is configured on this
  host, so the Space was not uploaded. Do not claim the Space deployment until it is.
- **No production restart was required** for the static evidence.
- `audit.cainstudio.online` has no DNS record; deployment there is BLOCKED.
