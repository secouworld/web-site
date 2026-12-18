# web-site

🟦 **Catégorie :** Logiciel  
📁 **Secteur :** Nouvelles catégories consolidées — Web / Site  
🔗 **Lien :** https://github.com/secouworld/web-site

## Description

Portail statique Boxshelf permettant d’explorer les projets Secouworld par catégorie et de consulter des références open source.

## Fonctions disponibles

- Navigation interactive entre les catégories et les dépôts Secouworld.
- Recherche accent-insensible parmi les sous-catégories ouvertes.
- Liens de recherche Alibaba distincts des références open source : ouverture externe dans un nouvel onglet, sans catalogue copié, panier, vente ou prise de contact automatisée.
- Références open source affichées au clic pour les grandes catégories et les 71 rubriques détaillées, avec licence, date de vérification et liens officiels.
- Références et sources de vérification consignées dans `open-source-projects.tsv`; les données utilisées par la page sont dans `open-source-projects.js`.
- Les rubriques sans projet dédié vérifié signalent explicitement cette limite; une référence voisine n’est pas présentée comme une solution spécialisée.

## Structure

- `index.html` : application Boxshelf.
- `open-source-projects.js` : données de référence utilisées par les modales.
- `open-source-projects.tsv` : manifeste des projets, licences et sources.
- `docs/NAVIGATION.md` : recherche, liens externes et limites du portail.
- `docs/archive/` : version précédente de la page, conservée.

## Publication

GitHub Pages est configuré pour publier la branche `main` depuis la racine du dépôt.
