�
� Mini Kanban Board
A simple and responsive Mini Kanban Board built with Vue.js. This application allows users to create, edit,
delete, and organize tasks using drag-and-drop between different workflow stages.
🚀 Features
• 
• 
• 
• 
• 
• 
• 
• 
• 
• 
• 
• 
• 
✅ Add new tasks
✅ Edit existing tasks
✅ Delete tasks
✅ Drag and drop tasks between columns
✅ Three workflow columns:
TODO
IN PROGRESS
DONE
✅ Task priority (High, Medium, Low)
✅ Data persistence using 
✅ Responsive design
localStorage
✅ Empty task title validation
✅ Duplicate task prevention
🛠️ Technologies Used
• 
• 
• 
• 
• 
• 
Vue.js
HTML5
CSS3
JavaScript (ES6)
HTML5 Drag and Drop API
localStorage
📂 Project Structure
kanban-board/
│
├── public/
│
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── style.css
1
│   │
│   └── components/
│       
│       
│       
│
├── package.json
└── README.md
├── TaskForm.vue
├── Column.vue
└── TaskCard.vue
⚙️ Installation
1. Clone the repository
git clone https://github.com/your-username/kanban-board.git
2. Navigate to the project
cd kanban-board
3. Install dependencies
npm install
4. Start the development server
For Vite:
npm run dev
For Vue CLI:
npm run serve
🎯 How to Use
1. 
2. 
Enter a task title.
Enter an optional description.
2
3. 
4. 
5. 
6. 
7. 
Select a priority (High, Medium, or Low).
Click Add Task.
Drag tasks between TODO, IN PROGRESS, and DONE.
Edit or delete tasks using the buttons on each task card.
Refresh the page—the tasks remain saved using localStorage.
💾 Data Persistence
This project uses localStorage to save tasks in the browser. Your tasks are automatically restored when the
page is refreshed.
📸 Application Features
• 
• 
• 
• 
• 
• 
Modern Kanban board layout
Responsive design for desktop and mobile
Priority badges with color coding
Smooth hover effects
HTML5 drag-and-drop functionality
Clean and beginner-friendly Vue component structure
📚 Learning Objectives
This project demonstrates:
• 
• 
• 
• 
• 
• 
• 
Vue.js Components
Props and Events
Reactive State Management
CRUD Operations
HTML5 Drag and Drop
localStorage
Responsive CSS
🔮 Future Enhancements
• 
• 
• 
• 
• 
• 
• 
Search tasks
Filter by priority or status
Due dates
Dark mode
Undo last action
IndexedDB support
Backend database integration
3
User authentication
• 
�
�‍💻 Author
Mohamed Yasinkhan
B.Tech Artificial Intelligence & Data Science
Frontend Developer | Vue.js Learner
📄 License
This project is created for educational and learning purposes.
4
