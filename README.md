# OutPaintStudio

**AI video outpainting for long-form footage**

I built OutPaintStudio so editors can widen a shot without cropping or stretching the footage. A generative video model fills the space beyond the original frame. The editor controls where that space goes and which parts of the image stay untouched.

## Why work shot by shot?

Consider a 4:3 interview being adapted for a 16:9 screen. In a close-up, a speaker looks to the right, so the editor adds space in that direction. The next shot shows two people seated across a table. Extending both sides equally keeps the table centered.

OutPaintStudio lets the editor make that choice at each cut. Each shot keeps its own framing, reference images, prompts, and candidate results.

## What I built

| Component | What it lets an editor do |
| --- | --- |
| Shot timeline | Review detected cuts, split a shot at an exact frame, or merge adjacent shots without changing the source video. |
| Canvas and masks | Set the target aspect ratio, adjust each edge, and preview which regions the model will preserve or generate. |
| Generation queue | Submit multiple shots with independent settings and track each attempt. |
| Review and repair | Play two versions in sync, regenerate a selected region, and lock the preferred result for upscaling. |

I designed the editing interface, integrated existing video generation models, and implemented project autosave and version tracking. Editors can reopen a project and pick up where they left off, down to the masks and settings for each shot.

---

[Changsu Choi](https://github.com/ccchoi7171) · AI Graphics & Visual Computing

*This repository is a project overview. The source code and media are private.*
