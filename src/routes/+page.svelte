<script lang="ts">
	import AppCard from '#lib/components/AppCard.svelte';

	const apps = [
		{
			name: 'BME e-Safety App',
			image: '/images/esafety-logo.png',
			link: 'https://bme-esafety.vercel.app'
		},
		{
			name: 'BME e-Serve App',
			image: '/images/eserve-logo.png',
			link: 'https://bme-eserve.vercel.app'
		},
		{
			name: 'BME e-Logistics App',
			image: '/images/elogistics-logo.png',
			link: 'https://bme-elogistics.vercel.app/'
		},
		{
			name: 'BME e-Meeting App',
			image: '/images/emeeting-logo.png',
			link: 'https://bme-emeeting.vercel.app/'
		},
	];
</script>

<div class="apps">
	{#each apps as app (app.name)}
		<AppCard name={app.name} image={app.image} link={app.link} />
	{/each}
</div>

<style>
	.apps {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 1.5rem;
		align-items: stretch;
		margin-block: auto;
	}

	@media (max-width: 768px) {
		.apps {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			gap: 1rem;
			margin-block: 0;
		}
	}
</style>