# Skills

Custom AI agent skills following the `skills/<skill-name>/SKILL.md` convention for [Google Antigravity](https://antigravity.google) and other compatible agent tools.

## Included Skills

| Skill | Description |
| :--- | :--- |
| [`nonfiction-book-author`](skills/nonfiction-book-author/SKILL.md) | Author nonfiction books, multi-chapter guides, essays, and explanations in a story-driven, first-principles voice inspired by *Skunk Works*, *Moonwalking with Einstein*, *"Surely You're Joking, Mr. Feynman!"*, and *Switch*. Actively grills the user on premise, audience, style dials, POV, structure, technical depth, and format before outlining or drafting a book. |
| [`aircraft-docs-author`](skills/aircraft-docs-author/SKILL.md) | Author a paired set of comprehensive flight simulator guides for any aircraft and mod/add-on — a structured Cold & Dark to Shutdown Master Flight Tutorial and a first-principles storytelling physics, engineering, and history guide — with optional MkDocs Material integration. |

## Repository Layout

```text
skills/
├── aircraft-docs-author/
│   └── SKILL.md
└── nonfiction-book-author/
    └── SKILL.md
```

## Usage

### Antigravity (Workspace or Global)
Copy any skill folder from `skills/` into:
- **Workspace-scoped:** `.agents/skills/<skill-name>/SKILL.md`
- **Global (machine-local):** `~/.gemini/config/skills/<skill-name>/SKILL.md`

### Any Other LLM
Each `SKILL.md` is plain Markdown and can be copied directly into custom instructions or a system prompt.
