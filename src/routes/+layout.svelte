<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import Header from '#lib/components/Header.svelte';
	import Footer from '#lib/components/Footer.svelte';
	import '#lib/styles/global.css';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>BME Automation Apps</title>
</svelte:head>

<div class="app">
	<Header />

	<main class="app__main">
		{@render children()}
	</main>

	<Footer />
</div>

<style>
	.app {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}

	.app__main {
		flex: 1;
		display: flex;
		flex-direction: column;
		width: 100%;
		max-width: 1100px;
		margin: 0 auto;
		padding: 2.5rem 1.5rem;
	}

	@media (max-width: 768px) {
		.app__main {
			padding: 1.25rem 1rem;
		}
	}
</style>