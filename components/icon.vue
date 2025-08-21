<!-- <template>
  <span :class="iconClass">
    <span v-if="name === 'heroicons:sun'">☀️</span>
    <span v-else-if="name === 'heroicons:moon'">🌙</span>
    <span v-else-if="name === 'heroicons:bars-3'">☰</span>
    <span v-else-if="name === 'heroicons:x-mark'">✕</span>
    <span v-else-if="name === 'heroicons:eye'">👁️</span>
    <span v-else-if="name === 'heroicons:arrow-down-tray'">⬇️</span>
    <span v-else-if="name === 'heroicons:code-bracket'">💻</span>
    <span v-else-if="name === 'heroicons:light-bulb'">💡</span>
    <span v-else-if="name === 'heroicons:chevron-down'">⌄</span>
    <span v-else-if="name === 'heroicons:envelope'">✉️</span>
    <span v-else-if="name === 'heroicons:phone'">📞</span>
    <span v-else-if="name === 'heroicons:map-pin'">📍</span>
    <span v-else-if="name === 'heroicons:paper-airplane'">✈️</span>
    <span v-else-if="name === 'heroicons:arrow-path'">↻</span>
    <span v-else-if="name === 'heroicons:briefcase'">💼</span>
    <span v-else-if="name === 'heroicons:chat-bubble-left-ellipsis'">💬</span>
    <span v-else-if="name === 'heroicons:camera'">📷</span>
    <span v-else>•</span>
  </span>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  name: {
    type: String,
    required: true,
  },
  class: {
    type: String,
    default: "",
  },
});

const iconClass = computed(() => {
  return `inline-block ${props.class}`;
});
</script> -->
