<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import gsap from 'gsap'

const rootRef = ref(null)
const animationsPaused = ref(false)
let ctx

function toggleAnimations() {
  animationsPaused.value = !animationsPaused.value
  if (ctx) {
    ctx.revert()
  }
  if (!animationsPaused.value) {
    startAnimations()
  }
}

function startAnimations() {
  ctx = gsap.context(() => {
    gsap.from('.hero-small, .hero-title h1, .hero-bottom', {
      y: 28,
      opacity: 0,
      duration: 0.85,
      stagger: 0.14,
      ease: 'power3.out',
      clearProps: 'transform,opacity'
    })

    gsap.to('.arrow', {
      y: 8,
      duration: 1.2,
      repeat: -1,
      yoyo: true,
      ease: 'sine.inOut'
    })
  }, rootRef.value)
}

onMounted(() => {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (prefersReduced) {
    animationsPaused.value = true
    return
  }
  startAnimations()
})

onUnmounted(() => {
  if (ctx) {
    ctx.revert()
  }
})
</script>

<template>
  <div ref="rootRef">
    <section class="hero">
      <div class="hero-small">AN INTERACTIVE DIGITAL EXHIBITION · Nº 001</div>

      <div class="hero-title">
        <h1>ANAM<span>N</span>ESTIC<span class="pink">.</span></h1>
      </div>

      <div class="hero-bottom">
        <p class="hero-description">
          An exploration of memory,<br />
          absence and the things<br />
          that remain.
        </p>

        <div class="hero-side">
          <button
            type="button"
            class="motion-toggle"
            @click="toggleAnimations"
            :aria-pressed="animationsPaused"
          >
            {{ animationsPaused ? 'RESUME MOTION ↻' : 'PAUSE MOTION ||' }}
          </button>
          <span class="pink">SCROLL TO REMEMBER</span>
          <div class="arrow" aria-hidden="true">↓</div>
        </div>
      </div>

      <div class="hero-decoration">
        <span>MEMORY IS NEVER</span>
        <span>WHAT IT USED TO BE.</span>
      </div>
    </section>

    <section id="about" class="intro">
      <div class="section-label">01 / THE CONCEPT</div>

      <div class="intro-content">
        <p class="intro-lead">
          What remains of a memory
          <span class="pink">when the moment is gone?</span>
        </p>

        <p class="intro-text">
          ANAMNESTIC is a digital space dedicated to the fragile nature
          of human memory. Through visual fragments, atmosphere and
          interaction, this exhibition explores how we remember, forget
          and reconstruct our past.
        </p>
      </div>
    </section>

    <section class="quote-section">
      <span class="section-label">03 / A THOUGHT</span>
      <p>
        "Memory is not a place<br />
        we return to. It is a place<br />
        <em>we rebuild.</em>"
      </p>
      <span class="quote-author">ANAMNESTIC · 2026</span>
    </section>

    <section id="contact" class="closing">
      <div class="section-label">04 / THE END IS A BEGINNING</div>
      <h2>Some things<br />never <em>leave.</em></h2>
      <p>THANK YOU FOR REMEMBERING.</p>
    </section>
  </div>
</template>

<style scoped>
.hero-side {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 10px;
}

.motion-toggle {
  background: transparent;
  border: 1px solid #39303b;
  padding: 6px 10px;
  font-family: 'DM Mono', monospace;
  font-size: 9px;
  letter-spacing: 1.5px;
  color: #eee9ed;
  cursor: pointer;
}

.motion-toggle:hover {
  border-color: #ff3cac;
  color: #ff3cac;
}

.arrow {
  margin-top: 4px;
}
</style>