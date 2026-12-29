# SteamDB — Hybrid Database Management & AI-Powered Reporting

An academic game catalogue and library management web application that explores how relational, document and binary data storage can work together, and how AI-assisted reporting can turn application activity into business insights.

Developed by **Asif Tahmid Nirjhar** for **COS20015 — Fundamentals of Data Management**, Swinburne University of Technology (2026).

> This is an independent educational project inspired by digital game marketplaces. It is not affiliated with Valve, Steam or the third-party SteamDB service.

## Project overview

The platform models a digital game marketplace using generated sample data. It supports game browsing, filtering, discounted listings, user accounts, purchases and personal game libraries, together with administrative workflows.

The project investigates how to select appropriate storage technologies for different data types, maintain relational integrity, retrieve information efficiently and support data-driven reporting.

## Architecture

| Data type | Technology | Purpose |
| --- | --- | --- |
| Structured | MariaDB / SQL | Users, games, prices, purchases, transactions and library relationships |
| Semi-structured | MongoDB | Flexible game metadata, genres, tags and reporting data |
| Unstructured | MongoDB GridFS | Binary game cover images and associated metadata |
| Application | PHP | Web interface, business logic and database integration |
| AI reporting prototype | OpenAI API | Summarisation of supplied database statistics and activity patterns |

```mermaid
flowchart TD
    U[User / Administrator] --> W[PHP web application]
    W --> S[(MariaDB: relational records)]
    W --> M[(MongoDB: game metadata)]
    W --> G[(GridFS: image files)]
    S -. Activity statistics .-> R[AI reporting prototype]
    M -. Metadata .-> R
    R -. Analysis .-> A[OpenAI API]
    R -. Reports .-> O[CSV export and MongoDB]
```

Solid arrows represent the core application architecture. Dotted arrows describe the AI reporting prototype presented in Phase 5, rather than a verified implementation in the current public branch.

## Features

- Game catalogue with browsing, filtering and discounted listings.
- User accounts, purchase workflow and personal game libraries.
- Administrator dashboard and game management.
- Hybrid SQL and NoSQL data storage.
- GridFS-based storage and retrieval of game cover images.
- Relational integrity through primary and foreign keys, constraints and transaction handling.

## AI-assisted reporting

The Phase 5 project presentation demonstrated the design of an OpenAI API-based reporting prototype in PHP. Its intended workflow collects selected transaction statistics and game metadata, submits summarised information for AI-assisted analysis, and produces activity summaries and business recommendations. Reports can be designed for CSV export and MongoDB storage, with scheduled generation using Windows Task Scheduler.

**Repository status:** the current public branch includes administrator report screens as placeholders. The later reporting prototype is documented in the academic presentation but is not yet verified as functional in this repository.

### Future upgrade: n8n workflow automation

A future extension is to replace or complement the scheduled PHP reporting process with **n8n** workflows. The proposed workflow would:

1. Trigger report generation on a schedule.
2. Retrieve relevant activity and transaction statistics.
3. Pass selected, non-sensitive data to an AI analysis step.
4. Generate structured summaries and recommendations.
5. Store validated reports and optionally notify administrators.

n8n is a planned upgrade, not a currently deployed feature.

## Research and engineering focus

- Relational modelling, entity relationships and database normalisation.
- Schema design, constraints and data validation.
- SQL joins, aggregation, indexing and query performance evaluation.
- Evaluation of SQL, document and binary storage trade-offs.
- AI-assisted analysis and reporting from heterogeneous data sources.

## Technology stack

- PHP
- MariaDB and SQL
- MongoDB and GridFS
- Composer (MongoDB PHP library)
- OpenAI API (Phase 5 reporting prototype)
- Windows Task Scheduler (documented reporting approach)
- n8n (future enhancement)

## Local development

The application is intended for a local PHP development environment.

1. Install PHP with the required database extensions, MariaDB, MongoDB and Composer.
2. Clone the repository and run `composer install` from the project root.
3. Create the relational and MongoDB databases and populate them using the project’s available schema and seed data.
4. Configure the local database connection required by the PHP application. Environment-specific configuration is not supplied in this README; adapt it to your installation.
5. Configure a PHP-capable web server to serve the `Public/` directory.

The complete deployment and reporting setup is not yet documented or independently tested against the public repository. Do not commit database credentials, API keys or real customer data.

## Future improvements

- Complete and publish the AI reporting implementation.
- Integrate n8n for scheduled, AI-assisted reporting.
- Improve cross-database consistency and transaction recovery.
- Strengthen authentication, account lockout and input validation.
- Add automated testing, deployment instructions and cloud-based scheduling.
- Explore intelligent discount management and more detailed activity analytics.

## Author

**Asif Tahmid Nirjhar**  
Bachelor of Engineering (Honours), Software Engineering  
Swinburne University of Technology
