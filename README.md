# Spendly

Spendly est une application web de gestion de dépenses. Chaque utilisateur crée son compte, enregistre ses dépenses, les classe par catégorie et voit son total.

Projet réalisé par Yamina dans le cadre de la formation **Développeur Web et Web Mobile** (Studi).

---

## Fonctionnalités

- Inscription et connexion (mot de passe chiffré)
- Ajout d'une dépense : titre, montant, date, catégorie
- Création d'une nouvelle catégorie directement depuis le formulaire (« Autre »)
- Liste des dépenses de l'utilisateur, filtrable par catégorie
- Total calculé automatiquement (global ou par catégorie)
- Suppression d'une dépense (avec confirmation)
- Déconnexion
- Interface responsive (ordinateur et téléphone)

---

## Technologies

| Domaine         | Outils                                                |
| --------------- | ----------------------------------------------------- |
| Back-end        | PHP 8.2 (procédural), PDO                             |
| Base de données | MySQL 8                                               |
| Front-end       | HTML, CSS, Bootstrap 5.3, Bootstrap Icons, JavaScript |
| Environnement   | Docker, Docker Compose, phpMyAdmin                    |
| Versionnement   | Git, GitHub                                           |

---

## Architecture

Le code sépare trois responsabilités, sur le principe du modèle MVC, en PHP procédural :

```
spendly/
├── public/                 Seul dossier accessible depuis le navigateur (racine web Apache)
│   ├── index.php           Accueil
│   ├── inscription.php     Traitement de l'inscription
│   ├── connexion.php       Traitement de la connexion
│   ├── depenses.php        Traitement de la page des dépenses (ajout, filtre, suppression)
│   ├── deconnexion.php     Déconnexion (POST uniquement)
│   ├── propos.php          Page À propos
│   └── assets/             CSS et images
├── libs/                   Accès aux données et outils
│   ├── config.php          Chemin du fichier de configuration
│   ├── pdo.php             Connexion à la base de données
│   ├── user.php            Requêtes sur les utilisateurs
│   ├── expense.php         Requêtes sur les dépenses
│   ├── category.php        Requêtes sur les catégories
│   └── security.php        Jeton CSRF et échappement XSS
├── templates/              Affichage
│   ├── header.php
│   ├── footer.php
│   └── pages/              Une vue par page, sans aucune requête SQL
├── projet_bdd.sql          Structure de la base et données de test
├── .env.example            Modèle du fichier de configuration
├── Dockerfile
└── docker-compose.yml
```

- **`public/`** : chaque page lit le formulaire, vérifie les données et appelle `libs/` (rôle de contrôleur).
- **`libs/`** : toutes les requêtes SQL (rôle de modèle).
- **`templates/`** : le HTML, qui affiche les données préparées par la page (rôle de vue).

---

## Base de données

Trois tables MySQL :

| Table      | Contenu                               | Contraintes                                                        |
| ---------- | ------------------------------------- | ------------------------------------------------------------------ |
| `user`     | Comptes (email, mot de passe chiffré) | Clé primaire, email unique                                         |
| `category` | Catégories de dépenses                | Clé primaire                                                       |
| `expense`  | Dépenses (titre, montant, date)       | Clés étrangères vers `user` et `category` avec `ON DELETE CASCADE` |

Le montant est stocké en `DECIMAL(15,2)`, pour éviter les erreurs d'arrondi des nombres à virgule.

---

## Sécurité

| Risque                                           | Protection mise en place                                                                         |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Injection SQL                                    | Requêtes préparées PDO avec `bindValue` partout                                                  |
| Faille XSS                                       | Toutes les données affichées passent par `htmlspecialchars` (fonction `e()`)                     |
| Faille CSRF                                      | Jeton aléatoire (`random_bytes`) dans chaque formulaire, vérifié avec `hash_equals`              |
| Accès aux dépenses d'un autre utilisateur (IDOR) | Chaque requête filtre sur l'`id_user` de la session, y compris la suppression                    |
| Pages réservées                                  | Vérification de la session avant tout affichage, redirection vers la connexion                   |
| Mots de passe                                    | `password_hash` à l'inscription, `password_verify` à la connexion, 8 caractères minimum          |
| Vol de session                                   | `session_regenerate_id` à la connexion                                                           |
| Indices sur les comptes existants                | Même message d'erreur si l'email est inconnu ou si le mot de passe est faux                      |
| Fichiers sensibles                               | Racine web dans `public/` : configuration, code et script SQL inaccessibles depuis le navigateur |
| Fuite d'informations techniques                  | Erreurs de base de données enregistrées dans les logs, message neutre à l'écran                  |
| Identifiants                                     | Stockés dans `.env.local`, ignoré par Git                                                        |
| Fichiers externes (CDN)                          | Empreinte d'intégrité (SRI) sur Bootstrap et Bootstrap Icons                                     |

---

## Installation en local

### Prérequis

- Docker Desktop
- Git

### 1. Cloner le projet

```bash
git clone https://github.com/yamina-hiziya/spendly.git
cd spendly
```

### 2. Créer le fichier de configuration

```bash
cp .env.example .env.local
```

Puis remplir `.env.local` avec les valeurs de `docker-compose.yml` :

```ini
db_name=projet_bdd
db_host=db
db_user=projet_user
db_password=projet_pass
db_port=3306
```

### 3. Lancer les conteneurs

```bash
docker compose up -d --build
```

### 4. Importer la base de données

```bash
docker exec -i spendly sh -c 'exec mysql -u root -proot projet_bdd' < projet_bdd.sql
```

### 5. Ouvrir l'application

| Service     | Adresse               |
| ----------- | --------------------- |
| Application | http://localhost:8079 |
| phpMyAdmin  | http://localhost:8078 |

Créez ensuite un compte depuis la page **Inscription**.

> Si le port 3308 est déjà utilisé par un autre projet, arrêtez le conteneur concerné (`docker stop nom_du_conteneur`) ou changez le port dans `docker-compose.yml`.

---

## Commandes utiles

```bash
# arrêter les conteneurs
docker compose down

# exporter la base après une modification
docker exec spendly sh -c 'exec mysqldump -u root -proot --no-tablespaces projet_bdd' > projet_bdd.sql

# vérifier la syntaxe d'un fichier PHP
docker exec projet_web php -l /var/www/html/public/depenses.php
```

---

## Améliorations possibles

- Modifier une dépense
- Catégories propres à chaque utilisateur
- Graphique de répartition des dépenses par catégorie
- Filtre par période (mois, année)
- Export CSV
