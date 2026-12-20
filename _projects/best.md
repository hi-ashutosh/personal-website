---
layout: research-project
title: Source selection for transfer learning
description: BeST ranks pretrained classifiers for a target task with few labeled samples.
permalink: /research/best/
area: Transfer learning
venue: arXiv preprint · 2025
portfolio_order: 3
summary: BeST ranks pretrained classifiers for a new task using a small labeled dataset and the classifiers’ output probabilities.
paper_url: https://arxiv.org/abs/2501.10933
bib_key: soni2025best
figure:
  path: /assets/img/research/best-quantization.png
  width: 860
  height: 362
  alt: The output probabilities 0.1, 0.7, and 0.2 map to one bin in a grid with three levels per axis.
  caption: "BeST groups similar output probability vectors by quantizing them into bins. This example uses three classes and a quantization level of three."
---

## The problem

Fine-tuning every candidate source model is expensive. With few labeled examples from a new classification task, can a quick test identify which pretrained classifiers are worth transferring?

## The approach

BeST treats the candidate classifiers as black boxes. For each candidate, it quantizes output probabilities on the target examples, learns a simple label mapping for each bin, and scores that mapping on held-out examples. Choosing the quantization level by validation balances preserving information in the outputs against having enough examples in each bin.

## What we found

In experiments on MNIST, CIFAR-10, and Imagenette, BeST gave a fast way to rank candidate sources, with particularly good agreement among the most transferable models. The binary-case analysis explains why expected validation accuracy returns to chance when the bins become too fine and the labeled sample stays fixed.
