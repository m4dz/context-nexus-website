---
title: Context Nexus — Guide d'implémentation technique
subtitle: Du framework à la stack opérationnelle
version: v0.1
status: draft
authors:
  - Zenika
date: 2026-06-08
companion: context-nexus-v0.3.md
tags:
  - implementation
  - technique
  - poc
  - agents
---

# Context Nexus — Guide d'implémentation technique

> Ce document s'adresse aux équipes techniques qui souhaitent implémenter le Context Nexus. Il couvre l'architecture, la stack, les composants clés et la progression du POC vers la production.

---

## Architecture technique d'ensemble

Le Context Nexus repose sur cinq composants techniques distincts. Chacun correspond à un besoin précis du framework.

**Stockage documentaire** — les registres sous forme de fichiers versionnés dans Git. C'est la source de vérité. Simple, auditables, diffables, compatibles avec tous les workflows CI/CD existants.

**Index vectoriel** — les artefacts du registre Knowledge sont découpés en chunks, embarqués et indexés pour la récupération sémantique. C'est le moteur du mode RAG.

**Runtime agent** — le moteur d'exécution des agents. Il gère la boucle plan–outil–observation, la mémoire de session et les appels aux Skills MCP.

**Context Assembler** — la couche d'orchestration propre au Context Nexus. Elle traverse la chaîne d'héritage, valide les Contracts, assemble le task brief et le passe au runtime agent.

**Observabilité** — la traçabilité des décisions et des sorties des agents. Indispensable pour détecter les dérives de qualité et calibrer les registres.

```
┌─────────────────────────────────────────────────────────┐
│                    Context Nexus                        │
│                                                         │
│  Git repo                 Context Assembler             │
│  ├── org/                 ├── Charge les Contracts      │
│  ├── intermediate/        ├── Requête RAG sur Knowledge │
│  └── teams/               ├── Assemble le task brief    │
│       └── team-search/    └── Valide la chaîne héritage │
│                                      │                  │
│  Index vectoriel                     ▼                  │
│  (Knowledge → RAG)        Runtime agent (Deep Agents)   │
│                           ├── Exécute le task brief     │
│  MCP Skills               ├── Appelle les Skills MCP    │
│  ├── Contracts checks     └── Remonte les observations  │
│  └── Operations tools                │                  │
│                                      ▼                  │
│                           Observabilité (Langfuse)      │
└─────────────────────────────────────────────────────────┘
```

---

## Stack recommandée

### POC — développement local

| Composant | Outil | Justification |
|---|---|---|
| Runtime agent | LangChain Deep Agents v0.4 | Construit sur LangGraph, gère planning, context isolation et sous-agents. Virtual filesystem mappable sur la structure du Nexus. |
| Modèle LLM | Gemma 4 via LM Studio | Gratuit, local, sans coûts API. Suffisant pour valider les concepts sur un POC. |
| Index vectoriel | ChromaDB | Python-natif, sans infrastructure. Un fichier persistant suffit pour démarrer. |
| MCP Skills | Python MCP SDK | Standard ouvert, compatible avec Deep Agents et Claude Code. |
| Observabilité | Langfuse (self-hosted Docker) | Open source, MIT, support natif LangChain. Couvre traces, evals et prompt management. |
| Stockage | Fichiers Git locaux | Pas besoin d'infrastructure supplémentaire pour un POC. |

### Production

| Composant | Outil | Justification |
|---|---|---|
| Runtime agent | LangGraph (via Deep Agents) | Durabilité d'exécution, human-in-the-loop, streaming natif. |
| Modèle LLM | Claude Sonnet ou Mistral Large | Fenêtre de contexte plus large, meilleure instruction-following pour les Contracts complexes. |
| Index vectoriel | Qdrant | Performances en production, persistance fiable, filtrage par métadonnées natif. |
| MCP Skills | MCP servers dédiés | Un serveur par domaine fonctionnel (search-indexer, deploy, security-scan). |
| Observabilité | Langfuse Cloud | Infrastructure gérée. Acquis par ClickHouse en janvier 2026, dispose d'un serveur MCP natif. |
| Stockage | Git + S3 | Git pour la source de vérité, S3 pour les artefacts binaires et les embeddings précomputés. |

