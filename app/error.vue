<template>
  <div class="min-h-screen flex flex-col bg-slate-950 text-white relative overflow-x-hidden">
    <AppNavbar />
    <main class="min-h-[80vh] flex items-center justify-center px-4 sm:px-6 lg:px-8 py-16 relative z-10 font-serif">
      <div class="w-full max-w-2xl text-center bg-white/[0.04] backdrop-blur-xl border border-white/10 rounded-3xl p-8 sm:p-14 shadow-[0_20px_50px_rgba(0,0,0,0.6)]">
        <p class="text-7xl sm:text-9xl font-black tracking-widest text-transparent bg-clip-text bg-gradient-to-b from-white via-slate-200 to-slate-400 drop-shadow-lg">
          {{ error.statusCode || 404 }}
        </p>
        <div class="space-y-4 mb-8">
          <span class="badge badge-error badge-outline font-sans tracking-widest uppercase py-3 px-4 font-semibold text-xs sm:text-sm">
            Error {{ error.statusCode || 404 }}
          </span>
          <h1 class="text-2xl sm:text-4xl font-bold tracking-wider uppercase text-white drop-shadow-sm">
            {{ error.statusCode === 404 ? 'Page Not Found' : 'Something Went Wrong' }}
          </h1>
          <p class="text-sm sm:text-base text-gray-300 opacity-80 leading-relaxed max-w-lg mx-auto font-sans tracking-wide">
            The page you requested could not be found or is temporarily unavailable.
          </p>
        </div>
        <button
          type="button"
          class="btn btn-neutral btn-outline backdrop-blur-md bg-white/[0.04] hover:bg-white/10 border-white/20 hover:border-cyan-400 text-white hover:text-cyan-400 font-sans tracking-wide text-sm sm:text-base rounded-xl px-8 shadow-lg hover:shadow-cyan-500/20 transition-all duration-300 hover:-translate-y-1"
          @click="handleError"
        >
          Return to Homepage
        </button>
      </div>
    </main>
  </div>
</template>

<script setup>
defineProps({
  error: {
    type: Object,
    required: true
  }
})

useHead({
  title: 'Page Not Found | Dan Jared Viernes'
})

useSeoMeta({
  title: 'Page Not Found | Dan Jared Viernes',
  description: 'The requested portfolio page could not be found.',
  ogTitle: 'Page Not Found | Dan Jared Viernes',
  ogDescription: 'The requested portfolio page could not be found.',
  ogImage: '/images/profile/profile1.jpg',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  robots: 'noindex, nofollow'
})

const handleError = () => clearError({ redirect: '/' })
</script>
