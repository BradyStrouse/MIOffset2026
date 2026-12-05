<!--
	Root layout - the shell every page renders inside.

	Header (logo, beta tagline, Navigation), the page slot, and the footer.
	Also the only place the global color tokens are declared: --color-spartan-green
	and --color-kelly-green in :root here are what every component's styles read,
	so a palette change happens once, in this file.
-->
<script>
	// --- Imports & Props ---
	import Navigation from "$lib/components/common/Navigation.svelte";
	import { APP_VERSION } from "$lib/version.js";

	import { dev } from "$app/environment";
	import { page } from "$app/state";
	import { injectAnalytics } from "@vercel/analytics/sveltekit";

	injectAnalytics({ mode: dev ? "development" : "production" });

	let { children } = $props();
</script>

<svelte:head>
	<title>Michigan OFFSet: Odor From Feedlots Setback Estimation Tool</title>
</svelte:head>

<div class="app">
	<a class="skip-link" href="#main">Skip to main content</a>

	<!-- Header -->
	<header class="app-header">
		<div class="header-content">
			<!-- Every other page has its own h1, so this is only the heading on Home -->
			<svelte:element this={page.url.pathname === "/" ? "h1" : "div"} class="logo">
				Michigan Offset Odor Plume Model - DRAFT
			</svelte:element>
			<p class="tagline">In-progress web application. Results may be inaccurate and not to be used for decision making.</p>
		</div>
		<Navigation />
	</header>

	<!-- Main Content -->
	<main id="main" class="app-main" tabindex="-1">
		{@render children()}
	</main>

	<!-- Footer -->
	<footer class="app-footer">
		<p>&copy; 2026 Michigan OFFSet. All rights reserved.</p>
		<p>
			<a href="https://enviroweather.msu.edu">Enviroweather</a> | Michigan State
			University
		</p>
		<p class="version">v{APP_VERSION}</p>
	</footer>
</div>

<style>
	/* Global Styles */
	:root {
		--color-spartan-green: #18453b;
		--color-kelly-green: #2e7d32; /* dark enough for text on white (WCAG AA) */
		--color-spartan-white: #ffffff;
	}

	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
			Ubuntu, Cantarell, "Helvetica Neue", sans-serif;
		background-color: #fff;
		color: var(--color-kelly-green);
	}

	:global(*) {
		box-sizing: border-box;
	}

	/* Accessibility */
	:global(:focus-visible) {
		outline: 2px solid var(--color-kelly-green);
		outline-offset: 2px;
	}

	.app-header :global(:focus-visible),
	.app-footer :global(:focus-visible) {
		outline-color: white;
	}

	main:focus {
		outline: none; /* only focused by the skip link */
	}

	.skip-link {
		position: absolute;
		top: -4rem;
		left: 1rem;
		z-index: 2000;
		padding: 0.5rem 1rem;
		background: white;
		color: var(--color-spartan-green);
	}

	.skip-link:focus {
		top: 0.5rem;
	}

	/* Read by screen readers, not shown */
	:global(.visually-hidden) {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip-path: inset(50%);
		white-space: nowrap;
	}

	@media (prefers-reduced-motion: reduce) {
		:global(*) {
			animation-duration: 0.01ms !important;
			animation-iteration-count: 1 !important;
			transition-duration: 0.01ms !important;
		}
	}

	/* Layout */
	.app {
		display: flex;
		flex-direction: column;
	}

	/* Header */
	.app-header {
		background-color: var(--color-spartan-green);
		color: white;
		padding: 1rem 2rem;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.header-content {
		flex: 1;
	}

	.logo {
		margin: 0;
		font-size: 1.8rem;
		font-weight: 700;
		letter-spacing: 0.5px;
	}

	.tagline {
		margin: 0.5rem 0 0 0;
		font-size: 0.95rem;
		opacity: 0.9;
		font-weight: 300;
	}

	.app-main {
		flex: 1 auto;
	}

	/* Footer */
	.app-footer {
		background-color: var(--color-spartan-green);
		color: white;
		text-align: center;
		padding: 2rem 1rem;
		margin-top: auto;
		margin-bottom: auto;
		border-top: 1px solid #34495e;
	}

	.app-footer p {
		margin: 0.5rem 0;
		font-size: 0.9rem;
	}

	.app-footer .version {
		font-size: 0.75rem;
		opacity: 0.7;
	}

	.app-footer a {
		color: #9ad0f5;
		text-decoration: underline;
		transition: color 0.3s ease;
	}

	.app-footer a:hover {
		color: white;
	}

	/* Responsive */
	@media (max-width: 640px) {
		.logo {
			font-size: 1.4rem;
		}

		.tagline {
			font-size: 0.85rem;
		}

		.app-header {
			padding: 1.5rem 1rem;
			flex-direction: column;
			align-items: flex-start;
			gap: 1rem;
		}

		.app-main {
			padding: 1rem;
		}

		.app-footer {
			padding: 1.5rem 1rem;
		}
	}
	@media print {
		.skip-link,
		.app-header {
			display: none;
		}
		.app-footer {
			display: none;
		}
	}
</style>
