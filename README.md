## OpenClaw + Abacus RouteLLM Integration (gemini-2.5-pro)

This guide shows how to integrate **Abacus RouteLLM APIs** into OpenClaw and use `gemini-2.5-pro` as a selectable model.

### ✅ What you get

- RouteLLM provider added to OpenClaw
- `gemini-2.5-pro` available in model selection
- Multi-model switching support (e.g. Mistral + DefAPI + RouteLLM)

---

## Prerequisites

- A running OpenClaw instance
- A valid RouteLLM API key
- Access to these files:
  - `~/.openclaw/openclaw.json`
  - `~/.openclaw/agents/main/agent/auth-profiles.json` (or your active agent directory)

Useful links:

- RouteLLM app: [https://abacus.ai/app/route-llm-apis](https://abacus.ai/app/route-llm-apis)
- RouteLLM API docs: [https://abacus.ai/help/developer-platform/route-llm/api](https://abacus.ai/help/developer-platform/route-llm/api)

---

## 1) Add RouteLLM provider in `openclaw.json`

Add/merge this under `models.providers`:

```json
"routellm": {
  "baseUrl": "https://routellm.abacus.ai/v1",
  "api": "openai-completions",
  "models": [
    {
      "id": "gemini-2.5-pro",
      "name": "Gemini 2.5 Pro",
      "contextWindow": 1000000,
      "maxTokens": 8192
    }
  ]
}

```

## 2) Add auth profile in auth-profiles.json
Edit your active auth file (usually ~/.openclaw/agents/main/agent/auth-profiles.json) and add a profile:

```json

"routellm:manual": {
  "type": "token",
  "provider": "routellm",
  "token": "YOUR_ROUTELLM_API_KEY"
}
```
Also add/update:

```json

"lastGood": {
  "routellm": "routellm:manual"
}
```
and optionally:

```json

"usageStats": {
  "routellm:manual": {
    "lastUsed": 0,
    "errorCount": 0
  }
}
```

and reboot 
``` openclaw gateway restart ```
