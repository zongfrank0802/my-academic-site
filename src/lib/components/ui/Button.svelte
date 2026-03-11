<script lang="ts">
	type Variant = 'default' | 'outline';

	interface Props {
		variant?: Variant;
		type?: 'button' | 'submit' | 'reset';
		disabled?: boolean;
		class?: string;
		onclick?: (event: MouseEvent) => void;
		children?: import('svelte').Snippet;
	}

	let {
		variant = 'default',
		type = 'button',
		disabled = false,
		class: className = '',
		onclick,
		children
	}: Props = $props();

	const baseClass =
		'inline-flex items-center justify-center rounded-md px-4 py-2 text-sm font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none disabled:opacity-50';

	const variantClass = {
		default: 'bg-foreground text-background hover:opacity-90',
		outline: 'border border-border bg-background hover:bg-muted'
	};
</script>

<button
	{type}
	{disabled}
	class={`${baseClass} ${variantClass[variant]} ${className}`}
	{onclick}
>
	{@render children?.()}
</button>