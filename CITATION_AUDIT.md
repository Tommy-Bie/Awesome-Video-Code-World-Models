# Code World Model citation screening

Snapshot taken on 2026-12-16 for [Code World Model: Coding Agent as World Brain](https://arxiv.org/abs/2608.25927). [Run the OpenAlex query](https://api.openalex.org/works?filter=cites:W7204440733&per_page=200&select=title,doi,publication_date). The live index can change.

OpenAlex returned 86 unique arXiv records through 2026-12-11. We screened titles and abstracts and consulted methods, appendices and project materials for borderline cases. The index supplies the citation relationship. The section numbers below refer to the [README](README.md). A paper with multiple resources counts once.

We kept methods where an executed program determines frames, controls a video model or runs a playable world. This includes precomputed engine proxies and explicit rule engines that produce instructions. We also kept evaluations of these capabilities, and surveys with dedicated coverage. We excluded robot policies, embodied planning and work limited to static assets. For general models we list only the relevant workflow.

## Indexed citations

12 already listed · 45 added · 29 excluded

| Citing work | Decision | Sections or reason |
|---|---|---|
| [CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information](https://arxiv.org/abs/2612.18226) | Excluded | Optimizes agent decisions using predicted outcomes without a visual scene renderer. |
| [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181) | Added | 2 |
| [DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162) | Excluded | Entity states and video are jointly sampled by diffusion. |
| [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307) | Added | 1.2 |
| [Object Anchor: Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777) | Added | 1.5, 4 |
| [Coding2Anything: Code as an Interface for Generation](https://arxiv.org/abs/2612.11844) | Added | 2 |
| [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702) | Added | 1.3, 3, 4 |
| [WorldBind: Explicit Correspondence Makes 4D Composition Easy](https://arxiv.org/abs/2612.11686) | Added | 5.2 |
| [PartBloom: Structure First, Detail Blooms](https://arxiv.org/abs/2612.11570) | Excluded | Generates part meshes for individual objects. |
| [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222) | Added | 1.1 |
| [LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071) | Added | 1.5 |
| [CS:WM: A Coactive Code World Model for Multi-Agent Environments](https://arxiv.org/abs/2612.08155) | Existing | 1.1 |
| [CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890) | Existing | 5.2 |
| [Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds](https://arxiv.org/abs/2612.07009) | Added | 1.3 |
| [Code-As-Policy Towards Agentic Generative Intelligence](https://arxiv.org/abs/2612.06940) | Excluded | Video extension targets robot trajectories. |
| [MemCWM: Memory for Revisits in Code World Models](https://arxiv.org/abs/2612.06486) | Existing | 1.3, 3 |
| [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429) | Added | 1.2 |
| [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086) | Added | 5.2 |
| [Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation](https://arxiv.org/abs/2612.04915) | Excluded | Generates panoramas and reconstructs 3D environments. No programmed dynamics or video conditioning established. |
| [DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169) | Added | 1.3 |
| [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428) | Added | 2 |
| [DominoPlanner: Making Physical Dynamics Programmable in Video Generation](https://arxiv.org/abs/2612.02403) | Added | 3, 5.2 |
| [Code World Models: Architectures, Capabilities, and Evaluation](https://arxiv.org/abs/2612.01249) | Existing | 2 |
| [FastCWM: Streaming Code World Models That Learn from Their Own Renders](https://arxiv.org/abs/2612.01144) | Existing | 1.2, 3 |
| [ProxyCam: Extreme-View Video Reshooting with Proxy Representation](https://arxiv.org/abs/2612.00794) | Added | 5.3 |
| [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729) | Excluded | Mobile robot navigation. |
| [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277) | Added | 1.5 |
| [Supervise Relations, Not Answers: Relational State Identification for Spatial World Models](https://arxiv.org/abs/2611.41228) | Excluded | Spatial representation learning and question answering. |
| [ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848) | Added | 3 |
| [Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models](https://arxiv.org/abs/2611.40749) | Added | 5.2 |
| [StarCore: The Model that Dreams the Cybersecurity World](https://arxiv.org/abs/2611.40560) | Excluded | Network state prediction without visual scene generation. |
| [StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](https://arxiv.org/abs/2611.40451) | Excluded | A planner interprets state records and updates references. No independently executed transition or scene program established. |
| [WorldSmith: Unified Agentic 3D and 4D Content Creation](https://arxiv.org/abs/2611.38609) | Added | 5.1 |
| [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268) | Excluded | Learned conceptual and perceptual prediction for planning. |
| [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932) | Added | 1.1 |
| [FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation](https://arxiv.org/abs/2611.37090) | Excluded | Optimizes text prompts for physical video generation. |
| [MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds](https://arxiv.org/abs/2611.36484) | Added | 5.1 |
| [Apollo World: Building Driveable Worlds at Scale](https://arxiv.org/abs/2611.36445) | Excluded | Closed-loop evaluation for autonomous driving stacks. The focus is embodied policy testing. |
| [MaLiang: Painting Playable Game Worlds from Numbers](https://arxiv.org/abs/2611.35782) | Added | 1.2, 4 |
| [IndoorMem: Floorplan as Spatial Scaffold for Consistent Indoor Video Worlds](https://arxiv.org/abs/2611.35610) | Added | 1.3 |
| [VideoCoS: When Do Executable World States Help Video Reasoning and Generation?](https://arxiv.org/abs/2611.35375) | Existing | 5.3 |
| [Toward Social World Models: Emergent Stories and Playable Cinematic Worlds](https://arxiv.org/abs/2611.35062) | Existing | 1.4 |
| [DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](https://arxiv.org/abs/2611.34671) | Excluded | Robot demonstration generation. |
| [A Mesh to Remember: Persistent Appearance for Interactive Video Worlds](https://arxiv.org/abs/2611.32445) | Added | 1.3 |
| [CineAct: Interaction-State Agents for Playable, Branching Film Generation](https://arxiv.org/abs/2611.30613) | Excluded | Language agents plan graph edits and generate endpoints. No executable scene driving the video was established. |
| [Eidetic Code World Model](https://arxiv.org/abs/2611.28878) | Added | 1.3, 3 |
| [Causal Dioramas: Controllable Video Generation, Revision and Editing via Intervention](https://arxiv.org/abs/2611.28098) | Excluded | Interventions operate on learned concept variables. |
| [Zing-1.0: A Playable World System Built on Controllable Rendering](https://arxiv.org/abs/2611.27336) | Added | 1.2 |
| [Point Dynamics as Proxy for Robotic World Models](https://arxiv.org/abs/2611.25946) | Excluded | Robotic prediction and manipulation. |
| [ContextRenderer: Dynamic-Context Video Generation for Interactive Game Worlds](https://arxiv.org/abs/2611.25838) | Existing | 1.5 |
| [Code World Model 2.0: Towards Infinite Controllable Video Generation](https://arxiv.org/abs/2611.22925) | Existing | 1.5 |
| [The Flip Test: Video World Models Fail to Learn the World State](https://arxiv.org/abs/2611.19822) | Excluded | Evaluates prediction from ambiguous frames. The simulator constructs test inputs. |
| [GameWM: Toward Next-Generation Video Games with Interaction-Centric World Models](https://arxiv.org/abs/2611.19247) | Added | 1.2 |
| [TouchTwin: Scaling Human Touch Data via Real-to-Sim-to-Real](https://arxiv.org/abs/2611.17619) | Excluded | Touch data and hand control. |
| [BWM-Forge: Agentic World Programming for Embodied Intelligence](https://arxiv.org/abs/2611.16221) | Excluded | Robot demonstration synthesis. |
| [VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender](https://arxiv.org/abs/2611.15789) | Existing | 3 |
| [CoCode-World: Shared 3D Proxy Representation for Multi-Player World Models](https://arxiv.org/abs/2611.15602) | Added | 1.2, 4 |
| [PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State](https://arxiv.org/abs/2611.07867) | Excluded | Learns 3D state evolution from observations and actions. No executable game rules or authored proxy required in the reported loop. |
| [Wave Forcing: Towards Speed-of-Light Streaming Video Generation](https://arxiv.org/abs/2611.00859) | Excluded | Streaming sampler without an executable scene interface. |
| [Fight World Model: Customizable Combat through Visual Interaction Proxies](https://arxiv.org/abs/2610.40607) | Added | 1.1 |
| [Wizard: Manipulate Any World in Real Time via Agentic Control](https://arxiv.org/abs/2610.40339) | Added | 1.2, 3, 4 |
| [Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement](https://arxiv.org/abs/2610.40191) | Added | 2 |
| [Cinematize from Unreal: Agentic Choreography for Controllable World Simulation](https://arxiv.org/abs/2610.38468) | Added | 5.1 |
| [AnyGameRenderer: Entity-Consistent Generative Rendering Across Games and an Entity-Level Benchmark](https://arxiv.org/abs/2610.31466) | Added | 1.5, 4 |
| [PhyEvolve: Multi-Agent State-Evolution Planning for Physics-Aware Video Generation](https://arxiv.org/abs/2610.30717) | Excluded | Plans physical changes in language and replaces the prompt. |
| [WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State](https://arxiv.org/abs/2610.28827) | Added | 1.2 |
| [SolarRenderer: Few-Step Generative Reference Rendering](https://arxiv.org/abs/2610.28630) | Added | 1.5, 4 |
| [Matrix-Game 4.0: Harnessing Video Models for Real-Time Playable Game Worlds](https://arxiv.org/abs/2610.27999) | Existing | 1.2 |
| [State World Models: Execute the Rules, Generate the Pixels](https://arxiv.org/abs/2610.26811) | Added | 1.1, 3 |
| [Mallea: Building, Steering, and Memorizing Worlds with Coding Agent](https://arxiv.org/abs/2610.21283) | Added | 1.1 |
| [RIGen: Beyond Action Following with Reciprocal Interaction in Generative Gameplay](https://arxiv.org/abs/2610.20811) | Added | 1.4, 4 |
| [CityCode: Building Agent-Operable 3D Cities from Sparse Aerial Observations](https://arxiv.org/abs/2610.18342) | Excluded | Urban reconstruction, querying and asset edits. No temporal rendering task identified. |
| [D-World: An Explicit World-Language-Action Model with Recursive Self-Improvement under Dual Control](https://arxiv.org/abs/2610.17114) | Excluded | Robot perception and policy execution. |
| [ExeWorldBench: Benchmarking Code-Based Executable 3D World Modeling](https://arxiv.org/abs/2610.15166) | Added | 3, 4 |
| [AgentGarten: Code Worlds for Evolving Agents](https://arxiv.org/abs/2610.12374) | Existing | 1.4 |
| [A Simulation-Grounded Agentic VLM Framework for Wildfire Monitoring and Reporting](https://arxiv.org/abs/2610.02451) | Added | 5.2 |
| [World Editing: Intervening on Executable Worlds at Increasing Depth](https://arxiv.org/abs/2610.02331) | Excluded | Modifies existing games and tests behavior and asset edits. No generated video or new playable world is evaluated. |
| [PROWBench: Do Video Models Render What the Program Specifies?](https://arxiv.org/abs/2610.02205) | Added | 3, 4 |
| [Oneira: From Open-Ended Generation to Open-World Interaction in Video World Models](https://arxiv.org/abs/2610.01614) | Added | 1.2, 3, 4 |
| [LongLive-Plug: Once-for-All Distillation for Video Generation](https://arxiv.org/abs/2609.38154) | Excluded | General distillation adapters. The downstream video model supplies the world interface. |
| [Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence](https://arxiv.org/abs/2609.35432) | Excluded | Robot action policies and recovery. |
| [Proxy2World: Learning to Generate Worlds From Lightweight Proxies without Seeing Them](https://arxiv.org/abs/2609.35023) | Added | 1.5, 3 |
| [The Past Frames the Future: Memory for Autoregressive Video Generation](https://arxiv.org/abs/2609.28466) | Excluded | General autoregressive video memory survey. No dedicated program-driven rendering workflow identified. |
| [GameDirector: Decoupling Gameplay Logic from Rendering for Player-Configurable Game World Models](https://arxiv.org/abs/2609.25652) | Added | 1.4 |
| [LynnReal-Omni: Native multi-modal Video Generation for Agentic Visual Workflows](https://arxiv.org/abs/2609.15863) | Added | 1.5 |
| [Recursive Code World Models: Building Complex Worlds through Recursive Scene Programs](https://arxiv.org/abs/2609.11499) | Excluded | Reconstructs static scene hierarchies from images. |

## Additional references found outside the snapshot

These papers cite the seed directly. They are separate from the 86 indexed records.

| Work | Decision | Evidence and coverage |
|---|---|---|
| [JiT-World](https://arxiv.org/html/2612.22951v1) | Added | Reference 5. Section 1.1 covers NPC programs and off-screen updates. See also Figure S10. |
| [EvolveWM](https://arxiv.org/html/2612.20739v1) | Existing | Section 1.1 covers executable evolution during observation gaps. |
| [EdenLive](https://arxiv.org/html/2612.11880v1) | Added | Reference 21. Section 1.5 covers streaming from game or agent proxies. |
| [Code Video Model](https://code-video-model.github.io/tech_report.pdf) | Existing | Sections 4 and 5.2 cover its examples and proxy-guided synthesis. |

[StreamRender-H3](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/) was found through MeshAxiom’s bibliography. It is listed separately as a [project release](https://github.com/NVlabs/Sana/blob/main/README.md) in section 1.5 and is excluded from citation counts.

Google Scholar returned HTTP 403 and Semantic Scholar returned HTTP 429 during this review. Coverage is limited to the snapshot and supplementary checks above. New preprints, reports and other unindexed citations may be missing.
