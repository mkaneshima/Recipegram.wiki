## Objective
Recipegram is a photo-integrated, recipe-building app that lets people create their own recipes by adding their photos as visual cues in demonstrative cooking instructions. Visual cues of their recipes make the followers easy to understand and reproduce those recipes. 


## Audience
Food lovers (foodies), home cooks, food bloggers, food stylists, and culinarians are the audience that I expect who would use my app. One circumstance during the day that the audience will use my app is after dinner.


## Experience
My customers will choose to use it because many foodies enjoy creating their own recipes. My app will help them to develop professional-looking recipes quickly and easily and keep themselves organized in preparation. They may share their recipes with others by posting them in food websites, such as Epicurious and Foodily. They will be very happy to see nice-looking recipes in the sites popular for foodies. 


**List of Apps for Inspiration**

1. Pinterest
2. Instagram
3. Recipes
4. Recipe Gallery
5. RecipePad
6. SnapRecipes
7. My Recipe Book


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



* The “Search Ingredients” Screen shows a table of ingredients in alphabetical order. 

* The “Chosen Recipe” Screen occurs when the user taps any recipe table cell and goes directly to his/her updated recipe, which was already posted in the past times. 

* The "Search Foodie" Screen will show the list of everyday home cooks, food stylists, food bloggers, and culinarians that the user will start to follow. 

* The "Likes" Screen shows the table of various users and followers to like the users' recipes.

* The "Profile" Screen shows the user's profile with images and list of recipes.

* The "Camera" Screen takes the photos of their dishes, ingredients, and cooking techniques and saves them in the Photo Library. When the user taps the "Camera" button, the popup will appear with the title "Create New Recipe with Photo from: " and two buttons: "Camera" and "Photo Library."

* The "Login" Screen tells the user to login with a Facebook account.


### 3) Views/ViewControllers/Classes

* Views: RecipesList, Profile,  FollowerSearchTableViewCell, LikesTableViewCell

* ViewControllers: FilterViewController, RecipeViewController, ProfileViewController, SearchIngredientViewController, SearchFollowersViewController, PhotoTakingViewController, UIPhotoPickerViewController, LikesViewController, ChosenRecipeViewController, NewRecipeViewController, LoginViewController

* Models: Recipe

* PhotoTaking: PhotoTakingHelper

* Helpers: ErrorHandling, ParseLoginHelper, ParseHelper


### 4) Data Models

* User
  * username
  * password
  * array of Photos
  * array of Recipes

* Photo
  * user 
  * image file/path
  * text

* Recipe
  * Photo pointer
  * title
  * instructions 
  * amount of calories
 

## MVP Milestones

Week 3: 
- Create iPhone wireframe visual storyboards for RecipeGram 
- Make UIViewControllers in Xcode Main Storyboard
- Create Xcode folders for Views, ViewControllers, Models and create Swift files in these folders 
- Create Data Models for User, Photo, and Recipe in Parse

Week 4: 
- Create ViewControllers and Views for Models, Views, ViewControllers, and other Swift files
- Search for 1-2 food websites (Epicurious.com & Foodily, for example) to share recipes
- Make segues and implement functionalities for the features.
- Write basic instructions for new users
- Add basic instructions to display first time app is launched
- In case of changes, readjust the design and coding of the app
- Readjust any app design changes while testing the app

Week 5: 
- Create other filters
- Add the function of calorie calculation
- Add the recipe to Parse
- Add the photo to Parse
- Add Facebook login
- Keep on testing on the running app

Week 6:
- Test with new users 
- Fix the issues of the app
- Keep on testing on the running app

Week 7:
- Fix the issues of the app, just in case.
- Ship my app