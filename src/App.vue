<script setup>
import { computed, onMounted, ref } from 'vue'

const lessons = ref([])
const cartItems = ref([])
const currentView = ref('lessons')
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

const cartCount = computed(() => cartItems.value.reduce(
  (count, item) => count + item.quantity,
  0,
))

const cartTotal = computed(() => cartItems.value.reduce(
  (total, item) => total + item.price * item.quantity,
  0,
))

function addToCart(lesson) {
  if (lesson.space <= 0) {
    return
  }

  const cartItem = cartItems.value.find((item) => item.lessonId === lesson._id)
  if (cartItem) {
    cartItem.quantity += 1
  } else {
    cartItems.value.push({
      lessonId: lesson._id,
      topic: lesson.topic,
      price: lesson.price,
      quantity: 1,
    })
  }

  lesson.space -= 1
}

function removeFromCart(item) {
  const lesson = lessons.value.find((entry) => entry._id === item.lessonId)
  if (lesson) {
    lesson.space += item.quantity
  }

  cartItems.value = cartItems.value.filter((entry) => entry.lessonId !== item.lessonId)
}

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
      <nav aria-label="Page views">
        <button
          type="button"
          :aria-pressed="currentView === 'lessons'"
          @click="currentView = 'lessons'"
        >
          Lessons
        </button>
        <button
          type="button"
          :aria-pressed="currentView === 'cart'"
          @click="currentView = 'cart'"
        >
          Cart ({{ cartCount }})
        </button>
      </nav>
    </header>

    <section v-if="currentView === 'lessons'" aria-labelledby="lessons-title">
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
        <button type="button" :disabled="lesson.space <= 0" @click="addToCart(lesson)">
          Add to cart
        </button>
      </article>
    </section>

    <section v-else aria-labelledby="cart-title">
      <h2 id="cart-title">Shopping cart</h2>
      <p v-if="cartItems.length === 0">Your cart is empty.</p>
      <ul v-else>
        <li v-for="item in cartItems" :key="item.lessonId">
          <h3>{{ item.topic }}</h3>
          <p>Quantity: {{ item.quantity }}</p>
          <p>Price: £{{ item.price }} each</p>
          <p>Subtotal: £{{ item.price * item.quantity }}</p>
          <button type="button" @click="removeFromCart(item)">Remove</button>
        </li>
      </ul>
      <p v-if="cartItems.length > 0">Total: £{{ cartTotal }}</p>
    </section>
  </main>
</template>
