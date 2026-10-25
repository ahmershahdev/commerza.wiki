# Commerza Wiki

> **Complete and archived.** Commerza is a finished portfolio project and the repository is
> read-only. Final version: [v1.0.0](https://github.com/ahmershahdev/commerza/releases/tag/v1.0.0).
> Run it locally: [Local Setup (XAMPP)](https://github.com/ahmershahdev/commerza#18-local-setup-xampp).

Commerza is a full-stack PHP and MySQL e-commerce system with customer and admin surfaces. This
wiki is the entry point for architecture, security, operations and indexing guidance.

## Pages

| Page | What's in it |
|---|---|
| [Architecture](https://github.com/ahmershahdev/commerza/wiki/ARCHITECTURE) | Modules and request flow |
| [Security Hardening](https://github.com/ahmershahdev/commerza/wiki/SECURITY-HARDENING) | Read before touching auth, account or checkout paths |
| [Operations Runbook](https://github.com/ahmershahdev/commerza/wiki/OPERATIONS-RUNBOOK) | Validations and recurring jobs |
| [SEO, robots, sitemap, llms](https://github.com/ahmershahdev/commerza/wiki/SEO-Crawlers) | Updating the indexability files |
| [API Surface](https://github.com/ahmershahdev/commerza/wiki/API-Surface) | Endpoint ownership and integration map |
| [Admin Wiki](https://github.com/ahmershahdev/commerza/wiki/Commerza-Admin-Wiki) | The admin folder: architecture, APIs, security controls, workflows |

## Repository landmarks

- Public pages: root-level `*.php`
- Storefront assets: `frontend/assets/`
- Runtime backend: `backend/`
- Admin backend APIs: `admin/backend/`
- Admin UI and scripts: `admin/frontend/`

## Baseline validation

- Run PHP lint with the XAMPP binary: `C:\xampp\php\php.exe -l <file.php>`
- Validate touched files after each batch of changes.
