<script setup>
import { nextTick, ref } from 'vue'

// 回放連結與密碼依授課順序配對，透過 Zoom 分享頁播放。
const replays = [
  {
    number: 1,
    url: 'https://us06web.zoom.us/rec/share/4-Pesn-nVI5r3avT43SEpKylYLOR6WtENIMyeWr8ukeaSvfUfeiTq0pSuxZq3ghQ.05rKXXbqN9vB2H5k',
    password: import.meta.env.VITE_REPLAY_PASSCODE_1,
  },
  {
    number: 2,
    url: 'https://us06web.zoom.us/rec/share/fPenmyu3J7fjZk1QG1jMoktZkPXg6LXcd0SgGebtA75CXPynPXT4MDUYiiFrkRsm.HkZD5ODzq37mmndg?startTime=1796169627000',
    password: import.meta.env.VITE_REPLAY_PASSCODE_2,
  },
  {
    number: 3,
    url: 'https://us06web.zoom.us/rec/share/vsFj9Cf7Qt0qkVdCzCA9Wy8HF54JfUH-gItSb5gCvXYPKBoB_yhN7BJQpS5KXrwX.yBLGHtcnB9CMS71T',
    password: import.meta.env.VITE_REPLAY_PASSCODE_3,
  },
  {
    number: 4,
    url: 'https://us06web.zoom.us/rec/share/Dg2yif3rgEf8zk_J2iUi_2wegYEiL0Jz2XIJWnWLOXLB-ap-PWFveQV00Nv5_wME.dgtDw42sqU3xwd3l',
    password: import.meta.env.VITE_REPLAY_PASSCODE_4,
  },
  {
    number: 5,
    url: 'https://us06web.zoom.us/rec/share/c_TQJ8d0rqaZNHN37rCRKeaHazzcQnz4c11-0uX4QI4i2TL2wGyGGflNWs786OQD.5pz5JIzYmmGIP4Dv',
    password: import.meta.env.VITE_REPLAY_PASSCODE_5,
  },
  {
    number: 6,
    url: 'https://us06web.zoom.us/rec/share/GwmVoxGZ81SSRJNB7exfhBBhB-u_GmPrVrvA6yR7T1HTR7Lx89AWwbaHhZKCfOM_.aGvc_1j2-eSG2MNx',
    password: import.meta.env.VITE_REPLAY_PASSCODE_6,
  },
]

const dialog = ref(null)
const selectedReplay = ref(null)
const passwordInput = ref(null)
const copyMessage = ref('')

function replayTitle(number) {
  return `第 ${number} 堂課回放`
}

async function openReplay(replay) {
  selectedReplay.value = replay
  copyMessage.value = ''
  await nextTick()
  if (!dialog.value.open) dialog.value.showModal()
}

async function copyPassword() {
  const replay = selectedReplay.value
  try {
    await window.navigator.clipboard.writeText(replay.password)
    if (selectedReplay.value === replay) copyMessage.value = '密碼已複製，可以貼到 Zoom。'
  } catch {
    if (selectedReplay.value !== replay) return
    passwordInput.value?.focus()
    passwordInput.value?.select()
    copyMessage.value = '無法自動複製，請手動複製選取的密碼。'
  }
}
</script>

