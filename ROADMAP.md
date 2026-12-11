# 知识路线图（ROADMAP）

主线：**可控密集预测 → 可控生成 → 世界模型 → 研究证据链 → 论文论证与学术表达 → 主动感知闭环 → 空间智能 → 具身策略 → 多主体真实系统 → 人机协作与可部署自主**。
已从 **阶段 B（可控生成 / 扩散系统化）** 起步，完成 A–Q 主线及阶段复盘；下一阶段等待扩展。
每天主菜推进一个 ☐ 条目，讲完打勾并在 `STATE.md` 记录。

---

## 阶段 A · 生成模型统一视角（前置地基） ⭐当前回填

- ☑ **A1 latent variable models 与 ELBO；VAE**：marginal likelihood、approximate posterior、ELBO 完整推导、Gaussian KL、reparameterization、amortized inference 与 posterior collapse　（2026-09-23 ✅）
- ☑ **A2 GAN / Normalizing Flow 的核心思想与对比**：GAN minimax、最优判别器与 JS divergence，implicit density、mode collapse；Flow 的 change of variables、Jacobian determinant、Real NVP affine coupling 与 exact likelihood 代价　（2026-09-24 ✅）
- ☑ **A3 四类生成模型（VAE / GAN / Flow / Diffusion）的统一概率视角**：从 MLE / forward KL 出发，比较 ELBO、adversarial density-ratio、exact likelihood 与 denoising objective，并梳理 inference、sampling、coverage 和架构代价　（2026-09-25 ✅）

## 阶段 B · 可控生成 / 扩散系统化

- ☑ **B1 DDPM**：前向加噪、反向去噪、训练目标、为什么 work　（2026-06-26 ✅）
- ☑ **B2 DDPM → DDIM**：确定性采样、加速、隐空间语义与可逆性　（2026-06-29 ✅）
- ☑ **B3 Score-based / SDE 统一框架**：score matching、forward/reverse SDE、probability-flow ODE　（2026-07-01 ✅）
- ☑ **B4 条件生成与 Guidance**：classifier guidance、classifier-free guidance（CFG）、权衡　（2026-07-02 ✅）
- ☑ **B5 条件注入机制**：cross-attention、ControlNet、T2I-Adapter（贴偏振表征生成）　（2026-07-06 ✅）
- ☑ **B6 Latent Diffusion（LDM / SD）**：为什么进 latent、VAE + diffusion 的协同　（2026-07-07 ✅）
- ☑ **B7 采样加速**：DPM-Solver、consistency models、distillation　（2026-07-09 ✅）
- ☑ **B8 训练实操**：noise schedule、v-prediction、EMA、混合精度与多卡工程　（2026-07-16 ✅）

## 阶段 C · 不确定性建模

- ☑ **C1 aleatoric vs epistemic 不确定性**：数据固有噪声、模型知识不足、heteroscedastic NLL 与全方差分解　（2026-07-22 ✅）
- ☑ **C2 贝叶斯深度学习、MC Dropout、Deep Ensembles**：posterior predictive、随机子网络与多模型分歧　（2026-07-25 ✅）
- ☑ **C3 reliability / confidence estimation**：calibration、Temperature Scaling、risk-coverage 与安全 refinement　（2026-07-26 ✅）
- ☑ **C4 不确定性在密集预测中的落地用法**：loss weighting、selective prediction、active learning 与 safe refinement　（2026-07-27 ✅）

## 阶段 D · 可控密集预测

- ☑ **D1 单目深度估计范式**：metric vs relative、scale / shift ambiguity、训练目标与公平评估协议　（2026-07-30 ✅）
- ☑ **D2 法向量估计、深度↔法向几何约束、多任务联合**：透视 depth-to-normal、内参、边界差分与可靠一致性　（2026-09-07 ✅）
- ☑ **D3 用 diffusion 做密集预测**：conditional denoising、生成先验迁移、Marigold、affine-aligned ensemble、uncertainty 边界与推理成本　（2026-09-08 ✅）
- ☑ reliability-guided / confidence-guided 残差修正思想：risk vs repairability、expected benefit、no-harm gate、bounded residual 与因果消融　（2026-09-09 ✅）

