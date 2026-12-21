---
title: Context Nexus
subtitle: Shared intents as single source of truth
version: v0.3
status: draft
authors:
  - Zenika
date: 2026-06-08
tags:
  - framework
  - strike-team
  - ai-augmented-development
  - documentation
changelog:
  - v0.3: Correction lecture linéaire (invariante reformulée sans forward reference), modèle d'héritage N niveaux (Org → Intermédiaire → Team), mécanisme d'enforcement des Contracts par métadonnées et Context Assembler
  - v0.2: Refonte des registres (ADR splitté, Quality → Contracts élargi), ajout du modèle de consommation IA, du packaging à l'échelle et de la gouvernance
  - v0.1: Version initiale
---

# Context Nexus

> **Shared intents as single source of truth**
> Le cœur systémique que toute l'équipe alimente par l'intention, et que l'IA enrichit par l'observation.

---

## Introduction

L'ère de la digitalisation est derrière nous. Les entreprises sont aujourd'hui assises sur une montagne de données et de connaissance accumulée : décisions prises, règles métier codifiées, intentions de demain. Une montagne largement inexploitée et peu structurée.

Dans un contexte où des agents IA participent activement à la construction et à l'exploitation des systèmes, la documentation change de nature fondamentalement. Elle n'est plus un *output* du travail — quelque chose qu'on produit après avoir codé. Elle devient un *input* : le matériau brut que les agents consomment pour produire, et la mémoire active que les humains enrichissent à chaque itération.

Le Context Nexus est la réponse à ce changement. Ce n'est pas un outil ni un format : c'est un système de connaissance opérationnelle, structuré et vivant, co-construit par des acteurs humains et des agents IA. Sa qualité détermine la qualité de tout ce qui en sort.

Il est conçu pour opérer à l'échelle d'une **two pizza team** — une équipe pluridisciplinaire autonome réunissant produit, UX, engineering et data — et se compose à l'échelle d'une organisation via une logique d'héritage.

---

## Définition

Le Context Nexus réunit en un seul système de connaissance tout ce que l'équipe sait, veut, exige et fait — structuré pour être consommable par des agents IA autant que lisible par des humains.

Il se distingue d'une documentation classique sur deux points. D'abord, il est orienté vers le futur autant que vers le passé : il capture l'intention (ce qu'on veut construire) autant que la mémoire (ce qui a été décidé). Ensuite, il n'est pas figé : il se cultive et s'affine à chaque itération, nourri par les contributions humaines et les observations des agents en run, en test et en discovery.

**Deux types d'acteurs, deux modes d'interaction :**

| Acteur | Mode |
|---|---|
| **Humains** | Conceptualisent et alimentent par l'intention — specs, décisions d'architecture, contrats de qualité, procédures. |
| **Agents IA** | Exploitent et enrichissent par l'observation — consomment le contexte pour produire, remontent leurs observations pour affiner les registres. |

**Une invariante fondamentale :** la définition de ce qu'on veut construire et de ce qu'on exige reste toujours une responsabilité humaine. Les agents peuvent proposer, observer, signaler — jamais formuler l'intention ni fixer les exigences. Pas par méfiance, mais parce que c'est précisément là que réside la valeur humaine dans le système.

---

## Les quatre registres

Le Context Nexus s'organise en quatre registres. Chacun correspond à une nature de connaissance distincte, avec des modes d'interaction spécifiques selon le type d'acteur.

---

### Ce qu'on sait — *Knowledge*

**Contenu**
Domain knowledge · Glossaire métier · Architecture map · Conventions & patterns · Anti-patterns · Contraintes réglementaires · **Decision Contexts** · Conséquences observées des décisions passées

> **Decision Context** — artefact issu du découpage de l'ADR classique. Il capture la situation qui a motivé une décision architecturale, les alternatives considérées et la justification de leur rejet, et les conséquences observées post-implémentation. C'est de la mémoire, pas une directive.

**Humain** — Se réfère pour comprendre le contexte, juger de la pertinence d'une décision, onboarder rapidement, éviter de répéter les erreurs passées.

**Agent IA** — S'ancre dans le domaine pour ne pas halluciner, produit du code cohérent avec l'existant et respectueux des conventions sans qu'on les lui rappelle.

