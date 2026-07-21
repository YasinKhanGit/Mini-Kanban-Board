<template>
  <div
    class="task-card"
    draggable="true"
    @dragstart="dragStart"
  >
    <!-- Priority Badge -->
    <span
      class="priority"
      :class="task.priority.toLowerCase()"
    >
      {{ task.priority }}
    </span>

    <!-- Task Title -->
    <h3>{{ task.title }}</h3>

    <!-- Task Description -->
    <p>{{ task.description }}</p>

    <!-- Buttons -->
    <div class="buttons">
      <button class="edit" @click="editTask">
        Edit
      </button>

      <button class="delete" @click="deleteTask">
        Delete
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "TaskCard",

  props: {
    task: {
      type: Object,
      required: true
    }
  },

  methods: {

    // Start Drag
    dragStart(event) {
      event.dataTransfer.setData("taskId", this.task.id);
    },

    // Delete Task
    deleteTask() {
      this.$emit("delete-task", this.task.id);
    },

    // Edit Task
    editTask() {

      let newTitle = prompt(
        "Enter Task Title",
        this.task.title
      );

      if (newTitle === null || newTitle.trim() === "") {
        alert("Task title cannot be empty.");
        return;
      }

      let newDescription = prompt(
        "Enter Description",
        this.task.description
      );

      if (newDescription === null) {
        newDescription = "";
      }

      let newPriority = prompt(
        "Enter Priority (High / Medium / Low)",
        this.task.priority
      );

      if (
        newPriority !== "High" &&
        newPriority !== "Medium" &&
        newPriority !== "Low"
      ) {
        newPriority = this.task.priority;
      }

      const updatedTask = {
        ...this.task,
        title: newTitle,
        description: newDescription,
        priority: newPriority
      };

      this.$emit("edit-task", updatedTask);
    }

  }

};
</script> 