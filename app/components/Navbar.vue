
<script setup>
import { siteConfig } from '~/config/site'
import { ref } from 'vue'
const menuOpen = ref(false)
</script>

<template>
 <!-- <nav class="text-center py-4 border dark:border-gray-500 flex items-center justify-center"> -->
    <!-- Navigation -->
<header class="sticky top-0 z-50 border-b border-slate-100 bg-white/90 backdrop-blur">
      <div class="mx-auto flex h-20 max-w-7xl items-center justify-between px-6">

        <a href="#" class="flex items-center gap-2">
          <img class="h-8 w-8 text-green-600" src="/assets/logo/appicon.png">
          <span class="text-2xl font-bold tracking-tight">{{ siteConfig.name }}</span>
        </a>

        <nav class="hidden items-center gap-10 text-sm font-medium md:flex">
          <a href="#features" class="hover:text-green-600">产品优势</a>
          <a href="#plans" class="hover:text-green-600">套餐方案</a>
          <a href="#faq" class="hover:text-green-600">常见问题</a>
        </nav>

        <div class="hidden items-center gap-4 md:flex">
          <a href="/login" class="rounded-xl border px-5 py-2.5">
            登录
          </a>
          <a href="#plans"
            class="rounded-xl bg-green-600 px-6 py-3 text-sm font-semibold text-white hover:bg-green-700">
            立即体验
          </a>
        </div>

        <button class="md:hidden" @click="menuOpen = !menuOpen">
          <!-- <X v-if="menuOpen" />
          <Menu v-else /> -->
          <div class="i-carbon:menu"  />
          <!-- <span   inline-block h-10 w-10 text-green-600 /> -->
        </button>
      </div>

      <div v-if="menuOpen" class="border-t p-5 md:hidden">
        <nav class="flex flex-col gap-5">
          <a href="#features" @click="menuOpen = false">产品优势</a>
          <a href="#plans" @click="menuOpen = false">套餐方案</a>
          <a href="#faq" @click="menuOpen = false">常见问题</a>
          <a href="/login">登录</a>
        </nav>
      </div>
    </header>
</template>

