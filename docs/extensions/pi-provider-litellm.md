## pi-provider-litellm
- **Install:** `pi install npm:pi-provider-litellm@x.x.x`
- **Purpose:** Registers LiteLLM proxy models in Pi, adds metadata such as context size and pricing, and exposes supported decision routes as classifier models.
- **Login:** Use `/login litellm` for API-key or supported LiteLLM SSO login. For proxies using LiteLLM JWT auth with an external OpenID Connect identity provider, configure `litellm.providers.litellm.oidc` in global Pi settings to enable direct browser login (authorization code + PKCE); the IdP needs a public client with a loopback redirect, and the browser must run on Pi's machine. See the [upstream direct OIDC setup](https://github.com/balcsida/pi-provider-litellm/blob/v4.0.1/README.md#direct-oidc-login).
- **Backup fallback:** Manual auth editing should not normally be needed, but keep this short `auth.json` excerpt as a future fallback/backup reference:
```
"litellm": {
  "type": "oauth",
  "access": "redacted-token",
  "refresh": "",
  "expires": 253402300799000,
  "baseUrl": "https://litellm.redacted.com"
}
```
- **Note:** The `expires` field does not matter for static API keys.
- **Requirement:** The LiteLLM token must be allowed to call `/model/info` (for extra metadata); Pi can still list models without it, but `/model/info` is where LiteLLM exposes richer metadata such as context size and pricing. If `/model/info` is blocked, the extension falls back to `/v1/models`, then older `/health` discovery.
- **Usage:** Automatic. Open `/model` to refresh configured provider catalogs. Supported LiteLLM decision routes appear as Pi classifier models; eligible Claude and GPT-5.6+ routes also publish prompt-cache lifetimes for Pi's cache warming.
- **Classifier images (v5.1+):** Classifier calls can pass images alongside state when every deployment uses a supported LiteLLM decision adapter. Support is adapter- and proxy-version-dependent; unsupported routes stay text-only and reject image inputs.
- **Provider aliases:** Optional. The backup `auth.json` snippet above is still valid for the default `litellm` login credential. Use `litellm.providers` in Pi `settings.json` only when you want multiple LiteLLM provider names, separate keys, or custom headers.
- **Optional features:** LiteLLM MCP tools and Skill Hub / Skills Gateway prompt injection are enabled by default. Treat the configured proxy as trusted, or disable them with `litellm.mcp.enabled: false` or `litellm.skills.enabled: false`. In v4, MCP tools use Pi's built-in MCP client and are exposed in `codemode` by default; set `litellm.mcp.exposure: "direct"` to retain the prior direct tool exposure. MCP is available only for HTTPS proxies or loopback HTTP endpoints.

- **Budget exhaustion:** v4.6 explains exhausted LiteLLM budgets and stops retrying them. Its MCP server is disabled for that session; re-enable it in `/mcp` after the budget resets or restart Pi.
- **Optional environment variables:** Usually none are needed if `/login litellm` works. Useful exceptions: set `LITELLM_DISPLAY_NAME` to customize the default provider label; set `LITELLM_API_KEY_HELPER` when your key needs command-based renewal; set `LITELLM_GCLOUD_TOKEN_AUTH=1` only if your proxy accepts Google ADC tokens; set `LITELLM_HEADERS` only if your proxy requires extra headers; set `LITELLM_OFFLINE=1` to skip network discovery and use cached models; set `LITELLM_MODELS_DEV=1` to opt into models.dev metadata; set `LITELLM_TRUST_PROXY_LIMITS=1` to prefer explicit proxy token limits over Pi's catalog limits when all deployments share a backend; tune `LITELLM_DISCOVERY_TIMEOUT_MS` when troubleshooting. The merged routing-group diagnostic is quiet by default since v5.1; set `LITELLM_VERBOSE_DISCOVERY=1` to show it and other discovery diagnostics.
