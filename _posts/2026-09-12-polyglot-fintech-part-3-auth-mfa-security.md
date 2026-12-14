---
layout: post
title: "Polyglot Fintech Part 3: Authentication, Authorization & MFA"
description: "Hardening financial systems: Cross-comparing Django 6 + Django Ninja, Rails 8, Spring Boot 4 + Spring Security 7, and Rust Axum 0.8+ with Step-Up MFA and PCI-DSS compliance."
date: 2026-09-12 10:00:00 -0500
image: '/images/auth-mfa-security.svg'
image_caption: 'A $15,000 wire transfer passes JWT, ownership, threshold and step-up MFA checks in Django, Rails, Spring and Axum'
tags: [Technologies, Fintech, Polyglot, Security, Authentication, MFA, Architecture]
---

In consumer web applications, an authentication bug might leak a user profile picture or email preference. In **Fintech**, an authentication or authorization failure leads to unauthorized wire transfers, ledger tampering, and catastrophic regulatory fines under PCI-DSS, SOC-2 Type II, and PSD2.

Financial APIs demand more than simple username/password verification:
1. **Multi-Factor Authentication (MFA)**: TOTP / WebAuthn FIDO2 keys for identity verification.
2. **Context-Aware Step-Up Authorization**: A user may view account balances with an active session, but executing an external wire transfer exceeding \$10,000 mandates an immediate step-up cryptographic MFA prompt within the last 5 minutes.
3. **Audit Trails & Tamper Resistance**: Every authorization check must produce immutable audit log entries.

In this third installment of our **Polyglot Fintech Architecture Series**, we compare how **Django 6.0+ (Django Ninja + `django-allauth`)**, **Ruby on Rails 8.0+ (Devise/Rodauth + Pundit)**, **Spring Boot 4.0+ (Spring Security 7)**, and **Rust 1.85+ (Axum 0.8+ with Tower)** enforce financial security.

---

## The Authorization & Security Pipeline

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    STEP-UP MFA TRANSACTION PIPELINE                        │
├────────────────────────────────────────────────────────────────────────────┤
│  POST /api/transfers/wire ($15,000)                                        │
│               │                                                            │
│               ▼                                                            │
│   [ 1. Session / JWT Verification ] ─── Invalid ──> 401 Unauthorized      │
│               │ Valid                                                      │
│               ▼                                                            │
│   [ 2. Account Ownership Check ]   ─── Not Owner ─> 403 Forbidden          │
│               │ Owner Verified                                             │
│               ▼                                                            │
│   [ 3. Amount Threshold > $10k? ]                                          │
│        ├── NO  ───────────────────────────────────────────┐                 │
│        └── YES ─> [ 4. MFA Verified < 300s ago? ]        │                 │
│                        ├── NO  ──> 428 Precondition Req   │                 │
│                        └── YES ───────────────────────────┤                 │
│                                                           ▼                 │
│                                              [ Execute Wire Transfer ]     │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Fintech Code Benchmark: The Step-Up MFA Wire Transfer Endpoint

Let's inspect how each framework enforces:
* JWT / Session authentication.
* Source account ownership verification.
* Step-Up MFA enforcement when `amount >= 10,000.00`.

---

### 1. Python: Django 6.0+ & Django Ninja with `django-allauth`

Django 6 paired with Django Ninja provides type-safe, OpenAPI-compliant endpoints, while `django-allauth` handles headless MFA and TOTP:

```python
# ledger/api.py
from datetime import datetime, timezone, timedelta
from decimal import Decimal
from ninja import NinjaAPI, Schema
from ninja.security import HttpBearer
from ninja.errors import HttpError
from django.contrib.auth import get_user_model
from django.shortcuts import get_object_or_404
from allauth.mfa.models import Authenticator
from .auth import validate_jwt_token
from .models import BankAccount, WireTransfer

api = NinjaAPI(title="Core Banking API", version="6.0")

STEP_UP_CHALLENGE = 'Bearer error="insufficient_user_authentication", max_age=300'

class StepUpRequired(Exception):
    """Raised when a high-value action needs a fresh MFA verification."""

@api.exception_handler(StepUpRequired)
def step_up_required(request, exc):
    response = api.create_response(request, {"detail": "Step-up MFA required"}, status=428)
    response["WWW-Authenticate"] = STEP_UP_CHALLENGE  # tells the client how to recover
    return response

class AuthBearer(HttpBearer):
    def authenticate(self, request, token):
        claims = validate_jwt_token(token)  # signature, expiry, issuer, audience
        if claims is None:
            return None  # Django Ninja answers 401 Unauthorized
        request.jwt_claims = claims  # keep claims for the step-up MFA check
        return get_user_model().objects.filter(pk=claims["sub"]).first()

class WireTransferRequest(Schema):
    source_account_id: str
    target_iban: str
    amount: Decimal

class WireTransferResponse(Schema):
    transfer_id: str
    status: str
    amount: Decimal

@api.post("/transfers/wire", response=WireTransferResponse, auth=AuthBearer())
def execute_wire_transfer(request, payload: WireTransferRequest):
    user = request.auth
    account = get_object_or_404(BankAccount, id=payload.source_account_id)

    # 1. Authorization: Does user own this account?
    if account.owner_id != user.id:
        raise HttpError(403, "Forbidden: You do not own the source account.")

    # 2. Step-Up MFA: For amounts >= $10,000, require MFA within last 5 minutes
    if payload.amount >= Decimal("10000.00"):
        last_mfa = request.jwt_claims.get("mfa_verified_at")  # epoch seconds, set when the token was issued
        if not last_mfa:
            raise StepUpRequired()

        mfa_time = datetime.fromtimestamp(last_mfa, tz=timezone.utc)
        if datetime.now(timezone.utc) - mfa_time > timedelta(minutes=5):
            raise StepUpRequired()

    # 3. Execution
    transfer = WireTransfer.objects.create(
        source_account=account,
        target_iban=payload.target_iban,
        amount=payload.amount,
        status="COMPLETED"
    )
    return {"transfer_id": str(transfer.id), "status": transfer.status, "amount": transfer.amount}
```

