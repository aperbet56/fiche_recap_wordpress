## 📝 FICHE RECAPITULATIVE WOOCOMMERCE

**Fiche récapitulative technique et fonctionnelle de la boutique en ligne propulsée par WordPress et WooCommerce.**

> **WooCommerce** est l'extension e-commerce open-source de référence pour WordPress. Elle transforme un site standard en une boutique en ligne complète capable de gérer des produits physiques, numériques, des abonnements et des réservations.

## 1. 📋 Informations générales

- **Type :** Extension (Plugin) WordPress
- **Licence :** Open Source (GPLv3) - Gratuit de base
- **Éditeur :** Automattic
- **Technologies :** PHP, MySQL, JavaScript, HTML/CSS, REST API
- **Cible :** PME, commerçants indépendants, créateurs, agences web
- **Modèle :** Auto-hébergé (nécessite un hébergement web et un nom de domaine)
- **Prérequis :** WordPress installé, certificat SSL (HTTPS) recommandé

## 2. 🚀 Installation Rapide

1. Connectez-vous à votre tableau de bord **WordPress**.
2. Allez dans **Extensions > Ajouter**.
3. Recherchez **« WooCommerce »** (développé par Automattic).
4. Cliquez sur **Installer maintenant**, puis sur **Activer**.
5. Suivez l'**assistant de configuration** (adresse de la boutique, devise, types de produits, paiements).

### Étapes de Démarrage Rapide

1. Installer et activer le plugin **WooCommerce** depuis le répertoire WordPress.
2. Suivre l'**assistant de configuration** (adresse, devise, secteur, types de produits).
3. Configurer les **moyens de paiement** et les **zones de livraison**.
4. Créer les **pages légales obligatoires** (CGV, Mentions légales, Politique de confidentialité).
5. Ajouter les **premiers produits** et passer une commande test en mode _Sandbox_ (test).

## 3. 🧩 Structure des Pages Créées par Défaut

À l'activation, WooCommerce génère automatiquement 4 pages essentielles :

- `Boutique` (`/boutique/`) : Catalogue principal des produits.
- `Panier` (`/panier/`) : Récapitulatif des articles sélectionnés par le client.
- `Validation de la commande` (`/commander/`) : Tunnel d'achat (adresse, livraison, paiement).
- `Mon compte` (`/mon-compte/`) : Espace client (historique des commandes, adresses, téléchargements).

| Page                | Shortcode                      |
| :------------------ | :----------------------------- |
| Panier              | `[woocommerce_cart]`           |
| Commande (Checkout) | `[woocommerce_checkout]`       |
| Mon Compte          | `[woocommerce_my_account]`     |
| Suivi de commande   | `[woocommerce_order_tracking]` |

## 4. 📁 Structure d'un thème compatible

Pour personnaliser l'affichage sans modifier le cœur du plugin, créez un dossier `woocommerce/` dans votre thème enfant et copiez-y les fichiers depuis `wp-content/plugins/woocommerce/templates/`.

```text
mon-theme-enfant/
├── style.css
├── functions.php
└── woocommerce/
    ├── archive-product.php      # Page boutique / catégories
    ├── single-product.php       # Page fiche produit
    ├── cart/                    # Templates du panier
    ├── checkout/                # Templates de commande
    └── emails/                  # Templates des e-mails transactionnels
```

## 5. 🏗️ Architecture & Fonctionnement

### Caractéristiques principales

- **Types de produits** : Simples, variables (tailles, couleurs), groupés, affiliés/externes, virtuels et téléchargeables.

- **Gestion des stocks** : Suivi automatique des quantités, alertes de stock faible et gestion des commandes en attente (_backorders_).

- **Paiements intégrés** : Virements bancaires, chèques, paiement à la livraison, ainsi que des passerelles tierces (Stripe, PayPal, WooPayments, etc.).

- **Expédition** : Configuration de zones de livraison, tarifs forfaitaires, livraison gratuite et calcul en temps réel via extensions.

- **Fiscalité** : Calcul automatique de la TVA et des taxes selon la localisation du client ou de la boutique.

- **Rapports et analyses** : Tableaux de bord détaillés sur les ventes, les revenus nets, les commandes et les produits populaires.

