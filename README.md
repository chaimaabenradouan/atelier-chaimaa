# Atelier Chaimaa
 
Boutique en ligne fictive réalisée avec **Nuxt 3** et **Tailwind CSS**, dans le cadre du TP 1 du module **Développement Backend en JS** (ENSAS).
 
**Réalisé par :** Chaimaa Benradouan, élève ingénieure en Génie Informatique et IA, option Data & IA.  
**Encadrant :** M. Bentajer
 
- **Site déployé :** https://atelier-chaimaa.netlify.app
- **Code source :** https://github.com/chaimaabenradouan/atelier-chaimaa
 
## Aperçu
 
| Accueil | Boutique |
|:---:|:---:|
| <img src="screenshots/accueil.png" width="400" alt="Page d'accueil"> | <img src="screenshots/boutique.png" width="400" alt="Liste des produits"> |
| **Détail d'un produit** | **À propos** |
| <img src="screenshots/detail-produit.png" width="400" alt="Fiche produit"> | <img src="screenshots/a-propos.png" width="400" alt="Page À propos"> |
 
## Fonctionnalités
 
- Page d'accueil avec des produits mis en avant
- Liste des produits avec recherche et filtre par catégorie
- Fiche détaillée : photo, catégorie, note, prix et description
- Menu qui indique la page active
 
## Outils utilisés
 
| Outil | Rôle |
|---|---|
| Nuxt 3 / Vue 3 | Framework de l'application |
| Tailwind CSS (`@nuxtjs/tailwindcss`) | Mise en forme, avec du CSS `scoped` |
| Fake Store API | Données et photos des produits |
| Node.js / npm | Environnement et dépendances |
| Visual Studio Code | Éditeur de code |
| Git / GitHub | Gestion de versions et hébergement du code |
| Netlify | Déploiement |
 
## Étapes du TP
 
1. **Création du projet :** `npm create nuxt@latest . -- --template v3`, puis suppression de `app.vue`.
2. **Tailwind CSS :** `npx nuxi@latest module add tailwindcss`, fichier `assets/css/tailwind.css` et module déclaré dans `nuxt.config.ts`.
3. **Pages :** accueil et « À propos » dans `pages/`, qui génère automatiquement les routes.
4. **Layouts :** `default.vue` pour les pages générales et `Product.vue` pour les pages produits.
5. **Pages produits :** `products/index.vue` (liste) et `products/[id].vue` (route dynamique).
6. **Composants :** `ProductCard.vue` et `ProductDetails.vue`, qui reçoivent le produit par une prop.
7. **Données :** récupération avec `useFetch` depuis `https://fakestoreapi.com/products`.
8. **GitHub :** envoi du code sur la branche `main`.
9. **Netlify :** import du dépôt, commande `npm run build`, dossier publié `dist`.
 
## Structure
 
```
├── assets/css/tailwind.css
├── components/
│   ├── ProductCard.vue
│   └── ProductDetails.vue
├── layouts/
│   ├── default.vue
│   └── Product.vue
├── pages/
│   ├── index.vue            → /
│   ├── about.vue            → /about
│   └── products/
│       ├── index.vue        → /products
│       └── [id].vue         → /products/:id
├── screenshots/
└── nuxt.config.ts
```
 
## Lancer le projet en local
 
```bash
git clone https://github.com/chaimaabenradouan/atelier-chaimaa.git
cd atelier-chaimaa
npm install
npm run dev
```
 