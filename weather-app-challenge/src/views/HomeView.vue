<script setup lang="ts">
import { Search } from 'lucide-vue-next';
</script>

<template>
  <main>
    <!-- Overall container -->
    <div class="flex flex-col justify-center items-center">
      <!-- Slogan -->
      <div class="text-center font-bricolage font-bold text-5xl mx-4 my-12 ">
        <span class="text-neutral-0 px-4 ">How's the sky looking today</span>
      </div>

      <!-- Search Container -->
      <div class="flex w-full flex-col gap-y-4 md:flex-row">

        <div class="relative w-full">
          <Search class="absolute left-3 top-1/2 -translate-y-1/2 text-neutral-200 text-xl" />
          <input class="w-full p-4 pl-12 bg-neutral-800 rounded-xl text-lg font-medium font-dm-sans" type="text"
            placeholder="Search for a place..." />
        </div>


        <button class="py-4 px-6 bg-blue-600 text-white rounded-xl hover:bg-blue-700">
          Search
        </button>
      </div>

    </div>
  </main>
</template>
