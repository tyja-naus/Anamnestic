<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const activeWork = ref(null)
const menuOpen = ref(false)
const screenBouncing = ref(false)
const sparkles = ref([])
let nextSparkleId = 0
let bounceFrame = 0
let bounceTimeout = 0

function addSparkles(event) {
  if (event.pointerType !== 'mouse') return

  for (let index = 0; index < 2; index += 1) {
    sparkles.value.push({
      id: nextSparkleId++,
      x: event.clientX + (Math.random() - 0.5) * 18,
      y: event.clientY + (Math.random() - 0.5) * 18,
      size: 7 + Math.random() * 9,
      duration: 450 + Math.random() * 350,
      drift: `${(Math.random() - 0.5) * 36}px`
    })
  }

  if (sparkles.value.length > 40) {
    sparkles.value.splice(0, sparkles.value.length - 40)
  }
}

function removeSparkle(id) {
  sparkles.value = sparkles.value.filter((sparkle) => sparkle.id !== id)
}

onMounted(() => {
  if (window.matchMedia('(pointer: fine) and (prefers-reduced-motion: no-preference)').matches) {
    window.addEventListener('pointermove', addSparkles)
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('pointermove', addSparkles)
  cancelAnimationFrame(bounceFrame)
  clearTimeout(bounceTimeout)
})

const works = [
  {
    number: '01',
    title: 'The things we forget',
    category: 'MEMORY / 2026',
    description: 'Some memories disappear. Others change shape and stay with us.',
    color: 'rose',
    year: '1998 — 2026'
  },
  {
    number: '02',
    title: 'A place that no longer exists',
    category: 'ABSENCE / 2026',
    description: 'An exploration of places that only exist in our minds.',
    color: 'blue',
    year: '2004 — 2026'
  },
  {
    number: '03',
    title: 'Fragments of yesterday',
    category: 'TIME / 2026',
    description: 'The past is never complete. It is made of fragments.',
    color: 'gold',
    year: '2012 — 2026'
  }
]

function closeWork() {
  activeWork.value = null
}

function bounceScreen() {
  cancelAnimationFrame(bounceFrame)
  clearTimeout(bounceTimeout)
  screenBouncing.value = false
  bounceFrame = requestAnimationFrame(() => {
    screenBouncing.value = true
    bounceTimeout = window.setTimeout(() => {
      screenBouncing.value = false
      bounceTimeout = 0
    }, 460)
  })
}
</script>

<template>
  <main :class="{ 'screen-bouncing': screenBouncing }" @click="bounceScreen">
    <svg class="memory-current" viewBox="0 0 1440 900" preserveAspectRatio="none" aria-hidden="true">
      <defs>
        <linearGradient id="current-gradient" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stop-color="#ff3cac" stop-opacity="0.08" />
          <stop offset="48%" stop-color="#ff9bcf" stop-opacity="0.5" />
          <stop offset="100%" stop-color="#d9c7ff" stop-opacity="0.12" />
        </linearGradient>
        <filter id="current-glow" x="-30%" y="-30%" width="160%" height="160%">
          <feGaussianBlur stdDeviation="5" />
        </filter>
        <symbol id="star-shape" viewBox="-8 -8 16 16">
          <path d="M 0 -7 L 1.7 -1.7 L 7 0 L 1.7 1.7 L 0 7 L -1.7 1.7 L -7 0 L -1.7 -1.7 Z" />
        </symbol>
      </defs>
      <g transform="translate(150 125)">
        <use class="twinkle-star" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 0s" />
      </g>
      <g transform="translate(365 520)">
        <use class="twinkle-star cool" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 0.9s" />
      </g>
      <g transform="translate(590 105)">
        <use class="twinkle-star" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 1.8s" />
      </g>
      <g transform="translate(790 650)">
        <use class="twinkle-star gold" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 2.7s" />
      </g>
      <g transform="translate(1005 150)">
        <use class="twinkle-star cool" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 3.6s" />
      </g>
      <g transform="translate(1240 495)">
        <use class="twinkle-star" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 4.5s" />
      </g>
      <g transform="translate(1380 760)">
        <use class="twinkle-star gold" href="#star-shape" x="-8" y="-8" width="16" height="16" style="animation-delay: 5.4s" />
      </g>
      <path
        id="memory-curve"
        class="current-glow"
        d="M -100 210 C 110 40, 260 410, 455 270 S 700 40, 840 235 S 1080 470, 1220 300 S 1450 100, 1540 260"
      />
      <path
        class="current-track"
        d="M -100 210 C 110 40, 260 410, 455 270 S 700 40, 840 235 S 1080 470, 1220 300 S 1450 100, 1540 260"
      />
      <circle r="4" fill="#ffe0f0" filter="url(#current-glow)">
        <animateMotion dur="24s" repeatCount="indefinite" rotate="auto">
          <mpath href="#memory-curve" />
        </animateMotion>
      </circle>
    </svg>

    <div class="sparkle-layer" aria-hidden="true">
      <span
        v-for="sparkle in sparkles"
        :key="sparkle.id"
        class="sparkle"
        :style="{
          left: `${sparkle.x}px`,
          top: `${sparkle.y}px`,
          '--size': `${sparkle.size}px`,
          '--duration': `${sparkle.duration}ms`,
          '--drift': sparkle.drift
        }"
        @animationend="removeSparkle(sparkle.id)"
      >✦</span>
    </div>

    <header class="topbar">
      <a href="#" class="logo">A<span>.</span></a>

      <button type="button" class="menu-button" @click="menuOpen = !menuOpen">
        {{ menuOpen ? 'CLOSE −' : 'MENU +' }}
      </button>

      <nav :class="{ open: menuOpen }">
        <a href="#about" @click="menuOpen = false">ABOUT</a>
        <a href="/archive" @click="menuOpen = false">ARCHIVE</a>
        <a href="/forgetting" @click="menuOpen = false">FORGETTING</a>
        <RouterLink to="/reconstructing" @click="menuOpen = false">RECONSTRUCTING</RouterLink>
        <a href="#contact" @click="menuOpen = false">CONTACT</a>
      </nav>
    </header>

    <section class="hero">
      <div class="hero-small">AN INTERACTIVE DIGITAL EXHIBITION · Nº 001</div>

      <div class="hero-title">
        <h1>ANAM<span>N</span>ESTIC<span class="pink">.</span></h1>
      </div>

      <div class="hero-bottom">
        <p class="hero-description">
          Reliving, recalling<br />
          deep, almost forgotten<br />
          memories
        </p>

        <div class="hero-side">
          <span class="pink">SCROLL TO REMEMBER</span>
          <div class="arrow">↓</div>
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
          The Living Archive
        </p>

        <p class="intro-text">
          ANAMNESTIC is a digital space dedicated to the fragile nature
          of human memory. Through visual fragments, atmosphere and
          interaction, this exhibition explores how we remember, forget
          and reconstruct our past.
        </p>
      </div>
    </section>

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
          @click="activeWork = work"
          tabindex="0"
          @keydown.enter="activeWork = work"
        >
          <div class="artwork" :class="work.color">
            <svg class="artwork-swirl" viewBox="0 0 260 260" aria-hidden="true">
              <path class="swirl-halo" d="M 130 130 C 156 112 177 119 177 140 C 177 162 150 174 130 159 C 107 142 117 113 138 105 C 164 94 192 111 195 140 C 199 176 166 198 135 190 C 95 179 78 142 93 107 C 111 64 162 51 198 72 C 232 91 239 130 226 158" />
              <path class="swirl-trail" d="M 130 130 C 156 112 177 119 177 140 C 177 162 150 174 130 159 C 107 142 117 113 138 105 C 164 94 192 111 195 140 C 199 176 166 198 135 190 C 95 179 78 142 93 107 C 111 64 162 51 198 72 C 232 91 239 130 226 158" />
              <path class="swirl-glint" d="M 130 130 C 156 112 177 119 177 140 C 177 162 150 174 130 159 C 107 142 117 113 138 105" />
              <path class="center-spark" d="M 130 94 C 136 117 143 124 166 130 C 143 136 136 143 130 166 C 124 143 117 136 94 130 C 117 124 124 117 130 94 Z" />
              <circle class="spark-core" cx="130" cy="130" r="6" />
            </svg>
            <span class="artwork-number">{{ work.number }}</span>
            <span class="artwork-caption">FIG. {{ work.number }}</span>
          </div>

          <div class="work-info">
            <div>
              <span class="work-category">{{ work.category }}</span>
              <h3>{{ work.title }}</h3>
            </div>
            <span class="plus">↗</span>
          </div>
        </article>
      </div>

      <p class="archive-hint">SELECT A FRAGMENT TO EXPLORE ↗</p>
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

    <footer>
      <span>ANAMNESTIC © 2026</span>
      <span>A DIGITAL EXHIBITION ABOUT MEMORY</span>
      <a href="#">BACK TO TOP ↑</a>
    </footer>

    <div v-if="activeWork" class="modal" @click.self="closeWork">
      <div class="modal-content">
        <button type="button" class="modal-close" @click="closeWork">CLOSE ×</button>
        <span class="section-label">{{ activeWork.category }}</span>
        <h2>{{ activeWork.title }}</h2>
        <div class="modal-art" :class="activeWork.color">
          <svg class="modal-piece" viewBox="0 0 720 380" aria-hidden="true">
            <g class="wave-layer wave-back">
              <path d="M 0 204 C 90 136 180 136 270 204 S 450 272 540 204 S 630 136 720 204 V 380 H 0 Z" />
              <path transform="translate(720 0)" d="M 0 204 C 90 136 180 136 270 204 S 450 272 540 204 S 630 136 720 204 V 380 H 0 Z" />
            </g>
            <g class="wave-layer wave-middle">
              <path d="M 0 254 C 90 194 180 194 270 254 S 450 314 540 254 S 630 194 720 254 V 380 H 0 Z" />
              <path transform="translate(720 0)" d="M 0 254 C 90 194 180 194 270 254 S 450 314 540 254 S 630 194 720 254 V 380 H 0 Z" />
            </g>
            <g class="wave-layer wave-front">
              <path d="M 0 310 C 90 264 180 264 270 310 S 450 356 540 310 S 630 264 720 310 V 380 H 0 Z" />
              <path transform="translate(720 0)" d="M 0 310 C 90 264 180 264 270 310 S 450 356 540 310 S 630 264 720 310 V 380 H 0 Z" />
            </g>
            <g class="wave-ripple">
              <path d="M 0 204 C 90 136 180 136 270 204 S 450 272 540 204 S 630 136 720 204" />
              <path transform="translate(720 0)" d="M 0 204 C 90 136 180 136 270 204 S 450 272 540 204 S 630 136 720 204" />
            </g>
          </svg>
        </div>
        <p>{{ activeWork.description }}</p>
        <span class="work-category">{{ activeWork.year }}</span>
      </div>
    </div>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;1,500;1,600&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #eee9ed;
  background: #0b0a0d;
  font-synthesis: none;
  scroll-behavior: smooth;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #0b0a0d;
}