<template>
  <section class="mt-6" aria-labelledby="replay-section-title">
    <h4 id="replay-section-title" class="mb-3 font-semibold text-[#f1f5f9]">完整課程回放</h4>
    <div class="grid gap-3 sm:grid-cols-2 lg:grid-cols-3">
      <button
        v-for="replay in replays"
        :key="replay.number"
        type="button"
        aria-haspopup="dialog"
        class="replay-card group overflow-hidden rounded-xl border border-[#475569] bg-[#020617] text-left hover:border-[#c084fc] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#c084fc]"
        @click="openReplay(replay)"
      >
        <span class="replay-cover" aria-hidden="true">
          <img
            class="replay-cover__image"
            src="/images/teaching/frontend-bootcamp.png"
            alt=""
            loading="lazy"
            decoding="async"
          />
          <span class="replay-cover__number">第 {{ replay.number }} 堂</span>
          <span class="replay-cover__play">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="currentColor">
              <path d="M8 5v14l11-7z" />
            </svg>
          </span>
        </span>
        <span class="block px-4 py-3 font-semibold text-[#f1f5f9]">{{ replayTitle(replay.number) }}</span>
      </button>
    </div>

    <dialog ref="dialog" class="replay-dialog" aria-labelledby="replay-dialog-title" @close="selectedReplay = null">
      <div v-if="selectedReplay" class="replay-panel">
        <header class="flex items-center justify-between gap-3 border-b border-[#475569] px-4 py-3">
          <h4 id="replay-dialog-title" class="font-semibold">{{ replayTitle(selectedReplay.number) }}</h4>
          <form method="dialog">
            <button type="submit" autofocus class="rounded-md border border-[#64748b] px-3 py-1 text-sm hover:bg-[#334155]">關閉</button>
          </form>
        </header>

        <div class="px-4 py-5">
          <p v-if="selectedReplay.password" class="text-sm leading-relaxed text-[#cbd5e1]">
            複製下方的回放密碼，再開啟 Zoom 新分頁貼上，即可觀看完整課程。
          </p>
          <p v-else class="text-sm text-[#cbd5e1]">在 Zoom 開啟完整課程回放。</p>
        </div>

        <footer class="border-t border-[#475569] p-4">
          <div class="flex flex-wrap items-end justify-between gap-3">
            <div v-if="selectedReplay.password" class="min-w-0">
              <label for="replay-password" class="mb-1 block text-sm text-[#cbd5e1]">Zoom 回放密碼</label>
              <div class="flex gap-2">
                <input
                  id="replay-password"
                  ref="passwordInput"
                  type="password"
                  :value="selectedReplay.password"
                  readonly
                  autocomplete="off"
                  class="w-36 rounded-md border border-[#64748b] bg-[#020617] px-3 py-2 font-mono text-[#f1f5f9]"
                />
                <button
                  type="button"
                  aria-label="複製回放密碼"
                  title="複製回放密碼"
                  class="rounded-md border border-[#a78bfa] px-3 text-[#e9d5ff] hover:bg-[#31204f]"
                  @click="copyPassword"
                >
                  <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                    <rect x="8" y="8" width="12" height="12" rx="2" />
                    <path d="M6 16H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v1" />
                  </svg>
                </button>
              </div>
            </div>

            <a :href="selectedReplay.url" target="_blank" rel="noopener" class="rounded-md bg-[#6d28d9] px-4 py-2 text-sm font-semibold text-white hover:bg-[#7c3aed]">
              在 Zoom 新分頁播放
            </a>
          </div>
          <p role="status" class="mt-2 text-sm text-[#cbd5e1]">{{ copyMessage }}</p>
        </footer>
      </div>
    </dialog>
  </section>
</template>

<style scoped>
.replay-cover {
  position: relative;
  display: block;
  overflow: hidden;
  aspect-ratio: 16 / 9;
  background: #192622;
}

.replay-cover__image {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.replay-cover__number {
  position: absolute;
  right: .625rem;
  bottom: .625rem;
  padding: .15rem .5rem;
  border-radius: .375rem;
  background: rgb(2 6 23 / 88%);
  color: #fff;
  font-size: .75rem;
  font-weight: 700;
}

.replay-cover__play {
  position: absolute;
  inset: 50% auto auto 50%;
  display: grid;
  width: 3rem;
  height: 3rem;
  place-items: center;
  transform: translate(-50%, -50%);
  border: 1px solid #c4b5fd;
  border-radius: 50%;
  background: #6d28d9;
  color: white;
}

.replay-card:hover .replay-cover__play,
.replay-card:focus-visible .replay-cover__play {
  background: #7c3aed;
}

.replay-dialog {
  position: fixed;
  inset: 0;
  width: min(36rem, calc(100% - 1.5rem));
  max-height: calc(100dvh - 1.5rem);
  margin: auto;
  overflow: auto;
  overscroll-behavior: contain;
  border: 1px solid #64748b;
  border-radius: 1rem;
  background: #0f172a;
  color: #f1f5f9;
}

.replay-dialog::backdrop {
  background: rgb(2 6 23 / 82%);
}
</style>
