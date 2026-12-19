<script setup>
import works from '../data/works.json'
import { onMounted, ref } from 'vue'
import gsap from 'gsap'

const animationPaused = ref(false)
const expandedWork = ref(null)

function toggleWork(number) {
  expandedWork.value =
    expandedWork.value === number ? null : number
}

let cardAnimation

onMounted(() => {
  cardAnimation = gsap.from('.work-card', {
    opacity: 0,
    y: 35,
    duration: 0.8,
    stagger: 0.2,
    ease: 'power2.out'
  })
})

function toggleAnimation() {
  if (!cardAnimation) return

  if (animationPaused.value) {
    cardAnimation.play()
  } else {
    cardAnimation.pause()
  }

  animationPaused.value = !animationPaused.value
}
</script>

<template>
  <main class="archive-page">
    <header class="topbar">
      <RouterLink to="/" class="logo">A<span>.</span></RouterLink>

      <nav>
        <RouterLink to="/">HOME</RouterLink>
        <RouterLink to="/archive">ARCHIVE</RouterLink>
        <RouterLink to="/forgetting">FORGETTING</RouterLink>
        <RouterLink to="/reconstructing">RECONSTRUCTING</RouterLink>
      </nav>
    </header>

    <section class="archive-hero">
      <span class="label">02 / THE MEMORY COLLECTION</span>
      <h1>ARCHIVE<span>.</span></h1>
      <p>Every memory is a fragment. Every fragment tells a different story.</p>
    </section>

    <button
      class="animation-toggle"
      @click="toggleAnimation"
      :aria-pressed="animationPaused"
    >
      {{ animationPaused ? 'PLAY ANIMATION ▶' : 'PAUSE ANIMATION Ⅱ' }}
    </button>

    <section class="works-grid">
      <article
        v-for="work in works"
        :key="work.number"
        class="work-card"
        :class="[work.color, { expanded: expandedWork === work.number }]"
        role="button"
        tabindex="0"
        :aria-expanded="expandedWork === work.number"
        @click="toggleWork(work.number)"
        @keydown.enter.prevent="toggleWork(work.number)"
        @keydown.space.prevent="toggleWork(work.number)"
      >
        <div class="memory-art" :class="work.color">
          <span></span>
          <span></span>
          <span></span>
        </div>
        <span class="work-number">{{ work.number }}</span>
        <span class="work-category">{{ work.category }}</span>
        <h2>{{ work.title }}</h2>
        <p>{{ work.description }}</p>
        <div v-if="expandedWork === work.number" class="memory-detail">
          <p>{{ work.reflection }}</p>
          <span>MEMORY IS NEVER COMPLETE.</span>
        </div>
        <span class="work-year">{{ work.year }}</span>
      </article>
    </section>

    <footer>
      <span>ANAMNESTIC © 2026</span>
      <RouterLink to="/">RETURN HOME ↗</RouterLink>
    </footer>
  </main>
</template>

<style scoped>
.archive-page {
  min-height: 100vh;
  background: #0b0a0d;
  color: #f0e9ef;
  padding: 0 8%;
  font-family: 'DM Sans', sans-serif;
  display: flex;
  flex-direction: column;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 30px 0;
  border-bottom: 1px solid rgba(255,255,255,0.12);
}

.logo {
  font-size: 30px;
  font-weight: bold;
  color: #f0e9ef;
  text-decoration: none;
}

.logo span,
h1 span {
  color: #ff4fa3;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 25px;
}

nav a,
footer a {
  color: #b8adb8;
  text-decoration: none;
  font-size: 11px;
  letter-spacing: 2px;
}

nav a:hover,
footer a:hover {
  color: #ff4fa3;
}

.archive-hero {
  padding: 90px 0 50px;
  max-width: 700px;
}

.label {
  color: #ff4fa3;
  font-family: 'DM Mono', monospace;
  font-size: 11px;
  letter-spacing: 3px;
}

h1 {
  font-size: clamp(45px, 8vw, 90px);
  font-weight: 400;
  letter-spacing: -3px;
  margin: 25px 0;
}

.archive-hero p {
  color: #b8adb8;
  font-size: 18px;
  line-height: 1.8;
}

.works-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  margin: 30px 0 90px;
  width: 100%;
}

.work-card {
  min-width: 0;
  min-height: 320px;
  padding: 32px;
  border: 1px solid rgba(255,255,255,0.15);
  background: rgba(255,255,255,0.025);
  display: flex;
  flex-direction: column;
  transition: transform 0.3s, border-color 0.3s;
  box-sizing: border-box;
}

