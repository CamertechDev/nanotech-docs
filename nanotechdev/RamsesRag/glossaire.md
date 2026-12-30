---
sidebar_position: 2
---

# Glossaire

Ce glossaire rassemble le vocabulaire métier et technique employé dans la documentation de RAMSES RAG. Les termes décrivent le comportement documenté du produit; les fonctions indiquées comme « non livrées » ou « en recherche » ne doivent pas être comprises comme disponibles.

## Produit et espaces de travail

- **Artefact** — Livrable créé dans le Studio et conservé dans le vase, par exemple un rapport, une carte mentale ou un tableau. [Fonctionnalités](./fonctionnalites.md)
- **Bibliothèque** — Espace où sont conservés les documents importés et indexés. Un vase référence des sources de la Bibliothèque sans copier leurs chunks; retirer une source d’un vase ne supprime pas le document. [Fonctionnalités](./fonctionnalites.md)
- **Calebasse** — Barre latérale qui permet de retrouver les vases et d’en créer de nouveaux. [Fonctionnalités](./fonctionnalites.md)
- **Chat direct** — Conversation ponctuelle qui n’effectue pas de recherche dans l’index documentaire d’un vase. [Fonctionnalités](./fonctionnalites.md)
- **Chat dans un vase** — Conversation dont la recherche est limitée aux sources du vase encore autorisées pour le membre. Les réponses peuvent présenter des citations. [Fonctionnalités](./fonctionnalites.md)
- **Compétence** — Consigne réutilisable choisie pour guider une conversation. Un membre peut aussi utiliser la compétence par défaut ou choisir « Aucune ». [Compétences](./competences.md)
- **Fiche mémoire** — Informations durables associées au membre et distinctes de l’historique des conversations. Leur ajout au contexte dépend des réglages de mémoire. [Mémoire et instructions](./memoire.md)
- **Instruction** — Préférence personnelle donnée à l’assistant pour orienter ses réponses; distincte d’une compétence réutilisable. [Mémoire et instructions](./memoire.md)
- **Plugin** — Intégration installée par l’Admin, par exemple Gmail, Agenda ou Drive. Le membre peut ensuite relier son propre compte. [Plugins](./plugins.md)
- **Politique** — Texte de règle publié par l’Admin pour les utilisateurs. La documentation précise qu’il n’est pas injecté comme instruction cachée au modèle. [Paramètres](./parametres.md)
- **Programmé** — Module dont l’Admin peut activer l’interrupteur; aucun horaire n’est actuellement enregistrable. [Programmé](./programme.md)
- **Source** — Document qu’un membre associe à un vase pour en borner la recherche. La source reste soumise aux droits documentaires; son ajout ne crée pas de droit d’accès. [Fonctionnalités](./fonctionnalites.md)
- **Studio** — Espace d’un vase qui produit des livrables à partir des sources autorisées, notamment des rapports, cartes mentales et tableaux. [Fonctionnalités](./fonctionnalites.md)
- **Tâche** — Question lancée pour obtenir son résultat plus tard; le résultat est visible par son auteur. Si aucun exécuteur n’est disponible, la création est refusée plutôt que laissée en attente indéfinie. [Tâches](./taches.md)
- **Vase / notebook** — Espace de travail personnel composé de sources, d’un chat et du Studio. Il référence des documents sans accorder de droits supplémentaires; un vase n’est pas visible par un autre utilisateur. [Fonctionnalités](./fonctionnalites.md), [Gouvernance](./gouvernance.md)

## Documents, recherche et génération

