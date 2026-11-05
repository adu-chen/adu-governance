# Why AI Coding Needs Governance: Two Contradictions, One Root Cause

> This isn't a paper. It's a developer's confession. I only know coding at a surface level — but precisely *because* I'm an outsider, I kept tripping over two things, until I had to build something. This governance system (ADU / ADP / CLAUDE / APC / ADUS) was forced into existence by those two things. I'm writing it down to find people who understand this better, and feel it more sharply, than I do — so the *shape* of code governance can be made right.
>
> Every real example here comes from a real project governed by this system from line one: [binder-mini](https://github.com/adu-chen/binder-mini), a local-first AI document editor (Tauri + React + Rust). It's not a toy demo — it has nearly 40 registered rules, 12 chains, 40-plus registered terms, and runs under CI audit.

---

## 0. A Concrete Scene First

You ask the AI to change a small feature: render the "pending diff" one more time somewhere. The AI does it cleanly, and along the way names the concept `proposedText` in the new code. It's not wrong — the previous chunk of code called this thing `修改内容` (modified content), the chunk before that called it `建议内容` (suggested content), and someone in the docs wrote `新全文` (new full text). Each name is reasonable on its own. Together, they're four names pointing at one thing.

Three months later, nobody — including the AI itself — can say for sure whether those four names are the same thing. So someone, "just to be safe," wraps another conversion function around it. Entropy rises one gram at a time, exactly like this.

This scene isn't hypothetical. binder-mini's git history holds a real commit: `fix all remaining proposedText residuals` — sweeping every scattered `proposedText` remnant and converging them onto the single canonical name `newText`. It *could* be swept up because the system knew, in advance, that "these were supposed to be one name all along."

What this article tries to explain is where that "knowing in advance" comes from — and why it matters more and more.

---

## 1. The Pain: Two Contradictions Are Really One Root Cause

The two most immediate — and largest — contradictions I hit in AI coding are:

**Contradiction 1: Natural language has no "unified noun basis," and no "unique logical thinking."**

This is an objective fact, not the requester being unprofessional. When you describe a requirement in natural language, "workspace," "project directory," "current directory," "working directory" all mean one thing in your mouth — but in the AI's hands they may land as four different identifiers. The same piece of decision logic gets written in the caller this time, in the callee next time; both "run fine," but who is the single owner of that rule? Nobody can say. Natural language is inherently polysemous, has many words for one meaning, and lets logic enter from any layer. That's its strength as a *communication* tool — and its fatal flaw as a *programming interface*.

**Contradiction 2: Endless code-redundancy entropy.**

AI writes code at almost zero marginal cost. It tends to "add one more safeguard," "wrap one more layer," "copy a block and tweak it." Each instance looks harmless; in aggregate it's irreversible bloat. Human engineers are throttled by typing speed and patience — a natural brake. The AI has no such physiological brake.

I first thought these were two problems. Then I realized they're **two faces of one root cause**:

> When the *primary authoring interface* for programming degrades from a formal language (with a compiler, a type system, a symbol table) to natural language, we quietly lose the entire set of guardrails a formal language gave us **for free**.

In the era of formal languages, neither of these was even a problem:
- A symbol `newText` — the compiler recognizes it; renaming cascades into errors; **nouns are unified by construction**. That blocks Contradiction 1.
- A chunk of code that nobody calls and that has no source — the compiler and linter flag it; a mismatched type simply won't compile. **Things without a source can't get in.** That blocks Contradiction 2.

Once natural language takes over the authoring interface, those guardrails vanish overnight. The compiler is still there, but it governs the layer of code the AI *produced* — it can't reach the most critical semantic gap, the one *between* natural language and code. **What we lost isn't the compiler; it's the layer of contracts and symbol conventions the compiler relied on to work.**

Pull the root cause out this way, and what's left to do collapses into one sentence: **at the natural-language layer, rebuild by hand what the formal language used to give for free.**

---

## 2. The Turn: Legibility — for Whom, Exactly?

There's a sharp objection that must be answered first: **if this overhead — registering, annotating, auditing code — is worth it, why did nobody do it seriously ten years ago?**

Because ten years ago, the reader and maintainer of code was a human. And humans read code by naming intuition, by skimming with experience, by "I roughly remember what this part does." For a human, a machine-checkable set of semantic anchors has low payoff — a human was never going to manually verify, line by line, whether "this identifier is a registered canonical term." So that machinery used to be pure burden.

But one thing now underway flips the arithmetic entirely:

> **The human need for panoramic understanding of the codebase is weakening; the AI's need for it is strengthening.**

More and more actual coding work is done by the AI. The human retreats to "state the requirement, make the judgment call, accept or reject" — no longer needing, nor able, to hold the whole codebase in their head. What truly needs "panoramic understanding" has become the *AI*: on every change, it must instantly reconstruct the codebase's causal relationships, constraint boundaries, and concept definitions.

Which surfaces a long-ignored question: **legibility — for whom?**

If the primary reader of a codebase shifts from human to AI, then "legibility optimized for humans" (pretty names, thoughtful comments, conventional structure) and "legibility optimized for machines" (a searchable symbol table, checkable contracts, traceable provenance) stop being the same thing. The latter used to be a bad deal because there was no machine reader strong enough to consume it. Now there is.

So the underlying bet of this governance system is: **the way a codebase is organized should start being designed for the AI as its primary reader** — not by abandoning human readability, but by admitting that, for the first time, "machine-checkable semantic anchors" have become a hard requirement worth paying the annotation cost for.

---

## 3. Putting Back, One by One, What Language Threw Away

Once you understand the root cause, the system's structure no longer needs a "doc-by-doc tour." Functionally, it does exactly one thing: **rebuild, at the natural-language layer, the four things a formal language provided for free and natural language discarded.** These four map onto what any proper language has: a symbol table, type contracts, a compiler, and version discipline.

### 3.1 Symbol Table: a Single Source of Meaning

Directly targets Contradiction 1. The system forces every core business concept to be registered in a "terminology registry" once and only once: canonical Chinese name, canonical English name, owning chain, and — most importantly — its **forbidden aliases**.

Some real entries from binder-mini:

| Canonical name | Forbidden aliases (the real cracks where one concept split) |
|---|---|
| `newText` / replacement content | `proposedText`, modified content, suggested content, new full text |
| `Workspace` | project directory, current directory, working directory |
| `chatMachine` | agentMachine, agent state machine, chat bot |
| `originalText` / exact original | original text, original content, file snapshot, full content |

Once registered, two things happen automatically. First, when a human casually says "modified content" in conversation, the AI internally maps it back to `newText` — **invisible to the human, but the output stays unified**. Second, the audit hunts three diseases: `TERM_UNREGISTERED` (an unregistered core noun appeared), `TERM_DUPLICATE` (one concept, many names), `TERM_ORPHAN` (registered but used by nobody).

That opening `proposedText` cleanup is this mechanism's full loop: first nail `newText` as the one true name, then let the audit round up every alias remnant to zero. **Contradiction 1 was not cured by "everyone please remember to stay consistent." It was cured by "every informal name is an error."**

### 3.2 Type Contracts: Every Constraint Has Exactly One Owner

A formal language uses types and function signatures to declare "what must hold here." At the natural-language layer, the system does the same job with `@GOV` boundary annotations plus registered rules (`RULE` / `CHAIN` / `CONSTRAINT`).

binder-mini has nearly 40 registered rules shaped like `BR-DE-STATE-001`, each nailing down: which domain it belongs to, which chain it runs through, which design doc is its source, which tests cover it. There are also 4 cross-module constraints — one of which is practically this system's "first article of the constitution":

> `X-CONST-002: content-editing tools must produce a PendingDiff; they must never write to the document directly.`

This is exactly binder-mini's product soul (the AI can only generate a diff; only a human's acceptance writes to disk), solidified into a constraint that code can be traced to and the audit can enforce — rather than a line in the README labeled "our design principle," destined to be forgotten.

