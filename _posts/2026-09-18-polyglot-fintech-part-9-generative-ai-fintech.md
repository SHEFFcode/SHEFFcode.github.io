---
layout: post
title: "Polyglot Fintech Part 9: Enterprise AI Engineering in Banking"
description: "Zero-hallucination financial AI agents and deterministic Tool Calling: Claude on Amazon Bedrock via LangChain with Django Ninja, Langchainrb in Rails 8, Spring AI in Spring Boot 4, and Rust rig-core."
date: 2026-09-18 10:00:00 -0500
image: '/images/enterprise-ai-banking.svg'
image_caption: 'Claude on Amazon Bedrock: authenticated request, shared agent, ownership-checked tool call, audited response'
tags: [Tradeoffs, AI]
---

Generative AI in consumer products is often forgiving—a slightly inaccurate travel recommendation or creative phrasing is acceptable. In **banking and wealth management**, an AI hallucination is unacceptable. If an AI financial assistant hallucinates a client's available account balance as \$45,000 instead of \$4,500, or approves an unauthorized wire transfer, the financial institution faces catastrophic legal liability.

Enterprise financial AI applications demand:
1. **Zero Hallucination via Deterministic Tool Calling**: The LLM is never allowed to calculate account balances or invent ledger data. It must execute deterministic function calls (`query_ledger_balance`) against the transactional database.
2. **Schema-Enforced Structured Outputs**: Responses must conform to strict JSON schemas validated against domain models before reaching clients.
3. **Audit Trails & Prompt Injection Defense**: Every tool call and prompt evaluation must produce immutable, tamper-evident audit logs.

In this ninth installment of our **Polyglot Fintech Architecture Series**, we compare how **Python 3.14+ (LangChain & Pydantic)**, **Ruby on Rails 8.0+ (`langchainrb`)**, **Spring Boot 4.0+ (Spring AI)**, and **Rust 1.85+ (`rig-core`)** build production-grade financial agents. Every example calls **Anthropic Claude through Amazon Bedrock**, so credentials, model access, and audit logging all live in AWS rather than in a separate vendor account.

> **A note on "zero hallucination."** Tool calling keeps the model from *inventing* a balance, but it does not make the model infallible. The model still chooses which tool to call, with which arguments, and then words the answer. Treat the tool result as the source of truth, validate outputs against a schema, and never let the model pick identifiers it hasn't been authorized to see (see "Production Guardrails" below).

---

## Why Bedrock for Claude in a Bank

* **IAM-native access**: no API keys in environment variables. Workloads assume an IAM role (`bedrock:InvokeModel`, or `bedrock:InvokeModelWithResponseStream` for streaming) and credentials come from the standard AWS provider chain.
* **Auditability**: model invocations can be logged to CloudWatch Logs / S3, and API calls appear in CloudTrail.
* **Data residency**: cross-Region *inference profiles* let you pin routing to a geography (`us.`, `eu.`) or allow global routing (`global.`).
* **One API across models**: the **Converse API** gives a uniform request shape for messages and tool use, which is what the Python, Java, and Rust integrations below sit on top of.

All four examples use the Claude Sonnet 5 inference profile **`global.anthropic.claude-sonnet-5`**. Swap in `us.anthropic.claude-sonnet-5` if you need US-only routing, and confirm the exact ID for your account and Region with `aws bedrock list-inference-profiles`. Model IDs and Region availability change, so keep the ID in configuration, not in code.

---

## Deterministic AI Tool Calling Pipeline

```
┌────────────────────────────────────────────────────────────────────────┐
│                   DETERMINISTIC FINANCIAL AI PIPELINE                  │
├────────────────────────────────────────────────────────────────────────┤
│  User: "Can I afford to transfer $8,000 from account ACC-109?"         │
│                           │                                            │
│                           ▼                                            │
│              [ LLM Prompt & Tool Definitions ]                         │
│                           │                                            │
│                           ▼                                            │
│       [ Model Emits Tool Call: query_ledger_balance ]                  │
│       • Arguments: {"account_id": "ACC-109"}                           │
│                           │                                            │
│                           ▼                                            │
│       [ Deterministic Database / Core Ledger Execution ]               │
│       • SELECT balance FROM accounts WHERE id = 'ACC-109'              │
│       • Returns: $12,450.00                                            │
│                           │                                            │
│                           ▼                                            │
│       [ LLM Formulates Final Response with Verified Data ]             │
│       • "Yes. Your balance is $12,450.00, leaving $4,450.00."          │
└────────────────────────────────────────────────────────────────────────┘
```

