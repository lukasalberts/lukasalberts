# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **GitHub special profile repository**. The repo name (`lukasalberts/lukasalberts`)
matches the account username, so GitHub renders `README.md` on the owner's public
profile page at https://github.com/lukasalberts.

There is **no application code, build system, dependencies, or test suite** here.
The entire deliverable is a single Markdown file. Treat this as a content/copy
repository, not a software project.

## Repository structure

```
.
├── README.md    # The profile page shown on github.com/lukasalberts
└── CLAUDE.md    # This file
```

That is the complete file layout. Do not scaffold a package (no `package.json`,
`node_modules`, framework config, etc.) unless the user explicitly asks to turn
this into a real project.

## Content conventions

- **Language:** The profile is written in **Swedish**. Keep all edits to `README.md`
  in Swedish and match the existing tone — first person, professional but
  approachable, aimed at prospective clients in Skåne and Sweden.
- **Subject:** Lukas Alberts, a freelance web developer in Malmö. The README covers:
  intro ("Om mig"), tech stack ("Stack"), services ("Tjänster"), selected projects
  ("Utvalda projekt"), service area ("Arbetsområde"), and contact ("Kontakt").
- **Links:** Project entries and contact links point to live external sites
  (e.g. `lukasalberts.se`, client sites). Preserve working URLs; only change them
  when the user provides updated ones.
- **Formatting:** Standard GitHub-Flavored Markdown. Use `##` section headings and
  `**bold**` for stack categories and project names, mirroring what already exists.
- **Accuracy:** Do not invent projects, skills, clients, or contact details. Only
  add information the user supplies.

## Development workflow

Because this is a documentation-only repo, the workflow is simply editing Markdown:

1. Edit `README.md` (or `CLAUDE.md`) directly.
2. Preview rendering mentally as GitHub Markdown — there is no local dev server or
   build step to run, and no linter or tests to execute.
3. Commit with a clear, descriptive message.
4. Push to the current working branch.

### Git conventions

- Commit messages are short and descriptive (existing history: `Initial commit`,
  `Update README.md`).
- Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless the user explicitly asks for one.

## Notes for assistants

- Keep changes minimal and focused; this repo's value is a clean, correct profile.
- When updating the stack, services, or projects, keep the parallel structure and
  Swedish wording consistent with the surrounding entries.
- If asked to "build the site," clarify scope first — the actual portfolio site
  (`lukasalberts.se`, Next.js/React/Tailwind) lives elsewhere, not in this repo.
