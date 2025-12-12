<script setup>
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <div
        class="flex min-h-screen flex-col items-center bg-pink-50 pt-6 sm:justify-center sm:pt-0"
    >
        <!-- Optional Header or Logo Removed -->

        <div
            class="mt-6 w-full overflow-hidden bg-pink-100 px-6 py-4 shadow-md sm:max-w-md sm:rounded-lg"
        >
            <slot />
        </div>
    </div>
</template>

