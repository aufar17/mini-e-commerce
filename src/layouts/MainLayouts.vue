<template>
  <div class="min-h-screen bg-[#f8f9fb] text-zinc-900 flex flex-col">
    <Navbar />

    <main class="flex-1 w-full flex justify-center">
      <div class="w-full px-6 py-16">
        <slot />
      </div>
    </main>

    <Footer />
  </div>
</template>

<script setup>
import Navbar from '@/components/Navbar.vue'
import Footer from '@/components/Footer.vue'
</script>
