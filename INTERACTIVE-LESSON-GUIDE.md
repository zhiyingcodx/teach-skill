# Interactive Lesson Visual & Mathematical Craft Guide

Read this guide before creating or revising any interactive `.html` lesson under `/teach`. Every lesson delivers **3Blue1Brown-style Interactive State Theater**: concrete data transformations on stage first, deep mathematical anatomy second, and structural implementation mastery third.

## 1. Domain-Adaptive State Primitives (Anti-Template Rule)

Inspect the subject's true underlying state transitions first, then build visual primitives that expose those transitions directly. Treat the table below as illustrative inspiration rather than a rigid template—never force one topic's canvas onto an unrelated topic.

| Domain / Topic Class | Native State Primitives to Put on Stage |
| :--- | :--- |
| **Systems, Memory & GPU Kernels** | 1D physical storage strips with byte offsets, offset/stride jump arcs, diff-flashing metadata registers, hardware sector fetch rays |
| **Computer Vision, MVG & Cross-Modal ML** | Inspectable pixel/photo grids (`HWC uint8` -> `CHW float32`), epipolar parallax links (`Δu`), side-by-side sampling-to-token stages, discrete vs continuous modality contrast |
| **Positional, Periodic & Geometric Encodings** | Mechanical/geometric invariants (e.g., multi-density synchronous gears with a shift-invariance lock, phase-rotation dials, 2D axial splits) |
| **Neural Architectures & Routing** | Token tracks, weighted attention routing rays, visibility heatmaps, hub-and-spoke compression topologies, VRAM / complexity budget bars |

Keep **stage prose ultra-lean** (1–2 line action prompts above controls). Let glowing cells, dynamic SVG Bézier wires, register flashes, and live buffers carry the cognitive load. Lock **4–5 consistent semantic accent colors** across Stage 1, Stage 2, and Stage 3 so each symbol keeps the exact same color from visual diagram to equation to code tracer.

---

## 2. Stage 1 · Concrete Data, Storage & State Transformation

Lead with real data entering its container, changing shape/values step-by-step, and leaving visible traces *before* introducing formal derivations. Build Stage 1 around three core interactive levers:

1. **Parameter & Timeline Scrubbers**: Live `<input type="range">` sliders that mutate real input values, geometric parameters (e.g., parallax, scale, patch size, depth), or execution steps in real time.
2. **Sequential Traversal Cursors**: `[◀]` / `[▶]` step buttons and clickable cells/tokens allowing row-by-row, pixel-by-pixel, patch-by-patch, or query-by-query inspection.
3. **Live Intermediate Buffer Watch (`Variable Watch`)**: Display both scalar trackers and visual slot-by-slot intermediate containers (e.g., `dst`, `Q/K/V/S/A`, `patch_buf`, `tokens_full`, `pos_yx`, `reg_global`) filling, concatenating, or reshaping at every step.

When comparing multiple methods or failure modes (such as `.view()` after transpose, `stretch` vs `pad` vs `crop`, or modulo address aliasing), run them on the **same underlying input** so differences jump out visually.

---

## 3. Stage 2 · Four-Layer Deep Mathematical Anatomy

Never present a bare formula accompanied only by a parameter slider. Every core formula in Stage 2 uses all four layers below, color-locked to Stage 1:

1. **Mechanical or Geometric Intuition**: Establish a concrete mental model (e.g., multi-density clockwork gears for RoPE, soft weighted retrieval for Q/K/V, class representatives for Register Attention) explaining why the mechanism exists.
2. **Offline Native `<math>` (MathML) + Symbol-by-Symbol Anatomy Grid**: Render every equation with `<math xmlns="http://www.w3.org/1998/Math/MathML">` and immediately unpack each symbol in a structured grid: **Symbol | Physical Meaning | Tensor Shape | Upstream Source**.
3. **Zero-Skip Step-by-Step Algebraic Derivation Chain**: Walk explicitly through `Step 1 -> Step 2 -> Result` so the learner follows every algebraic or calculus link (e.g., variance expansion proving `1 / sqrt(d_k)`, Pre-LN identity Jacobian `I`, full trig difference proof of `R(mθ)^T R(nθ) = R((n-m)θ)`, `p^4` compression, or `O(S^2 N^2)` VRAM counting). Pair derivations with concrete failure counterexamples showing what breaks when a step is dropped or reordered.
4. **Interactive Invariance / Counterexample Manipulator**: Provide live sliders, shift locks (e.g., `+Shift` proving RoPE dot-product invariance while needles spin), LHS-vs-RHS live numerical verification tables, or toggles disabling a stabilizer (e.g., turning off `QK-Norm`, `÷√d_k`, or `Register` tokens) to observe failure directly.

---

## 4. Stage 3 · Independent Implementation Mastery

Design Stage 3 so the learner internalizes the method's structural skeleton and can reconstruct it from first principles even if minor API syntax is forgotten:

1. **3–4 Step Whiteboard Blueprint**: Distill the algorithm into compact, named state invariants and loops/ops. When studying a real repository, pair with exact file/line source references and clearly distinguish conceptual study versions from project source code.
2. **Code <-> Live Variable & Intermediate Buffer Tracer**: Provide step controls (`[Reset]`, `[Prev]`, `[Next]`) plus a **step progress `<input type="range">` scrubber**. Each step highlights the active code line, displays a one-line plain-language intent banner, flashes changed scalars, and updates visual intermediate buffer strips (`patch_tokens`, `tokens`, `dst_buf`, etc.).
3. **Hands-On Mechanism-Reconstruction Sandbox**: Let the learner write or repair the core indexing formula, shape tuple, mask predicate, or math expression and immediately see their own expression drive a visual trace (slot hits, collisions, aspect boxes, or pass/fail readouts). Every sandbox task enforces two mandatory invariants:
   - **Mandatory Invariant A — Variable Provenance Card**: Directly above the input fields, list every exposed variable, the exact upstream tensor/register/attribute it reads from, and its current concrete value in the test scenario.
   - **Mandatory Invariant B — One-Click Reset**: Always pair `[Run & Visualize]` with `[Reset to Initial Challenge]`, `[Hint]`, and `[Show Reference]`.

---

## 5. Visual Craft, Full Glossary Drawer & Verification Gate

- **First-Appearance Full Glossary Coverage**: Surface every newly introduced concept, symbol, and operator with plain-language intuition and a concrete micro-example (learners skip what they already know; omissions create blind spots). Expose them via clickable inline `.term-chip` pills linked to a collapsible right-hand glossary drawer so the main visual stage stays clean.
- **High-Contrast Dark State Theater**: Prefer dark obsidian/slate surfaces (`#090d16` / `#101726` / `#172136`), crisp monospace (`JetBrains Mono` / `Consolas`) for shapes and code, and high-contrast accessible typography.
- **100% Offline Self-Contained HTML**: Include zero external `<script src="http...">` or `<link href="http...">` tags, zero raw LaTeX delimiters (`$...$`, `\(...\)`, `\[...\]`), and state Chinese explanations directly without contrastive "not X, but rather Y" phrasing.

### Pre-Delivery Verification Gate

Before presenting any new or updated `.html` lesson to the user, run an automated check (and fix any issues first):

1. Extract every inline `<script>` block and pass it through `node --check` (must exit `0`).
2. Audit the HTML source with Python/regex: zero external CDN URLs, zero raw LaTeX delimiters, every static `document.getElementById('...')` exists as `id="..."` in markup, and every `data-term="..."` pill maps to an entry in the glossary data.
3. When Edge or Chrome is available on the machine, run a `--headless --dump-dom` pass to verify dynamic SVGs, watch tables, tracers, and sandboxes populate without runtime errors.
