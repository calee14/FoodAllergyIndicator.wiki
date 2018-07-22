Welcome to the FoodAllergyIndicator wiki!

# FoodAlleryIndicator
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
