# GreenScore - Application de Recyclage Intelligent

GreenScore est une application mobile de recyclage intelligent qui permet de classifier automatiquement les déchets et de récompenser les utilisateurs avec des points. Ces points peuvent être utilisés pour acheter des produits via une marketplace intégrée.

## 🌍 Description

GreenScore encourage les utilisateurs à participer activement au recyclage en offrant un système de récompense basé sur:
- **Classification automatique des déchets**: Identification intelligente des types de déchets
- **Système de points**: Accumulation de points pour chaque action de recyclage
- **Marketplace intégrée**: Utiliser les points pour acheter des produits écologiques
- **Profil utilisateur**: Suivi des statistiques et historique de recyclage
- **Gestion des commandes**: Parcourir, acheter et suivre les commandes

## ✨ Fonctionnalités principales

### 1. **Authentification & Profil**
- Inscription et connexion sécurisées
- Profil utilisateur avec informations personnelles
- Génération de QR code pour l'authentification (JWT token)
- Édition du profil utilisateur

### 2. **Marketplace des produits**
- Catalogue de produits écologiques
- Recherche et filtrage par catégorie
- Affichage des images des produits avec base URL API
- Pagination automatique
- Détails des produits

### 3. **Panier d'achat**
- Ajout/suppression de produits
- Gestion des quantités
- Affichage des images de produits avec base URL API
- Calcul du total

### 4. **Système de commandes**
- Passage de commandes avec adresse de livraison
- Suivi des commandes par statut (Pending, Accepted, Rejected)
- Historique complet des commandes
- Détails des commandes avec articles et points

### 5. **Points & Récompenses**
- Accumulation de points lors des achats
- Points affichés dans le profil utilisateur
- Rédemption via la marketplace

## 🚀 Démarrage rapide

### Prérequis
- Flutter SDK (version 3.8.0 ou supérieure)
- Dart SDK
- Un émulateur ou appareil mobile Android/iOS
- Backend API actif

### Installation

1. **Cloner le projet**
```bash
git clone https://github.com/MontassarTayachi/greenscore_app.git
cd greenscore_app
```

2. **Installer les dépendances**
```bash
flutter pub get
```

3. **Configuration de l'environnement**
Créer un fichier `.env` à la racine du projet:
```
API_BASE_URL=http://192.168.1.24:3000
API_JWT_TOKEN=your_jwt_token_here
```

4. **Lancer l'application**
```bash
flutter run
```

## 📱 Architecture

### Structure du projet
```
lib/
├── main.dart                          # Point d'entrée
├── models/
│   ├── user.dart                     # Modèle utilisateur
│   ├── product.dart                  # Modèle produit
│   ├── cart_item.dart                # Modèle article panier
│   ├── order.dart                    # Modèle commande
│   └── order_response.dart           # Réponses API
├── services/
│   ├── auth_service.dart             # Authentification
│   ├── cart_service.dart             # Gestion panier
│   ├── product_api_service.dart      # Produits API
│   └── order_service.dart            # Commandes
├── screens/
│   ├── splash_screen.dart            # Écran de démarrage
│   ├── login_screen.dart             # Connexion
│   ├── register_screen.dart          # Inscription
│   ├── product_list_screen.dart      # Liste produits
│   ├── cart_screen.dart              # Panier (avec base URL images)
│   ├── checkout_screen.dart          # Paiement
│   ├── profile_screen.dart           # Profil + QR code
│   ├── edit_profile_screen.dart      # Édition profil
│   ├── my_orders_screen.dart         # Mes commandes
│   └── order_details_screen.dart     # Détails commande
└── widgets/
    ├── product_card.dart             # Carte produit
    └── product_search_field.dart     # Champ recherche
```

### Services clés

#### AuthService
- Gestion de l'authentification
- Stockage et récupération des tokens JWT
- Cache utilisateur local

#### CartService
- Gestion du panier via SharedPreferences
- CRUD sur les articles

#### ProductApiService
- Requêtes API pour les produits
- Pagination et recherche
- Base URL pour les images

#### OrderService
- Création de commandes
- Récupération des commandes
- Détails des commandes

## 🔐 Sécurité

- **JWT Authentication**: Les tokens sont stockés localement et inclus dans chaque requête
- **SharedPreferences**: Stockage local sécurisé des données utilisateur
- **HTTPS**: Recommandé en production
- **Validation**: Validation des entrées utilisateur

## 🎨 Design

- Material Design 3
- Gradients verts écologiques
- Interface intuitive et responsive
- Icônes Material

## 📊 Flux utilisateur

```
Splash Screen
    ↓
Login/Register
    ↓
Product List (Marketplace)
    ├→ Product Details
    ├→ Add to Cart
    └→ View Cart
        ├→ Checkout
        ├→ Order Confirmation
        └→ My Orders
    
Profile
├→ View Profile
├→ Show QR Code (JWT)
├→ Edit Profile
└→ Logout
```

## 🔌 Intégration API

Toutes les requêtes incluent le header:
```
Authorization: Bearer <JWT_TOKEN>
```

### Endpoints principaux
- `POST /api/users/register` - Inscription
- `POST /api/users/login` - Connexion
- `GET /api/users/profile` - Profil utilisateur
- `PUT /api/users/profile` - Mise à jour profil
- `GET /api/products` - Liste des produits
- `POST /api/orders` - Créer une commande
- `GET /api/orders` - Mes commandes
- `GET /api/orders/:id` - Détails commande

## 🛠️ Dépendances principales

```yaml
flutter: ^3.8.0
http: ^1.2.2
shared_preferences: ^2.3.2
flutter_dotenv: ^5.1.0
```

## 📝 Notes importants

### Images de produits
- Les URLs d'images utilisent la base API
- Méthode `_getFullImageUrl()` dans CartScreen
- Support des URLs complètes et relatives
- Gestion des erreurs avec placeholder

### Génération QR Code
- JWT token encodé en QR code
- Utilise l'API publique QR Server
- Accessible depuis le ProfileScreen
- Dialog avec affichage du QR code

### Gestion des commandes
- Statuts: Pending, Accepted, Rejected
- Pagination des commandes
- Badge de statut avec couleurs différentes

## 🐛 Troubleshooting

### Problèmes courants

**Images ne s'affichent pas dans le panier**
- Vérifier que le `baseUrl` de l'API est correct
- Consulter les logs pour les erreurs de requête

**Erreur d'authentification**
- Vérifier que le token n'a pas expiré
- Se reconnecter si nécessaire

**Commandes ne chargent pas**
- Vérifier la connexion réseau
- Vérifier que le token est valide

## 📧 Support & Contact

Pour les problèmes ou suggestions, veuillez contacter l'équipe de développement.

## 📄 License

Ce projet est sous license [à définir].

---

**Versions**
- v1.0.0 - Version initiale avec :
  - ✅ Authentification
  - ✅ Marketplace
  - ✅ Panier avec images API
  - ✅ Système de commandes
  - ✅ Profil avec QR code JWT
  - ✅ Gestion des points
