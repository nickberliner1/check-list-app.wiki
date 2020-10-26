## User-side

### Installation
To install this app, create a folder and in terminal, run `git clone https://github.com/nickberliner1/check-list-app.git` inside your folder. Then navigate to "fixed-app" (unless you want to see the broken one) and open `index.html`.

### Using it
On the main screen, you can add whatever and however many tasks you'd like by typing them into the section labeled "what needs to be done?" and press `enter`. You can edit any task by doubling clicking on it, making your changes, and pressing `enter`. You can check off any completed tasks by clicking on the circle next to them, in which case you are able to filter tasks by "All", "Active", or "Completed". You can also clear all completed tasks, or one at a time by hovering over the task and clicking the "X" next to it.

## Technically

### Architecture
This app uses MVC architecture, where the Controller interacts with the Model and View. This allows users to manage tasks without reloading the page.

### Javascript files and methods

* **app.js** - _Creates new To-Do List_

* **controller.js** - _Takes a model and view and acts as the controller between them_
    * `setView()` - Loads and initialises the view
    * `showAll()` - An event to fire on load. Will get all items and display them in the todo list
    * `showActive()` - Renders all active tasks
    * `showCompleted()` - Renders all completed tasks

* **helpers.js**

* **model.js**

* **store.js**

* **template.js**

* **view.js**
