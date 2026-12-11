---
name: xxd-panel-382
description: "XXD Panel 382｜Deadpan Storyboard: keeps the photograph in the upper half and turns its subject, objects and action into a three-step comic in the lower half. The design uses a pale warm off-white ground, three equal hand-drawn frames in one row, slightly wobbly single-weight black ink lines, solid black shapes and dense hatching, with the photograph's hues removed. Each frame gets a centred bold short title drawn from a specific object, action or place in the photo, plus two small caption lines in any language; Chinese text uses simplified characters. The result is a clean, playful brand-storytelling poster with even margins and gutters and no decoration outside the frames. Outputs PNG top-bottom comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-382 or asks for a black-and-white storyboard, deadpan three-step comic or hand-drawn package-copy poster from a photo."
---

# XXD Panel 382

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true photographic look. The lower half turns its subject, objects and actions into a three-step storyboard on a pale warm off-white ground. Three equal-width hand-drawn frames sit in one horizontal row, balanced around the centre, with even margins and gutters; the frames and their captions fill most of the lower area, and nothing decorative appears outside them. Draw with a slightly wobbly single-weight ink line, solid black shapes and dense hatching. Let open line, hatched mid-tone and solid black carry the image; remove the photograph's hues and keep the contrast clean and playful. Read the source as a small narrative: use anthropomorphism and reduce objects to black shapes where they help carry the action, while keeping the subject, objects and movement recognisable across the steps. Under each frame, centre one bold short title and two lines of small caption text, like copy on the back of a package. Take each title from a specific object, action or place in the photograph; do not use reflective musings. Text may be in any language, and Chinese text must use simplified characters. Keep all copy compact enough to sit neatly beneath its frame. Reject colour in the drawn section, decorative marks outside the frames, unequal frame widths, uneven gutters, titles unrelated to the photographed subject, reflective captions, and any layout that breaks the three-step sequence.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-382/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-382-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
