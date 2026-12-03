# Robot-use pipeline

![A typical robot-use runtime loop](rua-pipeline.svg)

The figure summarizes a recurring **runtime interaction loop** across robot-use agents: a task and current context condition an agent decision; the agent issues requests through a robot interface; a runtime and controller execute them; observations and execution results inform the next decision. It is a synthesis of the sources below, rather than a standardized architecture or a reproduction of one system.

## Evidence for the diagram

| Source reviewed | Concrete realization | What it supports |
| --- | --- | --- |
| [Agent as Policy, v4, §3.1–3.4](https://arxiv.org/html/2609.12541v4#S3) | A coding agent requests observations, writes programs, sends motion targets, and revises behavior using images, state, and motion errors. A controller handles IK and joint trajectories. | Agent decisions, executable requests, robot-side execution, and the feedback loop. |
| [PEAR / Robot-Use RL, v1, §3.1 and Fig. 2](https://arxiv.org/html/2611.18562v1#S3.SS1) | An open-weight reasoning model reads camera views and arm state, outputs the next end-effector pose, and receives new observations after IK/controller execution. Earlier rounds remain in context. | The loop also applies to post-trained models and native numerical actions, without an added perception or skill harness. |
| [RUIBench, v1, §4.1–4.2](https://arxiv.org/html/2611.31115v1#S4) | Joint, delta, step, pose, point, and skill commands can be invoked individually or composed into programs. Programs can query observations between model calls. | Action abstraction and interaction form vary; skills and code can be combined. |
| [Cléo, “From Robot-Use To Robot-Dev”](https://cleo.blog/) | Its conceptual comparison places a robot-use agent in the execution loop, while a robot-dev agent develops a separate deployed policy. | Inspiration for the three-stage visual layout and the focus on runtime robot use. |

## How to read the loop

- **Agent:** a language or vision-language model together with its interaction context. It may be frozen or previously adapted through distillation, SFT, or RL. Training is a separate process from the execution loop shown here.
- **Robot interface:** direct numerical targets, tool calls, and generated programs are overlapping interface choices. The interface, runtime, and controller translate requests into execution. These details are omitted from the compact figure; a skill library, external perception model, or motion planner is not required.
- **Feedback:** available images, robot state, and execution results return to the agent. Signals and observation timing vary by system. Generated code and robot controllers can also run their own faster feedback loops between agent decisions.
- **Progress checks:** the agent can use feedback to revise its plan or stop. A completion claim is not a verified success signal: RUIBench (§3.2, §5.5) explicitly evaluates physical outcomes independently of the agent.

The return arrow denotes the agent-level interaction loop, not an RL gradient update or a claim of high-frequency model inference. Persistent skill memory, external perception, and separate task verifiers can be added by individual systems; they are not required nodes in this overview.

## Assets

- `rua-pipeline.svg`: editable vector source, including an accessible title and description.
- `rua-pipeline.png`: raster export for previews and reuse.

Original illustration for Awesome-RUA. Reviewed against the linked sources on 2026-12-03.