Contrairement à un thème ou un constructeur de pages, WooCommerce ajoute une **couche transactionnelle** complète à WordPress :

- **Types de publications (CPT) dédiés :** `product` (Produits), `shop_order` (Commandes), `shop_coupon` (Codes promo).

- **Taxonomies propres :** Catégories de produits (`product_cat`), Étiquettes (`product_tag`), et Attributs (`pa_couleur`, `pa_taille`...).

- **Tables de base de données optimisées (HPOS) :** Le _High-Performance Order Storage_ stocke désormais les commandes dans des tables dédiées (et non plus dans `wp_posts`), garantissant rapidité et scalabilité.

- **Pages système générées automatiquement :** Boutique, Panier, Validation de commande (Checkout), Mon compte.

## 6. 📦 Types de Produits Natifs

| Type de produit                      | Usage principal                                                                                           | Exemple concret                                |
| :----------------------------------- | :-------------------------------------------------------------------------------------------------------- | :--------------------------------------------- |
| **Produit simple**                   | Article unique sans déclinaisons ni options.                                                              | Un livre, une tasse standard.                  |
| **Produit variable**                 | Article décliné selon des **Attributs** (prix, stock et image propres à chaque variation).                | Un t-shirt (Tailles S/M/L + Couleurs).         |
| **Produit groupé**                   | Collection de produits simples vendus ensemble sur une même fiche, mais achetables séparément.            | Un ensemble salon (canapé + fauteuil + table). |
| **Produit externe / affilié**        | Article présenté sur votre site mais acheté ailleurs (redirection via URL).                               | Livre redirigé vers Amazon ou un partenaire.   |
| **Options Virtuel / Téléchargeable** | Cases à cocher applicables aux produits simples/variables (désactive la livraison ou fournit un fichier). | Un e-book PDF, une prestation de conseil.      |

## 7. ⚙️ Écosystème & Fonctionnalités Clés

### Ce qui est inclus gratuitement (Core)

- **Gestion des stocks :** Alertes de stock faible, gestion des ruptures et commandes en réapprovisionnement (_backorders_).

- **Livraison :** Zones d'expédition géographiques, tarifs forfaitaires, livraison gratuite (sous condition) et retrait en point de vente.

- **Taxes & TVA :** Calcul automatique selon l'adresse de facturation/livraison, gestion des taux standards et réduits (indispensable pour la conformité UE).