## 阶段 E · 3D 与多视图（含偏振）

- ☑ **E1 多视图几何基础、对极几何**：针孔相机、刚体变换、essential / fundamental matrix、三角测量、尺度与误差　（2026-09-10 ✅）
- ☑ **E2 SfM / COLMAP 管线**：局部特征、匹配、RANSAC、增量注册、PnP、三角化、bundle adjustment 与 gauge freedom　（2026-09-13 ✅）
- ☑ **E3 NeRF / 3D Gaussian Splatting**：radiance field、体渲染、transmittance、anisotropic Gaussian、screen-space splatting、alpha compositing 与几何证据边界　（2026-09-14 ✅）
- ☑ **E4 偏振成像物理 → 偏振-法向-形状（Shape from Polarization）**：Malus 二倍角模型、Stokes、DoLP / AoLP、Fresnel、法向歧义、可积性与多视图消歧　（2026-09-15 ✅）

## 阶段 F · 世界模型

- ☑ **F1 video diffusion 基础**：整段视频的扩散目标、spatial / temporal factorization、temporal attention、运动对齐、多未来采样、级联超分与 world-model 证据边界　（2026-09-16 ✅）
- ☑ **F2 action-conditioned prediction**：state transition、动作注入、motion-based prediction、stochastic futures、action-use diagnostics、MPC 与可干预性证据边界　（2026-09-18 ✅）
- ☑ **F3 latent world models（Dreamer 类）**：RSSM、posterior / prior、world-model ELBO、latent imagination、actor-critic、$\lambda$-return 与 model exploitation　（2026-09-19 ✅）
- ☑ **F4 Sora / Genie 类与可控生成的关系**：spacetime patches、autoregressive latent diffusion、latent action、action controllability、counterfactual、long-horizon state 与 agent planning 证据边界　（2026-09-21 ✅）

## 阶段 G · 研究方法与论文证据

- ☑ **G1 实验设计与证据链**：从 research question、hypothesis 和 estimand 出发，区分 baseline、matched control、ablation、negative control、held-out evaluation 与 causal claim 的边界　（2026-09-27 ✅）
- ☑ **G2 数据划分与统计汇总**：split unit、data leakage、selection bias、paired evaluation、bootstrap、multiple seeds、subgroup 与 worst-case reporting　（2026-09-28 ✅）
- ☑ **G3 指标、决策与可复现记录**：effect size 与 practical significance、error taxonomy、failure analysis、实验记录和 artifact package　（2026-09-29 ✅）
- ☑ **阶段 G 复盘 · 完整研究证据链**：把 estimand、matched control、split unit、paired effect、uncertainty、decision rule 与 provenance graph 串成从 claim 到 artifact 的闭环　（2026-10-08 ✅）

## 阶段 H · 论文论证与学术表达

- ☑ **H1 Claim–Evidence Mapping**：给主张分级，把论文中的 claim 映射到恰好足够的实验、图表、限制与 artifact，避免证据不足或表述越界　（2026-10-09 ✅）
- ☑ **H2 Method 叙事与设计必要性**：从 design gap、约束与可辨识性出发，说明每个模块为何需要，再进入结构、公式与训练目标　（2026-10-13 ✅）
- ☑ **H3 Results / Figures / Tables 的证据组织**：主结果、matched ablation、failure case、qualitative comparison 与 caption 怎样共同形成可扫描的论证　（2026-10-14 ✅）
- ☑ **H4 Review、Rebuttal 与答辩**：把质疑分类为事实、协议、机制、泛化与表达问题，用新增证据、边界收缩或澄清形成可核验回应　（2026-10-16 ✅）
- ☑ **阶段 H 复盘 · 从主张到可核验决定**：把 Claim–Evidence Mapping、Method 必要性、Results 证据组织与 Rebuttal 串成完整论文论证链　（2026-10-19 ✅）

