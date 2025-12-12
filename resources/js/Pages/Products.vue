<script setup>
import { Link } from '@inertiajs/vue3'

const productImages = [
    '/images/1.png',
    '/images/3.png',
    '/images/4.png',
    '/images/5.png',
    '/images/6.png',
    '/images/7.png',
]

// Product names
const productNames = [
    'SunKiss Pendant',
    'BeachGlow Chain',
    'CoralCharm',
    'TidePearl',
    'SummerLuxe',
    'OceanBloom', // extra name for the 6th card
]
</script>

<template>
    <div class="py-16 px-6 max-w-5xl mx-auto">

        <!-- BACK BUTTON -->
        <Link href="/" class="text-pink-600 hover:text-pink-800 mb-4 inline-block">&larr; Back</Link>

        <h1 class="text-4xl font-bold text-pink-600 mb-8">Summer Necklace Collection</h1>

        <p class="mb-8 text-gray-700 text-lg">
            Explore our handcrafted Summer Necklace collection — perfect for beach trips,
            sunny vacations, and stylish everyday wear.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

            <div 
                v-for="item in 6" 
                :key="item" 
                class="border rounded-xl p-4 shadow hover:shadow-lg transition"
            >
                <!-- PRODUCT IMAGE -->
                <img 
                    :src="productImages[item - 1]" 
                    :alt="productNames[item - 1]"
                    class="w-full h-40 object-cover rounded-lg mb-4"
                />

                <h2 class="font-semibold text-xl mb-2">
                    {{ productNames[item - 1] }}
                </h2>

                <p class="text-gray-600 text-sm mb-4">
                    Beautiful handcrafted necklace with a warm summer vibe.
                </p>
            </div>

        </div>
    </div>
</template>
