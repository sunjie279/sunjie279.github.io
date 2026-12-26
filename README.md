# Jie Sun — Academic Homepage

Visit **https://sunjie279.github.io/**.

A bilingual static academic homepage hosted on GitHub Pages. No build step, dependencies, analytics, or external fonts are required.

## Updating the page

- `index.html`: English biography, education, internships, awards, and links.
- News entries use `datetime="YYYY-MM"` and stay in descending month order as direct children of `.news-list`. The scrollable window fits the first six rows and recalculates when translation or responsive wrapping changes their height. All older entries remain available by scrolling.
- Each publication group uses the same six-item limit as News. The heading shows the full count for the selected topic. Groups with six or fewer papers display in full. Longer groups scroll independently and fit fewer complete cards on small screens when needed.
- `content.js`: publications, paper resources, and Chinese translations.
- `styles.css`: layout and responsive styles.
- `app.js`: topic filters, language switch, navigation, and paper figure viewer.
- `assets/`: profile image and paper figures. Each publication can define `image` (preview), `imageFull` (click-to-enlarge version), `imageAlt`, and the preview's `imageWidth`/`imageHeight` in `content.js`.
- `assets/papers/sources.json`: provenance for the added paper figures, including the source publication, figure number, page, and crop bounds. Figures preserve the original diagrams, labels, and legends; only surrounding page text and whitespace are removed. EI-CDA uses the author's archived manuscript. Interaction as Intelligence Part II uses Figure 1 from its arXiv v2 PDF (Apollo). ReCal uses Figure 1 from its arXiv v1 PDF. DIR uses Figure 1 from the ICLR 2027 submission. All 21 publications have figures.

Publish by committing changes to `main`. GitHub Pages serves the repository root; `.nojekyll` preserves these static files without Jekyll processing.

To preview locally, run `python3 -m http.server 8765` and open http://localhost:8765.

The previous homepage remains available in the Git history before this replacement. Awards and co-authored publications are based on the November 2026 Chinese and English resumes, with subsequent updates from primary sources including the ICLR 2027 decisions for ReCal and DIR. The full resume and private phone number are not included.
