<template>
  <div class="task-form">

    <input
      v-model="title"
      type="text"
      placeholder="Enter Task Title"
    />

    <textarea
      v-model="description"
      placeholder="Enter Description"
    ></textarea>

    <select v-model="priority">
      <option value="Low">Low Priority</option>
      <option value="Medium">Medium Priority</option>
      <option value="High">High Priority</option>
    </select>

    <button @click="addTask">
      Add Task
    </button>

  </div>
</template>

<script>
export default {
  name: "TaskForm",

  data() {
    return {
      title: "",
      description: "",
      priority: "Low",
    };
  },

  methods: {

    addTask() {

      if (this.title.trim() === "") {
        alert("Task title cannot be empty.");
        return;
      }

      const task = {
        id: Date.now(),
        title: this.title,
        description: this.description,
        priority: this.priority,
        status: "todo",
      };

      this.$emit("add-task", task);

      // Clear form
      this.title = "";
      this.description = "";
      this.priority = "Low";
    },

  },
};
</script>