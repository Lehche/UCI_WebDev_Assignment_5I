<script setup>
defineProps({ task: { type: Object, required: true } });
defineEmits(['toggle', 'delete']);
</script>

<template>
  <li class="item" :class="{ done: task.done }">
    <label>
      <input type="checkbox" :checked="task.done" @change="$emit('toggle')" />
      <span>{{ task.text }}</span>
    </label>
    <button class="delete" aria-label="Delete task" @click="$emit('delete')">Delete</button>
  </li>
</template>
