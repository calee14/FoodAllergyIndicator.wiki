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

## Services
- ```AllergyAPIService``` a service, probably going to be written in ```Objective-C```: that will take in an image url-link; send it to the Clarifai API, and receive the results to display

# Weekly Milestone
## Week 4 - Usable Build
