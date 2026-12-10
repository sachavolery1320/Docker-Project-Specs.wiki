<html>
<body>
<!--StartFragment--><h1><span>Problème 1 – Segmentation et isolation des réseaux Docker</span></h1><h2><span>1. Analyse du problème</span></h2><p><span>Dans la configuration initiale du projet Payroll, tous les conteneurs étaient connectés au même réseau Docker nommé </span><code><span>backend</span></code><span>.</span></p><p><span>L'objectif est de séparer les différents composants de l'application afin que l'API Gateway ne puisse pas communiquer directement avec la base de données MySQL, tout en conservant le bon fonctionnement de l'application.</span></p><h2><span>2. Réflexion et recherche d'une solution</span></h2><p><span>Avant de commencer les modifications, nous avons réfléchi sur papier à l'architecture que nous souhaitions mettre en place.</span></p><p><span>Nous avons identifié les communications nécessaires :</span></p><ul><li><p><span>Le client doit pouvoir accéder à l'API Gateway.</span></p></li><li><p><span>L'API Gateway doit pouvoir communiquer avec les microservices.</span></p></li><li><p><span>Les microservices doivent pouvoir communiquer avec MySQL.</span></p></li><li><p><span>L'API Gateway et MySQL ne doivent pas pouvoir communiquer directement entre eux.</span></p></li></ul><p><span>Nous avons ensuite consulté la documentation officielle de Docker pour comprendre comment créer plusieurs réseaux et connecter un conteneur à plusieurs réseaux simultanément.</span></p><p><span>Nous avons choisi de mettre en place trois réseaux :</span></p>
Réseau | Utilisation
-- | --
gateway | Réseau dédié à l'API Gateway
backend | Communication entre l'API Gateway et les microservices
db | Communication entre les microservices et MySQL

<h2><span>10. Conclusion</span></h2><p><span>La mise en place de trois réseaux Docker permet de séparer les différents composants de l'application et d'isoler les communications directes entre la base de données et l'API Gateway.</span></p><p><span>Les microservices restent connectés aux deux réseaux nécessaires au fonctionnement de l'application.</span></p><p><span>L'ensemble de la configuration est centralisé dans le fichier Docker Compose, ce qui permet de reproduire facilement l'infrastructure.</span></p><h2><span>11. Documentation utilisée</span></h2><ul><li><p><a href="https://docs.docker.com/compose/how-tos/networking/"><span>Docker – Networking in Compose</span></a></p></li><li><p><a href="https://docs.docker.com/reference/compose-file/networks/"><span>Docker – Networks</span></a></p></li><li><p><a href="https://docs.docker.com/reference/compose-file/networks/#internal"><span>Docker – Internal</span></a></p></li><li><p><a href="https://docs.docker.com/engine/network/drivers/bridge/"><span>Docker – Bridge network driver</span></a></p></li><li><p><a href="https://docs.docker.com/reference/compose-file/fragments/"><span>Docker – Fragments</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/compose/up/"><span>Docker – Compose up</span></a></p></li><li><p><a href="https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html"><span>MySQL – Client</span></a></p></li><li><p><a href="https://curl.se/docs/manpage.html"><span>curl – Documentation</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Problème 1 – Segmentation et isolation des réseaux Docker

## 1. Analyse du problème

Dans la configuration initiale du projet Payroll, tous les conteneurs étaient connectés au même réseau Docker nommé `backend`.

L'objectif est de séparer les différents composants de l'application afin que l'API Gateway ne puisse pas communiquer directement avec la base de données MySQL, tout en conservant le bon fonctionnement de l'application.

## 2. Réflexion et recherche d'une solution

Avant de commencer les modifications, nous avons réfléchi sur papier à l'architecture que nous souhaitions mettre en place.

Nous avons identifié les communications nécessaires :

- Le client doit pouvoir accéder à l'API Gateway.
- L'API Gateway doit pouvoir communiquer avec les microservices.
- Les microservices doivent pouvoir communiquer avec MySQL.
- L'API Gateway et MySQL ne doivent pas pouvoir communiquer directement entre eux.

Nous avons ensuite consulté la documentation officielle de Docker pour comprendre comment créer plusieurs réseaux et connecter un conteneur à plusieurs réseaux simultanément.

Nous avons choisi de mettre en place trois réseaux :

