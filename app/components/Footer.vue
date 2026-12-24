<script setup lang="ts">
// import { NuxtLink } from '#components'
// import DarkToggle from '~/components/DarkToggle.vue'
// import { appName } from '~/constants'
import { siteConfig } from '~/config/site'

</script>

<template>
    <footer class="border-t border-slate-100 py-12">
      <div class="mx-auto flex max-w-7xl flex-col justify-between gap-6 px-6 md:flex-row">
        <div>
          <div class="text-xl font-bold">
            <img h-6 w-6 inline-block src="/assets/logo/appicon.png">
            <span ml-2>{{ siteConfig.name }}</span>
          </div>
          <p class="mt-2 text-sm text-slate-400">
            Quality over Quantity.
          </p>
        </div>

        <div class="flex flex-wrap gap-6 text-sm text-slate-500">
          <!-- <a href="/terms">服务条款</a>
          <a href="/privacy">隐私政策</a>
          <a href="/contact">联系我们</a> -->
          <a href="/">服务条款</a>
          <a href="/">隐私政策</a>
          <a href="/">联系我们</a>
        </div>

        <p class="text-sm text-slate-400">
          © 2026 {{ siteConfig.name }}. All rights reserved.
        </p>
      </div>
    </footer>
</template>
