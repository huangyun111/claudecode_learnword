# 进度状态（STATE）

> 每次生成前先读这里；生成后更新这里。这是保证「每天接得上昨天」的关键。

## 难度基线 / 偏好

- 受众：985 工科研究生。**工程上**用过 diffusion（调包、改并重训 PolarAnything），但**数学推导**要从台阶讲起——**不要假设他熟 ELBO / 高斯后验推导**。
- **讲法档位 = 直觉 + 完整推导（绝不跳步）**：先用大白话 / 比喻把"为什么这么做"讲透，再上数学；从前提到结论**每一步都展开、每个符号都解释**。
- **严禁直接砸浓缩结论**：像"L_simple 是 reweighted ELBO""ε≈score"这类结论，必须拆成可跟随的小台阶，不能一句带过（这正是 2026-06-26 第一版翻车的原因）。
- 每篇带最小可运行代码 + CVPR 连接 + 面试角度；语言：中文讲解，术语 / 代码保留英文。
- 临场反馈记录：
  - 2026-06-26：第一版太密、跳步看不懂 → 改档位 2（直觉 + 完整推导），当篇已重写为「8 台阶」版。

## 当前位置

- 阶段：**Q · Human–Robot Interaction、Shared Autonomy 与可部署安全（已完成）**
- 下一篇主菜：**等待路线图扩展**
- 前沿速览节奏：建议每周二 / 周五各一次（最近：2026-12-09，ISO 10218-1:2025 与 NASA Runtime Assurance 的设计—监测—回退证据链）

## 已讲清单

- 2026-12-11 · **阶段 Q 复盘：从人的意图到可核验的人机共同控制** —— 从“早期 goal belief 偏差怎样经 assistance、human correction、runtime monitor 与 override 扩大成系统风险”的场景出发，先用 task / observation / action / goal / human / ODD / safety / version 冻结合同，再由 human-behavior likelihood 完整推出 Bayesian intent update，区分 command / evidence、posterior sharpness / correctness / unknown goal，并用整份 belief 上的 task / conflict / effort / agency expected cost 约束 predict-then-blend 的过早承诺；随后由 expected loss 推出 context-specific reliance threshold，把 trust calibration、mutual adaptation 与 human cost 接到 FMEA / FTA / STPA、recoverable set、runtime assurance 和有时间预算的 override；最后以 fast control loop 与 slow lifecycle loop、条件成功链、task / agency / human / safety / lifecycle 六张成绩单和 earliest-broken-contract taxonomy 串成可部署人机共同控制闭环

- 2026-12-10 · **Q4 Robot Foundation Model 的系统评估与部署治理** —— 从“benchmark 95% 为何仍不能上线”出发，区分 model、policy、robot system 与 deployment，把准入对象写成 task / observation / action / ODD / human / safety / version 的冻结合同；再用 hazard、coverage hole、incident 与现场变化生成 long-tail scenario matrix，以条件概率链说明模块分数不能按独立假设冒充系统成功，并从 binomial score inequality 完整推出 Wilson interval；随后用 critical subgroup LCB、incumbent regression、override tail latency、harm 与 executed violation 建 version admission hard gate，把 unassisted / recovered / assisted success 及 unsafe proposal / intervention / violation / harm 分账；最后以 data provenance、shadow / canary / bounded rollout、field monitoring、incident response、rollback 与独立 re-admission 约束“模型更强所以应该上线”的主张

- 2026-12-09 · **Q3 Robot Safety Engineering、Hazard Analysis 与 Runtime Assurance** —— 从“组件都正常为何系统仍会伤人”出发，区分 loss / accident、hazard、risk、failure 与 reliability / safety，说明 $R=P\times S$ 和 FMEA 的 $RPN=S\times O\times D$ 只能辅助排序而不能替代灾难性风险判断；再比较 FMEA 的 bottom-up failure effects、FTA 的 top-down cut sets / common-cause assumption 与 STPA 的 control structure / unsafe control action，说明 normal interaction、timing 和反馈失配也能产生 loss；随后由 reaction distance 与 braking distance 推出 $d_{safe}=v\tau+v^2/(2a_{min})+m$，把 safety envelope 接到 Simplex / Runtime Assurance 的 advanced controller、可信 monitor、recoverable set、verified fallback 与 switching；最后用 hierarchy of controls、diverse redundancy、fault injection、unsafe proposal / intervention / executed violation / harm 分账及 Claim–Argument–Evidence assurance case 约束“有安全层就安全”的主张

- 2026-12-08 · **Q2 Human–Robot Interaction、互相适应与信任校准** —— 从“机器人 95% 成功为何仍不等于值得依赖”出发，区分 trust、reliance、compliance 与 self-confidence，并由 robot success / failure、manual loss 和 supervision cost 完整推出 $q_t>(L_F+C_R-L_H)/(L_F-L_S)$ 的 reliance threshold；再用 context-specific calibration error 与 Beta–Bernoulli posterior 说明 capability belief 必须按场景更新，不能用 easy success 掩盖 hard failure；随后用 $P(\xi\mid g)$ / $P(g\mid\xi_{0:t})$ 区分 predictability 与 legibility，把 transparency 接到 mental-model accuracy 而非信息量；最后将 human / robot 双向更新写成 mutual-adaptation dynamic system，以 adaptation contract、timescale separation、bounded update、mode indicator、rollback、human-cost ledger 和 task / safety endpoints 约束“更信任、更协作”的主张

- 2026-12-07 · **Q1 Shared Autonomy、意图推断与控制权** —— 从机械臂把纠正输入继续误读为目标证据的场景出发，区分 direct teleoperation、full autonomy 与 shared autonomy，把 human goal 写成 hidden variable，并由 $P(u_t^H\mid x_t,g)$ 完整推出离散 goal 的 Bayesian belief update；再用 Boltzmann soft-rational model 说明 human-model assumption，比较 predict-then-blend 的过早承诺与 $\arg\min_{u^R}\sum_g b_t(g)Q_g$ 的 distribution-aware assistance，连接 POMDP / QMDP 的计算与 information-gathering 边界；随后区分 posterior entropy、closed-world confidence、unknown goal 与 control authority，把 human input 同时作为 command / evidence，并以 task、effort、conflict、risk、agency、override、intervention 与 harm 分账约束“机器人更懂人”的主张

- 2026-12-06 · **阶段 P 复盘：从抽象决策到可核验多主体真实执行** —— 从多机器人搬运中“各模块通过但接口失败”的场景出发，把 high-level option、decentralized actor、joint action、symbolic state、continuous trajectory 与真实 transition 写进同一系统；再从 $R_t^{(K)}+\gamma^K\max Q$ 的 SMDP target、随队友 policy 漂移的有效 transition、counterfactual advantage、symbolic precondition / effect 与 TAMP continuous constraints，接到 system identification、domain randomization 和 end-to-end latency；随后用 $P(H,C,F,R)=P(H)P(C\mid H)P(F\mid H,C)P(R\mid H,C,F)$ 说明模块高分不等于端到端高成功，并建立快 / 中 / 慢三层反馈回路；最后把 earliest failure、unassisted / recovered success、shield / human intervention、executed violation 与 harm 分账，约束多主体真实系统主张

- 2026-12-05 · **P4 Sim-to-Real、系统辨识与机器人评估** —— 从仿真成功、真机因 observation / dynamics / actuation / timing / task contract 错位而失败的场景出发，把 reality gap 写成真实 transition 与 simulator family 的差异；再由一维质量—摩擦模型完整推出 system identification 的 least-squares normal equation，说明 excitation、identifiability、point estimate、parameter uncertainty 与 model discrepancy 的边界；随后把 domain randomization 写成跨参数分布的期望 return，并用 support coverage、conservatism 与 tail risk 解释随机化不应越宽越好；再以 $\Delta x\approx v\tau$ 连接 sensor / inference / network / queue / actuator latency，建立 coordinate / unit / timing / action / hardware / reset / safety contract；最后用冻结硬件与介入规则的配对真机试验，把 success、recovery、unsafe proposal、shield / human intervention、executed violation 与 harm 分账，约束 sim-to-real 与机器人安全主张

- 2026-12-04 · **P3 Task and Motion Planning、技能图与长程任务执行** —— 从“计划步骤正确但身体做不到”的场景出发，用 precondition / add / delete effects 定义 symbolic action 与 state transition，再把 robot configuration、free configuration space、continuous path、IK / collision / contact constraints 接入 physical feasibility；随后把 TAMP 写成 joint discrete action / continuous parameter / trajectory optimization，比较 task-first、interleaved 与 lazy refinement，并用 input / precondition / outcome / effect / cost 建立包含 failure / timeout / safety-stop 边的 skill graph；再区分 Behavior Tree 的 Sequence / Fallback reactive execution、controller local recovery 与 task-level replanning，以 language score、affordance score 和 cost 说明 LLM / VLM proposal 必须经过封闭 skill API、symbolic / geometric verifier、effect verification 与 safety monitor；最后用 grounding / geometry / skill / execution / long-horizon / generalization / safety 分层证据约束“会做长程任务”的主张，并连接主动偏振采集闭环

- 2026-12-03 · **P2 Multi-Agent RL、Markov Game 与 CTDE** —— 从两台机器人必须同时抬箱子的场景出发，把单智能体 MDP 扩展为包含 agent 集合、joint action、各自 reward 与 joint policy 的 Markov Game，并从 return recursion 推出 multi-agent Bellman equation；再把其他 agents 的 policy 边学边变写成单个 agent 视角下漂移的有效 transition，连接 partial observability、history、communication 与 replay staleness；随后用 centralized critic / decentralized actor 解释 CTDE，以固定队友 action 的 counterfactual baseline 推出 individual advantage 及其零期望性质，再用 VDN / QMIX 的单调 factorization 说明 decentralized argmax 的可执行性和 representation limit；最后以 credit、cross-play、population shift、communication dropout、真实 controller 与 safety ledger 约束“学会协作”的主张，并接到主动偏振多机器人采集

