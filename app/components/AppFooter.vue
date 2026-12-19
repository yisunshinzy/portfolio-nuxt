<template>
  <footer
    v-if="route.path !== '/'"
    id="app-footer"
    class="relative text-white overflow-x-hidden font-serif border-t border-slate-800/80 z-10 bg-slate-950/80 backdrop-blur-md"
  >
    <div class="section contact-section text-center py-[50px] sm:py-[70px] lg:py-[90px] px-4 sm:px-[25px] lg:px-[80px]">
      <h2 class="text-[26px] sm:text-[34px] lg:text-[46px] font-bold mb-4">Contact</h2>
      <p class="contact-text max-w-[800px] mx-auto text-base sm:text-lg lg:text-xl leading-relaxed mb-8 opacity-90">
        Thank you for visiting my portfolio. If you have any questions, project ideas, collaborations, or opportunities, feel free to contact me.
      </p>
      <div class="contact-buttons flex flex-col sm:flex-row justify-center items-center gap-2 sm:gap-4 mb-8">
        <a
          href="https://www.linkedin.com/in/dan-jared-viernes-021752351/"
          target="_blank"
          rel="noopener noreferrer"
          class="btn inline-block py-[10px] px-5 sm:py-[10px] sm:px-[20px] lg:py-[12px] lg:px-[25px] bg-slate-800/80 hover:bg-slate-700 backdrop-blur-sm text-white no-underline text-[13px] sm:text-[14px] lg:text-base transition duration-300 w-full sm:w-auto box-border rounded-lg border border-slate-700 hover:scale-[1.02]"
        >
          LinkedIn
        </a>
        <a
          href="https://github.com/yisunshinzy"
          target="_blank"
          rel="noopener noreferrer"
          class="btn inline-block py-[10px] px-5 sm:py-[10px] sm:px-[20px] lg:py-[12px] lg:px-[25px] bg-slate-800/80 hover:bg-slate-700 backdrop-blur-sm text-white no-underline text-[13px] sm:text-[14px] lg:text-base transition duration-300 w-full sm:w-auto box-border rounded-lg border border-slate-700 hover:scale-[1.02]"
        >
          GitHub
        </a>
      </div>
      <div class="pt-6 border-t border-slate-700/50 text-xs sm:text-sm text-gray-300 opacity-80">
        © {{ new Date().getFullYear() }} Dan Jared R. Viernes. All rights reserved.
      </div>
    </div>
  </footer>
</template>

<script setup>
const route = useRoute()
</script>
