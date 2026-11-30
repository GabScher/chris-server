<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# Chris — Périmètre et architecture

> Document de référence de ChrisSystem, repris du document validé par le mainteneur le 30/11/2026 (Claude Doc, révision 115). Version anglaise : [../en/reference.md](../en/reference.md).
> Texte sous licence CC BY-SA 4.0 ; exemples de code sous Apache-2.0 (voir [LICENSES/](../../LICENSES/)).

## Objet et statut

Ce document fixe le périmètre, l'architecture, la licence, le modèle de permissions et les environnements de la plateforme. Il est la référence que les agents IA (Claude) et les contributeurs suivent pour coder, tester, publier et mettre à jour le serveur.

- **Statut** : brouillon v0.1, à valider par le mainteneur. Les choix marqués « Proposé » deviennent « Décidé » une fois tranchés dans la section Décisions ouvertes.
- **Destination** : une fois validé, ce contenu sera versé dans le dépôt GitHub public (dossier `docs/`), puis maintenu là-bas. Le dépôt n'existe pas encore.
- **Nom du projet** : Chris (décidé, D1), décliné en ChrisServer, ChrisApp et ChrisOS (voir Noms). Ce document emploie aussi « la plateforme ». pour désigner l'ensemble.
- **Règle de priorité** : en cas de conflit, ce document l'emporte sur les habitudes d'un agent. Une décision qui le contredit passe d'abord par une mise à jour du document (ADR, voir Règles pour les agents IA).
- **Source** : OKR « Mes OKRs », objectif O3 Environnement tech, KR1 à KR10.

## Vision et périmètre

Chris est un espace numérique privé, open source et auto-hébergeable : chacun l'installe sur son VPS ou sur tout appareil appelé à devenir serveur, y range ses données et les expose à ses appareils, à ses applications et à une IA, sous son contrôle. Elle sert d'abord son mainteneur, puis s'ouvre à d'autres utilisateurs et à des équipes.

### Noms

Décidé par le mainteneur (30/11/2026). Les identifiants techniques (dépôts, images, paquets, commandes) reprennent ces noms en minuscules : `chrisserver`, `chrisapp`, `chrisos`.

| Nom | Désigne |
| --- | --- |
| Chris | Le projet et la marque ; nom affiché des applications sur les appareils |
| ChrisServer | L'application serveur auto-hébergeable (API, workers, interface web), objet principal de ce document |
| ChrisApp | L'application cliente native minimale (iPhone, iPad, Android, Mac, Linux, Windows), affichée « Chris » |
| ChrisOS | Le futur système d'exploitation, hors périmètre de ce document |
| ChrisSystem | L'ensemble du système : l'OS, les serveurs, les apps, les interfaces |

### Premières applications visées

Priorité fixée par le mainteneur (30/11/2026) : construire d'abord le système capable d'accueillir ces applications. Les applications elles-mêmes seront codées plus tard avec Claude, une fois l'environnement opérationnel. Elles sont décrites ici, avec les mots du mainteneur, pour que le système soit conçu en conséquence.

1. **Messagerie instantanée** : messages et vocaux, transcription automatique des vocaux, lus par l'IA. Toute décision prise par vocal dans une conversation peut déclencher une action de l'IA native sur le système.
2. **Prise de notes de réunion** : écoute en continu d'une réunion, transcription en temps réel, détection des personnes qui parlent et, au début de la réunion, si possible des personnes présentes (avec la possibilité de demander à un membre présent qui est là). Idéalement, interaction vocale directe avec l'IA, sans passer par le texte, et l'IA peut afficher des éléments sur un écran pour répondre. C'est l'IA native, éventuellement renforcée par un modèle d'IA orale externe.
3. **Gestion des contacts et des relations** : suivi des échanges, résumé automatique des réunions et des échanges numériques, et compte-rendu oral au système pour les échanges en personne.

### Exigences exprimées par le mainteneur (30/11/2026)

Ces points sont des décisions ou des souhaits du mainteneur, repris tels quels. Ils priment sur les propositions techniques du reste du document tant que celles-ci ne sont pas validées.

**Hébergement et appareils**

- Serveur de départ : un VPS sous Linux.
- ChrisServer doit aussi s'installer sur : Mac, iPhone, une future box Internet créée en partenariat avec des fournisseurs d'accès, Raspberry Pi, NAS, et des serveurs cloud beaucoup plus puissants, notamment pour des entreprises.
- Le code des interfaces doit tourner sur téléphones, ordinateurs et tout appareil qui sert d'interface et qui est relié au serveur.
- Pas encore de nom de domaine pour Chris.

**Authentification**

- Le plus simple et le plus sécurisé possible.
- Chaque utilisateur choisit ses méthodes, dont les plus courantes : compte Apple, compte Google, clé d'authentification (passkey) stockée dans un gestionnaire de mots de passe.
- Plusieurs niveaux d'authentification selon la sensibilité des données et des actions ; niveaux à définir ensemble.
- Pas de mot de passe par défaut (option possible) ; les liens magiques générés à chaque connexion et envoyés par e-mail sont appréciés.
- Les appareils sont nomades, interchangeables et partagés dans la communauté : l'« appareil de confiance » n'est pas une option par défaut, seulement un choix pour qui garde un appareil longtemps.
- Le système doit gérer le cas d'une autre personne qui utilise le profil et connaît le code ; Face ID est plus sûr qu'un code et ne doit pas être au même niveau.
- Niveaux flexibles : chaque utilisateur choisit quelles méthodes il associe à quel niveau, selon la sensibilité de ses données.
- Le niveau 4 peut faire intervenir des personnes de confiance, pas seulement en entreprise.
- Les applications héritent du niveau de sécurité de l'espace numérique : l'authentification se gère au niveau de l'espace, pas de l'application, pour supprimer la friction.

