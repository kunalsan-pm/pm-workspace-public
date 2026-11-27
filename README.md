# pm-workspace-public

A product management workspace for Claude: frameworks, templates, workflows and skills that turn Claude (Cowork, Claude Code or Projects) into a PM operating system. Fill in the `@knowledge` files once, and Claude works from your company, product and user context instead of starting from scratch every conversation.

This is the generic version of the workspace I use day to day as a VP of Product. All company-specific content has been removed; every knowledge file is a template.

— Kunal Sanghani ([@kunalsan-pm](https://github.com/kunalsan-pm))

## What's inside

```
.
├── CLAUDE.md                 # How Claude should work with you (role, preferences, rules)
├── GOALS.md                  # Quarterly objectives, weekly focus, north star metric
├── pm-workspace-wizard.skill # Guided setup skill that builds this workspace interactively
├── @knowledge/               # Company, product, persona, competitive and strategy context (templates)
├── @frameworks/              # Prioritization, discovery, strategy, metrics, communication, Socratic questioning
├── @templates/               # PRD, one-pager, discovery brief, experiment, decision log, retro, stakeholder update, CS handoff, enterprise deal support
├── @workflows/               # PRD creation, discovery sprint, prioritization workshop, stakeholder prep, launch checklist, weekly review, retros
├── @skills/                  # PRD writer, meeting prep, competitive intel, Socratic challenger, multi-perspective review, stakeholder translator
├── @tasks/                   # Active work and backlog (with an enterprise request scoring table)
├── @projects/                # One folder per initiative, from _project-template
└── @meetings/                # Notes by meeting type
```

## How to use it

1. **Copy the workspace.** Clone or download this repo into a folder Claude can read (connect it in Claude Cowork, open it in Claude Code, or upload the files to a Claude Project).
2. **Fill in your context.** Start with `CLAUDE.md`, `GOALS.md` and the files in `@knowledge/`. The more specific they are, the better Claude's output.
3. **Work through it.** Ask for a PRD and Claude uses `@templates/prd-template.md`; ask for help prioritizing and it walks you through `@frameworks/prioritization.md`; say "prep me for [meeting]" and it runs `@workflows/stakeholder-prep.md`.
4. **Or let the wizard set it up.** Install `pm-workspace-wizard.skill` in Claude and say "set up my PM workspace". It asks about your role and context and builds the workspace with you.

## Design principles

- **Context once, reuse forever.** Knowledge lives in files, not in chat history.
- **Templates over blank pages.** Every recurring doc has a structure.
- **Frameworks, not dogma.** Claude suggests a framework when you're deciding, then adapts it to the situation.
- **Challenge, don't flatter.** The Socratic Challenger pushes on big decisions before you commit.
- **Protect engineering bandwidth.** Every yes is a no to something else; enterprise requests get scored against strategy, not just deal size.

## License

MIT
