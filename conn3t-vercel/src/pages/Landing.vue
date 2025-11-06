<template>
  <section class="min-h-screen bg-gradient-to-b from-gray-900 to-black flex flex-col items-center justify-center text-center text-white">
    <AnimatedLogo />
    <p class="mt-4 text-lg text-gray-300 max-w-xl">
      The Web3 Community Platform for Crypto Enthusiasts — Trade, Earn, and Connect.
    </p>
    <div class="mt-8 flex gap-4">
      <router-link to="/dashboard" class="px-6 py-3 rounded-xl bg-purple-600 hover:bg-purple-700 transition-all">Enter App</router-link>
      <a href="#learn" class="px-6 py-3 rounded-xl border border-purple-500 hover:bg-purple-600/30 transition-all">Learn More</a>
    </div>
  </section>
</template>

<script setup>
import AnimatedLogo from '@/components/AnimatedLogo.vue'
</script>
