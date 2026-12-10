# Adding a Member Mobile Experience without Duplicating the Backend

**CL Lib case study**  
Farrukh Zaman Hai  
Incremental product design  
Published: 10 December 2026

A phone interface should make a member's own library account easy to use. It should not inherit every staff navigation option simply because the same person also works for the organization.

## The problem
The existing MVC application already supported member account access and circulation services. A mobile initiative could unnecessarily duplicate those services, introduce a second rule implementation or expand into a full staff application.

## The design
A dedicated member experience was implemented at /Member, with its own controller, views and layout. It reuses existing authenticated services and presents Home, Search, Loans, Fines, Holds and Account, using five bottom navigation tabs and prominent Fines access.

The member experience remains subject to account permissions, membership eligibility and action-level checks. Authentication failure, missing member-account permission, membership ineligibility and denied actions receive distinct handling.

Hold placement and eligible Pending-hold cancellation use antiforgery-protected POST requests and redirect after processing. Uncertain outcomes prompt a fresh review instead of an automatic repeat submission.

## A concrete example
For an organization with one eligible library, search can select that library and load the catalogue. With multiple libraries, the member selects the library first. This improves phone usability without changing the member's organizational relationship into library-specific membership.

A staff member opening /Member receives the member interface. Existing staff routes remain separate, and membership creation does not automatically grant member-account permission.

## Why this decision matters
The approach extends access through a focused interface while preserving existing backend responsibilities. A scoped manifest and icons support the member experience.

## The tradeoff
This implementation does not add a service worker or offline account storage. Account operations need connectivity. Browser installation behaviour depends on the device, browser and deployment security; a manifest alone is not proof of an installable app on every host.

**Design lesson:** Begin with the smallest useful member experience and reuse trusted business operations.

[Back to the case study collection](CASE-STUDIES.md)
