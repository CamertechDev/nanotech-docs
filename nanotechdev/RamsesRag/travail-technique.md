---
sidebar_position: 7
---

# Travail technique et recherche

## Statut : pipeline Enterprise livré, axes R&D séparés

Cette page décrit **comment RAMSES RAG traite un document**, de l’extraction jusqu’à la
réponse, puis les axes de recherche encore ouverts. L’installation physique (deux
machines avec GPU, une machine sans GPU, ports, Compose) reste dans
[`architecture.md`](architecture.md).

Périmètre : **ApiRag** et **BlazorWasmRag.Enterprise**. L’offre grand public (ApiPublic)
est [RAMSES IA](../RamsesIa/overview.md), pas cette page.

La stack, les patterns, les diagrammes C4 et les scénarios sont dans
[`specification.md`](specification.md).

Les sections **livrées** décrivent le code. Les sections **R&D** ne sont pas des
fonctions de production.

## Architecture applicative

Architecture **1** : deux machines, un seul index documentaire. Architectures **2.1**
et **2.2** : le même index ; Ollama tourne alors sur l’hôte de l’application.

```mermaid
flowchart LR
  browser[Navigateur]
  subgraph host [Hôte RAMSES]
    UI[Blazor WASM]
    API[ApiRag]
    PG[(PostgreSQL 16 + pgvector)]
    UI --> API
    API --> PG
  end
  OLLAMA[Ollama]
  browser --> UI
  API -->|"embeddings, défaut nomic-embed-text"| OLLAMA
  API -->|"génération chat / Studio"| OLLAMA
```

| Couche | Rôle |
|---|---|
| Interface | Blazor WebAssembly. Chat, Calebasse, Bibliothèque, Paramètres, Support. |
| API | ApiRag (.NET). Auth, RLS, import, RAG, notebooks, Studio, exports. |
| Données | Une base Postgres : comptes, documents, chunks vectorisés, vases, artefacts. |
| Inférence | Ollama. Architecture **1** : `INFERENCE_PROFILE=external`, autre machine. Architectures **2.1** / **2.2** : `INFERENCE_PROFILE=ollama`, même hôte. |

Le navigateur n’atteint que l’entrée HTTPS. Postgres et l’API restent sur le réseau interne.
Le navigateur n’appelle jamais Ollama.

Architecture **1** : les poids ne sont pas sur la VM RAG. Architectures **2.1** et **2.2** :
les poids sont sur le même hôte, sans GPU.

Chaîne d’ingestion :

```text
Fichier → lecteur (signature réelle, pas seulement l’extension)
       → texte extrait
       → stratégie de chunking du tenant
       → embedding (défaut nomic-embed-text, 768 dimensions)
       → INSERT document_chunks (pgvector, index HNSW cosine)
```

Chaîne de question dans un vase :

```text
Question courante → embedding de ce message
                 → k plus proches chunks, filtrés par la RLS du moment
                 → et restreints aux sources du vase
                 → prompt serveur + extraits
                 → réponse streamée + citations
```

La recherche utilise le message courant (`request.Message`). L’historique du fil part
ensuite au modèle de génération. Il ne réécrit pas la question avant l’index.

Le chat **direct** (sans vase) n’interroge pas cet index. Le modèle voit le message, une
image éventuelle, et le texte des pièces jointes de la discussion. Rien n’est indexé.

## Chunking

Un **chunk** est un passage assez court pour être vectorisé, assez complet pour répondre.
Si le bon passage ne remonte pas, aucun modèle ne sauvera la recherche. On juge le
chunking aux **citations**, pas à l’œil.

Réglage : **compte Support** uniquement (page `/plateforme`), jamais l’Admin du client.
Défaut d’un tenant neuf : `Recursive`, taille 350, chevauchement 50.
Changer la stratégie **ne réécrit pas** l’index existant : il faut réindexer.

Quatre stratégies livrées (`IChunkingStrategy`) :

| Stratégie | Unité | Comportement | Quand |
|---|---|---|---|
| **Recursive** (défaut) | Mots | Regroupe des phrases jusqu’à la taille cible, avec chevauchement. | Texte courant, rapports, courriels exportés. |
| **FixedSize** | Caractères | Coupe à `ChunkSize`, recule au dernier espace, chevauche de `ChunkOverlap`. | Texte uniforme, peu de paragraphes. |
| **MarkdownAware** | Caractères | Coupe aux titres `#` / `##`. Ne coupe jamais un bloc de code ni un item de liste. Si une section est trop longue, redescend à une coupe par taille. **Aucun appel d’embedding.** | Manuels et specs déjà en Markdown. |
| **Semantic** | Phrases | Embedding de chaque phrase, regroupement tant que la similarité cosinus reste au-dessus du seuil (défaut 0.75). | À n’activer qu’après mesure : **un embedding par phrase à l’indexation**. |