## 阶段 I · 前馈式 3D 几何与重建基础模型

- ☑ **I1 Pointmap 与 feed-forward 3D reconstruction**：从 depth 反投影推导 pointmap，理解 pairwise common frame、scale ambiguity、confidence、Sim(3) 全局对齐、相机恢复与几何证据边界　（2026-10-20 ✅）
- ☑ **I2 坐标、相机与 gauge contract**：camera / world frame、SE(3) / Sim(3)、内参约定、尺度与 registration protocol，防止“对齐后很好看”掩盖真实误差　（2026-10-21 ✅）
- ☑ **I3 3D tracks、遮挡与跨视图一致性**：track supervision、visibility、cycle consistency、动态物体与 correspondence failure　（2026-10-22 ✅）
- ☑ **I4 从几何 backbone 到 Gaussian reconstruction**：pointmap / camera 怎样初始化 3DGS，appearance 与 geometry loss 如何分工，以及 novel-view 指标的边界　（2026-10-23 ✅）
- ☑ **阶段 I 复盘 · 从像素到可核验三维场景**：把 pointmap、camera、tracks、alignment、rendering 与独立 geometry evaluation 串成闭环　（2026-10-26 ✅）

## 阶段 J · Inverse Graphics 与物理可辨识重建

- ☑ **J1 Inverse Graphics 与 differentiable rendering**：从 rendering equation、Lambertian 小模型和链式法则理解 geometry / material / lighting / camera 的联合反演，区分 differentiability 与 identifiability，并建立图像、几何、分解和机制四层证据　（2026-10-27 ✅）
- ☑ **J2 几何表示与正则化**：mesh、SDF、occupancy 与 3D Gaussians 的梯度路径、拓扑能力、初始化依赖和几何偏差　（2026-10-28 ✅）
- ☑ **J3 Intrinsic decomposition 与材质—光照解耦**：albedo、normal、roughness、environment lighting、light baking 与 relighting evidence　（2026-10-29 ✅）
- ☑ **J4 多模态物理线索融合**：RGB、depth、normal、polarization 与 illumination intervention 怎样切断不同不可辨识方向　（2026-10-30 ✅）
- ☑ **阶段 J 复盘 · 从可导拟合到可辨识物理场景**：把 forward model、observation design、parameterization、optimization 与 independent evidence 串成闭环　（2026-10-31 ✅）

## 阶段 K · 动态场景、Scene Flow 与 4D 重建

- ☑ **K1 Optical flow、scene flow 与相机—物体运动分解**：从 pixel correspondence、depth 与 camera pose 推出 world-frame scene flow，理解单目深度—运动多解、camera-induced flow、rigid / non-rigid motion、occlusion 和动态几何证据边界　（2026-11-02 ✅）
- ☑ **K2 Canonical space、deformation field 与动态 gauge**：canonical identity、forward / backward warp、cycle、topology change、local rigidity 与 deformation compensation　（2026-11-03 ✅）
- ☑ **K3 Dynamic NeRF / 4D Gaussian Splatting**：时空表示、per-primitive motion、densification / pruning、visibility、temporal aliasing 与实时渲染　（2026-11-04 ✅）
- ☑ **K4 动态重建的观测与证据合同**：同步多视图、scene flow / tracks / per-time geometry、held-out view-time、motion subgroup 与 matched controls　（2026-11-05 ✅）
- ☑ **阶段 K 复盘 · 从视频变化到可核验四维场景**：把 frame、time、identity、motion、visibility、representation 与 independent 4D evidence 串成闭环　（2026-11-06 ✅）

## 阶段 L · 主动感知、具身几何与闭环采集

