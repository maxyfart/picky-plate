# Picky plate

A recipe finder and grocery helper for people who don't eat most vegetables, or only eat them in certain forms.

Website: https://maxyfart.github.io/picky-plate/

It works as five steps, with Back and Next at the bottom of the screen:

1. **Veg rules:** set each vegetable to never, any way, or only in certain forms: powdered, blended smooth, minced in, cooked in then taken out, roasted, fried, soft pieces or raw. Save a set of rules under a name and switch between sets.
2. **Meal:** pick breakfast, lunch, dinner, dessert or snacks. Each tile shows how many recipes fit you.
3. **Recipes:** 52 built-in recipes plus your own. Filter by meal, main protein, small or big meal, easy, medium or hard, and time. Each one is marked as fitting, fitting with a swap (for example onion powder instead of diced onion), or not fitting.
4. **Plan:** put recipes on the next 7 days, or let it fill the empty days with ones that fit.
5. **Shop:** send the plan to a shopping list grouped by aisle, with your swaps already made. Pantry staples you always have (oil, salt, flour and so on) are left off.

Also:

- **Your own recipes:** paste a recipe's text, or use the "Add to Picky plate" button from a recipe website, or type it in. Each vegetable is checked against your rules and swapped where it can be. You can add a photo; it stays on your device.
- **Cook mode:** one step at a time in big text, and the screen stays on.
- **Find food:** live search of real Australian supermarket products. Each product's ingredient list is checked against your rules, and every result links to a search at Woolworths, Coles and Aldi. Below the search are 45 dishes from around the world, some of them unusual, filtered to the ones that suit you.
- **Ask Claude:** get new ideas that follow your rules, check a recipe you found, or have one rewritten to fit. Only inside Claude.

## The "Add to Picky plate" button

It's a bookmark that runs on the recipe page you're looking at. On the Recipes page, tap "Add your own recipe", then open "Import from recipe websites in one tap" for steps for iPhone, Android and computers.

Most big recipe sites publish their recipes in a standard format that the button reads directly. If a site doesn't, the button sends the page's text instead, and you tidy it up before saving.

## Where the product data comes from

Woolworths, Coles and Aldi don't offer a public way for other apps to read their catalogues, and their terms don't allow copying them. Product search uses [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products that anyone can add to. That means:

- No prices or specials. Use the store links for those.
- Not every product is there, and some have no ingredient list yet. Those are checked by name only and marked as such.
- Lists are typed in or read from photos by volunteers, so they can be wrong. Always check the pack.

If a product is missing, you can add it with the Open Food Facts phone app by scanning the barcode and photographing the ingredients. It then shows up here for everyone.

## How it runs

The whole app is one file, `index.html`.

- **As a website** (GitHub Pages): live product search and photos work. Rules, recipes, plan and lists are saved in that browser only, so they don't move between your phone and computer. Ask Claude is off.
- **As a Claude artifact:** rules, recipes, plan and lists are saved to your Claude account and Ask Claude works. Live product search doesn't, because pages inside Claude can't reach other websites.

Not affiliated with Woolworths, Coles, Aldi or Open Food Facts. The store links open a search on each store's own website.
