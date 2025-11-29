## 🥣 Overnight Oats Recipe Builder `idea.me`

---

### 💡 Project Overview

The goal is to create a simple, single-page web application that functions as a **randomized recipe builder** specifically for **Overnight Oats**. It will operate similarly to a color palette generator, allowing users to **randomly generate** a complete recipe from a defined set of ingredients across five categories. A core feature will be the ability to **"lock"** preferred ingredients, preventing them from changing during subsequent random generations.

---

### 💻 Technology Stack & Deployment

* **Frontend:** **TypeScript** (compiled to JavaScript), HTML5, CSS3, running on **Node.js**.
* **Backend:** **Python** using the **Flask** micro-framework.
* **Deployment:** The entire application must be containerized and run using **Docker**. run using google cloud run so the port must be an environment setting PORT and run on 8080.
* **Data Storage:** A simple JSON file (`ingredients.json`) for ingredient data, served by the Flask backend.

---

### 🖼️ Core Components & Features

1. Recipe Display and Interface
The main screen will display five distinct panels/sections, each representing one recipe category.

Each panel will clearly show:

 - Category Name (e.g., "Fruit").

 - Current Ingredient Name (e.g., "Banana").

 - Ingredient Picture (A high-quality image of the current ingredient).

 - Lock/Unlock Button (A toggle button/icon, perhaps a padlock).

2. Ingredient Categories and Examples
The application must support the following five ingredient categories. The data structure should be flexible enough to easily add more items later.

Category,Example Ingredients (Minimum 3-5 per category)
🥛 Milk,"Almond Milk, Oat Milk, Cow Milk, Coconut Milk"
🍓 Fruit,"Banana, Blueberries, Sliced Apple, Raspberries, Mango"
🍯 Sweeteners,"Honey, Maple Syrup, Agave Nectar, Dates"
🌶️ Spices,"Cinnamon, Nutmeg, Cardamom, Vanilla Extract"
🥜 Nuts/Toppings,"Walnuts, Pecans, Chia Seeds, Shredded Coconut"

3. Random Generation Functionality
Generate Button: A prominent button (e.g., "Generate New Recipe") located at the bottom of the interface.

Action: When clicked, the application will randomly select and display one ingredient for each unlocked category.

Locked State: If a category is locked, its ingredient will not change during the generation process.

4. Locking Mechanism
A lock icon/button will be present in each of the five ingredient panels.

State Toggle: Clicking the button toggles the panel between "locked" and "unlocked" states.

Visual Feedback: When a panel is locked, the button and/or the panel itself must provide clear visual feedback (e.g., the padlock icon changes from open to closed, or the panel border changes color).

---

### ✅ Deliverables

1.  A complete, working **Python/Flask** backend application structure.
2.  A fully functional **TypeScript** Frontend interface.
3.  Implementation of the **Random Generation** and **Ingredient Locking** features.
4.  **`Dockerfile`** for both the frontend (Node/TypeScript) and backend (Python/Flask) services.
5.  **`docker-compose.yml`** file to orchestrate the two services.