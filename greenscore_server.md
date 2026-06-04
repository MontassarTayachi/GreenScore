# Web Service API - Express + MongoDB

## Installation

### Prérequis
- Node.js (v14 ou supérieur)
- MongoDB (local ou cloud)

### Étapes d'installation

1. Installer les dépendances:
```bash
npm install
```

2. Configurer les variables d'environnement dans `.env`:
```
MONGODB_URI=mongodb://localhost:27017/web-service-db
PORT=3000
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development
```

3. Démarrer le serveur:
```bash
# Mode développement
npm run dev

# Mode production
npm start
```

Le serveur démarrera sur `http://localhost:3000`

---

## API Endpoints

### 📝 Gestion des Utilisateurs

#### 1. Inscription (Register)
```
POST /api/users/register
Content-Type: application/json

{
  "name": "Jean Dupont",
  "identifier": "jean.dupont@email.com",
  "password": "password123",
  "phone": "+33612345678"
}
```

**Réponse:**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Jean Dupont",
    "identifier": "jean.dupont@email.com",
    "phone": "+33612345678",
    "points": 0
  }
}
```

---

#### 2. Connexion (Login)
```
POST /api/users/login
Content-Type: application/json

{
  "identifier": "jean.dupont@email.com",
  "password": "password123"
}
```

**Réponse:**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Jean Dupont",
    "identifier": "jean.dupont@email.com",
    "phone": "+33612345678",
    "points": 0
  }
}
```

---

#### 3. Obtenir le profil utilisateur
```
GET /api/users/profile
Authorization: Bearer <token>
```

**Réponse:**
```json
{
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Jean Dupont",
    "identifier": "jean.dupont@email.com",
    "phone": "+33612345678",
    "points": 0
  }
}
```

---

#### 4. Modifier le profil utilisateur
```
PUT /api/users/profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Jean Dupont Nouveau",
  "phone": "+33612345678"
}
```

---

#### 5. Obtenir tous les utilisateurs
```
GET /api/users
```

---

#### 6. Ajouter des points à un utilisateur
```
PUT /api/users/:id/points
Content-Type: application/json

{
  "points": 10
}
```

---

#### 7. Supprimer un utilisateur
```
DELETE /api/users/:id
Authorization: Bearer <token>
```

---

### 🛍️ Gestion des Produits

#### 1. Créer un produit

**Avec fichier image:**
```
POST /api/products
Content-Type: multipart/form-data

- productName: "Laptop Pro"
- price: 999.99
- description: "Un excellent laptop"
- stock: 50
- category: "Électronique"
- image: <fichier image>
```

**Avec lien image:**
```
POST /api/products
Content-Type: application/json

{
  "productName": "Laptop Pro",
  "price": 999.99,
  "imageLink": "https://example.com/image.jpg",
  "description": "Un excellent laptop",
  "stock": 50,
  "category": "Électronique"
}
```

**Réponse:**
```json
{
  "message": "Product created successfully",
  "product": {
    "_id": "507f1f77bcf86cd799439012",
    "productName": "Laptop Pro",
    "price": 999.99,
    "imageLink": "/uploads/1234567890.jpg",
    "description": "Un excellent laptop",
    "stock": 50,
    "category": "Électronique",
    "createdAt": "2024-03-27T10:00:00.000Z",
    "updatedAt": "2024-03-27T10:00:00.000Z"
  }
}
```

---

#### 2. Obtenir tous les produits
```
GET /api/products
```

---

#### 3. Obtenir les produits avec filtres

**Par prix:**
```
GET /api/products?minPrice=100&maxPrice=1000
```

**Par catégorie:**
```
GET /api/products?category=Électronique
```

**Par recherche:**
```
GET /api/products?search=Laptop
```

**Combiné:**
```
GET /api/products?minPrice=100&maxPrice=1000&category=Électronique&search=Pro
```

**Réponse:**
```json
{
  "count": 5,
  "products": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "productName": "Laptop Pro",
      "price": 999.99,
      "imageLink": "/uploads/1234567890.jpg",
      "description": "Un excellent laptop",
      "stock": 50,
      "category": "Électronique",
      "createdAt": "2024-03-27T10:00:00.000Z",
      "updatedAt": "2024-03-27T10:00:00.000Z"
    }
  ]
}
```

---

#### 4. Obtenir un produit par ID
```
GET /api/products/:id
```

---

#### 5. Modifier un produit
```
PUT /api/products/:id
Content-Type: multipart/form-data

- productName: "Laptop Pro Max"
- price: 1299.99
- description: "Le meilleur laptop"
- stock: 100
- category: "Électronique"
- image: <fichier image> (optionnel)
```

---

#### 6. Supprimer un produit
```
DELETE /api/products/:id
```

---

