<script lang="ts">
	import Card from '$lib/components/ui/Card.svelte';
</script>

<svelte:head>
	<title>About | Academic Profile</title>
	<meta
		name="description"
		content="Learn more about my academic background, research interests, and goals."
	/>
</svelte:head>

<div class="space-y-8">
	<section class="space-y-4">
		<h1 class="text-4xl font-bold tracking-tight">About Me</h1>
		<p class="max-w-3xl text-lg text-muted-foreground">
			I am a graduate student with a strong interest in the relationship between technology,
			culture, and data. My academic work focuses on how digital tools can be used to study,
			organize, and present knowledge in meaningful ways.
		</p>
	</section>

	<section class="grid gap-6 md:grid-cols-2">
		<Card>
			<h2 class="mb-3 text-2xl font-semibold">Academic Interests</h2>
			<p class="text-muted-foreground">
				My interests include digital humanities, data analysis, structured information,
				interface design, and the use of computational methods in academic research. I enjoy
				building projects that combine clear organization, visual presentation, and practical
				technical skills.
			</p>
		</Card>

		<Card>
			<h2 class="mb-3 text-2xl font-semibold">Current Focus</h2>
			<p class="text-muted-foreground">
				I am currently developing projects that strengthen my skills in web development,
				research communication, and digital project design. Through this work, I hope to
				create academic websites and research outputs that are both informative and easy to
				use.
			</p>
		</Card>
	</section>

	<section>
		<Card>
			<h2 class="mb-4 text-2xl font-semibold">Goals</h2>
			<div class="space-y-4 text-muted-foreground">
				<p>
					My goal is to continue building a profile that connects research, technology, and
					professional development. I want to improve not only my technical ability, but
					also my ability to present complex ideas clearly to different audiences.
				</p>
				<p>
					In the future, I hope to apply these skills in academic, analytical, or
					industry-based settings where careful thinking, communication, and technical
					problem-solving are all important.
				</p>
			</div>
		</Card>
	</section>
</div>