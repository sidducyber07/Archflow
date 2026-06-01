# PHASE 3 — SYSTEM ARCHITECTURE

## 1. PLATFORM ARCHITECTURE

### High-Level Layers

```
┌────────────────────────────────────────────────────────────────────┐
│           PRESENTATION LAYER (Frontend Web/Desktop)               │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ Blueprint Canvas     │  │ Dashboard & Analytics│               │
│  │ (Drag-drop Editor)   │  │ (Metrics, Cost)      │               │
│  └──────────────────────┘  └──────────────────────┘               │
└────────────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌────────────────────────────────────────────────────────────────────┐
│         APPLICATION LAYER (Backend Services - Microservices)      │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ Blueprint Service    │  │ Compilation Service  │               │
│  │ (CRUD, Versioning)   │  │ (Model Adaptation)   │               │
│  ├──────────────────────┤  ├──────────────────────┤               │
│  │ Validation Engine    │  │ Execution Service    │               │
│  │ (Rule Enforcement)   │  │ (Model Calls, Logs)  │               │
│  ├──────────────────────┤  ├──────────────────────┤               │
│  │ Analytics Service    │  │ Auth & Permissions   │               │
│  │ (Aggregation)        │  │ (OAuth, RBAC)        │               │
│  └──────────────────────┘  └──────────────────────┘               │
└────────────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌────────────────────────────────────────────────────────────────────┐
│          DATA LAYER (Persistence & State)                         │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ Blueprint Store      │  │ Execution Logs       │               │
│  │ (PostgreSQL)         │  │ (MongoDB)            │               │
│  └──────────────────────┘  └──────────────────────┘               │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ Cache (Redis)        │  │ File Storage (S3)    │               │
│  │ (Compiled prompts)   │  │ (Exports, Backups)   │               │
│  └──────────────────────┘  └──────────────────────┘               │
└────────────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌────────────────────────────────────────────────────────────────────┐
│          EXTERNAL INTEGRATIONS & APIs                             │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ OpenAI API           │  │ Anthropic Claude API │               │
│  └──────────────────────┘  └──────────────────────┘               │
│  ┌──────────────────────┐  ┌──────────────────────┐               │
│  │ Google Gemini API    │  │ Future LLM Providers │               │
│  └──────────────────────┘  └──────────────────────┘               │
└────────────────────────────────────────────────────────────────────┘
```

**Architectural Rationale:**
- **Layered separation**: Each layer has distinct responsibility (presentation, business logic, persistence).
- **Microservices**: Services scale independently and own their domain.
- **Stateless**: Services can be horizontally scaled without session affinity.
- **Asynchronous communication**: Non-blocking execution pipelines via message queues (future).

---

## 2. SERVICE ARCHITECTURE

### 2.1 Blueprint Service
**Responsibility**: CRUD operations, versioning, collaboration.

**Endpoints**:
```
POST   /api/blueprints              → Create blueprint
GET    /api/blueprints/:id           → Fetch blueprint
PUT    /api/blueprints/:id           → Update (auto-versions)
DELETE /api/blueprints/:id           → Soft delete
GET    /api/blueprints/:id/versions  → List versions
GET    /api/blueprints/:id/versions/:v → Get specific version
POST   /api/blueprints/:id/fork      → Fork blueprint
```

**Data Handled**:
- Blueprint metadata (name, description, author, tags).
- Component list (context, task, constraints, examples, validation).
- Variables and their types.
- Version history and change tracking.
- Collaborators and permissions.

---

### 2.2 Validation Engine
**Responsibility**: Define and execute validation rules.

**Endpoints**:
```
POST   /api/blueprints/:id/validate              → Run validation
POST   /api/blueprints/:id/validation-rules      → Create/update rule
GET    /api/blueprints/:id/validation-rules      → List rules
DELETE /api/blueprints/:id/validation-rules/:rid → Delete rule
```

**Validation Rule Types**:
- **Structural**: Blueprint has required components (context, task).
- **Textual**: Output contains specific keywords or patterns.
- **Format**: Output matches regex (e.g., email format).
- **Length**: Output is within word/character limits.
- **Custom**: User-defined JavaScript/YAML logic.

**Response**:
```json
{
  "blueprint_id": "uuid",
  "passed": true,
  "rules_executed": 5,
  "rules_failed": 0,
  "details": [
    {"rule": "has_context", "status": "pass"},
    {"rule": "has_examples", "status": "pass"},
    {"rule": "max_tokens_500", "status": "pass"}
  ]
}
```

