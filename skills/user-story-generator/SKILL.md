---
name: user-story-generator
description: Analyzes project inputs in any format — requirements docs, PRDs, meeting notes, transcripts, tickets, Slack threads, feature descriptions, raw brainstorms — and converts them into structured UX user stories with acceptance criteria. Use this skill whenever the user wants requirements turned into backlog-ready user stories, even if they don't say "user story" explicitly: e.g. "turn this into stories," "break this feature down for the backlog," "what should the acceptance criteria be for this," "draft stories from these notes," or when they paste raw requirements/notes and ask what to build first. Also use it when the user asks for the result as an Excel/spreadsheet/xlsx file, even if they don't mention "user story" — e.g. "export these requirements as a spreadsheet of user stories."
---

# User Story Generator

## Purpose

Requirements arrive messy: a PRD paragraph, a pile of meeting notes, a support ticket, a Slack thread, a half-formed feature idea. This skill turns that raw input into structured UX user stories a product or engineering team can act on directly — each with a clear beneficiary, action, and motivation, plus acceptance criteria that make "done" unambiguous.

## When to use this

Trigger on requests to generate, extract, draft, or convert user stories from any project-level input, and on requests to make requirements "backlog-ready" or define acceptance criteria — even when the user doesn't use the words "user story."

## Workflow

### 1. Read the input for distinct user needs

Before drafting anything, look for how many separate needs, workflows, or user types are actually present in the input. Real-world input is rarely one clean story — a PRD paragraph might describe three different user goals, or a support ticket might reveal an underlying need the reporter didn't state directly.

Split multi-part input into separate stories rather than cramming several actions into one. A story that says "As a user, I want to log in and reset my password and update my profile" isn't one story — it's three, each independently testable and shippable.

If the input names a specific persona or role (e.g. "returning customer," "admin," "on-call engineer," "guest checkout user"), use it. Only fall back to a generic "user" when the input truly gives no better signal — a specific persona makes the story far more useful for design and prioritization.

### 2. Draft each story in the fixed format

```
As a [user type], I want to [action], so that I can [benefit/gain].
```

Keep it to one sentence. The action should be something the user actually does (a behavior or goal), not an implementation detail — "I want to filter search results by price" is a story; "I want the backend to index price as a facet" is not (that's a task derived from the story, not the story itself).

### 3. Write acceptance criteria for each story

Acceptance criteria are what makes a story testable instead of aspirational. For each story, write a short bulleted list of concrete, verifiable conditions:

- Cover the primary success path first.
- Add the edge cases or failure states that the input implies (don't invent exotic ones the input gives no reason to expect).
- Use Given/When/Then phrasing where it reads naturally — it forces precision — but don't force it where a plain bullet is clearer.
- Each criterion should add a new checkable condition. If a criterion just restates the story in different words, cut it.

### 4. Number and assemble the output

When producing more than one story, number them sequentially (US-1, US-2, ...) so they can be referenced later in conversation, tickets, or code review.

If something in the input is genuinely ambiguous (e.g. it's unclear whether "users" means all visitors or only logged-in ones), note the assumption in one line rather than silently guessing or stalling to ask — momentum matters more than perfect certainty for a first draft, and the assumption gives the reader something concrete to correct.

### 5. Choose the output format

Default to the markdown output described below, posted directly in chat — do this unless the user asks for something else.

If the user asks for the stories as an **Excel file, spreadsheet, xlsx, or export/download**, produce an `.xlsx` workbook instead (see "Excel output" below) rather than — or in addition to, if they ask for both — the markdown block.

## Output template

```
**US-1**
> As a [user type], I want to [action], so that I can [benefit/gain].

Acceptance Criteria:
- Given ..., when ..., then ...
- ...

**US-2**
> As a [user type], I want to [action], so that I can [benefit/gain].

Acceptance Criteria:
- ...
```

## Example

**Input:** "Users keep abandoning checkout because they can't see a shipping cost estimate before entering their address."

**Output:**

**US-1**
> As a shopper, I want to see an estimated shipping cost before entering my address, so that I can decide whether to complete my purchase.

Acceptance Criteria:
- Given a cart with at least one item, when the shopper views the cart or checkout page, then an estimated shipping cost (or range) is displayed without requiring address entry.
- Given no location data is available, when the estimate is shown, then it is clearly labeled as an estimate (e.g. "estimated," "starting at").
- Given the shopper later enters a full address, when checkout proceeds, then the estimate is replaced with the exact calculated shipping cost.

## Excel output

When the user asks for the stories as a spreadsheet, produce one `.xlsx` workbook with a single sheet named "User Stories" — one row per story, bold frozen header row, wrapped text on the Acceptance Criteria and Assumptions columns:

| Column | Content |
|---|---|
| ID | `US-1`, `US-2`, ... |
| User Type | the persona |
| Action | the "I want to ..." clause |
| Benefit | the "so that I can ..." clause |
| User Story | the full assembled sentence |
| Acceptance Criteria | each bullet on its own line within the cell |
| Assumptions | any noted assumption for that story, blank if none |

Use the `xlsx` skill to build and save the workbook (e.g. `user-stories.xlsx`) rather than writing spreadsheet code by hand, then deliver the file to the user. Still apply steps 1–3 above to derive the story content first — the spreadsheet is just a different rendering of the same stories, not a different generation process.
