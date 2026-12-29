<!--
  src/lib/components/atoms/Image.svelte
  Responsive image atom: <picture> with optional AVIF/WebP sources, a blurred
  placeholder behind the image, and explicit loading priority.
-->
<script lang="ts">
	interface Source {
		type: string; // e.g. 'image/avif'
		srcset: string; // e.g. '/img/hero-800.avif 800w, /img/hero-1600.avif 1600w'
	}

	interface Props {
		src: string; // fallback (jpg/webp)
		alt: string; // required. Use '' only for purely decorative images
		width: number; // intrinsic width, prevents layout shift
		height: number; // intrinsic height
		srcset?: string;
		sources?: Source[];
		sizes?: string;
		priority?: boolean; // true for the LCP image (hero)
		placeholder?: string; // tiny blurred data-URI or colour-matched image
		fit?: 'cover' | 'contain';
		class?: string;
	}

	let {
		src,
		alt,
		width,
		height,
		srcset,
		sources = [],
		sizes = '100vw',
		priority = false,
		placeholder,
		fit = 'cover',
		class: className = ''
	}: Props = $props();
</script>

<picture
	class="image {className}"
	style:background-image={placeholder ? `url(${placeholder})` : undefined}
>
	{#each sources as source (source.type)}
		<source type={source.type} srcset={source.srcset} {sizes} />
	{/each}
	<img
		{src}
		{srcset}
		{sizes}
		{alt}
		{width}
		{height}
		loading={priority ? 'eager' : 'lazy'}
		decoding={priority ? 'sync' : 'async'}
		fetchpriority={priority ? 'high' : 'auto'}
		style:object-fit={fit}
	/>
</picture>

<style>
	.image {
		display: block;
		width: 100%;
		height: 100%;
		background-size: cover;
		background-position: center;
	}

	img {
		display: block;
		width: 100%;
		height: 100%;
	}
</style>