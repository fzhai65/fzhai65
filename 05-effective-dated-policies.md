# Preserving Lending Policy History When Rules Change

**CL Lib case study**  
Farrukh Zaman Hai  
Temporal business rules  
Published: 10 December 2026

A lending policy can change while earlier loans and overdue periods still matter. CL Lib retains effective-dated rules so historical calculations have an explicit basis rather than relying on the latest policy alone.

## The problem
Replacing a fine rate in place can remove the information needed to explain an earlier assessment. Equally, treating one current rate as applicable to every historical day can produce a misleading result.

## The design
Lending rules have effective periods and control borrowing parameters such as limits, loan duration and fine rates. Historical rule versions remain available after they stop being current.

Fine calculation evaluates the relevant rule periods and renewal intervals. It calculates cumulative liability rather than adding a newly calculated total to an already saved total. Missing or overlapping relevant periods require review instead of a guessed rate.

A policy change does not automatically rewrite existing loan records or their due dates. Historical fine calculations remain period-aware; this is different from saying a new rule can never affect an open loan's later overdue period.

## A concrete example
Suppose the configured daily rate is 10 throughout. A loan is due on 15 September, renewed on 20 September with a new due date of 5 October, and returned on 8 October.

Under the implemented date exclusions, the first overdue interval contributes four days and the second contributes two. The assessment is 60 before settlement. The due day, renewal day and return day are excluded from their respective chargeable intervals.

## Why this decision matters
The application can explain an assessment through dates and policy periods. Retained history also supports investigation after rules change.

## The tradeoff
Temporal rules require careful boundaries, complete history and tests around date transitions. Preserving versions is only useful when calculations actually consult the correct periods.

**Design lesson:** Store enough policy history to reproduce the reasoning behind a financial assessment.

[Back to the case study collection](CASE-STUDIES.md)
