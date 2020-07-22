## MVC (Model, View, Controller)

The Todo app is developed by using **MVC**(Model, View, Controller) as a software design pattern.

The **model** works with the database. It interacts with data and handles all validations (select, insert, update, delete)

The **controller** is a middle man between model and view; getting data from the model and passing it to the view. It receives input (from view, URL) and processes requests (get, post, put, delete)

The **view** is the user interface, usually consist of HTML/CSS. Can be passed dynamic values from the controller to it.

***

### Model.js
Model.js is something on top of the store.js which creates a new Model instance and hooks up the storage. It takes care of all the functions that are related to the storage(create, update, remove, find). It does not deal directly with JSON, but you can get a bunch of Todos and modify them. For example, find a particular Todo with a particular ID and change the states of the item.
> #### Functions: 
- **create()** -> creates a new todo model
- **read()** -> will find the model with an ID
- **update()** -> Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete
- **remove()** -> removes a model from storage
- **removeAll()** -> remove ALL data from storage
- **getCount()** -> returns a count of all todos

### Controller.js
It receives the input(action) from a user and decides what needs to be done. If the user wants to add a new item, the event will fire in the controller, or if the user edits an existing todo(toggle completed/not completed), it is the controller that handles all the request flow.
> #### Functions:
- **setView()** -> Loads and initializes the view
- **showAll()** -> An event to fire on load. Will get all items and display them in the todo-list
- **showActive()** -> Renders all active tasks
- **showCompleted()** -> Renders all completed tasks
- **addItem()** -> An event to fire whenever you want to add an item
- **editItem()** -> Triggers the item editing mode
- **editItemSave()** -> Finishes the item editing mode successfully
- **editItemCancel()** -> Cancels the item editing mode
- **removeItem()** -> By giving it an ID it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage
- **removeCompletedItems()** -> Will remove all completed items from the DOM and storage
- **toggleCompleted()** ->  Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox's state
- **toggleAll** -> Will toggle ALL checkboxes' on/off state and completeness of models
- **updateCount()** -> Updates the pieces of the page which change depending on the remaining number of todos
- **filter()** -> Re-filters the todo items, based on the active route
- **updateFilterState()** -> Simply updates the filter nav's selected states

### View.js
The view that abstracts away the browser's DOM completely. There are a bunch of functions such as **removeItem()**, **setFilter()**, **elementComplete()** etc... that will make changes on the interface.
> #### Functions:
- **bind()** -> Takes a todo application event and registers the handler
- **render()** -> Renders the given command with the options


### Store.js
Creates a new client-side storage object. Deals with the database; wherever the database is, a file, localStorage, or SQL. In the Todo app, it generates a unique ID for each todo and saves the data into the local storage.

### Template.js
The HTML modifications belong to this file. Template.js gives you all HTML templates for each of the actions. For example, if a user adds a new Todo, there will be a new "li" tag added to the element.

### Helper.js
Consists of global node lists. There are common functions(those that do not fit in any Model, View, or Controller) that most are used by controller.js and some are used by Model.js.

### App.js
Is the core of the application. It finalizes all the changes that have been made.
