---
title: Context Nexus — Fil rouge
subtitle: Le framework en action avec team-search @ MarketPlace SA
version: v0.1
status: draft
authors:
  - Zenika
date: 2026-06-08
companion: context-nexus-v0.3.md
tags:
  - framework
  - exemple
  - fil-rouge
---

# Context Nexus — Fil rouge

> Ce document accompagne le framework Context Nexus. Il ne le remplace pas : il le traverse. Chaque épisode correspond à un moment réel de la vie d'une équipe et montre, concrètement, quels registres sont mobilisés, qui fait quoi, et comment les agents IA participent.

---

## La scène

**MarketPlace SA** est une plateforme de réservation en ligne : hôtels, expériences, transports. Son catalogue compte 80 000 établissements en Europe.

**L'organisation** dispose d'un Nexus Org qui porte les standards non-négociables : conformité PCI-DSS, accessibilité WCAG AA, SLA de performance baseline. La BU Digital Products ajoute un niveau intermédiaire avec ses standards UX et son design system. Trois niveaux d'héritage au total.

**team-search** est la two pizza team responsable du moteur de recherche et de la page de résultats. Elle réunit sept personnes : Sophie (PM), Marcus (Tech Lead), deux ingénieures backend, un ingénieur frontend, une designer UX et une ingénieure data/ML.

La team opère son propre Nexus Team, héritier des deux niveaux parents.

---

## Épisode 1 — L'ADR

### La situation

Depuis trois semaines, les ingénieures backend observent des pics de latence en production lors des mises à jour massives du catalogue. Quand un opérateur hôtelier met à jour simultanément plusieurs centaines de fiches, les écritures synchrones vers Elasticsearch saturent le thread pool. La P95 monte à 1,8 secondes pendant ces fenêtres.

Marcus lance un spike de deux jours. L'équipe évalue deux options : CQRS avec read model séparé, ou indexation event-driven via Kafka. CQRS est écarté : le coût de maintenance dépasse la capacité actuelle de la team, et deux incidents documentés sur un système similaire ont montré la fragilité du pattern en contexte de forte volumétrie catalogue.

La décision : passer à une indexation asynchrone event-driven pour tous les updates catalogue.

### Ce qui entre dans Knowledge

Marcus ouvre un Decision Context. Il documente la situation qui a rendu la décision nécessaire, les deux options évaluées, et les raisons précises du rejet de CQRS.

```markdown
---
register: knowledge
level: team
owner: tech-lead
status: active
consumption-mode: rag
last-validated: 2026-06-03
---

# Decision Context — Indexation catalogue event-driven

## Situation
Pics de latence P95 jusqu'à 1,8s lors des mises à jour massives catalogue.
Cause : écritures synchrones vers Elasticsearch depuis le service catalog-updater.
Fenêtres critiques : batches opérateurs entre 8h et 10h, et 18h et 20h.

## Options évaluées

### CQRS avec read model séparé
Avantage : séparation propre lecture/écriture, latence lecture stable.
Rejeté : maintenance du read model élevée pour une team de 7 personnes.
Référence incident : pattern similaire sur projet X (2024), deux incidents P1
sur divergence read/write model en forte charge.

## Décision retenue
Indexation asynchrone event-driven : les updates catalogue produisent des
événements Kafka consommés par un indexer dédié vers Elasticsearch.

## Conséquences observées
(à compléter après 30 jours en production)
```

### Ce qui entre dans Intent

Marcus crée la Decision Directive correspondante. Courte, directement applicable, sans narration.

```markdown
---
register: intent
level: team
owner: tech-lead
status: active
consumption-mode: system-prompt
last-validated: 2026-06-03
supersedes: null
exception-to: null
---

# Decision Directive — Event-driven indexation

Tout update du catalogue hôtels transite par un événement Kafka avant
toute écriture vers Elasticsearch. Aucune écriture synchrone catalogue
vers Elasticsearch n'est autorisée dans ce bounded context.

Critères d'acceptance : voir Contracts/search-indexation-sla.md
Contexte de décision : Knowledge/decision-contexts/event-driven-indexation.md
```

