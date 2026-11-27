<script lang="ts">
	import { Dialog } from 'bits-ui';
	import XIcon from '@lucide/svelte/icons/x';

	// Belcoda's app is offline until relaunch. Every "Get started" and "Log in" link on
	// the site points at the app's signup or login page, so catch those clicks here and
	// show this notice instead of sending people to a page that doesn't work.
	let open = $state(false);

	function isAppEntryLink(anchor: HTMLAnchorElement) {
		try {
			const url = new URL(anchor.href);
			return (
				url.hostname === 'app.belcoda.com' &&
				(url.pathname.startsWith('/signup') || url.pathname.startsWith('/login'))
			);
		} catch {
			return false;
		}
	}

	function handleClick(event: MouseEvent) {
		const anchor = (event.target as Element | null)?.closest?.('a');
		if (!anchor || !isAppEntryLink(anchor)) return;
		event.preventDefault();
		open = true;
	}
</script>

<svelte:document onclickcapture={handleClick} />

<Dialog.Root bind:open>
	<Dialog.Portal>
		<Dialog.Overlay class="fixed inset-0 z-[100] bg-black/50" />
		<Dialog.Content
			class="fixed top-1/2 left-1/2 z-[101] w-[calc(100%-2rem)] max-w-md -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl focus:outline-none"
		>
			<Dialog.Title class="text-lg font-bold text-gray-900">Belcoda is currently offline</Dialog.Title>
			<Dialog.Description class="mt-3 space-y-3 text-sm/6 text-gray-600">
				<span class="block">
					Belcoda is currently offline and will be relaunched shortly. For more information,
					contact
					<a href="mailto:info@belcoda.org" class="font-semibold text-blue-700 hover:underline"
						>info@belcoda.org</a
					>.
				</span>
				<span class="block">
					If you are a previous Belcoda user, contact
					<a href="mailto:data@belcoda.org" class="font-semibold text-blue-700 hover:underline"
						>data@belcoda.org</a
					>
					with questions about user data.
				</span>
			</Dialog.Description>
			<div class="mt-6 flex justify-end">
				<Dialog.Close
					class="rounded-md bg-blue-900 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
				>
					Close
				</Dialog.Close>
			</div>
			<Dialog.Close
				class="absolute top-4 right-4 rounded-xs text-gray-500 opacity-70 hover:opacity-100 focus-visible:outline-2 focus-visible:outline-blue-600"
			>
				<XIcon class="size-4" />
				<span class="sr-only">Close</span>
			</Dialog.Close>
		</Dialog.Content>
	</Dialog.Portal>
</Dialog.Root>