- 2026-12-02 · **P1 Hierarchical RL、Options 与时间抽象** —— 从机器人不应每 20 ms 重做整项任务的场景出发，把持续多步的闭环技能写成 option $o=(\mathcal I_o,\pi_o,\beta_o)$，区分 initiation / intra-option policy / termination 与固定 macro；再从 primitive Bellman equation 推出 option 内累计折扣 reward、$\gamma^K$ 的 SMDP Q-learning target 和 continuation / termination 混合的 intra-option backup，并用 Option-Critic 的 option advantage 解释内部策略与终止学习；最后以 option collapse、termination degeneracy、wrong boundary、hierarchical suboptimality、高低层 non-stationarity 与 matched flat baseline 约束“层级更强”的主张，并把 option contract 接到主动偏振采集的物理端点与安全分账

- 2026-12-01 · **阶段 O 复盘：从 Reward 到可核验长期控制** —— 从 MDP 的 state / observation / action / transition / reward / discount / initial-state contract 与 return recursion 出发，重建 Bellman expectation / optimality、MC / TD / Q-learning target、coverage / exploration 与 Policy Gradient 的 trajectory-distribution 视角；再把 Actor-Critic / PPO / SAC 的 estimator 和 update boundary 接到 world-model rollout error、MPC、offline occupancy shift、pessimism 与 CMDP reward / cost 分账，形成 task contract → data occupancy → value / model → policy / planning → physical execution → independent safety ledger → failure repair 的快慢双回路，并用 specification / state / coverage / estimation / optimization / execution / safety 七类最早断点约束长期控制主张

- 2026-11-30 · **O4 Model-based / Offline RL、World-model Planning 与 Safety** —— 从 learned transition / reward model 的 Gaussian NLL 推出 next-state MSE，再以 finite-horizon planning objective、one-step error recursion $e_{k+1}\le Le_k+\varepsilon$ 与 MPC 说明 imagined rollout、误差累积和反复重规划；区分 latent world model 的 posterior / prior 与 pixel prediction / controllability evidence；随后从固定 behavior dataset 的 occupancy shift 出发，说明 Bellman `max`、OOD action 与 bootstrapping 如何产生 extrapolation error，并比较 policy constraint、uncertainty penalty、pessimistic value 与 conservative Q；最后用 CMDP 把 reward / cost 分账，以 hard constraint、independent monitor、真实 success / intervention / recovery / harm 约束 world-model、offline-RL 与 safety claim

- 2026-11-29 · **O3 Policy Gradient、Actor-Critic、PPO 与 SAC** —— 从 trajectory likelihood 与 expected return 出发，用 log-derivative trick 逐步推出无需环境可导的 REINFORCE estimator，再以 reward-to-go 做时序 credit assignment；证明 state-dependent baseline 的期望梯度为零，并把 $Q^\pi-V^\pi$ 解释为相对当前 policy 的 advantage；随后用 TD error / GAE 接出 Actor-Critic 的 variance–critic-bias trade-off，以 importance ratio 与 clipped surrogate 说明 PPO 如何抑制同批 on-policy data 上的过大更新及其非硬 trust-region 边界，再用 replay、twin soft Q、entropy objective 与 continuous action 说明 SAC 的 off-policy 路线；最后把 environment transition budget、critic estimate、closed-loop success、distribution shift、intervention / recovery / harm 分账，防止 reward curve 冒充真实具身能力

- 2026-11-28 · **O2 Monte Carlo、Temporal-Difference、Q-learning 与 Exploration** —— 从 $V^\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ 出发，区分 Monte Carlo 用完整 observed return、等 episode 结束且不 bootstrapping，与 TD(0) 用 $R_{t+1}+\gamma V(S_{t+1})$ one-step target online 更新的 bias–variance trade-off；再把 TD error 解释为局部 Bellman inconsistency，说明 fixed point 上成立的是条件期望为零而非每次 sample 为零；随后从 $Q^\pi(s,a)$ 进入 control，对比 SARSA 的 on-policy next action 与 Q-learning 的 off-policy greedy `max` target，并用 $\epsilon$-greedy、coverage、maximization bias、deadly triad、OOD extrapolation 与 safety ledger 约束“学到高 value”的证据范围

- 2026-11-27 · **O1 MDP、Return、Value Function 与 Bellman Equation** —— 从 action 改变后续 state distribution 的长期决策问题出发，把 MDP 写成 state / action / transition / reward / discount / initial-state contract，区分完整 state 与 partial observation；再从 $G_t=r_t+\gamma G_{t+1}$ 逐步推出 $V^\pi$、$Q^\pi$ 与 Bellman expectation equation，说明 policy evaluation 的 expectation 与 optimal control 的 `max` 如何改变问题，并用 Value Iteration 展示 delayed reward 从终点向前传播；最后以 reward misspecification、state aliasing、offline OOD action、hard safety constraint 与 world-model real-loop evidence 约束“高 value”主张

- 2026-11-26 · **阶段 N 复盘：从 Demonstration 到可核验具身策略** —— 把真实部署写成 world state → observation → policy action / chunk → embodiment adapter / controller → next state 的闭环，从 Behavior Cloning 在 $d_{\pi^*}$ 上的单步 fit 与 $O(T^2\epsilon)$ compounding error 出发，接入 DAgger learner-state / recovery data；再把 VLA token 的 quantization error 与 frame / unit / rate / latency / bound action contract、Diffusion Policy 的 multimodal chunk 与 receding-horizon execution、跨 embodiment 的 target mixture / semantic alignment / held-out transfer 串成双反馈系统，最后以 data / representation / distribution / command / closed-loop / safety / generalization 七层成绩单和 unsafe proposal / executed harm / intervention / recovery 分账约束具身策略主张

- 2026-11-25 · **N4 数据混合、Embodiment Alignment 与安全评估** —— 从不同 robot trajectory 直接拼接会按 transition 数量隐式定义 mixture objective 出发，写出 $R_{\text{target}}=\sum_e\pi_eR_e$，区分 target weight $\pi_e$、sampling probability $q_e$ 与 importance correction $\pi_e/q_e$，再把 episode / transition / task / embodiment 的 sampling unit、teleoperation / autonomous / intervention / recovery phase 与 quality provenance 接入可审计数据账本；随后用 frame / unit / rate / semantics / dimension / latency / physical bound 建立 action contract，区分 schema / semantic / functional alignment，并以 task / object / scene / embodiment 分轴 split、macro / micro / worst-group、unsafe proposal / executed harm / intervention / recovery / success 分账约束跨 embodiment 与 safety claim

- 2026-11-24 · **N3 Generative Policy 与 Diffusion Policy** —— 从同一 context 下左绕 / 右绕两种有效动作出发，推出固定方差 Gaussian maximum likelihood 等价于 action MSE、其总体最优是 conditional mean，因此多峰分布可能被平均到低密度危险区域；再把未来 $H_p$ 步动作组成 action chunk，完整展开 forward noising、$\bar\alpha_k$ 闭式采样、conditional noise-prediction objective、clean-action estimate 与 reverse denoising / score，说明随机初值怎样进入不同 mode；最后用 prediction / execution horizon、receding-horizon feedback、mode switching、latency、covariate shift、best-of-N oracle 与 closed-loop / safety endpoint 约束 generative policy 主张

- 2026-11-23 · **N2 Vision-Language-Action 架构与 Action Tokenization** —— 从 image / language / optional proprioception / embodiment metadata 的 context contract 出发，说明 vision patch、language token、state projection 与 attention mask 怎样进入 multimodal Transformer；完整推出连续 action 在 per-dimension range 上的 clipping、$K$-bin quantization、bin-center decoding 与 in-range 误差上界 $(h-l)/(2K)$，再把 autoregressive token likelihood、teacher forcing、action ordering、prediction / execution horizon 和 receding-horizon chunk 接到真实控制；以 RT-1、RT-2 与 OpenVLA 区分 VLA 接口，并用 token fit、decoded command、controller、closed-loop task、unseen subgroup 与 safety 六层边界防止 action NLL 冒充具身能力

- 2026-11-20 · **N1 Imitation Learning、Behavior Cloning 与 DAgger** —— 从 trajectory / state / observation / action contract 出发，把 expert demonstration maximum likelihood 展开为离散 action cross-entropy 与固定方差 Gaussian continuous policy 的 MSE；区分 expert-induced $d_{\pi^*}$ 与 learner-induced $d_{\pi_\theta}$，用 union bound 和 horizon 求和推出 Behavior Cloning 的 worst-case $O(T^2\epsilon)$ compounding error，再用 DAgger 在 learner 实际访问 state 上查询 expert recovery action、聚合数据并把量级改善到相应假设下的 $O(T\epsilon)$；最后把 multimodal action、partial observability、causal confusion、action / frame / rate contract、VLA action token 与 open-loop / closed-loop evidence 分账

- 2026-11-19 · **阶段 M 复盘：从几何地图到可查询空间智能** —— 把空间地图写成由 geometry、open-vocabulary feature、persistent object、probabilistic relation 与 versioned evidence ledger 组成的 posterior belief；从 pixel-to-world 与 reliability-weighted feature fusion 出发，接入 observation-to-object global association、带 frame / time / uncertainty 的 scene graph、target / anchor / relation / context joint grounding、goal-region feasibility，以及 survival / birth / detection / miss 下的 existence update，再用 freshness、provenance 与执行后新观测封闭 answer / clarify / active observe / act / reject → memory repair 回路，并以 geometry、semantic、object / graph、language、change / memory 与 embodied task 六层成绩单约束“空间智能”主张