> **Note sur Langfuse.** L'observation-first data model de Langfuse est optimisé pour les traces prompt-centric. Pour des runs d'agents longs (plus de 500 spans), la lisibilité de la trace peut devenir un point de friction. Pour un POC ou une équipe qui démarre sur l'observabilité LLM, le rapport qualité/complexité est favorable : open source, self-hostable en une commande Docker, intégration native LangChain.

> **Note sur LangSmith.** LangSmith est justifié quand l'équipe est entièrement dans l'écosystème LangGraph en production et recherche la couverture la plus fine sur les traces LangGraph. Pour les autres cas, Langfuse couvre le besoin avec moins de complexité d'intégration.

---

## Implémentation par registre

### Knowledge → stockage documentaire + index RAG

Les artefacts Knowledge sont des fichiers markdown avec frontmatter YAML. Ils se découpent en chunks selon une règle simple : un chunk = un concept identifiable, auto-suffisant, riche en termes du domaine.

Deux sous-ensembles avec des destinations différentes :

Les conventions universelles et anti-patterns absolus vont dans le system prompt. Ils sont courts, sans nuance, toujours vrais. On les extrait dans un fichier `rules.md` à chaque niveau de la hiérarchie.

Les Decision Contexts, l'architecture map, le glossaire métier vont dans l'index vectoriel. Trop volumineux pour le system prompt, ils sont récupérés par RAG à la demande.

```python
from langchain.text_splitter import MarkdownHeaderTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import SentenceTransformerEmbeddings

def index_knowledge(nexus_root: str, team: str) -> Chroma:
    """
    Indexe les artefacts Knowledge d'une team dans ChromaDB.
    Fusionne Knowledge org + intermédiaire + team avec métadonnées de niveau.
    """
    splitter = MarkdownHeaderTextSplitter(
        headers_to_split_on=[("##", "section"), ("###", "subsection")]
    )
    docs = []
    for level in ["org", f"intermediate/{team_bu}", f"teams/{team}"]:
        for path in glob(f"{nexus_root}/{level}/knowledge/**/*.md"):
            chunks = splitter.split_text(open(path).read())
            for chunk in chunks:
                chunk.metadata.update({"level": level, "source": path})
            docs.extend(chunks)

    return Chroma.from_documents(
        docs,
        SentenceTransformerEmbeddings(model_name="all-MiniLM-L6-v2"),
        persist_directory=f".chroma/{team}"
    )
```

### Intent → context injection par tâche

Les Decision Directives universelles sont chargées dans le system prompt au démarrage de l'agent. Les specs et directives task-specific sont injectées par le Context Assembler au moment de l'exécution. Aucun des deux n'est récupéré par RAG : l'Intent doit être déterministe, pas probabiliste.

Structure attendue d'une spec dans Intent :

```markdown
---
register: intent
consumption-mode: context-injection
---

# Spec SEARCH-89

## Objectif
Réduire la latence P95 de la page résultats à moins de 200ms.

## Critères d'acceptance
- [ ] P95 mesuré sur le pipeline d'indexation : ≤ 200ms
- [ ] Aucune écriture synchrone Elasticsearch (voir Decision Directive /directives/event-driven-indexation.md)
- [ ] Tests de charge : 500 req/s pendant 5 minutes sans dégradation
```

### Contracts → system prompt + Skills de vérification

Contracts opère en deux temps. Avant de générer, l'agent connaît les assertions. Après avoir généré, l'agent les vérifie.

Le premier temps est assuré par le system prompt. Les Contracts sont formulés comme des règles sans nuance : "P95 ≤ 200ms", "coverage ≥ 80%", "tout composant UI passe WCAG AA". Ils sont chargés depuis les fichiers de la chaîne d'héritage complète.

Le second temps est assuré par des MCP Skills exécutables. La vérification n'est pas un jugement de l'agent : c'est un appel outillé qui retourne pass/fail.

