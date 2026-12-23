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

Manual handling triggers when the review text **contains** any of the following. The **Needs Manual Handling?** node has **Ignore Case** enabled (stored as `caseSensitive: false` in the export), so `INJURED`, `Injured` and `injured` all match: `injur`, `hospital`, `food poisoning`, `discriminat`, `racist`, `harass`, `lawyer`, `lawsuit`, `allergic reaction`.

Limitations: this is substring matching. It misses synonyms, misspellings, other languages, and implied claims; it can also match innocent text (for example "no injuries"). It is a first-pass filter for a demo, not a safety system, and an operator should still read every draft. The topic detector in the templates is similarly simple regex matching.

## Verification

Run against a **clean n8n profile** importing the public JSON, in template mode, with a headless browser submitting the real form and approval pages. Branches were confirmed in the n8n execution history (the node sequence below is read from there).

| Path | Sample input | Expected | Observed | Status |
|---|---|---|---|---|
| Sensitive, capitalized | Pine Ridge Fitness, 1, "I was INJURED on a treadmill and nobody helped me." | Manual handling | Needs Manual Handling? → Show Manual Handling Notice (no draft node ran) | Pass |
| Sensitive, mixed case | Pine Ridge Fitness, 1, "Injured myself on the rowing machine last week." | Manual handling | Same as above | Pass |
| Sensitive allergy, capitalized | Maple Street Bakery, 2, "...an ALLERGIC REACTION after the almond croissant." | Manual handling | Same as above | Pass |
| Sensitive allergy, mixed case | Maple Street Bakery, 3, "I had an Allergic Reaction after eating the almond croissant." | Manual handling | Same as above | Pass |
| Positive control, approved | Maple Street Bakery, 5, "Loved the almond croissant and the friendly staff." | False branch, draft, then copy-ready text | Needs Manual Handling? (False) → Draft Positive Reply → Operator Approval → Show Copy-Ready Reply | Pass |
| Ordinary, rejected | Harbor Light Cafe, 2, "We waited a long time for cold coffee and nobody apologized." | Draft, then rejection, no text | Draft Apology Reply → Operator Approval → Show Rejected Notice | Pass |
| Invalid submission | blank name, rating 7, review "bad" | Clear errors | "Business Name is required. Star Rating must be a whole number from 1 to 5 (you entered: 7). Review Text must be at least 10 characters." (no routing or drafting ran) | Pass |
| Optional LLM path | n/a | Draft from an LLM into the same approval step | **Not run.** No API key was available. The nodes ship disabled; choosing LLM mode shows a "not configured" page (that guard was verified earlier). | **Unverified** |

## Optional LLM path (unverified)

`LLM Draft Reply` (Basic LLM Chain) and `OpenAI Chat Model (optional)` are **disabled** in the export, because an enabled node without a credential prevents publishing. To try it, enable both, attach your own OpenAI credential in n8n's credential store, and pick "LLM" in the form. The prompt treats the review as untrusted data inside delimiters, the model only produces text, and its output goes through the same operator approval. I have not executed this path, so treat it as a design sketch.

## Routing change and export (done in the n8n editor)

After the baseline was built, I added the allergic-reaction routing rule in the n8n editor, tested the same review before and after the change, checked both branches with a positive control, and exported the updated workflow.

- Added an OR condition to **Needs Manual Handling?** matching `allergic reaction`.
- Before the change a 3-star allergy review reached draft approval (I rejected it); after the change it showed "Sent to manual handling".
- The node's execution output showed the **True branch** for the allergy review, and the 5-star control review ("Loved the almond croissant and the friendly staff.") took the **False branch**; I approved its draft and got the copy-ready reply.
- Follow-up fix: the keyword matching was case-sensitive, so "Injured" or "Allergic reaction" with capital letters would have slipped past the filter. I turned on **Ignore Case** in that node's options (it applies to all nine conditions; the OR logic is unchanged) and re-tested capitalized and mixed-case versions of both phrases, the control, a rejection and invalid input (see Verification).

The initial workflow structure and the verification harness were generated with Claude Code's help.

## Repository layout

- `workflow/` importable n8n workflow
- `samples/` fictional reviews with expected routing
- `docs/` editor screenshot
