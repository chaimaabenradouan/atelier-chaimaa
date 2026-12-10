<script setup>
definePageMeta({ layout: 'product' })

const { data: items, status, error } = useFetch('https://fakestoreapi.com/products', { server: false })
const search = ref('')
const category = ref('')

const categories = computed(() => [...new Set((items.value || []).map(p => p.category))])
const filtered = computed(() => (items.value || []).filter(p =>
  p.title.toLowerCase().includes(search.value.toLowerCase()) &&
  (!category.value || p.category === category.value)
))
</script>

<template>
  <div>
    <h1 class="text-4xl font-black text-indigo-950">La boutique</h1>

    <div class="my-6 flex flex-wrap gap-3">
      <input v-model="search" placeholder="Rechercher un produit" class="flex-1 rounded-full border px-5 py-3">
      <select v-model="category" class="rounded-full border bg-white px-5 py-3 capitalize">
        <option value="">Toutes les catégories</option>
        <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
      </select>
    </div>

    <p v-if="error">Chargement impossible : {{ error.message }}</p>
    <p v-else-if="status !== 'success'">Chargement des produits...</p>
    <p v-else-if="!filtered.length">Aucun produit trouvé.</p>
    <div v-else class="cards">
      <ProductCard v-for="p in filtered" :key="p.id" :product="p" />
    </div>
  </div>
</template>

<style scoped>
.cards { display: grid; gap: 20px; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); }
</style>