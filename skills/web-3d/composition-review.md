# 3D composition review

Settle composition with the cheapest visual that answers the question. Spend render time only after the person approves the arrangement. Repeated full renders and image reviews cost tokens and GPU time and rarely improve the decision.

## Order of previews

1. **Workbench screenshot from the hero camera.** Flat material color, studio light, cavity and shadows. It takes about 40 seconds and shows massing, framing and what the camera can see.
2. **Top-down orthographic plan.** One flat color per plant species or asset, a legend with counts, a scale bar and the camera frustum drawn on. It exposes spacing, grouping and repetition that a perspective view hides.
3. **Low-sample region crop.** Use a tiny path-traced crop (64 samples or fewer, 800 px wide or less) only to check one material, leaf or defect fix. Never use it to judge the whole scene.

Send the previews in chat for approval. Iterate on screenshots, not renders.

## Render after approval

Make one low-to-medium quality render of the agreed mood. Do not produce a full set of times of day and background variants each round. Raise quality or add variants only when asked.

## Review before sending

The coordinating agent looks at every preview before the person does and fixes obvious defects first. Example: a planting bed layered backwards, with front plants taller than the back row. One quick iteration fixes it, then the preview goes out. Workers keep their own image viewing minimal and report in a few lines.

## Keep options switchable

Make each design choice a toggle, such as a `--vines` flag, instead of deleting it. A/B screenshots become cheap, and the person can bring the option back without rebuilding. State what each toggle changes and what it leaves alone.

## Report

Say which previews were made, what changed since the last round and what you recommend, with the trade-off in one sentence. State when a render has not been made yet.
