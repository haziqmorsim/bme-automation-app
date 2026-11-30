<script lang="ts">
	interface Props {
		/** Name shown in the centre of the card. */
		name: string;
		/** Image URL for the top of the card. Leave empty for a blank placeholder. */
		image?: string;
		/** Destination of the "Open" button. Leave empty and the button is disabled. */
		link?: string;
	}

	let { name, image = '', link = '' }: Props = $props();
</script>

<div class="card">
	<div class="card__image">
		{#if image}
			<img src={image} alt={name} />
		{/if}
	</div>

	<h2 class="card__name">{name}</h2>

	{#if link}
		<a class="card__button" href={link} target="_blank" rel="noopener noreferrer">Open</a>
	{:else}
		<button class="card__button" type="button" disabled>Open</button>
	{/if}
</div>

<style>
	.card {
		flex: 1 1 0;
		min-width: 240px;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
		padding: 1.25rem;
		background-color: var(--color-surface);
		color: var(--color-text);
		border-radius: 12px;
		box-shadow: 0 2px 8px rgba(9, 23, 71, 0.08);
	}

	.card__image {
		width: 60%;
		background-color: var(--color-background);
		border-radius: 8px;
		overflow: hidden;
	}

	.card__image img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}

	.card__name {
		margin: 0;
		font-size: 1.25rem;
		font-weight: 600;
		text-align: center;
	}

	.card__button {
		margin-top: auto;
		display: inline-block;
		padding: 0.6rem 2rem;
		background-color: var(--color-background);
		color: var(--color-text);
		font: inherit;
		font-weight: 600;
		text-decoration: none;
		border: none;
		border-radius: 8px;
		cursor: pointer;
		transition: box-shadow 0.15s ease;
	}

	.card__button:hover {
		background-color: var(--color-text);
		color: var(--color-background);
	}

	@media (max-width: 768px) {
		.card {
			min-width: 0;
			max-width: 100%;
			gap: 0.5rem;
			padding: 0.5rem;
		}

		.card__name {
			font-size: 0.875rem;
			line-height: 1.3;
			overflow-wrap: anywhere;
		}

		.card__button {
			padding: 0.4rem 1rem;
			font-size: 0.875rem;
		}
	}
</style>