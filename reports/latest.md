# 医疗世界模型文献摘要 · 2026-11-29

机器整理的候选与收录建议；未代表人工审核或实验复现。

候选库：149 篇；当日发现、更新或完成分析：109 篇。

已有有效中文分析：148 篇；待分析或缺少摘要证据：1 篇。

## 检索覆盖

- arxiv / 查询 0b853c5d2ddf：2 条；完整
- arxiv / 查询 974e2bc9882c：0 条；完整
- europepmc / 查询 f74b0612eaf2：13 条；完整
- europepmc / 查询 f11522d6c8db：2 条；完整
- pubmed / 查询 e190f0b25756：11 条；完整
- pubmed / 查询 1a5e763292f9：0 条；完整

## 当日候选

### [SonoAtlasWorld: Anatomy-Grounded Ultrasound World Models for Wide-Range Scanning](https://arxiv.org/abs/2611.26867)

- 标识：`p-046ca7682221af217aec`；发表：2026-11-19；发现：2026-11-29
- 主题：Medical Imaging and Radiology、Surgical Simulation and Embodied Healthcare
- 状态：建议纳入，待审核

提出SonoAtlasWorld：以患者三维解剖为持久状态，探头动作决定解剖与声学可见性，并以临床视频训练因果超声生成器。系统支持长程交互扫描与81.2 FPS推理，并用AFI、跨轨迹一致性及闭环策略实验评估。

限制：全文证据显示：依赖静态解剖资产，未建模探头致组织形变和生理运动；存在CT-US域差与分割依赖；策略验证仅在仿真，未在机器人硬件或临床验证。

判断：论文具备医学超声扫描任务、持久解剖状态、学习生成器与确定性采样结合的混合动力学、40周期长程rollout及AFI/Dice/闭环策略等实现评估；满足纳入标准。

证据层级：full_text；[来源](https://arxiv.org/html/2611.26867v1)；模型：qoder-cn/dfmodel。

### [Longevitomics as the Science of the Longevitome: Towards a Unified Systems Science of Healthy Longevity.](https://europepmc.org/article/MED/43014623)

- 标识：`p-05a76bab5b63a10c0549`；发表：2026-11-11；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

提出“长寿组学”作为整合多组学、生理表型、暴露与适应性反应的系统框架，将“长寿组”定义为贯穿生命历程的动态决定架构，并讨论网络分析、因果推断、机器学习与数字孪生用于重建个体轨迹和预测性长寿医学。

限制：仅有摘要；所提供摘要未报告具体模型、状态转移、预测推演或实现评估，也未提供代码链接；无法核验全文方法、实验与临床效用。

判断：该文是长寿科学的整合性概念框架，虽提及数字孪生和个体轨迹预测，但未报告具体医疗任务、系统状态、学习或混合状态转移、操作级预测推演及实现评估，故不满足建议纳入标准，作为相关框架处理。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43014623)；模型：qoder-cn/dfmodel。

### [Advanced drug delivery strategies for overcoming tumor-mediated molecular hijacking: Emerging nanotherapeutics, advanced biotherapeutics, and artificial intelligence.](https://europepmc.org/article/MED/43034267)

- 标识：`p-0cb499d5d02a03d45e43`；发表：2026-11-14；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

综述将肿瘤耐药与微环境适应概括为分子劫持，评述纳米载体、ADC、CAR-T、CRISPR、RNA等策略，并提及AI用于载体优化、疗效预测和患者数字孪生；未提出可学习的世界模型。

限制：仅提供摘要，无法核验全文方法、代码或实验；所提供摘要未报告世界模型状态转移、动作条件 rollout 或实现评估。

判断：该文为综述，主题是肿瘤耐药与药物递送；摘要仅提及AI用于疗效预测和患者数字孪生，未报告可学习状态转移、动作条件推演或实现的滚动评估，故按综述归为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43034267)；模型：qoder-cn/dfmodel。

### [Engineering smart liposomes to combat antimicrobial resistance: from mechanistic design to clinical translation.](https://europepmc.org/article/MED/42955867)

- 标识：`p-0e0c66c6a10cc278606c`；发表：2026-10-29；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

综述性文章，讨论智能脂质体（刺激响应型、可编程系统）对抗耐药菌感染的理性设计，涵盖靶向递送、生物膜穿透、药代/药效改善，以及放大生产、表征、监管与临床前模型等转化障碍，并提及AI配方优化与数字孪生作为决策支持工具。

限制：仅依据所提供摘要，属综述而非具体建模工作；所提供摘要未报告状态表征、模型结构、预测/推演实验或已实现的评估指标，亦无法核验代码或数据可用性。

判断：该文为抗菌耐药治疗领域的脂质体设计综述，涉及分子层面的药物递送与PK/PD，与生物医学动力学建模相关；但为摘要级综述，未呈现可学习的转移动力学、操作性预测或已实现评估，故列为相关而非纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42955867)；模型：qoder-cn/dfmodel。

### [The road ahead for stem cell therapies in type 1 diabetes.](https://europepmc.org/article/MED/43010164)

- 标识：`p-11c7e17ae53f2ce59f88`；发表：2026-11-10；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该摘要综述1型糖尿病的干细胞来源β细胞替代治疗，讨论生物工程微环境、合成生物学及计算与单细胞方法，其中提及基因调控网络和数字孪生框架可用于预测分化质量与移植结局，但未给出具体模型实现与评估。

限制：仅有摘要，无法核验全文方法、代码或实验细节；数字孪生与预测工具仅为综述性提及，未报告可复现的系统实现、状态转移机制或多步推演评估。

判断：文章为1型糖尿病β细胞替代治疗的摘要级综述，虽提及数字孪生与移植结局预测，但未提供世界模型所需的状态转移、多步推演或实现评估证据；按综述类文献归为related，而非纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43010164)；模型：qoder-cn/dfmodel。

### [&lt;span data-teams="true"&gt;Biphasic Digital Twin for Dynamic Coronary Occlusion Risk of TAVR: Beyond Static Anatomical Assessment](https://europepmc.org/article/PPR/PPR1363898)

- 标识：`p-13fb6bc19e8f457ba5e8`；发表：2026-11-11；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：待核验

该研究构建双相数字孪生（BDT），融合收缩期与舒张期心电门控CT血管成像，在两种植入深度下比较双侧虚拟瓣叶-冠状动脉距离，评估一例重度主动脉瓣狭窄患者TAVR术后冠状动脉阻塞的动态风险，并指出静态开口高度阈值未能捕捉该风险。

限制：所提供摘要仅报告单例个案，未报告模型验证指标、对照基线或代码可用性；转移规则是否为学习或混合型、泛化能力与实际临床获益均无法核验，结论主要依据术后手术所见。

判断：摘要显示明确的医学任务（TAVR冠脉阻塞风险）、解剖状态表示、随心动周期变化的动态建模，以及改变植入深度后状态（VTC）随之改变的推演。但仅有单例摘要，未见实施的评估指标或验证，证据不足，故暂置hold而非排除。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1363898)；模型：qoder-cn/dfmodel。

### [Development of a Digital Twin to Analyse Waiting Lists in a Sleep-Disordered Breathing Unit.](https://europepmc.org/article/MED/43000229)

- 标识：`p-141357781471e70bd67e`；发表：2026-11-08；发现：2026-11-15
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该研究构建并验证睡眠呼吸障碍科患者流与等待名单的数字孪生，以MATLAB离散事件仿真复现六个诊疗阶段，用2024年数据参数化、2025年数据验证；报告平均等待时间与队列长度误差，并支持组织情景的what-if分析。

限制：仅提供摘要，无法核验全文方法、代码及外部验证；所提供摘要显示为机制性离散事件仿真，未报告学习或混合状态转移动力学，也未展示候选行动改变传播状态的证据。

判断：摘要针对睡眠呼吸障碍科患者流与等待名单，具备临床工作流状态、事件时序、情景仿真及MAE/RMSE/RPD验证；但转移动力学为机制性离散事件仿真，非学习或混合模型，故列为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43000229)；模型：qoder-cn/dfmodel。

### [Agentic Artificial Intelligence-Driven Neutrosophic Multi-Objective Optimization of Oxygen Transfer Systems in Smart Bioreactors.](https://europepmc.org/article/MED/42954038)

- 标识：`p-153a1ea8b8272b8f8db6`；发表：2026-10-29；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

提出面向智能生物反应器氧传递的代理式人工智能框架，结合同步数字孪生、模糊中智建模与多目标决策，持续监测并重构过程状态、预测短期行为、生成筛选并虚拟评估控制方案；摘要报告溶解氧稳定性98.04%、氧需求冲击后恢复时间7.26分钟。

限制：仅提供摘要，无法核验学习或混合状态转移细节、代码与完整实验；所提供摘要未报告明确医学任务或临床验证，研究对象为工业生物反应器。

判断：摘要显示状态重构、短期预测、控制方案生成与虚拟评估及量化结果，但缺少明确医学任务，且应用场景为工业生物反应器，故列为相关而非纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42954038)；模型：qoder-cn/dfmodel。

### [In Silico Insights into Device-Artery Interactions in Endovascular Pulmonary Flow Restrictors for Neonates with Congenital Heart Defects.](https://pubmed.ncbi.nlm.nih.gov/42977806/)

- 标识：`p-1d8e9e16cd5bcf45fc55`；发表：2026-11-03；发现：2026-11-08
- 主题：Treatment Planning and Clinical Decision Support、Surgical Simulation and Embodied Healthcare
- 状态：相关综述／资源

该研究构建MVP™装置高保真数字孪生，结合7例新生儿临床影像与理想化肺动脉几何，计算模拟装置部署后的装置-动脉相互作用，并校准壁厚/杨氏模量以复现术后动脉直径，揭示接触压力分布差异。

限制：仅摘要证据：无法核验全文方法、代码、外部验证或临床获益；所提供摘要未报告学习/混合动力学或操作条件下的时间rollout，验证主要为数字孪生与直径校准。

判断：摘要显示患者特异性装置-动脉计算模拟，具解剖状态与机制动力学，并做了数字孪生验证/直径校准；但转移动力学为纯机制型，未见学习/混合模型，且无操作条件下的前瞻性rollout评估，故按相关处理。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42977806/)；模型：qoder-cn/dfmodel。

### [Digital Twin Technology for Image-Guided Thermal Ablation of Pulmonary Nodules: From Computational Proof-of-Concept to Clinical Translation](https://europepmc.org/article/PPR/PPR1360029)

- 标识：`p-1da08ec4bf30b78640e9`；发表：2026-11-04；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该叙述性综述讨论肺结节影像引导热消融的数字孪生框架，提出由四维解剖建模、呼吸运动补偿、能量与组织耦合仿真及术中闭环更新构成的技术栈，并给出分阶段验证路径与研究议程。

限制：所提供摘要未报告已实现的闭环数字孪生系统、代码、完整实验或临床结果，无法核验运行性预测与评估，且文章仅为叙述性综述。

判断：文章聚焦肺消融规划这一医疗任务，并提出患者特异性计算副本与机制仿真框架；但摘要未显示已实现的学习或混合状态转移、运行性预测或评估，且综述不能建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1360029)；模型：qoder-cn/dfmodel。

### [&lt;span data-teams="true"&gt;Digital Twin Technology for Bronchoscopic Intervention: From Static Maps to Dynamic Guidance](https://europepmc.org/article/PPR/PPR1375711)

- 标识：`p-23956b4017e58ba7cd34`；发表：2026-11-24；发现：2026-11-29
- 主题：Surgical Simulation and Embodied Healthcare、Medical Imaging and Radiology
- 状态：相关综述／资源

该综述界定支气管镜介入中数字孪生的现状：术中引导仍依赖术前静态CT图，而气道树分割与路径规划、源自放疗的四维运动数学、镜体追踪与锥束CT确认等组件已在临床使用；作者提出双层配准误差链、按校正节律的分级框架与五级验证阶梯，并指出运动建模与预测靶向仍是空白。

限制：仅有摘要，无法核验方法实现细节、代码或前瞻性结果；摘要所述两项随机试验针对培训与术前风险沟通，而非术中引导，动态运动建模与预测靶向在摘要中被明确列为尚未解决的问题，无法判断全文实验情况。

判断：摘要表明这是支气管镜数字孪生的综述，具备明确医学任务与患者/解剖层面的孪生概念，但摘要明确把动态运动建模和预测靶向列为开放机会，未报告可操作的患者特异性预测仿真与针对该模型的实现评估；按规则综述归为related而非suggest_include。以上仅为提案，非人工审批。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1375711)；模型：qoder-cn/dfmodel。

### [KineState-SWAM: A Surgical World Action Model with Explicit Kinematics and Causal Interaction Dynamics](https://arxiv.org/abs/2611.28871)

- 标识：`p-259438fa65433e06544d`；发表：2026-11-21；发现：2026-11-29
- 主题：Surgical Simulation and Embodied Healthcare
- 状态：建议纳入，待审核

提出KineState-SWAM手术世界-动作模型：以URDF运动学驱动持久交互状态，结合学习式因果交互动态与状态-几何适配器，联合预测机器人关节轨迹并生成手术视频，构建dVRK-Chole5.2k数据集验证。

限制：所提供全文未报告代码链接或临床结局；证据主要来自机器人胆囊切除视频数据集与离线指标，长期闭环控制与真实手术收益无法核验。

判断：全文给出手术任务、持久交互状态、URDF运动学与学习式状态转移、跨窗口长时程rollout，并在dVRK-Chole5.2k上以视频和动作指标实现评估，满足建议纳入标准。

证据层级：full_text；[来源](https://arxiv.org/html/2611.28871v1)；模型：qoder-cn/dfmodel。

### [Building plant 3D digital twins via AI-powered cell atlases: technological advances, applications, and future perspectives.](https://pubmed.ncbi.nlm.nih.gov/43068614/)

- 标识：`p-2ebb117cf92c1a34b32e`；发表：2026-11-17；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该综述讨论利用多模态跨尺度成像与深度学习分割构建植物3D数字细胞图谱，涵盖4D动态追踪、形态表型、力学推断与空间多组学，并展望从静态重建走向预测性植物数字孪生。

限制：仅基于摘要；所提供摘要未报告具体模型、实现代码或定量评估，且研究对象为植物组织，无法核验生物医学适用性。

判断：属植物数字细胞图谱与数字孪生综述，涉及细胞空间状态与4D成像，但非医学任务，摘要未显示学习型状态转移、操作式预测推演或已实现评估；按综述归为related。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/43068614/)；模型：qoder-cn/dfmodel。

### [Nano-Bioadhesives for Gastrointestinal Hemostasis and Healing: Integrating Artificial Intelligence for Precision Design and Application.](https://pubmed.ncbi.nlm.nih.gov/42975278/)