> **Ce qui s'est passé ici.** L'ADR classique aurait produit un seul document mêlant rationale et règle. La Decision Directive est ce que l'agent lit pour générer du code. La Decision Context est ce que Marcus consulte six mois plus tard quand un nouveau membre de la team demande pourquoi CQRS n'a pas été retenu. Deux consommateurs différents, deux artefacts distincts.

---

## Épisode 2 — Le sprint

### La situation

Sophie crée le ticket SEARCH-89 : réduire la latence P95 de la page de résultats à moins de 200ms pour le P95 des requêtes standard. L'équipe est au début du sprint. Un agent est assigné à l'implémentation du pipeline d'indexation.

### Le Context Assembler entre en jeu

Avant que l'agent commence, le Context Assembler constitue le task brief :

```yaml
task_brief:
  intent:
    spec: teams/team-search/intent/specs/SEARCH-89.md
    decision_directives:
      - teams/team-search/intent/directives/event-driven-indexation.md
  knowledge_context:
    rag_query: "catalog indexation elasticsearch bounded context"
  contracts_applicable:
    - org/contracts/performance.md
    - bu-digital/contracts/api-design.md
    - teams/team-search/contracts/search-indexation-sla.md
  skills_available:
    - org/skills/security-scan.mcp
    - org/skills/performance-test.mcp
    - teams/team-search/skills/search-indexer.mcp
```

L'agent reçoit ce brief. La Decision Directive lui fixe la règle de fond : pas d'écriture synchrone. Knowledge fournit le contexte domaine via RAG. Contracts définit les assertions à vérifier avant de soumettre. Les Skills lui donnent les outils pour le faire.

### Le quality gate échoue

L'agent génère le pipeline. Il invoque le skill `performance-test.mcp` avant de proposer le code. Résultat :

```
Performance test — SEARCH-89 pipeline
P50 : 87ms   ✓
P95 : 340ms  ✗  (seuil : 200ms)
P99 : 890ms  ✗

Bottleneck identifié : écriture synchrone par lot vers Elasticsearch
dans le consumer Kafka. Chaque message déclenche un appel ES individuel.
```

L'agent ne propose pas le code. Il remonte l'observation et propose une correction : passer à un bulk write avec fenêtre de 50ms et batch de 100 documents.

```
Proposition de correction :
- Remplacer les écritures unitaires par un BulkProcessor ES
- Fenêtre de flush : 50ms
- Taille de batch : 100 documents max

Résultat estimé sur le test de charge : P95 ≈ 145ms
```

Marcus valide. L'agent génère le code corrigé, relance le test, obtient P95 = 138ms. Le gate passe.

### Une mise à jour Contracts s'ensuit

Marcus constate que le seuil de 200ms dans Contracts était calibré pour des pipelines synchrones. Il ne tient pas compte de la latence de flush propre aux bulk writers asynchrones. Il met à jour le Contracts de la team :

```markdown
---
register: contracts
level: team
owner: tech-lead
status: active
consumption-mode: system-prompt
last-validated: 2026-06-05
---

# SLA — Indexation catalogue

P95 latence end-to-end (update catalogue → disponible en recherche) : ≤ 200ms
P95 latence flush bulk writer seul : ≤ 80ms

Note : le SLA de 200ms inclut le transit Kafka. Le bulk writer ne doit pas
dépasser 80ms pour laisser une marge de 120ms au transit.
```

> **Ce qui s'est passé ici.** L'agent n'a pas soumis de code défaillant. Il a vérifié avant de proposer, s'est corrigé seul, et a bloqué jusqu'à conformité. Le Contracts n'était pas parfait : un gate mal calibré a été identifié et corrigé. C'est la boucle en test (Ship) : l'observation remonte dans Contracts.

---

## Épisode 3 — L'incident

### La situation

