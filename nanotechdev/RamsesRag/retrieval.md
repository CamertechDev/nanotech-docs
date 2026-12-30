---
sidebar_position: 4
---

# Retrieval et stratégies de recherche

Le **retrieval** est l’étape qui retrouve les passages utiles à une question. Dans un RAG, ces passages sont ensuite ajoutés au contexte du modèle. RAMSES effectue cette recherche dans les documents autorisés d’un vase; le chat direct, sans vase, n’interroge pas l’index documentaire.

## Où se placent les stratégies ?

```plantuml title="Traitement de la question et génération — étapes B et C"
@startuml
left to right direction
skinparam componentStyle rectangle

actor "Membre" as member
rectangle "Question courante" as question
rectangle "Embedding de la question" as queryEmbedding
rectangle "Recherche par similarité\n(cosinus)" as retrieval
database "Index vectoriel\nPostgreSQL / pgvector\nRLS appliquée" as vectorDb
rectangle "Passages candidats\nTop-K" as candidates
rectangle "Passages retenus\nTop-N" as selected
rectangle "Contexte et prompt\ncomposés côté serveur" as prompt
rectangle "Modèle Ollama" as model
rectangle "Réponse finale\net citations" as answer
rectangle "Query rewriting\nLLM — non livré" as rewriting
rectangle "Re-ranking\nCross-Encoder — non livré" as reranking

member --> question
question --> queryEmbedding : question utilisée aujourd’hui
queryEmbedding --> retrieval
retrieval --> vectorDb : recherche dans les sources autorisées
vectorDb --> candidates : résultats les plus proches
candidates --> selected : sélection actuelle
selected --> prompt
prompt --> model
model --> answer

question ..> rewriting : étape facultative
rewriting ..> queryEmbedding : si elle était activée
candidates ..> reranking : étape facultative
reranking ..> selected : si elle était activée

note bottom of vectorDb
  La RLS PostgreSQL filtre les documents
  auxquels le membre n’a pas accès.
end note
@enduml
```

Dans le schéma, les étapes en pointillés sont des stratégies possibles, pas des fonctions actuellement activées dans RAMSES.

## Les trois stratégies à distinguer

| Stratégie | Moment | Rôle | Coût et précision | Statut RAMSES |
|---|---|---|---|---|
| **Query rewriting** (réécriture de requête) | Avant la recherche | Reformuler ou décomposer une question vague, avec un LLM, pour en faire une ou plusieurs requêtes de recherche. | Ajoute un appel au modèle et de la latence. Une reformulation incorrecte peut changer l’intention. | **Non livré.** RAMSES utilise le message courant pour la recherche; la question n’est pas réécrite. |
| **Recherche par similarité** (*similarity search*) | Pendant la recherche | Transformer la question en embedding, puis chercher dans `pgvector` les chunks proches, notamment selon la similarité cosinus. | Rapide pour présélectionner des candidats. L’ordre reste approximatif : un chunk proche par le sens peut ne pas répondre précisément à la question. | **Utilisé.** PostgreSQL RLS limite la recherche aux documents auxquels l’utilisateur a accès. |
| **Re-ranking** (réordonnancement) | Après la présélection | Noter plus finement chaque paire question-passage avec un modèle de classement, puis réordonner les candidats. Un *cross-encoder* lit ensemble la question et chaque passage. | Peut améliorer la précision du classement, mais demande davantage de calcul et de temps. Il s’applique à une présélection, pas à tout le corpus. | **Non livré.** Aucun reranker n’est configuré dans la pile décrite. |

Les nombres parfois donnés en exemple — par exemple récupérer 30 candidats puis en garder 5 — illustrent le principe *Top-K*; ils ne décrivent pas le réglage RAMSES. La documentation ne fixe pas ici de nombre universel de candidats ou de passages à conserver.

## Recherche par similarité : ce que le score signifie

Un **bi-encoder** transforme séparément la question et chaque chunk en vecteurs. La recherche compare ensuite ces vecteurs. C’est adapté à une présélection rapide sur un index, mais le score mesure une proximité vectorielle et non une preuve que le passage répond à la question.

Un **cross-encoder**, utilisé par certains rerankers, reçoit la question et un chunk ensemble afin d’estimer leur pertinence l’un par rapport à l’autre. Il est plus coûteux; on l’emploie donc après la recherche initiale, sur un nombre limité de candidats. Le reranker `bge-reranker` est un exemple générique, pas un composant livré de RAMSES.

## Parcours actuel d’une question dans un vase

1. ApiRag reçoit la question et l’identifiant du vase.
2. La question courante est convertie en embedding; elle n’est pas réécrite.
3. La recherche PostgreSQL applique la RLS et retrouve des chunks autorisés selon la similarité.
4. ApiRag compose le prompt serveur avec les extraits retenus.
5. Ollama génère la réponse; RAMSES transmet le texte et les citations au navigateur.

La RLS est vérifiée à la recherche : ajouter un document à un vase ne donne pas accès à un document que le membre n’a pas le droit de lire. Pour comprendre la préparation des chunks et de leurs vecteurs, voir [Découpage et embeddings](./embedding.md). Les termes sont également réunis dans le [glossaire](./glossaire.md).

## Évaluer la qualité de recherche

Une bonne réponse dépend en partie des passages retrouvés. Pour évaluer une stratégie, il faut constituer un petit jeu de questions avec les passages attendus, puis comparer ce que la recherche remonte et la qualité de la réponse générée.

Deux mesures mentionnées dans le travail de recherche RAMSES sont :

- **Hit@5** : indique si au moins un résultat pertinent figure parmi les cinq premiers;
- **MRR** (*Mean Reciprocal Rank*) : tient compte de la position du premier résultat pertinent.

Les mesures de référence sont encore à réaliser selon la documentation technique. Elles ne constituent donc pas encore des résultats de performance du produit.

Voir aussi [Travail technique et recherche](./travail-technique.md), [Spécification technique](./specification.md) et le [glossaire](./glossaire.md).

