# consulting-website-1

Single-page landing site for an independent consulting business. Plain static HTML, no build step.

## Files

- `index.html`: the whole page (styles inline, fonts from Google Fonts)
- `vercel.json`: clean URLs and basic security headers

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repo.
2. Framework preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy. Every push to `main` redeploys automatically.

## Preview locally

```
npx serve .
```

## To do before launch

Replace the bracketed placeholders in `index.html`: firm name, testimonial, email, phone, location, LinkedIn link and registration number. The accent colour is set once in `:root { --accent: … }`.
