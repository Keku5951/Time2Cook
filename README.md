# Time2Cook 👨‍🍳

**Recipes that fit your time!**

**Version:** 0.4 (adds allergies and the “Contains” box; v0.3 added countries and languages, diet options, ingredient amounts and one Save button)
Time2Cook is an interactive prototype of a mobile recipe app, created for an HCI (Human–Computer Interaction) course assignment. Instead of searching by ingredient or dish, users choose **how much time they have** and get recipes that fit, filtered by country and diet.

🔗 **Live demo:** https://keku5951.github.io/Time2Cook/

---

## Features

- **Time-based categories**
  - 🍲 **Long Cooking** – more than 60 minutes
  - ⏱️ **Quick Cooking** – 10–30 minutes
  - 🥗 **No Cooking** – 0–10 minutes
- **Country selection** – a dropdown with 🌍 All countries, 🇫🇷 France, 🇮🇳 India, 🇮🇹 Italy, 🇯🇵 Japan, 🇪🇸 Spain and 🇸🇪 Sweden
- **Each country in its own language** – recipes appear in the local language (Français, हिन्दी, Italiano, 日本語, Español, Svenska), with the English name shown underneath. A 🌐 switch on each recipe, or *Settings → Recipe language*, changes between local and English
- **Diet options** – All, 🥦 Veg, 🍗 Non-veg or 🌱 Vegan (Non-veg means meat, fish or egg)
- **Allergies** – choose allergens to avoid (gluten, dairy/lactose, egg, nuts, fish, shellfish, soy) and recipes containing them are hidden. Each recipe has a **“Contains”** box showing its allergens, found automatically from the ingredient list. This is only a guide: always check the labels
- **Recipe details** – prep and cook time, servings, ingredients with amounts, and numbered steps
- **Favourites** – save recipes with the *Save Recipe* button; tap it again to remove
- **Search** – find recipes within a category using 🔍 (works in both the local and English names)
- **My Catalogue** – add your own recipes with diet, servings and ingredient amounts. Time2Cook sorts them into Long, Quick or No Cooking based on the prep and cook time you enter
- **Settings** – dark mode, text size (S / M / L), recipe language and clearing favourite recipes

## How to use

1. Open the app and pick a **country** from the dropdown, then a **diet** if you like. Open **⚠️ Allergies** to hide recipes with allergens you avoid.
2. Choose a time category: **Long**, **Quick** or **No Cooking**.
3. Tap a recipe to see its ingredients and steps.
4. Tap **Save Recipe** to add it to **Favourites**.
5. Go to **📖 Catalogue** → **Add your own recipe** to create your own.

## Screens

| Screen | Purpose |
|---|---|
| Home | Country dropdown, diet options, allergy panel and the three time categories |
| Recipe list | Recipes in the chosen category, country, diet and allergy choice, sorted by time |
| Recipe detail | Prep/cook time, servings, allergens, ingredients with amounts, steps, save |
| Favourites | All saved recipes |
| Catalogue | User-created recipes, with an add form |
| Settings | Dark mode, text size, recipe language, clear favourites |

## Run locally

No installation or build is needed. Download `index.html` and open it in any modern browser (Chrome, Safari, Edge, Firefox).

## Technology

- A single HTML file using plain HTML, CSS and JavaScript (no frameworks)
- Data such as favourites, your own recipes and settings is stored in the browser's `localStorage`, so it stays on your device only
- Hand-drawn style (Patrick Hand font) to match the original paper wireframe

## About this prototype

This is a **prototype** for an HCI course. It turns the paper wireframe sketch into an interactive version so the interaction flow can be tested and presented. The recipe content is sample data (47 recipes), and the translations have not been reviewed by native speakers.

**Author:** Keerthana Kunkunuru
