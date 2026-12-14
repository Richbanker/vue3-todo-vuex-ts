<template>
  <main class="app">
    <header class="planner-heading">
      <div>
        <p class="planner-eyebrow">ЛИЧНЫЙ ПЛАН</p>
        <h1>Список задач</h1>
        <p class="planner-subheading">Запишите важное и отмечайте выполненное.</p>
      </div>
      <span class="planner-mark" aria-hidden="true">✓</span>
    </header>

    <section class="planner-progress" aria-labelledby="progress-heading">
      <div class="planner-progress__text">
        <h2 id="progress-heading">Прогресс</h2>
        <p>Выполнено <strong>{{ completed }} из {{ total }}</strong></p>
      </div>
      <progress v-if="total" :value="completed" :max="total" aria-labelledby="progress-heading" />
    </section>

    <section class="planner-workspace" aria-labelledby="tasks-heading">
      <h2 id="tasks-heading">Мои задачи</h2>
      <TodoInput />
      <TodoFilters />
      <TodoList />
    </section>
  </main>
</template>

<script lang="ts">
import { computed, defineComponent, onMounted } from 'vue';
import { useStore } from 'vuex';
import TodoInput from './components/TodoInput.vue';
import TodoList from './components/TodoList.vue';
import TodoFilters from './components/TodoFilters.vue';
import type { State } from './store';

export default defineComponent({
  name: 'App',
  components: {
    TodoInput,
    TodoList,
    TodoFilters,
  },
  setup() {
    const store = useStore<State>();
    const total = computed(() => store.state.tasks.length);
    const completed = computed(() => store.state.tasks.filter(task => task.completed).length);

    onMounted(async () => {
      await store.dispatch('fetchTasks');
    });

    return { total, completed };
  },
});
</script>

<style src="./planner.css"></style>
