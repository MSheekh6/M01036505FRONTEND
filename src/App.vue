<script setup>
import { onMounted, ref } from 'vue'

const lessons = ref([])
const isLoading = ref(true)
const errorMessage = ref('')
const lessonsUrl = 'https://m01036505backend.onrender.com/lessons'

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
      <p v-if="isLoading">Loading lessons...</p>
      <p v-else-if="errorMessage" role="alert">{{ errorMessage }}</p>
      <p v-else-if="lessons.length === 0">No lessons are currently available.</p>
      <article v-else v-for="lesson in lessons" :key="lesson._id">
        <h3>{{ lesson.topic }}</h3>
        <p>Location: {{ lesson.location }}</p>
        <p>Spaces: {{ lesson.space }}</p>
        <p>Price: £{{ lesson.price }}</p>
      </article>
    </section>
  </main>
</template>
