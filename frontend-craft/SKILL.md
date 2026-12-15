---
name: frontend-craft
description: Design and build new web interfaces, review existing UI and UX, or redesign an existing frontend. Covers visual design, product copy, interaction, and motion.
---

# Frontend Craft

Start with who uses the interface and what they came to do. Use the brief, the current product, and its design system to guide decisions. Ask for clarification when the answer would materially change the work.

## Fit the work to the request

- **For a new interface**, choose a layout and visual direction around the primary task. Build the requested experience with realistic content, working controls, and the states people will encounter.
- **For a review**, follow the task through the current interface or the supplied evidence. Lead with findings in order of user impact. Identify where each problem occurs, what triggers it, what the user experiences, and a concrete correction. Flag behavior that a screenshot or code excerpt leaves uncertain. Keep stylistic suggestions optional.
- **For a redesign**, walk through the existing flow first. Identify where people struggle and which familiar behaviors they rely on. Make changes at the scale requested, then repeat the same task to check the improvement and catch regressions in related actions.

For a review alone, deliver the findings. When fixes are also requested, apply them and verify the affected flow. For implementation work, reuse suitable project components and libraries. Try the result in a browser when available, respect the user's testing constraints, and state any verification limits. When a local preview is part of the handoff, start the dev server on an available port and share its URL, or link the standalone HTML file.

## Read as needed

- For layout, hierarchy, typography, imagery, or responsive composition, use [Visual design](references/visual-design.md).
- For task flow, feedback, recovery, accessibility of state changes, or motion, use [Interaction and motion](references/interaction-and-motion.md).
- For labels, instructions, and state messages, especially when design language leaks into the UI, use [Product copy and examples](references/copy-and-sources.md).
