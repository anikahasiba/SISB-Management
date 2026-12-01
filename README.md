# SISB — Smart Inventory Management System

A .NET 10 inventory management application following the layered project conventions of [CRM-Education](https://github.com/parveskawser/CRM-Education), adapted to the SmartStock SRS.

## Solution layout

The solution uses the CRM-style project grouping:

- **SISB.Entities** — domain entities and enums.
- **SISB.DataAccess** — EF Core, SQL Server, repositories, migrations; keeps `Interface/` and `Implementation/`.
- **SISB.Facade** — business operations; keeps `Interface/` and `Implementation/`.
- **SISB.Framework** — shared constants, permissions, validation and extensions.
- **SISB.Web.UI** — ASP.NET Core MVC controllers, ViewModels and Razor views.
- **SISB.API** and **SISB.Web.API** — API hosts.
- **tests/** — unit and integration test projects.

## Target requirements

Roles: Owner, Manager, Sales Staff.

Core modules: authentication/RBAC, dashboard, products, categories, suppliers, customers, purchasing/GRN, sales/invoices/returns, stock ledger, adjustments/counts, alerts, reports, audit logs, demand forecasting and read-only AI assistant.

## Critical inventory invariants

1. Stock on hand is changed only by posting a stock movement.
2. The stock movement ledger is append-only; corrections are represented by reversing movements.
3. Sales, sale items, cost snapshots, stock movements and invoice confirmation must commit atomically.
4. Goods receiving, WAC recalculation, PO receipt quantities and supplier payable updates must commit atomically.
5. Negative stock is disabled by default and enforced inside the transaction.
6. Use optimistic concurrency for stock-affecting records.
7. Confirmed invoices and GRNs are immutable; correct them through returns, reversals or controlled void workflows.
8. FEFO applies only to expiry-tracked stock batches.
9. AI suggestions are advisory. The assistant gets fixed, authorized, read-only business tools and never gets direct DB access or raw SQL execution.

## Development status

This initial repository commit establishes the solution and project skeleton. It is **not yet a complete inventory application**. Implement domain entities, DbContext mappings, repositories, facades, workflows, UI, AI services and tests in small build-verified increments.

## Prerequisites

- .NET 10 SDK
- SQL Server 2019+ or SQL Server Express
- Visual Studio 2022 (with .NET 10 SDK support) or another .NET 10-capable IDE

## Local setup

1. Clone the repository.
2. Configure the SQL Server connection string using user secrets or environment variables. Never commit credentials.
3. Restore and build:

```bash
dotnet restore SISB.slnx
dotnet build SISB.slnx
dotnet test SISB.slnx
```

## Architecture rule

Controllers depend on Facade interfaces. Facades coordinate validation and business rules. Repositories perform persistence/query responsibilities. Controllers and repositories must not duplicate or own stock business rules.

## Scope note

The current SmartStock SRS excludes e-commerce, payment gateway integration, multi-branch warehouse transfers and automatic ordering. Keep these out of the initial practicum scope unless the SRS is formally revised.
