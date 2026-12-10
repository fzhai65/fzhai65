# Modelling a Book Title Separately from Its Physical Copies

**CL Lib case study**  
Farrukh Zaman Hai  
Domain modelling  
Published: 10 December 2026

A title describes a publication. A physical copy is the item a library stores, lends and receives back. CL Lib keeps these concepts separate so collection information and circulation state can be managed at the appropriate level.

## The problem
One title may have several copies across different libraries and storage locations. A single availability field on the title cannot explain which copy is on loan, which identifier was scanned or where the available item is held.

## The design
Bibliographic records hold title-level information. Copy records hold operational identity, library and storage information. Loans and pickup assignments relate to the physical item rather than treating every copy of a title as interchangeable after assignment.

Accession numbers and barcodes are human-facing identifiers. They remain identifiers even when their contents are entirely numeric. Lookup must not silently reinterpret a scan as an internal database key.

The same separation carries into search and holds: a member requests a title in a library context, while serving the request assigns a specific eligible copy.

## A concrete example
An organization has three copies of one title. One is issued, another is reserved for pickup and the third is available. The catalogue can describe one publication while circulation evaluates each physical copy independently.

When the reserved copy is collected, staff verify its accession number or barcode against the assignment before checkout.

## Why this decision matters
The model gives staff a clear relationship between catalogue information, physical holdings and transactions. It also supports consistent copy-level inquiry without duplicating bibliographic information for every item.

## The tradeoff
More relationships mean more validation. Copy identifiers, library ownership and transaction state must agree. Application-level collision checks should not be described as proof that every concurrent identifier conflict is prevented by a database constraint.

This case concerns catalogue and copy records; it does not claim a complete stocktaking, movement-history or inter-library transfer workflow.

**Design lesson:** Model descriptive information and physical operational identity separately.

[Back to the case study collection](CASE-STUDIES.md)