*Asymétrie : jugement vs cohérence.*

---

### Ce qu'on veut — *Intent*

**Contenu**
Specs & user stories · Critères d'acceptance · Maquettes · **Decision Directives** · OKRs & roadmap · Personas · Hypothèses produit

> **Decision Directive** — artefact issu du découpage de l'ADR classique. Il capture la règle d'exécution issue d'une décision architecturale, formulée comme une contrainte positive et directement applicable. C'est une instruction, pas une explication. Elle référence son Decision Context dans Knowledge.
>
> *Exemple : "Tout service de ce bounded context doit exposer un event stream. Critères d'acceptance : voir Contracts/PAY-stream-contract."*

**Humain** — Formule l'intention, aligne l'équipe sur ce qu'on construit, priorise, décide les arbitrages. *Ce registre est couvert par l'invariante fondamentale : son contenu est toujours défini par des humains.*

**Agent IA** — Consomme comme instruction directe pour générer du code, des tests, des composants, des migrations. La précision de ce registre détermine directement la qualité de l'output.

*Asymétrie : formulation vs exécution.*

---

### Ce qu'on exige — *Contracts*

**Contenu**

Chaque entrée du registre Contracts est une assertion vérifiable, associée à un seuil, qui peut être évaluée sans jugement humain. C'est ce critère — la vérifiabilité automatisable — qui définit ce qui appartient à Contracts plutôt qu'à Intent ou Knowledge.

Les contracts couvrent quatre domaines dans une two pizza team :

**Engineering**
Quality gates · Mutation scoring rules · Code coverage thresholds · Definition of Done · Security policies · Performance SLAs · Règles de review & merge

**Product**
Critères d'acceptance liés aux specs · Seuils de métriques produit (conversion, rétention, activation) · Seuils de significativité A/B · Règles de feature flag (conditions de rollout et de rollback)

**UX / Design**
Conformité design system (tokens, composants, patterns) · Standards d'accessibilité (niveau WCAG cible) · Core Web Vitals thresholds · Critères de validation utilisateur (NPS/CSAT seuils, taux de complétion task)

**Data**
Complétude (taux de données manquantes acceptables) · Fraîcheur (SLA de latence des pipelines) · Exactitude (règles de validation schéma) · Traçabilité (exigences de data lineage)

**Humain** — Définit les contrats par domaine, fait évoluer les seuils selon la maturité du produit, arbitre les exceptions. *Ce registre est couvert par l'invariante fondamentale : son contenu est toujours défini par des humains.*

**Agent IA** — Valide son propre output avant de proposer un merge, s'auto-corrige quand un contrat n'est pas atteint, exécute les outils de vérification.

*Asymétrie : définition vs conformité.*

---

### Ce qu'on fait — *Operations*

**Contenu**
Runbooks · Playbooks d'incident · How-to guides · Procédures de déploiement · Protocoles de rollback · Recettes d'observabilité · Escalade & alerting

**Humain** — Se guide en situation de crise, capitalise sur les incidents résolus, onboarde sur les opérations courantes.

**Agent IA** — Automatise les actions répétables, exécute des playbooks de manière autonome, génère des runbooks depuis les autres registres, propose des mises à jour après chaque incident.

*Asymétrie : guidance vs automatisation.*

---

## Propriétés systémiques

### Boucles entre registres

Les quatre registres ne sont pas indépendants — ils se nourrissent mutuellement selon une logique circulaire :

- **Knowledge → Intent** — La connaissance du domaine (conventions, Decision Contexts) contraint et précise les intentions avant même qu'un agent commence à produire.
- **Intent → Contracts** — Les specs et hypothèses produit déterminent le contrat de qualité : les critères d'acceptance deviennent des assertions vérifiables, les SLAs se précisent à mesure que les intentions s'affinent.
- **Contracts → Operations** — Les contrats produisent des runbooks, des playbooks d'incident et des protocoles qui opérationnalisent les exigences.
- **Operations → Knowledge** — Chaque incident résolu, chaque procédure exécutée devient de la connaissance collective capitalisée dans le registre Knowledge (nouveau Decision Context, pattern de fragilité documenté).

