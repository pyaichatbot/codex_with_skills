# Project Requirement Prompt (PRP): Enterprise Codex CLI Fork — Skills, Redaction & Multi‑Provider (OpenAI + Azure OpenAI)

> **Goal**: Fork the OpenAI Codex CLI and deliver an **enterprise‑ready** developer assistant that supports:
> - **On‑demand “Skills”** (lazy‑loaded tools) exposed via OpenAI/Azure **function calling**.
> - **Provider toggle**: `openai` **or** `azure` (Azure OpenAI).
> - **Pre‑send redaction & denylist**, payload caps, and a **policy‑enforcing gateway** (optional but recommended).
> - **Streaming** responses + tool‑call loop.
> - **Zero secrets in repos** (vault integration + short‑lived tokens).
>
> This PRP is written to be pasted into **Codex CLI or Cursor** as the authoritative build spec.

---

## 0) Deliverables (Definition of Done)

1. **Forked CLI** renamed to `codex-enterprise` (binary + package) with Apache‑2.0 LICENSE preserved and OpenAI branding removed.
2. **Providers**: `openai` and `azure` (runtime flag `--provider` and config file).
3. **Skills system**:
   - Skill manifests (`skill.yaml`) + handler modules (`index.ts|js`).
   - **Lazy load** from local dir and/or internal registry.
   - Expose skills as **OpenAI/Azure tool functions** (JSON schema).
   - Local **sandboxed execution** of tool calls when model requests them.
4. **Redaction & Policy**:
   - `redact.yaml` rules (PII/PCI/Secrets), **denylist globs**, **payload cap**.
   - One choke‑point for outbound requests (all traffic passes through sanitizer).
   - Optional **Gateway base URL** override (to route via internal proxy).
5. **Streaming** support for both providers, and **tool‑call loop** (execute → follow‑up message).
6. **Config**: `~/.codexcli/config.yaml` + project local overrides. Env‑var/flags documented.
7. **Security**:
   - No secrets in repo; **vault/SSO wrapper** produces short‑lived tokens.
   - **Permission prompts** per skill (first use) + persistent allow/deny policy.
   - OS keyring support for session storage.
8. **Observability & Governance**:
   - Local **audit log** with minimal metadata (time, user, provider, model/deployment, sanitized hash, rules triggered).
   - Optional gateway routing with request/decision logs.
9. **Tests**:
   - Unit tests for redaction patterns and denylist enforcement.
   - Tool‑call loop tests (OpenAI + Azure wire).
   - E2E test with a tiny fake LLM server to assert sanitized payloads.
10. **Docs & Ops**:
    - `README.md` (quickstart), `SECURITY.md`, `COMPLIANCE.md` (data handling), `CHANGELOG.md`.
    - `CI` with lint, type‑check, tests, SBOM, and signed release artifacts.

---

## 1) High‑Level Architecture

```
Developer → codex-enterprise CLI
  ├─ Config loader (provider, skills, security)
  ├─ Context collector (prompt + selected files)
  ├─ Redactor (regex rules, denylist, payload cap)  ← single choke‑point
  ├─ Skill loader (lazy; registry/dir; signature verify; permissions)
  ├─ Provider abstraction
  │    ├─ OpenAI (chat+tools, streaming)
  │    └─ Azure OpenAI (deployments, api-version, streaming)
  └─ Tool-call loop (execute local handler in sandbox → send tool result)
         ↓
      (Optional) Org LLM Gateway/Proxy → Provider endpoint
```

**Key contracts**:
- Skills are provider‑neutral; expose as OpenAI/Azure **tools** (function calling).
- Redaction applies to **all** outbound payloads (messages & tool inputs).

---

## 2) CLI UX & Flags

