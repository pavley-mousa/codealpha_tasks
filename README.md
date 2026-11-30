# Pavley Mousa — Personal Portfolio

[![Quality](https://img.shields.io/github/actions/workflow/status/pavley-mousa/codealpha_tasks/quality.yml?branch=main&label=quality)](https://github.com/pavley-mousa/codealpha_tasks/actions/workflows/quality.yml)
![HTML5](https://img.shields.io/badge/HTML5-markup-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=111827)

A responsive, bilingual personal portfolio built with semantic HTML, CSS, and vanilla JavaScript. It includes a browser-based content manager that lets the owner update portfolio content without editing source files.

## Live Demo

**[Open the live portfolio](https://codealphatasks-rho.vercel.app/)**

The production site is automatically updated from the `main` branch.

## Highlights

- **Bilingual experience:** English and Arabic interfaces with right-to-left layout support.
- **Editable portfolio content:** Update the site identity, introduction, contact details, theme, and footer.
- **Skills manager:** Add, edit, remove, and reorder skills in both languages.
- **Projects manager:** Manage project descriptions, technologies, links, labels, and featured status.
- **Training manager:** Organize training, certifications, and community entries.
- **Local draft workflow:** Review changes before saving them.
- **Responsive design:** Layouts for desktop, tablet, and mobile screens.
- **Accessibility details:** Keyboard-friendly navigation, Escape-key support, and reduced-motion handling.
- **Theme support:** Dark and light modes.
- **Metadata:** Language-aware SEO and Open Graph metadata.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Font Awesome
- Google Fonts
- Browser `localStorage`

## Project Structure

```text
.
├── index.html       # Portfolio structure and content sections
├── style.css        # Responsive design system
├── script.js        # Interactions, bilingual content, and content manager
├── favicon.svg      # Custom browser icon
├── 404.html         # Not-found page
└── package.json     # JavaScript syntax-check command
```

## Run Locally

No build step or application dependencies are required.

```bash
git clone https://github.com/pavley-mousa/codealpha_tasks.git
cd codealpha_tasks
npm test
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Content Storage

The content manager stores edits in the visitor's browser using `localStorage`. This is a client-side convenience feature, not a secure server-side administration system. Changes are local to the browser and device where they are saved.

## Validation

The repository includes a GitHub Actions workflow that runs the JavaScript syntax check on pushes and pull requests targeting `main`.

## Notes

- This is a static frontend project; it does not use a backend or database.
- External fonts and icon assets are loaded from their respective CDNs.
- The content manager is intended for local browser-based editing.

---

**Author:** [Pavley Mousa](https://github.com/pavley-mousa)
