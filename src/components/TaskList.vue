<script setup>
import TaskItem from './TaskItem.vue';

defineProps({ tasks: { type: Array, required: true } });
defineEmits(['toggle', 'delete']);
</script>

<template>
  <ul v-if="tasks.length" class="list">
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="$emit('toggle', task.id)"
      @delete="$emit('delete', task.id)"
    />
  </ul>
  <p v-else class="empty">No tasks yet. Add one above.</p>
</template>