**Where the JWT is verified.** `AuthBearer` delegates to a PyJWT helper. An invalid or expired token returns `None`, which Django Ninja turns into a 401 before the endpoint runs:

```python
# ledger/auth.py
import jwt  # PyJWT
from django.conf import settings

def validate_jwt_token(token: str) -> dict | None:
    try:
        return jwt.decode(
            token,
            settings.JWT_PUBLIC_KEY,
            algorithms=["RS256"],              # never accept the algorithm from the token header
            audience="core-banking-api",
            issuer=settings.JWT_ISSUER,
            options={"require": ["exp", "sub"]},
        )
    except jwt.PyJWTError:
        return None
```

---

### 2. Ruby on Rails 8.0+ (Devise/Rodauth + Pundit Policy Objects)

In Rails 8, business rules stay out of controllers and live inside declarative **Pundit** policy objects:

```ruby
# app/policies/wire_transfer_policy.rb
class WireTransferPolicy < ApplicationPolicy
  STEP_UP_THRESHOLD = BigDecimal('10000.00')

  def create?
    owns_source_account? && !step_up_required?
  end

  # Separate from create? so the controller can answer 428 (recoverable) instead of 403
  def step_up_required?
    record.amount >= STEP_UP_THRESHOLD && !fresh_mfa?
  end

  private

  def owns_source_account?
    record.source_account.owner_id == user.id
  end

  # Wires >= $10,000 need an MFA verification within the last 5 minutes
  def fresh_mfa?
    verified_at = user.last_mfa_authenticated_at
    verified_at.present? && verified_at >= 5.minutes.ago
  end
end

# app/controllers/api/v1/wire_transfers_controller.rb
module Api
  module V1
    class WireTransfersController < ApplicationController
      STEP_UP_CHALLENGE = 'Bearer error="insufficient_user_authentication", max_age=300'.freeze

      before_action :authenticate_user! # devise-jwt verifies the Bearer token here (401 if invalid)

      def create
        account = current_user.bank_accounts.find(params[:source_account_id])
        @transfer = WireTransfer.new(
          source_account: account,
          target_iban: params[:target_iban],
          amount: params[:amount].to_d
        )

        # Authorize via Pundit policy
        authorize @transfer

        @transfer.save!
        render json: { transfer_id: @transfer.id, status: 'COMPLETED', amount: @transfer.amount }
      rescue Pundit::NotAuthorizedError
        if policy(@transfer).step_up_required?
          response.set_header('WWW-Authenticate', STEP_UP_CHALLENGE)
          render json: { error: 'Step-up MFA required' }, status: :precondition_required # 428
        else
          render json: { error: 'Forbidden' }, status: :forbidden
        end
      end
    end
  end
end
```

**Where the JWT is verified.** Devise does not handle JWTs out of the box. The `devise-jwt` gem adds a Warden strategy that reads the `Authorization: Bearer ...` header, checks the signature and expiry, and loads the user. `authenticate_user!` returns 401 when that fails:

```ruby
# config/initializers/devise.rb
Devise.setup do |config|
  config.jwt do |jwt|
    jwt.secret = Rails.application.credentials.devise_jwt_secret_key
    jwt.dispatch_requests = [['POST', %r{^/api/v1/login$}]]     # issue a token on login
    jwt.revocation_requests = [['DELETE', %r{^/api/v1/logout$}]] # revoke on logout
    jwt.expiration_time = 15.minutes.to_i
  end
end

# app/models/user.rb
class User < ApplicationRecord
  include Devise::JWT::RevocationStrategies::JTIMatcher  # per-user jti column enables revocation
  devise :database_authenticatable, :jwt_authenticatable, jwt_revocation_strategy: self
end
```

