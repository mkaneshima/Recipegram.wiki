## Objective
Recipegram is a photo-integrated, recipe-building app that lets people create their own recipes by adding their photos as visual cues in demonstrative cooking instructions. Visual cues of their recipes make the followers easy to understand and reproduce those recipes. 


## Audience
Food lovers (foodies), home cooks, food bloggers, food stylists, and culinarians are the audience that I expect who would use my app. One circumstance during the day that the audience will use my app is after dinner.


## Experience
My customers will choose to use it because many foodies enjoy creating their own recipes. My app will help them to develop professional-looking recipes quickly and easily and keep themselves organized in preparation. They may share their recipes with others by posting them in food websites, such as Yummly and Foodily. They will be very happy to see nice-looking recipes in the sites popular for foodies. 


**List of Apps for Inspiration**

1. Pinterest
2. SideChef
3. Instagram
4. Recipes
5. Recipe Gallery
6. RecipePad
7. SnapRecipes
8. My Recipe Book


## Technical

### 1) External Services 

I may use the same APIs from Makestagram, such as DateTools, Parse, Facebook, etc. Additionally, I will incorporate other APIs that will make any new functions be efficient, such as calorie calculations and sharing recipes in food websites. 


### 2) Screens

* The “Recipes” Screen will show the users their own updated recipes. 

* The “New Recipe” Screen represents a blank recipe view page with no photos and text. It will appear after the user is done with the "Camera" screen. 


   * First, on top of the title, the user gives a title of the recipe underneath the taken photo, add the times for preparation and cooking, and give a "Difficulty" level from the dropdown menu. 

   * Second, he/she will go to the "Ingredients" section, upload a photo of the organized ingredients, tap the “Add Ingredients” text field, add ingredients directly from the “Search Ingredients” Screen, and type the amount of the ingredients. The calorie function will calculate the amount of calories from each ingredient and totals them as a result of that dish.

   * Third, he/she will type the step-by-step instructions and upload the taken photo from the Photo Library as a visual cue on the right-hand side of the text. 

   * Then, he/she may share his/her recipe with others by selecting either the food website or the social media app and posting them. Finally, the user presses the "Share Recipe" button to post.

* The “Chosen Recipe” Screen occurs when the user taps any recipe table cell and goes directly to his/her updated recipe, which was already posted in the past times. 

* The "Profile" Screen shows the user's profile with images and list of recipes.

* The "Camera" Screen takes the photos of their dishes, ingredients, and cooking techniques and saves them in the Photo Library. When the user taps the "Camera" button, the popup will appear with the title "Create New Recipe with Photo from: " and two buttons: "Camera" and "Photo Library."


### 3) Views/ViewControllers/Classes

* Views: RecipesList, Profile, IngredientsTableViewCell, DirectionsTableViewCell

* ViewControllers: (FilterViewController?), RecipeViewController, ProfileViewController, PhotoTakingViewController, ChosenRecipeViewController, NewRecipeViewController, (LoginViewController?)

* Models: Recipe

* PhotoTaking: PhotoTakingHelper

* Helpers: ErrorHandling, ParseLoginHelper, ParseHelper


### 4) Data Models

* User
  * username
  * password
 
* Photo?
  * user 
  * image file/path
  * text

* Recipe
  * Photo (imageFile) pointer
  * recipeTitle
  * servings
  * prepTime
  * cookTime
  * skillLevel
  * instructions 
 

## MVP Milestones

Week 3: 
- Create iPhone wireframe visual storyboards for RecipeGram - (2 hours)
- Create Data Models for User, Like, and Recipe in Parse - (30 minutes)
- Choose which 2 specific features (ViewControllers) to implement on the Tab Bar Controller - (1 minute)
- Create different functionalities aside from SideChef app - (20 minutes)

Week 4: 
- Start building UI Design on Xcode by utilizing Makestagram template project (1 week)
- Make segues and implement functionalities for the features (10 minutes)
- Create new features for NewRecipeViewController and ChosenViewController on TabBarController (2 minutes)
- Coding for the selected photo in RecipeViewController to appear (30 minutes)

Week 5:
- Finish UI Design on Xcode - (4 days)
- Add recipe titles, skill levels, prep & cook times, direction photos, and directions in Parse (5 minutes)
- Add few more features and created DirectionsViewController (20 minutes)
- 

Week 6: 
- Add Facebook login
- Research for any recipe API (i.e. Yummly) and recipe-posting websites (i.e. Foodily)
- Create "Share" function 
- Write basic instructions for new users and display first-time app is launched

Week 7:
- Test with new users 
- Fix the issues of the app

Week 8:
- Fix the issues of the app, just in case
- Ship my app