<script lang="ts">
	import { ChevronDown } from '@lucide/svelte';

	// Native selects open a list drawn by the system (GTK on Linux), which ignores the app theme.
	let { value = $bindable(), options }: { value: string; options: string[] } = $props();

	let open = $state(false);
	let active = $state(0);
	let place = $state({ left: 0, top: 0, width: 0, up: false });
	let button: HTMLButtonElement;
	let list = $state<HTMLElement>();

	function show() {
		const r = button.getBoundingClientRect();
		const up = r.bottom + 240 > window.innerHeight && r.top > window.innerHeight - r.bottom;
		place = { left: r.left, top: up ? r.top - 4 : r.bottom + 4, width: r.width, up };
		active = Math.max(0, options.indexOf(value));
		open = true;
	}

	function pick(option: string) {
		value = option;
		open = false;
		button.focus();
	}

	function onkeydown(e: KeyboardEvent) {
		if (!open) {
			if (['ArrowDown', 'ArrowUp', 'Enter', ' '].includes(e.key)) show();
			else return;
		} else if (e.key === 'ArrowDown') active = Math.min(options.length - 1, active + 1);
		else if (e.key === 'ArrowUp') active = Math.max(0, active - 1);
		else if (e.key === 'Home') active = 0;
		else if (e.key === 'End') active = options.length - 1;
		else if (e.key === 'Enter' || e.key === ' ') {
			if (options[active] !== undefined) pick(options[active]);
		} else if (e.key === 'Escape') open = false;
		else if (e.key === 'Tab') return void (open = false);
		else return;
		e.preventDefault();
		// Escape closes only the list, not the dialog around it.
		e.stopPropagation();
	}

	// A transformed ancestor, like a dialog still animating in, would shift a fixed list.
	function portal(node: HTMLElement) {
		document.body.appendChild(node);
		return { destroy: () => node.remove() };
	}

	$effect(() => {
		if (open) list?.children[active]?.scrollIntoView({ block: 'nearest' });
	});
</script>

<button
	bind:this={button}
	type="button"
	class="input select"
	aria-haspopup="listbox"
	aria-expanded={open}
	onclick={() => (open ? (open = false) : show())}
	{onkeydown}
>
	<span class="ellipsis">{value}</span>
	<ChevronDown size={16} strokeWidth={1.5} />
</button>

{#if open}
	<div use:portal>
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div class="layer" onpointerdown={() => (open = false)}></div>
	<div
		bind:this={list}
		class="list"
		role="listbox"
		style:left="{place.left}px"
		style:top="{place.top}px"
		style:width="{place.width}px"
		style:transform={place.up ? 'translateY(-100%)' : null}
	>
		{#each options as option, i (option)}
			<div
				role="option"
				tabindex="-1"
				aria-selected={option === value}
				class:active={i === active}
				class:chosen={option === value}
				onpointerenter={() => (active = i)}
				onpointerdown={(e) => e.preventDefault()}
				onclick={() => pick(option)}
				onkeydown={() => {}}
			>
				<span class="ellipsis">{option}</span>
			</div>
		{/each}
	</div>
	</div>
{/if}

<style>
	.select {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 8px;
		padding-right: 8px;
		color: inherit;
		text-align: left;
		cursor: pointer;
	}

	.select :global(svg) {
		flex: none;
		color: var(--text-3);
	}

	.layer {
		position: fixed;
		inset: 0;
		z-index: 40;
	}

	.list {
		position: fixed;
		z-index: 41;
		max-height: 240px;
		overflow-y: auto;
		padding: 4px;
		border: 1px solid var(--line-strong);
		border-radius: 10px;
		background: var(--raised);
		box-shadow: 0 8px 24px rgb(0 0 0 / 0.24);
	}

	[role='option'] {
		display: flex;
		align-items: center;
		height: 28px;
		padding: 0 8px;
		border-radius: 6px;
		cursor: pointer;
	}

	.active {
		background: var(--hover);
	}

	.chosen {
		color: var(--accent-ink);
	}
</style>
