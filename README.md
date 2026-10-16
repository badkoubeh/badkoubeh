# Babak Badkoubeh

**RL engineer · robustness evaluation for open-weight driving and robotics policies**

I work on reinforcement learning post-training, and I build open measurement tools that answer a question the field doesn't currently report: **where does this model break, and how confident are we in that number?** Not an accuracy-versus-severity curve — a failure threshold in real sensor units, with a confidence interval, on hardware a single developer can afford.

🌐 **[badkoubeh.github.io](https://badkoubeh.github.io)** · [Research](https://badkoubeh.github.io/research/) · [Now](https://badkoubeh.github.io/now/) · [LinkedIn](https://www.linkedin.com/in/babakbadkoubeh)

### Projects

- **[robustmargin](https://github.com/robustmargin/robustmargin)** — model-agnostic dose-response threshold estimation: σ\* with profile-likelihood and Fieller intervals, right-censoring handled. No GPU, no ML dependency.
- **marginbench** *(in development)* — an open-loop robustness report card for open-weight driving policies, with degradation axes calibrated to IMU and GNSS datasheets.
- **[zeta-bench](https://github.com/badkoubeh/zeta-bench)** — a reproducible robustness benchmark for RL, MPC, LQR, world-model, and PID controllers across a physics-grounded disturbance matrix.

### The open question I'm working toward

Does RL post-training actually widen a policy's robustness margin — or improve the average case while pushing failures into the tail? First application: reasoning–action consistency in NVIDIA Alpamayo.

### Interests

RL post-training · robustness margins · reward design · dose-response & threshold estimation · vision-language-action models · sensor-degradation modelling · control systems
