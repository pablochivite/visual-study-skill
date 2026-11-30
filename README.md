# visual-study-skill

Claude skill that turns course concepts into 3Blue1Brown-style Manim explainer videos and printable mind maps. It works for any technical subject: machine learning, data science, statistics, engineering, computer science and so on.

https://github.com/user-attachments/assets/e07c5c58-1dbc-4d64-9206-819ae3f12424

## What it makes

For each concept you give it:

- **An explainer video** (usually 1.5-2.5 min, 1080p). The camera zooms into each idea, explains it with a visual analogy, and then zooms out to the course map with a **You are here** marker. That way you always see where the concept fits. It goes at a calm pace, shows calculations step by step and keeps reminding you of earlier steps when they come back, so you don't lose the thread. Tricky ideas also get a familiar analogy, shown as a short aside after the technical explanation, which then shrinks into a small icon on its box so you can recall it at a glance.
- **A printable mind map** of that final view (vector PDF + 300 dpi PNG).
- **A voiceover script** timed to the video, if you want to add narration.

If you ask for several concepts, you also get a **series overview map** that puts all of them together on one page.

There is no fixed template to fill in. Claude reads your materials (slides, notes, syllabus) and designs each video around the real shape of the concept: a pipeline, a loop, a hierarchy, a comparison, or whatever it actually is. It uses your course's terminology and notation.

Before building anything, Claude proposes a plan: which videos to make, which concepts to merge or split, what's missing, what visual structure each video will use, and what order to watch them in. You agree on it together, and with two or more videos it builds them in parallel.

It also keeps a map of your course (`_course_map.md` in your course folder), so videos you make on different days share the same big picture and colours.

## Example: backpropagation

| | |
|---|---|
| Full video | [`backprop_map_en.mp4`](examples/backprop/backprop_map_en.mp4) |
| Printable mind map | [`backprop_map_print.png`](examples/backprop/backprop_map_print.png) |

## How to use it

1. Download [`concept-map-reel/SKILL.md`](concept-map-reel/SKILL.md).
2. Add it to Claude as a custom skill.
3. Ask for a video, for example: *"Make concept-map videos for backpropagation and gradient descent"*. You can also upload your lecture slides and let Claude suggest the concepts.

Claude installs Manim and LaTeX in its own workspace and renders everything there, so you don't need anything installed.

The backpropagation example in the skill is only a reference for style and quality. Claude builds the course map and each video's structure from your own course.
