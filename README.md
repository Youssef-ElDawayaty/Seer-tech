# SEER TECH — one-page website

Static one-page site built from the SEER TECH company profile. No build step, no
dependencies, no external requests: open `index.html` and it runs.

```
seer-tech-site/
├── index.html          all copy and structure
├── style.css           all styling
├── README.md           this file
├── copy.md             every word the site says, in one file
└── assets/
    ├── fonts/          Archivo + Inter (self-hosted woff2)
    ├── img/            logo files, hero photo, project photos
    └── logos/          20 client logos, pulled from the profile deck
```

## Publish it on GitHub Pages

1. Create a repository and push the **contents** of this folder to it (so
   `index.html` sits at the root, not inside a subfolder).
2. Repo → Settings → Pages → Source: *Deploy from a branch* → branch `main`,
   folder `/ (root)` → Save.
3. The site appears at `https://<username>.github.io/<repo>/` in a minute or two.

For a custom domain, add a `CNAME` file containing the domain and point the DNS
record at GitHub. `www.seer.com.sa` is the address in the profile, if that is
where this ends up.

## Editing the copy

`copy.md` lists all the site copy section by section, if you want to read or
rewrite it away from the HTML. The same strings live in `index.html`, each
section marked with a banner comment.

Everything is in `index.html`, in the order it appears on the page. Each section
starts with a comment banner:

```
<!-- ============ ABOUT · intro copy, vision, mission ============ -->
```

Edit the text between the tags, save, refresh. Nothing else needs touching.
Headings are `<h2>`/`<h3>`, body text is `<p>`, bullet lists are `<ul class="ticks">`.

## Swapping images

Keep the same file names and roughly the same shape and nothing else breaks:

| File | Where | Shape |
| --- | --- | --- |
| `assets/img/hero-panels.jpg` | hero | 4:3 |
| `assets/img/about-workshop.jpg` | about | 4:5 portrait |
| `assets/img/proj-*.jpg` | panel references | 4:3 |
| `assets/logos/*.png` | client wall | any, transparent or white background |

Photos should be at least 900 px wide. Client logos are placed on white tiles and
scaled to fit, so a logo with a white background works fine.

## Arabic version later

The page is a single English document with no right-to-left styling yet. When
Arabic is needed, the cleanest route is:

1. Copy `index.html` to `ar.html`.
2. On the `<html>` tag change `lang="en"` to `lang="ar" dir="rtl"`.
3. Translate the text in place, and add an Arabic font to `assets/fonts/`
   (for example Noto Kufi Arabic or IBM Plex Sans Arabic) with an `@font-face`
   rule in `style.css`.
4. Add a language link in the header of both files.

Most of the layout already uses logical spacing, so the page mirrors reasonably
well once `dir="rtl"` is set. Expect to touch the hero, the gallery captions and
the contact card.

## What came from where

All content is from the company profile PDF: about, vision, mission, the four
core businesses, product range and brands, panel specifications, panel types,
smart building and automation capabilities, industries, the "why us" list,
quality commitment, client logos, panel factory photos and contact details.

Nothing was invented. The contact block uses the details printed in the profile
(Riyadh address, `info@seer.com.sa`, `+966 59 222 2349`, `www.seer.com.sa`).

Notes on the source material:

- The profile uses both "SEER TECH" (logo, cover) and "Seer Electric" (automation
  and quality copy). The site standardises on **SEER TECH**; adjust if the
  company prefers the other.
- The profile's own headline "Powering Saudi Arabia's electrical and industrial
  future" is used as the hero headline.
- Client logos are cropped from the profile's references page, so a few are
  small. Higher-resolution originals would sharpen the wall.
- `prime TMCO switchgear` appears on the panel pages of the profile. It is not
  referenced on the site, because the profile does not say what the relationship
  is (own brand, partner or licensor). Add it if it should be shown.

## Notes

- The contact buttons are `mailto:` and `tel:` links. There is no form, because a
  static host cannot receive one; a form would need Formspree, Netlify Forms or
  similar.
- Fonts are self-hosted so the page renders identically offline and adds no
  third-party requests.
- The page prints cleanly (A4 leave-behind) via the print styles at the end of
  `style.css`.
