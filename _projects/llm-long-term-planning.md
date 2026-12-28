---
title: "Long-horizon Planning with LLMs"
permalink: /projects/llm-long-term-planning/
excerpt: "Equipping LLMs with the ability to reason over long horizons beyond a single step generation."
image: /images/projects/topas-architecture-card.png
status: "Ongoing"
order: 2
---

<style>
.topas-actions { display:flex; flex-wrap:wrap; gap:0.5rem; margin: 0.5rem 0 1.5rem 0; }
.topas-btn {
  display:inline-flex; align-items:center; gap:0.35rem;
  padding:0.45rem 0.9rem; border-radius:6px; font-size:0.9rem; font-weight:600;
  letter-spacing:0.02em; text-decoration:none !important;
  border:1px solid var(--global-border-color,#e6e6e6);
  background:#fff; color:var(--global-link-color,#2f7f93) !important;
  transition: background .15s ease, color .15s ease, border-color .15s ease;
}
.topas-btn:hover { background:var(--global-link-color,#2f7f93); color:#fff !important; border-color:var(--global-link-color,#2f7f93); }
.topas-btn--primary {
  background:var(--global-link-color,#2f7f93); color:#fff !important; border-color:var(--global-link-color,#2f7f93);
}
.topas-btn--primary:hover { background:#1e6b7e; border-color:#1e6b7e; }
.topas-fig { margin: 1rem 0 1.75rem 0; }
.topas-fig img { width:100%; height:auto; border:1px solid #e7e3d8; border-radius:8px; }
.topas-fig figcaption { margin-top:0.55rem; font-size:0.85rem; font-style:italic; color:#777; text-align:center; }
</style>

<figure class="topas-fig">
  <img src="{{ '/images/projects/topas-architecture.png' | relative_url }}"
       alt="Overview of TOPAS. Textbooks and unlabeled expert dialogues feed the TOPAS framework, which (i) extracts an agentic system structure, (ii) self-annotates dialogues, and (iii) trains the planner and memory-retrieval policies with offline RL. The right panel shows one turn of inference: hierarchical planner picks an option and a micro-action, a frozen dialogue LLM realizes the utterance, memory retrieves and updates on a textbook-grounded ontology, and a user simulator responds.">
  <figcaption>Overview of TOPAS: textbooks and unlabeled expert dialogues are turned into a proactive agentic system — a hierarchical planner, a knowledge-graph memory, and a user simulator — around a frozen dialogue LLM.</figcaption>
</figure>

<div class="topas-actions">
  <a class="topas-btn topas-btn--primary" href="https://openreview.net/pdf?id=aFUiBkQyPD" target="_blank" rel="noopener">📄 Paper (OpenReview)</a>
  <a class="topas-btn" href="#coming-soon">💻 Code (coming soon)</a>
  <a class="topas-btn" href="#coming-soon">🎮 Interactive demo (coming soon)</a>
</div>

TOPAS: Textbooks to Proactive Agentic Systems
======

Modern LLMs are excellent at generating locally coherent replies, but they remain fundamentally **reactive** in long dialogues: they do not deliberately shape the interaction toward a long-term goal. This is most visible in subjective, high-stakes domains — **psychotherapy**, **persuasion**, **legal advocacy** — where an agent must anticipate how the user's state will evolve, track context across hundreds of turns, and decide *what to address and when*.

Prior work takes one of three routes. Prompting and token-level RL fine-tuning leave the strategy *implicit* and drift on long horizons. Expert-designed planners add explicit structure but are costly to engineer. Recent hierarchical RL methods learn free-form plans from task reward alone, but struggle in domains with no automatic verifier and under-represented critical situations (e.g., a client in acute crisis). The decision structure is therefore either **absent**, **hand-specified**, or **learned from unreliable rewards**.

<figure class="topas-fig">
  <img src="{{ '/images/projects/topas-figure2-positioning.png' | relative_url }}"
       alt="Positioning TOPAS in the literature of long-horizon dialogue planning with LLMs. Implicit-strategy methods (prompting, RL fine-tuning) leave planning to the dialogue LLM. Explicit, handcrafted methods add a planner over a hand-designed MDP. Explicit, learned methods generate free-form subgoals end-to-end. TOPAS instead extracts a hierarchical MDP, a memory ontology, and a user-state space from domain textbooks, and trains planner and memory-retrieval policies with offline RL.">
  <figcaption>Positioning TOPAS in the long-horizon dialogue-planning literature. Rather than leaving strategy implicit or hand-designing / end-to-end learning it, TOPAS <em>extracts</em> the decision structure from domain textbooks.</figcaption>
</figure>

Key idea
------

We argue that strategic structure *need not be learned from scratch*: much of it is already encoded in **domain textbooks**. **TOPAS** automatically transforms instructional textbooks into an executable agentic system comprising:

- a **hierarchical planner** (options, micro-actions, states, reward rubrics) formalized as an option-based MDP;
- a **graph-based memory** whose ontology (nodes and relations) is grounded in the textbook; and
- a **user simulator** whose state schema reflects how real users' states are documented to evolve under each intervention.

Learning then shifts from *discovering which strategies exist* to *learning when and how to apply them* — reducing reliance on sparse rewards and incomplete interaction data.

<figure class="topas-fig">
  <img src="{{ '/images/projects/topas-figure5-cbt-structure.png' | relative_url }}"
       alt="Example of the symbolic planning substrate TOPAS extracts for the Cognitive Behavioural Therapy (CBT) domain: options (e.g., cognitive restructuring, core-belief restructuring) and their primitive techniques; option-level reward rubrics with success / progress / failure criteria; a planner state space with dimensions such as belief conviction, cognitive distortions, therapeutic alliance, and patient engagement; a memory ontology linking patient, automatic thoughts, core beliefs, life events, and mood; and a user simulator with static and dynamic state dimensions.">
  <figcaption>The symbolic planning substrate TOPAS extracts for Cognitive Behavioural Therapy — options, primitive techniques, reward rubrics, planner state dimensions, a memory ontology, and the user-state schema.</figcaption>
</figure>

Approach
------

TOPAS turns an unlabeled corpus of expert dialogues and a set of domain textbooks into a trained agent in three steps:

1. **Structure extraction.** A hierarchical, component-conditioned pipeline summarizes each chapter per target component (options, micro-actions, state dimensions, reward rubrics, memory ontology) and merges summaries within and across textbooks — every element linked back to its source.
2. **Structure-guided self-annotation.** Dialogue labeling is cast as **latent-trajectory inference** under the extracted structure, with uncertain labels refined through consensus across runs and targeted expert adjudication.
3. **Offline hierarchical RL.** The planner and memory-retrieval policies are trained over a *frozen* dialogue LLM, using textbook reward rubrics as dense **option-level rewards** — splitting long-horizon credit assignment into short option-level problems.

Results
------

TOPAS was evaluated on three benchmarks: **cognitive behavioural therapy (CBT) counselling**, **persuasion (P4G)**, and **Supreme Court oral advocacy (SCOA)**.

<figure class="topas-fig">
  <img src="{{ '/images/projects/topas-figure1-results.png' | relative_url }}"
       alt="TOPAS results: (a) goal success (CTRS score) vs. planning horizon up to 200 turns — TOPAS stays high while baselines degrade or stay low; (b) trainable parameters vs. training time — TOPAS uses ~0.02 billion parameters at ~2 hours, versus 8 billion and 6–14+ hours for baselines; (c) clinician-rated CTRS bar chart where TOPAS scores highest at 3.80.">
  <figcaption>TOPAS sustains its goal-success advantage over 200-turn sessions (a), uses ~0.3% of the trainable parameters of token-level RL baselines and trains 3–7× faster (b), and receives the highest clinician-rated CTRS scores in a user study (c).</figcaption>
</figure>

- **+24.8% goal success** on counselling and **+3.7%** on persuasion over the state-of-the-art baseline, with head-to-head wins against three of four baselines in legal advocacy.
- **Sustained performance over 200-turn sessions**, while prompting, token-level RL, and hierarchical-RL baselines degrade or collapse.
- **~99.7% fewer trainable parameters** and **3–7× less training time** than token-level RL baselines.
- **Preferred by clinicians.** In a user study with 9 clinicians role-playing patients, TOPAS received the highest clinician-rated CTRS scores — on par with a variant using a hand-designed planner.
- **Robust to known long-horizon failure modes**: it does not collapse onto a few actions, repeat interventions, or drift away from the expert action-space distribution.

*This work prioritizes safety and human oversight; it is intended to augment, not replace, trained professionals.*

Reference
======

Mohamed Khelifi, Saif Daoud, Leena Babiker, Sami Ouanes, Mohammad Raza, **Safa Messaoud**. [*From Textbooks to Proactive Agentic Systems: Scaling Long-Horizon Planning via Automated Agentic System Construction*](https://openreview.net/pdf?id=aFUiBkQyPD). *ICLR 2027.* Also selected as a **spotlight** at the **REALM workshop (EMNLP 2026)**.
