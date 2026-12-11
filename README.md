# Orjuwan Contracting website

One-page static website (plain HTML, CSS and JavaScript, no build step) for
Orjuwan Zaki Bin Ahmed Al Rebh General Contracting Est. (CR 2053123342).

## Structure

```
index.html            the whole site (styles and scripts are inside)
images/
  logo-mark.svg       hexagon logo (vector)
  refinery.jpg        large photo beside the accordion
  manpower.jpg        "Skilled Manpower" photo
  maintenance.jpg     "Contracting Services" photo
  equipment.jpg       "Modern Equipment" photo
  clients/            six client logos
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

## Before going live

- Replace the placeholder phone number (`+966 00 000 0000` / `tel:+966000000000`)
  and `[Add office address]`. Search for them in `index.html`.
- Edit the lists in the three "Read More" popups to match the work you offer.
- Replace any photos you do not have rights to. Keep the same file names.
- The contact form posts to https://formsubmit.co and delivers to
  info@orjuwanz.com. The first submission sends a one-time activation email to
  that address; click the link in it once.

## Deploy

Any static host works:

- **GitHub Pages:** Settings > Pages > deploy from branch `main`, folder `/ (root)`.
- **Netlify / Cloudflare Pages:** connect the repo, no build command, publish directory `/`.
- **Your own hosting:** upload `index.html` and the `images` folder together.
