<script setup>
import { nextTick, ref } from 'vue'

// 裁切座標以原圖像素為基準，預覽和放大都使用同一張原圖。
const reports = [
  {
    id: 'threads',
    title: 'Threads 貼文洞察報告',
    caption: '2026/11/24 招募貼文 · 149,910 次瀏覽',
    alt: 'Threads 洞察摘要，顯示 149,910 次瀏覽、72,816 位瀏覽者、6,686 次個人檔案瀏覽及 147 次追蹤。',
    src: '/images/teaching/threads-insights.png',
    size: [2989, 5782],
    crop: [24, 1489, 1244, 410],
  },
  {
    id: 'line',
    title: 'LINE 官方帳號好友分析',
    caption: '截至 2026/12/08，累計加入 106 位，較 30 天前增加 105 位。',
    alt: 'LINE 官方帳號好友分析，顯示累計加入 106 位，較 30 天前增加 105 位。',
    src: '/images/teaching/line-friends.png',
    size: [2940, 3619],
    crop: [635, 530, 710, 525],
  },
]

const dialog = ref(null)
const selectedReport = ref(null)
const showFull = ref(false)

function cropStyle(report) {
  const [left, top, width, height] = report.crop
  const [sourceWidth] = report.size
  return {
    aspectRatio: `${width} / ${height}`,
    '--image-width': `${sourceWidth / width * 100}%`,
    '--image-left': `-${left / width * 100}%`,
    '--image-top': `-${top / height * 100}%`,
  }
}

async function openReport(report) {
  selectedReport.value = report
  showFull.value = false
  await nextTick()
  if (!dialog.value.open) dialog.value.showModal()
}
</script>

<template>
  <section class="mt-6" aria-labelledby="enrollment-evidence-title">
    <h4 id="enrollment-evidence-title" class="mb-3 font-semibold text-[#f1f5f9]">招募數據截圖</h4>
    <div class="grid gap-3 sm:grid-cols-2">
      <button
        v-for="report in reports"
        :key="report.id"
        type="button"
        aria-haspopup="dialog"
        class="group flex min-w-0 flex-col overflow-hidden rounded-xl border border-[#475569] bg-[#020617] text-left hover:border-[#c084fc] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#c084fc]"
        @click="openReport(report)"
      >
        <span class="flex h-32 w-full items-center bg-[#141414] sm:h-40">
          <span class="report-crop w-full" :class="{ 'mx-auto max-w-[10.5rem] sm:max-w-52': report.id === 'line' }" :style="cropStyle(report)">
            <img :src="report.src" alt="" loading="lazy" decoding="async" />
          </span>
        </span>
        <span class="flex flex-1 flex-col gap-1 p-4">
          <span class="font-semibold text-[#f1f5f9]">{{ report.title }}</span>
          <span class="text-sm leading-relaxed text-[#cbd5e1]">{{ report.caption }}</span>
          <span class="mt-auto pt-2 text-sm font-medium text-[#d8b4fe] group-hover:underline">放大查看截圖</span>
        </span>
      </button>
    </div>

    <dialog ref="dialog" class="report-dialog" aria-labelledby="report-dialog-title" @close="selectedReport = null">
      <div v-if="selectedReport" class="flex max-h-[inherit] flex-col">
        <header class="flex flex-wrap items-start justify-between gap-2 border-b border-[#475569] p-4">
          <div>
            <h4 id="report-dialog-title" class="font-semibold">{{ selectedReport.title }}</h4>
            <p class="mt-1 text-sm text-[#cbd5e1]">{{ selectedReport.caption }}</p>
          </div>
          <form method="dialog">
            <button type="submit" autofocus class="rounded-md border border-[#64748b] px-3 py-1 text-sm hover:bg-[#334155]">關閉</button>
          </form>
        </header>
        <div class="overflow-auto overscroll-contain p-4" tabindex="0" role="region" aria-label="截圖內容">
          <img v-if="showFull" :src="selectedReport.src" :alt="selectedReport.alt" :width="selectedReport.size[0]" :height="selectedReport.size[1]" class="mx-auto block w-full rounded-lg" />
          <div v-else class="report-crop mx-auto rounded-lg" :class="{ 'max-w-xl': selectedReport.id === 'line' }" :style="cropStyle(selectedReport)">
            <img :src="selectedReport.src" :alt="selectedReport.alt" />
          </div>
        </div>
        <footer class="flex flex-wrap gap-x-5 gap-y-2 border-t border-[#475569] p-4 text-sm font-medium text-[#d8b4fe]">
          <button type="button" class="underline underline-offset-4" @click="showFull = !showFull">
            {{ showFull ? '回到重點截圖' : '查看完整原圖' }}
          </button>
          <a :href="selectedReport.src" target="_blank" rel="noopener" class="underline underline-offset-4">在新分頁開啟原圖</a>
        </footer>
      </div>
    </dialog>
  </section>
</template>

<style scoped>
.report-crop {
  position: relative;
  display: block;
  overflow: hidden;
}

.report-crop img {
  position: absolute;
  top: var(--image-top);
  left: var(--image-left);
  width: var(--image-width);
  max-width: none;
  height: auto;
}

.report-dialog {
  position: fixed;
  inset: 0;
  width: min(56rem, calc(100% - 1.5rem));
  max-height: calc(100dvh - 1.5rem);
  margin: auto;
  overflow: hidden;
  border: 1px solid #64748b;
  border-radius: 1rem;
  background: #0f172a;
  color: #f1f5f9;
}

.report-dialog::backdrop {
  background: rgb(2 6 23 / 82%);
}
</style>
