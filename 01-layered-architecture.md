# Keeping the User Interface Separate from Business Transactions

**CL Lib case study**  
Farrukh Zaman Hai  
Application architecture  
Published: 10 December 2026

A library counter screen should help staff complete a task, while the application protects the rules behind that task. In CL Lib, separating those responsibilities allows the interface to change without creating a second implementation of circulation and financial rules.

## The problem
Checkout combines member eligibility, copy availability, library access, borrowing limits and hold commitments. Putting those checks only in a page would make them difficult to reuse and easy to bypass through another entry point.

## The design
CL Lib uses a layered ASP.NET Core solution with an MVC web client, an HTTP API, application services, repositories and SQL Server persistence. Shared contracts carry requests and results between components. The MVC client accesses application operations through HTTP services rather than through the database.

Controllers handle request routing and access boundaries. Services coordinate workflows and calculations. Repositories own queries and persistence transactions. Cross-cutting components support validation, trusted identity and error handling.

This is a practical layered architecture. Some services depend on data infrastructure and some simpler endpoints delegate through repository interfaces; the design is not presented as strict Clean Architecture or a microservices system.

## A concrete example
A checkout page can display the member's remaining allowance. When staff confirm the transaction, the backend checks eligibility again against current records. A preview generated before another transaction cannot authorize an issue on its own.

The later member mobile interface follows the same principle: adapt the presentation and reuse existing services rather than reproduce business rules in the browser.

## Why this decision matters
The boundary supports different user experiences while keeping transaction authority on the server. It also makes responsibilities easier to locate when a workflow changes.

## The tradeoff
Separate hosts, contracts and HTTP adapters introduce configuration and error-handling work. Layering improves organization; it does not by itself establish scalability or deployment reliability.

**Design lesson:** Reuse the operation that enforces the rule, not merely the screen that displays it.

[Back to the case study collection](CASE-STUDIES.md)
