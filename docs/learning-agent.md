---
title: "A correspondence between learning in token space vs parameter space:"
author: "Peter McHale (@peter_t_mchale)"
source: "https://x.com/peter_t_mchale/status/2116657330754580829"
published: 2026-10-31
saved: 2026-11-08
updated: 2026-11-28
type: thread
tags: [x, thread]
---

# A correspondence between learning in token space vs parameter space:

**Author:** Peter McHale ([@peter_t_mchale](https://x.com/peter_t_mchale))  
**Date:** October 31, 2026 at 04:23 PM  
**Updated:** November 28, 2026<br>
**Source:** https://x.com/peter_t_mchale/status/2116657330754580829

---

**1/18**

A correspondence between learning in token space vs parameter space:

![Image 1](https://pbs.twimg.com/media/HV_gOuXasAAj9YA.png?name=orig)

---

**2/18**

Deep learning requires big data because the feedback signal is weak (a scalar carries little information) and the system knows nothing prior to learning.

---

**3/18**

Explanation-based learning (EBL) can be achieved with small data because the feedback signal is strong (text can be rich and carry a lot of information), which is due to the fact that the system has a pre-existing model of the world (the LLM).

---

**4/18**

Sources:  
Original EBL (1986): https://link.springer.com/article/10.1007/BF00116250  
Using LLMs to construct explanations (2025): https://youtu.be/8oQQu5e22Sk?si=E9m_oYa-MjMipikJ&t=1349

---

**5/18**

Sources (cont.):   
Prompt learning (2025): https://www.youtube.com/watch?v=pP_dSNz_EdQ

---

**6/18**

Just like learning in parameter space, learning in token space requires contact with reality (the y_i variable).

---

**7/18**

That implies some interface with users that enables the system to determine what worked and what didn't. In this way tacit knowledge locked in the mind of the user flows into structured memory in the AI system.

---

**8/18**

Sources (cont.):   
Github CoPilot Automations https://github.blog/changelog/2026-10-28-copilot-automations-now-learn-from-outcomes-and-self-improve/

---

**9/18**

In Russel & Norvig's textbook (4th global ed 2022), their "performance element" equates to my "actor", their  
"learning element" equates to my "distiller", and   
their "changes" arrow equates to my "update_actor_with_distilled_lesson".

![Image 1](https://pbs.twimg.com/media/HWfFCVCaEAAUMmJ.jpg?name=orig)

---

<a id="problem-generator"></a>

**10/18**

Additionally, they have a "problem generator" element that is very similar to the "automatic curriculum" of Voyager (https://arxiv.org/abs/2305.16291)

---

**11/18**

... which you might call a "research agenda" in the context of scientific research.

---

**12/18**

When the elements of Russell & Norvig's "learning agent" are "neural calls", it becomes an example of Sumit Gulwani's "neurosymbolic script" (19m, https://vod.video.cornell.edu/id/1_1mqdu9e5)  Also see high-level summary at https://www.linkedin.com/posts/sumit-gulwani_neurosymbolicai-agenticai-programsynthesis-share-7514045265604079617-WuQV

---

**13/18**

![Image 1](https://pbs.twimg.com/media/HWnTsrubIAAM5Vh.jpg?name=orig)

---

**14/18**

Following Gulwani, comp. biologists who use coding agents to solve novel problems (Mars rover) could distill their analyses into tools (the Tesla) comprising LLM calls where flexibility is still required and classical symbolic code for speed & determinism.

---

**15/18**

Gulwani calls that distillation process "compilation" into a neurosymbolic script: https://arxiv.org/pdf/2610.33876 and contrasts it with distillation into a natural-language skill.

[Original post](https://x.com/peter_t_mchale/status/2123832141423538303) · November 20, 2026

---

**16/18**

Sources (cont):
[Knowledge-Centric Self-Improvement](https://recursive-knowledge.github.io/knowledge-centric-self-improvement/)

[Original post](https://x.com/peter_t_mchale/status/2126739412939845673) · November 28, 2026

---

**17/18**

Emil Eifrem's [Thinner Agents on a Smarter Substrate](https://www.youtube.com/watch?v=VGN22pPpb-8) puts shared concepts, data-source mappings, and execution outcomes beneath agents. LabLoop follows a similar direction: fixed model weights, with reusable code and evidence-linked hypotheses accumulating across analyses. Its actor → critic → distiller loop turns outcomes into proposed tests. A next step is to use those records to guide method selection, while keeping successful execution distinct from scientific validation.


---

**18/18**

[Backpass](https://github.com/kunchenguid/backpass) improves how an agent works; LabLoop preserves and tests what an agent learns about a research problem. Both learn through external memory. Backpass updates instructions and skills; LabLoop accumulates code, evidence, and hypotheses for later testing.
