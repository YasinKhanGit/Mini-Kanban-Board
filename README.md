# 📋 Mini Kanban Board

A simple and responsive **Mini Kanban Board** built using **Vue.js**. This application allows users to manage tasks by adding, editing, deleting, and moving them between different workflow stages using drag-and-drop.

---

## 🚀 Features

* Add new tasks
* Edit existing tasks
* Delete tasks
* Drag and drop tasks between columns
* Three task columns:

  * TODO
  * IN PROGRESS
  * DONE
* Priority levels:

  * 🔴 High
  * 🟡 Medium
  * 🟢 Low
* Data persistence using **localStorage**
* Responsive and user-friendly interface
* Input validation for empty task titles
* Duplicate task prevention

---

## 🛠️ Technologies Used

* Vue.js
* HTML5
* CSS3
* JavaScript (ES6)
* HTML5 Drag and Drop API
* localStorage

---

## 📁 Project Structure

```text
kanban-board/
│
├── public/
│
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── style.css
│   │
│   └── components/
│       ├── TaskForm.vue
│       ├── Column.vue
│       └── TaskCard.vue
│
├── package.json
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Open the project

```bash
cd kanban-board
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run the application

```bash
npm run serve
```

For Vite projects:

```bash
npm run dev
```

---

## 📌 How to Use

1. Enter a task title.
2. Add an optional description.
3. Select a priority level.
4. Click **Add Task**.
5. Drag tasks between TODO, IN PROGRESS, and DONE.
6. Click **Edit** to modify a task.
7. Click **Delete** to remove a task.
8. Tasks are automatically saved in the browser using localStorage.

---

## 💾 Data Storage

The application stores all tasks in the browser using **localStorage**. Data remains available even after refreshing or reopening the browser.

---

## 🎨 User Interface

* Clean and modern design
* Responsive layout
* Priority color badges
* Hover effects
* Easy-to-use task cards
* Three-column Kanban layout

---

## 📖 Learning Objectives

This project demonstrates:

* Vue.js components
* Component communication using Props and Events
* Reactive state management
* HTML5 Drag and Drop
* CRUD operations
* localStorage integration
* Responsive CSS design

---

## 🔮 Future Improvements

* Search tasks
* Filter by priority
* Undo last action
* Due dates
* Dark mode
* IndexedDB support
* User authentication
* Backend database integration

---

## 👨‍💻 Author

**Mohamed Yasinkhan**

B.Tech Artificial Intelligence & Data Science

Frontend Developer | Vue.js Learner

---

## 📄 License

This project is created for educational and learning purposes.
