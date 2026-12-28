---
sidebar_position: 10
---

# Gouvernance

RAMSES RAG est un produit **multi-tenant installé chez le client** (ou en SaaS NaNo-IA).
Cette page suit la doc client : d’abord la **sécurité applicative** (compte, cookie,
isolation), ensuite la **gouvernance RBAC** (rôles).

Cette page ne remplace pas un avis juridique. Elle décrit **ce que le code fait**.

## 1. Sécurité applicative

Un membre entre dans son tenant, prouve son identité, reçoit un cookie de session, puis
n’ouvre que les documents autorisés. Le rôle vient après. Sans compte valide, le rôle
ne s’applique pas.

### Parcours d’accès

1. **Invitation** — courriel, ou fiche imprimée.
2. **Activation** — la personne choisit son mot de passe, au moins 12 caractères.
3. **Connexion** — code tenant, identifiant, mot de passe. En OIDC, l’IdP du client.
4. **Session** — cookie `HttpOnly` et `Secure`. CSRF sur les mutations.
5. **Application** — les droits du profil s’appliquent.

Trois clés d’accès : le **tenant**, le **mot de passe**, le **cookie de session**.
Le code tenant (`login_code`) est public. Ce n’est pas un secret.

Trois scénarios d’identité :

1. **PME locale** — pas d’IdP, éventuellement pas d’email d’entreprise. `login_code`
   + `login_name` + mot de passe choisi par l’utilisateur. Pas d’adresse fictive
   `nom@domaine-inventé`. Fiche d’activation imprimable.
2. **Entreprise locale, plusieurs sièges** — invitations email ou fiches, au moins un
   département métier.
3. **Federated** — OIDC, domaines email. Pas de mot de passe local pour ces comptes.
   L’offre commerciale Professionnel prévoit l’OIDC. Le claim `features` n’est pas
   encore appliqué aux modules.

Secrets d’activation et de récupération : CSPRNG, stockés en HMAC-SHA-256 versionné
(`IdentityTokens__Pepper`), expiration, consommation atomique. Jamais un secret en clair
en base.

Le cookie Operator est distinct. Un Operator n’entre pas dans le tenant comme un membre
(`/auth/me` → 401). DataProtection est persisté (GCS en Cloud Run, volume en Compose)
pour que le recyclage d’instance n’invalide pas tous les cookies.

L’Admin règle l’inactivité et la reconnexion. Une désactivation coupe la session dès
la requête suivante.

**Deux jetons, deux usages.** La licence est un JWT **RS256** (sièges, échéance, plan).
La session du membre est un cookie. Le navigateur ne reçoit pas le JWT de licence
comme preuve de connexion.

### Isolation du tenant

Chaque organisation a ses comptes, ses documents, ses vases, sa licence et sa
bibliothèque. Les documents d’une organisation restent invisibles pour l’autre.
Le chat grand public n’entre pas dans la bibliothèque Enterprise.

L’isolation est portée par PostgreSQL (Row Level Security), à chaque lecture.
L’écran de connexion ne suffit pas. L’API ne filtre pas après coup : la base refuse
la ligne.

### Contrôle à chaque question

```text
Question (chat ou vase) → Sources (sélection autorisée) → Filtre RLS
  (tenant, rôle, visibilité) → Passages autorisés seulement → Réponse
```

Les droits sont revérifiés à la sélection des sources et à chaque question, ainsi
qu’à chaque génération Studio.

| Visibilité | `owner_user_id` | `department_id` | Qui lit |
|---|---|---|---|
| Personnel | renseigné | — | Le déposant, et l’Admin du tenant |
| Département | — | renseigné | Membres du département + Admin |
| Organisation | NULL | NULL | Vue Admin. Un Membre **ne liste pas** ces documents. |

Un vase n’est **pas** un droit d’accès. Un vase n’ouvre aucun droit nouveau.
Le Support ne voit pas les documents personnels. Un tour `system` envoyé par le
navigateur est rejeté (400). Le prompt système est serveur.

Connecteur lecteur réseau : l’Admin choisit un **libellé** de racine, jamais le
chemin UNC. Le scan tourne côté serveur.

Politiques de sécurité du tenant : texte publié aux utilisateurs. **Accusé obligatoire
des politiques bloquantes** et historique immuable des versions : pas encore livrés.

## 2. Gouvernance RBAC

Cinq profils. Trois dans l’organisation, deux chez NaNo-IA. L’Admin gère les droits.
Le fonds personnel d’un membre n’est pas lu par un autre membre. L’Admin du tenant
voit ce fonds, pour l’organisation.

### Profils

| Profil | Où | Siège | Droits |
|---|---|---:|---|
| **Propriétaire** | Organisation | Oui | Premier Admin. Nomme les Admins. Console complète. |
| **Admin délégué** | Organisation | Oui | Membres, départements. Pas le propriétaire, pas un autre Admin. |
| **Membre** | Organisation | Oui | Ses documents, son département, ses vases. |
| **Operator** | NaNo-IA, hors siège | Non | Installation. Crée le Support. Jamais membre du tenant. |
| **Support** | NaNo-IA, hors siège | Non | Config temporaire. Pas les documents privés. |