---

### 2.3 Compilation Service
**Responsibility**: Transform blueprint into model-specific prompts.

**Endpoints**:
```
POST   /api/blueprints/:id/compile  → Compile to target model
GET    /api/blueprints/:id/compiled  → List recent compilations
```

**Query Parameters**:
- `model=gpt-4` (or `claude-3-opus`, `gemini-pro`, etc.)
- `version=1.2.0` (optional; defaults to latest)
- `variables={...}` (JSON with runtime values)

**Compilation Flow**:
1. Load blueprint and specified version.
2. Parse components by type.
3. Substitute variables with runtime values.
4. Apply model-specific formatting rules.
5. Assemble final prompt text.
6. Validate compliance with constraints.
7. Return compiled prompt or error.

**Model-Specific Adapters**:
```typescript
// OpenAI GPT-4: Messages format
{
  "format": "messages",
  "messages": [
    {"role": "system", "content": "{{context}}\n\n{{constraints}}"},
    {"role": "user", "content": "{{task}}\n\n{{examples}}"}
  ]
}

// Anthropic Claude: Text with system prompt
{
  "format": "text",
  "system": "{{context}}\n\n{{constraints}}",
  "user_message": "{{task}}\n\n{{examples}}"
}

// Google Gemini: Plain text
{
  "format": "text",
  "prompt": "{{context}}\n\n{{task}}\n\n{{examples}}\n\n{{constraints}}"
}
```

---

### 2.4 Execution Service
**Responsibility**: Run compiled prompts and log results.

**Endpoints**:
```
POST   /api/executions              → Execute blueprint
GET    /api/executions/:id          → Fetch execution result
GET    /api/executions              → List executions (paginated)
GET    /api/blueprints/:id/executions → Executions for specific blueprint
```

**Request**:
```json
{
  "blueprint_id": "uuid",
  "blueprint_version": "1.2.0",
  "model": "gpt-4",
  "variables": {
    "customer_name": "Alice",
    "issue": "App crashed"
  },
  "model_params": {
    "temperature": 0.7,
    "max_tokens": 500
  }
}
```

**Response**:
```json
{
  "execution_id": "exec-uuid",
  "blueprint_id": "bp-uuid",
  "model": "gpt-4",
  "status": "success",
  "compiled_prompt": "...",
  "response": "...",
  "tokens_used": 245,
  "latency_ms": 1234,
  "cost_usd": 0.012,
  "created_at": "2026-06-01T12:34:56Z"
}
```

**Error Handling**:
- Retry logic for transient failures (up to 3 attempts).
- Timeout handling (30s max per request).
- Rate limiting per user/API key.
- Clear error messages for debugging.

---

### 2.5 Analytics Service
**Responsibility**: Aggregate execution data and surface insights.

**Endpoints**:
```
GET    /api/blueprints/:id/analytics     → Metrics for specific blueprint
GET    /api/analytics/workspace          → Cross-blueprint insights
GET    /api/analytics/cost-breakdown     → Cost trends
GET    /api/analytics/most-used          → Popular blueprints
```

**Metrics**:
- **Execution**: Count, success rate, failure reasons.
- **Performance**: Avg latency, token usage distribution, cost per execution.
- **Trends**: Weekly/monthly usage, cost trends, model preferences.
- **Health**: Validation pass rate, error frequency, abandoned blueprints.

**Response**:
```json
{
  "blueprint_id": "uuid",
  "period": "7_days",
  "executions": {
    "total": 1250,
    "success": 1180,
    "failed": 70,
    "success_rate": 0.944
  },
  "performance": {
    "avg_latency_ms": 1100,
    "median_latency_ms": 950,
    "p95_latency_ms": 2100,
    "avg_tokens": 320,
    "total_tokens": 400000
  },
  "cost": {
    "total_usd": 4.80,
    "avg_per_execution": 0.0038
  },
  "models": {
    "gpt-4": {"count": 1000, "pct": 0.80},
    "gpt-4-turbo": {"count": 250, "pct": 0.20}
  },
  "top_errors": [
    {"error": "timeout", "count": 50},
    {"error": "validation_failed", "count": 20}
  ]
}
```

---

## 3. COMPONENT ARCHITECTURE

### Blueprint Data Model

