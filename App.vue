<template>
  <div class="app">

    <h1>📋 Mini Kanban Board</h1>

    <!-- Task Form -->
    <TaskForm @add-task="addTask" />

    <!-- Board -->
    <div class="board">

      <Column
        title="TODO"
        status="todo"
        :tasks="tasks"
        @delete-task="deleteTask"
        @edit-task="editTask"
        @drop-task="moveTask"
      />

      <Column
        title="IN PROGRESS"
        status="progress"
        :tasks="tasks"
        @delete-task="deleteTask"
        @edit-task="editTask"
        @drop-task="moveTask"
      />

      <Column
        title="DONE"
        status="done"
        :tasks="tasks"
        @delete-task="deleteTask"
        @edit-task="editTask"
        @drop-task="moveTask"
      />

    </div>

  </div>
</template>

<script>
import TaskForm from "./components/TaskForm.vue";
import Column from "./components/Column.vue";

export default {
  name: "App",

  components: {
    TaskForm,
    Column,
  },

  data() {
    return {
      tasks: [],
    };
  },

  mounted() {
    const saved = localStorage.getItem("kanbanTasks");

    if (saved) {
      this.tasks = JSON.parse(saved);
    }
  },

  methods: {

    saveTasks() {
      localStorage.setItem(
        "kanbanTasks",
        JSON.stringify(this.tasks)
      );
    },

    addTask(task) {

      const duplicate = this.tasks.find(
        t =>
          t.title.toLowerCase() ===
          task.title.toLowerCase()
      );

      if (duplicate) {
        alert("Task already exists.");
        return;
      }

      this.tasks.push(task);

      this.saveTasks();
    },

    deleteTask(id) {

      this.tasks = this.tasks.filter(
        task => task.id !== id
      );

      this.saveTasks();
    },

    editTask(updatedTask) {

      const index = this.tasks.findIndex(
        task => task.id === updatedTask.id
      );

      if (index !== -1) {
        this.tasks[index] = updatedTask;
      }

      this.saveTasks();
    },

    moveTask(id, status) {

      const task = this.tasks.find(
        task => task.id === id
      );

      if (task) {
        task.status = status;
      }

      this.saveTasks();
    },

  },

};
</script>