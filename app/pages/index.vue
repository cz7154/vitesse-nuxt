<script setup lang="ts">
import { useOnline } from '@vueuse/core'
import { definePageMeta } from '#app/composables/pages'
import { ClientOnly } from '#components'
import InputEntry from '~/components/InputEntry.vue'
import Logos from '~/components/Logos.vue'
import PageView from '~/components/PageView.vue'

definePageMeta({
  layout: 'home',
})

const online = useOnline()

import { ref } from 'vue'
const menuOpen = ref(false)

const features = [
  {
    icon: 'i-carbon:ibm-cloud-security',
    title: '关注 IP 质量',
    description: '重视 IP 历史与使用环境，降低潜在滥用风险。'
  },
  {
    icon: 'i-carbon:user-multiple',
    title: '控制共享规模',
    description: '小规模用户共享，避免过度拥挤和资源争用。'
  },
  {
    icon: 'i-carbon:logo-sketch',
    title: '独享节点方案',
    description: '需要更高隔离性的用户，可以选择独享节点。'
  }
]

const plans = [
  {
    name: '小规模共享',
    subtitle: '适合日常网络使用',
    description: '在合理规模内共享节点资源。',
    features: [
      '单节点建议 5–10 人',
      '低共享设计',
      '多设备支持',
      '基础技术支持'
    ],
    recommended: false
  },
  {
    name: '独享节点',
    subtitle: '适合重视资源隔离的用户',
    description: '为你分配独立节点，不与其他客户共享。',
    features: [
      '一个用户独享一个节点',
      '不与其他客户共享节点',
      '独立资源配置',
      '优先技术支持'
    ],
    recommended: true
  }
]
</script>

