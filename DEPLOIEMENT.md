# Publier et installer Houssam OS

Houssam OS est maintenant une Progressive Web App (PWA). Pour que l’installation Android et le fonctionnement hors ligne soient activés, l’application doit être publiée sur une adresse **HTTPS**.

## Publication rapide avec un hébergeur statique

1. Décompressez le paquet `Houssam-OS-PWA-Publication.zip`.
2. Connectez-vous à un hébergeur statique compatible HTTPS (Netlify, Cloudflare Pages, GitHub Pages ou équivalent).
3. Importez **le contenu du dossier `houssam-os`**, avec `index.html` à la racine du site.
4. Attendez l’adresse HTTPS fournie par l’hébergeur.
5. Ouvrez cette adresse dans Chrome sur Android.
6. Appuyez sur **Installer** dans Houssam OS ou utilisez le menu Chrome → **Ajouter à l’écran d’accueil**.

## Installation sur Android

Une fois le site publié en HTTPS :

1. Ouvrez l’adresse dans Chrome.
2. Appuyez sur le bouton **Installer** affiché en haut de Houssam OS.
3. Confirmez l’installation.
4. L’icône Houssam OS apparaîtra parmi les applications Android.

## Important concernant les données

Les données restent actuellement dans le navigateur de chaque appareil. Une saisie faite sur le téléphone n’apparaît donc pas automatiquement sur le PC. Utilisez l’export/import JSON pour transférer une sauvegarde entre appareils.

Une synchronisation automatique nécessitera une future base de données sécurisée et un système de connexion.

## Mise à jour

Pour publier une nouvelle version, remplacez les fichiers du site chez l’hébergeur. Le service hors ligne téléchargera ensuite les nouveaux fichiers. Incrémentez le nom du cache dans `sw.js` lorsque des changements importants sont publiés.
