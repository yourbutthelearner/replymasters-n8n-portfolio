# ReplyMasters: Google Review Reply Workflow (n8n)

A small, inspectable n8n workflow for a business owner who answers Google reviews. Paste in a review, and the workflow validates it, sends sensitive complaints to a person, drafts a safe reply for everything else, and asks the operator to **approve or reject** the draft. Approval returns copy-ready text; the operator posts it to Google manually. No Google login, paid account, or AI key is needed. All businesses and reviews here are fictional.

![The workflow in the n8n editor](docs/workflow-editor.png)

## Try it (about 5 minutes)

Tested with **n8n 2.49.9** on Windows 11, Node 24.

```bash
npm install                      # installs the pinned n8n 2.49.9
npx n8n import:workflow --input=workflow/replymasters-review-response.json
npx n8n publish:workflow --id=UWpyIqvuxTzcB27j
npx n8n start                    # then create a local owner account at http://localhost:5678
```

Open the form at `http://localhost:5678/form/replymasters-review-form`, submit a review from [samples/sample-reviews.json](samples/sample-reviews.json), then use the approval page that follows. Open the workflow in the editor and use the **Executions** tab to see which branches ran.

## What the workflow does

1. **Form intake**: n8n Form Trigger collects business name, star rating, review text, and drafting mode.
2. **Validation**: a Set node normalizes fields; an If node checks that the name is present (and has no `<` or `>`), the rating is a whole number 1-5, and the review has at least 10 characters. Failures get a specific message on the form's result page.
3. **Conditional routing**: an If node with OR conditions sends reviews containing sensitive keywords to **manual handling** (no draft is written).
4. **Drafting**: a Switch node picks a template by rating (4-5, 3, 1-2). Drafts use only the business name, the rating, and a coarse topic (wait, service, cleanliness, pricing). They never promise refunds or actions.
5. **Human approval**: a Wait node resumes on an operator form that shows the draft with Approve / Reject. Approve shows the copy-ready text; Reject ends with "Draft rejected" and no reply text.

All nodes are native n8n nodes with descriptive names; there is no Code node.

### Skills demonstrated

Form intake · validation · conditional routing (If / Switch) · expression-based field mapping · human-in-the-loop approval (Wait on form) · execution inspection · workflow export/import · treating user text as untrusted input.

## Routing rules and limits

Manual handling triggers when the review text **contains** any of (case-insensitive): `injur`, `hospital`, `food poisoning`, `discriminat`, `racist`, `harass`, `lawyer`, `lawsuit`, `allergic reaction`.

Limitations: this is substring matching. It misses synonyms, misspellings, other languages, and implied claims; it can also match innocent text (for example "no injuries"). It is a first-pass filter for a demo, not a safety system, and an operator should still read every draft. The topic detector in the templates is similarly simple regex matching.

## Verification

Run against a **clean n8n profile** importing the public JSON, in template mode, with a headless browser submitting the real form and approval pages. Branches were confirmed in the execution history.

| Path | Sample input | Expected | Observed | Status |
|---|---|---|---|---|
| Ordinary, approved | Maple Street Bakery, 5, "Great croissants and friendly staff..." | Draft, then copy-ready text | Draft Positive Reply → Operator Approval → Show Copy-Ready Reply | Pass |
| Ordinary, rejected | Harbor Light Cafe, 2, "We waited a long time..." | Draft, then rejection, no text | Draft Apology Reply → Operator Approval → Show Rejected Notice | Pass |
| Sensitive complaint | Pine Ridge Fitness, 1, "I was injured on a treadmill..." | Manual handling | Needs Manual Handling? → Show Manual Handling Notice | Pass |
| Sensitive (allergy) | Maple Street Bakery, 3, "I had an allergic reaction..." | Manual handling | Same as above | Pass |
| Control after the change | Maple Street Bakery, 5, "Loved the almond croissant..." | Draft, approved | Drafting branch → Show Copy-Ready Reply | Pass |
| Invalid submission | blank name, rating 7, review "bad" | Clear errors | "Business Name is required. Star Rating must be a whole number from 1 to 5 (you entered: 7). Review Text must be at least 10 characters." | Pass |
| Optional LLM path | n/a | Draft from an LLM into the same approval step | **Not run.** No API key was available. The nodes ship disabled; choosing LLM mode shows a "not configured" page (that guard was verified). | **Unverified** |

## Optional LLM path (unverified)

`LLM Draft Reply` (Basic LLM Chain) and `OpenAI Chat Model (optional)` are **disabled** in the export, because an enabled node without a credential prevents publishing. To try it, enable both, attach your own OpenAI credential in n8n's credential store, and pick "LLM" in the form. The prompt treats the review as untrusted data inside delimiters, the model only produces text, and its output goes through the same operator approval. I have not executed this path, so treat it as a design sketch.

## Hands-on change and export (done in the n8n editor)

After the baseline was built, I (the repo owner) made a routing change myself in the editor:

- Added an OR condition to **Needs Manual Handling?** matching `allergic reaction`.
- Ran a 3-star allergy review before the change (it reached draft approval; I rejected it) and after (it showed "Sent to manual handling").
- Inspected the node's execution output: **True branch (1 item)** for the allergy review.
- Ran a 5-star control review ("Loved the almond croissant and the friendly staff."): **False branch (1 item)**; approved the draft and got the copy-ready reply.
- Exported the workflow from the editor. That export is [handson/my-export.json](handson/my-export.json), and the public [workflow JSON](workflow/replymasters-review-response.json) is a byte-for-byte copy of it.

The initial workflow structure and the verification harness were generated with Claude Code's help.

## Repository layout

- `workflow/` importable n8n workflow
- `handson/` the original editor export
- `samples/` fictional reviews with expected routing
- `docs/` editor screenshot
