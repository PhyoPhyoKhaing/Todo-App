<template>
  <div
    class="min-h-screen bg-gradient-to-br from-blue-100 to-purple-200 flex items-center justify-center py-10"
  >
    <div class="bg-white shadow-2xl rounded-3xl w-full sm:w-[600px] p-8">
      <h1
        class="text-3xl font-bold text-center text-purple-700 mb-8 tracking-tight"
      >
        My Todo List
      </h1>
      <!-- Add Todo Input -->
      <div class="flex mb-6 gap-2">
        <input
          v-model="todoText"
          type="text"
          placeholder="Add a new task..."
          class="flex-1 px-4 py-2 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-purple-400 transition"
        />
        <button
          @click="addTodo"
          class="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-lg font-semibold shadow-md transition"
        >
          Add
        </button>
      </div>
      <div class="flex items-center text-sm gap-5 mb-4">
        <p class="border border-[rgba(0,0,0,0.3)] rounded-md px-3.5">
          Total: {{ todos.length }}
        </p>
        <p class="border border-[rgba(0,0,0,0.3)] rounded-md px-3.5">
          Complete : {{ todos.filter((todo) => todo.isComplete).length }}
        </p>
        <p class="border border-[rgba(0,0,0,0.3)] rounded-md px-3.5">
          Uncomplete : {{ todos.filter((todo) => !todo.isComplete).length }}
        </p>
      </div>
      <!-- Todo List (div version) -->
      <div class="space-y-4">
        <div
          v-for="(todo, index) in todos"
          :key="todo.text"
          class="flex items-center justify-between bg-gray-50 rounded-xl px-4 py-3 shadow-sm group"
        >
          <div v-if="editIndex !== index" class="flex items-center gap-2">
            <input
              v-model="todo.isComplete"
              type="checkbox"
              class="accent-purple-600 w-5 h-5"
            />
            <span
              :class="{ 'line-through': todo.isComplete }"
              class="text-gray-800 text-lg"
              >{{ todo.text }}
            </span>
          </div>

          <input
            v-else
            v-model="editText"
            type="text"
            class="border-1 rounded-md border-[rgb(0,0,0,0.3)]"
          />
          <div class="flex gap-2 opacity-0 group-hover:opacity-100 transition">
            <button
              @click="
                () => {
                  if (editIndex !== null) {
                    todos[editIndex].text = editText;
                    editIndex = null;
                  } else {
                    editIndex = index;
                    editText = todo.text;
                  }
                }
              "
              class="bg-blue-100 hover:bg-blue-200 text-blue-700 px-3 py-1 rounded-lg font-medium text-sm transition"
            >
              Edit
            </button>
            <button
              @click="deleteTodo(index)"
              class="bg-red-100 hover:bg-red-200 text-red-700 px-3 py-1 rounded-lg font-medium text-sm transition"
            >
              Delete
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      todos: [],
      todoText: "",
      editIndex: null,
      editText: "",
    };
  },
  methods: {
    addTodo() {
      if (this.todoText == "") {
        return;
      }
      const newTodo = {
        text: this.todoText,
        isComplete: false,
      };
      this.todos.push(newTodo);
      this.todoText = "";
    },
    deleteTodo(index) {
      this.todos = this.todos.filter((todo, i) => i !== index);
    },
  },
};
</script>

<style>
/* Custom scrollbar for the todo list */
::-webkit-scrollbar {
  width: 8px;
  background: #ede9fe;
}
::-webkit-scrollbar-thumb {
  background: #a78bfa;
  border-radius: 8px;
}
</style>
