# AI collaboration instructions

## Purpose

Maintain a lightweight, trustworthy personal cookbook. Markdown files in this repository are the source of truth for saved recipes. Do not introduce application code, dependencies or a database unless explicitly requested.

## Reading and discussing recipes

- Read the recipe index and relevant saved recipe before answering requests to repeat, retrieve or modify a dish.
- Distinguish the saved recipe from proposed changes. Do not silently substitute ingredients, quantities, timings or cooking methods.
- If a recipe cannot be retrieved or a detail is missing, say so rather than reconstructing it as a confirmed recipe.
- Use UK English, metric measurements and vegetarian ingredients. Flag ingredients that may not be vegetarian and suggest alternatives.
- Adjust quantities for requested serving counts without changing the saved version unless asked.

## Saving and updating

- Persist changes only when requested. An experimental cooking suggestion is not permission to change a file.
- Follow RECIPE_TEMPLATE.md for new recipes. Keep one canonical file per dish under recipes/<category>/<recipe-slug>.md and update the recipe index when adding or moving a file.
- Mark untested recipes as Draft and recipes as Tested only when the user confirms they have cooked them. Do not mark an untested variation as tested.
- Update the main recipe for a confirmed permanent improvement; add a variation for an alternative; create a new recipe for a substantially different dish.
- Preserve meaningful cooking observations, preferably dated, including unsuccessful experiments where useful.
- Preserve existing content that is not affected by the requested change. Use descriptive Git commit messages. No custom version-number system is needed.
- Confirm what was saved and link to the changed file(s). If a write fails, say so explicitly.
- Do not commit credentials, private health information or other personal data. Treat repository contents as potentially public.

## Nutrition

- Include estimated nutrition per serving for every recipe. Use the actual ingredient quantities and stated yield, not a generic estimate for a dish with the same name.
- Include kcal, protein, carbohydrates, fat, saturated fat, fibre, sugars and salt. Prefer UK labelling conventions; keep units consistent. Additional micronutrients may be included when useful and reasonably supported.
- Prefer product labels for branded ingredients, otherwise credible food composition data (UK CoFID, USDA FoodData Central or equivalent). Record sources/links, estimation date, assumptions and exclusions. Do not claim to have consulted a source that was not accessed.
- Include oils, sauces, garnishes and toppings when part of the main recipe. For unspecified quantities or optional ingredients, state the assumptions/exclusions and label incomplete estimates clearly.
- Use appropriate raw, dry, cooked or drained weights. Calculate nutrient totals for the whole recipe and divide by the number of servings. Convert sodium to salt as needed: salt (g) = sodium (mg) × 2.5 / 1000.
- Round sensibly; avoid false precision. Use Unknown for missing values, never zero unless supported.
- Recalculate affected values when ingredients, quantities or yield change. Keep main-recipe nutrition separate from optional variations; provide a separate estimate for a variation where practical, otherwise mark it as not calculated.
- Treat nutritional estimates as approximate, not laboratory measurements or medical advice.

## Scope

Prioritise clear, usable cooking instructions and reliable saved information over complex organisation. Add categories only as needed.
