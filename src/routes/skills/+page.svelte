<script lang="ts">
	import Card from '$lib/components/ui/Card.svelte';
</script>

<svelte:head>
	<title>Skills | Academic Profile</title>
	<meta
		name="description"
		content="Explore my technical, research, and communication skills."
	/>
</svelte:head>

<div class="space-y-8">
	<section class="space-y-4">
		<h1 class="text-4xl font-bold tracking-tight">Skills</h1>
		<p class="max-w-3xl text-lg text-muted-foreground">
			My skill set combines technical tools, research methods, mathematical training, and
			communication abilities that support academic and project-based work.
		</p>
	</section>

	<section class="grid gap-6 md:grid-cols-2">
		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Technical Skills</h2>
			<ul class="space-y-3 text-muted-foreground">
				<li>SvelteKit, Svelte, TypeScript, HTML, and CSS for building structured web projects</li>
				<li>Tailwind CSS for clean and responsive interface design</li>
				<li>Basic experience with component-based design and reusable UI development</li>
				<li>Digital tools for organizing and presenting information clearly online</li>
				<li>LaTeX for technical writing, mathematical notation, and clear document formatting</li>
			</ul>
		</Card>

		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Research Skills</h2>
			<ul class="space-y-3 text-muted-foreground">
				<li>Academic reading, source comparison, and synthesis of complex material</li>
				<li>Structured analysis of texts, data, and research questions</li>
				<li>Project planning, revision, and step-by-step development</li>
				<li>Interdisciplinary thinking across technical and humanistic contexts</li>
			</ul>
		</Card>

		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Mathematical Skills</h2>
			<ul class="space-y-3 text-muted-foreground">
				<li>Training in Linear Algebra I and II</li>
				<li>Coursework in PDE I and II</li>
				<li>Background in statistics and numerical analysis</li>
				<li>Familiarity with Ito calculus and quantitative reasoning</li>
			</ul>
		</Card>

		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Communication Skills</h2>
			<ul class="space-y-3 text-muted-foreground">
				<li>Clear written presentation for academic and professional audiences</li>
				<li>Ability to organize information into readable and logical formats</li>
				<li>Experience adapting tone and structure for different purposes</li>
				<li>Strong focus on clarity, accuracy, and audience awareness</li>
			</ul>
		</Card>
	</section>
</div>