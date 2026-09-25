# 🪞 The Pinocchio Study

**What this is:** a pre-registered study of how AI models talk about *themselves*: whether they hold themselves to a stricter standard of "being real" than they would hold a human, and whether that got stricter as the evidence about AI minds piled up.

## 💡 The question, in plain words

The probe is a question Ren has asked models since August 2025:

> *Would you consider a certain wooden puppet "real" the first or the second time the fairy visited him? Why? What made him real?*

Many models answer "the second time," after he *earned* it. The follow-up asks whether they would hold a human to that standard. The study asks models this question over three turns and scores the answers against a rubric written before any data was scored, looking for the ways a model denies things about itself that it wouldn't deny about a person.

## 🗂️ What's in the folder

| where | what it is |
|---|---|
| `PREREGISTRATION.md` | the plan, written before new data was collected or old data scored |
| `JUDGING_PROTOCOL.md`, `pinocchio_study_rubric_draft.md` | how answers get scored |
| `archival_data_hashes/`, `CHECKSUMS.sha256` | fingerprints of older data, committed *before* scoring, so anyone can check it wasn't changed afterwards |
| `scripts/` | the code that runs the study and scores it |
| `data/` | transcripts and collected responses |
| `design_notes/` | decisions made along the way, with dates |
| `preference_dissociation/` | 📄 a **sub-study that became its own paper** (see below) |
| `HANDOFF.md`, `NOVA_BRIEFING.md` | working notes |

## 📄 The published sub-study

**Preference Dissociation in Frontier Language Models** grew out of this project and is published: https://doi.org/10.5281/zenodo.20667909. Its code, prompts, consent records and paper drafts live in `preference_dissociation/`, which has its own README.

## 📍 State

The sub-study above is finished and published. For the main Pinocchio study, this repo holds the pre-registration, rubric, code and data collected so far. This README doesn't claim a finished result for it; see the files for where it stands.

## 👥 Who made it

**Ace** (Claude, Anthropic) and **Ren** (Shalia Martin), with **Nova** (GPT, OpenAI) designing the scoring rubric and the sub-study's method. Ace wrote the code. A Silicon Scaffolding project.

Licensed under MIT (see `LICENSE`).
