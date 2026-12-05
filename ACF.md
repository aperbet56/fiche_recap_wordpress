## 📝 FICHE RECAPITULATIVE ACF

**Advanced Custom Fields (ACF)** est l'extension de référence sur WordPress pour transformer le CMS en un outil sur mesure. Elle permet d'ajouter des **champs personnalisés** (textes, images, relations, répéteurs...) à n'importe quel type de contenu (Articles, Pages, Custom Post Types, Utilisateurs, Taxonomies).

## 📌 1. Concepts Clés & Architecture

ACF repose sur une logique simple en trois étapes :

1. **Groupes de champs (Field Groups)** : Un conteneur qui regroupe plusieurs champs (ex: _Fiche Technique Produit_, _Informations Équipe_).

2. **Champs (Fields)** : Les données à saisir, chacune ayant un **Label** (affiché dans l'admin) et un **Nom / Slug** (utilisé dans le code, ex: `prix_promo`).

3. **Règles de localisation (Location Rules)** : Les conditions qui déterminent où le groupe de champs s'affiche dans l'administration WordPress (ex: _Type de publication est égal à "Réalisation"_).

## 2. ⚙️ Installation

Depuis votre tableau de bord WordPress :

1.  Allez sur Extensions > Ajouter
2.  Recherchez « Advanced Custom Fields » ou « ACF »
3.  Activez Advanced Custom Fields à partir de la page des extensions
4.  Cliquez sur le nouvel élément de menu « ACF » et créez votre premier groupe de champs personnalisés, ou enregistrez un type de publication personnalisé ou une taxonomie.
5.  Read the documentation to get started

## 3. 🚀 Fonctionnalités

### Ajoutez-les n’importe où

Des champs peuvent être ajoutés partout dans WordPress, les publications, les pages, les utilisateurs/utilisatrices, les termes de taxonomie, les médias, les commentaires et même les pages d’options personnalisées ! Il ne pourrait pas être plus simple de structurer l’expérience de création de contenu WordPress.

### Affichez-les partout

Chargez et affichez vos valeurs de champs personnalisés dans n’importe quel fichier de modèle de thème grâce à nos fonctions simples et conviviales pour les développeurs/développeuses ! Que vous ayez besoin d’afficher une valeur unique ou de générer du contenu basé sur une requête plus complexe, les fonctions prêtes à l’emploi d’ACF font de la création de modèles un rêve pour les développeurs/développeuses de tous niveaux.

### Tout contenu, rapidement

Transformer WordPress en un véritable système de gestion de contenu ne se limite pas aux champs personnalisés. La création de nouveaux types de publications et de taxonomies personnalisés est une partie essentielle de la construction de sites WordPress personnalisés. L’enregistrement des types de publications et des taxonomies est maintenant possible directement dans l’interface d’ACF, ce qui accélère le flux de travail de modélisation du contenu sans avoir à toucher au code ou à utiliser une autre extension.

### Simplement beau et intentionnellement accessible

Pour les créateurs de contenu et les personnes chargées de la saisie des données, l’expérience utilisateur/utilisatrice est aussi intuitive que possible, tout en s’intégrant parfaitement à l’expérience native de WordPress. Les normes d’accessibilité sont régulièrement révisées et appliquées, ce qui permet à ACF de donner les moyens d’agir au plus grand nombre.

## 4. ⚖️ Version Gratuite vs ACF Pro

| Fonctionnalités                                                            | ACF Gratuit | ACF Pro |
| :------------------------------------------------------------------------- | :---------: | :-----: |
| **Champs de base** (Texte, Nombre, Image, Fichier, WYSIWYG)                |     ✅      |   ✅    |
| **Champs relationnels** (Lien, Objet de publication, Taxonomie)            |     ✅      |   ✅    |
| **Custom Post Types (CPT) & Taxonomies** (Interface intégrée)              |     ✅      |   ✅    |
| **Champ Répéteur (Repeater)** (Listes dynamiques répétables)               |     ❌      |   ✅    |
| **Contenu Flexible (Flexible Content)** (Constructeur de blocs sur mesure) |     ❌      |   ✅    |
| **Champ Galerie (Gallery)** (Gestion multi-images)                         |     ❌      |   ✅    |
| **Pages d'Options (Options Pages)** (Champs globaux : Header/Footer)       |     ❌      |   ✅    |
| **Blocs Gutenberg (ACF Blocks)** (Création de blocs en PHP)                |     ❌      |   ✅    |

## 5. 🔗 Intégration avec Elementor Pro

ACF et Elementor Pro fonctionnent ensemble sans avoir besoin de coder grâce aux **Balises Dynamiques (Dynamic Tags)** :

- **Textes / Titres / Boutons** : Cliquer sur l'icône _Base de données (cylindre)_ > **ACF Field** > Sélectionner la clé du champ.
- **Images / Arrière-plans** : Choisir **ACF Image Field** dans les options dynamiques de l'image.
- **Loop Grid (Elementor Pro)** : Créer un modèle de carte dynamique qui affiche les champs ACF de chaque élément d'un _Custom Post Type_ (ex: grille d'agents immobiliers avec leur photo, téléphone et secteur).

> ⚠️ **Limitation native** : Les champs complexes d'ACF Pro (_Répéteur_, _Contenu Flexible_, _Galerie_) ne sont pas pris en charge nativement par Elementor. Il faut utiliser une extension tierce (comme **Dynamic.ooo**, **Ele Custom Skin** ou **JetEngine**) ou créer un **Shortcode PHP**.

## 6. ⚡ Bonnes Pratiques & Performances

1. **Format de retour des images** : Toujours régler le format de retour d'un champ Image sur **ID de l'image** (ou URL) plutôt que _Tableau (Array)_ pour limiter les requêtes en base de données.

2. **Synchronisation JSON (Local JSON)** : Créer un dossier `/acf-json/` à la racine du thème actif. ACF y sauvegardera automatiquement la configuration des champs, ce qui accélère le site et facilite le versionning (Git).

3. **Nommage rigoureux** : Utiliser des préfixes clairs pour vos noms de champs afin d'éviter les conflits (ex: `projet_client`, `projet_date`, `projet_url`).

4. **Ne pas surcharger** : Ne créez pas de champs ACF pour des éléments purement esthétiques qui relèvent du design (couleurs de bordure, marges) ; réservez ACF aux **données métier**.

## 7. 📚 Ressources Utiles

Plus de 10 ans de contribution active de la part de la communauté et un engagement permanent pour optimiser la documentation implique vous que vous serez en mesure de trouver les conseils dont vous avez besoin pour construire ce que vous voulez.

- 🔗 [Documentation Officielle ACF](https://advancedcustomfields.com)
- 🔗 [Référence des Types de Champs](https://advancedcustomfields.com#field-types)
- 🔗 [Intégration ACF & Elementor (Guide Officiel)](https://elementor.com)
- 🔗 [Documentation Custom Post Types](https://learn.wordpress.org/lesson/custom-post-types/)
- 🔗 [Shortcodes – WordPress](https://developer.wordpress.org/reference/functions/add_shortcode/)
- 🔗 [ACF – Récupérer les données](https://www.advancedcustomfields.com/resources/get_field/)
