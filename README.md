# lianchi-slide

[中文说明](README.zh-CN.md)

`lianchi-slide` is an Agent Skill for creating maintainable presentations with [Slidev](https://sli.dev/).

It treats a deck as a small web project: Markdown for content, Vue for expressive layouts, and Slidev for previewing, building, exporting, and deploying. The goal is to produce a presentation that is easy to edit, review, version, and iterate with an AI coding agent.

## What It Does

`lianchi-slide` helps an agent turn rough ideas, documents, URLs, or existing Slidev files into structured presentation projects.

It can:

- create a new Slidev deck from a short topic or vague prompt;
- convert Markdown documents or URL content into talk-ready slides;
- revise an existing `slides.md` or Slidev project;
- choose built-in Slidev themes, bundled template packs, or custom styling;
- build HTML by default, and export PDF or PPTX when explicitly requested.

It is especially useful for technical talks, framework and library introductions, engineering reviews, API design walkthroughs, developer-facing product demos, and research-style presentations.

## Why Slidev

PowerPoint files are editable but not always friendly for code-heavy or AI-assisted iteration. Standalone HTML decks can look great, but often become too large and tangled to maintain.

Slidev gives this skill a middle ground: `slides.md` stays readable and versionable, while the web runtime keeps code blocks, diagrams, animations, speaker notes, Vue components, and deployment options available.

In short: Markdown keeps the deck easy to change; the web keeps the visual ceiling high.

## Usage

Ask your agent to use `lianchi-slide` when you want a presentation.

```text
Use lianchi-slide to make a 12-slide technical talk about Vue Vapor Mode.
The audience is frontend engineers. Focus on the mental model, data flow, and tradeoffs.
```

```text
Turn this Markdown document into a Slidev presentation.
Keep it suitable for a 20-minute internal sharing session.
```

```text
Create a presentation from this URL.
Use a professional, research-oriented visual style.
Export HTML by default.
```

```text
Polish the existing slides.md.
Reduce text density, improve the section flow, and add speaker notes where needed.
```

If no output format is specified, the skill defaults to HTML because that preserves Slidev's full presentation experience.

## Workflow

The skill follows a deliberate workflow:

1. Identify the input type: short prompt, Markdown document, URL, or existing Slidev project.
2. Infer the audience, use case, narrative angle, and likely slide count when they are not specified.
3. Plan the deck structure before writing `slides.md`.
4. Keep each slide focused on one main point.
5. Use Slidev-native features for code, diagrams, animation, and speaker notes.
6. Choose a visual path: built-in themes by default, template packs for stronger visual direction, or custom styles when existing options do not fit.
7. Check density, overflow, layout balance, and build readiness before delivery.

## Template Packs

The skill includes 30+ template packs under `assets/template-packs/`.

Each template pack may provide:

- `styles/index.css` for the visual system;
- `layouts/*.vue` for page structures;
- `components/*.vue` for reusable slide elements;
- `sample.slides.md` as a structural reference;
- `manifest.json` describing available layouts and components.

When a template pack is used, the agent copies its assets into the generated Slidev project and keeps `slides.md` focused on content instead of large blocks of CSS or HTML.

## Project Structure

Generated decks usually look like this:

```text
slides-<topic>/
  slides.md
  package.json
  styles/
    index.css
  layouts/
  components/
  snippets/
```

For simple decks using built-in Slidev themes, `styles/`, `layouts/`, and `components/` may not be needed.

## Local Development

A generated Slidev project usually includes scripts like:

```json
{
  "scripts": {
    "dev": "slidev slides.md",
    "build": "slidev build slides.md --out dist",
    "export": "slidev export slides.md"
  }
}
```

Common commands:

```bash
npm run dev
npm run build
npx slidev export slides.md --output slides.pdf
npx slidev export slides.md --format pptx --output slides.pptx
```

Node.js `20.12.0` or newer is recommended.

## Repository Layout

```text
.
├── SKILL.md
├── assets/
│   └── template-packs/
├── references/
├── README.md
└── README.zh-CN.md
```

`SKILL.md` contains the agent instructions. `references/` contains concise Slidev usage notes. `assets/template-packs/` contains reusable visual systems.

## Credits

`lianchi-slide` is built on top of [Slidev](https://sli.dev/), a presentation framework powered by Markdown, Vite, and Vue. Huge thanks to it!

The template-pack idea was inspired in part by the broader ecosystem of web-based presentation templates, including [zarazhangrui/beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates).
