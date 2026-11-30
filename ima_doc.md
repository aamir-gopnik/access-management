# Identity and Access Management (IAM) Platform

## Complete Project Build Guide

**Project type:** Full-stack enterprise-style application\
**Backend:** Java 21+, Spring Boot, Spring Security\
**Frontend:** React + TypeScript\
**Database:** PostgreSQL\
**Optional infrastructure:** Redis, Keycloak, Docker, GitHub Actions\
**Primary learning goals:** HTTP security, authentication,
authorization, cryptography, secure API design, testing and deployment.

------------------------------------------------------------------------

## 1. Project overview

Build a small Identity and Access Management (IAM) platform that manages
users, roles, permissions, sessions, authentication factors and security
audit events.

The platform should provide authentication and authorization services to
its own administration UI first. In a later milestone, a separate
Employee Management application will use the IAM platform as its
identity provider. This second application demonstrates how a business
application delegates authentication to a centralized identity service.

### 1.1 Goals

By completing this project, you should be able to:

-   Configure Spring Security as a stateless API security layer.
-   Explain the difference between authentication and authorization.
-   Implement secure registration, login, logout and password reset
    flows.
-   Hash passwords with a password-hashing algorithm.
-   Use signed access tokens and rotating refresh tokens safely.
-   Implement role-based and resource-level authorization.
-   Understand OAuth 2.0 and OpenID Connect (OIDC).
-   Protect HTTP endpoints against common web threats.
-   Encrypt selected sensitive database fields using authenticated
    encryption.
-   Record security-relevant events and investigate suspicious activity.
-   Test security boundaries rather than only happy paths.
-   Package and run the application with Docker.

### 1.2 Non-goals

Do not attempt to build a production-grade identity provider from
scratch. This is a learning project. Do not implement cryptographic
algorithms, token formats or authentication protocols yourself. Use
maintained libraries and established standards.

For production identity federation, prefer a mature identity provider
such as Keycloak, Microsoft Entra ID, Auth0 or another provider
appropriate to the organization. Your custom IAM project is a learning
exercise and a useful way to understand the underlying concepts.

------------------------------------------------------------------------

## 2. Scope and milestones

Build the application incrementally. Do not start with every security
feature at once.

  Milestone   Deliverable
  ----------- --------------------------------------------------------------
  M0          Repository, architecture, local development environment
  M1          Registration, login UI and user profile
  M2          Password hashing, access token and refresh-token lifecycle
  M3          Roles, permissions and resource ownership
  M4          Security hardening, audit events and rate limiting
  M5          MFA and password reset
  M6          OAuth 2.0/OIDC integration with Keycloak
  M7          Separate client application, deployment and security testing

A reasonable first implementation is a modular monolith. Keep clear
module boundaries, but avoid microservices until the security flows work
end-to-end.

------------------------------------------------------------------------

## 3. Functional requirements

### 3.1 User capabilities

-   Register with name, email and password.
-   Verify email before enabling sensitive operations (email delivery
    can initially be simulated).
-   Sign in and sign out.
-   View and update permitted profile fields.
-   Change password after verifying the current password.
-   Request a password-reset link.
-   View active sessions and revoke a session.
-   Configure and verify TOTP-based multi-factor authentication.
-   View their own security activity.

### 3.2 Administrator capabilities

-   List, search, enable, disable and inspect users.
-   Create and update roles.
-   Assign roles to users.
-   Associate permissions with roles.
-   Inspect security audit events.
-   Revoke user sessions.
-   Avoid granting an administrator the ability to silently change their
    own privileges without an explicit policy and audit event.

### 3.3 Authorization requirements

-   A user can view and edit only their own profile unless granted a
    specific administrative permission.
-   An employee cannot access administrative APIs.
-   A manager can view only resources within their authorized team or
    scope.
-   A role is a grouping of permissions; it is not a substitute for
    checking resource ownership.
-   The backend is the authority. Hiding a button in React is not
    authorization.

------------------------------------------------------------------------

## 4. Quality and security requirements

-   All deployed traffic uses HTTPS.
-   Passwords are never stored in plaintext or reversibly encrypted.
-   Access tokens have short lifetimes.
-   Refresh tokens are rotated and revocable.
-   Sensitive data is encrypted with authenticated encryption where
    retrieval is required.
-   Secrets and encryption keys are not committed to source control.
-   API responses do not reveal whether an unknown email address is
    registered during password-reset requests.
-   Authentication and authorization failures are logged without logging
    passwords, tokens or secrets.
-   Security-sensitive operations are auditable.
-   Database access uses parameterized queries and least-privilege
    credentials.
-   Dependencies are kept patched and scanned.
-   CORS is allow-list based, not `*` by default.
-   Error responses do not expose stack traces or internal
    implementation details.

------------------------------------------------------------------------

## 5. Architecture

### 5.1 Logical architecture

``` text
+---------------------------------------------------------+
|                  React + TypeScript                     |
| Login | MFA | User Admin | Roles | Audit | Sessions     |
+---------------------------+-----------------------------+
                            |
                     HTTPS / JSON REST
                            |
+---------------------------v-----------------------------+
|                 Spring Boot API                         |
|                                                         |
|  Spring Security filter chain                           |
|       |                                                 |
|  Authentication / Token validation                      |
|       |                                                 |
|  Authorization (URL + method + resource ownership)     |
|       |                                                 |
|  Controllers -> Application services -> Repositories   |
|       |                    |                            |
|  Validation          Audit / Crypto services            |
+---------------------------+-----------------------------+
                            |
             +--------------+---------------+
             |                              |
      +------v------+                 +-----v------+
      | PostgreSQL  |                 |   Redis    |
      | Users, RBAC |                 | Rate limit |
      | Sessions    |                 | Optional   |
      | Audit       |                 +------------+
      +-------------+

Optional later:
React/other client -> OAuth2/OIDC -> Keycloak -> protected APIs
```

