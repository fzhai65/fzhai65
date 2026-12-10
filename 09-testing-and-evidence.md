# Testing Business Rules without Overstating Verification

**CL Lib case study**  
Farrukh Zaman Hai  
Engineering assurance  
Published: 10 December 2026

A passing test is useful only when its scope is understood. CL Lib's verification approach distinguishes business-rule checks, relational fixtures, MVC and browser behaviour, and environment-specific validation.

## The problem
An application can pass isolated tests while deployment configuration, access grants, real database locking or user workflows remain unverified. Combining all of these into one claim of being tested hides important differences.

## The approach
Focused checks cover circulation, lending rules, member account ownership, permissions, payments and waivers. MVC and browser checks exercise request handling and interface behaviour. Optional SQL Server harnesses address database-specific concerns separately.

The useful question is not only whether the happy path works, but whether invalid requests are rejected without partial changes. Examples include foreign-member access, duplicate selections, stale transaction state, invalid settlement sets and replay conflicts.

## A concrete example
A waiver retry should not increase the waived amount twice or create duplicate audit events. The checks therefore examine persisted results and replay behaviour, rather than only confirming that the receipt page opens.

Likewise, a bulk return failure should leave the entire selected set unchanged. A success message is insufficient evidence if only some loans were committed.

## What the evidence supports
Project reports record relational, MVC and browser checks for implemented features. The member mobile implementation also records a successful build and existing member-account checks. Its browser smoke run was blocked by environment access, so phone installation was not established by that run.

No new application tests were executed to prepare these case studies. Historical run counts are intentionally not combined into a current product-wide pass total.

## The tradeoff
SQLite fixtures are useful for many rules and rollback cases, but they do not establish SQL Server lock behaviour. Browser fixtures do not replace client acceptance testing or device checks.

**Design lesson:** State what was exercised, on which environment, and what remains outside the result.

[Back to the case study collection](CASE-STUDIES.md)
