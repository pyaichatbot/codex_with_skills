# Enterprise Codex CLI - Implementation Design Plan

## Overview

This document outlines the complete implementation plan for transforming the OpenAI Codex CLI into an enterprise-ready developer assistant with skills, redaction, multi-provider support, and comprehensive security features.

## Executive Summary

**Goal**: Fork OpenAI Codex CLI and deliver an enterprise-ready developer assistant that supports:
- **On-demand "Skills"** (lazy-loaded tools) exposed via OpenAI/Azure function calling
- **Provider toggle**: `openai` or `azure` (Azure OpenAI)
- **Pre-send redaction & denylist**, payload caps, and policy-enforcing gateway
- **Streaming** responses + tool-call loop
- **Zero secrets in repos** (vault integration + short-lived tokens)

**Foundation**: Leverage existing Codex CLI architecture (~60% reusable) with enterprise enhancements.

## Architecture Analysis

### Current Codex CLI Strengths
- ✅ **Rust-based CLI**: High performance, memory safety, cross-platform
- ✅ **Modular Design**: Well-separated concerns with clear module boundaries
- ✅ **Configuration System**: Comprehensive TOML-based config with profiles
- ✅ **Authentication**: Multiple auth methods (ChatGPT, API key, device code)
- ✅ **Sandboxing**: Platform-specific sandboxing (macOS Seatbelt, Linux Landlock/seccomp)
- ✅ **Tool System**: Basic tool registry with MCP support
- ✅ **Provider Abstraction**: Model provider system with multiple providers
- ✅ **Streaming Support**: SSE streaming for both providers

### Critical Gaps to Address
- ❌ **Skills System**: Dynamic skill loading with manifests and handlers
- ❌ **Redaction & Security**: Comprehensive data sanitization
- ❌ **Multi-Provider Support**: Seamless OpenAI/Azure switching
- ❌ **Audit & Compliance**: Enterprise audit logging
- ❌ **Enterprise Configuration**: `~/.codexcli/config.yaml` structure

## Skills System Design

### Inspiration from Claude Code
Claude Code implements a sophisticated plugin system with:
- **Plugin Structure**: Commands, agents, and hooks
- **Markdown-Based Definitions**: Human-readable skill definitions
- **Tool Access Control**: Per-skill tool restrictions
- **Agent Orchestration**: Skills can call other skills
- **Rich Context**: Access to git, files, web search

### Codex Skills Architecture

#### 1. Skill Manifest Structure
```yaml
# skills/code_ops.formatter/skill.yaml
id: code_ops.formatter
name: "Code Formatter"
version: "1.0.0"
description: "Format code to team standards using prettier/eslint"

entrypoint:
  type: "function"
  handler: "format_code"
  file: "index.ts"

schema:
  name: "format_code"
  description: "Format code to the team style"
  parameters:
    type: object
    properties:
      language: { type: string, enum: ["typescript", "javascript", "python", "rust"] }
      text: { type: string }
      options: { type: object, properties: { indent: { type: number } } }
    required: [language, text]

permissions:
  - exec_local_sandbox
  - read_workspace_files
  - write_formatted_output

security:
  max_execution_time: 30s
  memory_limit: "128MB"
  network_access: false
  allowed_tools: ["prettier", "eslint", "black", "rustfmt"]

metadata:
  author: "Enterprise Team"
  tags: ["formatting", "code-quality"]
  dependencies: ["prettier", "eslint"]
```

#### 2. Skill Handler Implementation
```typescript
// skills/code_ops.formatter/index.ts
export async function format_code(args: {
  language: string;
  text: string;
  options?: { indent?: number };
}) {
  // Sandboxed execution with security controls
  const result = await executeInSandbox({
    command: getFormatterCommand(args.language),
    args: [args.text],
    options: args.options,
    timeout: 30000,
    memoryLimit: "128MB"
  });
  
  return {
    formatted: result.stdout,
    warnings: result.stderr,
    success: result.exitCode === 0
  };
}
```

