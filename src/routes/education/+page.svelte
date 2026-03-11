<script lang="ts">
	import Card from '$lib/components/ui/Card.svelte';
</script>

<svelte:head>
	<title>Education | Academic Profile</title>
	<meta
		name="description"
		content="View my academic background, coursework, and areas of study."
	/>
</svelte:head>

<div class="space-y-8">
	<section class="space-y-4">
		<h1 class="text-4xl font-bold tracking-tight">Education</h1>
		<p class="max-w-3xl text-lg text-muted-foreground">
			My academic background combines technical training, interdisciplinary study, and research
			interests that connect digital methods with quantitative analysis.
		</p>
	</section>

	<section class="space-y-6">
		<Card>
			<h2 class="mb-2 text-2xl font-semibold">Current Graduate Study</h2>
			<p class="mb-4 text-muted-foreground">
				I am currently pursuing graduate-level study focused on digital approaches to
				language, culture, history, and academic research. My work emphasizes the use of
				computational tools to organize, analyze, and present complex material in clear and
				accessible ways.
			</p>
			<div class="space-y-2 text-sm text-muted-foreground">
				<p>
					<span class="font-medium text-foreground">Focus:</span> Digital studies, research
					design, data interpretation, and public-facing presentation
				</p>
				<p>
					<span class="font-medium text-foreground">Strengths:</span> Interdisciplinary
					thinking, structured analysis, and project-based learning
				</p>
			</div>
		</Card>

		<Card>
			<h2 class="mb-2 text-2xl font-semibold">Previous Academic Training</h2>
			<p class="mb-4 text-muted-foreground">
				My previous academic experience provided a strong foundation in quantitative and
				technical work. Through that training, I developed skills in logical reasoning,
				problem-solving, and analytical thinking that continue to shape my current academic
				approach.
			</p>
			<div class="space-y-2 text-sm text-muted-foreground">
				<p>
					<span class="font-medium text-foreground">Background:</span> Quantitative and
					technical coursework
				</p>
				<p>
					<span class="font-medium text-foreground">Development:</span> Built experience in
					analysis, interpretation, and methodical project work
				</p>
			</div>
		</Card>

		<Card>
			<h2 class="mb-3 text-2xl font-semibold">Relevant Coursework and Areas of Interest</h2>
			<ul class="grid gap-3 text-muted-foreground md:grid-cols-2">
				<li class="rounded-lg border p-4">Digital humanities and digital research methods</li>
				<li class="rounded-lg border p-4">Data analysis and interpretation</li>
				<li class="rounded-lg border p-4">Web-based presentation and interface design</li>
				<li class="rounded-lg border p-4">Structured information and knowledge organization</li>
				<li class="rounded-lg border p-4">Academic communication and project development</li>
				<li class="rounded-lg border p-4">Interdisciplinary research practice</li>
				<li class="rounded-lg border p-4">Linear Algebra I and II</li>
				<li class="rounded-lg border p-4">PDE I and II</li>
				<li class="rounded-lg border p-4">Statistics</li>
				<li class="rounded-lg border p-4">Numerical Analysis</li>
				<li class="rounded-lg border p-4">Ito Calculus</li>
				<li class="rounded-lg border p-4">Quantitative problem-solving and mathematical reasoning</li>
			</ul>
		</Card>
	</section>
</div>