### 5.2 Recommended repository structure

``` text
iam-platform/
├── backend/
│   ├── src/main/java/com/example/iam/
│   │   ├── IamApplication.java
│   │   ├── config/
│   │   ├── security/
│   │   ├── auth/
│   │   ├── user/
│   │   ├── role/
│   │   ├── permission/
│   │   ├── session/
│   │   ├── mfa/
│   │   ├── audit/
│   │   ├── crypto/
│   │   ├── common/
│   │   └── health/
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── components/
│   │   ├── features/
│   │   │   ├── users/
│   │   │   ├── roles/
│   │   │   ├── permissions/
│   │   │   ├── sessions/
│   │   │   └── audit/
│   │   ├── routes/
│   │   └── types/
│   └── package.json
├── infra/
│   ├── docker-compose.yml
│   └── postgres/
├── docs/
│   ├── architecture.md
│   ├── api.md
│   └── threat-model.md
├── .env.example
├── .gitignore
└── README.md
```

Keep controllers thin. Controllers should parse and validate requests,
call application services and return response DTOs. Business rules
belong in services. Never serialize JPA entities directly to clients.

------------------------------------------------------------------------

## 6. Technology choices

### Backend

-   Java 21 LTS or a newer supported LTS version.
-   Spring Boot 3.x or a currently supported stable release.
-   Spring Web.
-   Spring Security.
-   Spring Data JPA.
-   Jakarta Bean Validation.
-   PostgreSQL driver.
-   Flyway or Liquibase for database migrations.
-   Spring Boot Actuator.
-   JUnit 5, Mockito, Spring Security Test and Testcontainers.

Check the Spring Boot compatibility matrix before selecting exact
dependency versions. Use the Spring Initializr to generate the initial
project.

### Frontend

-   React with TypeScript.
-   Vite.
-   React Router.
-   TanStack Query for server state.
-   React Hook Form and Zod for forms and client-side validation.
-   A small API client built on `fetch` or Axios.
-   Playwright for end-to-end tests.

Client-side validation improves usability but never replaces backend
validation.

### Infrastructure

-   PostgreSQL.
-   Docker and Docker Compose.
-   Redis for distributed rate limits or short-lived coordination when
    needed.
-   Keycloak for later OAuth 2.0/OIDC learning.
-   GitHub Actions for CI.

------------------------------------------------------------------------

## 7. Domain model and database design

Use UUIDs for externally exposed identifiers. Use database migrations
rather than relying on automatic schema generation in shared
environments.

### 7.1 Core tables

#### `users`

  Column           Type          Notes
  ---------------- ------------- -----------------------------------
  id               UUID          Primary key
  email            VARCHAR       Normalized, unique
  display_name     VARCHAR       User-visible name
  password_hash    VARCHAR       Argon2id or BCrypt encoded hash
  status           VARCHAR       PENDING, ACTIVE, DISABLED, LOCKED
  email_verified   BOOLEAN       Verification status
  created_at       TIMESTAMPTZ   Creation time
  updated_at       TIMESTAMPTZ   Last update

#### `roles`

  -----------------------------------------------------------------------
  Column                  Type                    Notes
  ----------------------- ----------------------- -----------------------
  id                      UUID                    Primary key

  name                    VARCHAR                 Unique, e.g. ADMIN

  description             VARCHAR                 Human-readable
                                                  description

  system_role             BOOLEAN                 Prevent accidental
                                                  deletion of built-in
                                                  roles
  -----------------------------------------------------------------------

#### `permissions`

  Column        Type      Notes
  ------------- --------- --------------------------
  id            UUID      Primary key
  code          VARCHAR   Unique, e.g. `USER_READ`
  description   VARCHAR   Human-readable meaning

#### `user_roles`

-   `user_id` references `users.id`.
-   `role_id` references `roles.id`.
-   Composite unique constraint on `(user_id, role_id)`.

#### `role_permissions`

-   `role_id` references `roles.id`.
-   `permission_id` references `permissions.id`.
-   Composite unique constraint on `(role_id, permission_id)`.

#### `refresh_token_families` and `refresh_tokens`

Store refresh-token hashes, not raw bearer tokens. Model rotation as a
token family so reuse of a revoked predecessor can be detected.
Suggested fields:

-   `id`, `family_id`, `user_id`, `token_hash`
-   `issued_at`, `expires_at`, `used_at`, `revoked_at`
-   optional device/session metadata, with privacy considerations

#### `audit_events`

-   `id`
-   `actor_user_id` (nullable for anonymous events)
-   `event_type`
-   `target_type`, `target_id`
-   `outcome`
-   `source_ip` (consider privacy and retention requirements)
-   `correlation_id`
-   `created_at`
-   safe structured metadata

Never store passwords, raw access tokens, refresh tokens, OTP values,
recovery codes or encryption keys in audit metadata.

#### Additional tables

-   `password_reset_tokens`: store a hash of a random, single-use token
    and its expiry.
-   `email_verification_tokens`: same single-use pattern.
-   `mfa_factors`: encrypted TOTP secret, factor type, status and
    timestamps.
-   `login_attempts`: carefully bounded records for abuse detection.
-   `user_sessions`: optional device/session metadata and revocation
    state.

### 7.2 Relationships

