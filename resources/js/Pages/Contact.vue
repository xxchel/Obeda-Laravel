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

        <!-- BACK BUTTON + FORM -->
        <div class="max-w-3xl mx-auto px-6 py-6">
            <Link href="/" class="text-pink-600 hover:text-pink-800 mb-4 inline-block">&larr; Back</Link>

            <h1 class="text-4xl font-bold text-pink-600 mb-8">Contact Us</h1>

            <form class="space-y-6">
                <div>
                    <label class="block mb-1 font-semibold">Name</label>
                    <input type="text" class="w-full p-3 border rounded" placeholder="Your name">
                </div>

                <div>
                    <label class="block mb-1 font-semibold">Email</label>
                    <input type="email" class="w-full p-3 border rounded" placeholder="you@example.com">
                </div>

                <div>
                    <label class="block mb-1 font-semibold">Message</label>
                    <textarea class="w-full p-3 border rounded" rows="5" placeholder="Write your message"></textarea>
                </div>

                <button class="px-6 py-3 bg-pink-500 text-white rounded hover:bg-pink-600">
                    Send Message
                </button>
            </form>
        </div>

    </div>
</template>