- 标识：`p-2fd34f283489ce52280f`；发表：2026-11-03；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该综述讨论用于胃肠道止血与黏膜修复的纳米生物黏附剂，主张以人工智能驱动的多目标材料设计、分子模拟与数字孪生加速配方优化，属概念性综述，未给出可实现的动力学世界模型或评估实验。

限制：仅提供摘要，未报告模型架构、状态表示、前瞻预测或代码；文中数字孪生与闭环优化属展望，无法核验任何实现与实验评估。

判断：摘要为综述性质，聚焦AI辅助纳米黏附材料设计；虽涉及止血这一医学任务与黏附/降解等材料状态，但未描述可学习或混合的转移模型、状态演化rollout及实现评估，且摘要级综述不可suggest_include，故列为related。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42975278/)；模型：qoder-cn/dfmodel。

### [Digital Twins in Oncology: Current Evidence, Multiscale Modeling Approaches, and Challenges in Clinical Translation-A Narrative Review.](https://europepmc.org/article/MED/43087944)

- 标识：`p-33de3c409b4b46aecc87`；发表：2026-11-19；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文综述肿瘤数字孪生，提出从虚拟细胞、虚拟敲除/过表达、虚拟类器官到虚拟患者的多尺度路线，讨论多模态数据整合、GNN与PINN等混合建模及临床转化挑战。

限制：所提供全文为叙述性综述，未进行系统筛选或偏倚评估，也未报告作者实施的模型预测或临床验证；双向实时同步与临床获益仍多为概念性讨论。

判断：文章覆盖肿瘤诊疗、细胞状态与机制/数据混合建模，属于相关综述；但未报告作者实现的预测滚动与模型评估，不满足suggest_include要求。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13800973/fullTextXML)；模型：qoder-cn/dfmodel。

### [Digital twin-enabled toxicology: Current applications, opportunities, and future directions.](https://pubmed.ncbi.nlm.nih.gov/42686080/)

- 标识：`p-345fc899021da38e74dd`；发表：2026-09-02；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该叙述性综述梳理数字孪生技术在毒理学中的应用，涵盖药物安全、环境与职业毒理及个体化医疗，强调器官/全身毒性反应模拟、剂量-反应预测，以及组学、可穿戴传感器与AI融合，并讨论数据标准化、模型验证和监管接受等挑战。

限制：仅摘要级证据，无法核验具体系统实现、代码、实验评估、前瞻性验证或监管效用；所提供摘要未报告操作性 rollout 或临床获益。

判断：摘要显示该文为叙述性综述，汇总数字孪生在毒理学中的应用；所提供摘要未报告已实现系统、学习/混合状态转移、操作性预测和系统评估，综述按规则归为 related，不足以 suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42686080/)；模型：qoder-cn/dfmodel。

### [Non-invasive Computational Techniques for Diagnosing Myocardial Ischemia: Challenges and Future of FFRCT/iFRCT.](https://pubmed.ncbi.nlm.nih.gov/42209956/)

- 标识：`p-36aa4c085ad367a2ad27`；发表：2026-05-28；发现：2026-11-04
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

该文综述基于CFD的FFRCT/iFRCT无创评估心肌缺血的计算模型，指出刚性血管壁与微循环代偿等生理简化会限制诊断准确性，并讨论模型改进、计算效率及AI与数字孪生用于未来动态预警的潜力。

限制：仅提供摘要；所提供摘要未报告具体建模实现、学习或混合转移动力学、前瞻性rollout、已实施的评估指标及代码，无法核验其临床效用。

判断：属机制性CFD诊断模型综述，具备医学任务、生理状态与仿真；但摘要未显示学习/混合转移动力学及已实施的操作性预测评估，故列为相关而非纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42209956/)；模型：qoder-cn/dfmodel。

### [Digital twin oncology and multi-omics-driven artificial intelligence models for personalized drug response prediction: A systematic survey of emerging computational paradigms and clinical implementation challenges.](https://europepmc.org/article/MED/43025061)

- 标识：`p-39d94113417db46a8c2e`；发表：2026-11-10；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文系统综述数字孪生肿瘤学与多组学人工智能用于个体化药物反应预测，归纳四类建模范式与多组学融合策略，涵盖肿瘤演化预测与虚拟临床试验，并讨论数据异质性、可解释性与监管落地等挑战。

限制：仅有摘要：所提供摘要未报告具体模型实现、代码链接或实验评估，无法核验其方法与证据质量，故不作纳入建议。

判断：摘要表明其为数字孪生与多组学人工智能药物反应预测的系统综述，涉及机制性及混合孪生、演化预测与虚拟试验，属相关文献；因仅为摘要级综述且未报告自身实现与评估，按规则列为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43025061)；模型：qoder-cn/dfmodel。

### [Computational Models of the Foreign Body Response: A Focus on Biomaterial Properties.](https://pubmed.ncbi.nlm.nih.gov/42974717/)

- 标识：`p-3d64048702f422c07394`；发表：2026；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该综述总结植入性生物材料异物反应（FBR）的计算建模现状，涵盖常微分方程、偏微分方程与智能体模型，涉及炎症信号、巨噬细胞动力学、纤维化与包膜形成，并指出材料属性很少被定量纳入，提出数字孪生为最终目标。

限制：仅提供摘要，属摘要级综述证据。所提供摘要未报告任何已实现模型的训练、状态推演评估或代码链接，无法核验其是否具备可操作预测或反事实推演能力。

判断：该文为摘要级综述，主题是异物反应的机制型仿真建模，与生物医学动力学建模相关；但未报告学习型或混合型状态转移、可操作预测推演及已实现评估，且综述不可建议纳入，故判为相关。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42974717/)；模型：qoder-cn/dfmodel。

### [A world model for longitudinal health-trajectory prediction in older adults across multinational cohorts](https://arxiv.org/abs/2611.28175)

- 标识：`p-4045c3bec1d0d9484251`；发表：2026-11-20；发现：2026-11-29
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：建议纳入，待审核

提出基于JEPA的纵向健康世界模型，在HRS训练并在ELSA、CHARLS外部验证，可开环滚动预测老年人死亡和ADL/IADL恶化，并在指定或反事实生活方式与用药动作下模拟健康轨迹。

限制：证据限于观察性队列，动作条件模拟不能确立因果效应；状态与动作空间及结局有限，潜在表征难以直接解释，临床效用仍待前瞻性验证。

判断：全文报告了明确的医疗预测任务、患者状态表征、动作条件潜在转移、开环多步滚动，以及内部和外部队列的AUROC、风险分层与反事实动作模拟评估，符合纳入标准。

证据层级：full_text；[来源](https://arxiv.org/html/2611.28175v1)；模型：qoder-cn/dfmodel。

### [Patient-Specific Physical and Computational Models for Replicating Coronary Stent Deployment.](https://europepmc.org/article/MED/42998085)

- 标识：`p-45b40c994af820ae69e5`；发表：2026-11-06；发现：2026-11-15
- 主题：Treatment Planning and Clinical Decision Support、Surgical Simulation and Embodied Healthcare
- 状态：相关综述／资源

该概念验证研究利用患者影像重建冠状动脉，制作三维打印体模与有限元数字孪生，模拟同一支架和球囊的部署过程，并与临床光学相干断层成像结果比较管腔获得。两种平台均复现关键操作特征，但分别出现低估和高估。

限制：仅依据所提供摘要；未报告学习或混合动力学模型、完整定量指标、代码链接或临床获益。作者指出模型仍需细化与验证，所提供摘要未报告全文方法与实验细节，无法核验。

判断：所提供摘要显示明确的冠状动脉支架部署医学任务、患者特异性解剖状态、机制性有限元与体模部署模拟，以及光学相干断层成像对照评估；但未见学习或混合转移模型，机制性仿真按规则归为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42998085)；模型：qoder-cn/dfmodel。

### [From Multimodality Imaging to Cardiac Digital Twins for Ventricular Tachycardia Ablation.](https://pubmed.ncbi.nlm.nih.gov/43106141/)

- 标识：`p-5152aff3a85fcfeed55c`；发表：2026-11-28；发现：2026-11-29
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该综述梳理从多模态影像到心脏数字孪生的室速消融工作流，讨论分割、影像-EAM配准与电生理建模的不确定性如何影响从结构基质定位到功能靶点预测，并总结机制合理性、与侵入性电生理结果的一致性及早期手术可行性，指出验证方法与靶点定义仍不统一。

限制：仅提供摘要，无法核验全文方法、代码、实验细节或临床获益；所提供摘要未报告作者实施的定量评估，验证方法与靶点定义异质。

判断：摘要明确为综述，聚焦室速消融的影像到数字孪生流程，属相关综述；因仅摘要且未报告作者实现评估，不满足suggest_include所需的已实现评估证据。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/43106141/)；模型：qoder-cn/dfmodel。

### [Reinforcement Learning with World Models in the Era of Scale: From Online Imagination to World Action Models](https://europepmc.org/article/PPR/PPR1353089)

- 标识：`p-596c8bcb2d36089a881e`；发表：2026-10-29；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该文是一篇世界模型强化学习（WM-RL）综述摘要，梳理2019至2026年间从在线MBRL转向预训练-想象式策略训练、从解耦的世界模型与策略转向统一的World Action Models、并向物理AI基础设施扩展的三大范式变化，列举PlaNet、RSSM、Dreamer、扩散动力学与JEPA等架构；医疗治疗、分子动力学与医疗健康仅作为其覆盖的应用领域被提及。

限制：所提供摘要未报告任何具体医学任务、系统状态定义、动作条件转移、预测/ rollout 评估或代码实现；医疗仅作为综述列举的领域之一出现，方法细节与实验无法核验。摘要级综述不能作为suggest_include依据。

判断：证据仅为综述摘要：其主旨是综述WM-RL的架构与范式演进，医疗治疗、分子动力学与医疗健康只是被列举的应用方向，未描述医学任务、状态表示、已实现的动作条件动力学或评估。按标准，综述类文献应标为related；且摘要级综述不可suggest_include，缺少全文方法/实验细节时只能保留为背景参考而非纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1353089)；模型：qoder-cn/dfmodel。

### [Pulse Physiology Engine to simulate transient oxygen changes and closed-loop, autonomous pump control during venovenous extracorporeal membrane oxygenation](https://europepmc.org/article/PPR/PPR1356081)

- 标识：`p-5f1eac4c6aec205d313d`；发表：2026-11-03；发现：2026-11-04
- 主题：Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该摘要基于Pulse生理引擎构建VV-ECMO患者特异性模型，将瞬态SvO2仿真与猪在体数据比较，把泵速作为模型输入并模拟PI闭环泵控制；结果显示仿真时间常数与在体数据相关，模型可预测血流并抑制通气扰动，未来拟在大动物模型验证闭环结果。

限制：仅提供摘要，所提供摘要未报告学习型或混合型状态转移动力学、完整方法或代码，也未见大动物验证；证据主要来自猪数据与仿真，无法核验临床获益。

判断：该工作属医学任务，具备生理状态、瞬态仿真、动作输入与闭环控制评估；但核心为基于Pulse的机理模型，所提供摘要未显示学习或混合型转移，故列为相关而非建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1356081)；模型：qoder-cn/dfmodel。

### [Digital Twin for Leptospirosis: From Mechanistic Modelling to Precision Therapeutics.](https://europepmc.org/article/MED/43101424)

- 标识：`p-634db7e931b044c0fcb0`；发表：2026-11-26；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics、Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文提出钩端螺旋体病数字孪生的概念框架，设想整合机制病理模型、PK/PD、机器学习与贝叶斯更新，连接患者临床与器官状态、病原体、动物宿主和环境数据，用于诊断概率、病情轨迹、治疗情景与暴发风险预测。

限制：全文为叙述性概念综述，作者明确说明该框架尚未构建、参数化或临床验证，未生成或分析数据集，所提验证与评估均为未来计划；摘要之外亦无实际实现证据。

判断：文章围绕医学诊断分级、病情恶化预测与治疗情景讨论数字孪生架构，涉及患者生理状态与机制加数据驱动的时序动态，但明确属未实现的概念框架与综述性质，缺乏已实现的评估，故作为相关文献处理。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13811260/fullTextXML)；模型：qoder-cn/dfmodel。

### [Digital twins in geriatrics and gerontology: Applications, challenges, and future directions.](https://pubmed.ncbi.nlm.nih.gov/42570533/)

- 标识：`p-669c1b5d73c6fbe25cd2`；发表：2026-08-03；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该叙述性综述总结数字孪生在老年医学与老年学中的应用，涵盖心血管监测、跌倒预防、痴呆管理、多重用药优化和慢病自我管理，并讨论IoT、AI与电子健康记录等使能因素及隐私、互操作、成本和伦理挑战。

限制：所提供仅为摘要，无法核验纳入研究细节、模型方法、代码或实现评估；摘要未报告具体学习式状态转移或前瞻性部署验证。

判断：属老年医学数字孪生叙述性综述，摘要仅描述应用与挑战；所提供摘要未报告可核验的已实现预测或滚动评估，故按综述归为related而非suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42570533/)；模型：qoder-cn/dfmodel。

### [From self-quantification to predictive ageing: Digital twins as a framework for healthy ageing and longevity.](https://pubmed.ncbi.nlm.nih.gov/42705483/)

- 标识：`p-66a09f461840356fd044`；发表：2026-09-08；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories、Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

文章提出健康老龄化的数字孪生框架，将衰老视为潜在动力系统，用状态空间模型区分可观测生理变化与潜在衰老动态，并设想模拟衰老轨迹、对干预进行反事实测试及开展纵向验证。

限制：仅提供摘要，属于概念性框架或综述；所提供摘要未报告实际实现、操作性预测推演、验证结果或代码，无法核验全文方法与实验。

判断：摘要提出状态空间数字孪生及模拟、反事实测试设想，与生物医学衰老建模相关；但所提供摘要未报告已实现的学习或混合状态转移、操作性预测推演或已实施评估，且属综述性提案，不能建议纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42705483/)；模型：qoder-cn/dfmodel。

### [AI-powered virtual cells, digital twins and agentic AI are reshaping multi-omics, spatial biology and drug discovery.](https://pubmed.ncbi.nlm.nih.gov/43046701/)

- 标识：`p-67078adf31f26ee425a4`；发表：2026-11-17；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

一篇叙述性综述，提出AI虚拟细胞、数字孪生与具身智能体的分层能力框架，主张整合单细胞与空间组学数据与生成式AI，建模细胞状态、相互作用与治疗反应，以支持药物发现中的个体化预测与扰动优先级排序。

限制：所提供证据仅为摘要，属叙述性综述；摘要未报告具体模型架构、实现细节、实验评估或代码链接，前瞻性预测与迭代更新均为愿景式表述，无法核验。

