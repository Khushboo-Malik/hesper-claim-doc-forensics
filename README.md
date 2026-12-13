# Claim Packet Line Item & Policy Invariant Verifier

> **Live Demo:** https://khushboo-malik.github.io/hesper-claim-doc-forensics/

> **Unofficial concept by Khushboo Malik for Hesper AI (YC F26).** Built with synthetic sample data only (no real claims, PHI/PII, or live credentials).

> I was reading about Hesper AI's P&C claims agents and realized adjusters still benefit from a fast sanity check tying invoice math, policy limits, and file dates back to source pages. So I built a quick prototype adding inline line item and metadata checks inside the case file view on sample data. Would love your thoughts!

## What It Demonstrates
- **Direct enhancement inside the adjuster case file:** Evaluates extracted claim packets across 4 deterministic invariants (invoice arithmetic, duplicate code check, metadata vs FNOL date check, policy sublimit check) with an animated integrity gauge.
- **Interactive source proof highlighting:** Clicking or hovering any invariant highlights the exact invoice row, EXIF tag, or policy clause on the document panel.
- **Before / With Enhancement toggle:** Compare raw extracted claim summaries against verified packets on two synthetic P&C claims (`CLM-2026-8841 · Auto Collision` and `CLM-2026-8895 · Commercial Water Damage`).

## Run Locally
Open `index.html` directly in any browser (zero build steps or external dependencies).
