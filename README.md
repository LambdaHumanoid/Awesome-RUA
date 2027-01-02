# Awesome RUA

A curated collection of **Robot-Use Agents**: language and vision-language agents that observe, reason, execute robot actions through tools or code, and use feedback to continue.

[Research notes](PAPERS.md) · [X posts & discussions](POSTS.md) · [Contribute](CONTRIBUTING.md)

In [Phillip Isola's framing](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html), an agent uses a robot as a tool, much as a computer-use agent uses a computer. This list covers simulation and real robots, with earlier planning and code-as-policy work as foundations.

![A typical robot-use loop: an LLM/VLM agent issues actions, tool calls, or programs through a robot interface; execution on a real or simulated robot returns images, state, and feedback to the agent.](figures/rua-pipeline.svg)

**A typical RUA runtime loop.** The agent uses observations and execution feedback to choose its next request; the runtime and robot controller execute it. This loop covers frozen and post-trained agents. [Diagram sources and interface variants](figures/README.md).

## Contents

- [Inference-time Agents](#inference-time-agents)
- [Distillation & Imitation](#distillation--imitation)
- [Reinforcement Learning](#reinforcement-learning)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Foundations & Related Work](#foundations--related-work)
- [Resources](#resources)
- [Contributing](#contributing)

## Organization

| Method family | Organizing principle | Examples |
| --- | --- | --- |
| Inference-time Agents | Improve robot use through interfaces, reasoning, context, memory, or executable skills while keeping agent weights fixed. | OpenRUA, Agent as Policy, uni-robot-agent, JustRUA |
| Distillation & Imitation | Transfer teacher behavior, reasoning, or demonstrations into agent weights. | Physical Agent, EmbodyAgent, Guava |
| Reinforcement Learning | Improve the agent using rewards from its own interactions, with or without an SFT initialization. | PEAR, ZAP, CaPtain, RoMA |

## Inference-time Agents

Frozen-agent methods, including harness design and experience stored in context or external skills. Show-Harness also studies supervised adaptation.

- **[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935)** (2026-12-30). ReflexWAM handles routine manipulation while a slower VLM branch handles recovery and precision.

- **[Instant-RUA: Less Reasoning through Skill and Program Reuse](https://arxiv.org/abs/2612.46283)** (2026-12-29). Instant-RUA reuses skills and programs and returns to planning when local repair fails. [Project](https://chenkangjie1123.github.io/Instant-RUA/) · [Code](https://github.com/chenkangjie1123/Instant-RUA)

- **[SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control](https://arxiv.org/abs/2612.43622)** (2026-12-27). A coding agent uses physical trials and instrument feedback to revise precision manipulation and force-control skills. [Project](https://sage-physicalai.github.io/sage-phyrua/)

- **[RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves](https://arxiv.org/abs/2612.43061)** (2026-12-26). An agent builds a simulator from initial images and rehearses perturbations to write checks and repairs for a fresh execution agent. [Project](https://rua-rsi.github.io/) · [Code](https://github.com/RUA-RSI/RUA-RSI)

- **[Dive2Sky: Onboard Closure for Agent-Operated Aerial Manipulation](https://arxiv.org/abs/2612.42826)** (2026-12-26). An agent requests a skill at an image pixel while an aerial controller tracks the target, checks rotor clearance and verifies the outcome.

- **[Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents](https://arxiv.org/abs/2612.41662)** (2026-12-25). A frozen Astra planner retains successful Python workflows separately from failure diagnoses and recomputes tool parameters for each scene. [Project](https://upstream001.github.io/Uni-MemRSI-page/)

- **[ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](https://arxiv.org/abs/2612.41434)** (2026-12-24). ProDigi writes and tests control code before planning one second of motion at a time for 57 joints from images and joint feedback.

- **[GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.41331)** (2026-12-24). A frozen GPT-6.2-Sol uses local reachability and deviation checks to diagnose stalled motions and preserve earlier progress.

- **[When Should Robot-Use Agents Forget?](https://arxiv.org/abs/2612.41181)** (2026-12-24). Anchor Preemption stops motion and clears stale dialogue when visual evidence indicates a lost grasp.

- **[LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1](https://arxiv.org/abs/2612.40549)** (2026-12-24). A coding agent revises a program that coordinates two simulated mobile manipulators dressing a seated manikin.

- **[STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model](https://arxiv.org/abs/2612.40330)** (2026-12-24). Astra uses RGB and robot state to align a real gripper before a scripted skill removes a motherboard component. [Project](https://stars-disassembly.github.io/) · [Code](https://github.com/STARS-Disassembly/STARS)

- **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306)** (2026-12-23). An off-the-shelf coding agent builds a world model online, moves the camera to resolve uncertainty and rehearses motions before execution. [Project](https://wuro-ai.github.io/WorldRUA/) · [Code](https://github.com/WURO-AI/WorldRUA)

- **[Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation](https://arxiv.org/abs/2612.39037)** (2026-12-23). SKIM selects images, plans, feedback and memories separately for a frozen manipulation agent. [Code](https://github.com/RLinf/RPent/tree/dev/rpent-skim)

- **[StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents](https://arxiv.org/abs/2612.37232)** (2026-12-22). The controller tracks which requests the moving arm can still complete while the model is answering and steers to keep them reachable. [Code](https://github.com/mikamikasuki/StreamingRUA)

- **[A Recursive Self-Improving Harness for Training-Free Generalist Navigation](https://arxiv.org/abs/2612.34244)** (2026-12-21). A frozen VLM chooses navigation tools using spatial evidence, current progress and past tool outcomes.

- **[Embodied Interaction Harness: A Real-Time Runtime for Multimodal Human-Robot Interaction](https://arxiv.org/abs/2612.34237)** (2026-12-21). A streaming language model coordinates speech and gestures while a slower model updates interaction context.

- **[HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks](https://arxiv.org/abs/2612.29099)** (2026-12-17). A frozen VLM maintains scene and grasp geometry in code and checks candidate motions before execution.

- **[PyRUA-Duplex](https://dagroup-pku.github.io/pyrua-duplex/)** (2026-12-17, project report). A streaming runtime executes complete Python statements as they arrive and interrupts motion when a spoken goal changes. Simulation benchmarks and dual-arm Franka demos. [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Duplex)

- **[Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents](https://arxiv.org/abs/2612.27860)** (2026-12-17). A frozen VLM compares observed outcomes with intended effects and saves strategies for later attempts.

- **[Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation](https://arxiv.org/abs/2612.28129)** (2026-12-17). A VLM uses a global map and recent decisions to choose between remembered targets and unexplored areas. [Project](https://starhu215.github.io/LoopNav_page/) · [Code](https://github.com/StarHu215/LoopNav_code)

- **[StreamRUA: Full-Duplex Streaming Robot-Use Agents](https://arxiv.org/abs/2612.26902)** (2026-12-16). The runtime streams robot commands and checks each against live 3D tracks and robot state just before execution. [Project](https://synsis.github.io/StreamRUA/) · [Code](https://github.com/synsis/StreamRUA)

- **[Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation](https://arxiv.org/abs/2612.26742)** (2026-12-16). Astra uses past observations to delegate subgoals to a frozen GroundSG VLA and intervenes when needed. [Project](https://legend717.github.io/astra-guide-vla-website/)

- **[SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation](https://arxiv.org/abs/2612.25417)** (2026-12-15). A coding agent turns unexpected grasp outcomes into reusable skills for unfolding real T-shirts. [Project](https://whiteeurya.github.io/SkillGEM/) · [Prompts and skills](https://github.com/WhiteEurya/SkillGEM)
- **[Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks](https://arxiv.org/abs/2612.20497)** (2026-12-13). A frozen agent calls MCP tools for mapping, recall, object search and route following in Habitat-Sim. [Code](https://github.com/leilegelei1/nav-rua)

- **[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/abs/2612.20074)** (2026-12-12). An agent builds its own in-context demonstration from completed steps in prior attempts, including failed episodes. Simulation and Franka Panda tests. [Project](https://ai-nuts.github.io/self-shot/) · [Code](https://github.com/ai-nuts/self-shot-code)

- **[Understanding Active Perception in MLLM-Based Robot Policies](https://arxiv.org/abs/2612.20083)** (2026-12-12). A frozen model chooses whether to request another view or act. Simulation compares full-state rendering with RGB-D reconstruction. [Project](https://cownowan.github.io/mllm-active-perception/)

- **[ReCaP: Resumable Code as Policy with On-Demand LLM Recovery](https://arxiv.org/abs/2612.17848)** (2026-12-11). A program monitors execution and calls an LLM to repair faults before resuming the interrupted task. Simulation and xArm7 tests.

- **[BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/abs/2612.16041)** (2026-12-10). A VLM calls whole-body motor experts and can revise motion tokens after previewing a rollout. Simulation and real humanoid trials.

- **[Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents](https://arxiv.org/abs/2612.16165)** (2026-12-10). A VLM planner retrieves spatial memory across tasks and replans when prior observations reveal a hazard. Simulation and real mobile manipulation.

- **[Prompt2Fly: An LLM and Vision-Language Behavior Tree Framework for Autonomous Aerial Transportation](https://arxiv.org/abs/2612.15907)** (2026-12-09). An LLM composes reactive behavior trees for aerial transport. VLM skills use onboard images to locate payloads during real flights. [Project](https://mrunaljsarvaiya.github.io/prompt2fly/)

- **[RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding](https://arxiv.org/abs/2612.15093)** (2026-12-09). A frozen VLM composes motion blocks while a probe trained in simulation tracks targets from attention maps. Simulation and xArm6 demonstrations. [Project](https://robolive-latent2target.github.io/) · [Code](https://github.com/robolive-latent2target/RoboLive)

- **[SpecRUA: Speculative Robot-Use Agents](https://arxiv.org/abs/2612.14929)** (2026-12-09). A local model prefetches observations and drafts actions in parallel with the ORA agent. Only the main agent authorizes motion. Simulation only. [Project](https://lamda-effml.github.io/blogs/specrua/) · [Repository](https://github.com/LAMDA-effML/SpecRUA) (implementation pending)

- **[RoboVerify: A Self-Verification Framework for Agentic Robotics](https://arxiv.org/abs/2611.40769)** (2026-11-30; v2 2026-12-09, [RoboDojo update](PAPERS.md#roboverify) 2026-12-15). A frozen model samples candidate actions and verifies them against measured geometry before execution. Simulation recovery and real-robot task evaluation. [Project](https://roboverify.github.io/) · [Code](https://github.com/roboverify/roboverify)

- **[Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents](https://arxiv.org/abs/2612.13193)** (2026-12-08). Frozen coding agents revise shared strategies and tools, consolidate skills, and adapt the harness to target tasks. Simulation and real-robot evidence. [Project](https://robota-ai.github.io/robota-rsi/) · Code release announced, pending.

- **[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/abs/2611.27182)** (2026-11-20; X announcement 2026-12-05). Frozen agents write stateful monitors that interrupt running policies and return control for replanning. Simulation and real-robot evaluation. [Project](https://umass-embodied-agi.github.io/TripwireAgent/)

- **[ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](https://arxiv.org/abs/2612.05833)** (2026-12-03). A language agent selects prepared motions while a fast decision model edits them and requests replanning on a simulated and real humanoid.

- **[Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents](https://arxiv.org/abs/2612.05002)** (2026-12-03). Explicit geometric instructions, motion verification, and execution feedback support open-weight planners in simulation. [Code](https://github.com/Harbara-Ai/ManipISA)

- **[Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation](https://arxiv.org/abs/2612.04330)** (2026-12-02). A frozen coding agent reconstructs and rehearses motions in a resettable sandbox before guarded execution on RoboDojo. [Code](https://github.com/yy-yi/StageCraft)

- **[TouchMem: Improving Embodied Coding Agents with Tactile Memory](https://arxiv.org/abs/2612.01109)** (2026-12-01). Tactile features, compressed contact records, and retrieved skills extend frozen coding agents in simulation and real manipulation.

- **[CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](https://arxiv.org/abs/2611.40563)** (2026-11-30). Execution monitoring, state-preserving handoff, and reusable experience improve code policies in LIBERO-PRO and real manipulation.

- **[LEAP: Lean as Policy for Verifiable Robot Control](https://arxiv.org/abs/2611.36564)** (2026-11-26). A language agent specifies feasible actions in Lean 4; solving and verification precede execution on simulated manipulation tasks.

- **[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)** (2026-11-26). A frozen VLM coordinates VLA and code execution within persistent task stages on RoboCasa365 and LIBERO-PRO.

- **[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)** (2026-11-25). Large-scale harness ablations study code structure, tool use, and VLM call timing around frozen VLA/WAM policies. [Code](https://github.com/google-research/x-as-policies)

- **[RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills](https://arxiv.org/abs/2611.33739)** (2026-11-25). Step audits and cross-run skill revision regulate code-as-policy execution on LIBERO-PRO and MolmoSpaces.

- **[ACAP: Asynchronous Coding Agents for Efficient Robot Control](https://arxiv.org/abs/2611.31205)** (2026-11-23). Persistent coding agents coordinate robot control groups through asynchronous messages and exclusive command ownership on real robots.

- **[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)** (2026-11-23). Controlled action, prompting, planning, and tool-use studies produce a frontier-model policy recipe for RoboLab and real robots. [Project](https://dravenalg.github.io/projects/Embo-Harness/)

- **[Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero](https://arxiv.org/abs/2611.30550)** (2026-11-23). A VLM monitors frozen VLA execution, revises instructions, and invokes short recovery programs on RoboCasa365.

- **[Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation](https://arxiv.org/abs/2611.29377)** (2026-11-22). A frozen VLM combines visual, force, and tactile feedback with compliant execution for real and simulated contact-rich tasks.

- **[ORA: Open Robot-Use Agents](https://fastrua.ai/blog/2026-11-code-mode/)** (Project report · 2026-11-18, v0.1). Frozen open models use camera feedback and robot tools through tool calls or Python code in simulation. [Code](https://github.com/fast-rua/ORA)

- **[JustRUA: A Controlled Study of GPT-6 Robot-Use Agents](https://arxiv.org/abs/2611.16009)** (2026-11-11). Studies history, action duration, experience reuse, and scene geometry with a frozen model. [Project](https://zefanw.github.io/JustRUA/)

- **[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115)** (2026-11-10). Task, action and commit gates check a frozen planner's decisions against live camera views before the arm moves; RoboRisk measures harm in simulation and on a real arm. `Also: benchmark` [Project](https://zhuqinfeng1999.github.io/LEASH/) · [Code](https://github.com/zhuqinfeng1999/LEASH)

- **[Democratizing Robot-Use Agents: A Unified Harness with Open Models](https://arxiv.org/abs/2611.01560)** (2026-11-01). Unified tools and execution feedback enable out-of-the-box open-model robot use. [Code](https://github.com/Open-RUA/uni-robot-agent)

- **[Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)** (Report · 2026-10-14). Compares direct, agentic, and orchestrated robot policies.

- **[EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence](https://arxiv.org/abs/2610.18867)** (2026-10-13). Accumulates executable skills and lessons while keeping model weights fixed. [Project](https://lab.einsia.ai/embodiedevo/) · [Code](https://github.com/Einsia/EmbodiedEvo)

- **[OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)** (2026-10-01). Frozen coding agents use a native ROS 2 workspace. [Code](https://github.com/terminalworld/OpenRUA)

- **[Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)** (2026-09-27). Transfers and refines external playbooks around a frozen VLA; no weight updates.

- **[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541)** (2026-09-11). Frozen agents write and execute control programs with real-robot feedback. [Code](https://github.com/agent-as-policy-2026/agent-as-policy) · [AGP-Accelerate report](https://jill0001.github.io/blog/accelerating-robot-use-agents/) — batched execution, reusable measurement tools, and scene-state reuse reduce model waiting time.

- **[Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)** (2026-09-09). Semantic action interfaces support frozen agents and supervised adaptation. `Also: imitation`

- **[SyncWorld: Visual Calibration Enables World Models as Zero-Shot Simulators](https://arxiv.org/abs/2609.09155)** (2026-09-08; NeurIPS 2026). A calibrated world model lets frozen VLM agents preview and revise action chunks before executing them. RUA control evaluated in simulation. [Project](https://umass-embodied-agi.github.io/SyncWorld/) · [Code](https://github.com/UMass-Embodied-AGI/SyncWorld) · [Model](https://huggingface.co/yyuncong/SyncWorld)

## Distillation & Imitation

Learning from teacher trajectories, reasoning supervision, and demonstrations.

- **[RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/abs/2612.50057)** (2026-12-31). RoboLesson uses simulation failures to select both practice scenes and decisions needing corrective supervision.

- **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)** (2026-12-28). A 2B model writes Python that combines visual pointing with 3D offsets and motion tools. [Project](https://chongyu-fan.netlify.app/posts/poderua/)

- **[LazyRUA: Why Plan Again When You Can Act?](https://arxiv.org/abs/2612.42814)** (2026-12-26). A controller trained on paired execution outcomes updates a frozen planner’s representation between calls.

- **[NavInOne: Joint Capability Learning for Sequential Multi-Object Navigation](https://arxiv.org/abs/2612.37792)** (2026-12-22). One multimodal model decomposes goals, predicts actions, interprets space and checks whether to stop.

- **[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627)** (2026-12-11). Simulation-only SFT teaches Qwen3.8-27B to ground targets, move in 3D and correct errors through a compact robot interface. Simulation and real hardware. [Project](https://lento-1.github.io/) · [Code](https://github.com/RLinf/RPent/tree/dev/rpent-lento) · [Weights](https://huggingface.co/RLinf/Lento-1.0)

- **[On-Policy Distillation for Compact VLM Planners in Physical Harnesses](https://arxiv.org/abs/2612.03077)** (2026-12-02). A frozen teacher supervises compact planners on their own tool-use histories in a shared physical harness.

- **[Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2611.30997)** (2026-11-23). Frozen specialist teachers supervise the generalist on its own rollouts.

- **[EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL](https://arxiv.org/abs/2611.26196)** (2026-11-19). Teacher trajectories → multimodal SFT → outcome RL. `Also: RL`

- **[Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation](https://arxiv.org/abs/2609.29389)** (2026-09-24). Perception-augmented harness and frontier-trajectory SFT. `Also: inference-time`

- **[Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness](https://arxiv.org/abs/2606.18363)** (2026-06-16). Shared teacher/student harness, trajectory distillation, and GRPO. `Also: RL` [Code](https://github.com/hdacnw/guava-release)

- **[Physical Agent: Learning Manipulation in the Native Distribution Retains Reasoning and In-Context Learning](https://physical-agent-project.github.io/)** (Project report). Demonstration-based physical tool-call SFT with teacher-added reasoning.

- **[Distilling GPT-6 Astra into Qwen3.5-4B for Agentic Robotics](https://www.ishannagpal.com/robot)** (Project report). Successful teacher episodes supervise a compact robot-use agent.

## Reinforcement Learning

Reward-driven updates to the agent from robot interaction.

- **[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308)** (2026-12-29). A frozen teacher with extra reasoning or simulator information guides online RL for a robot-use student. [Project](https://robota-ai.github.io/robota-pd/)

- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)** (2026-12-24). RUA-R1 trains Qwen3.8-27B with online RL across seven simulators without demonstrations. [Project](https://rua-r1.github.io/) · [Code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) · [Model](https://huggingface.co/RLinf/RUA-R1)

- **[Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879)** (2026-12-17). Qwen3.5-9B writes Python subgoals and receives structured feedback after completion or motion anomalies. [Code](https://github.com/WZDTHU/NativeRUA) · [RoboDojo weights](https://huggingface.co/Good-Fellow/NativeRUA-9B-RoboDojo)

- **[PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072)** (2026-12-17). GRPO trains Qwen3.8-27B on short manipulation subtasks and discounts successful rollouts for reasoning beyond a per-turn allowance. [Code](https://github.com/czg1225/PEAR-Go) · [Model](https://huggingface.co/Zigeng/PEAR-Go-27B-LIBERO) · [Data](https://huggingface.co/datasets/Zigeng/LIBERO-Atomic)

- **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)** (2026-12-10). Teacher distillation and simulation RL train a 27B agent that carries actions and task context in executable Python. Simulation and physical dual-arm evaluation. `Also: imitation` [Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/) · Code release announced, pending.

- **[Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470)** (2026-12-09). SPARK trains Qwen3.8-27B from binary simulation rewards using bounded visual context, motion chunks and state-aligned credit assignment; no teacher demonstrations in the main run.

- **[FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning](https://xiyuanyang45.github.io/FlashRobo/)** (Technical report · 2026-12-04). Length-aware RL, a trained draft model, and a tensor-parallel megakernel accelerate a PEAR-based policy. Evaluated in simulation; timing demonstrations use re-timed rollouts. [Code](https://github.com/xiyuanyang45/FlashRobo)

- **[Fast-RUA: Post-Training a Real-Time Robot-Use Agent](https://arxiv.org/abs/2612.06021)** (2026-12-03). Concise expert-trace SFT and simulation RL train a Qwen robot-use agent with 3D tools for local real-time deployment. `Also: distillation` [Project](https://roboterax.github.io/Fast-RUA) · [Code](https://github.com/roboterax/Fast-RUA)

- **[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)** (2026-12-01). World-state feedback trains VLM planners to align commands with frozen low-level executors across embodied simulation benchmarks.

- **[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557)** (2026-12-01). Progress-guided simulation RL with a tree curriculum trains a 27B robot-use agent; successful rollouts initialize a 4B student before further RL. `Also: distillation` [Project](https://molinx.com/research/neso/index.html) · [Code](https://github.com/molinx-ai/Neso)

- **[RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797)** (2026-11-30). Successful-trajectory SFT and RL in generated simulation environments. [Project](https://vlm-as-policy.github.io/RoMA/)

- **[RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation](https://arxiv.org/abs/2611.32016)** (2026-11-24). Teacher SFT and multi-turn outcome RL improve compact tool-using VLMs with a memory-efficient harness. `Also: distillation` [Project](https://aim-uofa.github.io/RoboHarness-RL/)

- **[Training Reasoning Models in Simulation to Natively Use Real Robots](https://arxiv.org/abs/2611.18562)** (2026-11-13). PEAR / Robot-Use RL: reinforcement learning without demonstration SFT. [Project](https://mit-han-lab.github.io/pear-blog/) · [Code](https://github.com/mit-han-lab/pear)

- **[CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic](https://arxiv.org/abs/2610.40799)** (2026-10-29). Teacher SFT followed by multi-turn RL with simulator-based credit assignment. `Also: distillation` [Code](https://github.com/waltstephen/CaPtain)

- **[Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics](https://arxiv.org/abs/2610.35817)** (2026-10-26). ZAP: self-success SFT followed by GRPO; no frontier teacher. [Project](https://zero-real.github.io/)

- **[CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435)** (2026-03-23). CaP-RL improves executable robot programs with GRPO. `Also: benchmark`

## Benchmarks & Evaluation

Task suites and controlled evaluation resources. JustRUA and Astranomy, listed above, also provide controlled studies.

- **[N-Bodied First Exam](https://umd-huang-lab.github.io/n-bodied-first-exam-page/)** (Project announcement, 2027-01-02 Asia/Shanghai). The benchmark varies how many agents control a fixed team of simulated robots and how they communicate.

- **[WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?](https://arxiv.org/abs/2612.40532)** (2026-12-24). Seven models use three camera views and state text to call localization, arm and hand tools on a real bimanual robot. [Project](https://worldengine.ai/wedex/) · [Harness](https://github.com/worldEngineDev/WEDex-Harness)

- **[SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements](https://arxiv.org/abs/2612.40507)** (2026-12-24). This simulator traces screen actions to lab robot motions and measurements, separating missed clicks from execution errors. [Project](https://haochengwang23.github.io/SkydivetoLab/) · [Code and data](https://github.com/SII-ESILab/SkydivetoLab)

- **[Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning](https://arxiv.org/abs/2612.37604)** (2026-12-22). BoTBench varies the tools and controller abstractions available to coding agents across 20 simulated humanoid task domains. [Project](https://jaraxxus-me.github.io/BoTBench/)

- **[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817)** (2026-12-17). Paired prompts test how abstract goals affect execution on 48 simulated tasks with matched initial states. [Project](https://www.cardinal-agi.com/benchmark/arc-agi-3d)

- **[RoboQuiz 1.0: Towards General Physical Agents](https://arxiv.org/abs/2612.25717)** (2026-12-16). Three simulation tracks share 600 cases. A separate hardware track tests 69 physical cases. [Project](https://roboquiz.github.io/) · [Code](https://github.com/roboquiz/roboquiz) · [Data](https://huggingface.co/datasets/roboquiz/roboquiz)
- **[RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents](https://arxiv.org/abs/2612.25287)** (2026-12-15). Four simulation timing modes expose the cost of inference latency across 73 dynamic manipulation configurations. [Project](https://ruabench.github.io/) · [Code](https://github.com/RLinf/RUABench)
- **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122)** (2026-12-15). Thirty Isaac Sim tasks separate the benefit of practicing a target from transfer after practicing its prerequisites. [Project](https://scalelab-evolve.github.io/roborsibench.github.io)
- **[AA-Robotics v0.1](https://artificialanalysis.ai/articles/aa-robotics)** (Research preview · [2026-12-12 update](https://x.com/ArtificialAnlys/status/2131542968603668871)). Coding agents control a physical robot arm on eight tabletop tasks scored with partial credit.

- **[e²RUA: Evaluating and Evolving Vision-Language Robot-Use Agents](https://arxiv.org/abs/2612.10501)** (2026-12-07). Diagnostic probes and closed-loop evaluation across 24 simulated bimanual tasks guide revisions to a frozen agent’s tools and prompts. [Project](https://bbbbhua1.github.io/e2RUA-page/)

- **[The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](https://arxiv.org/abs/2612.17223)** (2026-12-10). Two simulated robot jobs test how scoring constraints affect unwanted shortcuts and damage reporting. [Code and run records](https://github.com/freddefokue/vase-test)

- **[Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352)** (2026-12-09). Six simulated workplaces test user interaction and cross-day notes/code reuse, with physical-state verification separate from dialogue feedback. [Code](https://github.com/tapeo-ai/robot-daily-exam)

- **[Helpful, Honest, and Harmless Robots](https://alignment.anthropic.com/2026/hhh-robots/)** (Institutional report · 2026-12). Anthropic and collaborators compare text responses with simulated robot behavior in safety stress tests.

- **[AgentDexBench: Benchmarking language models on fine motor kitchen manipulation](https://x.com/CollinearAI/status/2128646504579821962)** (Institutional report · 2026-12-04). Collinear AI evaluates direct joint-target control from stereo RGB on 25 simulated kitchen tasks, with strict damage-aware success criteria.

- **[What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment](https://arxiv.org/abs/2612.02930)** (2026-12-02). Open-weight model evaluations audit silent failures, pipeline defects, and the gap between privileged and sensor APIs.

- **[RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.02012)** (2026-12-01). Physically verified escape rooms test long-horizon robot use, information gathering, and irreversible decisions. [Project](https://FudanCVL.github.io/robotics/roboescape/) · [Code](https://github.com/FudanCVL/roboescape)

- **[RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies](https://arxiv.org/abs/2611.37041)** (2026-11-27). Multi-turn manipulation suites test interaction history, incidental information, evidence reasoning, and preference induction.

- **[LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?](https://arxiv.org/abs/2611.36670)** (2026-11-26). Hidden-trap manipulation tasks separate clean success, within-attempt repair, and recovery across attempts. [Project](https://peter-cuhk.github.io/LEAF/)

- **[Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies](https://arxiv.org/abs/2611.33010)** (2026-11-24). Matched reflective and non-reflective scenes test VLA, WAM, and agentic-policy robustness to mirrors.

- **[ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds](https://arxiv.org/abs/2611.32649)** (2026-11-24). Customized rules and text/video demonstrations test online in-context learning across computer-use and robot-use tasks. [Project](https://iclworld.github.io) · [Code](https://github.com/ICLWorld/ICLWorld)

- **[RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115)** (2026-11-23). 30 tasks and 13 interfaces isolate action abstraction, feedback, and completion judgment.

- **[RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments](https://arxiv.org/abs/2610.10409)** (2026-10-07). 84 simulation tasks span manipulation, mobile manipulation, locomotion, driving, and flight. [Project](https://robotworldai.github.io/)

## Foundations & Related Work

- **[Frontier Models are Strong Closed-Loop Drivers](https://arxiv.org/abs/2612.37685)** (2026-12-22). Adjacent driving research. General VLMs choose target speeds and paths from visual observations and route instructions in CARLA.

- **[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998)** (2026-12-21). This survey organizes embodied runtimes around grounding actions, maintaining execution across time and reusing experience. [Reading list and survey guide](https://github.com/xiarunyang/awesome-Rua-Harness)

- **[Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments](https://arxiv.org/abs/2612.26796)** (2026-12-16). Adjacent code execution. GPT-4o retrieves motion primitives and generates Python for ROS 2. Hardware acknowledgments gate execution.

- **[Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/abs/2612.26639)** (2026-12-16). Adjacent robot development. Coding agents refine statecharts offline in a digital twin. The deployed robot runs compiled skills without LLM inference.

- **[Closed-Loop Symbolic Cost Learning for Bimanual Trajectory Optimization](https://arxiv.org/abs/2612.18632)** (2026-12-11). Adjacent robot development. GPT-Astra revises a planner’s cost function using MuJoCo rollouts. The deployed planner runs independently.

- **[CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies](https://arxiv.org/abs/2612.16912)** (2026-12-10). Adjacent robot development. Agent-written programs guide RL teachers that train visuomotor students for real dual-arm manipulation. [Project](https://aus.bot/research/CodeScaff/) · [Code](https://github.com/123qwedsa123/CodeScaff)

- **[Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations](https://arxiv.org/abs/2612.13810)** (2026-12-08). An event trigger calls a VLM planner when a learned controller needs a new goal. Evaluated on physical robots and in simulation. [Code](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [Model](https://huggingface.co/tencent/Hy-Embodied-Apexio-1.0-s-hy05)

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

### Implementations & harnesses

- **[RoboAReaL](https://github.com/shutongliu-dev/RoboAReaL)** (Software). RoboAReaL lets agents branch simulated rollouts at tool boundaries by saving simulator, controller and agent state.

- **[Hebbian RUA](https://github.com/Hebbian-Robotics/rua)** (Software · public beta 2026-11-16). Typed robot jobs, runtime execution and observation feedback connect frontier agents to SO-101 arms; includes simulation support and SDKs. [Launch report](https://hebbianrobotics.com/blog/introducing-hebbian-rua/)

- **[HUD rua — direct robot control](https://github.com/hud-evals/rua)** (Software). A shared `move` tool expresses timed body-part targets and returns execution observations, with replayable simulation traces. [Report](https://rua.hud.ai/blog/direct-control) · [Docs](https://docs.rua.hud.ai/guides/direct-control)

- [ORA](https://github.com/fast-rua/ORA) — Open-model robot-use harness with tool-call and Python code modes; v0.1 simulation report linked above.
- [PEAR](https://github.com/mit-han-lab/pear) — Robot-use RL training infrastructure and simulation/real-robot workflows.
- [Guava](https://github.com/hdacnw/guava-release) — Manipulation harness, simulation trajectory collection, recovery branches, and SFT/GRPO tools.
- [CaPtain](https://github.com/waltstephen/CaPtain) — Harness and post-training implementation accompanying the CaPtain paper.
- [OpenRUA](https://github.com/terminalworld/OpenRUA) — Workspace and native ROS 2 access for coding agents.
- [Agent as Policy](https://github.com/agent-as-policy-2026/agent-as-policy) — Runtime robot interface for general-purpose coding agents.
- [uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent) — Unified robot-use harness with its own open-model study; also used in Nagpal's distillation study. This is a separate project from terminalworld/OpenRUA.
- [Astranomy implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native) — Native AI policy configurations in RoboLab.
- [Inspect Robots](https://github.com/robocurve/inspect-robots) — Evaluation framework used by Robocurve's real-arm reports.

### Models & data

- [PEAR model collection](https://huggingface.co/collections/mit-han-lab/pear) — Released checkpoints associated with Robot-Use RL.
- [Physical-Agent-Ninelong-4B](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) — Qwen3.5-4B adapted to native physical tool calls.
- [CaPtain collection](https://huggingface.co/collections/YijiaFan/captain-6ae3314bcf088fae95904168) — Author-maintained model collection.
- [Guava release](https://github.com/hdacnw/guava-release) — Links to the Guava-4B checkpoint and trajectory collection workflow.
- [Agent as Policy dataset](https://huggingface.co/datasets/Agent-as-Policy/agent-as-policy) — Author-linked execution data.

### Additional evaluation resources

- [CaP-X / CaP-Bench](https://arxiv.org/html/2603.22435v1) — Evaluates executable policies across API abstraction and interaction settings.
- [LIBERO and perturbation evaluations](https://mit-han-lab.github.io/pear-blog/) — PEAR documents original tasks, instruction changes, robustness, and transfer separately.
- [RoboLab-120](https://research.nvidia.com/labs/srl/projects/astranomy/) — Astranomy provides interface ablations and runtime/token-cost analysis.
- [Real-arm trial records](https://openai.robocurve.org/gpt-6-astra/) — Robocurve exposes trial transcripts, videos, and scoring for two manipulation tasks.

For comparisons, record the task subset, initial-state split, observation privileges, action primitives, model/version, inference budget, and whether success is judged by a simulator or a human.

### Articles & demonstrations

- [Agentic Policies: A Tutorial](https://arxiv.org/abs/2612.06301) (2026-12-03) — A step-by-step frozen-model Push-T policy, with interactive extensions for grounding, memory, and safety. [Interactive tutorial](https://agenticpolicies.org)
- [Robot-Use Agents — Phillip Isola](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html) — Conceptual framing, September 2026.
- [Claude plays robotics — Anthropic](https://www.anthropic.com/research/claude-plays-robotics) — Studies how control abstraction changes capability across robot bodies; includes simulation and a real quadruped.
- [GPT-6 Astra on robotic manipulation — Robocurve](https://openai.robocurve.org/gpt-6-astra/) — Real-arm comparison: strong block placement does not imply equally strong insertion.
- [Physical Agent](https://physical-agent-project.github.io/) — Simulation SFT and in-context learning report; weights linked, paper/code marked forthcoming at review.
- [Distilling GPT-6 Astra into Qwen3.5-4B — Ishan Nagpal](https://www.ishannagpal.com/robot) — Simulation study with failure analysis and replayable trajectories.
- [Astranomy — NVIDIA](https://research.nvidia.com/labs/srl/projects/astranomy/) — Research report comparing direct, agentic, and orchestrated policies.

See [POSTS.md](POSTS.md) for author announcements and substantive discussion on X.

## Contributing

Open a [resource suggestion](https://github.com/LambdaHumanoid/Awesome-RUA/issues/new/choose) or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and entry formats.

Latest additions reviewed **2027-01-02**. Earlier entries retain their source-specific review dates in the research notes. Dates refer to first arXiv submission when available. Project reports are labeled explicitly. Results and resource availability belong to their original protocols and source versions; see [research notes](PAPERS.md) for details.

Maintained by [LambdaHumanoid](https://github.com/LambdaHumanoid). List layout inspired by [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning) and [Awesome-UMI](https://github.com/LambdaHumanoid/Awesome-UMI). Linked work belongs to its respective authors.
