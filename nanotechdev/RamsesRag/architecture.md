---
sidebar_position: 2
---

# Architecture d'installation

Deux architectures de production sont documentées. Toutes les machines ci-dessous sont des machines de production à configurer.

| Architecture | Usage | Inférence |
|---|---|---|
| **1. Deux machines** | Production B2B, hybride, SaaS | VM d'inférence avec GPU |
| **2. Une machine** | Production sans GPU | Même hôte que l'application |

L'architecture **1** sépare l'application et le GPU. L'architecture **2** place l'application et les modèles sur le même hôte. Elle a deux variantes sans GPU : **2.1 en ligne** et **2.2 en local**.

La base produit est toujours PostgreSQL 16 avec pgvector, sur la machine qui porte l'application. Les bases de recette TransQA (PostgreSQL, MySQL, SQL Server) n'appartiennent pas à l'installation. Elles n'existent pas sur une machine de production.

## Index documentaire

Les architectures **1**, **2.1** et **2.2** partagent le même index. Changer de machine ne change ni `pgvector`, ni le découpage.

| Élément | Défaut livré | Quand le choisir |
|---|---|---|
| Modèle d'embedding | `nomic-embed-text` | Avant le premier document indexé, dans Operator |
| Colonne `pgvector` | `vector(768)` | `768` ou `1024`, tant que `document_chunks` est vide |
| Index | HNSW, similarité cosinus | Recréé si la dimension change avant le premier index |
| Découpage | `Recursive`, 350 mots, chevauchement 50 | Par tenant, par le Support. Un changement exige une réindexation |

Si le corpus mélange l'anglais et le français, le modèle d'embedding et la dimension se choisissent **avant** le premier index. Un changement ensuite exige de vider l'index et de réindexer. Le découpage garde un passage entier dans un extrait. Il ne traduit pas la question. Il ne remplace pas un modèle d'embedding adapté à la langue des questions.

Le cas « document en anglais, question en français » est l'axe R&D **A8**. Les mesures Hit@5 de cet axe ne sont pas encore consignées. `nomic-embed-text` en 768 dimensions reste le défaut livré. Un modèle multilingue en 768 ou 1024 dimensions n'est pas encore le défaut d'une production.

Le détail du pipeline est dans `travail-technique.md`.

## 1. Deux machines

La VM RAG sert l'application. Le moteur d'inférence garde les modèles.

![VM RAG : Docker, images, conteneurs et volumes. Les modèles restent sur le moteur d'inférence.](/img/ramses/architecture-installation.svg)

Même lecture que le schéma Docker classique. Le poste lance `install.sh`, Docker charge les images puis crée les conteneurs. Le navigateur n'atteint que l'entrée, en HTTPS. Postgres monte le volume de données, l'api le trousseau. Le trait pointillé quitte la VM : c'est `INFERENCE_ENDPOINT` vers Ollama, où sont déjà le modèle de chat, le modèle vision et le modèle d'embedding.

Pour un client B2B, **deux machines**.

| Machine | Ce qu'elle porte |
|---|---|
| VM RAMSES RAG | L'application, les comptes, les documents et les vecteurs |
| VM d'inférence | Les modèles de chat, de vision et d'embedding |

Le paquet client (`pack-offline.sh`, profil `external`) ne contient pas les poids. `./models.sh` ne se lance pas sur la VM RAG.

### Où placer les deux machines

La pile est la même dans les trois cas. Seule l'adresse `INFERENCE_ENDPOINT` change. Le navigateur n'atteint que la VM RAG.

| Scénario | VM RAMSES RAG | VM d'inférence |
|---|---|---|
| B2B chez le client | Chez le client. Sur un serveur nu : `Inferences.md`, section **3. Proxmox** | Chez le client, avec GPU |
| Hybride | Chez le client | Dans le SaaS NaNo-IA |
| SaaS | Dans le SaaS NaNo-IA | Dans le SaaS NaNo-IA |

En hybride, les documents et les comptes restent sur la VM du client. Les questions et les extraits envoyés au modèle partent vers le SaaS : le dire au client avant de retenir ce scénario.

Le port `11434` du moteur n'est ouvert que depuis la VM RAG (réseau privé du site, ou IP de sortie de cette VM s'il est dans le SaaS). Il n'est pas publié sur Internet.

