<!-- b64303a0-b40d-4778-9d70-613c8f11c168 940c6b3b-918c-40e8-8300-b31edcb48bea -->
# Phase-wise Implementation Plan for Enterprise Codex CLI

## Phase 1: Foundation (Weeks 1-2)

### Objective

Establish enterprise foundation with rebranding, enhanced configuration, and basic security controls.

### File Structure to Create

```
codex-enterprise/
├── SECURITY.md                  # Security documentation
├── COMPLIANCE.md                # Compliance guidelines
├── src/
│   ├── agents/
│   │   ├── mod.rs              # Agents module
│   │   └── config.rs           # Configuration Agent stub
│   ├── security/
│   │   ├── mod.rs              # Security module
│   │   ├── redactor.rs         # Redaction engine
│   │   ├── denylist.rs         # File access control
│   │   ├── payload_limits.rs   # Size enforcement
│   │   └── keyring.rs          # OS keyring integration
│   └── config/
│       └── enterprise.rs        # Enterprise config structures
└── config/
    ├── config.yaml.example      # Example enterprise config
    └── redact.yaml.example      # Example redaction rules
```

### Tasks

1. **Rename and Rebrand**

   - Update Cargo.toml package name to `codex-enterprise`
   - Update binary name in codex-cli/package.json
   - Update README.md with enterprise branding
   - Preserve Apache-2.0 LICENSE

2. **Configuration Enhancement**

   - Create `src/config/enterprise.rs` with EnterpriseConfig struct
   - Add support for `~/.codexcli/config.yaml` loading
   - Implement config merging (CLI flags > project > user > defaults)
   - Add redact.yaml loading support

3. **Security Agent Implementation**

   - Create `src/security/redactor.rs` with Redactor struct and regex engine
   - Create `src/security/denylist.rs` with glob pattern matching
   - Create `src/security/payload_limits.rs` with size checking
   - Create `src/security/keyring.rs` wrapper for OS keyring

4. **Documentation**

   - Create SECURITY.md with security practices
   - Create COMPLIANCE.md with data handling policies
   - Update README.md with enterprise features

### Deliverables

- Renamed CLI binary: `codex-enterprise`
- Enhanced configuration system with YAML support
- Basic redaction and denylist functionality
- Security and compliance documentation

---

## Phase 2: Skills System (Weeks 3-4)

### Objective

Implement dynamic skills system with manifest loading, sandboxed execution, and permission management.

### File Structure to Create

```
src/
├── agents/
│   └── skills.rs                # Skills Agent
├── skills/
│   ├── mod.rs                   # Skills module
│   ├── manifest.rs              # YAML manifest parser
│   ├── registry.rs              # Skill discovery and loading
│   ├── executor.rs              # Sandboxed execution
│   ├── permissions.rs           # Permission management
│   ├── sandbox.rs               # Sandbox wrapper
│   └── types.rs                 # Skill type definitions
└── providers/
    └── tool_conversion.rs       # Convert skills to OpenAI/Azure tools

skills/                          # Example skills directory
├── code_ops.formatter/
│   ├── skill.yaml
│   └── index.ts
└── file_ops.reader/
    ├── skill.yaml
    └── index.ts
```

### Tasks

1. **Skill Manifest System**

   - Create `src/skills/manifest.rs` with SkillManifest struct
   - Implement YAML parsing for skill.yaml files
   - Add manifest validation logic

2. **Skill Registry**

   - Create `src/skills/registry.rs` with SkillRegistry
   - Implement directory scanning for skill discovery
   - Add lazy loading mechanism
   - Create skill caching system

3. **Skill Execution**

   - Create `src/skills/executor.rs` with SkillExecutor
   - Integrate with existing sandbox system (SandboxManager)
   - Add TypeScript/JavaScript handler execution
   - Implement timeout and memory limits

4. **Permission System**

   - Create `src/skills/permissions.rs` with PermissionManager
   - Implement first-time permission prompts
   - Add persistent permission storage (~/.codex/skills.policy.json)
   - Create permission validation logic

5. **Provider Integration**

   - Create `src/providers/tool_conversion.rs`
   - Implement conversion from SkillManifest to OpenAI tool schema
   - Add tool registration to existing provider clients

