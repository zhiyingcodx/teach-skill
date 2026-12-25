# Interactive Lesson Visual & Mathematical Craft Guide

Read this guide before creating or revising any interactive `.html` lesson under `/teach`. Every lesson delivers **3Blue1Brown-style Interactive State Theater**: concrete data transformations on stage first, deep mathematical anatomy second, and structural implementation mastery third—while keeping the default viewport focused on one learning objective, the primary visual stage, and an active prediction check, with formal derivations and reconstruction sandboxes revealed progressively on demand.

## 1. Domain-Adaptive State Primitives & Presentation Discipline (Anti-Template Rule)

Inspect the subject's true underlying state transitions first, then build visual primitives that expose those transitions directly. Treat the table below as illustrative inspiration rather than a rigid template—never force one topic's canvas onto an unrelated topic.

| Domain / Topic Class | Native State Primitives to Put on Stage |
| :--- | :--- |
| **Systems, Memory & GPU Kernels** | 1D physical storage strips with byte offsets, offset/stride jump arcs, diff-flashing metadata registers, hardware sector fetch rays |
| **Computer Vision, MVG & Cross-Modal ML** | Inspectable pixel/photo grids (`HWC uint8` -> `CHW float32`), epipolar parallax links (`Δu`), side-by-side sampling-to-token stages, discrete vs continuous modality contrast |
| **Positional, Periodic & Geometric Encodings** | Mechanical/geometric invariants (e.g., multi-density synchronous gears with a shift-invariance lock, phase-rotation dials, 2D axial splits) |
| **Neural Architectures & Routing** | Token tracks, weighted attention routing rays, visibility heatmaps, hub-and-spoke compression topologies, VRAM / complexity budget bars |

Keep **stage prose ultra-lean** (1–2 line action prompts above controls). Let glowing cells, dynamic SVG Bézier wires, register flashes, and live buffers carry the cognitive load.

Enforce these cross-stage UI & synchronization invariants:
- **Focused Default Presentation & Progressive Disclosure**: Default each lesson view to a single clear objective, the primary Stage 1 interactive theater, and a Stage 1 active prediction widget. Place full Stage 2 (Four-Layer Mathematical Anatomy) and Stage 3 (Blueprint, Tracer, Reconstruction Sandbox, Transfer Check) inside collapsible `<details>` disclosure containers (collapsed by default in Focus Mode, with a global "Expand All / Focus View" toggle). Never strip out derivations, animations, or math depth.
- **Single-Source-of-Truth Synchronization**: Numerical readouts, tensor dimension tags, live watch buffers, and SVG animations (heatmaps, routing arcs, gears, bars) must compute from the exact same underlying state on every slider/button/cell event.
- **Color + Text/Shape Redundancy**: Lock **4–5 consistent semantic accent colors** across Stage 1, Stage 2, and Stage 3 so each symbol keeps the exact same color from visual diagram to equation to code tracer, and always pair color with explicit text badges/icons (`✓`, `✗`, `⚠`, `★`, `🔒`, `0`/`-∞`), dashed/solid line styles, or geometric markers so color-vision-deficient learners never rely on hue alone.

---

## 2. Stage 1 · Concrete Data, Storage & State Transformation (Default Open)

Lead with real data entering its container, changing shape/values step-by-step, and leaving visible traces *before* introducing formal derivations. Build Stage 1 around four core interactive levers:

1. **Parameter & Timeline Scrubbers**: Live `<input type="range">` sliders that mutate real input values, geometric parameters (e.g., parallax, scale, patch size, depth), or execution steps in real time.
2. **Sequential Traversal Cursors**: `[◀]` / `[▶]` step buttons and clickable + keyboard-navigable cells/tokens allowing row-by-row, pixel-by-pixel, patch-by-patch, or query/key-by-cell inspection (e.g., linked `Q × Kᵀ` heatmaps with active row/col highlight and numerical dot-product readout).
3. **Live Intermediate Buffer Watch (`Variable Watch`)**: Display both scalar trackers and visual slot-by-slot intermediate containers (e.g., `dst`, `Q/K/V/S/A`, `patch_buf`, `tokens_full`, `pos_yx`, `reg_global`) filling, concatenating, or reshaping at every step.
4. **Active Prediction Prompt**: Include a crisp Stage 1 prediction check asking what happens before/when a parameter shifts, returning immediate `aria-live="polite"` diagnostic feedback.

