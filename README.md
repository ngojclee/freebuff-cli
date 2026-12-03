<h1 align="center">freebuff-cli</h1>

<p align="center">
  <a href="https://github.com/ngojclee/freebuff-cli/releases"><img src="https://img.shields.io/github/v/release/ngojclee/freebuff-cli?style=flat-square&color=10a37f" alt="Latest Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-111827?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/CLIProxyAPI-Plugin-2563eb?style=flat-square" alt="CLIProxyAPI Plugin" />
</p>

<p align="center">
  A CLIProxyAPI plugin that brings <a href="https://freebuff.com">Freebuff</a> free agents into your gateway as a standard auth provider and streaming executor.
</p>

---

## What You Get

- **Multi-Account Rotation**: Store one Freebuff auth token per account so CLIProxyAPI's scheduler rotates across them automatically.
- **Smart Waiting-Room Handling**: Polls queued free-tier sessions up to a configurable timeout, then parks the account briefly and returns a retryable error instead of hanging requests.
- **Auto-Refreshed Model Catalogue**: Periodically refreshes available free agents and publishes them under a clean `freebuff/<model>` namespace (configurable) to avoid ID collisions.
- **Real-Time Streaming & OAuth Login**: Forwards upstream SSE frames live and supports browser-based **OAuth Login → Freebuff CLI** directly from the management UI.

---

## Quick Start

### 1. Install the Plugin

Download or build `freebuff-cli-v<version>.so` from [GitHub Releases](https://github.com/ngojclee/freebuff-cli/releases) and place it in your CLIProxyAPI plugins folder (`<cpa-plugins-dir>/linux/amd64/`, mode `0755`).

### 2. Enable in CLIProxyAPI Config

```yaml
plugins:
  configs:
    freebuff-cli:
      enabled: true
      auth_dir: /root/.cli-proxy-api
      model_alias_prefix: freebuff
      upstream_base_url: https://www.codebuff.com
      waiting_room_timeout_seconds: 120
```

Reload via the CPA Management API or restart `cli-proxy-api`.

### 3. Add a Freebuff Account

- **Management UI *(Recommended)***: Open **OAuth Login → Freebuff CLI**, complete browser sign-in, and the token imports automatically.
- **Manual Token**: Sign in at [freebuff.llm.pm](https://freebuff.llm.pm) (or copy `authToken` from `~/.config/manicode/credentials.json` after `npm i -g freebuff`) and save it in `auth_dir` as a `.txt` file or `{"type":"freebuff","auth_token":"...","email":"you@example.com"}`.

---

## Security & Privacy

- **Zero Token Exposure**: Auth tokens are read locally to sign upstream requests and are never logged or returned by any dashboard or status endpoint.
- **Sanitized Errors**: Error responses return classification codes rather than raw upstream payloads.

---

<details>
<summary><strong>Advanced &amp; Developer Reference</strong> (Configuration Keys, Dashboard Routes &amp; Credits)</summary>

### Configuration Reference

| Key | Default | Meaning |
| :--- | :--- | :--- |
| `enabled` | `false` | Master switch |
| `priority` | `0` | Default credential priority (per-file `priority` overrides) |
| `auth_dir` | `/root/.cli-proxy-api` | Directory watched for auth token files |
| `model_prefix` | *(empty)* | Prefix written onto the plugin's auth record |
| `model_alias_prefix` | `freebuff` | Published namespace (empty publishes bare IDs) |
| `model_label` | *(empty)* | Override for the auth label |
| `upstream_base_url` | `https://www.codebuff.com` | Freebuff backend origin |
| `http_proxy` | *(empty)* | Optional proxy for outbound traffic |
| `request_timeout_seconds` | `900` | Max duration for a single request |
| `rotation_interval_seconds` | `21600` | Agent run reuse interval (`6h`) |
| `model_refresh_seconds` | `21600` | Catalogue refresh interval (`6h`) |
| `waiting_room_timeout_seconds` | `120` | Max wait time in free-tier queue |
| `disable_cooling` | `false` | Returns retryable error without parking the account |
| `models` | *(empty)* | Extra model IDs to publish alongside discovered catalogue |

### Plugin Dashboard & JSON Routes
- UI: `/v0/resource/plugins/freebuff-cli/`
- JSON: `/v0/resource/plugins/freebuff-cli/status`, `/accounts`, `/models`

### Credits
Protocol details were independently studied from [Freebuff2API](https://github.com/Quorinex/Freebuff2API) (MIT, Copyright (c) 2026 Quorinex). This plugin is an independent implementation for the CLIProxyAPI plugin ABI and shares no code with that project.

</details>

---

## License

Licensed under the [MIT License](./LICENSE).
