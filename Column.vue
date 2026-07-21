<template>
  <div
    class="column"
    @dragover.prevent
    @drop="dropTask"
  >
    <h2>{{ title }}</h2>

    <!-- If no tasks -->
    <p
      v-if="filteredTasks.length === 0"
      class="empty"
    >
      No Tasks
    </p>

    <!-- Show Tasks -->
    <TaskCard
      v-for="task in filteredTasks"
      :key="task.id"
      :task="task"
      @delete-task="$emit('delete-task', $event)"
      @edit-task="$emit('edit-task', $event)"
    />
  </div>
</template>

<script>
import TaskCard from "./TaskCard.vue";

export default {
  name: "TaskColumn",

  components: {
    TaskCard,
  },

  props: {
    title: String,
    status: String,
    tasks: Array,
  },

  computed: {
    filteredTasks() {
      return this.tasks.filter(
        task => task.status === this.status
      );
    },
  },

  methods: {

    dropTask(event) {

      const taskId = Number(
        event.dataTransfer.getData("taskId")
      );

      this.$emit(
        "drop-task",
        taskId,
        this.status
      );
    },

  },
};
</script>