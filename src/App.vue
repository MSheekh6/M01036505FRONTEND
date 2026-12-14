<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const lessons = ref([])
const displayedLessons = ref([])
const teachers = ref([])
const cartItems = ref([])
const currentView = ref('lessons')
const searchTerm = ref('')
const selectedTeacherId = ref('')
const customerName = ref('')
const customerPhone = ref('')
const isLoading = ref(true)
const isLoadingTeachers = ref(true)
const isSubmitting = ref(false)
const errorMessage = ref('')
const teacherError = ref('')
const cartError = ref('')
const cartMessage = ref('')
const checkoutError = ref('')
const checkoutMessage = ref('')
const availabilityError = ref('')
const apiBaseUrl = 'https://m01036505backend.onrender.com'
const lessonsUrl = `${apiBaseUrl}/lessons`
const teachersUrl = `${apiBaseUrl}/teachers`
const ordersUrl = `${apiBaseUrl}/orders`
const sortField = ref('subject')
const sortDirection = ref('asc')
let searchTimeout
let activeLessonsRequest
let activeTeachersRequest
const lessonFields = {
  subject: 'topic',
  location: 'location',
  price: 'price',
  spaces: 'space',
}
const lessonImages = {
  mathematics: 'maths.png',
  maths: 'maths.png',
  science: 'science.png',
  english: 'english.png',
  coding: 'computer science.png',
  'computer science': 'computer science.png',
  art: 'art.png',
  music: 'music.png',
  drama: 'drama.png',
  french: 'french.png',
  chess: 'chess.png',
  robotics: 'robotics.png',
}

function getLessonImage(topic) {
  const image = lessonImages[String(topic).toLowerCase()]
  return image ? `${apiBaseUrl}/images/${encodeURIComponent(image)}` : ''
}

