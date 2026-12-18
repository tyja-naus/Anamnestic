<script setup>
import { ref } from 'vue'

const activeWork = ref(null)
const menuOpen = ref(false)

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
</script>

<template>
  <main>
    <header class="topbar">
      <a href="#" class="logo">A<span>.</span></a>

      <button type="button" class="menu-button" @click="menuOpen = !menuOpen">
        {{ menuOpen ? 'CLOSE −' : 'MENU +' }}
      </button>

      <nav :class="{ open: menuOpen }">
        <a href="#about" @click="menuOpen = false">ABOUT</a>
        <a href="#archive" @click="menuOpen = false">ARCHIVE</a>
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
          An exploration of memory,<br />
          absence and the things<br />
          that remain.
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
            <div class="artwork-orb"></div>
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
          <div class="artwork-orb"></div>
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

.intro-lead span {
  font-style: italic;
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
  background: radial-gradient(ellipse at 50% 45%, #a52c67, #40112e 45%, #140e17 80%);
}

.artwork.blue,
.modal-art.blue {
  background: radial-gradient(ellipse at 45% 45%, #5d658c, #22243d 45%, #101016 80%);
}

.artwork.gold,
.modal-art.gold {
  background: radial-gradient(ellipse at 50% 45%, #a17b54, #44302c 45%, #120f12 80%);
}

.artwork-orb {
  width: 170px;
  height: 220px;
  border-radius: 50%;
  background: linear-gradient(140deg, #ffffff50, #ff3cac45 35%, #09080b 80%);
  filter: blur(1px);
  box-shadow: 0 0 70px #ff3cac35;
  transform: rotate(28deg);
  transition: transform 1s;
}

.work-card:hover .artwork-orb {
  transform: rotate(48deg) scale(1.1);
}

.blue .artwork-orb {
  background: linear-gradient(140deg, #dce5ff55, #899be855 35%, #09080b 80%);
  box-shadow: 0 0 70px #8799ff35;
}

.gold .artwork-orb {
  background: linear-gradient(140deg, #fff0c455, #d99b5855 35%, #09080b 80%);
  box-shadow: 0 0 70px #d99b5835;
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
  height: 210px;
  display: grid;
  place-items: center;
  margin: 25px 0;
}

.modal-content > p {
  color: #c1b8c2;
  line-height: 1.8;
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
}
</style>