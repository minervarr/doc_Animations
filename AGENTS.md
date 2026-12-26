# doc_EnglishAnimations: documentation repository

SPLIT LAYOUT. The original single repository (animations) was split into three independent sibling repositories
without history. Old path -> new location:

- program files (educationEnglish/{scenes,pyproject.toml,uv.lock,render.sh}) -> src_EnglishAnimations/ (same relative paths)
- README.md, docs/manual/ (LaTeX manual), educationEnglish/README.tex -> doc_EnglishAnimations/ (this repository, same relative paths)
- tests / smoke checks -> test_EnglishAnimations/ (it has no tests of its own in the original; the split adds smoke tests)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex

Update 2026-12-26 (Minervarr refactor): render.sh moved to test_EnglishAnimations/render/render.sh; src_EnglishAnimations keeps the scenes, pyproject.toml, .python-version and uv.lock and has ESSENCE.tex. The render command is now: test_EnglishAnimations/render/render.sh h scenes/fibonacci.py FibonacciSpiral
