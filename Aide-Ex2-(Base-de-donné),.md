# Aide-mémoire – MySQL, MariaDB et nettoyage Docker

## 1. Connexion à la base de données

Depuis Ubuntu, entrer dans le conteneur MySQL :

```bash
docker exec -it ms-payroll-database sh
mysql -u payroll -p
```

Saisir le mot de passe défini dans `.env` (`payroll` par défaut).

Une fois dans MySQL (`mysql>`), sélectionner la base :

```sql
SHOW DATABASES;
USE payroll;
SHOW TABLES;
SELECT * FROM employees;
```

`USE payroll;` est indispensable si aucune base n'a été sélectionnée. Sinon, MySQL renvoie `ERROR 1046 (3D000): No database selected`.

Pour se connecter et sélectionner directement la base :

```bash
mysql -u payroll -p payroll
```

Quitter MySQL avec `EXIT;`, puis le conteneur avec `exit`.

## 2. Connexion depuis les autres conteneurs

### Microservice GET (Ubuntu)

```bash
docker exec -it -u root ms-payroll-employees-get sh
apt update
apt install -y mysql-client
mysql -h ms-payroll-database -u payroll -p payroll
```

Si `mysql-client` n'est pas disponible, essayer `default-mysql-client`.

### API Gateway (Alpine)

```bash
docker exec -it -u root ms-payroll-api-gateway sh
apk add mariadb-client
mariadb -h ms-payroll-database -u payroll -p --connect-timeout=5
```

Le client `mysql` peut également être disponible sur Alpine. Avec l'isolation réseau attendue, la connexion depuis la Gateway doit échouer, contrairement à celle depuis GET.

- `-h` : adresse ou nom du serveur.
- `-u` : utilisateur.
- `-p` : demander le mot de passe.
- `payroll` en fin de commande : base à sélectionner.

## 3. Commandes SQL utiles

Ces commandes s'exécutent dans MySQL ou MariaDB, et non dans le terminal Linux (`sh-5.1#`).

| Commande | Utilisation |
|---|---|
| `SHOW DATABASES;` | Afficher les bases disponibles. |
| `USE payroll;` | Sélectionner la base payroll. |
| `SELECT DATABASE();` | Vérifier la base sélectionnée. |
| `SHOW TABLES;` | Afficher les tables. |
| `DESCRIBE employees;` | Afficher les colonnes de la table. |
| `SELECT * FROM employees;` | Afficher tous les employés. |
| `SELECT name, role FROM employees;` | Afficher certaines colonnes. |
| `SELECT * FROM employees WHERE id = 52;` | Afficher un employé précis. |
| `SELECT COUNT(*) FROM employees;` | Compter les employés. |
| `SELECT * FROM employees LIMIT 5;` | Afficher au maximum cinq employés. |
| `EXIT;` | Quitter le client SQL. |

### Comprendre une requête

```sql
SELECT name, role FROM employees WHERE id = 52;
```

- `SELECT` : colonnes à afficher (`*` = toutes les colonnes).
- `FROM` : table dans laquelle chercher.
- `WHERE` : condition pour filtrer les résultats.
- `;` : fin de la requête.

Exemple de résultat réellement obtenu avec `SELECT * FROM employees;` :

```text
+----+---------------+----------+
| id | name          | role     |
+----+---------------+----------+
| 52 | Russel George | gardener |
+----+---------------+----------+
```

## 4. Arrêter et redémarrer les services Docker

Toujours vérifier les services avant d'en arrêter un :

```bash
docker compose ps
docker ps -a
```

| Commande | Utilisation |
|---|---|
| `docker compose stop ms-payroll-employees-get` | Arrêter uniquement GET. |
| `docker compose start ms-payroll-employees-get` | Redémarrer GET s'il existe encore. |
| `docker compose restart ms-payroll-employees-get` | Redémarrer GET. |
| `docker compose up -d ms-payroll-employees-get` | Démarrer ou recréer GET si nécessaire. |
| `docker compose stop` | Arrêter tous les services du projet sans supprimer les conteneurs. |
| `docker compose down` | Arrêter et supprimer les conteneurs et réseaux du projet, sans supprimer les volumes nommés. |
| `docker stop <conteneur>` | Arrêter un conteneur précis. |
| `docker rm <conteneur>` | Supprimer un conteneur arrêté. |

Pour un simple test de panne, utiliser `stop` puis `start`. Il n'est pas nécessaire de faire un nettoyage Docker.

## 5. Comprendre Docker prune

Les commandes `prune` nettoient les ressources inutilisées sur l'ensemble du moteur Docker, pas uniquement celles du projet Payroll.

| Commande | Ce qui est supprimé |
|---|---|
| `docker system df` | Rien : affiche l'espace disque utilisé. |
| `docker container prune` | Tous les conteneurs arrêtés. |
| `docker network prune` | Les réseaux inutilisés. |
| `docker image prune` | Les images orphelines (dangling). |
| `docker builder prune` | Le cache de build inutilisé selon les options par défaut. |
| `docker system prune` | Conteneurs arrêtés, réseaux inutilisés, images orphelines et cache de build inutilisé. |
| `docker system prune -a` | Même nettoyage, avec toutes les images non utilisées par un conteneur. |
| `docker system prune --volumes` | Même nettoyage standard, avec les volumes anonymes inutilisés. |
| `docker volume prune` | Les volumes anonymes inutilisés. |
| `docker volume prune -a` | Tous les volumes locaux inutilisés, y compris les volumes nommés. |

`-f` supprime la demande de confirmation. Éviter cette option si l'on souhaite contrôler le nettoyage.

Un conteneur arrêté peut être supprimé par `docker system prune`. Il n'est pas nécessaire d'arrêter les conteneurs qui fonctionnent pour nettoyer les ressources déjà inutilisées.

## 6. Nettoyer puis relancer le projet

Si l'objectif est de supprimer les conteneurs du projet et de nettoyer les ressources inutilisées :

```bash
docker compose ps
docker ps -a
docker system df
docker compose down
docker volume ls
docker system prune
```

Vérifier la demande de confirmation avant de répondre `y`.

Relancer ensuite le projet :

```bash
docker compose up -d --build
docker ps -a
curl -X GET localhost/api/v1/employees
```

**Attention :** `docker compose down -v` supprime notamment le volume MySQL du projet. À utiliser uniquement si l'on souhaite également perdre les données. Les clients installés manuellement dans les conteneurs sont perdus lorsque ceux-ci sont supprimés et recréés.

## Documentation

- [MySQL – Connexion et utilisation du client](https://dev.mysql.com/doc/refman/8.0/en/mysql.html)
- [MySQL – SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [MariaDB – Client](https://mariadb.com/kb/en/mariadb-command-line-client/)
- [Docker – System prune](https://docs.docker.com/reference/cli/docker/system/prune/)
- [Docker – Prune unused objects](https://docs.docker.com/engine/manage-resources/pruning/)
- [Docker – Compose down](https://docs.docker.com/reference/cli/docker/compose/down/)



