

https://github.com/user-attachments/assets/e07c5c58-1dbc-4d64-9206-819ae3f12424

# visual-study-skill

Claude skill that turns course concepts into 3Blue1Brown-style Manim explainer videos and printable mind maps.

[![Backpropagation preview](examples/backprop/backprop_preview.gif)](examples/backprop/backprop_map_en.mp4)

*Preview of the backpropagation example. Click it for the full 64-second video.*

## What it makes

For each concept you give it:

- **A short explainer video** (about 60-70 s, 1080p). The camera zooms into each idea, uses a visual analogy for it (gears for the chain rule, a ball rolling downhill for gradient descent, and so on), and then zooms out to the course map with a **You are here** marker. That way you always see where the concept fits.
- **A printable mind map** of that final view (vector PDF + 300 dpi PNG).
- **A voiceover script** timed to the video, if you want to add narration.

If you ask for several concepts, you also get a **series overview map** that puts all of them together on one page.

Before building anything, Claude proposes a plan: which videos to make, which concepts to merge or split, what's missing, and what order to watch them in. You agree on it together, and with two or more videos it builds them in parallel.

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

The course map in the template is built for an intro AI and machine learning course. For another subject, Claude adapts the map to your course's topics.
