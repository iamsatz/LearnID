# LearnID: Interaction Design Principles

Personal learning doc covering 10 interaction design principles (Visibility, Feedback, Affordance, Constraint, Mapping, Consistency, Simplicity, Learnability, User Control, Align Reality), each with applied and not-applied examples, plus a 7-screen Airbnb booking flow case study.

## Stack and how to run

- `index.html`: single self-contained page (inline CSS and JS, no external dependencies). Open it in a browser. No build, lint or test step.
- `interaction-design-principles.md`: the same principles and Airbnb flow as plain Markdown (no interactivity). Starts with a `{{TOC}}` placeholder for the Markdown app it is read in.

## Conventions

- No script generates one file from the other. A content change usually belongs in both.
- In `index.html`, clicking a principle card in the Airbnb flow highlights the matching element on the phone mockup.
- Accent colors were chosen for WCAG contrast with white text: `--accent: #E11D48` (4.70:1, AA) and `--accent-strong: #BE123C` (6.27:1) for hover. Keep text on accent at AA or better.
