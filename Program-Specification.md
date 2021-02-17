# How it works


## Technical Explanation
The application technically built with web based **MVC architecture**, a framework that separates the components into three components _Model_, _View_, _Controller_. 
<p align="center">
  <img src="https://miro.medium.com/max/884/1*yrAnC64Mq_7DuhRQWkbUmQ.png">
</p>

**MODEL** and **VIEW** cannot interact with each others, they interacts through **CONTROLLER** as the connector between **MODEL** and **VIEW**
* **MODEL**, components that responsible to all the data-related logic that the user works with. For example, CRUD (Create, Read, Update, Delete) operations.
* **VIEW**, components that represents all the UI logic of the application. For example, text boxes, dropdowns, etc.
* **CONTROLLER**, components that responsible to handles the user interaction as well as to process all the data-related logic and incoming requests, manipulate data using the Model component and interact with the Views to render the final output.

***

## Files & Methods

### HTML file
`index.html`, the application starting file
### CSS files
`index.css`, describes the application css styles file

`base.css`, describes the application common styles file
### Javascript files
`app.js`, the application detail of program by set up the Model, View and Controller

`view.js`, containing the application display such as DOM structures.
* bind(eventName, handler), Takes a todo application event and registers the handler.
* render(command, parameterObject), Renders the given command with the options.

`model.js`, the application new Model instance and responsible for the data management such as storage.
* create, Creates a new todo model
* read, Finds and returns a model in storage
* update, Updates a model
* remove, Removes a model from storage
* removeAll, Removs all data from storage
* getCount, Returns a count of all todos

`controller.js`, resposible to controls all the interactions between Model and View.
* setView - Loads and initialises the view.
* showAll - Will get all items and display them in the todo-list.
* showActive - Renders all active tasks.
* showCompleted - Renders all completed tasks.
* addItem - Adding new item to our todos list.
* editItem - Triggers the item editing mode.
* editItemSave - Finishes the item editing mode.
* editItemCancel - Cancels the item editing mode.
* removeItem - Remove item from the DOM and also remove it from storage.
* removeCompletedItems - Will remove all completed items from the DOM and storage.
* toggleComplete - Toggles item between completed and not completed (active).
* toggleAll - Will take all todos and make them complete or incomplete.
* _updateCount - Update number of todos remaining as incomplete (active).
* _filter - Re-filters the todo items, based on the active route.
* _updateFilterState - Simply updates the filter nav's selected states.

`helper.js`, functions methods for querying the selectors and encapsulating the DOM

`store.js`, delivers & manages data storage by make use of the local session storage.
* find - Finds items based on a query given as a JS object.
* findAll - Will retrieve all data from the collection.
* save - Will save the given data to the DB.
* remove - Will remove an item from the Store based on its ID.
* drop - Will drop all storage and start fresh.

`template.js`, function that display list items, change button states, escape characters
* show - Creates an <li> HTML string and returns it for placement in our app.
* itemCounter - Displays a counter of how many to dos are left to complete.
* clearCompletedButton - Updates the text within the "Clear completed" button.


