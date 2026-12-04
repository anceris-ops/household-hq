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

### Your data: backup and moving between versions

The **Your data** button in the header shows what's saved and has **Export backup**, which saves everything (recipes, plans, grocery list, tasks, projects) as `Household HQ backup YYYY-MM-DD.json`. It works in both versions.

**Load a backup** only appears in the browser version. It shows what's in the file and asks before replacing anything. It's turned off in the Claude artifact so synced data can't be overwritten by mistake.

To move your data to the browser version: export a backup in the artifact, open the Pages site, then Your data → Choose backup file → Replace my data. The two versions don't sync after that.

## Publishing on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute or two the site is at `https://anceris-ops.github.io/household-hq/`.

The `.nojekyll` file tells Pages to serve `index.html` as-is. The site is public, but data never leaves the browser it was entered in.

On a phone, open the site and use **Add to Home Screen** (Share menu on iPhone, ⋮ menu in Chrome on Android). The app opens full screen with its own icon. Browser storage can still be cleared, so export a backup now and then.

## Design

- Mood: modern, clean and calm. A well-made utility app, not a decorated one.
- Palette: white and soft gray surfaces, near-black ink, and one sage accent (`#4D6E52`, `#94B99A` in dark mode). Muted red is only for overdue items and errors, and amber is only for favorites and warnings. Full dark theme.
- Type: Geist for everything.
- Logo: the folded house, a house built from four flat planes in three sage tones on a light tile. It's also the home-screen icon and favicon.
- Layout: compact header, segmented tabs on wide screens and a bottom tab bar on phones, flat cards with 1px borders and 12px corners.

## Data model

| Store | Path | Shape |
|---|---|---|
| Recipes | `recipes/<id>` | `{title, servings, tags[], ingredients[{qty, unit, item, note, aisle}], steps[], source, fav, created}` |
| Week plan | `hq/plan` | `{weeks: {"YYYY-MM-DD" (Sunday): {slots: {"<day>-<b/l/d>": recipeId or "lo:recipeId"}, batch: {recipeId: n}}}}` |
| Grocery state | `hq/list` | `{checked{}, have{}, staples[], extras[{id, text, aisle, checked}]}` |
| Maintenance | `tasks/<id>` | `{title, area, every (months), next, last, notes}` |
| Projects | `projects/<id>` | `{title, status, area, contractor, quote, notes, updates[{id, date, at, text}], created}` |
