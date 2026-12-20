---
layout: research-project
title: Bandits with side observations
description: UCB-LP-A coordinates exploration across changing sets of available actions using network feedback.
permalink: /research/ucb-lp-a/
area: Online learning and networks
venue: WiOpt · 2026
portfolio_order: 2
summary: UCB-LP-A uses a linear program to share the cost of gathering information across changing sets of available actions.
paper_url: https://arxiv.org/abs/2603.26647
publisher_url: https://doi.org/10.23919/WiOpt71098.2026.11568170
bib_key: soni2026lp
figure:
  path: /assets/img/research/ucb-lp-a-regret.png
  width: 1500
  height: 639
  alt: On a logarithmic time axis, UCB-LP-A has the lowest expected regret at the final time among the four plotted policies.
  caption: "Simulation on a 1,000-user Facebook graph with modeled rewards and availability. UCB-LP-A (blue) has the lowest final regret among the methods shown."
---

## The problem

In network routing, choosing a path can reveal the delays of its individual links. Those measurements also help estimate the quality of other paths that share those links. When available paths change from round to round, the learner must decide how to gather useful observations through the paths it can actually choose.

## The approach

UCB-LP-A uses a linear program to plan how to cover the underlying observations across different availability sets. The policy shares measurements across sets and eliminates actions once the accumulated evidence is strong enough. It switches to independent exploration once exploring the surviving actions within each set is cheaper.

## What we found

We derive a gap-dependent regret bound whose coefficients depend on the observation graph and the probabilities of the availability sets. In the paper’s network and routing simulations, UCB-LP-A achieved lower cumulative regret than the tested baselines. The analysis assumes a known observation graph and known probabilities of the availability sets.
