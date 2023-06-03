# Order Management System (SGP)

[![Build](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/dotnet.yml/badge.svg)](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/dotnet.yml)
[![SonarCloud](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/sonar-cloud.yml/badge.svg)](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/sonar-cloud.yml)
[![CodeQL](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/codeql-analysis.yml)
[![DevSkim](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/devskim-analysis.yml/badge.svg)](https://github.com/JeanGatto/ASP.NET-Core-API-DDD-SOLID/actions/workflows/devskim-analysis.yml)
[![License](https://img.shields.io/github/license/JeanGatto/ASP.NET-Core-API-DDD-SOLID.svg)](LICENSE)

[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=ASP.NET-Core-API-DDD-SOLID)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=coverage)](https://sonarcloud.io/dashboard?id=ASP.NET-Core-API-DDD-SOLID)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=ASP.NET-Core-API-DDD-SOLID)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=ASP.NET-Core-API-DDD-SOLID)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=vulnerabilities)](https://sonarcloud.io/dashboard?id=ASP.NET-Core-API-DDD-SOLID)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=bugs)](https://sonarcloud.io/dashboard?id=ASP.NET-Core-API-DDD-SOLID)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=ASP.NET-Core-API-DDD-SOLID\&metric=code_smells)](https://sonarcloud.io/dashboard?id=ASP.NET-Core-API-DDD-SOLID)

[![Sparkline](https://stars.medv.io/jeangatto/ASP.NET-Core-API-DDD-SOLID.svg)](https://stars.medv.io/jeangatto/ASP.NET-Core-API-DDD-SOLID)

## Give it a star!

If you found this project helpful or learned something from it, feel free to give it a star. Really appreciate it!

---

## Overview

This is a modern **Order Management System API** built with the latest .NET stack, following clean architecture principles and best practices for scalable backend development.

---

## 🛠 Tech Stack & Features

* ASP.NET Core 10
* Entity Framework Core 10
* RESTful API
* SQL Server (relational database)
* Redis (distributed caching)

---

## Architecture & Design

* Clean Architecture
* SOLID principles
* Domain-Driven Design (DDD)
* Repository-Service pattern
* Decorator pattern
* Anti-Corruption Layer (using FluentValidation)
* Result pattern (using FluentResults)

---

## Tooling & Integrations

* Scrutor for automatic DI registration
* SonarCloud for code quality, security, and coverage
* MiniProfiler for performance monitoring
* HealthChecks for system health monitoring

---

## Testing

* Unit & integration tests using:

  * xUnit
  * FluentAssertions
  * NSubstitute

---

## Running with Docker

Run the following command:

```
docker-compose up --build
```

Then open:

```
http://localhost:8000/swagger/
```

---

## 📊 Performance Monitoring

Access MiniProfiler dashboard at:

```
http://localhost:8000/profiler/results-index
```

---

## 🗄 Database Configuration

By default, the app uses **SQL Server LocalDB**.

To change the connection string, update `DefaultConnection` in:

`appsettings.Development.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SgpContext;Trusted_Connection=True;MultipleActiveResultSets=true;",
    "Collation": "Latin1_General_CI_AI"
  }
}
```