# Reference-match mode

Trigger before building when a supplied reference is paired with “exactly”, “same as this”, “1:1”, “one-on-one copy”, “pixel-perfect” or equivalent. Confirm whether the request covers a single frame, one shot, typography, motion, timing, audio or the whole piece. A request for an exact copy does not establish permission.

## Freeze the target before editing

1. Inspect the actual supplied files and named versions. Record authorized materials, owner or license, scope, available fonts, models, source views, rights for audio and intended platforms. Identify missing angles, occluded areas, unknown lens data or absent original assets. A still cannot establish motion or sound. If essential material is missing, ask only for that material and label any approximation.
2. Use supplied user-owned or authorized material within rights and applicable tool constraints. Without reuse rights, extract transferable characteristics such as pacing, palette family and camera motion. Create an original story and assets. Do not replicate distinctive third-party characters, designs, scripts, shots or music. Identify this change of scope.
3. Preserve the requested toolchain. List locked details and explicit changes. Reconcile conflicts with the channel format before rendering. For a landscape reference and a vertical target, show the proposed fit or crop and specify what would be lost. Do not silently stretch, redesign or invent missing geometry.
4. Record the source canvas, frame rate or presentation timestamps, color space, duration and time origin. Inspect first, middle and last frames of each shot plus extrema, contact, cut and transition boundaries. For variable frame rate use presentation time. Save only authorized reference frames locally. Index evidence by timestamp and shot ID.

## Acceptance sheet

Fill target and tolerance **before** work. Use the reference's measured values. Exact requested dimensions, copy and timing stay exact where observable. A tolerance for rasterization or lossy delivery needs a stated reason. Never invent an original focal length from a flat image.

| Check | Baseline to record | How to compare |
|---|---|---|
| Canvas and framing | width × height, aspect, crop, padding, horizon, headroom | align same-size frames, compare edge distances |
| Composition and silhouette | subject bounding box, landmarks, pose, occlusion, negative space | normalized x/y and width/height plus contour overlay |
| Scale and geometry | head/body and object ratios, contact points, perspective | measure ratios and inspect overlaps or sliding |
| Typography and spacing | literal words, font/weight, cap height, line breaks, tracking, margins, baselines | compare glyph bounds and safe areas at delivery size |
| Color, materials, lighting | swatches in matching color space, roughness cues, key direction, shadow length | same-region samples and side-by-side shading review |
| Camera and movement | known lens or field of view, camera path, angle, landmarks, easing, parallax | track landmarks at start, midpoint, end and direction changes |
| Timing and transitions | shot boundaries, gesture peaks, holds, cut type, blend length, speed ramp | compare matched timestamps and adjacent frames |
| Authorized audio | rights, cue onset, duration, speech sync, channel layout and levels | compare timing and audibility on permitted tracks only |

Example measurement, for illustration only. At 30 fps and 00:02.000, a 1080-pixel canvas has a locked left margin of 108 px. A render at 117 px is 9 px right of the target. If the approved tolerance is 2 px, mark **fail** and repair. If the font is unknown, mark the font **unverified** even when the margin passes.

## Compare the delivered file

- [ ] Pair the actual rendered frames side by side with reference frames at the same presentation times, aligned to the same display transform and scale. Use overlays or differences as secondary evidence. Watch both at normal speed and inspect every transition, including audio when authorized.
- [ ] Have an independent reviewer check the acceptance sheet and the artifacts without coaching. Log any additional discrepancy. If unavailable, label self-review and mark independent sign-off pending.
- [ ] Correct only measured differences. Re-render affected previews and repeat the comparison, at most twice within the agreed budget. Recheck unchanged details. Stop when all checks pass or when missing assets, rights, cost or time prevent another pass.
- [ ] Check the final export again. Return the artifact, toolchain, version, reference coverage, reviewer status and a short table with **time · criterion · target/tolerance · observed delta · pass/fail/unverified · remaining action**. Call out every unmeasured item. Never claim perfect fidelity from spot checks, similarity scores or a missing render.