- **Chunk / découpage (chunking)** — Passage de texte extrait d’un document et utilisé pour la recherche. Le découpage par défaut documenté est `Recursive` avec une cible de 350 mots et un chevauchement de 50 mots. Changer la stratégie nécessite une réindexation. [Architecture](./architecture.md), [Travail technique](./travail-technique.md)
- **Citations** — Références aux extraits utilisés pour répondre dans un vase. Une citation aide à retrouver la source, mais ne garantit pas à elle seule que l’extrait justifie toute la réponse. [Fonctionnalités](./fonctionnalites.md)
- **Décodage contraint (constrained decoding)** — Génération guidée par un schéma, utilisée notamment pour produire un JSON conforme à une structure attendue. La conformité du format ne garantit pas la véracité du contenu. [Travail technique](./travail-technique.md)
- **Embedding / vecteur** — Représentation numérique d’un texte, utilisée pour rapprocher une question des passages pertinents. Le modèle d’embedding livré documenté est `nomic-embed-text`, en 768 dimensions. [Architecture](./architecture.md)
- **Index documentaire** — Chunks et vecteurs conservés dans PostgreSQL avec `pgvector` pour effectuer la recherche. Le modèle et la dimension des vecteurs doivent être définis avant l’indexation. [Architecture](./architecture.md), [Travail technique](./travail-technique.md)
- **Recherche par similarité cosinus** — Méthode de comparaison entre le vecteur d’une question et ceux des chunks de l’index. [Architecture](./architecture.md)
- **RAG (Retrieval-Augmented Generation)** — Approche qui recherche des passages autorisés dans l’index, puis les ajoute au contexte envoyé au modèle. Dans RAMSES, cette recherche concerne le chat dans un vase, pas le chat direct. [Fonctionnalités](./fonctionnalites.md), [Travail technique](./travail-technique.md)
- **Réécriture de question (question rewriting)** — Reformulation d’une question avant la recherche. La spécification la mentionne comme processus, mais le comportement technique documenté indique que la question courante est envoyée telle quelle; la réécriture n’est donc pas livrée actuellement. [Spécification technique](./specification.md), [Travail technique](./travail-technique.md)
- **Re-ranking / reranker** — Reclassement des résultats de recherche après leur récupération. Il est évoqué en recherche et n’est pas livré dans la pile décrite. [Travail technique](./travail-technique.md)
- **Stratégies de découpage** — `Recursive` découpe récursivement le texte; `FixedSize` applique une taille fixe; `MarkdownAware` tient compte de la structure Markdown; `Semantic` s’appuie sur la proximité sémantique des phrases. [Travail technique](./travail-technique.md)

## Comptes, rôles et sécurité

- **Admin** — Rôle du tenant qui gère les réglages de l’organisation. Le **Propriétaire** administre la console complète; l’**Admin délégué** gère les membres et départements de son périmètre, sans gérer le Propriétaire ni les autres Admins. [Gouvernance](./gouvernance.md), [Paramètres](./parametres.md)
- **Cookie de session** — Cookie de navigateur qui maintient la session du membre; il est documenté comme `HttpOnly` et `Secure`. Il est distinct du JWT de licence. [Gouvernance](./gouvernance.md)
- **CSRF (Cross-Site Request Forgery)** — Type d’attaque contre les requêtes initiées depuis un autre site; RAMSES applique une protection aux opérations de modification. [Gouvernance](./gouvernance.md)
- **Département** — Regroupement de membres d’un tenant; il intervient dans la visibilité des documents et l’accès aux sources. [Gouvernance](./gouvernance.md)
- **JWT de licence / RS256** — Jeton de licence signé avec RS256 qui contient notamment le tenant, le palier, le plafond de sièges et l’échéance. Ce n’est pas le cookie de session. [Gouvernance](./gouvernance.md)
- **Membre** — Utilisateur du tenant qui accède au chat, aux vases et aux fonctions autorisées par son compte et la visibilité des documents. [Fonctionnalités et valeur](./pour-le-dirigeant.md)
- **Multi-tenant / tenant** — Organisation cliente représentée dans l’application. Les comptes, documents, vases et licences sont isolés par tenant. [Gouvernance](./gouvernance.md)
- **Operator** — Rôle NaNo-IA hors du tenant et hors siège, utilisé pour créer l’installation, émettre la licence et réaliser certaines opérations d’exploitation. [Gouvernance](./gouvernance.md)
- **Propriétaire** — Administrateur principal du tenant; il peut gérer la console complète et nommer des Admins. [Fonctionnalités et valeur](./pour-le-dirigeant.md), [Gouvernance](./gouvernance.md)
- **RBAC (Role-Based Access Control)** — Gestion des capacités de l’application selon les rôles, par exemple Propriétaire, Admin délégué, Membre, Operator et Support. [Gouvernance](./gouvernance.md)
- **RLS (Row-Level Security)** — Contrôle PostgreSQL qui filtre les lignes selon le tenant, le rôle et la visibilité. Les autorisations sont revérifiées lors de l’accès aux documents; un vase ne contourne pas cette règle. [Gouvernance](./gouvernance.md)
- **Support** — Rôle temporaire de NaNo-IA qui prépare notamment les formats, le découpage et les connexions. Il ne consulte pas les documents privés du client. [Gouvernance](./gouvernance.md)
- **Visibilité documentaire** — Règle qui détermine qui peut lire un document : **Personnel** (déposant), **Département** (membres concernés) ou **Organisation** (dans le tenant selon la politique RLS). La liste Bibliothèque peut appliquer des règles d’affichage supplémentaires. [Gouvernance](./gouvernance.md)

## Applications et infrastructure

