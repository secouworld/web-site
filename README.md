# web-site

🟦 **Catégorie :** Logiciel  
📁 **Secteur :** Nouvelles catégories consolidées — Web / Site  
🔗 **Lien :** https://github.com/secouworld/web-site

## Raccourcis externes

Les liens publics de `raccourcis/links.json` ont été relevés le 18 décembre 2026 à partir de la page fournie : `http://chezlesducs.free.fr/`, publiquement attribuée à Frank DUCOURNEAU. Secouworld est le nom de présentation et le curateur de cette sélection; la page ne reprend pas la mise en page, les images, les vidéos ni les textes développés du site source et ne revendique pas leur création.

Les liens personnels (comptes, documents partagés, pages d’administration, coordonnées ou données de santé), les URL temporaires/signées, les redirections de paiement, les sites de téléchargement à risque et les pages internes propres au site source ont été écartés. Les vidéos restent de simples liens externes, sans intégration ni copie. Les destinations sont gérées par des tiers et leur disponibilité ou leurs conditions peuvent changer.

Le 18 décembre 2026, un contrôle HTTP automatisé a obtenu 92 réponses 2xx, confirmé 9 réponses 404 après GET, relevé 12 redirections vers un autre domaine non suivies, et laissé 26 contrôles incertains ou redirections non vérifiées. Six adresses ont ensuite été actualisées, et trois liens supplémentaires ont été vérifiés : le catalogue affiche 101 réponses 2xx, 8 erreurs 404, 9 redirections vers un autre domaine non suivies et 24 contrôles incertains ou redirections non vérifiées. Les anciennes adresses sont conservées; les intitulés de deux fiches Service Public ont été corrigés pour refléter leur sujet réel. Une réponse 2xx ne vérifie ni le contenu ni la sécurité. Les liens HTTP non chiffrés sont signalés.

Les trois ressources ajoutées directement par recherche sont France Rénov’, Promotelec (normes électriques) et Biobric (construction en terre cuite). Les deux dernières sont des ressources voisines de liens indisponibles, pas des copies ni des remplacements garantis des pages initiales. Leurs contenus et conditions restent ceux de leurs éditeurs; seules les adresses et de courts intitulés sont repris.

Trois liens indisponibles proposent également une copie consultable sur Internet Archive : remorque porte-moto (2015), BGV Thermo+ (2012) et coût de l'eau chaude (2011). Les adresses d'origine et leur état restent visibles. Ces archives sont historiques : prix, produits, normes et recommandations ont pu changer; elles ne constituent pas des sources d'information actuelles.

## Description

Le monde de Secouworld est un portail statique permettant d’explorer les projets Secouworld par catégorie et de consulter des références open source.

## Fonctions disponibles

- Navigation interactive entre les catégories et les dépôts Secouworld.
- Recherche accent-insensible parmi les sous-catégories ouvertes.
- Liens de recherche Alibaba distincts des références open source : ouverture externe dans un nouvel onglet, sans catalogue copié, panier, vente ou prise de contact automatisée.
- Références open source affichées au clic pour les grandes catégories et les 71 rubriques détaillées, avec licence, date de vérification et liens officiels.
- Références et sources de vérification consignées dans `open-source-projects.tsv`; les données utilisées par la page sont dans `open-source-projects.js`.
- Les rubriques sans projet dédié vérifié signalent explicitement cette limite; une référence voisine n’est pas présentée comme une solution spécialisée.
- Le répertoire `raccourcis/` présente 142 liens externes dans 12 catégories filtrables, sous la marque Secouworld; il n’intègre aucun panier, commande ou lien de paiement.

## Structure

- `index.html` : application Le monde de Secouworld.
- `raccourcis/index.html` et `raccourcis/links.json` : répertoire de raccourcis, avec recherche et filtres locaux.
- `open-source-projects.js` : données de référence utilisées par les modales.
- `open-source-projects.tsv` : manifeste des projets, licences et sources.
- `docs/NAVIGATION.md` : recherche, liens externes et limites du portail.
- `docs/archive/` : version précédente de la page, conservée.

## Publication

GitHub Pages est configuré pour publier la branche `main` depuis la racine du dépôt.
