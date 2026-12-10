# Separating a Hold Request, Pickup Reservation and Checkout

**CL Lib case study**  
Farrukh Zaman Hai  
Workflow and state modelling  
Published: 10 December 2026

A hold expresses a member's request for a title. Serving it reserves a specific copy. Checkout creates the loan. CL Lib keeps these as distinct stages so staff actions and member expectations remain clear.

## The problem
Automatically treating a returned copy as fulfillment of the next request would skip operational checks and physical preparation. A Pending request also does not establish that a particular copy is ready for collection.

## The design
The operational Hold Queue presents requests eligible for processing, rather than every Pending request. Broader inquiry provides visibility into requests and their lifecycle.

Staff serve an eligible request by assigning an eligible physical copy. The request becomes Ready for Pickup with its own pickup deadline. The Pending request deadline and the pickup deadline are different concepts.

When the member arrives, the checkout counter displays the assigned pickup. Adding that copy to the checkout selection prepares the operation. Only successful issue confirmation creates the loan.

## A concrete example
A librarian serves a request for Thermodynamics and assigns a copy. Later, staff find the correct member at checkout and review the Ready for Pickup row, including the identifier and deadline.

They add that copy to the selection and confirm issue. A button that adds an item to the selection is not itself proof that checkout has completed.

## Why this decision matters
The workflow distinguishes request administration, physical reservation and actual lending. Returning a copy can complete independently; it does not automatically serve a hold.

## The tradeoff
Explicit serving adds a staff action. Expiry is action-driven in the current design: supported operational paths evaluate stale requests, while read-only inquiry does not change lifecycle state. A displayed label alone is therefore not the final eligibility decision.

**Design lesson:** Give each business transition one clear meaning and an authoritative confirmation point.

[Back to the case study collection](CASE-STUDIES.md)