<template>
   <div class="min-h-screen bg-white text-slate-900">

 <!-- <Navbar /> -->

    <!-- Hero -->
    <section class="relative overflow-hidden">
      <div class="absolute -right-40 top-0 h-[600px] w-[600px] rounded-full bg-green-50 blur-3xl"></div>

      <div class="relative mx-auto grid max-w-7xl items-center gap-12 px-6 py-24 lg:grid-cols-2">

        <div>
          <div class="mb-8 inline-flex items-center gap-2 rounded-full border border-green-100 bg-green-50 px-4 py-2 text-sm text-green-700">
            <span class="h-2 w-2 rounded-full bg-green-500"></span>
            PRIVATE NETWORK EXPERIENCE
          </div>

          <h1 class="text-5xl font-bold leading-tight tracking-tight md:text-7xl">
            少一些共享，<br />
            多一份<span class="text-green-600">安心。</span>
          </h1>

          <p class="mt-8 max-w-lg text-lg leading-9 text-slate-500">
            专注 IP 使用环境与连接质量。
            小规模共享，或选择独享节点。
            不追求数量，只关注每一次连接体验。
          </p>

          <div class="mt-10 flex flex-wrap gap-4">
            <a href="#plans"
              class="rounded-xl bg-green-600 px-7 py-4 font-semibold text-white shadow-lg shadow-green-100 hover:bg-green-700">
              查看套餐 <ArrowRight class="ml-2 inline h-4 w-4" />
            </a>

            <a href="#features"
              class="rounded-xl border border-slate-200 px-7 py-4 font-semibold hover:bg-slate-50">
              了解我们的理念
            </a>
          </div>

          <div class="mt-12 flex flex-wrap gap-8 border-t border-slate-100 pt-8">
            <div>
              <div class="text-2xl font-bold">5–10 人</div>
              <div class="mt-1 text-sm text-slate-500">建议单节点规模</div>
            </div>
            <div>
              <div class="text-2xl font-bold">低共享</div>
              <div class="mt-1 text-sm text-slate-500">控制资源分配</div>
            </div>
            <div>
              <div class="text-2xl font-bold">独享可选</div>
              <div class="mt-1 text-sm text-slate-500">独立节点资源</div>
            </div>
          </div>
        </div>

        <!-- Network illustration -->
        <div class="relative flex min-h-[400px] items-center justify-center">
          <div class="absolute h-80 w-80 rounded-full border border-green-100"></div>
          <div class="absolute h-64 w-64 rounded-full border border-green-100"></div>

          <div class="relative z-10 rounded-3xl border border-green-100 bg-white p-10 shadow-xl shadow-green-100/50">
            <ShieldCheck class="h-32 w-32 text-green-600" stroke-width="1" />
            <div class="mt-4 text-center font-bold">PRIVATE CONNECTION</div>
            <div class="mt-2 text-center text-sm text-slate-400">
              专注连接质量
            </div>
          </div>

          <div class="absolute left-0 top-12 rounded-xl border bg-white px-5 py-3 shadow-sm">
            <Users class="inline h-5 w-5 text-green-600" />
            <span class="ml-2 text-sm font-semibold">小规模共享</span>
          </div>

          <div class="absolute bottom-12 right-0 rounded-xl border bg-white px-5 py-3 shadow-sm">
            <LockKeyhole class="inline h-5 w-5 text-green-600" />
            <span class="ml-2 text-sm font-semibold">独享节点</span>
          </div>

          <div class="absolute bottom-0 left-12 rounded-full bg-green-50 px-4 py-2 text-xs text-green-700">
            Quality over Quantity
          </div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section id="features" class="bg-slate-50 py-24">
      <div class="mx-auto max-w-7xl px-6">
        <div class="mb-14 text-center">
          <h2 class="text-3xl font-bold md:text-4xl">
            我们更在意连接质量，而不是节点数量
          </h2>
          <p class="mt-4 text-slate-500">
            从 IP 使用环境到节点资源分配，每一个细节都值得关注。
          </p>
        </div>

        <div class="grid gap-6 md:grid-cols-3">
          <div v-for="item in features" :key="item.title"
            class="rounded-2xl border border-slate-200 bg-white p-8 transition hover:-translate-y-1 hover:shadow-lg">
            <!-- <component :is="item.icon" class="h-10 w-10 text-green-600" /> -->
            <span :class="item.icon" class=" inline-block h-10 w-10 text-green-600" />
           <!-- <span class="i-carbon:rocket inline-block text-2xl text-green-600" /> -->
            <h3 class="mt-7 text-xl font-bold">{{ item.title }}</h3>
            <p class="mt-3 leading-7 text-slate-500">
              {{ item.description }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Plans -->
    <section id="plans" class="py-24">
      <div class="mx-auto max-w-7xl px-6">
        <div class="mb-14 text-center">
          <h2 class="text-3xl font-bold md:text-4xl">
            选择适合你的连接方式
          </h2>
          <p class="mt-4 text-slate-500">
            不同的使用需求，对应不同的节点使用方式。
          </p>
        </div>

        <div class="mx-auto grid max-w-5xl gap-8 md:grid-cols-2">
          <div v-for="plan in plans" :key="plan.name"
            class="relative rounded-3xl border p-9"
            :class="plan.recommended
              ? 'border-green-500 bg-green-50/40 shadow-xl shadow-green-100/50'
              : 'border-slate-200 bg-white'">

            <div v-if="plan.recommended"
              class="absolute -top-4 right-8 rounded-full bg-green-600 px-5 py-2 text-sm font-semibold text-white">
              推荐方案
            </div>

            <div class="text-sm font-semibold text-green-600">
              {{ plan.name }}
            </div>

            <h3 class="mt-5 text-3xl font-bold">
              {{ plan.subtitle }}
            </h3>

            <p class="mt-4 text-slate-500">
              {{ plan.description }}
            </p>

            <div class="my-8 border-t border-slate-200"></div>

            <ul class="space-y-5">
              <li v-for="feature in plan.features" :key="feature"
                class="flex items-center gap-3 text-slate-700">
                <Check class="h-5 w-5 shrink-0 text-green-600" />
                {{ feature }}
              </li>
            </ul>

            <a href="/plans"
              class="mt-10 block rounded-xl px-6 py-4 text-center font-semibold"
              :class="plan.recommended
                ? 'bg-green-600 text-white hover:bg-green-700'
                : 'border border-slate-200 hover:bg-slate-50'">
              了解套餐详情 <ArrowRight class="ml-2 inline h-4 w-4" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section id="faq" class="bg-slate-50 py-24">
      <div class="mx-auto max-w-3xl px-6">
        <h2 class="text-center text-3xl font-bold">常见问题</h2>

        <div class="mt-12 space-y-6">
          <details class="rounded-xl border bg-white p-6">
            <summary class="cursor-pointer font-semibold">
              为什么你们不提供大量节点？
            </summary>
            <p class="mt-4 leading-7 text-slate-500">
              我们更重视节点使用规模、资源分配和 IP 使用环境，
              而不是单纯追求节点数量。
            </p>
          </details>

          <details class="rounded-xl border bg-white p-6">
            <summary class="cursor-pointer font-semibold">
              5–10 人共享是什么意思？
            </summary>
            <p class="mt-4 leading-7 text-slate-500">
              指一个节点建议服务的用户规模，
              具体分配以实际套餐说明为准。
            </p>
          </details>

          <details class="rounded-xl border bg-white p-6">
            <summary class="cursor-pointer font-semibold">
              独享节点是什么意思？
            </summary>
            <p class="mt-4 leading-7 text-slate-500">
              独享套餐由一个客户独立使用一个节点，
              不与其他客户共享该节点资源。
            </p>
          </details>
        </div>
      </div>
    </section>

    

  </div>
</template>
