<script setup>
import { ref } from 'vue'

const reconstructed = ref(false)
const reconstructionProgress = ref(0)

function reconstructMemory() {
	reconstructed.value = !reconstructed.value
	reconstructionProgress.value = reconstructed.value ? 100 : 0
}
</script>

<template>
	<main class="reconstructing-page">
		<header class="topbar">
			<RouterLink to="/" class="logo">A<span>.</span></RouterLink>

			<nav>
				<RouterLink to="/">HOME</RouterLink>
				<RouterLink to="/archive">ARCHIVE</RouterLink>
				<RouterLink to="/forgetting">FORGETTING</RouterLink>
				<RouterLink to="/reconstructing">RECONSTRUCTING</RouterLink>
			</nav>
		</header>

		<section class="reconstructing-hero">
			<span class="label">04 / THE ART OF REBUILDING</span>

			<h1>RECONSTRUCTING<span>.</span></h1>

			<p class="intro">
				Memory is never a perfect copy of the past.
				Every time we remember, we rebuild the story.
			</p>

			<div class="memory-fragment">
				<span class="fragment-label">A MEMORY IN PIECES</span>

				<div
					class="fragments"
					:class="{ assembled: reconstructed }"
				>
					<span>the sound</span>
					<span>of a voice</span>
					<span>the warmth</span>
					<span>of a place</span>
				</div>

				<p v-if="!reconstructed">
					Some fragments remain. Others are waiting to be found.
				</p>

				<p v-else class="revealed-text">
					We piece together what remains,
					and create a memory that belongs to us now.
				</p>

				<button @click="reconstructMemory">
					{{ reconstructed ? 'UNDO RECONSTRUCTION −' : 'REBUILD MEMORY +' }}
				</button>
			</div>
		</section>

		<footer>
			<span>ANAMNESTIC © 2026</span>
			<RouterLink to="/archive">RETURN TO ARCHIVE ↗</RouterLink>
		</footer>
	</main>
</template>

<style scoped>
.reconstructing-page {
	min-height: 100vh;
	background: #0b0a0d;
	color: #f0e9ef;
	font-family: 'DM Sans', sans-serif;
	padding: 0 8%;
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

.reconstructing-hero {
	max-width: 800px;
	margin: auto;
	padding: 90px 0;
}

.label,
.fragment-label {
	color: #ff4fa3;
	font-family: 'DM Mono', monospace;
	font-size: 11px;
	letter-spacing: 3px;
}

h1 {
	font-size: clamp(40px, 8vw, 90px);
	letter-spacing: -3px;
	margin: 25px 0;
	font-weight: 400;
}

.intro {
	max-width: 550px;
	color: #b8adb8;
	font-size: 18px;
	line-height: 1.8;
}

.memory-fragment {
	margin-top: 70px;
	padding: 35px;
	border: 1px solid rgba(255,79,163,0.35);
	background: rgba(255,79,163,0.04);
}

.fragments {
	display: flex;
	flex-wrap: wrap;
	gap: 12px;
	margin: 30px 0;
}

.fragments span {
	padding: 12px 18px;
	border: 1px solid #55404e;
	color: #d7c6d3;
	font-family: 'DM Mono', monospace;
	font-size: 13px;
	transition: all 0.4s ease;
}

.fragments span:hover {
	background: #ff4fa3;
	color: #0b0a0d;
	transform: translateY(-4px);
}

.memory-fragment p {
	color: #b8adb8;
	line-height: 1.7;
}

.revealed-text {
	color: #ff9acb !important;
}

button {
	margin-top: 20px;
	padding: 14px 20px;
	border: 1px solid #ff4fa3;
	background: transparent;
	color: #ff4fa3;
	font-family: 'DM Mono', monospace;
	font-size: 11px;
	letter-spacing: 2px;
	cursor: pointer;
}

button:hover {
	background: #ff4fa3;
	color: #0b0a0d;
}

button:focus-visible,
a:focus-visible {
	outline: 2px solid #ff9acb;
	outline-offset: 5px;
}

footer {
	display: flex;
	justify-content: space-between;
	gap: 20px;
	padding: 25px 0;
	border-top: 1px solid rgba(255,255,255,0.12);
	color: #8e828e;
	font-size: 10px;
	letter-spacing: 1px;
}

@media (max-width: 600px) {
	.reconstructing-page {
		padding: 0 5%;
	}

	.topbar {
		align-items: flex-start;
		gap: 20px;
	}

	nav {
		flex-wrap: wrap;
		justify-content: flex-end;
		gap: 12px;
	}

	h1 {
		letter-spacing: -1px;
	}

	.memory-fragment {
		padding: 22px;
	}

	footer {
		flex-direction: column;
	}
}

.fragments span {
	transition: all 0.8s cubic-bezier(0.2, 0.8, 0.2, 1);
	opacity: 0.65;
	filter: blur(1px);
}

.fragments.assembled span {
	opacity: 1;
	filter: blur(0);
	border-color: #ff4fa3;
	background: rgba(255, 79, 163, 0.08);
	transform: translateY(-5px);
	box-shadow: 0 0 15px rgba(255, 79, 163, 0.12);
}

.fragments.assembled span:nth-child(even) {
	transform: translateY(5px);
}

.fragments.assembled span:nth-child(1) {
	transform: translate(10px, -5px) rotate(-2deg);
}

.fragments.assembled span:nth-child(2) {
	transform: translate(-5px, 5px) rotate(1deg);
}

.fragments.assembled span:nth-child(3) {
	transform: translate(5px, -3px) rotate(2deg);
}

.fragments.assembled span:nth-child(4) {
	transform: translate(-10px, 3px) rotate(-1deg);
}

@media (prefers-reduced-motion: reduce) {
	.fragments span {
		transition: none;
	}
}
</style>