Le moteur livré est Ollama. vLLM est présent dans Compose, sans recette de production. Colibri et OpenClaw restent en veille. Voir `Inferences.md`.

### Stack technique embarquée

Docker Compose, sur la VM RAG :

| Rôle | Composant |
|---|---|
| Interface | Blazor WebAssembly, servi par Caddy. Seul service publié, ports 80 et 443. |
| API | ApiRag (.NET). Comptes, chat, historique de session. |
| Worker | Même image que l'API. Indexation et tâches de fond. |
| Données et vecteurs | PostgreSQL 16 avec pgvector. Comptes, documents et vecteurs dans la même base. |
| Inférence | Hors de cette pile en profil `external`. Conteneur Ollama seulement en profil `ollama`. |

Modèles de cette livraison : `qwen2.5:14b` pour la génération, `qwen3-vl:8b-instruct` pour la vision (images et PDF scanné), `nomic-embed-text` pour les embeddings (768 dimensions). Le classement des extraits se fait par similarité vectorielle. Un re-classement (re-ranking) viendra dans une phase ultérieure. Le choix d'embedding et de dimension `pgvector` est celui de la section **Index documentaire**.

### VM RAMSES RAG

Ubuntu 24.04 LTS. Pas de GPU. Pas de poids de modèles dans le scénario B2B.

La colonne minimale est celle du labo, déjà installée. La colonne recommandée est la marge pour un corpus client et l'indexation ; ce n'est pas une mesure de charge.

| Composant | Configuration minimale | Configuration recommandée |
|---|---|---|
| Système | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Processeur | 4 vCPU | 8 vCPU |
| Mémoire | 16 Go | 32 Go |
| Carte graphique | Aucune | Aucune |
| Stockage | 50 Go SSD | 100 Go SSD |

| Élément | Emplacement |
|---|---|
| Pile | `/opt/nanoia` |
| Compose et scripts | `deploy/compose/` dans cette pile |
| Secrets | `deploy/compose/.env`, droits `600` |
| Licence | fichier JWT indiqué par `NANOIA_LICENSE_FILE` |
| Données | volume Postgres, non publié sur Internet |

Conteneurs publiés : l'entrée seulement, ports 80 et 443. Postgres, l'API et le worker restent sur le réseau Docker interne.

Pare-feu de la VM RAG :

| Port | Ouvert vers |
|---|---|
| 22 | L'adresse de l'installateur, ou IAP si la VM est sur GCP |
| 80 et 443 | Les postes qui utilisent RAMSES |
| 5432 et 8080 | Personne depuis l'extérieur de la VM |

### VM d'inférence

Les poids restent sur cette machine. Sur la VM RAG :

```text
INFERENCE_PROFILE=external
INFERENCE_PROVIDER=Ollama
INFERENCE_ENDPOINT=http://<ip-du-moteur>:11434
INFERENCE_CHAT_MODEL=qwen2.5:14b
EMBEDDING_MODEL=nomic-embed-text
```

`./models.sh` sert uniquement au profil `ollama`. Avec `external`, ne pas le lancer.

Le labo tourne sur la colonne minimale : 4 vCPU, 16 Go de RAM, GPU NVIDIA T4 (16 Go de VRAM), disque 50 Go, Ubuntu 24.04. Sans GPU, `qwen2.5:14b` répond, lentement, sur le processeur.

