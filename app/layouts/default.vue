<script setup lang="ts">
import Footer from '~/components/Footer.vue'
 import Navbar from '~/components/Navbar.vue'
</script>

<template>
  <main class=" text-center">
    <Navbar />
    <slot />
    <Footer />
  </main>
</template>