There's also a death-line here aimed squarely at the "logic isn't unique" half of Contradiction 1: **a given rule can have only one primary-owner block.** When multiple places of code touch the same constraint, the system uses a fixed ranking (whoever is innermost and most directly enforces the constraint is the owner) to select a single owner; if it can't decide, it stops and waits for a human ruling. Logic can no longer "enter from any layer at will."

To stop annotations from decaying into empty words, the system sets `BOUNDARY_ABSTRACT` / `DELEGATE_ABSTRACT` death-lines: boundary declarations may not use abstract placeholders like `data`, `input`, `result`, or "four state machines" — they must resolve to concrete business entity names. **Registering a name is easy; what we want is for that name to actually point at something.**

### 3.3 Compiler: Rejecting Code Without a Source

This is the core remedy for Contradiction 2. A formal language's compiler rejects code that has no source or doesn't type-check; this system replicates that rejection with **the ADUS derived index plus a bidirectional audit.**

The `generate` script auto-builds ADUS from the annotation blocks in the design docs — a search index that wires together rules, chains, modules, terms, and test coverage (binder-mini's is 460KB, fully machine-generated, hand-editing forbidden). The `audit` script then runs two scans, neither optional:

- **Positive-space scan**: verify each existing `@GOV` block for compliance, one by one.
- **Negative-space scan**: go the other way — starting from the code, any exported function/component, and any entry function listed in the chain registry, that has *neither* a `@GOV` annotation *nor* a triage record gets a `BLOCK_UNANNOTATED` warning; a chain entry missing its annotation is a `CHAIN_ENTRY_UNANNOTATED` error outright.

The negative-space scan is the key. Its subtext is: **code may not float free of the rule system** (which is precisely the written form of `X-CONST-004`). Want to "add one more safeguard"? Fine — but that code either hangs off some rule, or it goes into triage and is explicitly recorded. **Redundancy can no longer accumulate silently** — it must justify its own existence with a source. That's why deleting a feature in binder-mini reads as `strip drag-and-drop ... end-to-end` (torn out by the roots), not commented-out and left as a corpse: a corpse wouldn't pass the audit.

And the commit `61fc863 resolve all CI audit failures — @GOV type, chain, boundary, TERM, and test coverage` shows this "compiler" actually blocks CI — it's not decoration.

### 3.4 Version Discipline: Fitting the AI With a Behavioral Brake

The first three rebuild the *static structure of code*; this one rebuilds the *dynamic behavior of the AI* — something a formal language can't give, but the AI era badly needs.

This is carried by the runtime protocol, ADP. It wraps every development task in a state machine and a set of phase gates (binder-mini concretizes these as G1 requirements → G2 design → G3 plan → G4 implementation-verification, released level by level). Two mechanisms are the most on-target:

- **Scope Lock**: the change's scope is locked at task start; the AI can't "casually" spread mid-task. This directly chokes off the *process-layer* source of Contradiction 2.
- **Stop Conditions**: on a missing rule, a broken trace chain (`SC-07 MAPPING_CHAIN_BROKEN`), or a level-skipping attempt (`SC-06 PHASE_GATE_BLOCKED`), it hard-stops and waits for a human ruling — never "do it first and explain later."

There's also an iron law written into the project charter (APC), striking at the AI's most dangerous tendency: **when the design doc and the code conflict, the design wins; the AI must never reverse-edit the design to accommodate a broken implementation.** Without this, the AI is all too happy to rewrite "reality" into "the way I happened to build it."

### 3.5 Those Five Documents Are Just Carriers of These Four Functions

With the functions explained, putting the documents in their place takes one sentence: **ADU** is the static rule source (symbol table, contracts, and compiler rules are all defined here); **ADP** is the runtime discipline; **CLAUDE** is the AI's entry routing at the start of every session; **APC** is the single-project charter (tightening the generic rules into this project's gates, e.g. binder-mini's G1–G4); **ADUS** is that machine-generated panoramic index.

Strung together, they are a spine written into binder-mini's charter:

```
REQ → REQ_MAP → RULE / CHAIN / CONSTRAINT / TERM → STATE_MACHINE
    → Plan Item → Issue Trace → @GOV → Test covers → Task Runtime Report
```

From "why build it" (requirement), to "what the constraint is" (rule), to "where the code delivers it" (@GOV), to "how the test proves it" (covers) — every link is traceable both ways. This spine *is* the "logical uniqueness" that natural language scattered and that gets reconnected one segment at a time.

---

## 4. I Know This Is Still Crude: a Brick to Draw Jade

I said I only know the surface. This section is the honest part — laying the unsolved problems bare, hoping someone more professional, with a better feel, will pick them up.

**1. Isn't this just types / design-by-contract / SSOT with new skin?** Half yes, half no. Same spirit: make constraints explicit, checkable, single-sourced. The difference: it targets the *gap* between natural language and code, and the AI's *process behavior*; it doesn't depend on any one language's compiler, and the same annotation-and-audit works across languages and across front/back end. But I genuinely haven't figured out whether it should *replace*, *complement*, or *merge into* existing type/contract systems.

**2. The risk of governance theater.** The worst case: annotations all pass the audit, but the meaning is hollow — the name is registered, but it points at mush. The system makes a partial defense with the `BOUNDARY_ABSTRACT` death-line and "semantic-review candidates" (`semantic_review_candidates`, forcing the AI to do a semantic comparison on critical changes), but this is far from a final answer. **A machine can check "is there an annotation"; it can't check "is the annotation right."** That wall still stands.

**3. Who actually pays the cost?** Is it sustainable, long-term, to have the AI maintain its own annotation layer? The cold-start cost on legacy code could be high enough to be a dealbreaker. This works smoothly on a project like binder-mini, "governed from the first line"; what happens when you move it to a million-line legacy repo, I have no answer.

**4. The deepest question — the fight over shape.** My current approach lays an annotation-and-index layer *on top of* the code. But return to the judgment in Section 2: if the codebase *should* be redesigned for the AI as its primary reader, then maybe the right answer isn't "add a layer" but **changing the organizational form of code itself** — maybe in future "source files," rules, terms, contracts, and implementation grow together natively, with no need to retroactively certify them via annotation. I'll throw the brick here: **is an annotation layer just a transitional form, or the end state? If transitional, what does the end state look like?**

---

## Closing

Whether this system works, I'm not sure. But I believe the two contradictions are real, the root cause is real, and "legibility for whom?" is a question everyone will eventually have to answer.

If you understand coding better than I do, and feel it more keenly, I especially hope you'll tell me: where I got it wrong, and where it could be sharper, simpler, more right. The shape of code governance deserves to be designed properly, once.

The brick is here.

---

*The Chinese (authoritative) version is at [RATIONALE.md](RATIONALE.md). Definitions of the governance mechanisms are in [ADU.md](ADU.md) / [ADP.md](ADP.md) / [CLAUDE.md](CLAUDE.md); the real-case data comes from the binder-mini project's ADUS index and git history.*
