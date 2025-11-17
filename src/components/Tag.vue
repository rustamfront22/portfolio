<template>
  <span class="px-3 py-1 text-sm bg-gray-100 rounded-full text-gray-700 border border-gray-200">{{ text }}</span>
</template>

<script setup>
defineProps({ text: String })
</script>
