# recipes

Personal recipe pages for Tim Rechin, published with GitHub Pages so they can be imported into MyFitnessPal and reused by other tools.

## How to import

On the MyFitnessPal website or English-language app, create a recipe and choose **Add from the Web**. Paste the recipe page URL (for example, `https://designgrappler.github.io/recipes/chicken-blt-pasta-salad/`). MyFitnessPal matches each ingredient line to its food database and calculates nutrition from those matches. A test on [test/](test/) showed that schema.org nutrition is ignored: the dummy page declared 9999 calories, and MyFitnessPal calculated 216 calories from `100 g chicken breast, raw` and `1 tsp olive oil`.

Ingredient lines are written in grams with clear food names, one item per line, so they are easier to match.

## What’s on the site

- [index.html](index.html) — list of meal-plan recipes
- One folder per recipe, with `index.html` (visible recipe plus schema.org Recipe JSON-LD)
- [recipes/](recipes/) — machine-readable JSON for each recipe (`name`, servings, gram ingredients, Paprika macros, source, plus conversion notes)
- [test/](test/) — dummy importer test page (left unchanged)

Nutrition is per serving in MyFitnessPal’s order (calories, fat, carbs, protein), copied from Paprika’s nutritional_info field (one standard block per recipe); the blackened chicken tenders use a best estimate from the ingredients. JSON-LD nutrition comes from the same values, but MyFitnessPal ignores it. Instructions are short original summaries, not copies of the source. Each page credits the original URL.

These pages currently cover the eight recipes in the Paprika category **Tim meal plan**.
