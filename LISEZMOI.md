# Nos trajectoires : livre interactif (PWA)

## Mettre en ligne
Déposer le contenu de ce dossier à la racine d'un dépôt GitHub Pages (ou sur Netlify).
Le service worker exige HTTPS (GitHub Pages et Netlify le fournissent).

## Installer sur un téléphone / une tablette
- Android (Chrome) : menu ⋮ → « Installer l'application ».
- iPhone / iPad (Safari) : bouton Partager → « Sur l'écran d'accueil ».
Une fois ouverte une première fois, la lecture fonctionne hors ligne.

## Commandes
- Tourner les pages : glisser le coin, toucher le bord, flèches ← →, molette.
- S : sommaire · M : son · F : plein écran · Début / Fin.
- La petite brique : un bouton dans la barre donne un indice ; « Rejouer » remet la chasse à zéro.

## Mettre à jour
Après toute modification, incrémenter CACHE dans sw.js (v1 → v2) pour forcer la mise à jour hors ligne.
