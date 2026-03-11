<script lang="ts">
	import { resolve } from '$app/paths';
	import Card from '$lib/components/ui/Card.svelte';
	import Button from '$lib/components/ui/Button.svelte';
</script>

<svelte:head>
	<title>Home | Academic Profile</title>
	<meta
		name="description"
		content="Academic personal profile site featuring background, education, projects, and skills."
	/>
</svelte:head>

<div class="space-y-10">
	<section class="grid gap-8 md:grid-cols-[1.4fr_1fr] md:items-center">
		<div class="space-y-5">
			<p class="text-sm font-medium uppercase tracking-[0.2em] text-muted-foreground">
				Academic Personal Profile
			</p>
			<h1 class="text-4xl font-bold tracking-tight md:text-5xl">Jiahao Zong</h1>
			<p class="max-w-2xl text-lg text-muted-foreground">
				I am a graduate student with interests in research, technology, digital projects, and
				quantitative analysis. This site presents my academic background, selected work, and
				skills in a clear and organized way.
			</p>

			<div class="flex flex-wrap gap-3">
				<a href={resolve('/about')}>
					<Button>Learn More</Button>
				</a>
				<a href={resolve('/projects')}>
					<Button variant="outline">View Projects</Button>
				</a>
			</div>
		</div>

		<Card>
			<div class="space-y-4">
				<h2 class="text-2xl font-semibold">Profile Summary</h2>
				<div class="space-y-3 text-muted-foreground">
					<p>
						I am interested in academic research, digital methods, and project-based
						learning.
					</p>
					<p>
						My background includes technical and mathematical training, with experience in
						structured analysis, quantitative coursework, and academic writing.
					</p>
					<p>
						This site brings together the main parts of my academic profile in one place.
					</p>
				</div>
			</div>
		</Card>
	</section>

	<section class="grid gap-6 md:grid-cols-3">
		<Card>
			<h2 class="mb-3 text-2xl font-semibold">About</h2>
			<p class="mb-4 text-muted-foreground">
				Learn more about my interests, current focus, and long-term academic goals.
			</p>
			<a href={resolve('/about')} class="text-sm font-medium underline underline-offset-4">
				Go to About
			</a>
		</Card>

		<Card>
			<h2 class="mb-3 text-2xl font-semibold">Education</h2>
			<p class="mb-4 text-muted-foreground">
				View my academic background, areas of study, and relevant coursework.
			</p>
			<a href={resolve('/education')} class="text-sm font-medium underline underline-offset-4">
				Go to Education
			</a>
		</Card>

		<Card>
			<h2 class="mb-3 text-2xl font-semibold">Projects</h2>
			<p class="mb-4 text-muted-foreground">
				Explore selected projects related to research, coursework, and web development.
			</p>
			<a href={resolve('/projects')} class="text-sm font-medium underline underline-offset-4">
				Go to Projects
			</a>
		</Card>
	</section>

	<section>
		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Skills at a Glance</h2>
			<div class="grid gap-4 text-muted-foreground md:grid-cols-2">
				<div class="rounded-lg border p-4">
					Web development with SvelteKit, TypeScript, and Tailwind CSS
				</div>
				<div class="rounded-lg border p-4">
					Research organization, analysis, and academic communication
				</div>
				<div class="rounded-lg border p-4">
					Mathematical training in linear algebra, PDE, statistics, and numerical analysis
				</div>
				<div class="rounded-lg border p-4">
					LaTeX for technical writing and mathematical formatting
				</div>
			</div>
		</Card>
	</section>
</div>