Ce que le chunking actuel ne fait pas encore (R&D) :

- comptage en **tokens** du modèle (aujourd’hui mots ou caractères, selon la stratégie) ;
- titres de section recopiés dans le texte vectorisé ;
- recherche parent / enfant (petit chunk pour trouver, grand contexte pour répondre) ;
- découpage enrichi par le contexte, ou découpage dynamique piloté par le modèle.

Le découpage décide si un passage reste entier dans un extrait. Il ne traduit pas la
question. Si le document est en anglais et la question en français, un autre découpage
ne rattrape pas une recherche dont le vecteur ne rapproche pas ce passage.

La campagne R&D du 22 décembre 2026 a mesuré le découpage, pas encore Hit@5 ni MRR.
Aucune stratégie n’est adoptée ni rejetée pour la recherche. Le défaut reste
`Recursive` 350/50.

## Embeddings

Le modèle d’embedding livré est **`nomic-embed-text`**, 768 dimensions, servi par Ollama.
Operator peut en choisir un autre **avant** le premier document indexé.

Chaque chunk devient un vecteur. La question aussi. On compare par **similarité cosinus**.
Plus le score est proche de 1, plus les deux textes « pointent » dans la même direction
sémantique.

Conséquences opérationnelles :

- La colonne SQL livrée est `vector(768)`. Tant que `document_chunks` est vide, Operator
  peut poser `768` ou `1024` : la colonne et l’index HNSW sont alors recréés.
- Changer de modèle **ou** de dimension après le premier index est verrouillé : les
  anciens vecteurs ne seraient plus comparables. Il faut vider l’index, puis réindexer.
- Un moteur d’embeddings injoignable à l’import renvoie **503** lisible, pas un 500.
- Un moteur d’embedding injoignable pendant une question de vase renvoie **502**.
- Seul le **texte libre** est vectorisé. Données chiffrées, colonnes structurées, formules
  Excel : hors index.
- Les préfixes `search_document:` et `search_query:` de `nomic-embed-text` ne sont pas
  envoyés. C’est l’axe R&D **A0**, non mesuré.

Seuil de similarité côté vase : environ **0.55** (point de départ pour ce modèle, pas une
mesure marketing). Top-k par défaut : 5.

### Documents et questions dans deux langues

Un client peut indexer une fiche constructeur en anglais et poser la question en
français. C’est l’axe R&D **A8**. Hit@5 FR et Hit@5 FR↔EN restent **à mesurer**
pour `nomic-embed-text` et pour les candidats.

| Famille | Exemples | Dimension | Effet sur `pgvector` |
|---|---|---|---|
| Défaut livré | `nomic-embed-text` | 768 | Aucun |
| Candidat sans changement de dimension | `granite-embedding:278m`, `nomic-embed-text-v2-moe` | 768 | Aucun, si choisi avant le premier index |
| Candidat 1024 | `bge-m3`, `snowflake-arctic-embed2` | 1024 | Colonne `vector(1024)` avant le premier index |

Ces candidats ne sont pas le défaut d’une production. Ils se mesurent sur le même
corpus, le même découpage, avec Hit@5, MRR et le score FR→EN.

## PostgreSQL + pgvector

Comptes, documents et vecteurs vivent dans **la même base**. Pas d’index vectoriel externe.

| Objet | Rôle |
|---|---|
| `documents` | Métadonnées, texte source, visibilité (`owner_user_id`, `department_id`, tenant). |
| `document_chunks` | Un chunk, son embedding, lien vers le document. Colonne livrée : `vector(768)`. |
| Index HNSW | `vector_cosine_ops` sur `embedding`. Recréé si la dimension change avant le premier index. |
| RLS | Chaque `SELECT` est filtré par `app.user_id` / `app.role` / départements. |

Le rôle applicatif (`nanoia_app`) n’est pas le propriétaire de la base. Le DDL passe par un
compte d’administration. L’API refuse de démarrer si elle se connecte en superuser.

Un vase (`notebooks` / `notebook_sources`) **ne copie pas** les chunks. Il pointe des
`document_id`. À chaque question, la RLS est relue. Retirer un droit (sortie de département)
fait disparaître le document des réponses **même s’il reste listé** comme source.

## Streaming et citations

