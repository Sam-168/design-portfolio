# Samukelo Ndlela — Design portfolio

A responsive HTML, CSS and JavaScript portfolio with 13 restaurant prototype screens, 16 Gumtree UI designs and selected frontend projects, including eLokshin Cravings.

## Edit and preview

Edit `index.html`, `styles.css` and `script.js` at the project root. Screen assets are embedded in the JavaScript so the site does not need a separate image folder. The original restaurant prototypes still use remote fonts, Tailwind and food imagery.

After edits, copy those three files to `dist/` before publishing. Preview with `python -m http.server 8765 --directory dist` and open http://localhost:8765.

## Netlify setup

Import this repository into your Netlify account. Leave the build command empty and use `dist` as the publish directory. The included `netlify.toml` provides that setting. No environment variables are needed. The final deployment is user-controlled.

Restaurant screens are visual prototypes with sample content. The Gumtree screens are an independent interface study.
