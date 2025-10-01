<template>
  <div id="app">
    <h1>Gerenciador de Tarefas</h1>

    <!-- Formulário nova tarefa -->
    <form @submit.prevent="addTask" class="task-form">
      <input v-model="newTaskTitle" placeholder="Nova tarefa" required />
      <input v-model="newTaskNote" placeholder="Observação (opcional)" />
      <input type="date" v-model="newTaskDate" placeholder="dd/mm/aaaa" />
      <select v-model="newTaskPriority">
        <option value="">Normal</option>
        <option value="important">Importante</option>
        <option value="emergency">Emergência</option>
      </select>
      <button type="submit">Adicionar</button>
    </form>

    <!-- Controles e filtros -->
    <div class="task-controls">
      <span>Pendentes: {{ pendingTasksCount }}</span>
      <button @click="markAllCompleted">Marcar todas como terminadas</button>
      <button @click="clearCompleted">Limpar concluídas</button>
      <select v-model="filterStatus">
        <option value="all">Todas</option>
        <option value="pending">Pendentes</option>
        <option value="completed">Concluídas</option>
      </select>
    </div>

    <!-- Lista de tarefas -->
    <ul class="task-list">
      <li
        v-for="task in filteredAndSortedTasks"
        :key="task.id"
        :class="[
          task.completed ? 'completed' : '',
          task.priority === 'important' ? 'important' : '',
          task.priority === 'emergency' ? 'emergency' : '',
          isOverdue(task) ? 'overdue' : ''
        ]"
      >
        <div class="task-main">
          <input type="checkbox" v-model="task.completed" />
          <span v-if="!task.editing" @dblclick="editTask(task)">{{ task.title }}</span>
          <input
            v-else
            v-model="task.title"
            @blur="finishEdit(task)"
            @keyup.enter="finishEdit(task)"
          />
          <small v-if="task.note">Obs: {{ task.note }}</small>
          <small v-if="task.date">📅 {{ task.date }}</small>
        </div>
        <div class="task-actions">
          <button @click="editTask(task)" v-if="!task.editing">✏️</button>
          <button @click="deleteTask(task.id)">🗑️</button>
          <button @click="togglePriority(task)">⚡</button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script>
import { ref, computed } from 'vue';

export default {
  setup() {
    const tasks = ref([]);
    const newTaskTitle = ref('');
    const newTaskNote = ref('');
    const newTaskDate = ref('');
    const newTaskPriority = ref('');
    const filterStatus = ref('all');

    const addTask = () => {
      tasks.value.push({
        id: Date.now(),
        title: newTaskTitle.value,
        note: newTaskNote.value,
        date: newTaskDate.value,
        completed: false,
        priority: newTaskPriority.value,
        editing: false
      });
      newTaskTitle.value = '';
      newTaskNote.value = '';
      newTaskDate.value = '';
      newTaskPriority.value = '';
    };

    const editTask = (task) => task.editing = true;
    const finishEdit = (task) => { if (!task.title.trim()) deleteTask(task.id); else task.editing = false; };
    const deleteTask = (id) => tasks.value = tasks.value.filter(t => t.id !== id);
    const togglePriority = (task) => {
      if (task.priority === '') task.priority = 'important';
      else if (task.priority === 'important') task.priority = 'emergency';
      else task.priority = '';
    };

    const markAllCompleted = () => tasks.value.forEach(t => t.completed = true);
    const clearCompleted = () => tasks.value = tasks.value.filter(t => !t.completed);

    const pendingTasksCount = computed(() => tasks.value.filter(t => !t.completed).length);
    const filteredAndSortedTasks = computed(() => {
      let filtered = tasks.value;
      if (filterStatus.value === 'pending') filtered = filtered.filter(t => !t.completed);
      if (filterStatus.value === 'completed') filtered = filtered.filter(t => t.completed);
      return filtered.sort((a,b) => (a.date && b.date) ? new Date(a.date)-new Date(b.date) : 0);
    });
    const isOverdue = (task) => task.date && !task.completed && new Date(task.date) < new Date();

    return {
      tasks, newTaskTitle, newTaskNote, newTaskDate, newTaskPriority,
      filterStatus, addTask, editTask, finishEdit, deleteTask, togglePriority,
      markAllCompleted, clearCompleted, pendingTasksCount, filteredAndSortedTasks, isOverdue
    };
  }
};
</script>

<style>
#app {
  max-width: 700px;
  margin: 50px auto;
  font-family: 'Segoe UI', sans-serif;
  color: #fff;
  background: linear-gradient(145deg, #2c2a3e, #3d3b56);
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0px 15px 25px rgba(0,0,0,0.4);
}

/* Título */
h1 {
  text-align: center;
  margin-bottom: 25px;
  font-weight: 700;
  font-size: 28px;
}

/* Formulário */
.task-form {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.task-form input,
.task-form select,
.task-form button {
  padding: 12px;
  border-radius: 12px;
  border: none;
  font-size: 14px;
}

.task-form input,
.task-form select {
  flex: 1;
  background-color: rgba(255,255,255,0.1);
  color: #fff;
  transition: all 0.3s;
}

.task-form input::placeholder,
.task-form select {
  color: #ccc;
}

.task-form input:focus,
.task-form select:focus {
  outline: none;
  background-color: rgba(255,255,255,0.2);
}

.task-form button {
  background-color: #ff6b6b;
  color: white;
  cursor: pointer;
  transition: all 0.3s;
}

.task-form button:hover {
  background-color: #e05555;
  transform: translateY(-2px);
}

/* Controles */
.task-controls {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.task-controls button,
.task-controls select {
  padding: 8px 12px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: all 0.3s;
}

.task-controls button:hover {
  transform: translateY(-2px);
}

/* Lista de tarefas */
.task-list {
  list-style: none;
  padding: 0;
}

.task-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px 15px;
  border-radius: 16px;
  margin-bottom: 12px;
  background-color: rgba(0,0,0,0.25);
  box-shadow: inset 0px 4px 6px rgba(255,255,255,0.05);
  transition: all 0.3s;
}

.task-list li:hover {
  transform: translateY(-2px);
  box-shadow: 0px 8px 15px rgba(0,0,0,0.4);
}

/* Prioridades */
.completed span { text-decoration: line-through; opacity: 0.6; color: #bbb; }
.important { border-left: 6px solid #f5a623; }
.emergency { border-left: 6px solid #ff4d4d; }
.overdue { border-left: 6px solid #ffcc00; }

/* Elementos da tarefa */
.task-main { display: flex; flex-direction: column; gap: 6px; }
.task-actions { display: flex; gap: 10px; }

.task-actions button {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
  color: #fff;
  transition: transform 0.2s, color 0.2s;
}

.task-actions button:hover {
  transform: scale(1.2);
  color: #ffcc00;
}

small { font-size: 12px; color: #ccc; }
input[type="checkbox"] { width: 20px; height: 20px; cursor: pointer; }
</style>