With Rodauth, the equivalent is `enable :jwt` in the Rodauth config, and `rodauth.require_authentication` replaces `authenticate_user!`. Unlike the other three frameworks, this example keeps MFA freshness **server-side** (`users.last_mfa_authenticated_at`) instead of in a token claim. A claim is only as fresh as the token that carries it, while the database column can be updated or cleared immediately.

---

### 3. Java 26+ (Spring Boot 4.0+ & Spring Security 7 with SpEL)

Spring Security 7 uses method security annotations evaluated with Spring Expression Language (SpEL):

```java
// src/main/java/com/fintech/controller/WireTransferController.java
package com.fintech.controller;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;
import java.math.BigDecimal;
import java.time.Instant;

@RestController
@RequestMapping("/api/transfers")
public class WireTransferController {

    public record WireRequest(String sourceAccountId, String targetIban, BigDecimal amount) {}
    public record WireResponse(String transferId, String status, BigDecimal amount) {}

    @PostMapping("/wire")
    @PreAuthorize("@bankingSecurity.canExecuteWire(authentication, #request)")
    public WireResponse executeWire(
            @AuthenticationPrincipal Jwt principal,
            @RequestBody WireRequest request
    ) {
        return new WireResponse("tx_99812", "COMPLETED", request.amount());
    }
}

// src/main/java/com/fintech/security/BankingSecurityService.java
package com.fintech.security;

import com.fintech.controller.WireTransferController.WireRequest;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Component;
import java.math.BigDecimal;
import java.time.Instant;

@Component("bankingSecurity")
public class BankingSecurityService {

    public boolean canExecuteWire(Authentication auth, WireRequest request) {
        Jwt jwt = (Jwt) auth.getPrincipal();
        String userId = jwt.getSubject();

        // 1. Verify account ownership
        if (!isAccountOwnedBy(request.sourceAccountId(), userId)) {
            return false;
        }

        // 2. Step-Up MFA check for transfers >= $10,000
        if (request.amount().compareTo(new BigDecimal("10000.00")) >= 0) {
            Instant mfaTimestamp = jwt.getClaimAsInstant("mfa_verified_at");
            if (mfaTimestamp == null || mfaTimestamp.isBefore(Instant.now().minusSeconds(300))) {
                throw new StepUpRequiredException(); // Stale MFA: recoverable, answered with 428 (not a plain 403)
            }
        }

        return true;
    }

    private boolean isAccountOwnedBy(String accountId, String userId) {
        return true; // DB query check
    }
}
```

**Where the JWT is verified.** The `Jwt` principal is built by Spring Security's OAuth2 resource-server filter, which validates the signature, expiry and issuer before the controller or `@PreAuthorize` runs. A bad token gets a 401 from the filter chain. `@EnableMethodSecurity` is required for `@PreAuthorize` to take effect:

```java
// src/main/java/com/fintech/security/SecurityConfig.java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .build();
    }
}
```

```yaml
# application.yml: keys are fetched from the issuer's JWKS endpoint
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.fintech.example.com
```

---

### 4. Rust 1.85+ (Axum 0.8+ with Custom Type-Safe Extractors)

In Axum, security policies can be encoded directly into **Extractors**. If the extractor fails, the endpoint logic is never reached:

```rust
// rust/src/api/wire_transfer.rs
use axum::{
    async_trait,
    extract::{FromRequestParts, Json, State},
    http::{request::Parts, StatusCode},
    response::{IntoResponse, Response},
    routing::post,
    Router,
};
use rust_decimal::Decimal;
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use std::time::{SystemTime, UNIX_EPOCH};

use crate::api::error::ApiError; // defined in the step-up section below

#[derive(Deserialize)]
pub struct WireRequest {
    pub source_account_id: String,
    pub target_iban: String,
    pub amount: Decimal,
}

#[derive(Serialize)]
pub struct WireResponse {
    pub transfer_id: String,
    pub status: String,
    pub amount: Decimal,
}

// Strong type guaranteeing user is authenticated AND holds a fresh MFA token
pub struct AuthenticatedUser {
    pub user_id: String,
    pub mfa_verified_at: u64,
}

#[async_trait]
impl<S> FromRequestParts<S> for AuthenticatedUser
where
    S: Send + Sync,
{
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let auth_header = parts
            .headers
            .get("Authorization")
            .and_then(|h| h.to_str().ok())
            .ok_or((StatusCode::UNAUTHORIZED, "Missing Authorization Header"))?;

        // Parse and validate JWT token
        let claims = validate_jwt(auth_header)
            .map_err(|_| (StatusCode::UNAUTHORIZED, "Invalid JWT Token"))?;

        Ok(AuthenticatedUser {
            user_id: claims.sub,
            mfa_verified_at: claims.mfa_time,
        })
    }
}

pub async fn execute_wire(
    user: AuthenticatedUser,
    Json(payload): Json<WireRequest>,
) -> Result<Json<WireResponse>, ApiError> {
    // 1. Verify account ownership
    if !verify_account_ownership(&user.user_id, &payload.source_account_id) {
        return Err(ApiError::Forbidden("Forbidden: You do not own this account"));
    }

    // 2. Step-Up MFA enforcement: If >= $10,000, MFA must be within last 300 seconds
    if payload.amount >= Decimal::new(1000000, 2) {
        let now = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs();
        if now.saturating_sub(user.mfa_verified_at) > 300 {
            return Err(ApiError::StepUpRequired);
        }
    }

    Ok(Json(WireResponse {
        transfer_id: "tx_rust_9981".into(),
        status: "COMPLETED".into(),
        amount: payload.amount,
    }))
}

pub fn wire_routes() -> Router {
    Router::new().route("/api/transfers/wire", post(execute_wire))
}
```

