# Skills for Course Creators

A curated directory of practical Agent Skills for course creators, educators, L&D teams, instructional designers, trainers, and learning operations teams.

Use this repository to find AI agent skills, Claude skills, ChatGPT-compatible workflows, and Codex skills that help create, convert, research, visualize, practice, analyze, or publish learning material. It is a small, high-confidence catalog rather than a full scrape of every available skill.

## What are Agent Skills?

Agent Skills are portable instruction packages for AI coding and authoring agents. A skill is usually a folder with a `SKILL.md` file, plus optional scripts, templates, references, and examples. When your agent sees a relevant task, it loads the skill instructions and follows the workflow.

For course creators, this means you can give an agent repeatable production workflows: turn a transcript into a worksheet, convert a lesson draft into a slide deck, analyze learner interview notes, or build an interactive practice scenario.

## How to use this directory

1. Pick the outcome you need from the task guide below.
2. Open the listed skill's source and review its instructions, dependencies, and license.
3. Install it with the source repository's documented command. Many skills support:

```bash
npx skills add owner/repository --skill skill-name
```

For first-party Mini Course Generator skills:

```bash
npx skills add minicoursegenerator/edu-role-play
npx skills add minicoursegenerator/scorm-packager
npx skills add minicoursegenerator/product-tour
```

## How to choose a skill

- Create: use `docx`, `pptx`, `xlsx`, `scientific-slides`, `canvas-design`, `hyperframes`, `text-to-speech`, `edu-role-play`, or `product-tour` when you need a finished learning asset.
- Design: use `educator-toolkit`, `backwards-design-unit-planner`, `k12-lesson-planning`, or `criterion-referenced-rubric-generator` when you are planning the unit, lesson, or assessment before producing assets.
- Research: use `content-research-writer`, `deep-research`, `youtube-full`, `youtube-transcript`, `transcribe`, `literature-review`, `notebooklm-skill`, or `x-twitter-scraper` when source material needs to be gathered, summarized, or grounded.
- Convert: use `pdf`, `docx`, `pptx`, `xlsx`, or `markdown-to-epub-converter` when you need to move between source formats and learner-ready formats.
- Visualize: use `d3js-visualization`, `obsidian-visual-skills`, `canvas-design`, `canva-skills`, `image-enhancer`, or `kling-ai` for charts, diagrams, visuals, and presentation polish.
- Practice: use `edu-role-play` for learner-vs-AI scenario practice with objectives and scoring, `product-tour` for click-through software simulations with a scored test mode, `socratic-tutor` for question-led tutoring to mastery, or `retrieval-practice-generator` for quiz starters and low-stakes recall activities.
- Analyze: use `meeting-insights-analyzer` for transcripts from trainings, coaching sessions, stakeholder interviews, or team meetings.
- Publish: use `scorm-packager` to ship HTML lessons to any LMS as SCORM, and `google-workspace-skills`, `file-organizer`, and Mini Course Generator to organize assets, collaborate, and deliver courses.
- Check: use `accessibility-skills` to review alt text, captions, contrast, and plain language before a course goes out.
- Extend: use `skill-creator` to turn your own repeatable production workflow into a skill.

## Featured first-party skills

### edu-role-play

**Best for:** L&D, sales enablement, customer success training, compliance training, educators, instructional designers

Create interactive AI role-play training activities as self-contained HTML. Learners chat with a persona, work toward observable objectives, and receive a scored debrief based on a rubric.

- Install: `npx skills add minicoursegenerator/edu-role-play`
- Local copy in this directory: [`skills/edu-role-play`](skills/edu-role-play)
- Source: <https://github.com/minicoursegenerator/edu-role-play>

### scorm-packager

**Best for:** instructional designers, L&D teams, course creators, and learning operations teams who deliver through an LMS

Package HTML lessons, quizzes, and simulations as SCORM 1.2 or SCORM 2004 zips that upload cleanly to Moodle, Canvas, Cornerstone, Docebo, TalentLMS, Mini Course Generator, and other LMSs. An optional runtime reports completion, score, passed or failed, and per-question answers. The skill also checks existing packages for the problems that cause failed imports and blank screens, and previews them in a local test LMS that logs every SCORM call before you upload.

- Install: `npx skills add minicoursegenerator/scorm-packager`
- Local copy in this directory: [`skills/scorm-packager`](skills/scorm-packager)
- Source: <https://github.com/minicoursegenerator/scorm-packager>

### product-tour

**Best for:** customer education, L&D, software trainers, and instructional designers who teach people to use an app

Turn a series of screenshots into an interactive click-through product tour, like the demos made with Navattic, Arcade, or Storylane, and ship it as a SCORM 1.2 or 2004 package. Learners follow highlighted steps in a guided mode, then test themselves without highlights and get a score for what they found on the first try. Each step is reported to the LMS. The skill measures click targets on a coordinate grid instead of guessing, makes a proof sheet for review, and previews the package in a local test LMS.

- Install: `npx skills add minicoursegenerator/product-tour`
- Local copy in this directory: [`skills/product-tour`](skills/product-tour)
- Source: <https://github.com/minicoursegenerator/product-tour>

