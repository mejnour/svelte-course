<script lang="ts">
	import { AlarmClockCheck, Search } from '@lucide/svelte';

	import Button from "#lib/components/Button.svelte";

	// import DisplayName from "#lib/components/DisplayName.svelte";
	// import RandomNumber from "#lib/components/RandomNumber.svelte";
</script>

<!-- <h1>Hello World</h1>
<DisplayName />
<RandomNumber /> -->

<Button>
	{#snippet left(isHovered: boolean)}
		{#if isHovered}
			<Search />
		{:else}
			<AlarmClockCheck />
		{/if}
	{/snippet}
	
	{#snippet children(isHovered: boolean)}
		{#if isHovered}
			Texto 1
		{:else}
			Texto 2
		{/if}
	{/snippet}
	
	{#snippet right()}
		<AlarmClockCheck />
	{/snippet}
</Button>