| Composant | Configuration minimale | Configuration recommandée |
|---|---|---|
| Système | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Processeur | 4 vCPU | 8 vCPU |
| Mémoire | 16 Go | 32 Go |
| Carte graphique | NVIDIA T4, 16 Go de VRAM, ou une carte d'au moins 12 Go | NVIDIA L4, ou une RTX avec 16 Go de VRAM ou plus |
| Stockage | 50 Go SSD (les modèles tiennent) | 100 Go SSD |

Pare-feu : SSH (22) vers l'installateur seulement. Le port `11434` vers la VM RAG seulement.

Le labo GCP sépare aussi le code :

| Dossier privé | Machine |
|---|---|
| `infra/terraform/GCP_VM/rag-vm` | VM application |
| `infra/terraform/GCP_VM/dev` | VM GPU des modèles |

Terraform crée la VM, Docker et `/opt/nanoia`. Il ne clone pas le dépôt, n'écrit pas `.env` et ne lance pas `install.sh`. Le nom du projet cloud est le projet de facturation. Il n'est pas le nom de l'application.

## 2. Une machine

`INFERENCE_PROFILE=ollama`. L'application, PostgreSQL produit et les poids partagent le même hôte. `./models.sh pull` charge les modèles sur cette machine avant `install.sh`.

Cette architecture est une production sans GPU. Une seule génération tourne à la fois. La fenêtre de contexte CPU est **8 192**. Les questions de suivi restent coupées.

Un seul modèle vision-langage tient le chat, l'import d'image et le PDF scanné. Dans Operator, le même identifiant va dans le catalogue, avec **SupportsVision** coché, et dans le modèle vision de l'installation.

| Rôle | Configuration immédiate | Configuration cible |
|---|---|---|
| Chat et vision | `gemma3:4b` | `qwen3-vl:4b-instruct` |
| Embeddings | `nomic-embed-text`, 768 dimensions | Même défaut. Un autre modèle se choisit avant le premier index |
| Ollama | 0.6.8 suffit pour Gemma 3 | 0.12.7 ou plus pour Qwen3-VL |

`qwen2.5:3b`, `qwen2.5:7b` et `qwen2.5:14b` lisent le texte. Ils ne lisent pas les images. Un modèle texte seul ne suffit pas si l'installation doit montrer l'import d'image.

Les bases de recette TransQA restent hors de cette machine. Seul PostgreSQL produit est présent.

### 2.1 VM sans GPU en ligne

La même VM sert l'application et les modèles. Il n'y a pas de moteur d'inférence séparé.

