# CL Lib: Short Engineering Case Studies

Farrukh Zaman Hai

CL Lib is an independent library management application developed under CLCentric Systems. These short case studies explain the operational problems, domain decisions and implementation boundaries behind selected features. The application source repository remains private.

My work on CL Lib spans requirements, business-rule definition, application and database design, implementation, testing and user documentation. This collection focuses on the reasoning behind the product rather than reproducing its internal implementation reports.

## Start here

For a quick introduction, read **Layered Architecture**, **Effective Permissions** and **Financial Workflow Integrity**. Each article stands on its own and takes approximately two minutes to read.

## Browse the collection

| Case study | The question it answers |
| --- | --- |
| [Keeping the User Interface Separate from Business Transactions](01-layered-architecture.md) | Where should transaction authority live? |
| [Modelling a Book Title Separately from Its Physical Copies](02-catalogue-and-copies.md) | Why is a title different from a physical item? |
| [Separating Sign-In Identity from Borrowing Membership](03-user-and-membership.md) | How can membership change without losing history? |
| [Explaining Effective Access across Profiles, Groups and Direct Grants](04-effective-permissions.md) | Why can removing a grant leave access unchanged? |
| [Preserving Lending Policy History When Rules Change](05-effective-dated-policies.md) | How are historical assessments explained after rules change? |
| [Separating a Hold Request, Pickup Reservation and Checkout](06-hold-lifecycle.md) | When does a request become a reservation or a loan? |
| [Keeping Fine Assessment, Payment and Waiver Distinct](07-fines-payments-waivers.md) | How do distinct settlements remain safe to retry? |
| [Adding a Member Mobile Experience without Duplicating the Backend](08-member-mobile-experience.md) | How can a phone interface reuse existing services? |
| [Testing Business Rules without Overstating Verification](09-testing-and-evidence.md) | What does a passing check actually establish? |

## About the author

I am a senior IT professional working across application delivery, systems analysis and institutional technology. My career includes higher education, healthcare and banking. CL Lib brings that operational experience into a current application project.

## Scope

These are technical design case studies, not claims of measured client outcomes or an independent security assessment. Examples use illustrative records or demonstration workflows. Verification statements identify their limits, and no production performance figures are asserted.

The collection describes implemented design and reported verification available when prepared on 10 December 2026. It does not publish source code, credentials, customer data or internal deployment instructions.