- 2026-11-17 · **M4 Continual / Open-world 3D Memory** —— 从 observation、world state 与 memory belief 的分离出发，为 persistent object node 加入 existence probability、state covariance、version 与 evidence ledger；完整推出带 survival prediction 的 Bernoulli existence Bayes update，说明 missed detection 的证据强度为什么依赖 visibility、$P_D$ 与 $P_F$，再把 unknown object buffer、change likelihood、pose / sensor / feature drift、memory-level update 与 model-level continual learning、active / episodic / consolidated / archive memory 以及 tombstone / provenance 接成长期三维记忆合同，并用 current-state、change、unknown、identity、forgetting / resource 与 task / audit 六层成绩单约束“终身记忆”主张

- 2026-11-16 · **M3 Language Grounding 与 Embodied Instruction** —— 从“红椅子旁边的桌子”拆出 target、anchor、attribute、relation、reference frame、goal region、action 与 constraint，完整推出由 target / anchor unary、relation likelihood 与 context compatibility 组成的 joint grounding posterior，说明 semantic-only 为什么会选错 instance、`near` 为何需要尺度与 uncertainty、left / front 为何依赖 frame；再把 grounded object 经 free-space、visibility、reachability、support 与 safety 转成可执行 goal region，并用 belief update、expected clarification value、reference / spatial / execution / interaction 四层成绩单约束“听懂并行动”的主张

- 2026-11-13 · **M2 Object-centric Mapping 与 3D Scene Graph** —— 从 observation instance 与 persistent object identity 的分离出发，把每帧 mask / point set / feature 接入跨帧 data association；完整推出由 3D IoU、position uncertainty、cosine feature、semantic compatibility 与 temporal prior 组成的 association cost，以及带一对一约束的 global assignment，说明 Hungarian 等全局匹配只能优化给定 cost、不能修复错误 pose / mask / feature；再把 object node、directional / frame-dependent / probabilistic relation、provenance 与 graph consistency 接成可纠错 scene graph，并用 split / merge / duplicate、identity switch、edge calibration、independent geometry 与 task endpoint 约束 object-centric mapping claim

- 2026-11-12 · **M1 Open-Vocabulary 3D Scene Understanding** —— 从 closed-set classifier 的固定类别边界出发，把 image pixel feature、text embedding 与 3D point feature 放进共享空间；完整推出 pixel-to-world backprojection、同一三维点的 reliability-weighted least-squares fusion、recursive update 与 cosine / softmax text query，说明语言开放性不等于 unknown rejection、prompt robustness 或几何正确，并用 pose / visibility / occlusion、feature bleeding、seen / unseen / tail、query stability、independent 3D endpoint 与 matched RGB / polarization controls 约束开放词汇三维主张

- 2026-11-11 · **阶段 L 复盘：从被动输入到可核验闭环** —— 把主动感知统一为 $b_t(\theta)\rightarrow a_t\rightarrow y_t\rightarrow b_{t+1}(\theta)$ 的 sequential decision loop，从 linear-Gaussian observation 完整推出 measurement Jacobian、Fisher information、posterior precision update 与 log-det information gain，再用 task-conditioned VOI 区分“减少 uncertainty”与“改变正确决定”；把 reachability、visibility、calibration、budget、cost、risk 和 hard safety constraint 接入 action utility，并以 predicted-vs-realized gain、independent geometry / task / physical endpoint、failure / subgroup 与 planner recalibration 封闭最后一条反馈边

- 2026-11-10 · **L4 主动多模态与物理采集** —— 把 viewpoint、illumination、analyzer angle、sensor 与 exposure 统一写成 acquisition action，从 local linearization 推出 measurement Jacobian、Fisher information、posterior precision update 与 log-det information gain，说明主动视角、photometric stereo、Stokes projection、RGB-D / NIR / tactile 等模态怎样通过互补 measurement equation 切断 geometry–material–lighting 多解；再把 visibility、validity、calibration、synchronization、time / energy / safety budget 与 predicted-vs-realized gain 接入闭环，并要求 complete-surface geometry、material、lighting 与 acquisition cost 四类独立端点

- 2026-11-09 · **L3 Task-aware embodied geometry** —— 从 geometry belief 与 task loss 出发，推出 posterior expected task loss、Bayes risk 和 task-conditioned value of information，说明“知道更多”与“足以改变决策”并不等价；再用 configuration space、uncertainty margin、affordance、reachability、friction cone、contact geometry 和 task-weighted error 把 navigation / manipulation 的局部需求接入闭环采集，同时要求 complete-surface geometry、task-region geometry、decision calibration、真实执行与 safety / worst-group 四类独立证据，防止任务成功和几何正确互相冒充

- 2026-11-08 · **L2 SLAM、pose uncertainty 与 active mapping** —— 从 pose 与 map 共同解释 measurement residual 出发，写出 $p(\mathbf X,\mathbf M\mid\mathbf Z,\mathbf U)$ 的 factorization 与 MAP objective，经 linearization、normal equation、information matrix 和 Schur complement 说明 pose–map cross-covariance 怎样削弱表面信息；再把 gauge、loop closure、false closure、neural-map compensation 与 frontier / relocalization / closure utility 接入 active mapping，并用冻结路径 / 帧数 / capacity 下的 trajectory、loop、geometry、efficiency 与 predicted-vs-realized gain 约束闭环建图主张

- 2026-11-07 · **L1 Active Perception 与 Next-Best-View** —— 从“最不确定处不等于最值得拍”出发，用 linear-Gaussian measurement model 完整推出 posterior precision update 与 log-det information gain，说明互补视角怎样切断旧观测的 null direction；再把 visibility、coverage、motion cost、risk 与 model mismatch 接入 action utility，并用冻结帧数 / 路径 / 失败预算下的 random、uniform、frontier、uncertainty 和 oracle controls，以及 predicted-vs-realized gain、surface accuracy / completeness、worst-group 和 held-out scenes 约束 active reconstruction claim

- 2026-11-06 · **阶段 K 复盘：从视频变化到可核验四维场景** —— 从世界点轨迹、针孔投影导数与时变 rendering equation 出发，把 frame / gauge、time / synchronization、identity、visibility、motion / geometry、representation 与 evidence 七份合同串成完整 4D reconstruction 装配线；推导 2D flow 的 depth–motion 多解、同步误差、temporal aliasing 与 canonical reparameterization gauge，并用 held-out view-time、long-range tracks、EPE3D、per-time accuracy / completeness、frozen global alignment、worst-group 与 matched controls 约束 physical 4D recovery claim

- 2026-11-05 · **K4 动态重建的观测与证据合同** —— 从时变场景与成像方程拆开 image reconstruction、novel-view、temporal prediction 与 physical 4D recovery，推导同步误差随运动速度和 time offset 放大；把 scene flow、long-range tracks、visibility / reappearance、per-time geometry 与 frozen global alignment 接成独立 motion / geometry evidence，再用 held-out view-time 网格、micro / macro / worst-group、困难运动 subgroup、matched / shuffled controls 防止静态背景均值和漂亮渲染替代真实四维恢复

- 2026-11-04 · **K3 Dynamic NeRF / 4D Gaussian Splatting** —— 从 time-conditioned spacetime field 与 canonical backward warp 完整推出动态 volume rendering，再从 per-Gaussian deformation、三维 covariance、投影 Jacobian 和 front-to-back compositing 推出 4DGS；说明 densification / pruning 会改变 support、capacity 与 primitive identity，区分遮挡、离开视野、出现 / 消失和数据缺失，并用采样频率的 aliasing 推导证明训练帧完全一致也不能唯一确定帧间运动，最终把 image、temporal、motion、geometry 与 FPS 拆成独立证据合同

- 2026-11-03 · **K2 Canonical space、deformation field 与动态 gauge** —— 用 forward / backward warp 建立跨时间 identity 与共享 template，完整推出任意可逆 canonical 重参数化如何被 radiance field 和 warp 吸收、使 observation-space rendering 不变；说明 cycle consistency 不能消除 gauge，再从 deformation Jacobian 推出 local rigidity 条件 $\mathbf J^\top\mathbf J=\mathbf I$，区分稳定优化的 prior 与真实物理证据，并把 topology change、deformation compensation、visibility、frozen alignment 和独立 4D endpoint 接成动态重建合同

- 2026-11-02 · **K1 Optical flow、scene flow 与相机—物体运动分解** —— 从 pixel + depth + camera pose 完整推出 world-frame scene flow，区分 camera-induced optical flow 与真实物体运动；用“近处慢移 / 远处快移”说明单目深度—运动多解，再把 rigid / piecewise rigid / non-rigid motion、canonical / 4D / per-primitive representation、occlusion、brightness constancy 与独立 motion / geometry endpoint 接成动态重建合同

- 2026-10-31 · **阶段 J 复盘：从可导拟合到可辨识物理场景** —— 把 forward model、observation design、parameterization、optimization 与 independent evidence 组织成五份相互校验的合同；用 measurement Jacobian、null-space intersection、information conditioning 与 representation chain rule 区分 differentiable、identifiable 和 recoverable，并以 held-out view / illumination、固定 support geometry 与 matched mechanism controls 防止 image fit 冒充物理恢复

