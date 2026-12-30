---
sidebar_position: 6.5
---

# Spécification technique

## Statut : description du code Enterprise livré

Cette page décrit **comment RAMSES RAG est construit** : type d’application, stack,
structure de la solution, patterns, diagrammes C4, UML et scénarios. Elle ne remplace
pas l’installation ([`architecture.md`](architecture.md)) ni le pipeline documentaire
([`travail-technique.md`](travail-technique.md)).

Périmètre : **BlazorWasmRag.Enterprise** (frontend Blazor WebAssembly) et **ApiRag**
(backend ASP.NET Core), plus Shared.UI, DatabaseRag et Inference.Core. L’offre grand
public est [RAMSES IA](../RamsesIa/overview.md).

Les machines restent des productions à configurer. Aucun secret, script ni chaîne de
connexion n’est recopié ici.

RAMSES Enterprise est un **monolithe modulaire .NET 10** : une API, un WASM, une base
PostgreSQL. Ce n’est pas un ensemble de microservices métier. Aspire sert uniquement
à lancer la pile en local. La production client est Compose + Caddy.

## 1. Stack

Tous les projets applicatifs ciblent **.NET 10**.

| Couche | Composant | Rôle |
|---|---|---|
| Interface | Blazor WebAssembly Enterprise | SPA multi-tenant. Chat, vases, bibliothèque, Paramètres, Support. |
| Présentation | Shared.UI | Composeur, bulles, lecture, Markdown. Pas d’auth. |
| API | ApiRag | Minimal APIs. Cookie, CSRF, RLS, RAG, Studio. |
| Données | PostgreSQL 16 + pgvector | Comptes, documents, chunks, vases. |
| Inférence | Ollama, via Inference.Core | Chat, vision, embeddings. Semantic Kernel côté serveur. |
| Entrée | Caddy | Seul service publié. HTTPS. Sert le WASM et relaie l’API. |
| Local | .NET Aspire | Orchestration de développement. Pas la pile client. |

Le navigateur n’appelle **jamais** Ollama. Le WASM ne parle qu’à ApiRag.

La même image API tourne en deux processus : `Api` (HTTP métier) et `Worker` (jobs).
En développement, le rôle `All` fait les deux.

| Index | Défaut livré |
|---|---|
| Embeddings | `nomic-embed-text`, 768 dimensions |
| Colonne | `vector(768)`, HNSW cosinus |
| Découpage | `Recursive`, 350 / 50, réglé par le Support |

Architecture **1** : chat `qwen2.5:14b`, vision `qwen3-vl:8b-instruct`. Architectures
**2.1** et **2.2** : `gemma3:4b` pour le chat et la vision. Le détail des machines est
dans [`architecture.md`](architecture.md).

## 2. Type d’application

| Trait | État livré |
|---|---|
| Forme | Application web. Blazor WebAssembly dans le navigateur. Pas de client mobile natif. |
| Multi-tenant | Oui. Un tenant par organisation. La RLS filtre chaque lecture documentaire. |
| Session | Cookie ASP.NET `Secure`, HttpOnly. Le navigateur ne lit pas le cookie. |
| Licence | JWT RS256 vérifié côté serveur. Ce JWT n’est pas la session. |
| Langues | Français par défaut. Préférences de culture présentes. La localisation Enterprise complète n’est pas finalisée. |
| Hors ligne / PWA | Non livré. Pas de service worker. |
| Base produit | PostgreSQL + pgvector seulement. |
| Bases client | Vues déclarées : PostgreSQL, SQL Server, MySQL. Interrogées depuis un vase, jamais indexées. |

## 3. Structure de la solution

La solution principale est `NanoIa.slnx`. Les projets Enterprise utiles ici :

