<script lang="ts">
	const year = new Date().getFullYear();
</script>

<footer class="footer">
	<div class="footer__inner">
		<p>&copy; {year} Boilermech Sdn Bhd. All rights reserved.</p>
	</div>
</footer>

<style>
	.footer {
		background-color: var(--color-surface);
		color: var(--color-text);
		box-shadow: 0 -1px 0 rgba(9, 23, 71, 0.08);
        border-bottom: 4px solid #093d85;
	}

	.footer__inner {
		max-width: 1100px;
		margin: 0 auto;
		padding: 1.25rem 1.5rem;
		text-align: center;
	}

	.footer__inner p {
		margin: 0;
		font-size: 0.875rem;
	}
</style>