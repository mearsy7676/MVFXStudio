# MVFX Studio — Project Instructions

## Project overview

MVFX Studio is a static, multi-page website with two distinct areas:

- The main MVFX Studio hub and digital-products pages use vanilla HTML, CSS, and JavaScript.
- The photography subsite lives under `photography/` and uses its own Bootstrap/jQuery-based template, styles, scripts, and assets.

The website is maintained locally in WebStorm. The owner confirms that changes pushed to GitHub automatically trigger deployment to Cloudflare Workers, which hosts [mvfx.studio](https://mvfx.studio). The repository does not currently explain how that GitHub integration is configured; see [Deployment](#github-and-cloudflare-deployment).

This repository does not contain a server-side application, database, authentication system, shopping cart, or on-site checkout. Contact forms use Formspree. Existing digital products link to external stores.

## Pages and navigation

### Main site

- `index.html` — Main hub with Home, Services, Products, Portfolio, Photography, and Contact sections. The section navigation also links to the photography subsite.
- `products.html` — Digital-products catalogue and product details for LUTBox and MVFX Vault.
- `thankyou.html` — Success page used by the main site's contact form.
- `404.html` — Static not-found page.
- `google6139695c93a76f4c.html` — Static search-engine site-verification file; retain unless verification ownership changes.

The hub's floating navigation has Home, Services, Portfolio, Products, Photography, and Contact links. On the homepage these mostly target sections; Products and Photography lead to their own pages. The Products page reuses the site's visual language and navigation, with detail sections addressable by `#lutbox` and `#vault`.

The main site's public links use clean paths such as `/products` and `/thankyou`, while the repository contains `.html` files. No route-rewrite configuration is checked in, so do not assume how the live host maps these paths.

### Photography subsite

The functional photography pages are:

- `photography/index.html` — Photography landing page and category links.
- `photography/nature.html`, `photography/portraits.html`, `photography/landscape.html`, `photography/animals.html`, `photography/travel.html`, and `photography/commercial.html` — Category galleries.
- `photography/services.html` — Photography services.
- `photography/about.html` — Photography-site About page.
- `photography/contact.html` — Photography contact form.
- `photography/thank-you.html` — Photography contact success page.

Photography navigation links back to the main hub and includes Home, a Gallery dropdown for the six categories, Services, About, and Contact. Some pages also link to Products.

The repository also contains static icon-font demonstration pages at `photography/webfonts/uicons-solid-rounded.html`, `photography/fonts/icomoon/demo.html`, and `photography/fonts/flaticon - Copy/font/flaticon.html`. These are asset demos, not core site pages.

## Important files and assets

- `index.html`, `products.html`, and `thankyou.html` — Main-site markup and page metadata.
- `js/script.js` — Main-site interaction and animation code, loaded directly by the main pages.
- `css/style.css` — Main-site base and custom styling; the custom studio design is not maintained in an inline `<style>` block.
- `photography/*.html` — Independent photography pages.
- `photography/js/main.js` — Photography navigation, animation, carousel, and slider initialization.
- `photography/js/form-handler.js` — Photography contact form submission.
- `photography/css/style.css` and `photography/css/*.css` — Photography styling and local vendor stylesheets.
- `photography/scss/` — Photography site's Sass sources, including Bootstrap and site partials.
- `img/` — Main-site WebP image assets and the `intro.mp4` portfolio video.
- `photography/images/` — Photography logos, category covers, and gallery images in `small_images/`, `large_images/`, `coverimages/`, and `logos/`.
- `photography/fonts/` and `photography/webfonts/` — Photography icon fonts and related assets.
- `site.webmanifest`, `sitemap.xml`, `robots.txt`, and root favicon/icon files — Site metadata and static resources.

Preserve the relationship between each page and its relative asset paths. The photography subsite has its own `css/`, `js/`, `images/`, `fonts/`, and `webfonts/` directories; do not treat those as interchangeable with the root directories.

## Technology and existing functionality

### Main hub and products

- Plain HTML, CSS, and browser JavaScript; no frontend framework.
- Tailwind CSS is loaded from its CDN and used alongside custom rules in `css/style.css`.
- GSAP 3.12.2 and ScrollTrigger are loaded from CDN. Swiper 11 is used for sliders.
- Google Analytics 4 is included through the Google tag `G-46EE57CW96`.
- The homepage includes the animated hero/type effect, responsive floating side navigation, service-card details modal, portfolio carousel, image/video lightbox, photography preview, and contact form.
- `js/script.js` also contains scroll-triggered section reveals and a canvas particle background. Some animation selectors are page-specific; preserve the existing guards and page behavior when editing shared code.
- The Products page describes two Windows digital products: LUTBox and MVFX Vault. Purchases are external, through Microsoft Store, Gumroad, and, for LUTBox, ArtStation. There is no on-site product checkout.
- The main contact form posts to Formspree (`https://formspree.io/f/maqgzyjr`) and redirects to `/thankyou` after a successful response.

### Photography subsite

- Separate Bootstrap-based, responsive HTML/CSS/JavaScript pages; it is not built with the main site's Tailwind/GSAP page structure.
- Uses local jQuery 3.3.1, Bootstrap, Popper, AOS, LightGallery, Owl Carousel, Swiper, Magnific Popup, and other page/template plugins. Google Fonts, icon assets, and Google Analytics are also referenced.
- Category pages provide photography galleries/lightbox behavior; the landing page links into the categories. The subsite has its own dropdown and mobile off-canvas navigation, photography services, and About content.
- The contact form posts to Formspree (`https://formspree.io/f/xlgykele`) via `photography/js/form-handler.js`, then redirects to `/photography/thank-you`.
- Follow the page's existing local CSS/JS and template conventions when changing this subsite. Do not introduce the hub's styling assumptions here without intentionally designing and checking that change.

## Build and local development

`package.json` declares these commands:

- `npm start` — Runs `webpack serve --open --config webpack.config.dev.js`. The development config serves the repository root and enables hot reload/live reload.
- `npm run build` — Runs `webpack --config webpack.config.prod.js`.
- `npm test` — Placeholder only; it prints “Error: no test specified” and exits with an error. There is no configured automated test suite.

**The Webpack setup is stale/incomplete for the current site; do not assume either the dev server or production build works without checking.**

- `webpack.common.js` declares `./js/app.js` as its entry, but that file is absent. The actual main-site pages directly load `js/script.js`.
- The production config cleans `dist/`, asks `HtmlWebpackPlugin` to generate an `index.html` from the root template, and copies selected root assets (`img/`, `css/`, an effectively empty `js/vendor/`, and some icons/metadata). It does not copy `js/script.js`, `photography/`, `products.html`, `thankyou.html`, or all favicon files referenced by the pages.
- The generated output therefore does not represent the complete current site, even aside from the missing Webpack entry. Do not describe `dist/` as a verified deployment artifact.
- `photography/prepros-6.config` is a legacy Prepros project configuration. It includes Sass compilation settings and a disabled FTP-upload configuration with blank connection details. It is not evidence of the current deployment path.

Use the existing npm scripts only after inspecting the current configuration and understanding their impact. Do not install dependencies or change the build setup as part of an unrelated page change. For changes, test the affected page(s) and behavior in a local environment where feasible; report build or test limitations accurately rather than implying checks passed.

## GitHub and Cloudflare deployment

**Owner-confirmed workflow:**

`WebStorm (local editing) → GitHub (commit and push) → automatic deployment to Cloudflare Workers → https://mvfx.studio`

Repository inspection found:

- No `wrangler.toml`, `wrangler.json`, or `wrangler.jsonc`.
- No `.github/workflows/` directory or checked-in GitHub Actions workflow.
- No other checked-in Cloudflare Workers configuration or deployment script.
- `package.json` contains only the `start`, `build`, and placeholder `test` scripts described above.
- The legacy `photography/prepros-6.config` has FTP settings, but its host, user, password, and remote path are blank and `uploadOnChange` is false.

The automatic GitHub-to-Cloudflare deployment is confirmed by the owner, but its implementation is not discoverable from this repository. The exact build command, build output directory, GitHub integration mechanism, Cloudflare account/project settings, route handling, and any external configuration remain unverified. Do not add, modify, or infer deployment settings from the legacy Prepros file.

**A Git push can publish changes to the live site. Never commit, push, or deploy without explicit owner approval.**

## Design and implementation conventions

### Main MVFX Studio hub

- Preserve the cinematic dark identity: near-black/navy backgrounds (including `#090b11`), subtle noise, glass-like panels, and cyan/sky accents such as `#38bdf8` and `#bae6fd`. Green is used for primary calls to action; the animated hero also cycles accent colors.
- Sora is the prominent brand typeface; Space Mono is used as an accent in the custom stylesheet. The hub's markup combines Tailwind utility classes with custom styles in `css/style.css`.
- The page uses centered, responsive content and cards. Its floating side navigation expands on hover/focus on desktop and becomes a toggleable menu on smaller screens.
- Continue using the established GSAP/ScrollTrigger patterns for page-specific reveals, Swiper for existing sliders, and the existing modal/lightbox patterns for interactive details. Check selectors and page presence before extending shared `js/script.js`.
- Maintain responsive layouts, semantic controls, keyboard interaction, and existing reduced-motion handling.

### Photography subsite

- Maintain its separate Bootstrap grid, photography-focused responsive galleries, dropdown navigation, and mobile off-canvas menu.
- It uses Josefin Sans and Roboto Mono, with Dancing Script on some pages, plus its own icon fonts and plugin styles.
- Keep gallery markup, image paths, and LightGallery/plugin initialization consistent with neighboring photography pages.

Repository formatting is specified in `.editorconfig`: UTF-8, LF line endings, two-space indentation, final newline, and trimmed trailing whitespace. Older files may have their own established formatting; avoid unrelated reformatting.

## Planned Photo Shop — future work only

The Photo Shop is a proposed new section within MVFX Studio, not a current page or feature. Do not implement it unless separately requested. The intended initial product categories are:

- Photo Books
- Canvas Prints
- Photo Prints
- Photo Calendars
- Personalised Photo Gifts
- Acrylic and other Wall Art

The concept includes customer photo uploads and an optional premium service in which MVFX Studio arranges customers' photos into a product design/layout. Saal Digital is the proposed professional printing and fulfilment partner. The owner reports having a Saal Digital Professional account, a Professional Line XT photo book, and a Saal sample/display pack.

There is **no Saal integration or ecommerce flow in the repository**. Customer uploads, Saal Photo Portal/Web Integration, customer galleries, product-design handoff, pricing/margins, checkout/payment, production, and fulfilment are planned or under investigation—not implemented or confirmed as supported. Verify Saal's current capabilities and the desired customer journey before proposing technical integration. The eventual shop is intended to be part of this website, not a separate site.

## Instructions for AI coding agents

- Inspect the relevant existing HTML, CSS, JavaScript, assets, and configuration before changing code. Verify that a feature exists rather than assuming it does.
- Preserve existing behavior and both site's separate design systems. Do not rebuild working pages unnecessarily or modify unrelated products, pages, or sections.
- Prefer the project's existing browser technologies and CDN/vendor patterns; avoid unnecessary dependencies and new frameworks.
- Keep changes scoped, preserve accessibility and responsive behavior, and ensure static asset paths and public links remain consistent.
- Test the affected behavior before recommending deployment. Be explicit about missing tests, broken build configuration, or checks that could not be run.
- Treat changes to `.github/`, Webpack, build settings, routing, and Cloudflare configuration as deployment-sensitive. Do not change deployment settings unless explicitly requested.
- Because pushes automatically trigger Cloudflare deployment, never push, publish, or deploy without explicit owner approval.
- Do not implement the future Photo Shop or claim any planned Saal capability exists without a separate request and verification.
