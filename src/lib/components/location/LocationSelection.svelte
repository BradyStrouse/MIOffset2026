<!--
	LocationSelection - the "where is this site" controls, grouped.

	Bundles AddressSearch, ManualCoords and the LocationUnknown notice, and
	owns the geocoding call to /api/geocode that backs the address search.

	Rendered in two places, which is what `collapsible` is for: the overlay on
	the map is cramped so it folds away, while the side panel has room and
	shows the controls outright.

	Note these controls move the camera only. Buildings are positioned by
	dragging their markers or by typing coordinates in BuildingPanel.
-->
<script>
	// --- Imports ---
	import ManualCoords from "$lib/components/location/ManualCoords.svelte";
	import Address from "$lib/components/location/AddressSearch.svelte";
	import LocationUnknown from "./LocationUnknown.svelte";
	import { appState, site } from "$lib/state/appState.svelte.js";
	import { DEFAULT_LAT, DEFAULT_LNG } from "$lib/state/defaultValues.svelte.js";
	import CollapsibleButton from "../common/CollapsibleButton.svelte";

	// --- Props ---
	// The map overlay is cramped, so it collapses. The side panel hosts these
	// same controls with room to spare and shows them outright.
	let { collapsible = true } = $props();

	// --- State ---
	let noResults = $state(false);

	// --- Handlers ---
	async function handleSubmit(e) {
		e.preventDefault();
		noResults = false;
		appState.location.searching = true;
		try {
			const res = await fetch(
				`/api/geocode?query=${encodeURIComponent(appState.location.address)}`,
			);

			if (!res.ok) {
				throw new Error(`API call failed with status ${res.status}`);
			}

			const data = await res.json();
			const results = data.results || [];
			if (results.length > 0) {
				appState.location.fly = true;
				appState.location.lat = parseFloat(results[0].position.lat);
				appState.location.lng = parseFloat(results[0].position.lon);
				appState.location.address =
					results[0].address.freeformAddress ?? appState.location.address;
				appState.manualAddress = true;
			} else {
				noResults = true;
			}
		} catch (error) {
			console.error("Geocoding error:", error);
			noResults = true;
		} finally {
			appState.location.searching = false;
		}
	}

	/**
	 * Clears the address and returns the camera to the work: the odor source if
	 * any buildings are placed, otherwise the Michigan-wide default view.
	 * Buildings themselves are untouched - this only moves the map.
	 */
	function handleReset(e) {
		e.preventDefault();
		noResults = false;
		appState.location.address = "";

		const centroid = site.centroid;
		appState.location.lat = centroid?.lat ?? DEFAULT_LAT;
		appState.location.lng = centroid?.lng ?? DEFAULT_LNG;
		appState.location.fly = true;
	}

	// subscribe to address changes to clear the no-results state
	$effect(() => {
		appState.location.address;
		noResults = false;
	});
</script>

{#snippet controls()}
	<!-- Address Search Row -->
	{#if noResults}
		<LocationUnknown />
	{/if}
	<div class="address-wrapper">
		<Address {handleSubmit} />
		<div class="form-actions">
			<span class="spacer" aria-hidden="true">&nbsp;</span>
			<button type="submit" class="btn btn-primary" onclick={handleSubmit}
				>Search</button
			>
		</div>
	</div>
	<!-- Manual Coords & Reset -->
	<div class="local-footer-wrapper">
		<div class="latlng-wrapper">
			<ManualCoords />
		</div>
		<div class="form-actions">
			<span class="spacer" aria-hidden="true">&nbsp;</span>
			<div class="button-row">
				<button type="reset" class="btn btn-secondary" onclick={handleReset}
					>Reset</button
				>
			</div>
		</div>
	</div>
{/snippet}

{#if collapsible}
	<div class="collapse-wrapper">
		<CollapsibleButton>
			{@render controls()}
		</CollapsibleButton>
	</div>
{:else}
	{@render controls()}
{/if}

<style>
	/* Layout */
	.address-wrapper {
		display: flex;
		gap: 1rem;
		flex-direction: row;
	}
	.local-footer-wrapper {
		display: flex;
		padding-top: 1rem;
		gap: 1rem;
	}
	.latlng-wrapper {
		flex: 1;
	}

	.form-actions {
		display: flex;
		align-items: center;
		flex-direction: column;
		gap: 0.2rem;
	}

	.spacer {
		visibility: hidden;
	}
	.button-row {
		display: flex;
		gap: 1rem;
	}
	/* Buttons */
	.btn {
		padding: 0.5rem;
		border: none;
		border-radius: 4px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s ease;
		text-transform: uppercase;
		letter-spacing: 0.5px;
		margin-top: auto;
	}

	.btn-primary {
		background-color: var(--color-kelly-green);
		color: white;
	}

	.btn-primary:hover {
		background-color: #1b5e20;
		box-shadow: 0 4px 12px rgba(76, 175, 80, 0.3);
		transform: scaleX(1.03);
	}

	.btn-primary:active {
		background-color: #1b5e20;
		transform: translateY(1px);
	}

	.btn-secondary {
		background-color: #5f6b6d;
		color: white;
	}

	.btn-secondary:hover {
		background-color: #4a5556;
		transform: scaleX(1.03);
	}

	.btn-secondary:active {
		background-color: #4a5556;
	}
</style>