```python
# contracts_loader.py

def load_contracts_system_prompt(nexus_root: str, team: str) -> str:
    """
    Charge et fusionne les Contracts de toute la chaîne d'héritage.
    Détecte les exceptions non approuvées et les exclut avec un avertissement.
    """
    levels = ["org", f"intermediate/{team_bu}", f"teams/{team}"]
    rules = []

    for level in levels:
        for path in glob(f"{nexus_root}/{level}/contracts/**/*.md"):
            meta = parse_frontmatter(path)
            if meta.get("exception-to") and not meta.get("exception-approved-by"):
                warn(f"Contract exclu (exception non approuvée) : {path}")
                continue
            rules.append(extract_assertions(path))

    return "\n".join(rules)
```

### Operations → MCP Skills exécutables

Les runbooks ne sont pas seulement documentés : ils sont encapsulés comme des outils appelables. L'agent n'en fait pas une lecture linéaire — il les invoque avec des paramètres.

```python
# mcp_skills/catalog_ops.py

@mcp_tool(name="catalog_indexation_lag_runbook")
def handle_catalog_lag(consumer_group: str, target_lag: int = 0) -> dict:
    """
    Exécute le runbook de résorption du lag d'indexation catalogue.
    Retourne le statut d'exécution, les actions prises et le lag résiduel.
    """
    current_lag = get_kafka_consumer_lag(consumer_group)
    if current_lag > 5000:
        scale_consumer_group(consumer_group, factor=3)
        wait_for_lag_resorption(consumer_group, target=target_lag, timeout=600)
    return {
        "status": "resolved",
        "initial_lag": current_lag,
        "final_lag": get_kafka_consumer_lag(consumer_group),
        "actions": ["scaled_consumer_group_x3"]
    }
```

---

## Le Context Assembler

Le Context Assembler est le composant central. Il prend une tâche en entrée et produit un task brief structuré en sortie. Ce brief est tout ce dont l'agent a besoin pour travailler.

```python
# context_assembler.py

from dataclasses import dataclass
from typing import List

@dataclass
class TaskBrief:
    system_prompt: str       # Contracts + Knowledge rules
    knowledge_context: str   # RAG results
    task_spec: str           # Spec Intent de la tâche
    directives: List[str]    # Decision Directives applicables
    skills: List[str]        # Noms des MCP Skills disponibles

class ContextAssembler:
    def __init__(self, nexus_root: str, team: str, vector_store):
        self.nexus_root = nexus_root
        self.team = team
        self.vs = vector_store

    def assemble(self, task_path: str, rag_query: str) -> TaskBrief:
        # 1. System prompt : Contracts (chaîne complète) + rules Knowledge
        contracts = load_contracts_system_prompt(self.nexus_root, self.team)
        knowledge_rules = load_knowledge_rules(self.nexus_root, self.team)
        system_prompt = f"{contracts}\n\n{knowledge_rules}"

        # 2. Contexte domaine via RAG
        docs = self.vs.similarity_search(rag_query, k=5)
        knowledge_context = "\n".join(d.page_content for d in docs)

        # 3. Spec et directives task-specific
        task_spec = open(task_path).read()
        directives = load_applicable_directives(self.nexus_root, self.team, task_path)

        # 4. Skills disponibles
        skills = list_available_skills(self.nexus_root, self.team)

        return TaskBrief(
            system_prompt=system_prompt,
            knowledge_context=knowledge_context,
            task_spec=task_spec,
            directives=directives,
            skills=skills
        )
```

Le brief est ensuite passé à l'agent Deep Agents via le virtual filesystem. Les Contracts et les rules Knowledge alimentent le system prompt. La spec et les Decision Directives sont injectées comme fichiers de contexte. Les Skills MCP sont déclarés comme outils disponibles.

---

## Observabilité avec Langfuse

Langfuse trace trois dimensions pour le Context Nexus.

**Les décisions d'assemblage.** Quels Contracts ont été chargés, quels artefacts ont été exclus (exceptions non approuvées, artefacts stale), quels résultats RAG ont été récupérés. Ces traces permettent de détecter les dérives de contexte avant qu'elles n'affectent les sorties.

**Les résultats de quality gates.** Chaque appel à un Skill de vérification Contracts est tracé avec son résultat pass/fail et les métriques associées. Un taux d'échec en hausse sur un gate précis signale soit une régression dans le code généré, soit un gate mal calibré.

**La qualité RAG.** Les chunks récupérés pour chaque requête sont tracés avec leur score de similarité. Un score moyen en baisse indique que la Knowledge n'est plus bien alignée avec les requêtes des agents : les artefacts sont peut-être stale ou le chunking doit être revu.

