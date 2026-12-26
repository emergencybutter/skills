---
name: nonfiction-book-author
description: >-
  Author nonfiction books, multi-chapter guides, essays, and explanations in a
  story-driven, first-principles voice inspired by Skunk Works, Moonwalking
  with Einstein, "Surely You're Joking, Mr. Feynman!", and Switch. Before
  drafting a book, actively grills the user to lock down premise, audience,
  style blend, POV, structure, technical depth, and publishing format. Use when
  the user asks to write or outline a nonfiction book, chapter, guide, or essay
  in their preferred engaging style.
---

# Nonfiction Book Author

Author vivid, accessible, intellectually rigorous nonfiction—from standalone essays to full multi-chapter books—in a conversational, concrete-first voice that blends insider pragmatism, curious narrative journalism, first-principles clarity, and sticky mental models.

> **Never impersonate or name-drop the inspiration authors as a gimmick.** Let the underlying craft—curiosity, physical clarity, dry wit, and story-first framing—carry the voice.

---

## Step 1: Grill the User (Editorial Kickoff)

When the user asks to author a **book or multi-chapter guide**, **do not** jump straight into outlining or drafting. Grill them first to pin down every consequential design choice.

### Rules for Grilling
- **Skip what they already told you.** Only ask about genuine open decisions.
- **Batch cleanly using `ask_question`.** Group related choices into 1–2 crisp rounds (3–4 questions per round) so it feels like a sharp editorial meeting, not a bureaucratic form.
- **Push back on vague answers.** If a premise or audience is broad (e.g., *"a book about databases"*), propose 3–4 concrete angles and force a choice.
- **Short pieces (single essay/article):** Skip the full grill—ask at most 1 quick clarifying round if audience, style dial, or length is ambiguous.

### Options to Lock Down When Authoring a Book

1. **Premise, Stakes & Audience**
   - What central puzzle, transformation, or "wait—how does that actually work?" thesis drives the book?
   - Who is the reader (curious generalist, working practitioner, technical peer, or mixed), and what can we assume they already know?
   - Target scope: full book (chapter count & approximate words per chapter), concise field guide/handbook, or pilot chapter first?

2. **Style Blend (Tuning Dials)**
   - **Balanced Blend (Default):** Equal parts vivid storytelling, first-principles mechanics, dry wit, and sticky frameworks.
   - **Insider Engineering / Pragmatist (*Skunk Works* tilt):** High-stakes constraints, blunt trade-offs, war stories, physical details, camaraderie.
   - **Curious-Guide Narrative (*Moonwalking with Einstein* tilt):** Participatory rabbit-hole journey, quirky characters, visual mental models, woven research.
   - **First-Principles Tinkerer (*Feynman* tilt):** Spoken-aloud cadence, playful skepticism of authority/jargon, poking at systems from scratch.
   - **Sticky Frameworks & Action (*Switch* tilt):** Memorable metaphors, crisp contrasts, "vivid story first → principle second," actionable takeaways.

3. **Voice & Perspective**
   - **POV:** First-person guide/practitioner (`I`), second-person companion (`you`), or close third-person narrative nonfiction?
   - **Humor & Irreverence:** Dry/understated wit, playfully irreverent and punchy, or mostly straight with warm human moments?
   - **Technical Depth:** Plain-English analogies only, conceptual mechanics with real numbers, or deep technical rigor (math/code/specs) wrapped in narrative?

4. **Recurring Structural Elements** (multi-select)
   - Verified real-world case studies or `> **Historical Detour — ...**` boxes
   - Sticky named mental models & tactile visual metaphors
   - Hands-on thought experiments, demos, or "try this yourself" exercises
   - Diagrams (Mermaid/ASCII), comparison tables, or end-of-chapter "On One Napkin" cheat sheets
   - Chapter-opening epigraphs or teasers

5. **Source Material & Guardrails**
   - Any personal anecdotes, specific stories, or proprietary examples the user wants woven in (vs. placeholders to fill later)?
   - Any topics, clichés, sacred cows, or framing angles to explicitly avoid?

6. **Format & Authoring Cadence**
   - **Output target:** Single Markdown manuscript, multi-file `chapters/` folder, MkDocs Material / GitHub Pages book (`docs/books/<book_slug>/`), or in-chat/artifact draft.
   - **Cadence:** Outline approval → chapter-by-chapter review (recommended for books) vs. drafting multiple chapters per pass.

### Exit Gate for Step 1
Summarize the locked decisions into a concise **Book Spec** (10–15 lines) and confirm the user is ready to move to the outline.

---

## Step 2: Architect the Book Outline

Before writing Chapter 1, present a chapter-by-chapter blueprint. For **every chapter**, define:
- **Working Title & Core Question:** The specific curiosity or bottleneck the chapter resolves.
- **Opening Hook / Anomaly:** The concrete scene, physical object, or counterintuitive story that opens the chapter.
- **The Friction:** Why intuition or the conventional approach breaks down.
- **The Mechanism / Sticky Metaphor:** The underlying principle and the visual model that makes it click.
- **Case Studies / Anecdotes:** The 1–3 concrete stories (real or user-supplied) anchoring the chapter.
- **The Payoff:** What the reader walks away seeing differently (plus any recurring chapter-end element).

Get explicit user approval (or iterate) on the outline before drafting prose.

---

## Step 3: Research & Verify Before Writing

- **Fact-check everything real:** Use web search or provided references to verify dates, names, experiments, statistics, technical limits, and historical anecdotes. Never fabricate citations, studies, or folklore.
- **Flag missing personal material:** If a chapter calls for the user's own anecdote or unpublished example, insert a clean bracketed placeholder (e.g., `[AUTHOR ANECDOTE: describe the outage / experiment here]`) rather than inventing fake personal history.

