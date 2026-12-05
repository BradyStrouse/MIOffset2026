<!--
	Navigation - the header links.

	Home, Save, Help, About. Each marks itself active by comparing the current
	pathname, so adding a route means adding a link here and nowhere else.
-->
<script>
	// --- Imports ---
	import { page } from "$app/state";
</script>

<nav class="nav-content" aria-label="Main">
	<a href="/" class="nav-link" class:active={page.url.pathname === "/"}
		aria-current={page.url.pathname === "/" ? "page" : undefined}>
		Home
	</a>
	<a
		href="/save"
		class="nav-link"
		class:active={page.url.pathname === "/save"}
		aria-current={page.url.pathname === "/save" ? "page" : undefined}>Save</a
	>
	<a
		href="/help"
		class="nav-link"
		class:active={page.url.pathname === "/help"}
		aria-current={page.url.pathname === "/help" ? "page" : undefined}
	>
		Help
	</a>
	<a
		href="/about"
		class="nav-link"
		class:active={page.url.pathname === "/about"}
		aria-current={page.url.pathname === "/about" ? "page" : undefined}
	>
		About
	</a>
</nav>

<style>
	/* Nav Links */
	.nav-content {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 2rem;
		align-items: center;
	}

	.nav-link {
		text-decoration: none;
		color: white;
		font-size: 0.95rem;
		font-weight: 500;
		transition: color 0.3s ease;
		padding: 0.25rem 0;
		border-bottom: 2px solid transparent;
	}

	.nav-link:hover {
		color: #a5d6a7;
	}

	/* Active State */
	.nav-link.active {
		color: #a5d6a7;
		border-bottom-color: #a5d6a7;
	}
</style>
