---
sidebar_position: 14
---

# Paramètres (Admin)

## Statut : livré — route unique `/parametres`

Menu du profil → **Paramètres**. Réservé au rôle Admin. Un Membre qui ouvre l'adresse voit
« Cette page est réservée aux administrateurs de votre organisation. » L'API refuse aussi
ces actions : le masquage de l'écran ne suffit pas.

L'Admin du client n'utilise pas `/operator` ni `/plateforme`. Le découpage, les formats,
les hôtes et les dossiers autorisés sont réglés par le Support NaNo-IA. Voir
[Gouvernance — intervention Support](./gouvernance.md#intervention-support).

Vue d'ensemble : [Fonctionnalités et valeur](./pour-le-dirigeant.md). Isolation et licence :
[Gouvernance](./gouvernance.md).

## Valeur pour le dirigeant

C'est le tableau de bord de l'organisation, pas celui de NaNo-IA. L'Admin voit qui occupe
un siège, dans quel département, et peut couper un accès sans attendre l'éditeur.

Le contrat affiché (offre, sièges, échéance) vient de la licence. Il n'y a pas de compteur
de questions. L'analytique compte des personnes, des départements et des documents. Elle
n'affiche pas le contenu des fichiers.

Une politique écrite ici est un texte montré aux gens. Elle n'est pas injectée comme
instruction cachée au modèle.

## Qui configure

Même partage que `SPEC-CONSOLE-ADMIN.MD` et `SPEC-SOURCES-DEPARTEMENT.md`.

| Réglage | Qui | Où |
|---|---|---|
| Utilisateurs, départements, sessions, politiques, contrat, analytique | Admin | `/parametres` |
| Racine réseau, hôte et port SQL | Support | `/plateforme` → Partages, Connexions |
| Fiche SQL, vues, rattachement au département | Admin | Paramètres → Bases de données, puis détail du département |
| Application Google / Microsoft | Admin | Paramètres → Connexions. Le secret n'est plus relu. |
| Activer Programmé | Admin | Paramètres → Programmé |
| Langue de l'organisation | Admin | Paramètres → Langue |
| Langue de son interface | Chaque compte | `/compte`, ou Paramètres → Langue pour l'Admin |
| Licence (sièges, échéance) | Operator émet le jeton ; Admin le colle | Contrat. L'Admin ne tape pas un nouveau plafond. |
| Découpage et formats | Support | `/plateforme`. Absent de Paramètres. |

## Les sections

L'écran a une **Vue d'ensemble**, puis Administration, Sécurité, Finances, Données et
Préférences. La recette `USE-CASE-QA-CONSOLE-ADMIN.md` décrit encore six sections
(Utilisateurs à Analytique). L'écran en compte davantage.

| Section | Ce que l'Admin fait | Ce qu'il n'obtient pas |
|---|---|---|
| **Utilisateurs** | Inviter, chercher, renvoyer, révoquer, changer les départements d'un membre, forcer une reconnexion, désactiver ou réactiver un membre | Supprimer le propriétaire. Nommer un Admin délégué : le propriétaire seulement |
| **Départements** | Créer, renommer, supprimer un département métier. Y attacher un lecteur, un Drive ou une vue déjà préparée | Renommer ou supprimer le département par défaut (Service TI) |
| **Sessions** | Délai de reconnexion (1 à 30 jours) et d'inactivité (15 à 1 440 minutes). Révoquer toutes les sessions, y compris la sienne | Une session qui resterait ouverte après révocation |
| **Politiques** | Brouillon, publier, archiver. Catégorie, titre, consigne, sévérité | L'accusé de lecture des politiques bloquantes : pas encore livré |
| **Contrat** | Lire l'organisation, l'offre, les sièges, l'échéance, la durée restante. Demander un renouvellement. Coller un jeton RS256 | Modifier le plafond à la main. Ça se fait par une nouvelle licence |
| **Analytique** | Actifs, actifs sur 30 jours, invitations en attente, départements, documents | Le texte des documents ou des questions |
| **Bases de données** | Fiche SQL sur un point déjà autorisé, vues, test, aperçu | Saisir l'hôte. Un compte qui peut écrire est refusé sur PostgreSQL et SQL Server |
| **Programmé** | Activer ou couper le module pour les membres | Enregistrer un horaire. La page membre n'en a pas encore |
| **Connexions** | Identifiants OAuth Google (et Microsoft) de l'organisation | Lancer un scan. Le compte Drive se branche ensuite |
| **Langue** | Langue de l'Admin, et langue par défaut de l'organisation | |

Si un accès Support NaNo-IA est ouvert, une bannière le dit : courriel et date de fin.
Elle ne liste pas les documents lus.

## Invitation

Deux modes.

- **Courriel** : une adresse valide, un département métier. Le siège est réservé tant que
  l'invitation est en attente, y compris un code non utilisé.
- **Fiche imprimée** : nom, identifiant local, courriel de contact facultatif. Le code à
  usage unique s'affiche une fois, à remettre en main propre. Le mot de passe permanent
  est choisi par la personne.

Le bouton **Nouvel utilisateur** reste inactif tant qu'aucun département n'existe.
Une case permet de nommer la personne responsable du département choisi.

Désactiver un membre coupe ses sessions et libère le siège. Les documents ne sont pas
effacés.

## Lecteurs réseau

Depuis un département : nom du lecteur, racine déjà autorisée (un libellé, jamais un
chemin saisi à la main), sous-dossier, synchronisation. Si le déploiement ne les propose
pas, l'écran le dit. Rien n'est indexé depuis le poste de l'Admin.

## Bases de données

Paramètres → **Bases de données**. L'Admin choisit un point déjà autorisé par le Support
(le libellé seul), puis saisit la base, l'utilisateur, le mot de passe et les vues. Il ne
saisit pas l'hôte. Le test de compte SQL est sur cet écran, pas sur `/plateforme`.

Une vue d'interrogation se déclare ici (colonnes visibles, masquées ou exclues, paramètres,
limite de 1 à 200 lignes, **Tester / Aperçu**, **Modifier la vue**, suppression unitaire).
Une vue de texte s'active ensuite pour un département. La recette QA note encore que
l'ingestion réelle de ces vues de texte n'est pas branchée (écart E-3) : un passage
affiché réussi ne prouve pas que des documents sont entrés dans l'index.

