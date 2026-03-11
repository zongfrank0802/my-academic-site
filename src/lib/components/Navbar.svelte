<script lang="ts">
	import { page } from '$app/state';
	import { resolve } from '$app/paths';

	const navItems = [
		{ label: 'Home', href: '/' },
		{ label: 'About', href: '/about' },
		{ label: 'Education', href: '/education' },
		{ label: 'Projects', href: '/projects' },
		{ label: 'Skills', href: '/skills' }
	] as const;
</script>

<nav class="border-b bg-background/95 backdrop-blur supports-backdrop-filter:bg-background/60">
	<div class="container mx-auto flex h-16 items-center justify-between px-4">
		<a href={resolve('/')} class="text-lg font-semibold tracking-tight">
			Jiahao Zong
		</a>

		<div class="flex items-center gap-1 sm:gap-2">
			{#each navItems as item (item.href)}
				<a
					href={resolve(item.href)}
					class={`rounded-md px-3 py-2 text-sm font-medium transition-colors hover:bg-muted hover:text-foreground ${
						page.url.pathname === item.href
							? 'bg-muted text-foreground'
							: 'text-muted-foreground'
					}`}
				>
					{item.label}
				</a>
			{/each}
		</div>
	</div>
</nav>