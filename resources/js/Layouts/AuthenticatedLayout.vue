<script setup>
import Sidebar from '@/Components/Sidebar.vue';
</script>

<template>
    <!-- Sidebar + Page Content -->
    <div class="flex min-h-screen bg-gray-100">
        <Sidebar />

        <div class="flex-1">
            <!-- Page Heading -->
            <header
                class="bg-white shadow"
                v-if="$slots.header"
            >
                <div class="mx-auto max-w-7xl px-4 py-6 sm:px-6 lg:px-8">
                    <slot name="header" />
                </div>
            </header>

            <!-- Page Content -->
            <main>
                <slot />
            </main>
        </div>
    </div>
</template>