<script setup lang="ts">
 import TaskItem from './components/TaskItem.vue'
const items = [
  { _id: "1", title: "1", text: "Заехать в магазин" },
  { _id: "2", title: "2", text: "Купить там керосин" },
  { _id: "3", title: "3", text: "Затем поехать к Жоре" },
  { _id: "4", title: "4", text: "Узнать что-то о комивояжоре" },
  { _id: "5", title: "5", text: "Оформить отвал" }
];
</script>

<template>
  <div class="app">
    <h1>Список дел</h1>
    <div class="tasks-container">
      <TaskItem 
        v-for="task in items" 
        :key="task._id" 
        :task="task" 
      />
    </div>
  </div>
</template>

