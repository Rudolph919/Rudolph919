# Rudolph Scheepers-White

Full-stack engineer — **Laravel**, **.NET** & **Spring Boot**; multi-tenant APIs, middleware, and data systems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-profile-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rudolph-scheepers-white/)

---

## Pinned work

| Project | Stack | Summary |
|--------|--------|---------|
| [saas-rate-limiter-spring](https://github.com/Rudolph919/saas-rate-limiter-spring) | Java 21, Spring Boot 4.1 | Per-tenant + per-endpoint rate limiting as a servlet filter; CI verifies enforcement over real HTTP |
| [saas-rate-limiter-laravel](https://github.com/Rudolph919/saas-rate-limiter-laravel) | Laravel | Per-tenant + per-endpoint API rate limiting middleware |
| [SchemaForge](https://github.com/Rudolph919/SchemaForge) | .NET 10, Vue 3 | Enterprise JSON Schema platform — multi-tenant API, visual editor, RLS, CQRS, validation & contracts |
| [TenantCore](https://github.com/Rudolph919/TenantCore) | Laravel, Sanctum | API-first multi-tenant backend — isolation, versioned API, token auth |
| [ClearChange](https://github.com/Rudolph919/ClearChange) | Laravel, Vue | Change-request workflow — approve, audit, queues, retries |
| [DataIngest](https://github.com/Rudolph919/DataIngest) | Laravel, Vue | Event ingestion — API + CSV/Excel import, chunked jobs, dashboard |

**Same service, three stacks:** [Laravel](https://github.com/Rudolph919/saas-rate-limiter-laravel) → [ASP.NET Core](https://github.com/Rudolph919/saas-rate-limiter-aspnet) → [Spring Boot](https://github.com/Rudolph919/saas-rate-limiter-spring). Identical HTTP contract and test scenarios; each port adapts to its runtime's concurrency and request-lifetime model rather than translating line by line.

**Other showcase:** [IntervalState](https://github.com/Rudolph919/IntervalState) (Laravel, Vue — interval / HIIT timer)

**Earlier learning projects:** [laravel-user-crud](https://github.com/Rudolph919/laravel-user-crud) · [property-listings](https://github.com/Rudolph919/property-listings) (Laravel TALL)

---

## Focus areas

- Multi-tenant SaaS APIs (isolation, auth, stable contracts)
- Middleware and platform limits (rate limiting, early rejection)
- Workflow and data integrity (approvals, audit, ingestion, recovery)
- Verification that matches the runtime — unit tests share a process with the code under test, so state lifetime and deployment config need checks that exercise a real server
- Legacy rescue and modernization — incremental migration, safer data and workflow cutovers, Laravel/.NET upgrades without big-bang rewrites

Most public repos are **MIT** licensed with README setup and tests where noted.
