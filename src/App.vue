<template>
  <div class="container mt-5 mb-5">
    <h1 class="text-center mb-4">📚 Моя коллекция книг</h1>

    <!-- Форма добавления -->
    <div class="row justify-content-center mb-4">
      <div class="col-md-8">
        <div class="card shadow-sm">
          <div class="card-body">
            <h5 class="card-title mb-3">Добавить новую книгу</h5>
            <form @submit.prevent="addBook">
              <div class="mb-3">
                <label class="form-label">Название книги *</label>
                <input 
                  v-model="newBook.title" 
                  type="text" 
                  class="form-control" 
                  placeholder="Введите название"
                  required
                >
              </div>
              
              <div class="mb-3">
                <label class="form-label">Описание</label>
                <textarea 
                  v-model="newBook.description" 
                  class="form-control" 
                  rows="2"
                  placeholder="Краткое описание книги"
                ></textarea>
              </div>
              
              <div class="mb-3">
                <label class="form-label">URL изображения (обложка)</label>
                <input 
                  v-model="newBook.imageUrl" 
                  type="url" 
                  class="form-control" 
                  placeholder="https://example.com/cover.jpg"
                >
                <div class="form-text">Оставьте пустым для использования стандартного изображения</div>
              </div>
              
              <button class="btn btn-primary" type="submit">
                ➕ Добавить книгу
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>

    <!-- Панель управления -->
    <div class="row justify-content-center mb-4">
      <div class="col-md-8">
        <div class="d-flex justify-content-between align-items-center">
          <div class="btn-group">
            <button 
              @click="sortBy = 'title'" 
              :class="['btn', sortBy === 'title' ? 'btn-primary' : 'btn-outline-secondary']"
            >
              Сортировать по названию
            </button>
            <button 
              @click="sortBy = 'date'" 
              :class="['btn', sortBy === 'date' ? 'btn-primary' : 'btn-outline-secondary']"
            >
              Сортировать по дате
            </button>
          </div>
          <div>
            <span class="badge bg-info">Всего книг: {{ sortedBooks.length }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Сетка карточек -->
    <div class="row">
      <div 
        v-for="book in sortedBooks" 
        :key="book.id" 
        class="col-md-4 col-lg-3 mb-4"
      >
        <div class="card h-100 shadow-sm hover-card">
          <div class="card-img-top-wrapper">
            <img 
              :src="book.imageUrl || defaultImage" 
              class="card-img-top" 
              :alt="book.title"
              @error="handleImageError"
            >
          </div>
          <div class="card-body">
            <h5 class="card-title">{{ book.title }}</h5>
            <p class="card-text text-muted small">
              📅 Добавлено: {{ formatDate(book.createdAt) }}
            </p>
            <p class="card-text">{{ book.description || 'Нет описания' }}</p>
          </div>
          <div class="card-footer bg-transparent border-top-0">
            <button 
              @click="removeBook(book.id)" 
              class="btn btn-danger btn-sm w-100"
            >
              🗑️ Удалить
            </button>
          </div>
        </div>
      </div>
      
      <!-- Сообщение, если книг нет -->
      <div v-if="sortedBooks.length === 0" class="col-12 text-center">
        <div class="alert alert-info">
          📖 Коллекция пуста. Добавьте первую книгу!
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Состояние
const books = ref([])
const newBook = ref({
  title: '',
  description: '',
  imageUrl: ''
})
const sortBy = ref('date') // 'title' или 'date'
const defaultImage = 'https://via.placeholder.com/300x200?text=No+Cover'

// Вычисляемое свойство для сортированных книг
const sortedBooks = computed(() => {
  const booksCopy = [...books.value]
  
  if (sortBy.value === 'title') {
    return booksCopy.sort((a, b) => a.title.localeCompare(b.title))
  } else {
    return booksCopy.sort((a, b) => b.createdAt - a.createdAt)
  }
})

// Добавление книги
const addBook = () => {
  if (!newBook.value.title.trim()) return
  
  books.value.push({
    id: Date.now(),
    title: newBook.value.title.trim(),
    description: newBook.value.description.trim(),
    imageUrl: newBook.value.imageUrl.trim(),
    createdAt: Date.now()
  })
  
  // Очистка формы
  newBook.value = {
    title: '',
    description: '',
    imageUrl: ''
  }
}

// Удаление книги
const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

// Форматирование даты
const formatDate = (timestamp) => {
  const date = new Date(timestamp)
  return date.toLocaleDateString('ru-RU', {
    day: 'numeric',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit'
  })
}

// Обработка ошибки загрузки изображения
const handleImageError = (event) => {
  event.target.src = defaultImage
}
</script>

<style scoped>
.hover-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  cursor: pointer;
}

.hover-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.card-img-top-wrapper {
  height: 200px;
  overflow: hidden;
}

.card-img-top {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.hover-card:hover .card-img-top {
  transform: scale(1.05);
}

.card-footer {
  padding: 0.75rem 1rem;
}
</style>