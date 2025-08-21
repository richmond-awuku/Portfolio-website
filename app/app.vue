<template>
  <NuxtLayout>
    <Hero />
    <About />
    <Skills />
    <Portfolio />
    <Contact />
  </NuxtLayout>
</template>

<script setup>
import Hero from "~/components/Hero.vue";
import About from "~/components/About.vue";
import Skills from "~/components/Skills.vue";
import Portfolio from "~/components/Portfolio.vue";
import Contact from "~/components/Contact.vue";
</script>
