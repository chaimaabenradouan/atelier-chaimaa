<script setup>
const { data: items } = useFetch('https://fakestoreapi.com/products', { server: false })
const featured = computed(() => [0, 2, 4].map(i => items.value?.[i]).filter(Boolean))
</script>

<template>
  <section class="hero">
    <h1>Le style et la tech, réunis.</h1>
    <p>Mode, bijoux et électronique dans une seule boutique.</p>
    <NuxtLink to="/products" class="button">Explorer la boutique</NuxtLink>
    <div class="row">
      <NuxtLink v-for="p in featured" :key="p.id" :to="`/products/${p.id}`" class="tile">
        <img :src="p.image" :alt="p.title">
      </NuxtLink>
    </div>
  </section>
</template>

<style scoped>
.hero { background: #1e1b4b; color: white; border-radius: 32px; padding: 6%; text-align: center; }
h1 { font-size: clamp(32px, 5vw, 60px); font-weight: 900; line-height: 1.1; }
p { margin: 16px 0 28px; color: #c7d2fe; }
.button { background: #bef264; color: #1e1b4b; padding: 14px 28px; border-radius: 99px; font-weight: 700; }
.row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 48px; }
.tile { background: white; border-radius: 20px; padding: 20px; }
img { width: 100%; height: 200px; object-fit: contain; }
</style>