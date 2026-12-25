# doc_Animations: documentation repository

SPLIT LAYOUT. The original single repository (animations) was split into three independent sibling repositories
without history. Old path -> new location:

- program files (educationEnglish/{scenes,pyproject.toml,uv.lock,render.sh}) -> src_Animations/ (same relative paths)
- README.md, docs/manual/ (LaTeX manual), educationEnglish/README.tex -> doc_Animations/ (this repository, same relative paths)
- tests / smoke checks -> test_Animations/ (it has no tests of its own in the original; the split adds smoke tests)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
