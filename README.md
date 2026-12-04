# Awesome Robot RSI

Recent papers on robot recursive self-improvement.

[Website](https://Bailey-24.github.io/awesome-robot-RSI/) · [Contributing](CONTRIBUTING.md)

## Papers

### ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation

**First release:** 2026-12-02

![ActiveMoMa Figure 3: Tests candidate recoveries from a student’s own simulator failures, then trains it to retry only when recovery is feasible.](assets/papers/activemoma.png)

*Lin Qian et al., ActiveMoMa, Figure 3. [Figure source](https://arxiv.org/html/2612.03729v1#S3.F3).*

Tests candidate recoveries from a student’s own simulator failures, then trains it to retry only when recovery is feasible. Verified outcomes also teach skill parameters and alternative targets for replanning.

[Paper](https://arxiv.org/abs/2612.03729) · [Code](https://github.com/Gamma-Robot/ActiveMoMa)

[Data](https://huggingface.co/datasets/GammaRobotics/ActiveMoMa-Data) · [Models](https://huggingface.co/GammaRobotics/ActiveMoMa) · [Project](https://activemoma.github.io/)

### EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents

**First release:** 2026-12-02

![EmbodiEvo Figure 2: Stores reusable experiences as edges in a graph of physical states.](assets/papers/embodievo.png)

*Zhifeng Gu et al., EmbodiEvo, Figure 2. [Figure source](https://arxiv.org/html/2612.03276v1#S2.F2).*

Stores reusable experiences as edges in a graph of physical states. Execution feedback jointly revises experiences and their relationships, so later tasks can compose a more consistent set of skills.

[Paper](https://arxiv.org/abs/2612.03276)

### On-Policy Distillation for Compact VLM Planners in Physical Harnesses

**First release:** 2026-12-02

![On-Policy Distillation Figure 2: Trains a compact VLM planner on states reached by its own robot rollouts, including failures.](assets/papers/opd-physical.png)

*Junhong Li et al., On-Policy Distillation, Figure 2. [Figure source](https://arxiv.org/html/2612.03077v1#S3.F2).*

Trains a compact VLM planner on states reached by its own robot rollouts, including failures. A frozen teacher supervises the recorded observations and response prefixes, while the physical harness stays fixed.

[Paper](https://arxiv.org/abs/2612.03077)

### ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems

**First release:** 2026-12-02

![ReSOAR Figure 2: Compiles task graphs and reusable steps while fast reflexes handle real-time events.](assets/papers/resoar.png)

*Jan Stiefel et al., ReSOAR, Figure 2. [Figure source](https://arxiv.org/pdf/2612.02952v2#page=2).*

Compiles task graphs and reusable steps while fast reflexes handle real-time events. Physical calibration trials update motion primitives, so later commands reuse measured speed and stopping behavior.

[Paper](https://arxiv.org/abs/2612.02952)

### Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning

**First release:** 2026-12-01

![Neso Figure 3: Uses measured task progress, a staged curriculum and reinforcement learning to train robot-use policies without expert demonstrations.](assets/papers/neso.png)

*Kehan Li et al., Neso, Figure 3. [Figure source](https://arxiv.org/html/2612.02557v1#S2.F3).*

Uses measured task progress, a staged curriculum and reinforcement learning to train robot-use policies without expert demonstrations. Successful rollouts from the larger policy train a smaller model, which then continues learning through interaction.

[Paper](https://arxiv.org/abs/2612.02557) · [Code](https://github.com/molinx-ai/Neso)

[Data](https://huggingface.co/datasets/molinx-ai/neso-distillation-18k) · [Models](https://huggingface.co/collections/molinx-ai/neso) · [Project](https://molinx.com/research/neso/)

### GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

**First release:** 2026-12-01

![GigaEvo-Robotics Figure 1: Evolves closed-loop robot programs by comparing parent and candidate rollouts on matching scenes.](assets/papers/gigaevo-robotics.png)

*Egor Cherepanov et al., GigaEvo-Robotics, Figure 1. [Figure source](https://arxiv.org/html/2612.02290v1#S0.F1).*

Evolves closed-loop robot programs by comparing parent and candidate rollouts on matching scenes. Search experience becomes a persistent library of executable skills, insights and planners for later tasks.

[Paper](https://arxiv.org/abs/2612.02290)

### KnowinAgent-for-RoboDojo Technical Report

**First release:** 2026-12-01

![KnowinAgent-for-RoboDojo Technical Report, Figure 2: Scored practice → edit task skill → review records across runs and strip scene constants → freeze the revised skill for new scenes.](assets/papers/kard.png)

*Chunyang Zhang et al., KnowinAgent-for-RoboDojo Technical Report, Figure 2. [Figure source](https://arxiv.org/pdf/2612.01893v1#page=4).*

Refines reusable manipulation instructions and Python helpers during scored practice. Cross-run review removes scene-specific constants before the skill is frozen for testing in new layouts.

[Paper](https://arxiv.org/abs/2612.01893)

### SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation

**First release:** 2026-12-01

![SCAR Figure 2: Uses stage contracts and execution traces to identify which manipulation skills or prompts need repair.](assets/papers/scar.png)

*Zhifeng Rao et al., SCAR, Figure 2. [Figure source](https://arxiv.org/html/2612.01225v1#S2.F2).*

Uses stage contracts and execution traces to identify which manipulation skills or prompts need repair. Revised capabilities are retained for bounded retries, while verified stage receipts preserve completed work during replanning.

[Paper](https://arxiv.org/abs/2612.01225)

### TouchMem: Improving Embodied Coding Agents with Tactile Memory

**First release:** 2026-12-01

![TouchMem Figure 2: Turns tactile execution records into reusable, measurement-backed manipulation skills.](assets/papers/touchmem.png)

*Jizhong Li et al., TouchMem, Figure 2. [Figure source](https://arxiv.org/html/2612.01109v1#S3.F2).*

Turns tactile execution records into reusable, measurement-backed manipulation skills. Later episodes retrieve those skills, check them against live contact signals, and revise or remove rules that no longer hold.

[Paper](https://arxiv.org/abs/2612.01109) · [Code](https://github.com/FVL-Repo/TouchMem)

[Project](https://flyingc2004.github.io/TouchMem/)

### Cléo: From Robot-Use To Robot-Dev Agents

**First release:** 2026-12-01

![Cléo method overview: rebuild a real scene in simulation, generate teacher demonstrations, train a student and deploy it; simulation and real loops revise DAgger data and simulation.](assets/papers/cleo.png)

*Junyi Zhang, Wenli Xiao, Zihan Wang, Jiaxin Ge et al., Cléo, original method overview. [Figure source](https://cleo.blog/#pf).*

Builds simulations and teacher policies, then trains robot policies that execute in real time. Failures in simulation and real-robot rollouts guide DAgger corrections, simulation revisions and repeated retraining.

[Paper](https://cleo.blog/)

### Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

**First release:** 2026-11-30

![Harness² Figure 2: Uses an outer coding agent to build learned skills and visual localizers for fine manipulation.](assets/papers/harness2.png)

*Zekai Li et al., Harness², Figure 2. [Figure source](https://arxiv.org/html/2611.41846v2#S3.F2).*

Uses an outer coding agent to build learned skills and visual localizers for fine manipulation. Failures of the deployed harness trigger retraining, program repair, interface changes or a revised division of control.

[Paper](https://arxiv.org/abs/2611.41846)

[Project](https://galaxygeneralrobotics.github.io/Harness-2/)

### RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling

**First release:** 2026-11-30

![RA-RT Figure 2: Learns a compact planner from paused student rollouts and teacher corrections, then refines it on successful multi-skill executions.](assets/papers/ra-rt.png)

*Chi Zhang et al., RA-RT, Figure 2. [Figure source](https://arxiv.org/html/2611.40946v1#S3.F2).*

Learns a compact planner from paused student rollouts and teacher corrections, then refines it on successful multi-skill executions. The trained planner schedules skills asynchronously so reasoning can overlap robot motion.

[Paper](https://arxiv.org/abs/2611.40946)

[Project](https://research.beingbeyond.com/ra-rt)

### CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation

**First release:** 2026-11-30

![CaAP Figure 2: Keeps scene and program state when execution needs intervention.](assets/papers/caap.png)

*Pianran Huang et al., CaAP, Figure 2. [Figure source](https://arxiv.org/html/2611.40563v1#S2.F2).*

Keeps scene and program state when execution needs intervention. Between trials, LoreCraft converts aligned successes and failures into reusable lessons and executable tools for the next attempt.

[Paper](https://arxiv.org/abs/2611.40563)

[Project](https://hollow2003.github.io/CaAP-ProjectPage/)

### Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware

**First release:** 2026-11-29

![HardwareRSI Figure 2: Uses manipulation failures to redesign the robot’s mechanisms and sensor placement, alongside retained control code and notes.](assets/papers/hardware-rsi.png)

*Yida Yang et al., HardwareRSI, Figure 2. [Figure source](https://arxiv.org/html/2611.39816v1#S1.F2).*

Uses manipulation failures to redesign the robot’s mechanisms and sensor placement, alongside retained control code and notes. Revised designs are tested in later attempts and reused across related tasks.

[Paper](https://arxiv.org/abs/2611.39816)

### EmbodiedBrain: 3D Visual Harness for Embodied Agents

**First release:** 2026-11-29

![EmbodiedBrain Figure 3: Maintains a visualized spatial memory bank that the model can edit while acting.](assets/papers/embodiedbrain.png)

*Xinze Du et al., EmbodiedBrain, Figure 3. [Figure source](https://arxiv.org/html/2611.39655v1#S2.F3).*

Maintains a visualized spatial memory bank that the model can edit while acting. Scene geometry and accumulated scene knowledge persist across goals, while task-local records reset for the next task.

[Paper](https://arxiv.org/abs/2611.39655)

[Project](https://aim-uofa.github.io/EmbodiedBrain/)

### Grounded Recursive Self-Improvement of Robot Agents

**First release:** 2026-11-29

![Grounded RSI Figure 2: Rewrites a frozen robot agent’s text harness using facts grounded in its own measurements.](assets/papers/grounded-rsi.png)

*Zhanjiang Yang et al., Grounded RSI, Figure 2. [Figure source](https://arxiv.org/html/2611.39595v2#S1.F2).*

Rewrites a frozen robot agent’s text harness using facts grounded in its own measurements. Static checks and paired validation decide which revisions are kept before testing transfer to unseen task families.

[Paper](https://arxiv.org/abs/2611.39595)

### Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation

**First release:** 2026-11-29

![Demo2Skill Figure 1: Reconstructs an interactive simulation from a human demonstration and repairs geometry, dynamics and robot motion through simulated tests.](assets/papers/demo2skill.png)

*Zijian Xiao et al., Demo2Skill, Figure 1. [Figure source](https://arxiv.org/html/2611.39453v1#S0.F1).*

Reconstructs an interactive simulation from a human demonstration and repairs geometry, dynamics and robot motion through simulated tests. Verified programs become reusable dexterous skills and training trajectories for downstream policies.

[Paper](https://arxiv.org/abs/2611.39453)

[Project](https://orangerangeangenge.github.io/Demo2Skill/)

### ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video

**First release:** 2026-11-29

![ATLAS Figure 3: Adapts humanoid motion from one human video using learned corrections from robot execution.](assets/papers/atlas.png)

*Junli Ren et al., ATLAS, Figure 3. [Figure source](https://arxiv.org/html/2611.39194v1#S2.F3).*

Adapts humanoid motion from one human video using learned corrections from robot execution. A slower agent also revises scene grounding and outcome checks, retaining experience across episodes within a task session.

[Paper](https://arxiv.org/abs/2611.39194)

[Project](https://atlas-humanoid.github.io/)

### RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving

**First release:** 2026-11-29

![RoboAgentLab Figure B1: a shared agent harness connects robot services and records execution, memory reuse and model-free replay.](assets/papers/roboagentlab.png)

*Jingxiang Guo, Jiaqi Bai, Weize Li, Yujie Zang et al., RoboAgentLab, Figure B1. [Figure source](https://arxiv.org/pdf/2611.39431v1#page=77).*

Links robot execution feedback to reusable memory and tested harness revisions. Its platform study repairs empty-memory prompting, validates the patch, and records its reuse in later robot sessions.

[Paper](https://arxiv.org/abs/2611.39431) · [Code](https://github.com/RoboAgentLab/RoboAgentLab)

[Data](https://huggingface.co/RoboAgentLab/datasets) · [Project](https://roboagentlab.github.io/)

### Structuring Robotic Harnesses Through Adversarial and Collaborative Play

**First release:** 2026-11-27

![RALLY Figure 1: Pairs a robot coding agent with another agent that proposes adversarial scenes or related tasks.](assets/papers/rally.png)

*Hanjun Yoo et al., RALLY, Figure 1. [Figure source](https://arxiv.org/pdf/2611.37676v1#page=1).*

Pairs a robot coding agent with another agent that proposes adversarial scenes or related tasks. Rollout failures refine a shared code policy, which is then frozen for deployment and transfer.

[Paper](https://arxiv.org/abs/2611.37676)

[Project](https://rally-robot.github.io/)

### Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents

**First release:** 2026-11-27

![Predictive Code World Figure 2: Makes a robot coding agent write an executable world model before its skill.](assets/papers/pcw.png)

*Ge Wang et al., Predictive Code World, Figure 2. [Figure source](https://arxiv.org/html/2611.36808v1#S2.F2).*

Makes a robot coding agent write an executable world model before its skill. Development rollouts improve both programs, while injected faults certify which predictions may trigger recovery during deployment.

[Paper](https://arxiv.org/abs/2611.36808)

### RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

**First release:** 2026-11-27

![RoboMite Figure 2: Tests whether experience from earlier manipulation tasks helps with later tasks whose instructions arrive sequentially.](assets/papers/robomite.png)

*Shilin Ma et al., RoboMite, Figure 2. [Figure source](https://arxiv.org/html/2611.37041v1#S3.F2).*

Tests whether experience from earlier manipulation tasks helps with later tasks whose instructions arrive sequentially. Its baselines include reusable skills evolved offline from execution feedback and frozen before evaluation.

[Paper](https://arxiv.org/abs/2611.37041)

### LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?

**First release:** 2026-11-26

![LEAF Figure 1: Separates learning from a robot’s failures from success gained by simply trying again.](assets/papers/leaf.png)

*Yuxiang Xie et al., LEAF, Figure 1. [Figure source](https://arxiv.org/pdf/2611.36670v1#page=2).*

Separates learning from a robot’s failures from success gained by simply trying again. Controlled traps and memory-free retries test whether retained experience improves diagnosis and recovery across attempts.

[Paper](https://arxiv.org/abs/2611.36670)

[Data](https://huggingface.co/datasets/COCOMatrix/LEAF-Bench) · [Project](https://peter-cuhk.github.io/LEAF/)

### Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents

**First release:** 2026-11-25

![x-harness Figure 2: Training failures → revise policy code or shared tool bank → regression evaluation → retain successful changes before held-out testing.](assets/papers/x-harness.png)

*Yuxiang Lai et al., x-harness, Figure 2. [Figure source](https://arxiv.org/pdf/2611.34778v1#page=3).*

Studies robot harness design at scale, including pre-test evolution that revises policy code or shared tools from training failures and keeps changes only after regression checks.

[Paper](https://arxiv.org/abs/2611.34778)

### SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator

**First release:** 2026-11-25

![solve Figure 2: Roll out on spare layouts → reflect on failures → merge recurring lessons into bounded task notes → reuse the retained rules in subsequent episodes.](assets/papers/solve.png)

*Xiang Li et al., solve, Figure 2. [Figure source](https://arxiv.org/html/2611.34750v1#S1.F2).*

Controls manipulation with sparse, ordered keyposes and turns offline rollout reflections into compact task rules reused in later episodes. [RoboDojo-Sim Agent (Separate; w/o Open) Unranked* · Score 79.50 · Success 74.96% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://arxiv.org/abs/2611.34750)

[Project](https://serenos.github.io/solve-website/)

### RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution

**First release:** 2026-11-25

![roboevo2 Figure 2: Policy failures → harness/skill/routing revision → verify repair trajectories → supervised and contrastive policy training → repeat with the updated policy.](assets/papers/roboevo2.png)

*Chenzhi Liu et al., RoboEvo², Figure 2. [Figure source](https://arxiv.org/html/2611.34675v1#S2.F2).*

Co-evolves robot policies and their harnesses: policy failures improve reusable code, skills and routing memory, while verified repairs become training data for the next policy.

[Paper](https://arxiv.org/abs/2611.34675) · [Code](https://github.com/kaiknower/RoboEvo2)

[Models](https://huggingface.co/Liukaikai/RoboEvo2) · [Project](https://kaiknower.github.io/RoboEvo2/)

### SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation

**First release:** 2026-11-25

![seek Figure 2: Execute a procedure → measure successful/failed action effects → consolidate the persistent effect bank → revise uncovered procedural conditions → retry and reuse.](assets/papers/seek.png)

*Zeyang Guan et al., seek, Figure 2. [Figure source](https://arxiv.org/html/2611.33915v1#S3.F2).*

Builds executable procedures and a persistent bank of measured action effects from repeated manipulation attempts. Later attempts reuse this execution knowledge and revise procedures when new conditions appear.

[Paper](https://arxiv.org/abs/2611.33915) · [Code](https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation)

[Project](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/)

### Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery

**First release:** 2026-11-25

![skeptic Figure 2: Execute candidate skill → record grounded events → diagnose and repair → independently reproduce success → promote verified skills into the persistent library.](assets/papers/skeptic.png)

*Wenfang Sun et al., skeptic, Figure 2. [Figure source](https://arxiv.org/html/2611.33560v1#S3.F2).*

Grounds failure diagnosis in measured action effects and admits a discovered skill to its reusable library only after both development success and an independent reproduction check.

[Paper](https://arxiv.org/abs/2611.33560) · [Code](https://github.com/lmsdss/Skeptic)

[Project](https://wenfangsun.com/Skeptic/)

### DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering

**First release:** 2026-11-25

![demofoundry Figure 2: Replay reconstructed interactions → check geometry/interaction agreement → repair executable programs → retain accepted scene assets and programs → generate checked rollouts and policy-training data.](assets/papers/demofoundry.png)

*Ruixiang Wang et al., demofoundry, Figure 2. [Figure source](https://arxiv.org/html/2611.34671v1#S2.F2).*

Uses coding agents to repair executable simulation reconstructions from replay feedback, retaining accepted scenes and programs for new demonstration generation. A learned renderer converts the resulting rollouts into photorealistic robot training data.

[Paper](https://arxiv.org/abs/2611.34671) · [Code](https://github.com/RobbinW/DemoFoundry)

[Data](https://huggingface.co/datasets/RobbinWang123/DemoFoundry) · [Models](https://huggingface.co/RobbinWang123/demofoundry-h3) · [Project](https://robbinw.github.io/DemoFoundry-Web)

### RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills

**First release:** 2026-11-25

![RegHarness Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/regharness.png)

*Shengming Liu et al., RegHarness, Figure 2. [Figure source](https://arxiv.org/html/2611.33739v1#S1.F2).*

Governs which robot actions and skill revisions are retained. Between runs, failure logs guide reusable skill repairs that are tested offline and enabled by the authors.

[Paper](https://arxiv.org/abs/2611.33739)

### Can language models drive a humanoid robot? Introducing AA-Robotics-Sim v0.1

**First release:** 2026-11-25

![Artificial Analysis AA-Robotics-Sim practice workflow: five scene episodes feed camera observations to a language model that writes reusable notes, code and skills.](assets/papers/aa-robotics-sim.png)

*Artificial Analysis, AA-Robotics-Sim v0.1, practice workflow. [Figure source](https://artificialanalysis.ai/articles/aa-robotics-sim#how-it-works).*

Evaluates simulated humanoid agents after five practice episodes per task. Only their written notes, code and skills carry into fresh evaluation runs with new scenes.

[Paper](https://artificialanalysis.ai/articles/aa-robotics-sim)

### RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation

**First release:** 2026-11-24

![roboharness-rl Figure 3: Teacher-success SFT → sample multi-turn robot rollouts → task-outcome rewards and group-relative updates → retain updated model weights → collect further rollouts.](assets/papers/roboharness-rl.png)

*Liyang Li et al., roboharness-rl, Figure 3. [Figure source](https://arxiv.org/html/2611.32016v1#S2.F3).*

Trains a robot-use reasoning policy with multi-turn reinforcement learning from execution outcomes. A compact hierarchical memory harness supports the rollouts, while successful teacher trajectories initialize the policy.

[Paper](https://arxiv.org/abs/2611.32016) · [Code](https://github.com/aim-uofa/RoboHarness-RL)

[Models](https://huggingface.co/RoboHarness-RL) · [Project](https://aim-uofa.github.io/RoboHarness-RL/)

### PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents

**First release:** 2026-11-24

![PyRUA-Dex Figure 2: parallel exploration and shared memory produce a program; stage-wise failure analysis refines it before frozen deployment and real-to-simulation feedback.](assets/papers/pyrua-dex.png)

*Feixiang Ruan et al., PyRUA-Dex, Figure 2. [Figure source](https://arxiv.org/html/2611.33144v1#S3.F2).*

Develops dexterous manipulation programs through parallel exploration, distillation and stage-wise refinement on randomized layouts. The resulting task libraries and frozen programs retain improvements and run without language-model calls.

[Paper](https://arxiv.org/abs/2611.33144)

[Project](https://vme0522.github.io/PyRUA-Dex/)

### Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation

**First release:** 2026-11-24

![Boundary-Aware Policy Learning Figure 3: original method overview showing the execution-feedback and learning workflow.](assets/papers/bapl.png)

*Kaipeng Fang et al., Boundary-Aware Policy Learning, Figure 3. [Figure source](https://arxiv.org/html/2611.32238v1#S2.F3).*

Expands the states from which a manipulation policy can take over from an agent. Successful agent–policy rollouts become training data, allowing later handoffs to happen earlier with fewer agent calls.

[Paper](https://arxiv.org/abs/2611.32238)

[Project](https://kaipengfang.github.io/bapl-agentic-manip)

### MARGIN: A Risk-Aware Agent for Robot Program Refinement

**First release:** 2026-11-24

![MARGIN Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/margin.png)

*Hongbo Duan et al., MARGIN, Figure 2. [Figure source](https://arxiv.org/html/2611.32093v1#S1.F2).*

Uses near misses in successful rollouts to identify fragile robot programs and guide further repairs. Revisions must preserve development success while increasing execution headroom; safe racing reduces evaluation cost.

[Paper](https://arxiv.org/abs/2611.32093)

### RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments

**First release:** 2026-11-24

![RESET Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/reset.png)

*Zheng Sun et al., RESET, Figure 2. [Figure source](https://arxiv.org/html/2611.31894v1#S1.F2).*

Reconstructs and verifies a practice world from one real demonstration, then improves modular robot programs from per-stage failures. The world and fixed criterion transfer across embodiments, while frozen programs execute without language-model calls.

[Paper](https://arxiv.org/abs/2611.31894) · [Code](https://github.com/ZainZh/RESET)

[Project](https://zainzh.github.io/RESET/)

### SkillHarness: Execution-Aware Coordination with Plug-and-Play Skills for Long-Horizon Traversal

**First release:** 2026-11-24

![SkillHarness Figure 1: event-triggered reasoning and guarded skill execution, with an offline logs–review–replay–adopt refinement path.](assets/papers/skillharness.png)

*Bailin He et al., SkillHarness, Figure 1. [Figure source](https://arxiv.org/html/2611.32186v1#S3.F1).*

Uses failed traversal logs to revise and replay-test the prompts and rules governing a fixed locomotion skill library. Adopted configurations persist into later runs, while online checks constrain when skills may switch.

[Paper](https://arxiv.org/abs/2611.32186)

### Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness

**First release:** 2026-11-23

![embo-harness Figure 4: Failure rollouts → distill twelve task-agnostic reminders with task-specific information removed → retain and test reminders → compare against the same harness without them.](assets/papers/embo-harness.png)

*Xiao-Ming Wu et al., embo-harness, Figure 4. [Figure source](https://arxiv.org/html/2611.31201v1#S3.F4).*

Evaluates frontier-model robot harness choices, including an RSI ablation that distills failure rollouts into reusable, task-agnostic reminders. Those reminders reduce performance in this study and are omitted from its final recipe.

[Paper](https://arxiv.org/abs/2611.31201) · [Code](https://github.com/DravenALG/Embo-Harness)

[Project](https://dravenalg.github.io/projects/Embo-Harness/)

### Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation

**First release:** 2026-11-23

![real2worlds2real Figure 2: Real feedback → refine visual/physical world models and skill-learning procedures → validate transfer → retain reusable skills and system procedures → improve the next task.](assets/papers/real2worlds2real.webp)

*Jinzhong Gu et al., real2worlds2real, Figure 2. [Figure source](https://arxiv.org/html/2611.31098v1#S2.F2).*

Uses execution feedback to refine simulated worlds and robot skills in a real-to-simulation-to-real loop. Verified world-building procedures and learned skills are retained for transfer and composition across tasks.

[Paper](https://arxiv.org/abs/2611.31098) · [Code](https://github.com/real2worlds2real/real2worlds2real)

[Project](https://real2worlds2real.github.io/)

### ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation

**First release:** 2026-11-23

![reweave Figure 2: Execute harness candidates → infer physical dependencies from trials → select parents and revise harnesses → evaluate candidates → meta-distill specialist experience into a retained shared harness.](assets/papers/reweave.png)

*Yicheng Xu et al., reweave, Figure 2. [Figure source](https://arxiv.org/html/2611.31053v1#S1.F2).*

Evolves robot harnesses using execution feedback organized into physical task-dependency topologies. It then distills specialized harnesses into a reusable shared harness that can continue improving across tasks.

[Paper](https://arxiv.org/abs/2611.31053) · [Code](https://github.com/xuyicheng-zju/ReWeave)

[Project](https://xuyicheng-zju.github.io/ReWeave/)

### SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems

**First release:** 2026-11-23

![supernav-15 Figure 2: Explore and observe → selectively create map-grounded memory nodes → retain annotated occupancy map across sessions → relocalize from new observations → reuse and extend memory.](assets/papers/supernav-15.png)

*Jiarui Guo et al., supernav-15, Figure 2. [Figure source](https://arxiv.org/html/2611.29912v2#S2.F2).*

Retains map-grounded spatial memory built during exploration and reuses it across navigation sessions. Agent-guided relocalization lets the robot recover its position in the saved map and pursue later object goals.

[Paper](https://arxiv.org/abs/2611.29912) · [Code](https://github.com/zju3dv/SuperNav/tree/main/SuperNav_v1_5)

[Project](https://zju3dv.github.io/SuperNav-1.5/)

### Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation

**First release:** 2026-11-23

![Robo-MOPD Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/robo-mopd.png)

*Xinxin Liu et al., Robo-MOPD, Figure 2. [Figure source](https://arxiv.org/html/2611.30997v1#S3.F2).*

Trains one generalist robot planner on its own closed-loop simulation rollouts, supervised token by token by domain-specific teachers. Repeated rollout collection and weight updates consolidate skills across incompatible robot interfaces.

[Paper](https://arxiv.org/abs/2611.30997)

### Calibrating World Action Models: From Adaptive System 2 Takeover to Self-Evolution

**First release:** 2026-11-23

![Judgment-in-the-Loop Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/jil.png)

*Wenhao Li et al., Judgment-in-the-Loop, Figure 2. [Figure source](https://arxiv.org/html/2611.30188v1#S2.F2).*

Learns a confidence judge from rollout outcomes to decide when a world-action model needs agent intervention. Successful takeover experience then updates the action model, with anchoring and confidence gates to protect existing skills.

[Paper](https://arxiv.org/abs/2611.30188)

### Agent on Guard: Self-Improving Runtime Intervention for Robust Robotic Manipulation

**First release:** 2026-11-23

![Agent on Guard Figure 1: original method overview showing the execution-feedback and learning workflow.](assets/papers/agent-on-guard.png)

*Gengming Cui et al., Agent on Guard, Figure 1. [Figure source](https://arxiv.org/html/2611.30101v1#S1.F1).*

Improves when an agent should interrupt a frozen policy, how it recovers and when control should return. Downstream progress and recurring failures refine reusable recovery skills and handoff conditions under physical time constraints.

[Paper](https://arxiv.org/abs/2611.30101)

### EvoTER: Evolving Embodied Agents via Tool-Use Experience and Reflection

**First release:** 2026-11-20

![EvoTER overview: execution tools and a persistent skill library connected to Explorer, Diagnoser and Validator revision-and-acceptance stages.](assets/papers/evoter.png)

*Yingting Zhou et al., EvoTER, Figure 1. [Figure source](https://arxiv.org/html/2611.27797v1#S2.F1).*

Turns robot execution traces into reusable tool-use skills while keeping model weights fixed. It retains revisions that improve complete-task validation success and continues refining the library from real-robot feedback.

[Paper](https://arxiv.org/abs/2611.27797)

[Project](https://evoter-project.github.io/)

### NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation

**First release:** 2026-11-20

![NavRSI overview showing isolated navigator and designer inputs, harness and experience updates across rounds, and the resulting navigation harness.](assets/papers/navrsi.png)

*Guangzhao Dai et al., NavRSI, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2611.27499v1#S3.F2).*

Rewrites a frozen navigation model’s harness using execution logs and failure diagnostics. A designer retains effective code changes and optimization notes, while the deployed navigator uses RGB observations and primitive actions.

[Paper](https://arxiv.org/abs/2611.27499)

[Project](https://daiguangzhao.github.io/NavRSI)

### Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation

**First release:** 2026-11-20

![Embodied-Harness Figure 1: original method overview showing the execution-feedback and learning workflow.](assets/papers/embodied-harness.png)

*Zhenxuan Fan et al., Embodied-Harness v2, Figure 1. [Figure source](https://arxiv.org/html/2611.27689v2#S2.F1).*

Uses an Actor to execute robot tasks and a Reflector to turn observed failures into reusable guidance. Hierarchical memory retains experience while successive attempts refine the execution harness without weight updates.

[Paper](https://arxiv.org/abs/2611.27689)

[Project](https://embodied-harness.github.io/)

### γ-Scape: An Agent-Centric World for Mobile Embodied Intelligence

**First release:** 2026-11-20

![γ-Scape Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/gamma-scape.png)

*Xiaotao Zhang et al., γ-Scape, Figure 2. [Figure source](https://arxiv.org/html/2611.27306v1#S3.F2).*

Provides mobile-manipulation tasks, execution traces and goal evaluators for experience-driven development. Its case studies retain failure records and use them to revise executable programs for later runs.

[Paper](https://arxiv.org/abs/2611.27306)

### Alignment Drives Reuse: Learning Generalizable Robot-Use Agents from Heterogeneous Experience

**First release:** 2026-11-19

![UniCraft Figure 3: original method overview showing the execution-feedback and learning workflow.](assets/papers/unicraft.png)

*Ziyue Wang et al., UniCraft, Figure 3. [Figure source](https://arxiv.org/html/2611.26376v1#S3.F3).*

Aligns robot interfaces and geometric conventions so experience from different embodiments can improve one shared skillset. Validated skill and orchestration updates persist, then remain frozen during transfer to new robots and tasks.

[Paper](https://arxiv.org/abs/2611.26376)

### EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL

**First release:** 2026-11-19

![EmbodyAgent Figure 1: original method overview showing the execution-feedback and learning workflow.](assets/papers/embodyagent.png)

*Wei Dai et al., EmbodyAgent, Figure 1. [Figure source](https://arxiv.org/html/2611.26196v1#S3.F1).*

Post-trains a code-writing robot agent with successful teacher traces followed by online reinforcement learning. Task outcomes and runtime-error penalties update the student while failure-category monitoring stabilizes executable-code learning.

[Paper](https://arxiv.org/abs/2611.26196)

### A²-VLA: Adapting Vision-Language-Action Policies to New Tools through Agentic Affordance Discovery

**First release:** 2026-11-19

![A²-VLA Figure 2: original method overview showing the execution-feedback and learning workflow.](assets/papers/a2-vla.png)

*Chenyuan Zhou et al., A²-VLA, Figure 2. [Figure source](https://arxiv.org/html/2611.25656v1#S4.F2).*

Tests and revises hypotheses about a tool’s functional geometry in reconstructed scenes. Validated affordance-extraction procedures accumulate in a reusable library and condition a VLA policy for unseen tools.

[Paper](https://arxiv.org/abs/2611.25656)

### RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop

**First release:** 2026-11-18

![RoboBuilder hardware-feedback loop: simulated pass, physical failure, simulator correction, redesigned robot and successful real crossing.](assets/papers/robobuilder.png)

*Ghadi Nehme et al., RoboBuilder, Figure 3, hardware-feedback loop panel. [Figure source](https://arxiv.org/html/2611.23855v1#S2.F3).*

Benchmarks agents that revise robot hardware, motor programs and simulator code from simulation and physical-test feedback. Videos of real failures drive redesigns that are rebuilt and tested on the same obstacle course.

[Paper](https://arxiv.org/abs/2611.23855) · [Code](https://github.com/ghadinehme/RoboBuilder)

[Data](https://huggingface.co/datasets/DeCoDELab/RoboBuilder) · [Project](https://ghadinehme.com/robobuilder.github.io/)

### InteractVLA: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation

**First release:** 2026-11-17

![InteractVLA Figure 3: original method overview showing the execution-feedback and learning workflow.](assets/papers/interactvla.png)

*Chen Zhao et al., InteractVLA, Figure 3. [Figure source](https://arxiv.org/html/2611.22584v1#S1.F3).*

Makes a frozen VLA geometrically steerable and exposes predicted motion for agent inspection. Across practice attempts, execution feedback improves reusable target-setting and motion-correction programs.

[Paper](https://arxiv.org/abs/2611.22584) · [Code](https://github.com/LingwuPro/InteractVLA)

[Project](https://lingwupro.github.io/InteractVLA/)

### Training Reasoning Models in Simulation to Natively Use Real Robots

**First release:** 2026-11-13

![PEAR Figure 1: simulated robot rollouts and rewards train a reasoning policy that transfers to a real robot.](assets/papers/pear.png)

*Jiaming Tang et al., PEAR technical report, Figure 1. [Figure source](https://arxiv.org/html/2611.18562v1#S0.F1).*

Uses simulated robot-task success to improve a reasoning policy through reinforcement learning. PEAR-Fast checkpoints have been withdrawn for retraining; the training recipes remain available.

[Paper](https://arxiv.org/abs/2611.18562) · [Code](https://github.com/mit-han-lab/pear)

[Models](https://huggingface.co/collections/mit-han-lab/pear) · [Project](https://mit-han-lab.github.io/pear-blog/)

### ESI: An Embodied Self-Improvement Flywheel for LLM-VLA Agents

**First release:** 2026-11-13

![ESI: execution records update prompt guidance, shared skills and VLA policy weights.](assets/papers/esi.png)

*Yundi Cai et al., ESI v2, Figure 2. [Figure source](https://arxiv.org/html/2611.18176v2#S3.F2).*

Uses LLM–VLA interaction to improve decision prompts, reusable skills, and the action policy together. Effective corrections and student actions, including useful segments of failed episodes, feed later training and collection rounds.

[Paper](https://arxiv.org/abs/2611.18176) · [Code](https://github.com/ZERITH-ZLab/ESI)

[Models](https://huggingface.co/Embodied-Self-Improvement/ESI-pi05) · [Project](https://zerith.com/blog/esi/)

### ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience

**First release:** 2026-11-12

![ACE-CaP-0: from policy development to standalone execution. (a) The coding agent writes and revises an executable policy using real-world feedback, with a shared robot toolbox that supports both policy execution and dire](assets/papers/ace-cap-0.png)

*CaP Team et al., ACE-CaP-0, Figure 5. [Figure source](https://arxiv.org/html/2611.16872v1#S3.F5).*

Refines reusable robot-control programs from physical execution feedback, requesting demonstrations and simulator trials when needed. The retained programs run with perception and control but no coding agent at deployment.

[Paper](https://arxiv.org/abs/2611.16872)

[Project](https://acerobotics2025.github.io/ACE-CaP/)

### What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation

**First release:** 2026-11-12

![H2E v3: two rounds of successful-session distillation, with the second round restarting the agent from the adapted VLA’s training-scene failures.](assets/papers/h2e-v3.png)

*Jinze Tao et al., H2E v3, Figure 2. [Figure source](https://arxiv.org/html/2611.16246v3#S2.F2).*

Distills successful navigation-agent sessions into a VLA through task-level relabeling and progress masking. A second round collects recovery sessions from the adapted VLA’s training-scene failures, then updates it to navigate without the planner.

[Paper](https://arxiv.org/abs/2611.16246)

### Agentic-Teacher: An Agentic Data Engine for Failure-Driven VLA Post-Training

**First release:** 2026-11-12

![Agentic-Teacher: failure diagnosis, validated code-policy repairs, trajectory curation and VLA post-training.](assets/papers/agentic-teacher.png)

*Gongyue Teng et al., Agentic-Teacher, Figure 1. [Figure source](https://arxiv.org/html/2611.17394v1#S1.F1).*

Diagnoses VLA failures and develops reusable code policies that generate corrective demonstrations. It filters and adapts those trajectories before post-training a VLA that runs without the coding agent.

[Paper](https://arxiv.org/abs/2611.17394)

### JustRUA: A Controlled Study of GPT-6 Robot-Use Agents

**First release:** 2026-11-11

![The testbed loop and the four axes of the study. The model issues a command, the unchanged planner turns it into a motion, and the simulator returns the next observation and, at the end, the score. Solid blue outlines ma](assets/papers/justrua.png)

*Zefan Wang et al., JustRUA, Figure 2. [Figure source](https://arxiv.org/html/2611.16009v1#S2.F2).*

Separates the effects of robot harnesses, action interfaces, experience reuse, and scene geometry in controlled experiments. Its experience-reuse ablations test whether demonstrations and self-written skills help beyond a simpler fixed harness.

[Paper](https://arxiv.org/abs/2611.16009) · [Code](https://github.com/ZefanW/JustRUA)

[Project](https://zefanw.github.io/JustRUA)

### RoboACE: Adversarial Co-Evolution for Robot Self-Improvement

**First release:** 2026-11-09

![Alternating revisions connect challenge production and execution. The curriculum side uses prior capability evidence to probe a fixed execution deployment. Admitted conditions form a fixed snapshot for comparing executio](assets/papers/roboace.svg)

*Delin Zhao et al., RoboACE, Figure 2. [Figure source](https://arxiv.org/html/2611.13034v1#S3.F2).*

Alternates improvements to a practice-generating curriculum and an execution harness around frozen models. Fixed challenge snapshots test whether reusable execution revisions address the weaknesses found during practice.

[Paper](https://arxiv.org/abs/2611.13034)

### Flip Anything with Agentic Robotics Self-Learning

**First release:** 2026-11-09

![self-learning loop; evaluation traces guide reusable graph-code revisions.](assets/papers/flipanything.png)

*Shuangyu Xie et al., Flip Anything, Figure 2. [Figure source](https://arxiv.org/html/2611.11941v1#S2.F2).*

Uses simulation failures to develop and revise reusable bimanual flipping strategies. The resulting graph program combines grasping, handover, pushing, and recovery, with physical-robot demonstrations.

[Paper](https://arxiv.org/abs/2611.11941)

[Project](https://berkeleyautomation.github.io/flipanything/)

### World In-Context Learning for Agentic Robot Manipulation

**First release:** 2026-11-09

![RoboScript method overview from the official project.](assets/papers/roboscript.webp)

*Heng Fang et al., RoboScript, Figure 4. [Figure source](https://ArcheOne-AI.github.io/RoboScript/static/images/3-RoboScript.webp).*

Rehearses a manipulation task in simulation and stores execution lessons as reusable Task Memory. RoboScript freezes that memory for new scenes and uses later reflection to guide subsequent improvement rounds.

[Paper](https://arxiv.org/abs/2611.12885) · [Code](https://github.com/ArcheOne-AI/RoboScript)

[Project](https://ArcheOne-AI.github.io/RoboScript)

### Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents

**First release:** 2026-11-08

![Overview of SimplEvo. During online adaptation (left), an annotator instance of GPT-6-Astra reviews one training demonstration and writes a coordinate-free task memory of the stages and the completed state, and after eve](assets/papers/simplevo.png)

*Yifei Yao et al., SimplEvo, Figure 2. [Figure source](https://arxiv.org/html/2611.11509v1#S3.F2).*

Reviews training episodes to rewrite a bounded text memory of procedures, completion checks, and recovery lessons. The fixed memories then guide direct robot control in new scenes and can transfer to other models.

[Paper](https://arxiv.org/abs/2611.11509)

### REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning

**First release:** 2026-11-07

![The REINS framework. Phase 1 (offline): learn dynamics 𝒢^,ℱ^\hat{\mathcal{G}},\hat{\mathcal{F}} and compile rules into initial memory ℛ0\mathcal{R}_{0}. Phase 2 (online): per-scene retrieval and rollout-based verificatio](assets/papers/reins.png)

*Zhihong Cui et al., REINS, Figure 2. [Figure source](https://arxiv.org/html/2611.10748v1#S4.F2).*

Checks language-model trajectory rules against a dynamics model before storing them in an indexed memory. Familiar driving scenes reuse verified rules, while new scenes trigger further rule acquisition.

[Paper](https://arxiv.org/abs/2611.10748) · [Code](https://github.com/ZhihongCui/REINS)

### ReSkill: Selective Self-Improvement for Robot Manipulation

**First release:** 2026-11-07

![ReSkill constructs and improves an executable task policy. An instruction and a skill library define a task graph and its node–skill bindings. Trial execution exposes planning or skill gaps, prompting task-level graph re](assets/papers/reskill.png)

*Zheng Sun et al., ReSkill, Figure 2. [Figure source](https://arxiv.org/html/2611.10510v1#S2.F2).*

Locates manipulation failures in an object-centric task graph and selectively repairs stage logic or reusable skills. Full-task tests and paired comparisons decide which revisions to retain for agent-free execution.

[Paper](https://arxiv.org/abs/2611.10510) · [Code](https://github.com/ZainZh/ReSkill)

[Project](https://zainzh.github.io/ReSkill/)

### On Agentic Manipulation Policies

**First release:** 2026-11-06

![AMP1 harness. The generalist AI model controls the robot via Python code that runs in a persistent interpreter. The generalist model builds its own skills on top of the harness SDK. The SDK’s functions fall into three gr](assets/papers/amp1.png)

*Chen Chen et al., AMP1 v2, Figure 6. [Figure source](https://arxiv.org/html/2611.09892v2#S4.F6).*

Extends direct manipulation control with a persistent store of lessons from earlier robot episodes. The revised study tests memory formats, transfer from stronger to weaker models, and practice batch sizes.

[Paper](https://arxiv.org/abs/2611.09892) · [Code](https://github.com/apple-aiml-research/ml-amp)

[Project](https://apple-aiml-research.github.io/ml-amp/)

### Toward the Era of Agentic Embodied Intelligence

**First release:** 2026-11-06

![The A2-MEAS framework. The MetaBrain coordinates task reasoning and recovery. Grounding agents provide specialized evidence. The correction interface combines recovery language, spatial evidence, executed history, and a ](assets/papers/a2-meas.png)

*Chao Liang et al., A2-MEAS, Figure 1. [Figure source](https://arxiv.org/html/2611.09124v1#S1.F1).*

Learns an action-policy adapter from corrective guidance, spatial evidence, and recorded execution history. The retained correction parameters let a frozen base policy use that experience when recovering from later failures.

[Paper](https://arxiv.org/abs/2611.09124)

### A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics

**First release:** 2026-11-06

![Overview of our controlled study of agentic robot self-learning of model, skill, feedback, and curriculum design. A coding agent initializes a policy π0\pi_{0}, executes the current policy πk\pi_{k} in simulation, receiv](assets/papers/controlled-agentic-robotics.png)

*Kaiyuan Chen et al., controlled self-learning study, Figure 2. [Figure source](https://arxiv.org/html/2611.09030v1#S1.F2).*

Tests how model capability, skill priors, feedback, and curriculum affect iterative robot-code improvement. The controlled study examines which execution evidence helps agents diagnose failures and revise policies effectively.

[Paper](https://arxiv.org/abs/2611.09030)

### Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents

**First release:** 2026-11-06

![Flex-RSI at a glance. (a) The RSI loop. In each round, the executor edits the task solution, which is kept or reverted according to its score on held-out validation data; the improver then edits the harness, including th](assets/papers/flex-rsi.png)

*Jingdong Zhang et al., Flex-RSI, Figure 1. [Figure source](https://arxiv.org/html/2611.08946v1#S1.F1).*

Benchmarks agents that revise both task solutions and their own harnesses under fixed budgets. Robot-action tasks use held-out validation to retain candidates and hidden tests to measure the final result.

[Paper](https://arxiv.org/abs/2611.08946) · [Code](https://github.com/flex-rsi/rsi-bench)

[Data](https://huggingface.co/datasets/Flex-RSI/RSI-Dataset) · [Project](https://flex-rsi.github.io)

### Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement

**First release:** 2026-11-05

![Overview of the self-improvement loop. Left, learning: the actor (GPT-6 Astra, high reasoning effort) writes and executes Python cells that call the robot’s primitives on five development layouts, and sees the result of ](assets/papers/rsijudge.png)

*Wenbo Huang et al., RSIJudge, Figure 2. [Figure source](https://arxiv.org/html/2611.08318v1#S3.F2).*

Tests whether exposing benchmark success criteria improves task execution or encourages verifier overfitting. It compares retained skill libraries under original and instruction-faithful criteria, including transfer to new tasks.

[Paper](https://arxiv.org/abs/2611.08318) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/RSIJudge)

[Project](https://dagroup-pku.github.io/PyRUA-Lean/RSIJudge)

### RoboARCade: Benchmarking Agentic Robot Control

**First release:** 2026-11-05

![Representative tasks from RoboARCade. The benchmark includes 22 tasks spanning single and bimanual manipulation, assembly, physical puzzles, and biolab-inspired procedures. This figure shows 20 of them. Tasks require com](assets/papers/roboarcade.png)

*Satvik Sharma et al., RoboARCade, Figure 1. [Figure source](https://arxiv.org/html/2611.08209v1#S1.F1).*

Evaluates long-horizon robot control and improvement from reusable demonstrations and self-revised prompts. Agents use graded rollout feedback to update a task-specific harness file for fresh sessions.

[Paper](https://arxiv.org/abs/2611.08209)

### PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World

**First release:** 2026-11-04

![pyrua-real Figure 2: Execute real robot program → collect observed failures and facts → researcher diagnoses and engineer revises code → test revised program → retain verified experience, skills and implementations.](assets/papers/pyrua-real.png)

*Qiang Wang et al., pyrua-real, Figure 2. [Figure source](https://arxiv.org/html/2611.06768v1#S3.F2).*

Uses a researcher–engineer loop to explore real robot tasks, diagnose execution failures and revise standalone control programs. Verified facts, experience and skills persist between improvement rounds.

[Paper](https://arxiv.org/abs/2611.06768)

[Project](https://dagroup-pku.github.io/PyRUA-Lean/real/)

### PyRUA-DataFarm: LLM Agent as a Cost-Efficient Teleoperator for Real-Ready Robot Data

**First release:** 2026-11-03

![PyRUA-DataFarm Figure 3: grounding, task and expert code, simulated episodes, video rendering and admission, with rejected outputs routed back to the responsible stage.](assets/papers/pyrua-datafarm.png)

*Kewei Zhang, Juncheng Ma et al., PyRUA-DataFarm, Figure 3. CC BY 4.0. [Figure source](https://arxiv.org/html/2611.05320v1#S4.F3).*

Refines and retains robot expert programs from simulator feedback to generate training demonstrations. Released code adds chained SolarRenderer windows for rendering multi-view demonstration videos.

[Paper](https://arxiv.org/abs/2611.05320) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/DataFarm)

[Project](https://dagroup-pku.github.io/PyRUA-Lean/DataFarm/)

### TAMPAgent: Agentic Belief-Space Planning for Mobile Manipulation

**First release:** 2026-11-02

![TAMPAgent Figure 4: agent hypotheses, planner constraints, tool certification, execution and replanning.](assets/papers/tampagent.png)

*Utkarsh A. Mishra et al., TAMPAgent, Figure 4. CC BY 4.0. [Figure source](https://arxiv.org/html/2611.03584v1#S3.F4).*

Combines an agent with belief-space task-and-motion planning. A single-task self-improvement study retains memory between attempts, allowing earlier failures to guide later solutions.

[Paper](https://arxiv.org/abs/2611.03584)

[Project](https://umishra.me/TAMPAgent/)

### RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory

**First release:** 2026-10-30

![RoboArchitect Figure 2: a coding model diagnoses rollouts and evolves a frozen policy’s harness and persistent memory.](assets/papers/roboarchitect.png)

*Shengguang Wu et al., RoboArchitect, Figure 2. [Figure source](https://arxiv.org/html/2610.42141v1#S2.F2).*

A coding model studies robot rollouts and repeatedly improves the tools, control routines and persistent memory around a frozen VLA policy. The resulting harness is evaluated on unseen scenes and tasks.

[Paper](https://arxiv.org/abs/2610.42141) · [Code](https://github.com/roboarchitect-ai/RoboArchitect)

[Project](https://roboarchitect-ai.github.io/)

### REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control

**First release:** 2026-10-30

![REA Figure 3: asynchronous policy dispatch from route memory and a boundary-triggered judge gate, compared with blocking control loops.](assets/papers/rea.png)

*Pengfei Zhou et al., REA, Figure 3. CC BY-NC-SA 4.0. [Figure source](https://arxiv.org/html/2610.42053v1#S1.F3).*

Retains development success statistics to route among reusable robot policies, including ASPIRE’s refined and evolved code. It evaluates this memory and a failure-judging gate on held-out episodes.

[Paper](https://arxiv.org/abs/2610.42053) · [Code](https://github.com/InfRec-Cardinal/REA)

[Project](https://mikeeeeeeeeeeeeee.github.io/REA/)

### BioAgent: Self-Directed Skill Acquisition and Capability Growth for Long-Horizon Laboratory Protocols

**First release:** 2026-10-30

![BioAgent Figure 2: requirement analysis, capability matching, targeted teaching, execution verification and offline learning return validated skills to future planning.](assets/papers/bioagent.png)

*Gaojing Zhang et al., BioAgent, Figure 2. [Figure source](https://arxiv.org/html/2610.41383v1#S2.F2).*

Uses execution records to identify missing laboratory skills, request human teaching when needed, and validate new or revised skills. Accepted experience supports offline policy updates and reusable task packages.

[Paper](https://arxiv.org/abs/2610.41383)

[Project](https://suiuko.github.io/bioagentweb/)

### TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents

**First release:** 2026-10-30

![TinyAstral Figure 2: statistically gated harness evolution, teacher-trajectory distillation and deployment of small students in the same harness.](assets/papers/tinyastral.png)

*Kehong Gong et al., TinyAstral v2, Figure 2. [Figure source](https://arxiv.org/html/2610.41216v2#S3.F2).*

Improves a frozen teacher’s tools, memory and recovery through statistically gated harness edits, then distills its trajectories into small agents. The release now includes an AgileX Piper dual-arm adapter and four recorded real-robot episodes.

[Paper](https://arxiv.org/abs/2610.41216) · [Code](https://github.com/Garfield-kh/TinyAstral)

[Data](https://huggingface.co/datasets/kehong/TinyAstral-SFT) · [Models](https://huggingface.co/kehong/TinyAstral-weights) · [Project](https://garfield-kh.github.io/TinyAstral/)

### Gym-Anything for Robotics: Scaling physical simulations with digital agents

**First release:** 2026-10-29

![Gym-Anything Figure 2: simulation selection, creation and audit, task generation, and learning from repeated attempts and privileged experience.](assets/papers/gym-anything-robotics.png)

*Pranjal Aggarwal and Sean Welleck, Gym-Anything for Robotics, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.40565v1#S1.F2).*

Builds audited robot simulations and evaluates agents that retain notes and code across attempts. The latest code release adds wrist and head views and makes robot cameras the default observations.

[Paper](https://arxiv.org/abs/2610.40565) · [Code](https://github.com/gym-anything/robotics)

[Project](https://gym-anything.github.io/robotics/)

### Ask to Evolve: A Unified Harness for Lifelong Embodied Navigation with Hybrid Action Space and Persistent Memory

**First release:** 2026-10-29

![EvoLife Figure 2: hybrid navigation actions, active interaction and persistent spatial memory retain experience for future tasks.](assets/papers/evolife.png)

*Kai Sheng et al., EvoLife, Figure 2. [Figure source](https://arxiv.org/html/2610.39446v1#S3.F2).*

Combines navigation with active requests for guidance and persistent spatial memory. It retains place descriptions, observations and interaction history to improve later visits and tasks.

[Paper](https://arxiv.org/abs/2610.39446)

[Project](https://kai-sheng-caesar.github.io/EvoLife-Web/)

### RobotAgentBench: Towards Open-world Robot Autonomy

**First release:** 2026-10-26

![RobotAgentBench Figure 1: household environments, composable tasks and task-level and open-ended scenario evaluation.](assets/papers/robotagentbench.png)

*Lingjun Mao et al., RobotAgentBench, Figure 1. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.34649v1#S1.F1).*

Benchmarks household robot agents that revise and retain reusable control tools from execution feedback. Compares recursive self-improvement across task-level capabilities and open-ended home scenarios.

[Paper](https://arxiv.org/abs/2610.34649) · [Code](https://github.com/AetherLabsAI/RobotAgentBench)

[Data](https://huggingface.co/datasets/AetherLabs-AI/RobotAgentBench-TrainingData) · [Models](https://huggingface.co/AetherLabs-AI/InternVLA-A1.5-RAB) · [Project](https://aetherlabsai.github.io/RobotAgentBench/)

### R²SI: Recursive Robot Self-Improvement via a Bi-Level Agentic System with Agent–Model Co-Evolution

**Report released:** 2026-10-24

Technical report date; the project was announced on 2026-10-17.

![Figure 1: a Recursion Agent tests and releases harness and reactive-model updates for an inner Robot Agent.](assets/papers/worldscape-r2si.png)

*Manifold AI Team, R²SI technical report, Figure 1. [Figure source](https://r2si.worldscape.io/report.pdf#page=2).*

Uses a Robot Agent to execute tasks and a Recursion Agent to improve reusable skills and train the reactive model from rollout feedback. [RoboDojo-Sim Agent (Separate; w/o Open) #1 · Score 45.93 · Success 37.31% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://r2si.worldscape.io/report.pdf)

[Models](https://huggingface.co/manifoldai-research/WorldScape-R2SI) · [Project](https://r2si.worldscape.io/)

### From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation

**First release:** 2026-10-21

![SERA v2 Figure 2: agentic execution with a frozen VLA and rollout-based diagnosis, harness revision, verification and selection.](assets/papers/sera-v2.png)

*Tingwen Du et al., SERA v2, Figure 2. [Figure source](https://arxiv.org/html/2610.29560v2#S3.F2).*

Improves a planning harness from robot rollouts while keeping the low-level VLA fixed. The revised study adds real-robot tasks with one round of human-reviewed harness corrections.

[Paper](https://arxiv.org/abs/2610.29560) · [Code](https://github.com/StevenKKXS/SERA)

[Project](https://stevenkkxs.github.io/sera-webpage/)

### Where is Physical RSI capability from? An Observational Scaling Law of LLM-as-policy

**First release:** 2026-10-19

![PhysRSI-Eval workflow: initial evaluation is followed by budgeted attempts with persistent skills, tools, policies, and memory.](assets/papers/physrsi-eval.jpg)

*Zekai Li et al., Where is Physical RSI capability from? An Observational Scaling Law of LLM-as-policy. Core method figure from the official paper/project. [Figure source](https://physrsi-eval.github.io/).*

Evaluates how robot agents improve across repeated attempts, measuring learning speed, interaction cost, and generalization.

[Paper](https://arxiv.org/abs/2610.26848) · [Code](https://github.com/PhysRSI-Eval/PhysRSI-Eval-code)

[Project](https://physrsi-eval.github.io/)

### HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World

**First release:** 2026-10-16

![HexaShell v3 Figure 2: shared robot API, sandboxed Python execution, grounded perception and adapters, with optional retained task skills.](assets/papers/hexashell-v3.png)

*Hongcheng Gao, Jianshu Zeng et al., HexaShell v3, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.23479v3#S2.F2).*

Shares general robot-control tools across simulators and physical robots, with optional reusable skills drafted from execution records and reviewed by people. The release adds humanoid and dexterous-hand adapters and a guide for adapting the harness to new platforms. [RoboDojo-Sim Agent (HexaShell; Separate; w/o Open) Unranked* · Score 89.80 · Success 87.52% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://arxiv.org/abs/2610.23479) · [Code](https://github.com/HexaFuture/HexaShell)

[Project](https://hexafuture.ai/blog/hexashell/)

### InstAgent: A Recursively Self-Improving Agent Operating System for Heterogeneous Robot Collaboration

**First release:** 2026-10-16

![InstAgent Figure 2: BT-based RSI from Skill BTs to collaboration programs. (a) Skill BTs provide reusable capability procedures for task composition. (b) HeteroComposer binds retrieved subtrees to task-specific roles and arguments and composes them with inter-](assets/papers/instagent.png)

*Haoyang Luo et al., InstAgent, Figure 2. [Figure source](https://arxiv.org/html/2610.23098v1#S3.F2).*

Turns execution-time corrections into validated collaboration behavior trees that can be reused by robot teams. Shared multimodal memory preserves context for later tasks and handoffs.

[Paper](https://arxiv.org/abs/2610.23098)

[Project](https://instagent01.github.io/)

### CoEvolve: Self-Evolving Code Policies from Skills to Strategies for Humanoid Robots

**First release:** 2026-10-16

![CoEvolve Figure 2: Framework of CoEvolve . The Task Orchestrator commits a team subtask, which the Policy Coder grounds into executable robot policies. Physical verification accepts or rejects the resulting transition; rejected executions trigger structured c](assets/papers/coevolve.png)

*Zicheng Liu et al., CoEvolve, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.23288v1#S1.F2).*

Revises multi-humanoid coordination code from verified physical transitions while keeping motor skills fixed. Accepted coordination examples and experience guide later runs.

[Paper](https://arxiv.org/abs/2610.23288)

### CarryOn: A Dual-Loop Harness for Personalized and Reliable Robot Assistance

**First release:** 2026-10-15

![CarryOn Figure 2: Two loops, one task context. The planning loop grounds a request in persistent context and dispatches supported subtasks. The execution loop retains the VLA for manipulation, with proactive shielding before hazardous contact and recovery af](assets/papers/carryon.png)

*Zixuan Wang et al., CarryOn, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.21453v1#S3.F2).*

Keeps revisable user and scene memory for personalized robot assistance. Reflection on failed rollouts refines reusable recovery skills around a frozen VLA policy.

[Paper](https://arxiv.org/abs/2610.21453) · [Code](https://github.com/JIA-Lab-research/CarryOn)

[Project](https://vincent2311.github.io/Projects/CarryOn/)

### Has GPT-6-Astra Achieved Embodied Intelligence?

**First release:** 2026-10-15

![In-context learning protocol. For each task, GPT-6-Astra studies the training data and writes a knowledge package KK, which is frozen before testing. Each test episode starts a fresh session with KK and runs under the st](assets/papers/sensenova-roborsi.svg)

*SenseNova et al., embodied-intelligence report, Figure 2. [Figure source](https://arxiv.org/html/2610.22471v2#S2.F2).*

Studies how training-set experience becomes frozen knowledge packages for robot control. Related releases now include 27B and 9B policies, model–harness co-evolution tools and GGUF weights. [RoboDojo-Sim Agent (Separate; w/o Open) Unranked* · Score 57.10 · Success 49.17% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://arxiv.org/abs/2610.22471) · [Code](https://github.com/OpenSenseNova/SenseNova-RoboRSI)

[Data](https://huggingface.co/datasets/sensenova/SenseNova-RoboRSI-Packages) · [Models](https://huggingface.co/sensenova/SenseNova-RoboRSI-27B) · [Project](https://www.sensenova.ai/has-gpt-6-astra-achieved-embodied-intelligence)

### EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence

**First release:** 2026-10-13

![EmbodiedEvo method: Playground feedback evolves Skills and Lessons before a frozen harness transfers to fresh Test agents.](assets/papers/embodiedevo.webp)

*Wenyi Li et al., EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence. Core method figure from the official paper/project. [Figure source](https://lab.einsia.ai/embodiedevo/).*

Learns reusable code Skills and diagnostic Lessons in a practice scene, then transfers them to new scenes without weight updates. Learned artifacts for 42 RoboDojo tasks are now public. [RoboDojo-Sim Agent (Separate; w/o Open) Unranked* · Score 43.40 · Success 36.38% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://arxiv.org/abs/2610.18867) · [Code](https://github.com/Einsia/EmbodiedEvo)

[Project](https://lab.einsia.ai/embodiedevo/)

### SEAR: Self-Evolving Agentic Robotics

**First release:** 2026-10-13

![SEAR Figure 2: code policies, live agents, and auto-research update a persistent library from simulation or hardware feedback.](assets/papers/sear.png)

*Xinyi Wang et al., SEAR: Self-Evolving Agentic Robotics. Core method figure from the official paper/project. [Figure source](https://arxiv.org/html/2610.18792v1#S1.F2).*

Studies whether robot agents retain useful skills and memories, and whether those improvements transfer across tasks, simulators, and real robots.

[Paper](https://arxiv.org/abs/2610.18792)

[Project](https://sear.bot/)

### RSI-Nav: Data-Centric Recursive Self-Improvement for Navigation via Policy-Synchronized Language-Action Dual Bootstrapping

**First release:** 2026-10-11

![RSI-Nav Figure 3: the current policy generates instructions, filters them through execution, and updates after each trajectory shard.](assets/papers/rsi-nav.png)

*Songze Li et al., RSI-Nav: Data-Centric Recursive Self-Improvement for Navigation via Policy-Synchronized Language-Action Dual Bootstrapping. Core method figure from the official paper/project. [Figure source](https://arxiv.org/html/2610.15782v1#S3.F3).*

Bootstraps navigation by generating instructions, filtering them through execution, and repeatedly updating the policy with the resulting data.

[Paper](https://arxiv.org/abs/2610.15782) · [Code](https://github.com/OpenGVLab/RSI-Nav)

### Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement

**First release:** 2026-10-08

![COAP Figure 3: coding agents improve a shared stateful library offline; the final program controls the robot without model inference.](assets/papers/coap.png)

*Kairui Hu et al., Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement. Core method figure from the official paper/project. [Figure source](https://arxiv.org/html/2610.12369v1#S3.F3).*

Builds a shared stateful code library through execution feedback, then runs robot tasks directly from code without model inference at test time.

[Paper](https://arxiv.org/abs/2610.12369)

### EmbodiedRSI: Active Continual Robot Learning Through Hypothesis-Guided Co-Evolution

**First release:** 2026-10-07

![EmbodiedRSI v2 Figure 2: hypothesis-guided code-skill trials, hierarchical memory, and a PPO-trained memory manager that improves later adaptation.](assets/papers/embodiedrsi-v2.png)

*Python Song et al., EmbodiedRSI v2, Figure 2. [Figure source](https://arxiv.org/html/2610.10498v2#S3.F2).*

Chooses robot trials to distinguish competing code and skill hypotheses, then updates reusable code and skills. A learned memory manager consolidates experience to guide later adaptation.

[Paper](https://arxiv.org/abs/2610.10498)

[Project](https://geeksongs.github.io/agentic_robotics/)

### EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation

**First release:** 2026-10-06

![EmbodiedSmith Figure 3: Closed-loop robot task generation and validation. (a) Instructions are grounded in the scene, robot configuration, and available skills. (b) The Agent proposes a skill sequence and success conditions, which are used to build and compile a c](assets/papers/embodiedsmith.webp)

*Yikai Qin et al., EmbodiedSmith, Figure 3. [Figure source](https://arxiv.org/html/2610.07969v1#S3.F4).*

Uses simulation checks to revise task code, robot plans and scenes in a coupled generation loop. Accepted executions become demonstrations for training robot policies.

[Paper](https://arxiv.org/abs/2610.07969)

### Co-Evolving Robot Orchestrators and Policies through Deployment

**First release:** 2026-10-06

![Robo-COP Figure 2: The Robo-COP deployment-to-learning loop. A: The orchestrator mixes scripted motion and VLA calls, logs one action stream, and updates memory. B: Judges segment the stream into labeled skills; a controller decides when to train. C: Candidat](assets/papers/robo-cop.webp)

*Xilun Zhang et al., Robo-COP, Figure 2. [Figure source](https://arxiv.org/html/2610.09228v1#S2.F2).*

Curates demonstrations from deployment, selectively fine-tunes robot skills and adopts policies only after verification. The orchestrator updates its memories as the policy changes.

[Paper](https://arxiv.org/abs/2610.09228)

### RobotUse: Allocating Computation, Context, and Decisions

**First release:** 2026-10-04

![RobotUse Figure 1: RobotUse. The main agent decides in language: from the current state, the playbook, and returned reports, it issues an instruction. The subagent decides on the image, selecting points and poses that the robot backend plans and executes, and](assets/papers/robotuse.png)

*Junhoo Lee et al., RobotUse, Figure 1. CC BY 4.0. [Figure source](https://arxiv.org/html/2610.04929v1#S1.F1).*

A between-episode refiner turns robot execution reports into a persistent playbook. Later attempts reuse and revise guidance on spatial choices, recovery and task delegation.

[Paper](https://arxiv.org/abs/2610.04929) · [Code](https://github.com/robotuse-team/RobotUse)

[Project](https://robotuse-team.github.io/)

### Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents

**First release:** 2026-10-01

![RPG pipeline: runtime and privileged agents, video diagnosis, an implementor, and a merger improve a shared skill library.](assets/papers/rpg.webp)

*Yen-Jen Wang et al., Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents. Core method figure from the official paper/project. [Figure source](https://rpg-robot.github.io/).*

Reconstructs tasks in simulation, improves a shared skill library through practice and failure diagnosis, and transfers it to physical robots.

[Paper](https://arxiv.org/abs/2610.02204)

[Project](https://rpg-robot.github.io/)

### Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens

**First release:** 2026-10-01

![Figure 2: composing primitives in Python cells with selective observation feedback.](assets/papers/pyrua-lean.svg)

*Ruiyang Si, Jianxin Bi et al., PyRUA-Lean, Figure 2. [Figure source](https://arxiv.org/html/2610.01939v1/method_red.svg).*

Reduces repeated model calls by letting robot agents compose actions and local checks in Python. The repository also releases PyRUA-RSI’s offline-refined task programs, which run without language-model calls during evaluation. [RoboDojo-Sim Agent (Separate; w/o Open) Unranked* · Score 53.94 · Success 48.37% (2026-12-02).](https://robodojo-benchmark.com/leaderboard?bench=sim#agent)

[Paper](https://arxiv.org/abs/2610.01939) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean)

[Models](https://huggingface.co/DAGroup-PKU/PyRUA-Lean-Coder-v0.1-4B) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/)

### DynaHarness: A Dynamic Physical Harness for Self-Evolving Robot Agents

**First release:** 2026-09-30

![DynaHarness Figure 2: Overview of DynaHarness . The slow brain plans; the fast brain governs execution; the offline loop evaluates updates from recorded evidence.](assets/papers/dynaharness.png)

*Haoyuan Deng et al., DynaHarness, Figure 2. [Figure source](https://arxiv.org/html/2609.40306v1#S3.F2).*

Attributes execution failures to reusable robot capabilities and proposes targeted repairs. Paired regression checks decide which revisions enter the shared physical harness.

[Paper](https://arxiv.org/abs/2609.40306)

[Project](https://denghaoyuan123.github.io/Dynaharness_page/)

### ASENA: Self-evolving Agents for Embodied Navigation

**First release:** 2026-09-30

![ASENA Figure 2: ASENA connects coding agents to physical robots. The system integrates robot sensing, a persistent workspace, supervised execution, and an optional learned navigation policy. Each run is stored as an MCAP record [ 10 ] that aligns sensor an](assets/papers/asena.png)

*An-Chieh Cheng et al., ASENA, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2609.39207v1#S3.F2).*

Coding agents retain notes and executable skills after inspecting simulation feedback. A shared robot harness supports navigation, interaction and supervised physical execution without changing agent weights.

[Paper](https://arxiv.org/abs/2609.39207)

[Project](https://research.nvidia.com/labs/gear/asena/)

### Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools

**First release:** 2026-09-30

![URAI Figure 2: Tool development and execution in URAI. (a) Between episodes, the programming agent revises the tool collection, code, and execution strategy using development feedback. Validated versions are frozen before evaluation; model weights remain ](assets/papers/urai.png)

*Shijia Ge et al., URAI, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2609.39018v1#S3.F2).*

A programming agent uses execution feedback and human guidance to refine reusable robot tools. A separate execution agent selects tools, with validated revisions kept across episodes.

[Paper](https://arxiv.org/abs/2609.39018)

### RoboHarn-Evo: Evolving Hierarchical Physical Knowledge for Self-Improving Robotic Manipulation

**First release:** 2026-09-29

![RoboHarn-Evo method: task planning, grounded action, execution checks, and episode reflection evolve hierarchical knowledge.](assets/papers/roboharn-evo.webp)

*Shifeng Bao et al., RoboHarn-Evo: Evolving Hierarchical Physical Knowledge for Self-Improving Robotic Manipulation. Core method figure from the official paper/project. [Figure source](https://ruckbreasoning.github.io/RoboHarn-Evo/).*

Uses execution feedback to revise hierarchical task and action knowledge while keeping the base model and executor fixed.

[Paper](https://arxiv.org/abs/2609.37583) · [Code](https://github.com/RUCKBReasoning/RoboHarn-Evo)

[Project](https://ruckbreasoning.github.io/RoboHarn-Evo/)

### DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library

**First release:** 2026-09-28

![DexAgent Figure 2: DexAgent converts a single egocentric human video and a task prompt into robot training data through four stages. Stage 1 decomposes the task into subgoals and identifies the manipulated objects and their key properties. Stage 2 reconstruct](assets/papers/dexagent.png)

*Youhui Wang et al., DexAgent, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2609.35318v1#S3.F2).*

Converts human videos into simulated robot demonstrations using property-specific checks to repair skills and verifiers. Newly developed tools remain in a library for later videos.

[Paper](https://arxiv.org/abs/2609.35318)

[Project](https://dexagent123.github.io/)

### Recursive Harness Distillation across Agents for Robot Manipulation

**First release:** 2026-09-27

![RHD Figure 1: a strong agent distills robot-intervention experience into a playbook refined with a lighter agent’s feedback.](assets/papers/rhd.png)

*Seungyeon Kim et al., Recursive Harness Distillation across Agents for Robot Manipulation. Core method figure from the official paper/project. [Figure source](https://seungyeon.me/RHD/).*

Distills a strong agent’s robot experience into a playbook for a lighter agent, then refines the playbook using the recipient’s feedback.

[Paper](https://arxiv.org/abs/2609.33378)

[Project](https://seungyeon.me/RHD)

### RoboFoundry: System-as-Policy Evolution for Self-Learning Embodied Agents

**First release:** 2026-09-26

![RoboFoundry Figure 2: Overview of RoboFoundry. (a) The inner loop runs task-specific System-as-Policy through context/skill surfaces and semantic/execution bindings, producing embodiment-specific rollouts and traces. (b) The general system supplies reusable cont](assets/papers/robofoundry.webp)

*Jingsong Liang et al., RoboFoundry, Figure 2. [Figure source](https://arxiv.org/html/2609.32862v1#S2.F2).*

Turns execution traces into tested changes to context, memory and hierarchical skills. Recurring repairs are promoted into a shared system for later tasks and robot embodiments.

[Paper](https://arxiv.org/abs/2609.32862)

[Project](https://jingsongliang.com/robofoundry/)

### HarnessPAI: An Evolving Harness for Physical AI

**First release:** 2026-09-24

![HarnessPAI Figure 1: Overview of HarnessPAI , a general physical harness framework.](assets/papers/harnesspai.webp)

*Xin Wang et al., HarnessPAI, Figure 1. [Figure source](https://arxiv.org/html/2609.29166v1#S0.F1).*

Executes fixed robot programs within each rollout, then uses failure feedback to revise code between rollouts. Validated programs and repair skills are kept for reuse and demonstration generation.

[Paper](https://arxiv.org/abs/2609.29166) · [Code](https://github.com/Darwin-Agent/HarnessPAI)

[Project](https://darwin-agent.github.io/HarnessPAI/)

### RACaP: Agentic Reasoning, Acting, and Coding as Policies for Evolvable Robot Learning

**First release:** 2026-09-24

![RACaP Figure 1: RACaP separates code evolution from runtime execution. During evolution, a capability curriculum produces paired rollouts, a visual critic and coding agent revise reusable mechanisms, and native success selects the next version. During depl](assets/papers/racap.png)

*Zexi Li et al., RACaP, Figure 1. [Figure source](https://arxiv.org/html/2609.29394v1#S1.F1).*

Evolves typed robot APIs, a ReAct harness and experience memory through a capability curriculum and paired candidate tests. Deployment reuses frozen APIs while visual reasoning adapts their arguments.

[Paper](https://arxiv.org/abs/2609.29394) · [Code](https://github.com/Robo-Harness/racap)

### Zetta ζ: An Efficient Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence

**First release:** 2026-08-17

![Zetta Z-Harness framework: execution feedback evolves runtime critics and recovery skills around a frozen policy.](assets/papers/zetta.png)

*Xin Ding et al., Zetta ζ: An Efficient Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence. Core method figure from the official paper/project. [Figure source](https://air-embodied-brain.github.io/zetta/).*

Improves runtime critics and recovery skills from execution feedback around a frozen robot policy.

[Paper](https://arxiv.org/abs/2608.16590) · [Code](https://github.com/air-embodied-brain/Zetta-Embodiment)

[Project](https://air-embodied-brain.github.io/zetta/)

### SHAPER: Self-Evolving Embodied Agents via Skill-Harness Evolution

**First release:** 2026-08-11

![SHAPER Figure 2: rollout diagnosis produces textual gradients for sequential skill and harness evolution with sandbox validation and selection.](assets/papers/shaper.png)

*Peidong Wang et al., SHAPER: Self-Evolving Embodied Agents via Skill-Harness Evolution. Core method figure from the official paper/project. [Figure source](https://arxiv.org/html/2608.11350v1#S3.F2).*

Uses rollout diagnosis to evolve reusable skills and the agent’s context-code harness without updating model weights.

[Paper](https://arxiv.org/abs/2608.11350)

### PhyAgentOS: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution

**First release:** 2026-07-18

![PhyAgentOS Figure 3: Overall architecture of PhyAgentOS. The agent layer determines task intent and compiles executable sessions, whereas the runtime layer supervises and performs target interaction. The shared protocol boundary makes the handoff explicit, audi](assets/papers/phyagentos.png)

*Yang Liu et al., PhyAgentOS, Figure 3. [Figure source](https://arxiv.org/html/2607.16636v1#S3.F3).*

Turns verified robot sessions into reusable skills and corrective lessons. Version 1.2.0 adds DeepSeek Harness integration, benchmark policy profiles and recovery of retained runtime invocations.

[Paper](https://arxiv.org/abs/2607.16636) · [Code](https://github.com/PhyAgentOS/PhyAgentOS-core)

[Project](https://phy-agent-os.net)

### ASPIRE: Agentic /Skills Discovery for Robotics

**First release:** 2026-06-30

![ASPIRE system overview: execution traces, agentic program search and a reusable skill library (Figure 1).](assets/papers/aspire.png)

*Runyu Lu et al., ASPIRE, arXiv:2607.00272v2, Figure 1. CC BY 4.0. [Figure source](https://arxiv.org/html/2607.00272v2#S1.F1).*

Discovers reusable robot /skills by writing programs, diagnosing execution traces, repairing failures, and retaining successful strategies.

[Paper](https://arxiv.org/abs/2607.00272) · [Code](https://github.com/NVlabs/ASPIRE)

[Project](https://research.nvidia.com/labs/gear/aspire/)

### ENPIRE: Agentic Robot Policy Self-Improvement in the Real World

**First release:** 2026-06-18

![ENPIRE physical autoresearch framework and real-world task overview (Figure 2).](assets/papers/enpire.png)

*Wenli Xiao et al., ENPIRE, arXiv:2606.19980v2, Figure 2. CC BY 4.0. [Figure source](https://arxiv.org/html/2606.19980v2#S0.F2).*

Automates real-world policy improvement through repeated robot resets, execution, outcome verification, and revisions to policy or training code.

[Paper](https://arxiv.org/abs/2606.19980) · [Code](https://github.com/NVlabs/ENPIRE)

[Project](https://research.nvidia.com/labs/gear/enpire/)


## Development

See [build and deployment instructions](docs/使用与部署.md). Edit `data/catalogue.json`, then run `python3 website/build.py` to update the README and website.

## Attribution

Based on [Awesome Robot Use Agent](https://github.com/kairunwen/Awesome-Robot-Use-Agent) by Kairun Wen. [MIT license](LICENSE). Figures retain their original licenses; see [credits](assets/ATTRIBUTION.md).

<!-- Generated by website/build.py from data/catalogue.json. -->