const sortedLessons = computed(() => {
  const field = lessonFields[sortField.value]
  const direction = sortDirection.value === 'asc' ? 1 : -1

  return [...displayedLessons.value].sort((left, right) => {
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

function updateDisplayedLessons(results) {
  const lessonsById = new Map(lessons.value.map((lesson) => [lesson._id, lesson]))

  // Reuse existing lessons so locally held cart quantities stay reflected in available spaces.
  displayedLessons.value = results.map((result) => {
    let lesson = lessonsById.get(result._id)

    if (!lesson) {
      lesson = result
      lessons.value.push(lesson)
      lessonsById.set(lesson._id, lesson)
      return lesson
    }

    const cartItem = cartItems.value.find((item) => item.lessonId === lesson._id)
    const remainingSpaces = Math.max(0, result.space - (cartItem?.quantity || 0))
    Object.assign(lesson, result)
    lesson.space = remainingSpaces
    return lesson
  })
}

async function loadLessons(search = '', teacherId = '') {
  activeLessonsRequest?.abort()
  const controller = new AbortController()
  activeLessonsRequest = controller
  isLoading.value = true
  errorMessage.value = ''

  try {
    const url = new URL(lessonsUrl)
    const trimmedSearch = search.trim()
    if (trimmedSearch) {
      url.searchParams.set('search', trimmedSearch)
    }
    if (teacherId) {
      url.searchParams.set('teacherId', teacherId)
    }

    const response = await fetch(url, { signal: controller.signal })
    if (!response.ok) {
      throw new Error(`Lessons request failed with status ${response.status}.`)
    }

    const data = await response.json()
    if (!Array.isArray(data)) {
      throw new Error('The lessons endpoint returned an unexpected response.')
    }

    updateDisplayedLessons(data)
  } catch (error) {
    if (error.name === 'AbortError') {
      return
    }

    console.error('Failed to load lessons:', error)
    errorMessage.value = 'Lessons could not be loaded. Please try again later.'
  } finally {
    if (activeLessonsRequest === controller) {
      isLoading.value = false
    }
  }
}

async function loadTeachers() {
  activeTeachersRequest?.abort()
  const controller = new AbortController()
  activeTeachersRequest = controller
  isLoadingTeachers.value = true
  teacherError.value = ''

  try {
    const response = await fetch(teachersUrl, { signal: controller.signal })
    if (!response.ok) {
      throw new Error(`Teachers request failed with status ${response.status}.`)
    }

    const data = await response.json()
    if (!Array.isArray(data) || data.some((teacher) => (
      typeof teacher._id !== 'string'
      || typeof teacher.firstName !== 'string'
      || typeof teacher.lastName !== 'string'
    ))) {
      throw new Error('The teachers endpoint returned an unexpected response.')
    }

    teachers.value = data
  } catch (error) {
    if (error.name === 'AbortError') {
      return
    }

    console.error('Failed to load teachers:', error)
    teacherError.value = 'Teachers could not be loaded. Please try again later.'
  } finally {
    if (activeTeachersRequest === controller) {
      isLoadingTeachers.value = false
    }
  }
}

const cartCount = computed(() => cartItems.value.reduce(
  (count, item) => count + item.quantity,
  0,
))

const cartTotal = computed(() => cartItems.value.reduce(
  (total, item) => total + item.price * item.quantity,
  0,
))

const isNameValid = computed(() => /^[A-Za-z]+(?: [A-Za-z]+)*$/.test(customerName.value.trim()))
const isPhoneValid = computed(() => /^\d+$/.test(customerPhone.value))
const isCheckoutValid = computed(
  () => isNameValid.value && isPhoneValid.value && cartItems.value.length > 0,
)

function addToCart(lesson) {
  if (lesson.space <= 0) {
    cartMessage.value = ''
    cartError.value = `${lesson.topic} is out of spaces and could not be added.`
    return
  }

  cartError.value = ''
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
  cartMessage.value = `${lesson.topic} added to your cart.`
}

function removeFromCart(item) {
  cartError.value = ''
  const lesson = lessons.value.find((entry) => entry._id === item.lessonId)
  if (lesson) {
    lesson.space += item.quantity
  }

  cartItems.value = cartItems.value.filter((entry) => entry.lessonId !== item.lessonId)
  cartMessage.value = `${item.topic} removed from your cart.`
}

async function submitOrder() {
  if (!isCheckoutValid.value || isSubmitting.value) {
    return
  }

  isSubmitting.value = true
  checkoutError.value = ''
  checkoutMessage.value = ''
  availabilityError.value = ''
  cartError.value = ''
  cartMessage.value = ''

  try {
    const availabilityUpdates = cartItems.value.map((item) => {
      const lesson = lessons.value.find((entry) => entry._id === item.lessonId)
      if (!lesson) {
        throw new Error(`Could not find lesson ${item.topic} to update its availability.`)
      }

      return { lessonId: item.lessonId, topic: item.topic, space: lesson.space }
    })

    const response = await fetch(ordersUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name: customerName.value.trim(),
        phone: customerPhone.value,
        lessonIDs: cartItems.value.map((item) => ({
          lessonId: item.lessonId,
          spaces: item.quantity,
        })),
      }),
    })
    const result = await response.json()

    if (!response.ok) {
      throw new Error(result.error || `Order request failed with status ${response.status}.`)
    }

    const orderId = result.orderId
    cartItems.value = []
    customerName.value = ''
    customerPhone.value = ''

    const updateResults = await Promise.allSettled(availabilityUpdates.map(async (update) => {
      const availabilityResponse = await fetch(`${lessonsUrl}/${update.lessonId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ space: update.space }),
      })

      if (!availabilityResponse.ok) {
        const availabilityError = await availabilityResponse.json()
        throw new Error(
          availabilityError.error
          || `Availability update failed with status ${availabilityResponse.status}.`,
        )
      }
    }))
    const failedUpdates = updateResults
      .map((result, index) => ({ result, topic: availabilityUpdates[index].topic }))
      .filter(({ result }) => result.status === 'rejected')

    if (failedUpdates.length > 0) {
      failedUpdates.forEach(({ result, topic }) => {
        console.error(`Failed to update availability for ${topic}:`, result.reason)
      })
      checkoutMessage.value = `Order ${orderId} was submitted successfully.`
      availabilityError.value = `Availability could not be updated for ${failedUpdates.map(({ topic }) => topic).join(', ')}. Refresh lessons before ordering again.`
    } else {
      checkoutMessage.value = `Order submitted successfully. Order ID: ${orderId}. Lesson availability updated.`
    }
  } catch (error) {
    console.error('Failed to submit order:', error)
    checkoutError.value = error.message || 'Order could not be submitted. Please try again.'
  } finally {
    isSubmitting.value = false
  }
}

watch([searchTerm, selectedTeacherId], ([search, teacherId]) => {
  clearTimeout(searchTimeout)
  searchTimeout = setTimeout(() => loadLessons(search, teacherId), 250)
})

onMounted(() => {
  loadLessons(searchTerm.value, selectedTeacherId.value)
  loadTeachers()
})

onBeforeUnmount(() => {
  clearTimeout(searchTimeout)
  activeLessonsRequest?.abort()
  activeTeachersRequest?.abort()
})
</script>

<template>
  <main>
    <header>
      <h1>After-school lessons</h1>
      <button
        class="cart-toggle"
        type="button"
        :disabled="currentView === 'lessons' && cartCount === 0"
        @click="currentView = currentView === 'lessons' ? 'cart' : 'lessons'"
      >
        {{ currentView === 'lessons' ? `Cart (${cartCount})` : 'Lessons' }}
      </button>
    </header>

    <p v-if="cartError" class="message error" role="alert">{{ cartError }}</p>
    <p v-if="cartMessage" class="message" role="status">{{ cartMessage }}</p>

    <template v-if="currentView === 'lessons'">
      <p v-if="teacherError" class="message error" role="alert">{{ teacherError }}</p>

      <div class="sort-controls">
        <label for="teacher-filter">Teacher</label>
        <select
          id="teacher-filter"
          v-model="selectedTeacherId"
          :disabled="isLoadingTeachers"
        >
          <option value="">All teachers</option>
          <option v-for="teacher in teachers" :key="teacher._id" :value="teacher._id">
            {{ teacher.firstName }} {{ teacher.lastName }}
          </option>
        </select>

        <label for="lesson-search">Search</label>
        <input
          id="lesson-search"
          v-model="searchTerm"
          type="search"
          placeholder="Search lessons"
        />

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
      </div>

      <p v-if="isLoading">Loading lessons...</p>
      <p v-else-if="errorMessage" class="message error" role="alert">{{ errorMessage }}</p>
      <p v-else-if="displayedLessons.length === 0">
        {{ searchTerm.trim() || selectedTeacherId
          ? 'No lessons match your filters.'
          : 'No lessons are currently available.' }}
      </p>
      <div v-else class="lesson-grid">
        <article v-for="lesson in sortedLessons" :key="lesson._id" class="lesson-card">
          <img
            v-if="getLessonImage(lesson.topic)"
            class="lesson-image"
            :src="getLessonImage(lesson.topic)"
            :alt="`${lesson.topic} lesson`"
            loading="lazy"
          />
          <h2>{{ lesson.topic }}</h2>
          <p>Location: {{ lesson.location }}</p>
          <p>Price: £{{ lesson.price }}</p>
          <p>Spaces: {{ lesson.space }}</p>
          <button type="button" :disabled="lesson.space <= 0" @click="addToCart(lesson)">
            Add to cart
          </button>
        </article>
      </div>
    </template>

    <section v-else class="cart-view" aria-labelledby="cart-title">
      <h2 id="cart-title">Shopping cart</h2>
      <p v-if="cartItems.length === 0">Your cart is empty.</p>
      <ul v-else class="cart-list">
        <li v-for="item in cartItems" :key="item.lessonId" class="cart-item">
          <div>
            <h3>{{ item.topic }}</h3>
            <p>Quantity: {{ item.quantity }}</p>
            <p>£{{ item.price }} each · Subtotal: £{{ item.price * item.quantity }}</p>
          </div>
          <button type="button" class="secondary-button" @click="removeFromCart(item)">
            Remove
          </button>
        </li>
      </ul>
      <p v-if="cartItems.length > 0" class="cart-total">Total: £{{ cartTotal }}</p>

      <form class="checkout-form" aria-labelledby="checkout-title" @submit.prevent="submitOrder">
        <h3 id="checkout-title">Checkout</h3>
        <p v-if="checkoutError" class="message error" role="alert">{{ checkoutError }}</p>
        <p v-if="checkoutMessage" class="message" role="status">{{ checkoutMessage }}</p>
        <p v-if="availabilityError" class="message error" role="alert">{{ availabilityError }}</p>

        <label for="customer-name">Name</label>
        <input
          id="customer-name"
          v-model="customerName"
          type="text"
          autocomplete="name"
          :aria-invalid="customerName.length > 0 && !isNameValid"
          :aria-describedby="customerName.length > 0 && !isNameValid ? 'name-error' : undefined"
        />
        <p v-if="customerName.length > 0 && !isNameValid" id="name-error" class="field-error" role="alert">
          Enter a name using letters and spaces only.
        </p>

        <label for="customer-phone">Phone</label>
        <input
          id="customer-phone"
          v-model="customerPhone"
          type="tel"
          inputmode="numeric"
          autocomplete="tel"
          :aria-invalid="customerPhone.length > 0 && !isPhoneValid"
          :aria-describedby="customerPhone.length > 0 && !isPhoneValid ? 'phone-error' : undefined"
        />
        <p v-if="customerPhone.length > 0 && !isPhoneValid" id="phone-error" class="field-error" role="alert">
          Enter a phone number using digits only.
        </p>

        <button type="submit" :disabled="!isCheckoutValid || isSubmitting">
          {{ isSubmitting ? 'Submitting...' : 'Checkout' }}
        </button>
      </form>
    </section>
  </main>
</template>

<style>
:root {
  --brand-red: #c8102e;
  --brand-red-dark: #a50d26;
  --text-color: #171717;
  --border-color: #d5d5d5;
}

body {
  margin: 0;
  background: #f7f7f7;
  color: var(--text-color);
  font-family: Arial, sans-serif;
}

button,
select,
input {
  font: inherit;
}

button {
  padding: 0.6rem 0.9rem;
  border: 0;
  border-radius: 7px;
  background: var(--brand-red);
  color: white;
  cursor: pointer;
}

button:hover:not(:disabled) {
  background: var(--brand-red-dark);
}

button:disabled {
  background: #a6a6a6;
  cursor: not-allowed;
}

main {
  max-width: 1500px;
  margin: 0 auto;
  padding: 24px;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

h1 {
  margin: 0;
  color: var(--brand-red);
}

.cart-toggle {
  min-width: 105px;
}

.sort-controls {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-bottom: 1rem;
}

select,
input {
  padding: 0.55rem 0.7rem;
  border: 1px solid var(--border-color);
  border-radius: 7px;
  background: white;
}

.lesson-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 230px), 1fr));
  gap: 1rem;
}

.lesson-card {
  padding: 1rem;
  border-radius: 12px;
  border: 1px solid #e5e5e5;
  background: white;
  box-shadow: 0 2px 8px rgb(0 0 0 / 8%);
  text-align: center;
}

.lesson-image {
  width: 96px;
  height: 96px;
  object-fit: contain;
}

.lesson-card h2 {
  margin: 0.5rem 0 1rem;
  font-size: 1.25rem;
}

.lesson-card p {
  margin: 0.4rem 0;
}

.lesson-card button {
  margin-top: 0.5rem;
}

.message,
.field-error {
  color: #315d36;
}

.error,
.field-error {
  color: #a32626;
}

.cart-view,
.checkout-form {
  max-width: 680px;
}

.cart-list {
  display: grid;
  gap: 0.75rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem;
  border-radius: 10px;
  background: white;
}

.cart-item h3,
.cart-item p {
  margin: 0 0 0.4rem;
}

.secondary-button {
  background: #ededed;
  color: var(--text-color);
}

.secondary-button:hover:not(:disabled) {
  background: #dcdcdc;
}

.cart-total {
  font-weight: 700;
}

.checkout-form {
  display: grid;
  gap: 0.6rem;
  margin-top: 1.5rem;
}

.checkout-form h3,
.checkout-form p {
  margin: 0;
}

.checkout-form button {
  justify-self: start;
  margin-top: 0.4rem;
}

@media (max-width: 520px) {
  main {
    padding: 16px;
  }

  .cart-item {
    align-items: flex-start;
  }
}
</style>
