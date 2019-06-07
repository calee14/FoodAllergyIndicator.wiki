Welcome to the FoodAllergyIndicator wiki!

# FoodAllergyIndicator
Allergy Indicator is an app that allows users to take pictures of their food and warn them if there are any ingredients in the food that they are allergic to. This app targets people who have food allergies and will try to prevent them from eating the wrong foods. The app will have multiple features that will help indicate the user if there are any allergies in the food they are eating. The main one is to have the user take a picture of the food and using a API the app should prompt the user if there are any allergies. Another addition to the app is that it will have pictures and data of the food the user is allergic to so I user can recognize the foods the user is allergic to. 

## Audience
The app targets people who have food allergies and who aren't sure about the food they're eating. People with food allergies sometimes can't tell what's inside their food or they might accidentally not see their allergies in the food. This app would help people double check on the food they're eating.

# Technical
## Models
- ```User``` Data model to store the info about the user 
  - ```history: [History]``` 
  - ```allergies: [Allergies]```
- ```Image``` Data model to store the location of image and who it belongs to
  - ```uid: String```
  - ```link: String```
- ```History``` Data model to store the info about the pictures of food the user has taken
  - ```foodName: String```
  - ```timeStamp: Date```
  - ```ingredients: [String]```
  - ```allergies: Bool```
- ```Allergies``` Data model to store the foods the user is allergic to
  - ```allergy: String```
  - ```isAllergic: Bool```

## Views 
- ```AllergyTableViewCell``` subclass of ```UITableViewCell``` to display the food allergies and images of it

## Controllers
- ```TakePhotoViewController``` display a ```UIView``` connected to the camera and allow the user to take a picture of the food
- ```PhotoResultsViewController``` display the results from the api of the food and check if the food has any ingredients the user is allergic to
- ```SetAllergiesViewController``` display the list of common food allergies so the user can select which ones the user is allergic to
- ```CommonAllergiesViewController``` display the common food allergies so the user knows what they look like and gets a little education on what they should look for.
- ```HistoryViewController``` display a list of the past foods the user has taken pictures of
- ```HomeViewController``` display the main menu of the app; used to direct user to different features

## Services
- ```AllergyAPIService``` a service, probably going to be written in ```Objective-C```: that will take in an image url-link; send it to the Clarifai API, and receive the results to display
  - UPDATE: Clarifai's Apple-SDK now supports ```Swift```; probably won't need to worry about interoperability with ```Swift``` and ```Objective C```

# Weekly Milestone
## Week 1 - Usable Build
- [ ] Setup Storyboards and View Controllers
  - [X] ```HomeViewController```
  - [ ] ```HistoryViewController```
  - [ ] ```CommonAllergiesViewController```
  - [X] ```SetAllergiesViewController```
  - [X] ```PhotoResultsViewController```
  - [X] ```TakePhotoViewController```
- [X] Add segues, UI elements, and outlets for view controllers
- [X] Set up Firebase Authentication to create users
- [X] Set up Firebase Database and Storage to store images for users
- [X] Save allergies for user
- [ ] Connect to Clarifai's API to predict images
- [X] ~~Connect to Clarifai's SDK which is local so I don't have to send an image link to the API~~
  - [X] Change the model to recognize food
  - [X] Get food results

## Week 2 - Add More Features
- [ ] Add info and pictures about food allergies
- [X] Check for allergies (use Clarifai's api or a recipe API to check for ingredients)
  - [X] Use Clarifai's API to check ingredients
  - [X] Use a recipe API to check ingredients
  - [X] Use both
- [X] Show results for any allergies when user has taken a photo
- [X] Alert the user when there are food allergies present in the food
- [X] Improve Algorithm
  - [X] Use Dice's coefficient to find better matches of strings
  - [X] Use database to differentiate ingredients from foods
- [ ] Make a history of past photos
 requests
- [X] Touch up UI

## Week 3 - Polish
- [X] Add in-app purchases to compensate for the cost of the Clarifai API when the app has reached over 5000
- [X] Add disclaimers if the app doesn't see the food allergies
- [ ] Bug Fixes
- [ ] Think of a better name than Food Allergy Indicator (might just keep it)

## SUMMER OF 2019
## WEEK 1 and maybe WEEK 2
- [ ] Relearn all of my code
- [ ] Redesign the set allergens page (NOTE: Use dummy data for now)
  - [ ] Change the name of the button to "set important ingredients"
  - [ ] Redesign the set allergens view controller to important ingredients view controller
    - [ ] Remove the switch
    - [ ] Add the delete button instead 
    - [ ] Add a create button to add ingredients to the table
  - [ ] Rename some of the variables in the table view and table cell (NOTE: remove the term allergens in most of the views)
## WEEK 2
- [ ] Update the database with the user's important ingredients
  - [ ] Make new services for updating the users important ingredients
  - [ ] Change the name of the services with the word allergens in them
  - [ ] Connect the user's ingredients with the database
## WEEK 3
- [ ] Change the display results view
- [ ] Make it so that all important ingredients appear at the top of the results page
- [ ] Put a confidence score of each ingredient next to it
- [ ] Display all ingredients from each top recipes when make a request to the recipe api



# Completed tasks
- [X] Check clarifai's confidence score to tell if we should look at data
  - [X] have threshold go to more then 97 percent from 80. (Mostly done for all threshold checks)
  - NOTE: When API is given a picture of a pen the highest confidence score is around 75%. When API is given a picture of a person it can range from 80-97. Raise threshold to 98 or 99 percent.
  - NOTE: Might have to use a second API request with the general model. The general model will tell if it's a food or not and from there we can run the allergy check on it. Probably won't have to do so much iterating since the general model will classify it as food or not. So the app should only look at items within 10% of 100% confidence. 
- [X] Indicate user that they've taken a photo
  - https://stackoverflow.com/questions/48180635/how-to-insert-image-on-uiview
  - https://stackoverflow.com/questions/28485621/create-uibutton-programmatically-with-constraints-in-swift
- [X] Alert user about allergies in the the food
  - Use table view
- [X] Include recipe API to double check on allergens
  - http://www.recipepuppy.com/about/api/
    - Check the title of the recipe is similar to the classification of the api
    - If they are similar take the ingredients and store them in an array
    - Then check the possible allergens list and check if they match any of the users allergies
    - alert the user
  - https://www.themealdb.com/api.php
- [X] Add UI
  - [X] Color Theme: light blue or green cyan (used both)
- [X] User Dice's Coefficient, which is better than Levenshtein's Distance, to compare strings
- [X] Improve api search algorithm
  - [X] Store ingredients on a databse so we don't search it
  - [X] Update thresholds so that the app will function
- [X] Add disclaimers
- [X] Add disclaimers in the home page when the user first logs in
- [X] Update Terms of Service
- [X] Add more allergens
  - [X] Correct spelling of mustard
  - [X] Remove gutamate
  - [X] Remove colorants
  - [X] Add in all the nuts and sea food
- [X] Add counter for number of pictures (in the home screen page, credits square)
- [X] Add UI for (good . and bad x results)
- [X] Fix the api search (tomatoes)
- [X] Remove email and password authentication (or something like that)
- [X] Change font size so that all of the text can fit in the box