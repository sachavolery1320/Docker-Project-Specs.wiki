# LIN3 – Ajout du microservice PATCH

L’objectif est de modifier uniquement le rôle d’un employé en gardant son nom. Nginx reçoit la requête sur le port 80 et la transmet au service PATCH sur le port 8080.

## 1. Préparer le dossier du service

Depuis Ubuntu, je me place à la racine du projet. Si le dossier `ms-patch` est déjà prêt, je passe directement à l’étape 2.

```bash
cd ~/Docker-Project-Specs
sudo apt install unzip
wget https://github.com/user-attachments/files/36446412/ms-patch.zip
unzip ms-patch.zip
cp ms-put/Dockerfile ms-patch/Dockerfile
ls ms-patch
```

L’archive crée déjà le dossier `ms-patch`. Je vérifie qu’il contient `Dockerfile`, `pom.xml` et `src`. Je garde les fichiers Java fournis pour PATCH et je copie uniquement le Dockerfile de PUT.

Une fois les fichiers vérifiés, je supprime l’archive avec `rm ms-patch.zip`.

## 2. Ajouter PATCH dans Docker Compose

J’ouvre `nano docker-compose.yaml`. Sous `services:`, j’aligne PATCH avec DELETE en utilisant deux espaces devant le nom du service.

```yaml
  ms-payroll-employees-patch:
    <<: *employees-service
    build: ms-patch
    container_name: ms-payroll-employees-patch
```

La ligne `<<: *employees-service` reprend la configuration commune des microservices.

Dans le bloc `depends_on:` de `ms-payroll-api-gateway`, j’ajoute ces deux lignes après DELETE pour que la gateway attende que PATCH soit prêt.

```yaml
      ms-payroll-employees-patch:
        condition: service_healthy
```

## 3. Diriger les requêtes PATCH vers le bon service

J’ouvre `nano ms-api-gateway/nginx.conf`. À côté des autres blocs `upstream`, j’ajoute la destination du service.

```nginx
upstream microservice_patch {
    server ms-payroll-employees-patch:8080;
}
```

Dans le bloc `map $request_method $upstream_service` existant, j’ajoute la ligne PATCH avant `default`. Voici le bloc complet après modification.

```nginx
map $request_method $upstream_service {
    GET     microservice_get;
    POST    microservice_post;
    PUT     microservice_put;
    DELETE  microservice_delete;
    PATCH   microservice_patch;
    default "";
}
```

## 4. Vérifier et relancer

```bash
docker compose config --quiet
docker compose build
docker compose up -d
docker compose ps
```

Si une commande échoue, je corrige l’erreur avant de continuer. Je vérifie que PATCH et la gateway passent à l’état `healthy`.

Pour redémarrer uniquement la gateway si nécessaire, j’utilise `docker compose restart ms-payroll-api-gateway`.

## 5. Tester avec curl

**Test sans données.** Si le service exige un corps JSON, j’attends une réponse `400 Bad Request`. Une réponse `405` indique que la méthode est refusée pour cette adresse.

```bash
curl -i -X PATCH localhost/api/v1/employees/1
```

**Test de modification.** Je repère un employé de test avec GET et je remplace `1` par son identifiant dans la commande PATCH.

```bash
curl localhost/api/v1/employees
curl -i -X PATCH localhost/api/v1/employees/1 \
  -H 'Content-Type: application/json' \
  -d '{"role":"gardener"}'
curl localhost/api/v1/employees
```

Je compare les deux réponses GET. Pour le même identifiant, le rôle doit être mis à jour et le nom doit rester identique.