- 2026-10-30 · **J4 多模态物理线索融合** —— 把 RGB、depth、normal、polarization 与 illumination intervention 统一写成带采集条件、噪声和有效域的 measurement model，用 stacked Jacobian、null-space intersection 与 information matrix 解释何时新模态真正增加可辨识性；区分 depth–normal consistency 与独立证据，推导 DoFP Stokes / DoLP / AoLP 和 calibrated photometric stereo，并以 reliability-aware fusion、missing / conflict handling、matched controls 与独立 geometry endpoint 约束“融合有效”的主张

- 2026-10-29 · **J3 Intrinsic decomposition 与材质—光照解耦** —— 从 rendering equation 与 $I=R\odot S$ 完整推出 albedo–shading scale ambiguity，再沿 Lambertian gradient、microfacet roughness 与 environment lighting 的频率补偿解释 parameter compensation 和 light baking；把同光照 novel view、intrinsic GT、held-out illumination、cross-combination 与物理端点组织成分层 relighting evidence，并为 RGB-only / RGB+polarization 冻结 matched protocol

- 2026-10-28 · **J2 几何表示与正则化** —— 把 mesh、SDF、occupancy 与 3D Gaussians 放进同一 representation contract，逐步推导 mesh Laplacian、SDF Eikonal 与 ray–surface implicit gradient，区分 zero set、distance field、decision boundary 与 radiance primitives；说明 topology、initialization、visibility 和 regularization 如何共同决定优化偏差，并以 fixed-support independent geometry evidence 约束“正则化改善几何”的主张

- 2026-10-27 · **J1 Inverse Graphics 与 differentiable rendering** —— 从 rendering equation 和 Lambertian 小模型拆开 geometry / material / lighting / camera / visibility，完整推导 photometric objective 的链式梯度，区分“能反传”与“参数可辨识”；用 Jacobian null direction 理解多视图、多光照和 polarization 怎样增加约束，并建立 image fitting、geometry、decomposition、mechanism 四层 evidence ladder

- 2026-10-26 · **阶段 I 复盘：从像素到可核验三维场景** —— 把 pixel ray、pointmap、camera、tracks / visibility、gauge alignment、Gaussian rendering 与独立 surface evaluation 串成带验收点的装配线；完整区分 reprojection consistency、novel-view appearance 与 geometry accuracy / completeness，强调固定 frame、support、alignment、budget 和 matched control 后才能把漂亮渲染升级为三维主张

- 2026-10-23 · **I4 从几何 backbone 到 Gaussian reconstruction** —— 从 pointmap / camera 的 frame contract 初始化 Gaussian center，用局部 footprint 与 normal 理解 covariance，再完整推导 $\mathbf\Sigma^{2D}\approx\mathbf J\mathbf R\mathbf\Sigma^w\mathbf R^\top\mathbf J^\top$ 和 front-to-back alpha compositing；把 geometry、appearance、camera 与 regularization loss 分工，并明确 novel-view PSNR 不能替代独立 surface geometry evidence

- 2026-10-22 · **I3 3D tracks、遮挡与跨视图一致性** —— 把 track 定义为同一物理点的跨视图身份，用 reprojection 与 world-frame 3D 会合连接 correspondence、depth 和 camera；显式区分 visibility、confidence 与 coverage，说明 cycle consistency 的必要非充分性，并把 static / dynamic scene、重复纹理、视角相关外观和独立 track / geometry evaluation 分层

- 2026-10-21 · **I2 坐标、相机与 gauge contract** —— 从 W2C / C2W 与 camera center 完整推导相机外参，区分 $z$-depth 与 ray distance、SE(3) 与 Sim(3)，说明纯视觉的 frame / scale gauge freedom，并用冻结的 registration protocol 防止 alignment 掩盖 metric、pose 与几何误差

- 2026-10-20 · **I1 Pointmap 与 feed-forward 3D reconstruction** —— pointmap 是逐像素三维坐标场；从 depth 反投影推导其 camera-frame 约束，再用 pairwise common frame、scale ambiguity、confidence loss、Sim(3) 全局对齐和相机重投影说明它统一了多种几何任务，但没有自动保证 metric scale、可见性与真实几何

