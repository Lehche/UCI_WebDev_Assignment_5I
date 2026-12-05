<script setup>
import { ref } from 'vue';

const props = defineProps({ existing: { type: Array, required: true } });
const emit = defineEmits(['add']);

const text = ref('');
const error = ref('');

function submit() {
  const value = text.value.trim();
  if (!value) {
    error.value = 'Please enter a task.';
    return;
  }
  if (props.existing.some((t) => t.text.toLowerCase() === value.toLowerCase())) {
    error.value = 'This task already exists.';
    return;
  }
  emit('add', value);
  text.value = '';
  error.value = '';
}
</script>

<template>
  <form class="input" @submit.prevent="submit">
    <input v-model="text" type="text" placeholder="Add a new task" maxlength="100" @input="error = ''" />
    <button type="submit">Add</button>
  </form>
  <p v-if="error" class="error">{{ error }}</p>
</template>
