---
sidebar_position: 17
---

# Programmé

## Statut : interrupteur livré — aucun horaire n'est encore enregistré

Programmé n'est pas la file des [Tâches](./taches.md), et ce n'est pas le lecteur
réseau. L'Admin active le module. La page membre `/programme` dit ensuite si le
module est ouvert. Elle n'offre pas de formulaire d'horaire.

Vue d'ensemble pour un dirigeant : [Fonctionnalités et valeur](./pour-le-dirigeant.md).

## Qui configure

| Réglage | Qui | Où |
|---|---|---|
| Activer ou couper Programmé pour l'organisation | Admin | Paramètres → **Programmé**, puis **Enregistrer** |
| Voir si le module est ouvert | Admin ou Membre | `/programme` |
| Créer un horaire | Personne, dans cette version | La page dit : « Aucun horaire n'est encore enregistré. » |

Tant que l'Admin n'a pas activé le module, le membre lit : « Programmé n'est pas
disponible. Un administrateur doit l'activer dans Paramètres, section Données. »

## Valeur pour le dirigeant

Le menu montre déjà l'entrée. Un dirigeant ne doit pas y lire un agenda de travaux
automatiques. Aujourd'hui, seul l'interrupteur d'organisation est réel.

## Comment le vérifier

1. Module coupé : `/programme` refuse la disponibilité et renvoie vers Paramètres.
2. Admin active, **Enregistrer**. Le membre recharge : le module est activé, sans
   horaire.
3. Admin coupe. Le membre retrouve le message de non-disponibilité.
4. Une [tâche](./taches.md) lancée à la main continue de fonctionner : ce n'est pas
   le même écran.
