# Household HQ

A warm, practical home app for planning meals, building the grocery list, and keeping on top of house jobs. It's a single HTML file with no build step.

## Features

- **Plan:** a Sunday-to-Saturday week with breakfast, lunch and dinner slots, leftovers, batch sizes (½× to 3×), and a Saturday prep view.
- **Groceries:** builds the list from the week's plan, combines repeat ingredients across recipes, groups items by aisle, and has check-off, "Have it", pantry staples, extras, Copy, and a printable two-column PDF with three blank lines for later additions.
- **Recipes:** a recipe repository with import from cookbook photos, social-video screenshots or pasted text (read by Claude), categories, searchable keywords, meal-planning tags, timings, notes, optional traditional culinary context, a review queue for incomplete recipes, favorites, a photo of the finished dish on each card and recipe, and recipe-only JSON import and export.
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
| Recipe photos | Shown to everyone; editors can add, change or remove them (`assets` capability) | Not available. Cards show the category badge |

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

- Mood: a calmer sibling of the Glow-up '27 dashboard: warm, clean and practical.
- Palette: warm cream ground (`#F4EFE6`), near-black ink (`#141413`), cards tinted in the sage family (sage, olive-sage, mint, moss), sage accent (`#4D6E52`) for selected states. Muted red only for overdue items and errors, amber only for favorites and warnings. Full dark theme.
- Type: Manrope for text; Instrument Serif for page and sheet titles.
- Gradients: a soft, grainy gradient bloom (sage, butter, coral, periwinkle) behind the pages, and gentle gradients on hero cards such as today's column and the cooking panels.
- Shapes: borderless cards with 28px corners, no shadows, pill buttons and inputs, ink primary buttons.
- Logo: the folded house in white planes over a grainy gradient bloom, with a sage door. It's also the home-screen icon and favicon.
- Layout: compact header, pill tabs on wide screens and a bottom tab bar on phones.

## Data model

| Store | Path | Shape |
|---|---|---|
| Recipes | `recipes/<id>` | `{title, category, keywords[], tags[], servings, prepMinutes, cookMinutes, totalMinutes, equipment[], ingredients[{qty, unit, item, note, aisle, group?, optional?, unsure?}], steps[], notes, substitutions, storageNotes, reheatingNotes, nutritionNotes, source, sourceCredit, sourceFiles[], reviewStatus, warnings[], tcmNotes?, image?, fav, created}` (see Recipe fields) |
| Week plan | `hq/plan` | `{weeks: {"YYYY-MM-DD" (Sunday): {slots: {"<day>-<b/l/d>": recipeId or "lo:recipeId"}, batch: {recipeId: n}}}}` |
| Grocery state | `hq/list` | `{checked{}, have{}, staples[], extras[{id, text, aisle, checked}]}` |
| Maintenance | `tasks/<id>` | `{title, area, every (months), next, last, notes}` |
| Projects | `projects/<id>` | `{title, status, area, contractor, quote, notes, updates[{id, date, at, text}], created}` |

## Recipe fields

Everything beyond `title`, `servings`, `tags`, `ingredients`, `steps`, `source`, `fav` and `created` is optional, so older recipes keep working. `normRecipe()` keeps any field it doesn't recognise, and the editor rebuilds from the existing record, so warnings, `unsure` flags, source files and future fields survive edits.

- `category`: one primary category. The built-in list is in `CATS`; typing a new one in the editor adds it.
- `cuisines`: cuisine and style tags such as Asian, Chinese, French or TCM-inspired (list in `CUISINES`; others allowed). Shown on cards and filterable.
- `keywords`: lowercase search words (main ingredient, method, season). Separate from the meal-planning `tags`, which keep their meaning for the planner.
- `prepMinutes`, `cookMinutes`, `totalMinutes`: whole minutes, only when the source states them.
- `ingredients[].group` (for example "Sauce") and `ingredients[].optional` are shown in the recipe view. The grocery list ignores them and works as before. Ranges like "1–2 tbsp" go in `note` with `qty: null`.
- `source` stays a URL string. `sourceCredit` is the creator or cookbook. `sourceFiles` lists local screenshots or videos by name, hash, time, role, and how a screenshot was matched to a video (`matchMethod`, `evidence`, `confidence`). The files themselves are never copied into the app.
- `reviewStatus`: `needs-review`, `incomplete` or `ready`. `warnings` lists what needs checking. Recipes that aren't ready show a review bar with **Looks good, mark ready** (sets `ready`, clears the ingredient `unsure` flags, keeps the warnings as history and stamps `reviewedAt`) and **Edit**. The **Needs review** filter lists them.
- `nutritionNotes`: general notes only. Any numbers must be labelled as estimates with their assumptions.
- `tcmNotes`: optional, labelled "Traditional culinary context": `{nature, flavors[], season, method, rationale, source, confidence}`. It is never a health claim.
- `image`: optional photo of the finished dish, `{asset, source?}`. `asset` is an artifact asset id served at `/_blob/<asset>`; `source` records where it came from (for example `{name, at}` for a video frame, or `{name: "added in the app", at}`). Cards show it in place of the category badge and the recipe view shows it under the title; if it fails to load the badge comes back. Photos added in the app are shrunk to 1000px before upload. Recipe photos are never committed to this repo.

## Recipe import and export

**Recipes → Import or export** works in both the artifact and the browser version, because it only adds recipes.

- **Export recipes** saves `Household HQ recipes YYYY-MM-DD.json` (`{app, kind: "recipes", version: 2, recipes: [...]}`), with no plans, groceries, tasks or projects.
- **Choose recipe file** accepts that format, a plain array of recipes, or a full backup (only its recipes are read). You'll see a preview first: new recipes, recipes with the same ID (keep yours or update from the file, keeping favorites), possible duplicates by normalized title, source URL or a shared source file (skip or add), and validation notes. Nothing else in the app changes.
- Recipe data and media stay out of this repository. Keep import files and source photos outside the repo.