- **Paiements de base :** Virement bancaire, chèque, paiement à la livraison (les passerelles CB/PayPal s'ajoutent via extensions gratuites officielles comme _Stripe_ ou _WooCommerce Payments_).

### Extensions courantes (Écosystème officiel & tiers)

- **WooCommerce Subscriptions :** Paiements récurrents et abonnements.

- **WooCommerce Bookings :** Réservation de créneaux, rendez-vous ou locations.

- **Intégration Elementor Pro (WooCommerce Builder) :** Permet de designer visuellement les modèles _Single Product_ et _Product Archive_ sans toucher au code.

- **Intégration ACF :** Ajout de champs personnalisés techniques sur les fiches produits (ex: _Fiche technique PDF_, _Conseils d'entretien_, _Origine_).

## 8. 🔌 Extensions (Plugins) Clés

### E-commerce & Paiement

- **WooCommerce** : Cœur de la boutique.

- **Passerelles de paiement :** [Ex: Stripe, PayPal Payments, Monetico, Alma]

- **Expédition :** [Ex: Colissimo Officiel, Mondial Relay, Boxtal, Table Rate Shipping]

- **Facturation :** [Ex: WooCommerce PDF Invoices & Packing Slips]

### Performance, Sécurité & SEO

- **Cache & Optimisation :** [Ex: WP Rocket, FlyingPress, LiteSpeed Cache]

- **Sécurité :** [Ex: Wordfence, SecuPress]

- **SEO :** [Ex: Yoast SEO, Rank Math]

- **Sauvegardes :** [Ex: UpdraftPlus, BlogVault]

## 9. 🛠️ Configuration & Spécificités Métier

- **Devise :** Euro (€) — TVA applicable ([Ex: 20% standard, gestion OSS pour l'UE]).

- **Types de produits :** [Ex: Produits simples, variables, téléchargeables, abonnements].

- **Gestion des stocks :** Activée (notifications de stock faible à partir de `X` unités).

- **Hooks & Filtres personnalisés :**
  - `woocommerce_before_add_to_cart_button` : Ajout d'un champ personnalisé [préciser l'usage].
  - `woocommerce_thankyou` : Envoi des données de conversion vers [CRM / ERP].

## 10. 💻 Développement & Snippets PHP Essentiels (à placer dans `functions.php`)

WooCommerce repose massivement sur un système de **Hooks (Actions & Filtres)** permettant de modifier l'affichage sans écraser les fichiers du plugin.

### Ajouter un message sous le bouton "Ajouter au panier"

```php
add_action( 'woocommerce_after_add_to_cart_button', 'afficher_info_livraison' );
function afficher_info_livraison() {
    echo '<p class="info-livraison">🚚 Expédié sous 24h depuis notre atelier en France.</p>';
}
```

### Modifier le texte du bouton "Ajouter au panier"

```php
add_filter( 'woocommerce_product_single_add_to_cart_text', 'custom_add_to_cart_text' );
function custom_add_to_cart_text() {
    return 'Commander maintenant';
}
```

## 11. 👨‍💻 Hooks Essentiels (Développeurs)

> ⚠️ **Bonne pratique :** Privilégier l'utilisation des **Hooks** (Actions et Filtres) dans le fichier `functions.php` plutôt que la surcharge brute des fichiers templates dès que possible.

Quelques points d'accroche fréquemment utilisés :

- `woocommerce_before_main_content` / `woocommerce_after_main_content` : Structure globale des pages boutique.
- `woocommerce_single_product_summary` : Contenu de la fiche produit (titre, prix, description courte, bouton ajout panier).
- `woocommerce_before_add_to_cart_form` : Avant le formulaire d'ajout au panier.
- `woocommerce_checkout_fields` (Filtre) : Modifier, ajouter ou supprimer des champs sur la page de commande.
- `woocommerce_thankyou` (Action) : Exécuter du code après validation d'une commande (ex: suivi de conversion).

### Actions (Ajouter du contenu)

- `woocommerce_before_main_content` : Avant le contenu principal.
- `woocommerce_before_single_product_summary` : Avant le résumé produit (souvent utilisé pour les badges/galerie).
- `woocommerce_single_product_summary` : Dans la colonne de droite de la fiche produit (titre, prix, bouton d'ajout).
- `woocommerce_after_add_to_cart_button` : Juste après le bouton "Ajouter au panier".
- `woocommerce_before_checkout_form` : En haut de la page de paiement.
- `woocommerce_thankyou` : Sur la page de confirmation de commande (idéal pour les pixels de tracking).

### Filtres (Modifier des données)

- `woocommerce_product_tabs` : Ajouter, supprimer ou réorganiser les onglets de la fiche produit.
- `woocommerce_checkout_fields` : Personnaliser les champs du formulaire de commande.
- `woocommerce_currency_symbol` : Modifier le symbole de la devise.
- `loop_shop_per_page` : Changer le nombre de produits affichés par page dans la boutique.

## 12. 🛠️ WP-CLI pour WooCommerce

- **Lister les produits :** `wp wc product list --user=admin`
- **Générer des produits de test :** `wp wc product generate 10 --user=admin`
- **Vider le cache des transients WooCommerce :** `wp wc tool run clear_transients --user=admin`
- **Mettre à jour la base de données WC :** `wp wc update`

```bash
# Installer et activer WooCommerce
wp plugin install woocommerce --activate

# Mettre à jour la base de données WooCommerce après une mise à jour
wp wc update

# Lister les produits
wp wc product list --user=admin

# Vider les sessions clients expirées
wp wc tool run clear_transients --user=admin

# Régénérer les miniatures des produits
wp media regenerate --yes

# Lister les extensions actives
wp plugin list --status=active
```

## 13. 🔄 Cycle de vie d'une commande (Statuts)

1. **Pending payment (En attente de paiement)** : Commande reçue, non payée.
2. **Failed (Échouée)** : Paiement refusé ou échoué.
3. **Processing (En cours)** : Paiement reçu et stock réduit. En attente d'expédition.
4. **Completed (Terminée)** : Commande expédiée et finalisée.
5. **On-Hold (En attente)** : En attente de validation manuelle (ex: virement bancaire).
6. **Cancelled (Annulée)** : Annulée par l'admin ou le client.
7. **Refunded (Remboursée)** : Remboursée par l'admin.

## 14. 🚀 Bonnes Pratiques & Performances

1. **Activer HPOS :** Vérifier dans _WooCommerce > Réglages > Avancé > Fonctionnalités_ que le stockage haute performance des commandes est actif.
2. **Gestion du cache :** Exclure impérativement les pages `Panier`, `Commande` et `Mon compte` de la mise en cache (WP Rocket, LiteSpeed, etc.).
3. **Optimisation des scripts (`wc-ajax=get_refreshed_fragments`) :** Désactiver le rafraîchissement AJAX du mini-panier sur les pages non-marchandes (accueil, blog) pour accélérer le temps de chargement.
4. **Surcharge de templates :** Si une modification HTML est indispensable, copier le fichier depuis `wp-content/plugins/woocommerce/templates/` vers `wp-content/themes/votre-theme-enfant/woocommerce/`. Ne jamais modifier le plugin directement.
5. **Conformité légale (France / UE) :** Afficher clairement les CGV (case à cocher obligatoire au tunnel d'achat), les délais de rétractation et les prix TTC.

- **Fréquence des mises à jour :** Mensuelle (toujours tester sur l'environnement de staging avant la mise en production).
- **Tâches Cron (Action Scheduler) :** Vérifier régulièrement l'onglet _WooCommerce > État > Actions planifiées_ pour s'assurer qu'aucune tâche n'est bloquée.
- **Logs d'erreurs :** Consultables dans _WooCommerce > État > Journaux_.

## 15. ✅ Checklist Avant Mise en Production

- [ ] **Activer le certificat SSL (HTTPS)**
- [ ] **Tester un tunnel d'achat complet** (de l'ajout au panier jusqu'à la réception de l'e-mail).
- [ ] **Mode Test désactivé Sandbox / Test** sur toutes les passerelles de paiement (Stripe, PayPal, etc.).
- [ ] **Emails transactionnels** testés et personnalisés (logo, couleurs, expéditeur SMTP configuré).
- [ ] **Pages légales** liées : CGV (obligatoire dans _Réglages > Avancé_), Mentions légales, Politique de confidentialité.
- [ ] **TVA et frais de port** vérifiés avec des adresses de test (France, UE, Hors UE).
- [ ] **Cache exclu** sur les pages dynamiques : `/panier/`, `/commande/`, `/mon-compte/`.
- [ ] **Sauvegardes automatiques** quotidiennes (fichiers + base de données) actives.
- [ ] **Désactiver l'option _"Demander aux moteurs de recherche de ne pas indexer ce site"_ dans WordPress**.

## 16. ## ⚖️ Avantages & Limites

### ✅ Avantages

- **Propriété totale :** Vous êtes 100 % propriétaire de vos données et de votre code.

- **Flexibilité :** Personnalisation illimitée via des thèmes (ex: _Storefront_, _Astra_, _GeneratePress_) et des hooks PHP.

- **Coût maîtrisé :** Pas de commission supplémentaire prélevée par WooCommerce sur vos ventes (hors frais bancaires).

- **SEO puissant :** Bénéficie nativement de la structure éditoriale de WordPress.

- **Communauté massive :** Documentation abondante et nombreux développeurs disponibles.

### ❌ Limites

- **Maintenance :** Les mises à jour (WordPress, thème, plugins), les sauvegardes et la sécurité sont à votre charge.

- **Performance :** Peut devenir lourd avec un très gros catalogue (> 10 000 produits) sans un hébergement optimisé et un bon système de cache.

- **Coûts cachés :** L'accumulation d'extensions premium peut vite faire monter le budget annuel.

## 17. 📚 Ressources Utiles

- 🔗 [Site Officiel WooCommerce](https://woocommerce.com)
- 🔗 [Documentation Officielle (Anglais)](https://woocommerce.comdocumentation/)
- 🔗 [Répertoire des extensions WordPress](https://wordpress.org)
- 🔗 [WooCommerce Setup Wizarde](https://woocommerce.com/document/woocommerce-setup-wizard/)
