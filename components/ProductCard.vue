<script setup>
defineProps({ product: { type: Object, required: true } })
</script>

<template>
  <article class="group flex flex-col overflow-hidden rounded-2xl border border-slate-200 bg-white transition hover:-translate-y-1 hover:shadow-xl">
    <div class="relative bg-white p-6">
      <span class="absolute left-3 top-3 rounded-full bg-lime-200 px-3 py-1 text-xs font-bold">★ {{ product.rating.rate }}</span>
      <img :src="product.image" :alt="product.title" class="photo">
    </div>
    <div class="flex flex-1 flex-col border-t bg-slate-50 p-4">
      <p class="text-xs capitalize text-slate-500">{{ product.category }}</p>
      <h2 class="mt-1 text-sm font-bold line-clamp-2">{{ product.title }}</h2>
      <p class="mt-auto pt-3 text-xl font-black text-indigo-950">${{ product.price }}</p>
      <NuxtLink :to="`/products/${product.id}`" class="mt-3 rounded-xl bg-indigo-950 py-2 text-center text-sm font-semibold text-white hover:bg-indigo-700">View details</NuxtLink>
    </div>
  </article>
</template>

<style scoped>
.photo { width: 100%; height: 180px; object-fit: contain; }
</style>