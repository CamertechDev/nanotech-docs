---
sidebar_position: 7
---

# Fonctionnalités et valeur

## Contexte 

Cette page dit **à quoi sert** chaque fonction déjà visible dans RAMSES Enterprise, pour
quelqu'un qui décide. Le détail technique, y compris **qui configure**, reste sur la page
liée.

RAMSES est installé chez le client. Les documents, la fiche mémoire et les tâches restent
dans son instance. NaNo-IA n'en reçoit pas le contenu.

## Le catalogue

| Fonction | Ce que l'employé fait | Valeur pour le dirigeant | Détail |
|---|---|---|---|
| **Chat direct** | Pose une question, joint au plus trois fichiers | Une réponse immédiate, sans ouvrir un dossier | [Calebasse, vase, chat](./fonctionnalites.md) |
| **Bibliothèque** | Dépose les fichiers de travail | Le savoir de l'entreprise a un lieu, avec une visibilité (personne, département, organisation) | [Calebasse, vase, chat](./fonctionnalites.md) |
| **Vase** | Choisit les documents d'un sujet et discute dessus | La réponse s'appuie sur ces pièces et les cite. On peut la vérifier | [Calebasse, vase, chat](./fonctionnalites.md) |
| **Studio** | Produit un rapport, une carte ou un tableau à partir du vase | Un livrable lisible par la direction, à partir des mêmes sources | [Calebasse, vase, chat](./fonctionnalites.md) |
| **Compétences** | Enregistre une façon de travailler, ou en importe une. Admin et Membre, page `/competences` | La même consigne sert plusieurs fois, sans la réécrire à chaque question | [Compétences](./competences.md) |
| **Tâches** | Lance une question et revient plus tard | Le travail part sans occuper l'écran. Le résultat reste à son auteur | [Tâches](./taches.md) |
| **Mémoire et instructions** | Note ce qui doit être relu, et comment rédiger | L'assistant part du rôle et des dossiers de la personne, même sur un autre poste | [Mémoire](./memoire.md) |
| **Plugins** | L'Admin installe Gmail, Agenda ou Drive. Le membre relie son compte | Les outils de messagerie restent sous le contrôle de l'organisation | [Plugins](./plugins.md) |
| **Programmé** | L'Admin active le module. Aucun horaire n'est encore enregistré | Le dirigeant voit l'interrupteur, pas un agenda déjà livré | [Programmé](./programme.md) |
| **Paramètres** | L'Admin invite, range les départements, coupe une session, lit le contrat, prépare bases et connexions | Qui a un siège, et jusqu'où va l'offre, sans appeler l'éditeur | [Paramètres](./parametres.md) |
| **Compte** | Le membre lit son identité. Un responsable lit son département | Le mot de passe et le rôle ne se changent pas soi-même | [Compte](./compte.md) |
| **Gouvernance** | Sécurité du compte, isolation, puis rôles, licence, équipe NaNo-IA | Ce qui reste dans l'entreprise, et ce qui en sort | [Gouvernance](./gouvernance.md) |
| **Équipe NaNo-IA** | L'Operator ouvre l'accès. Le Support règle le découpage, les formats, les connexions et les partages | Le client garde les mots de passe et ne montre pas ses fichiers à l'éditeur | [Gouvernance — intervention Support](./gouvernance.md#intervention-support) |

## Qui configure

### Matrice des rôles

| Rôle | Responsabilités | Où | Périmètre |
|---|---|---|---|
| **Propriétaire** | Administre la console complète : comptes, départements, sessions, politiques, bases, connexions, plugins et Programmé. Rattache aux départements ou aux fiches les racines réseau et hôtes SQL préparés par le Support. | Paramètres, Connexions, Plugins, Programmé | Admin principal du tenant ; nomme les Admins. |
| **Admin délégué** | Gère les membres et les départements dans son périmètre. | Paramètres | Ne peut pas gérer le Propriétaire ni les autres Admins. Les autres droits Admin sont détaillés dans [Gouvernance](./gouvernance.md). |
| **Membre** | Gère ses compétences, sa mémoire et ses instructions personnelles ; relie ses propres comptes Gmail, Agenda ou Drive aux plugins installés par l’Admin. | `/competences`, `/memoire`, `/plugins` | Son compte et ses données personnelles. |
| **Operator NaNo-IA** | Crée le tenant, émet la licence, ouvre un accès temporaire au Support et configure les garde-fous GPU (fenêtre de contexte et troncature). | `/operator`, Console Operator → Installation | Hors du tenant ; les garde-fous GPU s’appliquent à tout le tenant. |
| **Support NaNo-IA** | Prépare les formats, le découpage, la voix, les racines réseau et les hôtes SQL. | `/plateforme` | Accès temporaire ; ne consulte pas les documents privés et ne gère pas les comptes du tenant. |

**Réglage hors rôle applicatif :** le débit modèle par minute se configure dans la
variable d’environnement de l’installation ; son changement exige un redémarrage. Ce
n’est pas un réglage de la console Admin.

**Licence :** l’Operator l’émet ; l’Admin du tenant consulte le contrat et renouvelle
la licence avec le jeton fourni. La documentation ne précise pas si ce droit diffère
entre le Propriétaire et l’Admin délégué.

## RAMSES en bref : l’essentiel à retenir

Cette carte résume ce qui est livré, les protections importantes et les éléments qui
restent à venir.

```mermaid
mindmap
  root((RAMSES en bref))
    Réponses vérifiables
      Question ponctuelle : chat direct
      Dossier à retrouver : vase et citations
      Droit retiré : source exclue des réponses
    Mémoire maîtrisée
      Faits durables, pas historique des discussions
      Employé peut consulter, modifier, retirer ou suspendre
      Données sensibles peuvent être bloquées
      Écriture automatique pas encore branchée
    Tâches privées
      Lancer la question et revenir au résultat
      Résultat visible par son auteur
      Sans exécuteur : création refusée, pas d'attente infinie
    Compétences encadrées
      Méthode réutilisable
      Import contrôlé
      Fichier refusé : rien n'est enregistré
    Coûts prévisibles
      Forfait par siège, pas par jeton ou question
      Plafonds modèle : protection de la VM, pas facturation
    À venir
      Bouton Agent non disponible
      Pas d'horaires enregistrables
      Accusé des politiques bloquantes non livré
      Scan Drive de département et ingestion des vues texte à compléter
```
