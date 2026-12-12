<script setup>
const lessons = [
  { topic: 'Mathematics', location: 'Hendon', price: 18, spaces: 5 },
  { topic: 'Science', location: 'Colindale', price: 20, spaces: 5 },
  { topic: 'English', location: 'Brent Cross', price: 16, spaces: 5 },
  { topic: 'Coding', location: 'Golders Green', price: 24, spaces: 5 },
  { topic: 'Art', location: 'Mill Hill', price: 17, spaces: 5 },
  { topic: 'Music', location: 'Edgware', price: 22, spaces: 5 },
  { topic: 'Drama', location: 'Finchley', price: 19, spaces: 5 },
  { topic: 'French', location: 'Burnt Oak', price: 18, spaces: 5 },
  { topic: 'Chess', location: 'Wembley', price: 15, spaces: 5 },
  { topic: 'Robotics', location: 'Kingsbury', price: 25, spaces: 5 },
]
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
      <ul>
        <li v-for="lesson in lessons" :key="lesson.topic">
          <h3>{{ lesson.topic }}</h3>
          <p>Location: {{ lesson.location }}</p>
          <p>Spaces: {{ lesson.spaces }}</p>
          <p>Price: £{{ lesson.price }}</p>
        </li>
      </ul>
    </section>
  </main>
</template>
