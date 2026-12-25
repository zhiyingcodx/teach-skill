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

Before authoring or revising any `.html` lesson, read [INTERACTIVE-LESSON-GUIDE.md](./INTERACTIVE-LESSON-GUIDE.md) and follow its three-stage contract and default focus/disclosure presentation rules:

1. **Stage 1 · Concrete Data, Storage & State Transformation (Default Open Focus View)**: Keep the initial visible lesson clean—present one clear learning objective, pick visual state primitives native to the topic's mechanics (never mechanically force one topic's canvas onto another domain), provide parameter/timeline sliders, sequential traversal cursors, a live intermediate buffer watch (`Variable Watch`), and an **Active Prediction** prompt with immediate feedback *before* exposing heavy formal derivations. Keep numerical readouts, tensor dimensions, watch buffers, and animations synchronized from a single live state source.
2. **Stage 2 · Four-Layer Deep Mathematical Anatomy (Progressive Disclosure)**: Preserve full depth inside an accessible collapsible `<details>` disclosure container (collapsed by default in Focus Mode, expandable on demand or via global "Expand All / Focus View" toggle). For every core equation, present (a) mechanical/geometric intuition, (b) native `<math>` MathML paired with a symbol-by-symbol anatomy grid (meaning, shape, upstream source), (c) a zero-skip step-by-step algebraic derivation chain with concrete failure counterexamples, and (d) an interactive invariance or counterexample manipulator locked to Stage 1's color + text/shape encoding.
3. **Stage 3 · Independent Implementation Mastery & Transfer (Progressive Disclosure)**: Preserve full depth inside an accessible collapsible `<details>` container (collapsed by default in Focus Mode). Deliver a compact 3–4 step whiteboard blueprint, a code-to-intermediate-buffer line-by-line tracer (with step slider), a hands-on reconstruction sandbox equipped with a **Variable Provenance Card**, **One-Click Reset**, and an **Anti-Cheating Multi-Case Verifier** (hidden inputs, boundary/counterexample cases, constant-answer rejection, error-pinpointing diagnostics), plus a **Transfer Check** on an unseen scenario or counterexample. Multi-lesson courses also include a **Short-Term Recall Checkpoint** without visible derivations.

Each lesson should link to sibling lessons/reference documents, cite primary high-trust sources, and remind the learner to ask follow-up questions in conversation.

### Presentation, Math & Code Walkthroughs

Apply these defaults across every lesson and reference HTML document unless `NOTES.md` explicitly overrides them:

- **Language & Style**: Teach in Chinese by default while preserving English code identifiers, API names, file paths, and tensor shapes (e.g., `[B, S, 3, H, W]`). State mechanisms, conditions, and findings directly in plain prose without contrastive "not X, but rather Y" phrasing.
- **Focused Default Presentation + Progressive Disclosure**: Open each lesson on one objective, the primary Stage 1 visual stage, and an active prediction prompt; collapse Stage 2 derivations and Stage 3 reconstruction/transfer inside `<details>` panels by default while keeping a one-click "Expand All / Focus View" toggle so zero knowledge, animations, or math depth is removed.
- **Color + Text/Shape Redundancy, Readability & Keyboard Operability**: Never encode state by color alone—pair colors with icons/text badges (`✓`, `✗`, `⚠`, `★`, `🔒`) or stroke/pattern cues. Enforce readable sizes (body ≥ `14px`, mono/code ≥ `12.5px`, SVG labels ≥ `11.5px`), WCAG AA contrast (≥ `4.5:1` body, ≥ `3:1` UI), visible `:focus-visible` outlines, full `Tab`/`Enter`/`Space`/Arrow/Escape keyboard operation, and `aria-live="polite"` feedback regions.
- **Visual Data First → Deep Math Second → Implementation Third**: Show concrete data movement and intermediate container states first, unpack the four-layer math behind those movements second, and map 1-to-1 to code or whiteboard skeleton third. Keep numbers, dimensions, watch buffers, and SVG animations derived from one synchronized state.
- **First-Appearance Full Glossary Coverage**: Surface every newly introduced concept, symbol, or operator with plain-language intuition and a micro-example via a collapsible glossary drawer (closing on `Escape` and restoring focus) and clickable inline `.term-chip` pills (the learner skips familiar terms themselves; omitting new concepts creates blind spots).
- **Offline Native HTML Math & Three-Tier Verification Gate**: Render all equations using native `<math>` (MathML) or styled semantic HTML without external CDN URLs or raw LaTeX delimiters (`$...$`, `\(...\)`, `\[...\]`). Never treat syntax checks or DOM presence as proof of pedagogical effectiveness: pass **Tier 1** (script syntax, zero external URLs/LaTeX, resolved IDs/glossary keys, contrast audit), **Tier 2** (headless real-browser interaction, layout/overflow check, keyboard navigation, and adversarial multi-case sandbox tests including hidden inputs, boundaries, and constant rejection), and explicitly state **Tier 3** boundaries (real human comprehension, misconception repair, and retention require observed learner evidence in `./learning-records/`), reporting all verified checks and remaining unverified items honestly.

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

- **Primary loop — Mechanism-Reconstruction Sandboxes & Code-to-Buffer Tracers**: Have the learner supply or repair core indexing expressions, dimension tuples, masking rules, or mathematical transforms and watch their own logic drive visual buffers, accompanied by a **Variable Provenance Card** (naming where each variable reads from) and a **One-Click Reset** button. Every sandbox verifier must test the visible case, **≥ 3 hidden varied cases**, and **≥ 2 boundary/counterexample cases** against independent ground-truth calculations, **explicitly reject constant/variable-free answers**, and return **error-pinpointing diagnostics** (`k / N` pass count, failing case input, actual vs. expected, and targeted misconception cues).
- **Secondary loop — Active Predictions, Transfer Checks & Short-Term Recall**: Pair Stage 1 with an active prediction prompt before formal derivation, Stage 3 with a transfer check on an unseen variant or counterexample, and multi-lesson courses with a blind **Short-Term Recall Checkpoint** (without visible formulas next to the prompt). Keep multiple-choice options matched in length and vary correct positions so formatting reveals no clues.
- **Real-world practice**: For physical or engineering tasks (e.g., CUDA benchmarking, training runs), pair lessons with concrete execution checklists and prediction-vs-measurement verification.

## Acquiring Wisdom

When a question calls for real-world practitioner wisdom beyond sandbox verification, offer a reasoned answer and point to reputable practitioner communities listed in `RESOURCES.md` (unless the user prefers not to join communities).

## Reference Documents

Maintain concise, printable reference sheets in `./reference/` (architecture evolution tables, dimension/shape conventions, PyTorch/CUDA operator cheatsheets, and consistent glossaries adhered to across lessons).

## `NOTES.md`

Use `NOTES.md` for workspace-specific learner overrides, current curriculum status, and external project doc sync targets (such as `PROJECT_QA_MEMORY.md`).
