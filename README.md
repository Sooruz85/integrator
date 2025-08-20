# Portfolio Artistique

Un portfolio statique moderne avec Tailwind CSS compilé localement.

## 🚀 Démarrage rapide

1. **Installation des dépendances** :
   ```bash
   npm install
   ```

2. **Compilation du CSS** :
   ```bash
   npm run build:css
   ```

3. **Mode développement avec recompilation automatique** :
   ```bash
   npm run watch:css
   ```

4. **Servir le projet** :
   ```bash
   python3 -m http.server 8000
   # ou
   npx serve .
   ```

## 📁 Structure du projet

- `index.html` - Page principale du portfolio
- `input.css` - Fichier source Tailwind CSS
- `style.css` - CSS compilé et minifié
- `tailwind.config.js` - Configuration Tailwind
- `postcss.config.js` - Configuration PostCSS
- `favicon.svg` - Icône du site

## 🎨 Personnalisation

- Modifiez `input.css` pour ajouter des styles personnalisés
- Ajustez `tailwind.config.js` pour étendre le thème
- Le CSS se recompile automatiquement en mode watch

## ✅ Résolution des problèmes

- **Erreur CSP** : Résolue en remplaçant le CDN par une build locale
- **Quirks Mode** : Évité avec le doctype HTML5 correct
- **Favicon 404** : Résolu avec un favicon SVG personnalisé 