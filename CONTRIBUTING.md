# Contribuer à ChrisServer

*[English version](CONTRIBUTING.en.md)*

Merci de votre intérêt pour Chris. Avant toute contribution, lisez le [document de référence](docs/fr/reference.md) : il fixe l'architecture, les règles et les décisions du projet.

## Règles

- Une tâche = une branche = une pull request, petite et centrée sur un seul sujet.
- Personne ne pousse directement sur `main`.
- Les messages de commit suivent le format [Conventional Commits](https://www.conventionalcommits.org/fr/) (`feat: …`, `fix: …`, `docs: …`).
- Les messages de commit, le code et les commentaires sont en anglais ; la documentation est rédigée dans toutes les langues officielles de l'application (français et anglais).
- Tout texte visible par l'utilisateur passe par les catalogues de traduction `fr` et `en`, ajoutés dans la même pull request.
- Toute pull request ajoute ou met à jour les tests du code qu'elle modifie. Aucun test n'est désactivé pour faire passer la CI.
- Toute dépendance ajoutée est justifiée dans la pull request (besoin, licence, maintenance). Seules les licences compatibles sont acceptées : MIT, BSD, Apache-2.0, ISC, MPL-2.0, LGPL.
- Aucun secret, jeton ou donnée personnelle réelle dans le code, les tests, les journaux ou les commits.
- Chaque fichier source porte un en-tête SPDX indiquant sa licence.

## Certification d'origine (DCO)

Chaque commit porte une ligne de certification [Developer Certificate of Origin](https://developercertificate.org/) :

```
Signed-off-by: Prénom Nom <adresse@exemple.org>
```

`git commit -s` l'ajoute automatiquement. Par cette ligne, vous certifiez avoir le droit de soumettre votre code. Il n'y a pas d'accord de cession : vous restez propriétaire de votre code, publié sous la licence du projet.

## Licences

Le code est publié sous [AGPL-3.0-or-later](LICENSE), la documentation sous [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt), et les exemples de code de la documentation sous [Apache-2.0](LICENSES/Apache-2.0.txt).
