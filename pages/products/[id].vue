<script setup>
definePageMeta({ layout: 'product' })

const route = useRoute()
const { data: product, status, error, refresh } = useFetch(
  `https://fakestoreapi.com/products/${route.params.id}`,
  { server: false, lazy: true, timeout: 10000 }
)
</script>

<template>
  <div>
    <ProductDetails v-if="product && product.rating" :product="product" />

    <div v-else-if="error">
      <p>Le produit n’a pas pu être chargé.</p>
      <button class="rounded-full bg-indigo-950 px-5 py-2 text-white mt-3" @click="refresh()">Réessayer</button>
    </div>

    <p v-else-if="status === 'idle' || status === 'pending'">Chargement du produit...</p>

    <div v-else>
      <p>Produit introuvable.</p>
      <NuxtLink to="/products" class="text-indigo-700">Retour à la boutique</NuxtLink>
    </div>
  </div>
</template>