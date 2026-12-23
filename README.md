# Acadexa

A static site. No build step, no dependencies.

## Deploy

Push this folder to a GitHub repo, then import that repo at vercel.com.
Vercel detects it as a static site and serves `index.html` at the root.

Any future push to the main branch redeploys automatically.

## Editing

Everything lives in `index.html`: styles in the `<style>` block at the top,
content arrays and page templates in the `<script>` block at the bottom.

- `E` — extracurriculars (name, description, eligibility, grades, skills, start, preparation, competition, tip)
- `G` — guidance articles (title, category, body)
- `R` — study resources (empty until real ones are added)
- `P` — marketplace products (empty until real ones are added)

Pages are hash routes: `#home`, `#academics`, `#extracurriculars`,
`#resources`, `#roadmap`, `#guidance`.
Acadexa deployment test.
