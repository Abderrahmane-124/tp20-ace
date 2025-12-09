# Architecture Microservices avec Spring Cloud et RestTemplate

## 📋 Description

Application microservices pour gérer des **Clients** et leurs **Voitures**. Communication inter-services avec RestTemplate, découverte avec Eureka, et routage via Gateway.

---

## 🚀 Les 4 Microservices

### 1. **Eureka Server** - Port 8761
**Rôle** : Registre centralisé des services
- Tous les microservices s'enregistrent ici
- Permet aux services de se découvrir automatiquement
- Dashboard disponible : `http://localhost:8761`

### 2. **Gateway Service** - Port 8888
**Rôle** : Point d'entrée unique pour tous les services
- Route les requêtes vers les bons services
- URL pattern : `http://localhost:8888/{NOM-SERVICE}/{endpoint}`
- Exemple : `http://localhost:8888/SERVICE-CLIENT/api/client`

### 3. **Client Service** - Port 8081
**Rôle** : Gère les clients (CRUD)
- Base de données : `clientservicedb`
- Endpoints :
  - `GET /api/client` - Liste tous les clients
  - `GET /api/client/{id}` - Récupère un client
  - `POST /api/client` - Crée un client

### 4. **Voiture Service** - Port 8082
**Rôle** : Gère les voitures et récupère les infos des clients
- Base de données : `carservicedb`
- **Particularité** : Appelle le Client Service avec RestTemplate pour enrichir les données
- Endpoints :
  - `GET /api/car` - Liste voitures avec leurs clients
  - `GET /api/car/{id}` - Récupère une voiture avec son client

**Communication inter-services** :
```java
// Voiture Service appelle Client Service via RestTemplate
Client client = restTemplate.getForObject(
    "http://localhost:8888/SERVICE-CLIENT/api/client/" + car.getClient_id(),
    Client.class
);
```

---

## 📦 Installation

### Prérequis
- JDK 17+
- Maven
- MySQL

### Configuration MySQL
```sql
CREATE DATABASE clientservicedb;
CREATE DATABASE carservicedb;
```


---

## 🧪 Test Rapide

### Créer un client
```bash
POST http://localhost:8888/SERVICE-CLIENT/api/client
Content-Type: application/json

{
  "nom": "Ahmed",
  "age": 30
}
```

### Insérer une voiture
```sql
INSERT INTO car (brand, model, matricule, client_id) 
VALUES ('Tesla', 'Model 3', 'XYZ-789', 1);
```

### Récupérer voitures avec clients
```bash
GET http://localhost:8888/SERVICE-CAR/api/car
```

---


## 🔧 Technologies

- Spring Boot 3.5.8
- Spring Cloud 2025.0.0
- Eureka (Service Discovery)
- Spring Cloud Gateway
- RestTemplate (Communication HTTP)
- MySQL + JPA
- Lombok

---

## Cpatures d'ecran
<img width="838" height="314" alt="Screenshot 2025-12-09 150737" src="https://github.com/user-attachments/assets/18903380-f6e3-42a8-b179-0388f68310ab" />

<img width="673" height="442" alt="Screenshot 2025-12-09 155205" src="https://github.com/user-attachments/assets/b3ba9823-4bcb-42e9-aed6-976d987e9c20" />

<img width="1903" height="1050" alt="Screenshot 2025-12-09 155222" src="https://github.com/user-attachments/assets/75f8a96c-4718-4c9a-8457-ba5ed63b2b2e" />
