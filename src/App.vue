<script setup>
import { ref, watch, computed } from 'vue';
import TaskInput from './components/TaskInput.vue';
import TaskList from './components/TaskList.vue';

const STORAGE_KEY = 'todo-tasks';

function load() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
  } catch {
    return [];
  }
}

const tasks = ref(load());

watch(tasks, (value) => localStorage.setItem(STORAGE_KEY, JSON.stringify(value)), { deep: true });

const remaining = computed(() => tasks.value.filter((t) => !t.done).length);

function addTask(text) {
  tasks.value.push({ id: Date.now(), text, done: false });
}

function toggleTask(id) {
  const task = tasks.value.find((t) => t.id === id);
  if (task) task.done = !task.done;
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}
</script>

<template>
  <main class="card">
    <h1>To-Do List</h1>
    <TaskInput :existing="tasks" @add="addTask" />
    <TaskList :tasks="tasks" @toggle="toggleTask" @delete="deleteTask" />
    <p class="summary">{{ remaining }} of {{ tasks.length }} tasks remaining</p>
  </main>
</template>