---

## End-to-End Request Flow

The tool-calling loop is only one step. In production, the agent sits behind an authenticated HTTP endpoint, and the *caller's identity* flows into the tools, never the model's guesses.

```
┌────────────────────────────────────────────────────────────────────────┐
│  POST /api/assistant/ask   {"request_id": "…", "question": "…"}        │
│  Authorization: Bearer <JWT>                                           │
└───────────────────────────────┬────────────────────────────────────────┘
                                ▼
  1. AUTHENTICATE   verify JWT, resolve customer_id        (Part 3)
  2. VALIDATE       non-empty question, max 2,000 chars
  3. CORRELATE      take request_id for the audit trail
                                ▼
  4. INVOKE AGENT   pass customer_id + request_id as call-time context
                                ▼
  5. BEDROCK CALL   Claude receives question + tool definitions
        ▲                       │ stop reason: tool_use
        │                       ▼
        │           6. TOOL EXECUTION  query_ledger_balance("ACC-109")
        │              • ownership check: account belongs to customer_id
        │              • SQL read against the core ledger
        │              • audit event written (request_id, args, result)
        │                       │
        └── 7. tool result sent back to Claude (loop until end_turn)
                                ▼
  8. RESPOND        {"request_id": "...", "answer": "Yes. Your balance..."}
  9. ON FAILURE     Bedrock throttling/timeouts → 503 + Retry-After
```

Each example below has two parts: the **agent and tool**, then the **HTTP endpoint** that wraps it. In every example the tool receives the authenticated customer from the endpoint and checks that the requested account belongs to them. A prompt-injected "check ACC-999" returns "not found" instead of someone else's balance.

---

## Fintech Code Benchmark: The Account Balance Verification Tool

---

### 1. Python 3.14+ (LangChain + `langchain-aws` + Pydantic v2 + Django Ninja)

LangChain v1 replaced the old `AgentExecutor` / `create_tool_calling_agent` pattern with `langchain.agents.create_agent`. The Bedrock chat model is `ChatBedrockConverse` from `langchain-aws`.

**Agent and tool**

The agent is built **once at import time**. Per-request identity is passed at call time through LangChain's runtime context. Tools receive it via a `ToolRuntime` parameter, which is injected by the framework and never appears in the schema sent to the model.

```python
# ai/banking_agent.py
from dataclasses import dataclass
from pydantic import BaseModel, Field
from langchain.agents import create_agent
from langchain.agents.middleware import ToolCallLimitMiddleware
from langchain.tools import tool, ToolRuntime
from langchain_aws import ChatBedrockConverse
from audit.models import AuditEvent
from ledger.models import BankAccount

SYSTEM_PROMPT = "You are a bank financial assistant. Never guess balances; always use tools."

@dataclass
class RequestContext:
    """Trusted, per-request identity. Supplied by the endpoint, never by the model."""
    customer_id: str
    request_id: str

class AccountBalanceInput(BaseModel):
    account_id: str = Field(description="The unique identifier of the bank account, e.g. ACC-109")

@tool(args_schema=AccountBalanceInput)
def query_ledger_balance(account_id: str, runtime: ToolRuntime[RequestContext]) -> str:
    """Query the verified real-time balance for a customer account from the core ledger."""
    ctx = runtime.context
    # Ownership check: the model supplies account_id, the session supplies the owner
    acc = BankAccount.objects.filter(account_id=account_id, owner_id=ctx.customer_id).first()
    AuditEvent.record(
        request_id=ctx.request_id, customer_id=ctx.customer_id,
        tool="query_ledger_balance", args={"account_id": account_id}, found=acc is not None,
    )
    if acc is None:
        return f"Account {account_id} not found."
    return f"Account {account_id} has a verified balance of ${acc.balance:.2f}"

# Credentials come from the AWS provider chain (IAM role, SSO profile, env vars).
# Model client and agent are stateless, so build them once and share across requests.
agent = create_agent(
    ChatBedrockConverse(model="global.anthropic.claude-sonnet-5", region_name="us-east-1"),
    tools=[query_ledger_balance],
    system_prompt=SYSTEM_PROMPT,
    context_schema=RequestContext,
    # Bound the Bedrock <-> tool loop: at most 5 tool calls per invocation
    middleware=[ToolCallLimitMiddleware(run_limit=5)],
)
```