Livré. `POST /chat/stream` répond en **SSE**. ApiRag envoie les jetons au fur et à mesure.
Le WASM Blazor affiche le texte dans le fil. L’événement `done` termine la réponse.

Dans un vase :

1. événement `citations` en tête de flux, avant le texte ;
2. le modèle peut écrire des marqueurs `[Source N]` ;
3. événement `cited` : les marqueurs hors bornes sont ignorés ;
4. événement `followups` ensuite, si les questions de suivi sont actives.

Architecture **1** : les questions de suivi peuvent être actives. Architectures **2.1**
et **2.2** : une seule génération à la fois, fenêtre CPU **8 192**, questions de suivi
coupées.

Le prompt système est serveur. Un tour `system` envoyé par le navigateur est rejeté.

## Décodage contraint (constrained decoding)

Livré côté Enterprise.

Le modèle, laissé libre, invente du JSON, oublie un champ, ou glisse `[FOLLOW_UPS]` dans la
prose. Le **décodage contraint** masque, à chaque jeton, ceux qui casseraient un schéma JSON.
Ollama le fait nativement (`format` + schéma).

| Garantit | Ne garantit pas |
|---|---|
| JSON valide, champs présents, bons types | Que le contenu soit vrai |
| Valeurs dans une liste fermée (`enum`) | Qu’une citation soutienne réellement la phrase |
| Tailles de listes | La qualité de rédaction |

Règle retenue : **contraindre les petites pièces** (artefacts Studio, questions de suivi,
identifiants de sources), **streamer la prose**.

| Surface | Comportement |
|---|---|
| Studio (rapport, carte, tableau) | `IStructuredAiService` + schéma. JSON invalide après retry → 502. |
| Questions de suivi | Événement SSE `followups`. |
| Citations du vase | Événement SSE `cited` : marqueurs `[Source N]` hors bornes ignorés. |
| Prompt système | Possédé par le **serveur**. Un tour `system` envoyé par le client → 400. |

Le schéma garantit la forme. La validation serveur reste obligatoire après génération.

## Recherche avancée — R&D, non livrée

Ces pistes existent dans le cahier R&D. Elles ne sont **pas** dans la pile de production.
Aujourd’hui : embedding de la question courante, plus proches voisins cosinus, filtre RLS,
puis le prompt.

| Piste | Idée | État RAMSES |
|---|---|---|
| Réécriture de requête | Faire reformuler par le LLM une question qui dépend de l’historique, avant l’index. | Non livré. L’index reçoit le message courant. |
| Multi-query + RRF | Produire plusieurs variantes de la question, chercher, fusionner les rangs. | Non livré. |
| Recherche hybride | Ajouter le plein texte PostgreSQL (`tsvector`) à pgvector, fusion RRF. Axe **A7**. | Non livré. |
| Reranking Cross-Encoder | Reclasser le Top-20 avec un modèle du type `bge-reranker-v2-m3`. Axe **A9**. Ollama n’expose pas `/v1/rerank`. | Non livré. |
| Nettoyage PDF avancé | Mieux extraire tableaux et sauts de ligne avant l’index. | Les extracteurs livrés lisent déjà la signature réelle. Le nettoyage avancé reste R&D. |

Conséquence QA : si la citation est mauvaise, on change d’abord le **chunking** et
l’échantillon. On n’attend pas un reranker. Si le document et la question ne sont
pas dans la même langue, on vérifie aussi le modèle d’embedding.

## Self-attention — notion, pas un composant RAMSES

Les modèles de chat et d’embedding utilisés ici sont des Transformers. RAMSES n’implémente
pas l’attention : Ollama l’exécute dans le modèle.

Intuition courte : chaque jeton produit une requête (ce qu’il cherche), une clé (ce qu’il
offre) et une valeur (l’information à combiner). Le modèle compare les requêtes aux clés,
pondère, puis mélange les valeurs. C’est ce mécanisme interne qui permet au modèle de
tenir compte du contexte. Il ne remplace ni le chunking, ni pgvector, ni la RLS.

## Ce qui n’est pas dans cette pile

| Sujet | État |
|---|---|
| Reranking / hybrid search / réécriture de requête | Non livré. R&D. |
| Embedding multilingue FR/EN | Axe R&D A8. Hit@5 encore à mesurer. Défaut livré : `nomic-embed-text` 768 |
| Cache sémantique des questions | V2, non implémenté |
| SqlAgent | Non livré. Les vues déclarées d’un vase ne sont pas cet agent. |
| Claim licence `features` | Lu puis ignoré : Essentiel et Professionnel exposent les mêmes modules |
| Localisation Enterprise complète | Non finalisée |
