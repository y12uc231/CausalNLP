# CausalNLP

A working bibliography on causal inference and natural language processing. It covers two directions of research — using interventions to understand language models and identifying causal relations expressed in text. The project is currently a reading list, with no package to install.

## Foundations

- Judea Pearl, [*Causality*](https://www.cambridge.org/core/books/causality/B0046844FAE10CBF274D4ACBDAEB5F5B), second edition, Cambridge University Press, 2009. ISBN 9781139643986.
- Jonas Peters, Dominik Janzing and Bernhard Schölkopf, [*Elements of Causal Inference — Foundations and Learning Algorithms*](https://mitpress.mit.edu/9780262037310/elements-of-causal-inference/).

## Which information does a model use?

| Research question | Reading |
| --- | --- |
| How do predictions change when a concept is controlled for? | [CausaLM — Causal Model Explanation Through Counterfactual Language Models](https://arxiv.org/abs/2005.13407) by Amir Feder, Nadav Oved, Uri Shalit and Roi Reichart |
| What changes when we remove information from a representation? | [Amnesic Probing — Behavioral Explanation with Amnesic Counterfactuals](https://arxiv.org/abs/2006.00995) by Yanai Elazar, Shauli Ravfogel, Alon Jacovi and Yoav Goldberg |
| Which model components mediate gender bias? | [Causal Mediation Analysis for Interpreting Neural NLP — The Case of Gender Bias](https://arxiv.org/abs/2004.12265) by Jesse Vig, Sebastian Gehrmann, Yonatan Belinkov, Sharon Qian, Daniel Nevo, Simas Sakenis, Jason Huang, Yaron Singer and Stuart Shieber |

## What causal relations does a text describe?

Start with [Automatic Extraction of Causal Relations from Natural Language Texts](https://arxiv.org/abs/1605.07895) for a survey of the task. Then read [Causal BERT](https://arxiv.org/abs/2012.05453) for an example of detecting relations between events in text.

## Where do shortcuts affect reasoning?

- [Counterfactual VQA — A Cause-Effect Look at Language Bias](https://arxiv.org/abs/2006.04315) examines how the wording of a question can influence a visual answer.
- [Improving Commonsense Causal Reasoning by Adversarial Training and Data Augmentation](https://arxiv.org/abs/2101.04966) studies how changing training examples affects causal reasoning.
