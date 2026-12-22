---
title: "Data Schedules and Learning Rate Schedules Should Be Designed Together"
collection: publications
category: conferences
permalink: /publication/data-and-learning-rate-schedules
excerpt: "Learning-rate schedules can reverse the ranking of data schedules under fixed compute and mid-training token budgets."
date: 2026-10-21
year: 2027
venue: "Preprint"
submitted_to: "ICLR 2027"
authors: "Haodong Wen, Kairong Luo, Tingkai Yan, Wenguang Chen, Kaifeng Lyu"
co_first_authors:
  - Haodong Wen
  - Kairong Luo
  - Tingkai Yan
highlight: "ICLR 2027"
summary: "Changing the learning-rate schedule can reverse which data schedule works best, even at fixed compute and mid-training token budgets."
topic: "Data & optimization"
links:
  - label: "OpenReview"
    url: "https://openreview.net/forum?id=63OoLgC19E"
  - label: "arXiv"
    url: "https://arxiv.org/abs/2610.29348"
paperurl: "https://arxiv.org/pdf/2610.29348"
citation: "Haodong Wen, Kairong Luo, Tingkai Yan, Wenguang Chen, and Kaifeng Lyu. (2026). &quot;Data Schedules and Learning Rate Schedules Should Be Designed Together.&quot; <i>arXiv:2610.29348</i>."
header:
  teaser: research/data-lr-schedule-coupling.png
featured: true
featured_order: 1.1
teaser_caption: "Data × learning rate · Fig. 1"
teaser_alt: "With compute and mid-training data budgets fixed, learning-rate decay and constant learning rates favor different data schedules."
---

At fixed training compute and mid-training token budgets, this work compares schedules for transitioning from broad pretraining data to higher-value mid-training data. Experiments on dense and MoE models show that changing only the learning-rate schedule can reverse the ranking of data schedules.

A theoretical model explains the coupling, while controlled ablations study how to coordinate the introduction of mid-training data with the timing of learning-rate decay.
