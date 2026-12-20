---
title: When is it worth trying something new?
date: 2026-12-20
topic: Online learning
description: A restaurant example explains exploration and why it gets harder when there are millions of choices.
---

Imagine you order dinner from the same neighborhood each Friday. One restaurant is reliably good. A new place has opened, and you could try it this week. If it’s worse, you’re out one dinner. If it’s better, you’ve found a place worth visiting again.

A multi-armed bandit captures that trade-off. You choose one option and observe its outcome. Each choice has a payoff today and can change what you know for tomorrow. The value of learning something new depends partly on how many decisions you still have to make.

## What can one choice tell you?

Suppose you’re choosing routes through a network. If you only get the total travel time, you learn about the route you took. If you can also measure the time on each road segment, you can update your estimates for other routes that use those segments. A single trip can inform several choices. That’s the idea behind the side observations in [UCB-LP-A]({{ '/research/ucb-lp-a/' | relative_url }}).

## What if you can barely scratch the surface?

Now imagine choosing a slate of five movies to recommend. Even a modest catalog can produce millions of slates. If you get a few thousand chances to recommend something, a strategy that tries every slate once would spend its entire budget on first attempts.

A generative model offers another way to propose slates. It can learn patterns from the combinations that have already received feedback and suggest new ones. But it still has to decide where to search. Focusing near a good slate may yield better proposals quickly. Searching more widely may uncover combinations the model would otherwise miss. [ARC-GO]({{ '/research/arc-go/' | relative_url }}) studies how to make that choice as feedback comes in.

The question I keep coming back to is what a single query should accomplish. Sometimes it should confirm that a promising choice really is good. Sometimes it should teach the model enough to propose something better on the next round.