```json
{
  "id": "uuid",
  "name": "Customer Support Responder",
  "description": "Generates empathetic, on-brand support responses.",
  "version": "1.2.3",
  "author_id": "user-uuid",
  "workspace_id": "workspace-uuid",
  "status": "published",
  "created_at": "2026-06-01T10:00:00Z",
  "updated_at": "2026-06-01T12:00:00Z",
  "components": [
    {
      "id": "ctx-001",
      "type": "context",
      "priority": 1,
      "content": "You are a friendly customer support specialist...",
      "tags": ["role", "tone"]
    },
    {
      "id": "tsk-001",
      "type": "task",
      "priority": 2,
      "content": "Generate a support response to the customer's complaint...",
      "tags": ["primary"]
    },
    {
      "id": "con-001",
      "type": "constraints",
      "priority": 3,
      "rules": [
        "Response must be under 150 words",
        "Use friendly but professional tone",
        "Always include a solution or next step"
      ]
    },
    {
      "id": "ex-001",
      "type": "examples",
      "priority": 4,
      "items": [
        {
          "input": "Your app crashed and lost my data!",
          "output": "We're truly sorry this happened. Here's what we're doing..."
        }
      ]
    },
    {
      "id": "val-001",
      "type": "validation",
      "priority": 5,
      "rules": [
        {
          "name": "tone_check",
          "type": "contains_keywords",
          "keywords": ["sorry", "help", "solution"],
          "required_count": 2
        },
        {
          "name": "word_count",
          "type": "length",
          "max_words": 150
        }
      ]
    }
  ],
  "variables": [
    {
      "name": "customer_name",
      "type": "string",
      "required": true,
      "description": "First name of the customer"
    },
    {
      "name": "issue_description",
      "type": "string",
      "required": true,
      "description": "Description of the customer's issue"
    },
    {
      "name": "tone",
      "type": "enum",
      "enum_values": ["formal", "friendly", "empathetic"],
      "required": false,
      "default": "friendly"
    }
  ],
  "metadata": {
    "tags": ["customer-support", "email", "production"],
    "model_targets": ["gpt-4", "gpt-4-turbo", "claude-3-opus"],
    "use_case": "email_generation",
    "domain": "customer_service",
    "team_id": "team-uuid",
    "visibility": "public",
    "last_executed_at": "2026-06-01T12:00:00Z",
    "execution_count": 4520,
    "collaborators": ["user-id-1", "user-id-2"]
  }
}
```

### Component Types & Specifications

| Component | Purpose | Required | Example |
|-----------|---------|----------|----------|
| **Context** | System role, background, expertise | Yes | "You are a data analyst with 10 years of experience..." |
| **Task** | What the model should do | Yes | "Analyze the provided sales data and identify key trends." |
| **Constraints** | Rules and limitations | Optional | "Response must be under 200 words." |
| **Examples** | Few-shot learning pairs | Optional | `{input: "...", output: "..."}` |
| **Validation** | Rules to check output quality | Optional | "Must contain at least 3 metrics." |

**Rationale:**
- Explicit component types enforce systematic thinking.
- Priority ordering ensures correct composition.
- Variables enable dynamic, reusable prompts.
- Validation makes quality explicit and testable.

---

## 4. DATA ARCHITECTURE

### Database Schema: PostgreSQL

#### Table: blueprints
```sql
CREATE TABLE blueprints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES workspaces(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    version VARCHAR(10) NOT NULL,
    author_id UUID NOT NULL REFERENCES users(id),
    components JSONB NOT NULL,
    variables JSONB NOT NULL,
    metadata JSONB,
    status VARCHAR(50) DEFAULT 'draft',
    is_public BOOLEAN DEFAULT FALSE,
    parent_blueprint_id UUID REFERENCES blueprints(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    deleted_at TIMESTAMP,
    
    UNIQUE(workspace_id, name, version)
);

CREATE INDEX idx_blueprints_workspace ON blueprints(workspace_id);
CREATE INDEX idx_blueprints_author ON blueprints(author_id);
CREATE INDEX idx_blueprints_status ON blueprints(status);
CREATE INDEX idx_blueprints_created ON blueprints(created_at DESC);
CREATE INDEX idx_blueprints_public ON blueprints(is_public);
```

