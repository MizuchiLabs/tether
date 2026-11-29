<script lang="ts" module>
	import { createHighlighter } from 'shiki';

	// Shared across mounts, the card remounts on every env switch.
	const highlighter = createHighlighter({
		themes: ['catppuccin-latte', 'catppuccin-macchiato'],
		langs: ['json', 'yaml', 'toml']
	});
</script>

<script lang="ts">
	import type { Sections, TraefikConfig } from '#lib/api.js';
	import { Badge } from '#lib/components/ui/badge/index.js';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as DropdownMenu from '#lib/components/ui/dropdown-menu/index.js';
	import * as Empty from '#lib/components/ui/empty/index.js';
	import * as InputGroup from '#lib/components/ui/input-group/index.js';
	import * as ScrollArea from '#lib/components/ui/scroll-area/index.js';
	import * as Tabs from '#lib/components/ui/tabs/index.js';
	import { UseClipboard } from '#lib/hooks/use-clipboard.svelte.js';
	import { env, lang } from '#lib/store.svelte.js';
	import {
		CheckIcon,
		CopyIcon,
		DownloadIcon,
		FileBracesIcon,
		FunnelIcon,
		GlobeIcon,
		Layers2Icon,
		LockIcon,
		RouteIcon,
		SearchIcon,
		SearchXIcon,
		ServerIcon,
		WorkflowIcon,
		XIcon
	} from '@lucide/svelte';
	import { load as fromTOML, dump as toTOML } from 'js-toml';
	import { stringifyTokenStyle, type ThemedToken } from 'shiki';
	import { toast } from 'svelte-sonner';
	import YAML from 'yaml';

	let {
		config,
		sources,
		source = $bindable()
	}: { config: TraefikConfig; sources: Record<string, string[]>; source: string } = $props();

	const FILTERS = [
		{ value: 'all', label: 'All', noun: 'entries', icon: GlobeIcon },
		{ value: 'routers', label: 'Routers', noun: 'routers', icon: RouteIcon },
		{ value: 'services', label: 'Services', noun: 'services', icon: WorkflowIcon },
		{ value: 'middlewares', label: 'Middlewares', noun: 'middlewares', icon: Layers2Icon },
		{ value: 'tls', label: 'TLS', noun: 'TLS settings', icon: LockIcon }
	];

	const FORMATS = [
		{ value: 'yaml', label: 'YAML', mime: 'application/yaml' },
		{ value: 'json', label: 'JSON', mime: 'application/json' },
		{ value: 'toml', label: 'TOML', mime: 'application/toml' }
	] as const;

	let search = $state('');
	let filter = $state('all');
	let shiki = $state.raw<Awaited<typeof highlighter> | null>(null);
	highlighter.then((h) => (shiki = h));

	const clipboard = new UseClipboard({ delay: 1500 });

	const activeFilter = $derived(FILTERS.find((f) => f.value === filter) ?? FILTERS[0]);
	const format = $derived(FORMATS.find((f) => f.value === lang.current) ?? FORMATS[0]);
	const hasConfig = $derived(Object.keys(config ?? {}).length > 0);
	const sourceCounts = $derived(
		[...Map.groupBy(Object.values(sources).flat(), (s) => s)]
			.map(([name, hits]) => ({ name, count: hits.length }))
			.sort((a, b) => a.name.localeCompare(b.name))
	);
	const filtered = $derived(filterConfig(bySource(config ?? {}, source), filter, search));
	const fileName = $derived(`${source === 'all' ? env.current : source}.${format.value}`);
	const hasMatches = $derived(Object.keys(filtered).length > 0);

	const formatted = $derived.by(() => {
		try {
			switch (format.value) {
				case 'json':
					return JSON.stringify(filtered, null, 2);
				case 'toml':
					return toTOML(filtered);
				default:
					return YAML.stringify(filtered, { indent: 2, lineWidth: 0, collectionStyle: 'block' });
			}
		} catch {
			return null;
		}
	});

	const lines = $derived.by(() => {
		if (!formatted) return [];
		const tokens: ThemedToken[][] = shiki
			? shiki.codeToTokens(formatted, {
					lang: format.value,
					themes: { light: 'catppuccin-latte', dark: 'catppuccin-macchiato' }
				}).tokens
			: formatted.split('\n').map((content) => [{ content, offset: 0 }]);
		const owners = source === 'all' ? entrySources(formatted, format.value) : [];
		return tokens.map((line, i) => ({ tokens: line, sources: owners[i] ?? [] }));
	});

	// Keeps the named entries that came from the source, like http.routers.<name>.
	function bySource(config: TraefikConfig, source: string): TraefikConfig {
		if (source === 'all') return config;
		const result: Record<string, Sections> = {};
		for (const [proto, sections] of Object.entries(config)) {
			for (const [section, entries] of Object.entries(sections as Sections)) {
				const kept = Object.entries(entries ?? {}).filter(([name]) =>
					sources[`${proto}.${section}/${name}`]?.includes(source)
				);
				if (kept.length === 0) continue;
				result[proto] ??= {};
				result[proto][section] = Object.fromEntries(kept);
			}
		}
		return result;
	}

	// The sources of the entry each line opens, if it opens one.
	function entrySources(text: string, format: string) {
		const path: string[] = [];
		let prev = '';
		return text.split('\n').map((line) => {
			let key;
			try {
				key = format === 'toml' ? tomlEntry(line) : nestedEntry(line, format, path);
			} catch {
				return undefined;
			}
			if (!key || key === prev) return undefined;
			prev = key;
			return sources[key];
		});
	}

	// YAML and JSON indent two spaces per level, JSON one level deeper for its outer braces.
	function nestedEntry(line: string, format: string, path: string[]) {
		const depth = line.search(/\S/) / 2 - (format === 'json' ? 1 : 0);
		if (!Number.isInteger(depth) || depth < 0 || depth > 2) return;
		path[depth] =
			format === 'json'
				? JSON.parse(/^\s*("(?:[^"\\]|\\.)*"):/.exec(line)?.[1] ?? '')
				: Object.keys(YAML.parse(line))[0];
		path.length = depth + 1;
		if (depth === 2) return `${path[0]}.${path[1]}/${path[2]}`;
	}

	// TOML opens entries with table headers like [http.routers.web] or [http.routers.web.tls].
	function tomlEntry(line: string) {
		if (!line.startsWith('[')) return;
		let node = fromTOML(line);
		const keys = [0, 1, 2].map(() => {
			const key = Object.keys(node)[0];
			node = node[key] as Record<string, unknown>;
			return key;
		});
		return `${keys[0]}.${keys[1]}/${keys[2]}`;
	}

	// Keeps entries whose name or content contains the query, so hosts and server URLs match too.
	function filterConfig(config: TraefikConfig, filter: string, query: string) {
		const q = query.trim().toLowerCase();
		const matches = (value: unknown) => !q || JSON.stringify(value).toLowerCase().includes(q);

		const result: TraefikConfig = {};
		if (filter !== 'tls') {
			for (const proto of ['http', 'tcp', 'udp'] as const) {
				const kept: Sections = {};
				for (const [section, entries] of Object.entries(config[proto] ?? {})) {
					if (filter !== 'all' && section !== filter) continue;
					const hits = Object.entries(entries ?? {}).filter(matches);
					if (hits.length > 0) kept[section] = Object.fromEntries(hits);
				}
				if (Object.keys(kept).length > 0) result[proto] = kept;
			}
		}
		if (config.tls && (filter === 'all' || filter === 'tls') && matches(config.tls)) {
			result.tls = config.tls;
		}
		return result;
	}

	function resetFilters() {
		search = '';
		filter = 'all';
		source = 'all';
	}

	async function copy() {
		if (!formatted) return;
		if ((await clipboard.copy(formatted)) === 'failure') {
			toast.error("Couldn't copy to the clipboard", {
				description: 'Browsers only allow it on HTTPS or localhost.'
			});
		}
	}

	function download() {
		if (!formatted) return;
		const url = URL.createObjectURL(new Blob([formatted], { type: format.mime }));
		const a = document.createElement('a');
		a.href = url;
		a.download = fileName;
		document.body.appendChild(a);
		a.click();
		document.body.removeChild(a);
		URL.revokeObjectURL(url);
	}
