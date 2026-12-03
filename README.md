# Awesome RUA

A curated collection of **Robot-Use Agents**: general-purpose language and vision-language agents that operate robots through tools, executable code, or native action interfaces.

[**Papers**](PAPERS.md) · [**X posts & discussions**](POSTS.md) · [**Contribute**](CONTRIBUTING.md) · [**LambdaHumanoid**](https://github.com/LambdaHumanoid)

## Contents

- [What is a Robot-Use Agent?](#what-is-a-robot-use-agent)
- [Start here](#start-here)
- [Research map](#research-map)
- [Implementations & harnesses](#implementations--harnesses)
- [Models & data](#models--data)
- [Evaluation resources](#evaluation-resources)
- [Articles & demonstrations](#articles--demonstrations)
- [Contributing](#contributing)
- [Credits](#credits)

## What is a Robot-Use Agent?

In [Phillip Isola's framing](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html), an agent can use a robot as a tool, much as a computer-use agent uses a computer.

This collection focuses on agents that observe a physical or simulated environment, decide what to do, execute through a robot interface, and use feedback to continue. It covers both frozen frontier models and post-trained open models. The interface can expose robot skills, geometric primitives, executable Python, ROS 2, or numerical end-effector commands.

Earlier language-based planning and code-as-policy systems are included as foundations. Conventional VLA policies are comparison points rather than the main catalog. Agents that develop a separate robot policy are marked as adjacent work: building a policy and acting as the policy are different roles.

## Start here

- **Definition:** [Robot-Use Agents](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html).
- **Frozen agents:** [OpenRUA](PAPERS.md#openrua) and [Agent as Policy](PAPERS.md#agent-as-policy).
- **Distillation:** [Guava](PAPERS.md#guava) and [Ishan Nagpal's 4B study](PAPERS.md#ishan-nagpals-distillation-study).
- **SFT with native tool calls:** [Physical Agent](PAPERS.md#physical-agent).
- **SFT followed by RL:** [ZAP](PAPERS.md#zap), [CaPtain](PAPERS.md#captain), and [EmbodyAgent](PAPERS.md#embodyagent).
- **RL without demonstrations:** [PEAR / Robot-Use RL](PAPERS.md#pear).
- **Generated training environments:** [RoMA](PAPERS.md#roma).
- **Controlled study of interfaces and cost:** [Astranomy](PAPERS.md#astranomy).

## Research map

| Direction | Main question | Examples |
| --- | --- | --- |
| Inference-time robot use | What can a frozen general agent do through a robot interface? | OpenRUA, Agent as Policy, Astranomy |
| Interface design | What decisions belong to the model, perception tools, and controller? | CaP-X, Show-Harness, Guava |
| Distillation and SFT | Can an open model learn the interaction protocol and useful behavior? | Guava, Physical Agent, Nagpal's study |
| Robot-use RL | Can interaction improve the language/vision-language policy itself? | CaP-RL, ZAP, PEAR, CaPtain, EmbodyAgent |
| Environment scaling | Can generated worlds supply diverse training tasks and rewards? | RoMA |
| Policy and harness development | Can agents improve programs or train a separate fast policy? | RHO; robot-dev discussions |

The [paper index](PAPERS.md) records model, training signal, action interface, evaluation setting, and source version. Success rates belong to their original protocols; this collection is not a cross-paper leaderboard.

## Implementations & harnesses

- [PEAR](https://github.com/mit-han-lab/pear) — Robot-use RL training infrastructure and simulation/real-robot workflows.
- [Guava](https://github.com/hdacnw/guava-release) — Manipulation harness, simulation trajectory collection, recovery branches, and SFT/GRPO tools.
- [CaPtain](https://github.com/waltstephen/CaPtain) — Harness and post-training implementation accompanying the CaPtain paper.
- [OpenRUA](https://github.com/terminalworld/OpenRUA) — Workspace and native ROS 2 access for coding agents.
- [Agent as Policy](https://github.com/agent-as-policy-2026/agent-as-policy) — Runtime robot interface for general-purpose coding agents.
- [uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent) — Unified robot-use harness; used in Nagpal's distillation study. This is a separate project from terminalworld/OpenRUA.
- [Astranomy implementation](https://github.com/NVlabs/RoboLab/tree/main/policies/ai_native) — Native AI policy configurations in RoboLab.
- [Inspect Robots](https://github.com/robocurve/inspect-robots) — Evaluation framework used by Robocurve's real-arm reports.

## Models & data

- [PEAR model collection](https://huggingface.co/collections/mit-han-lab/pear) — Released checkpoints associated with Robot-Use RL.
- [Physical-Agent-Ninelong-4B](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B) — Qwen3.5-4B adapted to native physical tool calls.
- [CaPtain collection](https://huggingface.co/collections/YijiaFan/captain-6ae3314bcf088fae95904168) — Author-maintained model collection.
- [Guava release](https://github.com/hdacnw/guava-release) — Links to the Guava-4B checkpoint and trajectory collection workflow.
- [Agent as Policy dataset](https://huggingface.co/datasets/Agent-as-Policy/agent-as-policy) — Author-linked execution data.

Resource links describe released or author-linked artifacts, not independent reproduction of their results.

## Evaluation resources

- [CaP-X / CaP-Bench](https://arxiv.org/html/2603.22435v1) — Evaluates executable policies across API abstraction and interaction settings.
- [LIBERO and perturbation evaluations](https://mit-han-lab.github.io/pear-blog/) — PEAR documents original tasks, instruction changes, robustness, and transfer separately.
- [RoboLab-120](https://research.nvidia.com/labs/srl/projects/astranomy/) — Astranomy provides interface ablations and runtime/token-cost analysis.
- [Real-arm trial records](https://openai.robocurve.org/gpt-6-astra/) — Robocurve exposes trial transcripts, videos, and scoring for two manipulation tasks.

For comparisons, record the task subset, initial-state split, observation privileges, action primitives, model/version, inference budget, and whether success is judged by a simulator or a human.

## Articles & demonstrations

- [Robot-Use Agents — Phillip Isola](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html) — Conceptual framing, September 2026.
- [Claude plays robotics — Anthropic](https://www.anthropic.com/research/claude-plays-robotics) — Studies how control abstraction changes capability across robot bodies; includes simulation and a real quadruped.
- [GPT-6 Astra on robotic manipulation — Robocurve](https://openai.robocurve.org/gpt-6-astra/) — Real-arm comparison: strong block placement does not imply equally strong insertion.
- [Physical Agent](https://physical-agent-project.github.io/) — Simulation SFT and in-context learning report; weights linked, paper/code marked forthcoming at review.
- [Distilling GPT-6 Astra into Qwen3.5-4B — Ishan Nagpal](https://www.ishannagpal.com/robot) — Simulation study with failure analysis and replayable trajectories.
- [Astranomy — NVIDIA](https://research.nvidia.com/labs/srl/projects/astranomy/) — Research report comparing direct, agentic, and orchestrated policies.

See [POSTS.md](POSTS.md) for author announcements and substantive discussion on X.

## Contributing

Open a [resource suggestion](https://github.com/LambdaHumanoid/Awesome-RUA/issues/new/choose) or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and entry formats.

Reviewed through **2026-12-03**. Entries distinguish papers, project reports, software, and social posts. The catalog is selective, and linked projects can change after review.

## Credits

Maintained by [LambdaHumanoid](https://github.com/LambdaHumanoid). Layout follows [Awesome-UMI](https://github.com/LambdaHumanoid/Awesome-UMI). All linked papers, software, models, and media belong to their respective authors and retain their original licenses.
