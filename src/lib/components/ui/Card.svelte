<script lang="ts">
	interface Props {
		class?: string;
		children?: import('svelte').Snippet;
	}

	let { class: className = '', children }: Props = $props();
</script>

<div class={`rounded-xl border bg-card p-6 shadow-sm ${className}`}>
	{@render children?.()}
</div>