**HTTP endpoint (Django Ninja)**

```python
# api/assistant.py
import uuid
from botocore.exceptions import ClientError
from ninja import NinjaAPI, Schema
from ninja.errors import HttpError
from pydantic import Field
from ai.banking_agent import agent, RequestContext
from accounts.auth import JWTAuth  # JWT verification from Part 3

api = NinjaAPI()
RETRYABLE = {"ThrottlingException", "ServiceUnavailableException", "ModelTimeoutException"}

class AskRequest(Schema):
    request_id: uuid.UUID  # client-generated correlation ID, also used as an idempotency/audit key
    question: str = Field(min_length=1, max_length=2000)

class AskResponse(Schema):
    request_id: str
    answer: str

@api.post("/assistant/ask", response=AskResponse, auth=JWTAuth())
def ask(request, payload: AskRequest):
    request_id = str(payload.request_id)
    try:
        # Runs the Bedrock <-> tool loop until Claude produces a final answer.
        # Identity is injected at call time; the shared agent holds no per-request state.
        result = agent.invoke(
            {"messages": [{"role": "user", "content": payload.question}]},
            context=RequestContext(customer_id=request.auth.customer_id, request_id=request_id),
        )
    except ClientError as e:
        if e.response["Error"]["Code"] in RETRYABLE:
            raise HttpError(503, "Assistant is busy, please retry shortly")
        raise
    return AskResponse(request_id=request_id, answer=result["messages"][-1].text)
```

---

### 2. Ruby on Rails 8.0+ (`langchainrb`)

**Agent and tool**

```ruby
# app/tools/ledger_tool.rb
class LedgerTool
  extend Langchain::ToolDefinition

  define_function :query_ledger_balance, description: 'Queries verified balance from core ledger' do
    property :account_id, type: 'string', description: 'Account ID like ACC-109', required: true
  end

  def initialize(customer:, request_id:)
    @customer = customer
    @request_id = request_id
  end

  def query_ledger_balance(account_id:)
    # Ownership check: scope the lookup to the authenticated customer's accounts
    account = @customer.bank_accounts.find_by(account_id: account_id)
    AuditEvent.create!(request_id: @request_id, customer: @customer, tool: 'query_ledger_balance',
                       args: { account_id: account_id }, found: account.present?)
    return "Account #{account_id} not found" unless account

    "Verified balance for #{account_id} is $#{account.balance}"
  end
end

# app/services/banking_assistant.rb
# langchainrb's Assistant has a dedicated adapter for Anthropic models on AwsBedrock.
class BankingAssistant
  # The Bedrock client is stateless and thread-safe: build it once and share it.
  # Requires the aws-sdk-bedrockruntime gem; credentials come from the AWS provider chain.
  def self.llm
    @llm ||= Langchain::LLM::AwsBedrock.new(
      aws_client_options: { region: 'us-east-1' },
      default_options: {
        chat_model: 'global.anthropic.claude-sonnet-5',
        max_tokens_to_sample: 1024
      }
    )
  end

  def self.ask(question, customer:, request_id:)
    # An Assistant holds message history and the customer-bound tool, so it must be
    # built per request. Sharing one would leak one customer's conversation into another's.
    assistant = Langchain::Assistant.new(
      llm: llm,
      tools: [LedgerTool.new(customer: customer, request_id: request_id)],
      max_turns: 5, # bounds LLM turns in an automatic run (default is 10)
      instructions: 'You are a banking assistant. Never hallucinate balances. Always use LedgerTool.'
    )
    assistant.add_message(content: question)
    assistant.run(auto_tool_execution: true) # Bedrock <-> tool loop until a final answer
    assistant.messages.last.content
  end
end
```

**HTTP endpoint (Rails controller)**

