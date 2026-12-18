# To-Do App

A responsive browser-based task manager built with **HTML5, CSS3 and Vanilla JavaScript**. Add tasks, edit them, mark them complete, and remove them. Tasks are saved in the browser using `localStorage`, so they remain available after refreshing the page.

## Features

- Add tasks using the Add button or Enter key
- Mark tasks as completed or active
- Edit existing tasks
- Delete individual tasks
- Filter tasks by All, Active and Completed
- View total, remaining and completed task counts
- Clear all completed tasks
- Automatically save tasks with the browser Local Storage API
- Responsive layout for desktop and mobile screens
- Input validation for empty tasks

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6+)
- DOM Manipulation and Event Handling
- Browser Local Storage API

## Run locally

No installation or build tools are required.

1. Clone this repository:

   ```bash
   git clone https://github.com/Shivam1884/To-Do-App.git
   ```

2. Open the project folder:

   ```bash
   cd To-Do-App
   ```

3. Open `index.html` in your browser.

You can also use the **Live Server** extension in Visual Studio Code.

## Project structure

```text
To-Do-App/
├── index.html   # Application structure
├── style.css    # Layout, colors and responsive styling
├── script.js    # Task operations and local storage logic
└── README.md    # Project documentation
```

## How data is stored

Tasks are maintained in a JavaScript array. Whenever a task is added, edited, completed or deleted, the updated array is saved to the browser's `localStorage`. When the page loads, the saved tasks are read and displayed again.

> Note: Data is stored locally in the browser and is not synchronized between devices or browsers.

## Author

**Shivam Kumar Gupta**

- GitHub: [@Shivam1884](https://github.com/Shivam1884)
