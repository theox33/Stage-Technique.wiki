# API Configurateur Grand-Compte

_Documentation technique de la partie configurateur/Grand-Compte du Back-office._

## Structure

![Untitled](https://github.com/user-attachments/assets/e09e5e9d-b387-4967-82b1-ff2837c9157a)

## **Introduction**

Le Back-office sert d’API entre une base de données configurateur grand compte et le Configurateur. Elle permet la gestion des configurations/modèles pour les clients grand compte. Elle est représentée sous forme d’’API REST.

## **Endpoints ( Controller )**

### **1. Récupérer toutes les configurations grand compte**

**URI:** **`GET /grand-compte/configurations`**

**Description:** Récupère toutes les configurations grand compte disponibles dans la base.

**Réponse:** Un tableau JSON contenant les détails de toutes les configurations grand compte.

### **2. Créer une nouvelle configuration grand compte**

**URI:** **`POST /grand-compte/configurations`**

**Description:** Crée une nouvelle configuration grand compte.

**Paramètres requis:**

- **`name`** (string): Le nom de la configuration.
- **`logo`** (string): Le lien vers le logo de la configuration.
- **`version`** (string): La version de la configuration.
- **`epackVersion`** (int): La version d'Epack associée à la configuration.
- **`parameters`** (array): Les paramètres de la configuration.

**Réponse:** Les détails de la nouvelle configuration grand compte créée.

### **3. Afficher les détails d'une configuration grand compte**

**URI:** **`GET /grand-compte/configurations/{id}`**

**Description:** Récupère les détails d'une configuration grand compte spécifique.

**Paramètres requis:**

- **`id`** (integer): L'identifiant de la configuration grand compte.

**Réponse:** Les détails de la configuration grand compte spécifiée.

### **4. Mettre à jour une configuration grand compte**

**URI:** **`PUT /grand-compte/configurations/{id}`**

**Description:** Met à jour une configuration grand compte existante.

**Paramètres requis:**

- **`id`** (integer): L'identifiant de la configuration grand compte à mettre à jour.
- **`name`** (string): Le nouveau nom de la configuration (optionnel).
- **`logo`** (string): Le nouveau lien vers le logo de la configuration (optionnel).
- **`version`** (string): La nouvelle version de la configuration (optionnel).
- **`epackVersion`** (int): La nouvelle version d'Epack associée à la configuration (optionnel).
- **`parameters`** (array): Les nouveaux paramètres de la configuration (optionnel).

**Réponse:** Les détails de la configuration grand compte mise à jour.

### **5. Dupliquer une configuration grand compte**

**URI:** **`POST /grand-compte/configurations/duplicate`**

**Description:** Duplique une configuration grand compte existante.

**Paramètres requis:**

- **`groupId`** (integer): L'identifiant du groupe de la configuration grand compte à dupliquer.

**Réponse:** Les détails de la nouvelle configuration grand compte dupliquée.

### **6. Supprimer une configuration grand compte**

**URI:** **`DELETE /grand-compte/configurations/{id}`**

**Description:** Supprime une configuration grand compte existante.

**Paramètres requis:**

- **`id`** (integer): L'identifiant de la configuration grand compte à supprimer.

**Réponse:** Aucune donnée n'est renvoyée (statut 204 No Content).

## **Modèles de données ( Entity )**

### **ConfigurationGrandCompte**

| Champ | Type | Description |
|-------|------|-------------|
| id | integer | Identifiant unique de la configuration |
| groupId | integer | Identifiant du groupe de la configuration |
| name | string | Nom de la configuration |
| logo | string | Lien vers le logo de la configuration |
| version | string | Version de la configuration |
| status | string (enum) | Statut de la configuration (pending, published, archived) |
| language | string (enum) | Langue de la configuration (FR, EN, etc.) |
| publishedAt | datetime | Date de publication de la configuration |
| lockType | string (enum) | Type de verrouillage de la configuration |
| epackVersion | integer | Version d'Epack associée à la configuration |
| parameters | array | Paramètres de la configuration |

## **Enumérations ( Entity )**

### **ConfigurationGrandCompteLanguage**

- FR: Français
- EN: Anglais
- DE: Allemand
- IT: Italien
- PT: Portugais
- ES: Espagnol

### **ConfigurationGrandCompteLockType**

- none: Aucun verrouillage
- modules_deletion: Verrouillage de suppression de modules
- modules_addition: Verrouillage d'ajout de modules
- full: Verrouillage complet

### **ConfigurationGrandCompteStatus**

- pending: En attente
- published: Publié
- archived: Archivé

### Collection Postman :

[API_CONFIGURATION_GRANDS_COMPTES.postman_collection.json](uploads/a9624e6b7c45ed4187e14c74cdfca8bb/API_CONFIGURATION_GRANDS_COMPTES.postman_collection.json)
