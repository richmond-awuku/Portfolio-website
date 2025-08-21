<template>
  <section id="contact" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <h2 class="section-title">Contact</h2>

      <div class="max-w-4xl mx-auto">
        <div class="text-center mb-12">
          <p class="text-lg text-gray-600">
            Let's work together on your next project. I'm always excited to take
            on new challenges and create something amazing.
          </p>
        </div>

        <!-- Contact Form -->
        <!-- <form @submit.prevent="submitForm" class="max-w-2xl mx-auto space-y-6">
          <div class="grid md:grid-cols-2 gap-6">
            <div>
              <label
                for="name"
                class="block text-sm font-medium text-gray-700 mb-2"
              >
                Full Name *
              </label>
              <input
                type="text"
                id="name"
                v-model="form.name"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
                placeholder="Your name"
              />
            </div>
            <div>
              <label
                for="email"
                class="block text-sm font-medium text-gray-700 mb-2"
              >
                Email Address *
              </label>
              <input
                type="email"
                id="email"
                v-model="form.email"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
                placeholder="your.email@example.com"
              />
            </div>
          </div>

          <div>
            <label
              for="subject"
              class="block text-sm font-medium text-gray-700 mb-2"
            >
              Subject *
            </label>
            <input
              type="text"
              id="subject"
              v-model="form.subject"
              required
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
              placeholder="Project inquiry"
            />
          </div>

          <div>
            <label
              for="message"
              class="block text-sm font-medium text-gray-700 mb-2"
            >
              Message *
            </label>
            <textarea
              id="message"
              v-model="form.message"
              required
              rows="6"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all resize-none"
              placeholder="Tell me about your project..."
            ></textarea>
          </div>

          <div class="text-center">
            <button
              type="submit"
              :disabled="isSubmitting"
              class="btn-primary disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {{ isSubmitting ? "Sending..." : "Send Message" }}
            </button>
          </div> -->
        <!-- </form> -->
        <!-- Contact Form -->
        <form @submit.prevent="submitForm" class="max-w-2xl mx-auto space-y-6">
          <div class="grid md:grid-cols-2 gap-6">
            <div>
              <label
                for="name"
                class="block text-sm font-medium text-gray-700 mb-2"
                >Full Name *</label
              >
              <input
                type="text"
                id="name"
                v-model="form.name"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
                placeholder="Your name"
              />
            </div>
            <div>
              <label
                for="email"
                class="block text-sm font-medium text-gray-700 mb-2"
                >Email Address *</label
              >
              <input
                type="email"
                id="email"
                v-model="form.email"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
                placeholder="your.email@example.com"
              />
            </div>
          </div>

          <div>
            <label
              for="subject"
              class="block text-sm font-medium text-gray-700 mb-2"
              >Subject *</label
            >
            <input
              type="text"
              id="subject"
              v-model="form.subject"
              required
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all"
              placeholder="Project inquiry"
            />
          </div>

          <div>
            <label
              for="message"
              class="block text-sm font-medium text-gray-700 mb-2"
              >Message *</label
            >
            <textarea
              id="message"
              v-model="form.message"
              required
              rows="6"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-black focus:border-transparent transition-all resize-none"
              placeholder="Tell me about your project..."
            ></textarea>
          </div>

          <div class="text-center">
            <button
              type="submit"
              :disabled="isSubmitting"
              class="btn-primary disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {{ isSubmitting ? "Sending..." : "Send Message" }}
            </button>
          </div>
        </form>

        <!-- Contact Info -->
        <div class="grid md:grid-cols-3 gap-8 mt-16 text-center">
          <div class="space-y-2">
            <div
              class="w-12 h-12 bg-black rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-6 h-6 text-white"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                />
              </svg>
            </div>
            <h3 class="font-bold">Email</h3>
            <p class="text-gray-600">richmondawuku369@gmail.com</p>
          </div>

          <div class="space-y-2">
            <div
              class="w-12 h-12 bg-black rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-6 h-6 text-white"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
                />
              </svg>
            </div>
            <h3 class="font-bold">Phone</h3>
            <p class="text-gray-600">+233 243991803</p>
          </div>

          <div class="space-y-2">
            <div
              class="w-12 h-12 bg-black rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-6 h-6 text-white"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                />
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                />
              </svg>
            </div>
            <h3 class="font-bold">Location</h3>
            <p class="text-gray-600">Accra-Newtown, Ghana</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";
import emailjs from "emailjs-com";

// Form state
const form = reactive({
  name: "",
  email: "",
  subject: "",
  message: "",
});
const isSubmitting = ref(false);

// Function to send email
const submitForm = () => {
  isSubmitting.value = true;

  emailjs
    .send(
      "service_f0tvimm", // Your Service ID
      "template_edjj8tk", // Your Template ID
      {
        from_name: form.name,
        from_email: form.email,
        subject: form.subject,
        message: form.message,
      },
      "eTwMHruQ_C5MsWiAm" // Your Public Key
    )
    .then(() => {
      alert("Message sent successfully!");
      form.name = "";
      form.email = "";
      form.subject = "";
      form.message = "";
    })
    .catch((error) => {
      alert("Oops! Something went wrong. Please try again.");
      console.error(error);
    })
    .finally(() => {
      isSubmitting.value = false;
    });
  alert("Thank you for your message! I'll get back to you soon.");
};

// const form = ref({
//   name: "",
//   email: "",
//   subject: "",
//   message: "",
// });

// const isSubmitting = ref(false);

// const submitForm = async () => {
//   isSubmitting.value = true;

// Simulate form submission
// await new Promise((resolve) => setTimeout(resolve, 1500));

// Reset form
// form.value = {
//   name: "",
//   email: "",
//   subject: "",
//   message: "",
// };

// isSubmitting.value = false;

// You would typically send the form data to your backend here
</script>