- 2026-06-26 · **B1 DDPM** —— 前向闭式加噪、`L_simple` 是 reweighted ELBO、预测噪声≈预测 score、最小训练/采样代码
- 2026-06-29 · **B2 DDIM** —— 非马尔可夫前向保持相同边缘、用 `ε_θ` 预测 x̂₀ 再合成、`η` 旋钮（0=确定性 / 1=DDPM）、子序列跳步加速、确定性→可逆与 ODE
- 2026-07-01 · **B3 Score-based / SDE 统一框架** —— score 是 `∇ log p_t(x)`，预测噪声等价于学习 denoising score；DDPM 是反向 SDE 的离散随机采样，DDIM/ODE 是确定性 probability-flow 采样
- 2026-07-02 · **B4 条件生成与 Guidance** —— 条件生成等价于把 `∇ log p_t(x)` 改成 `∇ log p_t(x|y)`；classifier guidance 用外部分类器梯度，CFG 用条件预测与无条件预测的差估计条件方向
- 2026-07-06 · **B5 条件注入机制** —— 条件不是贴标签，而是进入 U-Net 的特征流；类别条件可加到时间嵌入，文本常走 cross-attention，空间/物理条件更适合 ControlNet 或 T2I-Adapter 的多尺度注入
- 2026-07-07 · **B6 Latent Diffusion（LDM / Stable Diffusion）** —— 先用 VAE 把图像压到 latent，再在 `z_t` 上做扩散，显著降低高分辨率生成成本；但普通图像 latent 可能丢掉 dense physical modality 需要的像素级/物理级细节
- 2026-07-09 · **B7 采样加速** —— 采样慢的根源是 U-Net 前向次数太多；DPM-Solver 把反向过程当 ODE 用高阶求解器少走弯路，Consistency Models 学不同噪声水平到同一干净结果的一致映射，Distillation 让少步 student 模仿多步 teacher；少步数会放大误差，dense physical task 还要检查物理一致性
- 2026-07-16 · **B8 训练实操** —— noise schedule 安排不同 SNR 的学习难度，`v-prediction` 在数据与噪声方向间建立可逆参数化，EMA 平滑评估权重；mixed precision、gradient accumulation 与 DDP 必须保持 prediction type、有效 batch、更新步和断点状态契约一致
- 2026-07-22 · **C1 Aleatoric vs Epistemic** —— aleatoric 来自给定模型后的数据散布，epistemic 来自有限数据下参数 posterior 的分歧；heteroscedastic Gaussian NLL 可学习输入相关噪声，全方差公式把总预测方差拆为模型内方差与模型间均值分歧
- 2026-07-25 · **C2 Bayesian Deep Learning** —— posterior predictive 对参数可能性积分；MC Dropout 用随机子网络近似采样，Deep Ensembles 用独立训练形成模型分歧，多次预测的模型间方差近似 epistemic uncertainty，并可与模型内 aleatoric variance 合成总方差
- 2026-07-26 · **C3 Reliability / Confidence Estimation** —— uncertainty 只是风险信号，reliability 要用独立数据验证信号与真实错误的对应；分类可用 reliability diagram、ECE 与 Temperature Scaling 校准，密集回归可用 risk-coverage 同时检查排序能力，并把“哪里错”与“哪里值得安全修”分开
- 2026-07-27 · **C4 Dense Prediction Uncertainty** —— heteroscedastic NLL 用误差加权项与 log-variance penalty 联合学习像素级 aleatoric uncertainty，ensemble 分歧近似 epistemic uncertainty；落地时要把 loss weighting、selective prediction、active learning 与 expected-benefit refinement 分开验证，高风险不等于 refiner 一定能改对
- 2026-07-30 · **D1 单目深度估计基本范式** —— 针孔投影只观察 $X/Z$ 与 $Y/Z$，因此单幅图像天然存在整体 scale ambiguity；metric depth 要直接负责真实单位，relative depth 则允许 scale 或 inverse-depth 空间的 scale-and-shift 对齐；训练 loss、测试 alignment、相机内参与有效 mask 必须遵守同一输出契约
- 2026-09-07 · **D2 法向估计与深度—法向几何约束** —— surface normal 来自反投影曲面的两条切向量叉乘；透视 depth-to-normal 显式依赖相机内参、像素位置与 depth gradient，全局乘法尺度不改变法向，但 additive shift、边界差分和错误内参会破坏几何；多任务 consistency 必须与独立监督、有效 mask 和 no-harm 分层评估配套
- 2026-09-08 · **D3 Diffusion 用于密集预测** —— conditional diffusion 把直接点估计改写为对 $p(d\mid I)$ 的逐步去噪建模，可复用预训练生成器的对象与布局先验；latent diffusion 降低空间计算成本，多次采样前要先处理 affine alignment，sample disagreement 只有经过 held-out error 校准后才能成为 reliability signal；总成本约随 ensemble size 与 denoising steps 的乘积增长
- 2026-09-09 · **D4 Reliability-guided residual refinement** —— 高 uncertainty 只表示 base 可能错，不等于 candidate residual 值得采用；用 $b_i=e_{0,i}-e_{c,i}$ 定义真实收益并学习 expected-benefit gate，以 bounded residual、no-harm penalty 和输出空间几何控制修改，再用 shuffled/oracle/matched-capacity controls、harm rate 与 worst-group results 建立因果证据
- 2026-09-10 · **E1 多视图几何基础** —— 单像素只确定一条相机射线，双视图通过共面关系得到 $\mathbf x_2^\top\mathbf E\mathbf x_1=0$ 与像素域 $\tilde{\mathbf x}_2^\top\mathbf F\tilde{\mathbf x}_1=0$；极线约束缩小匹配搜索，DLT/SVD 三角化恢复三维点，尺度、重投影、正深度和射线夹角决定结果是否可信
- 2026-09-13 · **E2 SfM / COLMAP 管线** —— 局部特征与候选匹配建立 view graph，RANSAC 用极线几何隔离 outlier，可靠初始对产生首批相机与三维点，PnP 注册新相机、三角化扩展 tracks，bundle adjustment 再用稀疏重投影目标联合优化相机与结构；纯视觉重建仍有 similarity gauge freedom
- 2026-09-14 · **E3 NeRF / 3D Gaussian Splatting** —— NeRF 用位置与方向到 density / radiance 的连续函数沿射线体渲染，3DGS 用可优化的 anisotropic Gaussians 投影并 splat 到屏幕；两者共享 front-to-back alpha compositing，但 novel-view 图像质量不能单独证明 metric geometry 或偏振物理正确
- 2026-09-15 · **E4 偏振成像物理与 Shape from Polarization** —— analyzer 的二倍角强度由 $S_0,S_1,S_2$ 线性描述，DoLP 与 AoLP 分别提供反射几何的幅度和模 $\pi$ 方位线索；Fresnel 把观察角映射到偏振度，但 $\pi$、$\pi/2$、zenith 多解、未知材质和 mixed reflection 使单视图法向不唯一，需用可积性、stereo 与 multi-view consistency 消歧
- 2026-09-16 · **F1 Video Diffusion** —— 把整段 $C\times T\times H\times W$ 视频作为联合随机变量加噪与去噪，spatial module 恢复帧内外观，temporal convolution / attention 学跨帧对应、身份与运动；多次采样可表达多未来，但外观连贯、动力学合理与可干预的世界模型能力必须分层验证
- 2026-09-18 · **F2 Action-conditioned Prediction** —— 用 $p(\text{future}\mid\text{past},\text{actions})$ 区分不同控制选择的后果，transition model 逐步 rollout，stochastic latent 表达不可控多未来，MPC 通过候选动作—预测—代价—执行一步形成闭环；action shuffle、同状态多动作与真实闭环验证用于排除模型忽略动作或只学相关性
- 2026-09-19 · **F3 Latent World Models（Dreamer 类）** —— RSSM 用 deterministic recurrent state 保存历史、stochastic latent 表达多种可能；posterior 从真实 observation 校正状态，prior 在无未来观测时 rollout，KL 把二者接起来；actor / critic 再用 imagined rewards、continuation 与 $\lambda$-return 学行为，但最终仍需真实闭环排除 model exploitation
- 2026-09-21 · **F4 Sora / Genie 类世界生成与可控生成** —— Sora 类模型用 latent spacetime patches 学开放域视觉轨迹，Genie 类模型用 autoregressive latent diffusion 把逐帧生成接到 action，latent action 可从无标注视频发现控制维度；但画质、长时状态、action controllability、counterfactual correctness、planning utility 与 real-world validity 必须逐层验证
- 2026-09-23 · **A1 Latent Variable Models / ELBO / VAE** —— latent variable model 通过对 $\mathbf z$ 边缘化定义数据 likelihood，VAE 用 $q_\phi(\mathbf z\mid\mathbf x)$ 近似难算 posterior；Jensen inequality 将目标化为 expected reconstruction log-likelihood 减 posterior-to-prior KL，reparameterization 再让随机连续 latent 支持低方差 pathwise gradient
- 2026-09-24 · **A2 GAN / Normalizing Flow** —— GAN 用 discriminator 提供 density-ratio signal，最优判别器下 objective 化为 $-\log4+2\,\mathrm{JSD}$，但实际训练仍受动态博弈与 mode collapse 影响；Flow 用可逆变换和 Jacobian determinant 精确追踪 probability mass，Real NVP 以 triangular coupling 换取 exact likelihood 与 inverse
- 2026-09-25 · **A3 VAE / GAN / Flow / Diffusion 统一概率视角** —— 四类模型都希望 $p_\theta$ 接近 $p_{\mathrm{data}}$：VAE 用 approximate posterior 与 ELBO，GAN 用 adversarial density-ratio signal，Flow 用 bijection 与 Jacobian 获得 exact likelihood，Diffusion 则把 path-space variational bound 化成多步 denoising；它们分别把困难放进 inference gap、动态博弈、可逆架构与迭代采样
- 2026-09-27 · **G1 实验设计与证据链** —— 从 population、intervention、control、outcome 与 protocol 定义 research question 和 estimand；baseline 提供参照，matched control 隔离变量，ablation 分解系统，negative control 搜索伪解释，held-out evaluation 阻断选择泄漏，最终把 descriptive、comparative、mechanistic 与 causal claim 分层
- 2026-09-28 · **G2 数据划分与统计汇总** —— split unit 决定结论覆盖的新图像、新物体或新传感器总体；leakage 也包括跨组样本、全量 preprocessing 与 test-driven selection；在匹配的 evaluation unit 上用 paired difference、正确层级 bootstrap、multiple seeds、预定义 subgroup 与 harm/worst-case 报告，避免总均值遮蔽失败
- 2026-09-29 · **G3 指标、决策与可复现记录** —— metric 只定义测量，paired effect 表示相对变化，practical threshold、harm 与成本决定是否值得行动；error taxonomy 把失败图变成可检验假设，run identity 与 artifact package 再把主张绑定到代码、数据、配置、选择规则、evaluator 和输出
- 2026-10-08 · **阶段 G 复盘：完整研究证据链** —— 用 $Q=(P,T,C,O,\Pi)$ 定义 estimand，以 matched design 隔离 nuisance、selection 与 measurement bias，在 claim 对应的 split unit 上计算 paired effect、uncertainty 与 harm，再用 practical threshold 作决策，并以 provenance graph 把 paper claim 追溯到代码、数据、配置、evaluator 和 artifact
- 2026-10-09 · **H1 Claim–Evidence Mapping** —— 把经验性 claim 正规化为 $(P,T,K,O,\Pi,S)$，区分构成性、比较性、机制性与泛化性主张，再用 population、protocol、outcome 与 scope 匹配检查把每句论文表述绑定到恰好足够的 table、figure、limitation 和 artifact；证据不足时只能补实验、降措辞或缩边界
- 2026-10-13 · **H2 Method 叙事与设计必要性** —— 把 Method 写成 design gap、task constraint、mechanism、observable prediction 与 matched evidence 的推导链；用 double-angle representation 和 inverse-variance fusion 展开约束到公式的完整推导，并以 replace / break / stratify 等 counterfactual 检查设计理由而非只列模块
- 2026-10-14 · **H3 Results / Figures / Tables 的证据组织** —— 把 main table、matched ablation、mechanism / subgroup figure、qualitative comparison 与 failure case 分配给不同 claim；用 scene-level paired effect、uncertainty、harm rate、固定显示与六槽 caption 把协议、现象和边界封装成可扫描证据
- 2026-10-16 · **H4 Review、Rebuttal 与答辩** —— 把 concern 正规化为 claim、evidence gap、decision impact、resolution 与 policy boundary，区分事实、协议、机制、泛化和表达问题；按决策相关性选择澄清、纠错、最小 matched check、scope 收缩或承认限制，让 paper、evidence 与 claim 重新一致
- 2026-10-19 · **阶段 H 复盘：从主张到可核验决定** —— 把 claim 的 $P,T,K,O,\Pi,S$ 契约、constraint–mechanism–prediction 设计链、paired effect / uncertainty / harm decision rule、Results evidence routing、argument graph 与 rebuttal 修复串成一条可审计的论文论证闭环

## 复习队列（间隔复习：1天 / 3天 / 7天 后各回顾一次要点）

- **阶段 Q 复盘：从人的意图到可核验的人机共同控制**：能画出 human goal / input → intent belief → reversible assistance → interaction / mutual adaptation → runtime assurance → execution / recovery → lifecycle evidence 的快慢双回路；能推出 Bayesian goal update 与 context-specific reliance threshold，区分 command / evidence、confidence / correctness、trust / reliance、proposal / execution；能用 goal-set / observation / inference / interaction / adaptation / proposal / monitor / fallback / override / governance 最早断点定位失败，并用 task / agency / human cost / unsafe proposal / intervention / violation / harm / re-admission 分账检查共同控制主张 → 复习于 2026-12-12 / 12-14 / 12-18

- **Q4 Robot Foundation Model 的系统评估与部署治理**：能区分 model / policy / robot system / deployment，写出 task / observation / action / ODD / human / safety / version 冻结合同；能用 hazard、coverage、incident 与 change log 生成 scenario matrix，从 score inequality 推出 Wilson LCB，并用 critical subgroup、incumbent regression、override p95、harm / executed violation 建 admission gate；能说明 data provenance、shadow / canary、field monitoring、rollback 与独立 re-admission 怎样形成 lifecycle governance → 复习于 2026-12-11 / 12-13 / 12-17

- **Q3 Robot Safety Engineering、Hazard Analysis 与 Runtime Assurance**：能区分 loss / hazard / risk / failure 与 reliability / safety，说明 FMEA、FTA、STPA 分别从 component failure、top event 和 control interaction 找什么；能推出 $d_{safe}=v\tau+v^2/(2a_{min})+m$，画出 advanced controller → monitor / switch → verified fallback 的 RTA 架构，并用 common-cause redundancy、fault injection、unsafe proposal / intervention / executed violation / harm 与 assurance case 检查安全主张 → 复习于 2026-12-10 / 12-12 / 12-16