#### 3. Skills Registry Architecture
```rust
// src/skills/registry.rs
pub struct SkillRegistry {
    skills: HashMap<String, SkillDefinition>,
    permissions: PermissionManager,
    sandbox: SandboxManager,
}

pub struct SkillDefinition {
    pub manifest: SkillManifest,
    pub handler: Box<dyn SkillHandler>,
    pub permissions: Vec<Permission>,
    pub security_policy: SecurityPolicy,
}

pub trait SkillHandler: Send + Sync {
    async fn execute(&self, args: Value, context: SkillContext) -> Result<Value, SkillError>;
    fn get_schema(&self) -> &OpenAIToolSchema;
    fn validate_permissions(&self, permissions: &[Permission]) -> bool;
}
```

## Multi-Agent Architecture

### Agent Specifications

#### 1. Configuration Agent
**Purpose**: Centralized configuration management and environment setup

**Responsibilities**:
- Load and merge configuration from multiple sources (CLI flags, project config, user config, defaults)
- Validate configuration parameters
- Resolve environment variables and secrets
- Provide configuration to other agents

**Implementation**:
```rust
// src/agents/config.rs
pub struct ConfigAgent {
    config: Arc<Config>,
    overrides: ConfigOverrides,
}

impl ConfigAgent {
    pub async fn load_config(&self) -> Result<Config, ConfigError> {
        // Load from ~/.codexcli/config.yaml, .codex/config.yaml, CLI flags
    }
    
    pub fn validate_config(&self, config: &Config) -> Result<(), ConfigError> {
        // Validate all configuration parameters
    }
}
```

#### 2. Security Agent
**Purpose**: Data sanitization, policy enforcement, and access control

**Responsibilities**:
- Apply redaction rules to all outbound data
- Enforce denylist patterns on file access
- Implement payload size limits
- Manage skill execution permissions
- Sanitize tool outputs before transmission

**Implementation**:
```rust
// src/agents/security.rs
pub struct SecurityAgent {
    redactor: Redactor,
    denylist: DenylistManager,
    permissions: PermissionManager,
}

impl SecurityAgent {
    pub fn sanitize_payload(&self, payload: &str) -> Result<String, SecurityError> {
        // Apply redaction rules, check payload size, enforce denylist
    }
    
    pub fn check_file_access(&self, path: &Path) -> Result<(), SecurityError> {
        // Check against denylist patterns
    }
}
```

#### 3. Skills Agent
**Purpose**: Dynamic tool loading, execution, and management

**Responsibilities**:
- Load skill manifests and handlers
- Convert skill schemas to OpenAI/Azure tool definitions
- Execute skill handlers in sandboxed environment
- Manage skill permissions and policies
- Handle skill versioning and updates

**Implementation**:
```rust
// src/agents/skills.rs
pub struct SkillsAgent {
    registry: SkillRegistry,
    executor: SkillExecutor,
    sandbox: SandboxManager,
}

impl SkillsAgent {
    pub async fn load_skill(&self, skill_id: &str) -> Result<SkillDefinition, SkillError> {
        // Load skill manifest and handler
    }
    
    pub async fn execute_skill(&self, skill_id: &str, args: Value) -> Result<Value, SkillError> {
        // Execute skill in sandbox with permissions
    }
}
```

#### 4. Provider Agent
**Purpose**: Abstract LLM provider interactions and streaming

**Responsibilities**:
- Handle OpenAI and Azure OpenAI API calls
- Manage streaming responses
- Implement tool-call loops
- Handle provider-specific authentication
- Manage rate limiting and retries

**Implementation**:
```rust
// src/agents/provider.rs
pub struct ProviderAgent {
    client: Box<dyn ModelClient>,
    tools: Vec<OpenAITool>,
}

impl ProviderAgent {
    pub async fn chat_completion(&self, messages: Vec<Message>) -> Result<Response, ProviderError> {
        // Send request to provider with tools
    }
    
    pub async fn handle_tool_calls(&self, tool_calls: Vec<ToolCall>) -> Result<Vec<ToolResult>, ProviderError> {
        // Execute tool calls and return results
    }
}
```

