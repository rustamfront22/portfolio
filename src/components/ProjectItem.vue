<script setup>
const props = defineProps({
  title: String,
  href: String,
  stack: String,
  description: String
})
</script>

<template>
  <article class="p-4 border border-gray-100 rounded-md hover:shadow">
    <header class="flex items-center justify-between">
      <h3 class="font-medium text-textPrimary">{{ title }}</h3>
      <a :href="href" target="_blank" class="text-sm text-accent hover:text-accent-dark">Открыть</a>
    </header>
    <p class="text-xs text-textSecondary mt-1">{{ stack }}</p>
    <p class="mt-2 text-sm text-textSecondary">{{ description }}</p>
  </article>
</template>
