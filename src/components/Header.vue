<script lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="sticky top-0 text-white">
    <div class="flex justify-between items-center border-t-30 border-amber-500">
      <h1 class="text-xl font-semibold bg-amber-500 p-5">My Application Header</h1>

      <nav class="backdrop-blur-md p-4 rounded-md">
        <ul class="flex space-x-4">
          <li>
            <RouterLink
              to="/"
              class="px-3 py-2 rounded-md transition duration-200 hover:bg-white/10"
              active-class="bg-white/20 text-blue-400"
            >
              Home
            </RouterLink>
          </li>
          <li>
            <RouterLink
              to="/about"
              class="px-3 py-2 rounded-md transition duration-200 hover:bg-white/10"
              active-class="bg-white/20 text-blue-400"
            >
              About
            </RouterLink>
          </li>
          <li>
            <RouterLink
              to="/contact"
              class="px-3 py-2 rounded-md transition duration-200 hover:bg-white/10"
              active-class="bg-white/20 text-blue-400"
            >
              Contact
            </RouterLink>
          </li>
        </ul>
      </nav>
    </div>
  </header>
</template>
