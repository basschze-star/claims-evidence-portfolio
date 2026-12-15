# Cash Match — Settlement-to-cash reconciliation

**Production case · International music rights company**  
**My role · Process owner and hands-on builder**

## The problem

Each month, the royalties team had to match incoming settlement statements to the cash received by Finance. Preparing a journal meant tracing amounts back to source documents, checking for duplicates and investigating differences before the figures could be signed off.

## What I built

I automated the matching and journal preparation. The workflow linked statements to individual cash receipts, kept each proposed journal line traceable to its source and flagged duplicate or unsupported items for review. A journal could move to sign-off only when its total matched the cash received exactly. Unresolved differences stayed visible for a reviewer, with a manual fallback for exceptions.

## What went live

The workflow was used in the monthly reconciliation cycle. In one documented cycle, the journal totals reconciled to the Finance cash records with zero difference. The workflow prepared the journals and surfaced exceptions, while sign-off remained a human decision.

## Connection to the prototype

The [claims evidence demo](index.html) applies the same design choice to a fictional repair invoice. It links evidence across records, checks the amount and routes discrepancies to a reviewer. The production Cash Match workflow served music royalties operations. The demo explores how that pattern could work in insurance claims intake.
