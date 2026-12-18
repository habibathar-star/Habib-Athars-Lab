# Prof. Dr. Habib-ur-Rehman Athar: personal website

This is a one-page website for the Plant Physiology and Photosynthesis Research Lab, Institute of Botany, Bahauddin Zakariya University, Multan. It presents Prof. Athar's expertise and services for commercial and research partners, and includes four interactive simulations: salt stress in a cell, OJIP chlorophyll fluorescence, a light-response curve, and a drone NDVI scan.

It needs no build step and no server code. Any static web host can serve it.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire website: text, styles, animations and simulations |
| `assets/profile.jpg` | Portrait of Prof. Athar |
| `assets/logo-bzu.png`, `assets/logo-iob.png`, `assets/logo-pppr-lab.png` | BZU, Institute of Botany and lab logos (web-sized from the Final_Logos pack) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `robots.txt` | Lets search engines index the site |

## Publish free on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it `athar-lab` (or any name you like), set it to **Public**, and click **Create repository**.
2. Click **uploading an existing file**. Drag in `index.html`, `README.md`, `robots.txt`, `.nojekyll` and the `assets` folder with your `profile.jpg` inside it. Then click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/athar-lab/`.

**Own domain (optional).** To use a domain such as `www.atharlab.com`, buy it from a registrar. Enter it under **Settings → Pages → Custom domain**, then add the DNS records that GitHub shows you.

## Editing the content

All text is in `index.html`:

- **Expertise cards**: the `exp` list in the script near the bottom of the file
- **Services**: the `svc` list
- **Publications**: the `top` and `recent` lists.
- **Grants and projects**: the `grants` and `rev` lists.
- **Lab equipment**: the `eq` list; analyses offered are in the `assays` list. Each entry holds a title, venue and year, DOI and citation count.
- **Headline figures**: the `data-count` values in the hero section. They are the Google Scholar figures from December 2026 (10,841 citations, h-index 52, i10-index 116). The yearly citation bars are in the `cy` list.
