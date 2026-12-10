# Explaining Effective Access across Profiles, Groups and Direct Grants

**CL Lib case study**  
Farrukh Zaman Hai  
Authorization design  
Published: 10 December 2026

A role name rarely explains every operation a person should perform. CL Lib combines baseline access with group and individual grants, while keeping organizational ownership and library scope as independent checks.

## The problem
One librarian may work at an assigned library. Another employee may need inquiry access, while a manager may approve fine waivers without collecting payments. A single broad role would make those differences difficult to express.

## The design
Effective action permissions combine active profile grants, active group grants and active direct-user grants. The result is filtered by applicable organizational and module entitlements, followed by endpoint-specific rules.

The grant model is additive. It does not implement an explicit deny override. Removing one source of a permission does not remove access if another active source still grants it.

Physical library access is an additional boundary. Permission to see or invoke a menu does not grant unrestricted write access to every library. Member self-service instead follows authenticated account ownership.

Permission administration distinguishes inherited access from direct grants. Editing direct permissions does not copy inherited grants into the user's editable permission set.

## A concrete example
A manager receives waiver access through a group but has no payment-creation grant. The manager can use the authorized waiver workflow without being given the cashier's payment operation.

If a direct waiver grant is removed while the group grant remains active, effective waiver access remains. Showing the grant source helps explain this result.

## Why this decision matters
The model supports practical delegation and makes access easier to investigate. Server-side enforcement remains necessary even when navigation already hides unavailable actions.

## The tradeoff
Additive access is simpler than resolving competing allow and deny rules, but administrators must understand multiple grant sources. Correct application code also depends on correctly provisioned grants and library assignments in each environment.

**Design lesson:** Explain where access comes from, and keep operational scope separate from menu permission.

[Back to the case study collection](CASE-STUDIES.md)
