---
sidebar_position: 16
---

# Plugins

## Statut : catalogue livré — Gmail, Agenda et Drive — le scan Drive de département n'est pas confirmé

Plugins (`/plugins`) n'est pas une section de [Paramètres](./parametres.md). Admin et
Membre y entrent. Ils n'y voient pas la même chose.

Vue d'ensemble pour un dirigeant : [Fonctionnalités et valeur](./pour-le-dirigeant.md).

## Qui configure

| Réglage | Qui | Où |
|---|---|---|
| Application Google / Microsoft de l'organisation | Admin | Paramètres → Connexions. Sans cela, l'accord de compte ne part pas. |
| Installer Gmail, Google Agenda, Google Drive | Admin | `/plugins` |
| Activer le scan du Drive personnel, le lecteur réseau côté plugins | Admin | Même page |
| Relier **son** compte Google | Le membre, ou l'Admin pour lui-même | `/plugins`. Le jeton n'est pas renvoyé au navigateur. |
| Scanner son Drive personnel | Le membre, si l'Admin a activé le scan | Bouton **Scanner mon Drive**. Les fichiers entrent en visibilité Personnel. |

Un membre ne voit que les plugins déjà installés. S'il n'y en a aucun : « Un
administrateur active Gmail, l'agenda ou Drive. »

## Valeur pour le dirigeant

L'organisation décide quels outils de messagerie existent. Un employé ne branche pas
Gmail tout seul. Le compte relié reste le sien. Un collègue ne lit pas ce Drive.

## Ce que l'écran ne fait pas

Le Drive de **département** : la spec `SPEC-SOURCES-DEPARTEMENT.md` et la recette QA
(écart E-2) disent que ce scan n'est pas confirmé. Relier un compte n'indexe pas, à
soi seul, le Drive du département.

Les agents Knowledge, SQL et IoT ne passent pas par cette page. Le bouton **Agent**
de la barre affiche « Pas encore disponible ».

## Comment le vérifier

1. Sans Connexions Google, l'Admin ne peut pas terminer l'installation.
2. Après installation, un membre voit la carte. Un plugin non installé n'apparaît pas.
3. Relier un compte. Aucun jeton n'apparaît dans la page ni dans les journaux.
4. Scan personnel activé : **Scanner mon Drive** est proposé. Scan coupé : le membre
   lit qu'il doit contacter l'administrateur.
