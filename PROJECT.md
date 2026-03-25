# Project Context: AI & Agentic Workflows Enablement Programme

## 1. Description
A hands-on training programme that takes non-technical users from zero experience to building their own AI and agentic workflow solutions. All content is delivered as step-by-step labs where learners build real, working outputs — never passive reading or theoretical lectures.

## 2. Mission
Democratise AI. Every lab must be completable by someone with no technical background, no coding experience, and no prior AI knowledge. If a concept cannot be explained to a curious 12-year-old, it is too complex.

## 3. Audience Profile
- **Primary:** Business users, consultants, project managers, operations staff — anyone whose daily work is NOT software engineering.
- **Secondary:** Technical professionals wanting structured AI foundations.
- **Assumed knowledge:** Can use a web browser, create accounts on websites, copy-paste text. Nothing more.
- **Motivation:** Learners want to automate their own work, not become AI researchers.

## 4. Content Format
All training is delivered as **labs** (hands-on tutorials). Each lab follows a strict template defined in `LAB-TEMPLATE.md`. Key rules:
- Every lab produces a tangible output the learner can keep and show others.
- Steps are numbered and explicit — never "configure as appropriate."
- Screenshots or visual markers appear at every decision point.
- Jargon is introduced only when needed, always with a plain-English definition on first use.
- Concepts are taught through building, not through reading.

## 5. Curriculum Structure
The full learning path is defined in `CURRICULUM.md`. It follows a progressive structure:
- **Phase 0 — Foundations:** What AI actually is, prompt engineering, how LLMs work (no code).
- **Phase 1 — Applied AI:** Using AI tools to solve real business problems (no code).
- **Phase 2 — Building Blocks:** Python basics, APIs, data plumbing (guided low code).
- **Phase 3 — Agentic Workflows:** Tool calling, memory, orchestration, human-in-the-loop (structured code).
- **Phase 4 — Production & Evaluation:** Testing, cost management, deployment basics.

## 6. Design Principles
1. **Build-first:** Every concept is learned by building something. Theory follows practice.
2. **Progressive disclosure:** Introduce complexity only when the learner needs it for the next build step.
3. **No magic steps:** If a learner must run a command, explain what it does in one sentence.
4. **Escape hatches:** Every lab includes a "If something went wrong" troubleshooting section.
5. **Celebrate outputs:** Each lab ends with a "What you built" summary showing the learner what they accomplished.
6. **Real-world anchoring:** Every lab opens with a business scenario explaining WHY this skill matters.

## 7. Writing & Style Standards
Full standards are in `STYLE-GUIDE.md`. Summary:
- Write at a reading age of 14 (Flesch-Kincaid).
- Use active voice and direct address ("you will", "click the button").
- Define every technical term on first use with a parenthetical plain-English explanation.
- Use analogies from everyday life (kitchens, libraries, postal services — not other technical domains).
- Prefer British English spelling where the user has not specified otherwise.

## 8. Lab Naming Convention
```
[Phase]-[Module]-[Lab Number]-[Short Title]
Example: P1-M2-L03-Your-First-RAG-Chatbot
```

## 9. Repository Structure (GitHub Target)
```
ai-enablement/
├── README.md                    # Programme overview and getting started
├── PROJECT.md                   # This file
├── CURRICULUM.md                # Full learning path
├── LAB-TEMPLATE.md              # Lab authoring template
├── STYLE-GUIDE.md               # Writing and formatting standards
├── CONTRIBUTING.md              # How to contribute new labs
├── phase-0-foundations/
│   ├── README.md                # Phase overview
│   ├── m01-what-is-ai/
│   │   ├── README.md            # Module overview
│   │   ├── lab-01-meet-your-ai/
│   │   │   ├── README.md        # The lab itself
│   │   │   ├── assets/          # Screenshots, diagrams
│   │   │   └── solutions/       # Completed outputs for reference
│   │   └── lab-02-prompt-craft/
│   └── m02-how-llms-think/
├── phase-1-applied-ai/
├── phase-2-building-blocks/
├── phase-3-agentic-workflows/
├── phase-4-production-eval/
└── resources/
    ├── glossary.md              # Master glossary of all terms
    ├── tool-setup-guides/       # Account creation walkthroughs
    └── cheat-sheets/            # Quick reference cards
```

## 10. Key Constraints
- **No paid tools required in Phase 0 or Phase 1.** Free tiers only.
- **No local installation in Phase 0.** Everything runs in a browser.
- **Python introduced only in Phase 2**, and only via guided notebooks (Google Colab or similar).
- **Every lab is self-contained.** A learner can complete it without having done prior labs in the same module (though the phase sequence should be followed).

## 11. Quality Checklist (Per Lab)
Before any lab is considered complete:
- [ ] A non-technical person can complete it without asking for help.
- [ ] Every screenshot matches the current UI of the tool being used.
- [ ] All links are live and accessible.
- [ ] The "What You Built" section accurately describes the output.
- [ ] The glossary entry exists for every technical term introduced.
- [ ] The estimated completion time is realistic (tested, not guessed).
- [ ] Troubleshooting section covers the 3 most common failure points.

## 12. Reference Documents
- `CURRICULUM.md` — Full module and lab breakdown.
- `LAB-TEMPLATE.md` — Mandatory template for all lab content.
- `STYLE-GUIDE.md` — Writing standards and formatting rules.
- `CONTRIBUTING.md` — How to add or modify labs.
