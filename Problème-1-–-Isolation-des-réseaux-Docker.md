<html>
<body>
<!--StartFragment--><h1><span>Problème 1 – Isolation des réseaux Docker</span></h1><h2><span>Analyse du problème</span></h2><p><span>Au départ, tous les conteneurs étaient connectés au même réseau </span><code><span>backend</span></code><span>. L'API Gateway pouvait donc communiquer directement avec la base de données.</span></p><p><span>Nous avons d'abord réfléchi sur papier à une solution permettant de séparer les différents services tout en gardant l'application fonctionnelle.</span></p><p><span>Nous avons décidé d'utiliser trois réseaux :</span></p><ul><li><p><strong><span>gateway</span></strong><span> : réseau dédié à l'API Gateway.</span></p></li><li><p><strong><span>backend</span></strong><span> : communication entre l'API Gateway et les microservices.</span></p></li><li><p><strong><span>db</span></strong><span> : communication entre les microservices et MySQL.</span></p></li></ul><p><span>Nous avons consulté la </span><a href="https://docs.docker.com/compose/how-tos/networking/"><span>documentation Docker sur les réseaux</span></a><span> pour comprendre comment connecter un conteneur à plusieurs réseaux.</span></p><h2><span>Architecture souhaitée</span></h2>
Conteneur | gateway | backend | db
-- | -- | -- | --
API Gateway | Oui | Oui | Non
GET | Non | Oui | Oui
POST | Non | Oui | Oui
PUT | Non | Oui | Oui
DELETE | Non | Oui | Oui
MySQL | Non | Non | Oui

<h2><span>Conclusion</span></h2><p><span>La séparation des réseaux permet d'isoler la base de données de l'API Gateway tout en conservant les communications nécessaires au fonctionnement de l'application.</span></p><h2><span>Documentation utilisée</span></h2><ul><li><p><a href="https://docs.docker.com/compose/how-tos/networking/"><span>Docker – Networking</span></a></p></li><li><p><a href="https://docs.docker.com/reference/compose-file/networks/"><span>Docker – Networks et internal</span></a></p></li><li><p><a href="https://docs.docker.com/reference/compose-file/fragments/"><span>Docker – Fragments YAML</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/compose/up/"><span>Docker – Compose up</span></a></p></li><li><p><a href="https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html"><span>MySQL – Client</span></a></p></li><li><p><a href="https://curl.se/docs/manpage.html"><span>curl – Documentation</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Problème 1 – Isolation des réseaux Docker

## Analyse du problème

Au départ, tous les conteneurs étaient connectés au même réseau `backend`. L'API Gateway pouvait donc communiquer directement avec la base de données.

Nous avons d'abord réfléchi sur papier à une solution permettant de séparer les différents services tout en gardant l'application fonctionnelle.

Nous avons décidé d'utiliser trois réseaux :

- **gateway** : réseau dédié à l'API Gateway.
- **backend** : communication entre l'API Gateway et les microservices.
- **db** : communication entre les microservices et MySQL.

