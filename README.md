# Piscki Pratama: resume website

Personal resume site of a DevOps Engineer. Plain HTML and CSS, with no build step, JavaScript or external requests.

## Structure

```
index.html                                  page content
assets/css/style.css                        styles (colours are variables at the top)
assets/img/                                 portrait, favicon and company logos
assets/fonts/                               Archivo font (SIL Open Font License)
assets/resume/Piscki-Pratama-Resume.pdf     downloadable resume
```

To publish a newer resume, replace the PDF and keep the same file name.

## Preview locally

```bash
python3 -m http.server 8000
```

## Deploy

- **GitHub Pages:** push to `master` of `pisckipratama.github.io`.
- **cPanel:** upload the release zip to `public_html` and extract it there. All paths are relative, so a subfolder also works.

Company names and logos belong to their respective owners.