```ruby
# config/routes.rb
namespace :api do
  post 'assistant/ask', to: 'assistants#create'
end

# app/controllers/api/assistants_controller.rb
class Api::AssistantsController < Api::BaseController
  UUID_FORMAT = /\A\h{8}-\h{4}-\h{4}-\h{4}-\h{12}\z/

  before_action :authenticate_customer! # JWT verification from Part 3

  def create
    question = params.require(:question).to_s
    request_id = params.require(:request_id).to_s # client-generated correlation ID
    unless request_id.match?(UUID_FORMAT)
      return render json: { error: 'request_id must be a UUID' }, status: :unprocessable_entity
    end
    if question.blank? || question.length > 2000
      return render json: { error: 'question must be 1-2000 characters' }, status: :unprocessable_entity
    end

    answer = BankingAssistant.ask(question, customer: current_customer, request_id: request_id)
    render json: { request_id: request_id, answer: answer }
  rescue Aws::BedrockRuntime::Errors::ThrottlingException,
         Aws::BedrockRuntime::Errors::ServiceUnavailableException
    response.set_header('Retry-After', '2')
    render json: { error: 'Assistant is busy, please retry shortly' }, status: :service_unavailable
  end
end
```

---

### 3. Java 26+ / Spring Boot 4.0+ (`Spring AI`)

Spring AI provides declarative `@Tool` annotations on Spring beans with strong record typing. Bedrock is wired in through the **Converse** starter (`spring-ai-starter-model-bedrock-converse`), so the Java code itself has no Bedrock-specific classes:

```properties
# application.properties
spring.ai.bedrock.aws.region=us-east-1
spring.ai.bedrock.converse.chat.options.model=global.anthropic.claude-sonnet-5
spring.ai.bedrock.converse.chat.options.max-tokens=1024
```

Spring AI's `ToolContext` carries request-scoped values (the authenticated customer) into tools *without* exposing them to the model.

**Bounding the tool loop.** Since Spring AI 2.0.1, `DefaultToolCallingManager` enforces tool-call limits per turn. The defaults are generous (40 calls per tool, 150 total), and the default breach behavior is to throw. For a read-only balance assistant, tighten them:

```java
// src/main/java/com/fintech/ai/AiConfig.java
package com.fintech.ai;

import org.springframework.ai.model.tool.DefaultToolCallingManager;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AiConfig {

    @Bean
    ToolCallingManager toolCallingManager() {
        return DefaultToolCallingManager.builder()
                .maxTotalToolCalls(5)   // at most 5 tool calls per request
                .maxCallsPerTool(5)
                .onLimitExceeded(ToolCallLimitBehavior.THROW) // or RETURN_ERROR_RESPONSE to let Claude recover
                .build();
    }
}
```

**Agent and tool**

```java
// src/main/java/com/fintech/ai/LedgerTools.java
package com.fintech.ai;

import com.fintech.audit.AuditLog;
import com.fintech.repository.AccountRepository;
import org.springframework.ai.chat.model.ToolContext;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;
import java.math.BigDecimal;

@Component
public class LedgerTools {

    private final AccountRepository accountRepo;
    private final AuditLog auditLog;

    public LedgerTools(AccountRepository accountRepo, AuditLog auditLog) {
        this.accountRepo = accountRepo;
        this.auditLog = auditLog;
    }

    public record BalanceResponse(String accountId, BigDecimal balance, String status) {}

    @Tool(description = "Retrieve the verified, real-time ledger balance for an account")
    public BalanceResponse queryLedgerBalance(
            @ToolParam(description = "Account identifier, e.g. ACC-109") String accountId,
            ToolContext toolContext) {
        String customerId = (String) toolContext.getContext().get("customerId");
        String requestId = (String) toolContext.getContext().get("requestId");

        // Ownership check: the model supplies accountId, the JWT supplies the owner.
        // A missing or foreign account must never look like a $0.00 balance.
        var balance = accountRepo.findBalanceByAccountIdAndOwnerId(accountId, customerId);
        auditLog.record(requestId, customerId, "queryLedgerBalance", accountId, balance.isPresent());
        return balance
                .map(b -> new BalanceResponse(accountId, b, "VERIFIED"))
                .orElseGet(() -> new BalanceResponse(accountId, null, "NOT_FOUND"));
    }
}

// src/main/java/com/fintech/ai/BankingAiService.java
package com.fintech.ai;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;
import java.util.Map;

@Service
public class BankingAiService {

    private final ChatClient chatClient;

    public BankingAiService(ChatClient.Builder builder, LedgerTools ledgerTools) {
        this.chatClient = builder
                .defaultSystem("You are a financial banking assistant. Never guess financial numbers. Always use ledger tools.")
                .defaultTools(ledgerTools)
                .build();
    }

    public String adviseCustomer(String question, String customerId, String requestId) {
        return chatClient.prompt()
                .user(question)
                .toolContext(Map.of("customerId", customerId, "requestId", requestId))
                .call()      // Bedrock <-> tool loop runs inside this call
                .content();
    }
}
```

