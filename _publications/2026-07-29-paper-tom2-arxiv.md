---
title: "Synchronizing Beliefs with Second-Order Theory-of-Mind in Human-Autonomy Teams (Extended Version)"
collection: publications
category: preprint
permalink: /publication/2026-07-29-paper-tom2-arxiv
excerpt: 'Second-order Theory-of-Mind for keeping a human teacher and robot learner in sync during preference learning'
date: 2026-07-29
venue: 'arXiv'
paperurl: 'https://doi.org/10.48550/arXiv.2608.11229'
bibtexurl: 'http://jmirenzi.github.io/files/bibtex/mirenzi2026synchronizingbeliefssecondordertheoryofmind.bib'
citation: 'Mirenzi, J., Admoni, H. (2026). Synchronizing Beliefs with Second-Order Theory-of-Mind in Human-Autonomy Teams (Extended Version). arXiv preprint arXiv:2608.11229. https://doi.org/10.48550/arXiv.2608.11229'
---
### Abstract
Comparative feedback, asking people which of two behaviors they prefer, has become a standard way to align robot and agent behavior with human intent when the reward itself cannot be specified directly. Preference-based reward learning typically casts the human teacher as a passive oracle answering learner-generated queries. We argue this forfeits the teacher's defining advantage: knowledge of the objective. A teacher who knows the target can construct training examples more efficiently than any learner-driven acquisition strategy, an advantage that widens as the reward's feature dimension grows. However, exploiting this advantage requires an accurate model of what the learner currently knows. We therefore recast preference learning as a human-autonomy team problem coupling two behavioral models: the teacher maintains a model of the learner to design an informative curriculum, and the learner maintains a second-order model of the teacher's model, emitting structured preference constraints (understanding statements) that keep the teacher's model of the learner synchronized. In simulation, an informed teacher outperforms learner-led selection; teacher-model drift under alternating teachers erodes this advantage; and understanding statements repair it, with second-order (ToM-2) statements outperforming mean-belief statements when the teacher's error about the learner is concentrated in a particular direction rather than spread evenly.

