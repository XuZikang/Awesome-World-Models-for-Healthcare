# 目录更新草稿

仅含全文证据支持的机器纳入建议。人工审核后，再同步年度目录与 By Topic；本程序不改写 README。

## SonoAtlasWorld: Anatomy-Grounded Ultrasound World Models for Wide-Range Scanning

年度：2026；主题：Medical Imaging and Radiology、Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **SonoAtlasWorld: Anatomy-Grounded Ultrasound World Models for Wide-Range Scanning**
  [[📝 Paper](https://arxiv.org/abs/2611.26867)]
  **Metadata:** `State: Anatomy` · `Dynamics: Action-conditioned + Mechanistic + Spatial/view + Temporal` · `Capability: Simulate + Forecast + Control` · `Assets: Paper only`
  > **Why it qualifies:** 论文具备医学超声扫描任务、持久解剖状态、学习生成器与确定性采样结合的混合动力学、40周期长程rollout及AFI/Dice/闭环策略等实现评估；满足纳入标准。
```

### 方法证据

- dynamics：Probe actions determine anatomical and acoustic visibility conditions for a causal ultrasound generator trained on clinical videos.
- evaluation：On 40 held-out 3D volumes, SonoAtlasWorld achieves liver and macro-organ AFI of 0.428 and 0.262
- medical：Acquiring standard anatomical planes is a central task in ultrasound scanning.
- rollout：We compare the short-rollout model (S) with its long-rollout-aligned variant (L) over 40 cycles
- state：A persistent 3D anatomical asset extracted from computed tomography (CT) anchors each scan to a specific anatomy.

[全文证据](https://arxiv.org/html/2611.26867v1)

## DreamFold: A World Model to efficiently generate protein folding pathways in the latent space.

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*Paper'26*) **DreamFold: A World Model to efficiently generate protein folding pathways in the latent space.**
  [[📝 Paper](https://europepmc.org/article/MED/42813590)]
  **Metadata:** `State: Molecule` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate + Plan` · `Assets: Paper only`
  > **Why it qualifies:** 论文提出面向蛋白质折叠的生成式世界模型：状态为蛋白构象，动作为二面角扰动，学习潜空间动作条件转移并由控制器迭代rollout，且与长时MD和实验数据做路径相似性评估，符合纳入标准。
```

### 方法证据

- dynamics：predict the next latent structure given the current latent structure and action
- evaluation：tested against long MD simulations, against other enhanced path sampling methods and against available experimental data
- medical：DreamFold, the first generative World Model to evolve a policy to compute protein folding pathways
- rollout：starting from randomly generated unfolded states s and using the trained controller and FFN to iteratively perform 100 steps
- state：encode the protein structure S (Φ, Ψ dihedrals and C α distances from native)

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13625212/fullTextXML)

## KineState-SWAM: A Surgical World Action Model with Explicit Kinematics and Causal Interaction Dynamics

年度：2026；主题：Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **KineState-SWAM: A Surgical World Action Model with Explicit Kinematics and Causal Interaction Dynamics**
  [[📝 Paper](https://arxiv.org/abs/2611.28871)]
  **Metadata:** `State: Procedure/Robot` · `Dynamics: Action-conditioned + Mechanistic + Spatial/view + Temporal` · `Capability: Forecast + Simulate + Control` · `Assets: Paper only`
  > **Why it qualifies:** 全文给出手术任务、持久交互状态、URDF运动学与学习式状态转移、跨窗口长时程rollout，并在dVRK-Chole5.2k上以视频和动作指标实现评估，满足建议纳入标准。
```

### 方法证据

- dynamics：Causal Interaction Dynamics recurrently updates the state through geometry-guided attention and motion-aligned feature transport
- evaluation：Experiments demonstrate improved action accuracy and video fidelity over evaluated baselines within matched action-conditioning settings.
- medical：5,255 videos spanning 17 surgical subtasks of robotic cholecystectomy
- rollout：the entire predicted chunk drives four state updates before the policy replans
- state：The recurrent interaction state captures history-dependent scene evolution

[全文证据](https://arxiv.org/html/2611.28871v1)

## Learning a patient world model for health system simulation in intensive care

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **Learning a patient world model for health system simulation in intensive care**
  [[📝 Paper](https://arxiv.org/abs/2611.08392)]
  **Metadata:** `State: Patient` · `Dynamics: Temporal + Event sequence` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文明确给出医疗运行任务、患者状态表示、学习式状态转移、十四天自回归推演以及在真实重症数据库上的实现与对照评估，满足纳入标准；但属观察性模拟研究，不能解读为因果性政策效果。
```

### 方法证据

- dynamics：sampled states and events are appended to the patient’s history before the next query
- evaluation：Extensive experiments show that our model matches task-fitted Markov and semi-Markov comparators in aggregate occupancy and directional responses
- medical：Taking intensive care unit (ICU) operations as a working example, we train the model on MIMIC-IV
- rollout：repeated sampling from a single patient’s anchor history generates alternative futures for that individual
- state：encodes irregular clinical records as sequences drawn from a structured vocabulary of physiological measurements

[全文证据](https://arxiv.org/html/2611.08392v1)

## PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos

年度：2026；主题：Surgical Simulation and Embodied Healthcare、Medical Imaging and Radiology

```markdown
- (*arXiv'26*) **PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos**
  [[📝 Paper](https://arxiv.org/abs/2612.04049)]
  **Metadata:** `State: Anatomy` · `Dynamics: Mechanistic + Temporal + Spatial/view` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 具备医学手术场景、显式解剖场景状态、学习式未来预测与MPM机理仿真，并报告材料预测、视频生成及仿真误差指标，满足纳入标准。
```

### 方法证据

- dynamics：depth and material maps condition a frozen video diffusion backbone for future prediction
- evaluation：reporting nRMSE and EPE against a reference MPM rollout
- medical：We evaluate PhysVerse on both surgical and general robotic video benchmarks.
- rollout：the reconstructed state supports deformable rollout under MPM
- state：The state consists of depth, dynamic Gaussian primitives, and dense material maps

[全文证据](https://arxiv.org/html/2612.04049v1)

## A world model for longitudinal health-trajectory prediction in older adults across multinational cohorts

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **A world model for longitudinal health-trajectory prediction in older adults across multinational cohorts**
  [[📝 Paper](https://arxiv.org/abs/2611.28175)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告了明确的医疗预测任务、患者状态表征、动作条件潜在转移、开环多步滚动，以及内部和外部队列的AUROC、风险分层与反事实动作模拟评估，符合纳入标准。
```

### 方法证据

- dynamics：the predictor propagates this latent state forward conditional on static characteristics, actions and elapsed time
- evaluation：AUROC values for mortality, ADL worsening and IADL worsening decreasing from 0.89, 0.93 and 0.93
- medical：evaluated for multi-horizon prediction of mortality and functional decline
- rollout：open-loop rollout is central to the world-model formulation
- state：capable of representing evolving health states and simulating their future trajectories

[全文证据](https://arxiv.org/html/2611.28175v1)

## QCC-WM: Linking Macro-State Dynamics and Visual Generation via Quotient Causal Construction

年度：2026；主题：Medical Imaging and Radiology

```markdown
- (*arXiv'26*) **QCC-WM: Linking Macro-State Dynamics and Visual Generation via Quotient Causal Construction**
  [[📝 Paper](https://arxiv.org/abs/2611.12353)]
  **Metadata:** `State: Medical image` · `Dynamics: Action-conditioned + Temporal + Spatial/view` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告了超声视频预测任务、宏观状态构建、动作条件递归转移、4/8/16步滚动生成及在US-VLA和Freehand US上的定量评估，满足纳入标准。
```

### 方法证据

- dynamics：Action-conditioned dynamics recursively predict content and motion states.
- evaluation：Comparative experiments on US-VLA and transfer experiments on Freehand US show improved ultrasound video prediction quality
- medical：action-conditioned ultrasound video prediction through short-window prediction and multi-step extrapolation
- rollout：recursively generate future observations in blocks of four frames
- state：construct macro-states that support action-conditioned prediction while preserving their connection to observation space

[全文证据](https://arxiv.org/html/2611.12353v1)

## From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling

年度：2026；主题：Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling**
  [[📝 Paper](https://arxiv.org/abs/2611.39936)]
  **Metadata:** `State: Anatomy` · `Dynamics: Action-conditioned + Temporal + Spatial/view` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文表明该工作面向手术视频，以器械动作为条件预测未来器械与组织点图并生成视频，包含28/80帧预测及21.33秒自回归rollout，并在体模和离体数据上定量评估，满足医学任务、状态建模、学习式动作条件动力学、运行式预测与实现评估等条件。
```

### 方法证据

- dynamics：learns coordinate refinements to capture how tissue reacts to instrument motion
- evaluation：Experiments demonstrate state-of-the-art video quality and instrument–tissue interaction fidelity on the evaluated benchmarks
- medical：Surgical world models predict future surgical observations from visual history and instrument actions
- rollout：continuous autoregressive multi-chunk rollout over 320 future frames, corresponding to 21.33 s
- state：combines future instrument geometry with historical tissue observations

[全文证据](https://arxiv.org/html/2611.39936v1)

## Building an Extracorporeal Membrane Oxygenation Digital Twin Using High-Resolution Patient Data: An Artificial Intelligence Model for Virtual Reality Simulation.

年度：2026；主题：Surgical Simulation and Embodied Healthcare、Longitudinal EHR and Clinical Trajectories

```markdown
- (*Paper'26*) **Building an Extracorporeal Membrane Oxygenation Digital Twin Using High-Resolution Patient Data: An Artificial Intelligence Model for Virtual Reality Simulation.**
  [[📝 Paper](https://europepmc.org/article/MED/41712754)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 具备明确的医学任务、患者生理状态表征、由设备设置驱动的学习型状态转移、VR实时推理滚动仿真，以及定量误差与专家评估；属生物医学数字孪生与仿真培训范畴。
```

### 方法证据

- dynamics：Model 1 predicts ECMO mechanical outputs (flow, pressures) from device settings (RPM, sweep gas flow)
- evaluation：Model performance was quantified using root mean squared error (RMSE), coefficient of determination
- medical：is a critical intervention in the management of severe cardiopulmonary failure
- rollout：deploy the resulting models for real-time inference in a VR training environment
- state：predicts patient vital signs responses (eg, blood pressure)

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13746011/fullTextXML)

## TWICE: Toward a digital twin of ICU patients with a generative event model for forecasting trajectories and simulating treatment response

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **TWICE: Toward a digital twin of ICU patients with a generative event model for forecasting trajectories and simulating treatment response**
  [[📝 Paper](https://arxiv.org/abs/2611.27028)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Event sequence + Temporal` · `Capability: Forecast + Simulate + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 论文具备明确ICU医疗任务、患者状态、基于EHR事件序列的学习式转移、50条未来轨迹采样与写入治疗后的反事实rollout，并报告19项任务及生成、轨迹、对照的已实施评估；虽单中心且靶点效应受混杂限制，仍符合suggest_include。
```

### 方法证据

- dynamics：The transformer is trained to predict each next token
- evaluation：TWICE matches the strongest of 144 supervised configurations on 19 ICU tasks on held-out patients
- medical：We evaluated it on clinical prediction tasks, generation fidelity, individual trajectories and counterfactual validation.
- rollout：TWICE samples 50 futures from the encounter up to
- state：digital twin of a patient in intensive care would forecast the patient’s course

[全文证据](https://arxiv.org/html/2611.27028v2)

## ICare-DT: a digital twin for continuous forecasting of intensive care patients

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **ICare-DT: a digital twin for continuous forecasting of intensive care patients**
  [[📝 Paper](https://arxiv.org/abs/2611.09712)]
  **Metadata:** `State: Patient` · `Dynamics: Temporal + Action-conditioned` · `Capability: Forecast + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告 ICU 连续预测任务、64 维患者状态、冻结 Transformer 的逐小时状态更新及测试集评估；治疗反应模块证据不足，但连续预测主线满足纳入标准。
```

### 方法证据

- dynamics：updates a latent patient state hourly from new measurements without retraining
- evaluation：On test data, later forecasts beat the twin’s own hour-6 forecasts
- medical：to forecast vital signs crossing their training-set means
- rollout：forecasts which of three events comes first within 48 hours
- state：keeps a patient state, a learned summary of the record so far

[全文证据](https://arxiv.org/html/2611.09712v1)

## SurgGenesis: A Generative Surgical World Model for Future-Aware Surgical Understanding

年度：2026；主题：Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **SurgGenesis: A Generative Surgical World Model for Future-Aware Surgical Understanding**
  [[📝 Paper](https://arxiv.org/abs/2611.32054)]
  **Metadata:** `State: Procedure/Robot` · `Dynamics: Action-conditioned + Temporal + Spatial/view` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文表明其以外科视频观测为状态，学习并滚动预测未来潜状态，且有真实未来对比、IVT 识别和下游任务等已实现评估，故建议纳入。
```

### 方法证据

- dynamics：learns future surgical state transitions in a latent space from visual observations and textual procedural descriptions
- evaluation：Across 432 clips and 24 minority IVT classes, it recovers the commanded triplet in 93.06% of cases
- medical：Surgical scene understanding is constrained by data scarcity and long-tail class imbalance
- rollout：rolls out future videos from observed surgical context and structured prompts
- state：rolls out a future surgical state that is conditioned on both the current scene and a user-specified procedure state

[全文证据](https://arxiv.org/html/2611.32054v1)

## PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology Simulation in Cardiac Digital Twins

年度：2026；主题：Computational Biology and Cellular Dynamics、Medical Imaging and Radiology

```markdown
- (*arXiv'26*) **PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology Simulation in Cardiac Digital Twins**
  [[📝 Paper](https://arxiv.org/abs/2611.39819)]
  **Metadata:** `State: Physiology` · `Dynamics: Mechanistic + Temporal + Spatial/view` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 论文提出面向心脏数字孪生的学习型反应-扩散替代模型，具备生理状态、学习/混合状态转移、自回归长时程仿真，并实施了与openCARP的定量评估，符合纳入标准。
```

### 方法证据

- dynamics：PhysCARD learns both operators and integrates them through physics-grounded operator splitting
- evaluation：evaluating state accuracy, EP fidelity, physical consistency, and generalization to an unseen mesh resolution.
- medical：Cardiac digital twins require efficient, patient-specific electrophysiology (EP) simulations
- rollout：Applied autoregressively, it predicts the action potential at every node from activation through repolarization.
- state：the whole-mesh state as 𝐱 t = \[ 𝐮 t , 𝐯 t \] ∈ ℝ N × 2

[全文证据](https://arxiv.org/html/2611.39819v1)

## Transcriptome-Informed Digital Twins Reveal a Functional Response Landscape in Prostate Cancer.

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*Paper'26*) **Transcriptome-Informed Digital Twins Reveal a Functional Response Landscape in Prostate Cancer.**
  [[📝 Paper](https://europepmc.org/article/MED/43028297)]
  **Metadata:** `State: Cell` · `Dynamics: Mechanistic + Temporal + Action-conditioned` · `Capability: Simulate + Counterfactual + Forecast` · `Assets: Paper only`
  > **Why it qualifies:** 全文提供医学任务、可个性化状态、机制/数据混合动力学、扰动下时序推演及已实现评估，符合纳入条件；其能力为机制性反事实模拟而非自主临床预测。
```

### 方法证据

- dynamics：a shared mechanistic model is personalised using molecular data from an individual tumour
- evaluation：The direction of the simulated AR-suppression responses was compared with two independent, publicly available transcriptomic datasets
- medical：characterise patient-specific functional response behaviour in prostate cancer
- rollout：Each digital twin was simulated under baseline conditions and five perturbation scenarios
- state：The resulting node scores provided the molecular state representation for each tumour sample.

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13763592/fullTextXML)

## Digital twin-based simulation of physiological responses to prone positioning in mechanically ventilated ICU patients.

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*Paper'26*) **Digital twin-based simulation of physiological responses to prone positioning in mechanically ventilated ICU patients.**
  [[📝 Paper](https://europepmc.org/article/MED/43102777)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Temporal` · `Capability: Simulate + Counterfactual + Forecast` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告了 ICU 机械通气患者的俯卧位任务、患者生理状态表征、LSTM 学习式轨迹模拟与 6 小时滚动预测，并用安慰剂 MAE 及 ATT 评估，符合纳入标准。
```

### 方法证据

- dynamics：simulate counterfactual trajectories, we apply the same mixture weights to the control patients’ observed outcomes
- evaluation：quantify fidelity as the mean absolute error (MAE) between simulated and observed values
- medical：estimate the physiological effects of prone positioning across five outcomes
- rollout：reconstruct the observed PF ratio trajectories of control patients from a held-out test set
- state：latent representations generated by this encoder represent a contextualised summary of an individual patient

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13815079/fullTextXML)

## Personalized health coaching via coachable health age and counterfactual wearable trajectories

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **Personalized health coaching via coachable health age and counterfactual wearable trajectories**
  [[📝 Paper](https://arxiv.org/abs/2611.08568)]
  **Metadata:** `State: Physiology` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate + Plan + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告了医疗健康任务、可穿戴生理状态、动作条件学习的转移模型、12周自回归rollout，以及R²、下游预测和专家盲评等已实施评估，满足纳入标准。
```

### 方法证据

- dynamics：The transition model then predicts how this representation changes over time based on the current physiological state
- evaluation：lifestyle coaches selected Counterfactual Coaching as the best overall plan in 71.4% of evaluations
- medical：integrate CHA and SensorWM into an agentic counterfactual coaching system to synthesize personalized 12-week coaching plans
- rollout：rolled forward for 12 weeks under candidate changes in daily steps, sleep duration, and cardio-intensity activity.
- state：Each participant was represented as a weekly sequence of physiological states and observable actions.

[全文证据](https://arxiv.org/html/2611.08568v1)

## CellCanon: An Agentic Cellular World Model for Prediction, Explanation, and Observation-Driven Updating

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*arXiv'26*) **CellCanon: An Agentic Cellular World Model for Prediction, Explanation, and Observation-Driven Updating**
  [[📝 Paper](https://arxiv.org/abs/2611.05890)]
  **Metadata:** `State: Cell` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 具备细胞/分子层面的医学任务、共享世界状态、学习型预测与观测驱动更新，并在留出条件及解释/更新基准上完成实现评估，故建议纳入。
```

### 方法证据

- dynamics：Update uses a newly measured drug response to revise predictions for the same drug in unmeasured cell contexts.
- evaluation：On 339 held-out SciPlex3 conditions across three cell lines, CellCanon improves differential-expression AUPRC and Macro-F1 over the best baseline
- medical：Single-cell perturbation screens reveal drug-induced transcriptional changes but leave many compounds and cell contexts unmeasured
- rollout：We evaluate this process by progressively revealing existing SciPlex3 measurements to simulate experimental feedback.
- state：The world state links responses, source-linked claims, and measurements.

[全文证据](https://arxiv.org/html/2611.05890v1)

## SurgWorld: Learning Surgical Representations Beyond Observation via Latent Prediction

年度：2026；主题：Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **SurgWorld: Learning Surgical Representations Beyond Observation via Latent Prediction**
  [[📝 Paper](https://arxiv.org/abs/2611.11140)]
  **Metadata:** `State: Anatomy` · `Dynamics: Action-conditioned + Temporal + Spatial/view` · `Capability: Forecast` · `Assets: Paper only`
  > **Why it qualifies:** 该工作面向手术视频理解，明确建模手术场景状态，使用动作条件化的学习式潜空间转移，并对未来潜状态预测和17个基准进行了实现评估，符合纳入条件。
```

### 方法证据

- dynamics：treats a specified spatial or temporal shift as a pseudo-action and learns to predict the target latent representation from a partial observation
- evaluation：SurgWorld consistently outperforms the matched V-JEPA2 baseline across all evaluated temporal shifts on all three benchmarks.
- medical：Surgical procedures are inherently partially observable, requiring surgeons to continuously infer evolving anatomical dynamics and future surgical states
- rollout：SurgWorld predicts the latent representation of the entire target clip, which is subsequently used for downstream classification.
- state：out-of-sight surgical dynamics, namely the evolution of hidden anatomical structures and instrument-tissue interactions

[全文证据](https://arxiv.org/html/2611.11140v1)

## Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **Competing Event World Models: Autoregressive Generation Under Interventions on When and What to Do**
  [[📝 Paper](https://arxiv.org/abs/2612.04199)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Event sequence + Temporal` · `Capability: Forecast + Simulate + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 论文以患者事件轨迹为状态，学习事件时间分布，并支持在对治疗时机或内容施加干预后生成整条轨迹以估计效应，且在肿瘤模拟器与MIMIC-IV任务上完成实现与评估，满足纳入要求。
```

### 方法证据

- dynamics：autoregressive models based on a competing-events representation that assigns a latent time variable to each event type
- evaluation：CEMs achieve the highest AUROC on 3 of 4 MIMIC-IV tasks
- medical：We evaluate CEMs on a cancer tumor volume simulator and on prediction tasks using the MIMIC-IV dataset.
- rollout：a CEM can simulate trajectories under any intervention that can be carried out in practice
- state：modeling medical records and observing the data of a patient suffering from heart failure

[全文证据](https://arxiv.org/html/2612.04199v1)

## A 3D PINN-Based Framework for Patient-Specific Pulmonary Hemodynamics Using Windkessel Models

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*arXiv'26*) **A 3D PINN-Based Framework for Patient-Specific Pulmonary Hemodynamics Using Windkessel Models**
  [[📝 Paper](https://arxiv.org/abs/2611.27351)]
  **Metadata:** `State: Physiology` · `Dynamics: Mechanistic + Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 该文面向肺动脉血流动力学，以患者特异性三维几何为状态，融合PINN与RCR微分方程进行时间推进，复现两个心动周期的出口流量/压力并与FEBio对比，且完成参数反演评估，符合医学任务、状态、混合动力学、预测/rollout与实现评估要求。
```

### 方法证据

- dynamics：embed the dynamic RCR differential equations directly into the network optimization graph
- evaluation：all parameters were recovered with relative errors below 0.3 %
- medical：applied to a patient-specific right pulmonary artery, where it reproduces the outlet flow
- rollout：temporal evolution of the outlet flow and mean pressure
- state：reproduces the outlet flow and mean pressure, and the velocity and dynamic pressure fields

[全文证据](https://arxiv.org/html/2611.27351v1)

## PulmoWorld: An Asynchronous Multimodal Medical World Model for Longitudinal Pneumonia Dynamics

年度：2026；主题：Medical Imaging and Radiology、Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **PulmoWorld: An Asynchronous Multimodal Medical World Model for Longitudinal Pneumonia Dynamics**
  [[📝 Paper](https://arxiv.org/abs/2610.38289)]
  **Metadata:** `State: Patient` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate + Plan + Control + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 论文满足纳入标准：肺炎医疗任务、患者潜在状态、学习的异步状态转移与动作条件动力学、H1–H4递归rollout，以及MASS/MIMIC和MASS-Syn上的实现评估。
```

### 方法证据

- dynamics：History-aware filtering separates state propagation from observation-driven correction, so a measurement updates the shared belief only when it is observed.
- evaluation：On the pneumonia cohort MASS, recursive forecasts are competitive with task-trained sequence models
- medical：a world model for longitudinal pneumonia dynamics that connects asynchronous state estimation
- rollout：Recursive forecasts advance H1–H4 without factual intermediate observations.
- state：A shared patient world for longitudinal simulation and evidence-constrained planning.

[全文证据](https://arxiv.org/html/2610.38289v1)

## MitoWorld: A Stochastic World Model of the Single-Cell Cycle under Genetic Perturbation

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*arXiv'26*) **MitoWorld: A Stochastic World Model of the Single-Cell Cycle under Genetic Perturbation**
  [[📝 Paper](https://arxiv.org/abs/2611.23953)]
  **Metadata:** `State: Cell` · `Dynamics: Temporal + Event sequence` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 该文提出面向基因扰动下单细胞周期的随机世界模型，包含细胞状态、学习到的随机转移、分裂事件终止和扩散渲染，并执行多步 rollout；在 325 条留出 MitoCheck 轨迹上报告 FID、JEDi、区间覆盖与分裂时间 KS 等实现评估，满足医学任务、状态、动力学、rollout 与评估五项标准，因此建议纳入。
```

### 方法证据

- dynamics：a gene-conditioned stochastic transition propagates it through time
- evaluation：On 325 held-out MitoCheck tracks, we demonstrate MitoWorld’s forecast fidelity, uncertainty quantification, and cell-cycle timing
- medical：We therefore aim to model an observed cell’s future appearance distribution under a given gene knockdown until division
- rollout：MitoWorld rolls out stochastic latent trajectories, renders every step
- state：MitoWorld encodes an observed cell in a Gaussian-regularized latent space

[全文证据](https://arxiv.org/html/2611.23953v1)

## When to Trust Simulated Patient Responses:Support-Gated World Models for Vasopressor Decision Support

年度：2026；主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support

```markdown
- (*arXiv'26*) **When to Trust Simulated Patient Responses:Support-Gated World Models for Vasopressor Decision Support**
  [[📝 Paper](https://arxiv.org/abs/2611.18458)]
  **Metadata:** `State: Physiology` · `Dynamics: Action-conditioned + Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文给出ICU血管升压药决策支持任务、患者生理状态、学习型动作条件短期动力学及eICU多医院留出评估，满足纳入要素；但作者限定为回顾性预测与界面行为，不主张因果或临床获益。
```

### 方法证据

- dynamics：A candidate action is embedded and concatenated to h t h_{t} before prediction
- evaluation：Evaluation on eICU-CRD includes 70 hospitals and 30,700 decision transitions
- medical：A recurrent dynamics ensemble predicts short-horizon physiological responses to documented norepinephrine dose categories
- rollout：A recurrent dynamics ensemble predicts short-horizon physiological responses
- state：mean arterial pressure (MAP) and heart rate summarized over

[全文证据](https://arxiv.org/html/2611.18458v1)

## ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation

年度：2026；主题：Medical Imaging and Radiology、Surgical Simulation and Embodied Healthcare

```markdown
- (*arXiv'26*) **ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation**
  [[📝 Paper](https://arxiv.org/abs/2611.30372)]
  **Metadata:** `State: Anatomy` · `Dynamics: Action-conditioned + Spatial/view + Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 满足结肠镜医学任务、解剖状态、学习式动作条件时空转移、全流程长程推演及已实现的定量评估；但缺少策略闭环与临床验证，故建议纳入而非视为已批准。
```

### 方法证据

- dynamics：A pretrained image-to-video generator then learns to follow both the camera trajectory and the rendered tube
- evaluation：reducing camera trajectory error by 32% and FVD by 29%
- medical：a colonoscopy world model conditioned on a camera trajectory and a coarse 3D tube of the colon
- rollout：it generates a full cecum-to-rectum procedure, even for unseen colon shapes
- state：keep the colon anatomy consistent, and show lesions and procedural events

[全文证据](https://arxiv.org/html/2611.30372v1)

## The Delta Gap: Cellular World Models for Perturbation Response Prediction Are Far Harder Than Global Correlation Implies

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*arXiv'26*) **The Delta Gap: Cellular World Models for Perturbation Response Prediction Are Far Harder Than Global Correlation Implies**
  [[📝 Paper](https://arxiv.org/abs/2611.10658)]
  **Metadata:** `State: Cell` · `Dynamics: Action-conditioned` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 文章明确把扰动建模为动作、细胞表达谱建模为状态，学习扰动后状态转移，并在Replogle与Norman上实现delta Pearson、kNN校正和零样本跨细胞系预测评估，满足生物医学世界模型的预测与评测要求。
```

### 方法证据

- dynamics：maps a cellular state s and an action a (a genetic perturbation) to the next state s’
- evaluation：On the Replogle K562 screen (509 unseen perturbations, 5000 genes), GEARS achieves global Pearson 0.977
- medical：Cellular world models aim to predict how cells respond to genetic perturbations
- rollout：given a perturbation (an ’action’), predict the resulting cell state (’next observation’)
- state：action = gene knockout perturbation, state = gene expression vector, s’ = post-perturbation transcriptome

[全文证据](https://arxiv.org/html/2611.10658v1)

## SurgTransfer: Multi-Step Latent Action Modeling for Action Transfer in Surgical World Model

年度：2026；主题：Surgical Simulation and Embodied Healthcare、Medical Imaging and Radiology

```markdown
- (*arXiv'26*) **SurgTransfer: Multi-Step Latent Action Modeling for Action Transfer in Surgical World Model**
  [[📝 Paper](https://arxiv.org/abs/2611.05443)]
  **Metadata:** `State: Medical image` · `Dynamics: Action-conditioned + Spatial/view + Temporal` · `Capability: Counterfactual + Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 论文以单帧手术画面为状态，用潜动作条件扩散动力学预测未来帧并执行14帧rollout，在两个手术数据集上做了定量对比并由外科专家评分，满足医疗任务、状态、学习到的动作条件转移、操作化预测和已实现评估五项要求。
```

### 方法证据

- dynamics：a dynamics model that predicts future frames conditioned on past observations and actions.
- evaluation：verifying our approach with both quantitative metrics and qualitative evaluation by surgical experts.
- medical：Surgical world models have the potential to provide intra-operative guidance, accelerate risk-free training
- rollout：to roll out 14 more frames into the future
- state：target surgical context, which is represented by a single frame

[全文证据](https://arxiv.org/html/2611.05443v1)

## A digital twin of freely moving mouse V1 learns a general visual code bridging classical physiology and active vision

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*Paper'26*) **A digital twin of freely moving mouse V1 learns a general visual code bridging classical physiology and active vision**
  [[📝 Paper](https://europepmc.org/article/PPR/PPR1368645)]
  **Metadata:** `State: Physiology` · `Dynamics: Temporal + Action-conditioned` · `Capability: Simulate + Forecast + Counterfactual` · `Assets: Paper only`
  > **Why it qualifies:** 该工作构建以视觉与行为为输入的V1神经群体预测模型，具备明确生理状态、学习式时序转移、多步滑窗推理与定量对照真实记录的评估；冻结后钳制行为变量并传播预测，属反事实/仿真能力，符合临床前生理学范围的生物医学世界模型。
```

### 方法证据

- dynamics：jointly predicts V1 spike counts from the visual stimulus and concurrent behavioral state
- evaluation：the model predicted single-neuron responses at a mean cross-correlation (cc) of 0.31 between predicted and recorded spike counts
- medical：predicting V1 spiking from retinocentric video together with the animal’s eye and head movements, locomotion, and pupil diameter
- rollout：the full trial video (75 frames) was processed using a sliding window of T = 5 frames
- state：predict the spiking of each V1 neuron from a freely moving mouse’s own world-view video

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13802665/fullTextXML)

## High-dimensional neural ODE model to characterize clinical pharmacokinetics of MMAE-based antibody-drug conjugates.

年度：2026；主题：Computational Biology and Cellular Dynamics

```markdown
- (*Paper'26*) **High-dimensional neural ODE model to characterize clinical pharmacokinetics of MMAE-based antibody-drug conjugates.**
  [[📝 Paper](https://europepmc.org/article/MED/43043563)]
  **Metadata:** `State: Molecule` · `Dynamics: Temporal` · `Capability: Forecast + Simulate` · `Assets: Paper only`
  > **Why it qualifies:** 全文报告了临床药代动力学任务、多分析物系统状态、由神经常微分方程学习的连续时间转移、多剂量情景下的轨迹推演，以及预测误差与交叉验证等具体评估，满足建议纳入条件。
```

### 方法证据

- dynamics：time is not an input to the NN; the NODE vector field is therefore autonomous
- evaluation：The average pooled percent prediction error (%PE) across studies was 9.4, -11, 6.6, and 40
- medical：clinical PK data from 18 different MMAE-based ADCs was pooled from publications
- rollout：the trained NODEs were given the dosage from the first dosing event into the designated compartments
- state：The analytes used for modeling included total monoclonal antibodies (tmAbs), antibody-conjugated MMAE (acMMAE), free MMAE (fMMAE), and ADC

[全文证据](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13777853/fullTextXML)