**HTTP endpoint (Spring MVC controller)**

```java
// src/main/java/com/fintech/api/AssistantController.java
package com.fintech.api;

import com.fintech.ai.BankingAiService;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.ai.model.tool.ToolCallLimitExceededException;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;
import software.amazon.awssdk.services.bedrockruntime.model.ThrottlingException;
import java.util.UUID;

@RestController
@RequestMapping("/api/assistant")
public class AssistantController {

    public record AskRequest(@NotNull UUID requestId,  // client-generated correlation ID
                             @NotBlank @Size(max = 2000) String question) {}
    public record AskResponse(String requestId, String answer) {}

    private final BankingAiService aiService;

    public AssistantController(BankingAiService aiService) {
        this.aiService = aiService;
    }

    @PostMapping("/ask")
    public AskResponse ask(@Valid @RequestBody AskRequest body,
                           @AuthenticationPrincipal Jwt jwt) { // JWT verification from Part 3
        String requestId = body.requestId().toString();
        String answer = aiService.adviseCustomer(body.question(), jwt.getSubject(), requestId);
        return new AskResponse(requestId, answer);
    }

    @ExceptionHandler(ToolCallLimitExceededException.class)
    public ProblemDetail onToolLimit(ToolCallLimitExceededException e) {
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.UNPROCESSABLE_ENTITY, "Request needed too many tool calls");
    }

    @ExceptionHandler(ThrottlingException.class)
    public ResponseEntity<ProblemDetail> onThrottle(ThrottlingException e) {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
                .header(HttpHeaders.RETRY_AFTER, "2")
                .body(ProblemDetail.forStatusAndDetail(
                        HttpStatus.SERVICE_UNAVAILABLE, "Assistant is busy, please retry shortly"));
    }
}
```

> Spring AI may wrap the AWS SDK exception, so verify which exception type reaches your handler in your version. Likewise, confirm that your Spring AI version's auto-configuration picks up a user-defined `ToolCallingManager` bean, and the package of `ToolCallLimitExceededException`.

---

### 4. Rust 1.85+ / `rig-core` + `rig-bedrock` (Compile-Time Type-Safe AI Agent)

In Rust, **`rig-core`** leverages `schemars` and Serde to generate LLM tool schemas at compile time, and the companion **`rig-bedrock`** crate supplies the Bedrock provider (built on the AWS SDK for Rust, so credentials again come from the standard provider chain).

```toml
# Cargo.toml
[dependencies]
rig-core = "0.36"
rig-bedrock = "0.4"
axum = "0.8"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
schemars = "0.8"
rust_decimal = "1"
thiserror = "2"
uuid = { version = "1", features = ["serde"] }
```

**Agent and tool**