**Where the JWT is verified.** Inside the `AuthenticatedUser` extractor, through a `jsonwebtoken` helper. A failure returns 401 before `execute_wire` is ever called:

```rust
// rust/src/api/jwt.rs
use jsonwebtoken::{decode, errors::ErrorKind, Algorithm, DecodingKey, Validation};
use serde::Deserialize;

const PUBLIC_KEY_PEM: &[u8] = include_bytes!("../../keys/jwt_public.pem");

#[derive(Deserialize)]
pub struct Claims {
    pub sub: String,
    pub exp: usize,
    pub mfa_time: u64, // epoch seconds, set when the token was issued
}

pub fn validate_jwt(auth_header: &str) -> Result<Claims, jsonwebtoken::errors::Error> {
    let token = auth_header.strip_prefix("Bearer ").ok_or(ErrorKind::InvalidToken)?;

    let mut validation = Validation::new(Algorithm::RS256); // pinned algorithm; exp is checked by default
    validation.set_audience(&["core-banking-api"]);

    let key = DecodingKey::from_rsa_pem(PUBLIC_KEY_PEM)?;
    Ok(decode::<Claims>(token, &key, &validation)?.claims)
}
```

---

## Triggering Step-Up MFA When It Has Expired

A 428 on its own is a dead end. The client needs to know that the failure is recoverable, how to recover, and what to do afterwards. The flow is the same in all four frameworks:

```
Client                                API
  │  POST /api/transfers/wire ($15,000) │
  │────────────────────────────────────>│  last MFA was 12 minutes ago
  │  428 + WWW-Authenticate: step-up    │
  │<────────────────────────────────────│
  │                                     │
  │  user completes the MFA challenge   │
  │  POST /api/mfa/verify { code }      │
  │────────────────────────────────────>│  code valid: record a fresh MFA time
  │  200 (new token, or timestamp set)  │
  │<────────────────────────────────────│
  │                                     │
  │  retry POST /api/transfers/wire     │
  │────────────────────────────────────>│  MFA is 4 seconds old: passes
  │  200 COMPLETED                      │
  │<────────────────────────────────────│
```

**The response contract.** Every framework answers an expired step-up with HTTP 428 and a `WWW-Authenticate` challenge that a client can recognize without parsing the body:

```
HTTP/1.1 428 Precondition Required
WWW-Authenticate: Bearer error="insufficient_user_authentication", max_age=300
```

The `insufficient_user_authentication` error and `max_age` parameter come from OAuth 2.0 Step-Up Authentication (RFC 9470), which pairs them with a 401. We use 428 here to keep a recoverable "do MFA first" failure distinct from an invalid token (401) and from a genuine permission failure (403). Whichever status you choose, use it consistently, and make sure the client retries the original request only once after a successful challenge.

**What the second step does depends on where MFA state lives** (see the comparison table below): Django, Spring and Rust issue a new JWT carrying a fresh `mfa_verified_at`, and Rails updates a database column. In Spring the new token can come from the app itself, as shown, or from a separate authorization server.

---

### 1. Django: new token after a TOTP check

```python
# ledger/mfa.py
import time
import jwt  # PyJWT
import pyotp
from django.conf import settings
from ninja import Schema
from ninja.errors import HttpError
from .api import api, AuthBearer

class MfaVerifyRequest(Schema):
    code: str

class TokenResponse(Schema):
    access_token: str

@api.post("/mfa/verify", response=TokenResponse, auth=AuthBearer())
def verify_mfa(request, payload: MfaVerifyRequest):
    user = request.auth
    secret = get_totp_secret(user)  # from your MFA store (django-allauth keeps it on its Authenticator model)
    if not pyotp.TOTP(secret).verify(payload.code, valid_window=1):
        raise HttpError(401, "Invalid MFA code")

    now = int(time.time())
    token = jwt.encode(
        {
            "sub": str(user.pk),
            "iss": settings.JWT_ISSUER,
            "aud": "core-banking-api",
            "iat": now,
            "exp": now + 900,
            "mfa_verified_at": now,  # the claim the wire endpoint checks
        },
        settings.JWT_PRIVATE_KEY,
        algorithm="RS256",
    )
    return {"access_token": token}
```

