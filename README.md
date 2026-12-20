# SABRE: Selection-Aware Boundary Rollout Estimation for Process Reward Model Training

Jing Luo, Yuanyuan Sun, Hao-chen Sun, Guokai Lin, and Hongfei Lin

Dalian University of Technology

**Accepted at AAAI-27 (Main Track)**

- **Technical report** · Coming soon
- **Code** · Coming soon

## Overview

SABRE trains a process reward model to score candidate steps during mathematical reasoning. A step's value depends on which language model continues it and how often that model reaches a correct final answer.

To build supervision, SABRE samples more continuations for candidates near the boundary between the top *K* steps that search would keep and the remaining candidates. It trains on the number of successful continuations and the total number sampled, and applies a ranking loss to pairs whose ordering is supported by the estimated intervals. At inference, the trained model scores each candidate in a single forward pass.

## Results

On MATH-500, SABRE improves final-answer accuracy by **1.1–2.6 percentage points** over the strongest public process reward model tested for each of five target generators. The paper also evaluates how supervision from MATH transfers to AIME 2024 and AIME 2025.
