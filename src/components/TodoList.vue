<template>
    <div class="todoList_list">
        <ul class="todoList_tab">
          <li><a href="#" @click="filterStatus = 'all'" :class="{active : filterStatus === 'all'}">全部</a></li>
          <li><a href="#" @click="filterStatus = 'incomplate'" :class="{active : filterStatus === 'incomplate'}">待完成</a></li>
          <li><a href="#" @click="filterStatus = 'completed'" :class="{active : filterStatus === 'completed'}">已完成</a></li>
        </ul>
        <div class="todoList_items">
          <ul class="todoList_item">
            <TodoItem 
                v-for="todo in filteredTodos" 
                :key="todo.id" 
                :todo="todo" 
                @remove-todo="emit('remove-todo',$event)"
            ></TodoItem>
          </ul>
          <div class="todoList_statistics">
            <p>{{ incomplateTodos.length }}個未完成項目</p>
          </div>
        </div>
      </div>

</template>

<script setup>
import { ref, computed } from 'vue';
import TodoItem from '@/components/TodoItem.vue';

const props = defineProps({
  todos: {
    type: Array,
    required: true,
    default: () => []
  }
});

const emit = defineEmits(['remove-todo']);

const filterStatus = ref('all');
const filteredTodos = computed(() => {
  switch (filterStatus.value) {
    case 'incomplate':
      return props.todos.filter(todo => !todo.status);
    case 'completed':
      return props.todos.filter(todo => todo.status);
    default:
      return props.todos;
  }
});
const incomplateTodos = computed(() => props.todos.filter(todo => !todo.status));

</script>