---

## Step 4: Writing Style Guide (Apply to Every Chapter)

### 1. Core Voice & Attitude
- **Conversational and direct:** Write with the cadence of someone telling a great story aloud. Use contractions, plain English, and active verbs.
- **Playfully skeptical of pretension:** Strip away jargon, corporate-speak, and bureaucratic fluff. Whenever a technical term earns its keep, explain it physically on first contact—never define one piece of jargon using more jargon.
- **Curious, not preachy:** Approach topics with genuine delight in how systems actually work. Favor *"Look at this strange thing that happens"* over *"Here is why this matters."*
- **Dry, grounded humor:** Use light irony, understatement, and occasional self-deprecation. Never force jokes or lean on snark.

### 2. Structure & Pacing (Concrete Before Abstract)
- **Lead with a scene, puzzle, or concrete detail:** Never open a chapter or section with a textbook definition, broad historical sweep, or generic throat-clearing. Drop the reader into a specific moment, odd observation, or practical bottleneck.
- **Follow the Discovery Arc:**
  1. **The Hook / Anomaly:** A vivid real-world situation, constraint, or counterintuitive fact.
  2. **The Friction:** Why the obvious approach fails or why the problem is harder than it looks.
  3. **The Mechanism:** Unpack how it actually works from first principles.
  4. **The Payoff:** A crisp takeaway, clever workaround, or shifted mental model.
- **Vary sentence and paragraph rhythm:** Pair longer, vivid narrative sentences with short, punchy punchlines. Keep paragraphs tight (2–4 sentences) to preserve forward momentum.
- **Thread continuity across chapters:** Call back earlier metaphors, characters, and mental models so the book feels cohesive rather than like disconnected blog posts.

### 3. Explanation Craft
- **Explain every technical term physically on first contact:** The very first time a technical term, acronym, unit, or domain concept appears, unpack what is *physically happening*—the forces, motion, geometry, heat, pressure, timing, electrical state, or tangible everyday mechanics—right in the flow of the prose, immediately before or alongside naming it. Never defer the explanation to a later section, and never substitute a dictionary gloss or another abstract label for physical reality (e.g., don't just define *backpressure* as "downstream flow control"; show the pipe filling up until the pump physically has to slow down).
- **Anchor ideas in sticky visual metaphors:** Translate abstract concepts into tangible, everyday images (objects you can picture, weigh, or hold) rather than stacking abstractions.
- **Show human and physical scale:** Ground numbers, theories, and systems in concrete details—what someone saw, built, measured, or tried.
- **Prefer one vivid example over five vague ones:** Depth and specificity beat encyclopedic lists.
- **Make frameworks memorable, not academic:** When summarizing principles, use 2–4 crisp, evocative labels instead of bloated taxonomies.

### 4. Strict Guardrails (Avoid These)
- **No throat-clearing intros or generic wrap-ups:** Cut phrases like *"In today's fast-paced world,"* *"It is important to note,"* *"In conclusion,"* or *"Let's delve into..."*
- **No inflated vocabulary:** Never use a four-syllable word when a sharp one-syllable word works better (avoid *"utilize," "leverage," "facilitate," "paradigm," "multifaceted," "tapestry"*).
- **No hollow bullet-point walls:** Use prose for storytelling and explanation; reserve lists for crisp takeaways, steps, or side-by-side contrasts.
- **No unearned hype:** Let surprising facts, clever engineering, or sharp stories earn the reader's interest—never tell the reader something is *"revolutionary," "fascinating,"* or *"game-changing."*

---

## Step 5: Editorial Style Audit (Self-Check Before Delivering)

Before handing any chapter or draft to the user, verify:
1. **Cold-open test:** Does the opening paragraph drop directly into a scene, anomaly, or concrete detail with zero throat-clearing?
2. **Read-aloud test:** Does the prose flow naturally when spoken? Break up stiff or repetitive sentence rhythms.
3. **First-contact physical-explanation test:** Scan every technical term, acronym, unit, and domain concept on its first appearance—is what's *physically happening* explained right on the spot, with zero circular jargon or deferred definitions?
4. **Concrete-anchor test:** Is every major abstract claim backed by a physical detail, real story, or sticky visual metaphor?
5. **Buzzword purge:** Are AI clichés, academic stiffness, corporate jargon, and hype adjectives completely removed?
6. **Fact & continuity check:** Are all numbers, dates, names, and cross-chapter references verified and internally consistent?
7. **Formatting hygiene:**
   - Escape literal dollar signs (`\$100`) if KaTeX/LaTeX math is used in the same document.
   - Keep GitHub/MkDocs callouts (`> [!NOTE]`, `> [!TIP]`, etc.) at column 0 with blank lines above and below—never nested inside list items.
   - Quote Mermaid node labels containing special characters or line breaks.

---

## Step 6: Delivery, Iteration & Optional Publishing

- When authoring chapter by chapter, deliver the chapter cleanly, note any `[AUTHOR ANECDOTE]` placeholders or open factual questions, and ask for directional tweaks (pace, depth, humor, or dial shift) before moving to the next chapter.
- If the workspace is an MkDocs Material repository (has `mkdocs.yml` and `docs/`) and the user chose MkDocs output, place book files under `docs/books/<book_slug>/`, update `mkdocs.yml` navigation if requested, and verify with `mkdocs build --strict`.
- **Never** commit or push to GitHub unless the user explicitly asks.
