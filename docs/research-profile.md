# Ashutosh Soni · Research profile

## One sentence

I develop machine learning algorithms that learn what to try next when feedback is limited and testing every option is impractical.

## Research summary

I’m a PhD student in Electrical and Computer Engineering at The Ohio State University. I came to research through a broad interest in machine learning. Studying reinforcement learning and online learning drew me to sequential decision-making, where each choice can shape what a system learns next. My PhD focuses on multi-armed bandits and generative models that guide exploration when feedback is limited and there are too many options to test. I design exploration policies, analyze their cumulative regret, and evaluate them in simulations.

My earlier work asked how to reuse limited information. **BeST** ranks pretrained classifiers for a new task using a small labeled dataset, avoiding the cost of fitting a transfer model for every candidate. **UCB-LP-A** uses linear programming to coordinate exploration when available actions change and one choice reveals information about several others. **ARC-GO** learns to propose promising actions with discrete diffusion or flow matching and adapts where it samples as rewards come in. In simulations with deterministic rewards, it reduced final mean cumulative regret by 13–45% relative to the corresponding unconditioned generators.

I’m now studying how to plan exploration over a fixed budget. With exact rewards, a query that earns less now may still be worthwhile if what it reveals improves future proposals, including in other regions. The goal is to bound the gap to the best adaptive planner using the same sampler and budget.

My main research direction is extending this approach to noisy rewards. I’m studying how to divide one budget among discovering new actions, remeasuring promising candidates, and choosing the best-supported option so far. The proposed approach uses discrete flow matching to generate candidates and confidence bounds to guide remeasurement and selection. I aim to quantify how proposal quality and reward uncertainty affect cumulative regret.

## Headline and keywords

### Headline

PhD Researcher | Machine Learning, Reinforcement Learning & Online Learning

### Keywords

Machine learning · Reinforcement learning · Online learning · Sequential decision-making · Multi-armed bandits · Generative models · Regret analysis · Discrete diffusion · Flow matching · Transfer learning

## Papers

[BeST](https://arxiv.org/abs/2501.10933) · [UCB-LP-A](https://arxiv.org/abs/2603.26647) · [ARC-GO](https://arxiv.org/abs/2612.28430)
