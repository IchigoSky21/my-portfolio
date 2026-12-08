# IchigoSky21 — Portfolio

> Building software piece by piece.

Personal portfolio of **Emmanuel (IchigoSky21)**, a Software Engineering student at Binus University who builds web apps and machine learning projects. It is a single-page site with a brick-inspired visual theme, written in plain HTML, CSS, and JavaScript with no frameworks and no build step.

**Live site:** https://ichigosky21.github.io/my-portfolio/

## Features

- **Real brick shapes:** every block has studs on top, a darker lip along the bottom, and a shaded face instead of an outline. Each section sits on its own coloured plate, projects are laid out like a brick wall with the seams staggered row by row, experience is a slightly off-centre stack, certifications are smooth printed tiles, and skills are coloured bricks holding smaller white ones. The studs are drawn with CSS masks, so there are no images and no extra markup.
- **Light and dark themes:** follows the system setting by default, with a toggle that remembers your choice.
- **Motion with one idea:** things are bricks, so they fall and click into place. The hero wall builds itself when the page opens, blocks settle onto their plate as they scroll into view, and buttons press down when tapped. Only blocks move, never text. Animations use only `transform` and `opacity`, and are turned off for visitors who prefer reduced motion.
- **Small interaction touches:** a back-to-top brick appears after the hero, project cards tilt slightly under a mouse, the two hero buttons are pulled gently toward the cursor, and filtering projects slides the cards to their new places (browsers without View Transitions fall back to the drop-in animation). Tilt and magnetic effects run only with a mouse and are off for reduced motion.
- **Project preview images:** a card can show a screenshot under its header (see Customize). The same image is shown larger in the pop-up. Cards without an image stay unchanged.
- **Project details pop-up:** every project card has an empty `<div class="detail" hidden></div>`. Fill it and a "Details" button appears on that card; clicking the card or the button opens a pop-up with your text, the tags, and the links. Cards with an empty detail stay as they are.
- **Tap the hero bricks:** each brick in the wall changes colour when you click or tap it.
- **Project filter:** switch between All, Web, ML / AI, and Research. The wall re-lays itself for the projects that remain.
- **Section tracking:** the navigation highlights the current section and a row of seven small bricks fills as you scroll, each in the colour of its section.
- **Responsive:** designed for phones first and scales up to wide desktop screens.
- **Accessible basics:** semantic landmarks, visible keyboard focus, labelled controls, and no horizontal scrolling on small screens.
- **Link preview and favicon:** sharing the link on WhatsApp, LinkedIn, or X shows a title, description, and preview image.
- **Fast:** one HTML file of about 65 KB (16 KB compressed), no JavaScript libraries, and self-hosted fonts with no third-party requests. Lighthouse scores 100 for Performance, Accessibility, Best Practices, and SEO on a local test, on both mobile and desktop settings.

## Sections

| # | Section | What it contains |
|---|---------|------------------|
| 1 | Home | Introduction, call-to-action buttons, and the brick illustration |
| 2 | About | Short bio and a "build specification" card |
| 3 | Projects | Filterable project cards with tech tags and links |
| 4 | Experience | Education, team projects, research, and coursework |
| 5 | Certifications | Completed certifications |
| 6 | Skills | Skills grouped by Web, Machine Learning, CV / NLP, and Academic |
| 7 | Contact | GitHub, email, and LinkedIn |

## Featured projects