Nous avons consulté la [[documentation Docker sur les réseaux](https://docs.docker.com/compose/how-tos/networking/)](https://docs.docker.com/compose/how-tos/networking/) pour comprendre comment connecter un conteneur à plusieurs réseaux.

## Architecture souhaitée

| Conteneur | gateway | backend | db |
|---|---|---|---|
| API Gateway | Oui | Oui | Non |
| GET | Non | Oui | Oui |
| POST | Non | Oui | Oui |
| PUT | Non | Oui | Oui |
| DELETE | Non | Oui | Oui |
| MySQL | Non | Non | Oui |

*Insérer le schéma de l'architecture.*

## Modification du Docker Compose

Nous avons ouvert le fichier de configuration :

    nano docker-compose.yaml

### Création des réseaux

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

Le paramètre `internal: true` peut également être ajouté au réseau `db` pour l'isoler de l'extérieur.

```yaml
  db:
    driver: bridge
    internal: true
```

Documentation : [[Docker – Networks](https://docs.docker.com/reference/compose-file/networks/)](https://docs.docker.com/reference/compose-file/networks/)

### Attribution des réseaux

Dans la section de l'API Gateway :

```yaml
networks:
  - backend
  - gateway
```

Dans la section du microservice GET :

```yaml
networks:
  - backend
  - db
```

Grâce à l'ancre YAML `&employees-service`, les trois autres microservices récupèrent automatiquement cette configuration.

Dans la section de la base de données :

```yaml
networks:
  - db
```

Documentation : [[Docker – Fragments](https://docs.docker.com/reference/compose-file/fragments/)](https://docs.docker.com/reference/compose-file/fragments/)

## Application des modifications

Nous vérifions la configuration et redémarrons les services concernés.

```bash
docker compose config
docker compose up -d
docker ps -a
```

Il n'est pas nécessaire de reconstruire les images, car nous avons uniquement modifié les réseaux.

## Problème rencontré

Lors du premier essai, nous avons constaté que MySQL pouvait toujours communiquer avec l'API Gateway.

Nous avons vérifié les réseaux avec les commandes suivantes :

```bash
docker network ls
docker network inspect docker-project-specs_backend
docker network inspect docker-project-specs_gateway
docker network inspect docker-project-specs_db
```

MySQL était encore connecté au réseau `backend`. La correction consiste à le retirer de ce réseau et à connecter les microservices au réseau `db`.

## Installation des outils de test

Pour tester les communications, nous utilisons un client MySQL et curl.

**Sur l'API Gateway :**

```bash
docker exec -it ms-payroll-api-gateway sh
apk add mariadb-client
exit
```

**Sur le microservice GET :**

```bash
docker exec -it ms-payroll-employees-get sh
apt update
apt install -y mysql-client
exit
```

Dans le conteneur MySQL, curl était déjà installé.

## Tests de communication

### API Gateway vers le microservice GET

```bash
docker exec -it ms-payroll-api-gateway sh
curl http://ms-payroll-employees-get:8080/api/v1/employees
exit
```

Résultat attendu : la liste des employés s'affiche.

### Microservice GET vers MySQL

```bash
docker exec -it ms-payroll-employees-get sh
mysql -h ms-payroll-database -u payroll -p
```

Nous exécutons ensuite plusieurs requêtes pour vérifier l'accès à la base de données.

```sql
SHOW DATABASES;
USE payroll;
SHOW TABLES;
SELECT 1;
EXIT;
```

Résultat attendu : les requêtes SQL fonctionnent.

### API Gateway vers MySQL

```bash
docker exec -it ms-payroll-api-gateway sh
mysql -h ms-payroll-database -u payroll -p --connect-timeout=5
```

Résultat attendu : connexion impossible.

### MySQL vers l'API Gateway

```bash
docker exec -it ms-payroll-database sh
curl --connect-timeout 5 http://ms-payroll-api-gateway/health
```

Résultat attendu : connexion impossible.

Nous pouvons également refaire ces deux derniers tests directement avec les adresses IP des conteneurs pour confirmer l'isolation.

## Vérification de l'application

Depuis Ubuntu, nous vérifions que l'application fonctionne toujours.

```bash
curl -X GET localhost/api/v1/employees
```

## Tableau de validation

| Source | Destination | Résultat attendu |
|---|---|---|
| API Gateway | Microservices | Autorisé |
| Microservices | MySQL | Autorisé |
| API Gateway | MySQL | Bloqué |
| MySQL | API Gateway | Bloqué |
| Client | Application Payroll | Autorisé |

## Conclusion

La séparation des réseaux permet d'isoler la base de données de l'API Gateway tout en conservant les communications nécessaires au fonctionnement de l'application.

## Documentation utilisée

- [[Docker – Networking](https://docs.docker.com/compose/how-tos/networking/)](https://docs.docker.com/compose/how-tos/networking/)
- [[Docker – Networks et internal](https://docs.docker.com/reference/compose-file/networks/)](https://docs.docker.com/reference/compose-file/networks/)
- [[Docker – Fragments YAML](https://docs.docker.com/reference/compose-file/fragments/)](https://docs.docker.com/reference/compose-file/fragments/)
- [[Docker – Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)](https://docs.docker.com/reference/cli/docker/compose/up/)
- [[MySQL – Client](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html)](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html)
- [[curl – Documentation](https://curl.se/docs/manpage.html)](https://curl.se/docs/manpage.html)