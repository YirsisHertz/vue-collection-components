<script setup lang="ts">
import { RouterView } from 'vue-router'
import Header from './components/Header.vue'
</script>

<template>
  <div class="min-h-screen bg-linear-to-br from-blue-900 via-gray-800 to-green-900 text-white">
    <Header />

    <div class="p-6 max-w-[1000px] mx-auto">
      <RouterView />
    </div>
  </div>
</template>
