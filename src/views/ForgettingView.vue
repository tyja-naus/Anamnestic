<script setup>
import { ref } from 'vue'

const revealed = ref(false)
const fading = ref(false)

function revealMemory() {
	revealed.value = !revealed.value
	fading.value = !fading.value
}
</script>

<template>
	<main class="forgetting-page">
		<header class="topbar">
			<RouterLink to="/" class="logo">A<span>.</span></RouterLink>
			<nav>
				<RouterLink to="/">HOME</RouterLink>
				<RouterLink to="/archive">ARCHIVE</RouterLink>
				<RouterLink to="/forgetting">FORGETTING</RouterLink>
				<RouterLink to="/reconstructing">RECONSTRUCTING</RouterLink>
			</nav>
		</header>

		<section class="forgetting-hero">
			<span class="label">03 / THE PROCESS OF LETTING GO</span>

			<h1>FORGETTING<span>.</span></h1>

			<p class="intro">
				Not everything we lose disappears.
				Some things simply become harder to reach.
			</p>

			<div class="memory-fragment" :class="{ fading: fading }">
				<span class="fragment-label">A FRAGMENT OF MEMORY</span>

				<p v-if="!revealed">
					There are things we once knew by heart...
				</p>

				<p v-else class="revealed-text">
					Perhaps forgetting is not the opposite of remembering.
					Perhaps it is part of it.
				</p>

				<button @click="revealMemory">
					{{ revealed ? 'HIDE MEMORY −' : 'REVEAL MEMORY +' }}
				</button>
			</div>

			<div class="memory-fragment fading second-fragment">
				<span class="fragment-label">A MEMORY ALREADY FADING</span>

				<p>
					I remember the feeling of being there,
					but not the place itself.
				</p>

				<span class="fragment-trace">TRACE 02 — PARTIALLY LOST</span>
			</div>
		</section>

		<footer>
			<span>ANAMNESTIC © 2026</span>
			<RouterLink to="/archive">RETURN TO ARCHIVE ↗</RouterLink>
		</footer>
	</main>
</template>

<style scoped>
.forgetting-page {
	min-height: 100vh;
	background: #0b0a0d;
	color: #eee9ed;
	font-family: 'DM Sans', sans-serif;
}

.topbar {
	height: 76px;
	padding: 0 7%;
	display: flex;
	justify-content: space-between;
	align-items: center;
	border-bottom: 1px solid #29242c;
}

.logo {
	font-family: 'Playfair Display', serif;
	font-size: 30px;
	color: #eee9ed;
	text-decoration: none;
}

.logo span,
.forgetting-hero h1 span {
	color: #ff3cac;
}

nav {
	display: flex;
	gap: 30px;
}

nav a,
footer {
	color: #aaa1ac;
	font-family: 'DM Mono', monospace;
	font-size: 10px;
	letter-spacing: 1.5px;
	text-decoration: none;
}

.forgetting-hero {
	min-height: 75vh;
	padding: 120px 10%;
	text-align: center;
}

.label,
.fragment-label {
	font-family: 'DM Mono', monospace;
	font-size: 10px;
	letter-spacing: 2px;
	color: #ff3cac;
}

h1 {
	font-family: 'Playfair Display', serif;
	font-size: clamp(55px, 11vw, 130px);
	font-weight: 500;
	letter-spacing: -5px;
	margin: 35px 0;
}

.intro {
	max-width: 470px;
	margin: 0 auto;
	color: #aaa1ac;
	font-size: 16px;
	line-height: 1.9;
}

.memory-fragment {
	max-width: 600px;
	margin: 90px auto 0;
	padding: 55px 30px;
	border: 1px solid #45303f;
	background: radial-gradient(ellipse at center, #35102c 0%, #110d13 75%);
	transition: opacity 1s ease, filter 1s ease, transform 1s ease;
}

.memory-fragment p {
	font-family: 'Playfair Display', serif;
	font-size: clamp(22px, 4vw, 35px);
	line-height: 1.5;
	margin: 35px 0;
}

.revealed-text {
	color: #ff9bcf;
	animation: appear 1s ease;
}

button {
	background: transparent;
	border: 1px solid #ff3cac;
	padding: 14px 22px;
	color: #ff3cac;
	font-family: 'DM Mono', monospace;
	font-size: 10px;
	letter-spacing: 1px;
	cursor: pointer;
}

button:hover {
	background: #ff3cac;
	color: #0b0a0d;
}

@keyframes appear {
	from {
		opacity: 0;
		filter: blur(8px);
	}
	to {
		opacity: 1;
		filter: blur(0);
	}
}

footer {
	padding: 28px 7%;
	border-top: 1px solid #29242c;
	display: flex;
	justify-content: space-between;
}

footer a {
	color: #ff3cac;
	text-decoration: none;
}

@media (max-width: 600px) {
	.forgetting-hero {
		padding: 90px 7%;
	}

	.memory-fragment {
		padding: 40px 20px;
	}

	footer {
		flex-direction: column;
		gap: 15px;
		align-items: center;
	}
}

.memory-fragment.fading {
	opacity: 0.45;
	filter: blur(2px);
	transform: scale(0.98);
}

@media (prefers-reduced-motion: reduce) {
	.memory-fragment {
		transition: none;
	}

	.revealed-text {
		animation: none;
	}
}

.second-fragment {
	max-width: 460px;
	margin: 35px auto 0;
	padding: 35px 25px;
	background: linear-gradient(
		135deg,
		rgba(20, 15, 25, 0.4),
		rgba(10, 8, 12, 0.8)
	);
	border-color: rgba(170, 161, 172, 0.12);
}

.second-fragment p {
	color: #77717a;
	font-size: 24px;
	filter: blur(1px);
}

.fragment-trace {
	display: block;
	margin-top: 20px;
	color: #625a65;
	font-family: 'DM Mono', monospace;
	font-size: 9px;
	letter-spacing: 2px;
}
</style>
