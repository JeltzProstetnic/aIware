# Formatting Rules for RIM Formalization Paper

Rules for pandoc-based PDF generation with Unicode math support. Extends Paper 4 (FMT) mappings.

## Build Process

- **Build tool**: `scripts/build-md-pdf.sh` (pandoc + pdflatex with the shared preamble; fails on any `Overfull \hbox` over 2pt). From each paper's next version on (S391, Q-S390-350-CONFLICTS C6); the shared preamble's `microtype` changes pagination against earlier deposits.
- **Command** (repo root): `TEXINPUTS=paper/rim_formal//: bash scripts/build-md-pdf.sh paper/rim_formal/rim-formalization.md <out>.pdf -H paper/rim_formal/unicode-header.tex`
- **Unicode header**: `unicode-header.tex` provides LaTeX mappings for Unicode math symbols

## Unicode Support (via unicode-header.tex)

### Greek Letters (Uppercase)

- Δ Π Σ Φ Λ Ω

### Greek Letters (Lowercase)

- α β γ δ η θ κ λ μ ν ω π ρ σ τ
- **Additional beyond Paper 4**: β δ ω

### Math Operators

- ∂ (partial derivative)
- ∈ ∉ (set membership)
- ∀ ∃ (quantifiers)
- ∧ ∨ (logical operators)
- ≈ ≠ ≤ ≥ (comparisons)
- × · (multiplication)

### Arrows

- → ↔ ↦ ⇒

### Subscripts and Superscripts

- Unicode subscripts and superscripts mapped to LaTeX equivalents

## LaTeX Packages (in unicode-header.tex)

- `newunicodechar` — defines Unicode-to-LaTeX mappings
- `amssymb`, `amsmath` — mathematical symbols and environments
- `textcomp` — text companion fonts
- `fontenc[T1]` — font encoding
- `inputenc[utf8]` — input encoding

## Typography

- Typographic dashes configured for proper en-dash and em-dash rendering

## Maintenance Notes

- **unicode-header.tex is required** — build will fail without it
- All Unicode math symbols in the .md must have corresponding mappings in unicode-header.tex
- Shares most mappings with Paper 4 (FMT) but includes additional Greek letters β δ ω
- If new Unicode symbols are added to the .md, update unicode-header.tex accordingly
