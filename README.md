# KCD2 Alchemy Codex

A single-file, offline-friendly potion recipe reference for **Kingdom Come: Deliverance II**, designed to sit on a second monitor while you play. Search by name or ingredient, filter by liquid base, or select what's in your inventory to see which potions you can brew right now.

![type](https://img.shields.io/badge/type-static%20HTML-blue) ![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

## How to use it

1. Download `kcd2-potion-recipes.html` (or clone this repo).
2. Open the file in any web browser — no install, no server, no internet connection required.
3. Drag the browser window to your second monitor and keep it open while you play.

**Features:**
- **Search bar** — filters recipes live by name or ingredient as you type.
- **Liquid base filters** — narrow the list to Water, Wine, Oil, or Spirits potions.
- **My Pantry** — click to expand a list of all 26 ingredients. Select whatever you're currently carrying, and the list filters down to only the potions you have everything for. Useful for deciding what to brew without flipping through your in-game alchemy book.

All 27 known recipes are included, with the liquid base, exact ingredients, and full step-by-step brewing instructions (boil order, grinding, turns, distillation).

## How this was built

This page was generated with the help of **Claude** (an AI assistant by Anthropic), based on a request to turn a recipe guide into a simplified, searchable reference page for second-screen use.

**Source of the recipe data:** [All Kingdom Come Deliverance 2 Potion Recipes — Patch Crazy](https://patchcrazy.co.uk/all-kingdom-come-deliverance-2-potion-recipes/), written by Harry S. The original article was condensed down to just the liquid base, ingredients, and brewing steps for each potion — flavor text, lore, and screenshots were left out by design.

**What the AI did:**
- Extracted and reformatted the recipe data from the source article into a simplified list.
- Built the standalone HTML/CSS/JS page (search, filters, "My Pantry" multi-select) from scratch.
- No external libraries or frameworks are used — it's plain HTML, CSS, and JavaScript in a single file.

**What wasn't independently verified:** the underlying recipe data (ingredient quantities, boil counts, liquid bases) reflects what was published in the source article at the time it was fetched, and hasn't been re-verified against the live game. Brewing mechanics in KCD2 can also vary slightly with patches. If something doesn't line up in-game, the recipe book in-game is always the authority — consider filing an issue or PR here if you spot a discrepancy.

## Contributing

Found an outdated or incorrect recipe? Open an issue or submit a PR with the corrected ingredients/steps and, ideally, a source (in-game screenshot or patch note).

## License

Feel free to use, modify, and share this freely. The recipe data itself originates from the Patch Crazy article linked above; please credit them if you redistribute the data independently of this tool.