```text
NanoIa.slnx
├── src/ApiRag/                         backend Minimal APIs
│   ├── Endpoints/                      routes HTTP groupées
│   ├── Services/                       RAG, notebooks, documents, identité, jobs
│   ├── Authentication/
│   ├── Email/
│   ├── Localization/
│   ├── wwwroot/operator/               console Operator, HTML servi par l’API
│   ├── Dockerfile
│   └── ApiRag.csproj
├── src/BlazorWasmRag.Enterprise/       frontend WASM
│   ├── Pages/                          écrans : Home, Notebook, Library, Settings…
│   ├── Services/                       clients HTTP, un par domaine
│   ├── Components/
│   ├── Layout/
│   ├── Dockerfile                      fichiers statiques ; nginx interne au conteneur
│   ├── nginx.conf.template
│   └── BlazorWasmRag.Enterprise.csproj
├── src/BlazorWasmRag.Shared.UI/        composants de chat partagés
├── src/DatabaseRag/                    schéma PostgreSQL, migrations EF des tables de gestion
├── src/Inference.Core/                 chat, embeddings, JSON structuré
├── src/Aspire/                         pile locale
├── src/ApiRag.Tests/
└── src/BlazorWasmRag.Enterprise.Tests/
```

Caddy reste l’entrée publiée. Le nginx du Dockerfile WASM sert les fichiers statiques
dans le réseau interne. Il n’est pas l’entrée HTTPS du client.

Les projets Public (`ApiPublic`, `BlazorWasmRag.Public`) ne font pas partie de cette
spécification.

## 4. Design patterns

Ces noms décrivent le code. Ils n’ajoutent pas une architecture absente.

| Pattern | Usage |
|---|---|
| Minimal APIs | Endpoints groupés. Pas de controllers. |
| Injection de dépendances | Services ApiRag, clients WASM. |
| Couche de services | RAG, notebooks, documents, identité. |
| Client HTTP nommé | Client `ApiRag`, cookie inclus, handlers de corrélation et de session. |
| Strategy | Quatre découpages : Recursive, FixedSize, MarkdownAware, Semantic. |
| Registry | Extracteurs de fichiers, signature réelle. |
| Decorator | Tracing autour du chat, des embeddings, du RAG. |
| Hosted services | Worker : scans, guide du vase, tâches. |
| Contexte SQL | RLS posée dans la transaction (`set_config`). |
| Cookie + CSRF | Session Secure. En-tête `X-CSRF-TOKEN` sur les mutations qui l’exigent. |
| Sortie structurée | Studio : schéma JSON, une nouvelle tentative, puis erreur. |

Absent : MediatR, CQRS, repository généralisé, DDD formalisé, Fluxor. EF Core sert les
tables de gestion. `documents` et `document_chunks` restent en Npgsql, pour garder la
RLS maîtrisée.

### 4.1 Principes réellement suivis

- Organisation par domaine dans `Services/` et `Endpoints/`, pas par couche générique.
- Le WASM porte les écrans. Shared.UI porte la présentation. ApiRag porte l’auth et les données.
- Un vase est personnel. Ajouter une source n’ouvre aucun droit.
- Pas de toggle « Mode RAG » : `/` est le chat direct, `/notebooks/{id}` est le vase.

### 4.2 Conventions de code

| Élément | Convention |
|---|---|
| Projets, types, pages Razor | PascalCase : `ApiRag`, `Notebook.razor`, `AuthClient.cs` |
| Membres publics | PascalCase |
| Champs privés | `_camelCase` |
| Fichiers C# / Razor | même nom que le type |
| Contrats HTTP | records dans `Contracts/` |

Ce dépôt est C# et Razor.

### 4.3 Blazor WebAssembly

- Un seul client HTTP nommé `ApiRag`. Cookie envoyé par le navigateur.
- `ApiAuthenticationStateProvider` lit `GET /auth/me`.
- L’historique de chat vit dans `localStorage`. Sources, notes et artefacts vivent côté serveur.
- Shared.UI n’appelle pas l’API et ne connaît pas le tenant.

### 4.4 Razor

- Pages dans `Pages/`, routes `@page`.
- Composants de chat réutilisés depuis Shared.UI.
- Le contenu Admin et Support est gardé par le rôle, pas seulement masqué à l’écran.

