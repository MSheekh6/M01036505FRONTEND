<script setup>
import { computed, onMounted, ref } from 'vue'

const lessons = ref([])
const cartItems = ref([])
const currentView = ref('lessons')
const customerName = ref('')
const customerPhone = ref('')
const isLoading = ref(true)
const isSubmitting = ref(false)
const errorMessage = ref('')
const cartError = ref('')
const cartMessage = ref('')
const checkoutError = ref('')
const checkoutMessage = ref('')
const availabilityError = ref('')
const apiBaseUrl = 'https://m01036505backend.onrender.com'
const lessonsUrl = `${apiBaseUrl}/lessons`
const ordersUrl = `${apiBaseUrl}/orders`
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
      <p v-if="cartError" role="alert">{{ cartError }}</p>
      <p v-if="cartMessage" role="status">{{ cartMessage }}</p>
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

      <form aria-labelledby="checkout-title" @submit.prevent="submitOrder">
        <h3 id="checkout-title">Checkout details</h3>
        <p v-if="checkoutError" role="alert">{{ checkoutError }}</p>
        <p v-if="checkoutMessage" role="status">{{ checkoutMessage }}</p>
        <label for="customer-name">Name</label>
        <input
          id="customer-name"
          v-model="customerName"
          type="text"
          autocomplete="name"
          :aria-invalid="customerName.length > 0 && !isNameValid"
          :aria-describedby="customerName.length > 0 && !isNameValid ? 'name-help name-error' : 'name-help'"
        />
        <p id="name-help">Use letters and spaces only.</p>
        <p v-if="customerName.length > 0 && !isNameValid" id="name-error" role="alert">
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
          :aria-describedby="customerPhone.length > 0 && !isPhoneValid ? 'phone-help phone-error' : 'phone-help'"
        />
        <p id="phone-help">Use digits only.</p>
        <p v-if="customerPhone.length > 0 && !isPhoneValid" id="phone-error" role="alert">
          Enter a phone number using digits only.
        </p>

        <button type="submit" :disabled="!isCheckoutValid || isSubmitting">
          {{ isSubmitting ? 'Submitting...' : 'Checkout' }}
        </button>
        <p v-if="availabilityError" role="alert">{{ availabilityError }}</p>
      </form>
    </section>
  </main>
</template>
