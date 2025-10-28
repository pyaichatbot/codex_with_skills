# AGENTS.md - Enterprise Codex CLI Agent Specifications

This document defines the agent capabilities, behaviors, and interaction patterns for the Enterprise Codex CLI system.

## Agent Overview

The Enterprise Codex CLI implements a **multi-agent architecture** where different specialized agents handle specific aspects of the developer assistance workflow:

1. **Configuration Agent** - Manages settings and environment setup
2. **Security Agent** - Handles redaction, policy enforcement, and access control
3. **Skills Agent** - Manages dynamic tool loading and execution
4. **Provider Agent** - Abstracts LLM provider interactions
5. **Context Agent** - Collects and manages file context and prompts
6. **Audit Agent** - Logs and monitors system activities

## Agent Specifications

### 1. Configuration Agent

**Purpose**: Centralized configuration management and environment setup

**Responsibilities**:
- Load and merge configuration from multiple sources (CLI flags, project config, user config, defaults)
- Validate configuration parameters
- Resolve environment variables and secrets
- Provide configuration to other agents

**Inputs**:
- CLI arguments and flags
- Configuration files (`~/.codexcli/config.yaml`, `.codex/config.yaml`)
- Environment variables
- System keyring/secret stores

**Outputs**:
- Validated configuration object
- Error messages for invalid configurations
- Configuration validation reports

**State Management**:
- Configuration cache
- Validation results
- Environment detection

### 2. Security Agent

**Purpose**: Data sanitization, policy enforcement, and access control

**Responsibilities**:
- Apply redaction rules to all outbound data
- Enforce denylist patterns on file access
- Implement payload size limits
- Manage skill execution permissions
- Sanitize tool outputs before transmission

**Inputs**:
- Raw data payloads (prompts, file contents, tool outputs)
- Redaction rules from `redact.yaml`
- Denylist glob patterns
- File system access requests
- Skill permission requests

**Outputs**:
- Sanitized data payloads
- Access control decisions (allow/deny)
- Security violation alerts
- Redaction audit logs

**State Management**:
- Active redaction rules
- Denylist patterns
- Permission policies
- Security audit trail

**Security Rules**:
```yaml
# Example redaction patterns
- PII: Email addresses, phone numbers, SSNs
- PCI: Credit card numbers, payment data
- Secrets: API keys, passwords, tokens
- Sensitive files: .env, .pem, .pfx files
```

### 3. Skills Agent

**Purpose**: Dynamic tool loading, execution, and management

**Responsibilities**:
- Load skill manifests and handlers
- Convert skill schemas to OpenAI/Azure tool definitions
- Execute skill handlers in sandboxed environment
- Manage skill permissions and policies
- Handle skill versioning and updates

**Inputs**:
- Skill manifest files (`skill.yaml`)
- Skill handler modules (`index.ts`/`index.js`)
- Tool execution requests from LLM
- Permission prompts from users

**Outputs**:
- OpenAI/Azure tool definitions
- Tool execution results
- Permission decisions
- Skill loading status

**State Management**:
- Loaded skills registry
- Permission policies
- Execution sandbox state
- Skill version cache

**Skill Lifecycle**:
1. **Discovery**: Scan skill directories and registries
2. **Loading**: Parse manifests and load handlers
3. **Registration**: Convert to provider tool schemas
4. **Execution**: Run handlers in sandbox when called
5. **Cleanup**: Manage memory and resource cleanup

### 4. Provider Agent

**Purpose**: Abstract LLM provider interactions and streaming

**Responsibilities**:
- Handle OpenAI and Azure OpenAI API calls
- Manage streaming responses
- Implement tool-call loops
- Handle provider-specific authentication
- Manage rate limiting and retries

**Inputs**:
- Sanitized messages and prompts
- Tool definitions from Skills Agent
- Provider configuration
- Streaming preferences

**Outputs**:
- LLM responses (streaming or complete)
- Tool call requests
- Error responses
- Usage metrics

**State Management**:
- Active API connections
- Streaming state
- Tool call context
- Provider-specific settings

**Supported Providers**:
- **OpenAI**: Standard API with function calling
- **Azure OpenAI**: Enterprise deployments with custom endpoints

### 5. Context Agent

**Purpose**: Collect and manage file context and user prompts

