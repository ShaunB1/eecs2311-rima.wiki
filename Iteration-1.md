## Big User Stories
### User Account
>As an app user I want to be able to add and view my user information, and dietary restrictions/preferences.

Priority: High
<br>Cost: 3 days

#### Detailed User Stories

* Create User Profile
    
    _"Ask the user to enter username, allergies or dietary restrictions/preferences."_

    Priority: High
    <br>Cost: 1 day

* View User Profile
    
    _"As a user I want to be able to view my user profile information (username, dietary restrictions/preferences)."_

    Priority: High
    <br>Cost: 1 day

* Edit User Profile

    _"As an app user, I want to be able to modify my user information."_

    Priority: High
    <br>Cost: 1 day

### View List of Recipes
>As a cook, I want to be able to view a list of the recipes available in the app that I can save to my own personal recipe collection.

Priority: High
<br>Cost: 4 days

#### Detailed User Stories

* Save Recipe to personal recipe collection

    _"As a cook, I want to be able to add recipes available in the app to my own personal collection of recipes."_

    Priority: High
    <br>Cost: 1 days

* Display Recipe Information

    _"Display the recipes available in the app with detailed instructions, along with the ingredient list."_

    Priority: High.
    <br>Cost: 4 days

### Manipulate Recipe Collection
>As the app user, I want to be able to modify the information available in my recipe collection.

Priority: High.
<br>Cost: 7 days

#### Detailed User Stories

* Add Recipes to Personal Recipe Collection

    _"As a cook, I want to be able to add recipes to my own recipe collection."_

    Priority: High
    <br>Cost: 3 days

* Remove Recipes from Personal Recipe Collection
    _"As a cook, I want to be able to remove recipes from my own recipe collection."_

    Priority: low
    <br>Cost: 2 days

* Edit Recipes

    _"As a cook, I want to be able to modify the instructions and ingredients of any recipe available in my personal collection of recipes."_

    Priority: High
    <br>Cost: 2 days
<br>

## Packages

### Business Logic

#### IngredientActions.java

#### SaveRecipe.java

This file contains the code for saving recipes to the user's personal recipe list. It holds a reference of a user's personal recipe list in a Recipes ArrayList called myRecipes. It's core method, save(Recipes recipe), adds a given recipe to the user's personal recipe list.

#### UserActivity

- - - -

### Objects

#### Allergies.java

#### FoodPreferences.java

#### Recipes.java

This is the blueprint for creating Recipe objects. Each Recipe stores a recipe's name as a String, protein in grams as an int, carbs in grams as an int, and instructions as a String.

#### User.java

This is the blueprint for creating User objects. Each User corresponds to a user account or guest and stores the user's name as a String, password as a String, and recipes as a Recipes ArrayList called myRecipes.

#### UserProfile.java

- - - -

### Persistence

#### DAO.java
Interface to the Databases containing user and recipe information. The user database is accessed through the data access object UserDAO which extends DAO\<User\> and is implemented by UserDAOImpl. The app's recipe database is accessed through the data access object DAO\<Recipes\> which is implemented by RecipesDAOImpl.

#### DatabaseAccess.java

#### DBSetup.java

#### RecipesDB.java

#### RecipesStubDB.java

#### UserDAO.java

#### UsersDB.java

#### UsersStubDB.java

- - - -

### Presentation

#### EditIngredientView.java

#### EditProfileView.java

#### EditRecipeView.java

#### FavouritesWindow.java

#### HomePage.java
This file contains the code for creating RIMA's home page GUI. The home page contains the My Collection button and the Find New Recipe button which leads to the RecipeList GUI.

#### IngredientsListView.java

#### Login.java
This file contains the code for creating RIMA's login or sign-in GUI. The login page contains two text fields for the user to enter their username and password into. It also contains a Login button that submits the username and password entered by the user. There is also a Back button which leads to the Main GUI.

#### Main.java
This file contains the code for creating RIMA's start-up or welcome page GUI. The welcome page contains a Login button which leads to the Login GUI, a Create User Profile button, and Continue as Guest button which leads to the RecipeList GUI.

#### MainInterface

#### RecipeList.java
This file contains the code for creating RIMA's recipe database GUI. The recipe database or recipe list page contains a list of the names of all the recipes stored in RIMA's recipe database. Clicking on one of the names in the list leads to the ViewRecipe GUI. The page also contains a back button which leads to the Main GUI.

#### SaveRecipesView.java
This file contains the code for creating RIMA's save custom recipe GUI. The save custom recipe page contains text fields for entering the name, protein, carbs, ingredients, and instructions of a recipe from outside of RIMA's recipe database that the user wants to add to their personal recipe list.

#### SignUpPage.java

#### UserDietaryRestrictionsSurvey.java

#### UserMealPlanner.java

#### UserRecipeCollection.java

#### ViewProfile.java

#### ViewRecipeDB.java

#### ViewRecipeUserCollection.java