When comparing multiple methods or failure modes (such as `.view()` after transpose, `stretch` vs `pad` vs `crop`, before/after `÷√d_k` scaling, or modulo address aliasing), run them **side-by-side on the exact same underlying input** so differences jump out visually and quantitatively.

---

## 3. Stage 2 · Four-Layer Deep Mathematical Anatomy (Progressive Disclosure)

Never present a bare formula accompanied only by a parameter slider. Wrap Stage 2 in an accessible `<details class="stage-disclosure">` panel (collapsed by default in Focus Mode, intact in full depth) and include all four layers below, color-locked to Stage 1:

1. **Mechanical or Geometric Intuition**: Establish a concrete mental model (e.g., multi-density clockwork gears for RoPE, soft weighted retrieval for Q/K/V, class representatives for Register Attention) explaining why the mechanism exists.
2. **Offline Native `<math>` (MathML) + Symbol-by-Symbol Anatomy Grid**: Render every equation with `<math xmlns="http://www.w3.org/1998/Math/MathML">` and immediately unpack each symbol in a structured grid: **Symbol | Physical Meaning | Tensor Shape | Upstream Source**.
3. **Zero-Skip Step-by-Step Algebraic Derivation Chain**: Walk explicitly through `Step 1 -> Step 2 -> Result` so the learner follows every algebraic or calculus link (e.g., variance expansion proving `1 / sqrt(d_k)`, Pre-LN identity Jacobian `I`, full trig difference proof of `R(mθ)^T R(nθ) = R((n-m)θ)`, `p^4` compression, or `O(S^2 N^2)` VRAM counting). Pair derivations with concrete failure counterexamples showing what breaks when a step is dropped or reordered.
4. **Interactive Invariance / Counterexample Manipulator**: Provide live sliders, shift locks (e.g., `+Shift` proving RoPE dot-product invariance while needles spin), LHS-vs-RHS live numerical verification tables, or toggles disabling a stabilizer (e.g., turning off `QK-Norm`, `÷√d_k`, or `Register` tokens) to observe failure directly.

---

## 4. Stage 3 · Independent Implementation Mastery & Transfer (Progressive Disclosure)

Wrap Stage 3 in an accessible `<details class="stage-disclosure">` panel (collapsed by default in Focus Mode, intact in full depth) so the learner internalizes the method's structural skeleton and can reconstruct it from first principles even if minor API syntax is forgotten:

1. **3–4 Step Whiteboard Blueprint**: Distill the algorithm into compact, named state invariants and loops/ops. When studying a real repository, pair with exact file/line source references and clearly distinguish conceptual study versions from project source code.
2. **Code <-> Live Variable & Intermediate Buffer Tracer**: Provide step controls (`[Reset]`, `[Prev]`, `[Next]`) plus a **step progress `<input type="range">` scrubber**. Each step highlights the active code line, displays a one-line plain-language intent banner, flashes changed scalars, and updates visual intermediate buffer strips (`patch_tokens`, `tokens`, `dst_buf`, etc.).
3. **Hands-On Mechanism-Reconstruction Sandbox**: Let the learner write or repair the core indexing formula, shape tuple, mask predicate, or math expression and immediately see their own expression drive a visual trace (slot hits, collisions, aspect boxes, or pass/fail readouts). Every sandbox task enforces three mandatory invariants:
   - **Mandatory Invariant A — Variable Provenance Card**: Directly above the input fields, list every exposed variable, the exact upstream tensor/register/attribute it reads from, and its current concrete value in the visible test scenario (matching the verifier 1-to-1).
   - **Mandatory Invariant B — One-Click Reset**: Always pair `[Run & Visualize]` with `[Reset to Initial Challenge]`, `[Hint]`, and `[Show Reference]`.
   - **Mandatory Invariant C — Anti-Cheating Multi-Case Verifier**: Never verify only against a single visible constant. Test the visible case + **≥ 3 varied hidden cases** + **≥ 2 boundary/counterexample cases** (e.g., `var=0` with `eps>0`, `d_k=1`, non-square `H≠W`, `S=1`, `R=0`, diagonal `i==j`, element-count conservation) against independent ground-truth computations; **explicitly reject constant/variable-free expressions** that match only the visible number; and emit **error-pinpointing diagnostics** (`k / N` passed, first failing inputs, actual vs. expected, and targeted misconception diagnosis).
