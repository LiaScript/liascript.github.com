---
title: "LiaScript Skills: Teach Your AI Agent LiaScript"
slug: "liascript-skills-for-ai-agents"
date: 2026-12-08
draft: false
image: "/images/post/liascript-skills-for-ai-agents/banner.png"
tags:
    - AI
    - Authoring
    - Exporter
    - Templates
    - OER
    - GitHub
categories:
    - Feature
    - Tutorial
author: "André Dietrich"
description: "Seven open Agent Skills give Claude Code, Copilot, Cursor, Gemini CLI, Codex and 50+ other agents real LiaScript expertise: writing courses, building templates, exporting to SCORM and PDF, theming, ASCII diagrams, OER metadata and reference checks. Here is what each one does and how to install them."
---

Every large language model knows Markdown.
Very few know LiaScript, and the ones that think they do produce something that *almost* works:
quizzes in the wrong format, animations attached to the wrong block, macros that are called but never defined, export settings that the learning platform quietly ignores.
These are not syntax errors. They are silent pitfalls, and you only learn them by running into them.

That is what [Agent Skills](https://agentskills.io) are for.
A skill is a folder with a `SKILL.md` file, plus reference files, examples and scripts.
The agent reads only a short description most of the time, and loads the full knowledge when the task matches.
In June I showed this in a [speedrun with Claude Code](/blog/speedrun-a-liascript-template-with-claude-code-and-a-skill/), back then with four skills.
Since then, the collection in [LiaScript/skills](https://github.com/LiaScript/skills) has grown to **seven skills** and follows every LiaScript release, currently 2.7.0.

---

### What's in the box

| Skill | Use it for … | Try a prompt like … |
|---|---|---|
| **liascript-syntax** | Writing, reviewing and debugging courses: quizzes and surveys, animations, narration, charts, executable code, math. Includes a list of silent pitfalls, a "Can LiaScript do this?" table and a tested example course. | *"Turn this lecture script into a narrated LiaScript presentation with a quiz after every chapter."* |
| **liascript-templates** | Building macro templates that other courses `import:`: wrapping JavaScript libraries, macros with parameters, async scripts, narrator avatars, collaborative widgets for the classroom. Knows a catalog of about 80 existing templates, so it suggests one before building a new one. | *"Is there already a template for chemical formulas? If not, wrap a library for it."* |
| **liascript-exporter** | Exporting with `liaex`: SCORM 1.2/2004, xAPI, IMS, H5P, PDF and fillable PDF/ePub worksheets, DOCX, web, Android and desktop apps. LMS presets for Moodle, ILIAS, OPAL, OpenOLAT and others, GitHub Actions and GitLab CI, and designed project pages that list many courses with downloads. | *"Set up a GitHub Action that exports every course in this repo as SCORM for Moodle and as PDF."* |
| **liascript-theming** | Restyling a course (colors, fonts, corners, shadows, light and dark mode) from a description, a PowerPoint, an image, a PDF or a website. Seven ready-made designs can be applied by name, such as `chalkboard`, `watercolor` or `manuscript`. | *"Make my course look like our university's PowerPoint template."* |
| **liascript-asciiart** | Drawing diagrams in `ascii` code blocks that LiaScript renders as SVG: flowcharts, architecture, state machines, circuits, timing, UI mockups, even quizzes and math inside a drawing. Comes with a grid checker and preview scripts. | *"Draw the TCP handshake as a sequence diagram in my course."* |
| **oersi-metadata** | Creating or checking the `metadata.yml` that lists your course on [OERSI](https://oersi.org), the search index for Open Educational Resources, with the correct vocabularies and license URLs. | *"Why does my course not show up in OERSI?"* |
| **reference-checker** | Verifying citations, DOIs and BibTeX files against Crossref and OpenAlex: retracted papers, wrong DOIs and references that an AI may have made up. | *"Check the bibliography of chapter 3."* |

You never call a skill by name.
You describe the task, in English, German or any other language, and the agent picks the matching skill on its own.

---

### More than documentation

The skills are not just long explanations.
Most of them ship with tools the agent can run and tested examples it can start from:

- **liascript-theming** extracts colors and fonts from a `.pptx` or an image, builds the CSS, derives a dark mode, checks WCAG contrast and takes screenshots of every slide in the real LiaScript.
- **liascript-asciiart** checks the character grid of a drawing before it is rendered, because one wide emoji shifts everything after it.
- **liascript-exporter** contains complete GitHub Actions and GitLab CI configurations and an example project page with its own design.
- **reference-checker** comes with a lookup script that needs nothing but Python.

The examples and scripts were tested against the real software, and each skill describes only the current LiaScript release.
When something changes in LiaScript, the skills are updated with it, so an `npx skills update` keeps your agent current.

---

### Installation

The skills follow the open Agent Skills format and work with Claude Code, GitHub Copilot, Cursor, Gemini CLI, Codex and [50+ other agents](https://agentskills.io/clients).

#### Option 1: `npx skills` (recommended)

[`npx skills`](https://github.com/vercel-labs/skills) detects which agents you use and puts the skills in the right folders:

```bash
# see what is available
npx skills add LiaScript/skills --list

# install all skills into the current project (interactive)
npx skills add LiaScript/skills

# install only one skill
npx skills add LiaScript/skills --skill liascript-syntax

# install for all your projects
npx skills add LiaScript/skills --global

# install for one specific agent
npx skills add LiaScript/skills -a claude-code
```

Keeping them up to date:

```bash
npx skills list                  # what is installed
npx skills update                # get the newest versions
npx skills remove oersi-metadata # remove one
```

#### Option 2: copy the folders

A skill is just a folder, so you can also copy it by hand:

```bash
git clone https://github.com/LiaScript/skills
cp -r skills/skills/liascript-syntax .claude/skills/
```

| Scope | Claude Code | Copilot, Cursor, Gemini CLI, Codex | Any agent |
|---|---|---|---|
| This project only | `.claude/skills/` | `.agents/skills/` | |
| All projects | `~/.claude/skills/` | `~/.copilot/skills/` (Copilot) | `~/.agents/skills/` |

Once the folder is there, the agent finds the skill automatically.

---

### What this looks like in practice

The speedrun from June showed one small template built in a few minutes:

{{< youtube 278q1Zs-zDw >}}

The largest test so far is a complete tutorial series on the LiveEditor: 43 videos, planned, scripted, recorded and translated with an AI agent that had these skills installed.
The agent knew which quiz types exist, how narration is attached to slides, how a course is exported to SCORM for Moodle, and which pitfalls to show on screen.
I will write about how that series was made in a separate post.

---

### Open, like everything else

The repository is MIT licensed, and every skill itself is released under CC0.
If you find a pitfall that is missing, or your agent still gets something wrong, open an issue or a pull request: every improvement makes every agent that uses the skills a bit better at LiaScript.

{{< button link="https://github.com/LiaScript/skills" label="LiaScript/skills on GitHub" >}}

{{< button link="/blog/speedrun-a-liascript-template-with-claude-code-and-a-skill/" label="Speedrun: a template with Claude Code and a skill" >}}

{{< button link="https://liascript.github.io/LiveEditor/" label="Try the result in the LiveEditor" >}}