## Connexions

Paramètres → **Connexions**. L'Admin enregistre l'application Google (Gmail, Drive) et
Microsoft de l'organisation. Le secret est chiffré et n'est plus renvoyé. Tant que
Connexions est vide, Plugins ne peut pas demander l'accord d'un compte.

Le Drive de département : la spec et la recette QA (écart E-2) disent que le scan de ce
Drive n'est pas confirmé. Le scan du Drive **personnel** existe côté membre, si l'Admin
l'a activé dans Plugins.

## Programmé

Paramètres → **Programmé**. Interrupteur, puis **Enregistrer**. Voir [Programmé](./programme.md).

## Fonctions du même rôle, hors de cette page

Paramètres ne contient pas le travail documentaire. Un Admin y accède comme un membre.

| Écran | Usage |
|---|---|
| [Compétences](./competences.md) | Créer, importer, réutiliser une consigne. `/competences` |
| [Mémoire](./memoire.md) | Sa fiche et ses instructions, pas celles des autres |
| [Tâches](./taches.md) | Ses questions lancées, pas celles des autres |
| [Plugins](./plugins.md) | Installer Gmail, Agenda, Drive. `/plugins` |
| [Programmé](./programme.md) | Page membre, une fois le module activé |
| [Calebasse, vase, chat](./fonctionnalites.md) | Bibliothèque, vases, Studio |
| [Compte](./compte.md) | Son identité, en lecture |

**Plugins** n'est pas une section de Paramètres. L'Admin y installe les plugins.
Le membre y entre aussi, pour relier **son** compte.
