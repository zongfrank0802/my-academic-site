<script lang="ts">
	import Card from '$lib/components/ui/Card.svelte';
	import Button from '$lib/components/ui/Button.svelte';

	type ProjectCategory = 'All' | 'Research' | 'Web' | 'Academic';

	type Project = {
		title: string;
		category: Exclude<ProjectCategory, 'All'>;
		description: string;
		tools: string;
		highlight: string;
	};

	const categories: ProjectCategory[] = ['All', 'Research', 'Web', 'Academic'];

	const projects: Project[] = [
		{
			title: 'Academic Profile Website',
			category: 'Web',
			description:
				'A personal academic website built with SvelteKit to present my background, interests, and project experience in a clear and organized format.',
			tools: 'SvelteKit, TypeScript, Tailwind CSS',
			highlight:
				'Focused on clean layout design, reusable components, and a structured multi-page user experience.'
		},
		{
			title: 'Digital Research Project',
			category: 'Research',
			description:
				'An academic project exploring how digital methods can support the study, organization, and presentation of research materials.',
			tools: 'Research design, digital tools, structured analysis',
			highlight:
				'Combined interpretation, organization, and presentation to make complex material easier to understand.'
		},
		{
			title: 'Course-Based Data Project',
			category: 'Academic',
			description:
				'A project developed through coursework that involved collecting information, analyzing patterns, and presenting results in a clear academic format.',
			tools: 'Data interpretation, writing, project organization',
			highlight:
				'Strengthened my ability to connect analysis with effective written and visual communication.'
		},
		{
			title: 'Interface and Content Design Exercise',
			category: 'Web',
			description:
				'A web-focused exercise that emphasized page structure, readable content, and responsive design for a polished presentation.',
			tools: 'HTML, CSS, component structure, layout planning',
			highlight:
				'Improved the balance between visual simplicity, usability, and content clarity.'
		}
	];

	let selectedCategory = $state<ProjectCategory>('All');

	const filteredProjects = $derived(
		selectedCategory === 'All'
			? projects
			: projects.filter((project) => project.category === selectedCategory)
	);
</script>

<svelte:head>
	<title>Projects | Academic Profile</title>
	<meta
		name="description"
		content="View selected academic, research, and web development projects."
	/>
</svelte:head>

<div class="space-y-8">
	<section class="space-y-4">
		<h1 class="text-4xl font-bold tracking-tight">Projects</h1>
		<p class="max-w-3xl text-lg text-muted-foreground">
			This page highlights selected projects that reflect my interests in research, digital
			methods, and structured web presentation.
		</p>
	</section>

	<section class="space-y-4">
		<h2 class="text-2xl font-semibold">Browse by Category</h2>
		<div class="flex flex-wrap gap-3">
			{#each categories as category (category)}
				<Button
					variant={selectedCategory === category ? 'default' : 'outline'}
					onclick={() => (selectedCategory = category)}
				>
					{category}
				</Button>
			{/each}
		</div>
	</section>

	<section class="grid gap-6 md:grid-cols-2">
		{#each filteredProjects as project (project.title)}
			<Card>
				<div class="space-y-3">
					<div class="flex items-start justify-between gap-4">
						<h2 class="text-2xl font-semibold">{project.title}</h2>
						<span
							class="rounded-full border px-3 py-1 text-xs font-medium text-muted-foreground"
						>
							{project.category}
						</span>
					</div>

					<p class="text-muted-foreground">{project.description}</p>

					<div class="space-y-2 text-sm">
						<p>
							<span class="font-medium text-foreground">Tools / Focus:</span>
							<span class="text-muted-foreground"> {project.tools}</span>
						</p>
						<p>
							<span class="font-medium text-foreground">Key Point:</span>
							<span class="text-muted-foreground"> {project.highlight}</span>
						</p>
					</div>
				</div>
			</Card>
		{/each}
	</section>
</div>