<template>
  <nav class="sticky top-0 z-50 backdrop-blur-md bg-white/80 border-b border-[#e5e7eb]">
    <div class="mx-auto px-6 h-16 flex items-center justify-between">
      <h1 class="text-lg font-semibold tracking-wide">AURELIA</h1>

      <div class="hidden md:flex items-center gap-10 text-sm text-zinc-600">
        <a href="#" class="hover:text-black transition duration-300">Home</a>
        <a href="#" class="hover:text-black transition duration-300">Shop</a>
        <a href="#" class="hover:text-black transition duration-300">Collections</a>
        <a href="#" class="hover:text-black transition duration-300">Contact</a>
      </div>

      <div class="flex items-center gap-4">
        <button class="text-zinc-600 hover:text-black transition">Cart</button>

        <button
          class="bg-black text-white px-4 py-1.5 rounded-md text-sm font-medium hover:opacity-90 transition"
        >
          Sign In
        </button>
      </div>
    </div>
  </nav>
</template>
