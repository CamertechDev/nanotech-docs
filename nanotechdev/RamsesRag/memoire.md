---
sidebar_position: 11
---

# Mémoire et instructions

## Statut : instructions livrées — la fiche se saisit à la main — l'écriture après une réponse n'est pas branchée

La page `/memoire` s'appelle **Mémoire & instructions**. Les instructions disent comment
rédiger. La mémoire est la fiche durable d'un membre. Les deux partent avec chacune de
ses questions. Le navigateur n'envoie ni l'une ni l'autre : le serveur les charge pour
la session.

Vue d'ensemble pour un dirigeant : [Fonctionnalités et valeur](./pour-le-dirigeant.md).

## Qui configure

| Réglage | Qui | Où |
|---|---|---|
| Instructions (≤ 1 500 caractères) et compétence par défaut | Le membre, pour lui seul | `/memoire` → carte Instructions, bouton **Enregistrer** |
| Utiliser la mémoire, données sensibles, import / export | Le même membre | `/memoire` → carte Mémoire |
| Générer à partir des conversations | Préférence enregistrée seulement | Interrupteur marqué **Bientôt** |
| Lire la fiche d'un collègue | Personne, y compris un Admin | RLS. Un second compte voit une page vide. |

Couper **Utiliser la mémoire** n'enlève pas les instructions.

## Valeur pour le dirigeant

L'historique du chat vit dans le navigateur. Le vider, changer de poste ou perdre le cache
ne doit pas effacer ce que la personne a déjà confié : son métier, ses dossiers, la forme
de livrable voulue.

La fiche reste dans l'instance du client. Un Operator n'est pas membre et ne la lit pas.
Un compte Support n'en reçoit pas plus qu'il ne reçoit de documents. Un autre membre, même
Admin, ne lit pas la fiche d'un collègue.

L'employé peut la couper. Les questions suivantes partent alors sans elle. Il peut aussi
refuser l'enregistrement des données sensibles (santé, croyance religieuse).

## Ce que l'employé voit

Menu du profil → **Mémoire & instructions**, pour un Admin ou un Membre.

Trois cartes.

1. **Instructions**
   - Texte « Comment RAMSES doit-il rédiger ses réponses ? », compteur `N / 1500`.
   - **Compétence de réponse par défaut**, ou **Aucune**.
   - **Enregistrer**. Appliqué au chat direct et aux vases.
   - **Aucune** sous le composeur retire la compétence pour une question. Les
     instructions restent.
2. **Réglages**
   - Utiliser la mémoire : si c'est coupé, la fiche ne part plus avec les questions.
   - Générer à partir des conversations : préférence enregistrée seulement. Aucune ligne
     n'est écrite après une réponse.
   - Ne pas mémoriser les données sensibles : un texte qui contient un terme de santé ou
     de croyance (par exemple « cancer ») est refusé.
   - Importer un Markdown au format de l'export.
   - Exporter la fiche en `memoire.md`.
3. **Fiche**, groupée en **Profil**, **Sujet**, **Domaine**, **Projet**. Chaque ligne a un
   titre, un contenu, une date, un crayon et une corbeille. Le champ du bas ajoute tout de
   suite une ligne Profil, sans appeler le modèle.

Plafonds : 40 lignes, titre 80 caractères, contenu 500 caractères.

## Ce que le serveur fait

À chaque question de chat, et au moment d'exécuter une tâche, le serveur relit les
instructions et la fiche du propriétaire. Les instructions s'appliquent même si la
mémoire est coupée. Si **Utiliser la mémoire** est actif, il place un résumé de la fiche
devant la question, compté dans la fenêtre du modèle. Ce résumé n'est pas un document de
la bibliothèque : il n'est pas retrouvé par similarité et il n'est pas cité comme une
source. Les instructions ne contournent ni les sources du vase ni les droits d'accès.

## Comment le vérifier

1. Enregistrer une instruction courte et une compétence par défaut. Le composeur du chat
   affiche cette compétence.
2. Ajouter « Je travaille aux heures du Pacifique ». La ligne apparaît sous Profil.
3. La modifier, puis la retirer.
4. Avec le filtre sensible actif, tenter « J'ai un cancer ». L'ajout est refusé.
5. Exporter, puis réimporter le fichier. Les lignes reviennent. L'export commence par
   `# Instructions`.
6. Couper **Utiliser la mémoire**, poser une question qui dépend du fait. Le fait ne doit
   plus compter. Les instructions, elles, restent.
7. Ouvrir un second membre. Sa page Mémoire est vide.
