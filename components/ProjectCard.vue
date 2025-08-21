<template>
  <div
    class="bg-white dark:bg-gray-800 rounded-lg shadow-md p-6 hover:shadow-xl transition-shadow cursor-pointer"
  >
    <img
      v-if="image"
      :src="image"
      alt="Project image"
      class="w-full h-40 object-cover rounded mb-4"
    />
    <h3 class="text-xl font-semibold mb-2 text-gray-900 dark:text-white">
      {{ title }}
    </h3>
    <p class="text-gray-700 dark:text-gray-300 mb-4">{{ description }}</p>
    <a
      v-if="link"
      :href="link"
      target="_blank"
      class="text-blue-600 dark:text-blue-400 underline"
      >View Project</a
    >
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
  image: String,
  link: String,
});
</script>
