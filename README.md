# animations

A workspace for educational math/English animation videos rendered with
[Manim Community Edition](https://docs.manim.community/) (Python, Cairo CPU
renderer). Each subfolder is a self-contained `uv` project.

- `educationEnglish/` - the first project. `scenes/fibonacci.py` has
  `FibonacciSpiral`, a parametrized golden-spiral scene (squares, arcs, a camera
  that follows, and the ratio F(n+1)/F(n) converging to phi), and
  `FibonacciShort`, an example variant.
- Setup: `uv sync` inside `educationEnglish/` (Python 3.12+, `manim>=0.22.1`).
- Preview: `uv run manim -ql scenes/fibonacci.py FibonacciSpiral`.
- Final render: `test_EnglishAnimations/render/render.sh h scenes/fibonacci.py FibonacciSpiral` (`k` = 4K).
- Rendered videos land in `media/`, which is git-ignored, as are `.venv/`.
- Manual (APA, LaTeX): `docs/manual/` (build with `latexmk`).
- No tests; nothing to build besides the videos.
