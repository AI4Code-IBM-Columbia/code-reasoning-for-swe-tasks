# Code Reasoning for Software Engineering Tasks: A Survey and A Call to Action

This repository contains the survey paper "Code Reasoning for Software Engineering Tasks: A Survey and A Call to Action" (accepted at TMLR, 2026). [[OpenReview]](https://openreview.net/forum?id=zZa3u6LKwO)

## Abstract

The rise of large language models (LLMs) has led to dramatic improvements across a wide range of natural language tasks. Their performance on certain tasks can be further enhanced by incorporating test-time reasoning techniques. These inference-time advances have been adopted into the code domain, enabling complex software engineering (SWE) tasks such as code generation, test generation and issue resolution. However, the impact of different reasoning techniques on code-centric SWE tasks has not been systematically explored. In this work, we survey code reasoning techniques that underpin these capabilities, with a focus on test-time compute and inference-time reasoning paradigms. We examine a variety of code-specific reasoning methods and progressively build up to SWE agents, which combine planning, tool use, and multi-step interaction. We also compare the impact of different techniques on coding tasks, highlighting their relative importance and outlining open challenges and future research directions. Across commonly used models and benchmarks, we find that approaches exploiting code-specific signals (e.g., structure and execution feedback) are frequently associated with improved performance, motivating a dedicated study of code reasoning beyond natural-language reasoning.

Our contributions are: (1) to the best of our knowledge, the first dedicated survey of code reasoning for SWE tasks, highlighting overarching reasoning strategies, hybrid methods, and agentic approaches; (2) a taxonomy of inference-time techniques used to drive code reasoning, accompanied by a curated set of under-explored benchmarks with high potential for SWE evaluation; (3) a comparative analysis of reasoning design patterns across commonly used models and benchmarks; and (4) a synthesis of gaps in current methods and evaluation practices, identifying under-explored areas and concrete opportunities for future research.

## Overview

![Overview](paper/figures/fig-1.png)

## Survey Methodology

![Figure 2: Survey methodology](paper/figures/fig-2.png)

## Taxonomy

This survey organizes code reasoning research along two axes: **Techniques** and **Tasks**.

![Figure 3: Code Reasoning Taxonomy](paper/figures/fig-3.png)

### Hybrid Approaches

Many state-of-the-art approaches combine multiple reasoning techniques:

![Table 2: Hybrid Approaches - Techniques Used](paper/figures/tab-2.png)

### Code Reasoning Techniques

#### 1. Code Chain-of-Thought (CoT) §4.1

**Plan CoT**
- [PlanSearch](https://arxiv.org/abs/2409.03733) - Wang et al., 2024a
- [Self-Planning](https://doi.org/10.1145/3695991) - Jiang et al., 2024b
- [ClarifyGPT](https://arxiv.org/abs/2310.10996) - Mu et al., 2023

**Code-Structure CoT**
- [SCoT (Structured Chain-of-Thought)](https://arxiv.org/abs/2504.10178) - Li et al., 2025b
- [MoT (Modularization-of-Thought)](https://arxiv.org/abs/2503.12483) - Pan & Zhang, 2025
- [CodeChain](https://arxiv.org/abs/2310.08992) - Le et al., 2023
- [CGO (Chain of Grounded Objectives)](https://arxiv.org/abs/2501.13978) - Yeo et al., 2025
- [VisualCoder](https://aclanthology.org/2025.findings-naacl.197/) - Chi et al., 2025

**Training with CoT**
- [UniCoder](https://arxiv.org/abs/2406.16441) - Sun et al., 2024b
- [COTTON](https://arxiv.org/abs/2412.20367) - Yang et al., 2024a
- [MSCoT (Multi-language Structured CoT)](https://arxiv.org/abs/2504.10178) - Jin et al., 2025
- [SemCoder](https://proceedings.neurips.cc/paper_files/paper/2024) - Ding et al., 2024b
- [ChainCoder](https://arxiv.org/abs/2305.00909) - Zheng et al., 2023

#### 2. Self-Refinement §4.2

**Execution Reflection**
- [Self-Debugging](https://openreview.net/forum?id=KuPixIqPiq) - Chen et al., 2024c
- [CodeCoT](https://arxiv.org/abs/2308.08784) - Huang et al., 2023
- [AlphaCodium](https://arxiv.org/abs/2401.08500) - Ridnik et al., 2024
- [Revisiting Self-Debugging](https://arxiv.org/abs/2501.12793) - Chen et al., 2025b
- [µFix (Misunderstanding Fixing)](https://doi.org/10.1109/ICSE55347.2025.00108) - Tian et al., 2025

**Training with Feedback**
- [LEVER (Learning to Verify)](https://proceedings.mlr.press/v202/ni23a.html) - Ni et al., 2023
- [RLTF (Reinforcement Learning from Unit Test Feedback)](https://arxiv.org/abs/2307.04349) - Liu et al., 2023
- [CYCLE](https://doi.org/10.1145/3689992) - Ding et al., 2024a
- [LeDex](https://arxiv.org/abs/2405.18649) - Jiang et al., 2025

**Automated Test Generation**
- [UTGEN](https://arxiv.org/abs/2502.01619) - Prasad et al., 2025
- [AceCoder](https://arxiv.org/abs/2502.01718) - Zeng et al., 2025
- [DSTC (Direct Preference Learning)](https://arxiv.org/abs/2411.13611) - Liu et al., 2024b
- [ASTER](https://arxiv.org/abs/2409.03093) - Pan et al., 2025

#### 3. Inference Scaling §4.3

**Sampling**
- [AlphaCode](https://doi.org/10.1126/science.abq1158) - Li et al., 2022a
- [REx (Repair with Thompson Sampling)](https://proceedings.neurips.cc/paper_files/paper/2024) - Tang et al., 2024
- [S* (Test-time Scaling)](https://arxiv.org/abs/2502.14382) - Li et al., 2025a
- [CodeTree](https://arxiv.org/abs/2411.04329) - Li et al., 2024
- [Tree-of-Code](https://arxiv.org/abs/2412.14212) - Ni et al., 2024

**Search**
- [ToT (Tree-of-Thoughts)](https://arxiv.org/abs/2305.10601) - Yao et al., 2023
- [GToT (Guided Tree-of-Thought)](https://arxiv.org/abs/2305.08291) - Long, 2023
- [ORPS (Outcome-Refining Process Supervision)](https://arxiv.org/abs/2412.15118) - Yu et al., 2024
- [SWE-Search](https://arxiv.org/abs/2410.20285) - Antoniades et al., 2024

#### 4. SWE Agents §4.4

**Workflow**
- [Agentless](https://arxiv.org/abs/2407.01489) - Xia et al., 2024
- [AutoCodeRover](https://dl.acm.org/doi/10.1145/3650212.3680384) - Zhang et al., 2024b

**Agent Optimization**
- [SWE-Agent](https://arxiv.org/abs/2405.15793) - Yang et al., 2024b
- [CodeAct](https://arxiv.org/abs/2402.01030) - Wang et al., 2024c
- [MASAI (Modular Architecture for SWE AI)](https://arxiv.org/abs/2406.11638) - Arora et al., 2024
- [CodeR](https://arxiv.org/abs/2406.01304) - Chen et al., 2024a
- [PairCoder](https://arxiv.org/abs/2409.03733) - Zhang et al., 2024a
- [HyperAgent](https://arxiv.org/abs/2409.16299) - Phan et al., 2024
- [AgileCoder](https://arxiv.org/abs/2406.11912) - Nguyen et al., 2024
- [OpenHands](https://openreview.net/forum?id=OpenHands2024) - Wang et al., 2024e

**Training with Trajectory**
- [Lingma SWE-GPT](https://arxiv.org/abs/2411.00622) - Ma et al., 2024
- [SWE-Gym](https://arxiv.org/abs/2412.21139) - Pan et al., 2024
- [SWE-Fixer](https://arxiv.org/abs/2501.05040) - Xie et al., 2025
- [SWE-RL](https://arxiv.org/abs/2502.18449) - Wei et al., 2025

### Tasks & Benchmarks

#### Code Generation §5.1
- [HumanEval (HE)](https://arxiv.org/abs/2107.03374) - Chen et al., 2021a
- [MBPP (Mostly Basic Programming Problems)](https://arxiv.org/abs/2108.07732) - Austin et al., 2021
- [APPS](https://arxiv.org/abs/2105.09938) - Hendrycks et al., 2021b
- [CodeContests](https://doi.org/10.1126/science.abq1158) - Li et al., 2022b
- [LiveCodeBench (LCB)](https://arxiv.org/abs/2403.07974) - Jain et al., 2024
- [BigCodeBench](https://arxiv.org/abs/2406.15877) - Zhuo et al., 2025
- [HumanEvalPack](https://arxiv.org/abs/2308.07124) - Muennighoff et al., 2023
- [Spider (Text-to-SQL)](https://aclanthology.org/D18-1425/) - Yu et al., 2018; Lei et al., 2025
- [CRUXEval](https://arxiv.org/abs/2401.03065) - Gu et al., 2024
- [ConvCodeBench](https://arxiv.org/abs/2502.19852) - Han et al., 2025

#### Test Generation §5.2
- [TestEval](https://aclanthology.org/2025.findings-naacl.197/) - Wang et al., 2025
- [SWT-Bench](https://arxiv.org/abs/2406.12952) - Mündler et al., 2025
- [Otter / TDD-Bench](https://arxiv.org/abs/2502.05368) - Ahmed et al., 2025

#### Issue Resolution §5.3
- [SWE-Bench](https://arxiv.org/abs/2310.06770) - Jimenez et al., 2024a
- [SWE-Bench Multimodal](https://arxiv.org/abs/2410.03859) - Yang et al., 2024c
- [Multi-SWE-Bench](https://arxiv.org/abs/2504.02605) - Zan et al., 2025
- [SWE-PolyBench](https://arxiv.org/abs/2504.08703) - Rashid et al., 2025
- [M3ToolEval](https://arxiv.org/abs/2402.01030) - Wang et al., 2024d

#### Reasoning and Understanding §5.4
- [CodeMind](https://arxiv.org/abs/2402.09664) - Liu et al., 2024a
- [ReEval](https://doi.org/10.1109/ICSE55347.2025.00012) - Chen et al., 2025a
- [ExeRScope](https://arxiv.org/abs/2501.18482) - Liu & Jabbarvand, 2025
- [CodeMMLU](https://arxiv.org/abs/2410.01999) - Manh et al., 2025

## Key Findings

**Observation 1:** Reported results across several studies suggest that structure-aware CoT strategies can outperform planning-based CoT strategies in some code generation benchmarks.

**Observation 2:** Reported results across several studies suggest that modular CoT techniques can outperform other structure-aware and plan-based CoT approaches in some code generation benchmarks.

**Observation 3:** Reported results across several studies suggest that execution-aware strategies can outperform Code CoT based methods in some code generation benchmarks.

**Observation 4:** Reported results across several studies suggest that approaches that integrate inference scaling can outperform CoT-dominant strategies in some code generation benchmarks.

**Observation 5:** Reported results across several studies suggest that orchestrating multiple reasoning techniques through agentic scaffolding can outperform single-strategy approaches in some code generation benchmarks.

**Observation 6:** Reported results across several studies suggest that integrating search-based inference scaling within agentic frameworks can achieve state-of-the-art performance on some code generation and issue resolution benchmarks.

## Call to Actions (Future Directions)

🎯 **CTA-1:** Deeper research on code structure and its impact on code tasks will help confirm hypotheses such as: (1) CoT helps by chaining concepts through intermediate topics; (2) code's structured syntax makes primitives (branches, loops, functions) highly local in training data, sharpening probability estimates; (3) modular structures amplify this effect. Validating these may lead to further improvements.

🎯 **CTA-2:** Future work should investigate Code CoT approaches that consider other programming paradigms and software design principles for code tasks.

🎯 **CTA-3:** Future work should explore combining inference scaling with code-structure based CoT approaches.

🎯 **CTA-4:** Future work should investigate whether execution serves as a deterministic check that mitigates model rigidity by filtering bad chains and reducing variance. Understanding this mechanism could inform better training data construction and guide the development of more effective search-based inference scaling techniques.

🎯 **CTA-5:** Future work should extend self-refinement approaches beyond unit tests to incorporate software quality metrics (e.g., efficiency, security, maintainability, scalability) and integration testing as feedback mechanisms.

🎯 **CTA-6:** Incorporating a structured way to analyze errors in agents can help them overcome repetitions of the same error, find alternative methods to solve a given step, avoiding waste of resources and increasing their ability to find a solution.

🎯 **CTA-7:** Future work should develop error recovery benchmarks that evaluate agents' ability to recover from both self-induced and injected mistakes, measuring category-wise recovery rates and latency costs.

🎯 **CTA-8:** Despite progress on agents' benchmark development, there remains a gap in specific tool-use benchmarks tailored to SWE agents which targets the challenge of system orchestration; benchmarks that explicitly target complex issues that agents consistently fail on, and benchmarks, and techniques, that emphasize the specific components of agent decision-making that are most predictive of successful outcomes. All those are areas where future research should focus on to advance the understanding and performance of Agentic solutions.

## Citation

```bibtex
@article{codeReasoningSurvey2026,
  title={Code Reasoning for Software Engineering Tasks: A Survey and A Call to Action},
  author={Saurabh Pujar and Ira Ceka and Irene Manotas and Gail Kaiser and Baishakhi Ray and Shyam Ramji},
  journal={Transactions on Machine Learning Research (TMLR)},
  year={2026},
  url={https://openreview.net/forum?id=zZa3u6LKwO}
}
```