判断：该文为虚拟细胞与数字孪生主题综述，涉及细胞状态建模、纵向更新与前瞻预测，符合生物医学任务与状态要素；但所提供摘要未展示已实现的学习或混合转移模型、可操作推演与实验评估，且仅摘要可得的综述不可建议纳入，故列为相关。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/43046701/)；模型：qoder-cn/dfmodel。

### [A mechanistic digital twin of the corneal endothelium separates early postoperative and long-term endothelial cell loss after keratoplasty](https://europepmc.org/article/PPR/PPR1366780)

- 标识：`p-696f9d6a86d28c01c984`；发表：2026-11-13；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

构建角膜内皮两阶段（早期与长期丢失）的 agent-based 机制数字孪生，基于 CPTS 校准、在 CDS 测试，预测 48 个月 ECD，并开展 ROCK 抑制剂 in-silico 反事实模拟。

限制：仅摘要级证据；采用机制型 agent-based 规则而非学习/混合转移动力学；反事实区间宽，临床效用未验证；所提供摘要未报告代码链接与完整实验细节。

判断：摘要显示该工作以角膜内皮细胞密度为状态，构建机制型 agent-based 数字孪生，在 CPTS/CDS 上完成留出预测评估并做 ROCK 抑制剂反事实模拟；但转移动力学为机制规则，缺少学习/混合转移，故按规则列为 related。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1366780)；模型：qoder-cn/dfmodel。

### [Digital Twins in Clinical Neurology: From Concept to Clinical Application in Multiple Sclerosis.](https://pubmed.ncbi.nlm.nih.gov/42949247/)

- 标识：`p-6f597cce41d570496499`；发表：2026；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

一篇以多发性硬化为例的叙述性综述，梳理神经科患者数字孪生的核心组件（多模态数据整合、预测建模、动态更新、临床嵌入），并指出机制仿真、虚拟患者与in silico试验等尚属构建模块，尚未整合为持续运行的临床闭环系统。

限制：仅有摘要；所提供摘要未报告具体模型实现、代码或定量评估结果，无法核验候选干预是否改变传播状态，也无法核验闭环更新与临床嵌入的实际程度。

判断：医学任务（多发性硬化的个体化预测）与患者状态、机制/时间动态均具备，但文献为叙述性综述，未实现或评估具体孪生系统，属于与本主题相关的综述性工作，不能suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42949247/)；模型：qoder-cn/dfmodel。

### [TWICE: Toward a digital twin of ICU patients with a generative event model for forecasting trajectories and simulating treatment response](https://arxiv.org/abs/2611.27028)

- 标识：`p-7669bd8e9e133d20d742`；发表：2026-11-20；发现：2026-11-29
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：建议纳入，待审核

TWICE将ICU电子病历表示为时间戳事件序列，训练79M参数解码器生成患者未来，并以50条模拟未来进行零样本ICU风险预测和写入治疗的反事实模拟；在19项任务、生成保真度、个体轨迹及对照验证中评估，预测性能与最强监督基线相当，但治疗靶点效应仍显示混杂。

限制：单中心ICU数据，作者称尚未外部验证；验证集用于调参使结果偏乐观；治疗靶点反事实效应仍受指示混杂影响，模型尚非真正数字孪生；所提供全文未附代码链接。

判断：论文具备明确ICU医疗任务、患者状态、基于EHR事件序列的学习式转移、50条未来轨迹采样与写入治疗后的反事实rollout，并报告19项任务及生成、轨迹、对照的已实施评估；虽单中心且靶点效应受混杂限制，仍符合suggest_include。

证据层级：full_text；[来源](https://arxiv.org/html/2611.27028v2)；模型：qoder-cn/dfmodel。

### [Testing World Models on Actions They Have Never Seen: Held-Out Plans, Forecast Accuracy and Price Rules in Retail](https://arxiv.org/abs/2611.22537)

- 标识：`p-77f1450f3377751f9dfb`；发表：2026-11-17；发现：2026-11-22
- 主题：待分类
- 状态：机器建议排除，待抽查

提出在训练中刻意留出动作来检验动作条件世界模型，并在零售价格/促销与合成给药世界比较预测与候选计划外推；发现预测精度不能可靠指导版本选择，价格规则和记录常规价可改善深度降价外推。

限制：主要证据来自零售合成世界；给药世界为合成压力测试且明确非临床模型，真实数据仅评估已发生的最罕见计划，不能证明临床效用。

判断：虽具备状态编码、学习式循环转移、多周预测和真实数据/合成世界评估，但主任务是零售价格促销；给药仅在附录作为合成压力测试，原文明确“not a clinical model”，故不属生物医学世界模型，排除。

证据层级：full_text；[来源](https://arxiv.org/html/2611.22537v2)；模型：qoder-cn/dfmodel。

### [It's about time: modeling circadian regulation of cardiac electrophysiology and arrhythmogenesis.](https://pubmed.ncbi.nlm.nih.gov/42911378/)

- 标识：`p-7a76802f9f6ba53b8147`；发表：2026-10-12；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该文综述将昼夜节律调控纳入心脏电生理计算模型的进展，提出“来源—传递—靶点”框架及Hodgkin-Huxley型电流级表述，面向心律失常风险预测与时间治疗优化。

限制：仅有摘要；所提供摘要未报告具体模型实现、代码、运行性预测或定量评估，且为综述，无法核验其预测与临床转化效果。

判断：主题为心脏电生理机制建模与昼夜节律综述，涉及医学任务、细胞状态及机制性时间动态；但所提供摘要未显示学习或混合转移、运行性预测 rollout 或已实施评估，且摘要级综述不能建议纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42911378/)；模型：qoder-cn/dfmodel。

### [Uncovering disease progression trajectories across multiple timescales with hybrid ODE-mixture models](https://europepmc.org/article/PPR/PPR1355727)

- 标识：`p-7b979c23b8d6f0903630`；发表：2026-11-02；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics、Longitudinal EHR and Clinical Trajectories
- 状态：待核验

提出LCPTA混合框架，将短期生理动态的机制性常微分方程模型与长期参数演化的潜在类别轨迹模型结合，并发布Julia包。在高血压与胰岛素抵抗两个合成纵向研究中恢复出亚组结构与轨迹模式，并在稀疏、不规则采样的新个体上保持较强分类性能。

限制：仅依据摘要：评估限于合成纵向数据与虚拟人群，未见真实患者数据；未报告干预动作条件或反事实预测；摘要未给出代码链接，完整方法、实验与发布细节无法核验。

判断：摘要显示该工作面向代谢疾病进展的医学建模任务，以常微分方程参数表征生理系统状态，将机制性短期动态与潜在类别长期轨迹学习结合，并对长期参数轨迹做重建与模拟，含与神经ODE等基线的对比评估。但证据仅为摘要，合成数据为主，缺少全文方法、代码与实验细节，故按规则暂缓而非直接纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1355727)；模型：qoder-cn/dfmodel。

### [SurgGenesis: A Generative Surgical World Model for Future-Aware Surgical Understanding](https://arxiv.org/abs/2611.32054)

- 标识：`p-7ee72887d036f0398e29`；发表：2026-11-24；发现：2026-11-29
- 主题：Surgical Simulation and Embodied Healthcare
- 状态：建议纳入，待审核

SurgGenesis 提出文本可控的生成式外科世界模型，在潜空间中根据历史内镜帧和结构化手术阶段及器械-动词-目标提示预测未来状态，并用三阶段渐进 LoRA 适配视频扩散模型；通过预测差距、时序地平线、IVT 识别以及分割、3D 重建和长尾增强进行评估。

限制：作者指出表1协议不同，并非受控排名；所提供全文未展示真实临床部署或机器人闭环控制，外推性仍受限。

判断：全文表明其以外科视频观测为状态，学习并滚动预测未来潜状态，且有真实未来对比、IVT 识别和下游任务等已实现评估，故建议纳入。

证据层级：full_text；[来源](https://arxiv.org/html/2611.32054v1)；模型：qoder-cn/dfmodel。

### [On-Chip Biomimetic Intelligence: Integrating Adaptive Molecular Sensing With Longitudinal Proteomic Profiling for Advanced Disease Diagnostics.](https://pubmed.ncbi.nlm.nih.gov/42989462/)

- 标识：`p-83c5441618463b0174e3`；发表：2026；发现：2026-11-08
- 主题：Computational Biology and Cellular Dynamics、Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

提出“片上仿生智能”框架，把仿生分子识别与转导、事件驱动局部推理、纵向蛋白面板监测以及患者特异数字孪生/PBPK模型耦合起来，用于诊断、治疗反应与剂量预测及受限的闭环治疗。整体为前瞻性整合路线，而非已完成系统。

限制：所提供全文为Perspective，核心架构仍属模块整合设想；未报告端到端实现、训练细节或实验评估，无法核验预测与控制性能，也无法核验代码可用性。以上仅为摘要与全文可见证据的限制。

判断：文章讨论分子与蛋白传感、潜状态动力学及患者数字孪生的医学应用，并引入干预变量与因果验证要求；但所提供全文显示该框架尚为设想，缺少已实现的端到端 rollout 与实验评估，故按综述/展望归为 related。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13740335/fullTextXML)；模型：qoder-cn/dfmodel。

### [Recurrent latent dynamics in spinal circuits enable a digital twin of autonomic state transitions.](https://pubmed.ncbi.nlm.nih.gov/42990874/)

- 标识：`p-85001ac2d610dca3da47`；发表：2026-10-26；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

该文提出基于流形的脊髓IML神经活动模型，将低维环状流形作为RNN动态储层，重构自主神经状态与血压的非线性动态，指向闭环脊髓神经调控。

限制：所提供摘要未报告定量评估指标、代码或闭环实验；仅凭摘要无法核验操作式预测/rollout及动作条件状态传播。

判断：摘要显示生理状态建模与重构，但未明确报告候选动作条件下的状态传播或操作式预测/rollout，且仅有摘要证据，故暂缓纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42990874/)；模型：qoder-cn/dfmodel。

### [Digital twin-based simulation of physiological responses to prone positioning in mechanically ventilated ICU patients.](https://europepmc.org/article/MED/43102777)

- 标识：`p-86b4e5f8c34ebbb9c267`；发表：2026-11-27；发现：2026-11-29
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：待核验

该研究基于AmsterdamUMCdb构建ICU机械通气患者的数字孪生，用循环神经网络编码干预前状态，并以对照组稀疏加权混合构造合成孪生，模拟俯卧位通气对氧合、机械功、通气比、动态顺应性和心输出量的短期反事实效应，另用安慰剂检验考察仿真保真度。

限制：仅提供摘要，所提供摘要未报告完整模型结构、推演步长设置、代码或外部验证；无法核验实现细节与泛化性。按规则，纳入需全文证据，故当前不足以支持纳入。

判断：摘要已显示ICU俯卧位通气任务、患者特异性生理状态、基于学习的合成孪生反事实构造及安慰剂检验等评估线索，具备医学世界模型要素；但证据级别仅为摘要，纳入需全文证据，故暂缓而非排除。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43102777)；模型：qoder-cn/dfmodel。

### [Causal regulators of human T-cell and macrophage activation from perturbation screens, and a replicated coupling of T-cell exhaustion markers with macrophage M1 activation in patients under checkpoint blockade](https://europepmc.org/article/PPR/PPR1372075)

- 标识：`p-882c314e34b8a30dd3f0`；发表：2026-11-19；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

ImmunoTwin框架：利用公共CRISPRi Perturb-seq数据构建原代人CD4阳性T细胞与巨噬细胞的扰动调控图谱，并在七个队列90例及复制的六个队列86例接受检查点阻断的患者中检验T细胞耗竭标志与巨噬细胞M1程序的关联；作者预设的“患者层面数字孪生”预测判据未达成。

限制：仅有摘要，未提供方法细节、代码链接与完整实验；所提供摘要未报告可运行的跨状态转移模型或成功的前瞻性预测，作者自述数字孪生判据未满足，无法核验全文中的实现与验证情况。

判断：该工作属生物医学计算分析：由扰动筛查得到调控图谱，并检验患者队列治疗前后两类细胞程序之间的统计关联，设有预设判据并做了独立队列复制。但未见学习型或混合型状态转移模型、操作性推演与成功的前瞻性预测，预测判据自述未达成，因此仅为相关文献而非世界模型纳入对象。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1372075)；模型：qoder-cn/dfmodel。

### [Nonlinear stability phenotypes and collapse dynamics of multi-organ radiomics in total-body PET imaging: toward digital twin-oriented robustness assessment.](https://europepmc.org/article/MED/42899676)

- 标识：`p-8a815572639b6c939714`；发表：2026-10-30；发现：2026-11-04
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

该研究基于550例全身PET扫描，用列表模式子采样模拟剂量降低，提取107个影像组学特征，拟合器官与特征层面的非线性稳定性轨迹，刻画以sigmoid塌缩为主的稳定性表型与临界阈值，并提出面向数字孪生鲁棒性评估的框架。

限制：所提供摘要未报告可学习的状态转移模型、动作条件下的状态推演或滚动预测评估；稳定性仅随剂量降低因子变化，属描述性曲线拟合，代码与全文实验细节无法核验。

判断：该工作是对PET影像组学特征在不同剂量扰动下稳定性的非线性曲线拟合与表型刻画，虽以数字孪生鲁棒性评估为动机，但摘要未见明确的系统状态定义、学习式或混合式转移动力学及运筹化预测，故判为相关而非纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42899676)；模型：qoder-cn/dfmodel。

### [Validating complete-airway computational fluid dynamics (CA-CFD) predictions of regional aerosol deposition in human subjects: comparisons with in vivo data of pharmaceutical aerosol delivery during HFNC therapy.](https://pubmed.ncbi.nlm.nih.gov/42957071/)

- 标识：`p-973dc71a0df3e21f6364`；发表：2026-10-29；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该研究建立并验证完整气道CFD模型，模拟HFNC支持下药物气溶胶的区域沉积，并与gamma闪烁显像及SPECT-CT的人体数据比较；预测的肺沉积分数接近在体结果，显示递送效率低且区域分布高度异质。

限制：仅提供摘要，无法核验全文方法、代码与独立复现；所提供摘要未报告学习型或混合动力学，模型属机理CFD仿真，而非动作条件世界模型。

判断：摘要显示其为完整气道CFD机理仿真，具备医学任务、气道解剖状态、区域沉积输出及人体数据验证；但缺少学习或混合转移证据，属机理仿真器，故列为related而非suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42957071/)；模型：qoder-cn/dfmodel。

### [Multimodal Digital Twin Architecture for Patient Monitoring in Art Therapy](https://europepmc.org/article/PPR/PPR1360320)

- 标识：`p-9a83bf68b2418712a257`；发表：2026-11-06；发现：2026-11-15
- 主题：Treatment Planning and Clinical Decision Support
- 状态：待核验

