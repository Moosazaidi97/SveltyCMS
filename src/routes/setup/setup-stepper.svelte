<!--
@file src/routes/setup/SetupStepper.svelte
@description Stepper component for the setup wizard.
Shows horizontal stepper on mobile, vertical stepper on desktop with legend.
-->
<script lang="ts">
    import VersionCheck from '@src/components/version-check.svelte';

    const { steps, currentStep, stepCompleted, stepClickable, legendItems, onselectStep = () => {} } = $props();

    function handleStepClick(stepIndex: number) {
        if (stepClickable[stepIndex] || stepIndex === currentStep) {
            onselectStep(stepIndex);
        }
    }

    // Hover handler for prefetching - parent can handle this if needed
    function handleStepHover(_stepIndex: number) {
        // Intentionally empty - reserved for future hover prefetch optimization
    }
</script>

<div class="setup-stepper w-full shrink-0 lg:w-80 xl:w-96">
    <!-- FIXED: Softened dark mode border from white to gray-700 and balanced the background tint -->
    <div class="flex flex-col rounded-xl border border-surface-200 bg-white shadow-xl dark:border-gray-700 dark:bg-gray-800">
        <!-- Mobile: Horizontal step indicator -->
        

        <!-- Desktop: Vertical step indicator -->
        <div class="hidden p-6 lg:block">
            {#each steps as step, i (i)}
                <div class="relative last:pb-0">
                    <button
                        class="flex w-full items-start gap-4 rounded-lg p-4 transition-all {stepClickable[i] || i === currentStep
                            ? 'hover:bg-slate-50 dark:hover:bg-slate-700/50'
                            : 'cursor-not-allowed opacity-50'}"
                        disabled={!(stepClickable[i] || i === currentStep)}
                        onmouseenter={() => handleStepHover(i)}
                        onfocus={() => handleStepHover(i)}
                        onclick={() => handleStepClick(i)}
                        onkeydown={(e) => {
                            if (e.key === 'Enter' || e.key === ' ') {
                                e.preventDefault();
                                handleStepClick(i);
                            }
                        }}
                        tabindex={stepClickable[i] || i === currentStep ? 0 : -1}
                    >
                        <!-- FIXED: Swapped ring-white to ring-white dark:ring-gray-800 to avoid visual glow defects -->
                        <div
                            class="relative z-10 flex h-6 w-6 shrink-0 items-center justify-center rounded-full text-sm font-semibold ring-2 ring-white dark:ring-gray-800 transition-all {stepCompleted[i]
                                ? 'setup-step-complete text-white'
                                : i === currentStep
                                    ? 'bg-error-500 text-white shadow-xl'
                                    : 'bg-slate-200 text-slate-600 ring-1 ring-slate-300 dark:bg-slate-700 dark:text-slate-300 dark:ring-slate-600'}"
                        >
                            <span class="text-[0.65rem]"> {stepCompleted[i] ? '✓' : i === currentStep ? '●' : '•'} </span>
                        </div>
                        <div class="text-left">
                            <div
                                class="text-base font-medium {i < currentStep
                                    ? 'text-slate-800 dark:text-slate-200'
                                    : i === currentStep
                                        ? 'text-slate-900 dark:text-white'
                                        : 'text-slate-400 dark:text-slate-600'}"
                            >
                                {step.label}
                            </div>
                            <div
                                class="mt-1 text-sm {i < currentStep
                                    ? 'text-slate-500 dark:text-slate-400'
                                    : i === currentStep
                                        ? 'text-slate-600 dark:text-slate-300'
                                        : 'text-slate-400 dark:text-slate-600'}"
                            >
                                {step.shortDesc}
                            </div>
                        </div>
                    </button>
                    {#if i !== steps.length - 1}
                        <!-- FIXED: Added dark:border-slate-700 for the dashed vertical timeline step separator -->
                        <div
                            class="absolute left-[1.65rem] top-14 h-[calc(100%-3.5rem)] w-[2px] {stepCompleted[i]
                                ? 'setup-step-complete'
                                : 'border-l-2 border-dashed border-slate-200 dark:border-slate-700'}"
                        ></div>
                    {/if}
                </div>
            {/each}
            
            <!-- Setup Steps Legend -->
            <!-- FIXED: Added dark:border-gray-700 to match card structure consistency -->
            <div class="mt-6 flex items-end gap-6 border-t border-slate-100 dark:border-gray-700 pt-6">
                <div class="flex-1">
                    <h4 class="mb-4 text-sm font-semibold tracking-tight text-slate-700 dark:text-slate-200">Legend</h4>
                    <ul class="space-y-2 text-xs">
                        {#each legendItems as item (item.key)}
                            <li class="grid grid-cols-[1.4rem_auto] items-center gap-x-3">
                                <!-- FIXED: Added ring-white dark:ring-gray-800 to match the step item nodes -->
                                <div
                                    class="flex h-5 w-5 items-center justify-center rounded-full font-semibold leading-none ring-2 ring-white dark:ring-gray-800
                                    {item.key === 'completed'
                                        ? ' setup-step-complete text-white'
                                        : item.key === 'current'
                                            ? 'bg-error-500 text-white shadow-sm'
                                            : 'bg-slate-200 text-slate-600 ring-1 ring-slate-300 dark:bg-slate-700 dark:text-slate-300 dark:ring-slate-600'}"
                                >
                                    <span class="text-[0.65rem]">{item.content}</span>
                                </div>
                                <span class="text-slate-600 dark:text-slate-400">{item.label}</span>
                            </li>
                        {/each}
                    </ul>
                </div>

                <!-- Version Check  -->
                <div class="flex shrink-0 items-center"><VersionCheck /></div>
            </div>
        </div>
    </div>
</div>