#### 7. Obtenir les produits par catégorie
```
GET /api/products/category/:category
```

Exemple:
```
GET /api/products/category/Électronique
```

---

## 📦 Gestion des Commandes

### 1. Créer une commande
```
POST /api/orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "products": [
    {
      "product": "507f1f77bcf86cd799439012",
      "quantity": 2
    },
    {
      "product": "507f1f77bcf86cd799439013",
      "quantity": 1
    }
  ],
  "address": "123 Rue de la Paix, 75000 Paris, France"
}
```

**Réponse:**
```json
{
  "message": "Order created successfully",
  "order": {
    "_id": "507f1f77bcf86cd799439020",
    "user": {
      "_id": "507f1f77bcf86cd799439001",
      "name": "Jean Dupont",
      "identifier": "jean@email.com",
      "points": 370
    },
    "products": [
      {
        "product": {
          "_id": "507f1f77bcf86cd799439012",
          "productName": "Laptop Pro",
          "price": 999.99
        },
        "quantity": 2
      }
    ],
    "totalPoints": 130,
    "address": "123 Rue de la Paix, 75000 Paris, France",
    "status": "pending",
    "date": "2026-03-28T10:30:00.000Z",
    "createdAt": "2026-03-28T10:30:00.000Z",
    "updatedAt": "2026-03-28T10:30:00.000Z"
  }
}
```

**Notes:**
- Les points sont déduits immédiatement
- Le statut initial est `pending`
- `totalPoints` = somme de (prix × quantité) pour chaque produit

---

### 2. Obtenir mes commandes
```
GET /api/orders/my-orders
Authorization: Bearer <token>
```

**Query Parameters (optionnels):**
- `status` - Filtrer par statut (`pending`, `accepted`, `rejected`)
- `page` - Numéro de page (défaut: 1)
- `limit` - Résultats par page (défaut: 10)

**Exemples:**
```
GET /api/orders/my-orders?status=pending
GET /api/orders/my-orders?page=2&limit=5
```

**Réponse:**
```json
{
  "message": "Your orders retrieved successfully",
  "total": 5,
  "page": 1,
  "limit": 10,
  "pages": 1,
  "orders": [...]
}
```

---

### 3. Obtenir une commande par ID
```
GET /api/orders/:id
Authorization: Bearer <token>
```

**Permissions:**
- Propriétaire de la commande
- OU administrateur

---

### 4. Obtenir toutes les commandes (Admin)
```
GET /api/orders
Authorization: Bearer <admin_token>
```

**Query Parameters (optionnels):**
- `status` - Filtrer par statut
- `page` - Numéro de page (défaut: 1)
- `limit` - Résultats par page (défaut: 10)

**Réponse:**
```json
{
  "message": "Orders retrieved successfully",
  "total": 42,
  "page": 1,
  "limit": 10,
  "pages": 5,
  "orders": [...]
}
```

---

### 5. Accepter une commande (Admin)
```
PUT /api/orders/:id/accept
Authorization: Bearer <admin_token>
```

**Réponse:**
```json
{
  "message": "Order accepted successfully",
  "order": {
    "_id": "507f1f77bcf86cd799439020",
    "status": "accepted",
    ...
  }
}
```

---

### 6. Refuser une commande (Admin)
```
PUT /api/orders/:id/reject
Authorization: Bearer <admin_token>
```

**Réponse:**
```json
{
  "message": "Order rejected successfully. 130 points refunded to user.",
  "order": {
    "_id": "507f1f77bcf86cd799439020",
    "status": "rejected",
    ...
  }
}
```

**Notes:**
- Les points sont automatiquement remboursés
- L'utilisateur peut créer une nouvelle commande

---

## Exemple d'utilisation avec curl

### Inscription
```bash
curl -X POST http://localhost:3000/api/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jean Dupont",
    "identifier": "jean@email.com",
    "password": "password123"
  }'
```

### Connexion
```bash
curl -X POST http://localhost:3000/api/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "jean@email.com",
    "password": "password123"
  }'
```

### Créer un produit avec image
```bash
curl -X POST http://localhost:3000/api/products \
  -F "productName=Laptop" \
  -F "price=999.99" \
  -F "stock=50" \
  -F "category=Électronique" \
  -F "image=@/path/to/image.jpg"
```

### Obtenir les produits avec filtrage
```bash
curl "http://localhost:3000/api/products?minPrice=100&maxPrice=1000&category=Électronique"
```

### Créer une commande
```bash
curl -X POST http://localhost:3000/api/orders \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "products": [
      {
        "product": "507f1f77bcf86cd799439012",
        "quantity": 2
      }
    ],
    "address": "123 Rue de la Paix, 75000 Paris, France"
  }'
```

