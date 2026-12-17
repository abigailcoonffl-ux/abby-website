# Abby Coon — BYU Web Development Project

A four-page personal site using static HTML, CSS and JavaScript (no build step). The design uses a modern blush-pink palette and the Utah adventure theme Abby selected. The Adventure Passport is based on Abby's earlier adventure challenge concept, adapted to a small local-only app. AI-generated illustrative mountain and snowboard photographs are packaged locally; they are not photos of Abby.

## Pages
- `index.html`: professional personal homepage
- `resume.html`: organized, printable HTML résumé
- `scratch.html`: independently styled from-scratch page about Utah adventures and snowboarding; links to all pages and the app
- `app.html`: single-file Adventure Passport app with filters, a challenge picker, digital passport stamps, points, optional notes, badges and local browser storage
- `assets/site.css`: professional pages' custom stylesheet
- `assets/scratch.css`: independent from-scratch CSS

## Publish to GitHub Pages
1. Unzip the download on your computer.
2. Sign in at https://github.com/ and create a **public** repository (e.g., `abby-personal-site`). Public repositories and Pages sites can be viewed by anyone. Review your résumé and personal details before publishing.
3. Open the repository and select **Add file > Upload files**. Inside the extracted folder, select the four HTML files and the `assets` folder (upload its contents with their folder structure preserved). You may also include this README. The repository root must contain `index.html`, not another nested folder. Commit the files.
4. Go to **Settings > Pages**. Under Build and deployment, select **Deploy from a branch**, the `main` branch, and `/ (root)`; save. Wait until GitHub shows the published URL.
5. Open the published URL and navigate to `scratch.html`. Copy its complete HTTPS address from the address bar. That is the URL the assignment asks for. For example: `https://YOUR-GITHUB-USERNAME.github.io/abby-personal-site/scratch.html` (replace the username and repository name).
6. Test every page and external link, click the YouTube play button, and interact with the Tableau dashboard. Verify the link from a signed-out/private browser or a separate device.

## Assignment checklist
- Professional readable pages and HTML résumé: `index.html` and `resume.html`.
- Independent HTML page (no Bootstrap content): `scratch.html`.
- Nested unordered list inside an ordered list: adventure bucket list, scratch page.
- At least one non-Bootstrap image: local snowboard photo.
- Embedded YouTube: REI's *How to Snowboard*, video ID `SqpVHk2O778`.
- On-page anchors: jump to dashboard and back to top.
- Custom background, font color, font family, more than four custom styles, and three or more styled positioning divs: `assets/scratch.css` and `scratch.html`.
- Embedded interactive Tableau: Greg Emmerich's *Top Ski Resorts* dashboard. Historical data, not a current snow report.
- Navigation back to professional site, resume, and app: scratch page nav, lower page links.
- Single-file web app: `app.html`.
- Hosting: not accomplished until you publish and verify the public URL.
- Graduate extra page: not included because the stated context is undergraduate studies.

## Make this project your own before submitting
The site is an AI-assisted starter based on the design and adventure-app decisions you supplied. The course specifically evaluates your own from-scratch HTML/CSS work and your collaboration and iteration on the app. Review the files and make meaningful personal changes before submitting. Suggested changes:
- Replace the introductory text with your own words and add or remove a real item from your adventure bucket list.
- Edit a color or spacing in `assets/scratch.css` and observe its effect.
- Revise the résumé to make sure every detail is accurate and add actual dates if desired.
- Add or change a challenge inside the `challenges` array in `app.html`; change the points values or badges if you want. Test your modifications and the app's filters and saved stamps.
- Keep the actual chat interaction as evidence if the instructor requests it.

Answer the self-assessment questions honestly based on your own contribution and what actually works in the final hosted version. Do not claim full hosting, interactivity, authorship, or testing that you have not completed. No contact information is included by default.
