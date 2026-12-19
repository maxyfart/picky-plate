# Picky plate

A recipe finder and grocery helper for people who don't eat most vegetables, or only eat them in certain forms.

Website: https://maxyfart.github.io/picky-plate/

Every recipe is made for you before you see it:

- **Cooking for one:** amounts are worked out for 1 person by default. Change it to anywhere from 1 to 6 people. Baking (brownies, cookies, banana bread and so on) stays as a full batch and says how much it makes.
- **Veg you don't eat are just left out.** They come off the ingredient list, the method is rewritten without them, and the name changes if needed (a BLT becomes a bacon sandwich). Where your rules allow a different form, it swaps instead, for example onion powder instead of diced onion.
- **Dishes built on a vegetable you don't eat** (pumpkin soup, guacamole, sweet potato fries) are hidden. You can still show them.

It works as three steps, with a Next button at the bottom of the screen:

1. **Pick:** tap every recipe you'd eat and it goes in your bank. Tap again to take it out, or tap "See recipe" to read it first. Filter by meal (breakfast, lunch, dinner, dessert, snacks), main protein, small or big meal, effort and time.
2. **Plan:** fill the next 7 days from your bank in one tap, or tap + on a recipe to put it on the next free day. "Fewest things to buy" picks 5 or 7 dinners that share ingredients but don't repeat the same protein more than twice, so you buy fewer things and still eat something different each night.
3. **Shop:** your shopping list is made from the plan automatically. Everything is added up by item (for example 430 g of chicken across three meals) and grouped by aisle. Each item has a Find button for Woolworths, Coles or Aldi. Pantry staples you always have (oil, salt, flour and so on) are left off.

"My veg" is where you set each vegetable to never, any way, or only in certain forms: powdered, blended smooth, minced in, cooked in then taken out, roasted, fried, soft pieces or raw. You can save a set of rules under a name and switch between sets.

Also:

- **Your own recipes:** paste a recipe's text, use the "Add to Picky plate" button on a recipe website, or type it in. It's made to suit you the same way, and it goes straight in your bank. You can add a photo; it stays on your device.
- **Make my own version:** copy any built-in recipe, already made for you, and change it.
- **Cook mode:** one step at a time in big text, and the screen stays on.
- **Find food:** live search of real Australian supermarket products. Each product's ingredient list is checked against your rules, and every result links to a search at Woolworths, Coles and Aldi. Below the search are 45 dishes from around the world, some of them unusual, filtered to the ones that suit you.
- **Ask Claude:** get new ideas that follow your rules. Only inside Claude.

The method rewrite is automatic. It reads well for the built-in recipes, but on a recipe you add yourself a sentence can come out a little odd, so give it a quick read. Amounts are rounded to sensible kitchen measures.

## The "Add to Picky plate" button

It's a bookmark that runs on the recipe page you're looking at. On the Pick page, tap "Add your own recipe" at the bottom, then open "Import from recipe websites in one tap" for steps for iPhone, Android and computers.

Most big recipe sites publish their recipes in a standard format that the button reads directly. If a site doesn't, the button sends the page's text instead, and you tidy it up before saving.

## Where the product data comes from

Woolworths, Coles and Aldi don't offer a public way for other apps to read their catalogues, and their terms don't allow copying them. Product search uses [Open Food Facts](https://world.openfoodfacts.org), a free, open database of food products that anyone can add to. That means:

- No prices or specials. Use the store links for those.
- Not every product is there, and some have no ingredient list yet. Those are checked by name only and marked as such.
- Lists are typed in or read from photos by volunteers, so they can be wrong. Always check the pack.

If a product is missing, you can add it with the Open Food Facts phone app by scanning the barcode and photographing the ingredients. It then shows up here for everyone.

## How it runs

The whole app is one file, `index.html`.

- **As a website** (GitHub Pages): live product search and photos work. Your rules, bank, plan and lists are saved in that browser only, so they don't move between your phone and computer. Ask Claude is off.
- **As a Claude artifact:** your rules, bank, plan and lists are saved to your Claude account and Ask Claude works. Live product search doesn't, because pages inside Claude can't reach other websites.

Not affiliated with Woolworths, Coles, Aldi or Open Food Facts. The store links open a search on each store's own website.
