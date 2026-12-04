# AI MARKET PRO v0.8 — prototype PWA

## Contenu
- `index.html` : interface responsive en français.
- `manifest.json` : métadonnées PWA.
- `sw.js` : cache hors ligne de base.

## Fonctions incluses
- Génération locale de prix synthétiques EUR/USD.
- Calcul EMA 20, EMA 50, RSI 14 simplifié et MACD simplifié.
- Affichage pédagogique de niveaux min/max.
- Historique local dans le navigateur (`localStorage`).
- Navigation Accueil / Analyse / Historique / Réglages.

## Limites importantes
- Aucune donnée financière réelle ou connexion à Pocket Option.
- Aucun ordre, achat, vente ou transaction.
- Le statut HAUSSIER / BAISSIER / ATTENDRE est une classification pédagogique de la série synthétique, pas une prédiction.
- Le RSI et le MACD sont des versions simplifiées destinées à l'apprentissage.
- Les données de l'historique restent sur le navigateur et peuvent être effacées par le nettoyage des données du site.
- Les notifications push ne sont pas incluses.

## Tester
Ouvre `index.html` dans un navigateur pour tester l'interface. Certaines fonctions PWA (service worker et mode hors ligne) nécessitent un hébergement HTTPS ou un serveur local.

## Ajouter à l'écran d'accueil sur iPhone
1. Héberge le dossier sur un service web HTTPS.
2. Ouvre l'adresse dans Safari sur iPhone.
3. Touche Partager, puis « Sur l'écran d'accueil ».
4. Confirme l'ajout.

Ce dossier est un prototype de développement, pas une application App Store signée.
