<script setup>
defineProps({ product: { type: Object, required: true } })
</script>

<template>
  <div>
    <NuxtLink to="/products" class="back">
      <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2.5" aria-hidden="true">
        <path d="M19 12H5M11 6l-6 6 6 6" />
      </svg>
      Retour à la boutique
    </NuxtLink>

    <article class="sheet">
      <div class="visual">
        <img :src="product.image" :alt="product.title">
      </div>
      <div class="info">
        <span class="tag">{{ product.category }}</span>
        <h1>{{ product.title }}</h1>
        <p class="rating">★ {{ product.rating.rate }} / 5 <span>({{ product.rating.count }} avis)</span></p>
        <p class="price">${{ product.price }}</p>
        <p class="description">{{ product.description }}</p>
      </div>
    </article>
  </div>
</template>

<style scoped>
.back { display: inline-flex; align-items: center; gap: 10px; padding: 11px 20px; border: 1px solid #dfe1ee; border-radius: 99px; background: white; color: #1e1b4b; font-weight: 600; transition: 0.2s; }
.back:hover { background: #1e1b4b; color: white; }
.sheet { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); margin-top: 24px; background: white; border-radius: 28px; overflow: hidden; box-shadow: 0 20px 50px rgba(30, 27, 75, 0.08); }
.visual { display: flex; align-items: center; justify-content: center; padding: 48px; border-right: 1px solid #eef0f6; }
img { width: 100%; height: 380px; object-fit: contain; }
.info { padding: 48px; }
.tag { background: #ecfccb; padding: 6px 14px; border-radius: 99px; font-size: 14px; text-transform: capitalize; }
h1 { margin-top: 18px; font-size: 30px; font-weight: 800; line-height: 1.25; color: #1e1b4b; }
.rating { margin-top: 12px; color: #b45309; font-weight: 700; }
.rating span { color: #64748b; font-weight: 400; }
.price { margin: 24px 0; font-size: 40px; font-weight: 900; color: #1e1b4b; }
.description { border-top: 1px solid #eef0f6; padding-top: 24px; line-height: 1.7; color: #475569; }
</style>