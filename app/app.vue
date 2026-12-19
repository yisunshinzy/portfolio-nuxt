<template>
  <div class="min-h-screen flex flex-col justify-between text-white relative overflow-x-hidden">
    <NuxtRouteAnnouncer />
    <div id="vanta-background" class="fixed inset-0 w-full h-full -z-10 pointer-events-none"></div>
    <AppNavbar />
    <main class="flex-grow pt-32 pb-16 relative z-10">
      <NuxtPage />
    </main>
    <AppFooter />
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, watch } from 'vue'

const route = useRoute()
let vantaEffect = null

const initVanta = () => {
  if (typeof window !== 'undefined') {
    const el = document.querySelector('#vanta-background')
    if (window.VANTA && window.THREE && el) {
      if (vantaEffect) {
        vantaEffect.destroy()
        vantaEffect = null
      }
      vantaEffect = window.VANTA.WAVES({
        el: '#vanta-background',
        mouseControls: true,
        touchControls: true,
        gyroControls: false,
        minHeight: 200.00,
        minWidth: 200.00,
        scale: 1.00,
        scaleMobile: 1.00,
        color: 0x0f172a,
        shininess: 35.00,
        waveHeight: 15.00,
        waveSpeed: 0.75,
        zoom: 0.85
      })
    } else {
      setTimeout(initVanta, 50)
    }
  }
}

onMounted(() => {
  initVanta()
})

watch(() => route.fullPath, () => {
  setTimeout(initVanta, 100)
})

onBeforeUnmount(() => {
  if (vantaEffect) vantaEffect.destroy()
})
</script>