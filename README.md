# Orjuwan Contracting website

One-page static website (plain HTML, CSS and JavaScript, no build step) for
Orjuwan Zaki Bin Ahmed Al Rebh General Contracting Est., with English and
Arabic translations and right-to-left layout support.

## Structure

```
index.html            the whole site (styles and scripts are inside)
images/
  logo-mark.svg       hexagon logo (vector)
  hero.jpg            hero background photo
  refinery.jpg        large photo beside the accordion
  manpower.jpg        "Skilled Manpower" photo
  maintenance.jpg     "Contracting Services" photo
  equipment.jpg       "Modern Equipment" photo
  clients/            eight client logos
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

## Before going live

- Contact details (address, phone, emails) appear in the header, contact section and footer of `index.html`.
- Edit the lists in the three "Read More" popups to match the work you offer.
- Replace any photos you do not have rights to. Keep the same file names.
- The contact form posts to https://formsubmit.co. It currently delivers to
  srishanthreddy1020@gmail.com for testing. Before launch, change the form `action`
  in `index.html` to `https://formsubmit.co/info@orjuwanz.com`. The first submission sends a one-time activation email to
  that address; click the link in it once.

## Deploy

Any static host works:

- **GitHub Pages:** Settings > Pages > deploy from branch `main`, folder `/ (root)`.
- **Netlify / Cloudflare Pages:** connect the repo, no build command, publish directory `/`.
- **Your own hosting:** upload `index.html` and the `images` folder together.