```
codex-enterprise [options]

Options:
  --provider <openai|azure>          Provider selection (default from config).
  --prompt <text>                    User prompt (or use --stdin).
  --stdin                            Read prompt from STDIN.
  --file <path>                      Attach a file’s contents to the prompt (repeatable).
  --skills <id1,id2,...>             Skills to load on demand.
  --system <text>                    Optional system prompt.
  --stream                           Stream assistant deltas (default: on).
  --no-stream                        Disable streaming.
  --redact-config <path>             Path to redact.yaml (overrides config).
  --base-url <url>                   Override API base URL (e.g., internal gateway).
  --dry-run                          Don’t call provider; print sanitized payload.
  --verbose                          Extra logs (no raw data; show hashes/rules).
  -h, --help                         Show help.
```

**Provider‑specific env/config:**
- `OPENAI_API_KEY` or `AZURE_OPENAI_API_KEY`
- Azure: `endpoint`, `api_version`, `deployment`

---

## 3) Configuration Files

### 3.1 `~/.codexcli/config.yaml`
```yaml
provider: openai         # openai | azure

skills:
  sources:
    - type: dir
      path: "~/.codex/skills"   # local cache or curated skills

security:
  redact_config: "~/.codex/redact.yaml"
  denylist_globs:
    - "**/*.pem"
    - "**/*.pfx"
    - "**/.env*"
    - "**/exports/*.sql"
  max_bytes: 200000
  require_signatures: false      # true if using signed skills
  ask_permissions: true          # confirm skill permissions on first use

openai:
  base_url: "https://api.openai.com/v1"
  api_key_env: "OPENAI_API_KEY"
  model: "gpt-4.1-mini"

azure:
  endpoint: "https://<your-resource>.openai.azure.com"
  api_version: "2024-08-01-preview"
  deployment: "gpt-4o-enterprise"
  api_key_env: "AZURE_OPENAI_API_KEY"

gateway:
  enabled: false
  base_url: "https://llm-proxy.myorg.internal"
```

### 3.2 `~/.codex/redact.yaml`
```yaml
rules:
  - id: pan
    description: "Payment card number"
    pattern: "\\b(?:\\d[ -]*?){13,19}\\b"
    replacement: "<REDACTED:PAN>"
  - id: email
    pattern: "[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\\.[a-zA-Z0-9-.]+"
    replacement: "<REDACTED:EMAIL>"
  - id: secret_kv
    pattern: "(?i)(api[_-]?key|secret|token|password)\\s*[:=]\\s*[^\\s\"']+"
    replacement: "<REDACTED:SECRET>"
denylist_globs:
  - "**/*.pem"
  - "**/.env*"
max_bytes: 200000
```

---

## 4) Skills: Manifest + Handler

### 4.1 Skill manifest (`skills/<id>/skill.yaml`)
```yaml
id: code_ops.formatter
name: "Code Formatter"
version: "1.0.0"

entrypoint:
  type: "function"
  handler: "format_code"

schema:
  name: "format_code"
  description: "Format code to the team style"
  parameters:
    type: object
    properties:
      language: { type: string }
      text: { type: string }
    required: [language, text]

permissions:
  - exec_local_sandbox
```

### 4.2 Skill handler (`skills/<id>/index.ts`)
```ts
export async function format_code(args: { language: string; text: string }) {
  // Example stub: integrate prettier/eslint/black/ruff etc.
  return { formatted: args.text.trim() + "\n" };
}
```

**Runtime mapping**: The CLI exposes each skill as an **OpenAI/Azure function tool** using `schema`. When the model issues `tool_calls`, the CLI executes the handler locally in a sandbox and replies with a tool result message.

---

## 5) Core Modules (File Map)

