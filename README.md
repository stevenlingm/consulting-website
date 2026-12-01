# consulting-website

A single-page static landing page for an independent consulting business. No build step and no dependencies: just `index.html`.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import `stevenlingm/consulting-website`.
2. Leave **Framework Preset** as **Other**. Leave the build command and output directory empty.
3. Click **Deploy**. Every push to `main` will redeploy automatically.

## Preview locally

Open `index.html` in a browser, or run:

```
npx serve .
```

## Editing

- **Accent colour:** change `--accent` near the top of `index.html` (the site uses a dark theme; keep the accent light enough for the dark button text).
- **Placeholders:** replace the text in `[brackets]` (testimonial, email, phone, location, registration number) and the business name "Northbridge Advisory".
- **Contact email:** update both the `mailto:` link and its visible text in the footer.
