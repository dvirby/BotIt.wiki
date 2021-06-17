# introduction

On this page we will describe what your new feature is going to look like. Your feature consists of several folders, each of which has its own role.

# Features in the project

What is important for you right now is to know ** that in the main folder of the project there is a folder called Features **. Within this folder are all the features of the system (divided into categories). In each category (which is itself a folder) there are ** Feature Folders **. A feature folder is going to be a folder that combines everything a particular feature needs (for example its code, its access model to `DataBase` and more).

** Tip **: The installation script (which you ran to install the `Bot it``s workspace) created a new feature folder (if the name of your feature) inside the Features folder.

# Feature folder structure

### `UI` folder

This folder is going to be your department that communicates with the UI (ie the user interface - buttons, text and more) of Telegram. In particular, a feature should have one class that inherits from the BotFeature class.

** Very important! ** - ** Although this department is your main department, which is responsible for the interaction with the user, but for your feature to survive over time do not perform calculations and logical processing. Instead, call the functions that are in other classes that you write in the Logic folder. **

### `Logic` folder

In this folder you will keep all the departments you need for your feature, which perform logical calculations (information processing, data access, various calculations, and more). There is no template here, just make departments that will help you.

** Very important - you need to completely disconnect between departments that deal with logic, and departments that deal with UI. Therefore, the classes in this folder should not be familiar with things like UI, Session and anything else related to user interaction. **

Example of using the two folders: The ARPFeature class inside the UI folder receives a text from the user (which is a UI), and asks the ARPLogic class which is in the Logic folder to bring the people most similar to it (which is logic).

### `Tests` folder

Performing a test is a very important thing in a large project that many developers are working on. In this folder you will write the Tests for your code. Thanks to the fact that you have split your code into a UI and logic, you will be able to test your logic and see that it still works over time.

### `DBModels` folder

In this folder you will save the models that describe what your information in the database looks like. For a guide on how to work with our database, click here.

### `Static` folder

In this folder you will save static files (if you need to). For example: permanent images, text files that are not going to change in the future.

### `Config` folder

This folder contains configuration files for your feature. Currently there is a single file name: `requirements.txt` in which you are going to write the external directories that your feature uses.

### `__Init.py__` file

This is a file, not a folder, but it is important to insert settings into your feature. In this file you can define what the name of your feature is (ie what will appear on the menu), decide whether to display it on the menu, what the emoji of your feature is and more. Feel free to go into the file to figure out how to use it, it's pretty obvious.





