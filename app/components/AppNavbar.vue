<template>
  <header class="fixed top-5 inset-x-0 z-50 px-4 sm:px-6 w-full max-w-[95%] mx-auto">
    <nav class="bg-gray-900/85 backdrop-blur-xl border border-white/10 rounded-2xl shadow-[0_10px_30px_rgba(0,0,0,0.5)] px-6 sm:px-8 py-3.5 flex items-center justify-between transition-all duration-300 hover:border-white/20">
      <NuxtLink
        to="/"
        class="font-cinzel font-bold text-base sm:text-lg tracking-wider text-white hover:text-cyan-400 transition-colors whitespace-nowrap drop-shadow-md"
      >
        DAN JARED R. VIERNES
      </NuxtLink>

      <div class="hidden md:flex items-center space-x-2">
        <NuxtLink
          v-for="link in links"
          :key="link.to"
          :to="link.to"
          class="nav-link relative px-4 py-2 text-sm font-medium text-gray-300 hover:text-white transition-all rounded-xl"
          active-class="is-active"
        >
          <span class="relative z-10">{{ link.label }}</span>
          <span class="absolute inset-0 rounded-xl bg-white/5 opacity-0 backdrop-blur-md transition-opacity duration-300"></span>
        </NuxtLink>
      </div>

      <button
        type="button"
        class="md:hidden p-2 rounded-xl text-gray-400 hover:text-white hover:bg-white/10 focus:outline-none transition-colors"
        :aria-expanded="isOpen"
        aria-label="Toggle navigation menu"
        @click="isOpen = !isOpen"
      >
        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path v-if="!isOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </nav>

    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="transform -translate-y-2 opacity-0"
      enter-to-class="transform translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="transform translate-y-0 opacity-100"
      leave-to-class="transform -translate-y-2 opacity-0"
    >
      <div
        v-if="isOpen"
        class="md:hidden mt-2 bg-gray-900/95 backdrop-blur-xl border border-white/10 rounded-2xl p-4 space-y-1 shadow-2xl"
      >
        <NuxtLink
          v-for="link in links"
          :key="link.to"
          :to="link.to"
          class="block px-4 py-2.5 text-base text-gray-300 hover:text-white hover:bg-white/10 rounded-xl transition-colors"
          @click="isOpen = false"
        >
          {{ link.label }}
        </NuxtLink>
      </div>
    </Transition>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const isOpen = ref(false)
const links = [
  { to: '/about', label: 'About' },
  { to: '/tech-stack', label: 'Tech Stack' },
  { to: '/certifications', label: 'Certifications' },
  { to: '/contact', label: 'Contact' }
]
</script>

<style scoped>
.font-cinzel {
  font-family: 'Cinzel', serif;
}

.nav-link.is-active {
  color: #ffffff;
}
.nav-link.is-active span:last-child {
  opacity: 1;
  background-color: rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 15px rgba(56, 189, 248, 0.2);
}
.nav-link:hover span:last-child {
  opacity: 0.5;
}
</style>
