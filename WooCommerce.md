## 📝 FICHE RECAPITULATIVE WOOCOMMERCE

> **WooCommerce** est l'extension e-commerce open-source de référence pour WordPress. Elle transforme un site standard en une boutique en ligne complète capable de gérer des produits physiques, numériques, des abonnements et des réservations.

## 1. 🏗️ Architecture & Fonctionnement

Contrairement à un thème ou un constructeur de pages, WooCommerce ajoute une **couche transactionnelle** complète à WordPress :

- **Types de publications (CPT) dédiés :** `product` (Produits), `shop_order` (Commandes), `shop_coupon` (Codes promo).

- **Taxonomies propres :** Catégories de produits (`product_cat`), Étiquettes (`product_tag`), et Attributs (`pa_couleur`, `pa_taille`...).

- **Tables de base de données optimisées (HPOS) :** Le _High-Performance Order Storage_ stocke désormais les commandes dans des tables dédiées (et non plus dans `wp_posts`), garantissant rapidité et scalabilité.

- **Pages système générées automatiquement :** Boutique, Panier, Validation de commande (Checkout), Mon compte.