- ☑ **L1 Active Perception 与 Next-Best-View**：从 linear-Gaussian posterior、measurement Jacobian 与 log-det information gain 推导下一视角选择，再把 visibility、coverage、路径、安全、模型失配和独立几何端点接入冻结预算的闭环评估　（2026-11-07 ✅）
- ☑ **L2 SLAM、pose uncertainty 与 active mapping**：当相机位置和场景地图同时未知时，怎样联合定位、建图、loop closure 与探索，并避免 pose error 被 neural map 吸收　（2026-11-08 ✅）
- ☑ **L3 Task-aware embodied geometry**：从“把场景看完整”转向为 navigation / manipulation 收集恰好足够的几何，理解 affordance、reachability、contact 与 task-conditioned utility　（2026-11-09 ✅）
- ☑ **L4 主动多模态与物理采集**：联合选择 viewpoint、illumination、analyzer / sensor 与 acquisition budget，用 intervention 切断 geometry / material / lighting 多解　（2026-11-10 ✅）
- ☑ **阶段 L 复盘 · 从被动输入到可核验闭环**：把 belief、action、observation、update、cost、safety 与 independent task evidence 串成主动感知闭环　（2026-11-11 ✅）

## 阶段 M · 开放词汇三维语义、场景图与空间智能

- ☑ **M1 Open-Vocabulary 3D Scene Understanding**：把 image pixel、text query 与 3D point 放进共享 embedding space，理解 multi-view feature lifting、reliability-aware fusion、prompt sensitivity 与 geometry / semantic evidence 边界　（2026-11-12 ✅）
- ☑ **M2 Object-centric Mapping 与 3D Scene Graph**：从逐点标签走向 object identity、属性、关系与层级，理解 instance association、relation uncertainty 和 graph consistency　（2026-11-13 ✅）
- ☑ **M3 Language Grounding 与 Embodied Instruction**：把“红椅子旁边的桌子”落到三维区域、可达动作和任务约束，区分 text similarity、spatial grounding 与真实执行　（2026-11-16 ✅）
- ☑ **M4 Continual / Open-world 3D Memory**：处理新增物体、场景变化、未知类别、长期漂移与遗忘，让地图既能更新又保留 provenance　（2026-11-17 ✅）
- ☑ **阶段 M 复盘 · 从几何地图到可查询空间智能**：把 geometry、semantics、objects、relations、language、memory 与 independent task evidence 串成开放世界三维理解闭环　（2026-11-19 ✅）

## 阶段 N · Robot Learning、VLA 与具身策略

- ☑ **N1 Imitation Learning、Behavior Cloning 与 DAgger**：从 expert demonstration 的 maximum likelihood 推出离散 action cross-entropy 与连续 Gaussian policy MSE，理解 learner-induced covariate shift、$O(T^2\epsilon)$ compounding error、recovery data 与 closed-loop evaluation　（2026-11-20 ✅）
- ☑ **N2 Vision-Language-Action 架构与 Action Tokenization**：image / language / proprioception 怎样进入 Transformer，连续动作如何离散、分块和自回归预测，以及 token likelihood 与 control success 的边界　（2026-11-23 ✅）
- ☑ **N3 Generative Policy 与 Diffusion Policy**：为什么多峰连续动作不能只用单 Gaussian / MSE，怎样用 action chunk、denoising 与 receding-horizon execution 表达多种可行动作　（2026-11-24 ✅）
- ☑ **N4 数据混合、Embodiment Alignment 与安全评估**：跨 robot action space、teleoperation / autonomous data、quality weighting、recovery / intervention、unseen task / scene / embodiment 与 safety endpoint　（2026-11-25 ✅）
- ☑ **阶段 N 复盘 · 从 Demonstration 到可核验具身策略**：把 observation、language、spatial belief、action representation、policy rollout、recovery、embodiment 与 independent task evidence 串成闭环　（2026-11-26 ✅）

## 阶段 O · Reinforcement Learning、规划与长期控制

