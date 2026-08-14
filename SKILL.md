---
name: retro-karaoke-mv
description: Generate a finished retro 1980s–1990s East Asian karaoke MV screenshot directly from a user-supplied photo and one lyric sentence, with the lyric natively rendered inside the generated image rather than added afterward. Use whenever the user asks for a 复古卡拉OK截图、老式KTV画面、VHS歌词图、90年代MV字幕照, or provides an image plus lyric to imitate this visual style.
---

# Retro Karaoke MV

Create the finished screenshot with the built-in image-generation tool. Generate the lyric as an integral part of the image. Never add, replace, sharpen, or repair text with Pillow, ImageMagick, SVG, HTML, canvas, or any other post-processing method.

## Inputs

Require one source image and one exact lyric sentence. If either is absent, ask only for the missing input. Infer all aesthetic choices unless the user specifies them.

Treat the user's photo as a locked image plate, not as material to redraw. Treat `assets/style-reference.jpg` as a typography and analog-video style reference only; do not copy its person, words, or scene.

## Source preservation

Preserve all source-image content exactly. Allow only uniform whole-image scaling, translation, cropping, or letterboxing/pillarboxing to fit 4:3. Never stretch either axis independently. Do not redraw, regenerate, reinterpret, replace, add, remove, beautify, or geometrically alter any person, face, skin feature, expression, pose, hand, clothing detail, object, instrument, architecture, background element, existing writing, or spatial relationship. Keep every person's identity, count, location, silhouette, proportions, and occlusion unchanged. Apply VHS softness, color shifts, scanlines, halation, and degradation only as uniform full-frame optical treatments that do not change shapes or scene content.

## Analog text integration

Make the lyric look recorded into the same analog master as the picture. Render the lyric before the simulated VHS transfer so the complete frame, including every glyph, outline, shadow, and fill color, receives the same optical softness, scanlines, luma bloom, chroma bleed, color fringing, slight horizontal instability, and generation loss. Match the bundled reference's fuzzy subtitle edges and imperfect color registration. Never produce sharp digital text over a degraded background, clean vector contours, uniformly crisp outlines, or a modern overlay appearance.

## Generate

1. Inspect any local source image with `view_image` before editing it.
2. Use the built-in image-generation tool in edit mode. Include the user's photo and the bundled style reference when both can be supplied. Explicitly describe the user's photo as a locked plate. Permit only uniform scaling, translation, cropping, or black-edge padding; prohibit scene or subject regeneration.
3. Put the exact lyric in the generation prompt as quoted verbatim text. State that these are the only characters allowed in the image.
4. Generate a 4:3 East Asian karaoke MV still in which the lyric is already embedded before the simulated analog transfer. Fit the locked source plate by uniform scaling and cropping or edge padding without changing its internal content. Match the reference image's lyric typeface, weight, proportions, outline, shadow, spacing, and analog softness as closely as possible. Degrade the lyric and picture together as one rasterized broadcast frame.
5. Compare the generated image against the source before accepting it. Reject any changed face, expression, body, hand, clothing detail, person count, object contour, instrument geometry, background feature, existing source writing, or spatial relationship. Also inspect lyric accuracy, line alignment, chronological sung-progress coloring, typeface fidelity, and period authenticity. The hot-magenta region must be one continuous prefix starting at the lyric's first character and following reading order; every character after that prefix must remain pale white. For two lines, continue the same sequence from the end of line one into line two: never restart magenta on line two, color a later character before an earlier one, or create separated magenta islands. If source content, characters, progress coloring, two-line alignment, typeface, or analog integration is wrong, regenerate once with a targeted correction. Repeat the exact lyric character by character, explicitly identify the last magenta character, and restate that the source is a locked plate. Do not fix it afterward.
6. Return the generated image inline. For a project-bound result, copy the selected generated file into the current task's `outputs/` directory without altering its pixels.

## Prompt specification

Use this structure and replace the bracketed lyric verbatim:

