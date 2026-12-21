# Timothy MacKay — Engineering Portfolio

A responsive, static portfolio for Timothy MacKay, built with HTML, CSS, and lightweight JavaScript. It is designed to deploy directly to GitHub Pages without a package manager, build step, or framework.

The site presents verified information from the supplied portfolio notes and résumé, along with selected personal and WPI project imagery. NHBB project descriptions are intentionally kept at a portfolio level, and employer drawings and images are not included.

## Structure

```text
.
├── index.html
├── about.html
├── experience.html
├── projects.html
├── projects/
│   ├── adhesive-dispensing.html
│   ├── autonomous-sorting.html
│   ├── fruit-harvesting.html
│   ├── garbage-removal.html
│   ├── grid-navigation.html
│   ├── printer-environment.html
│   ├── robotic-deburring.html
│   └── robotic-lift.html
├── assets/
│   ├── Timothy-MacKay-Resume.pdf
│   ├── images/
│   ├── videos/
│   ├── media/
│   └── documents/
├── css/style.css
└── js/script.js
```

## Updating content and projects

- Update the relevant page directly. The home page contains the introduction and featured work; `about.html` contains the profile, skills, education, and leadership; `experience.html` lists each NHBB internship term separately; `projects.html` is the project index.
- For a project with a detail page, update its file under `projects/` and its matching card in `projects.html`. Keep facts, dates, technologies, and results grounded in the source résumé, portfolio notes, or project documentation.
- Project source material was supplied separately from this repository. The original source files are not changed or copied wholesale into the site. Add only media that is suitable for public release.
- To add an image, place an authorized web-ready image under `assets/images/` and link to it with a relative path. Include useful alt text, and keep file sizes practical for mobile connections. Do not publish employer drawings, production details, or project imagery without approval.
- Browser-ready project demos are stored under `assets/videos/`; MOV conversions are optimized MP4 copies. Keep each original MOV, HEIC, PDF, or design source outside the repository unchanged. WebM clips include an MP4 fallback where practical.
- Replace `assets/Timothy-MacKay-Resume.pdf` with the current public résumé to update the résumé links. Confirm that any personal contact details and employer information in the PDF are intended for public access.
- Use paths relative to each HTML file rather than root-absolute paths. This keeps assets and links working when GitHub Pages serves the repository as a project site.

## Run locally

No dependencies or build tools are required. From the repository root, start a local static server:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`. Alternatively, open `index.html` directly or use a local editor's static preview. A local server is recommended for checking navigation and asset paths.

## Deploy to GitHub Pages

1. Push the site to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
4. Wait for the Pages deployment and open the published URL shown in the Pages settings.

This is a plain static site: GitHub Pages serves the HTML, CSS, JavaScript, and assets as committed. There is no Jekyll theme, custom build command, or generated output directory to maintain.