#### Table: executions
```sql
CREATE TABLE executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    blueprint_id UUID NOT NULL REFERENCES blueprints(id),
    blueprint_version VARCHAR(10) NOT NULL,
    model VARCHAR(100) NOT NULL,
    compiled_prompt TEXT NOT NULL,
    variables JSONB,
    response TEXT,
    status VARCHAR(50) NOT NULL,
    error_message TEXT,
    tokens_input INT,
    tokens_output INT,
    tokens_total INT,
    latency_ms INT,
    cost_usd DECIMAL(10, 6),
    model_params JSONB,
    user_id UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMP DEFAULT NOW(),
    
    FOREIGN KEY (blueprint_id) REFERENCES blueprints(id)
);

CREATE INDEX idx_executions_blueprint ON executions(blueprint_id);
CREATE INDEX idx_executions_user ON executions(user_id);
CREATE INDEX idx_executions_status ON executions(status);
CREATE INDEX idx_executions_created ON executions(created_at DESC);
CREATE INDEX idx_executions_model ON executions(model);
```

#### Table: validation_rules
```sql
CREATE TABLE validation_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    blueprint_id UUID NOT NULL REFERENCES blueprints(id),
    name VARCHAR(255) NOT NULL,
    rule_type VARCHAR(100) NOT NULL,
    rule_config JSONB NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(blueprint_id, name)
);

CREATE INDEX idx_validation_rules_blueprint ON validation_rules(blueprint_id);
```

### Caching Strategy (Redis)

- **Compiled prompts**: Cache compiled output (key: `compiled:{blueprint_id}:{model}:{variables_hash}`, TTL: 24h).
- **Popular blueprints**: Cache metadata for top 100 blueprints (TTL: 1h).
- **User sessions**: Store user context and permissions (TTL: 8h).

**Rationale**:
- Reduces database load for frequently accessed blueprints.
- Speeds up compilation for repeated variable combinations.
- Enables fast permission checks via cached roles.

---

## 5. COMPILATION ARCHITECTURE

### Compilation Pipeline

```
┌─────────────────────────────┐
│ Blueprint (Stored)          │
└──────────────┬──────────────┘
               │
               ↓
┌─────────────────────────────────────────────┐
│ 1. Load & Validate Structure                │
│    - Verify all required components present │
│    - Check for circular references          │
│    - Validate JSON schema                   │
└──────────────┬──────────────────────────────┘
               │
               ↓
┌──────────────────────────────────────────────────────┐
│ 2. Parse Components by Type & Priority              │
│    - Context (priority 1)                          │
│    - Task (priority 2)                             │
│    - Constraints (priority 3)                       │
│    - Examples (priority 4)                          │
│    - Validation rules (attached)                    │
└──────────────┬───────────────────────────────────────┘
               │
               ↓
┌──────────────────────────────────────────────────────┐
│ 3. Substitute Variables & Runtime Parameters        │
│    - Resolve {{var_name}} placeholders             │
│    - Validate variable types                        │
│    - Handle missing optional variables              │
└──────────────┬───────────────────────────────────────┘
               │
               ↓
┌──────────────────────────────────────────────────────┐
│ 4. Apply Model-Specific Formatting                  │
│    - GPT-4: Convert to messages format              │
│    - Claude: Add system prompt wrapper              │
│    - Gemini: Plain text + config                    │
└──────────────┬───────────────────────────────────────┘
               │
               ↓
┌──────────────────────────────────────────────────────┐
│ 5. Assemble Final Prompt                            │
│    - Order components by priority                   │
│    - Apply token limit constraints                  │
│    - Add validation hints to output                 │
└──────────────┬───────────────────────────────────────┘
               │
               ↓
┌────────────────────────────────┐
│ Compiled Prompt (Model-Ready)  │
└────────────────────────────────┘
```

### Model-Specific Adapters

#### OpenAI GPT-4
```typescript
interface OpenAICompiler {
  compile(blueprint: Blueprint, model: string, variables: Record<string, any>): {
    model: string;
    messages: Array<{role: 'system'|'user'|'assistant', content: string}>;
    temperature?: number;
    max_tokens?: number;
  };
}

// Output format:
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "system",
      "content": "[CONTEXT]\n\n[CONSTRAINTS]"
    },
    {
      "role": "user",
      "content": "[EXAMPLES]\n\n[TASK]"
    }
  ]
}
```

#### Anthropic Claude
```typescript
interface ClaudeCompiler {
  compile(blueprint: Blueprint, model: string, variables: Record<string, any>): {
    model: string;
    system: string;
    messages: Array<{role: 'user'|'assistant', content: string}>;
    max_tokens?: number;
  };
}

// Output format:
{
  "model": "claude-3-opus-20240229",
  "system": "[CONTEXT]\n\n[CONSTRAINTS]",
  "messages": [
    {
      "role": "user",
      "content": "[EXAMPLES]\n\n[TASK]"
    }
  ]
}
```