### Deliverables

- Working skill loading system
- 2-3 example skills (formatter, file reader)
- Sandboxed execution environment
- Permission management with persistence

---

## Phase 3: Provider Enhancement (Weeks 5-6)

### Objective

Enhance provider support for seamless OpenAI/Azure switching with unified tool-call loop.

### File Structure to Create

```
src/
├── agents/
│   ├── provider.rs              # Provider Agent
│   └── security.rs              # Security Agent (enhanced)
├── providers/
│   ├── mod.rs                   # Enhanced providers module
│   ├── types.rs                 # Enhanced provider traits
│   ├── tool_loop.rs             # Unified tool-call loop
│   ├── openai_tools.rs          # OpenAI function calling
│   ├── azure_tools.rs           # Azure function calling
│   └── gateway.rs               # Gateway routing support
└── cli/
    └── provider_flags.rs        # CLI flags for provider selection
```

### Tasks

1. **Provider Abstraction Enhancement**

   - Enhance `src/providers/types.rs` with unified ProviderTrait
   - Add support for tool definitions in provider config
   - Implement provider factory pattern

2. **Tool-Call Loop**

   - Create `src/providers/tool_loop.rs` with unified loop
   - Implement message history management
   - Add tool result formatting
   - Handle streaming with tool calls

3. **OpenAI Function Calling**

   - Create `src/providers/openai_tools.rs`
   - Implement OpenAI function calling protocol
   - Add tool result to message conversion

4. **Azure Function Calling**

   - Create `src/providers/azure_tools.rs`
   - Implement Azure deployment-specific tool calling
   - Add api-version parameter handling

5. **CLI Integration**

   - Add `--provider` flag to CLI
   - Implement provider switching logic
   - Add `--skills` flag for on-demand loading

6. **Security Integration**

   - Enhance Security Agent to sanitize tool outputs
   - Add redaction to tool call arguments
   - Implement denylist checks before tool execution

### Deliverables

- Multi-provider support (OpenAI + Azure)
- Working tool-call loop with streaming
- CLI flags for provider and skills
- Integrated security controls

---

## Phase 4: Audit & Compliance (Weeks 7-8)

### Objective

Add enterprise audit logging, compliance reporting, and comprehensive testing.

### File Structure to Create

```
src/
├── agents/
│   ├── audit.rs                 # Audit Agent
│   └── context.rs               # Context Agent
├── audit/
│   ├── mod.rs                   # Audit module
│   ├── local.rs                 # Local audit logging
│   ├── compliance.rs            # Compliance reporting
│   ├── security_events.rs       # Security event tracking
│   └── types.rs                 # Audit type definitions
└── context/
    ├── mod.rs                   # Context module
    └── collector.rs             # File context collection

test/
├── integration/
│   ├── skills_test.rs           # Skills integration tests
│   ├── providers_test.rs        # Provider integration tests
│   └── security_test.rs         # Security integration tests
├── e2e/
│   ├── openai_e2e.rs           # OpenAI E2E tests
│   ├── azure_e2e.rs            # Azure E2E tests
│   └── sanitization_e2e.rs     # Security E2E tests
└── unit/
    ├── redactor_test.rs         # Redaction unit tests
    └── denylist_test.rs         # Denylist unit tests

docs/
├── QUICKSTART.md                # Quick start guide
├── SKILLS.md                    # Skills development guide
├── SECURITY_GUIDE.md            # Security best practices
└── COMPLIANCE_GUIDE.md          # Compliance guidelines
```

### Tasks

1. **Audit Logging**

   - Create `src/audit/local.rs` with AuditLogger
   - Implement structured logging with sanitized data
   - Add audit log rotation and retention
   - Create audit log format (timestamp, user, provider, hash, rules)

2. **Compliance Reporting**

   - Create `src/audit/compliance.rs` with ComplianceTracker
   - Implement compliance report generation
   - Add metrics collection (redactions, denials, skill executions)
   - Create export formats (JSON, CSV)

3. **Security Event Tracking**

   - Create `src/audit/security_events.rs`
   - Track redaction rule triggers
   - Track denylist violations
   - Track permission denials