| Réseau | Utilisation |
|---|---|
| gateway | Réseau dédié à l'API Gateway |
| backend | Communication entre l'API Gateway et les microservices |
| db | Communication entre les microservices et MySQL |

Documentation : [[Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)](https://docs.docker.com/compose/how-tos/networking/)

## 3. Architecture souhaitée

Les microservices doivent appartenir à deux réseaux différents afin de pouvoir recevoir les requêtes de l'API Gateway et accéder à la base de données.

| Conteneur | gateway | backend | db |
|---|:---:|:---:|:---:|
| API Gateway | Oui | Oui | Non |
| GET | Non | Oui | Oui |
| POST | Non | Oui | Oui |
| PUT | Non | Oui | Oui |
| DELETE | Non | Oui | Oui |
| MySQL | Non | Non | Oui |

L'API Gateway et MySQL ne partagent ainsi aucun réseau Docker.

*Insérer le schéma de l'architecture.*

## 4. Fonctionnement des réseaux Docker

### Driver bridge

Le driver `bridge` permet de créer un réseau virtuel sur lequel les conteneurs peuvent communiquer entre eux. L'utilisation de plusieurs réseaux permet de séparer les différents composants de notre application.

Documentation : [[Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)](https://docs.docker.com/engine/network/drivers/bridge/)

### Paramètre internal

Dans la documentation Docker, nous avons également identifié le paramètre `internal: true`.

Ce paramètre permet d'isoler un réseau de l'extérieur. Il est particulièrement intéressant pour le réseau `db`, car la base de données n'a pas besoin d'accéder à Internet.

Les conteneurs connectés à ce réseau peuvent toujours communiquer entre eux.

Documentation : [[Docker – Internal](https://docs.docker.com/reference/compose-file/networks/#internal)](https://docs.docker.com/reference/compose-file/networks/#internal)

## 5. Modification du fichier Docker Compose

Nous modifions directement le fichier Docker Compose afin de conserver notre configuration lors des prochains déploiements.

```bash
nano docker-compose.yaml
```

### Déclaration des réseaux

À la fin du fichier, dans la section `networks`, nous déclarons les trois réseaux.

```yaml
networks:
  backend:
    driver: bridge
  gateway:
    driver: bridge
  db:
    driver: bridge
```

Pour isoler également le réseau `db` de l'extérieur, nous pouvons ajouter le paramètre `internal`.

```yaml
  db:
    driver: bridge
    internal: true
```

Documentation : [[Docker – Networks](https://docs.docker.com/reference/compose-file/networks/)](https://docs.docker.com/reference/compose-file/networks/)

### Configuration de l'API Gateway

Dans la section `ms-payroll-api-gateway`, nous attribuons les deux réseaux suivants :

```yaml
networks:
  - backend
  - gateway
```

### Configuration des microservices

Dans la section `ms-payroll-employees-get`, nous attribuons les réseaux suivants :

```yaml
networks:
  - backend
  - db
```

Grâce à l'ancre YAML `&employees-service` présente dans le fichier d'origine, les autres microservices récupèrent automatiquement cette configuration avec :

```yaml
<<: *employees-service
```

Il n'est donc pas nécessaire de modifier individuellement chaque microservice.

Documentation : [[Docker – Fragments](https://docs.docker.com/reference/compose-file/fragments/)](https://docs.docker.com/reference/compose-file/fragments/)

### Configuration de MySQL

Dans la section `ms-payroll-database`, nous attribuons uniquement le réseau `db`.

```yaml
networks:
  - db
```

## 6. Application des modifications

Nous vérifions la configuration avant de redéployer l'infrastructure.

```bash
docker compose config
docker compose up -d
docker ps -a
```

Il n'est pas nécessaire de reconstruire les images Docker, car seules les configurations réseau ont été modifiées.

Nous vérifions ensuite la création des réseaux ainsi que les conteneurs qui y sont connectés.

```bash
docker network ls
docker network inspect docker-project-specs_backend
docker network inspect docker-project-specs_gateway
docker network inspect docker-project-specs_db
```

Documentation : [[Docker – Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)](https://docs.docker.com/reference/cli/docker/compose/up/)

## 7. Installation des outils de test

Pour vérifier les communications entre les conteneurs, nous utilisons deux outils :

- `curl` pour effectuer des requêtes HTTP.
- Un client MySQL pour se connecter à la base de données et effectuer des requêtes SQL.

### API Gateway

L'API Gateway utilise Alpine Linux. Nous installons donc le client MariaDB avec le gestionnaire de paquets `apk`.

```bash
docker exec -it ms-payroll-api-gateway sh
apk add mariadb-client
exit
```

### Microservice GET

Nous installons également un client MySQL sur le microservice GET.

```bash
docker exec -it ms-payroll-employees-get sh
apt update
apt install -y mysql-client
exit
```

### Base de données MySQL

Nous vérifions la présence de curl dans le conteneur.

```bash
docker exec -it ms-payroll-database sh
curl --version
exit
```

Curl étant déjà installé, aucune installation supplémentaire n'est nécessaire.

## 8. Tests de validation

Nous effectuons des tests positifs pour vérifier les communications autorisées et des tests négatifs pour vérifier l'isolation des services.

### Test 1 – API Gateway vers le microservice GET

```bash
docker exec -it ms-payroll-api-gateway sh
curl http://ms-payroll-employees-get:8080/api/v1/employees
exit
```

**Résultat attendu :** la liste des employés s'affiche.

### Test 2 – Microservice GET vers MySQL

```bash
docker exec -it ms-payroll-employees-get sh
mysql -h ms-payroll-database -u payroll -p
```

Nous exécutons ensuite plusieurs requêtes SQL pour vérifier notre accès à la base de données.

```sql
SHOW DATABASES;
USE payroll;
SHOW TABLES;
SELECT 1;
EXIT;
```

**Résultat attendu :** la connexion et les requêtes SQL fonctionnent.

### Test 3 – API Gateway vers MySQL

```bash
docker exec -it ms-payroll-api-gateway sh
mysql -h ms-payroll-database -u payroll -p --connect-timeout=5
```

**Résultat attendu :** la connexion à MySQL est impossible.

### Test 4 – MySQL vers l'API Gateway

```bash
docker exec -it ms-payroll-database sh
curl --connect-timeout 5 http://ms-payroll-api-gateway/health
```

**Résultat attendu :** la connexion à l'API Gateway est impossible.

Pour confirmer l'isolation réseau, nous pouvons également effectuer ces deux derniers tests avec les adresses IP des conteneurs, récupérées avec `docker network inspect`.

### Test 5 – Fonctionnement global de l'application

Depuis Ubuntu, nous vérifions que l'application reste fonctionnelle en envoyant une requête à l'API Gateway.

```bash
curl -X GET localhost/api/v1/employees
```

Nous testons également l'ajout d'un employé.

```bash
curl -i -X POST localhost/api/v1/employees \
-H "Content-Type: application/json" \
-d '{"name":"Russel George","role":"gardener"}'
```

Ce test permet de vérifier l'ensemble de la communication entre le client, l'API Gateway, les microservices et la base de données.

## 9. Tableau de validation

| Source | Destination | Port | Résultat attendu |
|---|---|---|---|
| Client | API Gateway | 80 | Autorisé |
| API Gateway | Microservices | 8080 | Autorisé |
| Microservices | MySQL | 3306 | Autorisé |
| API Gateway | MySQL | 3306 | Bloqué |
| MySQL | API Gateway | 80 | Bloqué |

## 10. Conclusion

La mise en place de trois réseaux Docker permet de séparer les différents composants de l'application et d'isoler les communications directes entre la base de données et l'API Gateway.

Les microservices restent connectés aux deux réseaux nécessaires au fonctionnement de l'application.

L'ensemble de la configuration est centralisé dans le fichier Docker Compose, ce qui permet de reproduire facilement l'infrastructure.

## 11. Documentation utilisée

- [[Docker – Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)](https://docs.docker.com/compose/how-tos/networking/)
- [[Docker – Networks](https://docs.docker.com/reference/compose-file/networks/)](https://docs.docker.com/reference/compose-file/networks/)
- [[Docker – Internal](https://docs.docker.com/reference/compose-file/networks/#internal)](https://docs.docker.com/reference/compose-file/networks/#internal)
- [[Docker – Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)](https://docs.docker.com/engine/network/drivers/bridge/)
- [[Docker – Fragments](https://docs.docker.com/reference/compose-file/fragments/)](https://docs.docker.com/reference/compose-file/fragments/)
- [[Docker – Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)](https://docs.docker.com/reference/cli/docker/compose/up/)
- [[MySQL – Client](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html)](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html)
- [[curl – Documentation](https://curl.se/docs/manpage.html)](https://curl.se/docs/manpage.html)