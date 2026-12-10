# Keeping Fine Assessment, Payment and Waiver Distinct

**CL Lib case study**  
Farrukh Zaman Hai  
Financial workflow integrity  
Published: 10 December 2026

A fine assessment states an obligation. A payment records money received. A waiver records an authorized reduction without cash collection. CL Lib keeps these operations distinct while applying shared settlement-integrity checks.

## The problem
Combining payment and waiver into one loosely defined balance adjustment would blur permissions, receipts and accountability. Retrying an operation after an uncertain response could also apply the same settlement twice.

## The design
Open-loan estimates and finalized fines are presented separately. Returning a book does not depend on immediate payment; finalized outstanding fines can be collected later.

Cash collection and waiver use separate commands, permissions and operation identities. Financial operations re-read authoritative settlement records instead of trusting the browser's displayed outstanding amount.

Collective settlement validates the exact selected member and fine set. Allocation follows a defined order. An invalid selected item rejects the operation rather than being silently omitted.

Replay checks compare the original operation identity and request. A matching replay returns the recorded result rather than posting another settlement; a conflicting request is rejected.

## A concrete example
A member has finalized outstanding fines of 100 and 80. For a collective payment of 120, assume the 100 fine comes first in the allocation order. That fine receives 100 and the second receives 20, leaving 60 outstanding.

A waiver of the remaining amount is a separate authorized operation with a reason. It is not a second cash receipt.

## Why this decision matters
Separate workflows support clear delegation and traceable outcomes. Waiver receipt snapshots preserve operation-time details; collective cash receipts do not have identical snapshot semantics for every display field.

## The tradeoff
Atomic transactions, replay checks and deterministic allocation add implementation complexity. Recorded relational and browser checks support these behaviours, but do not prove competing-operation locking on the deployed SQL Server environment.

**Design lesson:** A balance change needs an explicit business meaning, permission and retry identity.

[Back to the case study collection](CASE-STUDIES.md)
