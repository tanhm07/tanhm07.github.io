# Academic website

This is Tan Hong Ming’s personal academic website for NUS Business School. GitHub Pages serves the static files at [thm.sg](https://thm.sg/) from `master`. The custom domain is configured in `CNAME`. There is no build step.

## Current design and content

- The one-page redesign opens with **How to decide?** and **What’s the least it takes to decide well?** The layout uses a borderless blue-to-white gradient, a circular portrait, a shared content width, IBM Plex Sans for body text and the main headline, and Source Serif 4 for section headings.
- The sticky navigation uses a translucent white background and a subtle blur so the gradient shows through. The hero links share the same styling and underline on hover.
- Keep the full biography visible under About me. The page order after the bio is Teaching Awards, Publications, Media, Teaching, Industry, and Contact.
- The first-person bio opens with the Assistant Dean (Digital Operations) remit for academic and administrative work and the NUS Business School AI Showcase. It covers analytics and AI teaching for executives and students, the Teaching Excellence Committee chair role, and advisory roles including BACT and GLOW. The research paragraph connects simple models and applied data and AI to concrete decisions in investing, shipping, data centre operations, and pilot training. The portrait block lists the Teaching Excellence Committee chair appointment.
- Publications contains the complete bibliography, with jump links for papers, cases/chapters/books, and working papers. Link directly to papers and publishers. **Investment-Induced Asymmetry in Dynamic Information Acquisition** is the current title. Its existing SSRN record at `https://ssrn.com/abstract=3141043` still uses the earlier title, *Risky Investments under Static and Dynamic Information Acquisition*.
- Teaching leads with the author’s approach to humour, clarity, and practical examples, followed by education scholarship. The full course history is in a native disclosure. Teaching awards have their own menu destination.
- Search metadata includes a descriptive title, description, canonical URL, and ProfilePage/Person JSON-LD in `index.html`.

## Editing and preview

- Edit content, inline CSS, and navigation JavaScript in `index.html`. Design tokens live in `:root`. The mobile breakpoint is 760 px. The navigation uses native fragment links, with JavaScript for the mobile disclosure and active link. Keep existing fragment links working, including `#research` (Publications), `#teaching`, and `#courses`.
- The portrait and favicons are in `assets/img/`. The CV and linked teaching and award PDFs are in `docs/`. Keep these URLs stable.
- `eche.html` and `styles.css` belong to the separate ECHE landing page. The legacy `assets/js/` and `assets/vendor/` scripts are unused by the homepage. The archived assignments `a3.html`, `a4.html`, `a5.html`, `a6.html`, and `takehometest.html` are separate from the homepage.
- Open `index.html` directly in a browser or run `python3 -m http.server 8080`. For navigation changes, check section anchors and the mobile menu. After an authorised push to `master`, check the live homepage once GitHub Pages finishes deploying.
