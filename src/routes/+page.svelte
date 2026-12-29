<script lang="ts">
	import HeroZoom from '#lib/components/organisms/HeroZoom.svelte';
</script>

<HeroZoom
	background={{
		src: '/images/hero-landscape-placeholder.jpg',
		alt: '',
		width: 2400,
		height: 1600
	}}
	foreground={{
		src: '/images/hero-lens-cutout.webp',
		alt: 'Front view of a camera lens',
		width: 1342,
		height: 744
	}}
>
	<h1>Photo Art Experience Landscapes</h1>
</HeroZoom>
