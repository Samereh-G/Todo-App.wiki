## MVC

The Todo app is developed by using **MVC**(Model, View, Controller) as a software design pattern.

The **model** works with the database. It interacts with data and handles all validations (select, insert, update, delete)

The **controller** is a middle man between model and view; getting data from the model and passing it to the view. It receives input (from view, URL) and processes requests (get, post, put, delete)

The **view** is the user interface, usually consist of HTML/CSS. Can be passed dynamic values from the controller to it.

***

### Model.js

Takes care of all the functions that are related to the storage.
Model.js is something on top of the store.js which provides... It does not deal directly with JSON, but you can get a bunch of Todos and modify them. For example, find a particular Todo with a particular ID and change the states of the item.

### Store.js

Deals with the database; wherever the database is, a file, localStorage, or SQL.

### Controller.js

When a user enters input or does any kind of action on the interface, the controller file is the first to receive that action and from here it will be decided what should be done then it will read from Model.js.

### View.js
Simply, everything from the interface is in view.js file. There are a bunch of functions such as removeItem(), setFilter(), etc... that will make changes on the interface.

### Template.js
The HTML modifications belong to this file. Template.js gives you all HTML templates for each of the actions. For example, if a user adds a new Todo, there will be a new "li" tag added to the element.

### Helper.js
Helpers are common functions(those that do not fit in any Model, View, or Controller) that most are used by controller.js and some are used by Model.js.

### App.js
Is the core of the application. It finalizes all the changes that have been made.
