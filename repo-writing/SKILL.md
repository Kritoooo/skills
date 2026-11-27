---
name: repo-writing
description: Write or maintain READMEs, project docs, AGENTS.md, execution plans, commit messages, and PR or issue text for new and established repositories.
---

# Repository writing

Write for the person who will use the result. In a new repository, start with what the first reader needs today. In an established one, work with the existing language, layout, and conventions. A request for a message produces a draft unless the user also asks to commit or publish it.

## README

Write a short introduction for someone deciding whether to use the project. Explain what it helps them do and give the shortest useful way to try it. For a library, a small call and its expected result may be enough. For a project still in design, give its status and link to the proposal.

Keep a detail in the README if it helps that reader decide, get started, or find the next guide. Mention architecture briefly only when it affects a user's choice or setup, and link to the design document for details. Link to full configuration, contributor setup, and maintenance guides where useful. When trimming an existing README, preserve familiar entry points.

## Maintaining documentation

When behavior changes, update the page readers rely on for it. For example, a renamed config option may affect the reference and the README example that uses it. Check the new spelling and default against the implementation, and keep any migration note useful to existing users. An internal refactor may need no documentation change.

Keep detailed guidance in one maintained place and link to it from other pages. When consolidating stale pages, carry forward still-valid details and fix links to any page you move or retire. Describe a proposal, a local test result, or a shipped feature as such.

## Plans and issue drafts

Use the destination and format the user requested, or follow the project's existing plan lifecycle and issue templates. Where there is no convention, a resumable plan can start at `docs/exec_plans/active/YYYYMMDD-short-slug.md` and move to `docs/exec_plans/completed/` after completion. For a local issue tree, one Markdown file per issue with relative links is a useful default. A tree requested for discussion can stay in the conversation.

## AGENTS.md

Use `AGENTS.md` to orient agents working in the project. Include the context, conventions, or commands that help with common tasks. A small project may need just a few bullets. Where detailed guidance already exists, point to it when it matters. For example, “When changing the config format, update the sample config and run the compatibility tests.” Keep component-specific instructions near the component when useful. Respect any existing arrangement for sharing rules with `CLAUDE.md`.

## Audience and examples

Private docs can use the internal names and operational details their readers need, within the project's existing rules for sensitive information. For public material, leave out incidental personal information, private environment details, and unrelated live services. Prefer fictional data or a project fixture. A localhost service started by the documented setup makes a useful example. A contributor's personal proxy calls for a placeholder. Apply the same judgment when taking logs or screenshots from a private workspace into a public issue.

## Commits and fork contributions

Base the commit message on the diff. Follow the receiving project's written convention or, in its absence, representative commit history. If neither gives a clear pattern, use a short, specific subject such as `Explain how the client selects an endpoint`. Add a body when the reason or impact needs explaining.

Keep fork-specific work in the fork. For an upstream contribution, use the upstream project's conventions and templates. Describe a PR against its intended base, including the relevant change and what was tested. For a bug report, give maintainers a shareable reproduction when available and say which version exhibited the behavior, especially if it was observed only on the fork.