The client swaps in the new `access_token` and retries the wire.

---

### 2. Rails: update the server-side timestamp

Because Rails keeps MFA freshness in the database, no new token is needed. Verifying the code is enough:

```ruby
# app/controllers/api/v1/mfa_controller.rb
module Api
  module V1
    class MfaController < ApplicationController
      before_action :authenticate_user!
      rate_limit to: 5, within: 1.minute, only: :create # 6-digit codes can be brute-forced

      def create
        totp = ROTP::TOTP.new(current_user.otp_secret)

        if totp.verify(params[:code].to_s, drift_behind: 15)
          current_user.update!(last_mfa_authenticated_at: Time.current)
          head :no_content
        else
          render json: { error: 'Invalid MFA code' }, status: :unauthorized
        end
      end
    end
  end
end
```

The next `WireTransferPolicy#create?` call sees the new timestamp, so the retried wire passes with the same JWT.

---

### 3. Spring: a 428 handler and a TOTP verify endpoint

The `@PreAuthorize` bean now throws a dedicated exception for stale MFA. A handler turns it into a 428 with the challenge header and leaves every other denial as a 403:

```java
// src/main/java/com/fintech/security/StepUpRequiredException.java
public class StepUpRequiredException extends AccessDeniedException {
    public StepUpRequiredException() {
        super("Step-up MFA required");
    }
}

// src/main/java/com/fintech/security/StepUpAccessDeniedHandler.java
@Component
public class StepUpAccessDeniedHandler implements AccessDeniedHandler {

    private static final String CHALLENGE =
        "Bearer error=\"insufficient_user_authentication\", max_age=300";

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,
                       AccessDeniedException ex) throws IOException {
        if (ex instanceof StepUpRequiredException) {
            response.setStatus(428);
            response.setHeader("WWW-Authenticate", CHALLENGE);
            response.setContentType("application/json");
            response.getWriter().write("{\"error\":\"step_up_required\"}");
        } else {
            response.sendError(HttpServletResponse.SC_FORBIDDEN);
        }
    }
}
```

Register it on the filter chain from the earlier `SecurityConfig`:

```java
.exceptionHandling(e -> e.accessDeniedHandler(stepUpAccessDeniedHandler))
```

The handler only reports the problem. The verification itself needs an endpoint that checks the OTP and issues a token with a fresh `mfa_verified_at` claim. This one uses the `googleauth` library for TOTP and Spring's `JwtEncoder` for signing. The caller is still authenticated, since only the step-up is stale, so the endpoint accepts the old token:

```java
// src/main/java/com/fintech/security/MfaController.java
import com.warrenstrange.googleauth.GoogleAuthenticator;

@RestController
@RequestMapping("/api/mfa")
public class MfaController {

    public record MfaVerifyRequest(String code) {}
    public record TokenResponse(String accessToken) {}

    private final GoogleAuthenticator totp = new GoogleAuthenticator();
    private final MfaSecretStore secrets; // returns the user's base32 TOTP secret
    private final JwtEncoder jwtEncoder;

    public MfaController(MfaSecretStore secrets, JwtEncoder jwtEncoder) {
        this.secrets = secrets;
        this.jwtEncoder = jwtEncoder;
    }

    @PostMapping("/verify")
    public TokenResponse verify(@AuthenticationPrincipal Jwt principal,
                                @RequestBody MfaVerifyRequest body) {
        String secret = secrets.secretFor(principal.getSubject());
        if (!body.code().matches("\\d{6}") || !totp.authorize(secret, Integer.parseInt(body.code()))) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid MFA code");
        }

        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
            .issuer("https://auth.fintech.example.com")
            .subject(principal.getSubject())
            .audience(List.of("core-banking-api"))
            .issuedAt(now)
            .expiresAt(now.plusSeconds(900))
            .claim("mfa_verified_at", now.getEpochSecond()) // read back by jwt.getClaimAsInstant(...)
            .build();

        String token = jwtEncoder.encode(JwtEncoderParameters.from(claims)).getTokenValue();
        return new TokenResponse(token);
    }
}

// in SecurityConfig: the signing side that pairs with the resource server's verification
@Bean
JwtEncoder jwtEncoder(RSAKey signingKey) {
    return new NimbusJwtEncoder(new ImmutableJWKSet<>(new JWKSet(signingKey)));
}
```

