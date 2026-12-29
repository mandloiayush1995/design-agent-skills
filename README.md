# AI skills that stop and ask

I'm Ayush, a product designer. I wrote these skills for design work in Claude Code. They do the slow parts, show where every claim came from, and wait for me at the decisions that matter.

## From a PRD to checked screens

`design-pipeline-orchestrator` runs four skills in order.

```mermaid
flowchart LR
  A[PRD, moodboard, design system] --> B[Brief]
  B -->|Your call| C[Screens]
  C --> D[Check]
  D -->|Needs revision| E[Fix]
  E -->|Once| D
  D -->|Ready| F[Done]
```

| Step | Skill | What it does | Where it waits |
| --- | --- | --- | --- |
| 1 | [design-inputs-synthesis](skills/design-inputs-synthesis/SKILL.md) | Turns a PRD, a moodboard and a design system into one brief, with every conflict listed | You settle the conflicts and sign off the brief |
| 2 | [prd-to-hifi-html](skills/prd-to-hifi-html/SKILL.md) | Builds HTML screens from the brief | You approve the plan for each screen before any code |
| 3 | [design-fidelity-check](skills/design-fidelity-check/SKILL.md) | Compares the screens with the PRD, the brief and the moodboard | Runs by itself, and stops if the brief is wrong |
| 4 | [hifi-html-refine](skills/hifi-html-refine/SKILL.md) | Fixes only what was flagged | Runs by itself, then step 3 checks once more |

## Skills for one job

| Skill | What it does | What it needs |
| --- | --- | --- |
| [brd-analyzer](skills/brd-analyzer/SKILL.md) | Pulls goals, requirements, scope, constraints and roles out of a BRD or PRD | A BRD or PRD |
| [assumption-mapper](skills/assumption-mapper/SKILL.md) | Sorts evidence from inference, assumption and unknowns | Files from `brd-analyzer` or a similar skill |
| [consistency-checker](skills/consistency-checker/SKILL.md) | Finds where two documents disagree | Two or more project files |
| [success-criteria-extraction](skills/success-criteria-extraction/SKILL.md) | Turns requirements into a checklist you can test | A `requirements.json` with user flows, personas and business goals |
| [user-story-generator](skills/user-story-generator/SKILL.md) | Turns messy notes into user stories with acceptance criteria | Any notes, tickets, transcripts or PRD |
| [moodboard-analysis](skills/moodboard-analysis/SKILL.md) | Turns images into colours, type and spacing | Moodboard images |
| [wireframe-intent-extraction](skills/wireframe-intent-extraction/SKILL.md) | Turns a PRD, wireframes and moodboard into one build spec, with sources | Any of the three |

## Install

As a plugin, inside Claude Code:

```
/plugin marketplace add mandloiayush1995/design-agent-skills
/plugin install design-agent-skills@ayush-mandloi
```

Or copy the folders into your own skills folder:

```bash
git clone https://github.com/mandloiayush1995/design-agent-skills.git
mkdir -p ~/.claude/skills
cp -R design-agent-skills/skills/* ~/.claude/skills/
```

Then ask for the task in your own words. Claude picks the skill from its description.

## Good to know

Some files mention skills that aren't in this repository:

- `design-fidelity-check` hands accessibility and usability checks to `accessibility-review` and `design-critique`.
- `prd-to-hifi-html` follows craft guidance from `frontend-design`.
- `success-criteria-extraction` was written to follow `prd-brd-intake`, which makes the `requirements.json` it reads.

You can also browse the skills on [my portfolio](https://ayushmandloi.vercel.app/repo).

## License

[MIT](LICENSE)
