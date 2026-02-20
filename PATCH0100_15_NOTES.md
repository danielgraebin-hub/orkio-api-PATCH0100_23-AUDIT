# PATCH0100_15-RAILWAY-QUOTESAFE

## What changed
- Normalize env vars by stripping surrounding quotes (Railway copy/paste safety).
- CORS parsing now strips quotes and whitespace.
- Production fail-fast: ADMIN_API_KEY must be set and not a placeholder; CORS_ORIGINS must be allowlist (no '*').
- JWT_SECRET now normalized in security layer.

## Why
Railway variables pasted with quotes can silently break CORS and base URLs, causing the Web to look "up" but not connect.