Trois semaines après la mise en production, une alerte Datadog se déclenche un mardi matin à 8h47. Les résultats de recherche affichent des hôtels avec des disponibilités périmées. L'investigation initiale montre que le consumer Kafka est en backpressure : 12 000 messages en attente dans la partition. Un opérateur vient de mettre à jour 3 400 fiches simultanément.

### L'agent exécute le runbook

L'agent recherche dans le registre Operations par similarité sémantique. Le runbook le plus proche est `catalog-indexation-lag.md`. Il l'exécute.

```
Runbook exécuté : catalog-indexation-lag.md

Étape 1 — Diagnostic
  Consumer lag actuel : 12 847 messages
  Dernière écriture ES : 4m 32s

Étape 2 — Action corrective
  Scaling consumer group : 2 → 6 instances
  Résultat : lag en résorption, 8min estimées

Étape 3 — Vérification
  Lag résiduel après 8min : 0
  Résultats de recherche : à jour
  Durée totale de l'incident : 23 minutes
```

L'agent notifie Sophie et Marcus via Slack avec le résumé d'exécution.

### Le post-mortem alimente Knowledge et Operations

Marcus organise le post-mortem 48h plus tard. L'agent produit un draft structuré à partir des logs et de l'exécution du runbook. Marcus et Sophie l'enrichissent.

Deux artefacts sont créés ou mis à jour.

**Mise à jour du runbook dans Operations :**

```markdown
---
register: operations
level: team
owner: collectif-team
status: active
consumption-mode: skill
last-validated: 2026-06-10
---

# Runbook — Catalog indexation lag

## Déclencheur
Consumer lag > 5 000 messages OU staleness résultats > 2 minutes.

## Cause connue 1 : burst opérateur
Symptôme : lag croissant sur une partition unique, pas d'erreur ES.
Action : scaling consumer group × 3. Durée de résorption estimée : N/1500 min.

## Cause connue 2 : backpressure ES  ← NEW
Symptôme : lag croissant sur toutes les partitions + erreurs ES 429.
Action : pause consumer 2min, flush manuel BulkProcessor, reprise.
Voir : Knowledge/decision-contexts/es-backpressure-pattern.md
```

**Nouveau Decision Context dans Knowledge :**

```markdown
---
register: knowledge
level: team
owner: tech-lead
status: active
consumption-mode: rag
last-validated: 2026-06-10
---

# Decision Context — Pattern de fragilité : burst opérateur

## Observation (incident 2026-06-08)
Un burst de 3 400 updates simultanés a saturé une partition Kafka.
Le consumer n'était pas dimensionné pour ce volume ponctuel.

## Pattern identifié
Les opérateurs grands comptes (> 500 hôtels) génèrent des bursts
périodiques non prévisibles. Le pipeline doit absorber des pics × 20
par rapport au trafic nominal.

## Implications pour l'architecture
Envisager une file de priorité ou un rate limiter en amont du producer Kafka
pour les batches opérateurs. À évaluer en ADR dès que le pattern se répète.
```

> **Ce qui s'est passé ici.** L'incident a traversé deux registres. Operations a permis la résolution rapide via le runbook. La résolution a enrichi Knowledge d'un pattern de fragilité documenté. C'est la boucle en run (Sync) : l'observation remonte dans Knowledge et Operations. La section "conséquences observées" du Decision Context initial peut maintenant être complétée.

---

## Épisode 4 — Le signal produit

### La situation

Deux semaines après l'incident, l'ingénieure data/ML de la team livre une analyse sur les données d'usage des deux derniers mois. Les résultats sont clairs : les utilisateurs qui obtiennent des résultats avec une précision de pertinence supérieure à 0,75 convertissent 3,4 fois plus que ceux qui obtiennent des résultats rapides mais moins pertinents.

L'hypothèse initiale dans Intent posait que la vitesse était le premier levier de conversion. L'analyse la contredit.

### Intent est mis à jour

Sophie révise l'hypothèse produit dans Intent :

