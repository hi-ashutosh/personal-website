---
layout: research-project
title: Generative sampling for large action spaces
description: ARC-GO uses discrete flow matching and diffusion to focus exploration in budget-limited bandit problems.
permalink: /research/arc-go/
area: Generative models and bandits
venue: arXiv preprint · 2026
portfolio_order: 1
summary: ARC-GO uses discrete flow matching or diffusion to propose actions, and adapts where it samples as reward feedback comes in.
paper_url: https://arxiv.org/abs/2612.28430
bib_key: soni2026arcgo
figure:
  path: /assets/img/research/arc-go-movielens.png
  width: 1400
  height: 657
  alt: On MovieLens, the cumulative regret curve for controlled generation stays below unconditioned generation, epsilon-greedy, and UCB1 through 5,000 online queries.
  caption: "MovieLens slate simulation with discrete flow matching. ARC-GO (blue) ends with about 13% lower mean cumulative regret than unconditioned generation at the same query budget."
---

## The problem

A five-movie recommendation slate is a single action. Even a modest catalog yields millions of possible slates, and a user provides feedback only on the slate they see. How can an algorithm find better actions when it can evaluate only a small fraction of the possibilities?

## The approach

ARC-GO learns a shared generator from actions it has evaluated, with higher-reward actions carrying more weight. At each round the policy chooses whether to sample across the full space or focus on a region around a promising action. It weighs the reward it has seen in a region against how well the model is expected to generate there. Fresh exploration provides opportunities to discover promising actions elsewhere.

## What we found

Across six comparisons pairing a generator with a benchmark, ARC-GO reduced mean cumulative regret at the final query by **13–45%** relative to the corresponding unconditioned generator. The experiments used deterministic rewards and a shared starting dataset. A finite-horizon analysis gives conditions on proposal quality and coverage under which regional sampling improves the global reference bound.