```rust
// rust/src/ai/banking_agent.rs
use rig::agent::Agent;
use rig::client::CompletionClient;
use rig::completion::Prompt;
use rig::tool::Tool;
use rig_bedrock::client::Client as BedrockClient;
use rig_bedrock::completion::CompletionModel;
use rust_decimal::Decimal;
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Deserialize, JsonSchema)]
pub struct AccountArgs {
    #[schemars(description = "The customer bank account identifier, e.g. ACC-109")]
    pub account_id: String,
}

#[derive(Serialize, Deserialize)]
pub struct BalanceResult {
    pub account_id: String,
    pub balance: Decimal,
    pub status: &'static str,
}

#[derive(Debug, thiserror::Error)]
pub enum LedgerError {
    #[error("account not found")]
    NotFound,
    #[error("no request context")]
    MissingContext, // fail closed if a tool ever runs outside an authenticated request
}

/// Trusted, per-request identity. Supplied by the endpoint, never by the model.
#[derive(Clone)]
pub struct RequestContext {
    pub customer_id: String,
    pub request_id: Uuid,
}

// Rig's `Tool::call` receives only the model's arguments, so identity travels in a
// Tokio task-local that the endpoint sets around each agent run.
tokio::task_local! {
    static REQUEST_CTX: RequestContext;
}

pub type BankingAgent = Agent<CompletionModel>;

/// Stateless, so the agent and tool are built once and shared across requests.
#[derive(Deserialize, Serialize)]
pub struct LedgerBalanceTool;

impl Tool for LedgerBalanceTool {
    const NAME: &'static str = "query_ledger_balance";
    type Error = LedgerError;
    type Args = AccountArgs;
    type Output = BalanceResult;

    async fn definition(&self, _prompt: String) -> rig::tool::ToolDefinition {
        rig::tool::ToolDefinition {
            name: Self::NAME.to_string(),
            description: "Query real-time verified balance from the core database ledger".to_string(),
            parameters: serde_json::to_value(schemars::schema_for!(AccountArgs)).unwrap(),
        }
    }

    async fn call(&self, args: Self::Args) -> Result<Self::Output, Self::Error> {
        let ctx = REQUEST_CTX.try_with(|c| c.clone()).map_err(|_| LedgerError::MissingContext)?;

        // Ownership check: the model supplies account_id, the JWT supplies customer_id
        let balance = fetch_account_balance(&ctx.customer_id, &args.account_id).await;
        tracing::info!(request_id = %ctx.request_id, customer_id = %ctx.customer_id,
                       account_id = %args.account_id, found = balance.is_some(), "tool call");
        let balance = balance.ok_or(LedgerError::NotFound)?;

        Ok(BalanceResult { account_id: args.account_id, balance, status: "VERIFIED" })
    }
}

/// Build once at startup. Reads AWS_REGION / credentials from the provider chain.
pub fn build_banking_agent(client: &BedrockClient) -> BankingAgent {
    client
        .agent("global.anthropic.claude-sonnet-5")
        .preamble("You are a bank advisor. Never guess balances; always invoke query_ledger_balance.")
        .tool(LedgerBalanceTool)
        .build()
}

/// Run the shared agent for one request; identity is injected at call time.
pub async fn run_banking_agent(
    agent: &BankingAgent,
    ctx: RequestContext,
    question: &str,
) -> Result<String, Box<dyn std::error::Error + Send + Sync>> {
    // Bedrock <-> tool loop runs inside prompt(); `.multi_turn(n)` bounds the tool rounds
    let answer = REQUEST_CTX
        .scope(ctx, async { agent.prompt(question).multi_turn(5).await })
        .await?;
    Ok(answer)
}

async fn fetch_account_balance(_customer_id: &str, _account_id: &str) -> Option<Decimal> {
    Some(Decimal::new(1245000, 2)) // stand-in for: SELECT ... WHERE id = $1 AND owner_id = $2
}
```

**HTTP endpoint (axum)**

```rust
// rust/src/api/assistant.rs
use std::sync::Arc;
use axum::{extract::State, http::{header, StatusCode}, response::{IntoResponse, Response}, Extension, Json};
use serde::{Deserialize, Serialize};
use uuid::Uuid;
use crate::ai::banking_agent::{run_banking_agent, BankingAgent, RequestContext};
use crate::auth::AuthenticatedCustomer; // inserted by the JWT middleware from Part 3

#[derive(Clone)]
pub struct AppState {
    pub agent: Arc<BankingAgent>, // built once at startup via build_banking_agent()
}

#[derive(Deserialize)]
pub struct AskRequest {
    request_id: Uuid, // client-generated correlation ID; serde rejects malformed UUIDs
    question: String,
}

#[derive(Serialize)]
pub struct AskResponse {
    request_id: Uuid,
    answer: String,
}

pub enum ApiError {
    BadRequest(&'static str),
    Unavailable,
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        match self {
            ApiError::BadRequest(msg) => (StatusCode::UNPROCESSABLE_ENTITY, msg).into_response(),
            ApiError::Unavailable => (
                StatusCode::SERVICE_UNAVAILABLE,
                [(header::RETRY_AFTER, "2")],
                "Assistant is busy, please retry shortly",
            ).into_response(),
        }
    }
}

pub async fn ask_handler(
    State(state): State<AppState>,
    Extension(customer): Extension<AuthenticatedCustomer>,
    Json(body): Json<AskRequest>,
) -> Result<Json<AskResponse>, ApiError> {
    if body.question.trim().is_empty() || body.question.len() > 2000 {
        return Err(ApiError::BadRequest("question must be 1-2000 characters"));
    }

    let request_id = body.request_id;
    let ctx = RequestContext { customer_id: customer.id, request_id };
    let answer = run_banking_agent(&state.agent, ctx, &body.question)
        .await
        .map_err(|e| {
            tracing::error!(%request_id, error = %e, "agent run failed");
            ApiError::Unavailable // in production, distinguish throttling from hard failures
        })?;

    Ok(Json(AskResponse { request_id, answer }))
}

// Startup:
//   let client = BedrockClient::from_env()?;
//   let state = AppState { agent: Arc::new(build_banking_agent(&client)) };
//   let app = Router::new().route("/api/assistant/ask", post(ask_handler)).with_state(state);
```