**Connexion, création d'espace et onboarding**

- La connexion doit être la plus simple possible, sans friction.
- App mobile et iPad : connexion par défaut par QR code (généré sur l'ordinateur pour ajouter un nouvel appareil) ; autres options par compte Apple ou Google ; le serveur est trouvé automatiquement (mécanisme de découverte à définir).
- Version web : l'utilisateur tape l'adresse de son serveur (nom de domaine ou sous-domaine), puis s'authentifie avec sa méthode habituelle, par défaut sa passkey.
- Création d'un espace numérique : un parcours de création de compte, à définir ensemble, limité au strict minimum nécessaire pour créer l'espace.
- Onboarding ensuite, une fois l'espace opérationnel : tout mettre en place, se connecter à ses comptes, donner les informations nécessaires, importer ou synchroniser ses données, installer ses premières applications ou un snapshot pour une configuration rapide.
- Une ChrisApp se connecte à de nombreux comptes de plusieurs utilisateurs et gère les connexions à de multiples serveurs : espace perso, groupes, communautés, entreprises, associations, services, fournisseurs, etc.
- Annuaire Chris : optionnel, utilisé par défaut dans la configuration « simple » ; il contient le strict minimum pour associer un compte utilisateur à son serveur. Cette donnée est confidentielle et sécurisée ; l'utilisateur peut la mettre à jour ou la retirer. Une configuration « avancée », choisie dans l'espace utilisateur, est complètement autonome : l'adresse du serveur est saisie à la main.
- ChrisApp mobile demande l'accès à une fonction du téléphone seulement quand elle en a réellement besoin. Un espace dans les paramètres permet de débloquer toutes les autorisations d'un coup, si l'utilisateur le souhaite.
- Écran de connexion des ChrisApps natives : la configuration simple s'affiche par défaut, avec les modes d'authentification courants (Apple, Google, QR code, autres). Un bouton « mode avancé » permet de saisir l'adresse du serveur et de se connecter sans aucun tiers.

**Accès de la recherche et de l'IA aux données**

- L'utilisateur choisit ce qui est accessible à la recherche et ce qui est accessible à l'IA, le plus simplement possible (par exemple par catégories).
- Quatre niveaux d'accès : Public, Privé (accessible localement), Sécurisé, Coffre. Le Coffre exige le niveau d'authentification 3 (double authentification).

**Partage et permissions**

- Modèle inspiré des documents partagés type Google Docs : propriétaire, serveur où la donnée est hébergée, qui a le droit de faire quoi, en s'appuyant sur les pratiques courantes.

**IA intégrée**

- Une IA locale efficace et précise pour les petites tâches.
- Quand il faut plus de puissance, appel à une IA externe par API ; l'IA locale anonymise d'abord les données si nécessaire (noms et numéros chiffrés, déchiffrés au retour de la réponse).
- Possibilité d'installer tous les modèles d'IA existants, avec une liste interne décrivant quel modèle convient à quoi ; l'IA locale choisit les outils selon le besoin.
- Un service, interne ou externe, gère la facturation et le paiement de l'usage des IA externes.

**Actions de l'IA**

- Par défaut, quand l'IA veut agir (par exemple après une décision prise par vocal), elle fait une proposition d'action dans un centre de notifications ou dans la conversation, visible seulement par l'utilisateur concerné.
- L'utilisateur peut définir des règles d'autorisation par défaut, des processus et pipelines prédéfinis (quoi faire dans quel cas) et des modèles d'autorisation.
- Snapshots par défaut, avec possibilité de partager un snapshot.

**Réunions et voix**

- Réunions en personne et en visio.
- Fonction de vérification de l'accord de chaque participant avant l'enregistrement, par exemple par une réponse orale.
- Transcription et IA vocale doivent pouvoir tourner sur n'importe quelle machine ; l'hôte choisit parmi ses options habituelles (par défaut) ou de nouvelles options (via un magasin d'applications ou un autre moyen).

**Messagerie et relations (configuration idéale à terme)**

- La messagerie échange avec tous les canaux : WhatsApp, Telegram, Signal, messageries des réseaux sociaux, e-mails (Google, Microsoft, autres fournisseurs, IMAP).
- Groupes, communautés, canaux ; bonne gestion des discussions très actives, avec des résumés dans les notifications générés par l'IA locale quand quelque chose d'important est à savoir.
- Suivi des relations : réponses sur les canaux préférés du contact, e-mails, agenda (événements partagés), contacts, documents, sondages, etc.

**Pipeline de production**

- Sécurisé et sans friction : le mainteneur donne des instructions à Claude dans l'application Claude ; dès que les modifications sont implémentées, vérifiées et sécurisées, elles sont poussées sur le serveur et deviennent la nouvelle version.
- Évolution sans rendre les applications indisponibles pendant leurs mises à jour.
- Thèmes choisis par chaque utilisateur, appliqués dans tout l'environnement et interchangeables.
- Le système doit permettre de créer facilement de nouvelles applications et s'améliorer rapidement.
- Une version locale tourne dans Claude pour vérifier les fonctionnalités avant de pousser vers le serveur.
- Claude teste chaque brique de code avec des données fictives. À chaque modification, seuls les tests potentiellement touchés sont lancés ; la suite complète tourne de temps en temps et avant toute version publique.
- Le serveur du mainteneur tourne une version de développement, issue d'un dépôt GitHub non public, en avance sur la version publique.
- Des préversions tournent sur le serveur avec des données fictives, en attente de validation et de vérification.
- Chaque utilisateur choisit son niveau de mises à jour, jusqu'au niveau maximal (bêta ou nightly).
- Commencer par quelques applications dans le navigateur avant de créer les apps natives.

**Langues et documentation**

- La documentation du dépôt est rédigée dans toutes les langues officielles de l'application, si possible avec une traduction intégrée, et une traduction automatique pour les langues pas encore prises en charge.
- D'autres langues sont prévues plus tard ; ajouter une langue doit être simple.

**Écosystème et modèle économique**

- Chris ne vend pas l'usage du système ; il vend des produits à l'intérieur, notamment l'usage de ressources et la facturation des modèles d'IA.
- À terme, un utilisateur pourra mettre son appareil sur un marché de ressources et être rémunéré pour son usage.
- Un magasin d'applications dédié à ChrisSystem, avec plusieurs niveaux de validation, permet de voir les apps que d'autres utilisateurs viennent de publier.
- Une forge Git propre à Chris est prévue rapidement, avec les fonctions voulues.
- Au début, l'administrateur d'un serveur ajoute les utilisateurs (espaces utilisateurs) sur invitation, et limite l'usage de chaque espace : ressources, stockage, etc.
- Données des utilisateurs dans les applications : autant que possible, elles sont stockées dans l'espace numérique de l'utilisateur. Quand une app stocke des données sur les serveurs de son éditeur, l'utilisateur en reste le propriétaire et peut les supprimer de son côté sans demander l'autorisation à la plateforme ni à l'éditeur.
- Données conservées par un éditeur pour des raisons réglementaires ou techniques : seulement le strict minimum. L'utilisateur a un lien direct vers ces données et voit chez l'éditeur ce qui est conservé, son état et sa date d'expiration.

### Version 0.1 (dans le périmètre)

La v0.1 livre le socle sur lequel tout le reste s'appuie, sans fonctionnalité métier riche.

| Bloc | Contenu v0.1 | KR |
| --- | --- | --- |
| Installation | Une commande installe le serveur sur un VPS Linux (amd64 ou arm64) avec HTTPS automatique | KR2 |
| Comptes | Création du compte propriétaire, connexion sans mot de passe par défaut, invitations | KR1, KR3 |
| Espaces | Un espace personnel par utilisateur ; structure prête pour les espaces d'équipe | KR1, KR10 |
| Données | Profil, identité, contacts, fichiers ; API pour les lire et les écrire | KR3 |
| Permissions | Modèle de droits complet appliqué côté serveur, journal d'audit | KR1 |
| Interface | Application web responsive, français et anglais | KR5 |
| Exploitation | Mises à jour versionnées, migrations automatiques, sauvegarde locale avant chaque mise à jour | KR2, KR8 |

### Hors périmètre v0.1

Ces sujets sont prévus dans l'architecture mais livrés plus tard (voir Feuille de route) : workers sur les machines de l'utilisateur, ressources externes et anonymisation, applications installables tierces, IA intégrée, sauvegardes distantes, bascule multi-appareils, clients desktop et mobile, fédération entre serveurs, ChrisOS.

### Ce que la plateforme n'est pas

- Pas un service hébergé par un tiers : aucune donnée ne quitte le serveur sans une permission explicite.
- Pas un clone d'un produit existant : elle intègre des briques ouvertes (stockage, authentification) plutôt que de les réinventer.

## Principes directeurs

Sept principes, validés par le mainteneur, tranchent les cas que ce document ne prévoit pas.

1. **Souveraineté des données** : l'utilisateur possède ses données, peut tout exporter dans des formats ouverts (JSON, CSV, vCard, fichiers bruts) et tout supprimer.
2. **Refus par défaut** : aucun accès sans permission explicite, pour un humain, une application, un appareil ou l'IA.
3. **Tout est journalisé** : chaque écriture produit un événement dans un journal append-only. Ce journal sert à l'audit, au retour arrière (KR7) et à la synchronisation (KR9).
4. **Simple à héberger** : un serveur doit tourner sur un VPS de 2 vCPU et 4 Go de RAM, sans service externe obligatoire.
5. **Multilingue dès la première ligne** : aucun texte visible n'est écrit en dur ; français et anglais sont livrés ensemble.
6. **API d'abord** : l'interface web, les clients natifs, les applications et l'IA passent par la même API publique et documentée. Aucun accès direct à la base.
7. **Lisible par un agent IA** : conventions explicites, tests automatiques, décisions écrites (ADR). Un agent doit pouvoir reprendre le travail sans contexte oral.

## Architecture

Validé par le mainteneur (30/11/2026) : un cœur en Rust, des interfaces web en TypeScript et des applications en modules isolés. ChrisServer reste un seul programme découpé en modules, en deux éditions : ChrisServer (PostgreSQL, gros serveurs) et ChrisServer Lite (SQLite, petits appareils). La colonne Statut indique ce qui est validé.

> Schéma « Architecture : clients, serveur, stockage » : présent dans le document d'origine, pas encore repris en Markdown.

Les modules métier demandent chaque accès au moteur de permissions avant de toucher PostgreSQL ou le stockage ; aucun client n'atteint la base directement.

### Composants

| Composant | Rôle | Choix | Statut |
| --- | --- | --- | --- |
| Cœur de ChrisServer | Stockage, permissions, synchronisation, IA locale ; une base de code pour tous les appareils | Rust | Validé |
| Interfaces | Affichage sur navigateur, téléphone, ordinateur, dans ChrisApp | Web, TypeScript, React | Validé |
| Applications | Créées facilement, installées et mises à jour sans arrêter le système ni les autres apps | Modules isolés (WebAssembly) avec interface web | Validé |
| Base de données | Comptes, espaces, ressources, droits, métadonnées | PostgreSQL (ChrisServer), SQLite (ChrisServer Lite) | Validé |
| Stockage de fichiers | Fichiers rangés selon leur contenu (empreinte), sur plusieurs serveurs au choix de l'utilisateur, déplaçables entre ses serveurs ; versionnage choisi par dossier ou fichier ; niveaux de sauvegarde 1, 2, 3 selon la sécurité souhaitée | Disque local ou stockage compatible S3 ; détails à définir | Validé |
| Tâches de fond | Miniatures, indexation, envois, sauvegardes | File gérée dans la base de données | Validé |
| Journal des modifications | Audit, retour arrière de l'IA, snapshots, synchronisation | Journal append-only, identifiants uniques triables | Validé |
| Porte d'entrée | HTTPS automatique | Caddy (remplaçable si besoin) | Validé |
| Moteur de permissions | Décide chaque accès | Une seule fonction de contrôle + filet dans la base | Validé |
| Thèmes | Thème choisi par l'utilisateur, appliqué à tout l'environnement | Jetons de design hérités par toutes les apps, sauf si une app impose son propre thème (branding) | Validé |

### Pourquoi ces choix

- **Rust pour le cœur** : rapide, sobre en mémoire, évite une famille entière de failles de sécurité, et tourne sur tous les appareils visés (VPS, Mac, iPhone, box, Raspberry Pi, NAS, gros serveurs). Son compilateur strict aide Claude à détecter ses erreurs. Contrepartie : plus long à écrire.
- **Interfaces web** : un seul code d'interface affiché partout, y compris dans ChrisApp.
- **Applications en modules isolés** : une app ne peut ni lire hors de ses droits ni faire tomber le système ; elle se remplace à chaud.
- **Deux éditions** : PostgreSQL pour les gros serveurs, SQLite intégrée pour les petits appareils qui ne peuvent pas faire tourner un serveur de base de données.
- **Un seul programme découpé en modules** : simple à installer, sauvegarder et mettre à jour.

### Modèle de données de base

- **Utilisateur** : un compte humain, ses méthodes d'authentification, sa langue préférée.
- **Espace** : conteneur de données. Type `personnel` (un par utilisateur) ou `groupe` (équipe, projet, entreprise). Un espace peut hériter des ressources partagées par un autre (KR10).
- **Ressource** : toute donnée, typée (`profil`, `contact`, `fichier`, `dossier`, `base`, `enregistrement`). Chaque ressource a un identifiant ULID, un espace propriétaire, un parent éventuel et des métadonnées.
- **Acteur** : qui agit. Un utilisateur, un appareil, une application ou un agent IA.
- **Droit** : un acteur peut faire une action sur une ressource (détail dans la section suivante).
- **Événement** : qui a fait quoi, quand, sur quelle ressource, avec l'état avant et après.

### Structure du dépôt

À redéfinir avec la pile validée (Rust et TypeScript) ; la nouvelle structure sera soumise au mainteneur avant d'être écrite ici.

## Modèle de permissions et sécurité

Validé par le mainteneur (30/11/2026) : un modèle par relations (inspiré de Zanzibar) où chaque accès se résout en « cet acteur a-t-il ce droit sur cette ressource, directement ou par héritage ? ». Il couvre avec une seule règle les humains, les appareils, les applications (KR6), l'IA (KR7) et les espaces d'équipe (KR10).

### Les quatre notions

| Notion | Valeurs | Remarque |
| --- | --- | --- |
| Acteur | utilisateur, appareil, application, agent IA, groupe | Une application ou l'IA agit toujours pour le compte d'un utilisateur, jamais au-delà de ses droits |
| Action | `lire`, `créer`, `modifier`, `supprimer`, `partager`, `administrer` | `partager` permet d'accorder à autrui au plus ses propres droits |
| Portée | un espace, un type de ressource dans un espace, une ressource précise, un champ | Le grain « champ » sert aux données sensibles du profil (adresse, numéro d'identité) |
| Condition | date d'expiration, appareil de confiance, réseau, nombre d'usages | Optionnelle |

### Règles de résolution

1. Refus par défaut.
2. Le propriétaire d'un espace a tous les droits sur ses ressources.
3. Les droits descendent : un droit sur un dossier vaut pour son contenu, un droit sur un espace vaut pour ses ressources.
4. Un refus explicite l'emporte sur toute autorisation.
5. Droit effectif d'une application ou de l'IA = intersection de ses autorisations et des droits de l'utilisateur pour qui elle agit.

### Rôles prédéfinis

Validé : rôles sur le modèle des documents partagés type Google Docs. Les rôles sont des paquets de droits, pas une logique à part : Propriétaire, Éditeur, Commentateur, Lecteur, plus Administrateur pour les espaces d'équipe. Chaque donnée a un seul propriétaire (une personne ou un espace) et est hébergée sur le serveur de ce propriétaire. Partage avec une personne, un groupe ou par lien (ouvert ou réservé aux comptes Chris, avec expiration possible) ; options : interdire le repartage, le téléchargement ou la copie, transférer la propriété, voir qui a consulté ou modifié quoi. Un invité d'un autre serveur accède à distance ; copie hors ligne seulement si le propriétaire l'autorise. L'utilisateur peut aussi donner à des personnes de confiance un accès à certains types de données.

### Consentement des applications et de l'IA

Une application déclare dans son manifeste les types de données et actions dont elle a besoin. À l'installation, l'utilisateur accorde ou refuse chaque demande, puis peut restreindre à des ressources précises. L'agent IA suit le même mécanisme : ses écritures portent son identité dans le journal et restent annulables.

### Mise en œuvre

- Toute vérification passe par une fonction unique `can(acteur, action, ressource)` du module `permissions`. Aucun autre module ne décide d'un accès.
- Row-Level Security PostgreSQL ajoute un filet : une requête oubliant le contrôle ne renvoie rien d'un autre espace.
- Chaque refus et chaque changement de droit est journalisé.

### Sécurité de base

- Authentification (mainteneur) : méthodes au choix de l'utilisateur, dont compte Apple, compte Google, passkeys et liens magiques générés à chaque connexion et envoyés par e-mail ; mot de passe seulement en option, jamais par défaut. Niveaux d'authentification en cours de définition.
- Chiffrement : TLS partout ; chiffrement au repos du disque recommandé à l'installation ; sauvegardes chiffrées côté client (KR8).
- Secrets : jamais dans le dépôt ; fichier `.env` généré à l'installation, droits 600.
- Signalement des failles : fichier `SECURITY.md` avec une adresse dédiée et un délai de réponse.
- Niveaux d'accès des données (mainteneur) : Public, Privé (accessible localement), Sécurisé, Coffre. Le Coffre n'est accessible qu'avec le niveau d'authentification 3 (double authentification). Définitions détaillées en cours (D6).

### Niveaux d'authentification

Validé par le mainteneur (30/11/2026). Chaque méthode a une force, chaque niveau exige une force minimale. L'authentification se gère au niveau de l'espace numérique : une application demande le niveau voulu à l'espace et en hérite, sans gérer elle-même la connexion.

| Niveau | Exigence | Exemples d'usage |
| --- | --- | --- |
| 1. Accès courant | Une méthode au choix : lien magique par e-mail, Apple, Google, passkey (mot de passe en option seulement). Sur un appareil partagé, la session se ferme quand la personne s'en va ou après une courte inactivité | Messages, notes, contacts |
| 2. Présence prouvée | Une méthode qui prouve la présence de la personne, pas seulement la connaissance d'un code : Face ID ou équivalent sur son propre téléphone, clé physique | Données Sécurisées, partage hors de Chris, installation d'une app, droits donnés à l'IA |
| 3. Double authentification | Deux méthodes de nature différente | Coffre, export complet, changement de méthodes de connexion |
| 4. Personnes de confiance | Niveau 3 + accord de personnes choisies par l'utilisateur (par exemple 2 sur 3) | Récupération de compte, suppression totale, actions que l'utilisateur désigne |

- Chacun a son propre téléphone : Face ID et équivalents servent au départ ; d'autres méthodes et appareils s'ajouteront plus tard. Chaque membre dispose d'au moins un moyen sécurisé de s'authentifier.
- L'utilisateur choisit quelles méthodes il associe à chaque niveau et quel niveau protège chaque catégorie de données et chaque action. Il peut relever un niveau librement ; pour le baisser, le système affiche une alerte et demande une confirmation au niveau supérieur.
- « Appareil de confiance » (session longue) : option pour qui garde un appareil longtemps, jamais par défaut.

### Niveaux d'accès aux données

Validé par le mainteneur (30/11/2026). Chaque donnée appartient à une catégorie (Personnel, Pro, Famille, Santé, Finances, Identité…), et chaque catégorie reçoit un niveau par défaut, modifiable pour un dossier ou un élément ; le contenu d'un dossier en hérite.

| Niveau | Recherche | IA locale | IA externe | Ouverture |
| --- | --- | --- | --- | --- |
| Public | Oui | Oui | Oui, après anonymisation si nécessaire | Selon les partages |
| Privé | Oui | Oui | Non, rien ne sort du serveur | Niveau 1 |
| Sécurisé | Titres seulement | Sur demande explicite | Non | Niveau 2 |
| Coffre | Non | Non | Non | Niveau 3 ; données chiffrées |

## Licence open source

Décidé par le mainteneur (30/11/2026) : **AGPL-3.0-or-later** pour ChrisServer ; **Apache-2.0** pour le kit de développement et pour les applications installables sur les serveurs, afin que la communauté développe ses apps et fasse des forks librement. Les apps natives (ChrisApp) ne sont pas publiées sur un dépôt public au début. Chris ne vend pas l'usage du système lui-même : il vend des produits à l'intérieur (usage de ressources, facturation des modèles d'IA…). Documentation sous CC BY-SA 4.0, avec les exemples de code de la documentation sous Apache-2.0 pour qu'ils soient réutilisables librement.

| Licence | Effet | Pour | Contre |
| --- | --- | --- | --- |
| AGPL-3.0 (proposée) | Copyleft fort, y compris pour l'usage en réseau | Les améliorations reviennent à la communauté ; modèle de Nextcloud, Mastodon, Immich | Certaines entreprises l'évitent |
| MPL-2.0 | Copyleft par fichier | Compromis, intégration plus facile dans du code propriétaire | Un hébergeur peut fermer ce qu'il ajoute autour |
| Apache-2.0 | Permissive, avec clause brevets | Adoption maximale | Aucune protection contre une reprise fermée |

- Contributions (décidé) : une ligne de certification dans chaque contribution (DCO), sans accord de cession. Chaque contributeur reste propriétaire de son code ; Chris ne pourra pas changer de licence sans l'accord de chacun.
- Chaque fichier source porte un en-tête SPDX indiquant sa licence.
- Dépendances : uniquement des licences compatibles (MIT, BSD, Apache-2.0, ISC, MPL-2.0, LGPL). Un contrôle automatique bloque les autres.

## Internationalisation français et anglais

Français et anglais sont deux langues natives, livrées ensemble à chaque version : aucune fonctionnalité n'est fusionnée si l'une des deux traductions manque. L'architecture accepte d'autres langues sans changement de code.

### Textes de l'interface

- Bibliothèque proposée : i18next avec le format ICU MessageFormat (pluriels, genres, variables).
- Catalogues dans `packages/i18n/locales/fr/*.json` et `packages/i18n/locales/en/*.json`, un fichier par domaine (`common`, `auth`, `files`…).
- Clés sémantiques en anglais, en points : `files.upload.button`. Jamais la phrase elle-même comme clé.
- Aucun texte visible en dur dans le code : une règle de lint le bloque.
- La CI vérifie que les deux catalogues ont exactement les mêmes clés et les mêmes variables.
- Les types TypeScript sont générés depuis le catalogue français : une clé inconnue est une erreur de compilation.

### Formats et langue

- Dates, nombres, devises et listes passent par l'API `Intl` du navigateur ou de Node, jamais par un formatage manuel.
- Langue choisie : préférence du compte, sinon langue du navigateur, sinon français.
- Le serveur stocke les dates en UTC et le fuseau de l'utilisateur dans son profil.
- L'interface supporte déjà l'écriture de droite à gauche (propriétés CSS logiques), pour ne pas bloquer l'arabe ou l'hébreu plus tard.

### Messages de l'API et du serveur

- L'API renvoie des codes d'erreur stables (`PERMISSION_DENIED`) avec leurs paramètres ; le client les traduit.
- Les courriels et notifications envoyés par le serveur utilisent les mêmes catalogues, dans la langue du destinataire.
- Les journaux techniques restent en anglais, pour l'outillage.

### Contenu des utilisateurs

Les données des utilisateurs ne sont pas traduites. La recherche plein texte indexe chaque contenu avec le dictionnaire de sa langue détectée (français ou anglais).

## Environnements, publication et mise à jour

Le code est écrit et testé dans des sessions Claude, validé par la CI GitHub, publié sous forme d'images de conteneurs versionnées, puis installé sur les serveurs. Aucun serveur de production ne compile de code.

> Schéma « Cycle de livraison : du code à la production » : présent dans le document d'origine, pas encore repris en Markdown.

Une CI rouge renvoie le travail à la session Claude ; seule une version étiquetée et publiée atteint la préprod puis la production.

### Les quatre environnements

| Environnement | Où | Données | Usage |
| --- | --- | --- | --- |
| Local | Session Claude : app Claude sur le Mac (navigateur intégré, le mainteneur clique lui-même) ou session cloud (Claude teste et envoie des captures) | Fictives | Coder, lancer les tests touchés, vérifier les fonctionnalités avant de pousser |
| Tests automatiques | Sur chaque modification, dans le dépôt privé | Base éphémère | Tests touchés à chaque modification ; suite complète de temps en temps et avant toute version publique |
| Préversion | Serveur du mainteneur, instance temporaire | Fictives | Validation et vérification avant de devenir la version de développement |
| Développement | Serveur du mainteneur (VPS) | Réelles | Version du dépôt privé, en avance sur la version publique |
| Publique | Serveurs des autres utilisateurs | Réelles | Versions publiées depuis le dépôt public |

Deux dépôts GitHub (validé) : un dépôt privé où l'on développe, et le dépôt public qui reçoit chaque version publiée. Une forge Git propre à Chris remplacera GitHub plus tard.

### Développer dans Claude

- Le dépôt contient un `CLAUDE.md` qui renvoie vers ce document et liste les commandes de build, de test et de contrôle des traductions (à définir avec la pile Rust et TypeScript).
- Un script de démarrage de session installe les dépendances et lance la base de données dans l'environnement de Claude.
- Les agents ne touchent jamais la version de développement ni la version publique directement : tout passe par une demande de modification.

### Tests

- Unitaires et d'intégration : outils de test de Rust pour le cœur, avec une vraie base de données, PostgreSQL et SQLite (pas de simulation de la base).
- Bout en bout : Playwright sur l'interface web, en français et en anglais.
- Permissions : une suite dédiée vérifie chaque règle de résolution, y compris les refus.
- Seuil : toute pull request ajoute ou met à jour les tests du code qu'elle modifie.

### Publier une version

- Versions sémantiques (`1.4.2`). Commits au format Conventional Commits ; le changelog et le numéro sont produits automatiquement.
- Une étiquette `vX.Y.Z` déclenche la construction des images multi-architecture (amd64, arm64), signées, publiées sur le registre GitHub (ghcr.io).
- Trois canaux : Stable, Récente, Bêta (en anglais : Stable, Latest, Beta).

### Installer et mettre à jour un serveur

- Installation : un script télécharge les fichiers de `deploy/`, génère les secrets, demande le nom de domaine et lance Docker Compose. Prérequis : Linux avec Docker, 2 vCPU, 4 Go de RAM, un nom de domaine.
- Mise à jour : commande `chrisserver update` qui sauvegarde la base, télécharge la nouvelle image, applique les migrations, vérifie la santé du service et revient à la version précédente en cas d'échec.
- Migrations : toujours en avant, compatibles avec la version précédente pendant une version (ajouter, migrer, puis supprimer à la version suivante).
- Mises à jour automatiques : chaque utilisateur choisit l'un des trois niveaux (Stable, Récente, Bêta).
- Supervision : point de santé `/healthz`, journaux JSON, métriques Prometheus optionnelles.

## Règles pour les agents IA

Un agent qui travaille sur le dépôt suit ces règles sans exception ; elles seront recopiées dans `CLAUDE.md`.

1. Lire ce document et les ADR de `docs/adr/` avant toute modification d'architecture.
2. Une tâche = une branche = une pull request, petite et centrée sur un seul sujet.
3. Ne jamais pousser sur `main`, ne jamais fusionner sa propre pull request sans accord du mainteneur.
4. Tout texte visible passe par les catalogues `fr` et `en`, ajoutés dans la même pull request.
5. Toute lecture ou écriture de données passe par `can()` ; jamais de requête qui contourne le module `permissions`.
6. Toute modification de schéma passe par une migration versionnée, testée dans les deux sens de compatibilité.
7. Le lint, les tests touchés par la modification et le contrôle des traductions passent avant d'ouvrir la demande de modification.
8. Ne jamais désactiver ou ignorer un test pour faire passer la CI.
9. Aucun secret, jeton ou donnée personnelle réelle dans le code, les tests, les journaux ou les commits.
10. Toute dépendance ajoutée est justifiée dans la pull request (besoin, licence, maintenance).
11. Une décision qui modifie ce document s'écrit d'abord en ADR (contexte, décision, conséquences), puis ce document est mis à jour.
12. Langue : messages de commit, code et commentaires en anglais pour la communauté ; documentation de référence selon D7.

## Clients natifs et magasins d'applications

Décidé (mainteneur, 30/11/2026) : chaque plateforme type App Store fournit une application Chris, une application native minimale, publiée dans son store, qui sert seulement à s'authentifier et à se connecter au bon serveur. Les modules et l'interface sont ensuite servis par le serveur en web (HTML, CSS, JavaScript) et affichés dans l'application. Ainsi, une nouvelle fonctionnalité arrive avec la mise à jour du serveur, sans nouvelle version dans les magasins.

### Ce que fait l'application native

- Choisir le serveur : saisie de l'adresse, lecture d'un QR code affiché par l'interface web, ou découverte sur le réseau local. Plusieurs serveurs possibles (personnel, équipe).
- S'authentifier : passkey ou OAuth 2.1 avec PKCE dans le navigateur système ; jetons rangés dans le trousseau du système.
- Afficher l'interface du serveur dans une vue web, en vérifiant que le serveur est bien celui choisi.
- Apporter ce que le web ne fait pas bien : notifications push, partage depuis les autres apps, biométrie, accès aux photos et fichiers, synchronisation en arrière-plan, mode hors ligne minimal.

### Ce que les magasins autorisent

Les magasins interdisent de télécharger du code natif après l'installation, mais acceptent le contenu web chargé depuis un serveur. Ce principe respecte donc leurs règles, à deux conditions : l'application apporte une vraie valeur native, et elle n'achète ni ne vend de contenu numérique hors de leur système de paiement.

| Plateforme | Distribution | Code supplémentaire après installation | Point d'attention |
| --- | --- | --- | --- |
| iPhone, iPad | App Store | Web uniquement (WebKit) | Une app qui ne fait qu'emballer un site peut être refusée : les fonctions natives ci-dessus la justifient |
| Android | Google Play ; F-Droid et APK direct en option | Web uniquement sur Play | F-Droid convient bien à un projet open source |
| Mac | Mac App Store | Web uniquement, application en bac à sable | Pas d'installation de composants système |
| Mac | Hors magasin, signée Developer ID et notarisée | Composants supplémentaires possibles, eux aussi signés | Nécessaire pour un agent worker ou un serveur local (KR4, KR9) |
| Linux | Flathub, Snap, AppImage, paquets .deb et .rpm | Libre ; permissions Flatpak à déclarer | Pas de validation éditoriale |
| Windows | Microsoft Store ou installateur signé | Libre hors magasin | Plus tard |

### Conséquences pour l'architecture

- Une seule base de code native proposée : Tauri 2, qui cible iOS, Android, macOS, Windows et Linux et réutilise l'interface web.
- L'interface web est conçue pour mobile et tactile dès la v0.1, puisqu'elle sera celle des apps.
- Le serveur expose un pont versionné entre l'interface web et les fonctions natives (notifications, fichiers, biométrie). Une interface récente doit détecter une app ancienne et s'en passer proprement.
- Les fonctions qui exigent du code natif installé (agent worker, serveur sur un Mac) passent par la version hors magasin, notarisée, et par les paquets Linux.
- Licence (décidé) : ChrisApp n'est pas publiée sur un dépôt public au début ; le kit de développement est sous Apache-2.0, car les conditions de l'App Store sont jugées incompatibles avec la GPL et l'AGPL (voir D3).
- Comptes développeur nécessaires : Apple Developer Program (99 USD par an) et Google Play Console (25 USD une fois).

## Feuille de route KR3 à KR10

Les KR3 à KR10 s'ajoutent par phases sur le socle de la v0.1, sans dates fixées à ce stade. La dernière colonne indique ce que le socle prépare déjà, pour éviter une refonte.

| Phase | KR | Contenu | Déjà préparé par le socle |
| --- | --- | --- | --- |
| 1 | KR3 | Bases personnelles (tables définies par l'utilisateur), import de contacts et fichiers, multi-utilisateurs complet | Type `base` en JSONB, espaces personnels, invitations |
| 1 | KR8 | Sauvegardes automatiques chiffrées vers un disque, un autre serveur ou un stockage S3 ; restauration testée chaque mois | Sauvegarde avant mise à jour, fichiers adressés par empreinte |
| 2 | KR5 | ChrisApp, app native minimale (Tauri 2), qui affichent l'interface du serveur : Mac d'abord, puis iPhone, iPad, Android, Linux et Windows (voir Clients natifs) | API publique, SDK TypeScript, interface web responsive |
| 2 | KR4 | Agent léger installé sur l'ordinateur, le téléphone ou un autre VPS ; il exécute des tâches et expose ses ressources. Missions vers des ressources externes, avec anonymisation des données envoyées | Acteur `appareil`, file de tâches, droits par ressource |
| 3 | KR7 | IA intégrée : lit et modifie les données dans la limite de ses droits ; chaque action journalisée et annulable | Acteur `agent IA`, journal avec état avant et après |
| 3 | KR6 | Applications installables avec manifeste, consentement donnée par donnée, catalogue | Modèle de consentement, SDK, OAuth 2.1 |
| 4 | KR10 | Espaces entreprise, projet, équipe qui héritent des données partagées par leurs membres | Espaces de type `groupe`, héritage des droits, rôles |
| 4 | KR9 | Continuité multi-appareils : réplique sur un second appareil, bascule si le serveur principal tombe | Journal d'événements ordonné, identifiants ULID sans collision |

L'ordre proposé met les sauvegardes (KR8) en phase 1 : dès que des données réelles sont stockées, leur perte devient le premier risque.

Décidé par le mainteneur (30/11/2026) : commencer par quelques applications dans le navigateur, puis créer les apps natives. Les sauvegardes restent en phase 1.

## Décisions ouvertes

Toutes les décisions de ce tableau sont tranchées par le mainteneur (30/11/2026) ; plus rien ne bloque la création des dépôts. Licence de la documentation et signature des contributions tranchées aussi (voir Licence).

| N° | Question | Recommandation | Statut |
| --- | --- | --- | --- |
| D1 | Nom du projet et du dépôt | Chris : ChrisServer (serveur), ChrisApp (app native, affichée Chris), ChrisOS (futur OS) | Décidé |
| D2 | Licence du code | AGPL-3.0-or-later, contributions sous DCO | Décidé |
| D3 | Licence du SDK client et des apps natives | Apache-2.0 pour le kit de développement et les apps installables sur les serveurs ; ChrisApp non publiée sur un dépôt public au début | Décidé |
| D4 | Pile technique | Cœur en Rust, interfaces web en TypeScript (React), apps en modules isolés ; PostgreSQL et SQLite (Lite) | Décidé |
| D5 | Préproduction sur le VPS | Préversions sur le serveur avec données fictives, en attente de validation | Décidé |
| D6 | Chiffrement de bout en bout | Remplacé par les niveaux d'accès Public, Privé, Sécurisé, Coffre ; définitions en cours | Décidé |
| D7 | Langue de la documentation du dépôt | Toutes les langues officielles de l'application, traduction intégrée si possible, traduction automatique pour les autres (mainteneur) | Décidé |
| D8 | Hébergeur du code | Deux dépôts GitHub (privé pour le développement, public pour les versions) ; pas de miroir ; forge Git propre à Chris plus tard | Décidé |
| D9 | Ouverture à d'autres utilisateurs | Ajout des utilisateurs sur invitation de l'admin, avec limites par espace (ressources, stockage…) fixées par l'admin | Décidé |

## Glossaire

| Terme | Définition |
| --- | --- |
| ADR | Architecture Decision Record : fiche courte qui consigne une décision, son contexte et ses conséquences |
| AGPL | Licence open source qui impose de publier les modifications, y compris quand le logiciel est offert en service en ligne |
| Appareil | Machine de l'utilisateur reliée au serveur (ordinateur, téléphone, autre VPS) |
| DCO | Developer Certificate of Origin : le contributeur certifie par une ligne dans le commit qu'il a le droit de soumettre son code |
| Espace | Conteneur de données, personnel ou de groupe |
| Journal d'événements | Trace append-only de toutes les écritures, avec l'état avant et après |
| Passkey | Identifiant de connexion sans mot de passe, basé sur WebAuthn |
| Ressource | Toute donnée stockée : profil, contact, fichier, base, enregistrement |
| Row-Level Security | Mécanisme de PostgreSQL qui filtre les lignes visibles selon l'utilisateur de la requête |
| Acteur | Qui agit : utilisateur, appareil, application ou agent IA |
| ULID | Identifiant unique triable par date, générable sur n'importe quel appareil sans collision |
