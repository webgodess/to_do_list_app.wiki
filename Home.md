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

### Components 

1. App.js

It sets up a brand new Todo list. A Todo class is defined, the name parameter is then used to initialise various components of this app.
A new instance of todo is set up with the name "todos-vanillajs". A set view function is defined depending on the url hash and is called in 2 instances: when the window loads and when the url hash changes.

2. Controller.js

As explained the controller acts as an intermediary between the Model and the View. It takes user input and updates the Model and View accordingly.
Here in this file the controller class is defined and instantiated with 2 parameters view and model . Sets up event bindings between the view and the controller methods for various user interactions. 

- ` this.view`  is a reference to the view instance passed to the controller
- ` this.model`  is a reference to the model instance passed to the controller
- `this.view.bind` is a method provided by the view that helps establish the connections between user interactions and controller actions. 



Some controller methods are defined such as :

###### Controller methods

- addItem(title) This method adds a new item to the model and takes the title as a parameter.

- editItem(id) This method triggers the item editing,it uses the id parameter of a todo by retrieving it in the model then reflects the change on the view.

- editItemSave(id, title): This method saves the changes made during the editing process of a todo item. It takes the id and title of the edited item as parameters and interacts with the model to update the item's data as well as with the view to reflect the change.

- editItemCancel(id) : This method cancels the editing of an item, it takes the id, reads it with the model and calls the editItemDone method in view.

- _filter(force) : This method re-filters the to do items based on the active route and on the url hash. Optionally, force can be used to trigger a re-painting of todo items.

- removeItem(id): This method is used to remove an item from the list, it takes an id parameter which will allow it to find the item in the model using the model.read method and it then removes it from the view or the model.

- removeCompletedItems(): This method will remove all completed todo items from the model and re-filters the view to reflect the change.

- setView(locationHash): This method loads and initialises view, it takes the locationHash parameter and renders the view according to the route of the current page.

- showActive(): This method renders all the non completed todos by finding the todos that aren't completed in model and the view is rendered.

- showAll(): This method starts on load. It gets all items and displays them in the todo-list.

- showCompleted(): This method renders all the completed todos by finding todos that are completed in the model.

- toggleComplete(id, completed, silent): This method toggles the completed status of an item in the todo list and optionally can prevent the refiltering of the todo items.

- toggleAll(completed): This method toggles the completed status of all todo items.

- _updateCount(): This method updates the user interface components according to the number of the remaining todos.

- _updateFilterState(currentPage): This method takes the currentPage parameter and updates the view according to the current page.

##### Interaction with the View

The controller interacts with the view component by binding the view methods and controller events such as : 
``this.view.bind("newTodo", (title) => {
  this.addItem(title);
});``

In this method provided by the view instance the controller is allowed to associate the newTodo event with the corresponding controller method `this.addItem(title);` 


3. Helpers.js

This file is a utility file defining functions,variables and ways to interact with the DOM that are referenced in the rest of the files.

 - `.qs & .qsa = (selector, scope) `: These allow for elements of the DOM to be selected by their css selectors. With qs the first element found is returned while with qsa a nodeList is returned. The scope is optional but can be added for more precision.
- `$on = (target, type, callback, useCapture)`: This is to add an event listener to a target, it takes as parameters the target, the type of event, the callback and an optional useCapture.

- `.$delegate = (target, selector, type, handler)`: Attaches a handler to an event for all elements matching the selector based on a root element.

- `.$parent = (element, tagName)`:  This  finds the closest parent element of the element that matches the provided tagName. 

- `NodeList.prototype.forEach = Array.prototype.forEach;` This allows for looping on nodes by chaining, making it easier to loop over node collections.

4. Model.js

The Model handles data-related logic, interactions with the database, and any data processing. 

Creates a model class and hooks the storage which is a reference to the store js file. % methods for interacting with the data are contained in this file.

###### Model methods

* Create

`create(title, callback)`: This method creates a new todo model and takes two parameters, the title of the todo and a callback to fire. The new todo is saved under newItem and completed is set to false. It is then stored in the storage.

* Read

`read(query, callback)`: This method finds and returns a model in storage.  If no query is given it returns everything. If  a string or number is passed it'll look that up as the ID of the model to find. 

* Update

` update(id, data, callback)`: This method updates an item in the todo list; it takes 3 parameters, an id, data and a callback.It identifies the model to be update according to it's ID, the data to be updated and a callback to be fired when the update is complete.

* Remove

`remove(id, callback)`: This method removes an item from the todo list and from the storage. It takes 2 parameters, id and callback. The id is the id of the item to be removed and the callback is the callback to be fired when the removal is complete. 

* RemoveAll

`removeAll(callback)`: This method removes all the data from the storage. It takes a callback as a parameter, this callback is called when the storage has been wiped.

* GetCount

` getCount(callback)`: This method retrieves all the todos and returns the count of all the completed and active ones.


5. Store.js 

This file creates a client side storage object, a store class which takes a name and callback as parameters.
The database data is saved with the browser's localStorage API. The storage class has 5 methods.

##### Store methods

* `find(query, callback)`: This method  finds items based on a query given as a JS object.The method filters items by comparing properties specified in the query object and calls the provided callback function with the matching items.

* `findAll(callback)`: This method retrieves all data from the collection and the callback is fired once all data has been retrieved.

* `save(updateData, callback, id)`: This method saves the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties.If an id is provided, the method updates the item with that ID. Otherwise, a new item is created. The callback function is called after the save operation.

* ` remove(id, callback)`: This method removes an item from the Store based on its ID. The callback function is called after the removal.

* `drop(callback)`: This method drops all storage and starts afresh. The callback function is called after dropping the data.

6. template.js

A class called template is set up in this file, it is a template for the todo list. This class has 3 methods.

##### template methods

* `show(data)`:  This method is responsible for generating the HTML representation of a list of to-do items. It iterates through the provided data array (which contains information about each to-do item) and replaces the placeholders in the defaultTemplate with actual data values. It also applies CSS classes based on whether the item is completed or not.

* `itemCounter(activeTodos)`: This method displays a counter of how many to dos are left to complete. It generates a string that represents the item count message for active to-do items. It takes the number of active to-do items as a parameter and formats the message accordingly.

* `clearCompletedButton(completedTodos)`: This method generates the label for the "Clear completed" button. It takes the number of completed to-do items as a parameter and returns the label if there are completed items, or an empty string if there are no completed items.

5. View.js

The View is responsible for presenting data to users, including UI elements and user interfaces. 
The View class is defined in this file and contains methods for rendering the user interface and handling user interactions.

* The Render Method: The render method is the main way the view updates the UI based on commands. It takes a viewCmd (a string representing the action to take) and a parameter (an object with data relevant to the command) as arguments. Depending on the viewCmd, the appropriate private helper method is invoked to update the UI accordingly.

* Event Binding: The bind method is responsible for binding event listeners to various DOM elements. It takes an event (a string representing the event to bind) and a handler (a function to be executed when the event is triggered) as arguments. Different events, such as creating a new to-do, removing a to-do, toggling a to-do's status, and more, are bound to their respective DOM elements.



 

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

* Created by Oscar Godson

* Refactored by Christoph Burgmer

Sources for the wiki :
1. https://towardsdatascience.com/everything-you-need-to-know-about-mvc-architecture-3c827930b4c11.
2. https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller#Model

### License 

The code in the repository is released under the MIT License. The MIT License is a permissive open-source license that allows use, modifications, distribution, and sublicensing the code for both personal and commercial purposes, as long a the original copyright notice and permission notice are included in the copies or substantial portions of the software.

 
 
