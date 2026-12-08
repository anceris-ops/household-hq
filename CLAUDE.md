# Working on Household HQ

- Everything lives in `index.html`: CSS in `<style>` blocks, one `<script>` at the end. Keep it a single self-contained file with no build step.
- Escape all user and Claude-provided text with `esc()` before it goes into HTML.
- Persistence goes through `write(path, fn)`. It queues one write at a time per document in artifact `db` mode and saves to `localStorage` otherwise. Don't write from render code.
- Rendering: `render()` rebuilds `#main` for the current tab (`vPlan`, `vList`, `vRecipes`, `vHouse`). Pop-up sheets are built by `s*()` functions into `#shb`. Clicks are handled by one listener that switches on `data-act`.
- Keep the design direction: modern, clean and calm. White and soft-gray surfaces, near-black ink, one sage accent (`--co`, with `--coS` for soft fills and `--on` for text on the accent). `--pk` is for overdue and errors only and `--gold` is for favorites and warnings. Geist for all text. Flat cards with 1px `--line` borders, 12px corners and very light shadows. The logo is the folded house: four flat planes in three sage tones (`--lg1` to `--lg3`) on a light tile (`--lgT`), with a door cut-out. Avoid decoration, illustrations, textures and extra accent colors.
- Mobile first: 44px tap targets, 16px inputs, and layouts that work at 360px wide. Under 700px the tabs are a fixed bottom bar, so keep `#main`'s bottom padding and respect `env(safe-area-inset-*)`.
- Recipes go through `normRecipe()`, which keeps unknown fields. Never rebuild a recipe from scratch on save: start from the existing record. Recipe import merges into `recipes/` only and must never replace plans, groceries, tasks or projects.
- Don't commit recipe data, import files or recipe media to this public repo.
- Check the script after edits:
  `python3 -c "import re;h=open('index.html').read();open('/tmp/a.js','w').write(re.findall(r'<script>(.*?)</script>',h,re.S)[-1])" && node --check /tmp/a.js`
