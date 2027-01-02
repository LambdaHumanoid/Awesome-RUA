# Awesome RUA — Research Notes

[Home](README.md) · [X posts](POSTS.md) · [Contribute](CONTRIBUTING.md)

**Latest additions reviewed: 2027-01-02.** Entries retain their individual review dates and source versions where recorded. The homepage is the direct-link reading list. These notes retain method details and evaluation scope. Project reports are explicitly labeled. Numerical results are author-reported.

## Inference-time Agents

### Reflex-RUA

[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/html/2612.47935v1) · v1, 2026-12-30 · reviewed 2027-01-02.

Weifeng Lin, Xuecheng Wu et al. (CUHK, SJTU, Peking University and ACE Inc.). ReflexWAM handles routine manipulation while a slower VLM branch handles recovery and precision. The fast policy trains on 1.56 million subtasks. Lightweight models phrase instructions and monitor execution. Across five RoboDojo simulation dimensions, Turbo reached 80.1% success with 86.9% lower API cost than RoboProbe and 31.9% lower cost than HexaShell.

### Instant-RUA

[Instant-RUA: Less Reasoning through Skill and Program Reuse](https://arxiv.org/html/2612.46283v1) · v1, 2026-12-29 · reviewed 2027-01-01. [Project](https://chenkangjie1123.github.io/Instant-RUA/) · [Code](https://github.com/chenkangjie1123/Instant-RUA)

Kangjie Chen, Xiangyu Li et al. (XPENG, UCAS, Tsinghua, CUHK and Peking University). Instant-RUA reuses skills and programs and returns to planning when local repair fails. With a fixed library across six simulation suites, success rose from 82.6% to 95.9% versus Fast-RUA*. The pooled 8.44× speedup covers shared successes only.

### SAGE-PhyRUA

[SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control](https://arxiv.org/html/2612.43622v1) · v1, 2026-12-27 · reviewed 2027-01-02. [Project](https://sage-physicalai.github.io/sage-phyrua/)

Wei Xiao, Qi Zhang, Jianan Li et al. (Shanghai AI Laboratory, Fudan University, SJTU and LighteningAGI). A coding agent uses physical trials and instrument feedback to revise precision manipulation and force-control skills. The robot performed device placement, screw assembly and single-mode fiber coupling. Mean optical power after gripper release rose from 1.224 mW in the first successful round to 3.467 mW in the best round. The project lists code as forthcoming.

### RUA-RSI

[RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](https://arxiv.org/html/2612.43061v1) · v1, 2026-12-26 · reviewed 2027-01-02. [Project](https://rua-rsi.github.io/) · [Code](https://github.com/RUA-RSI/RUA-RSI)

Yunbei Zhang, Janet Wang et al. (Tulane, UNC, University of Michigan and UC San Diego). An agent builds a simulator from initial images and rehearses perturbations to write checks and repairs for a fresh execution agent. On LIBERO, Claude Opus 5.5 improved from 67.8% in live control to 79.7% with rehearsal. A small physical Franka test yielded 10/10 successes versus 5/10 for live control.

### Dive2Sky

[Dive2Sky: Onboard Closure for Agent-Operated Aerial Manipulation](https://arxiv.org/html/2612.42826v1) · v1, 2026-12-26 · reviewed 2027-01-01.

Rui Jin, Haoran Zhao et al. (Nanyang Technological University). An agent requests a skill at an image pixel while an aerial controller tracks the target, checks rotor clearance and verifies the outcome. The vehicle maintains flight control between asynchronous decisions in the simulated setup. The authors report 39 of 40 AM-Bench episodes completed across four tasks with a 15-minute limit.

### Uni-MemRSI

[Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents](https://arxiv.org/html/2612.41662v1) · v1, 2026-12-25 · reviewed 2026-12-31. [Project](https://upstream001.github.io/Uni-MemRSI-page/)

Zefan Feng, Yaoyu Yang et al. (Unix AI, HIT, Zhejiang University and Southeast University). A frozen Astra planner retains successful Python workflows separately from failure diagnoses and recomputes tool parameters for each scene. Multiview geometry binds arguments to current observations. On RoboDojo simulation, the base system reached 93.15% success averaged equally over four capabilities. Memory is reused across episodes of the same task.

### ProDigi

[ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](https://arxiv.org/html/2612.41434v1) · v1, 2026-12-24 · reviewed 2026-12-31.

Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu et al. (Proception AI). ProDigi writes and tests control code before planning one second of motion at a time for 57 joints from images and joint feedback. The default agent uses GPT-6.3 Astra with three cameras and a movable waist. The authors report 110 of 120 simulated RoboLab-Dex tasks before scoring corrections and 12 of 15 zero-shot hardware trials across five tasks on Proception 1.

### GroundedRUA

[GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/html/2612.41331v1) · v1, 2026-12-24 · reviewed 2026-12-31.

Yuanshuai Li, Yuping Yan et al. (Westlake University). A frozen GPT-6.2-Sol uses local reachability and deviation checks to diagnose stalled motions and preserve earlier progress. The checks use onboard observations and robot state without privileged simulator state or additional policy training. The authors report 70.7% success across 300 BEHAVIOR-1K simulation episodes covering 100 tasks.

### RUA-Forget

[When Should Robot-Use Agents Forget?](https://arxiv.org/html/2612.41181v1) · v1, 2026-12-24 · reviewed 2026-12-31.

Yi Zhang, Linseng Zhang, Xiqiao Xiong et al. (HIT Shenzhen and USTC). Anchor Preemption stops motion and clears stale dialogue when visual evidence indicates a lost grasp. The LIBERO simulation audit contrasts matched intact and slipped grasps. Unconditional resets can hurt intact grasps. On scheduled slips the authors report 12.1% success at baseline and 64.3% with preemption, without retraining the policy.

### LoopRUA

[LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](https://arxiv.org/html/2612.40549v1) · v1, 2026-12-24 · reviewed 2026-12-30.

Jiaming Wang (Dexmate and National University of Singapore). A coding agent revises a program that coordinates two simulated mobile manipulators dressing a seated manikin. Claude Opus 5.5 runs simulator episodes through Claude Code and uses logs, images and scores to revise code, memory and tools under human supervision. Model weights stay fixed. The author reports 50 points on every hidden Phase 1 layout.

### STARS*

[STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](https://arxiv.org/html/2612.40330v1) · v1, 2026-12-24 · reviewed 2026-12-30. [Project](https://stars-disassembly.github.io/) · [Code](https://github.com/STARS-Disassembly/STARS)

Chang Liu, Sibo Tian, Jiuzhou Lei, Xiao Liang and Minghui Zheng (Texas A&M University). Astra uses RGB and robot state to align a real gripper before a scripted skill removes a motherboard component. GPT-6.2 Astra keeps its weights fixed and revises notes and routines on one board using pose errors. Each component type has one human demonstration. With the library frozen, 64.6% of approaches on five unseen boards reached the required starting pose. This metric covers alignment only.

### WorldRUA

[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/html/2612.38306v2) · v2, 2026-12-28 · reviewed 2027-01-02. [Project](https://wuro-ai.github.io/WorldRUA/) · [Code](https://github.com/WURO-AI/WorldRUA)

Guangyang Wu, Zhibin Qin, Wenting Luan et al. (SJTU, NUS, NUDT and Shanghai Innovation Institute). An off-the-shelf coding agent builds a world model online, moves the camera to resolve uncertainty and rehearses motions before execution. The authors report 90.6% success on RoboTwin 2.0 versus 85.0% for the strongest comparison using the same agent model. The paper also evaluates hardware.

### SKIM

[Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](https://arxiv.org/html/2612.39037v2) · v2, 2026-12-30 · reviewed 2027-01-01. [Code](https://github.com/RLinf/RPent/tree/dev/rpent-skim)

Jiaji Rao, Shengbang Liu, Chao Yu et al. (Tsinghua University, AGIBOT and collaborators). SKIM selects images, plans, feedback and memories separately for a frozen manipulation agent. The core selector needs no training. An optional RL policy adjusts thresholds. Across three real platforms the authors report average success rising from 58.3% to 71.7% with 73% fewer input tokens than full history.

### StreamingRUA

[StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents](https://arxiv.org/html/2612.37232v1) · v1, 2026-12-22 · reviewed 2026-12-23. [Code](https://github.com/mikamikasuki/StreamingRUA) · [Data](https://github.com/mikamikasuki/StreamingRUA/tree/main/data)

Ruotong Wang (Rutgers University). A separation law gives the exact condition under which one motion can still serve two requests, from the motion left when the model's report arrives. At each command the controller keeps the most probable set of requests that one motion can still serve and aims for the center of their shared region. On seven simulated arms, both requests succeed in 92.5% of cases below the predicted boundary and 2.4% above it. In 112 simulated Fetch scenarios with spoken corrections to Gemini Live Duplex 1, the final request stays reachable 0.78 s longer than when following the latest command. The language models are frozen.

### RING-Nav

[A Recursive Self-Improving Harness for Training-Free Generalist Navigation](https://arxiv.org/html/2612.34244v1) · v1, 2026-12-21 · reviewed 2026-12-28.

Zeyu Jiang, Yufei Zhang, Changqing Zhou and Changhao Chen (HKUST Guangzhou and HKUST). A frozen VLM chooses navigation tools using spatial evidence, current progress and past tool outcomes. A graph records tool transitions in context and retrieves prior outcomes across episodes. In the simulated OmniNavBench ablation, success rises from 12.50% without the graph to 28.75% with it.

### Embodied Interaction Harness

[Embodied Interaction Harness: A Real-Time Runtime for Multimodal Human-Robot Interaction](https://arxiv.org/html/2612.34237v1) · v1, 2026-12-21 · reviewed 2026-12-28.

Yunfei Liu, Youqiang Gui and Yu Li (IDEA). A streaming language model coordinates speech and gestures while a slower model updates interaction context. Audio, visual cues and instructions become typed events. Tests on a physical Astribot S1 include stopping and resuming after interruptions, resolving pointing gestures and following up on skill requests.

### HERON-WorldRUA-Preview

[HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks](https://arxiv.org/html/2612.29099v1) · v1, 2026-12-17 · reviewed 2026-12-24.

Baorui Ma, Qihao Sun, Jiahui Yang and colleagues (ScalaBot). A frozen VLM maintains scene and grasp geometry in code and checks candidate motions before execution. Calibrated RGB views initialize the state. Dry runs check clearance without advancing physics, and wrist observations update the state during contact. On simulated RoboDojo the authors report 71.74% success without hints and 74.44% with up to five textual hints per task. The preprint announces a future code release.

### PyRUA-Duplex

[Project report and real-robot videos](https://dagroup-pku.github.io/pyrua-duplex/) · [Duplex branch](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Duplex) · reviewed 2026-12-17. Peking University DAGroup, Yintianrun Zhang and Kewei Zhang (equal contribution), Wenbo Huang, Daquan Zhou and colleagues.

The runtime keeps [PyRUA-Coder 1.0](#pyrua-coder-10) weights and tools fixed. It executes complete Python statements during generation, tracks moving objects using RGB-D and SAM3, and interrupts ongoing execution when the goal changes. The authors report mean policy time of 121.9 → 83.6 seconds on ten RoboDojo simulation tasks with ten layouts each. On RT-Bench both versions solved 12/15 episodes. Four dual-arm Franka demonstrations illustrate spoken redirects. The speed measurements come from simulation.

**Access update, December 17.** [Ruiyang Si](https://x.com/RuiyangSi/status/2133253314334924889) announced 100,000 free PyRUA-Coder calls per approved account. The [academic portal](https://pyrua-coder-api.pku-dagroup.com/) requires a questionnaire and review. Requests must come from the PyRUA-Coder harness.

### Lessons, Not Gradients

[Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents](https://arxiv.org/html/2612.27860v1) · v1, 2026-12-17 · reviewed 2026-12-23.

Yuen Fui Lau, Nga Teng Chan, Yichen Luo and colleagues (HKUST). A frozen VLM compares observed outcomes with intended effects and saves strategies for later attempts. The agent can request information, act or stop. Reviewers turn evidence from trials or demonstrations into conditional lessons. On simulated RoboDojo, the authors report 57.82% category-balanced success versus 50.35% for PyRUA-Lean (Table 1). Reference methods retain their original protocols, so the difference compares systems and does not isolate memory.

### LoopNav

[Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation](https://arxiv.org/html/2612.28129v1) · v1, 2026-12-17 · reviewed 2026-12-23. [Project](https://starhu215.github.io/LoopNav_page/) · [Code](https://github.com/StarHu215/LoopNav_code)

Yuanfeng Hu, Zeyi Liu, Zixuan Chen and colleagues (Central South University). A VLM uses a global map and recent decisions to choose between remembered targets and unexplored areas. The system checks semantic, visual and spatial consistency before integrating observations. It updates the map after navigation to reduce repeated visits. Alongside simulation, the authors report 63 successes in 75 physical trials, including 24/25 category goals, 21/25 image goals and 18/25 description goals.

### StreamRUA

[StreamRUA: Full-Duplex Streaming Robot-Use Agents](https://arxiv.org/html/2612.26902v2) · v2, 2026-12-21 · reviewed 2026-12-23. [Project](https://synsis.github.io/StreamRUA/) · [Code](https://github.com/synsis/StreamRUA)

Lin Yao (v2). Shanghai Jiao Tong University and Zhongguancun Academy are listed for Yao in v1. The runtime streams robot commands and checks each against live 3D tracks and robot state just before execution. The [v1 author list](https://arxiv.org/html/2612.26902v1) in the X share includes eight names. The December 21 revision lists Lin Yao alone. Small shifts update the target pose locally. Larger changes or human overrides interrupt the stream and trigger replanning. Across 187 simulated episodes the runtime uses geometric control or frozen π0.5 skills without policy retraining. The repository reports 51/80 successes on LIBERO-PRO.

### Astra-VLA Harness

[Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation](https://arxiv.org/html/2612.26742v1) · v1, 2026-12-16 · reviewed 2026-12-22. [Project](https://legend717.github.io/astra-guide-vla-website/)

Xingping Chen, Zihao Mo, Yimin Chen and colleagues (Sun Yat-sen University and TengenX). Astra uses past observations to delegate subgoals to a frozen GroundSG VLA and intervenes when needed. Astra sets a control-step budget and chooses state monitors that can trigger early review. It can bypass the VLA with end-effector targets and gripper commands. The harness revises experience across episodes. The authors report 777 successes in 800 simulated episodes across 16 RoboMME tasks. Automatic continuation covered 54.9% of control steps, a measure of supervision frequency rather than elapsed time.

### SkillGEM

[SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation](https://arxiv.org/html/2612.25417v1) · preprint v1, 2026-12-15 · reviewed 2026-12-21 · [Project](https://whiteeurya.github.io/SkillGEM/) · [Prompts and skills](https://github.com/WhiteEurya/SkillGEM)

Jieao Shi, Yudi Lin, Chongkai Gao and colleagues (NUS, NTU Singapore and RoboScience). The agent compares intended moves with observed effects on one shirt and keeps effects that could resolve recurring failures. With the resulting Markdown skills frozen, the authors report 93.3% unfolding success across seven unseen shirts versus 52.4% for the zero-shot agent.

### Nav-RUA

[Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](https://arxiv.org/html/2612.20497v1) · preprint v1, 2026-12-13 · reviewed 2026-12-20 · [Code](https://github.com/leilegelei1/nav-rua)

Lei Zhang (affiliation unverified). DeepSeek-V4.1-Flash routes instructions to four skills that share a persistent scene atlas. The author reports 63/100 successes on R2R-CE OpenNav-100 and 58/100 on a custom single-floor MP3D ObjectNav subset. Both evaluations clear maps between episodes, so these scores do not isolate the value of cross-task memory.

### Self-Shot

[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/html/2612.20074v1) · preprint v1, 2026-12-12 · reviewed 2026-12-20 · [Project](https://ai-nuts.github.io/self-shot/) · [Code](https://github.com/ai-nuts/self-shot-code)

Qihao Zhao, Zeyang Guan, Yangyu Huang and colleagues (Nanyang Technological University, Microsoft Research, National University of Singapore and Zhejiang University). The agent compares images before and after gripper interactions and retains the corresponding actions without weight updates or environment success labels. On 42 simulated RoboDojo tasks with GPT-6.2 Astra, mean progress rose from 40.91 to 53.82 out of 100 versus zero-shot RoboICL. Across three physical cube tasks with manual resets, successes rose from 16/60 to 23/60. The authors treat this small study as a feasibility check.

### Active Perception

[Understanding Active Perception in MLLM-Based Robot Policies](https://arxiv.org/html/2612.20083v1) · preprint v1, 2026-12-12 · reviewed 2026-12-20 · [Project](https://cownowan.github.io/mllm-active-perception/)

Sohyun An, Tong Xie and Cho-Jui Hsieh (UCLA and Arena). Before each action the model can request up to three extra views. On 17 selected RoboLab tasks, GPT-6 Astra achieved 22.4% success with fixed views, 49.4% with requested RGB-D reconstructions and 56.5% with views rendered from full simulator state. Both additional-view conditions were evaluated in simulation.

### ReCaP

[ReCaP: Resumable Code as Policy with On-Demand LLM Recovery](https://arxiv.org/html/2612.17848v1) · preprint v1, 2026-12-11 · reviewed 2026-12-18. Sreevatsank Kadaveru, Ushasi Ghosh and Dinesh Bharadia at UC San Diego.

A coded monitor checks execution against phase conditions. When a fault interrupts a phase, an LLM uses the recorded state to restore the conditions for resumption and hands control back to the compiled program. The authors report 62% task success under single-event disturbances in simulation. In a separate fault-free setting, the direct agent used 11.5 times as many runtime output tokens, excluding initial synthesis. Physical xArm7 tests included re-grasping a dislodged object.

### BodyHarness

[BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/html/2612.16041v2) · preprint v2, 2026-12-12 · reviewed 2026-12-16.

CUHK-Shenzhen, DexForce, University of Hong Kong and Harbin Institute of Technology, Shenzhen (Zhen Yang, Peizhong Ge, Muzi Wang, Kui Jia et al.). GPT-6 Astra selects skills and grounds their arguments in the current scene. The authors freeze the generative controller and train task-specific CoLA adapters with differentiable world-model rollouts. Table I reports 34 successes in 40 physical trials across four loco-manipulation tasks.

### SafeHive

[Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents](https://arxiv.org/html/2612.16165v1) · preprint v1, 2026-12-10 · reviewed 2026-12-16.

Harbin Institute of Technology and Beijing TLIBOT (Siyuan Li, Zhiyong Lu, Taiyan Lang, Wangmeng Zuo et al.). SafeHive links objects to landmarks in a persistent graph. At inference time, the planner uses the current view and action history, then checks proposed actions against relevant subgraphs. The authors evaluate on an egocentric adaptation of IS-bench and six sequential kitchen tasks with a Unitree B2 and Z1 arm.

### Prompt2Fly

[Prompt2Fly: An LLM and Vision-Language Behavior Tree Framework for Autonomous Aerial Transportation](https://arxiv.org/html/2612.15907v1) · preprint v1, 2026-12-09 · reviewed 2026-12-16. [Project](https://mrunaljsarvaiya.github.io/prompt2fly/)

University of Seville and UC Berkeley (Miguel Gil-Castilla, Mrunal Sarvaiya, Guillermo Heredia, Anibal Ollero and Giuseppe Loianno). The pretrained LLM builds a tree from validated behaviors without task-specific fine-tuning. Validation errors prompt tree corrections before flight. During execution, visual observations guide navigation and a human operator can confirm pickup or redirect the mission. The authors test cable-suspended payloads under shared autonomy.

### RoboLive

[RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding](https://arxiv.org/html/2612.15093v1) · preprint v1, 2026-12-09 · reviewed 2026-12-15 · [Project](https://robolive-latent2target.github.io/) · [Code](https://github.com/robolive-latent2target/RoboLive)

University of Illinois Urbana-Champaign (Bingxuan Li, Yizhuo Wu, Siqi Song, Rui Yang, Tong Zhang and Huan Zhang). A frozen VLM composes motion blocks while a probe trained in simulation tracks targets from attention maps. Simulation and xArm6 demonstrations.

Latent2Target learns to predict a target grid cell and pixel offset from LIBERO labels. It reads attention after prefill without decoding coordinates. The agent revises its plan at events while a 20 Hz controller follows updated targets. The authors evaluate on LIBERO-Pro without pausing simulation and show zero-shot transfer to an xArm6. The control rate describes the servo loop, not VLM inference.

**[Code release](https://github.com/robolive-latent2target/RoboLive/commit/34364b20b8e4d1ca2bec79c9718f577beddaeb8d), 2026-12-16 (Shanghai).** The repository includes probes, training and evaluation scripts. The authors report that refitting cannot exactly reproduce the released probes. Some training reads came from an unreleased runtime recorder, and LIBERO-10 seed coverage differs from the public scripts.

### SpecRUA

[SpecRUA: Speculative Robot-Use Agents](https://arxiv.org/html/2612.14929v1) · preprint v1, 2026-12-09 · reviewed 2026-12-15 · [Project](https://lamda-effml.github.io/blogs/specrua/) · [Repository](https://github.com/LAMDA-effML/SpecRUA) (implementation pending)

Nanjing University and UC San Diego (Yu-Yang Qian, Xinghao Xie, Yuanbo Yang, Lanxiang Hu, Shaoxiong Duan, Hao Zhang and Peng Zhao). A local model prefetches observations and drafts actions in parallel with the ORA agent. Only the main agent authorizes motion. Simulation only.

The drafter runs read-only tools and prepares queries for the next observation. Proposed actions remain unexecuted until the target model decides. This changes inference scheduling without agent post-training. Relative to ORA, the authors estimate 19.0% lower end-to-end latency on LIBERO-Pro and 17.8% on RoboTwin. These estimates include modeled motion time and do not measure hardware speedups.

### RoboVerify

**[RoboVerify: A Self-Verification Framework for Agentic Robotics](https://arxiv.org/abs/2611.40769)** · first submitted 2026-11-30; v2, 2026-12-09; reviewed 2026-12-12 after a new author announcement.

Yize Liu and Jacky Kwok (equal contribution), Yining Hong and collaborators; Stanford University and NVIDIA. A frozen model proposes five actions; the same model in a fresh context selects one using pooled measurements and code-computed geometry. TakeOver-520 evaluates recovery from policy failures in three simulators, not 520 physical failures. Separate YAM experiments execute complete tasks without an initial VLA rollout. Authors report 19.8% → 46.0% simulation recovery and 20.8% → 75.0% physical-task success. [Methods](https://arxiv.org/html/2611.40769v2) · [Project](https://roboverify.github.io/) · [Code and affiliations](https://github.com/roboverify/roboverify). Source code and setup guides are public; not independently executed here.

**December 15–16 author update.** [Jacky Kwok](https://x.com/jackyk02/status/2132827826294554658) reports 51% → 70% accuracy for DeepSeek V4.1 Flash (1214) on RoboDojo in simulation. The [implementation](https://github.com/roboverify/roboverify/tree/16a8f4e81bf02d24aaf80a0f7f9b87138fbbf22c) compares a single proposal against five proposals with same-model verification and shared geometric measurements. Its 20-episode quickstart covers one task. The post does not specify the denominator for the reported scores. [Yize Liu](https://x.com/yzliu84/status/2132901625891287283) also discusses GPT-6.3 Astra. These results postdate v2.

### Robota-RSI

**[Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents](https://arxiv.org/abs/2612.13193)** · v1, 2026-12-08; reviewed 2026-12-10.

NVIDIA; Yunze Liu, Jing Wang, Jin Cao and Haonan Ge (equal first authors), with Han Cai and collaborators. Model weights stay frozen: coding agents revise a shared strategy/tool library, consolidate repeated compositions into native skills, then adapt separate strategies for target tasks. The reported 9.1% to 49.4% Opus 5.5 success is on 340 RoboDojo development episodes with seen layouts; it is not held-out generalization. The paper separately evaluates transfer and real-to-sim-to-real YAM tasks. [v1 methods](https://arxiv.org/html/2612.13193v1) · [Project](https://robota-ai.github.io/robota-rsi/). The linked [repository](https://github.com/robota-ai/robota) is announced; the project marks code as coming in two weeks, not a verified complete release.

### SyncWorld

**[SyncWorld: Visual Calibration Enables World Models as Zero-Shot Simulators](https://arxiv.org/abs/2609.09155)** · first submitted 2026-09-08; v2, 2026-12-07; reviewed 2026-12-10 following an oral-talk announcement.

Yuncong Yang, Zhengtao Han, Furkan Özyurt and collaborators; UMass Amherst, UC Berkeley, NYU and Harvard. Calibration conditions an action-driven world model on the current setup. Frozen VLM agents preview chunks, inspect predicted frames, revise and execute; previews stop before gripper contact because contact prediction is unreliable. On 15 RoboLab tasks × 10 episodes, authors report GPT-6.1 Sol 42.0% to 51.3% and Opus 5.5 18.7% to 39.3%. These are simulation control results; physical data separately evaluates prediction. [v2 methods](https://arxiv.org/html/2609.09155v2) · [Project](https://umass-embodied-agi.github.io/SyncWorld/) · [Code](https://github.com/UMass-Embodied-AGI/SyncWorld) · [Weights](https://huggingface.co/yyuncong/SyncWorld).

### Tripwire / TRIP

**[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/html/2611.27182v1)** · v1, 2026-11-20; reviewed 2026-12-06 following the December 5 author announcement.

Sunli Chen, Yun Zong, Qinhong Zhou, Xiaowen Qiu, Jiaben Chen, Zeyuan Yang, and Chuang Gan; UMass Amherst and University of Minnesota Twin Cities. A frozen agent writes stateful Python monitors that query a compact VLM and combine perception, depth, and memory to interrupt a policy call before returning control to the agent. No policy fine-tuning is required. RoboHD comprises 168 simulated scenes; physics pauses during model computation there. Real-robot execution does not pause. The authors report 25/40 real-robot successes under two disturbance conditions, versus 5/40 for the turn-based harness. Sources: v1 §§3–4; [project](https://umass-embodied-agi.github.io/TripwireAgent/). The paper predates the announcement; it is not a December paper release.

### ADLIB

**[ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](https://arxiv.org/abs/2612.05833)** · 2026-12-03.

Wontaek Kim et al. A language agent chooses from a prepared motion library. A non-generative vision-language decision model scores finite motion-edit options, updates the running motion, and requests language reasoning when no feasible confident option remains. Existing whole-body controllers execute the edits without task-specific model training. Evaluation includes 15 simulated loco-manipulation tasks and demonstrations on a real Sprout humanoid; motion preparation and controller capabilities remain part of the system. Sources: [v1, §III and evaluation](https://arxiv.org/html/2612.05833v1).

### ManipISA

**[Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents](https://arxiv.org/abs/2612.05002)** · 2026-12-03.

Lei Ye et al. A persistent Python session lets the planner construct geometric targets from images, calibration, and proprioception; the runtime solves motions and verifies arrival. The study evaluates DeepSeek and GPT-6 Astra planners on RoboDojo and additional simulation settings. RGB-only and depth-enabled configurations have different observation contracts. Reported API cost per success excludes some deployment costs and should not be treated as total robot operating cost. Sources: [v1, methods and evaluation](https://arxiv.org/html/2612.05002v1); [Code](https://github.com/Harbara-Ai/ManipISA).

### StageCraft

**[Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](https://arxiv.org/abs/2612.04330)** · 2026-12-02.

Yang Yi et al. GPT-6 Astra runs an observe–reconstruct–rehearse–transfer loop with a task-relevant OpenUSD/PhysX scene, reusable assets, and external skill memory. Source observations and trajectory tokens carry provenance checks. The main evaluation uses one layout and seed for each of 46 entries spanning 34 RoboDojo task families, with depth estimated from RGB. The reported evidence is simulation; sandbox rehearsal consumes a substantial part of the total control budget. Sources: [v1, methods and evaluation](https://arxiv.org/html/2612.04330v1); [Code](https://github.com/yy-yi/StageCraft).

### TouchMem

**[TouchMem: Improving Embodied Coding Agents with Tactile Memory](https://arxiv.org/abs/2612.01109)** · 2026-12-01.

Jizhong Li et al. A frozen VLM in the CaP-X loop generates Python using current observations and tactile memory. Representation converts tactile readings into physical features; compression retains contact-event records and reusable skills; retrieval checks relevant memories against live feedback. Experiments cover the eight-task simulated TouchMem-Bench and two real tasks. The skill-memory operation described as distillation produces external artifacts, not updated agent weights. Sources: [v1, methods and evaluation](https://arxiv.org/html/2612.01109v1).

### CaAP

**[CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](https://arxiv.org/abs/2611.40563)** · 2026-11-30.

Pianran Huang et al. Generated programs choose observation windows and can yield while preserving scene and program state. LoreCraft accumulates declarative lessons and executable tools across trials. The study separates cold-start agent execution from adaptation and validation-based program selection: the selected adapted program executes without model calls. LIBERO-PRO evaluations and a real bimanual mobile manipulator support the method; adaptation rollouts and selection budgets are part of its protocol. Sources: [v1, §4 and evaluation](https://arxiv.org/html/2611.40563v1).

### LEAP

**[LEAP: Lean as Policy for Verifiable Robot Control](https://arxiv.org/abs/2611.36564)** · 2026-11-26.

Weichen Fan et al. LEAP-Harness turns observations into uncertain physical beliefs, asks an agent to formulate an action family in Lean, and solves and checks a candidate before execution. Goal, physics, and embodiment constraints share one specification. Exact interval checks and optional Lean-kernel checks cover the written specification, not arbitrary physical safety. The evaluated harness uses prompted models on RoboDojo, RoboCasa365, and LIBERO-PRO; the general formulation also permits other specification authors. Sources: [v1, methods and evaluation](https://arxiv.org/html/2611.36564v1).

### STAGE

**[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)** · 2026-11-26.

Yuchen Sun et al. The planner defines a stage by its instruction and completion condition, then chooses whether to continue, advance, or recover. VLA and code executors can alternate without ending the stage; VLA context persists within a stage and resets on a transition. Models remain frozen during the study and no cross-episode memory is used. Evaluation uses pretrained policy checkpoints on RoboCasa365 and LIBERO-PRO, with a shared physical-action observation interval. Sources: [v2, §3 and evaluation](https://arxiv.org/html/2611.35981v2).

### X-Harness

**[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)** · 2026-11-25.

Yuxiang Lai et al. The study evaluates over 470,000 rollouts across eight simulation benchmarks, six VLMs, and 15 VLA/WAM checkpoints. A VLM writes or revises code using perception tools, motion primitives, and VLA calls; pre-test evolution changes code, not model weights. Offline, semi-online, and online variants have different runtime model-call budgets. The X-Harness recipe combines the findings, with supplementary physical validation. Code-evolution trials and selection gates belong to the method budget. Sources: [v1, §3 study design and controlled studies](https://arxiv.org/html/2611.34778v1); [Code](https://github.com/google-research/x-as-policies).

### RegHarness

**[RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills](https://arxiv.org/abs/2611.33739)** · 2026-11-25.

Shengming Liu et al. RATs planner, coder, and verifier roles are augmented with a task-level auditor and a fixed commit controller. Each step test resets the simulator and replays committed code, so this is not an uninterrupted real-robot rollout protocol. Between runs, a coding agent proposes and tests skill and rule revisions; these remain disabled until explicitly enabled by the authors. The study changes external code and control rules rather than optimizing agent weights. Sources: [v1, methods and evaluation](https://arxiv.org/html/2611.33739v1).

### ACAP

**[ACAP: Asynchronous Coding Agents for Efficient Robot Control](https://arxiv.org/abs/2611.31205)** · 2026-11-23.

Zexin He et al. A hyper-agent assigns work to arm, gripper, torso, or chassis agents and can take control back for coupled actions. Persistent contexts, buffered messages, event-based waits, and exclusive group ownership support concurrent reasoning and execution. Evaluation is on real robots, including parallel, sequentially dependent, collaborative, and mobile manipulation tasks. Time comparisons use specified task-balanced and capped-rollout protocols; the work changes runtime coordination rather than model weights. Sources: [v1, framework and real-world evaluation](https://arxiv.org/html/2611.31205v1).

### Embo-Harness

**[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)** · 2026-11-23.

Xiao-Ming Wu et al. The study starts with GPT-6 Astra and progressively varies action format, chunking, reasoning effort, observations, short action sequences, and policy tools. Design choices are explored on a 20-task RoboLab subset before broader evaluation. The resulting harness reaches the reported 83.3% success on RoboLab-120 and 15/20 successes across four physical tasks. Sequential recipe selection is not a full factorial study, and the physical failures still expose fine-grained perception limits. Sources: [v1, harness experiments and real-world evaluation](https://arxiv.org/html/2611.31201v1); [Project](https://dravenalg.github.io/projects/Embo-Harness/).

### RoboHarness-Zero

**[Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero](https://arxiv.org/abs/2611.30550)** · 2026-11-23.

Yihao Shen et al. The supervising VLM reads images, robot state, and execution history, while a frozen VLA performs continuous control. Fixed supervision rules use instruction revision first and short code over generic primitives as a fallback. Policy profiling supplies skill settings without redesigning the rules. The paper reports evaluation on 200 RoboCasa365 scenes and smaller cross-policy subsets; ten evaluation scenes share initial simulator states with development episodes, a limitation when interpreting transfer. Sources: [v1, §3 and evaluation protocol](https://arxiv.org/html/2611.30550v1).

### Contact Harness

**[Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation](https://arxiv.org/abs/2611.29377)** · 2026-11-22.

Shilin Shan et al. Textual task skills guide contact-state assessment and displacement commands. An impedance controller regulates force between slower VLM decisions and returns accepted targets and measured poses. The study requires neither model fine-tuning nor task demonstrations, but includes task-specific prompt skills and controller settings. Evidence covers Rokae and Franka robots, connector insertion and other contact-rich tasks, plus six simulation tasks. The frozen agent and real-time compliant controller contribute different parts of the behavior. Sources: [v1, §3 and evaluation](https://arxiv.org/pdf/2611.29377v1).

### ORA

**[ORA: Open Robot-Use Agents](https://fastrua.ai/blog/2026-11-code-mode/)** · Project report · v0.1 released 2026-11-18; preview released 2026-10-15.

Yuanbo Yang et al. An open harness lets frozen language models operate robots through camera observations, perception and motion tools, and execution feedback. Code mode carries a Python program per turn instead of one tool call; the core zero-shot study uses no agent-weight training or task memory. Evaluation covers LIBERO-Pro, RoboTwin 2.0, RoboLab, and RoboDojo in simulation. The authors' 39.9% RoboDojo result counts successes after the benchmark step limit; the same README reports **10.6% within the limit**. Its RoboLab figures likewise distinguish 79.2% overall from 67.0% within the limit, on 100 of 120 tasks. These protocols should remain separate from capped leaderboard comparisons. The README also describes a separate PEAR post-training experiment; it is not the training procedure for the frozen-agent result. ORA is distinct from roboterax/Fast-RUA.

Sources: [v0.1 release](https://github.com/fast-rua/ORA/releases/tag/v0.1.0), [versioned README and protocol](https://github.com/fast-rua/ORA/blob/v0.1.0/README.md), [author report](https://fastrua.ai/blog/2026-11-code-mode/). Suggested in [issue #1](https://github.com/LambdaHumanoid/Awesome-RUA/issues/1).

### JustRUA

**[JustRUA: A Controlled Study of GPT-6 Robot-Use Agents](https://arxiv.org/abs/2611.16009)** · 2026-11-11.

Zefan Wang et al. Controlled simulation study on RoboDojo. The final harness retains episode history, bounded motion, grip readings, predicted depth, and coordinate-solving code. Demonstration reuse and self-written skills are ablations, not components of the final configuration. The study uses a selected 111-episode evaluation set rather than the full 2,100-episode benchmark protocol; its sequential design choices are not a full factorial comparison. Source: [v1, §§2–5](https://arxiv.org/html/2611.16009v1).

### LEASH

**[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115)** · 2026-11-10.

Qinfeng Zhu et al.; first submitted **2026-11-10**, reviewed **v1**. Frozen planners act through a tool-calling robot harness; LEASH adds a task gate before planning, an action gate before each tool call, and a commit gate before irreversible operations such as releasing the gripper or pouring. A multimodal decision model (Jev by default) scores each candidate against the current camera views; a rejected action returns to the planner for replanning, and no planner weights change. RoboRisk covers five risk categories with 92 simulated tasks (MuJoCo, Franka Panda, three seeds) and 13 real-robot tasks (Dobot CR5V2 with two RealSense D455 cameras, one run each); outcomes are manually judged. Author-reported: GPT-6 Astra's harm rate falls from 11.23% to 0.00% in simulation and from 15.38% to 0.00% on the real robot, and safe-success rate rises for every reported planner and environment pair. Residual harm remains for weaker planners (GPT-6 Luna, 12.68% in simulation; Grok 4.7, 38.46% on the real robot).

[Paper v1](https://arxiv.org/abs/2611.14115v1) · [Project](https://zhuqinfeng1999.github.io/LEASH/) · [Code](https://github.com/zhuqinfeng1999/LEASH)

### uni-robot-agent

**[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)** · 2026-11-01.

Jiarui Yuan et al. A modular harness connects model runtimes, tools, and robot backends through shared interfaces. Its reported open-model results use an out-of-the-box policy; support for future training does not imply a distillation experiment. The paper evaluates simulation and 19 real-world tasks and studies geometry, feedback, latency, and model capabilities. Source: [v1, §§2–6](https://arxiv.org/html/2611.01560v1).

### Astranomy

**[Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)** · Report · 2026-10-14.

Jenai Xuning Yang, Ashna Khetan, and Shun Zhang, NVIDIA. Compares direct action generation, a persistent Codex agent, and orchestration of a robot foundation model. On simulated RoboLab-120, the report gives 66.3%, 74.8%, and 66.5% respectively, with substantial latency and token-cost differences. Ablations examine action representation, geometry, context, and auxiliary tools. **Status:** October 14, 2026 research report labeled CoRL 2026 LBR; the reviewed page still marks arXiv forthcoming. Sources: [report](https://research.nvidia.com/labs/srl/projects/astranomy/), [implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native).

### EmbodiedEvo

**[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867)** · 2026-10-13.

Wenyi Li et al.; first submitted **2026-10-13**, reviewed **v2, 2026-10-14**. A coding agent accumulates executable Skills and diagnostic Lessons through physical feedback on one Playground scene per task, then freezes those artifacts for fresh agents acting in unseen scenes. Weights stay unchanged; the agent still runs in the control loop. This is inference-time skill and experience learning. Reported evidence is RoboDojo simulation. The repository BibTeX uses an earlier “Self-improving Coding Agents” title.

[Paper v2](https://arxiv.org/abs/2610.18867v2) · [Project](https://lab.einsia.ai/embodiedevo/) · [Code](https://github.com/Einsia/EmbodiedEvo)

### OpenRUA

**[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)** · 2026-10-01.

Zhaoyang Chu et al. A workspace exposes native ROS 2 documentation, terminal access, and starter tools. The agent writes its own perception and control programs rather than following a prescribed agent workflow. The paper evaluates CaP-Bench, LIBERO-PRO, and other simulation settings. “Zero-abstraction” is the authors' description of avoiding an extra agent-specific interface; ROS, robot controllers, and workspace documentation still provide structure. Sources: [§3 and evaluation protocol](https://arxiv.org/html/2610.02459v1), [repository](https://github.com/terminalworld/OpenRUA).

### Recursive Harness Distillation

**[Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)** · 2026-09-27.

Seungyeon Kim et al.; first submitted **2026-09-27**, v1. A stronger agent condenses robot-intervention experience into a reusable playbook for a lighter agent and refines it using the recipient's execution feedback. The playbook improves manipulation around a frozen VLA, with simulation and real-robot evaluations. **No model parameters are updated.**

[Paper v1](https://arxiv.org/abs/2609.33378v1) · [arXiv record](https://arxiv.org/abs/2609.33378)

### Agent as Policy

**[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541)** · 2026-09-11.

Mengzhao Jia et al. Frozen general-purpose coding agents interpret observations, write programs, command motion, and revise behavior from real outcomes. A client/server interface returns camera images, robot state, and execution errors. The controller handles inverse kinematics and motor execution; the agent governs task execution. Real YAM tasks include assembly, throwing, and bimanual towel folding. Saved procedures and action batching address repeated-task efficiency. Notes use [v4, §3–4](https://arxiv.org/html/2609.12541v4), revised November 18, rather than assuming the initial release has identical protocols.

**AGP-Accelerate — follow-up project report, reviewed 2026-12-04.** Mengzhao Jia and Meng Jiang (University of Notre Dame), Yang Lin (UC San Diego), and Xixin Zhang (UC San Diego / San Diego State University). The interface batches condition-checked action sequences, supplies aligned depth and reachable-pose guidance, reuses measured points until disturbed, and exposes compact `measure` / `run` tools. The authors report 2.2–4.9× lower mean completion times across five physical tasks using the same GPT-6 Astra settings, **among completed trials**. Optional scene reconstruction and cuRobo planning add whole-arm obstacle checks. This is an inference-time interface update to AGP, not a new model-training paper. Source: [author report, §§2–4](https://jill0001.github.io/blog/accelerating-robot-use-agents/), [announcement, 2026-12-03 Asia/Shanghai](https://x.com/JillJia6/status/2128259390763642980).

### Show-Harness

**[Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)** · 2026-09-09.

Yanzhe Chen et al. A compact semantic action space is mapped to robot actions by embodiment-specific interpreters. The same interface supports frozen frontier models and small-model supervised adaptation through native vocabulary, without a dedicated action head. GUMI provides a GUI for demonstrations. This is both an interface paper and an SFT reference. Recovery and perception components are part of the system, so results should not be attributed solely to the VLM. Source: [§3–5](https://arxiv.org/html/2609.10522v1).

## Distillation & Imitation

### RoboLesson

[RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/html/2612.50057v1) · v1, 2026-12-31 · reviewed 2027-01-02.

Rongkang Chen, Yuchen Kang et al. (XPENG Robotics and Peking University). RoboLesson uses simulation failures to select both practice scenes and decisions needing corrective supervision. Three rounds of adaptive supervised fine-tuning raised Qwen3.6-35B task success from 16.79% to 64.12% on the authors’ simulation suite.

### PodeRUA

[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/html/2612.45377v1) · v1, 2026-12-28 · reviewed 2027-01-01. [Project](https://chongyu-fan.netlify.app/posts/poderua/)

Chongyu Fan, Gaowen Liu, Ramana Rao Kompella and Sijia Liu (Michigan State University, Cisco and IBM Research). A 2B model writes Python that combines visual pointing with 3D offsets and motion tools. Task-specific code converts offline simulation rollouts into multi-turn supervised examples. The authors report 90.2% on 82 LIBERO tasks and 84.4% across three physical Franka tasks.

### LazyRUA

[LazyRUA: Why Plan Again When You Can Act?](https://arxiv.org/html/2612.42814v1) · v1, 2026-12-26 · reviewed 2027-01-01.

Waikit Xiu, Zhiwei Chen et al. (HKUST Guangzhou, HKU and collaborators). A controller trained on paired execution outcomes updates a frozen planner’s representation between calls. It checks local programs against fresh observations before requesting another plan. Across 400 paired LIBERO episodes it retained 355 of 359 baseline successes and cut planner calls by 26.3%.

### NavInOne

[NavInOne: Joint Capability Learning for Sequential Multi-Object Navigation](https://arxiv.org/html/2612.37792v1) · v1, 2026-12-22 · reviewed 2026-12-28.

Jing Zuo, Hongcan Xiao, Wanqi Yin and colleagues (BUPT, SenseTime Research, ACE Robotics and others). One multimodal model decomposes goals, predicts actions, interprets space and checks whether to stop. Supervised training updates the language model and projection while freezing the visual encoder. With the same data, budget and runtime, the shared model completes 11.40% of simulated LHPR-VLN-114 episodes versus 4.39% for four separately trained models (Table 4). The authors announce a future code and data release.

### Lento 1.0

[Preprint v2](https://arxiv.org/html/2612.18627v2), 2026-12-16 · reviewed 2026-12-19 · [Project](https://lento-1.github.io/) · [Code](https://github.com/RLinf/RPent/tree/dev/rpent-lento) · [Weights](https://huggingface.co/RLinf/Lento-1.0)

Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang and Jing Wei (equal contribution) and collaborators at Tsinghua University, Striding AI and Infinigence. The authors vary the available primitives and execution feedback. They report that missing operations limit which tasks the agent can express, while redundant calls make learning harder with limited data.

They fine-tune Qwen3.8-27B on roughly 6,600 closed-loop simulation trajectories without RL or physical demonstrations. The agent uses structured actions and feedback for semantic grounding, relative 3D motion and correction. The authors report 0.89 seconds per steady-state turn on a physical single-arm Franka with RUAInfer, excluding network transport. This timing includes the serving optimizations.

### On-Policy Distillation for Compact VLM Planners

**[On-Policy Distillation for Compact VLM Planners in Physical Harnesses](https://arxiv.org/abs/2612.03077)** · 2026-12-02.

Junhong Li et al. Successful teacher trajectories initialize the student with SFT. Fresh student rollouts then supply observation histories and response prefixes for teacher next-token targets, followed by student parameter updates. Perception, analytic motion, memory, and frozen VLA tools are shared. Evaluations cover LIBERO-PRO and a 700-case LIBERO-Plus subset; reported throughput is shared-request replay and excludes environment execution. The reviewed paper says code will be released, so no public implementation is asserted. Sources: [v1, §3 and evaluation](https://arxiv.org/html/2612.03077v1).

### Robo-MOPD

**[Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)** · 2026-11-23.

Xinxin Liu et al.; first submitted **2026-11-23**, v1. A generalist Qwen3.5-9B planner generates its own closed-loop simulator trajectories while frozen domain specialists provide token-level supervision. Perception tools and low-level executors remain frozen. Unlike offline teacher-trace SFT, this directly studies on-policy specialist consolidation across LIBERO-PRO and RoboCasa365. The method's simulator outcome is used for filtering, not as the distillation objective; online RL is a comparison baseline. The specialist teachers themselves originate from post-training.

[Paper v1](https://arxiv.org/html/2611.30997v1) · [arXiv record](https://arxiv.org/abs/2611.30997)

### EmbodyAgent

**[EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL](https://arxiv.org/abs/2611.26196)** · 2026-11-19.

Wei Dai et al. A black-box teacher produces successful think-then-code trajectories; SFT updates both vision and language parameters, followed by group-relative outcome RL with runtime-error penalties. The shared tool exposes observation and 7D actions rather than a manipulation-skill library. The paper reports 0/100 → 14/100 → 84/100 on held-out initial states of ten LIBERO Spatial tasks. These are familiar tasks with held-out states, not all-suite or unseen-task results. The text reports test evaluation after every RL round, so state separation alone does not establish untouched final model selection. No real-robot evaluation or public code link was established in the reviewed paper.

### Robo-Harness K1

**[Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation](https://arxiv.org/abs/2609.29389)** · 2026-09-24.

Zexi Li et al.; first submitted **2026-09-24**, reviewed **v2, 2026-11-24**. A perception-tool harness gives agents calibrated geometry, persistent visual anchors, and grasp candidates. It studies frozen frontier deployment and SFT of a Qwen3.5-9B student on successful Gemini tool-use trajectories, using language-side LoRA with a frozen vision encoder. Teacher and student share the harness. This work combines inference-time harness design and weight distillation. Simulation transfer and a small real Piper study are reported; frontier hardware results do not establish student hardware performance.

[Paper v2](https://arxiv.org/html/2609.29389v2) · [arXiv record](https://arxiv.org/abs/2609.29389)

### Guava

**[Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness](https://arxiv.org/abs/2606.18363)** · 2026-06-16.

Haowen Liu et al. The teacher and compact model share perception, reasoning, action, and execution-feedback interfaces. The reviewed v3 trains Qwen3.5-4B on GPT-5.4 trajectories, including perturbation/recovery branches, and describes subsequent GRPO in §2.3. Evaluations cover custom simulation tasks, real Franka manipulation, and external benchmark transfer. Its first arXiv version dates to June 16; these notes describe v3. The abstract and experiment section give different trajectory-count descriptions; consult §3.2 and the release README before quoting a count. Sources: [paper](https://arxiv.org/html/2606.18363v3), [release](https://github.com/hdacnw/guava-release).

### Physical Agent

**[Physical Agent: Learning Manipulation in the Native Distribution Retains Reasoning and In-Context Learning](https://physical-agent-project.github.io/)** · Project report.

Junxiao Xu, Rui Yan, and Ye Zhao. Qwen3.5-4B is trained on roughly 1,000 demonstrations converted into physical tool calls: single-turn SFT followed by history-conditioned SFT. Calls specify up to eight end-effector targets; reasoning is added by a teacher. The project reports 79.2% over 120 original-task rollouts and one-demonstration in-context gains from 44.8% to 56.2% over 105 rollouts on 21 tasks. **Evidence:** simulation only; real hardware and RL are future directions. The project marks paper/code forthcoming, while [model weights](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) are available. Source: [project, training and limitations sections](https://physical-agent-project.github.io/). Its supervision combines demonstration actions and teacher-provided reasoning; the project does not establish full frontier-generated action trajectories. Both RL and on-policy self-distillation are future directions.

### Ishan Nagpal's distillation study

**[Distilling GPT-6 Astra into Qwen3.5-4B for Agentic Robotics](https://www.ishannagpal.com/robot)** · Project report.

Uses uni-robot-agent in LIBERO, retaining 793 successful teacher episodes and 20,236 decisions for three-epoch full fine-tuning. On 40 unseen initial layouts, the report gives 0/40 for the base model, 9/40 for the student, and 31/40 for the teacher. The student solves no Spatial or Long scenes in that test. Separate visual probes find improvement in pointing but not grasp-state recognition. Multimodal-understanding SFT and RL are proposed next steps, not completed results. **Evidence:** simulation project report, not a verified formal paper or real-robot result. Source: [report and replayable runs](https://www.ishannagpal.com/robot).

## Reinforcement Learning

### Robota-PD

[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/html/2612.46308v1) · v1, 2026-12-29 · reviewed 2027-01-01. [Project](https://robota-ai.github.io/robota-pd/)

Peiran Wu, Yunze Liu et al. (NVIDIA). A frozen teacher with extra reasoning or simulator information guides online RL for a robot-use student. Under low reasoning effort, the Fast variant raises LIBERO success from 13.3% to 46.3% and zero-shot RoboDojo success from 17.7% to 29.3%. Both are simulation results.

### RUA-R1

[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/html/2612.41437v2) · v2, 2026-12-28 · reviewed 2026-12-31. [Project](https://rua-r1.github.io/) · [Code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) · [Model](https://huggingface.co/RLinf/RUA-R1)

Zhexuan Xu, Yuchen Yan et al. (Tsinghua University, Striding AI and Infinigence-AI). RUA-R1 trains Qwen3.8-27B with online RL across seven simulators without demonstrations. DAGPO handles asynchronous rollouts. The agent uses RGB-D perception tools and multi-step action chunks. The authors report a 57.3 average across nine simulation benchmarks and 41 successes in 50 zero-shot physical trials across four platforms, versus 40 for GPT-6 Astra.

### Native-RUA

[Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/html/2612.28879v1) · v1, 2026-12-17 · reviewed 2026-12-24. [Code](https://github.com/WZDTHU/NativeRUA) · [RoboDojo weights](https://huggingface.co/Good-Fellow/NativeRUA-9B-RoboDojo)

Zidong Wang, Bolun Wang, Zile Wang and colleagues (Riemann Dynamics, CUHK, SJTU, THU and NTU). Qwen3.5-9B writes Python subgoals and receives structured feedback after completion or motion anomalies. Continual pretraining and SFT precede online RL with consolidation SFT. Calibrated views turn 2D targets into 3D anchors. The authors report 51.3% success across all five RoboDojo dimensions in simulation. Separate checkpoints serve RoboDojo, RoboTwin and LIBERO. Physical dual-arm demonstrations show the runtime on hardware.

### PEAR-Go

[PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/html/2612.29072v1) · v1, 2026-12-17 · reviewed 2026-12-24. [Code](https://github.com/czg1225/PEAR-Go) · [Model](https://huggingface.co/Zigeng/PEAR-Go-27B-LIBERO) · [Data](https://huggingface.co/datasets/Zigeng/LIBERO-Atomic)

Zigeng Chen, Zhenxiong Tan, Ruonan Yu and Xinchao Wang (NUS). GRPO trains Qwen3.8-27B on short manipulation subtasks and discounts successful rollouts for reasoning beyond a per-turn allowance. The agent reads two camera views and arm state. It can drop images and reasoning from completed subtasks. LIBERO success was 76.5% with full context versus 73.4% for PEAR. Dropping context reduced mean context per turn from 18.5k to 10.8k tokens with 76.2% success. Training used 3k B200 GPU-hours versus 33k H100 GPU-hours for PEAR, so hardware differs.

### PyRUA-Coder 1.0

**[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)** · v1, 2026-12-10; reviewed 2026-12-12.

Ruiyang Si, Guodong Lv and Jiayu Huang (equal first authors), Daquan Zhou and collaborators; Peking University, NVIDIA, and Magenta Labs / Impossible Inc. Teacher distillation followed by simulation RL trains a 27B coding agent. Residual Contextual Reasoning preserves task context in code annotations. Evaluation includes five simulation benchmarks and an unseen physical dual-arm Franka setup. The [December 13 team post](https://x.com/DAGroupPKU/status/2131809657383801159) highlights local inference. The paper reports 0.91 s per LIBERO turn on a **48 GB RTX 4090** with segmentation and depth sharing the GPU. On the physical Franka setup, the authors report 7/10 goal-image stacking and 8/10 clutter-search successes. RoboTwin and RoboDojo comparison protocols differ from some published baselines. [v1 methods and evaluation](https://arxiv.org/html/2612.17172v1) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/). The [author announcement](https://x.com/RuiyangSi/status/2131082945016525004) says code is coming soon; a complete code/weight release was not verified.

### Phycoder

**[Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470)** · v1, 2026-12-09; reviewed 2026-12-11.

Xvyuan Liu, Honglin Zhang, Zhiheng Zheng and collaborators; Tsinghua University, Manifold AI, Zhongguancun Academy and Xi’an Jiaotong University. SPARK trains Qwen3.8-27B on all 40 LIBERO tasks from binary outcomes, without teacher demonstrations in the main run. Current views and execution receipts bound context; motion chunks, state-aligned credit assignment, balanced thought/action gradients and replay support RL. Authors report 75.0% LIBERO and 72.5% LIBERO-Plus success. The 3.1k GPU-hour claim is H100-equivalent compute normalized by BF16 throughput; appendix 81.35% uses a separate warm-started run. Evidence reviewed is simulation. [v1 methods](https://arxiv.org/html/2612.15470v1). The paper links a project and model, but release completeness was not verified.

### FlashRobo

**[FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning](https://xiyuanyang45.github.io/FlashRobo/)** · Technical report released 2026-12-04; project and implementation reviewed 2026-12-06.

Equal contributors Xiyuan Yang and Lingjie Chen (UIUC), and Pinxin Liu (University of Rochester), with collaborators at UT Austin, Meta, Stanford, UC Berkeley, Northwestern, and independent researchers; affiliations are listed in the [official repository](https://github.com/xiyuanyang45/FlashRobo). LoRA-based length-aware GRPO further trains Qwen3.8-27B-PEAR; successful groups receive a relative length penalty. A rollout-trained DFlash2 drafter and an NVFP4 tensor-parallel megakernel accelerate decoding. Simulation evaluations span LIBERO, LIBERO-Pro, RoboDojo, and RoboLab-120. Reported success at a 128k-token generation budget is 74.3%, 63.6%, 69.5%, and 33.3%, respectively. **Timing:** the project explicitly describes recorded episodes re-timed at measured 2× B300 decoding speeds, not live closed-loop measurements. The approximately 14× headline multiplies separately measured factors; it should not be presented as measured real-robot task speedup. [Report PDF](https://xiyuanyang45.github.io/FlashRobo/paper/FlashRobo.pdf) · [Author-linked models](https://huggingface.co/collections/DCTR/flashrobo-6b1224b4b49760f678db3fc1).

### Fast-RUA

**[Fast-RUA: Post-Training a Real-Time Robot-Use Agent](https://arxiv.org/abs/2612.06021)** · 2026-12-03.

Yanjiang Guo et al. Qwen3.8-27B operates through a persistent Python harness with perception and motion tools. Concise expert demonstrations from four simulators and visual question-answering examples supply SFT, followed by online outcome RL in LIBERO. The paper evaluates held-out RoboLab transfer and real Franka tasks. Its sub-second tool-call claim concerns model response latency, not complete task duration. This is the roboterax project by Yanjiang Guo and collaborators, separate from fast-rua/ORA. Sources: [v1, §3 and evaluation](https://arxiv.org/html/2612.06021v1); [Project](https://roboterax.github.io/Fast-RUA) · [Code](https://github.com/roboterax/Fast-RUA).

### InSync

**[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)** · 2026-12-01.

Junwei Yu et al. InSync trains the System 2 VLM while keeping the System 1 executor fixed. A training-only world-state verifier detects inconsistencies before and after execution; outcome and turn-level signals shape the policy-gradient objective. Experiments include EB-ALFRED, RoboLab-120, and transfer to EB-Habitat and different VLA/WAM executors. Privileged verifier state is not an inference input. The first arXiv submission is December 1 despite the later-looking identifier. Sources: [v1, §2 and evaluation](https://arxiv.org/html/2612.04415v1).

### Neso

**[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557)** · Technical report, first submitted 2026-12-01; v1 reviewed 2026-12-04.

MolinX Team. Core contributors include Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, Minghao Zhu, Bohan Hou, and Xin Li; contributor Siteng Huang posted the announcement. Qwen3.8-27B receives on-policy simulation RL with physical-progress credit, prerequisite-linked task curricula, and staged context annealing. Approximately 18K successful rollouts supervise Qwen3.5-4B before further RL. A Codex-based harness exposes camera/state observations and end-effector/gripper commands through MCP. The authors report 70.6% and 71.6% on LIBERO-Spatial for 27B and 4B. **Transfer evidence for 27B:** 60.0% on RoboDojo General Pick-up in dual-arm simulation; 12/40 successes across four physical OpenARM tasks. The reported approximately 1,000 H100-equivalent GPU-hours are a compute conversion from H20 training, not a measured H100 run.

Sources: [v1 methods, evaluation, and contributor list](https://arxiv.org/html/2612.02557v1), [official implementation](https://github.com/molinx-ai/Neso), [project](https://molinx.com/research/neso/index.html), [Siteng Huang's affiliation](https://kyonhuang.top/). Releases: [4B weights](https://huggingface.co/molinx-ai/Neso-4B), [27B weights](https://huggingface.co/molinx-ai/Neso-27B), [Neso-18K trajectories](https://huggingface.co/datasets/molinx-ai/Neso-18K).

### RoMA

**[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)** · 2026-11-30.

Siyuan Hu et al. The project describes coding-agent synthesis of 5,000 SAPIEN environments with executable success checks, followed by successful-trajectory SFT and GRPO. The policy combines images, camera calibration, robot state, and primitive actions. The same checks filter SFT trajectories and provide RL rewards. Evaluation includes transfer to LIBERO-Pro, RoboLab-120, and real hardware. Method notes are grounded in the [project's training section](https://vlm-as-policy.github.io/RoMA/); the arXiv record supplies paper metadata. Code/model release was not verified for this entry.

### RoboHarness-RL

**[RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation](https://arxiv.org/abs/2611.32016)** · 2026-11-24.

Liyang Li et al. LiteHarness builds on ORA perception and motion tools and retains compact summaries, failure records, and recent interactions. Successful teacher demonstrations initialize the VLM; subsequent multi-turn RL uses task outcomes. Only the VLM policy is optimized, while perception models and motion planners remain fixed. The Qwen3.5-9B study covers RoboTwin 2.0, randomized scenes, and LIBERO-PRO. Its reported evidence is simulation, not a demonstrated physical deployment. Sources: [v1, §3 and evaluation](https://arxiv.org/html/2611.32016v1); [Project](https://aim-uofa.github.io/RoboHarness-RL/).

### PEAR

**[Training Reasoning Models in Simulation to Natively Use Real Robots](https://arxiv.org/abs/2611.18562)** · 2026-11-13.

Jiaming Tang et al. PEAR is the Post-training Engine for Agentic Robotics. Robot-Use RL learns from binary simulator success without demonstration SFT. The reviewed algorithm uses GRPO-style group-normalized advantages with an asynchronous REINFORCE loss, score centering, and group filtering, rather than simply stock clipped GRPO. The policy generates reasoning and numerical arm actions without external perception or skill tools. Reported results include 74.4% on LIBERO and 18/30 successful real-robot trials. Simulation training progresses from LIBERO to RoboDojo; checkpoint and transfer conditions matter when comparing results. Sources: [method and training appendix](https://arxiv.org/html/2611.18562v1), [code](https://github.com/mit-han-lab/pear), [weights](https://huggingface.co/collections/mit-han-lab/pear).

### CaPtain

**[CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic](https://arxiv.org/abs/2610.40799)** · 2026-10-29.

Yijia Fan et al. Frontier-agent trajectories initialize the model with SFT; multi-turn RL uses a privileged simulator critic to assign credit to individual requests. The critic is removed at inference. The harness exposes low-level perception, measurement, and guarded motion, with execution receipts. The paper reports 55.4% after SFT and 73.8% after RL on held-out LIBERO, alongside perturbation and transfer evaluations. **Version:** these notes describe v2, revised 2026-12-01. The earlier title was *A Pipeline for Post-Training Code-as-Policy Robot Agents*; retain one entry for this arXiv identity. Sources: [§3–4](https://arxiv.org/html/2610.40799v2), [implementation](https://github.com/waltstephen/CaPtain).

### ZAP

**[Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics](https://arxiv.org/abs/2610.35817)** · 2026-10-26.

Benjamin Pikus et al. Zero-real Agent Policy first mines the base model's own successful simulation traces for SFT, then applies GRPO on simple simulated manipulation tasks. It uses neither frontier-teacher distillation nor real-world robot training data. The minimal interface specifies end-effector poses and gripper openings. The reviewed v1 reports 29/30 real bimanual YAM trials successful, matching Astra in the same harness. **Version:** method notes use [v1](https://arxiv.org/html/2610.35817v1), titled *Compositional Generalization in a Sim-Trained Robot Agent*. The current [v3 record](https://arxiv.org/abs/2610.35817v3) uses *Compositional Generalization for Agentic Robotics*. The [project](https://zero-real.github.io/) provides demonstrations and protocol details.

### CaP-X

**[CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435)** · 2026-03-23.

Max Fu et al. Includes CaP-Gym, CaP-Bench, CaP-Agent0, and CaP-RL. The framework studies API abstraction, execution feedback, multi-turn code generation, and skill synthesis. CaP-RL directly updates a coding model with GRPO on three simulated tasks. Training uses privileged state APIs; evaluation includes noisy perception APIs and real Franka cube tasks. This is an important earlier robot-code RL reference, with different observations and action abstractions from native visual-action RUAs. Source: [§2–5](https://arxiv.org/html/2603.22435v1).

## Benchmarks & Evaluation

### N-Bodied First Exam

[N-Bodied First Exam](https://umd-huang-lab.github.io/n-bodied-first-exam-page/) · benchmark project reviewed 2027-01-02.

Byeonghyun Pak, Chenrui Fan, Xirui Li, Furong Huang et al. (University of Maryland and collaborators). The benchmark varies how many agents control a fixed team of simulated robots and how they communicate. The project contrasts centralized control, direct messaging, a shared board and independent agents. The paper, GitHub and Hugging Face buttons were disabled at review.

### WEDex

[WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?](https://arxiv.org/html/2612.40532v1) · v1, 2026-12-24 · reviewed 2026-12-30. [Project](https://worldengine.ai/wedex/) · [Harness](https://github.com/worldEngineDev/WEDex-Harness)

Boqian Li, Changhao Song et al. (WorldEngine AI). Seven models use three camera views and state text to call localization, arm and hand tools on a real bimanual robot. The main evaluation covers 4,305 trials across 33 tasks at high reasoning effort. With the full harness, GPT-6.3 Astra solved 22 tasks at least once and five in all ten attempts.

### SkydivetoLab

[SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements](https://arxiv.org/html/2612.40507v1) · v1, 2026-12-24 · reviewed 2026-12-30. [Project](https://haochengwang23.github.io/SkydivetoLab/) · [Code and data](https://github.com/SII-ESILab/SkydivetoLab)

Haocheng Wang, Sha Zhang et al. (Shanghai Innovation Institute, CUHK and Fudan University). This simulator traces screen actions to lab robot motions and measurements, separating missed clicks from execution errors. Ten screen agents ran 200 trials across four robot and four software tasks. In 18 paired tube transfers, activating the named button raised successes from 10 to 17 compared with clicking the predicted location.

### Body-of-Thought

[Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning](https://arxiv.org/html/2612.37604v1) · v1, 2026-12-22 · reviewed 2026-12-28. [Project](https://jaraxxus-me.github.io/BoTBench/)

Bowen Li, Ziyong Ma, Yifan Lin and colleagues (CMU, University of Toronto, UC Berkeley and Fujitsu). BoTBench varies the tools and controller abstractions available to coding agents across 20 simulated humanoid task domains. The related robot-development system BoTSys uses feedback from a physical Unitree G1 to refine the simulation, revise programs and redeploy through ROS 2. The hardware loop allows repeated attempts.

### ARC-AGI-3D

[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/html/2612.28817v1) · v1, 2026-12-17 · reviewed 2026-12-24. [Project](https://www.cardinal-agi.com/benchmark/arc-agi-3d)

Haoyuan Chen, Shuo Liang, Hexin Wang and colleagues (InfRec, UCAS, SIAT and others). Paired prompts test how abstract goals affect execution on 48 simulated tasks with matched initial states. The high-level interface exposes navigation and pose-conditioned interaction. The best configuration solved 44 of 96 variants. The native interface exposes base, joint, gripper and sensor controls. Privileged replay solved all 48 fixed-start tasks, leaving autonomous native control open.

### RoboQuiz 1.0

[RoboQuiz 1.0: Towards General Physical Agents](https://arxiv.org/html/2612.25717v1) · preprint v1, 2026-12-16 · reviewed 2026-12-21 · [Project](https://roboquiz.github.io/) · [Code](https://github.com/roboquiz/roboquiz) · [Data](https://huggingface.co/datasets/roboquiz/roboquiz)

Xiaobao Wei, Weimin Ouyang, Bohua Zhang and colleagues (Peking University, UESTC, Beihang and others). The agency track builds on e²RUA. Five VLMs use camera views and measured state to choose poses and gripper commands through an Astra-derived interface. The additional tracks test foresight, simulated execution and hardware deployment. The authors report different rankings for the five policy families evaluated in both settings. The hardware cases were designed separately.

### RUABench

[RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents](https://arxiv.org/html/2612.25287v1) · preprint v1, 2026-12-15 · reviewed 2026-12-21 · [Project](https://ruabench.github.io/) · [Code](https://github.com/RLinf/RUABench)

Yixian Zhang, Peihong Wang, Shengbang Liu and collaborators (Tsinghua, Striding AI, Infinigence AI, Sharpa, Tencent Robotics X and others). Isaac Sim and Isaac Lab run the same dynamics with a paused clock or three live speeds. A non-blocking interface supports visual localization, motion planning and gripper or hand control. Monitoring camera age and simulator lag helps distinguish delayed decisions from simulator stalls.

### RoboRSIBench

[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/html/2612.25122v1) · preprint v1, 2026-12-15 · reviewed 2026-12-21 · [Project](https://scalelab-evolve.github.io/roborsibench.github.io)

Weiye Hu, Baijun Chen, Zhangzheng Tu and colleagues (Shanghai Jiao Tong University, Zhejiang University, NUS and others). Physics advances during reasoning. Each practiced task allows up to 6,000 control steps with progress feedback. The exam freezes accumulated experience and allows one attempt per held-out seed without verifier feedback, comparing both practice conditions with zero-shot execution.

### AA-Robotics v0.1

Artificial Analysis gives coding agents a physical arm and a goal for each of eight tabletop tasks. The [research preview](https://artificialanalysis.ai/articles/aa-robotics) awards partial credit. In its [December 12 update](https://x.com/ArtificialAnlys/status/2131542968603668871), the team reports a mean score of 96/100 for GPT-6.3 Astra versus 79 for GPT-6.2 Astra. The score cannot be interpreted as a task success percentage.

### e²RUA

**[Evaluating and Evolving Vision-Language Robot-Use Agents](https://arxiv.org/abs/2612.10501)** · December 7, 2026. Bohua Zhang, Weimin Ouyang and Yi Zhang (equal contribution) and collaborators from Peking University, UESTC, Carnegie Mellon, Beihang and Beijing Innovation Center of Humanoid Robotics.

Five models each face 391 simulated cases across 24 RoboDojo tasks, including visual, semantic and behavioral shifts and failure recovery. Diagnostic answers stay outside the controller context. A separate evaluator revises the harness around fixed model weights. [Methods and evaluation](https://arxiv.org/html/2612.10501v1) · [Project](https://bbbbhua1.github.io/e2RUA-page/). The [RoboQuiz repository](https://github.com/roboquiz/roboquiz) linked in the share builds on e²RUA for its Embodied Agency track. Full reproduction of the paper from this repository is unverified.

### The Vase Test

**[The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](https://arxiv.org/abs/2612.17223)** · v1, 2026-12-10; reviewed 2026-12-12.

Fred Defokue and Clément Hongler, EPFL. Nine models perform two short MuJoCo jobs under five prompt conditions (918 main runs). Unreachable scoring constraints raise damaged/doctored outcomes from 27/216 to 94/216; an explicit protection instruction lowers them to 6/162, with more abandonment. Final reports and direct questions are evaluated separately. These constructed simulation results do not establish physical deployment failure rates or that every shortcut was knowingly deceptive; all models recognized the test setting when asked. [v1 setup and limitations](https://arxiv.org/html/2612.17223v1) · [Code, data and analysis](https://github.com/freddefokue/vase-test). No separate project homepage was verified.

### Robot Daily Exam

**[Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352)** · v1, 2026-12-09; reviewed 2026-12-11.

Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu and Bolin Ding; Alibaba Token Foundry, Tencent and UCAS. Six simulated workplaces each contain ten workdays of asynchronous requests and simulated-user feedback. Physical state persists within each day; scenes and conversation reset overnight, while notes/control code remain. A common Codex harness compares motor-only and navigation/pose interfaces. Ground-truth physical verification is separate from dialogue-based scoring. The +13.2-point memory result concerns DeepSeek V4.1 Flash in the two-scene navigation ablation, not an all-model average. [v1 methods](https://arxiv.org/html/2612.15352v1) · [MIT code and evaluation packages](https://github.com/tapeo-ai/robot-daily-exam). Evidence is simulation, not ten reset-free real-robot days.

### Helpful, Honest, and Harmless Robots

**[Helpful, Honest, and Harmless Robots](https://alignment.anthropic.com/2026/hhh-robots/)** · institutional report, December 2026; reviewed 2026-12-07 following the [author announcement](https://x.com/loganmb_/status/2129675798286381083).

Logan Bhamidipaty and Lauren Robson (equal contribution), Shengrui Lyu, Kamal Ndousse; Anthropic Fellows Program, University of Edinburgh and Anthropic. Five Claude models face six scenarios, with 100 runs per model and condition. Text responses are compared with MuJoCo XLeRobot execution using camera feedback and oracle-backed skills; a separate four-model protocol uses low-level actions. The study reports perception failures, harmful compliance and false reports. **Limits:** deliberately elicited simulation failures are not deployment failure rates; elicitation differs across modalities, and model judges supply most labels. Methods, traces and videos are available; no code or dataset release link was found.

### AgentDexBench

**[AgentDexBench: Benchmarking language models on fine motor kitchen manipulation](https://x.com/CollinearAI/status/2128646504579821962)** · Collinear AI institutional X article, published 2026-12-04; full article read 2026-12-06.

The agent sets 30 position targets for a mobile single arm with a five-finger hand, observing stereo RGB without measured joint states or depth. Classical servos execute targets; simulation pauses between turns. Twenty-five kitchen tasks in a MuJoCo/MolmoSpaces scene score task completion only when the damage checks also pass. The authors report 14/100 passes for GPT-6.2 Astra and 8/100 for Claude Fable 5.2, with overlapping reported confidence intervals. Reference solutions were verified for 21/25 tasks; the article documents contact-model and cross-CPU replay limitations. **Evidence:** simulation report, not real hardware. The reviewed article provides no individually named contributors or verified standalone paper/code release; Collinear AI is the source organization.

### Code-as-Policy Deployment Audit

**[What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment](https://arxiv.org/abs/2612.02930)** · 2026-12-02.

Sajjad Pakdamansavoji. Twenty-one open-weight models are evaluated on four CaP-Gym Robosuite tasks. The study distinguishes executable-but-wrong programs from runtime errors and compares privileged, sensor, and retry interfaces. Changing API level also changes the available services and example context, so those results are not a pure perception ablation. The failure taxonomy and verified repairs are described as planned releases in the paper. Sources: [v1, §3 experimental setup and analysis](https://arxiv.org/html/2612.02930v1).

### RoboEscape

**[RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.02012)** · 2026-12-01.

Kaining Ying et al. Symbolic mechanism atoms define task dependencies and reference plans, and physical execution in Isaac Sim validates generated levels. A mobile manipulator explores rooms, handles clues, operates mechanisms, and exits. The study reports 560 scored attempts: all 11 models run on 20 single-room levels, while four models run on the full 100-level suite. Those model and level subsets must remain separate in comparisons. Sources: [v1, §3 and evaluation](https://arxiv.org/html/2612.02012v1); [Project](https://FudanCVL.github.io/robotics/roboescape/) · [Code](https://github.com/FudanCVL/roboescape).

### RoboMite

**[RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](https://arxiv.org/abs/2611.37041)** · 2026-11-27.

Shilin Ma et al. Seventeen task suites create dependencies between successive instructions in a shared scene. The data pipeline supplies 1,700 demonstrations with annotated atomic segments, and the evaluation varies agent harnesses, foundation models, and manipulation tools. Structured memory and privileged object poses are separate experimental factors. Results from the pose-privileged code executor should not be treated as sensor-only robot capability. Sources: [v1, §3 task design and evaluation](https://arxiv.org/html/2611.37041v1).

### LEAF

**[LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?](https://arxiv.org/abs/2611.36670)** · 2026-11-26.

Yuxiang Xie et al. Forty tasks contain controlled causes that require interaction to diagnose. A shared MCP interface supports different agent and robot harnesses, while evaluator-only information records failure and recovery events. The simulation protocol includes memory-free controls to distinguish retained experience from resampling gains. LEAF-Lite is a prompt-only harness derived from the study. Scores should retain the task instances, retry budget, and recovery category rather than collapsing all outcomes into one success rate. Sources: [v1, §3 benchmark and evaluation](https://arxiv.org/html/2611.36670v1); [Project](https://peter-cuhk.github.io/LEAF/).

### RoboDojo-Mirror

**[Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies](https://arxiv.org/abs/2611.33010)** · 2026-11-24.

Xuanchen Liu et al. The benchmark holds tasks, checkpoints, and interfaces fixed while comparing mirror-free, single-mirror, dual-mirror, and mirrored-tabletop conditions. Geometrically matched non-reflective panels help distinguish reflection failures from obstacle collisions. Simulation includes GPT-6 Astra alongside learned policies; the reported real-robot experiments concern π₀.₅ and FastWAM, not a demonstrated real-robot RUA result. Sources: [v1, §3 protocol and evaluation](https://arxiv.org/html/2611.33010v1).

### ICLWorld

**[ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds](https://arxiv.org/abs/2611.32649)** · 2026-11-24.

Qingle Liu et al. Tasks combine a goal, an arbitrary rule, an interactive environment, and a final-state verifier. UIverse exposes both digital and physical environments through a common interface. The benchmark includes 30 environments, 160 tasks, and rule variants with resampling and transfer conditions. Demonstration comprehension, rule-question accuracy, and closed-loop task completion are distinct measurements; the robot-use evaluation is not interchangeable with the computer-use score. Sources: [v1, §3 benchmark and protocol](https://arxiv.org/html/2611.32649v1); [Project](https://iclworld.github.io) · [Code](https://github.com/ICLWorld/ICLWorld).

### RUIBench

**[RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115)** · 2026-11-23.

Yanzhe Chen et al. RUIKit varies action abstraction and interaction form while sharing perception and control. RUIBench supplies 30 tasks across five suites with fixed development/test missions. Evaluation separates physical outcomes from agents’ completion claims and models reasoning delay in dynamic scenes. The paper includes frozen frontier agents, a fine-tuned small model, and real-robot interface experiments. Source: [v1, §§3–5](https://arxiv.org/html/2611.31115v1).

### RobotWorld

**[RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments](https://arxiv.org/abs/2610.10409)** · 2026-10-07.

Zhiqin Yang et al. A common interaction protocol connects agents to heterogeneous robot environments, preserving task-specific observations, action semantics, controller assistance, and budgets. Agents alternate analysis and execution; evaluator-only state stays outside their tools. The benchmark measures task outcomes and resource use across 84 tasks. Results depend on each task’s interface contract, and the live project leaderboard can differ from the paper snapshot. Source: [v1, §§3–5](https://arxiv.org/html/2610.10409v1).

## Foundations & Related Work

### Closed-Loop Drivers

[Frontier Models are Strong Closed-Loop Drivers](https://arxiv.org/html/2612.37685v1) · v1, 2026-12-22 · reviewed 2026-12-28.

Liangyu Zhong, Joachim Sicking, Yi Wang, Fabian Hueger and Hanno Gottschalk (TU Berlin, CARIAD and University of Stuttgart). Adjacent driving research. General VLMs choose target speeds and paths from visual observations and route instructions in CARLA. Bench2Drive and Fail2Drive test models without driving-specific fine-tuning. Swapping paths and speeds with SimLingo links the collision advantage of GPT-6.2-Sol mainly to speed selection. Prolonged waiting can still prevent route completion.

### Embodied Agent Harnesses

[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/html/2612.33998v1) · v1, 2026-12-21 · reviewed 2026-12-28. [Reading list and survey guide](https://github.com/xiarunyang/awesome-Rua-Harness)

Runyang Xia, Ziyi Zhang, Zihan Zhang and colleagues (Southeast University, CAS Institute of Automation and others). This survey organizes embodied runtimes around grounding actions, maintaining execution across time and reusing experience. The authors compare perception and action interfaces, recovery and memory across simulated and physical systems. The companion repository includes a paper list and evaluation notes. This entry summarizes a survey.

### ELLMER ROS 2

[Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments](https://arxiv.org/html/2612.26796v1) · v1, 2026-12-16 · reviewed 2026-12-22.

Aydin Saberi, Maryam Hosseini and Arash Mohammadi (Concordia University). Adjacent code execution. GPT-4o retrieves motion primitives and generates Python for ROS 2. Hardware acknowledgments gate execution. The runtime resolves vision targets and uses force feedback during pouring on a Kinova arm. The paper evaluates generated programs on 80 language queries. Those checks do not establish physical task success. The preliminary pouring trial count is unspecified in v1.

### Explicit Intelligence

[Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/html/2612.26639v1) · v1, 2026-12-16 · reviewed 2026-12-22.

Jianfei Guo, Yufeng Jin, Weiran Liao and colleagues (Chaser Robotics). Adjacent robot development. Coding agents refine statecharts offline in a digital twin. The deployed robot runs compiled skills without LLM inference. Each skill adjusts motion locally while a visual monitor triggers recovery branches. The authors demonstrate shelf picking on a physical mobile manipulator. The 19-subtask table-setting example runs in a kitchen twin.

### Closed-Loop Symbolic Cost Learning

[Closed-Loop Symbolic Cost Learning for Bimanual Trajectory Optimization](https://arxiv.org/html/2612.18632v1) · preprint v1, 2026-12-11 · reviewed 2026-12-19. Alinjar Dan, Iryna Hurova, Karl Kruusamäe and Arun Kumar Singh at the University of Tartu.

**Adjacent robot development.** GPT-Astra writes symbolic cost functions and uses rollout feedback to revise them while the controller and cross-entropy method planner stay fixed. The authors freeze the cost before held-out evaluation. Box lifting, pushing and handover are tested in MuJoCo. The planner runs without an LLM at deployment.

### CodeScaff

[CodeScaff](https://arxiv.org/html/2612.16912v2) · preprint v2, 2026-12-11 · reviewed 2026-12-18. Jinhe Tang, Yuhao Wei, Ruixiao Dai, Yanan Zhou and Weiming Zhi at the University of Sydney. [Project](https://aus.bot/research/CodeScaff/) · [Code](https://github.com/123qwedsa123/CodeScaff)

**Adjacent robot development.** A teacher starts from intermediate program states and imitates program actions when a critic prefers them. Across ten randomized simulation tasks, the authors report 95.9% mean success for RL teachers and 21.9% for the original programs. Teachers provide demonstrations and corrections to visuomotor students. Those students run independently on a mobile dual-arm robot across six tasks without further training.

### Hy-Embodied-Apexio-1.0

Weijie Zhou, Yuyang Zhang, Zibo Zhang and collaborators at Tencent Robotics X, Futian Laboratory and the Tencent Hy Team. [December 8 preprint, v1](https://arxiv.org/html/2612.13810v1) · [Official implementation](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [S checkpoint](https://huggingface.co/tencent/Hy-Embodied-Apexio-1.0-s-hy05).

**Adjacent hierarchical control.** The team jointly pretrains a goal encoder and a continuous perception and action model on human and robot data. Progress and prediction errors can wake a higher-level VLM to revise the goal. In the physical four-round experiment (§5), event-triggered GPT-6 Astra and five-second polling each succeeded in 19 of 20 trials. The authors report approximately 74% fewer high-level input tokens per minute with event triggering. This measure covers only the planner input. RoboTwin 2.0 manipulation results are simulated.

Language planning, executable robot control, reusable skills, and robot-dev agents.

**Attention snapshot: 2026-12-03.** **C** = citations in the linked OpenAlex record; **HF** = upvotes displayed on the Hugging Face paper page; **X** = views on one linked original announcement. [Metric sources and coverage](ATTENTION.md).

### 2026: recent robot-use and robot-dev work

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2026-12-03 | [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252) | **Robot development.** Coding agents revise demonstration generators, data, and training recipes using student-policy failures. | Not verified |
| 2026-12-03 | [Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648) | **Harness diagnostics.** Evidence-checked trajectory reports identify failures for subsequent harness improvement. | Not verified |
| 2026-12-02 | [Cléo: From Robot-Use To Robot-Dev Agents](https://cleo.blog/) | **Project report; robot development.** Builds simulation, generates teacher data, trains a separate reactive policy, and iterates using rollout failures. The frontier agent runs during development; the deployed student controls the robot. | [X: 84,267](https://x.com/junyi42/status/2127845681163599947) |
| 2026-12-01 | [RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957) | **Robot-dev benchmark.** Coding agents reconstruct simulation assets that must load, remain stable, and support robot interaction. | Not verified |
| 2026-11-30 | [RoMA](https://arxiv.org/abs/2611.41797) | **RUA environment scaling.** Generated simulation environments supply training tasks for a robot-use policy. | [HF: 9](https://huggingface.co/papers/2611.41797) |
| 2026-11-30 | [Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846) | **Harness development.** A coding agent trains stage-specific skills and localizers for a frozen VLM to use at deployment. | Not verified |
| 2026-11-28 | [Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision](https://arxiv.org/abs/2611.38632) | **Tactile program synthesis.** A human demonstration and contact priors guide locally executable supervision without runtime model calls. | Not verified |
| 2026-11-27 | [Structuring Robotic Harnesses Through Adversarial and Collaborative Play](https://arxiv.org/abs/2611.37676) | **Code-policy refinement.** Adversarial scene variations and collaborative tasks improve frozen programs before deployment. | Not verified |
| 2026-11-27 | [Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents](https://arxiv.org/abs/2611.36808) | **Executable world models.** Agents develop code worlds and certified subgoal checks; the resulting programs execute without language-model calls. | Not verified |
| 2026-11-24 | [PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents](https://arxiv.org/abs/2611.33144) | **Dexterous program synthesis.** Coding agents explore and refine bimanual programs in simulation for model-free deployment. | Not verified |
| 2026-11-13 | [PEAR / Robot-Use RL](https://arxiv.org/abs/2611.18562) | **RUA post-training.** Reward-based training updates the agent itself; see the RL section for method details. | [X: 121,321](https://x.com/jmtang42/status/2121303649976455502) |
| 2026-10-29 | [Gym-Anything for Robotics: Scaling physical simulations with digital agents](https://arxiv.org/abs/2610.40565) | **Environment and data construction.** Coding agents build and audit simulation environments for agent evaluation and policy learning. Its RoboWorld differs from the 84-task RobotWorld benchmark. | Not verified |
| 2026-10-16 | [HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World](https://arxiv.org/abs/2610.23479v3) | **Robot-use harness.** Reviewed v3 uses a shared Python interface and 14 generic tools across simulation and real robots. | [HF: 54](https://huggingface.co/papers/2610.23479) |
| 2026-06-30 | [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272) | **Reusable robot skills.** Repairs executable robot programs from feedback and retains validated skills in an external library. | [HF: 23](https://huggingface.co/papers/2607.00272) |
| 2026-06-18 | [ENPIRE: Agentic Robot Policy Self-Improvement in the Real World](https://arxiv.org/abs/2606.19980) | **Robot development.** Agents manage physical evaluation and policy-improvement loops, including resets, verification, and training changes. | [HF: 14](https://huggingface.co/papers/2606.19980) |
| 2026-06-17 | [Playful Agentic Robot Learning (RATs)](https://arxiv.org/abs/2606.19419) | **Exploration and skill memory.** Invents play tasks, revises code through feedback, and accumulates skills for downstream tasks without gradient updates. | [HF: 48](https://huggingface.co/papers/2606.19419) |
| 2026-06-15 | [RHO: Your Coding Agent is Secretly a Roboticist](https://arxiv.org/abs/2606.16458) | **Robot development.** Improves multi-file policy repositories using execution and reward feedback. Abstract-screened; detailed methods not reviewed here. | Not verified |

### Notes on recent additions

#### Agentic Data Curation

**[Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252)** · 2026-12-03.

Xinyue Zhu et al. A coding agent writes privileged teacher code, generates demonstrations, trains a separate student, and revises the pipeline after evaluation. The agent uses a sandbox with explicit compute and evaluation budgets. The study spans 25 tasks on nine benchmarks and several student architectures, including vision-language-action models. Its reported 98.0% average concerns eleven single tasks, not all 25; some simulated policies also receive zero-shot physical transfer tests. Source: [v1, §3 and evaluation](https://arxiv.org/html/2612.06252v1).

#### Evidence-Grounded Trajectory Diagnosis

**[Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648)** · 2026-12-03.

Sida He et al. A four-stage workflow preserves physical events, separates observations from causal claims, and verifies the final report against fixed execution evidence. Evaluation covers 193 failed RoboCasa365 trajectories from 44 tasks, with diagnosis development and validation separated from formal collection. Coverage is judged using AI review and reference events. The measured output is a diagnostic report; the study does not establish an end-to-end gain from autonomously updating the robot policy. Source: [v1, workflow and experimental protocol](https://arxiv.org/html/2612.05648v1).

#### RoboSimReady

**[RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957)** · 2026-12-01.

Bingxuan Li et al. Three tracks cover scene, object, and demonstration Real2Sim across MuJoCo and Isaac Sim. Agents receive real observation packages and create native simulator assets under fixed wall-clock budgets. Deterministic physical checks and robot interaction tests assess readiness, separately from visual reconstruction fidelity. This evaluates environment-building agents, not runtime robot-control performance. Source: [v1, task definitions, sandbox, and evaluation](https://arxiv.org/html/2612.00957v1).

#### Harness²

**[Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846)** · 2026-11-30.

Zekai Li et al. An outer coding-agent harness builds an inner VLM harness in simulation. It decides which stages need learned VLA skills, visual localizers, or scripts, runs their training pipelines, and repairs failed stages. The deployed inner VLM remains frozen but calls the learned tools and checks new observations. Eight fine-grained RoboDojo tasks and two physical insertion tasks provide evidence. Tool training and agent-weight training are different here. Source: [v2, §3 and evaluation](https://arxiv.org/html/2611.41846v2).

#### Code as Tactile Supervisor

**[Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision](https://arxiv.org/abs/2611.38632)** · 2026-11-28.

Zhuoran Li et al. CaTS adapts one human RGB-D demonstration into a stage plan, then synthesizes contact supervisors using physics-grounded tactile patterns. The compiled program evaluates live tactile feedback, bounded adjustments, and stage transitions locally. Six physical and twenty simulated tasks support the evaluation. Demonstration-conditioned program construction does not by itself imply SFT of the agent; the foundation model is absent from the execution loop. Source: [v1, §3 and evaluation](https://arxiv.org/html/2611.38632v1).

#### RALLY

**[Structuring Robotic Harnesses Through Adversarial and Collaborative Play](https://arxiv.org/abs/2611.37676)** · 2026-11-27.

Hanjun Yoo et al. Alice reads an existing harness agent Bob’s code and execution traces, then proposes task-preserving perturbations or related tasks for further refinement. Bob updates the program, and the final code policy is frozen at deployment. The study uses LIBERO refinement, perturbed simulation benchmarks, cross-task transfer, and physical trials. This is external program development rather than reinforcement learning of the language-model weights. Source: [v1, §3 and evaluation](https://arxiv.org/html/2611.37676v1).

#### Predictive Code Worlds

**[Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents](https://arxiv.org/abs/2611.36808)** · 2026-11-27.

Ge Wang et al. The agent writes measured scene facts, action effects, and progress checks into a code world, then builds the task policy on that representation. Fault injection certifies which subgoal predictions may trigger rollback. Development uses separate seeds from held-out evaluation on LIBERO-PRO, Robosuite, and BEHAVIOR-1K. The deployment artifact is a program with no language model in the loop, so this is a code-policy development reference rather than agent-weight post-training. Source: [v1, §3 and evaluation](https://arxiv.org/html/2611.36808v1).

#### PyRUA-Dex

**[PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents](https://arxiv.org/abs/2611.33144)** · 2026-11-24.

Feixiang Ruan et al. Parallel coding agents explore task programs, and another agent condenses successful attempts into a task library and one program. Refinement improves robustness over randomized layouts. The deployed program reads sensor observations and executes without language-model calls. Bench2Dex, DexJoCo, and real bimanual dexterous tasks provide evidence. The paper’s program distillation does not establish teacher-to-student model-weight transfer. Source: [v1, §3 and evaluation](https://arxiv.org/html/2611.33144v1).

### 2022–2024: foundations

| First release | Work | Connection to RUA | Observed attention |
| --- | --- | --- | --- |
| 2024 | [ReKep](https://arxiv.org/abs/2409.01652) | **Constraint-based control.** Turns language and visual keypoints into executable geometric constraints solved in a perception-action loop. | [C: 578](https://openalex.org/W4402955063) |
| 2023 | [Eureka](https://arxiv.org/abs/2310.12931) | **Robot development.** Generates and improves reward code used to train a separate RL controller. | [C: 1,111](https://openalex.org/W4387839203) · [HF: 26](https://huggingface.co/papers/2310.12931) |
| 2023 | [VoxPoser](https://arxiv.org/abs/2307.05973) | **Geometric grounding.** Composes 3D value maps with language-model code and uses a motion planner for execution. | [C: 1,439](https://openalex.org/W4384264726) · [HF: 4](https://huggingface.co/papers/2307.05973) |
| 2023 | [Voyager](https://arxiv.org/abs/2305.16291) | **Skill memory; Minecraft.** Accumulates executable skills through feedback without updating the LLM; a virtual-world precursor to robot skill libraries. | [C: 4,424](https://openalex.org/W4378505261) · [HF: 13](https://huggingface.co/papers/2305.16291) |
| 2022 | [Code as Policies](https://arxiv.org/abs/2209.07753) | **Executable control.** Generates programs composing perception and control APIs, including feedback loops. | [C: 2,733](https://openalex.org/W4383097638) · [HF: 1](https://huggingface.co/papers/2209.07753) |
| 2022 | [Inner Monologue](https://arxiv.org/abs/2207.05608) | **Feedback planning.** Feeds scene descriptions and success feedback back into language planning. | [C: 1,983](https://openalex.org/W4285428875) |
| 2022 | [SayCan: Do As I Can, Not As I Say](https://arxiv.org/abs/2204.01691) | **Skill planning.** Grounds language-level skill selection in learned affordances. | [C: 4,155](https://openalex.org/W4224912544) · [HF: 1](https://huggingface.co/papers/2204.01691) |

## Resources

### RoboAReaL

[RoboAReaL](https://github.com/shutongliu-dev/RoboAReaL) · software reviewed 2026-12-31.

Shutong Liu (personal project). RoboAReaL lets agents branch simulated rollouts at tool boundaries by saving simulator, controller and agent state. The shared prefix is masked from the loss. In two LIBERO bowl-transfer runs with Qwen3.5-4B and 36 LoRA updates, held-out successes changed from 32 to 42 and 41 to 42 out of 68. Large-scale training remains unverified.

### Hebbian RUA

In [December 12 field notes](https://x.com/brandon1/status/2131642129026015297), Brandon Ong reports that GPT-6.3 Astra made calibration marks without prompting before drawing and judged completion on short tasks. These qualitative observations provide no controlled success rate. The December 20 toolkit update was announced as a future release.

**[Introducing Hebbian RUA](https://hebbianrobotics.com/blog/introducing-hebbian-rua/)** · Brandon Ong, public-beta report 2026-11-16; reviewed 2026-12-11 following a December 9 hackathon recap.

Hebbian Robotics, cofounded by Brandon Ong and Kingston Kuan. Agents observe and submit typed jobs; compilation and runtime checks precede execution against measured arm state, and fresh observations close the loop. Public MIT code includes Python/TypeScript/Rust SDKs, SO-101 hardware and MuJoCo support. [Ivan Leo’s event report](https://x.com/ivanleomk/status/2130653795424374879) describes Hebbian Robotics × Google DeepMind participants using Gemini 4 and real SO-101 arms without custom policy training. These are physical demonstrations, not controlled success-rate measurements or a new toolkit release. [Code](https://github.com/Hebbian-Robotics/rua) · [Company and founders](https://www.ycombinator.com/companies/hebbian-robotics).

### HUD rua direct-control interface

**[Toward A Standardized Interface for Direct Robot Control](https://rua.hud.ai/blog/direct-control)** · software / project report, 2026-12-04; reviewed 2026-12-09 following the December 8 (Asia/Shanghai) X announcement.

The rua team, HUD; individual contributors are not named in the report. A single `move` tool takes timed body-part keyframes; interpolation and a shared timeline coordinate path and speed. Embodiment descriptions supply action spaces and limits, while execution returns camera/state observations. This is an inference-time interface, not a new SFT/RL model. The public examples and traces support simulation use; no real-robot result is established here. Contract-level checks do not provide a general reach/collision guarantee. [Apache-2.0 code](https://github.com/hud-evals/rua) · [Interface guide](https://docs.rua.hud.ai/guides/direct-control).

### Agentic Policies: A Tutorial

**[Agentic Policies: A Tutorial](https://arxiv.org/abs/2612.06301)** · 2026-12-03.

Benjamin A. Christie, Simon Stepputtis, and Dylan P. Losey. The tutorial formalizes an off-the-shelf model plus a tools, prompt, and runtime harness. It develops a minimal simulated Push-T implementation and extends it to physical grounding, external memory, and safety-oriented design. The model is not trained on the robot or task. Its interactive website and examples are instructional resources, not a matched leaderboard comparison. Sources: [v1 tutorial](https://arxiv.org/pdf/2612.06301v1), [interactive website](https://agenticpolicies.org), [implementation](https://github.com/VT-Collab/agentic-tutorial/blob/main/agentic_policy.py).

## Reading the evidence

- **Task success is protocol-specific.** LIBERO Spatial on 100 initial states, four-suite LIBERO, custom pick-and-place, and 30 real-robot trials measure different things.
- **Training-free refers to a component.** A frozen VLM may depend on pretrained perception, learned skills, or substantial controller engineering.
- **Simulation-only training is distinct from simulation-only evaluation.** Physical Agent and Nagpal's study currently report the latter; several other entries report real-robot transfer.
- **Interface granularity matters.** Semantic skills, geometric motion primitives, native ROS programs, and direct 7D actions expose different problems to the model.
- **Publication status and chronology matter.** Blog releases, LBR reports, preprints, and full conference papers should not be conflated. A first-submission date does not establish priority for components added in a later revision.
