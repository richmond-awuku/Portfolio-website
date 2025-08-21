<template>
  <section id="projects" class="py-20 bg-gray-50 dark:bg-gray-900">
    <div class="container mx-auto px-4">
      <h2 class="section-title text-gray-900 dark:text-white">Projects</h2>
      <div class="max-w-4xl mx-auto text-center mb-16">
        <p class="text-lg text-gray-600 dark:text-gray-300 leading-relaxed">
          Here are some of my featured projects. Each one showcases my skills in
          frontend development and UI design.
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <ProjectCard
          title="Portfolio Website"
          description="A modern portfolio website built with Nuxt.js and Tailwind CSS. Responsive and fast."
          image="/placeholder.svg"
          link="https://your-portfolio-link.com"
        />
        <ProjectCard
          title="E-commerce Store"
          description="A full-featured e-commerce store with shopping cart and payment integration."
          image="/placeholder.svg"
          link="https://your-ecommerce-link.com"
        />
        <ProjectCard
          title="Blog Platform"
          description="A customizable blog platform with markdown support and user authentication."
          image="/placeholder.svg"
          link="https://your-blog-link.com"
        />
      </div>
      <Portfolio />
    </div>
  </section>
</template>

<script setup>
import ProjectCard from "~/components/ProjectCard.vue";
import Portfolio from "~/components/Portfolio.vue";
</script>
