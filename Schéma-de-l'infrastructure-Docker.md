Schéma de l'infrastructure Docker :

<img width="900" alt="LIN3 - Architecture Docker Payroll" src="https://github.com/user-attachments/assets/e5f21513-e037-47b4-aabd-026932651b88" />

L’infrastructure Docker est composée de six conteneurs.

Le client envoie une requête HTTP à la passerelle Nginx sur le port 80/TCP. Celle-ci analyse la méthode HTTP utilisée et transmet la requête au microservice correspondant sur le port 8080/TCP :
- GET : consulter les employés.
- POST : ajouter un employé.
- PUT : modifier un employé.
- DELETE : supprimer un employé.

Les microservices communiquent avec la base de données MySQL sur le port 3306/TCP pour consulter ou modifier les données. Un volume persistant permet de conserver ces données même si le conteneur est recréé.

Une fois l’opération effectuée, la réponse est renvoyée au client en passant par Nginx. Seule la passerelle Nginx possède un port publié sur l’hôte, les autres services communiquent via le réseau interne Docker