提出一种用于艺术治疗患者监测的多模态数字孪生架构：用ConvNeXt V2、Wav2Vec2.0与TCN提取面部表情、语音、生理与交互行为表征，经Mamba状态空间模型与Q-Former跨模态注意力融合，以Neural ODE同步患者孪生状态，并用混合专家模型预测治疗反应、生成自适应治疗处方。

限制：仅有摘要：未报告数据集、受试者规模、对照设计、消融与统计显著性，也无法核验候选治疗动作是否改变孪生状态传播及是否进行多步滚动推演；未提供代码或临床验证信息，故不作纳入判断。

判断：摘要显示明确的医学任务（艺术治疗监测）、患者状态、可学习时序动力学（Mamba/Neural ODE）与已实施的预测评估指标，具备数字孪生式建模范畴；但所提供摘要未报告动作条件化状态传播与多步rollout细节，证据不足以支持suggest_include，按规则宜暂缓。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1360320)；模型：qoder-cn/dfmodel。

### [Speech Signal Processing and Deep Neural Modeling for Pronunciation Evaluation in College English Teaching.](https://pubmed.ncbi.nlm.nih.gov/42980249/)

- 标识：`p-9ded0bb875048559b076`；发表：2026-11-03；发现：2026-11-08
- 主题：待分类
- 状态：机器建议排除，待抽查

提出CP-NDTF框架，结合语音信号处理、深度神经网络与动态状态空间学习，对大学英语发音进行可复现的自动评估；在L2-ARCTIC语料上与静态DNN打分基线比较，并做扰动鲁棒性测试。

限制：仅提供摘要，无法核验完整方法、代码与实验细节；研究对象为英语发音学习，非生物医学任务；作者亦声明设备级部署与前瞻性教学验证尚未进行。

判断：该工作属语音信号处理与教育测量领域，缺乏生物医学任务与生物医学系统状态；虽含潜在发音状态更新与动态状态空间建模，但既不涉及临床/生理/分子等对象，也未报告操作性临床预测性rollout，因此超出本综述范围。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42980249/)；模型：qoder-cn/dfmodel。

### [Laboratory medicine 2050: from testing to health intelligence network, a vision from the IFCC Emerging Technologies Division.](https://pubmed.ncbi.nlm.nih.gov/42492578/)

- 标识：`p-9e8018b38fab8526e8e2`；发表：2026-07-27；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文为IFCC实验室医学2050前瞻综述，提出十项趋势与四个探索性情景，讨论AI、多组学、数字孪生及健康智能网络，但未提出具体可学习的生物医学世界模型或实现评估。

限制：所提供仅为摘要，无法核验模型方法、代码或实验结果；所述情景为前瞻愿景，非可操作预测或已实现的评估。

判断：摘要显示其为实验室医学前瞻综述/情景分析，属生物医学相关综述；有疾病预测与干预等医学任务背景，但未报告具体系统状态、学习/混合转移动力学、可操作 rollout 或已实现评估，故不能 suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42492578/)；模型：qoder-cn/dfmodel。

### [InSilico-K: a drug-agnostic digital twin showing that molecular weight, not molecular target, governs biologic delivery and its telmisartan-mediated rescue in non-small cell lung cancer](https://europepmc.org/article/PPR/PPR1360194)

- 标识：`p-9fa0b36cfd1879b82ca5`；发表：2026-11-06；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

提出药物无关数字孪生框架，以分子量为唯一药物参数，结合CT瘤体积、平均动脉压和白蛋白估算肿瘤间质液压力，模拟替米沙坦减压后大分子扩散及计算机模拟病理完全缓解，并在虚拟非小细胞肺癌患者中比较十七种药物。

限制：仅见摘要；模型为确定性机制模拟，仅用单一虚拟患者，所报告疗效获益均为计算机模拟，作者仅提出窗口期组织验证设想；完整方法、代码与外部验证无法核验。

判断：摘要明确为非小细胞肺癌药物递送数字孪生，含患者与生理状态、机制性时间演化和虚拟患者模拟评估；但转移动力学为确定性机制模型而非学习或混合模型，且仅单一虚拟患者、无真实组织验证，故按标准归为相关而非建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1360194)；模型：qoder-cn/dfmodel。

### [Toward Predicting Oral Absorption of Macrocyclic Peptides: A Quantitative Framework for P-glycoprotein-Mediated Efflux and Its Application to In Vitro Screening.](https://europepmc.org/article/MED/43073632)

- 标识：`p-af6314646f44292d37b2`；发表：2026-11-23；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

该研究建立稳态转运模型以定义P-gp饱和阈值Ca80，并用动态模型拟合LUNA18膜转运数据估计渗透性参数；建立两种Caco-2筛选法并用于38个大环肽，结合数字孪生与小鼠药代数据评估体内相关性，提出剂量感知的口服吸收预测框架。

限制：所提供摘要未报告完整模型结构、参数辨识与验证细节，也未给出代码或数据可得性；摘要仅提及数字孪生，未展示逐步状态推演或候选干预改变状态传播的证据；学习型转移动力学证据不足，无法核验。

判断：属于药代/分子转运的医学任务，具有明确的分子与跨膜转运状态，并采用稳态与动态机理模型进行渗透性参数估计，且已用38个化合物与小鼠药代数据实施评估；但所提供摘要未报告学习或混合型转移动力学，也未展示可操作的时序 rollout（数字孪生仅一句提及），故证据不足，暂缓而非排除。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43073632)；模型：qoder-cn/dfmodel。

### [From obstetrics to reproduction: Preliminary Applications and clinical translation of digital twin technology](https://europepmc.org/article/PMC/PMC13814524)

- 标识：`p-b815724f511cddbd9871`；发表：2026-11-19；发现：2026-11-29
- 主题：Treatment Planning and Clinical Decision Support、Computational Biology and Cellular Dynamics、Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该综述聚焦产科与生殖医学中的数字孪生，梳理孕期监护、胎盘功能、辅助生殖与多囊卵巢综合征等应用，归纳机理、统计与AI三类建模范式，并讨论伦理、监管、前瞻验证、联邦学习等转化壁垒及短中长期发展路线。

限制：仅提供综述类全文：所报告的预测性能（如胎儿酸碱状态、分娩方式）均引自被引原始研究，非本文自有实验；临床场景属概念性示例，所提供文本未报告本文自身的模型实现、代码发布或前瞻性验证结果。

判断：本文为综述/述评，未提出并评估自有的生物医学世界模型，故不满足suggest_include所需的已实现实验评估；但其系统覆盖患者级动态虚拟副本、生理隐状态推断、候选治疗方案模拟与病程预测，与生物医学世界模型主题高度相关，故归为related。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13814524/fullTextXML)；模型：qoder-cn/dfmodel。

### [Toward a multiscale digital twin brain framework for addiction: Neurobiological foundations and translational challenges.](https://europepmc.org/article/MED/43078382)

- 标识：`p-ba498285af9b40ab504d`；发表：2026-11-24；发现：2026-11-29
- 主题：Longitudinal EHR and Clinical Trajectories、Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文综述成瘾的多尺度数字孪生脑（DTB）概念框架，整合分子、细胞、神经环路、全脑网络与认知行为信息，讨论患者特异性表征、纵向多模态观测、混合机理/数据驱动建模及候选干预的计算机比较，并提出分阶段验证标准。

限制：仅提供摘要；该文为叙述性综述与概念框架，所提供摘要未报告已实现模型、操作性预测/rollout、实证评估或代码，无法核验全文方法、实验与临床获益。

判断：摘要显示这是一篇关于成瘾DTB框架的叙述性综述，包含患者状态、混合建模与纵向预测设想；但摘要级综述不能suggest_include，且所提供摘要未报告已实现系统、操作性rollout或实证评估，故列为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43078382)；模型：qoder-cn/dfmodel。

### [A digital twin roadmap for adult spinal deformity.](https://pubmed.ncbi.nlm.nih.gov/42975781/)

- 标识：`p-c871f470abda8f63a3f7`；发表：2026-11-03；发现：2026-11-04
- 主题：Treatment Planning and Clinical Decision Support、Surgical Simulation and Embodied Healthcare
- 状态：相关综述／资源

该文为成人脊柱畸形（ASD）数字孪生的叙述性综述与路线图：把五组件医学数字孪生框架（患者、数据连接、患者代理模型、接口、同步策略）映射到ASD的数据来源、计算模型、临床流程与验证路径，梳理分类系统、衰弱与骨健康指标、生物力学建模、运动分析、移动健康数据与机器学习风险计算器等可作为孪生输入的现有工具，并提出从回顾性回放到影子模式、再到受监管临床试点的分阶段构想。

限制：仅有摘要，所提供摘要未报告任何已实现的孪生系统、方法细节或定量评估结果，也无代码或数据可用性信息，因此无法核验其仿真流程与验证效果；路线图属概念性提议。

判断：该文明确指出目前尚不存在成熟的成人脊柱畸形数字孪生，其贡献是框架映射与分阶段路线图，而非已实现的动力学模型、运行式预测或已实施的评估实验。因此不满足建议纳入所需的医学任务、系统状态、学习或混合转移、运行式预测及已实施评估等证据；但全文围绕患者特异性仿真与治疗路径比较，与生物医学世界模型主题直接相关，故判为相关综述。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42975781/)；模型：qoder-cn/dfmodel。

### [Large language models as oncology world models](https://arxiv.org/abs/2611.18994)

- 标识：`p-d27708aa7de7ee53703f`；发表：2026-11-13；发现：2026-11-22
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：待核验

该文把大语言模型当作肿瘤学世界模型来考察：仅给定肿瘤类型时生成的患者高度同质，系统改变特征后部分遵循生物标志物与治疗逻辑，并在延续真实患者轨迹时预测12个月生存，提出临床状态空间表示框架。

限制：仅提供摘要，无法核验全文方法、代码与实验细节；生存预测仅为单一场景对比，数字孪生与临床效用未经验证，所提供摘要未报告外部验证。

判断：摘要显示患者状态、时序延续与生存预测评估，具备医学任务与推演要素；但纳入需全文证据，当前仅有摘要，无法核验完整方法与实现，故暂缓而非排除。

证据层级：abstract；[来源](https://arxiv.org/abs/2611.18994)；模型：qoder-cn/dfmodel。

Full-text access failed (HTTPError); abstract retained.

### [Digital Twin-Guided Personalized Nutrition for Prediabetes in Primary Care: A Simulation-Based Technical Feasibility Study and Pragmatic Trial Protocol.](https://europepmc.org/article/MED/43064522)

- 标识：`p-d9b58008fd10fdb6bccb`；发表：2026-11-20；发现：2026-11-22
- 主题：Treatment Planning and Clinical Decision Support
- 状态：待核验

提出面向糖尿病前期的临床医生监管数字孪生营养决策支持框架，整合CGM、HRV、活动、睡眠和饮食数据，以42天合成场景评估软件集成与约束合规性，并给出未来随机试验方案。

限制：仅摘要；技术可行性基于合成场景，未报告学习/混合状态转移的明确证据，也未验证生理有效性、临床效果或安全性。

判断：摘要显示医学任务、个体状态空间与42天仿真评估，但未提供学习/混合状态转移或候选动作改变传播状态的明确证据；仅摘要且为合成技术可行性，故建议hold。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43064522)；模型：qoder-cn/dfmodel。

### [A 3D PINN-Based Framework for Patient-Specific Pulmonary Hemodynamics Using Windkessel Models](https://arxiv.org/abs/2611.27351)

- 标识：`p-db6926743b4b1cfe0d13`；发表：2026-11-20；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：建议纳入，待审核

提出三维PINN框架，将Navier–Stokes方程与RCR Windkessel出口条件耦合，用于患者特异性肺动脉搏动血流；通过压力分解与质量守恒约束重建速度/压力场，并在合成数据上反演出口阻力与顺应性参数。

限制：反向问题仅用无噪声合成数据，壁面刚性且入流给定；局部压力/近壁速度仍有残差，未验证临床噪声与4D Flow数据。

判断：该文面向肺动脉血流动力学，以患者特异性三维几何为状态，融合PINN与RCR微分方程进行时间推进，复现两个心动周期的出口流量/压力并与FEBio对比，且完成参数反演评估，符合医学任务、状态、混合动力学、预测/rollout与实现评估要求。

证据层级：full_text；[来源](https://arxiv.org/html/2611.27351v1)；模型：qoder-cn/dfmodel。

### [A theranostic latent representation framework for multi-lesion aggregation and heterogeneity quantification: application to multicenter ¹⁷⁷Lu-DOTATATE SPECT/CT imaging.](https://europepmc.org/article/MED/43085076)

- 标识：`p-e56347e184441220e684`；发表：2026-11-19；发现：2026-11-29
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

提出基于ComBat与PCA的¹⁷⁷Lu-DOTATATE SPECT/CT多病灶放射组学潜表征框架，聚合病灶嵌入形成患者级异质性指标，并用扰动模拟评估潜空间稳定性，提出面向数字孪生的探索。

限制：仅摘要证据；摘要未报告学习到的状态转移、动作条件或时序预测与推演，扰动模拟仅评估潜空间稳定性，数字孪生属展望，无法核验。

判断：该文提出多中心SPECT/CT放射组学潜表征与病灶聚合，属医学影像表征研究；摘要仅展示聚类和扰动稳定性，未报告学习或混合转移与操作化预测推演，故不满足世界模型纳入标准。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43085076)；模型：qoder-cn/dfmodel。

### [Optimizing AIS surgery with a digital twin framework integrating AI and personalized biomechanical modeling.](https://europepmc.org/article/MED/43004052)

- 标识：`p-e790c8b1f468bd8d42b8`；发表：2026-11-09；发现：2026-11-15
- 主题：Surgical Simulation and Embodied Healthcare、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该研究针对青少年特发性脊柱侧凸后路融合，构建患者特异性数字孪生，将AI预测的器械参数与多体动力学模拟结合，对每例972种构型进行多目标优化并与模拟外科医生构型比较。优化构型使用更少螺钉和融合节段，模型矫正与负荷相当；作者强调需前瞻性验证。

限制：仅基于摘要；摘要未报告代码、完整方法细节或前瞻性临床验证。模拟转移动力学为确定性生物力学模型，AI主要用于器械参数预测与优化，无法核验学习型或混合型状态转移，因此不满足world-model核心纳入条件。

判断：摘要显示明确的AIS手术规划任务、患者特异性脊柱状态、候选器械参数改变模拟状态的大规模rollout及MANOVA评估；但状态转移由确定性物理模拟驱动，AI用于参数预测/优化而非学习或混合转移动力学，故按机制型手术模拟器归为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43004052)；模型：qoder-cn/dfmodel。

### [Computational model for Rumination as Self-Supervised Learning in a World Model](https://europepmc.org/article/PPR/PPR1375425)