![VM sans GPU : application, Ollama et modèles sur le même hôte. Pas de moteur d'inférence séparé.](/img/ramses/architecture-2-1.svg)

Même lecture que le schéma de l'architecture **1**. Le poste lance `install.sh`, Docker charge les images puis crée les conteneurs, y compris Ollama. Le navigateur n'atteint que l'entrée, en HTTPS. Postgres monte le volume de données, l'api le trousseau, Ollama le volume des modèles. Le trait pointillé reste dans la VM : c'est `INFERENCE_ENDPOINT=http://ollama:11434`. `./models.sh pull` charge `gemma3:4b` et `nomic-embed-text` avant `install.sh`.

VM cloud Ubuntu 24.04, joignable en HTTPS. Pas de GPU. L'inférence tourne sur le CPU.

| Composant | Configuration minimale | Configuration recommandée |
|---|---|---|
| Système | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Processeur | 4 vCPU | 8 vCPU |
| Mémoire | 16 Go | 32 Go |
| Carte graphique | Aucune | Aucune |
| Stockage | 50 Go SSD, après nettoyage du cache Docker | 100 Go SSD |

```text
INFERENCE_PROFILE=ollama
INFERENCE_PROVIDER=Ollama
INFERENCE_ENDPOINT=http://ollama:11434
INFERENCE_CHAT_MODEL=gemma3:4b
EMBEDDING_MODEL=nomic-embed-text
```

`PUBLIC_HOST` est l'IP publique ou le nom de la VM. `TLS_MODE=internal` tant qu'il n'y a pas de nom de domaine. Le paquet se prépare avec `./pack-offline.sh ollama`.

Une VM de production reste allumée. Le labo GCP s'arrête à minuit, heure de Montréal, et ne redémarre pas seul : ne pas poser cet arrêt sur une machine client.

Observation, même famille de modèle : une réponse a pris environ 6 minutes sur une VM sans GPU, et environ 2 minutes sur une VM GPU. Ce n'est pas un engagement de délai.

### 2.2 VM sans GPU en local

Le même hôte sert l'application, Ollama et les modèles. Le navigateur reste sur cette machine.

![Hôte local : application, Ollama et modèles sur la même machine. Le navigateur ouvre https://localhost/.](/img/ramses/architecture-2-2.svg)

Même lecture que le schéma **2.1**. Les scripts se lancent depuis `deploy/compose/` du poste, ou depuis le paquet `pack-offline.sh ollama`. Le navigateur ouvre `https://localhost/`. Le trait pointillé reste dans l'hôte : `INFERENCE_ENDPOINT=http://ollama:11434`.

Poste Ubuntu, VM locale ou WSL2 avec Docker. Pas de GPU. Même pile, mêmes modèles que **2.1**.

| Composant | Configuration |
|---|---|
| Système | Ubuntu 24.04, ou WSL2 avec Docker |
| Processeur | 4 cœurs au minimum, 8 conseillés |
| Mémoire | 16 Go au minimum, 32 Go conseillés |
| Carte graphique | Aucune |
| Stockage | 100 Go libres conseillés |

```text
INFERENCE_PROFILE=ollama
INFERENCE_PROVIDER=Ollama
INFERENCE_ENDPOINT=http://ollama:11434
INFERENCE_CHAT_MODEL=gemma3:4b
EMBEDDING_MODEL=nomic-embed-text
PUBLIC_HOST=localhost
TLS_MODE=internal
```

Le navigateur ouvre `https://localhost/`. Le certificat local affiche « Non sécurisé » tant qu'il n'est pas accepté. C'est le scénario 1 de livraison, avant un déplacement chez le client.

Les bases de recette TransQA n'existent pas sur cette machine. Une installation locale porte l'application, l'import et le chat. Elle ne remplace pas la recette des connecteurs SQL.

## Entrée HTTPS

| `TLS_MODE` | Quand |
|---|---|
| `internal` | Adresse IP ou machine locale, sans nom de domaine. Le navigateur affiche « Non sécurisé » tant que le certificat local n'est pas accepté. |
| `acme` | Nom de domaine public, avec `ACME_EMAIL` |
| `files` | Certificats déjà fournis dans `certs/fullchain.pem` et `certs/privkey.pem` |

`PUBLIC_HOST` est l'adresse IP publique, `localhost`, ou le nom de domaine que le navigateur utilise.

`FORWARDED_KNOWN_NETWORK=172.16.0.0/12`. Cette valeur couvre le réseau Docker interne et
le réseau où se trouve Caddy. Elle permet à l'API de voir la requête comme HTTPS. Sans
elle, le changement de mot de passe Operator répond 500.

## Quatre façons de livrer le code

Le détail est dans `deploy/compose/README.md` du dépôt privé.

| Scénario | Chez le client |
|---|---|
| 1. Poste local | Ubuntu ou WSL2. Architecture **2.2**. |
| 2. Clone du dépôt | Le code source est sur la VM. Architecture **2.1** ou **1**. |
| 3. Paquet `pack-offline.sh` | Livraison client. Images, Compose et scripts. Pas de code source, pas de `.env`, pas de licence, pas de modèles. Architecture **1** : `pack-offline.sh external`. Architecture **2.1** ou **2.2** : `pack-offline.sh ollama`. |
| 4. Images GHCR | Pas encore disponible |

Choisir l'architecture **1**, **2.1** ou **2.2** selon les machines disponibles, puis suivre `installation.md`.
