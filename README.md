# Frontend standards skill

An agent skill that audits the front-end code of a React and TypeScript project, and the conventions it checks.
They name no project, so any React project can take them as they are.

These are choices, not universal truths: no semicolons, BEM class names, no comments in the code. Fork the
repository if yours differ.

## Conventions

| Document                                                                    | Scope                                                          |
|:----------------------------------------------------------------------------|:---------------------------------------------------------------|
| [CODE-GUIDELINES.md](docs/CODE-GUIDELINES.md)                               | Whitespace, punctuation and braces, in TypeScript and CSS      |
| [NAMING-CONVENTIONS.md](docs/NAMING-CONVENTIONS.md)                         | Folders, files, CSS variables, BEM classes, TypeScript symbols |
| [UX-WRITING.md](docs/UX-WRITING.md)                                         | Wording of every visible text                                  |
| [REACT-STRUCTURE-APPLICATION.md](docs/react/REACT-STRUCTURE-APPLICATION.md) | Where a file belongs, in an application                        |
| [REACT-STRUCTURE-LIBRARY.md](docs/react/REACT-STRUCTURE-LIBRARY.md)         | Where a file belongs, in a shared package                      |
| [REACT-GOOD-PRACTICES.md](docs/react/REACT-GOOD-PRACTICES.md)               | React, TypeScript, accessibility, data, security and tests     |
| [CSS-DESIGN-TOKENS.md](docs/css/CSS-DESIGN-TOKENS.md)                       | Design tokens, responsive design, shared styles                |
| [COMMIT-CONVENTIONS.md](docs/COMMIT-CONVENTIONS.md)                         | How a commit message is written and what belongs in one commit |

## Skill

| Skill                                                                | What it does                                                                       |
|:---------------------------------------------------------------------|:-----------------------------------------------------------------------------------|
| [frontend-standards-audit](skills/frontend-standards-audit/SKILL.md) | Audits a codebase against these conventions and writes a report ranked by severity |

It runs only when asked, and changes nothing before its findings are approved. It does not check what the product
does: comparing an application with its product documentation is the work of another skill.

## Using them in a project

Install a version of the repository. The version is pinned: the conventions of a project change only when it
moves to another one.

```bash
npm install --save-dev "git+https://github.com/Binkce/frontend-standards-skill.git#v2.0.0"
```

Then name the documents in the `AGENTS.md` or `CLAUDE.md` of the project, for example:

```markdown
Read `node_modules/@binkce/frontend-standards/docs/CODE-GUIDELINES.md` before writing code.
```

What is proper to the project, such as its palette, its breakpoints or the name of its modules, stays in the project.

To run the audit in Claude Code with `/frontend-standards-audit`, link the skill from the root of the project:

```bash
mkdir -p .claude/skills && ln -s ../../node_modules/@binkce/frontend-standards/skills/frontend-standards-audit .claude/skills/frontend-standards-audit
```

A folder limits the audit: `/frontend-standards-audit apps/website`.

## Changing a convention

Change the document, raise `version` in `package.json`, and tag the commit with it (`v2.0.0`). Each project then
installs the new version when it is ready to follow it.

## Licence

[MIT](LICENSE)