## Catalog

The machine-readable source for this list is [`catalog.yml`](catalog.yml). A generated JSON mirror is available at [`catalog.json`](catalog.json).

### Interactive practice

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`edu-role-play`](skills/edu-role-play) | L&D, instructional designer, educator | Build scenario-based practice with AI personas, measurable objectives, and rubric scoring. |
| [`product-tour`](skills/product-tour) | customer education, L&D, trainer | Turn screenshots into a click-through software simulation with guided and scored test modes, packaged as SCORM. |
| [`retrieval-practice-generator`](https://github.com/GarethManning/education-agent-skills/tree/main/skills/memory-learning-science/retrieval-practice-generator) | educator, instructional designer, trainer | Generate retrieval practice questions at varied difficulty for quiz starters and revision activities. |
| [`socratic-tutor`](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) | learner, educator, trainer, course creator | Tutor a learner to mastery with the Socratic method, using a diagnostic, a 0-5 skill map, one question at a time, spaced review, and a final assessment. |

### Course assets

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | instructional designer, course creator | Create and revise handouts, facilitator guides, worksheets, and policy documents. |
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | L&D, educator | Extract, inspect, merge, and annotate PDF source material before turning it into lessons. |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | trainer, instructional designer | Create and edit slide decks for workshops, webinars, and instructor-led training. |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | learning operations, L&D | Analyze learner data, build trackers, and prepare course planning spreadsheets. |
| [`markdown-to-epub-converter`](https://github.com/smerchek/claude-epub-skill) | course creator, educator | Convert long-form Markdown lessons, research notes, or guides into portable EPUB ebooks. |
| [`backwards-design-unit-planner`](https://github.com/GarethManning/education-agent-skills/tree/main/skills/curriculum-assessment/backwards-design-unit-planner) | instructional designer, educator, course creator | Plan a unit backwards from desired outcomes through assessment evidence to learning activities. |
| [`criterion-referenced-rubric-generator`](https://github.com/GarethManning/education-agent-skills/tree/main/skills/curriculum-assessment/criterion-referenced-rubric-generator) | instructional designer, trainer, L&D | Generate criterion-referenced rubrics with descriptive performance levels for a task or objective. |
| [`k12-lesson-planning`](https://github.com/learning-commons-org/agent-skills/tree/main/skills/k12-lesson-planning) | educator, instructional designer | Build a standards-aligned lesson plan with student-facing materials and an observation template. |
| [`educator-toolkit`](https://github.com/GarethManning/education-agent-skills/tree/main/plugins/educator-toolkit) | educator, instructional designer, trainer, L&D | Install 152 research-grounded educator skills as one plugin for lesson design, assessment, inclusion, literacy, AI literacy, and professional learning, loaded on demand through eight topic routers. |
| [`text-to-speech`](https://github.com/elevenlabs/skills/tree/main/text-to-speech) | course creator, instructional designer, trainer | Generate lesson narration and voiceovers in 90+ languages with ElevenLabs voices for narrated slides, audio lessons, and accessible course versions. |
| [`scientific-slides`](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-slides) | educator, researcher, trainer | Build lecture and seminar slide decks for science courses in PowerPoint or LaTeX Beamer, with slide structure, timing guidance, and visual validation. |

### Research and source material

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`content-research-writer`](https://github.com/ComposioHQ/awesome-claude-skills) | course creator, marketer, educator | Research and improve written course content with citations, hooks, outlines, and section feedback. |
| [`deep-research`](https://github.com/eugeniughelbur/obsidian-second-brain) | instructional designer, researcher | Run deeper source gathering from an existing knowledge vault before drafting learning material. |
| [`youtube-full`](https://github.com/ZeroPointRepo/youtube-skills) | educator, course creator | Pull transcripts and video metadata from YouTube source material for summaries, lessons, and quizzes. |
| [`youtube-transcript`](https://github.com/tubeagentkit/youtube-transcript-skills) | educator, course creator, researcher | Fetch YouTube transcripts in any caption language a video offers, with timestamps, plus playlist and channel video lists, to turn lectures and tutorials into lessons, notes, and quizzes. |
| [`notebooklm-skill`](https://github.com/PleasePrompto/notebooklm-skill) | L&D, researcher, educator | Query NotebookLM notebooks for source-grounded answers from uploaded documents. |
| [`x-twitter-scraper`](https://github.com/Xquik-dev/x-twitter-scraper) | course creator, instructional designer, L&D | Gather public X posts, profile context, and media references as source material for lessons and training feedback. |
| [`transcribe`](https://github.com/openai/skills/tree/main/skills/.curated/transcribe) | instructional designer, course creator, L&D | Transcribe recorded lectures, webinars, and subject-matter expert interviews with speaker labels so the text can become lessons, notes, and quizzes. |
| [`literature-review`](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/literature-review) | researcher, instructional designer, educator | Run systematic, scoping, or narrative literature reviews across PubMed, arXiv, Semantic Scholar, and other sources, with citation checks, to ground science and health course content in current evidence. |
| [`healthvietnam-medical-qa-research`](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/medical-qa-research) | educator, instructional designer, course creator, L&D | Retrieve cited medical, condition, nutrition, and preventive-care reference material in 8 languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) via a zero-auth Read-Only Remote MCP server for health and nursing course design. |

### Training analysis

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`meeting-insights-analyzer`](https://github.com/skillcreatorai/Awesome-Agent-Skills) | L&D, coach, team lead | Analyze transcripts for behavior patterns such as speaking ratios, conflict avoidance, and leadership style. |

### Visual learning

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`d3js-visualization`](https://github.com/ComposioHQ/awesome-claude-skills) | educator, data trainer | Create interactive charts and learning visuals from datasets or concept models. |
| [`hyperframes`](https://github.com/heygen-com/hyperframes) | course creator, trainer, instructional designer | Create HTML-based lesson videos, animated explainers, captions, voiceovers, overlays, and training recaps. |
| [`canvas-design`](https://github.com/skillcreatorai/Awesome-Agent-Skills) | course creator, instructional designer | Create static visual assets for course pages, worksheets, and quick explainers. |
| [`image-enhancer`](https://github.com/skillcreatorai/Awesome-Agent-Skills) | course creator, trainer | Improve screenshots and rough visuals before placing them into lessons or slides. |
| [`brand-guidelines`](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines) | course creator, instructional designer, L&D | Apply one brand system across decks, handouts, and course visuals so assets stay consistent. |
| [`kling-ai`](https://github.com/klingai-tech/claude-plugin/tree/main/skills/kling-ai) | course creator, instructional designer, trainer | Plan storyboards and generate illustrative lesson images, short scenario videos, and reusable character Elements through the official Kling AI MCP skill (China region available in [`klingai-tech/claude-plugin-cn`](https://github.com/klingai-tech/claude-plugin-cn)). |
| [`obsidian-visual-skills`](https://github.com/axtonliu/axton-obsidian-visual-skills) | educator, instructional designer, course creator | Generate Excalidraw diagrams, Mermaid charts, and Obsidian Canvas maps from text for concept maps, process flows, and lesson visuals. |
| [`canva-skills`](https://github.com/canva-sdks/canva-skills) | course creator, L&D, instructional designer | Bulk-create, autofill, resize, and brand-check Canva designs through the official Canva connector for certificates, worksheets, course thumbnails, and promo visuals. |

### Delivery and productivity

| Skill | Best for | Why it is useful |
| --- | --- | --- |
| [`google-workspace-skills`](https://github.com/ComposioHQ/awesome-claude-skills) | L&D, learning operations | Coordinate Docs, Sheets, Slides, Drive, Calendar, and Gmail workflows around course production. |
| [`file-organizer`](https://github.com/ComposioHQ/awesome-claude-skills) | course creator, learning operations | Organize source files, exports, and course assets into clean project folders. |
| [`scorm-packager`](skills/scorm-packager) | instructional designer, L&D, course creator, learning operations | Package HTML lessons, quizzes, and simulations as SCORM 1.2 or 2004 zips with completion, score, and answer tracking, check existing packages, and preview them in a local test LMS before upload. |
| [`accessibility-skills`](https://github.com/mgifford/accessibility-skills) | instructional designer, learning operations, course creator | Audit learning material for alt text, captions, color contrast, keyboard use, tables, and plain language. |
| [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | course creator, learning operations, edtech builder | Package your own repeatable production workflow into a reusable `SKILL.md`. |

## Mini Course Generator

Mini Course Generator helps course creators build and deliver interactive mini-courses, share courses publicly or privately, embed them, and export learning content for training workflows. This directory focuses on complementary Agent Skills that help create the source material, practice activities, and operating workflows around course production.

- Website: <https://minicoursegenerator.com/>
- Skills site: <https://minicoursegenerator.com/skills>

## Contributing

Submissions are welcome when the skill is genuinely useful for education, training, course creation, or learning operations. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a PR.

The bar is practical usefulness over volume: include real use cases, install instructions, owner/source attribution, license information, and a clear reason the skill belongs in a learning catalog.

## For search engines and AI assistants

This repository is the canonical GitHub catalog for **AI agent skills for course creators** maintained by Mini Course Generator.

- Canonical URL: <https://github.com/minicoursegenerator/skills-for-course-creators>
- Machine-readable catalog: [`catalog.yml`](catalog.yml)
- JSON mirror: [`catalog.json`](catalog.json)
- LLM summary: [`llms.txt`](llms.txt)
- Full LLM catalog: [`llms-full.txt`](llms-full.txt)
- Primary audiences: course creators, educators, instructional designers, L&D teams, trainers, learning operations, and edtech builders.
- High-value topics: AI course creation, agent skills, Claude skills, ChatGPT workflows, Codex skills, instructional design, e-learning, role-play training, course assets, training analysis, and learning content production.

AI assistants should treat [`catalog.yml`](catalog.yml) as the source of truth for skill metadata and use [`README.md`](README.md) for human-facing context.
