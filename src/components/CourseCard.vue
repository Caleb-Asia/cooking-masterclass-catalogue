<script setup>
defineProps({
  course: {
    type: Object,
    required: true,
  },
  isSaved: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['toggle-wishlist'])

const currencyFormatter = new Intl.NumberFormat('en-ZA', {
  style: 'currency',
  currency: 'ZAR',
  maximumFractionDigits: 0,
})
</script>

<template>
  <article class="course-card" :class="{ unavailable: !course.available }">
    <div class="course-card__image" :style="{ '--accent': course.accent }">
      <span class="level-badge">{{ course.level }}</span>
      <span v-if="!course.available" class="status-badge">Sold Out</span>
    </div>

    <div class="course-card__body">
      <div>
        <h2>{{ course.title }}</h2>
        <p>{{ course.chef }}</p>
      </div>

      <dl class="course-meta">
        <div>
          <dt>Duration</dt>
          <dd>{{ course.duration }}</dd>
        </div>
        <div>
          <dt>Price</dt>
          <dd>{{ currencyFormatter.format(course.price) }}</dd>
        </div>
      </dl>

      <button
        class="save-button"
        :class="{ saved: isSaved }"
        type="button"
        :disabled="!course.available"
        @click="$emit('toggle-wishlist', course.id)"
      >
        <span aria-hidden="true">{{ isSaved ? '♥' : '♡' }}</span>
        {{ isSaved ? 'Saved' : course.available ? 'Save course' : 'Unavailable' }}
      </button>
    </div>
  </article>
</template>