</script>

{#if !hasConfig}
	<Empty.Root class="border">
		<Empty.Header>
			<Empty.Media variant="icon">
				<FileBracesIcon />
			</Empty.Media>
			<Empty.Title>No routes yet</Empty.Title>
			<Empty.Description>Nothing in this environment for Traefik to load.</Empty.Description>
		</Empty.Header>
	</Empty.Root>
{:else}
	<div class="flex items-center gap-2">
		<InputGroup.Root>
			<InputGroup.Input
				bind:value={search}
				placeholder="Search by name, host or URL"
				aria-label="Search configuration"
			/>
			<InputGroup.Addon>
				<SearchIcon />
			</InputGroup.Addon>
			{#if search}
				<InputGroup.Addon align="inline-end">
					<InputGroup.Button
						size="icon-xs"
						aria-label="Clear search"
						title="Clear search"
						onclick={() => (search = '')}
					>
						<XIcon />
					</InputGroup.Button>
				</InputGroup.Addon>
			{/if}
		</InputGroup.Root>

		<DropdownMenu.Root>
			<DropdownMenu.Trigger>
				{#snippet child({ props })}
					<Button {...props} variant="outline" title="Filter by source">
						<ServerIcon data-icon="inline-start" />
						{source === 'all' ? 'All sources' : source}
					</Button>
				{/snippet}
			</DropdownMenu.Trigger>
			<DropdownMenu.Content align="end">
				<DropdownMenu.Group>
					<DropdownMenu.RadioGroup bind:value={source}>
						<DropdownMenu.RadioItem value="all">All sources</DropdownMenu.RadioItem>
						<DropdownMenu.Separator />
						{#each sourceCounts as s (s.name)}
							<DropdownMenu.RadioItem value={s.name}>
								{s.name}
								<DropdownMenu.Shortcut>{s.count}</DropdownMenu.Shortcut>
							</DropdownMenu.RadioItem>
						{/each}
					</DropdownMenu.RadioGroup>
				</DropdownMenu.Group>
			</DropdownMenu.Content>
		</DropdownMenu.Root>

		<DropdownMenu.Root>
			<DropdownMenu.Trigger>
				{#snippet child({ props })}
					<Button {...props} variant="outline" title="Filter by type">
						<FunnelIcon data-icon="inline-start" />
						{activeFilter.label}
					</Button>
				{/snippet}
			</DropdownMenu.Trigger>
			<DropdownMenu.Content align="end">
				<DropdownMenu.Group>
					<DropdownMenu.RadioGroup bind:value={filter}>
						{#each FILTERS as f (f.value)}
							<DropdownMenu.RadioItem value={f.value}>
								<f.icon data-icon="inline-start" />
								{f.label}
							</DropdownMenu.RadioItem>
						{/each}
					</DropdownMenu.RadioGroup>
				</DropdownMenu.Group>
			</DropdownMenu.Content>
		</DropdownMenu.Root>
	</div>

	<div class="flex flex-col overflow-hidden rounded-xl border bg-card">
		<div class="flex items-center justify-between gap-2 border-b py-1.5 pr-2 pl-1.5">
			<Tabs.Root value={format.value} onValueChange={(v) => (lang.current = v)}>
				<Tabs.List>
					{#each FORMATS as f (f.value)}
						<Tabs.Trigger value={f.value} class="px-2.5 text-xs">{f.label}</Tabs.Trigger>
					{/each}
				</Tabs.List>
			</Tabs.Root>

			<div class="flex items-center gap-1">
				<Button
					variant="ghost"
					size="icon-sm"
					aria-label="Copy"
					title="Copy"
					disabled={!hasMatches || !formatted}
					onclick={copy}
				>
					{#if clipboard.copied}
						<CheckIcon />
					{:else}
						<CopyIcon />
					{/if}
				</Button>
				<Button
					variant="ghost"
					size="icon-sm"
					aria-label="Download {fileName}"
					title="Download {fileName}"
					disabled={!hasMatches || !formatted}
					onclick={download}
				>
					<DownloadIcon />
				</Button>
			</div>
		</div>

		{#if !hasMatches}
			<Empty.Root>
				<Empty.Header>
					<Empty.Media variant="icon">
						<SearchXIcon />
					</Empty.Media>
					<Empty.Title>No matches</Empty.Title>
					<Empty.Description>
						{#if search.trim()}
							Nothing {filter === 'all' ? '' : `in ${activeFilter.noun} `}matches "{search.trim()}".
						{:else}
							There are no {activeFilter.noun}
							{source === 'all' ? 'in this environment' : `from ${source}`}.
						{/if}
					</Empty.Description>
				</Empty.Header>
				<Empty.Content>
					<Button variant="outline" size="sm" onclick={resetFilters}>Clear filters</Button>
				</Empty.Content>
			</Empty.Root>
		{:else if formatted === null}
			<Empty.Root>
				<Empty.Header>
					<Empty.Media variant="icon">
						<FileBracesIcon />
					</Empty.Media>
					<Empty.Title>Can't show this as {format.label}</Empty.Title>
					<Empty.Description>Some values don't map to {format.label}.</Empty.Description>
				</Empty.Header>
				<Empty.Content>
					<Button variant="outline" size="sm" onclick={() => (lang.current = 'yaml')}>
						Show YAML
					</Button>
				</Empty.Content>
			</Empty.Root>
		{:else}
			<ScrollArea.Root orientation="horizontal">
				<div class="code w-max min-w-full px-4 py-3 font-mono text-sm leading-relaxed">
					{#each lines as line}
						<div class="flex min-h-lh items-center justify-between gap-4">
							<span class="shiki whitespace-pre"
								>{#each line.tokens as token}<span
										style={stringifyTokenStyle(token.htmlStyle ?? {})}>{token.content}</span
									>{/each}</span
							>
							{#if line.sources.length > 0}
								<span class="flex gap-1 select-none">
									{#each line.sources as s (s)}
										<button title="Show only config from {s}" onclick={() => (source = s)}>
											<Badge variant="outline" class="font-sans hover:bg-muted">{s}</Badge>
										</button>
									{/each}
								</span>
							{/if}
						</div>
					{/each}
				</div>
			</ScrollArea.Root>
		{/if}
	</div>
{/if}

<style>
	:global(.dark) .shiki span {
		color: var(--shiki-dark) !important;
		font-style: var(--shiki-dark-font-style) !important;
		font-weight: var(--shiki-dark-font-weight) !important;
		text-decoration: var(--shiki-dark-text-decoration) !important;
	}
</style>
