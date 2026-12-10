# Babak Badkoubeh

**Lead Applied Research Engineer** · AI safety research on the robustness of RL post-trained models: how RL post-training can make a model hold up in scenarios it never saw in its training data, and how to measure that with confidence intervals. Expertise in RL post-training, robustness evaluation and statistical threshold estimation, for any learned model or policy.

🌐 **[badkoubeh.github.io](https://badkoubeh.github.io)** · [Research](https://badkoubeh.github.io/research/) · [Now](https://badkoubeh.github.io/now/) · [LinkedIn](https://www.linkedin.com/in/babakbadkoubeh)

### About me

- **Now:** Lead Applied AI Engineer for the AI platform at Forge. I lead a team of AI engineers and drive the research engineering effort, including RL post-training and evaluation for agentic workflows.
- **Research:** As an independent project, I study the robustness of learned and RL post-trained models, and I'm turning this work into a research paper.
- **Collaboration:** I'm looking for research collaborators on RL post-training and model robustness.

### What my intuition is rooted in

My intuition for RL and robustness is rooted in the experience below. My interest in RL goes back to 2015, when deep RL was taking off, well before RL became central to how large models are trained.

- **Robust control (MSc, University of Calgary, 2016).** My thesis designed a robust controller for a thermodynamic system and used a learned policy to make the controller more robust, an approach I adapted from RL research papers of the time.
- **Reinforcement learning (University of Alberta, 2016–2020).** After my thesis defence I stayed close to the University of Alberta and Richard Sutton's work: I attended his workshops, talks and classes, and read his book and papers, while working full-time in industry.
- **Language models (Simon Fraser University, 2020–2022).** I went to SFU to study modern language models, LLMs and NLP.
- **Industry (since 2016).** I've built large-scale engineering systems in production while following RL research. RL has now moved from research labs into how models are trained, and I'm bringing that production experience and RL intuition back to RL post-training of LLMs.

### Research question

**Can RL post-training make a model robust to scenarios it never saw during training, and how do we measure whether it did?**

The idea is rooted in my control theory background, where a controller is designed against a model of the system and has to stay robust when the real system differs from it. World-model RL such as DreamerV3, which trains a policy inside a learned model of its environment, faces the same problem, and so do RL post-trained models meeting conditions they never saw in training.

Control engineers don't trust an imperfect model alone. They measure the *robustness margin*: how far conditions can degrade before the system fails. Learned models are usually reported differently, as accuracy under nominal conditions or at a few fixed perturbation levels. That says little about where a model breaks or whether training moved that point.

My approach:

1. **Measure.** Raise stress as a controlled dose (input noise, missing or misleading evidence, failing tools, pressure toward a shortcut). Then estimate the severity at which each model fails, with a confidence interval.
2. **Compare.** Post-train matched checkpoints under different reward designs, then test whether RL post-training widens the margin or only improves the average case while pushing failures into the tail.
3. **Improve.** Use the margin as a training signal and evaluation gate, so robustness is measured alongside capability and a training loop can't trade one for the other unnoticed.

A reward is a proxy, and a capable optimizer finds the gap between the proxy and what we meant. Robustness margins are one way to measure that gap.

### Projects

- **[robustmargin](https://github.com/robustmargin/robustmargin)**: a model-agnostic Python package for estimating robustness margins. It runs dose-response fits with profile-likelihood, delta and bootstrap intervals, compares two checkpoints with Fieller or log-delta ratio intervals, and reports censored bounds instead of invented numbers. No GPU and no ML framework needed. [PyPI](https://pypi.org/project/robustmargin/) · [DOI](https://doi.org/10.5281/zenodo.23585829)
- **marginbench** *(in development)*: a robustness report card for open-weight models. The first case study is NVIDIA's Alpamayo vision-language-action driving models, with degradation axes calibrated to IMU and GNSS datasheets.
- **[zeta-bench](https://github.com/badkoubeh/zeta-bench)**: a reproducible robustness benchmark for RL, MPC, LQR, world-model and PID controllers across a physics-grounded disturbance matrix.

### Interests

RL post-training · AI safety · robustness under distribution shift · generalization to unseen conditions · reward design & reward hacking · RL environments & verifiers · dose-response & threshold estimation · control theory · world models · vision-language-action models