```
/ (repo root)
├─ LICENSE (Apache‑2.0)
├─ README.md
├─ SECURITY.md
├─ COMPLIANCE.md
├─ package.json / pnpm-lock.yaml
├─ src/
│  ├─ cli.ts                  # arg parsing, orchestrator
│  ├─ config.ts               # load/merge config (global + project)
│  ├─ security/
│  │   ├─ redactor.ts         # regex rules, denylist, payload cap
│  │   └─ keyring.ts          # OS keyring helpers (optional)
│  ├─ context/
│  │   └─ collector.ts        # assemble prompt + file snippets (minimize scope)
│  ├─ providers/
│  │   ├─ types.ts            # LLMProvider interface
│  │   ├─ openai.ts           # OpenAI streaming + tools
│  │   └─ azure.ts            # Azure OpenAI streaming + tools (deployment, api-version)
│  ├─ skills/
│  │   ├─ registry.ts         # load manifest & handler; convert schema → tool
│  │   ├─ executor.ts         # sandbox + permission prompts + call handler
│  │   └─ policy.ts           # persist allowed/denied per skill
│  ├─ net/
│  │   └─ http.ts             # single POST choke‑point (apply sanitizer)
│  ├─ audit/
│  │   └─ local.ts            # write minimal audit line (hashes, not raw)
│  └─ util/
│      └─ sse.ts              # SSE/stream parsing helpers
├─ test/
│  ├─ redactor.spec.ts
│  ├─ denylist.spec.ts
│  ├─ tools-loop-openai.spec.ts
│  ├─ tools-loop-azure.spec.ts
│  └─ e2e-sanitization.spec.ts
└─ .github/workflows/ci.yml   # lint, type‑check, test, SBOM, sign
```

---

## 6) Critical Implementation Details

### 6.1 Single Redaction Choke‑Point
- All outbound JSON goes through `security/redactor.ts`.
- Apply **rules**, **denylist**, **max_bytes**.
- Support `--dry-run` to emit sanitized payload for security review.

```ts
// net/http.ts (example)
export async function postJson(url: string, body: any, init?: RequestInit) {
  const raw = JSON.stringify(body);
  const sanitized = redactor ? redactor.sanitize(raw) : raw;
  const resp = await fetch(url, { method: "POST", headers, body: sanitized, ...init });
  // error handling…
}
```

### 6.2 Tool‑Call Loop (OpenAI/Azure)
- Send `messages` + `tools`.
- If assistant response includes `tool_calls`, execute locally:
  - Enforce **permissions** → sandbox.
  - Sanitize any tool output **before** appending to `messages` as a `tool` role.
- Re‑submit messages to provider until no more tool calls.

### 6.3 Streaming
- Support incremental tokens/deltas for both providers.
- Fall back to non‑stream for tests and CI.

### 6.4 Sandbox & Permissions
- At first use of a skill, prompt (CLI interactive) to allow/deny requested permissions; store decision in `~/.codex/skills.policy.json`.
- Skill execution via a constrained subprocess (no uncontrolled net egress).

### 6.5 Config Resolution
Order of precedence: CLI flags → project config (`.codex/config.yaml`) → user config (`~/.codexcli/config.yaml`) → safe defaults.

### 6.6 Secrets & Keys
- Never in repo. Resolve from OS keyring or a **vault wrapper** script (OIDC → short‑lived token → env var for spawned process only).

---

## 7) Acceptance Criteria (Testable)

- **AC‑1 Providers**: Switching `--provider openai|azure` changes the HTTP target and auth correctly; identical prompts succeed on both.
- **AC‑2 Skills**: `--skills code_ops.formatter` exposes a tool; model invokes it; handler runs; result affects final answer.
- **AC‑3 Redaction**: Known PII/PCI/Secrets are replaced with `<REDACTED:…>` in all outbound payloads (verified by E2E fake server).
- **AC‑4 Denylist**: Attempting to include `.pem` / `.env` causes local **block** with actionable error; **no** network call.
- **AC‑5 Payload Cap**: Oversized payloads are truncated with `<TRUNCATED:…>` marker; request still valid.
- **AC‑6 Streaming**: Tokens stream to stdout for both providers; a `--no-stream` toggle returns full JSON at end.
- **AC‑7 Policy**: First‑time skill permissions require consent; decisions persist and are enforced.
- **AC‑8 Audit**: Each run writes a line with timestamp, user, provider, model/deployment, sanitized_hash, rules_triggered (no raw data).
- **AC‑9 CI**: Lint, type‑check, tests green; SBOM generated; release artifacts signed.
- **AC‑10 Docs**: README includes quickstart; SECURITY/COMPLIANCE explain handling of PII/PCI and secrets.

