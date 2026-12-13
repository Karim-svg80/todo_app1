# todo_app

Application de liste de tâches en JavaScript faite dans le cadre du cours. Elle permet d'ajouter, cocher et supprimer des tâches, tout en les gardant sauvegardées dans le navigateur.

## Fonctionnalités

- Ajouter une tâche (avec un message d'erreur si le champ est vid)
- Cocher ou décocher une tâche terminée
- Supprimer une tâche ou effacer toutes les tâches terminées d'un coup
- Voir combien de tâches il reste à faire
- Garder les tâches sauvegardées même quand on recharge la page (`localStorage`)

## Ce que j'ai appris

- Créer et modifier des éléments HTML directement avec JavaScript (`createElement`, `textContent`).
- Utiliser la délégation d'événements sur la liste pour gérer les clics sur des éléments ajoutés dynamiquement.
- Sauvegarder et récupérer des données dans le navigateur avec `localStorage`, `JSON.stringify` et `JSON.parse` (avec `try/catch` pour éviter les bugs si les données sont briséess).

## Deploiment
https://todoapp1-psi.vercel.app
