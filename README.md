# Picky plate

A recipe finder and grocery helper for people who don't eat most vegetables, or only eat them in certain forms.

Website: https://maxyfart.github.io/picky-plate/

- **Veg rules:** set each vegetable to never, any way, or only in certain forms: powdered, blended smooth, minced in, cooked in then taken out, roasted, fried, soft pieces or raw.
- **Find food:** live search of real Australian supermarket products. Each product's ingredient list is checked against your rules, and every result links to a search at Woolworths, Coles and Aldi. Below the search are 45 dishes from around the world, some of them unusual, filtered to the ones that suit you.
- **Recipes:** 44 built-in recipes, each marked as fitting, fitting with a swap (for example onion powder instead of diced onion), or not fitting.
- **Shopping:** add a recipe's ingredients to a list grouped by aisle, with your swaps already made, or add items from about 190 common Australian products.
- **Ask Claude:** get new ideas that follow your rules, check a recipe you found, or have one rewritten to fit. Only inside Claude.

## Where the product data comes from

Woolworths, Coles and Aldi don't offer a public way for other apps to read their catalogues, and their terms don't allow copying them. Product search uses [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products that anyone can add to. That means:

- No prices or specials. Use the store links for those.
- Not every product is there, and some have no ingredient list yet. Those are checked by name only and marked as such.
- Lists are typed in or read from photos by volunteers, so they can be wrong. Always check the pack.

If a product is missing, you can add it with the Open Food Facts phone app by scanning the barcode and photographing the ingredients. It then shows up here for everyone.

## How it runs

The whole app is one file, `index.html`.

- **As a website** (GitHub Pages): live product search and photos work. Rules and lists are saved in that browser. Ask Claude is off.
- **As a Claude artifact:** rules and lists are saved to your Claude account and Ask Claude works. Live product search doesn't, because pages inside Claude can't reach other websites.

Not affiliated with Woolworths, Coles, Aldi or Open Food Facts. The store links open a search on each store's own website.