```markdown
---
register: intent
level: team
owner: product-manager
status: active
consumption-mode: context-injection
last-validated: 2026-06-15
supersedes: teams/team-search/intent/hypotheses/HYPO-001.md
---

# Hypothèse produit — Pertinence vs vitesse

## Hypothèse révisée
La pertinence des résultats est le premier levier de conversion,
devant la vitesse d'affichage.

## Donnée observée
Précision pertinence > 0,75 → taux de conversion × 3,4
Source : analyse data/ML, période 2026-04 à 2026-06, n = 180 000 sessions.

## Implication sur la roadmap
Prioriser l'amélioration de l'algorithme de ranking sur le sprint S+1.
Accepter une latence P95 plus haute pour les requêtes avec boosting complexe.
```

### La tension avec Contracts

Cette révision crée une tension directe avec le Contracts org de performance (`P95 < 200ms` pour toutes les requêtes). Les requêtes avec boosting multi-critères dépassent structurellement ce seuil : leur P95 observé est de 320ms.

La team ne peut pas simplement modifier le Contracts org. Elle doit déclarer une exception.

Marcus prépare le contract team avec `exception-to` :

```markdown
---
register: contracts
level: team
owner: tech-lead
status: draft
consumption-mode: system-prompt
exception-to: org/contracts/performance.md
exception-approved-by: null   ← en attente de validation BU
last-validated: 2026-06-15
---

# Exception SLA — Requêtes avec boosting complexe

## Périmètre
Requêtes de recherche avec boosting multi-critères activé (score de
complexité > 3).

## Exception déclarée
P95 pour les requêtes à boosting complexe : ≤ 400ms.
(Le Contracts org fixe 200ms pour toutes les requêtes sans distinction.)

## Justification
Analyse data/ML du 2026-06-14 : la précision de pertinence prime sur la
vitesse pour la conversion. Requérir 200ms sur les requêtes à boosting
complexe contraint l'algorithme de ranking et dégrade la pertinence.

## Nouveau contract de remplacement
Précision pertinence (P90 des sessions) : ≥ 0,75.
Ce contract entre en vigueur simultanément à l'exception.
```

Le Context Assembler détecte que `exception-approved-by` est `null`. Il bloque l'inclusion de ce contract dans le système prompt jusqu'à validation. Marcus le soumet au responsable qualité de la BU Digital Products pour approbation.

Trois jours plus tard, le responsable BU valide. Le champ `exception-approved-by` est renseigné, le statut passe à `active`. Le Context Assembler inclut désormais l'exception dans le contexte des agents de la team-search.

> **Ce qui s'est passé ici.** Une observation de discovery (Shape) a modifié une hypothèse produit dans Intent. Cette modification a créé une tension avec un Contracts parent. L'enforcement a joué son rôle : pas de bypass silencieux, une exception documentée et approuvée. L'org garde la visibilité. La team garde l'autonomie dans le périmètre de ce qui est explicitement négocié.

---

## Ce que les quatre épisodes traversent

| Mécanisme | Épisode |
|---|---|
| ADR splitté en Decision Context + Decision Directive | 1 |
| Knowledge alimenté par la mémoire des décisions | 1 |
| Context Assembler assemblant le task brief | 2 |
| Quality gate Contracts déclenché par l'agent | 2 |
| Auto-correction avant soumission | 2 |
| Boucle Ship → mise à jour Contracts | 2 |
| Runbook Operations exécuté par l'agent | 3 |
| Boucle Sync → enrichissement Knowledge + Operations | 3 |
| Hypothèse produit révisée dans Intent (Shape) | 4 |
| Mécanisme d'enforcement : extension vs exception | 4 |
| Validation cross-niveaux (team → BU) | 4 |
| Context Assembler bloquant un contract non approuvé | 4 |

---

> *Le fil rouge ne montre pas un cas idéal. Il montre un cas réel : une équipe qui décide, se trompe sur un seuil, subit un incident, révise une hypothèse. Le Context Nexus n'empêche pas ces situations. Il fait en sorte que chaque événement enrichisse le système plutôt que de se perdre.*
