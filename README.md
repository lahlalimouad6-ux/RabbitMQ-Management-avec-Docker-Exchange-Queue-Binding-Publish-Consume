# 🐇 RabbitMQ Management avec Docker

> Prise en main de **RabbitMQ** exécuté dans un conteneur **Docker** : création d'un *Exchange*, d'une *Queue*, d'un *Binding*, puis *Publish* et *Consume* d'un message via l'interface web de gestion (Management UI).

![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4.4.2-FF6600?logo=rabbitmq&logoColor=white)
![Erlang](https://img.shields.io/badge/Erlang-29.2-A90533?logo=erlang&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Desktop-2496ED?logo=docker&logoColor=white)

---

## 📖 Description

Ce mini-projet montre comment lancer un broker **RabbitMQ** avec **Docker** et manipuler ses concepts fondamentaux depuis l'interface web :

| Concept | Rôle |
|---|---|
| **Exchange** | Reçoit les messages des producteurs et les route vers les queues |
| **Queue** | Stocke les messages en attendant qu'un consommateur les récupère |
| **Binding** | Lien (règle de routage) entre un exchange et une queue |
| **Publish** | Envoi d'un message vers un exchange |
| **Consume / Get** | Lecture d'un message depuis une queue |

Éléments créés dans ce projet :

- **Exchange** : `2iteExchange` (type `direct`, durable)
- **Queue** : `2iteQueue` (type `classic`, durable)
- **Message** : `Hi I'm Mouad from RabbitMQ WebUI`

---

## 🚀 Démarrage rapide

### Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé et démarré

### Lancer RabbitMQ

```bash
docker run -d --name rabbit-server \
  --hostname rabbit \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:management
```

| Port | Usage |
|---|---|
| `5672` | Protocole AMQP (applications clientes) |
| `15672` | Interface web de gestion |

### Accéder à l'interface

Ouvrir 👉 **http://localhost:15672**

- **Utilisateur** : `guest`
- **Mot de passe** : `guest`

> ⚠️ Les identifiants `guest/guest` ne sont à utiliser qu'en local, jamais en production.

---

## 🖼️ Étapes en images

### 1️⃣ Conteneur RabbitMQ dans Docker Desktop

Le conteneur `rabbit-server` est en cours d'exécution (pastille verte) et expose le port `15672` pour l'interface de gestion.

![Docker Desktop](screenshots/01-docker-desktop.png)

### 2️⃣ Vue d'ensemble (Overview)

Après connexion, la page **Overview** affiche l'état du nœud `rabbit@rabbit` : version de RabbitMQ (4.4.2), Erlang (29.2), mémoire, espace disque, uptime et nombre de cœurs.

![Overview](screenshots/02-overview.png)

### 3️⃣ Création de l'Exchange

Dans l'onglet **Exchanges**, on crée l'exchange `2iteExchange` de type **direct**, avec la durabilité **Durable**.

![Exchanges](screenshots/03-exchanges.png)

### 4️⃣ Création de la Queue

Dans l'onglet **Queues and Streams**, on crée la queue `2iteQueue` de type **Classic**, **Durable**. Elle contient ici 1 message prêt (*Ready*).

![Queues](screenshots/04-queues.png)

### 5️⃣ Binding, Publish et Get message

Depuis la page de la queue :

1. **Bindings** : liaison entre `2iteExchange` et `2iteQueue`
2. **Publish message** : envoi d'un message vers l'exchange
3. **Get messages** : lecture du message dans la queue

Le message reçu contient le payload `Hi I'm Mouad from RabbitMQ WebUI` (32 octets, `delivery_mode: 2` = message persistant).

![Get message](screenshots/05-get-message.png)

---

## 🔄 Schéma du flux

```
 Producer ──► [ 2iteExchange ] ──binding──► [ 2iteQueue ] ──► Consumer
   (Publish)      (direct)                    (classic)        (Get / Consume)
```

---

## 🛠️ Commandes utiles

```bash
# Voir les logs du conteneur
docker logs -f rabbit-server

# Arrêter / redémarrer le conteneur
docker stop rabbit-server
docker start rabbit-server

# Supprimer le conteneur
docker rm -f rabbit-server

# Lister les queues depuis le conteneur
docker exec rabbit-server rabbitmqctl list_queues
```

---

## 📚 Ressources

- [Documentation officielle RabbitMQ](https://www.rabbitmq.com/docs)
- [Tutoriels RabbitMQ](https://www.rabbitmq.com/tutorials)
- [Image Docker officielle](https://hub.docker.com/_/rabbitmq)

---

## 👤 Auteur

**Mouad Lahlali** — [@lahlalimouad6-ux](https://github.com/lahlalimouad6-ux)
