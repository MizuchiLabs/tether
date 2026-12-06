<script lang="ts">
	import { page } from '$app/state';
	import { api, ApiError, type Session } from '#lib/api.js';
	import Logo from '#lib/assets/logo.svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as Empty from '#lib/components/ui/empty/index.js';
	import * as Field from '#lib/components/ui/field/index.js';
	import * as InputGroup from '#lib/components/ui/input-group/index.js';
	import * as Kbd from '#lib/components/ui/kbd/index.js';
	import { Spinner } from '#lib/components/ui/spinner/index.js';
	import { EyeIcon, EyeOffIcon } from '@lucide/svelte';

	const { mode, oidcHost }: { mode: Session['mode']; oidcHost?: string } = $props();

	let password = $state('');
	let showPassword = $state(false);
	let loading = $state(false);
	let error = $state<string | null>(null);
	const servers = [
		[150, 140],
		[420, 70],
		[1100, 120],
		[1200, 400],
		[1080, 660],
		[820, 740],
		[250, 680],
		[70, 400]
	];
	const signInUrl = $derived(
		`/api/session/oidc?next=${encodeURIComponent(page.url.pathname + page.url.search + page.url.hash)}`
	);

	async function login(e: SubmitEvent) {
		e.preventDefault();
		loading = true;
		error = null;
		try {
			await api.login(password);
			password = '';
		} catch (err) {
			if (err instanceof ApiError) {
				if (err.status === 401) error = 'Wrong password, try again.';
				else if (err.status === 429) error = 'Too many tries, wait a minute.';
				else error = err.message;
			} else {
				error = "Can't reach Tether right now.";
			}
		} finally {
			loading = false;
		}
	}
</script>

<Empty.Root class="relative isolate min-h-svh overflow-hidden">
	<svg
		viewBox="0 0 1280 800"
		preserveAspectRatio="xMidYMid slice"
		aria-hidden="true"
		class="absolute inset-0 -z-10 size-full"
	>
		<defs>
			<radialGradient id="mesh-fade" cx="50%" cy="41%" r="38%">
				<stop offset="0.45" stop-color="black" />
				<stop offset="1" stop-color="white" />
			</radialGradient>
			<mask id="mesh-mask">
				<rect width="1280" height="800" fill="url(#mesh-fade)" />
			</mask>
		</defs>
		<g mask="url(#mesh-mask)">
			{#each servers as [x, y], i (i)}
				<path
					id="mesh-{i}"
					d="M{x} {y} L640 330"
					class="fill-none stroke-primary/20"
					stroke-width="1.5"
					stroke-dasharray="3 6"
				/>
				<circle r="2.5" class="fill-primary/50 motion-reduce:hidden">
					<animateMotion dur="{7 + (i % 4)}s" begin="{i * 0.8}s" repeatCount="indefinite">
						<mpath href="#mesh-{i}" />
					</animateMotion>
				</circle>
			{/each}
		</g>
		{#each servers as [x, y], i (i)}
			<rect
				x={x - 16}
				y={y - 11}
				width="32"
				height="22"
				rx="6"
				class="fill-card stroke-border"
				stroke-width="1.2"
			/>
		{/each}
	</svg>
	<Empty.Header>
		<Empty.Media>
			<Logo class="size-12" />
		</Empty.Media>
		<Empty.Title>Sign in</Empty.Title>
		<Empty.Description>
			{#if mode === 'oidc'}
				Use your account to open Tether.
			{:else}
				Use the password from <code>TETHER_PASSWORD</code>.
			{/if}
		</Empty.Description>
	</Empty.Header>
	<Empty.Content>
		{#if mode === 'oidc'}
			<!-- A page load, the browser goes to the provider and comes back. -->
			<Button href={signInUrl} size="lg" data-sveltekit-reload autofocus>
				Continue to {oidcHost}
			</Button>
			<p class="text-xs text-muted-foreground">or press <Kbd.Root>Enter</Kbd.Root></p>
		{:else}
			<form onsubmit={login} class="w-full">
				<!-- Password managers file a login under its username. -->
				<input type="text" autocomplete="username" value="tether" hidden readonly />
				<Field.FieldGroup>
					<Field.Field data-invalid={!!error || undefined}>
						<Field.FieldLabel for="password">Password</Field.FieldLabel>
						<InputGroup.Root>
							<InputGroup.Input
								id="password"
								type={showPassword ? 'text' : 'password'}
								autocomplete="current-password"
								autofocus
								required
								bind:value={password}
								aria-invalid={!!error || undefined}
							/>
							<InputGroup.Addon align="inline-end">
								<InputGroup.Button
									size="icon-xs"
									aria-label={showPassword ? 'Hide password' : 'Show password'}
									title={showPassword ? 'Hide password' : 'Show password'}
									onclick={() => (showPassword = !showPassword)}
								>
									{#if showPassword}
										<EyeOffIcon />
									{:else}
										<EyeIcon />
									{/if}
								</InputGroup.Button>
							</InputGroup.Addon>
						</InputGroup.Root>
						{#if error}
							<Field.FieldError>{error}</Field.FieldError>
						{/if}
					</Field.Field>

					<Button type="submit" size="lg" disabled={loading || !password}>
						{#if loading}
							<Spinner data-icon="inline-start" />
							Signing in...
						{:else}
							Sign in
						{/if}
					</Button>
				</Field.FieldGroup>
			</form>
		{/if}
	</Empty.Content>
</Empty.Root>
