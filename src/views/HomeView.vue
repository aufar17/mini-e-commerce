<template>
  <div class="space-y-20">
    <!-- Hero -->
    <section class="text-center space-y-6 max-w-3xl mx-auto">
      <h2 class="text-4xl md:text-5xl font-semibold leading-tight">
        Minimalist Design.
        <br />
        Maximum Impact.
      </h2>

      <p class="text-zinc-500">
        Discover curated premium products built with modern aesthetics and performance.
      </p>

      <button
        class="bg-black text-white px-6 py-3 rounded-md font-medium hover:opacity-90 transition"
      >
        Explore Now
      </button>
    </section>

    <!-- Products -->
    <section>
      <div class="flex justify-between items-center mb-10">
        <h3 class="text-xl font-semibold">Featured Products</h3>
        <button class="text-sm text-zinc-500 hover:text-black transition">View All</button>
      </div>

      <div class="grid sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-8">
        <div
          v-for="item in 8"
          :key="item"
          class="group bg-white rounded-xl p-4 shadow-sm hover:shadow-lg transition duration-300"
        >
          <div
            class="h-48 bg-gradient-to-br from-gray-200 to-gray-300 rounded-lg mb-4 overflow-hidden group-hover:scale-[1.02] transition duration-500"
          ></div>

          <h4 class="font-medium mb-1">Product Name</h4>
          <p class="text-zinc-500 text-sm mb-3">Rp 299.000</p>

          <button
            class="w-full border border-black py-2 rounded-md text-sm font-medium hover:bg-black hover:text-white transition"
          >
            Add to Cart
          </button>
        </div>
      </div>
    </section>
  </div>
</template>
