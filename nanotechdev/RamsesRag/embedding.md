---
sidebar_position: 3
---

# Découpage et embeddings

Cette page explique comment RAMSES transforme les documents en passages recherchables. Le découpage et les embeddings préparent l’index; la recherche au moment d’une question est décrite dans [Retrieval et stratégies de recherche](./retrieval.md).

## Du document au vecteur

Un **embedding** est une représentation numérique d’un texte. Le modèle transforme chaque passage en vecteur afin que des textes proches par le sens puissent être retrouvés, même s’ils n’emploient pas exactement les mêmes mots.

Dans RAMSES, le texte est d’abord extrait puis découpé en chunks. Chaque chunk reçoit un embedding, qui est stocké avec le document dans PostgreSQL et `pgvector`. À la recherche, la question est convertie avec le modèle d’embedding correspondant et comparée aux vecteurs indexés.

```plantuml title="Indexation des documents — étape A du pipeline RAG"
@startuml
left to right direction
skinparam componentStyle rectangle

rectangle "Document" as document
rectangle "Extraction du texte" as extraction
rectangle "Découpage en chunks" as chunking
rectangle "Génération d’embeddings\nIEmbeddingGenerator" as embedding
database "PostgreSQL\npgvector" as index

document --> extraction
extraction --> chunking
chunking --> embedding
embedding --> index : chunk + vecteur
@enduml
```

Le modèle documenté dans la configuration RAMSES est `nomic-embed-text`, avec des vecteurs de 768 dimensions. Les embeddings passent par `IEmbeddingGenerator` de Microsoft.Extensions.AI, et non par l’adaptateur d’embedding de Semantic Kernel. Pour que les comparaisons soient cohérentes, il faut garder le même modèle et la même dimension lors de l’indexation et des recherches. Changer de modèle ou de stratégie de découpage peut nécessiter une réindexation.

## Pourquoi découper les documents ?

Un seul vecteur pour un document entier représente mal ses différents sujets. À l’inverse, des morceaux trop courts peuvent perdre le contexte nécessaire pour comprendre une réponse. Une fois les résultats trouvés, transmettre trop de passages au modèle peut aussi diluer les éléments utiles et augmenter le temps de réponse.

Le découpage vise donc un équilibre : chaque chunk doit être assez cohérent pour être retrouvé, tout en restant assez complet pour apporter du contexte au modèle.

### Stratégies documentées

| Stratégie | Principe | Points forts et limites | Dans RAMSES |
|---|---|---|---|
| `Recursive` | Découpe hiérarchiquement le texte en privilégiant ses séparateurs et sa structure, jusqu’à atteindre la taille visée. | Compromis entre respect de la structure et taille des passages. | Stratégie par défaut documentée : cible de 350 mots avec un chevauchement de 50 mots. |
| `FixedSize` | Découpe selon une taille fixe en mots ou en tokens. Un chevauchement peut conserver une partie du contexte entre deux chunks. | Simple et rapide, mais peut couper une phrase ou une idée au mauvais endroit. | Stratégie maison documentée. |
| `MarkdownAware` | Tient compte de la structure Markdown, notamment des titres et des sections. | Conserve mieux les limites logiques d’un document structuré. | Stratégie maison documentée. |
| `Semantic` | Cherche des ruptures de sujet à partir de la proximité sémantique entre les phrases. | Peut créer des passages plus cohérents, au prix d’un calcul supplémentaire à l’indexation. | Stratégie maison documentée; s’appuie sur des embeddings de phrases. |

Le **chevauchement** (*overlap*) répète une portion de texte à la frontière de deux chunks. Il aide à ne pas séparer complètement une idée qui se poursuit d’un passage à l’autre. Dans la configuration par défaut documentée pour RAMSES, la taille et le chevauchement sont exprimés en **mots**, pas en tokens.

Le découpage adapté à du code, du HTML ou des lignes JSON/CSV est une approche générale de *structure-aware chunking*. La documentation RAMSES confirme la stratégie `MarkdownAware`, mais ne décrit pas ces autres formats comme des stratégies livrées.

## Comment choisir une taille ?

Il n’existe pas de taille universelle optimale. Des chunks courts peuvent améliorer la précision sur une question très ciblée, mais faire perdre le contexte. Des chunks longs conservent plus de contexte, mais leur embedding peut mélanger plusieurs sujets et la génération peut recevoir du contenu inutile.

La configuration RAMSES documentée — `Recursive`, 350 mots avec 50 mots de chevauchement — est le point de départ du produit, pas une recommandation universelle pour tous les corpus. Pour comparer d’autres réglages :

1. préparer des questions représentatives des usages;
2. vérifier si les passages attendus remontent dans les résultats;
3. évaluer si le modèle répond correctement avec ces passages;
4. réindexer les documents après un changement de découpage.

Pour les stratégies de recherche qui suivent l’indexation, voir [Retrieval et stratégies de recherche](./retrieval.md). Les termes sont aussi définis dans le [glossaire](./glossaire.md).

