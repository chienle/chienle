# Le Van Chien

**Technical Lead & Solution Architect — Backend, Multi-Tenant & AWS Cloud Systems**  
Hanoi, Vietnam · 14+ Years of Experience

[![Portfolio CV](https://img.shields.io/badge/Portfolio_CV-chienle.github.io-1D4ED8?style=flat&logo=googlechrome&logoColor=white)](https://chienle.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-levanchien-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/levanchien)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail)](https://chienle.github.io/)

> Full interactive bilingual CV (EN / VI) & PDF export: **[chienle.github.io](https://chienle.github.io/)** *(Client-NDA Safe)*

---

## Professional Summary

Technical Lead and Senior Software Engineer with **14+ years of experience** architecting, delivering, and scaling enterprise web platforms across the **Japanese and Vietnamese markets** (Retail ERP/POS, Multi-Tenant Ticketing, Government Payment Gateway, Healthcare, E-commerce). Deep expertise in the **PHP ecosystem (Laravel, CakePHP, Yii)**, expanded into **Python 3.12 (Django 5.x / DRF)**, modern frontend frameworks (**Vue 3, React 19, Next.js**), and **AWS Cloud infrastructure**. Proven track record leading teams of **3–15 engineers** across concurrent engagements, focusing on Solution Architecture and Engineering Leadership.

---

## Core Competencies & Technical Skills

| Category | Technologies & Practices |
| :--- | :--- |
| **Architecture & Systems** | System Design, Multi-Tenant Architecture, Multi-Database Routing, Cross-Service SSO (Private Broker), Serverless ETL & Stream Processing, Legacy Migration, Offline-First POS (IndexedDB), Payment & Escrow Flows, JWT/RBAC, OpenAPI/Swagger |
| **Backend** | PHP 7.x–8.x (Laravel 5–12, CakePHP, Yii/Yii2, CodeIgniter), Python 3.12 (Django 5.x, Django REST Framework), Node.js |
| **Data, Cache & Search** | PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, MongoDB, Redis (Caching & Pub/Sub), Memcache, Elasticsearch, Sphinx Search |
| **Cloud & DevOps** | AWS (ECS, RDS, S3, Lambda, Glue 5.0, SAM / CloudFormation, CloudFront, SES, CloudWatch, Glacier Deep Archive, CodePipeline, CodeBuild), Docker, Sakura Cloud, CI/CD (AWS CodePipeline/CodeBuild, GitHub Actions, CircleCI, Bitbucket Pipelines) |
| **Frontend** | Vue 3 (Vuetify, Pinia, Vuex, Vite, Webpack), React 19, TypeScript, Next.js, Tailwind CSS, MUI, AG Grid |
| **Engineering Practices** | Code Review Governance, PHPStan, PHPUnit, Jest, Playwright E2E, Storybook, Mermaid/Draw.io, AI-Assisted Engineering (Claude, Gemini, GitHub Copilot) |

---

## Work Experience

### VTI Group — PHP Leader / Technical Lead *(09/2024 – Present · Japan Market)*
- **Multi-Project Technical Leadership:** Led 3–10 engineers across 5+ concurrent Japanese enterprise engagements (Retail ERP, Sports Ticketing, Secondary Resale, Pharmacy, POS); defined coding standards, code review gates, and AWS CI/CD pipelines (CodeBuild + ECS blue-green deployment).
- **Enterprise Retail Distribution Portal (2026 – Present | Team: 4):** Expanded into **Python 3.12 / Django 5.x / DRF, PostgreSQL, Vue 3, and AWS** to architect and deliver a unified Japanese supermarket retail portal spanning 10+ microservices and subdomains:
  - *Core & Merchandising Subdomains:* Distribution Core (product & vendor lifecycle), **Vendor Estimation & Negotiation** (proposals, JAN validation, Excel/S3 processing, 3 PostgreSQL connections with parameterized raw SQL), Category Approval, Display Check, Product Master Maintenance, Internal Operations, Inquiry & Support — unified via Vue 3 Portal (Vite/Pinia & Webpack/Vuex, Vuetify, Tailwind CSS), **Private Broker SSO**, JWT RBAC, and Playwright E2E tests.
  - *Store Data Analytics (Real-Time SPH) & Lot Management:* Built real-time Sales Per Hour (SPH) analytics dashboard backed by 2 **AWS Lambda VPC Stream Processors** (POS sales & workforce hours from S3 Data Lake → PostgreSQL with financial `Decimal`/`NUMERIC` precision and JST timezone); delivered Lot Management with 3-database routing, automated label printing via **PrintNode API**, and 40-month archival on **AWS Glacier Deep Archive**.
  - *Centralized Serverless Batch & ETL Platform:* Standardized scheduled ETL and background jobs using **AWS Glue 5.0**, **AWS Lambda** with shared Python layers, Infrastructure-as-Code via **AWS SAM / CloudFormation** (`jobs.yaml` → `template.yaml`), and multi-environment CI/CD on **AWS CodePipeline & CodeBuild**.
- **Japanese Professional Sports Ticketing & Fanclub Ecosystem (2025 – 2026 | Team: 3–5):** Served as Team Lead for the secondary ticket resale platform and core backend engineer for multi-tenant ticketing and club fanclub portals serving tens of thousands of seasonal transactions. Integrated GMO PG payment gateway with secure callback handling, escrow trading flows, MinIO object storage, and pre-commit OpenAPI documentation (L5-Swagger).
- **Legacy Batch Migration & Retail POS Modernization (2024 – 2026 | Team: 5–10):** Migrated mission-critical batch processing from legacy .NET/SQL Server to Laravel 11/MySQL with automated data reconciliation scripts. Contributed to an Oracle-backed POS renewal with 40+ React 19/TypeScript cashier screens, IndexedDB offline-first storage, and AG Grid high-volume search.

`Stack:` `PHP Laravel 11–12` `Python 3.12 / Django 5.x / DRF` `Vue 3 (Pinia/Vuex, Vuetify, Vite)` `React 19` `TypeScript` `PostgreSQL` `MySQL` `Oracle` `Redis` `Docker` `Playwright` `AWS (ECS, Lambda, Glue 5.0, SAM/CloudFormation, RDS, S3, CodePipeline, CodeBuild, Glacier, CloudWatch)` `PrintNode`

### Hybrid Technologies — Team Lead & PHP Mentor *(07/2022 – 06/2024 · Japan Market)*
- **Team Leadership & Engineering Quality:** Directed technical delivery across 5 Japanese client projects with teams ranging from 5 to 15 engineers; enforced static analysis and testing quality via PHPStan, PHPUnit, structured code reviews, and internal technical mentoring.
- **Large-Scale Healthcare Gig Platform (Team: 15):** Led the largest engineering team in the business unit, designing multi-criteria and geo-search job matching architecture powered by Elasticsearch, MySQL, and Redis on AWS.
- **Real-Time Automotive Auction Marketplace (Team: 7):** Architected real-time bidding workflows using Redis Pub/Sub, integrated third-party vehicle valuation and history APIs, and optimized catalog query/caching performance.
- **Headless & Compliance-Focused Platforms (Team: 5–8):** Built decoupled Laravel APIs integrated with Next.js 13 App Router, rate limiting, Elasticsearch full-text search, and Japanese personal data protection controls across AWS and Sakura Cloud.

`Stack:` `PHP 7.x–8.x` `Laravel 9–11` `Next.js 13` `Vue.js` `MySQL` `Elasticsearch` `Redis` `Docker` `CircleCI` `AWS` `Sakura Cloud`

### Tomosia — Team Lead *(03/2019 – 06/2022 · Japan Market)*
- **Crypto Cashback Platform (Team: 4):** Led backend architecture, ERD design, and direct technical communication with Japanese stakeholders using CakePHP, MySQL, Redis, and Node.js; set up CircleCI-to-AWS pipelines and maintained >80% PHPUnit test coverage.
- **Dental 3D Imaging Management System (Team: 3):** Designed Laravel 9 backend schema, FFmpeg/Docker media workflows, and automated operational alerting via Telegram bots and MongoDB logs.

`Stack:` `PHP (Laravel 9, CakePHP)` `Node.js` `MySQL` `MongoDB` `Redis` `Docker` `FFmpeg` `CircleCI` `AWS`

### VietSoftware International — Senior Software Engineer & Team Leader *(01/2015 – 03/2019 · Japan Market)*
- **Japanese EdTech Learning Platform (Team: 10):** Designed and built JWT-authenticated RESTful APIs, maintained >80% PHPUnit coverage, bridged technical requirements directly with the Japan-side JPD team, and supported project planning and technical bidding.

`Stack:` `PHP (CodeIgniter, Laravel, CakePHP, Yii)` `AngularJS` `MySQL` `MongoDB` `Elasticsearch` `Redis` `JWT` `PHPUnit`

---

## Earlier Experience & Notable Highlights *(2011 – 2014)*
- **Keypay.gov.vn — Vietnam Government Online Payment Gateway (Team Leader Back-End | Team: 6):** Architected public-service payment processing backend on Oracle DB and Yii Framework, integrating national banking networks (Smartlink, Banknetvn) under government security standards with automated reconciliation reporting.
- **PeaceSoft Solutions Corp (PHP Developer, 11/2011 – 12/2014):** Built and operated high-traffic Vietnamese Internet platforms including **Chodientu.vn** (million-item e-commerce marketplace with Sphinx Search, Memcache, MongoDB), **Playviet.net** (multi-carrier game top-up gateway with transaction reconciliation and retry mechanisms), Saobang.vn, Popnet.vn, and Adnet.vn.
- **International Commercial Systems:** Delivered recurring subscription billing, solar energy management portals for Australian clients, and international coupon aggregation platforms.

---

## Education & Community Leadership
- **Hanoi University of Industry** — B.S. in Information Technology *(2009 – 2013)*
- **AITI-Aptech** — Higher Diploma in PHP & MySQL, Distinction *(2009 – 2011)*
- **Community Admin — [Vietnam PHP Community](https://fb.com/groups/133946383481)** *(01/2012 – Present)*: 14+ years mentoring engineers, reviewing technical problems, and fostering software engineering knowledge sharing.

---

## GitHub Stats

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=chienle&show_icons=true&theme=default&hide_border=true" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=chienle&layout=compact&theme=default&hide_border=true" alt="Top Languages" />
</p>