> **Maturity note:** `rig-core` is still early and less mature than the Python, Java, and Ruby options above. Rust has no standard AI framework yet, and Rig is one of several. Its ecosystem, documentation, and integrations are smaller, and the Bedrock provider is a separate companion crate. For a production banking workload, weigh it against calling Bedrock's Converse API directly with the official `aws-sdk-bedrockruntime` crate, which is the more stable, AWS-supported path at the cost of writing the tool-use loop yourself.
>
> **Task-local caveat:** the context is visible only to code running in the same Tokio task as `run_banking_agent`. If a framework version ever runs tool calls on a spawned task, `REQUEST_CTX` won't be set and the tool fails closed with `MissingContext` instead of reading the wrong customer's data. Verify this with an integration test against your pinned `rig-core` version.
>
> **Version caveat:** `rig-core` is pre-1.0 and its trait signatures (for example `Tool::Error`, the shape of `ToolDefinition::parameters`, and the multi-turn prompt builder) have shifted between releases. Pin exact versions and check the `rig-bedrock` examples for the release you use.

---

## Production Guardrails

* **Authorize the tool, not the prompt.** The examples above resolve the owner from the *authenticated session* and scope every lookup to it, so a prompt-injected "check ACC-999" cannot read someone else's balance. Return the same "not found" for foreign and nonexistent accounts so the tool doesn't leak which IDs exist. This is the same identity flow as the checks in [Part 3](/blog/polyglot-fintech-part-3-auth-mfa-security/).
* **Bound the loop.** Cap tool rounds, request size, and token output so a confused or manipulated model can't spin on repeated calls.
* **Return explicit statuses.** A missing account is `NOT_FOUND`, never `0.00`.
* **Use Amazon Bedrock Guardrails** for prompt-attack filtering, PII redaction, and denied topics, applied at the Bedrock layer in addition to your own validation.
* **Log every tool call.** Persist request ID, caller identity, tool name, arguments, and result to an append-only audit store. The `request_id` returned to the client lets support correlate a complaint with the exact tool calls.
* **Handle throttling.** Bedrock enforces per-model quotas; surface 503 with `Retry-After` and consider retries with backoff.
* **Keep money-moving tools separate and gated.** Read-only tools like this one can run autonomously; transfers should require human or step-up confirmation outside the model loop.

---

## AI Framework Comparison for Financial Services

