# RecipeRepo

A place to persist, organise and interact with my recipes.

RecipeRepo is a personal, evolving cookbook. Recipes are stored as Markdown so they can be read by people, edited through conversational AI and versioned with Git. No application or database is required.

## Getting started

- Browse [recipes](recipes/README.md).
- Use [RECIPE_TEMPLATE.md](RECIPE_TEMPLATE.md) when adding a recipe.
- Read [AGENTS.md](AGENTS.md) for the AI collaboration rules.

## Workflow

1. Discuss or develop a recipe.
2. Save it when requested, recording whether it has been tested.
3. Retrieve the saved recipe before cooking it again.
4. Discuss substitutions and improvements while cooking.
5. On request, update the main recipe or add a variation or cooking note. Git preserves earlier versions.

## Organisation

Store one Markdown file per dish under `recipes/<category>/<recipe-slug>.md`. Use lowercase, hyphen-separated names. Introduce categories as needed; avoid duplicate recipes. Maintain a simple index in `recipes/README.md`.

## Nutrition

Each recipe includes approximate energy (kcal), protein, carbohydrates, fat, saturated fat, fibre, sugars and salt per serving, based on the stated recipe yield. Use ingredient packaging or credible food composition databases where possible (e.g. UK CoFID or USDA FoodData Central). Record assumptions and sources. Nutrition is estimated unless explicitly measured; do not invent missing values. Recalculate when quantities, ingredients or serving yield change. Variations may have separate estimates if materially different.

## Scope

Start with Markdown and Git. Search, meal planning, shopping lists and a dedicated app can be considered later if useful.

This repository is public at the time of setup. Do not store private information or credentials in it.
