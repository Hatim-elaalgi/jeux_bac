# PetitBac — Multi-Agent JADE Game with Search Algorithms

A **Petit Bac** (Scattergories) game implemented as a JADE multi-agent system, used as a testbed for
comparing five classical search algorithms. Two player agents compete under a referee agent; each
player picks a search strategy at random every round, and the referee logs a benchmark row per
player per round.

The game is the harness — the interesting part is that finding a valid word starting with letter *L*
in theme *T* is modelled as an explicit **search problem over a trie**, so BFS, DFS, UCS, A* and
random search can be compared on identical instances.

---

## Contents

- [How it works](#how-it-works)
- [The search framework](#the-search-framework)
- [Agents](#agents)
- [Benchmark output](#benchmark-output)
- [Running](#running)
- [Project structure](#project-structure)
- [Known issues](#known-issues)

---

## How it works

```mermaid
sequenceDiagram
    participant A as AgentArbitre (referee)
    participant J1 as AgentJoueur "Joueur1"
    participant J2 as AgentJoueur "Joueur2"
    participant C as CSVLogger

    loop 5 rounds
        A->>A: pick a random letter
        A->>J1: ACL message - letter
        A->>J2: ACL message - letter
        J1->>J1: pick a random algorithm
        J2->>J2: pick a random algorithm
        J1->>J1: search a word per theme
        J2->>J2: search a word per theme
        J1-->>A: words + nodesExpanded + timeMs
        J2-->>A: words + nodesExpanded + timeMs
        A->>A: score the answers
        A->>C: append benchmark rows
    end
```

Seven themes are in play: `Country`, `City`, `GirlName`, `BoyName`, `Fruit`, `Color`, `Object`.

Each player independently chooses from `Random`, `BFS`, `DFS`, `UCS`, `A*` each round, so across
five rounds the benchmark accumulates comparisons of the algorithms on the same letters.

## The search framework

The word-finding task is expressed through two small interfaces, which is what makes the algorithms
interchangeable:

| Type | Role |
|---|---|
| `SearchProblem` | `getInitialNodes()`, `expand(node)`, `isGoal(node)`, `cost(node)`, `heuristic(node)` |
| `SearchAlgorithm` | `search(problem)` → `SearchResultSingle` |
| `SearchNode` | A node — the partial word and its cumulative cost |
| `SearchResultSingle` | `word`, `nodesExpanded`, `timeNs`, `algorithmName` |

Five implementations: `RandomSearch`, `BFSSearch`, `DFSSearch`, `UCSSearch`, `AStarSearch`.

### `TrieWordSearchProblem`

The concrete problem. A `TrieDictionary` of `TrieNode`s indexes the theme's word list, and search
proceeds letter by letter from a fixed starting letter:

- **`getInitialNodes()`** — nodes for the required start letter
- **`expand(node)`** — follow the trie's children, so only *valid prefixes* are ever generated; the
  branching factor is bounded by the alphabet and dead ends do not exist
- **`isGoal(node)`** — the current trie node marks a complete word
- **`cost(node)`** — cumulative cost carried on the node, driven by a per-letter `letterCosts` map

**The heuristic is the part worth reading**:

```java
return tn.minDepthToWord * Math.max(1.0, minEdgeCost);
```

`minDepthToWord` is the fewest additional letters needed from this trie node to reach any complete
word, and `minEdgeCost` is the cheapest per-letter cost in the problem. Their product can never
exceed the true remaining cost, so **the heuristic is admissible** and A* is guaranteed optimal
here. An unreachable prefix returns `POSITIVE_INFINITY`, pruning it immediately.

This is the detail that makes the comparison meaningful rather than decorative: UCS and A* explore
the same cost space, so A*'s advantage shows up directly in `nodesExpanded`.

## Agents

| Agent | File | Role |
|---|---|---|
| `AgentArbitre` | `PetitBac/AgentArbitre.java` | Referee — picks letters, scores answers, writes the CSV. `RefereeBehaviour` is a step-based `Behaviour` tracking `responsesReceived`. 5 rounds, 2 players. |
| `AgentJoueur` | `PetitBac/AgentJoueur.java` | Player — `WaitLetterBehaviour` (a `CyclicBehaviour`) waits for a letter, `createAlgorithm(name)` instantiates the chosen strategy, then searches each theme. |
| `AgentManager` | `PetitBac/AgentManager.java` | Agent lifecycle |
| `PetitBacUI` | `PetitBac/PetitBacUI.java` | UI entry point (the `exec:java` main class) |

Each player holds both a plain `personalDictionary` and a `trieDictionary`, and messages are
exchanged as JSON over JADE ACL messages using Gson.

`maxRounds` is hardcoded to 5 in `AgentArbitre`.

## Benchmark output

`CSVLogger` writes `petitbac_benchmark.csv` with a `synchronized append()` — necessary because two
player agents run concurrently.

```
round,player,algorithm,nodesExpanded,timeMs,score,chosenWords
```

`nodesExpanded` is the column that separates the algorithms; wall-clock `timeMs` on a trie this
small is dominated by JVM noise.

## Running

### Prerequisites

- **JDK 11+** on PATH (`pom.xml` targets **Java 25** — lower `maven.compiler.source`/`target` if
  your JDK is older)
- **JADE** — `jade.jar` from http://jade.tilab.com/download/, placed in `lib/`
- **Gson 2.10.1** — downloaded automatically by `run.ps1`
- `dictionary.json` at the project root (loaded from the classpath)

JADE is not on Maven Central, so it must be installed into the local repository:

```bash
mvn install:install-file -Dfile=lib/jade.jar \
  -DgroupId=net.sf.jade -DartifactId=jade -Dversion=4.6.0 -Dpackaging=jar
```

### Windows / PowerShell

```powershell
.\run.ps1
```

The script checks for `javac`, creates `lib/`, auto-detects a Maven install under
`C:\Program Files`, downloads Gson, compiles into `out/`, and launches JADE with two `AgentJoueur`
instances and one `AgentArbitre`.

### Maven

```bash
mvn compile
mvn exec:java          # main class PetitBac.PetitBacUI
```

Note `pom.xml` sets `<sourceDirectory>${project.basedir}</sourceDirectory>` — sources compile from
the project root rather than `src/main/java`, matching the flat layout.

## Project structure

```
PetitBac/
  SearchProblem.java          Problem interface
  SearchAlgorithm.java        Algorithm interface + SearchResultSingle
  SearchNode.java             Search node
  SearchResult.java           Aggregate result
  RandomSearch.java           Baseline
  BFSSearch.java              Breadth-first
  DFSSearch.java              Depth-first
  UCSSearch.java              Uniform-cost
  AStarSearch.java            A* with an admissible trie heuristic
  TrieDictionary.java         Trie built from a theme word list
  TrieNode.java               Node carrying minDepthToWord
  TrieWordSearchProblem.java  The concrete search problem
  DictionaryLoader.java       JSON dictionary loading
  AgentArbitre.java           Referee agent
  AgentJoueur.java            Player agent
  AgentManager.java           Agent lifecycle
  PetitBacUI.java             UI entry point
  PlayerBenchmark.java        Per-player results
  CSVLogger.java              Thread-safe CSV writer

dictionary.json               Theme -> word list
dictionaryshuffled.json       Shuffled variant
randomise.py                  Shuffles dictionary.json
run.ps1                       Windows build + launch
pom.xml                       Maven build
```

`dictionary.json` maps each theme to a flat array of words:

```json
{ "Country": ["Afghanistan", "Albania", "Algeria"], "City": ["..."] }
```

## Known issues

**`AgentGamer.java` and `AgentGamersd.java` sit in the project root** while declaring
`package PetitBac;`. Their package does not match their directory, so a package-aware build will
reject or misplace them. They appear to be earlier drafts of `AgentJoueur` — move them into
`PetitBac/` or delete them.

**`randomise.py` hardcodes absolute paths** to `C:\Users\HP\Desktop\mini project1\`, from a
different project directory. Change the `INPUT_FILE` / `OUTPUT_FILE` constants before running it.

**`pom.xml` targets Java 25**, which fails on any older JDK despite the prerequisites asking only
for JDK 11+.

**Build artefacts are committed** — `mvn_build.txt`, `mvn_debug.txt`, `mvn_exec.txt` (80 KB) and
`jeux_bac_selected.zip`. These belong in `.gitignore`.

**`maxRounds` is hardcoded** to 5 in `AgentArbitre`; making it an agent argument would allow longer
benchmark runs.

## Related

[`Missesqueensy/JeuPetitBac`](https://github.com/Missesqueensy/JeuPetitBac) is a separate
implementation of the same game — a Swing GUI (`PetitBacGUI.java`) with JADE agents, without this
repository's search-algorithm comparison.
