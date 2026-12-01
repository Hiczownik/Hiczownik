## Hi, I'm Henryk 👋

Junior **.NET** developer (C#, ASP.NET Core, EF Core) who also builds the frontend (Angular, React). I like software that runs in production: tested, secured, deployed and kept up to date.

### Projects

**[QuickKsef](https://github.com/Hiczownik/quick-ksef)** · live demo: **[quickksef.fileholder.app](https://quickksef.fileholder.app)** (*Try the demo*, no sign-up)
Invoicing for small Polish businesses, integrated with **KSeF 2.0**, the national e-invoicing system. Sends real invoices to the Ministry of Finance's TEST environment: FA(3) XML validated against the official schema, RSA/AES encryption, signed receipts (UPO), PDFs with the verification QR code, corrections, foreign currency at the NBP rate.
`.NET 10` `EF Core` `PostgreSQL` `Angular 22` `Hangfire` `xUnit` `Testcontainers` `Docker`

**[FileHolder](https://github.com/Hiczownik/FileHolder)** · live: **[fileholder.app](https://fileholder.app)**
File sharing with end-to-end encryption: files are encrypted in the browser (AES-256-GCM, Argon2id), so the server never sees the files or the keys. Streamed decryption of large files (tested with 1.5 GB on an iPhone), parallel multipart upload to Cloudflare R2, CI/CD with automatic rollback, monitoring.
`.NET 10` `React 19` `TypeScript` `WebCrypto` `PostgreSQL` `Playwright` `k6` `OpenTelemetry`

### What I work with

**Backend:** C#, .NET 10, ASP.NET Core, EF Core, LINQ, FluentValidation, SQL (PostgreSQL, SQL Server)
**Frontend:** Angular, React, TypeScript, HTML/CSS, Tailwind, Angular Material
**Testing:** xUnit, NSubstitute, Testcontainers, Vitest, Playwright
**DevOps:** Git, GitHub Actions, Docker, Docker Compose, Linux VPS, Caddy, nginx

Both projects document their decisions and trade-offs (`docs/decisions.md`). Happy to talk about any of them.
