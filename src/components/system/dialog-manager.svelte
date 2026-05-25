<!-- @file src/components/system/dialog-manager.svelte @description DialogManager for handling modals features: [modal lifecycle management, backdrop/escape close support, fullscreen mode support] -->

<script lang="ts">
	import { modalState } from '@utils/modal.svelte';

	const dialogTitleId = 'system-dialog-title';

	function onClose() {
		modalState.close();
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape' && modalState.isOpen) {
			onClose();
		}
	}

	const isFullscreen = $derived(modalState.active?.props?.size === 'fullscreen');
</script>

<svelte:window onkeydown={handleKeydown} />

{#if modalState.isOpen}
    <div
        class="fixed inset-0 z-50"
        role="dialog"
        aria-modal="true"
        aria-labelledby={modalState.active?.props?.title ? dialogTitleId : undefined}
    >
        <!-- Backdrop Button -->
        <button
            type="button"
            class="fixed inset-0 z-50 bg-surface-900/40 backdrop-blur-sm transition-opacity"
            aria-label="Close dialog"
            onclick={onClose}
        ></button>

        <!-- Centering Wrapper Container -->
        <div class="fixed inset-0 z-50 flex items-center justify-center pointer-events-none {isFullscreen ? 'p-0' : 'p-4'}">
            <section
                class="card pointer-events-auto w-full border border-surface-300 bg-white shadow-xl dark:border-surface-700 dark:bg-surface-800
                {isFullscreen ? 'flex h-full flex-col rounded-none border-0' : 'space-y-4 p-4'}
                {modalState.active?.props?.modalClasses ?? 'max-w-lg'}"
            >
                {#if modalState.active}
                    <!-- Header Region -->
                    {#if modalState.active.props?.title}
                        <div class="flex items-center justify-between {isFullscreen ? 'border-b border-surface-200 p-4 dark:border-surface-700' : ''}">
                            <h2 id={dialogTitleId} class="h3 font-bold text-slate-900 dark:text-surface-50">
                                {modalState.active.props.title}
                            </h2>
                            <button 
                                type="button" 
                                class="btn-icon btn-sm preset-tonal hover:variant-filled text-slate-600 dark:text-surface-300" 
                                aria-label="Close dialog" 
                                onclick={onClose}
                            >
                                <iconify-icon icon="mingcute:close-fill"></iconify-icon>
                            </button>
                        </div>
                    {/if}

                    <!-- Dynamic Component Mounting Body -->
                    {#if modalState.active.component}
                        {@const ActiveComponent = modalState.active.component}
                        <div class="modal-body {isFullscreen ? 'flex flex-1 flex-col overflow-y-auto' : ''}">
                            <ActiveComponent {...modalState.active.props || {}} close={modalState.close.bind(modalState)} />
                        </div>
                    {/if}
                {/if}
            </section>
        </div>
    </div>
{/if}