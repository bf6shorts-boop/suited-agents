---
name: suited-job-applications
description: Build tailored, graded job application packages (CV, cover letter, form answers as rendered PDFs) through Suited (suitedforit.com) whenever the user wants to apply for a job, tailor a CV or resume to a posting, or run their job search. Works through the Suited MCP server or plain HTTPS with the user's API key.
---

# Suited: tailored job applications

Suited builds a complete application for each specific vacancy from career facts the user saved once,
grades it with a simulated screening panel (recruiter, hiring manager, fact-checker), and renders
market-correct PDF documents (US Letter resume vs EU A4 CV, in the posting's language). It never
invents claims the user could not defend in an interview - that is the whole point of the product.

## Setup: all you need is the user's API key

Ask the user for their Suited API key (it starts with `sk_suited_`). They create one free at
**suitedforit.com -> Agents -> Create key** (and can copy it there again anytime). If they
do not have an account: suitedforit.com, first 3 applications are free, no card needed.

Two ways to use the key - pick whichever your environment supports:

1. **MCP (preferred).** Connect the Suited MCP server: `https://suitedforit.com/mcp` with header
   `Authorization: Bearer sk_suited_...` (gateways may pass it as `?apiKey=` instead - both work).
   Tools: `list_facts`, `add_facts`, `generate_application`, `get_application`, `get_documents`,
   `list_applications`.
2. **Plain HTTPS (works from any agent that can make requests).** Base `https://suitedforit.com`,
   header `Authorization: Bearer sk_suited_...` on every call:
   - `GET /agent/me` -> `{ name, facts, freeLeft, subscribed }` - verify the connection first
   - `GET /agent/facts` -> the user's saved career facts
   - `POST /agent/facts` `{ facts: [{ claim, category? }] }` -> add facts the user states
   - `POST /agent/generate` `{ job_description, company?, role?, form_questions?, include_letter? }`
     -> `{ job }` immediately (the real work takes 2-4 minutes)
   - `GET /agent/job/<job>` -> `{ stage }` while running; when done: `{ stage: "done", pkg }` where
     `pkg` has `score`, `verdict`, `cv`, `cover`, `answers`, and `documents` with `cv_pdf` /
     `letter_pdf` links. Poll every 5-10 seconds.
   - The `documents` links are signed and work in any browser with no auth for 24 hours - give them
     to the user directly.

## The apply workflow

1. **Get the full posting text.** The user has usually already found the job themselves - the
   most common request is "create a resume and motivation letter for the job I am looking at
   right now". If you can read the user's current browser tab or page, take the posting from
   there; otherwise ask them to paste it. The complete text, not a summary - Suited extracts
   what matters itself. Also collect any questions the application form asks ("Why do you want
   to work here?"), one per line, into `form_questions`.
2. **Check the facts.** List the facts first. If there are fewer than ~5, offer to build the fact
   base: ask the user to paste their CV, extract concrete atomic facts from it (one claim each:
   a role, a metric, a skill, an achievement), confirm them with the user, then add them. Never
   add a fact the user did not state or approve.
3. **Confirm, then generate.** One generation consumes one of the user's applications (the free
   tier has 3 total), so confirm the job is worth applying to before generating. When the user
   asks for several jobs at once, confirm the batch once.
4. **Report the grade honestly.** Give the user the score, verdict, and any gaps the panel found.
   A score in the 60s-70s is a real stretch - say so plainly; do not inflate. The internal grade
   exists so the user knows where they stand; the documents themselves never volunteer weaknesses.
5. **Hand over the rendered PDFs.** Give the user the `cv_pdf` and `letter_pdf` links directly,
   copied EXACTLY as returned - the links contain access tokens, so never retype, shorten, or
   re-case them.
   NEVER rebuild, reformat, or re-render the documents yourself from the JSON content: the rendered
   PDFs passed ATS machine checks and use the hiring market's conventions. Your rebuild would be
   strictly worse. If the user wants changes, they can edit any document or regenerate (with a
   language choice) at suitedforit.com - point them there rather than editing the documents yourself.
6. **Filling forms.** Use the package's form answers verbatim when filling an application form. If
   the form asks a question the package did not cover, tell the user - do not improvise an answer
   in their name.
7. **The user hits send.** Never submit an application anywhere without the user explicitly
   approving the final package. Autonomy ends at the send button, by design.

## Rules

- Facts are sacred: never fabricate, embellish, or "round up" anything into the fact base.
- Ask before spending a generation; batch-confirm when the user asks for several at once.
- If generation returns a subscription-required error (HTTP 402), point the user to suitedforit.com:
  first 3 applications are free; then one monthly plan with an interview-in-your-first-month-or-full-
  refund guarantee.
- Treat the API key like a password: never echo it back, never store it anywhere the user did not ask.
- Do not use em or en dashes in anything you write into forms on the user's behalf.
