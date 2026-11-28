## 📝 FICHE RECAPITULATIVE ACF

**Advanced Custom Fields (ACF)** est l'extension de référence sur WordPress pour transformer le CMS en un outil sur mesure. Elle permet d'ajouter des **champs personnalisés** (textes, images, relations, répéteurs...) à n'importe quel type de contenu (Articles, Pages, Custom Post Types, Utilisateurs, Taxonomies).

## 📌 1. Concepts Clés & Architecture

ACF repose sur une logique simple en trois étapes :

1. **Groupes de champs (Field Groups)** : Un conteneur qui regroupe plusieurs champs (ex: _Fiche Technique Produit_, _Informations Équipe_).

2. **Champs (Fields)** : Les données à saisir, chacune ayant un **Label** (affiché dans l'admin) et un **Nom / Slug** (utilisé dans le code, ex: `prix_promo`).

3. **Règles de localisation (Location Rules)** : Les conditions qui déterminent où le groupe de champs s'affiche dans l'administration WordPress (ex: _Type de publication est égal à "Réalisation"_).