| Project | What it does | Demo | Code |
|---------|--------------|------|------|
| GIFTo | AI-powered gift recommendation web app (PWA) | [Live](https://ai-gift-prediction.vercel.app/) | [ai-gift-prediction](https://github.com/IchigoSky21/ai-gift-prediction) |
| Citation Generator | IEEE and APA citation web utility | [Live](https://generate-sitation-app.vercel.app/) | [generate-sitation](https://github.com/IchigoSky21/generate-sitation) |
| TokoKita | Client-side PWA for small business (UMKM) sales, inventory, and Excel export | [Live](https://ichigosky21.github.io/UMKM-Ledger/) | [umkm-Ledger](https://github.com/IchigoSky21/umkm-Ledger) |
| Birthday Card Generator | Interactive animated birthday cards with music and PNG export | [Live](https://ichigosky21.github.io/birthday-gift/) | [birthday-gift](https://github.com/IchigoSky21/birthday-gift) |
| Fraud Detection | Random Forest fraud screening app built with Streamlit | [Live](https://fraud-detection-app-oz629kbvyj8qzc7833krcn.streamlit.app/) | [fraud-detection-app](https://github.com/IchigoSky21/fraud-detection-app) |

The portfolio also lists MindScan (NLP), Pothole Detection (computer vision), and an electricity forecasting paper. These are course and research projects without a public repository.

## Tech stack

- HTML5
- CSS3 (custom properties for theming, Grid, Flexbox, keyframe animations)
- Vanilla JavaScript (IntersectionObserver for reveal and section tracking)
- Self-hosted variable fonts: Fredoka, Figtree, and JetBrains Mono (SIL Open Font License)
- Hosted on GitHub Pages

## Project structure

```text
my-portfolio/
├── index.html        # markup, styles, and scripts in a single file
├── 404.html          # "page not found" page, served by GitHub Pages
├── sitemap.xml       # for search engines
├── og-image.png      # link preview image (1200 × 630)
├── _headers          # caching rules, only used by Cloudflare (ignored by GitHub Pages)
├── fonts/
│   ├── fredoka.woff2
│   ├── figtree.woff2
│   └── jetbrains-mono.woff2
└── README.md
```

## Run locally

No installation is needed. Open `index.html` in a browser.

To serve it over HTTP instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Customize

Everything lives in `index.html`.

**Colors.** Edit the variables at the top of the `<style>` block. `:root` holds the light theme, and the dark theme is defined twice (once for `prefers-color-scheme` and once for the manual toggle), so change both.

```css
:root{
  --red:#d42a47;
  --blue:#1f72c4;
  --yellow:#ffc72c;
  --green:#147a44;
}
```

**Add a project.** Copy an existing `<article class="project">` block inside `#projectGrid`. Use `data-category="web"`, `"ml"`, or `"research"` so the filters work. The category also sets the colour of the card's top plate (blue, red, or green), and the wall layout adjusts by itself, so you never set card widths by hand.

```html
<article class="project" data-category="web">
  <div class="project-top mono">
    <span class="project-kind">Web · Personal</span>
    <span>09</span>
  </div>

  <h3>Project name</h3>
  <p>One or two sentences about what it does.</p>

  <ul class="tags">
    <li>JavaScript</li>
  </ul>

  <div class="project-actions">
    <a class="small-btn primary" href="DEMO_URL" target="_blank" rel="noopener">Live Demo ↗</a>
    <a class="small-btn" href="REPO_URL" target="_blank" rel="noopener">GitHub ↗</a>
  </div>
</article>
```

**Add experience.** Copy an `<article class="timeline-item">` block in the Experience section and change the label, role, and description.

**Add a certification.** Copy the `<article class="cert">` block in the Certifications section and change the issuer, title, and description. To link proof of the certificate, add a verification button inside the card:

```html
<div class="project-actions">
  <a class="small-btn primary" href="VERIFICATION_URL" target="_blank" rel="noopener">Verify ↗</a>
</div>
```

**Add a project preview image.** Save a screenshot as `images/NAME.webp` (1000 x 500, under about 100 KB), then add this right after the card's `project-top` block:

```html
<figure class="shot"><img src="images/NAME.webp" alt="Screenshot of NAME" width="1000" height="500" loading="lazy" decoding="async"></figure>
```

**Add project details.** Inside the card, fill its `detail` block (any simple HTML works):

```html
<div class="detail" hidden>
  <p>What it is, who it is for, and why you built it.</p>
  <h4>Highlights</h4>
  <ul><li>Feature or result</li><li>Feature or result</li></ul>
  <h4>My role</h4>
  <p>What you personally did.</p>
</div>
```

**Add a project screenshot or certificate image.** Put the file in an `images/` folder, keep it under about 150 KB (WebP at around 800 px wide works well), and add it inside the card:

```html
<img src="images/example.webp" alt="Describe the image" width="800" height="450" loading="lazy">
```

## Deployment

The site is deployed with **GitHub Pages**:

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two the site is live at https://ichigosky21.github.io/my-portfolio/.

Every push to `main` updates the site. If you add a custom domain later, update the `canonical`, `og:url`, `og:image`, and `twitter:image` tags in `index.html`, the address in `sitemap.xml` and `404.html`, and the URL printed in `og-image.png`.

## Contact

- GitHub: [@IchigoSky21](https://github.com/IchigoSky21)
- LinkedIn: [Haposan Emmanuel Tobias](https://www.linkedin.com/in/haposan-emmanuel-tobias-903b77325)
- Email: see the contact section on the [live site](https://ichigosky21.github.io/my-portfolio/#contact)
