<script setup lang="ts">
import Footer from '~/components/Footer.vue'
import Navbar from '~/components/Navbar.vue'


</script>

<template>
  <main class="px-10 py-20 text-center">
    <!-- <Navbar /> -->
    <slot />
    <Footer />
    <div class="text-sm mx-auto mt-5 text-center opacity-25">
      [Home Layout]
    </div>
  </main>
</template>
