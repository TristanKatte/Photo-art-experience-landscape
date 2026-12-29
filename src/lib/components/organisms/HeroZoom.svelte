<!--
  src/lib/components/organisms/HeroZoom.svelte
  Scroll-pinned hero: the foreground cutout zooms past the viewer in 3D while
  the background eases in slowly, then the page continues.

  Foreground should be a PNG/WebP/AVIF with transparency (rocks, tree line,
  ridge) so the background shows through as it zooms past.
-->
<script lang="ts">
	import { onMount } from 'svelte';
	import type { Snippet } from 'svelte';
	import gsap from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';
	import Image from '#lib/components/atoms/Image.svelte';

	interface HeroImage {
		src: string;
		alt: string;
		width: number;
		height: number;
		srcset?: string;
		placeholder?: string;
	}

	interface Props {
		background: HeroImage;
		foreground?: HeroImage;
		children?: Snippet; // title / intro overlay (put the <h1> here)
	}

	let { background, foreground, children }: Props = $props();

	let wrapper: HTMLElement;

	onMount(() => {
		gsap.registerPlugin(ScrollTrigger);

		const mm = gsap.matchMedia();

		mm.add(
			{
				motion: '(prefers-reduced-motion: no-preference)',
				small: '(max-width: 640px)'
			},
			(context) => {
				const { motion, small } = context.conditions as { motion: boolean; small: boolean };

				// Reduced motion: no pin, no zoom. The hero stays a static image.
				if (!motion) return;

				const tl = gsap.timeline({
					defaults: { ease: 'power1.inOut' },
					scrollTrigger: {
						trigger: wrapper,
						start: 'top top',
						end: small ? '+=100%' : '+=150%',
						pin: true,
						scrub: true
					}
				});

				// Background drifts in gently.
				tl.to('.layer--bg', { scale: 1.1, transformOrigin: 'center center' }, 0);

				// Foreground flies toward the viewer (needs perspective on the parent).
				// z: 450 at 500px perspective is 10x, times scale 2 = 20x: enough for the
				// small lens opening to grow past the screen edges.
				if (foreground) {
					tl.to('.layer--fg', { scale: 2, z: 450, transformOrigin: 'center center' }, 0);
				}

				// Title fades out early so it doesn't fight the zoom.
				tl.to('.hero__content', { opacity: 0, y: -40, ease: 'none', duration: 0.4 }, 0);
			},
			wrapper // scope: selectors above only match inside this component
		);

		// Reverts every tween and ScrollTrigger created above on navigation/unmount.
		return () => mm.revert();
	});
</script>

<section class="hero" bind:this={wrapper}>
	<div class="layer layer--bg">
		<Image {...background} priority sizes="100vw" />
	</div>

	{#if foreground}
		<div class="stage">
			<div class="layer layer--fg">
				<Image {...foreground} priority sizes="100vw" />
			</div>
		</div>
	{/if}

	{#if children}
		<div class="hero__content">
			{@render children()}
		</div>
	{/if}
</section>

<style>
	.hero {
		position: relative;
		width: 100%;
		height: 100vh;
		height: 100svh; /* avoids mobile browser-bar jumps */
		overflow: hidden;
		background: #000;
	}

	.layer {
		position: absolute;
		inset: 0;
		will-change: transform;
	}

	/* Perspective lives on the parent so the child's z-translation reads as depth. */
	.stage {
		position: absolute;
		inset: 0;
		perspective: 500px;
		overflow: hidden;
		pointer-events: none;
	}

	.hero__content {
		position: absolute;
		inset: 0;
		z-index: 3;
		display: grid;
		place-items: center;
		text-align: center;
		color: #fff;
		pointer-events: none;
	}
</style>