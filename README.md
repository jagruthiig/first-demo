# Jagruthi Gadila — Developer Portfolio

[![Responsive](https://img.shields.io/badge/Layout-Responsive-6C9BD2)](#responsive-design)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A responsive personal portfolio showcasing projects in applied AI, machine learning, deep learning, and full-stack software development.

Built with semantic HTML, modern CSS, and vanilla JavaScript. No framework runtime, package installation, or build step is required.

## Featured projects

| Project | Focus | Technologies |
|---|---|---|
| [OfferBound](https://github.com/jagruthiig/OfferBound) | Resume analysis, job matching, tailored resumes, and browser-assisted mock interviews | React, TypeScript, Spring Boot, FastAPI, MySQL |
| [RAGLab](https://github.com/jagruthiig/RAGLab) | RAG pipelines, hybrid retrieval, reranking, and retrieval evaluation | Python, FastAPI, Streamlit, Sentence Transformers |
| [Machine Fault Detection](https://github.com/jagruthiig/machine-fault-detection) | Vibration analysis, bearing anomaly detection, and fault classification | Python, SciPy, scikit-learn, Streamlit |
| [TruthScan AI](https://github.com/jagruthiig/TruthScan-AI) | REAL/FAKE image classification with an inference API | TensorFlow, OpenCV, FastAPI, React |

Project summaries describe implemented capabilities and avoid claiming unverified model accuracy or production readiness. Each repository contains its own setup instructions and limitations.

## Skills shown on the portfolio

The Languages section lists **Python and SQL**. Frameworks and technologies shown in project cards describe the tools used by those projects; they are not intended to imply expert-level proficiency in every listed technology.

## Website sections

- **Introduction:** short profile and links to projects and GitHub.
- **Projects:** selected technical projects with summaries and technology tags.
- **Skills:** programming languages, AI/data tools, backend/API technologies, and frontend tooling.
- **About:** development interests and engineering principles.
- **Footer:** dynamically generated copyright year and back-to-top link.

## Technology and implementation

- HTML5 with semantic landmarks and descriptive metadata.
- CSS custom properties, responsive grid/flex layouts, and reduced-motion support.
- Vanilla JavaScript for mobile navigation and the dynamic footer year.
- No external JavaScript dependencies, bundler, or build process.

## Run locally

Requirements: a modern web browser. A local static server is optional.

```bash
git clone https://github.com/jagruthiig/jagruthigadilaPortfolio.git
cd jagruthigadilaPortfolio
```

Open `index.html` directly in a browser, or start a local server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Repository structure

```text
jagruthigadilaPortfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
└── LICENSE
```

## Responsive design and accessibility

- Responsive layouts for desktop, tablet, and mobile screens.
- Semantic header, navigation, main, section, and footer landmarks.
- Skip-to-content link for keyboard and assistive-technology users.
- Mobile navigation exposes its state through `aria-expanded`.
- Visible focus behavior and descriptive link text.
- Respects the user's `prefers-reduced-motion` setting.

## Deploy with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**.
4. Save and wait for GitHub Pages to publish the site.
5. Verify the generated URL before sharing it as a live website.

The repository does not claim a live deployment until the Pages URL has been verified.

## Maintenance

When adding a project, update its card in `index.html` and this README table. Keep summaries factual, link to canonical repositories, and avoid unmeasured performance claims.

## License

MIT — see [LICENSE](LICENSE).