- **Q2 Human–Robot Interaction、互相适应与信任校准**：能区分 trust / reliance / compliance / self-confidence，由 expected loss 推出 reliance threshold，并用 context-specific capability、calibration error 与 Beta–Bernoulli update 检查 overtrust / undertrust；能从 $P(\xi\mid g)$ 与 $P(g\mid\xi_{0:t})$ 区分 predictability / legibility，说明 transparency 为什么要落到 mental-model accuracy；能画出 human / robot 双向 adaptation loop，并用 policy chasing、silent adaptation、human over-accommodation、bounded update、rollback 与 human-cost / safety ledger 检查 mutual-adaptation claim → 复习于 2026-12-09 / 12-11 / 12-15

- **Q1 Shared Autonomy、意图推断与控制权**：能把 human goal 写成 hidden variable，推出 $b_{t+1}(g)\propto P(u_t^H\mid x_t,g)b_t(g)$，解释 Boltzmann human likelihood、predict-then-blend 与 belief-aware expected-cost assistance 的差异，以及 QMDP 的“一步后 hidden state 近似可知”边界；能区分 posterior entropy / correctness、known / unknown goal、command / evidence、task efficiency / agency，并用 override / conflict / intervention / harm 检查共同控制主张 → 复习于 2026-12-08 / 12-10 / 12-14

- **阶段 P 复盘：从抽象决策到可核验多主体真实执行**：能画出 task contract → option / termination → joint coordination → symbolic / continuous feasibility → real execution → effect verification → recovery / replan → outcome / safety audit，手推 SMDP target、multi-agent effective transition、counterfactual advantage 与条件成功链；能用 earliest broken interface 定位 specification / hierarchy / coordination / grounding / transfer / verification / recovery / evidence failure，并把 unassisted、recovered、intervened、violated 与 harmed 分账 → 复习于 2026-12-07 / 12-09 / 12-13

- **P4 Sim-to-Real、系统辨识与机器人评估**：能从 observation / dynamics / actuation / timing / task contract 拆解 reality gap，推出线性 system identification 的 least-squares normal equation 并说明 excitation / identifiability；能用 support coverage / conservatism 检查 domain randomization，用 $\Delta x\approx v\tau$ 核算闭环延迟，并画出 identification / calibration → randomization → admission → paired real trials → failure update；能把 task success、recovery、unsafe proposal、shield / human intervention、executed violation 与 harm 分账 → 复习于 2026-12-06 / 12-08 / 12-12

- **P3 Task and Motion Planning、技能图与长程任务执行**：能写出 symbolic action 的 precondition / add / delete effects 和 state transition，区分 task applicability 与 IK / collision / grasp / trajectory feasibility；能画出 task search → motion refinement → skill execution → effect verification → local recovery / global replan，解释 skill contract、Behavior Tree 的 Sequence / Fallback 与 LLM language score × affordance grounding 的边界，并用 grounding / geometry / control / verification / recovery / safety failure taxonomy 检查长程执行主张 → 复习于 2026-12-05 / 12-07 / 12-11

- **P2 Multi-Agent RL、Markov Game 与 CTDE**：能定义 agent / state / local observation / joint action / individual reward / joint policy 并推出 multi-agent Bellman equation，说明 $\widetilde P_i$ 为什么随其他 policy 更新而 non-stationary；能画出 centralized critic / mixer 与 decentralized actor 的 information boundary，手算固定 $\mathbf a_{-i}$ 的 counterfactual baseline / advantage，解释 QMIX 单调性与 representation limit，并用 cross-play / population / role swap / communication dropout / real-loop / safety ledger 检查协作主张 → 复习于 2026-12-04 / 12-06 / 12-10

- **P1 Hierarchical RL、Options 与时间抽象**：能写出 $o=(\mathcal I_o,\pi_o,\beta_o)$ 并解释 call-and-return，推出 $R_t^{(K)}$ 与 $R_t^{(K)}+\gamma^K\max_{o'}Q(s_{t+K},o')$ 的 SMDP target，说明 intra-option continuation / termination backup 与 Option-Critic 的 termination advantage，并用 duration / occupancy / collapse / interrupt / supervision / frozen-option transfer / matched flat baseline 检查层级决策主张 → 复习于 2026-12-03 / 12-05 / 12-09

- **阶段 O 复盘：从 Reward 到可核验长期控制**：能画出 task contract / state-observation / occupancy / value-model / policy-planning / physical execution / safety ledger / repair 的双反馈闭环，从 return recursion 串起 Bellman、MC / TD / Q-learning 与 Policy Gradient，区分 on-policy / off-policy / offline、critic / imagined / realized evidence，并用 specification / state / coverage / estimation / optimization / execution / safety 最早断点与 proposal / intervention / harm / recovery 分账检查长期控制主张 → 复习于 2026-12-02 / 12-04 / 12-08

- **O4 Model-based / Offline RL、World-model Planning 与 Safety**：能从 dynamics likelihood 推出 next-state MSE，解释 rollout error 怎样随 horizon 累积、MPC 为什么只执行第一步，区分 one-step fit / uncertainty calibration / planning / real closed loop；说明 fixed dataset 下 Bellman `max` 如何放大 OOD extrapolation error，并用 behavior constraint、pessimism、CMDP、hard shield 与 violation ledger 检查 world-model / offline-RL / safety 主张 → 复习于 2026-12-01 / 12-03 / 12-07

- **O3 Policy Gradient、Actor-Critic、PPO 与 SAC**：能从 trajectory probability 推出 $\mathbb E[\nabla\log\pi\,G]$，证明 state baseline 不改期望梯度，区分 return / $Q$ / $V$ / advantage 与 actor / critic，解释 GAE bias–variance、PPO ratio / clipping 的保守作用和非硬 KL 保证，并用 on-policy transition budget、off-policy replay、entropy / safety、critic bias 与 closed-loop endpoint 检查策略优化主张 → 复习于 2026-11-30 / 12-02 / 12-06

- **O2 Monte Carlo、Temporal-Difference、Q-learning 与 Exploration**：能从 $V^\pi(s)=\mathbb E[G_t\mid S_t=s]$ 写出 MC 与 TD(0) update，解释 bootstrapping / TD error / bias–variance trade-off，区分 SARSA on-policy 与 Q-learning off-policy target，并说明 $\epsilon$-greedy 为什么不自动保证 state-action coverage、OOD `max` 与安全探索为何需要额外证据 → 复习于 2026-11-29 / 12-01 / 12-05

- **O1 MDP、Return、Value Function 与 Bellman Equation**：能写出 MDP 的 state / action / transition / reward / discount contract，区分 state / observation 与 Markov / partial observability，从 $G_t=r_t+\gamma G_{t+1}$ 推出 $V^\pi/Q^\pi$ 的 Bellman expectation equation，并说明 optimality equation 的 `max`、Value Iteration、reward misspecification 与 offline OOD action 风险 → 复习于 2026-11-28 / 11-30 / 12-04

- **阶段 N 复盘：从 Demonstration 到可核验具身策略**：能画出 task / data / context / action / policy / adapter / rollout / evidence / repair 的双反馈闭环，区分 $d_{\pi^*}$ / $d_{\pi_\theta}$、token / physical command、mode coverage / feasible action、schema / semantic / functional alignment，并用 open-loop fit、closed-loop success、unsafe proposal、executed harm、intervention、recovery、latency 与 worst-group 检查一条具身策略主张 → 复习于 2026-11-27 / 11-29 / 12-03

- **N4 数据混合、Embodiment Alignment 与安全评估**：能写出 target mixture risk，区分 $\pi_e$ / $q_e$ / exposure 与 transition / episode / task / embodiment sampling，说明 action normalization 为什么不等于 semantic / functional alignment，并用 task / object / scene / embodiment split、macro / micro / worst-group 以及 unsafe proposal / executed harm / intervention / recovery / success 检查跨机器人与安全主张 → 复习于 2026-11-26 / 11-28 / 12-02

- **N3 Generative Policy 与 Diffusion Policy**：能推出 fixed-variance Gaussian NLL 为什么等价于 action MSE、双峰 action 的 conditional mean 为何可能不可执行，写出 action-chunk forward diffusion 与 conditional noise-prediction loss，区分 $H_o$ / $H_p$ / $H_e$、distribution fit / best-of-N / closed-loop success，并用 latency、mode consistency、covariate shift 与 safety endpoint 检查 generative policy claim → 复习于 2026-11-25 / 11-27 / 12-01

- **N2 Vision-Language-Action 架构与 Action Tokenization**：能画出 vision / language / proprioception → multimodal tokens → Transformer → action tokens / chunk → controller → new observation，推出 scalar action 的 $K$-bin encode / bin-center decode 与 $(h-l)/(2K)$ 误差界，区分 prediction / execution horizon、teacher-forced token fit 与 closed-loop control success，并用 frame / unit / rate / latency / safety contract 检查 VLA 主张 → 复习于 2026-11-24 / 11-26 / 11-30

- **N1 Imitation Learning、Behavior Cloning 与 DAgger**：能从 expert demonstration likelihood 推出离散 action cross-entropy 与连续 Gaussian policy MSE，区分 $d_{\pi^*}$ / $d_{\pi_\theta}$，用 union bound 与 horizon 求和解释 $O(T^2\epsilon)$ compounding error，并说明 DAgger 为什么要在 learner-visited state 上补 recovery label；评价时分开 open-loop action fit 与 closed-loop success / intervention / recovery / safety → 复习于 2026-11-21 / 11-23 / 11-27