```python
from langfuse import Langfuse

langfuse = Langfuse()

def trace_assembly(brief: TaskBrief, task_id: str):
    trace = langfuse.trace(name="context_assembly", id=task_id)
    trace.span(
        name="contracts_loaded",
        input={"team": brief.team},
        output={"contracts_count": len(brief.contracts), "excluded": brief.excluded_contracts}
    )
    trace.span(
        name="rag_retrieval",
        input={"query": brief.rag_query},
        output={"chunks": brief.knowledge_context[:500], "scores": brief.rag_scores}
    )
```

---

## Vers l'architecture multi-agents

Le Context Nexus est conçu pour une team autonome. Mais sa structure d'héritage et son modèle de consommation le rendent naturellement extensible à une architecture en essaim.

Dans un contexte multi-agents, le Context Assembler devient un agent orchestrateur. Il reçoit une tâche complexe, la décompose, crée un task brief spécialisé pour chaque sous-tâche, et délègue à des agents workers. Chaque worker opère avec son propre contexte isolé — c'est exactement le mode de fonctionnement de Deep Agents : les sous-agents ne voient que les résultats finaux, pas les étapes intermédiaires des autres.

```
Context Assembler (orchestrateur)
├── Brief SEARCH-89-backend → Worker agent backend
│     Knowledge : indexation bounded context
│     Contracts : performance SLA, security scan
│     Skills : performance-test.mcp, security-scan.mcp
│
└── Brief SEARCH-89-frontend → Worker agent frontend
      Knowledge : design system, Core Web Vitals
      Contracts : WCAG AA, UX standards BU
      Skills : accessibility-check.mcp, lighthouse.mcp
```

Chaque worker peut lui-même créer des sous-agents. La profondeur est contrainte par le modèle d'héritage Contracts : un sous-agent hérite toujours des Contracts de son parent dans l'arbre d'exécution, en plus des Contracts du niveau Nexus applicable.

Les agent cards au sens du protocole A2A permettent la découverte dynamique des workers et de leurs capacités. Le registre Operations du Context Nexus peut servir de répertoire de cards : chaque runbook encapsulé comme MCP Skill est un agent card déclaré.

---

## Bootstrap — démarrer en 2 heures

Le minimum viable pour tester le Context Nexus sur un vrai projet.

**Structure de fichiers à créer**

```
context-nexus/
  org/
    rules.md          ← 5-10 règles absolues : conventions, anti-patterns
    contracts.md      ← gates binaires : coverage, sécurité, accessibilité
  teams/
    mon-equipe/
      knowledge/
        conventions.md
        decision-contexts/
      intent/
        directives/
      contracts/
        quality-gates.md
      operations/
        runbooks/
```

**Installation**

```bash
pip install deepagents langchain-chroma langfuse sentence-transformers mcp
```

**Lancer Langfuse en local**

```bash
docker run -d -p 3000:3000 langfuse/langfuse:latest
```

**Premier agent fonctionnel**

```python
from deep_agents import create_agent
from context_assembler import ContextAssembler
from langchain_community.vectorstores import Chroma

# Initialisation
vs = Chroma(persist_directory=".chroma/mon-equipe")
assembler = ContextAssembler("./context-nexus", "mon-equipe", vs)

# Assemblage du contexte pour une tâche
brief = assembler.assemble(
    task_path="context-nexus/teams/mon-equipe/intent/specs/MON-TICKET.md",
    rag_query="contexte domaine de la tâche en quelques mots"
)

# Création de l'agent avec le contexte assemblé
agent = create_agent(
    system_prompt=brief.system_prompt,
    tools=brief.skills,
    model="gemma4",  # via LM Studio
)

# Exécution
result = agent.run(brief.task_spec)
```

À ce stade, l'agent connaît les règles (Contracts + Knowledge rules), a accès au contexte domaine (RAG), et dispose de la spec précise (Intent). Les Skills MCP (les vérifications automatisées) constituent l'étape suivante, à brancher une fois que la boucle de base est validée.

---

> *L'implémentation ne fait pas le framework. Ce guide donne la plomberie. La valeur vient de la qualité des artefacts que l'équipe alimente dans les registres.*