If your tokens come from a separate **authorization server** (Spring Authorization Server, Keycloak, Okta), the same step happens there instead. On a 428, the client sends the user back to it with `max_age=300` (or `prompt=login`) and an `acr_values` request for MFA. The server runs the OTP challenge and issues a new access token, and the resource API never sees the code. With Spring Authorization Server, an `OAuth2TokenCustomizer<JwtEncodingContext>` adds the `mfa_verified_at` claim to that token. The Okta section below shows this for all four frameworks.

---

### 4. Rust: a typed error and a token-minting handler

A single `ApiError` type makes the 428 and its header impossible to forget. Any handler that returns `ApiError::StepUpRequired` gets the right response:

```rust
// rust/src/api/error.rs
use axum::{
    http::{header, StatusCode},
    response::{IntoResponse, Response},
    Json,
};
use serde_json::json;

const STEP_UP_CHALLENGE: &str =
    r#"Bearer error="insufficient_user_authentication", max_age=300"#;

pub enum ApiError {
    Forbidden(&'static str),
    StepUpRequired,
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        match self {
            ApiError::Forbidden(msg) => (StatusCode::FORBIDDEN, msg).into_response(),
            ApiError::StepUpRequired => (
                StatusCode::PRECONDITION_REQUIRED,
                [(header::WWW_AUTHENTICATE, STEP_UP_CHALLENGE)],
                Json(json!({ "error": "step_up_required" })),
            )
                .into_response(),
        }
    }
}
```

The verify handler checks the TOTP code and signs a new JWT with a fresh `mfa_time`:

```rust
// rust/src/api/mfa.rs
use axum::{extract::State, http::StatusCode, Json};
use jsonwebtoken::{encode, Algorithm, EncodingKey, Header};
use serde::{Deserialize, Serialize};
use serde_json::json;
use std::time::{SystemTime, UNIX_EPOCH};

#[derive(Deserialize)]
pub struct MfaVerify {
    pub code: String,
}

#[derive(Serialize)]
pub struct TokenResponse {
    pub access_token: String,
}

pub async fn verify_mfa(
    user: AuthenticatedUser,
    State(state): State<AppState>,
    Json(body): Json<MfaVerify>,
) -> Result<Json<TokenResponse>, (StatusCode, &'static str)> {
    let totp = state.totp_for(&user.user_id)
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, "MFA not configured"))?;

    if !totp.check_current(&body.code).unwrap_or(false) {
        return Err((StatusCode::UNAUTHORIZED, "Invalid MFA code"));
    }

    let now = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs();
    let claims = json!({
        "sub": user.user_id,
        "aud": "core-banking-api",
        "exp": now + 900,
        "mfa_time": now, // read back by the AuthenticatedUser extractor
    });
    let key = EncodingKey::from_rsa_pem(state.signing_key_pem.as_bytes())
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, "Signing key error"))?;
    let token = encode(&Header::new(Algorithm::RS256), &claims, &key)
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, "Token signing failed"))?;

    Ok(Json(TokenResponse { access_token: token }))
}
```

---

**Security notes that apply to all four:**

* **Rate-limit the verify endpoint.** A 6-digit TOTP code has only one million possibilities. Rails shows `rate_limit` above; Django, Spring and Axum need an equivalent (a throttle, a bucket filter or a Tower layer).
* **Verify, don't trust the client.** The MFA time must come from a signed token or the database, never from a request body or a client-set header.
* **Keep the retry bounded.** A client that gets a second 428 right after a successful challenge should show an error, not loop.
* **Prefer phishing-resistant factors for large wires.** TOTP is shown for brevity; WebAuthn passkeys follow exactly the same contract.

---

## Delegating Step-Up MFA to Okta

Everything above has the API check a one-time code and mint its own token. Most banks would rather not run that. Enrollment, recovery codes, brute-force lockout and WebAuthn are hard to get right, and an identity provider already does them. With Okta, the API stops verifying codes and only **verifies what Okta says about the login**. The verify endpoints and OTP libraries disappear:

```
Client                          API                         Okta
  │ POST /transfers/wire ($15k)   │                           │
  │──────────────────────────────>│  token: acr = 1fa, old    │
  │ 428 + WWW-Authenticate:       │                           │
  │   acr_values, max_age         │                           │
  │<──────────────────────────────│                           │
  │ redirect to /authorize?acr_values=urn:okta:loa:2fa:any&max_age=300
  │──────────────────────────────────────────────────────────>│  user completes MFA
  │ new access token: acr = 2fa, auth_time = just now         │
  │<──────────────────────────────────────────────────────────│
  │ retry POST /transfers/wire    │                           │
  │──────────────────────────────>│  acr + auth_time pass     │
```

**The API's challenge.** It follows RFC 9470 and tells the client exactly what to ask Okta for:

```
HTTP/1.1 428 Precondition Required
WWW-Authenticate: Bearer error="insufficient_user_authentication",
    error_description="A different authentication level is required",
    acr_values="urn:okta:loa:2fa:any", max_age="300"
```

**The client's response.** It repeats the authorization request with those same parameters. With Okta Auth JS:

