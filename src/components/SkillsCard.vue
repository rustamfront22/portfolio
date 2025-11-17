<template>
  <div class="bg-card p-6">
    <h3 class="font-semibold mb-3">Tech Stack</h3>
    <div class="flex flex-wrap gap-2">
      <Tag v-for="t in tags" :key="t" :text="t" />
    </div>

    <h3 class="font-semibold mt-4 mb-2">Soft Skills</h3>
    <ul class="list-disc list-inside space-y-1 text-sm text-gray-700">
      <li>Быстро обучаюсь</li>
      <li>Командная работа</li>
      <li>Внимание к деталям</li>
      <li>Ответственность</li>
    </ul>
  </div>
</template>

<script setup>
import Tag from './Tag.vue'

const tags = [
  'HTML5','CSS3','SCSS','JavaScript (ES6+)','Vue.js','Pinia','REST API','Local Storage','Git','Figma'
]
</script>
