# Working on Household HQ

- Everything lives in `index.html`: CSS in `<style>` blocks, one `<script>` at the end. Keep it a single self-contained file with no build step.
- Escape all user and Claude-provided text with `esc()` before it goes into HTML.
- Persistence goes through `write(path, fn)`. It queues one write at a time per document in artifact `db` mode and saves to `localStorage` otherwise. Don't write from render code.
- Rendering: `render()` rebuilds `#main` for the current tab (`vPlan`, `vList`, `vRecipes`, `vHouse`). Pop-up sheets are built by `s*()` functions into `#shb`. Clicks are handled by one listener that switches on `data-act`.
- Keep the design direction: warm and homey but grown-up. Use the heritage palette tokens in `:root` (`--co` sage, `--pk` rose brick, `--tl` bronze, `--or` deep brown, `--gold`), Delius for the title and section headings only, Source Sans 3 for everything else. Avoid cute decoration.
- Mobile first: 44px tap targets, 16px inputs, and layouts that work at 360px wide.
- Check the script after edits:
  `python3 -c "import re;h=open('index.html').read();open('/tmp/a.js','w').write(re.findall(r'<script>(.*?)</script>',h,re.S)[-1])" && node --check /tmp/a.js`
