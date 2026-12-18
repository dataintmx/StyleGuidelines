# Python: HTTP APIs

Scope: `PY-API`.

| ID | Title | Level |
|---|---|---|
| [PY-API-001](#py-api-001--read-cors-origins-from-configuration-never--with-credentials) | Read CORS origins from configuration, never `*` with credentials | MUST |
| [PY-API-002](#py-api-002--rate-limit-at-the-edge-and-in-the-app-for-credential-endpoints-and-costly-operations) | Rate limit at the edge, and in the app for credential endpoints and costly operations | SHOULD |

### PY-API-001 — Read CORS origins from configuration, never `*` with credentials

- **Level:** MUST
- **Applies to:** services that browsers call from another origin
- **Enforced by:** code review; tests on the `access-control-allow-*` response headers
- **Why:** the origin list differs per environment and changes when a frontend is added, so it comes from configuration and not from code (see `GEN-CFG-001`). With `allow_credentials=True` browsers reject `*`, and echoing any origin would let any site call the API with the user's credentials. An empty list means no browser origin is allowed; it never falls back to `*`. Each origin is written as `scheme://host[:port]` in lowercase with no path and no trailing slash, because the browser sends it that way and anything else matches nothing. Only the frontends that call the API directly from the browser are listed, and each environment lists only its own.
- **Source:** Internal API standard, 2026.

Correct:
```python
CORS_ALLOWED_ORIGINS: str = ""

@property
def cors_origins(self) -> list[str]:
    return [o.strip() for o in self.CORS_ALLOWED_ORIGINS.split(",") if o.strip()]

app.add_middleware(
    CORSMiddleware,
    allow_origins=get_settings().cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Incorrect:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### PY-API-002 — Rate limit at the edge, and in the app for credential endpoints and costly operations

- **Level:** SHOULD
- **Applies to:** services that expose HTTP endpoints
- **Enforced by:** code review
- **Why:** the edge (ingress and WAF) applies the default limit to every route. It cannot tell users apart, so endpoints that exchange or check credentials (login, token) carry their own in-app limit that stops guessing attacks. The same applies to other costly operations such as report generation. The in-app limit is per user and answers `429` with a `Retry-After` header.
- **Source:** Internal API standard, 2026.

Correct:
```python
@router.post("/token")
async def issue_token(
    form: TokenRequest,
    _: None = Depends(rate_limit_per_user),
) -> TokenResponse:
    return await authenticate(form)
```

Incorrect:
```python
@router.post("/token")
async def issue_token(form: TokenRequest) -> TokenResponse:
    return await authenticate(form)
```
