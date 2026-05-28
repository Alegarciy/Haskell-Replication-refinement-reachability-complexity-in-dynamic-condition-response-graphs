# DCR-HS: A Functional Engine for Dynamic Condition Response Graphs

## Index

1. [Motive](https://www.google.com/search?q=%23motive)
2. [Before You Start](https://www.google.com/search?q=%23before-you-start)
* [Methodologies for Analysis](https://www.google.com/search?q=%23methodologies-for-analysis)
* [Technical Haskell Concepts](https://www.google.com/search?q=%23technical-haskell-concepts)


3. [Model & Main Abstractions](https://www.google.com/search?q=%23model--main-abstractions)
4. [Architecture](https://www.google.com/search?q=%23architecture)
5. [References](https://www.google.com/search?q=%23references)

---

## Motive

`dcr-hs` is an open-source, purely functional execution engine for Dynamic Condition Response (DCR) and DCR* process languages. Modern software systems must control increasingly complex processes operating in unpredictable contexts[cite: 1]. Standard imperative flow graphs often impose more constraints than necessary and are difficult to adapt at run-time[cite: 1].

This project provides a declarative alternative. It supports modular specification through a compositional operational semantics, allowing for the execution, analysis, and safe run-time refinement of process-aware information systems[cite: 1]. By building this in Haskell, we aim to provide an open-source alternative to existing proprietary functional engines, leveraging pure immutability to safely handle state-space complexity and dynamic process instantiation.

## Before You Start

To contribute to this engine, it is essential to understand both the formal analysis methodologies backing DCR and the specific functional paradigms we use to implement them.

### Methodologies for Analysis

We are translating formal mathematics into code. Keep the following operational semantics in mind:

* **Labelled Transition Systems (LTS):** The semantics of the engine are based on transitions between states[cite: 1]. A process transition applies the effect of an event to a marking, creating a new state without mutating the old one[cite: 1].
* **Reachability Complexity:** Evaluating if an event can ever be executed (event-reachability) is mathematically NP-HARD for DCR processes without replication[cite: 1]. Algorithms must be carefully designed to avoid hanging the execution thread.
* **Run-time Refinement:** The engine supports adapting running processes by merging them with new constraints[cite: 1]. To keep this tractable, we utilize "non-invasiveness" as a polynomial-time syntactic approximation to verify if a refinement is safe[cite: 1].
* **Liveness & Acceptance:** A DCR process might run infinitely[cite: 1]. A run is only considered "accepting" if every restless event is eventually executed or excluded[cite: 1].

### Technical Haskell Concepts

If you are coming from an imperative background, or even other modern languages with functional features like Rust or Elixir, here is how Haskell maps to the problem domain:

* **Algebraic Data Types (ADTs):** Used to strictly define the finite universe of events and the relations between them.
* **Pure State Transitions:** The operational semantics of DCR require calculating a new marking $M'$ from an existing marking $M$ given an event $e$ and effect $\delta$. Haskell’s pure functions enforce this immutability perfectly.
* **Monoids for Composition:** Run-time refinement requires a merge operator on markings[cite: 1]. Haskell's Typeclasses (like `Monoid`) provide the mathematical guarantee that combining parallel process states is associative and safe.

## Model & Main Abstractions

The engine's data model maps directly to the constraints of the DCR process language.

### The Marking Environment

The state of a DCR graph is defined by a marking[cite: 1]. This marking assigns a triple of booleans $(h, i, r)$ to each event, tracking three specific states[cite: 1]:

* **Happened ($h$):** Indicates if the event has previously executed[cite: 1].
* **Included ($i$):** Indicates if the event is currently active in the process[cite: 1].
* **Restless ($r$):** Indicates an unfulfilled obligation; the event must eventually happen or be excluded for the workflow to complete[cite: 1].

### The Core Relations

The term of a DCR process is a parallel composition of relations between events[cite: 1].

* **Condition ($f \rightarrow\bullet e$):** For $e$ to happen, $f$ must have happened or currently be excluded[cite: 1].
* **Response ($f \leftarrow\bullet e$):** When $e$ happens, $f$ becomes restless[cite: 1].
* **Inclusion ($f +\leftarrow e$):** When $e$ happens, it re-includes $f$[cite: 1].
* **Exclusion ($f \%\leftarrow e$):** When $e$ happens, it excludes $f$[cite: 1].

## Architecture

We are building this engine following a strict ladder strategy. To manage the state-space explosion, we will start with a highly focused Minimum Viable Product (MVP).

**Step 1: The Base DCR Calculus (MVP)**
The initial architecture will only implement the finite state processes. It consists of:

1. **AST Parser:** Translating DCR definitions into Haskell ADTs.
2. **Transition Engine:** A pure evaluation loop that checks if an event is enabled and calculates the resulting marking[cite: 1].
3. **Trace Validator:** Logic to evaluate if a finite execution trace meets the liveness/acceptance criteria[cite: 1].

**Step 2: DCR* Extensions (Future Scope)**
Once the base calculus is stable, the architecture will be expanded to support hierarchical dynamic sub-processes[cite: 1]. This introduces:

* **Replication Events ($!e.T$):** Unfolding copies of a sub-process[cite: 1].
* **Local Events ($\nu e: \Phi$):** Binding events locally to a term to manage independent life cycles[cite: 1].

## References

* Debois, S., Hildebrandt, T. T., & Slaats, T. (2017). *Replication, refinement & reachability: complexity in dynamic condition-response graphs.* Acta Informatica, 55(6), 489-520.[cite: 1]
* [KU Research Profile Link]()
