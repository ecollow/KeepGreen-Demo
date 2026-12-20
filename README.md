# KeepGreen — Houseplant Management & Label Collection Ecosystem 🌿

**KeepGreen** is a full-scale software product designed to digitize plant labels via photo capture, manage indoor plant collections, and track care routines. The ecosystem is built from scratch utilizing modern enterprise patterns and containerized self-hosted infrastructure.

🌐 **Live Demo:** [https://keepgreen.ecollow.com](https://keepgreen.ecollow.com)  
📐 **Engineering Showcase:** [keepgreen-engineering-showcase](https://github.com/ecollow/keepgreen-engineering-showcase) (sanitized N+1 query case study & edge-security templates)  
🔒 *Note: The core source code of this project is kept private for commercial and intellectual property protection. This repository serves as an architectural blueprint and public technical overview.*

---

## 🏗️ Architectural Blueprint & Patterns

The application is engineered with a strong emphasis on testability, maintainability, and strict separation of concerns:

- **Clean Architecture:** Decoupled layers (Domain, Application, Infrastructure, and Presentation/UI) ensuring core business logic remains independent of databases, frameworks, and external tools.
- **Domain-Driven Design (DDD):** Business rules are encapsulated within rich domain entities, aggregates, and value objects.
- **CQRS (Command Query Responsibility Segregation):** Separates read and write operations via explicit commands and queries for clarity, maintainability, and predictable performance.
- **Result Pattern:** Business failures and validation issues are handled explicitly using a functional `Result` flow rather than heavy exception throwing.

---

## 🛠️ Technology Stack

- **Backend Core:** C# / .NET 10 (with dedicated legacy `net8.0` migration harness), ASP.NET Core Web API
- **Database & ORM:** SQLite / Entity Framework Core (batched queries, N+1 regression protection, SQLite command-count verification)
- **Frontend UI:** Blazor (responsive interfaces for desktop and mobile browsers, localized in NL, EN, and FR)
- **DevOps & Edge Security:** Docker containerization, Nginx reverse proxy, Cloudflare Proxy (origin isolation, WAF, hardened CSP/HSTS)

---

## 📈 Core Capabilities & Active Development

- **Plant Label Collection:** Photo-based digitization of physical plant labels paired with care profiles and history.
- **Care Task Reminders:** Automated scheduling and notification pipelines based on plant care requirements.
- **Localization Ecosystem:** Multi-language architecture (NL / EN / FR) natively built in.
