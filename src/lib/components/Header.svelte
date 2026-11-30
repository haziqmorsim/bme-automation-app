<header class="header">
    <div class="stripe" aria-hidden="true"></div>

	<div class="header-inner">
		<a class="header-brand" href="/" aria-label="BME Automation Apps">
            <span class="logo-crop">
				<img src="/images/bme-logo.png" alt="BME Logo" class="logo" />
			</span>
			<span class="brand-name">BME Automation Apps</span>
        </a>
	</div>
</header>

<style>
	.header {
		top: 0;
		z-index: 50;
		background-color: var(--color-surface);
		-webkit-backdrop-filter: saturate(160%) blur(10px);
		backdrop-filter: saturate(160%) blur(10px);
	}

    .stripe {
		height: 4px;
		background: #093d85;
	}

	.header-inner {
		display: flex;
		align-items: center;
		gap: 24px;
		max-width: 1320px;
		min-height: var(--header-h);
		margin: 0 auto;
		padding: 0 20px;
	}

	.header-brand {
		display: flex;
		align-items: center;
		gap: 14px;
		flex-shrink: 0;
		color: var(--ink);
		text-decoration: none;
	}

    .header-brand:hover {
        color: var(--ink);
		text-decoration: none;
    }

    .logo-crop {
		display: block;
		width: 90px;
		height: 90px;
		overflow: hidden;
		position: relative;
		border-radius: 8px;
	}

	.logo {
		position: absolute;
		left: -3px;
		height: 90px;
		width: auto;
		max-width: none;
	}

	.brand-name {
		padding-left: 14px;
		border-left: 1px solid var(--line);
		font-size: 17px;
		font-weight: 600;
		letter-spacing: -0.015em;
		line-height: 1.1;
		white-space: nowrap;
	}
</style>