``` text
users --< user_roles >-- roles
roles --< role_permissions >-- permissions
users --< refresh_tokens
users --< audit_events
users --< mfa_factors
users --< password_reset_tokens
```

### 7.3 Database rules

-   Add unique constraints for normalized email, role name and
    permission code.
-   Add foreign keys and indexes for foreign-key columns.
-   Use UTC timestamps (`TIMESTAMPTZ`).
-   Use transactions for role assignment and refresh-token rotation.
-   Use optimistic locking (`@Version`) where concurrent updates could
    overwrite one another.
-   Use Flyway migrations to evolve the schema.
-   Do not use production database credentials in local development.

------------------------------------------------------------------------

## 8. Authentication design

Authentication answers: **Who is the caller?**

### 8.1 Registration

1.  Receive email, display name and password over HTTPS.
2.  Normalize and validate the email.
3.  Validate password policy on the server.
4.  Hash the password using Argon2id or BCrypt with an appropriate work
    factor.
5.  Create a pending or active account according to the
    email-verification policy.
6.  Create a random, single-use email verification token.
7.  Store only the token hash and expiry.
8.  Send the verification link through an email provider (or log a
    development-only link locally).
9.  Mark the account verified only after validating the token.

Do not disclose stack traces or database details if registration fails.
Handle duplicate registration consistently.

### 8.2 Password hashing

Password hashing is not encryption. A password hash should be
computationally expensive to brute-force and should use a unique salt.

Recommended options:

-   Argon2id, where supported and configured appropriately.
-   BCrypt, which is widely supported by Spring Security.

Do not use plain SHA-256, MD5 or reversible encryption for password
storage. Do not invent a custom password-hashing scheme.

### 8.3 Login

1.  Accept credentials over HTTPS.
2.  Apply request-size and rate limits.
3.  Normalize the account identifier.
4.  Load the user and verify account status.
5.  Verify the password using Spring Security's `PasswordEncoder`.
6.  Return a generic authentication error for invalid credentials.
7.  If MFA is enabled, require the second factor before completing
    authentication.
8.  Issue a short-lived access token and a refresh token.
9.  Record a safe audit event.

Avoid account-enumeration leaks through materially different error
messages or response timing. Rate-limit by multiple signals, not only IP
address.

### 8.4 Access-token strategy

For the first learning milestone, use a signed JWT access token with a
short lifetime (for example, 5--10 minutes). Choose a signing algorithm
supported by the library and your key-management design.

Potential claims:

-   `iss`: trusted issuer.
-   `sub`: stable user identifier.
-   `aud`: intended API audience.
-   `iat`: issued-at time.
-   `exp`: expiry.
-   `jti`: unique token identifier.
-   `scope` or roles: only if the authorization model requires them.

Validation must check signature, allowed algorithm, issuer, audience,
expiry and any required claims. Never accept an algorithm selected
solely from an untrusted token header. Do not put passwords, secrets or
sensitive personal data in JWT claims. A signed JWT is generally
readable; signing does not encrypt it.

For a small first-party application, an opaque server-side session can
be simpler and easier to revoke. The project uses JWT as a learning
exercise, but understand the trade-off.

### 8.5 Refresh-token rotation

Use a high-entropy random refresh token. Return it only to the client
and store a cryptographic hash server-side.

On refresh:

1.  Hash the presented token and locate the active record.
2.  Check expiry, revocation and user status.
3.  Mark the old token as used/revoked.
4.  Create a new token in the same family.
5.  Return the new access and refresh tokens.
6.  Commit the operation atomically.

If a previously rotated token is reused, treat it as possible theft:
revoke the token family and require reauthentication. Avoid concurrent
refresh races by using transactions and suitable row locking or
compare-and-set logic.

### 8.6 Logout

-   Revoke the refresh-token family or current session.
-   Clear the browser's refresh-token cookie.
-   A short-lived JWT may remain valid until expiry unless you add a
    denylist or session-version check. Document this trade-off.
-   Record the logout event without logging token values.

------------------------------------------------------------------------

## 9. Browser token storage and HTTP security

The browser storage design is a security decision, not just a frontend
implementation detail.

### Suggested learning setup

For a browser application:

-   Keep the short-lived access token in memory where practical.
-   Put the refresh token in a `Secure`, `HttpOnly`, appropriately
    `SameSite` cookie.
-   Set a narrow cookie path where feasible.
-   Use HTTPS in deployed environments.
-   Protect cookie-authenticated state-changing endpoints against CSRF.
-   Do not store long-lived bearer tokens in `localStorage` as the
    default design.

An `HttpOnly` cookie cannot be read by JavaScript, reducing token theft
through some XSS scenarios. Cookies are automatically attached by
browsers, so CSRF defenses and correct `SameSite` settings remain
important.

If you instead choose a fully cookie-based server session, keep CSRF
protection enabled for state-changing requests.

### 9.1 HTTPS and TLS

-   Use TLS 1.2 or TLS 1.3.
-   In local development, use localhost or a local development
    certificate.
-   In deployment, terminate TLS at a trusted reverse proxy or load
    balancer.
-   Redirect HTTP to HTTPS.
-   Enable HSTS only when HTTPS is correctly configured for the relevant
    host/domain.
-   Do not confuse HTTPS transport encryption with encryption of data
    stored in PostgreSQL.

### 9.2 CORS

CORS is a browser-enforced cross-origin policy; it is not authentication
and does not stop non-browser clients from calling your API.

-   Allow only the frontend origins you control.
-   Allow only required methods and headers.
-   If using cookies, enable credentials only for explicit origins.
-   Never combine credentialed requests with wildcard origins.
-   Configure CORS deliberately in Spring Security.

### 9.3 CSRF

