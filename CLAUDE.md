# Working on Household HQ

- Everything lives in `index.html`: CSS in `<style>` blocks, one `<script>` at the end. Keep it a single self-contained file with no build step.
- Escape all user and Claude-provided text with `esc()` before it goes into HTML.
- Persistence goes through `write(path, fn)`. It queues one write at a time per document in artifact `db` mode and saves to `localStorage` otherwise. Don't write from render code.
- Rendering: `render()` rebuilds `#main` for the current tab (`vPlan`, `vList`, `vRecipes`, `vHouse`). Pop-up sheets are built by `s*()` functions into `#shb`. Clicks are handled by one listener that switches on `data-act`.
- Keep the design direction: "Clay and sand" (chosen Dec 2026), calm and phone-first. Warm sand ground (`--bg` #F6EEE6), flat with no background gradient or grain, and dark brown ink (`--ink` #2A1D16), with a matching dark theme through `light-dark()`. Manrope for text and Instrument Serif (`--serif`) for page and sheet titles only; counts and numbers use Manrope. Terracotta (`--co`) marks selected and active states; `--pk` is for overdue and errors only and `--gold` for favorites and warnings. Gradients use `--g1` apricot, `--g2` honey, `--g3` rose, `--g4` olive, and appear only on the gradient header (`.hero`, the same apricot-honey-rose gradient on every tab), the project stage tiles, recipe badges and sheets. Everything else is flat: lists, cards and summaries. Borderless cards with large corners (`--r` 28px, `--rs` 18px), no shadows, pill buttons and inputs, ink pills for primary actions. Keep the tab bar and the folded-house logo.
- Keep screens calm: one "+ Add" per tab that opens a chooser sheet, secondary row actions behind a ⋯ menu or in the item's sheet rather than repeated on every row, filters in a sheet with active filters shown as removable chips, and no information shown twice on one screen.
- Mobile first: 44px tap targets, 16px inputs, and layouts that work at 360px wide. Under 700px the tabs are a fixed bottom bar, so keep `#main`'s bottom padding and respect `env(safe-area-inset-*)`.
- Recipes go through `normRecipe()`, which keeps unknown fields. Never rebuild a recipe from scratch on save: start from the existing record. Recipe import merges into `recipes/` only and must never replace plans, groceries, tasks or projects.
- Don't commit recipe data, import files or recipe media to this public repo.
- Check the script after edits:
  `python3 -c "import re;h=open('index.html').read();open('/tmp/a.js','w').write(re.findall(r'<script>(.*?)</script>',h,re.S)[-1])" && node --check /tmp/a.js`
