<template>
  <header
    class="fixed top-0 left-0 w-full bg-white/90 backdrop-blur-sm z-50 shadow-sm"
  >
    <nav class="container mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <div class="text-2xl font-bold">Richmond Awuku</div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex space-x-8">
          <a
            href="#home"
            class="text-gray-700 hover:text-black transition-colors"
            >Home</a
          >
          <a
            href="#about"
            class="text-gray-700 hover:text-black transition-colors"
            >About</a
          >
          <a
            href="#skills"
            class="text-gray-700 hover:text-black transition-colors"
            >Skills</a
          >
          <a
            href="#portfolio"
            class="text-gray-700 hover:text-black transition-colors"
            >Portfolio</a
          >
          <a
            href="#contact"
            class="text-gray-700 hover:text-black transition-colors"
            >Contact</a
          >
        </div>

        <!-- Contact Button -->
        <div class="hidden md:block">
          <a href="#contact" class="btn-primary">Contact Me</a>
        </div>

        <!-- Mobile Menu Button -->
        <button @click="toggleMobileMenu" class="md:hidden">
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              :d="
                mobileMenuOpen
                  ? 'M6 18L18 6M6 6l12 12'
                  : 'M4 6h16M4 12h16M4 18h16'
              "
            />
          </svg>
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden mt-4 pb-4">
        <div class="flex flex-col space-y-4">
          <a
            href="#home"
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-black"
            >Home</a
          >
          <a
            href="#about"
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-black"
            >About</a
          >
          <a
            href="#skills"
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-black"
            >Skills</a
          >
          <a
            href="#portfolio"
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-black"
            >Portfolio</a
          >
          <a
            href="#contact"
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-black"
            >Contact</a
          >
          <a
            href="#contact"
            @click="toggleMobileMenu"
            class="btn-primary inline-block text-center"
            >Contact Me</a
          >
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup>
import { ref } from "vue";

const mobileMenuOpen = ref(false);

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};
</script>
