---
name: teach
description: Teach the user a new skill or concept, within this workspace.
disable-model-invocation: true
argument-hint: "What would you like to learn about?"
---

The user has asked you to teach them something. This is a stateful request - they intend to learn the topic over multiple sessions.

## Teaching Workspace

Treat the current directory as a teaching workspace. Workspace paths (`./lessons/` and the rest) resolve from the directory `/teach` was run in; only the `*-FORMAT.md` and guide links resolve from this skill's folder. The state of their learning is captured in this directory in several files:

- `MISSION.md`: A document capturing the _reason_ the user is interested in the topic. This should be used to ground all teaching. Use the format in [MISSION-FORMAT.md](./MISSION-FORMAT.md).
- `./reference/*.html`: A directory of reference materials. These are compressed learnings from the lessons - cheat sheets, reference algorithms, syntax, glossaries. They are quick-reference artifacts that print cleanly.
- `RESOURCES.md`: A list of resources explored to ground teaching in primary contextual knowledge. Use the format in [RESOURCES-FORMAT.md](./RESOURCES-FORMAT.md).
- `./learning-records/*.md`: Sequentially numbered learning records (`0001-<dash-case-name>.md`) capturing demonstrated understanding, prior knowledge, misconceptions corrected, and mission shifts to compute the zone of proximal development. Use [LEARNING-RECORD-FORMAT.md](./LEARNING-RECORD-FORMAT.md).
- `./lessons/*.html`: A directory of self-contained interactive HTML lessons, each scoped to a clear unit tied to the mission (`0001-<dash-case-name>.html`, or a unified multi-lesson interactive course file when requested).
- `./assets/*`: Reusable components shared across lessons (or kept strictly self-contained when portability across offline machines is preferred).
- `NOTES.md`: Workspace-specific overrides, learner progress, and project documentation sync targets.

## Philosophy

To learn at a deep level, the user needs three things:

- **Knowledge**, captured from high-quality, high-trust resources
- **Skills**, acquired through hands-on interactive experiences and mechanism reconstruction based on that knowledge
- **Wisdom**, which comes from interacting with real-world problems and practitioner communities

Before `RESOURCES.md` is populated, find high-trust primary resources (official docs, source repositories, papers, textbooks). Ground explanations in verified sources rather than parametric guesses.

### Fluency vs Storage Strength

Split between two types of learning:

- **Fluency strength**: in-the-moment recognition or reading smoothness
- **Storage strength**: durable retention and the ability to reconstruct a method independently

Design lessons that build storage strength through desirable difficulty:

- **Mechanism reconstruction** (rebuilding core formulas, tensor shapes, indexing, or logic in interactive sandboxes)
- **Active prediction & counterexamples** (predicting what breaks when an invariant is violated, then verifying visually)
- **Spacing and interleaving** across sessions

## Lessons

Each lesson is delivered as a self-contained, offline `.html` file in `./lessons/` (and opened in the browser via CLI when possible).

Rather than long prose essays, design every lesson as a **3Blue1Brown-Style Interactive State Theater**: directly expose how inputs enter storage, how variables and intermediate buffers evolve step-by-step, why the underlying mathematics must hold, and how to rebuild the method independently.

Before authoring or revising any `.html` lesson, read [INTERACTIVE-LESSON-GUIDE.md](./INTERACTIVE-LESSON-GUIDE.md) and follow its three-stage contract:

1. **Stage 1 · Concrete Data, Storage & State Transformation**: Pick visual state primitives native to the topic's mechanics (never mechanically force one topic's canvas onto another domain). Provide parameter/timeline sliders, sequential traversal cursors, and a live intermediate buffer watch (`Variable Watch`) *before* introducing heavy formal derivations.
2. **Stage 2 · Four-Layer Deep Mathematical Anatomy**: For every core equation, present (a) mechanical/geometric intuition, (b) native `<math>` MathML paired with a symbol-by-symbol anatomy grid (meaning, shape, upstream source), (c) a zero-skip step-by-step algebraic derivation chain with concrete failure counterexamples, and (d) an interactive invariance or counterexample manipulator locked to Stage 1's color palette.
3. **Stage 3 · Independent Implementation Mastery**: Deliver a compact 3–4 step whiteboard blueprint, a code-to-intermediate-buffer line-by-line tracer (with step slider), and a hands-on reconstruction sandbox equipped with a **Variable Provenance Card** and **One-Click Reset**.