### Obtenir mes commandes
```bash
curl -X GET http://localhost:3000/api/orders/my-orders \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

### Obtenir toutes les commandes (Admin)
```bash
curl -X GET http://localhost:3000/api/orders \
  -H "Authorization: Bearer <ADMIN_TOKEN>"
```

### Accepter une commande (Admin)
```bash
curl -X PUT http://localhost:3000/api/orders/507f1f77bcf86cd799439020/accept \
  -H "Authorization: Bearer <ADMIN_TOKEN>"
```

### Refuser une commande (Admin)
```bash
curl -X PUT http://localhost:3000/api/orders/507f1f77bcf86cd799439020/reject \
  -H "Authorization: Bearer <ADMIN_TOKEN>"
```

---

## Structure de la base de données

### Utilisateur (User)
```json
{
  "_id": ObjectId,
  "name": String,
  "identifier": String (unique),
  "password": String (hashé),
  "phone": String,
  "points": Number,
  "createdAt": Date,
  "updatedAt": Date
}
```

### Produit (Product)
```json
{
  "_id": ObjectId,
  "productName": String,
  "price": Number,
  "imageLink": String,
  "description": String,
  "stock": Number,
  "category": String,
  "createdAt": Date,
  "updatedAt": Date
}
```

### Commande (Order)
```json
{
  "_id": ObjectId,
  "user": ObjectId (ref: User),
  "products": [
    {
      "product": ObjectId (ref: Product),
      "quantity": Number
    }
  ],
  "totalPoints": Number,
  "address": String,
  "status": String ("pending" | "accepted" | "rejected"),
  "date": Date,
  "createdAt": Date,
  "updatedAt": Date
}
```

---

## Fonctionnalités

✅ **Authentification** - Inscription et connexion avec JWT
✅ **Gestion utilisateurs** - CRUD complet pour les utilisateurs
✅ **Système de points** - Ajouter/gérer les points utilisateur
✅ **Gestion produits** - CRUD complet pour les produits
✅ **Upload d'images** - Support du téléchargement d'images pour les produits
✅ **Filtrage avancé** - Filtrer par prix, catégorie, recherche
✅ **Validation** - Validation des données à l'entrée
✅ **Sécurité** - Hachage des mots de passe, tokens JWT
✅ **Gestion des commandes** - Création, acceptation et refus de commandes
✅ **Système de points avancé** - Déduction et remboursement automatiques
✅ **Permissions** - Gestion des rôles utilisateur/admin
✅ **Pagination** - Pagination des listes de commandes

---

## Variables d'environnement

```env
MONGODB_URI=mongodb://localhost:27017/web-service-db  # URI de connexion MongoDB
PORT=3000                                              # Port du serveur
JWT_SECRET=your_jwt_secret_key_here                   # Clé secrète pour JWT
NODE_ENV=development                                   # Environnement (development/production)
ADMIN_IDS=user_id_1,user_id_2                         # IDs des administrateurs (commandes)
```

---

## Notes importantes

- Les mots de passe sont hachés avec bcrypt
- Les tokens JWT expirent après 7 jours
- Les images uploadées sont stockées dans le dossier `uploads/`
- **Commandes:** Les points sont déduits immédiatement lors de la création
- **Admin:** Configurer `ADMIN_IDS` dans `.env` pour gérer les commandes (format: IDs séparés par des virgules)
- **Remboursement:** Les points sont remboursés uniquement si la commande est explicitement rejetée
- **Pagination:** Disponible sur les listes de commandes (page, limit)

---

## Documentation complète

- 📖 [ORDERS_DOCUMENTATION.md](./ORDERS_DOCUMENTATION.md) - Documentation détaillée de l'API Orders
- 🎯 [ORDERS_PRACTICAL_GUIDE.md](./ORDERS_PRACTICAL_GUIDE.md) - Guide pratique avec exemples complets
- 📮 [postman_orders_collection.json](./postman_orders_collection.json) - Collection Postman pour tester

---

## Troubleshooting

### Erreur de connexion MongoDB
- Vérifiez que MongoDB est en cours d'exécution
- Vérifiez le URI dans `.env`
- Assurez-vous que la base de données existe

### Erreur d'authentification
- Vérifiez que le token est inclus dans le header `Authorization: Bearer <token>`
- Vérifiez que le token n'a pas expiré

### Erreur d'upload d'image
- Vérifiez le format de l'image (jpeg, jpg, png, gif)
- Vérifiez la taille de l'image (max 5MB)
- Assurez-vous que le dossier `uploads/` existe

### Erreur de commande
- Vérifiez que vous avez assez de points
- Vérifiez que les produits existent
- Vérifiez que le stock est suffisant
- Pour les actions admin, vérifiez que votre ID est dans `ADMIN_IDS` du `.env`

---

Bon développement! 🚀