Le département **Service TI** existe au départ. La console Admin refuse un Membre.
Chez le client ou en hébergement, l’isolation de tenant reste la même.

L’Admin du tenant n’utilise pas `/operator`. L’Operator n’utilise pas `/parametres`.
Le propriétaire administre. NaNo-IA installe et assiste, sans lire les dossiers privés.

### Qui configure

| Réglage | Qui | Où |
|---|---|---|
| Créer le tenant, émettre la licence, ouvrir un Support | Operator | `/operator` |
| Découpage, formats, voix, racines réseau, hôtes SQL | Support temporaire | `/plateforme` |
| Comptes, départements, sessions, politiques, bases, connexions OAuth, Programmé | Admin du tenant | `/parametres` |
| Plugins installés | Admin | `/plugins` |
| Relier Gmail, Agenda ou Drive | Le membre, pour son compte | `/plugins` |
| Mémoire, instructions, compétences personnelles | Le membre | `/memoire`, `/competences` |
| Fenêtre de contexte et troncature | Operator | Console Operator, Installation |

Le Support ne configure pas les comptes du tenant. L’Admin ne voit pas le chemin UNC ni
l’hôte SQL. Le détail par fonction est sur [Fonctionnalités et valeur](./pour-le-dirigeant.md#qui-configure).

### Licence et sièges

- JWT **RS256**. Clé privée chez l’éditeur. Vérification par `Jwt:PublicKeyPem` sur l’instance.
- Claims contrôlées : `tenantId`, `tier`, `seatsMax`, `validUntil`.
- Palier `Individuel` : un siège. Palier `Entreprise` : `seatsMax` signé.
- Invitations et codes en attente **comptent** dans le plafond.
- Claim `features` : **lu puis oublié**. Les modules Calebasse / Studio ne sont pas encore
  filtrés par le plan commercial (Essentiel vs Professionnel).
- Aucune licence de démonstration automatique. `demo-admin` / `demo-membre` : comptes de
  labo, sans mot de passe seedé.

Facturation : **plan + sièges**. Aucun compteur de jetons ni de questions. Les limites GPU
sont des garde-fous d’infrastructure, pas une facture.

### Intervention Support

1. L’Operator crée un compte Support nominatif, motif obligatoire, durée 1–72 h (défaut 8 h).
2. L’Admin du client voit une **bannière de transparence** (accès ouvert, pas les documents
   lus).
3. Le Support règle chunking et formats, teste l’inférence en OnPremise, ne chat pas sur le
   corpus privé.
4. Expiration ou révocation : session coupée.

Les documents du client **restent sur son infrastructure** (ou le projet NaNo-IA dédié en
SaaS). Le jeu de questions QA et la fiche de chunking ne recopient pas d’extraits
personnels (Loi 25 / RGPD : rester factuel, ne pas inventer une certification).

### Exploitation et capacité

L’Operator lit les journaux. Le client peut recevoir les métriques dans son cloud.
Le GPU reste protégé. Pas de facture au jeton.

| Canal | Qui | Détail |
|---|---|---|
| Journaux JSON | Operator | Route, statut, modèle. Dozzle (`/logs/`) si le profil Compose `logs` est allumé. Admin et Membre n’ouvrent pas Dozzle. |
| OpenTelemetry | Collecteur du client | Seulement si `OTEL_EXPORTER_OTLP_ENDPOINT` est défini. Rien ne part sans cet endpoint. Grafana ou Power BI restent chez le client. |
| Capacité | Produit | 5 appels modèle / minute / utilisateur (429). Texte trop long tronqué avant le modèle. |

L’historique de discussion vit dans le navigateur. Les sources, les notes et les
livrables vivent côté serveur.

### Ce qui sort de l’instance

| Canal | Contrôle |
|---|---|
| Réponse de chat | Stream vers le navigateur authentifié. Pas d’URL publique. |
| Export DOCX/PPTX/PDF | `GET /exports/{id}` + cookie. Fichier lié au compte (et au vase si chat de vase). |
| Aperçu LibreOffice | Réseau Compose interne, profil `preview`. Pas d’Office Online, pas d’egress. |
| Inférence | Questions et extraits vers Ollama. En hybride (moteur dans le SaaS, documents chez le client), le dire **avant** de retenir le scénario. |
| Logs | Types d’erreur, durées, formats. **Pas** le corps des documents ni les prompts complets dans les preuves QA. |

### Audit

Les mutations Admin (invitation, désactivation, délégation, politiques) sont auditées
**sans** mot de passe, code d’activation ni contenu documentaire.

Désactiver un membre coupe les sessions et libère le siège. Pas de suppression physique
ordinaire des documents (traçabilité).

### Restes

| Sujet | État |
|---|---|
| Accusé de lecture des politiques bloquantes | Non livré |
| Historique immuable des versions de politique | Non livré |
| Application du claim `features` | Non livré |
| Cache sémantique (partage GPU entre employés) | V2 |
| Recherche Web dans un vase | Hors v1 (donnée externe dans un corpus privé) |
