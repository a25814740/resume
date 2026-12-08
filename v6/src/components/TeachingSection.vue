<script setup>
import TeachingEvidence from './TeachingEvidence.vue'
import TeachingReplays from './TeachingReplays.vue'

// 保留各平台的統計名稱，讓讀者分辨招募觸及與實際上課人數。
const enrollmentMetrics = [
  { value: '149,910', label: 'Threads 招募貼文瀏覽次數' },
  { value: '105', label: '開課前新增 LINE 官方帳號好友' },
  { value: '41', label: '首堂直播上線人數' },
]

const teachingTopics = [
  { title: 'HTML 與 CSS', detail: '語意結構、網頁切版與樣式設計。' },
  { title: '響應式網頁設計', detail: '用實際版面練習不同螢幕尺寸的調整。' },
  { title: 'JavaScript', detail: '從程式基礎做出網頁互動，練習用瀏覽器工具除錯。' },
]
</script>

<template>
  <section id="teaching" aria-labelledby="teaching-title" class="min-h-screen bg-[#0f172a] px-5 pb-16 pt-28 md:px-8">
    <div class="mx-auto max-w-5xl">
      <header class="mb-8">
        <h2 id="teaching-title" class="text-3xl font-bold text-[#f1f5f9] md:text-5xl">教學<span class="gradient-text">經歷</span></h2>
      </header>

      <article class="glass rounded-2xl p-5 md:p-8">
        <p class="mb-3 text-sm font-medium text-[#c084fc]">2026/12/01 開課 · 自主開班 · Zoom 線上授課</p>
        <h3 class="mb-3 text-2xl font-bold text-[#f1f5f9]">零基礎前端網頁程式設計密集班</h3>
        <p class="leading-relaxed text-[#cbd5e1]">
          為零基礎與有意轉職的學員規劃前端課程。從實際網頁需求出發，結合官方文件導讀、程式示範與實作練習。
        </p>

        <dl class="my-6 grid gap-3 sm:grid-cols-3">
          <div v-for="metric in enrollmentMetrics" :key="metric.label" class="flex flex-col-reverse rounded-xl bg-[#020617] p-4">
            <dt class="mt-1 text-sm text-[#cbd5e1]">{{ metric.label }}</dt>
            <dd class="font-mono text-3xl font-bold text-[#67e8f9]">{{ metric.value }}</dd>
          </div>
        </dl>

        <p class="leading-relaxed text-[#cbd5e1]">
          11/24 透過 Threads 招募，並以 LINE 官方帳號聯繫學員。首堂課後，考量部分學員上班時難以專心同步上課，調整為直播與回放兩組。截至 2026/12/08，直播組每堂約 8～9 人，已提供前 6 堂課回放。
        </p>
        <TeachingReplays />
        <TeachingEvidence />
      </article>

      <div class="mt-8">
        <h3 class="mb-4 text-xl font-bold text-[#f1f5f9]">授課方向</h3>
        <ul class="grid gap-3 md:grid-cols-3">
          <li v-for="topic in teachingTopics" :key="topic.title" class="glass rounded-xl p-5">
            <h4 class="mb-2 font-semibold text-[#67e8f9]">{{ topic.title }}</h4>
            <p class="text-sm leading-relaxed text-[#cbd5e1]">{{ topic.detail }}</p>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>
