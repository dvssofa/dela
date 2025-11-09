<template>
  <div class="task">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
  </div>
</template>

<script>
export default {
  props: ['task']
}
</script>

<style scoped>
.task {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 8px;
}
</style>