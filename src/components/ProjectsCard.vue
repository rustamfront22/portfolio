<template>
  <div class="bg-card p-6">
    <h2 class="text-lg font-semibold">Projects</h2>
    <div class="mt-4 space-y-4">
      <ProjectItem
        title="TodoList App"
        href="https://todolist-olive-seven.vercel.app"
        stack="Vue (Options API) · SCSS · Local Storage"
        description="CRUD задач, сохранение в Local Storage, адаптивная верстка."
      />
      <ProjectItem
        title="Market Store"
        href="https://market-olive.vercel.app"
        stack="Vue 3 (Composition API) · Pinia · REST API · SCSS"
        description="Интернет-магазин: корзина, фильтры, Pinia store."
      />
      <ProjectItem
        title="GitHub Finder"
        href="https://githubfinder-kohl.vercel.app"
        stack="Vue (Options API) · Pinia · REST API"
        description="Поиск профилей GitHub, отображение репозиториев."
      />
    </div>
  </div>
</template>

<script setup>
import ProjectItem from './ProjectItem.vue'
</script>
