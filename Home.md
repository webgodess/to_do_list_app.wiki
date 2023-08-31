# Welcome to the to_do_list_app wiki!

## Project Name: Todo-list-app 
 

### Table of Contents 

### Introduction 

This To-do List app is a simple web application that helps users organise and manage their tasks efficiently. It utilizes the Model-View-Controller (MVC) architectural pattern to maintain a separation of concerns, making the codebase modular,scalable and easy to maintain.

### MVC Architecture Overview 

 The MVC architecture  divides the application into three logical parts: the model, the view and the controller. 

* The model is the central part of the pattern, it  manages the data, logic and rules of the application.
 It receives user input from the Controller. The user communicates with the data through the Model.

* The view represents the data visually, it generates the user interface.

* The controller handles user input like button presses or user input and then passes the input to model. It acts as an intermediary between the Model and the View. It processes user input, updates the Model accordingly, and updates the View to reflect changes. The Model and the View do not communicate directly.

### Project Structure 

#### Components 

1. App.js

It sets up a brand new Todo list. A Todo class is defined, the name parameter is then used to initialise various components of this app.
A new instance of todo is set up with the name "todos-vanillajs". A set view function is defined depending on the url hash and is called in 2 instances: when the window loads and when the url hash changes.

2. Controller.js

As explained the controller acts as an intermediary between the Model and the View. It takes user input and updates the Model and View accordingly.
Here in this file the controller class is defined and instantiated with 2 parameters view and model . Some controller methods are defined such as :

###### Controller methods
- addItem(title) This method adds a new item to the model and takes the title as a parameter.

- editItem(id) This method triggers the item editing,it uses the id parameter of a todo by retrieving it in the model then reflects the change on the view.

-editItemSave(id, title): This method saves the changes made during the editing process of a todo item. It takes the id and title of the edited item as parameters and interacts with the model to update the item's data as well as with the view to reflect the change.


3. Helpers

4. Model 

Describe the role of the Model. Explain how it handles data-related logic, interactions with the database, and any data processing. 

5. Store

6. template

5. View 

Describe the role of the View. Explain how it's responsible for presenting data to users, including UI elements and user interfaces. 

 

### Setup and Installation 

Provide step-by-step instructions on how to set up and install your project. Include any dependencies, software prerequisites, and configuration steps. 

### Usage 

Explain how to use your project. Provide examples of common use cases and interactions. Include code snippets if necessary. 

### Features 

List and describe the main features of your project. Highlight what sets your project apart and its unique selling points. 

### Screenshots (if applicable) 

Include screenshots or images that showcase your project's UI or its functionality. Visuals can help users understand your project better. 

### Troubleshooting 

List common issues users might encounter and provide solutions or workarounds. Include error messages and their meanings. 

### Contributing 

Explain how others can contribute to your project. Provide guidelines for submitting bug reports, feature requests, or pull requests. 

### Authors 

List the contributors who have worked on the project. You can also provide contact information or links to their profiles. 

Sources for the wiki :
1. https://towardsdatascience.com/everything-you-need-to-know-about-mvc-architecture-3c827930b4c11.
2. https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller#Model

### License 

Specify the license under which your project is released. Include any license text or a link to the full license details. 

Remember, this is just a template. Customize each section to fit the specifics of your MVC project. Providing clear and concise information will make your wiki a valuable resource for users, contributors, and maintainers. 

 
 
