# FORNO PIZZERIA — commande en ligne

Catalogue, filtres, panier, coordonnées client, retrait/livraison, note, total recalculé côté serveur et espace équipe.

## Mise en service
1. Créez un Google Sheet dédié au commerce.
2. Ouvrez Extensions → Apps Script et remplacez le contenu de Code.gs par le fichier de ce dépôt.
3. Enregistrez, exécutez setup() une fois et autorisez le script. Les onglets Orders et Menu seront créés.
4. Dans Project Settings → Script properties, remplacez ADMIN_KEY par une clé privée longue. Ne la publiez jamais.
5. Deploy → New deployment → Web app ; Execute as Me ; Who has access: Anyone. Déployez et copiez l'URL.
6. Dans index.html, collez cette URL dans const API_URL=''. Enregistrez.
7. GitHub Settings → Pages → Deploy from a branch → main → /(root).

## Espace équipe
Ouvrez le site avec ?admin=1. Entrez la clé privée pour consulter les commandes. Les statuts du backend sont New, Preparing, Ready, Completed et Cancelled.

## Avant les premières commandes
Les menus et tarifs sont des exemples à faire valider par le commerçant. Les prix sont recalculés depuis l'onglet Menu. Le paiement est directement auprès du commerce ; aucun paiement en ligne n'est inclus. Tant que API_URL est vide, aucune commande n'est transmise. Testez une commande et vérifiez l'onglet Orders. Apps Script a des quotas et vise un petit commerce au démarrage.
