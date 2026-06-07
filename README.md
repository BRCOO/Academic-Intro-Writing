# Academic Intro Writing

Academic Intro Writing is a Codex skill for drafting, revising, diagnosing, and outlining academic research paper Introduction sections.

It follows an evidence-driven logic:

```text
background -> existing work -> gap -> paper goal -> concrete challenges -> solution -> contributions
```

The skill is especially useful for CS, data mining, AI, and algorithm papers where the Introduction needs to connect prior work, reviewer-visible gaps, concrete challenges, method design, and contribution claims.

## What It Helps With

- Draft a full Introduction from research notes.
- Revise an existing Introduction to improve argument flow.
- Diagnose weak gaps, unsupported challenges, vague contributions, and overclaims.
- Build reusable paragraph templates for paper writing.
- Keep challenge paragraphs aligned with the proposed solution and contribution bullets.

## Skill Contents

```text
.
+-- SKILL.md
+-- agents/
    +-- openai.yaml
```

- `SKILL.md`: the main skill instructions.
- `agents/openai.yaml`: optional interface metadata for OpenAI/Codex-compatible skill UIs.

## Installation

Clone this repository into your Codex skills directory:

```powershell
git clone git@github.com:BRCOO/Academic-Intro-Writing.git "$env:USERPROFILE\.codex\skills\academic-intro-writing"
```

If you use another skills directory, clone it there and keep the folder name as `academic-intro-writing`.

## Usage

Ask Codex to use the skill explicitly:

```text
Use $academic-intro-writing to draft the Introduction for my paper.
```

You can provide:

- research topic and target task
- representative prior work
- the proposed method or key idea
- concrete challenges, figures, observations, or preliminary results
- experimental claims and exact numbers

If critical details are missing, the skill is designed to use explicit placeholders instead of inventing unsupported claims.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
