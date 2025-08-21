<template>
  <section id="about" class="py-20 bg-gray-50">
    <div class="container mx-auto px-4">
      <h2 class="section-title">About Me</h2>

      <div class="max-w-4xl mx-auto text-center mb-16">
        <p class="text-lg text-gray-600 leading-relaxed">
          I'm a passionate front-end developer and UI designer with expertise in
          creating beautiful, functional, and user-centered digital experiences.
          I combine technical skills with creative vision to bring ideas to
          life.
        </p>
      </div>

      <!-- Services Grid -->
      <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
        <div class="skill-card">
          <div
            class="w-16 h-16 bg-black rounded-full flex items-center justify-center mx-auto mb-6"
          >
            <svg
              class="w-8 h-8 text-white"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"
              />
            </svg>
          </div>
          <h3 class="text-xl font-bold mb-4">Development</h3>
          <p class="text-gray-600">
            Creating responsive, performant web applications using modern
            JavaScript frameworks like nuxt.js, angular.js, react.js and best
            practices for optimal user experience.
          </p>
        </div>

        <div class="skill-card">
          <div
            class="w-16 h-16 bg-black rounded-full flex items-center justify-center mx-auto mb-6"
          >
            <svg
              class="w-8 h-8 text-white"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zM21 5a2 2 0 00-2-2h-4a2 2 0 00-2 2v12a4 4 0 004 4h4a2 2 0 002-2V5z"
              />
            </svg>
          </div>
          <h3 class="text-xl font-bold mb-4">Design</h3>
          <p class="text-gray-600">
            Crafting intuitive user interfaces and engaging user experiences
            with a focus on usability, accessibility, and visual appeal.
          </p>
        </div>

        <div class="skill-card">
          <div
            class="w-16 h-16 bg-black rounded-full flex items-center justify-center mx-auto mb-6"
          >
            <svg
              class="w-8 h-8 text-white"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"
              />
            </svg>
          </div>
          <h3 class="text-xl font-bold mb-4">Maintenance</h3>
          <p class="text-gray-600">
            Providing ongoing support, updates, and optimizations to ensure your
            digital products remain current, secure, and performing at their
            best.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