### Boucles de feedback IA

Au-delà des boucles entre registres, les agents IA enrichissent le Context Nexus en continu par leurs observations — en test, en run et en discovery :

- **En test (Ship)** — L'agent observe les résultats du mutation scoring. Un score insuffisant remonte dans *Contracts* (gates mal calibrées) et dans *Knowledge* (nouveau pattern de fragilité à documenter).
- **En run (Sync)** — L'agent observe les métriques de production : latence, anomalies, patterns d'usage. Ces observations alimentent *Knowledge* (comportement documenté du SI), *Operations* (runbook mis à jour) et *Contracts* (SLA ajusté si la réalité diverge).
- **En discovery (Shape)** — L'agent analyse les feedbacks utilisateurs et les données d'usage. Ces signaux alimentent *Intent* : les specs et hypothèses produit se mettent à jour en fonction de ce que la réalité apprend à l'équipe.

---

## Modèle de consommation IA

### Les quatre modes

Un agent IA peut consommer la connaissance de quatre façons fondamentalement différentes, chacune avec des implications structurelles distinctes sur la forme des artefacts.

**System Prompt / Rules** — injecté à l'initialisation de l'agent. Toujours actif, toujours vrai. Faible volume, haute densité, zéro ambiguïté. Ce que l'agent doit savoir avant de commencer à travailler.

**RAG** — récupéré à la demande par similarité sémantique. Le bon mode pour les grandes bases de connaissance où seule une fraction est pertinente à chaque tâche. Exige un chunking soigné et des métadonnées riches.

**Context Injection** — assemblé et passé explicitement pour une tâche spécifique. Ni trop tôt (system prompt), ni à la demande (RAG) — c'est le contexte de mission : la spec en cours, les Decision Directives applicables à ce ticket.

**Skills / Tools (MCP)** — des procédures appelables. L'agent ne *lit* pas un runbook — il *l'exécute*. Le quality gate n'est pas seulement une règle connue, c'est une fonction qui retourne pass/fail.

### Mapping registre × mode

| Registre | System Prompt | RAG | Context Injection | Skills / Tools |
|---|---|---|---|---|
| **Knowledge** | Conventions universelles, anti-patterns absolus | Domain knowledge, architecture, Decision Contexts | — | — |
| **Intent** | Decision Directives universelles (applicables à tous les tickets) | — | Spec en cours, user stories, Decision Directives task-specific | — |
| **Contracts** | L'ensemble des assertions vérifiables (toujours applicables) | — | — | Outils de vérification : run tests, check accessibilité, valider schéma |
| **Operations** | — | Recherche incident multi-runbooks | — | Runbooks et playbooks exécutables |

### Implications structurelles

Ce mapping contraint la façon dont chaque registre doit être rédigé :

- **System Prompt** — court, absolu, universel. Jamais de nuance. Les anti-patterns y sont des interdits, les conventions des règles sans exception.
- **RAG** — chunké par concept atomique, auto-suffisant (compréhensible sans contexte environnant), riche en termes du domaine. Un chunk mal découpé retourne du bruit.
- **Context Injection** — limité à un livrable unique, structuré en critères d'acceptance rattachés à Contracts, sans narration superflue. Un agent ne lit pas une spec, il la parse.
- **Skills / Tools** — procéduralisés, avec des contrats d'interface clairs (input/output), idempotents autant que possible.

### Le Context Assembler

L'orchestration de ces modes de consommation requiert une couche légère — un *Context Assembler* — dont le rôle est d'assembler le contexte de chaque agent pour chaque tâche :

```yaml
task_brief:
  intent:
    spec: teams/team-payments/intent/specs/PAY-142.md
    decision_directives:
      - org/intent/directives/event-sourcing.md
      - teams/team-payments/intent/directives/idempotency.md
  knowledge_context:
    rag_query: "payment retry logic bounded context"
  contracts_applicable:
    - org/contracts.md
    - teams/team-payments/contracts.md
  skills_available:
    - org/skills/security-scan.mcp
    - teams/team-payments/skills/payment-processor.mcp
```