#### 5. Context Agent
**Purpose**: Collect and manage file context and user prompts

**Responsibilities**:
- Read and validate file contents
- Apply denylist filters to file access
- Assemble context for LLM prompts
- Manage file size limits
- Handle multiple file attachments

**Implementation**:
```rust
// src/agents/context.rs
pub struct ContextAgent {
    file_reader: FileReader,
    denylist: DenylistManager,
    size_limits: SizeLimits,
}

impl ContextAgent {
    pub async fn read_file(&self, path: &Path) -> Result<String, ContextError> {
        // Read file with denylist and size checks
    }
    
    pub fn assemble_context(&self, files: Vec<FileContent>) -> String {
        // Assemble context for LLM
    }
}
```

#### 6. Audit Agent
**Purpose**: Logging, monitoring, and compliance tracking

**Responsibilities**:
- Log all system activities
- Track security rule violations
- Monitor data sanitization
- Generate compliance reports
- Manage audit trail retention

**Implementation**:
```rust
// src/agents/audit.rs
pub struct AuditAgent {
    logger: AuditLogger,
    compliance: ComplianceTracker,
}

impl AuditAgent {
    pub fn log_event(&self, event: AuditEvent) -> Result<(), AuditError> {
        // Log system event with sanitized data
    }
    
    pub fn generate_compliance_report(&self) -> Result<ComplianceReport, AuditError> {
        // Generate compliance report
    }
}
```

## Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
**Goal**: Establish enterprise foundation and security

**Tasks**:
1. **Rename and Rebrand**
   - Rename `codex` → `codex-enterprise`
   - Update package names and branding
   - Preserve Apache-2.0 license
   - Remove OpenAI-specific branding

2. **Configuration Enhancement**
   - Add enterprise config structure (`~/.codexcli/config.yaml`)
   - Support `redact.yaml` loading
   - Add gateway configuration
   - Add skills configuration

3. **Security Agent Implementation**
   - Implement redaction engine (`src/security/redactor.rs`)
   - Add denylist file access control (`src/security/denylist.rs`)
   - Add payload size limits (`src/security/payload_limits.rs`)
   - Integrate OS keyring support (`src/security/keyring.rs`)

**Deliverables**:
- Renamed CLI with enterprise branding
- Enhanced configuration system
- Basic security controls

### Phase 2: Skills System (Weeks 3-4)
**Goal**: Implement dynamic skills system

**Tasks**:
1. **Skill Registry**
   - Implement skill discovery and loading (`src/skills/registry.rs`)
   - Add YAML manifest parsing (`src/skills/manifest.rs`)
   - Create skill definition structures

2. **Skill Execution**
   - Add sandboxed skill execution (`src/skills/executor.rs`)
   - Implement permission system (`src/skills/permissions.rs`)
   - Add skill versioning and updates

3. **Provider Integration**
   - Convert skills to OpenAI/Azure tool definitions
   - Implement tool-call loop
   - Add streaming support for tool calls

**Deliverables**:
- Working skills system with basic skills
- Sandboxed execution environment
- Permission management system

### Phase 3: Provider Enhancement (Weeks 5-6)
**Goal**: Enhance provider support and tool-call integration

**Tasks**:
1. **Provider Abstraction**
   - Enhance existing provider system
   - Add Azure-specific configurations
   - Implement unified tool-call handling

2. **Tool-Call Loop**
   - Implement OpenAI function calling
   - Add Azure function calling support
   - Create unified tool-call loop

3. **Streaming Integration**
   - Add streaming support for tool calls
   - Implement tool result streaming
   - Add error handling and retries

**Deliverables**:
- Multi-provider support (OpenAI + Azure)
- Working tool-call loop
- Streaming tool execution

### Phase 4: Audit & Compliance (Weeks 7-8)
**Goal**: Add enterprise audit and compliance features