CSRF is relevant when the browser automatically attaches credentials,
especially cookies.

-   Keep CSRF protection for cookie-authenticated state-changing
    requests.
-   Use a supported CSRF token pattern, such as a cookie-to-header
    approach where appropriate.
-   Do not disable CSRF merely to make a REST API work.
-   If using bearer tokens manually attached in an Authorization header,
    assess the CSRF exposure separately; XSS and token theft remain
    important threats.

### 9.4 XSS

-   Render user-supplied text as text, not raw HTML.
-   Avoid `dangerouslySetInnerHTML`; if rich HTML is required, sanitize
    with a maintained sanitizer.
-   Use a restrictive Content Security Policy (CSP).
-   Validate and encode output in the correct context.
-   Keep dependencies updated.
-   Remember that frontend controls cannot make an unsafe backend safe.

### 9.5 Security headers

Configure suitable headers such as:

-   `Content-Security-Policy`
-   `X-Content-Type-Options: nosniff`
-   `Referrer-Policy`
-   `Strict-Transport-Security` (HTTPS deployments)
-   `frame-ancestors` in CSP or an appropriate frame policy

Choose a CSP that matches the app; do not blindly copy a policy that
breaks the application or allows unsafe inline scripts.

------------------------------------------------------------------------

## 10. Authorization design

Authorization answers: **What is this authenticated caller allowed to
do?**

### 10.1 RBAC

Start with roles:

-   `ADMIN`
-   `MANAGER`
-   `EMPLOYEE`

Define permissions independently:

-   `USER_READ`
-   `USER_CREATE`
-   `USER_UPDATE`
-   `USER_DISABLE`
-   `ROLE_READ`
-   `ROLE_MANAGE`
-   `AUDIT_READ`
-   `PROFILE_READ`
-   `PROFILE_UPDATE`

Assign permissions to roles in the database. Avoid scattering role-name
checks throughout business logic.

### 10.2 Spring Security method authorization

Enable method security and use `@PreAuthorize` for application-level
checks.

Illustrative example:

``` java
@Configuration
@EnableMethodSecurity
class MethodSecurityConfig {
}
```

``` java
@PreAuthorize("hasAuthority('USER_READ')")
public UserResponse getUser(UUID id) {
    // Load and return an authorized response.
}
```

The exact authority mapping must be consistent with how roles and
permissions are loaded into the authenticated principal.

### 10.3 Resource ownership

A permission such as `PROFILE_READ` does not automatically mean a user
can read every profile. Add an ownership check:

``` java
public UserResponse getProfile(UUID requestedUserId, CurrentUser currentUser) {
    boolean isSelf = requestedUserId.equals(currentUser.userId());
    boolean isAdmin = currentUser.hasAuthority("USER_READ_ALL");

    if (!isSelf && !isAdmin) {
        throw new AccessDeniedException("Access denied");
    }

    // Fetch and map the profile.
}
```

Do not trust a user ID supplied by the browser as proof of identity.
Derive the caller's identity from the authenticated security context.

### 10.4 RBAC versus ABAC

RBAC grants permissions based on roles. ABAC evaluates attributes such
as department, tenant, resource owner, location or classification.

Implement RBAC first. Add ABAC later for rules such as:

-   A manager can read employees only in their own department.
-   A user can access a document only if they are its owner or have an
    explicit share grant.
-   A tenant administrator can administer users only in their own
    tenant.

Always enforce tenant boundaries in the backend and database queries.

------------------------------------------------------------------------

## 11. Encryption and key management

### 11.1 What to use

  -----------------------------------------------------------------------
  Need                                Appropriate mechanism
  ----------------------------------- -----------------------------------
  Password storage                    Argon2id or BCrypt password hashing

  Random reset token                  Cryptographically secure random
                                      generator

  Refresh-token storage               Store a secure hash of the token

  Sensitive data needing retrieval    Authenticated encryption such as
                                      AES-GCM

  Token integrity                     Digital signature

  Transport protection                TLS
  -----------------------------------------------------------------------

### 11.2 AES-GCM

For data that must be decrypted later, use an authenticated encryption
mode such as AES-GCM.

Important rules:

-   Use a fresh, unpredictable nonce/IV for every encryption with the
    same key.
-   Never reuse a GCM nonce with the same key.
-   Store the nonce alongside the ciphertext; it is not secret.
-   Store or derive the authentication tag as required by the library
    format.
-   Authenticate relevant context as additional authenticated data (AAD)
    where useful.
-   Keep keys outside source control and separate from the encrypted
    database.
-   Plan key rotation and key-version metadata.
-   Do not log plaintext or keys.

A suitable stored representation could include:

``` text
key_version | nonce | ciphertext_and_tag
```

Use a maintained cryptographic library or Java Cryptography Architecture
correctly. Do not create your own cipher wrapper without tests and
review.

### 11.3 Key management

For local development, load a randomly generated key from an environment
variable or local secret file excluded from Git. For real deployments,
use a managed secret/key service such as a cloud key management service
or a dedicated secrets manager.

Environment variables are better than hardcoding secrets, but they are
not a complete production key-management solution. Restrict access,
rotate keys and avoid printing environment values in logs.

------------------------------------------------------------------------

## 12. MFA using TOTP

Implement time-based one-time passwords as a learning feature.

Typical enrollment flow:

1.  Authenticated user requests MFA enrollment.
2.  Backend generates a random TOTP secret.
3.  Show a provisioning URI or QR code once.
4.  User scans it with an authenticator app.
5.  User submits a current code.
6.  Backend verifies the code within a small clock-skew window.
7.  Mark the factor active.
8.  Generate one-time recovery codes and show them once.
9.  Store recovery codes as hashes.
10. Encrypt the TOTP secret at rest.

