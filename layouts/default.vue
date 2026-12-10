<template>
  <div class="site">
    <header>
      <div class="bar">
        <NuxtLink to="/" class="logo">
           <span class="mark">C</span> Atelier Chaimaa
        </NuxtLink>
        <nav>
          <NuxtLink to="/" exact-active-class="active">Accueil</NuxtLink>
          <NuxtLink to="/products" active-class="active">Boutique</NuxtLink>
          <NuxtLink to="/about" active-class="active">À propos</NuxtLink>
        </nav>
      </div>
    </header>
    <main><slot /></main>
    <footer>
      <strong>Atelier Chaimaa</strong>
      <p>Mode, bijoux et électronique.</p>
      <small>© 2026 Atelier Chaimaa. Projet réalisé à l’ENSAS.</small>
    </footer>
  </div>
</template>

<style scoped>
.site { min-height: 100vh; display: flex; flex-direction: column; background: #f4f5fa; }
header { position: sticky; top: 0; z-index: 10; background: rgba(255,255,255,0.92); backdrop-filter: blur(10px); border-bottom: 1px solid #e6e8f2; }
.bar { max-width: 1150px; margin: auto; padding: 14px 20px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
.logo { display: flex; align-items: center; gap: 10px; font-size: 22px; font-weight: 800; color: #1e1b4b; }
.mark { display: grid; place-items: center; width: 38px; height: 38px; border-radius: 12px; background: #1e1b4b; color: #bef264; }
nav { display: flex; gap: 4px; padding: 5px; background: #f1f2f8; border-radius: 99px; }
nav a { padding: 8px 18px; border-radius: 99px; font-size: 15px; font-weight: 600; color: #475569; transition: 0.2s; }
nav a:hover { color: #1e1b4b; background: white; }
nav a.active { background: #1e1b4b; color: white; }
main { flex: 1; width: 100%; max-width: 1150px; margin: 0 auto; padding: 32px 20px; }
footer { text-align: center; padding: 36px 20px; background: #1e1b4b; color: #c7d2fe; }
footer strong { font-size: 20px; color: white; }
footer p { margin: 6px 0 16px; }
footer small { color: #a5b4fc; }
</style>