- 标识：`p-e7e06e3ca6c5f264dcb2`；发表：2026-11-23；发现：2026-11-29
- 主题：待分类
- 状态：相关综述／资源

该文将反刍建模为世界模型中的递归自监督学习：社会挫败先形成威胁信念，内部模拟经验反复更新信念；数值模拟显示正负学习率均可产生易感与韧性等分歧性威胁感知。

限制：仅有摘要；未报告代码、完整实验细节或临床验证，模型实现与外部效度无法核验，且未提供患者数据或临床任务。

判断：摘要提出机制性世界模型并用数值模拟研究反刍，涉及应激相关精神障碍，但任务是认知机制建模，未见临床预测、干预或患者数据评估，故不作纳入建议。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1375425)；模型：qoder-cn/dfmodel。

### [Digital-twin-guided nanophotonic ablation of superficial nonmelanoma skin cancer: A conceptual roadmap toward clinician-supervised control.](https://europepmc.org/article/MED/43103188)

- 标识：`p-eb178fe4a74ee5bb7e5f`；发表：2026-11-25；发现：2026-11-29
- 主题：Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该综述提出数字孪生引导的纳米光子消融概念框架，整合组织光学、热传输与治疗反应模型，并用光学、热和光声数据更新，以支持医生监督下的闭环剂量、边缘评估与决策辅助。

限制：仅为摘要级综述与概念路线图；所提供摘要未报告已实现的动力学模型、运行式滚动预测、代码或临床验证，闭环自适应控制仍属设想，无法核验。

判断：该文为摘要级综述，提出皮肤癌消融的数字孪生与自适应能量递送框架，含患者特异组织状态与机制建模设想，但未报告已实现的学习/混合转移动力学、运行式预测评估或临床验证；按综述规则归为相关。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43103188)；模型：qoder-cn/dfmodel。

### [Reimagining antimicrobial resistance: AI-driven predictive epidemiology and the C-AMRE framework for next-generation antibiotic discovery.](https://pubmed.ncbi.nlm.nih.gov/42562952/)

- 标识：`p-f07bebc7334c95ac54d8`；发表：2026-08-06；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该综述提出C-AMRE框架，整合进化智能、AI、基因组监测、分子模拟与数字孪生，用于预测耐药演化、设计抗生素并模拟患者感染与PK-PD，强调从检测转向预测和自适应干预。

限制：所提供摘要未报告具体模型、代码或已实施的定量评估，无法核验预测性能与临床效用。

判断：摘要级综述提出C-AMRE与数字孪生用于耐药预测和个体化治疗，但未展示已实现的系统状态转移或定量评估；按综述处理为related，而非suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42562952/)；模型：qoder-cn/dfmodel。

### [Population-level emulation enables fast Bayesian calibration of cardiac digital twins](https://europepmc.org/article/PPR/PPR1364816)

- 标识：`p-f7801c3524202da82a34`；发表：2026-11-11；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

提出群体级高斯过程代理模型，将患者特征PCA潜编码与模型参数联合输入，在26例CRT队列上一次性训练，实现无需新增仿真的贝叶斯校准；约1分钟/患者，并用MONARCH全模型验证后验预测，校准孪生复现约80%临床靶标。

限制：全文证据显示队列仅26例、模型为降阶心血管模型；代理仅映射参数与患者特征到10个标量靶标，未展示动作条件干预或未来轨迹的操作性预测，CRT规划仅为展望。

判断：该文属生物医学数字孪生校准：有患者生理状态、机制性循环动力学和完整仿真评估，但代理模型用于静态标量靶标校准，未展示候选治疗动作改变传播状态的操作性预测/rollout，故不作为世界模型纳入，列为相关。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13778935/fullTextXML)；模型：qoder-cn/dfmodel。

### [Learning Land-Surface Hydrology World Model from Satellite Observations](https://arxiv.org/abs/2611.28963)

- 标识：`p-f832b99fa0db8d2dc222`；发表：2026-11-21；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

LandWM以降雨为动作，从SMAP/CYGNSS学习9 km网格陆地水储量潜状态，用物理观测算子和质量守恒转移约束，并在双实验与真实站点上评估开环预报及反事实降雨响应。

限制：所提供全文显示研究区域为美国南部大平原，属陆地水文而非生物医学场景；无临床、细胞或分子任务，元数据标签只能作最近邻映射，无法核验医学应用。

判断：论文是陆地水文世界模型：降雨为动作、土壤水储量为状态、质量守恒转移、开环rollout及探针/双实验评估均有实现；但缺乏医学任务和生物医学状态，故按范围排除。

证据层级：full_text；[来源](https://arxiv.org/html/2611.28963v1)；模型：qoder-cn/dfmodel。

### [Tumor digital twins uncover therapeutic strategies in triple-negative breast cancer.](https://europepmc.org/article/MED/42933397)

- 标识：`p-f876fb8d6d6b703c1671`；发表：2026-10-28；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文提出三阴性乳腺癌数字孪生框架：基于先验知识构建基因与蛋白相互作用的机制性定性网络，用患者分子数据参数化，识别耐药机制并提出个体化治疗方案；并利用PARTNER随机试验临床数据验证治疗反应预测及生物标志物。

限制：仅摘要可核验：未报告具体建模与参数估计方法、代码或状态随时间的推演；无法核验候选治疗是否改变网络传播状态，也未证明临床获益。

判断：具备医学任务、分子/患者状态及临床数据评估，但摘要显示为机制性定性网络，未见学习或混合转移及操作性状态推演，故不作为建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42933397)；模型：qoder-cn/dfmodel。

### [Mechanomedicine for Lung Transplantation: From Multiscale Forces to AI-Assisted Translation.](https://europepmc.org/article/MED/43052020)

- 标识：`p-0a3113c12e201ff94ba7`；发表：2026-11-18；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics、Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

本文综述肺移植机械医学，串联器官与细胞力学、计算流体/结构建模、AI影像及生理轨迹分析，并讨论EVLP数字孪生、风险分层和机械治疗转化。

限制：所提供全文为叙述性综述与研究展望，未提出并实现可学习/混合状态转移的世界模型；所引EVLP数字孪生仅为他人概念验证，缺少作者实施的operational rollout与评估。

判断：文章是全文综述，系统讨论肺移植机械医学、计算建模和AI辅助评估，但自身未给出可学习/混合转移动力学模型，也未实施前瞻rollout或评估；数字孪生仅作为研究路线图和引用证据出现，故归为related。

证据层级：full_text；[来源](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13781640/fullTextXML)；模型：qoder-cn/dfmodel。

### [AI-Enabled Patient Profiling for Personalized Nursing Care and Health Support: Scoping Review.](https://europepmc.org/article/MED/42955065)

- 标识：`p-0cddb9f876c8091ae26a`；发表：2026-10-29；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

这是一篇范围综述（摘要级证据），系统梳理了AI赋能患者画像在个性化护理与健康支持中的应用，涵盖患者画像、数字表型、临床亚型、数字孪生和大语言模型个性化等形态，并指出多数研究仅评估算法性能、可行性与可用性。

限制：仅提供摘要，所提供摘要未报告作者自行实施的状态转移建模、随访推演或对照实验，也未给出代码或数据链接；纳入研究的方法细节与代码可用性无法核验，需查阅全文后判断。

判断：该文为范围综述，摘要显示其归纳的是患者画像、分群与数字表型等表征与分类工作，缺乏可核验的学习或混合状态转移动力学、操作性预测/推演以及作者自身实施的评估；按规则综述只能判为相关，且摘要级综述不能建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42955065)；模型：qoder-cn/dfmodel。

### [ColonoWorld: Camera-Controlled Full-Procedure Colonoscopy Video Generation](https://arxiv.org/abs/2611.30372)

- 标识：`p-1266e5cab6cc57ea5dba`；发表：2026-11-23；发现：2026-11-29
- 主题：Medical Imaging and Radiology、Surgical Simulation and Embodied Healthcare
- 状态：建议纳入，待审核

提出结肠镜世界模型ColonoWorld：以相机轨迹和可编辑的全结肠三维管状几何为条件，并可在指定位置加入息肉、器械与冲洗；基于体内视频微调图像到视频扩散模型，使生成视频跟随指令运动且解剖一致，并可分块生成盲肠到直肠的全流程。

限制：证据来自全文，但相机轨迹由算法重建，全流程基准使用合成结肠几何；模型假设窗口内几何整体不变，未建模蠕动等强形变；未训练导航策略，也未验证临床获益；代码与标注仅称将发布。

判断：满足结肠镜医学任务、解剖状态、学习式动作条件时空转移、全流程长程推演及已实现的定量评估；但缺少策略闭环与临床验证，故建议纳入而非视为已批准。

证据层级：full_text；[来源](https://arxiv.org/html/2611.30372v1)；模型：qoder-cn/dfmodel。

### [Nanoengineered Living Microbial Therapeutics: Metabolic Programming, Targeted Drug Delivery and Emerging Theranostic Applications](https://europepmc.org/article/PPR/PPR1378387)

- 标识：`p-1599570d9e12566f721c`；发表：2026-11-25；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该文综述工程化活体微生物疗法，涵盖底盘选择、代谢工程、基因回路、纳米递送与磁引导，并讨论机器学习、代谢建模及数字孪生等计算方向，强调转化挑战。

限制：仅基于摘要；无法核验全文方法、代码或实验；数字孪生等属展望，所提供摘要未报告可操作的预测或推演评估。

判断：摘要为综述，虽涉及微生物治疗及计算建模与数字孪生概念，但未报告可实现的医学世界模型、状态转移、操作式预测或评估；按规则综述归为相关。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1378387)；模型：qoder-cn/dfmodel。

### [Dysregulation of the kynurenine pathway in Parkinson's disease: a review of systems biology and multi-omics.](https://europepmc.org/article/MED/43068983)

- 标识：`p-1965bc05b1484071ffb3`；发表：2026-11-22；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

该文为综述，系统评估基因组、转录组、蛋白组、代谢组、脂质组与网络建模证据，探讨犬尿氨酸通路失调与帕金森病的关联，并讨论靶向IDO1、TDO2、KMO的酶抑制、蛋白降解、药物重定位及中枢递送策略，以及单细胞、空间组学与数字孪生建模等新兴方向。

限制：仅提供摘要：所提供摘要未报告任何已实现的世界模型、状态转移学习、轨迹推演或定量评测；亦无法核验代码、数据与模型细节。综述性质及人群异质、代谢物测量未标准化等局限为作者所述。

判断：属生物医学范围内的综述，涉及分子层面的机制与多组学，与生物医学世界模型相关；但摘要未给出医学任务下的系统状态定义、学习或混合转移、操作性预测或 rollout 及已实现评测，且摘要级综述不可 suggest_include，故判为 related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43068983)；模型：qoder-cn/dfmodel。

### [Skill-JEPA: Learning Planner-Aligned Action Spaces for World Models](https://arxiv.org/abs/2611.26825)

- 标识：`p-1c79a788949d87524694`；发表：2026-11-19；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

Skill-JEPA 为 JEPA 世界模型学习与规划器对齐的动作空间：用状态条件 VAE 将动作块编码为服从标准高斯先验的潜“技能”，世界模型改为预测技能的效果，CEM/iCEM/MPPI/PS 在技能空间内搜索并无须改动。三个世界模型、五个机器人仿真任务上，远距离目标成功率由 42% 升至 62%，AntMaze 两格目标由 0.4% 升至 38%。

限制：全部实验限于机器人仿真的视觉规划基准（Two-Rooms、Push-T、OGBench-Cube、Reacher、AntMaze），仅单一种技能长度、raw-action 基线与高斯初始化规划器；所提供全文未涉及任何医学数据、患者、细胞或分子动力学，也无临床验证与医学任务定义。

判断：该文研究机器人视觉世界模型的动作空间对齐与长程规划，评测均为机器人/控制仿真基准，没有医学任务、患者或生理状态，不具备生物医学范围；其学习式潜空间转移与规划虽技术相关，但对象非生物医学系统，故按非本领域排除而非纳入。

证据层级：full_text；[来源](https://arxiv.org/html/2611.26825v1)；模型：qoder-cn/dfmodel。

### [A Reduced-Order Proof of Concept for AI-Guided Scenario-Criticality Search and VVUQ in a Battery-Electric Rail Vehicle Cell Digital Twin](https://europepmc.org/article/PPR/PPR1375681)

- 标识：`p-261659c39444f5ed482f`；发表：2026-11-24；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

该文为电池电动轨道车辆锂离子电芯的数字孪生概念验证：定义四维工况空间与含BMS过流跳闸的非连续临界性评分，用差分进化搜索可靠性关键工况，并与穷举网格及随机搜索比较效率。全文不涉及任何生物医学对象或医学任务。

限制：仅有摘要；模型常数与地形为假设，DE仅运行一次，作者自称是算法概念验证而非经过验证的整车系统。所提供摘要未报告临床或生理学评估，亦无法核验代码与完整实验细节。

判断：研究对象为BERV锂离子电芯的等效电路与老化参数，任务为工程可靠性工况搜索与VVUQ，缺少医学任务、患者/细胞/分子等生物医学状态，也无生理或临床轨迹的动态建模，超出本综述的生物医学范围；其数字孪生+情景搜索的方法论与医学世界模型有形式相似性，但不构成生物医学证据。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1375681)；模型：qoder-cn/dfmodel。

### [New technologies and cardiovascular longevity: From reactive cardiology to proactive longevity engineering.](https://europepmc.org/article/MED/43103554)

- 标识：`p-289bcb2184436e168841`；发表：2026-11-27；发现：2026-11-29
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该叙述性综述梳理心血管长寿相关技术，包括影像人工智能、生物标志物、可穿戴监测、基础模型、数字孪生与衰老时钟，并按可测量、增量预后及治疗改善结局三级证据框架评估，指出多数标志物尚未达到改善结局的证据层级。

限制：仅提供摘要，无法核验全文方法、模型实现、代码或实验细节；所提供摘要未报告可复现的世界模型、状态转移动力学或操作性预测推演评估。

判断：摘要为叙述性综述，涉及数字孪生与风险预测等主题，但未呈现具体系统状态、学习或混合转移动力学、操作性预测推演或已实施的模型评估；按规则综述归为相关，且摘要级综述不能建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43103554)；模型：qoder-cn/dfmodel。

### [Digital twin control framework uncovers individualized cross-scale links between functional connectivity deviations, communication impairment, and molecular mechanisms in autism.](https://pubmed.ncbi.nlm.nih.gov/42918437/)

- 标识：`p-28fd16540d52d28aa2c6`；发表：2026-10-23；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

提出基于深度对比学习的数字孪生对照框架，量化自闭症个体功能连接偏差，并关联ADOS沟通评分、转录组、神经递质与线粒体图谱，强调跨尺度机制。

