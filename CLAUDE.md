# CLAUDE.md — consignes pour les agents IA

Ce dépôt contient **ChrisServer**, l'application serveur de ChrisSystem (projet Chris).

## Référence

Le document [docs/fr/reference.md](docs/fr/reference.md) fait foi (traduction anglaise : [docs/en/reference.md](docs/en/reference.md)). Lisez-le, ainsi que les ADR de `docs/adr/`, avant toute modification d'architecture. En cas de conflit, ce document l'emporte sur les habitudes d'un agent.

N'introduisez aucun choix technique absent du document de référence : posez la question au mainteneur, puis consignez sa réponse (ADR, puis mise à jour du document).

## Langue

- Échanges avec le mainteneur et documentation de référence : français, avec la version anglaise tenue à jour (D7).
- Messages de commit, code et commentaires : anglais.

## Règles pour les agents IA

Reprises du document de référence ; elles s'appliquent sans exception.

1. Lire le document de référence et les ADR de `docs/adr/` avant toute modification d'architecture.
2. Une tâche = une branche = une pull request, petite et centrée sur un seul sujet.
3. Ne jamais pousser sur `main`, ne jamais fusionner sa propre pull request sans accord du mainteneur.
4. Tout texte visible passe par les catalogues `fr` et `en`, ajoutés dans la même pull request.
5. Toute lecture ou écriture de données passe par `can()` ; jamais de requête qui contourne le module `permissions`.
6. Toute modification de schéma passe par une migration versionnée, testée dans les deux sens de compatibilité.
7. Le lint, les tests touchés par la modification et le contrôle des traductions passent avant d'ouvrir la demande de modification.
8. Ne jamais désactiver ou ignorer un test pour faire passer la CI.
9. Aucun secret, jeton ou donnée personnelle réelle dans le code, les tests, les journaux ou les commits.
10. Toute dépendance ajoutée est justifiée dans la pull request (besoin, licence, maintenance).
11. Une décision qui modifie le document de référence s'écrit d'abord en ADR (contexte, décision, conséquences), puis le document est mis à jour.
12. Langue : messages de commit, code et commentaires en anglais pour la communauté ; documentation de référence selon D7.

Commits au format Conventional Commits, avec la ligne `Signed-off-by` (DCO, `git commit -s`). Chaque fichier source porte un en-tête SPDX.

## Commandes

Build, tests et contrôle des traductions : à définir avec la structure du projet Rust et TypeScript, qui sera validée par le mainteneur avant d'être écrite.
