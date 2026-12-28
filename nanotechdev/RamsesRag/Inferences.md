---
sidebar_position: 3
---

# Moteurs d'inférence

Cette page décrit Ollama, vLLM, l'hôte Proxmox qui prépare les deux Ubuntu de
l'architecture **1**, puis deux pistes hors livraison : Colibri et OpenClaw.
Les productions documentées dans `architecture.md` utilisent **Ollama**.
vLLM est présent dans Compose. Il n'est pas le moteur de ces productions.
Proxmox n'est pas un moteur : il crée les VM. Colibri n'est pas dans Compose.
OpenClaw n'est pas un moteur d'inférence.

| Section | Rôle | État |
|---|---|---|
| **1. Ollama** | Chat, vision et embeddings des architectures **1**, **2.1** et **2.2** | Livré |
| **2. vLLM** | Conteneur Compose, API compatible OpenAI, GPU NVIDIA | Présent dans Compose, pas rejoué comme production RAMSES |
| **3. Proxmox** | Hyperviseur du serveur physique client, deux Ubuntu, puis Ollama | Proposé |
| **4. Colibri** | Moteur MoE hors Compose, experts lus depuis le disque | Veille. Pas mesuré sur le labo RAMSES |
| **5. OpenClaw + NemoClaw** | Runtime d'agents, pas un moteur de chat RAG | Hors produit. Agents Knowledge, SQL et IoT non livrés |

Le navigateur n'atteint jamais le moteur. L'API et le worker appellent
`INFERENCE_ENDPOINT`. Le détail des machines reste dans `architecture.md`.
L'ordre d'installation reste dans `installation.md`.

## 1. Ollama

Ollama est le moteur livré. L'API parle le protocole Ollama (`INFERENCE_PROVIDER=Ollama`).
Le modèle d'embedding par défaut est `nomic-embed-text`, 768 dimensions. Le choix
d'embedding se fait dans Operator **avant** le premier index. Voir `architecture.md`,
section **Index documentaire**.

| Architecture | Profil | Où tourne Ollama | Endpoint |
|---|---|---|---|
| **1. Deux machines** | `external` | VM d'inférence, hors de la VM RAG | `http://<ip-du-moteur>:11434` |
| **2.1 VM sans GPU en ligne** | `ollama` | Même VM que l'application | `http://ollama:11434` |
| **2.2 VM sans GPU en local** | `ollama` | Même hôte que l'application | `http://ollama:11434` |

Image Compose du profil `ollama` : `ollama/ollama:0.6.8`. Cette version suffit pour
Gemma 3. Qwen3-VL demande Ollama 0.12.7 ou plus, sur la machine qui porte les modèles.

### Architecture 1

Les poids restent sur la VM d'inférence. Le paquet `pack-offline.sh external` ne
contient pas les modèles. `./models.sh` ne se lance pas sur la VM RAG.

```text
INFERENCE_PROFILE=external
INFERENCE_PROVIDER=Ollama
INFERENCE_ENDPOINT=http://<ip-du-moteur>:11434
INFERENCE_CHAT_MODEL=qwen2.5:14b
EMBEDDING_MODEL=nomic-embed-text
```

Modèles de cette livraison : `qwen2.5:14b` pour le chat, `qwen3-vl:8b-instruct` pour
la vision, `nomic-embed-text` pour les embeddings. Ils sont déjà chargés sur le
moteur avant `install.sh`. Le port `11434` n'est ouvert que depuis la VM RAG.

Sur un serveur physique nu, créer d'abord les deux Ubuntu avec la section **3. Proxmox**,
puis installer Ollama sur `ramses-inference`.

### Architectures 2.1 et 2.2

Ollama tourne dans Compose, sur le même hôte, sans GPU. `./models.sh pull` charge
`INFERENCE_CHAT_MODEL` et `EMBEDDING_MODEL` avant `install.sh`. `models.sh` refuse
tout profil autre que `ollama`.

```text
INFERENCE_PROFILE=ollama
INFERENCE_PROVIDER=Ollama
INFERENCE_ENDPOINT=http://ollama:11434
INFERENCE_CHAT_MODEL=gemma3:4b
EMBEDDING_MODEL=nomic-embed-text
```

Le paquet se prépare avec `./pack-offline.sh ollama`. Une seule génération tourne
à la fois. La fenêtre de contexte CPU est **8 192**.

### Contrôle

`acceptance.sh` interroge `/api/tags`. En profil `ollama` ou `external` avec
Ollama, il vérifie aussi la présence de `INFERENCE_CHAT_MODEL` et `EMBEDDING_MODEL`.
Dans Operator, le type de moteur est **Ollama**. **Tester**, puis **Lire les modèles**.

## 2. vLLM

**Statut : 🟡 Présent dans Compose, pas la production documentée**

