---
title: "Interesting Notes from The Book of Why (Pearl)"
date: 2026-11-06
category: causality
series: "Causality and ML"
description: ""
---

# Introduction

This is a compilation of interesting points (to me) from Judea Pearl and Dana McKenzie's book, 'The Book of Why', followed by thoughts by me on each of them. 
- 'Causal models are narratives'

- 'It is useless to ask for the causes of things unless you can imagine their concequences. Conversely, you cannot claim that Eve caused you to eat from the tree unless you can imagine a world in which, counter to facts, she did not hand you the apple' (page 25)
The associated text also argues that the rise of the sapiens is due to the ability of 'imagining', which also leads to use the tool 'planning'.

- 'Modularity is a key feature of causal models' (regarding the causal mental models of the world, possessed by the (early) humans.)' (page 26)
**One question that came to my mind was - what if we had to evalaute everything (not modular). First, I think this modularity comes from the principle of independence (?). I think then this would be somewhat similar to working in the association/seeing level (such as deep learning model for example retraining). But this will be very different to the model retraining obviously**

- We think of a casue as asomething that makes a difference, and the difference it makes must be a diffference from what would have happened without it' - David Lewis. (a definition of counterfactual)

- 'The ladder of causation' and the examples for it.
**I think this is one of the most famous parts from the book. The following question(s) came to me; 1. Is it possible to skip rungs of the ladder? or is it a sequence that must be respected in order to reach rung 3? It is mentioned that babies learn their world (a causal model) through interventions. 2. This also connectes to a later example, of honking horn to a (potentially) drunk man. Yes, a self-driving car may not understand by itself that the response may differ from a normal situations. But a human driver may. This remind me the arguement that human brain is Bayesian. While this is hard to model as a simple Bayesin equation, let us assume that the Pr(danger|human) is the one that the brain tries to calculate (posterior), and high value of that triggers an action. Pr(human|danger)*Pr(danger)/Pr(human). If it is a less-experienced driver (who has not encountered drunk people on the road, so does not have much prev. evidence about Pr(human|danger)), but focused, then they might draw from other knowledge (drunk people are less responsive -> increases danger) thus needs causal knowledge (So, I guess it may not be only a Bayesian brain, but a causal model). If it is a experienced driver, and encountered drunk people already, they would rely on association. As for the 1st question, then I think we always do not need to respect the sequence of the ladder (obviously, going to rung2 would be disastrous in this scenario) but can draw from our memory/knowledge (or perhaps it is the case that at that point the driver has gone thourgh enough rung2 operations such as learning, taking driving exam etc.). Because, I also think that counterfactual comes into play here; the driver would also reason 'what-if I disregard the drunk person?', if that question answers as 'possible accident' and then only it would strengthen their decision to take an action differently.**

- 'Without the causal model, we cannot go from rung one to rung two'
**It was already mentioned earlier, that the causal model comes first and then the data. Because the statistical estimands for the causal queries we make, can accurately be derermined when a causal model is present only. This means the causal model must be there at rung2 ideally. Or else, we need data from interventions**