# CollabTask

CollabTask est une application web de gestion collaborative de projets. Les utilisateurs peuvent créer des projets, collaborer selon différents rôles et organiser le travail avec des tâches.

## Fonctionnalités

- Inscription, connexion et gestion du profil
- Vérification d'adresse e-mail et réinitialisation du mot de passe
- Création et gestion de projets
- Gestion des membres avec les rôles propriétaire, gestionnaire, membre et lecteur
- API pour créer, attribuer, modifier et supprimer des tâches
- Permissions contrôlées selon le rôle de l'utilisateur et son appartenance au projet
- Documentation interactive de l'API avec Swagger

> La vérification de l'adresse e-mail est configurable et désactivée par défaut (`EMAIL_VERIFICATION_REQUIRED=false`). En développement, si aucun serveur SMTP n'est configuré, les e-mails sont affichés dans le terminal du backend.

## Technologies

- **Frontend :** React, TypeScript, Vite et Tailwind CSS
- **Backend :** Node.js, Express et TypeScript
- **Base de données :** PostgreSQL avec Prisma
- **Tests backend :** Vitest et Supertest

## Prérequis

- Node.js 20.19+ (ou 22.12+) et npm
- Docker, ou une instance PostgreSQL accessible

## Installation et démarrage

Les commandes suivantes sont à exécuter depuis la racine du dépôt.

### 1. Démarrer PostgreSQL avec Docker

```bash
docker run --name collabtask-postgres \
  -e POSTGRES_USER=collabtask \
  -e POSTGRES_PASSWORD=collabtask \
  -e POSTGRES_DB=collabtask \
  -p 5433:5432 \
  -d postgres:17-alpine
```

Si un conteneur portant déjà le nom `collabtask-postgres` existe, démarrez-le avec :

```bash
docker start collabtask-postgres
```

### 2. Configurer et démarrer le backend

Copiez le fichier d'exemple :

```bash
cp server/.env.example server/.env
```

Dans `server/.env`, renseignez `DATABASE_URL` et `JWT_ACCESS_SECRET`. Pour la base démarrée avec la commande Docker ci-dessus :

```env
DATABASE_URL="postgresql://collabtask:collabtask@localhost:5433/collabtask?schema=public"
JWT_ACCESS_SECRET="remplacez-par-une-cle-secrete-de-64-caracteres"
EMAIL_VERIFICATION_REQUIRED=false
```

Générez une clé avec `openssl rand -base64 64`. Installez les dépendances, appliquez les migrations et lancez l'API :

```bash
cd server
npm ci
npx prisma migrate deploy
npx prisma generate
npm run dev
```

L'API est disponible sur [http://localhost:3000](http://localhost:3000).

### 3. Configurer et démarrer le frontend

Dans un second terminal, depuis la racine du dépôt :

```bash
cp client/.env.example client/.env
cd client
npm ci
npm run dev
```

Le frontend est disponible sur [http://localhost:5173](http://localhost:5173). En développement, Vite transmet automatiquement les requêtes `/api` au backend.

La documentation de l'API est disponible sur [http://localhost:3000/api/docs](http://localhost:3000/api/docs).

## E-mails

Sans `SMTP_HOST`, les e-mails générés en développement — notamment les liens de vérification et de réinitialisation — sont affichés dans le terminal du backend, mais ne sont pas livrés à une boîte de réception.

Pour envoyer des e-mails, configurez `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` et `MAIL_FROM` dans `server/.env`.

Pour exiger la vérification de l'adresse e-mail avant l'accès aux projets, définissez :

```env
EMAIL_VERIFICATION_REQUIRED=true
```

## Tests et vérifications

Les tests backend nécessitent un fichier `server/.env.test` pointant vers une base PostgreSQL dédiée dont le nom se termine par `_test`. Les tests réinitialisent cette base : n'utilisez pas votre base de développement.

Exemple de configuration :

```env
NODE_ENV=test
DATABASE_URL="postgresql://collabtask:collabtask@localhost:5433/collabtask_test?schema=public"
JWT_ACCESS_SECRET="une-cle-de-test-de-64-caracteres-minimum"
BCRYPT_SALT_ROUNDS=4
```

Lancer les tests backend :

```bash
cd server
npm test
```

Construire et vérifier le frontend :

```bash
cd client
npm run build
npm run lint
```

## Structure du dépôt

```text
client/   Application web React
server/   API Express, schéma Prisma, migrations et tests
```