4. **Context Agent**

   - Create `src/agents/context.rs` with ContextAgent
   - Implement file content collection
   - Add denylist checking for file access
   - Implement size limits for file attachments

5. **Testing Suite**

   - Create unit tests for all agents
   - Add integration tests for workflows
   - Implement E2E tests with mock providers
   - Add security validation tests

6. **Documentation**

   - Create QUICKSTART.md with examples
   - Create SKILLS.md for skill development
   - Create SECURITY_GUIDE.md with security practices
   - Create COMPLIANCE_GUIDE.md with policies
   - Update main README.md

7. **CI/CD Pipeline**

   - Update .github/workflows/ci.yml
   - Add linting and type checking
   - Add test execution
   - Add SBOM generation
   - Add artifact signing

### Deliverables

- Complete audit and compliance system
- Comprehensive test suite (unit, integration, E2E)
- Full documentation set
- CI/CD pipeline with security checks

---

## Cross-Phase Considerations

### Integration Points

- Phase 1 security controls used by all later phases
- Phase 2 skills integrated with Phase 3 providers
- Phase 4 audit logs all activities from previous phases

### Backwards Compatibility

- Maintain existing Codex CLI commands where possible
- Add new enterprise flags without breaking existing usage
- Provide migration guide for existing users

### Performance Targets

- Startup time: <2s
- Skill loading: <500ms
- Skill execution: <100ms overhead
- Redaction: <50ms per payload

### Security Checkpoints

- Phase 1: Basic redaction working
- Phase 2: Skills sandboxed and permission-gated
- Phase 3: All provider traffic sanitized
- Phase 4: Complete audit trail

---

## File Organization Summary

### New Directories

- `src/agents/` - Multi-agent architecture
- `src/security/` - Security controls
- `src/skills/` - Skills system
- `src/audit/` - Audit and compliance
- `skills/` - Default skills
- `test/integration/` - Integration tests
- `test/e2e/` - End-to-end tests
- `docs/` - Documentation

### Modified Directories

- `src/providers/` - Enhanced provider support
- `src/config/` - Enterprise configuration
- `.github/workflows/` - Enhanced CI/CD

### Configuration Files

- `~/.codexcli/config.yaml` - Enterprise config
- `~/.codex/redact.yaml` - Redaction rules
- `~/.codex/skills.policy.json` - Permission policies
- `~/.codex/audit.log` - Audit log

---

## Validation Checklist

### Phase 1 Validation

- [ ] CLI renamed to codex-enterprise
- [ ] Config loading from multiple sources
- [ ] Redaction rules applied
- [ ] Denylist blocks sensitive files

### Phase 2 Validation

- [ ] Skills loaded from manifest
- [ ] Sandboxed execution working
- [ ] Permission prompts shown
- [ ] Permissions persisted

### Phase 3 Validation

- [ ] OpenAI provider with tools
- [ ] Azure provider with tools
- [ ] Tool-call loop functional
- [ ] Streaming with tools

### Phase 4 Validation

- [ ] Audit logs written
- [ ] Compliance reports generated
- [ ] All tests passing
- [ ] Documentation complete

### To-dos

- [ ] Phase 1: Rename and rebrand CLI to codex-enterprise
- [ ] Phase 1: Implement enterprise configuration system
- [ ] Phase 1: Create security agent with redaction and denylist
- [ ] Phase 1: Create SECURITY.md and COMPLIANCE.md
- [ ] Phase 2: Implement skill manifest parsing system
- [ ] Phase 2: Create skill registry with discovery and loading
- [ ] Phase 2: Implement sandboxed skill execution
- [ ] Phase 2: Add permission management system
- [ ] Phase 3: Enhance provider abstraction for multi-provider support
- [ ] Phase 3: Implement unified tool-call loop
- [ ] Phase 3: Add OpenAI function calling support
- [ ] Phase 3: Add Azure function calling support
- [ ] Phase 4: Implement comprehensive audit logging
- [ ] Phase 4: Add compliance reporting system
- [ ] Phase 4: Create comprehensive test suite
- [ ] Phase 4: Complete all documentation