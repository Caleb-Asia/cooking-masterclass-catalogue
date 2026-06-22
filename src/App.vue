<script setup>
import { computed, ref } from 'vue'
import CourseCard from './components/CourseCard.vue'

const courses = [
  {
    id: 1,
    title: 'Italian Pasta from Scratch',
    chef: 'Chef Marco Bellini',
    level: 'Beginner',
    price: 750,
    available: true,
    duration: '2.5 hours',
    accent: '#d95d39',
  },
  {
    id: 2,
    title: 'Modern French Pastry',
    chef: 'Chef Amelie Laurent',
    level: 'Advanced',
    price: 1250,
    available: false,
    duration: '4 hours',
    accent: '#8a5a44',
  },
  {
    id: 3,
    title: 'Sushi Rolling Essentials',
    chef: 'Chef Hana Mori',
    level: 'Intermediate',
    price: 980,
    available: true,
    duration: '3 hours',
    accent: '#2f6f73',
  },
  {
    id: 4,
    title: 'Cape Malay Spice Kitchen',
    chef: 'Chef Aisha Davids',
    level: 'Beginner',
    price: 690,
    available: true,
    duration: '2 hours',
    accent: '#c0842e',
  },
  {
    id: 5,
    title: 'Plant-Based Fine Dining',
    chef: 'Chef Noah Green',
    level: 'Intermediate',
    price: 890,
    available: true,
    duration: '3.5 hours',
    accent: '#527853',
  },
  {
    id: 6,
    title: 'Artisan Bread Workshop',
    chef: 'Chef Thabo Maseko',
    level: 'Beginner',
    price: 820,
    available: false,
    duration: '3 hours',
    accent: '#9d6b53',
  },
  {
    id: 7,
    title: 'Thai Street Food Classics',
    chef: 'Chef Mali Chai',
    level: 'Intermediate',
    price: 930,
    available: true,
    duration: '3 hours',
    accent: '#b94e48',
  },
  {
    id: 8,
    title: 'Chocolate Tempering Lab',
    chef: 'Chef Sofia Mendes',
    level: 'Advanced',
    price: 1180,
    available: true,
    duration: '4 hours',
    accent: '#5b3a2e',
  },
  {
    id: 9,
    title: 'Knife Skills for Home Cooks',
    chef: 'Chef Daniel Okafor',
    level: 'Beginner',
    price: 560,
    available: true,
    duration: '1.5 hours',
    accent: '#4f6f52',
  },
]

const savedCourseIds = ref([])
const showAvailableOnly = ref(false)

const wishlistCount = computed(() => savedCourseIds.value.length)

const visibleCourses = computed(() => {
  if (!showAvailableOnly.value) {
    return courses
  }

  return courses.filter((course) => course.available)
})

function toggleWishlist(courseId) {
  const currentIds = savedCourseIds.value

  if (currentIds.includes(courseId)) {
    savedCourseIds.value = currentIds.filter((id) => id !== courseId)
    return
  }

  savedCourseIds.value = [...currentIds, courseId]
}
</script>

<template>
  <header class="site-header">
    <div class="brand">
      <span class="brand-mark">CM</span>
      <div>
        <p>Cooking Masterclass</p>
        <span>Interactive course catalogue</span>
      </div>
    </div>

    <div class="wishlist-pill" :class="{ pulse: wishlistCount > 0 }">
      <span aria-hidden="true">♡</span>
      <strong>{{ wishlistCount }}</strong>
      <span>saved</span>
    </div>
  </header>

  <main>
    <section class="intro-section" aria-labelledby="catalogue-title">
      <div>
        <p class="eyebrow">Fresh skills, taught by chefs</p>
        <h1 id="catalogue-title">Browse cooking courses for every confidence level.</h1>
      </div>

      <label class="filter-toggle">
        <input v-model="showAvailableOnly" type="checkbox" />
        <span>Available only</span>
      </label>
    </section>

    <section class="course-grid" aria-label="Cooking courses">
      <CourseCard
        v-for="course in visibleCourses"
        :key="course.id"
        :course="course"
        :is-saved="savedCourseIds.includes(course.id)"
        @toggle-wishlist="toggleWishlist"
      />
    </section>
  </main>
</template>
