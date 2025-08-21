<template>
  <section id="skills" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <h2 class="section-title">Skills</h2>

      <!-- Using Now Section -->
      <div class="max-w-6xl mx-auto mb-16">
        <h3 class="text-2xl font-bold text-center mb-8">Using Now:</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
          <div
            class="skill-item text-center transition-transform duration-300 hover:scale-105"
            v-for="skill in currentSkills"
            :key="skill.name"
          >
            <div
              class="w-16 h-16 mx-auto mb-4 flex items-center justify-center rounded-lg"
              :style="{ backgroundColor: skill.color }"
            >
              <img
                v-if="skill.icon"
                :src="skill.icon"
                :alt="skill.name"
                class="w-10 h-10"
              />
              <span v-else class="text-white font-bold text-xl">{{
                skill.name.charAt(0)
              }}</span>
            </div>
            <h4 class="text-center font-medium text-gray-700">
              {{ skill.name }}
            </h4>
          </div>
        </div>
      </div>

      <!-- Learning Section -->
      <div class="max-w-6xl mx-auto mb-16">
        <h3 class="text-2xl font-bold text-center mb-8">Learning:</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
          <div
            class="skill-item text-center transition-transform duration-300 hover:scale-105"
            v-for="skill in learningSkills"
            :key="skill.name"
          >
            <div
              class="w-16 h-16 mx-auto mb-4 flex items-center justify-center rounded-lg"
              :style="{ backgroundColor: skill.color }"
            >
              <img
                v-if="skill.icon"
                :src="skill.icon"
                :alt="skill.name"
                class="w-10 h-10"
              />
              <span v-else class="text-white font-bold text-xl">{{
                skill.name.charAt(0)
              }}</span>
            </div>
            <h4 class="text-center font-medium text-gray-700">
              {{ skill.name }}
            </h4>
          </div>
        </div>
      </div>

      <!-- Other Skills Section -->
      <div class="max-w-6xl mx-auto">
        <h3 class="text-2xl font-bold text-center mb-8">Other Skills:</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
          <div
            class="skill-item text-center transition-transform duration-300 hover:scale-105"
            v-for="skill in otherSkills"
            :key="skill.name"
          >
            <div
              class="w-16 h-16 mx-auto mb-4 flex items-center justify-center rounded-lg"
              :style="{ backgroundColor: skill.color }"
            >
              <img
                v-if="skill.icon"
                :src="skill.icon"
                :alt="skill.name"
                class="w-10 h-10"
              />
              <span v-else class="text-white font-bold text-xl">{{
                skill.name.charAt(0)
              }}</span>
            </div>
            <h4 class="text-center font-medium text-gray-700">
              {{ skill.name }}
            </h4>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const currentSkills = [
  {
    name: "HTML5",
    color: "#e34f26",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg",
  },
  {
    name: "CSS3",
    color: "#1572b6",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg",
  },
  {
    name: "SASS",
    color: "#cc6699",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sass/sass-original.svg",
  },
  {
    name: "JavaScript",
    color: "#f7df1e",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg",
  },
  {
    name: "React",
    color: "#61dafb",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg",
  },
  {
    name: "Bootstrap",
    color: "#7952b3",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bootstrap/bootstrap-plain.svg",
  },
  {
    name: "Git",
    color: "#f05032",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg",
  },
  {
    name: "Figma",
    color: "#f24e1e",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/figma/figma-original.svg",
  },
];

const learningSkills = [
  {
    name: "Node.js",
    color: "#339933",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg",
  },
  {
    name: "MySQL",
    color: "#4479a1",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg",
  },
  {
    name: "MongoDB",
    color: "#47a248",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg",
  },
  {
    name: "TypeScript",
    color: "#3178c6",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg",
  },
];

const otherSkills = [
  {
    name: "English",
    color: "#012169",
    icon: "https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/english.svg",
  },
  {
    name: "German",
    color: "#dd0000",
    icon: "https://cdn.jsdelivr.net/gh/simple-icons/simple-icons/icons/german.svg",
  },
  {
    name: "Google",
    color: "#4285f4",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/google/google-original.svg",
  },
  {
    name: "C",
    color: "#a8b9cc",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg",
  },
];
</script>

<style scoped></style>
