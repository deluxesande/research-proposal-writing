# research-proposal-writing

![Research Proposal Writing: an agent skill to scope, draft, verify, review and build a project proposal PDF](assets/banner.png)

An agent skill for planning, drafting, reviewing and building PDFs for university **project proposals** (build a system, product or service) and, when asked, **research proposals**. It is built around the Chuka University ACSC 483 / COSC 482 project documentation guideline and adapts to any department template.

It works with agents that read `SKILL.md` skills (Claude Code, pi, Codex and similar). It is not an official Chuka University product. A supervisor's or department's template always overrides it.

## What it does

- **Decides the genre first.** Project mode is the default: the system is the subject, with a built-in evaluation. Research mode is used only when you ask for it.
- **Scopes before it drafts.** A one-page brief, a workload check and an alignment table (objective, method, data, measure, output) so nothing is orphaned.
- **Drafts chapters 1 to 7** with the template headings and numbering: Introduction, Literature Review, Methodology, Budget, Time Plan, System Investigation, System Design.
- **Writes objectives with acceptance criteria.** Each objective is an action judged by something observable, and one objective owns the whole build.
- **Reviews like a panel.** A ranked verdict (critical, major, minor), a claim-evidence map, and a per-chapter critique checklist. It checks claims against the real code stack (hosted versus local, tools actually used) and sorts external reviewers' comments into valid, stale and wrong before editing.
- **Verifies sources.** A literature-review routine for checking authors, years, venues, pages and quoted figures, with rules for absence claims, search statements and tool comparisons.
- **Builds clean PDFs.** A tested python-docx and LibreOffice recipe: A4, Times New Roman 12, cover page, tables kept on one page, APA references, and merge notes for combining chapters.
- **Keeps prose plain.** ASCII punctuation, no dashes or filler, no drafting notes in the final text.

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add deluxesande/research-proposal-writing
/plugin install research-proposal-writing@research-proposal-writing
```

### Any agent that loads skills from a folder

Clone it where your agent looks for skills. For example:

```bash
git clone https://github.com/deluxesande/research-proposal-writing.git ~/.agents/skills/research-proposal-writing
```

The repository root has `SKILL.md`, `references/` and `agents/` as symlinks into `skills/research-proposal-writing/`, so it works both as a plugin and as a plain skill folder. On Windows, enable symlinks in Git (`git config --global core.symlinks true`) or copy the `skills/research-proposal-writing/` folder directly.

## Use

Ask in plain language, or invoke it by name:

```
Use $research-proposal-writing to scope my final-year project proposal.
Draft Chapter 2 of my proposal and verify every source.
Review Chapter 1 against the Chuka guideline. Make sure it reads as a project proposal, not a research paper.
Here are an external reviewer's comments on my chapter. How many are valid?
Build Chapter 3 as an A4 PDF next to Chapter 1.
```

The skill loads only the reference files the task needs.

## Layout

```
SKILL.md                      entry point: mode, routing, core rules, output contract
references/
  project-mode.md             default genre rules, workload check, honest framing
  research-mode.md            only when asked
  chuka-guideline.md          template, formatting, APA
  scoping.md                  one-page brief and objective test
  chapter-1-introduction.md   chapter-2-literature-review.md   chapter-3-methodology.md
  chapters-4-5-budget-time.md chapters-6-7.md   chapter-boundaries.md
  review.md                   critique-checklist.md
  prose-style.md              pdf-output.md
agents/openai.yaml            display metadata and icons (skills/research-proposal-writing/assets/icon.*)
.claude-plugin/               plugin and marketplace manifests
assets/                       README banner (banner.svg is the source)
skills/research-proposal-writing/   the real files (root entries are symlinks)
```

## Things to know

- It never invents citations, costs, dates, datasets or approvals. Gaps are marked `[needs citation]`, `[needs evidence]` or `[verify]`.
- If you say "do not edit yet", it reviews and reports only.
- It asks you for decisions that are yours (supervisor name, hosted versus local design, evaluation scale) and does not guess them.
- Generated chapter files stay out of your repo unless you ask for them there.

## Credits

Built from the Chuka University COSC 482 / ACSC 483 project documentation guideline. Writing and review methods are adapted from [`research-paper-writing`](https://github.com/Master-cai/Research-Paper-Writing-Skills) by Master-cai (MIT) and Prof. Peng Sida's open notes.

## Contributing

Issues and pull requests are welcome, especially templates from other departments and universities. Keep reference files short, project-mode first, and free of personal or student data.

## License

MIT. See [LICENSE](LICENSE).