## 5. C4 niveau 1 — contexte

```mermaid
flowchart LR
  membre[Membre]
  admin[Admin du tenant]
  support[Support NaNo-IA]
  operator[Operator NaNo-IA]
  ramses[RAMSES Enterprise]
  idp[IdP OIDC]
  ollama[Ollama]
  pg[(PostgreSQL + pgvector)]
  google[Google]
  sql[(Bases SQL client)]

  membre --> ramses
  admin --> ramses
  support --> ramses
  operator --> ramses
  ramses --> idp
  ramses --> ollama
  ramses --> pg
  ramses --> google
  ramses --> sql
```

| Acteur | Ce qu’il fait |
|---|---|
| Membre | Chat, vases, ses documents, ses plugins. |
| Admin | Comptes, départements, plugins installés, vues SQL. |
| Support | Chunking, formats, diagnostics. Pas les documents privés. |
| Operator | Installation, licence, ouverture d’un Support. Cookie distinct. |

## 6. C4 niveau 2 — conteneurs

```mermaid
flowchart TB
  browser[Navigateur]
  subgraph host [Hôte RAMSES]
    caddy[Caddy HTTPS]
    wasm[Blazor WASM]
    api[ApiRag]
    worker[Worker]
    pg[(PostgreSQL + pgvector)]
  end
  ollama[Ollama]

  browser --> caddy
  caddy --> wasm
  caddy --> api
  wasm -->|"cookie + CSRF"| api
  api --> pg
  worker --> pg
  api --> ollama
  worker --> ollama
```

Postgres, l’API et le worker restent internes. Architecture 1 : Ollama est sur l’autre
machine. Architectures 2.1 et 2.2 : Ollama est sur le même hôte.

La console Operator est du HTML servi par ApiRag, pas le WASM.

## 7. C4 niveau 3 — composants

### Frontend

```mermaid
flowchart TB
  app[App et routes]
  pages[Pages]
  clients[Clients HTTP]
  shared[Shared.UI]
  api[ApiRag]

  app --> pages
  pages --> clients
  pages --> shared
  clients --> api
```

| Écran | Route | Qui |
|---|---|---|
| Chat direct | `/` | Compte connecté. Pas d’index. |
| Vase | `/notebooks/{id}` | Sources, chat, Studio. Vase personnel. |
| Bibliothèque | `/bibliotheque` | Documents encore autorisés. |
| Paramètres | `/parametres` | Admin. |
| Plateforme | `/plateforme` | Support. |
| Plugins | `/plugins` | Admin installe. Membre relie son compte. |

L’historique de chat vit dans le navigateur. Sources, notes et artefacts vivent côté serveur.

### Backend

```mermaid
flowchart TB
  http[Minimal APIs]
  auth[Auth cookie OIDC]
  rag[RAG pgvector]
  nb[Notebooks Studio]
  docs[Documents]
  infer[Inference.Core]
  jobs[Jobs worker]
  rls[Contexte RLS]
  pg[(PostgreSQL)]

  http --> auth
  http --> rag
  http --> nb
  http --> docs
  rag --> rls
  docs --> rls
  rag --> infer
  jobs --> pg
  rag --> pg
```

`POST /chat/stream` sert les deux chats. Sans `notebookId` : chat direct. Avec
`notebookId` : retrieval borné aux sources encore autorisées du vase. La question
envoyée à l’index est le message courant. Il n’y a pas de réécriture de requête.

## 8. UML

### Classes

```mermaid
classDiagram
  class Tenant
  class User
  class Document
  class DocumentChunk
  class Notebook
  class NotebookArtifact
  Tenant "1" --> "*" User
  Tenant "1" --> "*" Document
  Document "1" --> "*" DocumentChunk
  User "1" --> "*" Notebook
  Notebook "1" --> "*" NotebookArtifact
```