MFA login flow:

1.  Verify username and password.
2.  If MFA is enabled, create a short-lived, restricted
    pre-authentication challenge.
3.  Verify the TOTP code.
4.  Only then issue the normal authenticated tokens.

Do not issue a normal access token before MFA is completed. Rate-limit
MFA attempts and protect recovery-code use against replay.

------------------------------------------------------------------------

## 13. Password reset and email verification

### Password reset

-   Return the same public response whether or not an email exists.
-   Generate a high-entropy random token.
-   Store only its hash and expiry.
-   Make the token single-use.
-   Use a short expiry.
-   Do not put passwords or tokens in application logs.
-   After reset, revoke existing refresh-token families.
-   Notify the user that their password was changed.
-   Consider requiring reauthentication for sensitive account changes.

### Email verification

Use the same single-use random-token pattern. Verification links should
use a trusted, configured frontend base URL. Do not construct links from
an untrusted Host header.

------------------------------------------------------------------------

## 14. API design

Use versioned REST endpoints, consistent DTOs, validation and standard
HTTP status codes.

Base path: `/api/v1`

### 14.1 Authentication

  ---------------------------------------------------------------------------------
  Method            Endpoint                  Purpose           Access
  ----------------- ------------------------- ----------------- -------------------
  POST              `/auth/register`          Register          Public,
                                                                rate-limited

  POST              `/auth/login`             Authenticate      Public,
                                                                rate-limited

  POST              `/auth/refresh`           Rotate refresh    Refresh
                                              token             cookie/token

  POST              `/auth/logout`            Revoke session    Authenticated

  POST              `/auth/forgot-password`   Start reset       Public,
                                                                rate-limited

  POST              `/auth/reset-password`    Complete reset    Single-use reset
                                                                token

  POST              `/auth/verify-email`      Verify email      Single-use token

  POST              `/auth/mfa/challenge`     Complete MFA      Pre-authenticated
                                              challenge         

  POST              `/auth/mfa/enroll`        Start enrollment  Authenticated

  POST              `/auth/mfa/confirm`       Confirm           Authenticated
                                              enrollment        
  ---------------------------------------------------------------------------------

### 14.2 Profile and sessions

  Method   Endpoint                Purpose
  -------- ----------------------- ---------------------------------
  GET      `/me`                   Current user's profile
  PATCH    `/me`                   Update permitted profile fields
  POST     `/me/change-password`   Change password
  GET      `/me/sessions`          List current user's sessions
  DELETE   `/me/sessions/{id}`     Revoke own session

### 14.3 User administration

  Method   Endpoint                Required permission
  -------- ----------------------- ----------------------------------
  GET      `/users`                `USER_READ`
  GET      `/users/{id}`           `USER_READ` plus scope/ownership
  POST     `/users`                `USER_CREATE`
  PATCH    `/users/{id}`           `USER_UPDATE` plus scope
  POST     `/users/{id}/disable`   `USER_DISABLE`
  POST     `/users/{id}/roles`     `USER_ASSIGN_ROLE`

### 14.4 Roles and permissions

  Method   Endpoint                    Required permission
  -------- --------------------------- ---------------------
  GET      `/roles`                    `ROLE_READ`
  POST     `/roles`                    `ROLE_MANAGE`
  PATCH    `/roles/{id}`               `ROLE_MANAGE`
  PUT      `/roles/{id}/permissions`   `ROLE_MANAGE`
  GET      `/permissions`              `ROLE_READ`

### 14.5 Audit

  Method   Endpoint                     Required permission
  -------- ---------------------------- -------------------------
  GET      `/audit-events`              `AUDIT_READ`
  GET      `/users/{id}/audit-events`   `AUDIT_READ` plus scope

### 14.6 HTTP response conventions

-   `200 OK`: successful read or update with a response body.
-   `201 Created`: resource created.
-   `202 Accepted`: intentionally asynchronous operation.
-   `204 No Content`: successful operation without a response body.
-   `400 Bad Request`: malformed or invalid input.
-   `401 Unauthorized`: missing or invalid authentication.
-   `403 Forbidden`: authenticated but not permitted.
-   `404 Not Found`: resource not found or intentionally concealed by
    policy.
-   `409 Conflict`: state or uniqueness conflict.
-   `429 Too Many Requests`: rate limit exceeded.

Use a consistent error response, for example:

``` json
{
  "type": "about:blank",
  "title": "Access denied",
  "status": 403,
  "detail": "You are not permitted to perform this operation.",
  "instance": "/api/v1/users/..."
}
```

Avoid including internal stack traces, SQL errors or sensitive
identifiers in public error details.

------------------------------------------------------------------------

## 15. Backend implementation sequence

### Step 1: Create the project

Use Spring Initializr and include:

-   Spring Web
-   Spring Security
-   Spring Data JPA
-   Validation
-   PostgreSQL Driver
-   Flyway Migration
-   Spring Boot Actuator
-   Spring Boot Test

Add Testcontainers and Spring Security Test for tests.

### Step 2: Configure PostgreSQL

Create a local database and a dedicated application user with only the
privileges needed by the application. Configure connection details
through environment variables.

Example configuration:

``` yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/iam_db}
    username: ${DB_USERNAME:iam_app}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
    open-in-view: false
  flyway:
    enabled: true
```

Do not commit a real password. Use Flyway migrations to create tables.

### Step 3: Implement entities and repositories

Create the user, role, permission and join entities. Add repositories
with explicit query methods. Use DTOs rather than returning entities.