Each lesson should link to sibling lessons/reference documents, cite primary high-trust sources, and remind the learner to ask follow-up questions in conversation.

### Presentation, Math & Code Walkthroughs

Apply these defaults across every lesson and reference HTML document unless `NOTES.md` explicitly overrides them:

- **Language & Style**: Teach in Chinese by default while preserving English code identifiers, API names, file paths, and tensor shapes (e.g., `[B, S, 3, H, W]`). State mechanisms, conditions, and findings directly in plain prose without contrastive "not X, but rather Y" phrasing.
- **Visual Data First → Deep Math Second → Implementation Third**: Show concrete data movement and intermediate container states first, unpack the four-layer math behind those movements second, and map 1-to-1 to code or whiteboard skeleton third.
- **First-Appearance Full Glossary Coverage**: Surface every newly introduced concept, symbol, or operator with plain-language intuition and a micro-example via a collapsible glossary drawer and clickable inline `.term-chip` pills (the learner skips familiar terms themselves; omitting new concepts creates blind spots).
- **Offline Native HTML Math & Pre-Delivery Gate**: Render all equations using native `<math>` (MathML) or styled semantic HTML without external CDN URLs or raw LaTeX delimiters (`$...$`, `\(...\)`, `\[...\]`). Before finalizing any `.html` file, run `node --check` on extracted scripts, verify zero broken DOM IDs / glossary keys / external URLs / raw LaTeX, and run a headless browser DOM check when available.

## Assets

When building a multi-lesson workspace with shared styles or widgets, store reusable pieces in `./assets/` and reuse them consistently unless a standalone single-file `.html` portability requirement applies.

## The Mission

Every lesson traces back to `MISSION.md`. If `MISSION.md` is missing or vague, interview the user on their concrete real-world goal before authoring lessons. Confirm with the user before updating a shifted mission, and capture the shift in `./learning-records/`.

## Zone Of Proximal Development

Keep each lesson challenging just enough:
- Read `./learning-records/` to establish current mastery and prior misconceptions.
- Select the next concept from `MISSION.md` (or the user's explicit request) that builds directly on verified understanding.

## Knowledge

Keep knowledge explanations tight on the visual stage so working memory stays focused on live data flow, relying on the collapsible glossary drawer and primary-source citations in `RESOURCES.md` for breadth and trustworthiness.

## Skills

Build durable retrieval strength through tight, immediate feedback loops:

- **Primary loop — Mechanism-Reconstruction Sandboxes & Code-to-Buffer Tracers**: Have the learner supply or repair core indexing expressions, dimension tuples, masking rules, or mathematical transforms and watch their own logic drive visual buffers, accompanied by a **Variable Provenance Card** (naming where each variable reads from) and a **One-Click Reset** button.
- **Secondary loop — Optional Multiple-Choice Checks**: When including multiple-choice checks, keep options matched in length and vary correct positions so formatting reveals no clues.
- **Real-world practice**: For physical or engineering tasks (e.g., CUDA benchmarking, training runs), pair lessons with concrete execution checklists and prediction-vs-measurement verification.

## Acquiring Wisdom

When a question calls for real-world practitioner wisdom beyond sandbox verification, offer a reasoned answer and point to reputable practitioner communities listed in `RESOURCES.md` (unless the user prefers not to join communities).

## Reference Documents

Maintain concise, printable reference sheets in `./reference/` (architecture evolution tables, dimension/shape conventions, PyTorch/CUDA operator cheatsheets, and consistent glossaries adhered to across lessons).

## `NOTES.md`

Use `NOTES.md` for workspace-specific learner overrides, current curriculum status, and external project doc sync targets (such as `PROJECT_QA_MEMORY.md`).
