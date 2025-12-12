<script setup>
import { Link } from '@inertiajs/vue3'
</script>

<template>
    <div class="min-h-screen bg-white">

        <!-- NAVBAR -->
        <nav class="w-full bg-pink-200 shadow">
            <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
                <h1 class="text-2xl font-bold text-pink-700">Summer Necklaces</h1>

                <div class="space-x-6 text-lg font-medium">
                    <Link href="/" class="text-pink-700 hover:text-pink-900">Home</Link>
                    <Link href="/products" class="text-pink-700 hover:text-pink-900">Products</Link>
                    <Link href="/about" class="text-pink-700 hover:text-pink-900">About</Link>
                    <Link href="/contact" class="text-pink-700 hover:text-pink-900">Contact</Link>

                    <template v-if="$page.props.auth.user">
                        <span class="text-pink-700">Hello, {{$page.props.auth.user.name}}</span>
                        <Link href="/logout" method="post" class="text-pink-700 hover:text-pink-900">Logout</Link>
                    </template>
                    <template v-else>
                        <Link href="/login" class="text-pink-700 hover:text-pink-900">Login</Link>
                        <Link href="/register" class="text-pink-700 hover:text-pink-900">Register</Link>
                    </template>
                </div>
            </div>
        </nav>

        <!-- BACK BUTTON -->
        <div class="max-w-4xl mx-auto px-6 py-6">
            <Link href="/" class="text-pink-600 hover:text-pink-800 mb-4 inline-block">&larr; Back</Link>

            <h1 class="text-4xl font-bold text-pink-600 mb-8">About Us</h1>

            <p class="text-gray-700 leading-relaxed text-lg">
                Summer Necklaces is a small handmade jewelry brand inspired by beaches,
                sunsets, and tropical adventures. Our mission is to bring warmth and joy
                through handcrafted accessories made with love.
            </p>
        </div>

    </div>
</template>
