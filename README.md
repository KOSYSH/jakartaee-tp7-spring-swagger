# TP 7 — Spring Boot et Swagger

Dans IntelliJ IDEA, ouvrir le projet Maven avec Java 17. Créer la base MariaDB `tp7_students` et renseigner `TP_DB_USER` et `TP_DB_PASSWORD` dans l’environnement d’exécution. `TP_DB_PORT` permet de choisir un autre port que 3306.

## Démarrer l’application

![Application Spring Boot exécutée depuis IntelliJ](captures/01-intellij.png)

Le point d’entrée `StudentManagementApplication` démarre sur le port 8087 et charge les routes du contrôleur REST.

## Tester dans Swagger

![Liste des étudiants dans Swagger UI sous Chrome](captures/02-swagger.png)

Swagger UI renvoie HTTP 200 et affiche l’étudiante enregistrée. Les vérifications couvrent l’ajout, la liste, le comptage, le regroupement par année de naissance et la suppression. Les cinq tests JUnit et Mockito du contrôleur ont réussi.

[Énoncé du TP 7](https://mliaedu.toubkalit.com/student/courses/17/labs/215)
