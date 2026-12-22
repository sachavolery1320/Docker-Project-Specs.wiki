# LIN3 · Ajouter et tester le microservice PATCH

**À retenir pour l’examen** — Compose démarre le conteneur, Nginx choisit le service selon la méthode HTTP et le code Java applique la modification dans MySQL.

`Client → Nginx :80 → ms-payroll-employees-patch :8080 → MySQL :3306`

PATCH permet de modifier une partie d’un employé. Pour le démontrer, on change uniquement son rôle et on vérifie que son nom et son identifiant restent identiques. PUT sert en principe à remplacer la représentation complète.

## 1. Préparer le service

Depuis Ubuntu, dans le dépôt local de l’exercice, vérifier que le dossier fourni contient le Dockerfile et le code du service.

```bash
cd ~/LIN3/Docker-Project-Specs
git status
ls ms-patch
grep -R -nE 'PatchMapping|RequestMethod.PATCH|RequestMapping|RequestBody' ms-patch/src/main/java
```

Le contrôleur Java indique la route et le format du corps attendu. Les extraits ci-dessous reprennent les notes de l’exercice. La branche GitHub `main` consultée contient encore la version initiale sans PATCH.

## 2. Modifier docker-compose.yaml

Ouvrir `nano docker-compose.yaml`. Sous `services:`, ajouter ce bloc après DELETE, au même niveau que les autres microservices.

```yaml
  ms-payroll-employees-patch:
    <<: *employees-service
    build: ms-patch
    container_name: ms-payroll-employees-patch
```

- `<<: *employees-service` reprend la configuration commune définie sur GET, notamment les réseaux, les variables MySQL et le healthcheck.
- `build: ms-patch` désigne le dossier utilisé pour construire l’image.
- `container_name` donne au conteneur son propre nom. Le nom de service sert aussi de nom réseau.

Dans le bloc **déjà existant** `ms-payroll-api-gateway → depends_on`, ajouter cette entrée à côté de DELETE. Conserver les autres dépendances.

```yaml
      ms-payroll-employees-patch:
        condition: service_healthy
```

Au démarrage, Compose attend que PATCH soit déclaré sain avant de lancer Nginx. Si PATCH ne démarre pas, regarder ses logs en premier.

## 3. Modifier ms-api-gateway/nginx.conf

Ouvrir `nano ms-api-gateway/nginx.conf`. Dans `http { ... }`, à côté des autres blocs `upstream`, déclarer la destination.

```nginx
upstream microservice_patch {
    server ms-payroll-employees-patch:8080;
}
```

Dans le bloc existant `map $request_method $upstream_service`, ajouter une ligne à côté de PUT.

```nginx
PATCH    microservice_patch;
```

Le nom `microservice_patch` doit être identique aux deux endroits. Le `proxy_pass` existant utilise déjà la valeur choisie par `map`. Aucun port supplémentaire à publier sur Ubuntu.

## 4. Déployer et vérifier

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps -a
docker compose exec ms-payroll-api-gateway nginx -t
docker compose exec ms-payroll-employees-patch curl -i http://localhost:8080/actuator/health
```

On attend **7 conteneurs** et un état `UP` pour PATCH. Le Dockerfile de la Gateway copie `nginx.conf` dans l’image. Il faut donc la reconstruire après modification. Un simple `restart` conserve l’ancienne copie.

## 5. Prouver que PATCH modifie uniquement le rôle

Choisir un employé de test avec GET. Remplacer `52` par son identifiant réel. L’exemple suppose que le contrôleur accepte un objet JSON contenant `role` et que le port publié est 80.

```bash
curl -sS http://localhost/api/v1/employees | jq
ID=52
curl -i -X PATCH "http://localhost/api/v1/employees/$ID" \
  -H 'Content-Type: application/json' \
  -d '{"role":"f1 driver"}'
curl -sS http://localhost/api/v1/employees | jq
```

Comparer les deux GET. L’ID et le nom doivent rester identiques. Seul le rôle doit changer. Le code HTTP exact dépend du contrôleur. Un succès HTTP seul ne prouve pas que la donnée a été enregistrée.

**Vérification SQL** — Depuis Ubuntu, ouvrir le client MySQL et saisir le mot de passe demandé.

```bash
docker exec -it ms-payroll-database mysql -u payroll -p
```

À l’invite `mysql>`, choisir la base puis utiliser le même ID que pour PATCH.

```sql
USE payroll;
SELECT id, name, role FROM employees WHERE id = 52;
EXIT;
```

## 6. Tester les ports et prouver le routage

| Depuis | Vers | Port TCP | Ce qu’on vérifie |
|---|---|---|---|
| Ubuntu | Nginx | 80 par défaut | `curl -i http://localhost/health` renvoie OK |
| Nginx | PATCH | 8080 | Le service répond et reçoit la méthode PATCH |
| PATCH | MySQL | 3306 | La modification est enregistrée dans payroll |
| Nginx ↔ MySQL | Accès direct | 3306 / 80 | Échec attendu après séparation des réseaux |