.work-card:hover {
  transform: translateY(-6px);
  border-color: #ff4fa3;
}

.work-number {
  font-family: 'DM Mono', monospace;
  font-size: 30px;
  color: #ff4fa3;
}

.work-category {
  margin-top: 20px;
  color: #a99ba8;
  font-size: 10px;
  letter-spacing: 2px;
}

.work-card h2 {
  font-size: 24px;
  font-weight: 400;
  line-height: 1.3;
  margin: 18px 0;
}

.work-card p {
  color: #b8adb8;
  font-size: 14px;
  line-height: 1.7;
}

.work-year {
  margin-top: auto;
  padding-top: 25px;
  color: #ff9acb;
  font-family: 'DM Mono', monospace;
  font-size: 11px;
}

.work-card.blue .work-number {
  color: #8dbdff;
}

.work-card.gold .work-number {
  color: #e7c879;
}

.animation-toggle {
  align-self: flex-start;
  margin-bottom: 25px;
  padding: 12px 18px;
  border: 1px solid #ff4fa3;
  background: transparent;
  color: #ff4fa3;
  font-family: 'DM Mono', monospace;
  font-size: 11px;
  letter-spacing: 1px;
  cursor: pointer;
}

.animation-toggle:hover {
  background: #ff4fa3;
  color: #0b0a0d;
}

.animation-toggle:focus-visible {
  outline: 2px solid #ff9acb;
  outline-offset: 4px;
}

footer {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 25px 0;
  margin-top: auto;
  border-top: 1px solid rgba(255,255,255,0.12);
  color: #8e828e;
  font-size: 10px;
  letter-spacing: 1px;
}

@media (max-width: 800px) {
  .works-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .archive-page {
    padding: 0 5%;
  }

  .topbar {
    align-items: flex-start;
    gap: 20px;
  }

  nav {
    justify-content: flex-end;
    gap: 12px;
  }

  .works-grid {
    grid-template-columns: 1fr;
  }

  h1 {
    letter-spacing: -1px;
  }

  footer {
    flex-direction: column;
  }
}

.memory-art {
  position: relative;
  height: 150px;
  margin-bottom: 25px;
  overflow: hidden;
  background: radial-gradient(
    circle at 50% 50%,
    rgba(255,255,255,0.04),
    transparent 70%
  );
}

.memory-art span {
  position: absolute;
  display: block;
  border-radius: 50%;
  filter: blur(1px);
  transition: all 0.6s ease;
}

.memory-art span:nth-child(1) {
  width: 90px;
  height: 90px;
  top: 20px;
  left: 20%;
  border: 1px solid currentColor;
  opacity: 0.7;
}

.memory-art span:nth-child(2) {
  width: 65px;
  height: 65px;
  top: 45px;
  left: 45%;
  background: currentColor;
  opacity: 0.12;
}

.memory-art span:nth-child(3) {
  width: 45px;
  height: 45px;
  top: 15px;
  left: 65%;
  border: 1px solid currentColor;
  opacity: 0.5;
}

.memory-art.rose {
  color: #ff4fa3;
}

.memory-art.blue {
  color: #8dbdff;
}

.memory-art.gold {
  color: #e7c879;
}

.work-card:hover .memory-art span:nth-child(1) {
  transform: translate(-10px, -8px) rotate(25deg);
}

.work-card:hover .memory-art span:nth-child(2) {
  transform: translate(15px, 10px) scale(1.3);
}

.work-card:hover .memory-art span:nth-child(3) {
  transform: translate(8px, -12px) rotate(-20deg);
}

.memory-detail {
  margin-top: 25px;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 79, 163, 0.3);
  animation: memoryReveal 0.6s ease both;
}

.memory-detail p {
  color: #c7b9c3;
  font-size: 0.95rem;
  line-height: 1.8;
}

.memory-detail span {
  display: block;
  margin-top: 20px;
  color: #ff4fa3;
  font-size: 0.7rem;
  letter-spacing: 0.2em;
}

@keyframes memoryReveal {
  from {
    opacity: 0;
    transform: translateY(15px);
    filter: blur(4px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .memory-detail {
    animation: none;
  }
}

.work-card.expanded {
  border-color: rgba(255, 79, 163, 0.65);
  background: rgba(255, 79, 163, 0.035);
  box-shadow: 0 0 35px rgba(255, 79, 163, 0.08);
  transform: translateY(-4px);
}

.work-card {
  cursor: pointer;
}

.work-card:focus-visible {
  outline: 2px solid #ff4fa3;
  outline-offset: 5px;
}
</style>