Compose peut démarrer vLLM. Operator peut choisir **vLLM / OpenAI-compatible**
(`INFERENCE_PROVIDER=OpenAICompatible`). Les architectures **1**, **2.1** et **2.2**
de `architecture.md` restent sur Ollama. Le décodage JSON vers un serveur vLLM réel
n'a pas été rejoué. Aucune recette de production vLLM n'est livrée ici.

| Élément | Valeur dans Compose |
|---|---|
| Profil | `vllm` |
| Image | `vllm/vllm-openai:v0.8.5` |
| Endpoint | `http://vllm:8000` |
| Modèle | `VLLM_MODEL`, défaut `/models/model`, volume `hf-models` |
| Réseau | Interne. Le port `8000` n'est pas publié |
| GPU | NVIDIA obligatoire. `audit.sh` refuse le profil sans `nvidia-smi` |
| Hors ligne | `HF_HUB_OFFLINE=1`, télémétrie coupée |

Le service Compose charge **un** modèle. Les productions Ollama en demandent trois
rôles : chat, vision, embeddings. Un seul conteneur vLLM ne remplace pas cette
livraison.

`models.sh` ne gère pas vLLM. `install.sh` ne vérifie pas les poids vLLM avant le
démarrage. `acceptance.sh` interroge `/v1/models`. Le paquet se prépare avec
`./pack-offline.sh vllm`.

Pour que l'API parle à vLLM, le profil Compose ne suffit pas. `.env` doit aussi
porter le fournisseur compatible OpenAI :

```text
INFERENCE_PROFILE=vllm
INFERENCE_PROVIDER=OpenAICompatible
INFERENCE_ENDPOINT=http://vllm:8000
```

Laisser `INFERENCE_PROVIDER=Ollama` ferait appeler le protocole Ollama sur vLLM.

Écarts déjà visibles dans le code livré :

- Le chat compatible OpenAI envoie le texte. Il n'envoie pas l'image jointe. L'import
  d'image et le PDF scanné restent le chemin Ollama.
- Les embeddings passent par `/v1/embeddings` du même endpoint, sauf autre adresse
  d'embedding réglée dans Operator. `nomic-embed-text` est l'identifiant Ollama livré.
- Les architectures **2.1** et **2.2** n'ont pas de GPU. `audit.sh` refuse alors
  le profil `vllm`.

Ne pas basculer une production documentée vers vLLM sans une recette GPU, les poids
déjà sur le volume, et une mesure de chat, d'indexation et de vision.

## 3. Proxmox

**Statut : 🟡 Proposé**

Cette section prépare les deux machines Ubuntu du scénario **B2B chez le client**,
architecture **1** de `architecture.md`, quand le client a un serveur physique et pas
encore d'hyperviseur. Les tailles viennent de `architecture.md`. L'installation de
Proxmox et le passage de la carte graphique n'ont pas été rejoués sur un serveur
client : suivre les guides officiels cités plus bas, puis reprendre `installation.md`
dès que les deux Ubuntu répondent en SSH.

Le SaaS et le labo GCP n'utilisent pas Proxmox. Si le client a déjà VMware ou Hyper-V,
créer les deux mêmes Ubuntu là-bas et passer directement à `installation.md`.

Les architectures **2.1** et **2.2** (une machine sans GPU, en ligne ou en local)
sont aussi des productions à configurer. Elles ne se préparent pas avec cette section.

### Ce que Proxmox porte

Un nœud Proxmox VE, deux VM :

| VM | Rôle | GPU |
|---|---|---|
| `ramses-rag` | Application, comptes, documents | Aucun |
| `ramses-inference` | chat, vision et embedding (`nomic-embed-text` par défaut) | La carte NVIDIA du serveur, en passthrough |

RAMSES s'installe dans ces Ubuntu. Il ne s'installe pas sur l'hôte Proxmox.
Le moteur de `ramses-inference` est Ollama, section **1**.

Le serveur physique additionne les deux VM et garde environ 8 Go pour Proxmox.

| | Minimal | Recommandé |
|---|---|---|
| Processeur | 8 cœurs | 16 cœurs |
| Mémoire | 64 Go | 128 Go |
| Disque | 500 Go NVMe | 1 To NVMe |
| Carte graphique | NVIDIA avec au moins 12 Go de VRAM | NVIDIA L4, T4 ou RTX avec 16 Go de VRAM |

Sans carte graphique sur ce serveur, garder la VM RAG chez le client et placer
l'inférence dans le SaaS (scénario hybride de `architecture.md`). Une machine
unique sans GPU se configure selon `architecture.md`, **2.1** ou **2.2**.
Ce n'est pas une livraison Proxmox à deux VM.

### Installer Proxmox

