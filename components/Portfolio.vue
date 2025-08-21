<template>
  <section id="portfolio" class="py-20 bg-gray-50">
    <div class="container mx-auto px-4">
      <h2 class="section-title">Portfolio</h2>

      <!-- Portfolio Grid -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-6xl mx-auto">
        <div
          v-for="project in projects"
          :key="project.id"
          class="group relative overflow-hidden rounded-lg shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2"
        >
          <div class="aspect-w-16 aspect-h-12">
            <img
              :src="project.image"
              :alt="project.title"
              class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-500"
            />
          </div>

          <!-- Overlay -->
          <div
            class="absolute inset-0 bg-black bg-opacity-0 group-hover:bg-opacity-70 transition-all duration-300 flex items-center justify-center"
          >
            <div
              class="text-white text-center opacity-0 group-hover:opacity-100 transition-opacity duration-300 transform translate-y-4 group-hover:translate-y-0"
            >
              <h3 class="text-xl font-bold mb-2">{{ project.title }}</h3>
              <p class="text-sm mb-4">{{ project.description }}</p>
              <div class="space-x-2">
                <a
                  :href="project.liveUrl"
                  class="inline-block bg-white text-black px-4 py-2 rounded-full text-sm font-medium hover:bg-gray-200 transition-colors"
                >
                  View Live
                </a>
                <a
                  :href="project.codeUrl"
                  class="inline-block border border-white text-white px-4 py-2 rounded-full text-sm font-medium hover:bg-white hover:text-black transition-all"
                >
                  View Code
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    id: 1,
    title: "E-Commerce Platform",
    description: "Modern shopping experience with React & Node.js",
    image:
      "https://images.pexels.com/photos/230544/pexels-photo-230544.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
  {
    id: 2,
    title: "Task Management App",
    description: "Productivity app built with Vue.js",
    image:
      "https://images.pexels.com/photos/196644/pexels-photo-196644.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
  {
    id: 3,
    title: "Weather Dashboard",
    description: "Real-time weather data visualization",
    image:
      "https://images.pexels.com/photos/1118873/pexels-photo-1118873.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
  {
    id: 4,
    title: "Restaurant Website",
    description: "Elegant dining experience showcase",
    image:
      "https://images.pexels.com/photos/941861/pexels-photo-941861.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
  {
    id: 5,
    title: "Fitness Tracker",
    description: "Health & wellness monitoring app",
    image:
      "https://images.pexels.com/photos/1552242/pexels-photo-1552242.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
  {
    id: 6,
    title: "Creative Agency Site",
    description: "Portfolio showcase for design studio",
    image:
      "https://images.pexels.com/photos/196645/pexels-photo-196645.jpeg?auto=compress&cs=tinysrgb&w=600",
    liveUrl: "#",
    codeUrl: "#",
  },
];
</script>
