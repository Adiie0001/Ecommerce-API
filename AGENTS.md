# 🤖 REPOSITORY AGENT GUIDE — `Ecommerce-API` (.NET 10 LTS + React 19 Admin)

## 1. Architecture Overview
Production-grade REST API built with ASP.NET Core 10 LTS, EF Core + SQLite, JWT access/refresh-token rotation (`SHA-256` token storage + reuse detection), BCrypt password hashing (`SHA-384` pre-hash), optimistic concurrency (`version`), zero-model dynamic schema discovery (`/api/v1/schema/discovery`), and an Admin SPA (`ecommerce-admin/`).

## 2. Core Engineering Invariants
- **Deterministic Business Logic Primary:** `RuleBasedRecommender` stays deterministic and tested (`Rules` / `RulesFallback`); optional `GeminiRecommender` passes keys via `x-goog-api-key` header and strictly allowlists returned candidate IDs.
- **Zero AutoMapper / Explicit Contracts:** Keep domain entities strictly decoupled from `Contracts/` DTOs via explicit mapping.
- **Exact Financial Precision:** Money persists as integer cents in SQLite to guarantee deterministic ordering and sums.
- **Zero-Model Schema Reflection:** `/api/v1/schema/*` dynamically inspects live database metadata via parameterized reflection queries without rigid hardcoded table models.
- **Production Guardrails:** Startup validators refuse unsafe secrets or demo data outside `Development`.
- **Human-Engineered Craftsmanship (Zero AI-Slop):** Produce intentional, top-percent senior-engineer code, Admin UI, and documentation free of generic template clichés, padded fluff, or unverified claims.

## 3. Mandatory Verification Gates
Before committing or claiming completion, run:
```bash
dotnet build --configuration Release -warnaserror
dotnet test EcommerceAPI.Tests/EcommerceAPI.Tests.csproj --configuration Release
cd ecommerce-admin && npm run lint && npm test && npm run build
```
- Follow `.editorconfig` (`utf-8`, `lf`, file-scoped namespaces in `.cs`). Keep `Data/Migrations/*.cs` synchronized cleanly whenever EF models change.