**Tasks**:
1. **Audit Logging**
   - Implement comprehensive audit system (`src/audit/local.rs`)
   - Add security event tracking
   - Create compliance reporting

2. **Documentation**
   - Create enterprise documentation
   - Add security and compliance guides
   - Write operational runbooks

3. **Testing & Validation**
   - Add comprehensive test suite
   - Implement E2E tests
   - Add security validation tests

**Deliverables**:
- Complete audit and compliance system
- Enterprise documentation
- Comprehensive test suite

## File Structure

```
codex-enterprise/
├── LICENSE (Apache-2.0)
├── README.md
├── SECURITY.md
├── COMPLIANCE.md
├── CHANGELOG.md
├── package.json
├── src/
│   ├── cli.ts                  # arg parsing, orchestrator
│   ├── config.rs               # load/merge config (global + project)
│   ├── agents/
│   │   ├── config.rs           # Configuration Agent
│   │   ├── security.rs         # Security Agent
│   │   ├── skills.rs           # Skills Agent
│   │   ├── provider.rs         # Provider Agent
│   │   ├── context.rs          # Context Agent
│   │   └── audit.rs            # Audit Agent
│   ├── security/
│   │   ├── redactor.rs         # regex rules, denylist, payload cap
│   │   ├── denylist.rs         # file access control
│   │   ├── payload_limits.rs   # size enforcement
│   │   └── keyring.rs          # OS keyring helpers
│   ├── skills/
│   │   ├── registry.rs         # load manifest & handler; convert schema → tool
│   │   ├── manifest.rs         # YAML manifest parsing
│   │   ├── executor.rs         # sandbox + permission prompts + call handler
│   │   ├── permissions.rs      # persist allowed/denied per skill
│   │   └── sandbox.rs          # skill execution sandbox
│   ├── providers/
│   │   ├── types.rs            # LLMProvider interface
│   │   ├── openai.rs           # OpenAI streaming + tools
│   │   ├── azure.rs            # Azure OpenAI streaming + tools
│   │   └── gateway.rs          # optional gateway routing
│   ├── context/
│   │   └── collector.rs        # assemble prompt + file snippets
│   ├── audit/
│   │   ├── local.rs            # write minimal audit line
│   │   ├── compliance.rs       # compliance reporting
│   │   └── security_events.rs  # security event tracking
│   └── util/
│       └── sse.rs              # SSE/stream parsing helpers
├── test/
│   ├── redactor.spec.rs
│   ├── denylist.spec.rs
│   ├── tools-loop-openai.spec.rs
│   ├── tools-loop-azure.spec.rs
│   └── e2e-sanitization.spec.rs
├── skills/                     # Default skills directory
│   ├── code_ops.formatter/
│   │   ├── skill.yaml
│   │   └── index.ts
│   └── security.scanner/
│       ├── skill.yaml
│       └── index.ts
└── .github/workflows/ci.yml   # lint, type-check, test, SBOM, sign
```

## Configuration Files

### 1. `~/.codexcli/config.yaml`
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
  model: "gpt-4o-mini"

azure:
  endpoint: "https://<your-resource>.openai.azure.com"
  api_version: "2024-08-01-preview"
  deployment: "gpt-4o-enterprise"
  api_key_env: "AZURE_OPENAI_API_KEY"

gateway:
  enabled: false
  base_url: "https://llm-proxy.myorg.internal"
```

### 2. `~/.codex/redact.yaml`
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

## CLI Interface

```bash
codex-enterprise [options]

Options:
  --provider <openai|azure>          Provider selection (default from config).
  --prompt <text>                    User prompt (or use --stdin).
  --stdin                            Read prompt from STDIN.
  --file <path>                      Attach a file's contents to the prompt (repeatable).
  --skills <id1,id2,...>             Skills to load on demand.
  --system <text>                    Optional system prompt.
  --stream                           Stream assistant deltas (default: on).
  --no-stream                        Disable streaming.
  --redact-config <path>             Path to redact.yaml (overrides config).
  --base-url <url>                   Override API base URL (e.g., internal gateway).
  --dry-run                          Don't call provider; print sanitized payload.
  --verbose                          Extra logs (no raw data; show hashes/rules).
  -h, --help                         Show help.