```text
Use case: identity-preserve
Asset type: single 4:3 retro karaoke MV screenshot
Input images: the user's photo is the edit target; the bundled image is style reference only
Primary request: use the user's photo as a locked image plate inside an authentic late-1980s to mid-1990s East Asian karaoke music-video frame; do not redraw or regenerate the source
Composition: fit the complete locked plate to 4:3 using only uniform whole-image scaling, translation, cropping, or black letterbox/pillarbox edges; never stretch one axis; preserve every original pixel-content feature, including all people, faces, expressions, poses, hands, clothing, objects, shapes, proportions, background elements, existing writing, positions, overlaps, and spatial relationships; place lyrics in the lower quarter; if the lyric uses two lines, left-align the first line and right-align the second line within a shared subtitle-safe area
Analog image: apply genuinely low-resolution broadcast softness, halation, color bleeding, chroma misregistration, VHS generation loss, faint scanlines, muted warm/cool cast, slight horizontal instability, and dark television edge bars to the entire completed frame, including the lyrics; these treatments must not alter source shapes, identities, geometry, scene contents, or local details
Text (verbatim): "[歌词]"
Typography: render the exact lyric natively inside the generated frame before the simulated VHS transfer; copy the lyric typography shown in the bundled style reference as closely as possible, including its traditional late-1980s/1990s Song/Ming-style Chinese typeface, stroke weight, glyph proportions, character spacing, pale white fill, hot-magenta sung fill, thin contrasting outline, restrained black offset shadow, fuzzy analog edges, luma bloom, chroma bleed, misregistered color fringes, scanline interaction, and slight horizontal instability; represent playback progress strictly in reading order: color one continuous prefix from the very first lyric character through the chosen progress point hot magenta, and keep every remaining character pale white; for two lines, treat both lines as one continuous text sequence and do not restart the magenta fill on line two; degrade text and picture together as one low-resolution rasterized broadcast master, never as separate visual layers
Constraints: the lyric is part of the generated analog frame, not a clean post-production overlay; retain all writing already present in the source unchanged; generate no new writing except the quoted lyric; preserve the locked source plate without local edits
Avoid: redrawing, reposing, face alteration, beautification, changed expressions, changed hands, changed person count, changed clothing, reshaped objects or instruments, invented or removed scene elements, moved objects, altered background, erased source writing, non-uniform stretching, perspective warping, modern bold sans-serif subtitles, razor-sharp typography, crisp vector edges, clean text over degraded footage, mismatched text and picture sharpness, UI, timestamps, new logos, watermarks, invented words, duplicated lyric lines
```

Decide whether a lyric supplied as one sentence should remain on one line or be split into two based on length, natural phrase boundaries, legibility, and balance with the subject. Use no more than two lines. If using two lines, place the first line left-aligned and the second line right-aligned within the same subtitle-safe area; do not center either line. Default to roughly one-third of the lyric highlighted magenta. Count that highlighted portion from the first character in reading order and make it a single uninterrupted prefix; all characters after the progress boundary must remain white.

## Validate

Require all of the following:

- The lyric appears inside the generated image itself.
- The source image is changed only by uniform whole-frame scaling, translation, cropping, edge padding, and uniform analog-video degradation.
- Every original person, face, expression, pose, hand, clothing detail, object shape, instrument, background element, existing source writing, position, overlap, and spatial relationship remains unchanged; nothing is redrawn, added, removed, or locally transformed.
- Every visible lyric character matches the user's text in order.
- The typeface, glyph proportions, stroke weight, outline, shadow, spacing, and analog softness visibly match the bundled reference image.
- If the lyric uses two lines, the first line is left-aligned and the second line is right-aligned.
- The hot-magenta sung portion is a single continuous prefix beginning with the first lyric character; all subsequent characters are pale white, with no skipped, out-of-order, or restarted highlighting on the second line.
- No newly invented text, watermark, or interface element appears; pre-existing source writing remains unchanged.
- The subtitle edges look optically soft, color-fringed, and degraded together with the picture.
- Scanlines, bloom, chroma bleed, color misregistration, horizontal instability, and generation loss visibly affect the lyric as part of the same analog frame; the subtitle is not sharper or cleaner than the surrounding picture.
- The subject remains recognizable and is not unnecessarily covered.

If exact text remains wrong after one targeted retry, show the best generated result and clearly note the mismatch. Never silently fall back to post-production typography.