### Step 4: Implement registration

-   Add request DTOs with validation.
-   Normalize email.
-   Encode the password with a `PasswordEncoder`.
-   Persist the account.
-   Add tests for duplicate email, invalid input and password encoding.

### Step 5: Configure Spring Security

Build a `SecurityFilterChain` with explicit public and protected routes.
Configure the authentication mechanism, CORS, CSRF and security headers
based on the chosen cookie/bearer design.

Illustrative starting point only:

``` java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/v1/auth/**").permitAll()
            .requestMatchers("/actuator/health").permitAll()
            .anyRequest().authenticated()
        )
        .build();
}
```

This is not a complete production configuration. Do not copy it as-is
and assume the application is secure. Add the correct authentication
mechanism, CSRF strategy, CORS policy, exception handling and headers
for your deployment.

### Step 6: Implement login and token service

Use Spring Security authentication components. Keep token creation and
validation in a dedicated service. Use a maintained JWT library and
externalized signing keys. Add tests for wrong signature, wrong issuer,
wrong audience, expired token and disallowed algorithm.

### Step 7: Implement refresh-token persistence

Store only token hashes. Implement rotation in a transaction. Test
replay detection, expiry, logout and concurrent refresh requests.

### Step 8: Implement RBAC

Load permissions into the authenticated principal or use a carefully
designed authorization service. Apply checks at both endpoint and
method/service level where appropriate. Add resource ownership checks.

### Step 9: Implement audit events

Record login success/failure, logout, password changes, MFA enrollment,
role assignment, permission changes, account disablement and session
revocation. Use structured logs and a correlation ID.

### Step 10: Add hardening

Add rate limits, account lockout or progressive delay, secure cookie
settings, security headers, input validation, safe exception handling
and dependency scanning.

------------------------------------------------------------------------

## 16. Frontend implementation sequence

### 16.1 Suggested screens

1.  Login
2.  Registration
3.  MFA challenge
4.  Forgot/reset password
5.  User dashboard
6.  My profile
7.  My active sessions
8.  User administration
9.  Role administration
10. Permission assignment
11. Audit event viewer

### 16.2 Suggested frontend structure

``` text
src/
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── queryClient.ts
├── api/
│   ├── httpClient.ts
│   ├── authApi.ts
│   └── usersApi.ts
├── auth/
│   ├── AuthProvider.tsx
│   ├── useAuth.ts
│   └── ProtectedRoute.tsx
├── features/
│   ├── login/
│   ├── users/
│   ├── roles/
│   ├── sessions/
│   └── audit/
├── components/
└── types/
```

### 16.3 Frontend security rules

-   Never put a client secret in React.
-   Do not treat a role stored in local state as proof of authorization.
-   The API must enforce every permission.
-   Keep access tokens in memory if using the suggested browser token
    design.
-   Use the refresh cookie only through secure same-origin or explicitly
    configured cross-origin requests.
-   Handle `401` by attempting a controlled refresh or returning the
    user to login.
-   Avoid infinite refresh loops.
-   Coordinate refresh attempts so multiple simultaneous failed requests
    do not rotate the same refresh token repeatedly.
-   Clear in-memory authentication state on logout.
-   Do not log tokens or passwords to the browser console.
-   Use a restrictive Content Security Policy in deployment.

### 16.4 Protected routes

Protected routes are a user-experience feature, not the security
boundary. A user can call an API without using the React UI. Always
enforce permissions in Spring Boot.

------------------------------------------------------------------------

## 17. Testing strategy

Security testing should verify both allowed and denied access.

### 17.1 Unit tests

-   Password policy validation.
-   Token claim construction and validation.
-   Permission evaluation.
-   Resource ownership rules.
-   Refresh-token rotation logic.
-   Encryption/decryption and tamper detection.
-   Password-reset token expiry and single-use behavior.

### 17.2 Integration tests

Use Spring Boot Test, MockMvc and Testcontainers with PostgreSQL.

Test:

-   Registration and duplicate registration.
-   Login with correct and incorrect credentials.
-   Disabled account cannot authenticate.
-   Expired access token is rejected.
-   Invalid signature is rejected.
-   Wrong audience or issuer is rejected.
-   Refresh token rotates.
-   Reused refresh token triggers family revocation.
-   User cannot read another user's private resource.
-   Employee cannot access admin endpoints.
-   Manager cannot access an out-of-scope department.
-   Role changes take effect according to the chosen token/permission
    refresh strategy.
-   CSRF behavior matches the cookie authentication design.
-   CORS allows only configured origins.

### 17.3 End-to-end tests

Use Playwright to test:

-   Registration and login.
-   MFA enrollment and challenge.
-   Admin role assignment.
-   Employee denial when opening an admin screen.
-   Session revocation.
-   Password reset.

### 17.4 Manual security exercises

Try the following against your own local test environment:

  -----------------------------------------------------------------------
  Exercise                            Expected result
  ----------------------------------- -----------------------------------
  Change a JWT payload                Signature validation fails

  Use expired access token            `401`

  Call admin endpoint as employee     `403`

  Change a user ID in a URL           Ownership/scope check denies access

  Reuse old refresh token             Token-family reuse detection

  Submit invalid CSRF token           Request rejected where CSRF applies

  Send request from unapproved        Browser CORS policy blocks access
  browser origin                      

  Modify ciphertext                   Authenticated decryption fails

  Submit unexpected fields such as    Server ignores/rejects unauthorized
  `role: ADMIN` during profile update fields

  Send many login attempts            Rate limit or progressive delay
                                      applies
  -----------------------------------------------------------------------

