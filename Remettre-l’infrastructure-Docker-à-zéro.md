# LIN3 – Remettre l’infrastructure Docker à zéro

## 1. Vérifier le projet dans Ubuntu

```bash
cd ~/Docker-Project-Specs
docker compose ps -a
```

Je vérifie que les conteneurs affichés sont bien ceux de Payroll, y compris ceux qui sont arrêtés.

## 2. Supprimer l’infrastructure Payroll

> **Attention** — L’option `-v` efface le volume MySQL et les employés enregistrés. Pour garder les données, je retire `-v`.

```bash
docker compose down -v --remove-orphans --rmi local
```

| Commande ou option | Effet |
|---|---|
| `docker compose down` | Arrête et supprime les conteneurs et retire les réseaux du projet. |
| `-v` | Supprime les volumes déclarés dans Compose et les volumes anonymes attachés. |
| `--remove-orphans` | Supprime aussi les anciens conteneurs du projet dont le service a été retiré du YAML. |
| `--rmi local` | Supprime les images des services sans étiquette personnalisée. |

Un volume stocke des données. Il suffit d’arrêter et de supprimer les conteneurs qui l’utilisent avant de le supprimer. Compose le fait dans l’ordre. Les volumes et réseaux déclarés `external` sont conservés.

## 3. Nettoyer tout Docker si nécessaire

> **Facultatif** — Ces commandes touchent aussi les autres projets du même moteur Docker. Pour réinitialiser uniquement Payroll, passer à l’étape 4.

```bash
docker ps -a
docker volume ls
```

Si je veux arrêter tous les projets, je lance la commande suivante dans Ubuntu. Elle coupe aussi les autres applications Docker.

```bash
docker ps -q | xargs -r docker stop
```

Je vérifie avec `docker ps` qu’il ne reste aucun conteneur actif, puis je lance le nettoyage.

```bash
docker system prune -a --volumes
```

Docker supprime les conteneurs arrêtés, les réseaux et images inutilisés, le cache de build inutilisé et les volumes **anonymes** inutilisés.

Pour effacer aussi les volumes **nommés** inutilisés, je vérifie la liste avant de confirmer. Cette étape peut effacer les bases de données d’autres projets.

```bash
docker volume ls --filter dangling=true
docker volume prune -a
```

## 4. Vérifier le résultat

```bash
docker ps -a
docker network ls
docker volume ls
docker images
```

Pour Payroll, je vérifie que les conteneurs `ms-payroll-*`, les réseaux du projet (`gateway`, `backend`, `db`) et le volume `docker-project-specs_mysql-payroll-data` ont disparu.

Les réseaux Docker `bridge`, `host` et `none` restent présents. C’est normal.

## 5. Relancer et tester

```bash
docker compose up -d --build
docker compose ps
curl -i localhost/api/v1/employees
```

Une fois les services prêts, j’attends `200 OK` et, si la base démarre vide, `[]`.

[Documentation Docker Compose](https://docs.docker.com/reference/cli/docker/compose/down/) · [Nettoyage Docker](https://docs.docker.com/reference/cli/docker/system/prune/) · [Volumes](https://docs.docker.com/reference/cli/docker/volume/prune/)