限制：所提供仅为摘要；未报告时序状态转移、动作条件或前瞻性rollout评估；全文方法与代码无法核验。

判断：该研究用深度对比学习构建数字孪生对照以量化个体FC偏差并做临床与分子关联，属静态表征分析；摘要未报告学习到的状态转移或运营性预测/rollout，故不作为世界模型纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42918437/)；模型：qoder-cn/dfmodel。

### [Next-Generation Nano-Biosensing Wearables: AI/ML-Driven Innovations in Breast Cancer Diagnostics.](https://europepmc.org/article/MED/43102000)

- 标识：`p-2fac590ee7de18ebf4b8`；发表：2026-11-27；发现：2026-11-29
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

该文综述用于乳腺癌检测的可穿戴与AI辅助纳米生物传感器，涵盖热/电磁传感及数字孪生，强调无创、快速和个性化诊断，但未提出世界模型。

限制：仅提供摘要，无法核验全文方法、代码或实验；所提供摘要未报告状态建模、学习转移、rollout或实现评估。

判断：摘要为综述，讨论生物传感器与AI用于乳腺癌诊断，但未提出可学习状态转移的世界模型，也无动作条件推演或实现评估；按规则综述归为related。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43102000)；模型：qoder-cn/dfmodel。

### [Artificial intelligence in pediatric nephrology: current applications and emerging frameworks for evidence generation.](https://pubmed.ncbi.nlm.nih.gov/41739204/)

- 标识：`p-304203b461b8ba725929`；发表：2026-02-25；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support、Medical Imaging and Radiology
- 状态：相关综述／资源

该叙述性综述概述人工智能在儿童肾脏病学中的诊断支持、预后建模、影像分析、治疗个体化以及数字孪生和虚拟试验等应用，并讨论伦理、监管与公平问题。

限制：仅提供摘要，属叙述性综述；所提供摘要未报告具体模型、状态转移、滚动式预测评估或代码实现，无法核验系统性能与临床获益。

判断：摘要显示这是关于儿童肾脏病学人工智能应用的叙述性综述，涉及预后建模与数字孪生等医学预测主题；但缺少具体系统状态、学习或混合转移及已实施评估的证据，综述按规则归为related，不能suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/41739204/)；模型：qoder-cn/dfmodel。

### [Navigating the Drought Tolerance-Yield Trade-Off in Triticeae Cereals: From Molecular Networks to Climate-Resilient Breeding.](https://europepmc.org/article/MED/43053558)

- 标识：`p-31190555d3df63efee2e`；发表：2026-11-18；发现：2026-11-22
- 主题：待分类
- 状态：机器建议排除，待抽查

该综述梳理小麦族作物（小麦、大麦）耐旱与产量权衡的分子机制，包括转录级联、ABA 信号与激酶/磷酸酶/泛素化等翻译后修饰，并评述 GWAS、多组学、单细胞转录组、AI 表型与多重 CRISPR 等加速育种手段，提出整合合成生物学与数字孪生建模的研究框架。

限制：所提供仅为摘要，无法核验任何模型实现、代码或实验评估；研究对象为农作物分子育种，而非生物医学系统，所提供的摘要文本中未报告患者、生理或细胞状态建模与预测实验。

判断：主题为小麦族作物耐旱—产量权衡的分子网络与育种策略，属农业植物科学，不属题目界定的生物医学范围（临床、生理、细胞、分子药理等）；且为仅摘要的综述，无医学任务、系统状态、学习型或混合转移、前瞻推演与已实现评估。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43053558)；模型：qoder-cn/dfmodel。

### [Gadoxetic acid in China: a narrative review of the 15-year journey and the road ahead.](https://pubmed.ncbi.nlm.nih.gov/42999357/)

- 标识：`p-32d1e18477f8c056e36a`；发表：2026-09-30；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文为叙述性综述，回顾钆塞酸二钠在中国十五年来的肝胆影像临床应用：其特异性摄取有助于早期小肝癌检出，定量成像可用于评估肝功能储备及肝切除后肝衰竭风险，并展望与影像组学、深度学习及“数字孪生”的整合。

限制：仅有摘要，无法核验全文方法、实验与代码。所提供摘要未报告状态转移建模、时序推演或本综述自身实现的评估实验；数据驱动框架与数字孪生属未来设想，摘要亦未给出具体实现。

判断：该文属综述，摘要内容是对比剂的临床应用回顾与未来数据驱动框架展望，未提供学习或混合的动力学转移模型、可操作的预测推演及已实现的评估，因此按规则判为相关而非纳入；也不因摘要缺失而断言全文无方法或代码。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42999357/)；模型：qoder-cn/dfmodel。

### [Multilevel Integration of Artificial Intelligence and Wearable Biosensors for Precision Health and Clinical Translation.](https://pubmed.ncbi.nlm.nih.gov/43008140/)

- 标识：`p-3457f06babb4cc92d83e`；发表：2026-11-10；发现：2026-11-15
- 主题：Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该综述提出AI与可穿戴生物传感器三级集成框架，从信号解读、传感协同优化到系统级健康判断，并讨论闭环决策、多模态融合及对压力、代谢、神经和眼科疾病的预测管理。

限制：仅提供摘要，无法核验具体模型、状态转移、多步推演或代码；所提供摘要未报告实现级评估，也未给出候选动作改变传播状态的证据；不能据此认定全文无方法或无代码。

判断：摘要显示其为AI与可穿戴生物传感器综述，涉及健康监测与疾病预测管理；但属综述且仅摘要，未呈现可用于世界模型建模的明确状态变量、学习/混合状态转移、操作级预测推演及已实现评估，故建议related。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/43008140/)；模型：qoder-cn/dfmodel。

### [Digital Twin-Based Risk Stratification Integrating Aortic Shape and Wall Mechanics in Acute Uncomplicated Type B Aortic Dissection](https://europepmc.org/article/PPR/PPR1361020)

- 标识：`p-399b5ad67356713928bf`；发表：2026-11-06；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该研究从400例急性非复杂性B型主动脉夹层患者数据库中取50例CTA，构建患者特异数字孪生，融合三维主动脉形态与壁应力，并以留一交叉验证预测主动脉事件（干预或主动脉相关死亡）。多维模型1年无事件生存60.0%对96.0%，6年12.5%对68.9%，C-index为0.792。

限制：仅提供摘要；所提供摘要未报告学习或混合状态转移、时间 rollout、候选干预改变传播状态及外部验证细节。无法核验代码、完整方法或临床获益；该风险评分属静态分层，并非操作式预测。

判断：摘要报告50例CTA数字孪生、三维形态与壁应力及留一交叉验证事件预测（C-index 0.792），但核心是静态风险分层；未见学习或混合状态转移，也未见候选干预下的时间 rollout，按静态分类器不足判为 related。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1361020)；模型：qoder-cn/dfmodel。

### [A Real-World Model of Multidisciplinary Survivorship Care: Clinical Pathways, Patient-Reported Outcomes, and Implementation Challenges](https://europepmc.org/article/PPR/PPR1361790)

- 标识：`p-48abd530c490e3cef5be`；发表：2026-11-09；发现：2026-11-15
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：机器建议排除，待抽查

该研究回顾性描述多学科癌症生存者照护模式，分析NCCN问题清单和痛苦温度计等患者报告结局，并用网络分析刻画担忧之间的关联；就诊后痛苦评分显著下降。

限制：仅有摘要；所提供摘要未报告可学习的状态转移模型、运营预测/rollout或代码；无法核验全文方法与外部验证。

判断：该文是生存者照护模式与患者报告结局的网络分析，虽涉及患者状态和就诊前后变化，但没有学习/混合状态转移，也没有运营预测或rollout，不构成生物医学世界模型。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1361790)；模型：qoder-cn/dfmodel。

### [A Unified World Model in Human Posterior Parietal Cortex.](https://pubmed.ncbi.nlm.nih.gov/42990437/)

- 标识：`p-5f9efa0cf0140e937e0a`；发表：2026-11-01；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

研究在两名四肢瘫患者后顶叶皮层（SPL）植入微电极阵列，发现同一神经元群体参与直觉物理判断、提前预测运动物体碰撞，并编码手部动作意图，支持SPL作为统一物理世界模型的神经基质。

限制：仅有摘要；所提供摘要未报告计算模型实现、代码链接、临床获益或学习/混合状态转移细节，无法核验操作级评估协议与可复现性。

判断：该文提供神经科学证据，概念上与世界模型相关，但摘要未显示医疗任务、可学习/混合状态转移或计算化rollout，不满足suggest_include条件。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42990437/)；模型：qoder-cn/dfmodel。

### [\[Digital operating room-From dream to workflow\].](https://pubmed.ncbi.nlm.nih.gov/42862343/)

- 标识：`p-61cb80c63a8819dcd31c`；发表：2026-10-12；发现：2026-11-04
- 主题：Surgical Simulation and Embodied Healthcare、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

综述概述人工智能在创伤患者围手术期护理中的应用：术前AI规划工具有望提升效率，术中导航与机器人已较成熟并提高精度，未来环境AI与数字孪生可整合围术期数据、优化流程并辅助决策；同时指出数据异质性、标准化缺失与成本等障碍，并强调人类须保留对（半）自主系统的控制责任。

限制：仅有摘要：未报告具体模型架构、训练数据、算法细节，也未报告可核验的实现级实验、推演评估或代码链接。所提供摘要未报告操作级预测与评估结果，无法核验其动力学建模方式；亦无前瞻性临床验证信息。

判断：该文为数字手术室与围术期AI应用的综述性概览，涉及手术导航、机器人、数字孪生与工作流优化等医疗场景，但未提出具备学习或混合状态转移的世界模型，也无实现层面的预测与推演评测。按规则综述归为related，且摘要证据不足以suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42862343/)；模型：qoder-cn/dfmodel。

### [Fixing the Twin, Not the Detector: Sim-to-Real Roadside LiDAR Detection from Digital-Twin Data](https://arxiv.org/abs/2611.26035)

- 标识：`p-694eeb67c67a16d909d6`；发表：2026-11-19；发现：2026-11-22
- 主题：待分类
- 状态：机器建议排除，待抽查

该文报告城市数字孪生仿真到现实的路侧LiDAR检测流程：用纯合成数据训练CenterPoint检测器，通过对齐坐标、点密度与标注框约定、补足行人骑行者与街道杂波、按真实尺寸重建孪生目标等修正，在LUMPI赛道获第一、V2X-Real第五，并逐组件报告验证与测试增益。

限制：仅有摘要级证据，无法核验全文方法细节、代码或复现实验；该工作面向路侧交通LiDAR感知，未涉及任何医学任务、患者状态或生理/分子动力学，无法用于本综述的纳入判断以外的推断。

判断：任务为路侧LiDAR目标检测的仿真到现实域迁移，属自动驾驶/智慧交通感知，无医学任务、无患者或生理状态、无学习或混合状态转移与临床时序推演；按范围规则应排除，且不适用任何生物医学主题标签。

证据层级：abstract；[来源](https://arxiv.org/abs/2611.26035)；模型：qoder-cn/dfmodel。

Full-text access failed (HTTPError); abstract retained.

### [Advancing process control toward intelligent continuous biopharmaceutical manufacturing: Challenges, strategies, and future directions.](https://pubmed.ncbi.nlm.nih.gov/42472568/)

- 标识：`p-6d54950836d3f8e83dc0`；发表：2026-07-19；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

综述连续生物制药制造的过程控制，梳理从反馈控制到MPC、强化学习及PAT/数字孪生集成的策略，强调预测、自适应与风险感知控制，但未提出具体世界模型或实施评估。

限制：仅摘要；无法核验全文方法、实验、代码及生产验证；摘要未报告具体状态转移动力学、操作级rollout或已实施评估。

判断：该文为连续生物制药过程控制综述，涉及细胞培养至纯化、MPC/RL与数字孪生，属于相关背景；但非具体医学任务，且摘要未报告学习/混合转移动力学与实施评估，故不suggest_include，按综述列为related。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42472568/)；模型：qoder-cn/dfmodel。

### [Multimodality imaging to enhance substrate characterization for ventricular tachycardia ablation: what's new?](https://pubmed.ncbi.nlm.nih.gov/42989946/)

- 标识：`p-803c8e6f839da27d527c`；发表：2026-11-06；发现：2026-11-08
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该综述梳理多模态影像（CMR、CT、ICE）用于室速消融基质表征的最新进展，涵盖影像定义瘢痕的组织学验证、影像整合随机试验及数字孪生引导消融的首次临床使用，但未提出可学习的状态转移或时序预测模型。

限制：所提供摘要为综述，未报告模型架构、学习或混合状态转移、前瞻性 rollout 及代码；数字孪生引导消融仅一句提及，具体方法与验证无法核验。

判断：属影像引导室速消融的综述，具备明确医学任务与影像/解剖状态，但无学习或混合状态转移，也无操作性预测/rollout；数字孪生仅提及，摘要证据不足以纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42989946/)；模型：qoder-cn/dfmodel。

### [Digital Twins of Pregnancy from Public Single-Cell Data: An In-Silico Framework for Predicting Maternal Immune Responses to Infection and Vaccination](https://europepmc.org/article/PPR/PPR1372859)

- 标识：`p-868fd350b4b9a364b42e`；发表：2026-11-20；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

研究利用公共单细胞数据构建妊娠免疫数字孪生，建立免疫细胞状态图谱并预测妊娠状态，还开展计算机模拟恢复实验及跨队列干扰素特征验证。

限制：仅摘要级证据；所提供摘要未报告学习到的状态转移动力学、时序推演或完整实验细节，无法核验其是否满足世界模型的可推演动态要求。

判断：该摘要报告了妊娠免疫数字孪生、细胞状态图谱及交叉验证评估，但所提供摘要未报告学习到的状态转移动力学或操作性的时序预测与推演；静态图谱和分类读出不足以纳入，故暂缓。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1372859)；模型：qoder-cn/dfmodel。

### [Trustworthy Physiological Pain Monitoring through Digital Twin Adaptation and Selective Risk Control.](https://europepmc.org/article/MED/43077393)

- 标识：`p-8cbe18f24129961268db`；发表：2026-11-24；发现：2026-11-29
- 主题：Treatment Planning and Clinical Decision Support
- 状态：待核验

提出融合数字孪生自适应、不确定性预测、选择性风险控制与智能体决策支持的多模态疼痛监测框架；在PainMonit受试者分离评估中AUROC为0.806，选择性预测在50%覆盖下升至0.872。

限制：仅摘要证据：未报告状态转移、动作条件化推演或多步rollout，无法核验代码与全文实验；作者自述风险控制保证仅在不超过73%的受试者划分中成立。

