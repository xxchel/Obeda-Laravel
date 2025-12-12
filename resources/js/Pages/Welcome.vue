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

        <!-- HERO SECTION -->
        <header class="bg-pink-50 py-20">
            <div class="max-w-5xl mx-auto text-center px-6">

                <!-- HERO IMAGE -->
                <img
                    src="/images/hero.jpg"
                    alt="Hero Necklace"
                    class="mx-auto mb-10 rounded-lg shadow-lg h-64 object-cover w-full"
                />

                <h1 class="text-5xl font-extrabold text-pink-700 mb-6">
                    Handmade Summer Necklace Collection
                </h1>

                <p class="text-lg text-gray-700 max-w-3xl mx-auto mb-8">
                    Discover beautifully handcrafted necklaces inspired by beaches,
                    sunsets, and the joyful colors of summer.
                </p>

                <Link
                    href="/products"
                    class="px-8 py-4 bg-pink-600 text-white rounded-lg text-lg shadow hover:bg-pink-700"
                >
                    Shop the Collection
                </Link>
            </div>
        </header>

        <!-- FEATURE CARDS SECTION -->
        <section class="py-16 bg-white">
            <div class="max-w-6xl mx-auto grid md:grid-cols-3 gap-10 px-6">

                <!-- CARD #1 -->
                <div class="p-6 border rounded-xl shadow hover:shadow-lg transition">
                    <img
                        src="/images/11.png"
                        alt="Handcrafted Designs"
                        class="h-40 w-full rounded-lg mb-4 object-cover"
                    />
                    <h3 class="text-xl font-semibold text-pink-700 mb-2">Handcrafted Designs</h3>
                    <p class="text-gray-600">
                        Each necklace is made by hand using premium beads and materials.
                    </p>
                </div>

                <!-- CARD #2 -->
                <div class="p-6 border rounded-xl shadow hover:shadow-lg transition">
                    <img
                        src="/images/9.png"
                        alt="Summer Inspired"
                        class="h-40 w-full rounded-lg mb-4 object-cover"
                    />
                    <h3 class="text-xl font-semibold text-pink-700 mb-2">Summer Inspired</h3>
                    <p class="text-gray-600">
                        Bright, warm, and vibrant designs inspired by the beach.
                    </p>
                </div>

                <!-- CARD #3 -->
                <div class="p-6 border rounded-xl shadow hover:shadow-lg transition">
                    <img
                        src="/images/10.png"
                        alt="Perfect Gift"
                        class="h-40 w-full rounded-lg mb-4 object-cover"
                    />
                    <h3 class="text-xl font-semibold text-pink-700 mb-2">Perfect Gift</h3>
                    <p class="text-gray-600">
                        A thoughtful and stylish gift for friends and loved ones.
                    </p>
                </div>

            </div>
        </section>

    </div>
</template>
