<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import { user } from '$lib/user';
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>




<nav>
	<a href="/">Home</a>
	{#if $user}
		<div>
			<span>{$user.name}</span>
			<button type="button" on:click={user.logout}>Logout</button>
		</div>
	{:else}
		<a href="/login">Login</a>
	{/if}
</nav>
{@render children?.()}

<style>
	:global(*) {
		font-family: sans-serif;
	}

	:global(body) {
		margin: 1rem auto;
		max-width: 30rem;
	}

	nav {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}
</style>