- ☑ **O1 MDP、Return、Value Function 与 Bellman Equation**：从 state / action / transition / reward contract 出发，完整推出 discounted return、$V^\pi/Q^\pi$、Bellman expectation / optimality equation，并区分 policy evaluation、control 与 reward / state misspecification　（2026-11-27 ✅）
- ☑ **O2 Monte Carlo、Temporal-Difference、Q-learning 与 Exploration**：没有完整 transition model 时，怎样从 rollout sample 学 value，理解 bootstrapping、on-policy / off-policy、$\epsilon$-greedy 与 distribution coverage　（2026-11-28 ✅）
- ☑ **O3 Policy Gradient、Actor-Critic、PPO 与 SAC**：怎样直接优化 stochastic policy，用 baseline / advantage 降方差，并理解 trust region、entropy 与 continuous control　（2026-11-29 ✅）
- ☑ **O4 Model-based / Offline RL、World-model Planning 与 Safety**：学习 transition / reward model、imagined rollout、MPC、offline extrapolation error、constrained decision 与 real-world validation　（2026-11-30 ✅）
- ☑ **阶段 O 复盘 · 从 Reward 到可核验长期控制**：把 MDP、value、exploration、policy optimization、world model、offline data 与 safety evidence 串成长期决策闭环　（2026-12-01 ✅）

## 阶段 P · 层级决策、多智能体与真实系统评估

- ☑ **P1 Hierarchical RL、Options 与时间抽象**：把持续多步的闭环技能写成 initiation set、intra-option policy 与 termination function，从 MDP 推到 SMDP Bellman backup、intra-option learning、Option-Critic，并区分复用、层级次优、option collapse 与真实闭环证据　（2026-12-02 ✅）
- ☑ **P2 Multi-Agent RL 与 Markov Game**：协作 / 竞争、joint policy、non-stationarity、centralized training with decentralized execution 与 multi-agent credit assignment　（2026-12-03 ✅）
- ☑ **P3 Task and Motion Planning、技能图与长程任务执行**：symbolic task、continuous feasibility、behavior tree、replanning、LLM / VLM planner 与 grounded execution　（2026-12-04 ✅）
- ☑ **P4 Sim-to-Real、系统辨识与机器人评估**：domain randomization、calibration、latency、hardware contract、paired real-world trials、recovery 与 safety ledger　（2026-12-05 ✅）
- ☑ **阶段 P 复盘 · 从抽象决策到可核验多主体真实执行**：把 hierarchy、coordination、task-motion interface、sim-to-real 与 independent system evidence 串成闭环　（2026-12-06 ✅）

## 阶段 Q · Human–Robot Interaction、Shared Autonomy 与可部署安全

- ☑ **Q1 Shared Autonomy、意图推断与控制权**：把 human goal 写成 hidden variable，用 Bayesian filtering 从输入更新 belief，在整份 goal distribution 上选择 assistance，并区分 confidence、task efficiency、control authority、agency 与 unknown-goal failure　（2026-12-07 ✅）
- ☑ **Q2 Human–Robot Interaction、互相适应与信任校准**：人怎样从反馈形成 robot capability model，机器人怎样面对 user adaptation；区分 trust、reliance、compliance、transparency、legibility 与恰当校准　（2026-12-08 ✅）
- ☑ **Q3 Robot Safety Engineering、Hazard Analysis 与 Runtime Assurance**：从 hazard / accident / risk、FMEA / fault tree / STPA 到 safety envelope、shield、redundancy、monitor、fallback 与 assurance case　（2026-12-09 ✅）
- ☑ **Q4 Robot Foundation Model 的系统评估与部署治理**：从 benchmark / demo 走向 frozen task contract、long-tail scenario、human override、data provenance、incident response、version admission 与 post-deployment monitoring　（2026-12-10 ✅）
- ☑ **阶段 Q 复盘 · 从人的意图到可核验的人机共同控制**：把 intent belief、interaction、trust calibration、hazard control、runtime assurance 与 lifecycle evidence 串成可部署协作闭环　（2026-12-11 ✅）

---

> 路线图不是死的：可随时插入临时主题、调整顺序，或按实验需求临场改方向。
> 调整时同步更新本文件与 `STATE.md`。