Le Context Assembler n'est pas un agent métier. C'est l'infrastructure du Context Nexus lui-même — la pièce qui transforme un système documentaire en architecture de contexte.

---

## Packaging à l'échelle

### N niveaux, une logique d'héritage

Une two pizza team n'opère jamais directement sous une organisation. Elle s'inscrit dans une BU, un programme, un contexte produit particulier. Le Context Nexus reflète cette réalité avec un modèle d'héritage à N niveaux configurables.

**La structure par défaut à trois niveaux :**

```
Nexus Org (racine)
  └── Nexus Intermédiaire  (BU / Tribe / Programme / Value Stream)
        └── Nexus Team  (two pizza team)
```

Chaque niveau hérite de son parent et peut l'étendre. Il ne peut jamais le remplacer. Le nombre de niveaux intermédiaires est libre — une organisation plate peut n'en avoir aucun, un grand compte peut en avoir deux ou trois — mais la sémantique d'héritage reste identique à chaque nœud.

**Nexus Org (racine)** — les non-négociables de l'organisation. Conventions universelles, standards de sécurité, skills d'infrastructure partagés. Tous les nœuds descendants héritent de cette couche.

**Nexus Intermédiaire** — les conventions d'un périmètre métier ou technique partagé entre plusieurs teams. Une BU digital partage des standards d'expérience. Un programme partage des contraintes d'intégration. Ce niveau est optionnel mais recommandé dès que deux teams ou plus partagent un contexte commun.

**Nexus Team** — le domaine de la two pizza team. Knowledge métier, specs en cours, contracts spécifiques, runbooks propres. C'est le nœud feuille du système, là où Intent vit exclusivement.

**La règle d'héritage est stricte à chaque nœud :** un niveau descend de son parent, jamais l'inverse. Une team ne peut pas remplacer un contract intermédiaire ou org — elle peut seulement l'étendre ou, sous conditions explicites, y déclarer une exception.

### Mécanisme d'enforcement

Dire qu'un contract parent ne peut pas être remplacé est une règle. L'enforcement est ce qui la rend réelle. Il opère à deux niveaux.

**Structurel — via les métadonnées**

Chaque contract porte un champ `exception-to` optionnel. Un contract sans ce champ est une extension pure : il ajoute des assertions que le parent ne couvre pas. C'est toujours autorisé. Un contract avec `exception-to` est une exception déclarée à un contract parent spécifique. Il exige en plus un champ `exception-approved-by` renseigné par l'owner du niveau parent.

```yaml
---
register: contracts
level: team
parent-chain: org/contracts/security.md → bu-digital/contracts/security-ext.md
exception-to: null                        # extension pure, toujours autorisée
exception-approved-by: null
---
```

```yaml
---
register: contracts
level: team
parent-chain: org/contracts/security.md → bu-digital/contracts/security-ext.md
exception-to: org/contracts/security.md  # exception déclarée
exception-approved-by: security-guild    # validée par l'owner org
---
```

**Technique — via le Context Assembler**

Lors de l'assemblage du contexte, le Context Assembler traverse la chaîne d'héritage de la racine vers la feuille. Il applique trois règles :

- Un contract sans `exception-to` qui entre en contradiction directe avec une assertion parent → **conflit non autorisé**, bloqué et signalé à l'owner.
- Un contract avec `exception-to` mais sans `exception-approved-by` → **exception en attente de validation**, exclu du contexte assemblé jusqu'à approbation.
- Un contract avec `exception-to` et `exception-approved-by` valide → **exception autorisée**, incluse avec priorité sur l'assertion parent.

Le bypass silencieux devient structurellement impossible : soit c'est une extension (toujours autorisée), soit c'est une exception documentée et approuvée, soit c'est un conflit bloqué.

### La forme concrète

À sa forme la plus simple, le Context Nexus est un ensemble de fichiers versionnés dans Git, organisé selon la hiérarchie de l'organisation :