Un vase n’ouvre aucun droit nouveau. La RLS du document est revérifiée à chaque question
et à chaque génération Studio. L’Admin ne contourne pas la RLS d’un vase : un vase n’est
jamais visible par un autre utilisateur.

### Visibilité documentaire

Policy actuelle : même tenant, et document d’organisation, ou document personnel du
compte courant, ou document d’un département de l’utilisateur.

| Visibilité | Qui lit |
|---|---|
| Personnel | Le déposant. Un autre membre ne lit pas. L’Admin ne contourne pas cette policy. |
| Département | Membres du département. L’Admin peut ouvrir les départements du tenant. |
| Organisation | Visible RLS dans le tenant. La liste Bibliothèque masque ces documents au Membre. |

Le Support ne voit pas les documents personnels.

### Séquence — question dans un vase

```mermaid
sequenceDiagram
  actor U as Membre
  participant W as WASM
  participant A as ApiRag
  participant P as PostgreSQL
  participant O as Ollama

  U->>W: question
  W->>A: POST /chat/stream avec notebookId
  A->>A: CSRF, vase, sources encore autorisées
  A->>O: embedding du message courant
  A->>P: RLS puis recherche cosinus
  P-->>A: chunks autorisés
  A->>O: prompt serveur + extraits
  A-->>W: SSE citations, texte, done
```

Un tour `system` envoyé par le navigateur est rejeté. Le prompt système est serveur.

### Séquence — chat direct

Le même endpoint, sans `notebookId`, n’interroge pas l’index. Le fil est enregistré dans
le navigateur.

### Séquence — import

Fichier → signature réelle → texte → découpage du tenant → embedding →
`documents` + `document_chunks`. Changer le découpage exige une réindexation.

## 9. Scénarios

| Id | Scénario | Écran | Résultat |
|---|---|---|---|
| S1 | Connexion locale | `/login` | Cookie de session. `/auth/me` pose le rôle. |
| S2 | Connexion OIDC | `/login` | IdP du tenant. Pas de mot de passe local. |
| S3 | Chat direct | `/` | Réponse streamée. Pas de citation d’index. |
| S4 | Question de vase | `/notebooks/{id}` | Citations. RLS + sources du vase. |
| S5 | Import | Bibliothèque ou vase | Document indexé. |
| S6 | Studio | vase | Rapport, carte ou tableau, JSON contraint. |
| S7 | Invitation | `/parametres` | L’Admin invite. La personne active son compte. |
| S8 | Chunking | `/plateforme` | Le Support règle. Réindexation ensuite. |
| S9 | Licence | `/operator` | JWT RS256 : palier, sièges, échéance. |
| S10 | Plugin | `/plugins` | Le membre relie son compte. Jeton non renvoyé. |

Connexion : le JWT de licence n’est pas la session. Le navigateur ne lit pas le cookie.

Chat de vase : si le moteur d’embedding est injoignable, l’API répond 502.

Operator : un compte Operator n’a pas de tenant. Les routes RAG le rejettent.

## 10. Sécurité technique

| Contrôle | Comportement |
|---|---|
| Session | Cookie Secure. Compte actif, délais, rôle revérifiés. |
| CSRF | Jeton sur les mutations qui l’exigent. Ce n’est pas un filtre global. |
| RLS | Activée et forcée. Contexte dans la transaction. |
| Licence expirée | Lecture seule pour Admin et Membre. |
| Débit | 5 appels modèle / minute / utilisateur, sinon 429. |

Le détail des rôles et de ce qui sort de l’instance est dans
[`gouvernance.md`](gouvernance.md).

## 11. Hors de cette pile

| Sujet | État |
|---|---|
| Agents Knowledge, SQL, IoT | Non livrés. |
| Horaires Programmé | Interrupteur seulement. |
| Reranking, recherche hybride, réécriture de requête | Non livrés. Axes R&D. |
| Embedding multilingue | R&D. Défaut : `nomic-embed-text`. |
| PWA / hors ligne | Non livré. |
| Claim `features` | Lu puis oublié. |