main {
  position: relative;
  isolation: isolate;
}

.memory-current {
  position: fixed;
  inset: 0;
  z-index: -1;
  width: 100%;
  height: 100vh;
  pointer-events: none;
  overflow: visible;
}

.twinkle-star {
  fill: #ffc2df;
  opacity: 0.12;
  filter: drop-shadow(0 0 5px currentColor);
  transform-box: fill-box;
  transform-origin: center;
  animation: star-twinkle 7s ease-in-out infinite;
}

.twinkle-star.cool {
  fill: #c8d8ff;
}

.twinkle-star.gold {
  fill: #ffe2ae;
}

@keyframes star-twinkle {
  0%,
  76%,
  100% {
    opacity: 0.1;
    transform: scale(0.7);
  }

  83%,
  91% {
    opacity: 0.95;
    transform: scale(1.3);
  }

  97% {
    opacity: 0.3;
    transform: scale(0.9);
  }
}

.current-glow,
.current-track {
  fill: none;
  stroke: url(#current-gradient);
}

.current-glow {
  stroke-width: 7;
  filter: url(#current-glow);
  opacity: 0.5;
}

.current-track {
  stroke-width: 1.5;
  stroke-dasharray: 3 22;
  animation: current-flow 24s linear infinite;
}

@keyframes current-flow {
  to {
    stroke-dashoffset: -250;
  }
}

.sparkle-layer {
  position: fixed;
  inset: 0;
  z-index: 20;
  overflow: hidden;
  pointer-events: none;
}

.sparkle {
  position: absolute;
  color: #ffc2df;
  font-size: var(--size);
  line-height: 1;
  text-shadow: 0 0 8px #ff3cac, 0 0 16px #ff3cac;
  transform: translate(-50%, -50%);
  animation: sparkle-fade var(--duration) ease-out forwards;
}

@keyframes sparkle-fade {
  to {
    opacity: 0;
    transform: translate(calc(-50% + var(--drift)), calc(-50% - 24px)) rotate(110deg) scale(1.3);
  }
}

button,
a {
  font: inherit;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  color: inherit;
}

.pink {
  color: #ff3cac;
}

.topbar {
  height: 76px;
  padding: 0 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #29242c;
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 30px;
}

.logo span {
  color: #ff3cac;
}

.topbar nav {
  display: flex;
  gap: 38px;
}

.topbar nav a,
.menu-button {
  font-family: 'DM Mono', monospace;
  font-size: 10px;
  letter-spacing: 1.5px;
  color: #aaa1ac;
  transition: color 0.3s;
}

.topbar nav a:hover,
.menu-button:hover {
  color: #ff3cac;
}

.menu-button {
  display: none;
  background: none;
  border: 0;
  cursor: pointer;
}

.hero {
  min-height: 690px;
  padding: 115px 7% 65px;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hero::before {
  content: '';
  position: absolute;
  width: 550px;
  height: 550px;
  right: 3%;
  top: 50px;
  border-radius: 50%;
  background: radial-gradient(circle, #7d174c 0%, #35102c 28%, #0b0a0d 70%);
  opacity: 0.48;
  filter: blur(35px);
  pointer-events: none;
}

.hero-small,
.section-label,
.work-category,
.archive-note,
.archive-hint,
.quote-author,
.closing > p,
footer,
.hero-side,
.hero-decoration {
  font-family: 'DM Mono', monospace;
  font-size: 10px;
  letter-spacing: 1.5px;
  color: #9a909d;
}

.hero-small {
  position: relative;
  margin-bottom: 35px;
}

.hero-title {
  position: relative;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(65px, 12.5vw, 175px);
  font-weight: 500;
  letter-spacing: -9px;
  line-height: 0.95;
  margin: 0 0 55px -10px;
}

.hero h1 span:not(.pink) {
  color: #ff3cac;
}

.hero-bottom {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: end;
}

.hero-description {
  color: #c1b8c2;
  font-size: 19px;
  line-height: 1.6;
  margin: 0;
}

.hero-side {
  text-align: right;
}

.arrow {
  font-size: 30px;
  color: #ff3cac;
  margin-top: 15px;
}

.hero-decoration {
  position: absolute;
  right: 8%;
  top: 38%;
  display: flex;
  flex-direction: column;
  text-align: right;
  line-height: 2;
  opacity: 0.45;
  transform: rotate(-8deg);
}

.intro {
  padding: 125px 12%;
  border-top: 1px solid #29242c;
  border-bottom: 1px solid #29242c;
}

.intro-content {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 12%;
  margin-top: 55px;
}

.intro-lead {
  font-family: 'Playfair Display', serif;
  font-size: clamp(34px, 4.5vw, 58px);
  line-height: 1.25;
  margin: 0;
}

h1,
h2,
h3,
.intro-lead {
  text-shadow: 0 0 8px #ff3cac55, 0 0 20px #ff3cac33;
  animation: headline-shine 4s ease-in-out infinite;
}

@keyframes headline-shine {
  0%,
  100% {
    text-shadow: 0 0 8px #ff3cac55, 0 0 20px #ff3cac33;
  }

  50% {
    text-shadow: 0 0 10px #fff, 0 0 24px #ff3cac, 0 0 42px #ff3cac88;
  }
}

.intro-text {
  color: #aaa1ac;
  font-size: 14px;
  line-height: 2;
  max-width: 380px;
  margin-top: 12px;
}

.archive {
  padding: 125px 7%;
}

.archive-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 65px;
}

.archive-heading h2,
.closing h2 {
  font-family: 'Playfair Display', serif;
  font-weight: 500;
  font-size: clamp(55px, 8vw, 95px);
  line-height: 1.05;
  letter-spacing: -3px;
  margin: 30px 0 0;
}

.archive-heading h2 em,
.closing h2 em {
  color: #ff3cac;
  font-weight: 500;
}

.archive-note {
  text-align: right;
  line-height: 2;
  margin-bottom: 8px;
}

.works-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.work-card {
  cursor: pointer;
  min-width: 0;
}

.artwork {
  height: 340px;
  position: relative;
  overflow: hidden;
  display: grid;
  place-items: center;
  background: #24101f;
  transition: filter 0.4s, transform 0.4s;
}

.work-card:hover .artwork {
  filter: brightness(1.2);
}

.artwork.rose,
.modal-art.rose {
  --swirl-main: #ff6eb5;
  --swirl-light: #ffd3e8;
  --swirl-shadow: #ff3cac55;
  background: radial-gradient(ellipse at 58% 46%, #a52c6740, transparent 58%), linear-gradient(145deg, #291421, #100e14 72%);
}

.artwork.blue,
.modal-art.blue {
  --swirl-main: #9aafff;
  --swirl-light: #dce5ff;
  --swirl-shadow: #718bff55;
  background: radial-gradient(ellipse at 44% 54%, #5d658c40, transparent 58%), linear-gradient(145deg, #1d2032, #101016 72%);
}

.artwork.gold,
.modal-art.gold {
  --swirl-main: #e7b879;
  --swirl-light: #fff0cf;
  --swirl-shadow: #d99b5855;
  background: radial-gradient(ellipse at 52% 43%, #a17b5440, transparent 58%), linear-gradient(145deg, #29201b, #120f12 72%);
}

.artwork-swirl {
  width: min(280px, 82%);
  aspect-ratio: 1;
  overflow: visible;
  filter: drop-shadow(0 0 16px var(--swirl-shadow));
  transform: rotate(-8deg);
  transition: transform 0.8s ease;
}

.swirl-halo,
.swirl-trail,
.swirl-glint {
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.swirl-halo {
  stroke: var(--swirl-main);
  stroke-width: 17;
  opacity: 0.2;
}

.swirl-trail {
  stroke: var(--swirl-main);
  stroke-width: 5;
  opacity: 0.88;
}

.swirl-glint {
  stroke: var(--swirl-light);
  stroke-width: 1.5;
  opacity: 0.72;
}

.center-spark {
  fill: var(--swirl-light);
  filter: drop-shadow(0 0 9px var(--swirl-main));
}

.spark-core {
  fill: #fff;
  filter: drop-shadow(0 0 6px var(--swirl-light));
}

.work-card:hover .artwork-swirl {
  transform: rotate(2deg) scale(1.04);
}

.artwork-number,
.artwork-caption {
  position: absolute;
  font-family: 'DM Mono', monospace;
  font-size: 10px;
  letter-spacing: 2px;
  color: #ffffffa0;
}

.artwork-number {
  top: 20px;
  left: 20px;
}

.artwork-caption {
  bottom: 20px;
  right: 20px;
}

.work-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 0;
  border-bottom: 1px solid #39303b;
}

.work-category {
  font-size: 9px;
  color: #ff3cac;
}

.work-info h3 {
  font-family: 'Playfair Display', serif;
  font-size: 22px;
  font-weight: 500;
  margin: 10px 0 0;
}

.plus {
  font-size: 23px;
  color: #ff3cac;
  transition: transform 0.3s;
}

.work-card:hover .plus {
  transform: translate(4px, -4px);
}

.archive-hint {
  text-align: center;
  margin-top: 55px;
}

.quote-section {
  padding: 130px 12%;
  text-align: center;
  background: #110d13;
  border-top: 1px solid #29242c;
  border-bottom: 1px solid #29242c;
}

.quote-section > p {
  font-family: 'Playfair Display', serif;
  font-size: clamp(36px, 5.5vw, 68px);
  line-height: 1.35;
  margin: 55px 0 35px;
}

.quote-section em {
  color: #ff3cac;
}

.closing {
  padding: 140px 12%;
  text-align: center;
}

.closing h2 {
  font-size: clamp(65px, 10vw, 120px);
  margin: 45px 0;
}

.closing > p {
  color: #ff3cac;
  margin-top: 50px;
}

footer {
  padding: 28px 7%;
  border-top: 1px solid #29242c;
  display: flex;
  justify-content: space-between;
  gap: 20px;
  font-size: 9px;
}

footer a {
  color: #ff3cac;
}

.modal {
  position: fixed;
  inset: 0;
  z-index: 10;
  background: #050407ef;
  display: grid;
  place-items: center;
  padding: 20px;
}

.modal-content {
  width: min(600px, 100%);
  padding: 45px;
  background: #151018;
  border: 1px solid #45303f;
  position: relative;
}

.modal-close {
  position: absolute;
  top: 22px;
  right: 22px;
  background: none;
  border: 0;
  font-family: 'DM Mono', monospace;
  font-size: 10px;
  cursor: pointer;
  color: #ff3cac;
}

.modal-content h2 {
  font-family: 'Playfair Display', serif;
  font-size: 38px;
  font-weight: 500;
}

.modal-art {
  height: clamp(220px, 40vh, 340px);
  position: relative;
  overflow: hidden;
  display: grid;
  place-items: center;
  margin: 25px 0;
  border: 1px solid #ffffff1a;
}

.modal-piece {
  display: block;
  width: 100%;
  height: 100%;
}

.wave-layer {
  transform-box: view-box;
  animation: wave-travel 18s linear infinite;
}

.wave-back {
  fill: var(--swirl-main);
  opacity: 0.28;
  animation-duration: 22s;
}

.wave-middle {
  fill: var(--swirl-main);
  opacity: 0.5;
  animation-duration: 16s;
  animation-direction: reverse;
}

.wave-front {
  fill: var(--swirl-light);
  opacity: 0.32;
  animation-duration: 12s;
}

.wave-ripple {
  fill: none;
  stroke: var(--swirl-light);
  stroke-width: 2;
  opacity: 0.58;
  transform-box: view-box;
  animation: wave-travel 14s linear infinite reverse;
}

@keyframes wave-travel {
  to {
    transform: translateX(-100%);
  }
}

.modal-content > p {
  color: #c1b8c2;
  line-height: 1.8;
}

.screen-bouncing > header,
.screen-bouncing > section,
.screen-bouncing > footer {
  animation: screen-bounce 460ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes screen-bounce {
  0%,
  100% {
    transform: translateY(0);
  }

  24% {
    transform: translateY(-8px);
  }

  46% {
    transform: translateY(2px);
  }

  68% {
    transform: translateY(-3px);
  }

  86% {
    transform: translateY(1px);
  }
}

@media (max-width: 700px) {
  .topbar {
    height: 65px;
  }

  .menu-button {
    display: block;
  }

  .topbar nav {
    display: none;
    position: absolute;
    top: 65px;
    left: 0;
    right: 0;
    padding: 25px 7%;
    background: #110d13;
    z-index: 5;
    flex-direction: column;
    gap: 25px;
  }

  .topbar nav.open {
    display: flex;
  }

  .hero {
    min-height: 590px;
    padding-top: 90px;
  }

  .hero h1 {
    font-size: 15vw;
    letter-spacing: -5px;
  }

  .hero-decoration {
    display: none;
  }

  .hero-description {
    font-size: 16px;
  }

  .intro {
    padding: 85px 8%;
  }

  .intro-content {
    grid-template-columns: 1fr;
    gap: 25px;
    margin-top: 35px;
  }

  .archive {
    padding: 85px 8%;
  }

  .archive-heading {
    align-items: start;
    gap: 20px;
  }

  .archive-note {
    font-size: 8px;
  }

  .works-grid {
    grid-template-columns: 1fr;
    gap: 45px;
  }

  .artwork {
    height: 390px;
  }

  .quote-section {
    padding: 90px 8%;
  }

  .closing {
    padding: 100px 8%;
  }

  footer {
    flex-direction: column;
    text-align: center;
  }

  .modal-content {
    padding: 35px 22px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
  }

  .current-track {
    animation: none;
  }

  .memory-current circle {
    display: none;
  }

  .twinkle-star {
    animation: none;
    opacity: 0.2;
  }

  h1,
  h2,
  h3,
  .intro-lead {
    animation: none;
    text-shadow: 0 0 8px #ff3cac66;
  }

  .screen-bouncing > header,
  .screen-bouncing > section,
  .screen-bouncing > footer {
    animation: none !important;
  }

  .wave-layer,
  .wave-ripple {
    animation: none !important;
  }
}
</style>