```
context-nexus/
  org/                              ← racine : non-négociables org
    knowledge/
      conventions.md
      architecture-map.md
      anti-patterns.md
      decision-contexts/
    intent/
      directives/                   ← Decision Directives universelles
    contracts/
      security.md
      accessibility.md
      performance-baseline.md
    operations/
      shared-runbooks/
    skills/
      deploy.mcp
      security-scan.mcp
      accessibility-check.mcp

  intermediate/                     ← optionnel : BU, Tribe, Programme...
    bu-digital/
      knowledge/
        domain-conventions.md
        decision-contexts/
      contracts/
        ux-standards.md             ← étend org/contracts/
        api-design.md
      operations/
        shared-runbooks/
      skills/
        ux-audit.mcp

  teams/                            ← nœuds feuilles : two pizza teams
    bu-digital/
      team-payments/
        knowledge/
          domain-glossary.md
          decision-contexts/
        intent/
          specs/
          directives/
        contracts/
          quality-gates.md          ← étend bu-digital/contracts/
          data-contracts.md
        operations/
          runbooks/
        skills/
          payment-processor.mcp
```

Intent n'existe qu'au niveau Team — c'est le seul registre sans présence dans les niveaux parents, parce que l'intention est toujours locale à une équipe.

### Progression de maturité

Le Context Nexus n'impose pas une mise en place complète dès le premier jour. Il suit une progression naturelle :

**Jour 1 — Markdown dans le repo**
Quelques fichiers `rules.md` et `contracts.md`. Pas de RAG, pas de MCP. Le contexte est passé manuellement dans les prompts. C'est suffisant pour structurer les premières intentions et conventions.

**Jour 30 — RAG opérationnel**
La knowledge est indexée. Les agents récupèrent les Decision Contexts automatiquement. Les specs dans Intent sont structurées en task briefs. Le Context Assembler est une fonction simple.

**Jour 90 — Skills MCP**
Les runbooks répétables sont encapsulés en MCP tools. Les quality gates sont exécutables (pas seulement connus). Le registre org des skills est alimenté.

**Jour 180 — Orchestration multi-agents**
Le Context Assembler est lui-même un agent. Les agent cards (au sens du protocole A2A) permettent la découverte dynamique des skills. Les boucles de feedback IA (en test, en run, en discovery) alimentent les registres automatiquement.

---

## Gouvernance

### Principe fondateur

Toute base de connaissance meurt de la même façon : les contributions deviennent volontaires, les owners changent de poste, le contenu dérive silencieusement. La gouvernance du Context Nexus est conçue pour que la mise à jour soit le chemin de moindre résistance, pas une discipline supplémentaire.

Elle repose sur trois mécanismes : une responsabilité claire par rôle, des artefacts qui vieillissent visiblement, et des déclencheurs de contribution intégrés dans les événements naturels du SDLC.

### Modèle d'ownership

La responsabilité est attachée à un rôle, pas à une personne. Quand le rôle change de main, elle suit.

**Niveau Org**

