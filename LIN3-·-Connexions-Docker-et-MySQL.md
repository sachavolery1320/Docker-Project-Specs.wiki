# LIN3 · Connexions Docker et MySQL

| Invite | Où suis-je ? | Pour sortir |
|---|---|---|
| `PS C:\>` | PowerShell | `exit` |
| `pn55vdw@SC-C331-PC09:~$` | Ubuntu | `exit` |
| `sh-5.1#` ou `#` | Shell du conteneur après docker exec | `exit` |
| `mysql>` ou `MariaDB […]>` | Client SQL | `EXIT;` |

## 1. Ouvrir Ubuntu et retrouver le projet

Depuis PowerShell, taper `wsl -d Ubuntu`. Puis dans Ubuntu :

```bash
cd ~/LIN3/Docker-Project-Specs
docker compose ps -a
```

Si les services sont arrêtés, lancer `docker compose up -d`.

## 2. Entrer dans un conteneur depuis Ubuntu

Choisir **une seule ligne**. Taper `exit` avant de passer à un autre conteneur.

```bash
docker exec -it ms-payroll-employees-get sh
docker exec -it ms-payroll-employees-post sh
docker exec -it ms-payroll-employees-put sh
docker exec -it ms-payroll-employees-delete sh
docker exec -it ms-payroll-employees-patch sh
docker exec -it ms-payroll-api-gateway sh
docker exec -it ms-payroll-database sh
```

PATCH doit déjà être déployé. Utiliser `cat /etc/os-release` pour identifier la distribution.

## 3. Depuis GET · Installer le client et joindre MySQL

Dans le conteneur GET, vérifier avec `mysql --version`. Si le client manque, reprendre les commandes du README.

```bash
apt update
apt install -y mysql-client
```

`apt update` actualise la liste des paquets. `apt install` installe le client. Si le paquet est indisponible sur Debian, essayer `apt install -y default-mysql-client`.

```bash
mysql -h ms-payroll-database -u payroll -p payroll
```

Saisir le mot de passe du fichier `.env`. Le premier `payroll` est l’utilisateur, le dernier sélectionne la base. `-p` demande le mot de passe.

## 4. Depuis le conteneur MySQL · Afficher les employés

Dans `ms-payroll-database`, taper `mysql -u payroll -p`. À l’invite **mysql>**, choisir la base avant la requête.

```sql
USE payroll;
SHOW TABLES;
SELECT * FROM employees;
EXIT;
```

**Erreur 1046** — Taper `USE payroll;` dans le client SQL. Puis relancer le SELECT. Après `EXIT;`, taper `exit` pour revenir dans Ubuntu.

## 5. Depuis la Gateway · Installer le client MariaDB

Dans la Gateway Alpine, utiliser `apk`. Avec les réseaux séparés, l’accès direct à MySQL doit échouer.

```sh
apk add --no-cache mariadb-client
mariadb -h ms-payroll-database -u payroll -p --connect-timeout=5
```

## Si apt update ou apk ne fonctionne plus

- **Permission refusée** — Revenir dans Ubuntu et entrer en root avec `docker exec -it -u root ms-payroll-employees-get sh`. Adapter le nom pour la Gateway.
- **Dépôts injoignables** — Si tous les réseaux du conteneur sont en `internal: true`, vérifier son accès Internet. Pour un test local, retirer temporairement cette option sur un réseau du conteneur, appliquer avec `docker compose up -d`, entrer à nouveau et relancer l’installation. Rétablir ensuite la configuration prévue.
- **Conteneur recréé** — Les outils installés à la main disparaissent. Relancer `apt update` puis `apt install -y mysql-client` si nécessaire.