Use only systems and accounts you own or have explicit permission to
test.

------------------------------------------------------------------------

## 18. OAuth 2.0 and OpenID Connect with Keycloak

Add this after your custom login, token and RBAC flows are understood.

### Concepts

-   OAuth 2.0 is an authorization framework.
-   OpenID Connect adds an identity layer on top of OAuth 2.0.
-   An ID token communicates authentication information to an OIDC
    client.
-   An access token is presented to a resource server to access an API.
-   A refresh token obtains new tokens according to the provider's
    policy.
-   Do not use an ID token as an API access token.

### Learning flow

1.  Run Keycloak locally.
2.  Create a realm for the learning project.
3.  Create a browser/public client using Authorization Code flow with
    PKCE.
4.  Configure exact redirect URIs and allowed web origins.
5.  Create test users and groups/roles.
6.  Configure Spring Boot as an OAuth2 Resource Server.
7.  Validate issuer, signature and audience as appropriate.
8.  Configure React as an OIDC client using a maintained library.
9.  Test login, logout, token expiry and role mapping.
10. Compare the Keycloak-managed flow with your custom learning
    implementation.

Do not use the OAuth 2.0 implicit flow for a new application. Do not put
a client secret in a browser application. Use Authorization Code with
PKCE for browser-based public clients.

------------------------------------------------------------------------

## 19. Separate Employee Management client application

This is the capstone exercise.

Create a second application with:

-   Employee directory.
-   Department management.
-   Leave request submission.
-   Manager approval.
-   HR-only employee administration.

Configure it to trust the IAM/Keycloak identity provider. The employee
application should not collect or store user passwords. It should
validate tokens and enforce its own business permissions.

Example:

``` text
Browser
  |
  | Sign in
  v
Identity Provider (IAM / Keycloak)
  |
  | OIDC tokens
  v
Employee Management UI
  |
  | Access token
  v
Employee Management API
  |
  | Validate issuer, signature, audience
  | Apply employee-domain authorization
  v
Employee Database
```

This demonstrates the difference between centralized authentication and
application-specific authorization.

------------------------------------------------------------------------

## 20. Local development and Docker

Start with PostgreSQL only. Add Redis and Keycloak after the basic
application works.

Example `docker-compose.yml` for local PostgreSQL:

``` yaml
services:
  postgres:
    image: postgres:16
    container_name: iam-postgres
    environment:
      POSTGRES_DB: iam_db
      POSTGRES_USER: iam_app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - iam-postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U iam_app -d iam_db"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  iam-postgres-data:
```

For local development, put `DB_PASSWORD` in an untracked `.env` file.
Add `.env` to `.gitignore`. Do not use the sample password in a shared
or production environment.

Run:

``` bash
docker compose up -d postgres
```

Start the Spring Boot application and React development server
separately. Add application containers after local debugging is
comfortable.

------------------------------------------------------------------------

## 21. Configuration and secrets

Use environment-specific configuration:

-   `application-local.yml`
-   `application-test.yml`
-   `application-prod.yml`

Keep secrets outside Git:

-   Database passwords.
-   JWT signing private keys.
-   AES encryption keys.
-   Email provider credentials.
-   OAuth client secrets for confidential server-side clients.

Commit only `.env.example` with placeholder values. In production, use a
managed secret store or key-management service, restrict access, audit
key use and define rotation/recovery procedures.

------------------------------------------------------------------------

## 22. Observability and audit

Use Spring Boot Actuator for health and metrics. Add structured logging
with a correlation ID.

Monitor:

-   Login success/failure counts.
-   Rate-limit events.
-   Token refresh failures and reuse detections.
-   MFA failures.
-   Authorization denials.
-   Role and permission changes.
-   Password-reset requests.
-   API latency and error rates.

Never create dashboards that expose raw passwords, bearer tokens, OTPs
or secrets. Apply retention and access controls to audit data. Security
logs themselves can contain personal information, so protect them.

------------------------------------------------------------------------

## 23. Deployment checklist

Before deploying:

-   [ ] HTTPS configured and HTTP redirected.
-   [ ] Secure cookie flags configured.
-   [ ] CSRF strategy reviewed and tested.
-   [ ] CORS allow-list contains only trusted origins.
-   [ ] Signing and encryption keys are externalized.
-   [ ] No secrets in Git history or build artifacts.
-   [ ] Database user has least privilege.
-   [ ] Migrations are reviewed and repeatable.
-   [ ] Password hashing parameters are appropriate.
-   [ ] Access-token expiry and refresh rotation are configured.
-   [ ] Refresh-token reuse detection tested.
-   [ ] Admin accounts protected with MFA.
-   [ ] Rate limits and abuse controls enabled.
-   [ ] Audit events exclude secrets.
-   [ ] Error responses do not leak internals.
-   [ ] Dependencies and container images scanned.
-   [ ] Backups and restore procedure tested.
-   [ ] Monitoring and alerting configured.
-   [ ] Security tests run in CI.
-   [ ] Privacy, retention and applicable compliance requirements
    reviewed.

------------------------------------------------------------------------

## 24. Six-week learning schedule

This is a suggested pace, not a deadline. Spend additional time on the
security milestones.

  -----------------------------------------------------------------------
  Week                    Focus                   Completion criteria
  ----------------------- ----------------------- -----------------------
  1                       Spring Boot, React,     User can register and
                          PostgreSQL,             view own profile
                          registration            

  2                       Spring Security,        Login, token
                          password hashing,       validation, logout
                          access/refresh tokens   

  3                       RBAC, permissions,      Unauthorized access is
                          resource ownership      denied

  4                       HTTPS, CORS, CSRF,      Security controls
                          encryption, rate        tested
                          limiting, audit         

  5                       MFA, reset flow,        MFA and federated login
                          Keycloak, OAuth/OIDC    work

  6                       Separate client,        End-to-end demo and
                          Docker, CI, deployment  security test suite
  -----------------------------------------------------------------------