1. Télécharger l'ISO Proxmox VE 8 depuis [proxmox.com/downloads](https://www.proxmox.com/en/downloads).
2. Démarrer le serveur dessus. Choisir le disque système, un mot de passe root, un
   nom d'hôte et une adresse fixe sur le réseau du client (`vmbr0`).
3. Retirer la clé USB. Ouvrir `https://<ip-du-serveur>:8006`.

Le guide d'installation officiel :
[Install Proxmox VE](https://pve.proxmox.com/wiki/Installation).

Prévoir une demi-heure, plus le temps BIOS. Ce n'est pas l'étape de 15 minutes.

### Créer la VM RAMSES RAG

Une fois Proxmox ouvert, cette VM Ubuntu se crée en un quart d'heure.

1. Télécharger l'ISO Ubuntu 24.04 LTS Server (`ubuntu-24.04-live-server-amd64.iso`) et
   la déposer dans le stockage local, dossier **ISO Images**.
2. **Create VM**.

| Réglage | Valeur |
|---|---|
| Nom | `ramses-rag` |
| ISO | Ubuntu 24.04 LTS Server |
| Type invité | Linux, noyau 6.x |
| Disque | VirtIO SCSI, 100 Go (50 Go au minimum) |
| Processeur | 8 cœurs, type `host` (4 au minimum) |
| Mémoire | 32 Go, fixe, sans ballooning (16 Go au minimum) |
| Réseau | VirtIO sur `vmbr0` |
| Agent QEMU | Activé |

3. Installer Ubuntu Server. Activer OpenSSH. Ne pas installer Docker depuis l'installeur
   Ubuntu : le bloc Docker du dépôt privé le fait ensuite.
4. Noter l'adresse IP. Vérifier `ssh <utilisateur>@<ip-rag>` depuis le poste
   d'installation.

### Créer la VM d'inférence

Même ISO, deuxième VM.

| Réglage | Valeur |
|---|---|
| Nom | `ramses-inference` |
| Machine | `q35`, BIOS OVMF (UEFI) |
| Disque | VirtIO SCSI, 100 Go (50 Go au minimum) |
| Processeur | 8 cœurs, type `host` (4 au minimum) |
| Mémoire | 32 Go, fixe (16 Go au minimum) |
| Réseau | VirtIO sur `vmbr0` |
| PCI | La carte NVIDIA, en passthrough |

Le passthrough PCI se prépare sur l'hôte (IOMMU dans le BIOS, noyau Proxmox, pilote
`nouveau` écarté) avant d'ajouter le périphérique à la VM. Procédure officielle :
[PCI Passthrough](https://pve.proxmox.com/wiki/PCI_Passthrough).

Dans l'Ubuntu d'inférence, la carte est en place quand `nvidia-smi` liste le GPU.
Ollama s'installe ensuite sur cette VM, et les modèles de chat, de vision et
d'embeddings y sont chargés avant `install.sh` sur la VM RAG. Le port `11434`
n'accepte que l'adresse de `ramses-rag`.

### Réseau

| Flux | Règle |
|---|---|
| Postes du client vers `ramses-rag` | TCP 80 et 443 |
| Poste de l'installateur vers les deux VM | TCP 22 |
| `ramses-rag` vers `ramses-inference` | TCP 11434 |
| Internet vers `11434`, `5432` ou `8080` | Fermé |
| Interface Proxmox `:8006` | L'installateur seulement |

`INFERENCE_ENDPOINT` sur la VM RAG vaut `http://<ip-de-ramses-inference>:11434`.

### Ensuite

Les deux Ubuntu répondent en SSH. Reprendre `installation.md` : paquet offline, `.env`,
licence, `install.sh` sur `ramses-rag` seulement.

## 4. Colibri

**Statut : 🟡 Veille. Absent de Compose, non rejoué sur une VM RAMSES**

[JustVugg/colibri](https://github.com/JustVugg/colibri) est un moteur d'inférence
pour modèles Mixture-of-Experts. Le dépôt le décrit comme écrit en C, licence
Apache 2.0. Au 28 décembre 2026, la dernière version publiée est **v2.5.0**.
Ce n'est pas la v2.1.0. RAMSES ne l'installe pas, ne le mesure pas, et ne le
propose pas dans `architecture.md`.

Un modèle MoE n'active qu'une fraction de ses paramètres pour chaque jeton.
Colibri place les poids selon la machine :

1. La partie dense (attention, experts partagés, embeddings du modèle) reste en
   RAM, ou sur le GPU s'il y en a un.
2. Les experts routés restent sur le disque et ne sont lus que lorsque le routeur
   les demande. Un NVMe rapide compte plus que pour Ollama ou vLLM.
3. Un cache garde les experts déjà vus. Le projet indique que ce cache apprend
   des conversations. Ce n'est pas une mesure RAMSES.

Le modèle de référence du projet est **GLM-5.2**, 744 milliards de paramètres.
Le guide officiel donne environ 11 Go de poids denses résidents, un conteneur
d'environ 429 Go sur disque, et **0,05 à 0,1 jeton par seconde à froid** sur un
portable de 25 Go. Ce n'est pas un débit de production RAMSES. Un modèle plus
grand que la mémoire tourne encore, plus lentement. Kimi K3 (2,8 billions) est
cité par le projet pour 64 Go de RAM. Ces chiffres viennent de Colibri. Ils
n'ont pas été rejoués ici.

| Élément | Ce que dit le projet | Écart pour RAMSES |
|---|---|---|
| Matériel | CPU seul, CUDA NVIDIA, Vulkan, et d'autres GPU selon la version | Les architectures **2.1** et **2.2** n'ont pas de GPU. Le labo GPU est une T4 de 16 Go |
| GGUF | Lecture native des architectures listées. Une autre architecture est refusée | Ce n'est pas « tous les GGUF » |
| API | `coli serve` : `/v1/chat/completions`, `/v1/models`. Compatible OpenAI | Operator peut déjà choisir `OpenAICompatible`. Aucun profil Compose `colibri` |
| Port d'exemple | `http://127.0.0.1:8000` | Même port que le conteneur vLLM. Ne pas publier ce port |
| Embeddings | Les endpoints documentés sont le chat, les modèles et la complétion | RAMSES indexe avec `nomic-embed-text` et `/v1/embeddings` ou l'API Ollama. Colibri ne remplace pas ce chemin |
| Vision et documents | L'interface `coli web` lit images et PDF pour certains moteurs | `coli serve` est documenté comme API texte. Le chat compatible OpenAI de RAMSES n'envoie pas l'image jointe |
| JSON Studio | Pas de `response_format` `json_schema` relevé dans l'API publiée | Studio et les questions de suivi exigent un JSON contraint |

Où cela pourrait servir, seulement après une recette :

- **VM T4 du labo.** Peu d'intérêt tant que le modèle tient en VRAM. Ollama, et
  plus tard vLLM, restent le chemin GPU des modèles déjà retenus.
- **Client sans GPU, avec CPU, RAM et NVMe.** Colibri peut alors viser un MoE
  trop grand pour Ollama sur CPU. Le disque du modèle (centaines de Go) et le
  débit à froid restent à mesurer. Les architectures **2.1** et **2.2** gardent
  `gemma3:4b` et `nomic-embed-text`.
- **Cloud CPU.** Possible en théorie, avec une latence plus haute qu'un GPU.
  Aucune offre RAMSES ne s'appuie là-dessus.

Ne pas brancher Colibri sur une production documentée. Il faudrait un profil
d'installation, les poids déjà sur disque, un moteur d'embedding séparé, et une
mesure de chat, d'indexation, de vision et de JSON.

Sources : [dépôt](https://github.com/JustVugg/colibri),
[guide](https://github.com/JustVugg/colibri/blob/main/docs/guide.md),
[API](https://github.com/JustVugg/colibri/blob/main/docs/api.md).

## 5. OpenClaw + NemoClaw

**Statut : 🟡 Hors produit. Ce n'est pas un moteur d'inférence**

OpenClaw est une plateforme d'agents autonomes. NemoClaw est la pile NVIDIA
annoncée au GTC le 16 mars 2026 : elle installe des modèles Nemotron et le
runtime OpenShell autour d'OpenClaw. RAMSES n'installe ni l'un ni l'autre.
Les agents Knowledge, SQL et IoT ne sont pas livrés. Le chat, le vase et le
Studio restent le produit actuel.

D'après NVIDIA, NemoClaw ajoute :

- un bac à sable : l'agent tourne isolé ;
- des droits minimaux : fichiers, réseau et outils seulement s'ils sont autorisés ;
- un routeur de confidentialité : charge sensible vers un modèle local, le reste
  pouvant partir vers un modèle distant ;
- une trace des actions.

OpenShell applique ces règles. Ce n'est pas un serveur de chat, ni un remplaçant
d'Ollama.

Le billet [GTC 2026 de BOTUM](https://blog.botum.ca/gtc2026-b1-10-annonces-ia-entreprise/)
résume aussi le NVIDIA Agent Toolkit, Vera Rubin, Feynman et Dynamo 1.0. Ces
annonces portent sur le matériel et l'orchestration GPU de NVIDIA. Elles ne
changent pas l'installation RAMSES : PostgreSQL, Caddy, ApiRag, Ollama.

Une évaluation OpenClaw, si elle a lieu, reste hors de cette page
d'installation. Elle ne doit pas ouvrir les documents, les comptes ou le moteur
d'inférence au-delà de ce que la RLS et Operator autorisent déjà.
