---
sidebar_position: 1
---

# RAMSES RAG 

## Vue d'ensemble

RAMSES RAG est un assistant documentaire sous forme d'application web, installé chez le client (*on-premise/SaaS*).

* **Interface & Backend** : Application web **Blazor** et **Web API**
* **Données & Vectorisation** : **PostgreSQL** avec l'extension **pgvector**
* **Orchestration IA** : **Semantic Kernel**

## Configurations

- VM Ubuntu 24.04, Docker et Compose v2, pile dans `/opt/nanoia`.
- Conteneurs : Postgres produit, API, worker, entrée Caddy.
- Architecture **1** : modèles sur le moteur d'inférence déjà en place (`INFERENCE_PROFILE=external`).
- Architecture **2.1** ou **2.2** : modèles sur le même hôte (`INFERENCE_PROFILE=ollama`). Pas de bases de recette TransQA.
- Console installateur : `https://<hôte>/operator`.
- Application RAMSES : `https://<hôte>/`.
- Premier Admin du client créé via `https://<hôte>/activation-email`.

## Matrice des roles

| Qui | Adresse | Compte |
|---|---|---|
| Installateur NaNo-IA | `/operator` | `OPERATOR_SEED_EMAIL` + mot de passe temporaire |
| Futur Admin du client | `/activation-email` | Son courriel + code à 12 caractères + mot de passe choisi |
| Utilisateur RAMSES | `/login` | Le compte activé |

`demo-admin@nanoia.local` est un compte de développement local. L'installateur Compose ne
le charge pas. Un échec « Email ou mot de passe incorrect » avec cet identifiant est attendu.

```mermaid
flowchart LR
    U[Utilisateurs<br/>Admin / Opérateur / Client] -->|HTTPS<br/>/ /operator /activation-email| C[Caddy<br/>Reverse Proxy]

    subgraph Docker["VM Ubuntu 24.04 — Docker Compose (/opt/nanoia)"]
        C --> B[Blazor<br/>Interface Web]
        C --> A[Web API<br/>Semantic Kernel]
        B --> A
        A --> W[Worker<br/>Ingestion & Tâches]
        A --> DB[(PostgreSQL<br/>+ pgvector)]
        W --> DB
    end

    A -.->|"INFERENCE_PROFILE=external<br/>(Arch. 1)"| EXT[Moteur d'inférence<br/>externe GPU]
    A -.->|"INFERENCE_PROFILE=ollama<br/>(Arch. 2.1 / 2.2)"| OLL[Ollama local<br/>même hôte]
```

## Pages

| Page | Usage |
|---|---|
| `architecture.md` | Production à deux machines avec GPU ; production une machine sans GPU, en ligne ou en local ; index pgvector et embedding |
| `Inferences.md` | Ollama livré, vLLM dans Compose, Proxmox, puis Colibri et OpenClaw en veille |
| `installation.md` | Check-list avant et pendant l'installation, selon l'architecture retenue |
| `premier-acces.md` | Operator, code d'activation, premier Admin |
| `exploitation.md` | Commandes du dépôt privé, sauvegarde, pannes déjà vues |
| `specification.md` | Type d’application, stack, solution, patterns, C4, UML, scénarios frontend / ApiRag |
| `travail-technique.md` | Pipeline RAG livré, streaming, citations, puis axes R&D encore ouverts |
| `pour-le-dirigeant.md` | Catalogue des fonctions, valeur pour un chef d'entreprise, qui configure |
| `fonctionnalites.md` | Calebasse, vase, formats, chat, Studio — le détail déjà livré |
| `competences.md` | Consignes réutilisables : créer, importer, joindre à une tâche. Admin et Membre |
| `parametres.md` | Console Admin : utilisateurs, départements, sessions, politiques, contrat, analytique, bases, Programmé, connexions, langue |
| `compte.md` | Page du membre : identité en lecture, département s'il est responsable |
| `taches.md` | Question lancée une fois, résultat plus tard, lisible seulement par son auteur |
| `memoire.md` | Instructions de rédaction et fiche durable du membre, relues à chaque question |
| `plugins.md` | L'Admin installe Gmail, Agenda, Drive. Le membre relie son compte |
| `programme.md` | Interrupteur Admin. Aucun horaire enregistrable dans cette version |
| `cas-qa.md` | Recettes QA Enterprise (Calebasse, import, Admin, Support, GPU) |
| `gouvernance.md` | Sécurité applicative (compte, cookie, RLS), puis RBAC (rôles), licence, équipe NaNo-IA |

L'offre grand public (chat sans RAG) est documentée à part : [RAMSES IA](../RamsesIa/overview.md).
