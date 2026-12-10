# Separating Sign-In Identity from Borrowing Membership

**CL Lib case study**  
Farrukh Zaman Hai  
Identity and historical records  
Published: 10 December 2026

A person may need a user account without borrowing privileges. A borrowing member needs an associated user, but membership is a separate operational relationship. CL Lib uses this distinction to protect access decisions and preserve circulation history.

## The problem
Treating a login as membership can accidentally grant borrowing access to staff accounts. Treating a replacement membership as the same record can also obscure which membership originally incurred a loan or fine.

## The design
A user has an account and an organizational association. A member record belongs to that organizational user and carries membership-specific information and eligibility.

The intended rule is one active membership per organizational user at a time, while inactive historical memberships may remain. Deactivating one membership and creating a replacement does not move earlier loans, fines or payments to the new record.

Self-service resolves the member from authenticated identity and checks account permission and membership eligibility. A membership number supplied by the browser is not accepted as proof that the signed-in person owns that account.

## A concrete example
Membership M001 is deactivated and M002 is created for the same organizational user. An outstanding loan issued under M001 remains attached to M001. Its settlement must refer to the original obligation rather than being posted against M002 simply because the person is the same.

Similarly, a librarian who becomes a member still needs the required member-account permission. Creating membership currently does not automatically provision that permission.

## Why this decision matters
Identity controls who signs in. Membership controls the borrowing relationship. Keeping them distinct makes both access and historical responsibility easier to explain.

## The tradeoff
Separate records add an administrative step when permissions must be assigned after registration. The active-membership rule is application-checked in the reviewed implementation; database-enforced protection against competing registrations is a separate improvement.

**Design lesson:** Preserve the identity of the original obligation when operational relationships change.

[Back to the case study collection](CASE-STUDIES.md)