4. **Transfer Check & Short-Term Recall**: Follow the sandbox with a **Transfer Challenge** testing an unseen variant or failure counterexample, and include a cross-lesson **Short-Term Recall Checkpoint** in multi-lesson courses (without visible formulas next to the prompt).

---

## 5. Visual Craft, Accessibility, Glossary Drawer & Three-Tier Verification Gate

- **First-Appearance Full Glossary Coverage**: Surface every newly introduced concept, symbol, and operator with plain-language intuition and a concrete micro-example (learners skip what they already know; omissions create blind spots). Expose them via clickable inline `.term-chip` pills linked to a collapsible right-hand glossary drawer (`Escape` closes and restores trigger focus) so the main visual stage stays clean.
- **High-Contrast Dark State Theater, Readability & Keyboard Accessibility**: Prefer high-contrast dark surfaces (`#090d16` / `#101726` / `#172136`), crisp monospace (`JetBrains Mono` / `Consolas`) for shapes and code, body typography ≥ `14px`, code/mono ≥ `12.5px`, SVG text ≥ `11.5px`, and WCAG AA contrast (≥ `4.5:1` for normal text, ≥ `3:1` for UI controls/large text). Every interactive widget—including clickable SVG matrix cells and grids—must support `Tab` navigation, visible `:focus-visible` outlines, `Enter`/`Space` (and Arrow keys for 2D grids), and `aria-live="polite"` feedback regions.
- **100% Offline Self-Contained HTML**: Include zero external `<script src="http...">` or `<link href="http...">` tags, zero raw LaTeX delimiters (`$...$`, `\(...\)`, `\[...\]`), and state Chinese explanations directly without contrastive "not X, but rather Y" phrasing.

### Three-Tier Pre-Delivery Verification Gate

Do not conflate syntax checks or DOM presence with pedagogical effectiveness. Before delivering any new or updated `.html` lesson, execute and record all three tiers:

1. **Tier 1 · Static & Structural Audit**: Extract every inline `<script>` block and pass it through `node --check` (exit `0`). Audit HTML source with Python/Node: zero external CDN URLs, zero raw LaTeX delimiters, zero `不是...而是` contrastive phrasing, every static `document.getElementById('...')` exists in markup, every `data-term="..."` pill maps to an entry in the glossary data, and text/background palette pairs meet contrast targets.
2. **Tier 2 · Real-Browser Interactive, Layout & Adversarial Verification**: Run headless Chrome or Edge (`--headless=new --remote-debugging-port=0`) against the actual file to assert zero `console.error`/`pageerror`, zero horizontal overflow on desktop (`1440px`) and narrow (`768px`) viewports, non-zero SVG/`<math>` bounding boxes, Focus Mode default collapse vs. `<details>` expansion, live synchronization across sliders/buttons/clickable cells, real keyboard events (`Tab`/`Enter`/`Space`/`Arrow`/`Escape`), and **adversarial multi-case testing** of every sandbox (initial fail, constant cheat fail, targeted misconception fail, boundary/malformed fail, canonical pass, algebraically equivalent pass, and reset).
3. **Tier 3 · Honest Pedagogical Effectiveness Boundary**: Explicitly document that Tier 1 and Tier 2 verify technical correctness, visual/numerical sync, accessibility, and anti-cheating gate integrity—**they do not prove actual human comprehension or durable retention**. Real pedagogical effectiveness requires observed learner evidence (predictions, misconception corrections, transfer, and delayed recall captured in `./learning-records/`). Always list both verified checks and remaining unverified items honestly.
