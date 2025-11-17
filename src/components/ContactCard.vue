<template>
  <div class="bg-card">
    <h3 class="font-semibold mb-3">Contact</h3>
    <ul class="space-y-2 text-sm text-textSecondary">
      <li class="flex items-center gap-2">
        <Mail class="w-4 h-4 text-accent"/>
        rustamkurbanbaev22@gmail.com
      </li>
      <li class="flex items-center gap-2">
        <Phone class="w-4 h-4 text-accent"/>
        +998 99 398 30 19
      </li>
      <li class="flex items-center gap-2">
        <Github class="w-4 h-4 text-accent"/>
        <a href="https://github.com/rustamfront22" target="_blank" class="text-accent">github.com/rustamfront22</a>
      </li>
      <li class="flex items-center gap-2">
        <Linkedin class="w-4 h-4 text-accent"/>
        <a href="https://www.linkedin.com/in/rustam-kurbonbaev-7879b5281/" target="_blank" class="text-accent">linkedin.com/in/rustam-kurbonbaev</a>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { Mail, Phone, Github, Linkedin } from 'lucide-vue-next'
</script>