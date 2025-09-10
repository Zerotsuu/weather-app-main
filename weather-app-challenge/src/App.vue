<script setup lang="ts">
import { RouterView } from 'vue-router'
import NavBar from './components/layout/NavBar.vue';
import Footer from './components/layout/HomeFooter.vue';

</script>

<template>
  <div class="flex flex-col min-h-screen bg-neutral-900 text-neutral-0 p-4">
    <NavBar /> 

      <RouterView />

    <Footer />
  </div>

</template>