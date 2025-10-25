## Business Rules

This section outlines the business rules and constraints implemented within the TasteIt application. These rules govern the data, user interactions, and overall functionality of the platform.

### General Rules

* **Maximum Recipes per User:** Each registered user can create a maximum of **10** recipes.
* **Recipe Title Length:** The title of a recipe is limited to a maximum of **60 characters** and minimum of **10 characters**.
* **Recipe Description Length:** The description of a recipe can have up to **2000 characters** and minimum of **50 characters**.
* **Image Size Limit:** The maximum allowed size for any recipe image uploaded by a user is **1 MB**. The minimum image resolution is 680x 440px.

### Application Routes

The TasteIt application features the following routes:

* `/`: The main landing page of the application.
* `/profile`: User-specific profile page.
* `/favoriteRecipes`: Page displaying the user's favorited recipes.
* `/recipe/:[id]`: Dynamic route to view a specific recipe, where `[id]` is the unique identifier of the recipe.
* `/user/:[name]`: Dynamic route to view the profile of a specific user, where `[name]` is the user's name.

**🔒 Restricted Routes (Requires User Authentication):**

The following routes are accessible only to logged-in users:

* `/favoriteRecipes`
* `/profile`
* `/recipe`

### User Actions

**🔒 Restricted Actions (Requires User Authentication):**

The following actions are restricted to logged-in users:

* **Creating a Recipe:** The "Create recipe" button, located in the navigation bar, is only visible and functional for authenticated users.
* **Favoriting a Recipe:** The "Favorite recipe" button, found on individual recipe pages and potentially as a quick action in recipe listings, is only available for logged-in users to add recipes to their favorites. The favorite button in the navbar also requires authentication to access the list of favorites.

### Interface Structures

The application utilizes the following key interface structures to define data models:

#### `Recipe` Interface

```typescript
import RecipeCategory from "@/enums/RecipeCategory"

interface Recipe {
  id: string,
  userId: string,
  imageUrl: string,
  author: string,
  title: string,
  description: string,
  category: RecipeCategory,
  createdAt: Date | string
}

export default Recipe;
```
This interface defines the structure for recipe objects, including:

- id: A unique identifier for the recipe (string).
- userId: The ID of the user who created the recipe (string).
- imageUrl: The URL of the image associated with the recipe (string).
- author: The name of the recipe author (string).
- title: The title of the recipe (string).
- description: A detailed description of the recipe (string).
- createAt: The date and time when the recipe was created (Date object).

#### `UserData` Interface

```typescript
import Recipe from "./Recipe";

interface UserData {
  id: string;
  email: string;
  name: string | null;
  photoURL: string | null;
  instagramLink: string;
  favoriteRecipes: Recipe[];
}

export default UserData;
```
This interface defines the structure for user data objects, including:

- id: A unique identifier for the user (string).
- email: The user's email address (string).
- name: The user's display name (string or null).
- photoURL: The URL of the user's profile picture (string or null).
- instagramLink: The user's Instagram profile link (string).
- favoriteRecipes: An array of Recipe objects that the user has favorited (Recipe[]).

### User Interface (UI)

**General Rules**
* The application follows a clean and modern design aesthetic.
* UI elements incorporate rounded borders to enhance visual appeal and user experience.
