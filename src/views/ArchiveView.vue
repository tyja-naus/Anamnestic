<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import gsap from 'gsap'
import works from '../data/works.json'

const archiveRef = ref(null)
const activeWork = ref(null)
let ctx

function openWork(work) {
  activeWork.value = work
}

function closeWork() {
  activeWork.value = null
}

onMounted(() => {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (prefersReduced) return

  ctx = gsap.context(() => {
    gsap.from('.work-card', {
      y: 24,
      opacity: 0,
      duration: 0.7,
      stagger: 0.12,
      ease: 'power2.out',
      clearProps: 'transform,opacity'
    })
  }, archiveRef.value)
})

onUnmounted(() => {
  if (ctx) {
    ctx.revert()
  }
})
</script>

<template>
  <div ref="archiveRef">
    <section id="archive" class="archive">
      <div class="archive-heading">
        <div>
          <div class="section-label">02 / THE ARCHIVE</div>
          <h2>Fragments<br />of <em>memory.</em></h2>
        </div>
        <p class="archive-note">THREE STUDIES OF<br />WHAT REMAINS.</p>
      </div>

      <div class="works-grid">
        <article
          v-for="work in works"
          :key="work.number"
          class="work-card"
          @click="openWork(work)"
          tabindex="0"
          @keydown.enter="openWork(work)"
          @keydown.space.prevent="openWork(work)"
        >
          <div class="artwork" :class="work.color">
            <div class="artwork-orb"></div>
            <span class="artwork-number">{{ work.number }}</span>
            <span class="artwork-caption">FIG. {{ work.number }}</span>
          </div>

          <div class="work-info">
            <div>
              <span class="work-category">{{ work.category }}</span>
              <h3>{{ work.title }}</h3>
            </div>
            <span class="plus" aria-hidden="true">↗</span>
          </div>
        </article>
      </div>

      <p class="archive-hint">SELECT A FRAGMENT TO EXPLORE ↗</p>
    </section>

    <div
      v-if="activeWork"
      class="modal"
      role="dialog"
      aria-modal="true"
      @click.self="closeWork"
      @keydown.esc="closeWork"
    >
      <div class="modal-content">
        <button type="button" class="modal-close" @click="closeWork">CLOSE ×</button>
        <span class="section-label">{{ activeWork.category }}</span>
        <h2>{{ activeWork.title }}</h2>
        <div class="modal-art" :class="activeWork.color">
          <div class="artwork-orb"></div>
        </div>
        <p>{{ activeWork.description }}</p>
        <span class="work-category">{{ activeWork.year }}</span>
      </div>
    </div>
  </div>
</template>