| Feature | Python LangChain | Ruby Langchainrb | Spring AI | Rust `rig-core` |
|---|---|---|---|---|
| **Bedrock Integration** | `langchain-aws` (`ChatBedrockConverse`) | `Langchain::LLM::AwsBedrock` (Anthropic adapter) | `spring-ai-starter-model-bedrock-converse` | `rig-bedrock` companion crate |
| **Tool Definition** | `@tool` decorator | `define_function` DSL | `@Tool` method annotation | **`Tool` trait with `JsonSchema`** |
| **Schema Validation** | Pydantic v2 | JSON Schema hash | Jackson / Reflection | **Compile-Time via `schemars`** |
| **Streaming Support** | Async generators | SSE Callbacks | Reactive Flux / SSE | **Async Tokio Streams** |
| **Per-Request Identity in Tools** | `ToolRuntime` + `context=` | Tool object built per request | `ToolContext` | Tokio task-local |
| **Tool-Loop Bound** | `ToolCallLimitMiddleware` | `max_turns:` (default 10) | `ToolCallingManager` limits (2.0.1+) | `.multi_turn(n)` |
| **Ease of Use** (1 = best) | **#1**: easiest to start | **#2**: simple API, thin docs | **#3**: natural for Spring teams, many concepts | **#4**: steepest, most manual wiring |
| **Feature Set** (1 = best) | **#1**: broadest | **#4**: focused | **#2**: broad and growing | **#3**: core agent features |
| **Maturity** (1 = best) | **#1**: 1.x, long-term support | **#3**: community project | **#2**: 2.x, vendor-backed | **#4**: pre-1.0 |

### Ease of Use

Ranked 1 (best) to 4.

1. **Python (LangChain):** the shortest path from zero to a working agent: a decorator for the tool, one `create_agent` call, and a dict in and out. The friction is the API churn. The v1 release replaced `AgentExecutor` and `create_tool_calling_agent`, so older tutorials and Stack Overflow answers no longer match current code.
2. **Ruby (Langchainrb):** a small, readable surface. A `define_function` DSL and an `Assistant` that runs the loop with `run(auto_tool_execution: true)`. Documentation and examples are thinner than the other three, so expect to read the source (as we did to confirm Bedrock support).
3. **Java (Spring AI):** very natural if you already live in Spring. `@Tool` beans, a `ChatClient` builder, and property-driven Bedrock configuration. The cost is concept count: advisors, tool callbacks, `ToolCallingManager`, and `ToolContext`.
4. **Rust (`rig-core`):** the most manual. You implement a `Tool` trait, derive schemas, and thread per-request identity yourself (a task-local in our example) because the trait's `call` receives only the model's arguments. In return, the compiler checks a lot for you.

### Feature Set

Ranked 1 (best) to 4.

1. **Python (LangChain):** the broadest of the four. Beyond tool calling, it has runtime context, built-in middleware (tool-call limits, PII detection), memory and a store, and LangGraph for multi-step workflows. LangSmith provides tracing and evaluation.
2. **Java (Spring AI):** a strong set for production services: a Bedrock Converse integration, declarative tools, `ToolContext`, an advisor chain for observing and intercepting each tool-call iteration, and configurable tool-call limits. It also plugs into the rest of Spring (Security, Micrometer observability, Actuator).
3. **Rust (`rig-core`):** agents, tools, completion and embedding models, streaming, and a range of providers, with Bedrock as a separate crate. Compile-time schemas are a real strength. Guardrail-style features such as middleware and call limits are thinner or manual.
4. **Ruby (Langchainrb):** assistants, tools, and basics like turn limits, with a Bedrock adapter for Anthropic models. Our Bedrock path uses the `InvokeModel` API rather than Converse, and the Assistant adapter only covers Anthropic models on Bedrock. Advanced orchestration is mostly yours to build.

### Maturity

Ranked 1 (best) to 4.

1. **Python (LangChain):** the most mature ecosystem, now on 1.x, which its release policy designates a long-term-support line until 2.0. The caveat is a history of large breaking changes across 0.x versions, so pin your versions.
2. **Java (Spring AI):** vendor-backed by the Spring team and on 2.x, so it is the most "enterprise-shaped" option. It has had real API churn between 1.x and 2.x (renamed starters, removed bean-resolution behavior), and some features, like tool-call limits, are recent. Read the release notes for the version you pin.
3. **Ruby (Langchainrb):** a community-maintained gem rather than a vendor-backed project. It works, but the ecosystem and release cadence are smaller. Check recent commits and open issues before committing a bank workload to it.
4. **Rust (`rig-core`):** the least mature. `rig-core` and `rig-bedrock` are both pre-1.0, trait signatures shift between releases, and Rust has no standard AI framework yet. Calling Bedrock's Converse API directly with the official AWS SDK is the lower-risk alternative.

---

In **Part 10**, we tackle **Memory Management & Garbage Collection Latency**: Eliminating Stop-The-World latency spikes in financial trading engines.
