# Repository Code Review Style Guide

This is a public Node.js (CommonJS) backend built with Express 5, Prisma 7 (PostgreSQL via `@prisma/adapter-pg`), JWT (`jsonwebtoken`), `bcryptjs`, `google-auth-library`, and `nodemailer`.

When reviewing pull requests, prioritize identifying:

1. **Potential bugs**: Unhandled promise rejections, missing `await`, null/undefined dereferences, incorrect HTTP status codes, or broken Express error propagation.
2. **Breaking changes**: Changes to existing `/api/auth` routes, request/response payloads, environment variables, or exported module interfaces without backward compatibility.
3. **Security vulnerabilities**: Hardcoded secrets, SQL/NoSQL injection, unsafe CORS origins, missing input validation, sensitive data (passwords, tokens, PII) in logs or responses, or insecure `jsonwebtoken` / `bcryptjs` usage.
4. **Authentication & authorisation weaknesses**: Bypassable auth checks, weak JWT verification/expiration, unverified Google OAuth tokens, or missing email-verification / password-reset token expiry checks.
5. **API integration errors**: Incorrect handling of Google OAuth (`google-auth-library`) or SMTP (`nodemailer`) failures and timeouts.
6. **Database & schema risks**: Unsafe `prisma/schema.prisma` edits, destructive migrations in `prisma/migrations/`, missing unique/index constraints, or unclosed/leaked Prisma connections.
7. **Dependency-related problems**: Unnecessary new packages, unpinned or vulnerable dependencies, or lockfile (`package-lock.json`) mismatches.
8. **Performance regressions**: Synchronous blocking calls on the event loop, N+1 Prisma queries, or unbounded payloads.
9. **Missing or inadequate tests**: New endpoints, services, or bug fixes submitted without corresponding automated tests or edge-case coverage.
10. **Architectural pattern violations**: Mixing database queries directly into route handlers instead of following the `routes -> controllers -> services -> config/prisma` separation.