判断：该工作针对多模态生理信号疼痛监测，包含数字孪生校准与选择性风险控制，属生物医学方法；但所提供摘要仅报告AUROC、F1、ECE等判别指标，未呈现可学习或混合状态转移、动作效应或多步操作化预测证据，无法核验，故暂缓而非排除。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43077393)；模型：qoder-cn/dfmodel。

### [ENGRAM: Reliability-Weighted Latent Fusion and Occlusion-Aware Layered Readout for Video World Models](https://arxiv.org/abs/2611.28136)

- 标识：`p-8fd2319e7aa551d4269e`；发表：2026-11-19；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

提出 Engram，一种面向相机条件视频世界模型的潜在空间记忆框架：用可靠性加权融合整合重复观测，并以遮挡感知分层读出多深度候选，在视频扩散模型上实现跨块生成与回访一致的新视角合成。

限制：全文为通用自然视频/3D场景生成，未涉及医学任务、生物医学状态或临床验证；所提供文本未报告医学应用。

判断：论文研究相机条件视频生成与新视角合成，缺少医学任务和生物医学状态；虽具备世界模型式记忆、rollout 与实现评测，但不满足生物医学纳入条件，故建议排除。

证据层级：full_text；[来源](https://arxiv.org/html/2611.28136v1)；模型：qoder-cn/dfmodel。

### [Towards a digital twin for precision diabetes care: a phenotypic mapping and virtual representation of a person living with type 1 diabetes in the SFDT1 study.](https://europepmc.org/article/MED/42951245)

- 标识：`p-a001c5dc2b739a2c7444`；发表：2026-10-28；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该研究基于SFDT1队列2187名成人1型糖尿病患者，用25项社会人口学、临床、生化与CGM变量经DDRTree降维构建七种可解释表型图谱，并在235名未见样本中验证结构与个体投影（R²0.85–0.98），另提供多语言应用与Steno风险评分。

限制：仅为摘要；方法属静态表型映射与个体投影，未报告状态转移、时间推演或动作条件化预测；R²衡量投影重构精度而非预测性能；所提供摘要未报告全文实验细节与代码链接，无法核验。

判断：文本覆盖医学任务与患者状态表征，但核心为降维表型图谱和风险评分，属静态表征与风险打分；未见学习或混合式状态转移、操作化滚动预测，也无可改变传播状态的候选动作证据，故不足以suggest_include，按规则列为相关。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42951245)；模型：qoder-cn/dfmodel。

### [A proposed organization of multifaceted knowledge in data repositories: structuring record collections and evidence sets for data lakehouses and moonshots.](https://pubmed.ncbi.nlm.nih.gov/42608552/)

- 标识：`p-a4fbaeac98f7c02bd914`；发表：2026-08-17；发现：2026-11-04
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该文提出PHENOM云平台框架，采用混合湖仓架构、自动化数据抽取转换加载流程、元数据模板与标准生物医学术语，将多来源、多时间尺度的创伤性脑损伤研究数据归入四类“数据箱”，以实现跨研究的可互操作整合与查询，并声称可支撑人工智能分析与数字孪生建模。

限制：所提供摘要未报告显式状态转移模型、动作条件动力学、预测滚动实验或定量预测评估；亦未报告代码或数据获取链接，平台实现细节无法核验。

判断：该文属生物医学数据基础设施与观点类工作，涉及生理、行为与环境多域纵向数据整合并提及数字孪生建模，与世界模型的数据层相关；但所提供摘要未报告具体医学任务、系统状态建模、学习或混合转移函数、操作式预测滚动及已实现的预测评估，故不满足纳入条件，也不是纯机制仿真器。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42608552/)；模型：qoder-cn/dfmodel。

### [biv-me: Open-source software for generating time-varying biventricular meshes from cine cardiovascular magnetic resonance imaging with multi-cohort validation.](https://pubmed.ncbi.nlm.nih.gov/42579973/)

- 标识：`p-a71c28b9c87bf3c9339f`；发表：2026-08-06；发现：2026-11-04
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

提出开源端到端流程 biv-me，从 cine CMR DICOM 影像自动生成随时间变化的双心室网格，并在五个公开数据集的 1313 例影像上开展外部验证，报告心室指标一致性与较高重复性。

限制：仅有摘要证据；所提供摘要未报告学习式状态转移、操作预测或 rollout，也未说明候选动作如何改变传播状态，无法核验全文实验与代码细节。

判断：该工作为心脏影像网格生成与验证工具，涉及解剖状态及时序几何，但并非学习式世界模型，缺乏预测 rollout 与动作条件证据，故判为相关。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42579973/)；模型：qoder-cn/dfmodel。

### [When AI Performance Is Not Enough: Statistical Guardrails for Clinical Development](https://arxiv.org/abs/2611.28497)

- 标识：`p-b5e9b56d1881277b17fb`；发表：2026-11-21；发现：2026-11-29
- 主题：Longitudinal EHR and Clinical Trajectories、Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文为方法学评论，讨论AI/ML在临床开发中的统计可信度，覆盖试验数据异常检测、实时监测与适应性设计、生物标志物富集及虚拟/数字孪生；强调预测性能不等于决策有效性，需明确使用情境、估计目标、校准与敏感性分析。

限制：所提供全文为评论性文章，数字孪生仅作概念性讨论，所提供文本未报告具体模型实现、前瞻性验证或临床获益证据，无法核验代码与实证性能。

判断：文章涉及数字孪生、患者轨迹模拟与反事实推断等与世界模型相关的医学议题，但本身是统计方法学评论，未提出并实现可评估的动力学模型，属相关文献而非建议纳入。

证据层级：full_text；[来源](https://arxiv.org/html/2611.28497v1)；模型：qoder-cn/dfmodel。

### [Co-transduction-aware digital twinning of dual-AAV prime editing for genetically stratified CNS therapy](https://europepmc.org/article/PPR/PPR1369492)

- 标识：`p-b8216b578a28c71addd5`；发表：2026-11-17；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics、Treatment Planning and Clinical Decision Support
- 状态：待核验

提出 DUAL-AAV PRIME-DT：一个证据约束的双 AAV prime editing 数字孪生，将同一细胞的 AAV-A/AAV-B 共转导作为显式细胞级状态，并沿共递送、编辑器重建、编辑与救治链条传播。在 10,000 名 LRRK2 相关帕金森病虚拟患者合成队列中评估治疗覆盖率，并以压力测试、敏感性分析和信息价值分析定位关键瓶颈。

限制：证据仅来自摘要：无法核验模型结构、参数来源、代码与完整实验设置；结果为合成输出，作者明确不暗示临床疗效，所提供摘要未报告真实同细胞测量或临床验证，合成先验的替换条件仍待匹配测量。

判断：摘要显示其具备医学任务、显式细胞级状态、沿治疗链条的机制性传播、虚拟患者队列层面的操作性预测，以及已实施的压力测试与敏感性分析；但纳入需要全文证据，所提供摘要不足以核验方法、实验与评估细节，故暂缓纳入而非排除。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1369492)；模型：qoder-cn/dfmodel。

### [Physician digital health literacy and generative AI for public health communication: a five-country comparative case study with a MedVid-informed digital twin model for Shanghai.](https://europepmc.org/article/MED/42967410)

- 标识：`p-b8bf089de352430e5422`；发表：2026-10-30；发现：2026-11-04
- 主题：待分类
- 状态：相关综述／资源

该文比较中国、韩国、新加坡、美国与英国医生数字健康素养及生成式AI在公共健康传播中的采用，并据新加坡MedVid项目为上海提出“可信医生数字孪生”传播模型。研究属比较案例与概念性提议，并非生物医学世界模型。

限制：所提供摘要未报告系统状态定义、可学习或混合转移动态、操作性预测rollout，也未报告已实现的模型评估；数字孪生仅为可测试的概念提议，代码与实验无法核验。

判断：摘要涉及医生健康传播、生成式AI内容生产与数字孪生治理，与生物医学世界模型主题相邻；但仅是比较案例研究加概念模型，缺少可学习状态转移、预测rollout与已实现评估，故不满足suggest_include，按相关文献处理。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42967410)；模型：qoder-cn/dfmodel。

### [Tissue-to-bytes: A digital twin for single-cell omics data integration across BRAIN Initiative Cell Atlas Network.](https://europepmc.org/article/MED/43020053)

- 标识：`p-bebc1cffbe75b672ea0e`；发表：2026-11-12；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

NIMP是BICAN联盟级网页平台，统一管理人脑组织登记、解剖注释、组织分配、测序流程、质控与归档，维护组织到字节的全链路溯源，并报告3年运行规模。

限制：仅有摘要；所提供摘要未报告可学习的状态转移、操作式预测/推演或模型评估，无法核验预测性数字孪生；不能据此断言全文无相关方法或代码。

判断：摘要所述为样本与元数据管理/溯源平台，核心是登记、分配、质控和归档；未见世界模型所需的转移建模、预测性推演或候选动作改变状态的证据，仅凭摘要暂缓。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43020053)；模型：qoder-cn/dfmodel。

### [Digital Twins to Mimic the Control Arm of a Neonatal Randomized Controlled Trial: A "Proof-of-Principle" Feasibility and Comparability Study.](https://pubmed.ncbi.nlm.nih.gov/42988320/)

- 标识：`p-c6abfaeaf9fa76b7caf4`；发表：2026-11-05；发现：2026-11-08
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该研究利用加拿大新生儿网络数据库，为一项已完成安慰剂对照试验的255名对照婴儿各匹配1至2名数字孪生对照，并用标准化差、逐元素平均绝对差和Gower距离评估可行性与可比性。其工作属于在人群层面做横断面匹配与结局相似性比较，未涉及状态转移建模或时间推演。

限制：仅有摘要：所提供摘要未报告学习型或混合型状态转移、候选干预对状态的传播影响，也未见轨迹预测式评估；所报告评估限于静态匹配可比性，代码与完整实验细节无法核验（并非断言全文缺失）。

判断：摘要显示其为基于数据库横断匹配的数字孪生对照构建，具备明确的医学任务、患者/人群状态表示与已实施的相似性评估，但缺少学习或混合转移模型以及随时间推演的操作性评估，静态匹配按标准不足以suggest_include；因其与生物医学数字孪生建模范式相邻，故列为相关。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42988320/)；模型：qoder-cn/dfmodel。

### [A digital twin of freely moving mouse V1 learns a general visual code bridging classical physiology and active vision](https://europepmc.org/article/PPR/PPR1368645)

- 标识：`p-c7c153cce96c2fd1473f`；发表：2026-11-16；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

该工作训练自由活动小鼠V1的多模态数字孪生，用视网膜中心视频及运动、瞳孔、眼动、头动信号预测神经元放电；冻结模型后在硅内受控探查，跨刺激类别与新个体泛化，并复现方位、空间频率、对比度调谐及行为相关的增益与敏感性差异。

限制：仅提供摘要，无法核验代码、数据规模、多步预测或闭环rollout误差；“钳制各变量”属输入扰动探查，非候选干预动作。摘要未报告人类或临床数据，属临床前视觉生理学。

判断：摘要显示存在学习型多模态模型：以视频加行为变量为输入、V1放电为状态目标，并有独立数据集的表征几何匹配评估，属临床前生理学动态建模。但仅有摘要级证据，缺少全文的方法、代码与多步预测或闭环评估细节，按规则暂缓而非纳入，需全文核实后再定。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1368645)；模型：qoder-cn/dfmodel。

Full-text access failed (ValueError); abstract retained.

### [Implementation Science Driven Identification of Barriers to AI Diagnostic Decision Support: A Stakeholder-Informed Concept Mapping Study](https://arxiv.org/abs/2611.02554)

- 标识：`p-cdc8043e2de8b38f5ab3`；发表：2026-11-02；发现：2026-11-04
- 主题：Treatment Planning and Clinical Decision Support
- 状态：机器建议排除，待抽查

该摘要报告一项实施科学概念映射研究，汇集利益相关者关于AI诊断决策支持落地障碍的96条陈述并归纳为11类；数字孪生仅作为未来应用背景提及，未提出或评估世界模型。

限制：仅提供摘要，无法核验全文方法、代码或实验。所提供摘要未报告世界模型、系统状态转移、运行动态预测或候选动作传播评估。

判断：研究主题是AI诊断决策支持的实施障碍与利益相关者概念映射，而非可学习或混合动力学的世界模型；摘要中的数字孪生只是未来背景，未展示系统状态、转移、rollout或实现评估。

