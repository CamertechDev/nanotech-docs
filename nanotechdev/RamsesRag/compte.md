---
sidebar_position: 15
---

# Compte (membre)

## `/compte` : identité en lecture, préférences modifiables

Menu du profil → **Compte**. Tout utilisateur connecté l'ouvre : Membre, Admin,
responsable de département.

L'écran dit qui est la personne. Il ne sert pas à changer le mot de passe, le rôle ou
l'organisation. Pour cela, le texte de la page renvoie à l'administrateur. La langue
et le thème se règlent ici.

Vue d'ensemble : [Fonctionnalités et valeur](./pour-le-dirigeant.md).

## Qui configure

| Réglage | Qui | Où |
|---|---|---|
| Courriel, rôle, organisation, départements | Admin | Paramètres → Utilisateurs. Pas cet écran. |
| Mot de passe | La personne, hors de `/compte` (activation ou récupération) | L'écran Compte ne le change pas. |
| Langue de l'interface | Le compte lui-même | `/compte` → Préférences. Enregistrée, rechargée. |
| Thème | Le compte, dans ce navigateur | `/compte` → Préférences. |
| Langue par défaut de l'organisation | Admin | Paramètres → Langue |
| Liste du département | Lecture seule pour le responsable | Onglet Département. Inviter reste dans Paramètres. |

## Valeur pour le dirigeant

L'identité reste tenue par l'organisation. Un membre voit son courriel, son rôle et le nom
de l'organisation. Il ne s'attribue pas un siège, ne se nomme pas Admin et ne change pas
son mot de passe depuis cet écran.

S'il est responsable d'un département, il voit la liste des collègues de ce département.
Il ne les invite pas, ne les désactive pas et ne lit pas leurs documents, leurs tâches ni
leur mémoire depuis cette page. Ces actions restent dans
[Paramètres](./parametres.md), et seulement pour un Admin.

## Onglet Profil

Affiché pour tout le monde.

| Ligne | Contenu |
|---|---|
| Email | Celui de la session |
| Rôle | Membre ou Admin |
| Organisation | Nom du tenant |
| Utilisateur | Nom affiché et courriel |
| Langue | Choix enregistré sur le compte, appliqué sur les autres appareils |
| Thème | Défaut, RAMSES ou Noir, gardé dans ce navigateur |

## Onglet Département

Il n'apparaît que si la personne est **responsable** d'au moins un département. Le titre
« Responsable » s'affiche alors sous le titre de la page.

La liste, en lecture, donne pour chaque personne : nom, courriel, rôle, et si elle est
responsable. S'il y a plusieurs départements, un menu permet de passer de l'un à l'autre.
Une liste vide dit « Aucun membre dans ce département. »

## Fonctions du membre, hors de cette page

Le compte n'est pas le menu de travail. Ces écrans sont ceux d'un Membre et d'un Admin.
Un Membre n'a pas **Paramètres**.

| Écran | Usage |
|---|---|
| [Compétences](./competences.md) | Découvrir un exemple, importer un fichier contrôlé, créer un brouillon avec RAMSES |
| [Mémoire](./memoire.md) | Sa fiche et ses instructions seulement |
| [Tâches](./taches.md) | Lancer, suivre, annuler ses tâches |
| [Plugins](./plugins.md) | Relier son compte aux plugins installés par l'Admin |
| [Programmé](./programme.md) | Page visible. Aucun horaire tant que le module n'est pas activé, et aucun horaire enregistrable ensuite |
| [Calebasse, vase, chat](./fonctionnalites.md) | Questions, documents, livrables |
