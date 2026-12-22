<template>
  <div class="todo-list">
    <p v-if="filteredTasks.length === 0" role="status" class="todo-list__empty">Нет задач для выбранного фильтра.</p>
    <ul v-else class="todo-list__items" role="list" aria-label="Задачи">
      <li v-for="task in filteredTasks" :key="task.id">
        <TodoItem :task="task" />
      </li>
    </ul>
  </div>
</template>

<script lang="ts">
import { defineComponent, computed } from 'vue';
import { useStore } from 'vuex';
import TodoItem from './TodoItem.vue';
import type { State } from '../store';

export default defineComponent({
  name: 'TodoList',
  components: {
    TodoItem,
  },
  setup() {
    const store = useStore<State>();
    const filteredTasks = computed(() => store.getters.filteredTasks);

    return {
      filteredTasks,
    };
  },
});
</script>

<style scoped>
.todo-list__items {
  list-style: none;
  margin: 0;
  padding: 0;
}

.todo-list__empty {
  padding: 16px;
  text-align: center;
  color: #666;
}

.todo-list {
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: hidden;
}
</style> 