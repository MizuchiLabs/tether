<script lang="ts">
	import { page } from '$app/state';
	import { api, ApiError, type Session } from '#lib/api.js';
	import Logo from '#lib/assets/logo.svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as Empty from '#lib/components/ui/empty/index.js';
	import * as Field from '#lib/components/ui/field/index.js';
	import * as InputGroup from '#lib/components/ui/input-group/index.js';
	import { Spinner } from '#lib/components/ui/spinner/index.js';
	import { EyeIcon, EyeOffIcon } from '@lucide/svelte';

	const { mode, oidcHost }: { mode: Session['mode']; oidcHost?: string } = $props();

	let password = $state('');
	let showPassword = $state(false);
	let loading = $state(false);
	let error = $state<string | null>(null);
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

<Empty.Root class="min-h-svh">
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
			<Button href={signInUrl} data-sveltekit-reload autofocus>Continue to {oidcHost}</Button>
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

					<Button type="submit" disabled={loading || !password}>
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
