---
name: web-3d
description: Plan Blender assets, Three.js rendering and lighter alternatives for interactive scenes.
---

# 3D for the web

## Choose the deliverable

Ask what visitors need to learn from the scene. A fixed view may need one excellent render. A fixed camera move may suit a short video. For user-controlled angle, materials or configuration, prototype real-time 3D. Compare transfer size, startup time, visual fidelity, accessible controls and mobile cost.

Agree on references, usage rights, output dimensions and device targets. Confirm available tools and assets. Ask before commissioning or purchasing anything. Show a low-cost lighting and camera study from the actual hero crop before detailing the model.

For scenes with placed assets, vegetation or staging, agree on composition through cheap previews before any render. Follow [3D composition review](composition-review.md).

## Blender to browser

1. Establish real-world dimensions, pivot, orientation, camera and a recognizable silhouette. Check the actual gesture or mechanism. Compose the phone view separately if the focal point moves.
2. Review face orientation, seams, normals and intersections under grazing light. Set material scale and contact shadows. Use a turntable to catch defects outside the opening angle.
3. Keep the editable source. Export only the necessary geometry, materials and clips using a tested [glTF workflow](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html). Bake unsupported effects. Reopen the export in a clean viewer and compare it to the reference render.
4. Record transfer size, texture dimensions, draw calls and frame times on a representative device. Reduce hidden detail, oversized textures, duplicated meshes or expensive lighting where measurements justify it. Recheck reflections, silhouettes and brand colors.

## Three.js integration

Reserve the canvas area and show a deliberately rendered poster immediately. Load the interactive model when it helps the journey. Keep product facts and actions in accessible HTML. Provide named keyboard and touch controls, a reset view and a usable alternative to dragging. Preserve page scrolling.

Match camera framing, lighting and color handling to the approved render. Resize with the container. Cap resolution according to device measurements, render static views on demand and suspend hidden work. On teardown release owned listeners, loops and [GPU resources](https://threejs.org/manual/pages/how-to-dispose-of-objects.html). Preserve resources shared by other scenes.

## Verify degradation

Test slow loading, model failure, an unavailable graphics context, route changes, phone rotation, reduced motion and repeated visits. Inspect the poster at display size for blur, missing surfaces and an awkward pose. If it fails, show the issue and recommend a separately composed alternative.

Report the chosen medium, measurements, fallback, export settings and any differences from the reference. If the renderer or modeling tool was unavailable, distinguish the plan from tested output.
