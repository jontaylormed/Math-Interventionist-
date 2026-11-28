# Jon Taylor, M.Ed., Math Interventionist and AI Teaching Advocate

How I teach students who are stuck in math, the research behind it, and the free tools I've built with AI and checked, on one page.

**Live site:** <https://jontaylormed.github.io/Math-Interventionist-/>

**Source:** <https://github.com/jontaylormed/Math-Interventionist->

**Site created by Claude and Jon Taylor.**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## What's on the page

| Section | What it shows |
|---|---|
| Opening | Three small hands-on demos styled like my tools: multiplying fractions on an area model, re-cutting fractions to add them, and a PEMDAS Coach warm-up with Step Box and PEMDAS Tags you can turn on and off. Each opens on its finished answer and can be replayed step by step. |
| Four beliefs | See it first, structure before numbers, no one feels remedial, and check every claim. Each comes with tagged research: the source, what it found, and where it falls short. |
| The tools, on a grade line | Sixteen live tools, from kindergarten to calculus, each with a preschool-to-grade-12 number line showing the grades it serves, a screenshot, and numbered marks showing which beliefs it puts into practice. Plus a small number path demo for ages 4–9. |
| How I check what AI builds | The tests, answer-leak scans and sourcing rules behind the tools. |
| Coaching teachers on AI | What teachers do in a coaching session and what they take away. |
| How I support teachers | Workshops, coaching, and support in tiers. |
| About | Background, experience and education. |

## How the research is cited

Every research claim on the page carries a tag. Opening it shows the source, what the study found, and its limit, such as a small sample or a non-randomized design. Only sources that were opened and read are cited.

## How it's built

- One HTML file with plain CSS and JavaScript. No framework, no build step.
- The fonts and every image are in this repository, so the page makes no requests to other sites.
- The screenshots were taken from each tool's live site.

## Accessibility

- Every demo works with the keyboard, using standard buttons and checkboxes. Focus outlines are visible.
- Demo feedback is announced to screen readers through live regions.
- Belief marks use numbers as well as color, so color is never the only signal.
- Every screenshot has a written description.
- Body text uses Atkinson Hyperlegible, a typeface drawn for low-vision readers.
- Smooth scrolling turns off when the reader's device asks for reduced motion.

## Privacy

No accounts, no tracking, no cookies and no stored data. The page makes no network requests. The only outside links are to my LinkedIn profile, my tools, and the research sources.

## Running it

Open `index.html` in any modern browser.

**Publishing:** GitHub Pages, deployed from the `main` branch at the repository root.

## License

- **Page text and code:** [CC BY-NC-SA 4.0](LICENSE).
- **Photo of Jon Taylor** (`assets/art/jon-taylor.jpg`): © Jon Taylor, all rights reserved. Not covered by the license above.
- **Share image** (`assets/art/share.png`, the link preview): includes the photo above, so the same reservation applies to it.
- **Mr. Fraction artwork** and **tool screenshots:** from my Mr. Fraction and teaching-tool repositories, CC BY-NC-SA 4.0.
- **Typefaces:** bundled in `assets/fonts/`, each under the [SIL Open Font License 1.1](https://openfontlicense.org/):

| Typeface | Used for |
|---|---|
| Atkinson Hyperlegible, Braille Institute of America | Body text |
| Libre Baskerville | Quotations in my voice |
| Black Han Sans | Headings in the Factory-style demos |
