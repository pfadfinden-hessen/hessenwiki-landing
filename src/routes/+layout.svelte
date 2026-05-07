<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import kohte from '$lib/assets/kohte_cutout.svg';

	let { children } = $props();
</script>

<svelte:head>
	<title>Hessenwiki</title>

	<link rel="icon" href={favicon} />
	<link rel="icon" type="image/png" href="/favicon-96x96.png" sizes="96x96" />
	<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
	<link rel="icon" type="image/png" href="/favicon-96x96.png" sizes="96x96" />
	<link rel="shortcut icon" href="/favicon.ico" />
	<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
	<meta name="apple-mobile-web-app-title" content="Hessenwiki" />
	<link rel="manifest" href="/site.webmanifest" />
</svelte:head>

<div class="grid min-h-screen grid-rows-[auto_1fr_auto]">
	<!-- Main -->
	<header></header>
	<main class="p-4 md:p-10">
		<div class="container mx-auto h-full">
			{@render children()}
		</div>
	</main>
	<!-- Footer -->
	<div class="-space-y-1">
		<img src={kohte} alt="" aria-hidden="true" />
		<footer class="bg-primary-500 p-4 text-center text-primary-50">
			<p>&copy; {new Date().getFullYear()} BdP LV Hessen.</p>
			<a href="https://hessen.pfadfinden.de/impressum-datenschutz/" class="anchor">
				Impressum & Datenschutz
			</a>
		</footer>
	</div>
</div>
