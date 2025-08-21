<template>
  <div>
    <!-- Navigation Bar -->
    <AppHeader />

    <!-- Hero Section -->
    <HeroSection />

    <!-- IT Berries Feature Section -->
    <section class="bg-black text-white py-12 relative overflow-hidden">
      <div
        class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row items-center justify-between"
      >
        <div class="md:w-2/3">
          <h2 class="text-2xl md:text-3xl font-bold mb-4">IT BERRIES</h2>
          <p class="mb-6 text-gray-200">
            Main section with a black, slanted background and feature text.
            Solid primary area with bold white text and a 'Read More' button.
            You can add more details or a call to action here as needed.
          </p>
          <button class="btn-primary">READ MORE</button>
        </div>
        <div class="md:w-1/3 flex justify-end">
          <span
            class="text-[8rem] font-black opacity-10 absolute right-0 top-0 select-none pointer-events-none"
            >IT</span
          >
        </div>
      </div>
    </section>

    <!-- About Section -->
    <AboutSection />

    <!-- Skills Section -->
    <SkillSection />

    <!-- Portfolio Section -->
    <ProjectSection />

    <!-- Contact Section -->
    <ContactSection />

    <!-- Footer -->
    <AppFooter />
  </div>
</template>

<script setup>
import AppHeader from "~/components/AppHeader.vue";
import HeroSection from "~/components/HeroSection.vue";
import AboutSection from "~/components/AboutSection.vue";
import SkillSection from "~/components/SkillSection.vue";
import ProjectSection from "~/components/ProjectSection.vue";
import ContactSection from "~/components/ContactSection.vue";
import AppFooter from "~/components/AppFooter.vue";
</script>
