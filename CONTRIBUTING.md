# Règles de contribution

Ces règles valent pour tous les dépôts de l'organisation.

## GitHub Flow

1. Chaque story a son issue, avec son identifiant dans le titre : `C06 · Positionner un apprenti sur mon projet`.
2. On part de `main` à jour et on crée une branche courte par issue : `feature/<numéro>-<identifiant>-<sujet>`, par exemple `feature/42-c06-affectation`. Pour une anomalie : `fix/<numéro>-<sujet>`.
3. On commite souvent, avec des messages clairs : `C06 : détection des conflits avec le calendrier`.
4. On ouvre une pull request vers `main` avec `Closes #42` dans la description, et on remplit la Definition of Done.
5. La fusion est possible quand la CI est au vert et qu'un binôme a approuvé.
6. On supprime la branche après la fusion.

## Binômes de relecture

| Dépôts | Relecteurs |
| --- | --- |
| Services Apprentis, Projets, Ressources, Réunions, Appréciations | Steve et Stéphane |
| gateway, service-notifications, infra, .github | Naulan et Jean |
| client-web | Jean et Naulan |

Michel valide le fonctionnel en recette, story par story.

## Tableau Scrum

Le backlog et les sprints sont dans le projet « Projet SIGL » de l'organisation.
Une issue passe par : Backlog, À faire, En cours, En revue, Terminé.
On déplace sa carte soi-même, sauf « Terminé » qui se fait tout seul à la fusion.

## Releases

À la fin de chaque sprint : tag `v1.0`, `v2.0` puis `v3.0` sur `main`, avec les notes de version listant les stories livrées.

## Secrets

Aucun mot de passe, clé ou chaîne de connexion dans le code ou les images Docker.
En local : un fichier `.env` jamais commité. Sur Azure : Key Vault.