| Registre | Owner |
|---|---|
| Knowledge | Architecture / Platform team |
| Intent | — *(l'intention est toujours team-scoped)* |
| Contracts | Security + Quality guild |
| Operations | Platform Engineering |

**Niveau Intermédiaire** *(BU / Tribe / Programme)*

| Registre | Owner |
|---|---|
| Knowledge | Architecte de domaine ou Tech Lead de la BU |
| Intent | — *(l'intention est toujours team-scoped)* |
| Contracts | Responsable qualité BU + domaine concerné |
| Operations | Lead ingénierie du périmètre |

**Niveau Team** *(two pizza team)*

| Registre | Owner |
|---|---|
| Knowledge | Tech Lead |
| Intent | Product Manager |
| Contracts | Tech Lead + domaine concerné (UX Lead pour les standards expérience, Data Lead pour les contracts data) |
| Operations | Collectif team |

### Cycle de vie des artefacts

Chaque artefact porte un bloc de métadonnées minimal :

```yaml
---
register: knowledge | intent | contracts | operations
level: org | intermediate | team
parent-chain: org/contracts/security.md → bu-digital/contracts/security-ext.md
owner: tech-lead | product-manager | ux-lead | platform-team
status: draft | active | stale | deprecated | superseded
exception-to: null | chemin/vers/le/contract/parent.md
exception-approved-by: null | role-owner-niveau-parent
last-validated: 2026-05-20
consumption-mode: rag | system-prompt | context-injection | skill
---
```

Les transitions de statut sont explicites :

```
draft → active      : validé par l'owner
active → stale      : déclenché automatiquement après N jours sans validation
stale → active      : revalidé par l'owner
stale → deprecated  : décision explicite de l'owner
active → superseded : remplacé par un artefact plus récent, lien maintenu
```

Un artefact au statut `stale` est signalé mais pas supprimé. Au-delà d'un seuil configurable, il est exclu du system prompt et du RAG jusqu'à revalidation. Les agents qui le consomment savent qu'il n'a pas été revalidé récemment.

### Déclencheurs de contribution

La contribution n'est pas volontaire — elle est intégrée dans les événements naturels du SDLC :

| Événement SDLC | Registre impacté | Action déclenchée |
|---|---|---|
| ADR accepté | Knowledge + Intent | Split obligatoire : Decision Context → Knowledge, Decision Directive → Intent |
| Ticket créé | Intent | Vérification que la spec est structurée et rattachée à Contracts |
| PR/MR mergé | Knowledge | Review des Decision Directives affectées par le changement |
| Quality gate failed | Contracts | Notification à l'owner : gate mal calibré ou régression ? |
| Incident résolu | Operations + Knowledge | Post-mortem → runbook mis à jour, pattern de fragilité → Knowledge |
| Sprint review | Intent | Nettoyage des specs résolues, mise à jour du statut |
| Architecture review | Knowledge | Validation des Decision Contexts existants, création si nouveau périmètre |

### Résolution de conflits

**Extension vs exception vs override**

Trois situations possibles quand un contract de niveau inférieur touche au même périmètre qu'un contract parent :

- **Extension** — le contract ajoute des assertions sur un périmètre non couvert par le parent. Toujours autorisée, pas de validation requise.
- **Exception** — le contract dévie explicitement d'une assertion parente, avec `exception-to` renseigné et `exception-approved-by` validé par l'owner du niveau parent. Autorisée sous approbation.
- **Override non déclaré** — le contract contredit une assertion parente sans champ `exception-to`. Détecté par le Context Assembler, bloqué et signalé. Le mécanisme d'enforcement complet est décrit dans la section *Packaging à l'échelle*.

**Conflits dans Knowledge** — le plus récent l'emporte, avec supersession explicite. Un artefact plus récent doit référencer l'artefact qu'il remplace (`supersedes: /knowledge/decisions/ADR-012-context`).

**Incohérences détectées par les agents** — un agent qui observe une incohérence entre un artefact Knowledge et le comportement réel du système remonte une *observation*. Il ne modifie pas. L'observation est une proposition de mise à jour, validée par l'owner humain.

### Délégation progressive aux agents

| Phase | Knowledge | Intent | Contracts | Operations |
|---|---|---|---|---|
| Jour 1–30 | Humain | Humain | Humain | Humain |
| Jour 30–90 | Agent propose, humain valide | Humain | Humain | Agent propose, humain valide |
| Jour 90–180 | Agent maintient (supervisé) | Humain | Humain | Agent maintient (supervisé) |
| Au-delà | Agent maintient + surveille la dérive | Humain | Humain | Agent maintient + surveille la dérive |

Intent et Contracts restent entièrement humains à toutes les phases.

---

## Synthèse

| Registre | Contenu clé | Humain | Agent IA | Mode de consommation |
|---|---|---|---|---|
| **Knowledge** — Ce qu'on sait | Domain knowledge, architecture, conventions, Decision Contexts | Jugement | Cohérence | RAG + System Prompt |
| **Intent** — Ce qu'on veut | Specs, Decision Directives, roadmap, hypothèses produit | Formulation | Exécution | Context Injection + System Prompt |
| **Contracts** — Ce qu'on exige | Assertions vérifiables : engineering, product, UX, data | Définition | Conformité | System Prompt + Skills |
| **Operations** — Ce qu'on fait | Runbooks, playbooks, how-to guides | Guidance | Automatisation | Skills + RAG |

---

> *Le Context Nexus ne s'archive pas — il se cultive.*
> *Chaque itération l'enrichit. Chaque agent qui le consomme contribue à l'affiner.*