**Terminal 1 · Ubuntu** — Relever les IP actuelles de Nginx et de PATCH sur le même réseau `backend`. Installer tcpdump sur Ubuntu si nécessaire avec `sudo apt install tcpdump`.

```bash
docker network inspect docker-project-specs_backend
sudo tcpdump -i any -nn -A -s 0 'tcp dst port 8080'
```

**Terminal 2 · Ubuntu** — Lancer la requête PATCH de la section 5 pendant la capture. Arrêter la capture avec Ctrl+C.

**Preuve à montrer** — Sur le paquet contenant `PATCH /api/v1/employees/52`, comparer l’IP source à celle de Nginx et l’IP de destination à celle de PATCH sur le port 8080. Les cinq microservices utilisent ce port. C’est l’IP qui les distingue. Ignorer les requêtes `/actuator/health`.

Pour tester uniquement la liaison Nginx → PATCH depuis Ubuntu, exécuter dans la Gateway :

```bash
docker exec ms-payroll-api-gateway curl -i http://ms-payroll-employees-patch:8080/actuator/health
```

## 7. Réseaux et retrait de internal

Dans la configuration segmentée visée, Nginx utilise `gateway + backend`, les cinq microservices utilisent `backend + db` et MySQL utilise uniquement `db`. Vérifier que l’ancre commune de GET contient bien les deux réseaux.

**Quand enlever internal ?** Si un conteneur doit télécharger un outil et que tous ses réseaux sont internes, vérifier d’abord ses réseaux. Un autre réseau avec accès extérieur peut suffire. Le paramètre `internal: true` isole un réseau de l’extérieur. Les services du même réseau peuvent toujours communiquer entre eux.

Pour retirer cette option du réseau concerné, supprimer uniquement la ligne `internal: true` dans la section globale `networks:` ou mettre `internal: false`. Exemple pour `db` :

```yaml
networks:
  db:
    driver: bridge
    internal: false
```

Conserver les autres réseaux. Pour recréer les réseaux du projet local, prévoir une interruption de tous les services. Ne pas ajouter `-v`, afin de conserver le volume nommé MySQL.

```bash
docker compose config --quiet
docker compose down
docker compose up -d
docker network inspect docker-project-specs_db
```

Vérifier `"Internal": false`. Si le retrait est temporaire, rétablir la valeur initiale et recréer les réseaux après les tests. Les outils installés à la main dans un conteneur disparaissent à sa recréation.

**Tester l’isolation directe** — Depuis Ubuntu, remplacer les deux adresses ci-dessous par les IP actuelles relevées sur les réseaux `db` et `backend`.

```bash
docker network inspect docker-project-specs_db
docker network inspect docker-project-specs_backend
docker exec ms-payroll-api-gateway nc -z -w 5 IP_MYSQL 3306
echo $?
docker exec ms-payroll-database curl --connect-timeout 5 http://IP_NGINX/health
```

Si `nc` est disponible et accepte `-z`, le code 0 indique un port accessible. Sinon, utiliser le client MariaDB déjà installé dans la Gateway :

```bash
docker exec -it ms-payroll-api-gateway mariadb -h IP_MYSQL -P 3306 -u payroll -p --connect-timeout=5
```

Une erreur `Access denied` prouve que MySQL a répondu. Une commande absente ou un nom introuvable ne prouve pas l’isolation. Vérifier aussi que les services répondent depuis une source autorisée.

## 8. Diagnostic rapide

| Symptôme | Premier contrôle |
|---|---|
| 405 | Vérifier la ligne PATCH dans le bloc map et la méthode du contrôleur. |
| 400 ou 415 | Vérifier le JSON et le Content-Type attendus par Java. |
| 404 | Vérifier le chemin et l’existence de l’ID. |
| 503 | Vérifier le service PATCH, le port 8080 et le réseau backend. |
| Gateway en attente | Lire les logs de PATCH et vérifier son healthcheck et l’accès MySQL. |

```bash
docker compose logs --tail 50 ms-payroll-employees-patch
docker compose logs --tail 50 ms-payroll-api-gateway
docker compose exec ms-payroll-api-gateway nginx -T | grep -i patch
```

## Documentation

[HTTP PATCH](https://developer.mozilla.org/fr/docs/Web/HTTP/Reference/Methods/PATCH) · [Ancres YAML](https://docs.docker.com/reference/compose-file/fragments/) · [Ordre de démarrage](https://docs.docker.com/compose/how-tos/startup-order/) · [Réseaux et internal](https://docs.docker.com/reference/compose-file/networks/#internal) · [Compose up](https://docs.docker.com/reference/cli/docker/compose/up/) · [Nginx map](https://nginx.org/en/docs/http/ngx_http_map_module.html) · [Nginx upstream](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) · [tcpdump](https://man7.org/linux/man-pages/man1/tcpdump.1.html)