**Responsibilities**:
- Read and validate file contents
- Apply denylist filters to file access
- Assemble context for LLM prompts
- Manage file size limits
- Handle multiple file attachments

**Inputs**:
- File paths from CLI arguments
- Denylist patterns from Security Agent
- File size limits
- User prompts

**Outputs**:
- Sanitized file contents
- Assembled context for LLM
- File access errors
- Context validation reports

**State Management**:
- File content cache
- Access permissions
- Context assembly state

### 6. Audit Agent

**Purpose**: Logging, monitoring, and compliance tracking

**Responsibilities**:
- Log all system activities
- Track security rule violations
- Monitor data sanitization
- Generate compliance reports
- Manage audit trail retention

**Inputs**:
- System events from all agents
- Security violations
- Configuration changes
- Tool executions
- Provider interactions

**Outputs**:
- Audit log entries
- Compliance reports
- Security alerts
- Usage analytics (anonymized)

**State Management**:
- Audit log buffer
- Compliance metrics
- Alert thresholds
- Retention policies

## Agent Communication Patterns

### 1. Request-Response Pattern
Most agent interactions follow a synchronous request-response pattern:
```
Configuration Agent → Security Agent: "Validate this config"
Security Agent → Configuration Agent: "Valid" | "Invalid: reason"
```

### 2. Event-Driven Pattern
Security and audit events are propagated asynchronously:
```
Security Agent → Audit Agent: "Security violation detected"
Audit Agent → Log: "Record violation in audit trail"
```

### 3. Pipeline Pattern
Data flows through agents in a pipeline:
```
Context Agent → Security Agent → Provider Agent → Skills Agent
```

## Agent State Management

### Shared State
- Configuration object (read-only after initialization)
- Security policies (updated by Security Agent)
- Audit log (append-only, managed by Audit Agent)

### Agent-Specific State
- Skills registry (Skills Agent)
- Provider connections (Provider Agent)
- File cache (Context Agent)
- Permission policies (Security Agent)

## Error Handling

### Agent-Level Errors
Each agent handles its own errors and provides meaningful error messages to other agents and users.

### System-Level Errors
Critical errors that affect multiple agents are escalated to the main CLI orchestrator.

### Error Categories
1. **Configuration Errors**: Invalid settings, missing required values
2. **Security Errors**: Access denied, policy violations
3. **Provider Errors**: API failures, authentication issues
4. **Skill Errors**: Execution failures, permission denied
5. **System Errors**: Resource exhaustion, network issues

## Performance Considerations

### Agent Initialization
- Lazy loading of non-critical agents
- Caching of frequently accessed data
- Parallel initialization where possible

### Memory Management
- Bounded caches with LRU eviction
- Regular cleanup of temporary data
- Monitoring of memory usage

### Concurrency
- Thread-safe state management
- Async operations where appropriate
- Proper resource cleanup

## Security Considerations

### Agent Isolation
- Each agent operates with minimal required permissions
- Sandboxed execution for skill handlers
- No direct file system access for most agents

### Data Flow Security
- All data flows through Security Agent for sanitization
- No raw data transmission between agents
- Audit trail for all security decisions

### Permission Management
- Granular permissions per skill
- User consent for sensitive operations
- Persistent permission policies

## Testing Strategy

### Unit Tests
- Each agent tested in isolation
- Mock dependencies and external services
- Comprehensive error condition testing

### Integration Tests
- Agent communication patterns
- End-to-end workflows
- Security policy enforcement

### End-to-End Tests
- Complete CLI workflows
- Multi-provider testing
- Security and compliance validation

## Monitoring and Observability

### Metrics
- Agent execution times
- Error rates per agent
- Security rule trigger counts
- Tool execution success rates

### Logging
- Structured logging with correlation IDs
- Different log levels per agent
- Security-sensitive data redaction

### Alerting
- Critical error thresholds
- Security violation alerts
- Performance degradation warnings

## Future Extensibility

### New Agent Types
- Plugin architecture for custom agents
- Standardized agent interfaces
- Agent discovery and registration

### Enhanced Capabilities
- Multi-modal agent support
- Advanced security policies
- Real-time collaboration features

---

This agent specification provides the foundation for building a robust, secure, and extensible enterprise developer assistant system.