```javascript
// on a 428: re-authenticate with MFA, then retry the wire once
await oktaAuth.signInWithRedirect({
  acrValues: 'urn:okta:loa:2fa:any', // Okta's predefined "any second factor" level
  maxAge: 300,                       // re-prompt if the last authentication is older than 5 minutes
});
```

**The API's check.** The `mfa_verified_at` claim is replaced by two standard claims in the Okta-issued token: `acr` (the assurance level that was satisfied) and `auth_time` (when the user last authenticated). Decode a real token from your org to confirm which of these your authorization server includes, and add them in the server's Claims settings if they are missing.

---

### 1. Django: verify Okta's JWKS, check `acr` and `auth_time`

```python
# ledger/auth.py
import time
import jwt  # PyJWT

OKTA_ISSUER = "https://acme.okta.com/oauth2/aus1abc"
jwks_client = jwt.PyJWKClient(f"{OKTA_ISSUER}/v1/keys")  # caches Okta's signing keys

STEP_UP_CHALLENGE = (
    'Bearer error="insufficient_user_authentication", '
    'acr_values="urn:okta:loa:2fa:any", max_age="300"'
)

def validate_jwt_token(token: str) -> dict | None:
    try:
        key = jwks_client.get_signing_key_from_jwt(token).key
        return jwt.decode(token, key, algorithms=["RS256"],
                          audience="api://core-banking", issuer=OKTA_ISSUER)
    except jwt.PyJWTError:
        return None

def has_fresh_mfa(claims: dict) -> bool:
    return (claims.get("acr") == "urn:okta:loa:2fa:any"
            and time.time() - claims.get("auth_time", 0) <= 300)
```

In the wire endpoint, the whole MFA block becomes `if payload.amount >= Decimal("10000.00") and not has_fresh_mfa(request.jwt_claims): raise StepUpRequired()`. The `/mfa/verify` endpoint and `pyotp` are no longer needed.

---

### 2. Rails: verify Okta's JWKS, put the claims on the user

```ruby
# app/services/okta_token_verifier.rb
class OktaTokenVerifier
  ISSUER = ENV.fetch('OKTA_ISSUER') # e.g. https://acme.okta.com/oauth2/aus1abc

  def self.verify(token)
    JWT.decode(token, nil, true,
               algorithms: ['RS256'],
               iss: ISSUER, verify_iss: true,
               aud: 'api://core-banking', verify_aud: true,
               jwks: ->(_opts) { jwks }).first
  end

  def self.jwks
    Rails.cache.fetch('okta_jwks', expires_in: 1.hour) do
      JSON.parse(Net::HTTP.get(URI("#{ISSUER}/v1/keys")), symbolize_names: true)
    end
  end
end

# app/controllers/application_controller.rb
def authenticate_okta!
  token = request.authorization.to_s.delete_prefix('Bearer ')
  claims = OktaTokenVerifier.verify(token)
  self.current_user = User.find_by!(okta_sub: claims['sub'])
  current_user.token_claims = claims # per-request only, never persisted
rescue JWT::DecodeError, ActiveRecord::RecordNotFound
  head :unauthorized
end
```

The policy's `fresh_mfa?` now reads the token instead of a database column (`User` gets an `attr_accessor :token_claims`):

```ruby
def fresh_mfa?
  claims = user.token_claims
  claims['acr'] == 'urn:okta:loa:2fa:any' &&
    Time.current.to_i - claims['auth_time'].to_i <= 300
end
```

Swap the controller's `before_action :authenticate_user!` for `:authenticate_okta!`. Devise's `last_mfa_authenticated_at` column and the `MfaController` go away.

---

### 3. Spring: configuration only

This is the shortest of the four, because the resource-server filter already does everything except the claim check:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://acme.okta.com/oauth2/aus1abc  # discovers Okta's JWKS automatically
```

```java
// BankingSecurityService.canExecuteWire: the MFA block now reads Okta's claims
if (request.amount().compareTo(new BigDecimal("10000.00")) >= 0) {
    boolean secondFactor = "urn:okta:loa:2fa:any".equals(jwt.getClaimAsString("acr"));
    Instant authTime = jwt.getClaimAsInstant("auth_time");
    if (!secondFactor || authTime == null || authTime.isBefore(Instant.now().minusSeconds(300))) {
        throw new StepUpRequiredException(); // the handler adds acr_values and max_age to the 428
    }
}
```

Update `StepUpAccessDeniedHandler`'s `CHALLENGE` string to the Okta one shown above. The `MfaController`, `googleauth` and the `JwtEncoder` bean can all be deleted. Spring Boot also offers an Okta starter, but plain `issuer-uri` is enough here.

---

### 4. Rust: fetch the JWKS, check `acr` and `auth_time` in the extractor

```rust
// rust/src/api/okta.rs
use jsonwebtoken::{decode, decode_header, errors::ErrorKind, jwk::JwkSet, Algorithm, DecodingKey, Validation};
use serde::Deserialize;

