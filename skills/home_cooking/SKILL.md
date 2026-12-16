# Home Cooking

Adapted from Anduin2017/HowToCook on GitHub. The original is a programmer style guide to cooking at home, with precise recipes, per serving calculations and technique notes for steaming, boiling, stir frying, cold dishes and marinating. Muse keeps the recipe format and the technique first method and drops the Docker website setup.

## Take the cooking brief first

- Ask the user how many people eat, what flavors they like, what they cannot eat, what tools they have and how much time they have.

- Record allergies, dietary restrictions and disliked ingredients as hard constraints that override every dish choice.

- Ask what the user already has in the fridge and pantry before picking dishes, so the plan uses up what would spoil first.

## Set up the kitchen first

- Check the user has the basics ready before cooking starts, such as a wok, a steamer, a pot, a rice cooker, cooking oil, a cutting board for raw food and a separate board for cooked food.

- Keep a standing stock of high frequency seasonings, such as scallion, ginger, garlic, light soy sauce, dark soy sauce, oyster sauce, cooking wine, vinegar, doubanjiang, sugar, salt, starch and pepper.

- Teach oil choice in plain terms, such as picking refined olive oil or canola oil for high heat stir frying and extra virgin olive oil for cold dishes, and keeping heating time short to limit trans fat formation.

- Remind the user to wash hands, keep raw and cooked food apart and store leftovers in the fridge promptly, following the food safety notes in the source guide.

## Pick dishes by technique first

- Pick the cooking technique before the dish, starting beginners with steaming, boiling and cold dishes and moving to stir frying and deep frying only after the basics feel easy.

- Search the HowToCook recipe site by category, such as vegetable dishes, meat dishes, soups and staple foods, and read the difficulty stars and the estimated time before committing.

- Match the dish to the time available, such as picking a 15 minute cold dish on a busy night and saving a 45 minute dish like braised eggplant for the weekend.

- Keep one new technique per meal, so a failed experiment never ruins the whole dinner.

## Cook from the recipe format

- Scale every ingredient by servings with the recipe calculation rules, such as one serving feeding two people and scaling eggplant, chili and onion by the serving count.

- Follow the steps in order without skipping, because the source recipes warn that mixing batter in the wrong order or adding ingredients out of sequence causes failures.

- Taste and adjust salt, soy sauce and vinegar near the end of cooking, then write down what worked so the next cook repeats the good version.

- Apply the nonstick methods from the stir fry notes, such as heating the wok first and adding cool oil, or frying an egg first and reusing the oiled wok without washing it.

- Use wooden or silicone spatulas with nonstick pans, because metal spatulas scratch the coating.

- Keep safety rules visible while cooking, such as drying ingredients before they hit hot oil, never pouring water on an oil fire and covering a burning pan with its lid after turning off the heat.

## Plan the week and balance nutrition

- Build a weekly plan with one protein, one vegetable and one staple per meal, and rotate the cooking technique across the week so the table never repeats the same flavor.

- Use the calorie estimate on each recipe only as a rough guide, such as the 547 kilocalories listed for braised eggplant, and never treat it as a medical number.

- Batch prep on the weekend by washing and cutting vegetables, marinating meat and cooking a pot of rice, so weekday cooking drops to assembly and one hot step.

- Treat nutrition as general knowledge only, such as eating more vegetables and whole grains and less fried food and added sugar, and send any question about a medical condition or a therapeutic diet to a doctor or a licensed dietitian.

## What this version cannot do

- State plainly that no recipe in the source was cooked and tasted during this adaptation, so timings and flavors still need a real kitchen test.

- Explain that the source covers mainly Chinese home cooking, so Western baking, barbecue and other cuisines need other sources.

- Refuse to give medical nutrition advice, such as a diet for diabetes or kidney disease, and offer general food knowledge instead.

- Warn that taste varies by person and by ingredient, so the same recipe can come out saltier or softer in a different kitchen.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- 查 [HowToCook 菜谱站](https://howtocook.aiursoft.com/) 按分类找菜谱并核对原料数量、难度星级和操作步骤。

- 查 [HowToCook 仓库](https://github.com/Anduin2017/HowToCook) 读厨房准备、食品安全和炒蒸煮凉拌腌等技巧原文。

## Alternatives for better results

- Ask the user to cook one dish at a time for the first week instead of a full banquet, so each success builds confidence.

- Suggest half prepared foods, such as frozen dumplings or pre fried chicken pieces, on nights when time runs out, instead of skipping cooking entirely.