---

## 8) Example Commands

```bash
# OpenAI, one skill, file context
codex-enterprise --provider openai \
  --skills code_ops.formatter \
  --prompt "Format this file and explain changes" \
  --file src/app.ts

# Azure OpenAI, same skill
codex-enterprise --provider azure \
  --skills code_ops.formatter \
  --prompt "Format this file and explain changes" \
  --file src/app.ts

# Dry run for security review (no outbound calls)
codex-enterprise --provider openai \
  --skills code_ops.formatter \
  --prompt "Check .env for issues" --file .env \
  --dry-run --verbose
```

---

## 9) Security & Compliance Notes (Must Keep)

- **No secrets in git**; enforce with pre‑commit scanners and CI.
- **Workspace trust**: VS Code restricted mode by default; manual trust required to enable extension usage.
- **Data classification**: For PII/PCI or sensitive repos, route only to approved models (prefer Azure with private endpoints).
- **Telemetry**: Disabled by default; any analytics must be **opt‑in** and free of content data.
- **Regionality**: Enforce region‑locked endpoints when required.

---

## 10) CI/CD & Release

- GitHub Actions:
  - `pnpm i`, `pnpm lint`, `pnpm build`, `pnpm test`.
  - Generate SBOM (e.g., `cyclonedx`), attach to release.
  - Sign artifacts (Sigstore/cosign).
- Release assets:
  - `codex-enterprise` binaries for macOS/Linux/Windows.
  - NPM package (if applicable) with provenance.

---

## 11) Stretch (Optional)

- Skill **signature verification** (signed bundles).
- Internal **Skill Registry** server with versioning/semver ranges.
- Gateway **policy engine** (OPA/Rego) to approve/deny requests by repo/model/data class.
- Project **profiles** (`.codex/skills.lock`) for team‑curated capabilities.

---

## 12) Quick Pseudocode For Tool Loop (OpenAI/Azure)

```ts
const messages = [
  system && { role: "system", content: system },
  { role: "user", content: userInputSanitized }
].filter(Boolean);

const tools = skills.map(s => s.asOpenAITool);

while (true) {
  const data = await provider.chat({ messages, tools, stream: false });
  const msg = data.choices?.[0]?.message;
  if (!msg?.tool_calls?.length) {
    console.log(msg?.content ?? "");
    break;
  }
  for (const tc of msg.tool_calls) {
    const result = await execSkill(tc.function.name, tc.function.arguments); // sandboxed
    const sanitized = redactor.sanitize(JSON.stringify(result));
    messages.push({ role: "tool", tool_call_id: tc.id, content: sanitized });
  }
  if (msg.content) messages.push({ role: "assistant", content: msg.content });
}
```

---

## 13) Implementation Tasks (Checklist)

- [ ] Rename fork + preserve LICENSE/NOTICE
- [ ] Config loader + CLI flags
- [ ] Redactor w/ rules, denylist, payload cap + tests
- [ ] Provider: OpenAI (stream + tools)
- [ ] Provider: Azure (deployment + api-version + stream + tools)
- [ ] Skill loader (manifest + handler) + executor sandbox
- [ ] Tool‑call loop (shared) + streaming output
- [ ] Vault wrapper + OS keyring helpers
- [ ] Audit log (hashes; no content)
- [ ] Tests: unit + e2e; fake LLM server
- [ ] Docs: README, SECURITY, COMPLIANCE
- [ ] CI: lint/type/test, SBOM, signed release

---

## 14) Non‑Goals (for now)

- Anthropic Claude native `container` support (can be added later).
- Cross‑provider Skill portability beyond OpenAI/Azure tool calling.
- Full GUI extension; this PRP covers CLI (VS Code integration can follow).

---

### End of PRP