#### Google Gemini
```typescript
interface GeminiCompiler {
  compile(blueprint: Blueprint, model: string, variables: Record<string, any>): {
    model: string;
    contents: Array<{role: 'user'|'model', parts: Array<{text: string}>}>;
    systemInstruction?: {parts: Array<{text: string}>};
  };
}

// Output format:
{
  "model": "gemini-pro",
  "systemInstruction": {
    "parts": [{"text": "[CONTEXT]\n\n[CONSTRAINTS]"}]
  },
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "[EXAMPLES]\n\n[TASK]"}]
    }
  ]
}
```

**Rationale**:
- Adapters encapsulate model-specific logic; blueprints remain agnostic.
- Easy to add new models by implementing one interface.
- Changes to a model's API only affect its adapter, not core system.

---

## 6. ARCHITECTURAL DECISIONS & RATIONALE

| Decision | Why | Trade-Off |
|----------|-----|----------|
| **Microservices** | Scale services independently; team ownership. | Complexity, inter-service comms, eventual consistency. |
| **JSONB for components** | Flexible schema, rich queries, evolves with product. | Slightly slower than normalized relational schema. |
| **Explicit component types** | Enforces modular thinking; improves clarity. | May feel restrictive; limits edge cases. |
| **Model adapters** | Avoids vendor lock-in; supports diversity. | Maintenance burden for each new model. |
| **Soft deletes** | Preserves audit trail; enables undelete. | Requires careful cleanup; query complexity. |
| **PostgreSQL + MongoDB** | ACID for blueprints; flexible logging. | Dual database complexity; sync issues. |
| **Redis cache** | Fast access to popular blueprints; reduces DB load. | Cache invalidation complexity; memory overhead. |
| **Async execution logging** | Non-blocking, scalable analytics. | Eventual consistency; real-time metrics lag. |

---

## 7. DEPLOYMENT ARCHITECTURE

### MVP Deployment (Phase 1)

```
Containerized Services (Docker):
├─ Blueprint Service (Node.js/Express)
├─ Compilation Service (Python/FastAPI)
├─ Execution Service (Node.js/Express)
├─ Validation Engine (Node.js)
└─ Analytics Service (Python/Celery)

Orchestration: Kubernetes (EKS/GKE)
├─ API Gateway (Nginx)
├─ Load Balancer
└─ Service Mesh (Optional: Istio later)

Databases:
├─ PostgreSQL (RDS)
├─ Redis (ElastiCache)
└─ MongoDB (DocumentDB or Atlas)

External:
├─ OpenAI API (HTTPS)
├─ Auth0 (OAuth2)
└─ Stripe (Future: billing)
```

**Rationale:**
- Containerization enables reproducible builds and easy deployment.
- Kubernetes provides auto-scaling, self-healing, and rollouts.
- Managed databases reduce operational overhead.
- Service mesh (future) enables observability and traffic management.

---

## 8. SECURITY ARCHITECTURE

### Authentication & Authorization
- **OAuth2** via Auth0 or GitHub.
- **RBAC** for workspace roles (Owner, Editor, Viewer).
- **API Keys** for programmatic access (with rate limiting).
- **Encrypted secrets** storage (AWS Secrets Manager).

### Data Protection
- **TLS 1.3** for all network traffic.
- **Encrypted at rest** (RDS encryption, S3 server-side encryption).
- **PII handling**: Execution logs may contain sensitive data; mask or anonymize.
- **Compliance**: SOC 2 certification (roadmap for enterprise tier).

---

## 9. MONITORING & OBSERVABILITY

### Key Metrics
- **Service health**: Request latency, error rates, throughput (Prometheus).
- **Business metrics**: Blueprints created, executions run, users active.
- **Cost tracking**: API calls per model, cost per execution.

### Logging & Tracing
- **Structured logs** to CloudWatch/Datadog.
- **Distributed tracing** (Jaeger) for end-to-end request tracking.
- **Error aggregation** (Sentry) for exception reporting.

---

## 10. SCALABILITY ROADMAP

| Phase | Scaling Focus | Actions |
|-------|---------------|----------|
| MVP | Single model, small team | Optimize for simplicity; manual ops. |
| Phase 2 | Multi-model, team collaboration | Add model adapters; implement caching. |
| Phase 3 | Enterprise, global scale | Multi-region deployment; advanced monitoring. |

