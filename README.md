# Piscki Pratama | DevOps Engineer

[![Release](https://img.shields.io/github/v/release/pisckipratama/pisckipratama.github.io?color=33515d)](https://github.com/pisckipratama/pisckipratama.github.io/releases/latest)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fpisckipratama.github.io&color=33515d)](https://pisckipratama.github.io/)

Source code for my professional resume website, covering my experience in Kubernetes, cloud platforms, GitOps, DevSecOps and observability.

**[View the website](https://pisckipratama.github.io/)** · [Download my resume](https://pisckipratama.github.io/assets/resume/Piscki-Pratama-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/pisckipratama) · [Credly](https://www.credly.com/users/piscki-pratama)

## Overview

- **Static:** plain HTML and CSS, with no JavaScript, framework or build step.
- **Self-contained:** fonts, images and the resume are served from this repository, with no third-party requests on page load.
- **Responsive:** layouts for desktop, tablet and mobile.
- **Portable:** relative paths let it run on GitHub Pages, cPanel or any static web host.

## Project structure

```text
.
├── index.html              Page content
├── assets/
│   ├── css/style.css       Styles and colour variables
│   ├── fonts/              Archivo font and its licence
│   ├── img/                Portrait, favicon and company logos
│   └── resume/             Downloadable resume (PDF)
├── .talismanrc             Reviewed exceptions for the Talisman scanner
└── CHANGELOG.md            Release history
```

## Run locally

Python 3 is the only requirement.

```bash
git clone https://github.com/pisckipratama/pisckipratama.github.io.git
cd pisckipratama.github.io
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Update the content

| To change | Edit |
| --- | --- |
| Text, experience or links | `index.html` |
| Colours, spacing or layout | `assets/css/style.css` |
| Resume | Replace `assets/resume/Piscki-Pratama-Resume.pdf`, keeping the file name |
| Portrait | Replace `assets/img/piscki-pratama.jpg`, ideally about 1000 px wide |

If you use [Talisman](https://github.com/thoughtworks/talisman) as a pre-push hook, changing a file listed in `.talismanrc` triggers a new scan of that file. Review the findings before updating its checksum.

## Deployment

**GitHub Pages:** every push to `master` is published automatically.

**cPanel or other static hosting:** download the zip file from the [latest release](https://github.com/pisckipratama/pisckipratama.github.io/releases/latest) and extract it into `public_html`.

## Releases

This project uses [semantic versioning](https://semver.org/). See the [changelog](CHANGELOG.md) for the changes in each version.

## Credits

- [Archivo](https://github.com/Omnibus-Type/Archivo) by The Archivo Project Authors, under the [SIL Open Font License](assets/fonts/OFL.txt).
- Company names and logos belong to their respective owners and are used only to identify past and present work.
