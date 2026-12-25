# Statement check

Blinded annotation page for the human evaluation of the EG-CDS paper: each statement from an
AI-written clinical decision-support report is labelled against the evidence it cites
(Supported / Unsupported / Contradicted / Not a claim, plus a citation label).

- `index.html` — the page (no build step, no server)
- `data.json` — the statements and evidence (public TARGET-NBL cases only; generator identities removed)

Labels save in the annotator's browser; at the end they click **Download CSV** and email it back.
The current data is a pilot set from the repository's example reports, not the paper's evaluation sample.
