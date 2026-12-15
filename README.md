# Claim evidence reconciliation

A standalone portfolio prototype for motor claims intake. Open `index.html` in a browser. It runs locally with embedded fictional records and makes no network requests.

## Why this case

This project applies a pattern I have used in settlement reconciliation and revenue recovery. Compare evidence across sources, link records only when the evidence agrees, and keep an explicit review path for discrepancies. Here the incoming record is a repair invoice and the candidate records are fictional motor claims.

Read the [anonymised Cash Match production case](cash-match-case.md) for the workflow that inspired the demo.

## Show it in two minutes

1. **Exact reference** — reconcile the invoice and show why the evidence check advances.
2. **Exact reference, invoice €85 higher** — show where automation stops even though the claim reference matches.
3. **Missing reference** — inspect the suggested claim and record a simulated reviewer decision with a reason.
4. **Evaluation** — run all eight cases and inspect the expected and actual routes. The ambiguous case deliberately leaves two candidates on the shortlist.

## Design choices

- Exact matching and explicit evidence checks control the automatic route. A tiny logistic model trained on synthetic labelled feature pairs ranks candidates for the reviewer. Its model scores are not calibrated.
- A missing or duplicated reference, previously used invoice number or disagreement in supporting fields goes to a person. Candidate ranking never overrides a failed check.
- The prototype advances an evidence check only. It has no connection to insurer systems and makes no coverage, liability or payment decisions. The review log is simulated and lasts for the page session.
- The fixtures verify example behaviour. They do not measure insurance accuracy or live time savings. The next step is a shadow-mode test with claims handlers, measuring incorrect links, unnecessary reviews and time to resolve exceptions.

All code and data in this portfolio example were created for the demonstration. It is an independent example, with no employer or insurer data, source code, integrations or affiliation.
