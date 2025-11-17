<template>
  <div class="min-h-screen py-12 px-4 sm:px-6 lg:px-8 bg-gray-50 flex justify-center">
    <div class="w-full max-w-4xl">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <aside class="lg:col-span-1">
          <ProfileCard />
          <ContactCard class="mt-6"/>
          <SkillsCard class="mt-6"/>
        </aside>
        <main class="lg:col-span-2">
          <Header />
          <ProjectsCard class="mt-6"/>
          <EducationCard class="mt-6"/>
          <AboutCard class="mt-6"/>
          <Footer class="mt-8"/>
        </main>
      </div>
    </div>
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import ProfileCard from './components/ProfileCard.vue'
import ContactCard from './components/ContactCard.vue'
import SkillsCard from './components/SkillsCard.vue'
import ProjectsCard from './components/ProjectsCard.vue'
import EducationCard from './components/EducationCard.vue'
import AboutCard from './components/AboutCard.vue'
import Footer from './components/Footer.vue'
</script>
