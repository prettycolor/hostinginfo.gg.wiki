# Authentication

Five OAuth providers plus email/password. JWT access tokens in memory, refresh tokens in httpOnly cookies.

## Providers

| Provider | Strategy | What users get |
|----------|---------|---------------|
| Google | `passport-google-oauth20` | One-click sign in with Google account |
| GitHub | `passport-github2` | Sign in with GitHub (popular with dev users) |
| Apple | `passport-apple` | Sign In with Apple (iOS users) |
| Microsoft | `passport-microsoft` | Sign in with Microsoft/Outlook account |
| Email | Custom (bcryptjs + Nodemailer) | Traditional email + password with verification |

## How the flow works

```mermaid
sequenceDiagram
    participant U as User
    participant APP as Frontend
    participant API as Express API
    participant PASS as Passport.js
    participant PROVIDER as OAuth Provider
    participant DB as MySQL

    U->>APP: Click "Sign in with Google"
    APP->>API: GET /api/auth/google
    API->>PASS: Initiate OAuth
    PASS->>PROVIDER: Redirect to Google consent
    PROVIDER-->>PASS: Authorization code
    PASS->>PROVIDER: Exchange code for tokens
    PROVIDER-->>PASS: User profile
    PASS->>DB: Find or create user
    DB-->>PASS: User record
    PASS->>API: Generate JWT pair
    API-->>APP: Access token (body) + refresh token (httpOnly cookie)
    APP-->>U: Logged in
```

## Token strategy

- **Access token** — 15 minute TTL, stored in memory (not localStorage). Sent as `Authorization: Bearer` header.
- **Refresh token** — 7 day TTL, httpOnly cookie. Used to get a new access token when the current one expires.
- **Why not localStorage** — XSS attacks can read localStorage. httpOnly cookies can't be accessed by JavaScript.

## Password security

For email/password accounts:
- Passwords hashed with bcryptjs (12 rounds)
- Password reset via time-limited tokens sent by email
- Email verification required before first scan

## Rate limiting on auth routes

Auth routes have stricter rate limits than the rest of the API:
- Login: 5 attempts per 15 minutes per IP
- Password reset request: 3 per hour per email
- Account creation: 3 per hour per IP
