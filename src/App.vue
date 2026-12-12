<script setup>
import { computed, onMounted, ref } from 'vue'

const lessons = ref([])
const isLoading = ref(true)
const errorMessage = ref('')
const lessonsUrl = 'https://m01036505backend.onrender.com/lessons'
const sortField = ref('subject')
const sortDirection = ref('asc')
const lessonFields = {
  subject: 'topic',
  location: 'location',
  price: 'price',
  spaces: 'space',
}

const sortedLessons = computed(() => {
  const field = lessonFields[sortField.value]
  const direction = sortDirection.value === 'asc' ? 1 : -1

  return [...lessons.value].sort((left, right) => {
    const leftValue = left[field]
    const rightValue = right[field]

    if (typeof leftValue === 'number' && typeof rightValue === 'number') {
      return (leftValue - rightValue) * direction
    }

    return String(leftValue ?? '').localeCompare(String(rightValue ?? ''), undefined, {
      sensitivity: 'base',
    }) * direction
  })
})

onMounted(async () => {
  try {
    const response = await fetch(lessonsUrl)
    if (!response.ok) {
      throw new Error(`Lessons request failed with status ${response.status}.`)
    }

    const data = await response.json()
    if (!Array.isArray(data)) {
      throw new Error('The lessons endpoint returned an unexpected response.')
    }

    lessons.value = data
  } catch (error) {
    console.error('Failed to load lessons:', error)
    errorMessage.value = 'Lessons could not be loaded. Please try again later.'
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <main>
    <header>
      <h1>After-school lessons</h1>
      <p>
        Explore ten classes across the neighbourhood. Compare each lesson's location,
        available spaces and price.
      </p>
    </header>

    <section aria-labelledby="lessons-title">
      <h2 id="lessons-title">Lessons</h2>
      <label for="sort-field">Sort by</label>
      <select id="sort-field" v-model="sortField">
        <option value="subject">Subject</option>
        <option value="location">Location</option>
        <option value="price">Price</option>
        <option value="spaces">Spaces</option>
      </select>

      <label for="sort-direction">Order</label>
      <select id="sort-direction" v-model="sortDirection">
        <option value="asc">Ascending</option>
        <option value="desc">Descending</option>
      </select>

      <p v-if="isLoading">Loading lessons...</p>
      <p v-else-if="errorMessage" role="alert">{{ errorMessage }}</p>
      <p v-else-if="lessons.length === 0">No lessons are currently available.</p>
      <article v-else v-for="lesson in sortedLessons" :key="lesson._id">
        <h3>{{ lesson.topic }}</h3>
        <p>Location: {{ lesson.location }}</p>
        <p>Spaces: {{ lesson.space }}</p>
        <p>Price: £{{ lesson.price }}</p>
      </article>
    </section>
  </main>
</template>
