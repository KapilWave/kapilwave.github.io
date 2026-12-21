# Dr. Kapil Chaudhary — Academic Website

The site is a lightweight, static academic profile designed for GitHub Pages:

**https://kapilwave.github.io**

## Publishing

Every push to `main` deploys the site through the GitHub Actions workflow in
`.github/workflows/pages.yml`. The first deployment requires GitHub Pages to be
enabled for this repository with **Build and deployment → Source: GitHub Actions**.

## Adding research materials

Place public materials in the matching folder:

- `resources/papers/` — papers and preprints (PDF)
- `resources/presentations/` — slides and posters (PDF)
- `resources/brain-images/` — publication-ready, appropriately licensed figures
- `resources/proposals/` — proposal summaries intended for public release

Then add a descriptive link for each file to the Resources section in `index.html`
and push the change to `main`. GitHub Pages is a static host; it does not provide
a private upload form or content-management system.

**Privacy:** This is a public website and repository. Only publish material you
have permission to share. Do not upload identifiable patient data, clinical
images, unpublished confidential proposals, or other sensitive information.
De-identify images and confirm consent, permissions, and institutional
requirements before publishing.
