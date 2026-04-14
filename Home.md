# OAuth2

Authentication server implementing OAuth2 Authorization Code Flow with PKCE.


## Overview

This project provides a complete OAuth2 authentication server built with FastAPI, including:

- Authorization Code Flow with PKCE
- JWT-based access tokens
- OTP verification (email/SMS)
- Consent-based authorization
- OAuth client management
- Scope-based access control


## Architecture

The system is composed of:

- **Auth Backend** (FastAPI): handles OAuth2 logic, tokens, security
- **Auth Frontend**: login, consent UI
- **Client Applications**: third-party apps using OAuth2


## OAuth2 Flow (PKCE)

```mermaid
sequenceDiagram
    participant User
    participant ClientApp
    participant AuthServerFront
    participant AuthServerBackend

    User->>ClientApp: Request application access
    User->>ClientApp: Click "Login with OAuth"
    ClientApp-->>User: Redirect /authorize
    User->>AuthServerBackend: GET /authorize

    alt User not authenticated
        AuthServerBackend-->>User: Redirect /login
        User->>AuthServerFront: Submit credentials
        AuthServerFront->>AuthServerBackend: POST /login
        AuthServerBackend-->>User: Redirect /consent
    else User already authenticated
        AuthServerBackend-->>User: Redirect /consent
    end

    User->>AuthServerFront: Approve consent
    AuthServerFront->>AuthServerBackend: POST /consent

    AuthServerBackend-->>User: Redirect with code
    ClientApp->>AuthServerBackend: POST /token

    AuthServerBackend-->>ClientApp: access_token
```