- **阶段 M 复盘：从几何地图到可查询空间智能**：能画出 observation → geometry → 3D feature → persistent object / relation → language grounding → current memory → action → new observation 的闭环，区分 feature / object / relation / belief，解释 existence、freshness、provenance 与 feasibility 为什么必须进入当前查询，并用 geometry / semantics / identity / relation / memory / task 六层独立证据检查“空间智能”主张 → 复习于 2026-11-20 / 11-22 / 11-26

- **M4 Continual / Open-world 3D Memory**：能区分 observation / world state / memory belief，推出 detection 与 missed detection 下的 Bernoulli existence update，解释 visibility-aware negative evidence、unknown buffer、change / drift 分型、map update 与 model continual learning 的边界，并用 version、provenance、tombstone 与分层 memory 检查长期地图 → 复习于 2026-11-18 / 11-20 / 11-24

- **M3 Language Grounding 与 Embodied Instruction**：能把 target / anchor / relation / frame / region / action / constraint 分开，写出 $p(j,k\mid u,\mathcal M)\propto\phi_t(j)\phi_a(k)\phi_r(j,k;F)\phi_c(j,k)$，解释 `near` 的尺度与 uncertainty、object 到可达 goal region、belief update 与 clarification value，并用 reference / spatial / planning / execution / safety 分层检查 embodied claim → 复习于 2026-11-17 / 11-19 / 11-23

- **M2 Object-centric Mapping 与 3D Scene Graph**：能区分 observation instance 与 persistent object identity，写出由 geometry / position / feature / semantics / time 组成的 association cost 与带一对一约束的 global assignment；能解释 node / edge 为什么要保留 frame、uncertainty 与 provenance，并用 split / merge / duplicate、identity switch、relation calibration、independent geometry / task endpoints 检查一条 object-centric mapping claim → 复习于 2026-11-14 / 11-16 / 11-20

- **M1 Open-Vocabulary 3D Scene Understanding**：能从 pixel / text shared embedding 写出 cosine query，从 $\mathbf X_w=\mathbf R_{cw}(z\mathbf K^{-1}\tilde{\mathbf p})+\mathbf t_{cw}$ 把二维 feature 放回三维，再由 weighted least squares 推出 $\mathbf f_j=\sum_i w_{ij}\mathbf z_{ij}/\sum_i w_{ij}$；能解释 open vocabulary 为什么不等于 unknown rejection，并用 pose / visibility、prompt stability、seen / unseen / tail 与独立 geometry / task endpoints 检查一条 semantic-3D claim → 复习于 2026-11-13 / 11-15 / 11-19

- **阶段 L 复盘：从被动输入到可核验闭环**：能从 belief / action / observation / update 写出主动感知循环，推出 precision update 与 information gain，区分 global information 与 task-conditioned VOI，把 cost / risk / safety / budget 接入 policy，并用 predicted-vs-realized gain、independent endpoint、failure / subgroup 与 feedback calibration 检查一条 closed-loop claim → 复习于 2026-11-12 / 11-14 / 11-18

- **L4 主动多模态与物理采集**：能从 $\mathbf y_a=f(\boldsymbol\theta;a)+\boldsymbol\varepsilon_a$ 推出 $\mathbf\Lambda_{t+1}=\mathbf\Lambda_t+\mathbf J_a^\top\mathbf R_a^{-1}\mathbf J_a$，解释 viewpoint / light / analyzer / sensor 怎样提供互补 measurement direction，并用 calibration、validity、budget 与 predicted-vs-realized independent endpoint 防止 planner score 冒充真实物理收益 → 复习于 2026-11-11 / 11-13 / 11-17

- **L3 Task-aware embodied geometry**：能从 geometry belief 写出 posterior expected task loss、Bayes risk 与 task-conditioned VOI，解释 configuration space、affordance、reachability 和 friction cone 怎样把几何接到 navigation / manipulation，并用 complete-surface / task-region geometry、decision calibration、execution 与 safety endpoints 防止 task success 冒充 geometry correctness → 复习于 2026-11-10 / 11-12 / 11-16

- **L2 SLAM、pose uncertainty 与 active mapping**：能写出 joint posterior 与 factor-graph MAP objective，从 $\mathbf H$ 的 pose–map block 和 Schur complement 解释为何 pose uncertainty 会吃掉一部分 map information，说明 gauge、true / false loop closure 和 neural-map compensation，并用 trajectory / loop / geometry / efficiency 与 realized gain 检查 active SLAM → 复习于 2026-11-09 / 11-11 / 11-15

- **L1 Active Perception 与 Next-Best-View**：能从 linear-Gaussian measurement model 推出 posterior precision update 与 log-det information gain，解释互补视角为何比重复高分辨率观测更能缩小 uncertainty volume，并用 visibility / coverage / motion / risk / model mismatch 与 predicted-vs-realized gain、独立 geometry endpoint 检查一个 NBV policy → 复习于 2026-11-08 / 11-10 / 11-14

- **阶段 K 复盘：从视频变化到可核验四维场景**：能从 $\mathbf u\sim\mathbf K[\mathbf R\mid\mathbf t]\mathbf X(t)$ 解释像素为何压缩 geometry / motion / camera / visibility，依次检查 frame、time、identity、visibility、representation、3D endpoint 与 held-out evidence 七份合同，并说明 high PSNR / FPS 为什么不能替代 physical 4D recovery → 复习于 2026-11-07 / 11-09 / 11-13

- **K4 动态重建的观测与证据合同**：能解释同步误差为何近似为 $\|\mathbf v\||\Delta t|$，区分 held-out view / time / view-time / future time，用 EPE3D、long-range tracks、per-time geometry、frozen global alignment 与 worst-group 阻止静态背景和逐帧对齐掩盖动态失败 → 复习于 2026-11-06 / 11-08 / 11-12

- **K3 Dynamic NeRF / 4D Gaussian Splatting**：能从 dynamic ray、backward warp、density / radiance 写出离散 volume rendering，解释 per-Gaussian deformation 如何经 covariance projection 和 alpha compositing 形成像素，说明 densification / pruning 为何改变 support / identity、稀疏时间采样为何产生 aliasing，并为 image / motion / geometry / FPS 分开设计 endpoint → 复习于 2026-11-05 / 11-07 / 11-11

- **K2 Canonical space、deformation field 与动态 gauge**：能写出 forward / backward warp 与任意可逆 canonical reparameterization，解释 cycle consistency 为什么不能消除 gauge，从 $\mathbf J^\top\mathbf J=\mathbf I$ 推出 local rigidity，并区分 deformation prior、topology change、module compensation 与独立 4D evidence → 复习于 2026-11-04 / 11-06 / 11-10

- **K1 Optical flow、scene flow 与相机—物体运动分解**：能从 pixel + depth + C2W pose 写出两个时刻的 world point 与 scene flow，解释静态背景为何 optical flow 非零但 world motion 为零、同一 2D flow 为何对应不同 metric motion，并为动态重建分开 motion / geometry / rendering endpoints → 复习于 2026-11-03 / 11-05 / 11-09

- **阶段 J 复盘：从可导拟合到可辨识物理场景**：能沿 forward / observation / representation / optimization / evidence 五份合同排查 inverse graphics 系统，手推 Jacobian null direction 与 parameterization chain rule，区分 differentiable、identifiable、recoverable，并为 polarization geometry claim 冻结 matched controls 与 independent endpoints → 复习于 2026-11-01 / 11-03 / 11-07

- **J4 多模态物理线索融合**：能用 stacked Jacobian / null-space intersection 判断新模态是否增加局部可辨识信息，区分 derived normal 与独立观测，解释 polarization 和 illumination intervention 的约束与 ambiguity，并为 RGB-only / RGB+physical-cue 设计 calibration、validity、conflict、matched-control 和 independent-endpoint 合同 → 复习于 2026-10-31 / 11-02 / 11-06

- **J3 Intrinsic decomposition 与材质—光照解耦**：能从 rendering equation 化简并手推 $R'=cR,S'=S/c$ 的 scale ambiguity，解释 roughness / environment lighting compensation 与 light baking，用同光照 novel view / intrinsic GT / held-out illumination / cross-combination 分层判断分解证据，并为 polarization 设计 fixed-renderer matched control → 复习于 2026-10-30 / 11-01 / 11-05

- **J2 几何表示与正则化**：能比较 mesh / SDF / occupancy / 3D Gaussians 的 surface 定义、gradient path、topology 和 initialization，手推 ray–SDF implicit gradient，解释 same zero set 不等于 same distance field、same rendered depth 不等于 same surface thickness，并为 polarization geometry cue 设计 fixed-representation matched control → 复习于 2026-10-29 / 10-31 / 11-04

- **J1 Inverse Graphics 与 differentiable rendering**：能从 rendering equation 化简到 Lambertian 单像素模型，手推 albedo–lighting ambiguity 与 photometric loss 梯度，解释 differentiability 为什么不等于 identifiability，并为一个 inverse method 分开列出图像、几何、分解和机制证据 → 复习于 2026-10-28 / 10-30 / 11-03

- **阶段 I 复盘：从像素到可核验三维场景**：能沿 pixel ray / pointmap / camera / tracks / gauge / Gaussian / evaluation 定位最早坏掉的 contract，区分 camera、correspondence、appearance、geometry 四张成绩单，并解释 accuracy / completeness 为什么必须在固定 support 下共同报告 → 复习于 2026-10-27 / 10-29 / 11-02

- **I4 从几何 backbone 到 Gaussian reconstruction**：能从 pointmap / camera 写出 Gaussian center 初始化，解释 covariance 如何经投影 Jacobian 变成 screen-space footprint，区分 geometry / appearance loss，并说明 novel-view PSNR 为什么不能证明 surface geometry 正确 → 复习于 2026-10-24 / 10-26 / 10-30

