# Play in Focus | Instructor guide

Open index.html for the quiz or choose All 50 for a printable question bank. Use questions.json as the editable source for Codex. The standalone HTML embeds a copy. Editing JSON alone will not update that preview.

C_1 references are PDF page numbers. Project 1–3 refer to parts of Game Market Analysis_Class Team Project. This assessment applies game studies concepts to reported experience. Students may use a single game throughout. Ask them to identify variant rules in their first response. For a short class, assign M01, M03, M10, M16, M24 and O06, O12, O18.

## Suggested 100 points for the full bank
- M01–M30, 2 each. Award 1 for an interpretation consistent with the concept and 1 for concrete evidence supporting the selected option. A letter alone earns no credit.
- O01–O20, 2 each. Award 0.5 each for conceptual accuracy, a specific event, reasoning connecting the two, and addressing every part of the question. For design or research proposals, accept an explicit prediction grounded in play.
- Do not infer correctness from the game title. Distinguish hidden information from random events, emotional tension from physical disorientation, and a clear immediate effect from a lasting strategic consequence.

## Calibration for M03
- Mahjong, A. “I needed one tile. I knew what would complete my hand, but the next draw determined whether I could finish immediately.”
- Bluff, B. “I knew my own dice but could not see the other cups. The dice had already been rolled when I had to decide whether to challenge.”
- Scotland Yard, C. “Two detectives could cover different stations. I had to choose an escape route before I knew which exit they would cover.”
These are hypothetical examples, not universal keys.

## Example for O06
“In Labyrinth I shifted a row to connect my piece to a corridor. I could immediately see the new path, so the effect was discernible. It also left my opponent a shorter route on the next turn. That later cost made the move integrated into the wider game.”

## Prompt to paste into Codex
Use the attached questions.json as the single source of truth and index.html as a working reference. Build a responsive English quiz for a GitHub repository deployable on Vercel. Preserve all IDs, wording, choice order, accents, and source references. Allow the instructor to assign all or a subset. Show the game selector and matching memory prompt per item. Carry forward the previous game but allow changes. Require a choice and evidence for M items and case text for O items. Add review, progress, keyboard access and safe draft recovery. Never auto-grade by letter or title. Implement private submission using a server endpoint and persistent database with server-only environment secrets. Use pseudonymous student codes, validate IDs and choices on the server, prevent duplicate submissions, and issue receipts only after successful storage. Protect instructor review and CSV export with authenticated instructor authorization. Prevent spreadsheet formula injection. Keep student data out of Git, logs and public files. If storage is unconfigured, keep answers in the browser and explain that they are not submitted. Include setup instructions, schema, environment variable examples without secrets, and tests for mobile layout, resume, submission failure, unauthorized access and export. Report any remaining configuration before deployment.
