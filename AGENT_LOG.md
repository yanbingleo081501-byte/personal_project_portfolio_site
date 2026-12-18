# AI Agent Development Log — Irene Zhao Personal Portfolio

**Date:** December 17, 2026 (Central Time)  
**Tools:** ChatGPT and Codex Cloud (AI-assisted planning, implementation, iteration, and review); GitHub and GitHub Pages (version control and publishing).  
**Public portfolio:** https://yanbingleo081501-byte.github.io/personal_project_portfolio_site/

This retrospective log summarizes actual development rounds from the repository's commit and pull request history and the portfolio review. Requests are paraphrased, not presented as verbatim prompts. The AI tools helped with implementation and presentation; I supplied the portfolio content and design direction, reviewed previews, requested revisions, and approved the versions for publication.

## Development rounds

### 1. Publish the initial portfolio
- **Request / goal:** Establish the static portfolio site and replace the placeholder homepage with the approved portfolio.
- **AI-assisted changes:** Configured GitHub Pages for plain HTML and implemented a standalone `index.html` with embedded visual assets, navigation, typography, galleries, and interactive controls.
- **Checked / changed:** The PR records that the committed HTML matched the approved HTML byte for byte. The site was subsequently verified to load at its public URL.
- **Evidence:** Setup commits `01e8ec4` and `10141c3`; [PR #1](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/1), implementation commit `6813b7a`. Merged into main.

### 2. Refine the visual design and portfolio structure
- **Request / goal:** Simplify the design with a soft blush-and-white theme, improve the presentation of professional projects, and organize education and career goals.
- **AI-assisted changes:** Updated the illustrated hero, four project detail views, expandable education and career milestones, and contact links.
- **Checked / changed:** Reviewed and approved the preview; the PR records byte-for-byte verification of the committed HTML against that preview.
- **Evidence:** [PR #2](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/2), commit `32a39a3`. Merged into main.

### 3. Refine the vintage diary hero and ornamental frame
- **Request / goal:** Use the supplied diary illustration as a large hero visual while maintaining the portfolio's pink-and-white aesthetic and a decorative frame.
- **AI-assisted changes:** Embedded the diary illustration across the hero and introduced floral framing designed to simplify on smaller screens.
- **Checked / changed:** Approved the revised visual treatment; the PR records that the committed HTML matched the approved preview byte for byte. Full mobile behavior remains to be independently tested.
- **Evidence:** [PR #3](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/3), commit `cd4ac9f`. Merged into main.

### 4. Make the email contact accessible
- **Request / goal:** Replace an email interaction that did not work as intended with a reveal-and-copy option.
- **AI-assisted changes:** Added an Email Me button that reveals the email address, a Copy Email control with success feedback, and fallback copying instructions; retained the LinkedIn link.
- **Checked / changed:** The PR records byte-for-byte verification against the approved preview. During the later live-site review, Email Me was clicked and confirmed to reveal the expected address and copy control. Clipboard copying itself was not independently tested in that review.
- **Evidence:** [PR #4](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/4), commit `653e3ed`. Merged into main.

### 5. Improve the creative galleries and typography
- **Request / goal:** Display the Maximalism, Optical Illusion, and Photography Collection images as overlapping, fanned cards with interactive enlargement and navigation. Improve heading hierarchy without adding ornament to every section title.
- **AI-assisted changes:** Implemented independent card-fan galleries, lightbox controls with keyboard and swipe support, and revised Hobbies heading typography while keeping the main section headings unframed.
- **Checked / changed:** The PR records that the committed HTML matched the approved Clean Headings preview byte for byte. The subsequent live review opened an artwork, advanced to the next image, opened the photography gallery, and confirmed that the art and photography images loaded. Keyboard and touch-swipe behavior still need dedicated testing.
- **Evidence:** [PR #5](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/5), commit `34ef5c9`. Merged into main.

### 6. Expand professional case studies
- **Request / goal:** Make the four professional projects more substantial and useful to a recruiter, including team-level results and clearly identifying my own contributions. Use actual project materials rather than invented results.
- **AI-assisted changes:** Expanded Chicago Coffee Shop Site Selection, Chicago Airbnb Pricing Model, College Town Home Sales, and AWG AI Assistant with project context, business questions, sources, methods, findings, and contributions. Included case-study visuals, a zoomable Agent Workbench screenshot, and the relative link to the included interactive Airbnb calculator.
- **Checked / changed:** The PR records that both committed HTML files matched the approved website ZIP byte for byte. All four View Project dialogs were opened on the live site, and the publicly hosted Airbnb calculator was opened successfully.
- **Evidence:** [PR #6](https://github.com/yanbingleo081501-byte/personal_project_portfolio_site/pull/6), commit `1b2f010`; merge commit `e3c128b`. Merged into main.

## Final review and remaining checks

A live-site review on December 17 confirmed the public portfolio loads, the repository is public, the repository About section contains the published URL, and the six development PRs are merged. The site displays the five main sections, four professional case-study cards with details, creative collections and dessert recipe entries, the email reveal, and the LinkedIn and project links. Art and photography gallery images loaded after navigation.

The review also found an inconsistency between the Chicago Airbnb cover (5,883 listings and approximately 0.71 R²) and the deployed calculator (5,803 listings and R² approximately 0.72). That discrepancy is documented here as open; it should be corrected and verified against the source model. The review did not successfully establish a true mobile viewport, so mobile responsiveness remains to be verified. External links were inspected but not all destinations were exercised.

Any further fixes, testing results, or design revisions should be appended to this log only after they actually occur. Do not record unperformed tests as passed.

## Accuracy and responsive review — PR #7

- Corrected the Airbnb cover image and alt text to 5,803 listings and R² ≈ 0.72. The bundled calculator matches the uploaded HTML byte for byte and reports 0.720730339. Retained the separate prototype figures in the version note.
- Compared key claims with the coffee team presentation, Airbnb calculator and README, housing explorer and sales CSV, and AWG documentation and Workbench capture. Recalculated housing counts and Athens means and medians. No other discrepancy confirmed.
- Tested Chromium at 320, 390, 768 and 1440 px, including mobile touch emulation at the two narrowest widths. Navigation, hero links, timeline toggles, project cards, all four ten-section dialogs, visual enlargement, closing, dessert zoom and email reveal/copy passed. Verified clipboard contents. No page or project dialog horizontal overflow. Intro text measured 15–17 px and card text 16 px. Navigation labels fit but reach 10 px at 320 px.
- Opened all 16 gallery cards at 320, 390 and 1280 px. Tested previous/next, keyboard, close and mobile swipes. The linked calculator opened at all four main widths and changed from $305 to $338 when adding a bedroom.
- Verified new-tab requests for the housing explorer, data dictionary, Shelf Talk and LinkedIn at 390 and 1440 px. The GitHub data dictionary returned HTTP 200. The network proxy denied connections to GitHub Pages, Hugging Face and LinkedIn (403), so live destination availability remains unverified for those three links.
