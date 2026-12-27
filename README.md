# Dr. Kapil Chaudhary — Academic Website

The site is a lightweight, static academic profile designed for GitHub Pages:

**https://kapilwave.github.io**

The dedicated research profile is published at
**https://kapilwave.github.io/research.html** and is linked from the main page.

## Publishing

GitHub Pages publishes the repository root from `main`. Every push to `main`
triggers a site rebuild; no site generator or build step is required.

## Adding research materials

Place public materials in the matching folder:

- `resources/papers/` — papers and preprints (PDF)
- `resources/presentations/` — slides and posters (PDF)
- `resources/brain-images/` — publication-ready, appropriately licensed figures
- `resources/proposals/` — proposal summaries intended for public release

Use the **Upload** or **Browse files** buttons in the Research Library section of
the website. Upload opens the matching folder on GitHub, where you can sign in,
choose **Add file → Upload files**, and commit the upload. You can also add files
through the repository's web interface or a Git client. GitHub Pages is a static
host, so uploading requires GitHub access rather than a private upload form on
the website itself.

After uploading, add a descriptive link for each item to the Resources section
in `index.html` so site visitors can find it. Push the change to `main` to publish
the updated site.

**Privacy:** This is a public website and repository. Only publish material you
have permission to share. Do not upload identifiable patient data, clinical
images, unpublished confidential proposals, or other sensitive information.
De-identify images and confirm consent, permissions, and institutional
requirements before publishing.