- **I3 3D tracks、遮挡与跨视图一致性**：能把 track 写成 $(i,\mathbf p_{ik},v_{ik})$ 观测集合，解释 visibility 为什么不能被 confidence 替代、cycle consistency 为什么不是充分条件，并区分 static point 与 dynamic 4D track → 复习于 2026-10-23 / 10-25 / 10-29

- **I2 坐标、相机与 gauge contract**：能从 W2C 外参推出 camera center，区分 SE(3) / Sim(3) alignment 与 $z$-depth / ray distance，并说明 registration protocol 为什么决定一条 metric claim 是否成立 → 复习于 2026-10-22 / 10-24 / 10-28

- **I1 Pointmap 与 feed-forward 3D reconstruction**：能从 $\mathbf X=z\mathbf K^{-1}\tilde{\mathbf p}$ 推出逐像素 xyz，解释 pairwise common frame 与 Sim(3) 对齐，并说明为何直接输出 xyz 仍不自动拥有 metric scale 或可靠 confidence → 复习于 2026-10-21 / 10-23 / 10-27

- **阶段 H 复盘：从主张到可核验决定**：能从一条 claim 反推 constraint、mechanism、observable prediction、protocol、evidence、decision rule 与 artifact，并说明 review concern 应落在哪条论证边上 → 复习于 2026-10-20 / 10-22 / 10-26

- **H4 Review、Rebuttal 与答辩**：能为一条 concern 填写 claim / gap / impact / resolution / boundary 五槽，区分澄清、补证据与缩 scope，并用 Concern / Answer / Evidence / Consequence 写成闭环回应 → 复习于 2026-10-17 / 10-19 / 10-23

- **H3 Results / Figures / Tables 的证据组织**：能说明 main table、matched ablation、mechanism figure、qualitative comparison 与 failure case 分别回答什么，并为 caption 填写 what / data / encoding / metric / uncertainty / boundary 六槽 → 复习于 2026-10-15 / 10-17 / 10-21

- **H2 Method 叙事与设计必要性**：能为一个模块填写 gap / constraint / mechanism / prediction / evidence 五槽位，区分“约束必须处理”与“当前结构是唯一解”，并给出 matched replacement 或 cue intervention → 复习于 2026-10-14 / 10-16 / 10-20

- **H1 Claim–Evidence Mapping**：能把一句论文主张写成 $(P,T,K,O,\Pi,S)$，区分比较、机制与泛化 claim 的最低证据，并在证据不足时选择补实验、降措辞或缩 scope → 复习于 2026-10-10 / 10-12 / 10-16

- **阶段 G 复盘：完整研究证据链**：能从一个自然语言 claim 写出 $Q=(P,T,C,O,\Pi)$，解释 matched control、split / bootstrap unit、decision rule 与 provenance graph 怎样首尾相接 → 复习于 2026-10-09 / 10-11 / 10-15

- **G3 指标、决策与可复现记录**：能区分 effect size、statistical uncertainty 与 practical significance，为一次运行写出 $R=(C,D,S,H,E)$，并说明 artifact 可下载、可运行和复得主要结论为何是不同强度 → 复习于 2026-09-30 / 10-02 / 10-06

- **G1 实验设计与证据链**：能为一个模块写出 $P,T,C,O,\Pi$，区分 baseline / matched control / ablation / negative control，并说明为什么 test set 只要参与决策就不再 truly held-out → 复习于 2026-09-28 / 09-30 / 10-04

- **G2 数据划分与统计汇总**：能说明 split unit 如何决定泛化声称，写出 paired difference 和 bootstrap 重采样单位，并区分 sample、seed 与 subgroup uncertainty → 复习于 2026-09-29 / 10-01 / 10-05

- **A3 四类生成模型统一视角**：能从 $D_{\mathrm{KL}}(p_{\text{data}}\|p_\theta)$ 解释 MLE，并说清 VAE / GAN / Flow / Diffusion 分别优化什么、能否算 likelihood、怎样 sampling 与把难题放在哪里 → 复习于 2026-09-26 / 09-28 / 10-02

- **B1 DDPM**：口述"为什么训练是预测噪声的 MSE" → 7 天回顾于 07-03
- **B2 DDIM**：口述"为什么能跳步还用同一个网络" → 复习于 2026-06-30 / 07-02 / 07-06
- **B3 Score/SDE**：口述"`ε_θ` 为什么可以换成 score" → 复习于 2026-07-02 / 07-04 / 07-08
- **B4 Guidance**：口述"为什么 `ε_cond - ε_uncond` 可以理解为条件方向" → 复习于 2026-07-03 / 07-05 / 07-09
- **B5 条件注入机制**：口述“ControlNet 为什么不是简单 concat” → 复习于 2026-07-07 / 07-09 / 07-13
- **B6 Latent Diffusion**：口述“为什么扩散发生在 `z_t` 而不是 `x_t`” → 复习于 2026-07-08 / 07-10 / 07-14
- **B7 采样加速**：口述“为什么 DPM-Solver 是 ODE 求解器而不是魔法” → 复习于 2026-07-10 / 07-12 / 07-16
- **B8 训练实操**：口述“为什么 `v` 能同时恢复 `x_0` 与 `ε`，训练和 sampler 又为何必须匹配” → 复习于 2026-07-17 / 07-19 / 07-23
- **C1 两类不确定性**：口述“全方差公式如何把总预测方差拆成 aleatoric 与 epistemic” → 复习于 2026-07-23 / 07-25 / 07-29
- **C2 贝叶斯深度学习**：口述“为什么 MC Dropout / Deep Ensembles 的多次预测能近似参数不确定性” → 复习于 2026-07-26 / 07-28 / 08-01
- **C3 可靠度与校准**：口述“calibration 与 risk ranking 有什么区别，为什么 confidence 高不等于可靠” → 复习于 2026-07-27 / 07-29 / 08-02
- **C4 密集预测不确定性**：口述“为什么高 uncertainty 不等于值得大幅 refinement，expected-benefit gate 应学习什么” → 复习于 2026-07-28 / 07-30 / 08-03
- **D1 单目深度估计范式**：口述“为什么单目图像不能仅靠投影确定米制尺度，对齐后的 relative 指标又为何不能证明 metric 能力” → 复习于 2026-07-31 / 08-02 / 08-06
- **D2 深度—法向几何约束**：口述“为什么 $(-z_u,-z_v,1)$ 只适合正交近似，以及强 consistency 为什么可能在边界传播错误” → 复习于 2026-09-08 / 09-10 / 09-14
- **D3 Diffusion 密集预测**：口述“为什么预测噪声能恢复 depth、affine-invariant ensemble 为何要先对齐，以及 sample spread 为什么不等于已校准 uncertainty” → 复习于 2026-09-09 / 09-11 / 09-15
- **D4 Reliability-guided refinement**：口述“为什么 high uncertainty 不等于 should refine，以及 expected benefit gate 比 risk gate 多判断了什么” → 复习于 2026-09-10 / 09-12 / 09-16
- **E1 多视图几何**：口述“为什么 $\mathbf E$ 作用于归一化坐标、$\mathbf F$ 作用于像素坐标，以及双视图为何仍缺绝对尺度” → 复习于 2026-09-11 / 09-13 / 09-17
- **E2 SfM / COLMAP**：口述“RANSAC 为什么对内点率呈幂次敏感，PnP 怎样把新图接入已有地图，以及 BA 为何必须固定 gauge” → 复习于 2026-09-14 / 09-16 / 09-20
- **E3 NeRF / 3D Gaussian Splatting**：口述“怎样从 transmittance 推出 NeRF 权重，为什么 3DGS 与 NeRF 最终共享 alpha compositing，以及高 PSNR 为何不等于几何准确” → 复习于 2026-09-15 / 09-17 / 09-21
- **E4 偏振成像与 SfP**：口述“怎样从四方向强度恢复 Stokes，AoLP 为什么只有模 $\pi$，以及单视图 normal 为何仍有多解” → 复习于 2026-09-16 / 09-18 / 09-22
- **F1 Video Diffusion**：口述“为什么逐帧 image diffusion 不等于联合视频建模，独立前向噪声为何不妨碍反向时序一致性，以及原像素平滑为何会产生拖影” → 复习于 2026-09-17 / 09-19 / 09-23
- **F2 Action-conditioned Prediction**：口述“为什么 action 不是普通标签，如何用 same-state/different-action 检查模型是否真的使用动作，以及 MPC 为何只执行第一步就重规划” → 复习于 2026-09-19 / 09-21 / 09-25
- **F3 Latent World Models / Dreamer**：口述“posterior 为什么能看当前 observation、prior 为什么不能，以及 KL 与 $\lambda$-return 分别解决哪一段连接问题” → 复习于 2026-09-20 / 09-22 / 09-26
- **F4 Sora / Genie 类世界生成**：口述“autoregressive 与 diffusion 为什么不冲突，并用 action shuffle / same-state different-action 证明 controllability” → 复习于 2026-09-22 / 09-24 / 09-28
- **A1 Latent Variable Models / ELBO / VAE**：口述“为什么引入 $q_\phi(\mathbf z\mid\mathbf x)$、Jensen inequality 怎样产生 ELBO，以及 reparameterization 为何能让梯度回到 encoder” → 复习于 2026-09-24 / 09-26 / 09-30
- **A2 GAN / Normalizing Flow**：口述“为什么最优 discriminator 是 density ratio、怎样推出 JS divergence，以及 Flow 的 Jacobian determinant 为什么用于修正体积变化” → 复习于 2026-09-25 / 09-27 / 10-01