证据层级：abstract；[来源](https://arxiv.org/abs/2611.02554)；模型：qoder-cn/dfmodel。

Full-text access failed (HTTPError); abstract retained.

### [MADJEPA: Enhanced Multi-Stage Joint-Embedding Predictive Architecture for Medical Anomaly Detection](https://arxiv.org/abs/2611.25194)

- 标识：`p-d0228b7e3a911e8f1391`；发表：2026-11-18；发现：2026-11-22
- 主题：Medical Imaging and Radiology
- 状态：相关综述／资源

MADJEPA将I-JEPA世界模型用于无监督医学影像异常检测，通过I-JEPA预训练、教师-学生蒸馏和伪异常分类三阶段校准正常解剖表示，并在BMAD六个数据集上以图像/像素AUROC评估。

限制：所提供全文未报告操作性预测/rollout或时间轨迹推演；评估集中于静态图像异常检测与定位。

判断：具备医学影像任务、正常解剖状态表示、I-JEPA潜在空间预测和六数据集AUROC评估；但输出为静态异常分数/热图，缺少操作性forecasting/rollout及候选动作改变传播状态的证据，故建议related。

证据层级：full_text；[来源](https://arxiv.org/html/2611.25194v2)；模型：qoder-cn/dfmodel。

### [Advances in microfluidic platforms for phenotypic microbial analysis and digital-twin-oriented modeling: A comprehensive and critical review.](https://europepmc.org/article/MED/43034037)

- 标识：`p-d1a6ed51a6239e60fea1`；发表：2026-11-14；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：相关综述／资源

综述微流控平台用于微生物生长、抑制和应激等表型测量，比较芯片架构、检测方法与三项性能指标，并展望与集成传感、AI和机制建模耦合的数字孪生，以支持预测性微生物生物技术。

限制：仅提供摘要；所提供摘要未报告具体世界模型、学习或混合转移动力学及操作级预测rollout；虽报告平台性能指标，但未报告模型实现评估；数字孪生属展望。

判断：该文为微流控表型分析与数字孪生建模综述，涉及细胞状态、机制建模和毒性筛选，但缺少可操作预测/rollout与模型实现评估，且摘要级综述不能suggest_include，故列为相关。

证据层级：abstract；[来源](https://europepmc.org/article/MED/43034037)；模型：qoder-cn/dfmodel。

### [Intelligent immunotherapy: AI-driven optimization of CAR-T therapy in hematologic malignancies.](https://pubmed.ncbi.nlm.nih.gov/42904142/)

- 标识：`p-d3566a29f4f70f84cac4`；发表：2026-10-12；发现：2026-11-22
- 主题：Treatment Planning and Clinical Decision Support、Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

该综述梳理人工智能在CAR-T细胞治疗全流程中的应用，按证据成熟度分为三层：基于常规临床与实验室数据的可部署风险分层模型、深度学习PET分割与数字病理等尚缺多中心外部验证的技术，以及数字孪生、大语言模型与闭环自适应治疗等原型框架，并横向比较不同血液肿瘤的数据特征与建模范式。

限制：仅有摘要，缺少方法、实验与代码细节；所提供摘要未报告作者自行实现的动力学模型或前瞻性验证，所述工具均为对已发表工作的归纳；数字孪生与闭环治疗被明确描述为原型阶段、尚未在CAR-T中验证。

判断：该文属血液肿瘤临床决策支持方向的AI综述，与医学世界模型主题相关；但摘要显示其为文献归纳性综述，未提出可学习或混合的转移模型，也无法核验自主实现的操作性预测与滚动推演评估，按规则仅摘要证据的综述不可suggest_include。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42904142/)；模型：qoder-cn/dfmodel。

### [A Real-Data Digital Twin Foundation for Battery-Electric Rail Vehicle Li-Ion Packs: Capacity-Fade and Equivalent-Circuit Identification on the NASA PCoE Dataset](https://europepmc.org/article/PPR/PPR1374029)

- 标识：`p-e9da0285411599173d03`；发表：2026-11-20；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

该研究基于NASA PCoE电池数据，识别锂离子电池数字孪生的容量衰减模型与一阶Thévenin等效电路模型，并拟合实测数据，还提出振动耦合老化律；属于轨道交通储能工程，不涉及生物医学任务或医学状态。

限制：仅提供摘要，无法核验全文方法、代码与实验；所提供摘要未报告任何生物医学任务、生理或临床状态，也未报告医学场景中的 rollout 评估。

判断：研究对象为电池电动轨道车辆的锂离子电池组数字孪生，摘要内容集中于容量衰减、等效电路辨识与振动老化，不属于生物医学世界模型范围；未满足医学任务这一首要纳入条件。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1374029)；模型：qoder-cn/dfmodel。

### [Robotic ultrasound scanning platform with autonomous control, multimodal human-machine interface and real-time image analysis.](https://pubmed.ncbi.nlm.nih.gov/42533186/)

- 标识：`p-eb5970f417f8f125cf25`；发表：2026-07-30；发现：2026-11-15
- 主题：Medical Imaging and Radiology、Surgical Simulation and Embodied Healthcare
- 状态：相关综述／资源

提出用于自主超声扫描的机器人平台：AI 分割超声目标，结合几何运动算法使探头对准目标，支持手动与自主模式、LLM 语音指令、3D 数字孪生与 AR 界面，并在合成体模上完成肝肿瘤定位，成功率 84%，平均耗时 5.75 秒。

限制：所提供摘要未报告学习式或混合式状态转移动力学与显式预测/推演评估；无代码或数据链接；仅在合成体模验证，无法核验临床有效性；状态推进主要依赖几何控制算法。

判断：具备医学任务（超声扫描与肝肿瘤定位）、机器人/影像状态与真实执行评测，但摘要显示状态推进由几何运动算法驱动而非学习或混合转移，且缺少前瞻预测式 rollout 的世界模型证据，故不满足 suggest_include，按具身医疗/术中导航相关工作处理。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42533186/)；模型：qoder-cn/dfmodel。

### [Artificial Intelligence in Cleft and Craniofacial Care.](https://europepmc.org/article/MED/42951803)

- 标识：`p-edc619ca8269ca7f45c1`；发表：2026-10-28；发现：2026-11-04
- 主题：Medical Imaging and Radiology、Treatment Planning and Clinical Decision Support、Surgical Simulation and Embodied Healthcare
- 状态：相关综述／资源

该文为综述，介绍人工智能在唇腭裂与颅面护理中的应用，涉及三维影像、机器学习、自动化流程、手术器械自动设计及数字孪生概念，目标是提升评估客观性、治疗规划与结局评价。

限制：仅提供摘要，未报告具体模型、代码或定量实验；所提供摘要未报告学习式状态转移、操作式预测与已实现评估，数字孪生仅为概念性提及，无法核验。

判断：所提供文本为综述摘要，涉及颅面解剖影像、治疗规划与数字孪生概念；但未给出状态转移、操作式预测或已实现评估的证据，故按相关综述处理，不建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42951803)；模型：qoder-cn/dfmodel。

### [Prediction of Plasma Concentration-Time Profiles in Mice from Chemical Structure Using a Kinetically Constrained Hybrid Neural ODE.](https://europepmc.org/article/MED/42969730)

- 标识：`p-079ddee0912cb0cecfb8`；发表：2026-11-01；发现：2026-11-04
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

提出KCH-NODE，将可学习二室典型轨迹与神经常微分方程建模的化合物特异连续时间偏差结合，从化学结构预测小鼠静脉及口服血药浓度-时间曲线，并报告交叉验证与时间外推评估。

限制：所提供证据仅为摘要，无法核验全文方法、代码或完整实验细节；评估限于小鼠药代动力学，口服在时间外推集上仍有限，摘要未报告干预或反事实规划证据。

判断：摘要显示其面向临床前药代动力学，具生理状态、机制约束的混合连续时间动力学、轨迹生成及RMSE评估；但纳入需全文证据，当前仅摘要无法核验，故暂缓。

证据层级：abstract；[来源](https://europepmc.org/article/MED/42969730)；模型：qoder-cn/dfmodel。

### [A System Dynamics Model for Zero-emission Heavy Vehicle Transition in Australia](https://arxiv.org/abs/2610.41042)

- 标识：`p-235fc0824fcffae6053e`；发表：2026-10-29；发现：2026-11-04
- 主题：待分类
- 状态：机器建议排除，待抽查

该研究构建澳大利亚刚性货车与铰接货车车队的系统动力学模型，模拟零排放卡车渗透路径，比较柴油税、道路使用费、碳价、购置补贴与运营成本支持等政策工具，并用2031—2032年成本平价与2050年柴油占比等结果评估组合政策的加速效果。

限制：仅有摘要，无法核验模型方程、校准数据、情景假设与实验细节；且全部内容属交通与能源政策领域，不涉及任何生物医学任务、状态或数据。所提供摘要未报告生物医学应用，也无法核验代码或完整方法。

判断：供给文本描述的是澳大利亚零排放重型货车车队转型的系统动力学政策模型，主题为交通运输、能源与气候政策，缺少医学任务、生物医学状态（解剖、细胞、分子、生理、患者、医学影像等）与临床相关评估，属于生物医学范围之外，故建议排除而非列入或暂缓。

证据层级：abstract；[来源](https://arxiv.org/abs/2610.41042)；模型：qoder-cn/dfmodel。

Full-text access failed (HTTPError); abstract retained.

### [ChronoClone links temporal clonal behavior to lineage output and mutation responses](https://europepmc.org/article/PPR/PPR1378121)

- 标识：`p-25994c881511b7b058b2`；发表：2026-11-25；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

ChronoClone是一种无监督方法，按时间分辨的细胞状态组成将单细胞克隆分组为metaclone；在模拟数据和成年小鼠造血谱系追踪数据中评估，揭示克隆成熟速度差异及Dnmt3a/Npm1c突变相关响应。

限制：仅依据摘要，无法核验全文方法细节或代码；摘要未报告学习/混合状态转移模型、操作式预测/rollout及临床效用。

判断：该工作属细胞动力学相关的生物医学计算方法，并有模拟基准与小鼠数据评估；但所提供摘要仅显示时间分辨克隆聚类和突变响应分析，未提供学习/混合转移或操作式预测证据，暂不能建议纳入。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1378121)；模型：qoder-cn/dfmodel。

### [From Static Records to Virtual Digital Patients: An Artificial Intelligence-Driven Framework for Medical Data Assetization and Governance.](https://pubmed.ncbi.nlm.nih.gov/43016988/)

- 标识：`p-2e033da668c4dde484e3`；发表：2026-11-10；发现：2026-11-15
- 主题：Longitudinal EHR and Clinical Trajectories
- 状态：相关综述／资源

提出虚拟数字患者的概念性社会技术框架，整合纵向患者表征、AI建模与仿真、治理控制及临床/外部使用，并以肿瘤试验设计场景说明受限输出；强调需疾病特异实现与实证评估。

限制：仅有摘要；无法核验全文的方法、代码与实验；摘要自述无新算法、无部署或临床验证系统，仅有示意性场景和分阶段验证议程。

判断：摘要描述的是虚拟数字患者的概念性社会技术治理框架，基于叙述性文献综合，明确不报告新算法、部署系统或临床验证；无学习/混合状态转移、运营预测或已实施评估证据，故作为相关综述/框架处理，不建议纳入。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/43016988/)；模型：qoder-cn/dfmodel。

### [A conservative latent neural ODE for stiff collisional-radiative plasma kinetics](https://arxiv.org/abs/2611.27027)

- 标识：`p-6124a7d15273e4e539ba`；发表：2026-11-20；发现：2026-11-29
- 主题：待分类
- 状态：机器建议排除，待抽查

提出两阶段代理模型：灰盒自编码器将锂等离子体94能级布居压缩至10维潜空间，潜神经ODE在密度折叠对数时钟上学习连续时间演化，并用单纯形投影精确保证质量守恒；在1480条留出轨迹及部分未见条件下评估完整轨迹 rollout 精度与推理速度。

限制：全文属等离子体物理与聚变边缘模拟，非生物医学任务；所提供文本未报告医学应用、生理/细胞/分子医学状态、候选治疗动作或临床收益。其潜动力学与守恒建模方法或具跨领域参考性，但超出本综述纳入范围。

判断：文章研究锂碰撞辐射等离子体动力学的连续时间神经ODE代理，缺少医学任务、生物医学系统状态及医学评估，故按范围排除；方法学可作相关参考。

证据层级：full_text；[来源](https://arxiv.org/html/2611.27027v1)；模型：qoder-cn/dfmodel。

### [Machine Learning of Temperature-Dependent Chemical Kinetics Using Parallel Droplet Microreactors.](https://pubmed.ncbi.nlm.nih.gov/42635630/)

- 标识：`p-874487e10ed1c42509af`；发表：2026-08-24；发现：2026-11-15
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

该文提出液滴微流控与机器学习统一框架，获取温度梯度下大规模时间分辨反应数据，并用Neural ODE学习非线性温度依赖动力学，展示酶动力学预测。

限制：仅提供摘要；未明确医学或临床任务，所提供摘要未报告多步rollout、候选干预或代码与完整实验细节；无法核验全文方法与外部验证。

判断：摘要显示已实现的分子/酶动力学Neural ODE预测，属于计算生物学相关动态建模；但所提供摘要未报告明确医学任务与操作级rollout，且无全文或代码核验，按规则暂缓而非排除。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42635630/)；模型：qoder-cn/dfmodel。

### [Developmental timing of gene expression predicts dosage dominance, which tracks neuronal–glial fate in the developing human brain](https://europepmc.org/article/PPR/PPR1376783)

- 标识：`p-ae6f5af4057f6884146d`；发表：2026-11-24；发现：2026-11-29
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

该工作用发育中人脑的细胞状态动力学模型，比较基因敲除与过表达的命运响应，发现早期表达基因对敲除更敏感，且这种剂量优势与神经元—胶质命运走向相关；14,044个基因的命运响应归为21个谱系上的31个模块，疾病风险基因分布于不同发育时序程序。

限制：仅有摘要：所提供摘要未报告模型训练数据、动力学是否学习得到、代码与量化评估方案，无法核验时间推演与实验实现；因此不能据摘要认定全流程评估已完成，也不据此推断任何临床获益。

判断：主题属细胞与分子层面的生物医学动力学，摘要呈现以细胞为状态、以基因表达时序为动力学的扰动响应预测，具备潜在价值，故不排除。但纳入需全文证据支撑全部判据：所提供摘要未报告可核验的时序推演与已实现的量化评估，代码与数据亦无法核验，按缺证据从缓处理。

证据层级：abstract；[来源](https://europepmc.org/article/PPR/PPR1376783)；模型：qoder-cn/dfmodel。

### [PROFET predicts continuous gene expression dynamics from scRNA-seq data to elucidate heterogeneity of cancer treatment responses.](https://pubmed.ncbi.nlm.nih.gov/42664975/)

- 标识：`p-c26c0ac9f18e57fa6c4a`；发表：2026-08-28；发现：2026-11-22
- 主题：Computational Biology and Cellular Dynamics
- 状态：待核验

PROFET 结合粒子梯度流与无模拟力匹配，从稀疏 scRNA-seq 时间序列重建连续非线性细胞轨迹，预测基因表达动态，并在乳腺癌治疗响应数据中识别耐药亚群。

限制：仅提供摘要，未包含全文方法与评估细节；所提供摘要未报告代码链接、干预条件实验或临床验证，无法核验因果性与临床效用。

判断：摘要显示以细胞为状态、从时序 scRNA-seq 推断连续状态转移并报告预测误差，且应用于乳腺癌治疗响应；但纳入需全文证据，当前仅有摘要，故暂缓而非排除。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42664975/)；模型：qoder-cn/dfmodel。

### [Entity-aware pathology workflow informatics: Structured evidence mapping and a reference architecture for governed orchestration.](https://pubmed.ncbi.nlm.nih.gov/42893223/)

- 标识：`p-1d6534420636f64b3762`；发表：2026-09-14；发现：2026-11-04
- 主题：Treatment Planning and Clinical Decision Support
- 状态：相关综述／资源

该文通过结构化证据映射（98条记录，1993–2026）梳理病理工作流中病例、标本、蜡块、切片、扫描与报告的表征与治理证据，并提出参考架构：语义感知、实体感知过程状态、有界编排、行动前指令治理、受治理执行及条件化本地执行。作者强调该架构仅为证据推导的设计目标，尚未部署或验证。

限制：所提供摘要未报告任何已实现的动力学模型、代码或前瞻性实验；架构明确“非已部署或已验证系统”。全文方法、代码与补充材料无法核验，故不能据摘要断言原文缺少实现或代码发布。

判断：该文属摘要级证据映射类综述，聚焦病理工作流的状态表征与编排治理，提出参考架构而非可运行的世界模型；摘要未报告学习或混合转移、操作性预测/推演及系统层面的实现评估，仅给出未来评估建议。按规则综述归为related，摘要级综述不得suggest_include，故不判定为exclude。

证据层级：abstract；[来源](https://pubmed.ncbi.nlm.nih.gov/42893223/)；模型：qoder-cn/dfmodel。