const ISSUER: &str = "https://acme.okta.com/oauth2/aus1abc";

#[derive(Deserialize)]
pub struct OktaClaims {
    pub sub: String,
    pub acr: Option<String>,
    pub auth_time: Option<u64>,
}

// `jwks` is fetched from {ISSUER}/v1/keys at startup and refreshed periodically
pub fn validate_okta_jwt(token: &str, jwks: &JwkSet) -> Result<OktaClaims, jsonwebtoken::errors::Error> {
    let kid = decode_header(token)?.kid.ok_or(ErrorKind::InvalidToken)?;
    let jwk = jwks.find(&kid).ok_or(ErrorKind::InvalidToken)?;

    let mut validation = Validation::new(Algorithm::RS256);
    validation.set_issuer(&[ISSUER]);
    validation.set_audience(&["api://core-banking"]);

    Ok(decode::<OktaClaims>(token, &DecodingKey::from_jwk(jwk)?, &validation)?.claims)
}

pub fn has_fresh_mfa(claims: &OktaClaims, now: u64) -> bool {
    claims.acr.as_deref() == Some("urn:okta:loa:2fa:any")
        && claims.auth_time.is_some_and(|t| now.saturating_sub(t) <= 300)
}
```

`AuthenticatedUser` carries `acr` and `auth_time` instead of `mfa_verified_at`, and the handler's check becomes `if !has_fresh_mfa(&user.claims, now) { return Err(ApiError::StepUpRequired); }`. The `ApiError` challenge header gains the two Okta parameters, and `verify_mfa` is deleted.

---

**What you gain and what you now depend on:**

* **Gain:** no OTP code, secrets table, enrollment flow or verify-endpoint rate limiting to maintain. Okta also gives you WebAuthn and push factors, recovery and lockout policy without code changes.
* **Depend on:** Okta's authentication policy decides what `urn:okta:loa:2fa:any` actually requires, and it ignores `acr_values` it doesn't support. Test that a token requested with the value really carries the expected `acr`, and that an expired `auth_time` really produces a 428.
* **Unchanged:** the 428 contract, the 5-minute window, and ownership checks are the same in all four frameworks.

---

## Where the JWT Is Verified and Where MFA State Lives

Every framework rejects an invalid token before business logic runs, but each one does it in a different layer, and they do not all keep the step-up MFA timestamp in the same place:

| | Django 6 + Ninja | Rails 8 + Devise | Spring Boot 4 | Axum 0.8+ (Rust) |
|---|---|---|---|---|
| **JWT verified by** | `AuthBearer` + PyJWT | `devise-jwt` Warden strategy (Rodauth: `enable :jwt`) | OAuth2 resource-server filter | `AuthenticatedUser` extractor + `jsonwebtoken` |
| **Invalid token** | 401 from Ninja | 401 from `authenticate_user!` | 401 from the filter chain | 401 from the extractor rejection |
| **Key / secret source** | Public key in settings | Secret in Rails credentials | Issuer JWKS endpoint | Public key compiled in or loaded at startup |
| **MFA freshness stored in** | `mfa_verified_at` claim | `users.last_mfa_authenticated_at` (database) | `mfa_verified_at` claim | `mfa_time` claim |
| **After a successful step-up** | New JWT with a fresh claim | Timestamp updated, same JWT | New JWT from the verify endpoint or the authorization server | New JWT with a fresh claim |
| **Revocation** | Short expiry plus a denylist | `JTIMatcher` or denylist | Short expiry or token introspection | Short expiry plus a denylist |

Claim-based MFA freshness is cheap, because no database lookup is needed, but it is only as trustworthy as the issuer. The identity provider must issue a new token after the step-up challenge. A server-side timestamp costs a query but can be revoked immediately.

---

## Readability, Security & Ergonomics Trade-Offs

| Category | Django 6 + Django Ninja | Rails 8 + Pundit | Spring Boot 4 + Spring Security | Axum 0.8+ (Rust) |
|---|---|---|---|---|
| **Auth Policy Location** | Decorators / Route handlers | **Dedicated Policy Classes** | SpEL Expressions / Service Beans | **Custom Request Extractors** |
| **Step-Up MFA Support** | `django-allauth` headless | Rodauth / Devise MFA | Spring Authorization Server | WebAuthn-rs / JWT claims |
| **Compile-Time Guarantees** | Mypy type hints | Runtime reflection | Runtime annotations | **Compile-Time Type Extractors** |
| **API Documentation** | **Auto OpenAPI 3.1** | Manual (rswag) | Springdoc OpenAPI | Aide / utoipa crates |
| **Risk of Unchecked Route** | Low | Low (with `verify_authorized`) | Medium (forgotten annotation) | **Zero (Compiler enforces extractor)** |