- **ApiRag** — API serveur de RAMSES RAG qui traite notamment l’authentification, les autorisations, les imports, les conversations et les appels aux services d’inférence. [Architecture](./architecture.md), [Spécification technique](./specification.md)
- **Blazor WebAssembly (WASM)** — Technologie de l’interface web RAMSES, exécutée dans le navigateur et servie par l’infrastructure du client. Le navigateur appelle ApiRag, pas Ollama directement. [Architecture](./architecture.md)
- **Base de données / point SQL** — Connexion à une base SQL préparée par le Support. L’Admin choisit un libellé et des options autorisées; il ne saisit pas un hôte arbitraire. [Paramètres](./parametres.md)
- **C4** — Modèle de diagrammes utilisé pour représenter l’architecture à différents niveaux. [Spécification technique](./specification.md)
- **Connecteur lecteur réseau / racine réseau** — Accès à un partage réseau configuré avec une racine autorisée. L’Admin sélectionne un emplacement préparé et ne fournit pas un chemin UNC arbitraire. [Paramètres](./parametres.md), [Gouvernance](./gouvernance.md)
- **Hôte SQL** — Serveur de base de données préparé par le Support et rendu disponible à l’Admin sous forme de connexion autorisée. [Paramètres](./parametres.md)
- **Inference.Core** — Services serveur d’inférence utilisés par ApiRag, dont les services de chat et de prompt associés à Semantic Kernel. [Spécification technique](./specification.md)
- **Inférence** — Exécution d’un modèle pour le chat, la vision ou la création d’embeddings. [Moteurs d’inférence](./Inferences.md)
- **Ollama** — Moteur d’inférence utilisé par RAMSES dans les configurations documentées; il peut être sur le même hôte que l’application ou sur une machine distincte. [Moteurs d’inférence](./Inferences.md), [Architecture](./architecture.md)
- **OIDC / IdP** — OIDC est le protocole d’identité fédérée documenté; l’IdP (Identity Provider) est le fournisseur d’identité du client. [Gouvernance](./gouvernance.md)
- **OpenTelemetry / OTLP** — Mécanisme de collecte et d’export de télémétrie; l’envoi vers un collecteur client dépend de la configuration de `OTEL_EXPORTER_OTLP_ENDPOINT`. [Gouvernance](./gouvernance.md)
- **PostgreSQL / pgvector** — PostgreSQL stocke les données de l’application; son extension `pgvector` conserve les vecteurs et permet les recherches de similarité. [Architecture](./architecture.md)
- **SaaS, on-premise et hybride** — **On-premise** : installation dans l’infrastructure du client. **SaaS** : service hébergé. **Hybride** : les documents restent chez le client tandis que les questions et extraits peuvent être transmis au moteur hébergé. Les documents emploient parfois « on-premise/SaaS » ensemble; ces termes désignent pourtant des modes distincts. [Architecture](./architecture.md), [Gouvernance](./gouvernance.md)
- **Semantic Kernel** — SDK d’orchestration IA utilisé côté serveur pour le chat, les prompts et la sélection de fonctions; le découpage, les embeddings et le stockage vectoriel ne lui sont pas délégués. [Spécification technique](./specification.md)
- **SSE (Server-Sent Events)** — Flux HTTP utilisé pour envoyer progressivement la réponse du chat, les citations et les événements de fin ou de suivi. [Fonctionnalités](./fonctionnalites.md)
- **TLS / ACME** — TLS chiffre les échanges réseau. ACME est utilisé pour automatiser l’émission ou le renouvellement de certificats dans les configurations de domaine public. [Architecture](./architecture.md)
- **UNC** — Format de chemin réseau Windows. L’Admin ne saisit pas un chemin UNC libre; les racines réseau sont préparées et autorisées. [Gouvernance](./gouvernance.md)
- **Worker** — Processus de fond de la pile RAMSES, associé à l’ingestion et aux tâches. [Architecture](./architecture.md)

## Mesures et recherche

- **HNSW** — Type d’index de recherche vectorielle utilisé par `pgvector` dans l’architecture documentée. [Architecture](./architecture.md)
- **Hit@5** — Mesure qui vérifie si un résultat pertinent figure parmi les cinq premiers résultats de recherche. Les mesures de référence indiquées restent à réaliser. [Travail technique](./travail-technique.md)
- **MRR (Mean Reciprocal Rank)** — Mesure de classement qui tient compte de la position du premier résultat pertinent; elle est mentionnée dans le protocole de recherche. [Travail technique](./travail-technique.md)
- **RRF (Reciprocal Rank Fusion)** — Méthode envisagée pour fusionner plusieurs classements de résultats, notamment en recherche multi-query ou hybride; elle n’est pas livrée. [Travail technique](./travail-technique.md)
- **vCPU / VRAM** — Le vCPU désigne une unité de capacité de calcul du processeur; la VRAM est la mémoire de la carte graphique utilisée notamment par les modèles. Ces ressources influencent le choix de la configuration d’inférence. [Architecture](./architecture.md), [Moteurs d’inférence](./Inferences.md)
