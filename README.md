# Household HQ

A warm, practical home app for planning meals, building the grocery list, and keeping on top of house jobs. It's a single HTML file with no build step.

## Features

- **Plan:** a Sunday-to-Saturday week with breakfast, lunch and dinner slots, leftovers, batch sizes (½× to 3×), and a Saturday prep view.
- **Groceries:** builds the list from the week's plan, combines repeat ingredients across recipes, groups items by aisle, and has check-off, "Have it", pantry staples, extras, Copy, and a printable two-column PDF with three blank lines for later additions.
- **Recipes:** a recipe box with import from cookbook photos, social-video screenshots or pasted text (read by Claude), a review step for lines Claude was unsure about, tags, search, and favorites.
- **House:** a due-soon list, recurring maintenance with a ✓-to-reschedule button, a project board (Ideas → Quoting → Scheduled → In progress → Done) with contractor, quote, details and a dated updates log.

## Running it

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

### Where it runs and what works

| Feature | As a Claude artifact | Standalone (browser / GitHub Pages) |
|---|---|---|
| Data storage | Synced across devices (artifact `db`) | This browser only (`localStorage`) |
| Recipe import with Claude | Yes (`sample` capability with images) | Not available. Use "Enter by hand" |
| PDF export | Yes (`downloads` capability) | Yes (direct browser download) |

The app checks for `window.claude` and falls back automatically.

## Design

- Mood: warm and homey, grown-up rather than cute.
- Palette: heritage house colors, sage `#8A9A7B`, deep brown `#4B3A2F`, rose brick `#B07A5A`, bronze `#3E4A47` on warm white `#F4F1EA`, with a full dark theme.
- Type: Delius for the app title and section headings only, Source Sans 3 for everything else.
- Texture: faint paper grain, soft card shadows, rounded corners. No gingham or illustrations.

## Data model

| Store | Path | Shape |
|---|---|---|
| Recipes | `recipes/<id>` | `{title, servings, tags[], ingredients[{qty, unit, item, note, aisle}], steps[], source, fav, created}` |
| Week plan | `hq/plan` | `{weeks: {"YYYY-MM-DD" (Sunday): {slots: {"<day>-<b/l/d>": recipeId or "lo:recipeId"}, batch: {recipeId: n}}}}` |
| Grocery state | `hq/list` | `{checked{}, have{}, staples[], extras[{id, text, aisle, checked}]}` |
| Maintenance | `tasks/<id>` | `{title, area, every (months), next, last, notes}` |
| Projects | `projects/<id>` | `{title, status, area, contractor, quote, notes, updates[{id, date, at, text}], created}` |
