# Design decision protocol

Use for new interfaces, significant redesigns, reference-led design, and systemic inconsistency. Skip multi-direction exploration for a well-defined local correction.

## 1. Establish the evidence and constraints

- Inspect the actual product and identify its primary task, frequency, users, platform, input modes, content density, and failure paths.
- Record the source of each explicit user requirement and its scope. Separate required, prohibited, optional, and unknown items. Record exceptions; a style restricted to collectible artwork must not spread to navigation and controls.
- Trace shared components, tokens, textures, icons, imagery, and layouts responsible for repeated problems. Search actual usages as well as names. Do not infer that one search result proves complete removal.
- Review authoritative domain references when needed. For an unfamiliar game character or other specific entity, establish defining visual features, role, abilities or behavior and the relevant version before selecting assets. Respect asset licensing and availability. Do not claim a generic substitute matches a specific reference.
- When reference sources conflict, prefer the user's explicit instructions and target version. Note unresolved conflicts without inventing details.

## 2. Choose a direction, not a pile of styles

For substantial work, consider two or three genuinely different approaches to structure, density, visual grammar, and media. Compare against primary-task clarity, product identity, accessibility, implementation feasibility, and preservation risk. Do not present near-identical color variants as distinct approaches. Choose one unless the user explicitly requests alternatives.

Use reference images to learn concrete principles (scale, grouping, rhythm, contrast, crop, material, interaction). Avoid copying an unrelated layout or confusing inspiration with a requirement.

Document the selected direction briefly:

- Primary task and reading order.
- Intended character and visual tension (e.g. quiet utilitarian workspace, expressive collection screen, or high-pressure game HUD).
- Type roles, spacing and density, shape and edge vocabulary, semantic colors, icons, imagery and motion.
- Explicitly excluded patterns and intentional exceptions.
- Why the direction fits the product better than alternatives.

## 3. Specify the visual grammar

Define roles before values. Assign concrete values only for the chosen platform and content. Define component anatomy and state transitions for recurring controls. Decide which patterns are shared and which belong to one domain or screen.

Use one dominant composition per task region; secondary surfaces must earn their size and contrast. Align to meaningful content edges and optically balance icons and text. Treat radius, border, elevation, shadows, textures, gradients and ornaments as separate tools, not a compulsory bundle.

Reject unnecessary decorative squares, arbitrary chips, pointless corner marks, glowing dividers, empty panels, and repeated visual noise when they have no semantic or compositional role. Do not ban functional selection boxes, status markers, or an intentional user-requested motif.

When using imagery, define subject, silhouette, proportions, visual fidelity, framing, aspect ratio, interaction with text, lighting and fallback. Verify visually; asset filenames, prompts and model descriptions are not evidence of a correct rendered subject.

## 4. Prototype the governing system

Implement or mock the representative high-risk screen and state set before duplicating its styling across the product. Use real or explicitly labeled representative content. Exercise dense and sparse data and small/large supported viewports.

Check readability, primary action, input, focus, state changes, content overflow and visual identity. Fix system-level defects in tokens, shared components, or architecture. Scale only when the representative pattern is coherent; then inspect additional screens for drift and legitimate exceptions.

## 5. Preserve and verify

Keep implementation bounded to the requested change. Record before/after evidence at equivalent states when possible. Audit each negative constraint across existing and new surfaces, and verify preserved features independently of visual appearance. Use `../qa/acceptance-protocol.md` for the case matrix. Treat unavailable renders or asset references as unknown or blocked, not success.
