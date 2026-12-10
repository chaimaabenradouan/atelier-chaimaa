<script setup>
const values = [
  { title: 'Une sélection soignée', text: 'Chaque article est choisi pour son style, sa qualité et son utilité au quotidien.' },
  { title: 'Des prix clairs', text: 'Le prix affiché est simple à lire, pour comparer et choisir sereinement.' },
  { title: 'À votre écoute', text: 'Notre équipe vous accompagne avant et après chaque commande.' }
]
</script>

<template>
  <div>
    <section class="intro">
      <h1>Une boutique pensée pour votre quotidien</h1>
      <p>Atelier Chaimaa est né d’une idée simple : réunir la mode, les bijoux et la technologie dans un même lieu, agréable à parcourir.</p>
      <NuxtLink to="/products" class="button">Découvrir la boutique</NuxtLink>
    </section>

    <section class="grid">
      <article v-for="v in values" :key="v.title">
        <h2>{{ v.title }}</h2>
        <p>{{ v.text }}</p>
      </article>
    </section>

    <p class="note">Boutique fictive réalisée dans le cadre d’un TP Nuxt 3.</p>
  </div>
</template>

<style scoped>
.intro { background: #1e1b4b; color: white; border-radius: 28px; padding: 56px 40px; }
h1 { max-width: 620px; font-size: clamp(30px, 4vw, 46px); font-weight: 900; line-height: 1.15; }
.intro p { max-width: 600px; margin: 18px 0 28px; color: #c7d2fe; line-height: 1.7; }
.button { display: inline-block; background: #bef264; color: #1e1b4b; padding: 12px 26px; border-radius: 99px; font-weight: 700; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-top: 24px; }
article { background: white; border: 1px solid #e6e8f2; border-radius: 20px; padding: 28px; }
h2 { font-size: 19px; font-weight: 800; color: #1e1b4b; }
article p { margin-top: 10px; color: #475569; line-height: 1.6; }
.note { margin-top: 24px; text-align: center; font-size: 14px; color: #64748b; }
</style>