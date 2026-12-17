---
title: "HarnessTTT: Learn to Optimize Harness at Test-Time for Scientific Discovery"
collection: publications
permalink: /publication/2026-10-12-HarnessTTT
date: 2027-01-01
venue: 'ICLR'
paperurl: 'https://openreview.net/forum?id=T4I5nd5qHf'
citation: "Yingzi Ma, Yulong Cao, Nanxi Li, Fang Wu, <b>Yizhe Zhang</b>, James Zou, Yejin Choi, Chaowei Xiao"
topics: ["coding-ai-scientist","code-llm-agents"]
description: "Learns agent harnesses from scientific-discovery feedback while keeping the executor frozen."
abstract: "Scientific discovery with language models requires finding the best valid solution within a finite computational budget. We study how feedback from this search can improve the procedure used to conduct it. We introduce HarnessTTT, a test-time learning framework that trains a harness proposer while keeping the executor frozen. The proposer generates executable harnesses comprising system prompts, reusable skills, tools, middleware, and execution controls. Each harness guides a budgeted discovery rollout, whose outcome provides feedback for updating the proposer. A discovery-oriented policy-gradient objective combines gap-normalized rewards, leave-one-out advantages (RLOO), and max-sharpening to favor high-performing proposals. Generated components are validated before execution, and the search retains the best valid solution and selected harnesses across rounds. Across thirteen discovery tasks in mathematics, systems, heuristic programming, astrodynamics, and biology, HarnessTTT with a frozen 9B executor improves on OpenEvolve with the same executor on all eleven benchmark tasks (e.g., from 1.17 to 2.635 on circle packing), improves on the discovery-fine-tuned Finch-9B by up to 92%, holds the best open-weight sub-10B result on nine, and reaches 0.380919 on Erdős minimum overlap, better than the best human reference of 0.380927. A frozen 27B executor improves on the 9B executor on eleven of thirteen tasks, and transferring the learned harnesses to larger executors matches or exceeds the strongest reported system of any backbone on eight of thirteen tasks and comes within 1% on four more. Together, these results show that harness search can itself be learned at test time: a trained proposer lets a small frozen executor search effectively, and the harnesses it finds carry over to stronger executors."
arxivurl: 'https://arxiv.org/abs/2610.17370'
---

[ICLR 2027 paper](https://openreview.net/forum?id=T4I5nd5qHf) | [arXiv preprint](https://arxiv.org/abs/2610.17370)

Recommended citation:
```bibtex
@inproceedings{harnessttt2027,
  title={HarnessTTT: Learn to Optimize Harness at Test-Time for Scientific Discovery},
  author={Yingzi Ma and Yulong Cao and Nanxi Li and Fang Wu and Yizhe Zhang and James Zou and Yejin Choi and Chaowei Xiao},
  booktitle={International Conference on Learning Representations},
  year={2027},
  url={https://openreview.net/forum?id=T4I5nd5qHf}
}
```