### Definition of done for each milestone

A feature is not complete merely because the happy path works. It is
complete when:

1.  The success path works.
2.  Invalid input is rejected.
3.  Unauthorized access is rejected.
4.  Relevant audit events are created.
5.  Automated tests cover the behavior.
6.  Sensitive values are not exposed in logs or responses.
7.  The feature is documented.

------------------------------------------------------------------------

## 25. Suggested backlog

Use these tasks as GitHub issues.

### Foundation

-   [ ] Create monorepo or separate backend/frontend repositories.
-   [ ] Generate Spring Boot project.
-   [ ] Create React TypeScript app.
-   [ ] Add PostgreSQL Docker Compose service.
-   [ ] Configure Flyway.
-   [ ] Add global API error handling.
-   [ ] Add request validation.

### Authentication

-   [ ] Create user entity and repository.
-   [ ] Implement registration.
-   [ ] Configure Argon2id or BCrypt.
-   [ ] Implement login.
-   [ ] Add signed access tokens.
-   [ ] Add refresh-token persistence and rotation.
-   [ ] Implement logout and revocation.
-   [ ] Implement email verification.
-   [ ] Implement password reset.

### Authorization

-   [ ] Create role and permission entities.
-   [ ] Seed baseline permissions.
-   [ ] Implement role assignment.
-   [ ] Implement permission evaluation.
-   [ ] Add method-level security.
-   [ ] Add ownership checks.
-   [ ] Add tenant/department scope as an advanced exercise.

### Hardening

-   [ ] Configure HTTPS for deployment.
-   [ ] Configure CORS.
-   [ ] Implement CSRF protection for cookie flows.
-   [ ] Add secure response headers.
-   [ ] Add rate limiting.
-   [ ] Add audit events.
-   [ ] Encrypt a selected sensitive field with AES-GCM.
-   [ ] Add MFA and recovery codes.
-   [ ] Add session listing and revocation.

### Advanced

-   [ ] Run Keycloak locally.
-   [ ] Configure OIDC client.
-   [ ] Configure Spring Resource Server.
-   [ ] Build Employee Management client.
-   [ ] Add Testcontainers integration tests.
-   [ ] Add Playwright tests.
-   [ ] Add GitHub Actions CI.
-   [ ] Containerize the application.
-   [ ] Deploy to a cloud environment.

------------------------------------------------------------------------

## 26. Interview discussion topics this project prepares you for

Be prepared to explain:

1.  Authentication versus authorization.
2.  Why password hashing is different from encryption.
3.  Why BCrypt/Argon2id is suitable for passwords.
4.  JWT structure, signing and validation.
5.  Why a signed JWT is not encrypted.
6.  Access token versus refresh token.
7.  Refresh-token rotation and replay detection.
8.  Stateless JWT versus server-side sessions.
9.  CSRF versus XSS.
10. CORS and what it does not protect.
11. RBAC versus ABAC.
12. Role-level versus resource-level authorization.
13. OAuth 2.0 versus OpenID Connect.
14. Authorization Code with PKCE.
15. ID token versus access token.
16. Symmetric versus asymmetric cryptography.
17. AES-GCM nonce requirements and authentication tags.
18. Key rotation and secret management.
19. MFA and recovery-code security.
20. How to prevent IDOR and privilege escalation.

------------------------------------------------------------------------

## 27. Official learning references

Use official documentation as the primary source because APIs and
recommended configurations evolve.

-   Spring Boot: https://docs.spring.io/spring-boot/reference/
-   Spring Security: https://docs.spring.io/spring-security/reference/
-   Spring Security OAuth2:
    https://docs.spring.io/spring-security/reference/servlet/oauth2/
-   Spring Data JPA: https://docs.spring.io/spring-data/jpa/reference/
-   React: https://react.dev/learn
-   TypeScript: https://www.typescriptlang.org/docs/
-   PostgreSQL: https://www.postgresql.org/docs/
-   OWASP Top 10: https://owasp.org/www-project-top-ten/
-   OWASP ASVS:
    https://owasp.org/www-project-application-security-verification-standard/
-   OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
-   OAuth 2.0 Security Best Current Practice (RFC 9700):
    https://www.rfc-editor.org/rfc/rfc9700
-   OpenID Connect: https://openid.net/developers/how-connect-works/
-   Keycloak: https://www.keycloak.org/documentation
-   JWT (RFC 7519): https://www.rfc-editor.org/rfc/rfc7519

------------------------------------------------------------------------

## 28. Final recommended implementation order

To avoid getting overwhelmed, follow this exact order:

1.  Build a working registration and profile application.
2.  Add Spring Security and password hashing.
3.  Add login and a short-lived signed access token.
4.  Add refresh-token rotation and logout.
5.  Add roles and permissions.
6.  Add resource ownership and authorization tests.
7.  Add HTTPS, CORS, CSRF and security headers.
8.  Add audit events and rate limiting.
9.  Add AES-GCM encryption for one suitable field.
10. Add MFA and secure password reset.
11. Integrate Keycloak and OIDC.
12. Build a second application that trusts the identity provider.

**The most important learning principle:** for every security feature,
understand the threat it mitigates, the trust boundary where it is
enforced, the failure mode, and how you prove it works with a negative
test. That will teach you substantially more than simply getting a login
page working.
