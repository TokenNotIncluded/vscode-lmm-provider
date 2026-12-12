# LMM for Copilot

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1432875938.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872198450&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Model discovery and cached metadata: [Dynamic OAuth catalog](DYNAMIC_CATALOG.md). The account catalog determines availability; server metadata takes priority over public references.

<img src="https://raw.githubusercontent.com/TokenNotIncluded/vscode-lmm-provider/main/assets/icon.png" alt="LMM logo" width="128" height="128" />

The icon has an [editable SVG source](assets/icon.svg) with the LMM ribbon and an editor-window mark; [asset provenance](assets/README.md) is included in the package.

> **Preview:** Requires a deployed LMM server with `lmm-vscode` OAuth registration. The extension checks server support before opening the browser; local tests do not establish production account or model access.

Use the models available to your LMM account in the native VS Code Chat model picker. Sign in with your browser; no API key is required.

## Setup

1. Download [LMM for Copilot 0.1.7](https://github.com/TokenNotIncluded/vscode-lmm-provider/releases/download/v0.1.7/lmm-copilot-provider-0.1.7.vsix) and use **Extensions: Install from VSIX...** in desktop VS Code 1.104 or newer. Install or enable the VS Code Chat / GitHub Copilot Chat interface if it is not already available.
2. Run **LMM: Sign In** from the Command Palette. Approve access and select model groups in the LMM browser consent screen.
3. Open Chat, select **LMM** in the model picker (or **Manage Models**), and choose a group/model. Run **LMM: Refresh Models** after changing access.
4. Run **LMM: Sign Out** to remove the local credential and revoke the server grant.

LMM account balance and current server pricing apply to every request. This extension does not provide free Copilot credits or an inline tab-completion provider. Chat UI availability and account requirements are controlled by your VS Code / Copilot installation.

The consent screen identifies **VS Code**, and editor credentials remain separate from Pi, Zed, and other LMM clients. An older server without editor registration produces a clear sign-in error rather than opening a misleading authorization page.

OAuth login uses a temporary listener bound only to `127.0.0.1`, random state, S256 PKCE, and an issuer-bound callback. Credentials are stored through VS Code SecretStorage. Expiring tokens rotate automatically; a durable hashed journal prevents refresh-token replay across windows or after a crash. If a rotation is interrupted, sign in again. Credentials, authorization codes, prompts, and responses are never logged by this extension.

The extension runs on the desktop UI host, including Remote SSH workspaces. Browser-only vscode.dev is not supported. A browser must be able to reach the VS Code computer's loopback address. No issuer override or API-key fallback is supported.

## Models and tools

The OAuth catalog determines available groups and models. Run **LMM: Show Authorized Models** to inspect every authorized route, including responses-only, Anthropic-only, embedding, image, video, speech and reranking entries. This searchable directory retains server labels, upstream IDs, group routes and multipliers, labels unknown metadata, and explains Chat limitations. It does not send a model request. The stable VS Code Chat API has no disabled-model state, so the native Chat picker only contains routes this provider can call: OpenAI chat completions with text output. Known non-chat/non-text entries remain excluded from Chat even when limits or tool settings are overridden. Images and non-text tool results are unsupported and produce a clear error. API compatibility is checked again before each generation.

Model names include **group / server model label · group multiplier** so identical models in different groups remain distinguishable. The authorized directory also shows the exact upstream ID. Multipliers come from the authenticated LMM catalog, never from the public model directory; unavailable multipliers are labeled unknown, not zero.

LMM server metadata supplies route-specific limits and capabilities. Missing fields are filled from [models.dev](https://models.dev/api.json?type=all), downloaded automatically and cached locally for 24 hours. The full public directory is searched without a vendor allowlist or bundled model list. Matching tolerates case, punctuation, provider prefixes and dated aliases while leaving ambiguous matches unknown. These are upstream references, not guarantees about an LMM route. The default working context is half the known maximum, rounded down. The input budget reserves output within that context and respects the declared input maximum. `lmm.maxOutputTokens` defaults to 4,096 and respects model and advertised gateway limits. An explicit `lmm.maxInputTokens` can lower the input budget. Unknown models remain selectable with a labeled **32,768 input / 4,096 output estimate**. Tooltips identify metadata sources. Token counting remains a conservative UTF-8 byte estimate.

For verified gateway limits, set `lmm.modelLimits` in VS Code settings. Keys are exact upstream IDs or canonical `lmm:group_id:model_id` wire IDs; a wire ID overrides the upstream ID for group-specific limits. Example:

```json
"lmm.modelLimits": {
  "my-exact-model-id": { "contextWindow": 128000, "maxOutputTokens": 16000 }
}
```

The status bar displays wallet balance from `/api/oauth2/balance`, after sign-in, every five minutes, and after generation requests. Click it or run **LMM: Refresh Balance** to refresh. V2 balances show verified USD and platform credits; legacy V1 balances retain their legacy wallet-unit label, not an assumed dollar conversion. The wallet is **not** an OAuth spending allowance. Missing permission and failed refreshes display an unavailable state instead of an old balance. Sign-out invalidates pending UI updates.

Tool support is enabled from server metadata or a matched models.dev reference. An explicit server `tool_call: false` takes priority. For a model with unknown support, add a verified canonical wire ID to `lmm.toolModels` for one group route, or its upstream model ID for all authorized groups. Tool capability and token budgets are checked again before every request. The provider emits tool calls to VS Code; VS Code owns approvals and tool execution. No arbitrary model option can override the OAuth group, relay destination, or credentials. Billable requests are never retried automatically.

## Build and test

```sh
npm ci --ignore-scripts
npm test
npm run package
# Optional real desktop extension-host smoke (installed VS Code and a display required):
npm run test:host
```

`npm test` compiles against the stable VS Code 1.104 API and runs OAuth rotation, cross-window replay, catalog authorization, callback security, SSE, model metadata, and wallet/status race tests. `npm run package` creates `lmm-copilot-provider-0.1.7.vsix`; the extension has no runtime npm dependencies.

Install the local package with `code --install-extension ./lmm-copilot-provider-0.1.7.vsix`. A real OAuth/model request requires the production server to register public native client `lmm-vscode` with loopback `/oauth/lmm/callback`, the required scopes, and the OAuth relay endpoints.

Model metadata refreshes automatically from the complete models.dev API when the local cache expires. The default lifetime is 24 hours; set `LMM_MODELS_DEV_TTL_MS` before starting VS Code to change it, or `LMM_MODELS_DEV_CACHE` to choose a cache file. Run **LMM: Refresh Models** to refresh the account directory and check the public cache. If the public directory is unavailable, the last valid cache remains usable; missing metadata does not remove an authorized compatible model.

## Marketplace publishing

The manifest publisher is `LIghtJUNction`. Publishing requires control of that exact Visual Studio Marketplace publisher and an Azure DevOps Personal Access Token authorized to manage extensions. Run `npx vsce publish --packagePath ./lmm-copilot-provider-0.1.7.vsix` from an authenticated publisher environment. Open VSX additionally requires an Open VSX account, a matching owned namespace, publisher agreement, and its own access token. Never put publishing tokens in repository files.

Packaging and automated tests do not establish a successful browser OAuth session, paid model request, or Marketplace listing. Those must be verified separately.

## Development sources

The provider follows Microsoft's [Language Model Chat Provider API](https://code.visualstudio.com/api/extension-guides/ai/language-model-chat-provider), [stable 1.104 API types](https://github.com/microsoft/vscode/blob/1.104.0/src/vscode-dts/vscode.d.ts), and [official provider sample](https://github.com/microsoft/vscode-extension-samples/tree/main/chat-model-provider-sample). OAuth relay contracts are implemented by the LMM server in this repository.
