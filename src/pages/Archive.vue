
<script setup>
import { ref } from 'vue'

const selected = ref(null)

const memories = [
  {
    id: '01',
    title: 'The things we forget',
    date: 'SUMMER, 2008',
    description: 'I remember the warmth of the sun, but not the colour of the house. I remember someone laughing, but not their face.',
    mood: 'NOSTALGIA',
    color: 'rose'
  },
  {
    id: '02',
    title: 'A place that no longer exists',
    date: 'WINTER, 2015',
    description: 'The street seems smaller now. The trees are gone. The place remains somewhere between what happened and what I remember.',
    mood: 'ABSENCE',
    color: 'blue'
  },
  {
    id: '03',
    title: 'Fragments of yesterday',
    date: 'AUTUMN, 2021',
    description: 'A photograph, a smell, a voice. Pieces of a story that will never return in its original form.',
    mood: 'FRAGMENT',
    color: 'gold'
  }
]
</script>

<template>
  <section class="archive-page">
    <div class="section-label">ANAMNESTIC / MEMORY ARCHIVE</div>

    <h1>Fragments of <em>memory.</em></h1>

    <p class="intro">
      Every memory is incomplete. Explore the fragments that remain.
    </p>

    <div class="memory-grid">
      <article
        v-for="memory in memories"
        :key="memory.id"
        class="memory-card"
        tabindex="0"
        @click="selected = memory"
        @keydown.enter="selected = memory"
      >
        <div class="memory-art" :class="memory.color">
          <span>{{ memory.id }}</span>
          <div class="orb"></div>
        </div>

        <div class="memory-info">
          <span>{{ memory.date }}</span>
          <h2>{{ memory.title }}</h2>
          <p>{{ memory.mood }}</p>
        </div>
      </article>
    </div>

    <div v-if="selected" class="memory-modal" @click.self="selected = null">
      <div class="modal-content">
        <button class="close" @click="selected = null">CLOSE ×</button>
        <span class="section-label">{{ selected.date }}</span>
        <h2>{{ selected.title }}</h2>
        <p>{{ selected.description }}</p>
        <span class="pink">{{ selected.mood }}</span>
      </div>
    </div>

    <router-link to="/" class="back-link">← BACK HOME</router-link>
  </section>
</template>

<style scoped>
.archive-page {
  padding: 100px 7%;
  min-height: 100vh;
}

.section-label {
  font-family: 'DM Mono', monospace;
  color: #ff3cac;
  font-size: 11px;
  letter-spacing: 2px;
}

h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(50px, 8vw, 100px);
  font-weight: 500;
  margin: 35px 0;
}

h1 em {
  color: #ff3cac;
}

.intro {
  color: #aaa1ac;
  line-height: 1.8;
  margin-bottom: 65px;
}

.memory-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.memory-card {
  cursor: pointer;
}

.memory-art {
  height: 300px;
  display: grid;
  place-items: center;
  position: relative;
  overflow: hidden;
}

.memory-art.rose {
  background: radial-gradient(ellipse, #a52c67, #140e17);
}

.memory-art.blue {
  background: radial-gradient(ellipse, #5d658c, #101016);
}

.memory-art.gold {
  background: radial-gradient(ellipse, #a17b54, #120f12);
}

.memory-art > span {
  position: absolute;
  top: 20px;
  left: 20px;
  font-family: 'DM Mono', monospace;
  color: #ffffff99;
}

.orb {
  width: 140px;
  height: 190px;
  border-radius: 50%;
  background: linear-gradient(140deg, #ffffff60, #ff3cac40, #09080b);
  transform: rotate(30deg);
  transition: transform 1s;
}

.memory-card:hover .orb {
  transform: rotate(60deg) scale(1.2);
}

.memory-info {
  padding: 20px 0;
  border-bottom: 1px solid #39303b;
}

.memory-info span,
.memory-info p {
  font-family: 'DM Mono', monospace;
  font-size: 10px;
  letter-spacing: 1px;
  color: #ff3cac;
}

.memory-info h2 {
  font-family: 'Playfair Display', serif;
  font-weight: 500;
  font-size: 24px;
}

.memory-modal {
  position: fixed;
  inset: 0;
  background: #050407ee;
  display: grid;
  place-items: center;
  padding: 20px;
  z-index: 20;
}

.modal-content {
  background: #151018;
  border: 1px solid #45303f;
  padding: 45px;
  max-width: 550px;
  width: 100%;
}

.modal-content h2 {
  font-family: 'Playfair Display', serif;
  font-size: 35px;
}

.modal-content p {
  color: #c1b8c2;
  line-height: 1.9;
}

.close {
  float: right;
  background: none;
  border: none;
  color: #ff3cac;
  cursor: pointer;
}

.pink {
  color: #ff3cac;
}

.back-link {
  display: inline-block;
  margin-top: 60px;
  color: #ff3cac;
  font-family: 'DM Mono', monospace;
  font-size: 11px;
}

@media (max-width: 700px) {
  .memory-grid {
    grid-template-columns: 1fr;
  }
}
</style>
