# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

A personal collection of recipes written in [CookLang](https://cooklang.org) (`.cook` files).
Recipes are organized into category directories (`Breakfasts/`, `Desserts/`, `Salads/`) with a
few recipes at the top level. There is no application code — only recipe content, a Dockerfile
for CookCLI, and tooling configuration.

## CookLang syntax essentials

Recipes are Markdown-ish plain text with these constructs:

- **Header**: a metadata line at the top, e.g. `>> servings: 6`.
- **Ingredients**: `@ingredient{quantity%unit}`
  - `@olive oil{2%tbsp}` — quantity + unit
  - `@beetroots{3%medium}` — quantity + countable unit
  - `@salt{1%tsp}` — quantity + unit
  - `@water{2%cups}` — note units are lowercase and pluralized (`cups`, `bottles`, `cans`)
  - `@eggs{3}` — quantity only
  - `@profiteroles` — ingredient only, no braces (to taste / as needed)
  - `@olive oil{}` — empty braces when only emphasis is needed
- **Timers**: `~{10%minutes}` (optionally with a label: `~chop{5%minutes}`)
- **Cookware**: `#large soup pot{}`
- **Free-form text**: everything else is natural-language instructions.

## Conventions used in this repo

- **File naming**: one recipe per file, filename is the recipe title with spaces,
  e.g. `Neapolitan Pizza.cook`. Place files in the matching category directory when one exists
  (create new category directories for new categories, capitalized plural: `Breakfasts/`, `Desserts/`).
- **Units**: always lowercase; use `%tsp`, `%tbsp`, `%g`, `%ml`, `%cups`, `%cans`, `%medium`,
  `%items`, `%small`, `%bottles`, `%bags`, etc.
- **Ingredient names** should match entries in `.cooklang/aisle.conf` so shopping lists
  categorize correctly. When adding a new ingredient, add it to the appropriate aisle section
  in `.cooklang/aisle.conf` (aisles: `fruit and veg`, `milk and dairy`, `meat and seafood`,
  `breads and baked goods`, `tinned goods and baking`, `packaged goods, pasta and sauces`,
  `dried herbs and spices`, `oils and dressings`).
- Keep instructions as plain paragraphs, one step group per paragraph.
- Images may accompany a recipe (e.g. `Breakfasts/Easy Pancakes.jpg`).

## Tooling

CookCLI (`cook`) is the main tool:

```sh
cook recipe read "Root Vegetable Tray Bake.cook"   # read/validate a recipe
cook shopping-list "Neapolitan Pizza.cook" ...      # generate shopping list
cook server                                        # browse recipes at http://127.0.0.1:9080
```

- The `Dockerfile` builds an Alpine image with CookCLI v0.8.0 (x86_64 linux binary) at
  `/app/CookCLI/cook`.
- Aisle configuration lives in `.cooklang/aisle.conf`.
- Docs: <https://cooklang.org/docs/spec/> (syntax) and <https://cooklang.org/docs/best-practices/>.

## Working in this repo

- Do **not** modify existing recipes without being asked; changes are owner-approved
  (see `CODEOWNERS`).
- When editing a recipe, run `cook recipe read <file>` afterward to validate if CookCLI is available.
- Prefer adding recipes with correct aisle-matching ingredient names over prose-heavy plain text.