```

## Security Considerations

### 1. Data Sanitization
- **Single Redaction Choke-Point**: All outbound data passes through Security Agent
- **Pattern-Based Redaction**: PII, PCI, secrets detection and replacement
- **Payload Size Limits**: Prevent oversized requests
- **Denylist File Access**: Block access to sensitive files

### 2. Skill Execution
- **Sandboxed Execution**: Skills run in isolated environments
- **Permission System**: Granular permissions per skill
- **Resource Limits**: Memory and time constraints
- **Network Isolation**: Controlled network access

### 3. Audit & Compliance
- **Comprehensive Logging**: All activities logged with sanitized data
- **Security Event Tracking**: Monitor policy violations
- **Compliance Reporting**: Generate enterprise reports
- **Data Retention**: Configurable retention policies

## Testing Strategy

### 1. Unit Tests
- Each agent tested in isolation
- Mock dependencies and external services
- Comprehensive error condition testing

### 2. Integration Tests
- Agent communication patterns
- End-to-end workflows
- Security policy enforcement

### 3. End-to-End Tests
- Complete CLI workflows
- Multi-provider testing
- Security and compliance validation

## Acceptance Criteria

- **AC-1 Providers**: Switching `--provider openai|azure` changes the HTTP target and auth correctly
- **AC-2 Skills**: `--skills code_ops.formatter` exposes a tool; model invokes it; handler runs
- **AC-3 Redaction**: Known PII/PCI/Secrets are replaced with `<REDACTED:…>` in all outbound payloads
- **AC-4 Denylist**: Attempting to include `.pem` / `.env` causes local block with actionable error
- **AC-5 Payload Cap**: Oversized payloads are truncated with `<TRUNCATED:…>` marker
- **AC-6 Streaming**: Tokens stream to stdout for both providers
- **AC-7 Policy**: First-time skill permissions require consent; decisions persist
- **AC-8 Audit**: Each run writes a line with timestamp, user, provider, sanitized_hash, rules_triggered
- **AC-9 CI**: Lint, type-check, tests green; SBOM generated; release artifacts signed
- **AC-10 Docs**: README includes quickstart; SECURITY/COMPLIANCE explain data handling

## Risk Mitigation

### 1. Technical Risks
- **Complexity**: Incremental implementation with clear phases
- **Performance**: Leverage existing Rust performance optimizations
- **Compatibility**: Maintain backward compatibility where possible

### 2. Security Risks
- **Data Leakage**: Comprehensive redaction and audit logging
- **Unauthorized Access**: Granular permission system
- **Supply Chain**: Signed releases and SBOM generation

### 3. Operational Risks
- **Deployment**: Clear migration path from existing Codex CLI
- **Support**: Comprehensive documentation and testing
- **Compliance**: Built-in compliance reporting and audit trails

## Success Metrics

1. **Functionality**: All 10 acceptance criteria met
2. **Performance**: <2s startup time, <100ms skill execution
3. **Security**: Zero data leakage, comprehensive audit coverage
4. **Usability**: Intuitive CLI interface, clear documentation
5. **Compliance**: Enterprise-ready security and audit features

## Conclusion

This implementation plan provides a comprehensive roadmap for transforming the OpenAI Codex CLI into an enterprise-ready developer assistant. By leveraging the existing codebase's strengths and adding enterprise-specific features, we can deliver a production-ready solution that meets all PRP requirements while maintaining high performance and security standards.

The phased approach ensures manageable development cycles while delivering incremental value. The multi-agent architecture provides clear separation of concerns and enables future extensibility. The skills system, inspired by Claude Code's plugin architecture, offers a powerful and secure way to extend functionality.

With this plan, the Enterprise Codex CLI will be a robust, secure, and extensible platform for enterprise developer assistance.
