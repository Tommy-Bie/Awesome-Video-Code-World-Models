# Awesome Video Code World Models

![A bridge transitions from wireframe to a photorealistic game world as its collapse prompts a courier to change route.](assets/cover.png)

A curated collection of **Code World Models for video generation, interactive games, and generative worlds**.

## 📑 Table of Contents

- [1. 🌍 (Video) Code World Models](#video-code-world-models)
  - [1.1 World dynamics and evolution](#world-dynamics-and-evolution)
  - [1.2 Interactive control and playable worlds](#interactive-control-and-playable-worlds)
  - [1.3 Memory and revisits](#memory-and-revisits)
  - [1.4 Agentic and social worlds](#agentic-and-social-worlds)
  - [1.5 Streaming and Efficient Rendering of Persistent Worlds](#streaming-and-efficient-rendering-of-persistent-worlds)
- [2. 📚 Surveys](#surveys)
- [3. 📊 Benchmarks](#benchmarks)
- [4. 🗃️ Datasets and example packs](#datasets-and-example-packs)
- [5. 🎬 Code Video Models](#code-video-models)
  - [5.1 Direct code rendering](#direct-code-rendering)
  - [5.2 Simulation-conditioned video generation](#simulation-conditioned-video-generation)
  - [5.3 Video-to-code reconstruction](#video-to-code-reconstruction)
- [6. 🤝 Contributing](#contributing)
- [7. 🔗 Related Awesome Lists](#related-awesome-lists)

<a name="video-code-world-models"></a>

## 1. 🌍 (Video) Code World Models

Select **Contribution** under a paper title to expand its summary. **Also** lists secondary research topics.

| Research area | Focus |
|---|---|
| [1.1 World dynamics and evolution](#world-dynamics-and-evolution) | How events, physical processes, and interactions change the world over time. |
| [1.2 Interactive control and playable worlds](#interactive-control-and-playable-worlds) | How playable worlds respond to player actions and changes to game rules. |
| [1.3 Memory and revisits](#memory-and-revisits) | How models use past observations to preserve scene layout and appearance across revisits. |
| [1.4 Agentic and social worlds](#agentic-and-social-worlds) | How agents make decisions, interact, and shape events based on their goals and memories. |
| [1.5 Streaming and Efficient Rendering of Persistent Worlds](#streaming-and-efficient-rendering-of-persistent-worlds) | How renderers keep video consistent over long sequences while reducing latency and computation. |

<details>
<summary><strong>Scope and visual style labels</strong></summary>

**Time** shows the first arXiv submission month (YYYY.MM), or the publication or release month when no preprint is available. Each section lists the newest entries first. **Page** (🌐) links to the official project website.

**Code** links to GitHub implementations or evaluation tools. **Model** links to released checkpoints on Hugging Face. A dash (-) means no public release was confirmed for that entry.

**Venue** gives the conference or journal and year when confirmed. Otherwise, it lists the available preprint, report or project release. Benchmarks and datasets inherit the venue of their introducing paper.

**Inclusion test.** What program runs, what does it produce, and how does that output change the generated frames? We include methods that execute scene or gameplay code to draw frames, or feed program outputs such as depth, semantic IDs, motion or camera poses into a video generator. Proxies may be computed in advance. **Engine proxy** marks methods that can consume these signals from an external simulator.

We exclude robotics, embodied planning, text-only environments, static assets and purely neural prediction without an executable scene or world interface. 

Style labels describe representative final outputs or benchmark targets. List one or two distinct styles by name. Use **Mixed** alone for three or more confirmed styles. Count the final visuals, excluding intermediate proxies.

| Label | Meaning |
|---|---|
| Photorealistic | Video that resembles live-action footage |
| Game | Game-like visuals |
| Stylized / Anime | Stylized imagery, with Anime reserved for explicitly demonstrated anime outputs |
| CG / Graphics | Conventional computer graphics or 2D diagrams and motion graphics |
| Mixed | Three or more distinct visual styles |

</details>

<a name="world-dynamics-and-evolution"></a>

### 1.1 World dynamics and evolution

How do physical processes, events and interactions between entities change the world over time, even when the camera looks away?

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [EvolveWM](https://arxiv.org/abs/2612.20739)<details><summary>Contribution</summary>Runs an executable world program through observation gaps and verifies state progression in both the program and its rendered frames.</details> | 2026.12 | arXiv 2026 | Revisits, verification | Photorealistic | [🌐](https://sanity2023.github.io/EvolveWM_Webpage/) | - | - |
| [CS:WM](https://arxiv.org/abs/2612.08155)<details><summary>Contribution</summary>A Rust engine resolves joint actions and supplies a shared state to a neural renderer for each player’s view.</details> | 2026.12 | arXiv 2026 | Multi-agent, control | Game | [🌐](https://sc2musa.github.io/CS2_World_Model/) | - | - |
| [Code World Model](https://arxiv.org/abs/2608.25927)<details><summary>Contribution</summary><strong>Code World Model: Coding Agent as World Brain</strong><br>A coding agent writes world rules. The program produces depth and semantic IDs that guide MiniMax-H3.</details> | 2026.08 | arXiv 2026 | Coding agent, proxy conditioning | Photorealistic, Game | [🌐](https://buaacyw.github.io/cwm/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/buaacyw/code-world-model) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/NTU-yiwen/awm-minimax-h3-new1344-lora-checkpoints) |
| [Code2Worlds](https://arxiv.org/abs/2602.11757)<details><summary>Contribution</summary>Executes simulation scripts to produce video rollouts. A visual critic checks the motion and requests code revisions.</details> | 2026.02 | [ICML 2026](https://aigeeksgroup.github.io/Code2Worlds/) | Coding agent, verification | CG | [🌐](https://aigeeksgroup.github.io/Code2Worlds/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/AIGeeksGroup/Code2Worlds) | - |

<a name="interactive-control-and-playable-worlds"></a>

### 1.2 Interactive control and playable worlds

A player can steer a character, change a rule or branch from a previous state. These systems range from playable engine builds to neural renderers that respond to live input.

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [FastCWM](https://arxiv.org/abs/2612.01144)<details><summary>Contribution</summary>A coding agent patches simulation state every chunk. The resulting 3D proxies guide a streaming video model.</details> | 2026.12 | arXiv 2026 | Coding agent, streaming, verification | Photorealistic | [🌐](https://alexander-wu.github.io/FastCWM/) | - | - |
| [Matrix-Game 4.0](https://arxiv.org/abs/2610.27999)<details><summary>Contribution</summary>An engine executes agent-written game rules and renders low-poly views that condition real-time video generation.</details> | 2026.10 | arXiv 2026 | Engine proxy, control, streaming | Game, Photorealistic | [🌐](https://matrix-game-v4-0.github.io/page/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/SkyworkAI/Matrix-Game) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/Skywork/Matrix-Game-4.0) |
| [Code2Games](https://arxiv.org/abs/2610.05033)<details><summary>Contribution</summary>Generates Blender scenes and executable gameplay logic for Unreal Engine 5. The engine draws the playable game directly.</details> | 2026.10 | arXiv 2026 | Coding agent, engine graphics | Game, CG | [🌐](https://aigeeksgroup.github.io/Code2Games/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/AIGeeksGroup/Code2Games) | - |

<a name="memory-and-revisits"></a>

### 1.3 Memory and revisits

Recovering the color of a previously seen wall and deciding whether the wall has since collapsed are separate problems.

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [MemCWM](https://arxiv.org/abs/2612.06486)<details><summary>Contribution</summary>Reprojects past keyframes using simulator depth and camera poses, then feeds the recovered colors into the video model.</details> | 2026.12 | arXiv 2026 | Engine proxy, depth reprojection, streaming | Game (CARLA) | [🌐](https://leduy99.github.io/MemCWM/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/leduy99/MemCWM) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/leduy99/MemCWM) |

<a name="agentic-and-social-worlds"></a>

### 1.4 Agentic and social worlds

Agents participate in the simulated world. An agent that only writes or repairs a video script receives a *Coding agent* tag elsewhere.

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [Zoooo-WM](https://arxiv.org/abs/2611.35062)<details><summary>Contribution</summary><strong>Toward Social World Models</strong><br>Agents act on private observations. A coding agent turns selected events into executable scenes whose previews guide cinematic video generation.</details> | 2026.11 | arXiv 2026 | Evolution, social memory, control | Stylized, cinematic | [🌐](https://research.zoooo.ai/Zoooo-WM) | - | - |
| [AgentGarten](https://arxiv.org/abs/2610.12374)<details><summary>Contribution</summary>Game engines execute interaction rules and pass structural views to a shared neural renderer that generates agent observations.</details> | 2026.10 | arXiv 2026 | Engine proxy, control, streaming | Game, Photorealistic | [🌐](https://mirros-lab.github.io/agent-garten) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/MirroS-Lab/AgentGarten) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/MirroS-Lab/AgentGarten-renderer) |

<a name="streaming-and-efficient-rendering-of-persistent-worlds"></a>

### 1.5 Streaming and Efficient Rendering of Persistent Worlds

The engine computes what happens and supplies a sequence of structural views (proxies). These papers focus on how a neural video model converts those views into frames over long runs. They use techniques such as history compression, caching and few-step sampling to reduce latency and control drift over long sequences.

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [ContextRenderer](https://arxiv.org/abs/2611.25838)<details><summary>Contribution</summary>Refreshes engine proxies, event text and subject references per chunk while compressing visual history.</details> | 2026.11 | arXiv 2026 | Engine proxy, memory, control | Photorealistic, Stylized | [🌐](https://rainzor.github.io/contextrenderer/) | - | - |
| [Code World Model 2.0](https://arxiv.org/abs/2611.22925)<details><summary>Contribution</summary>Feeds structural views from engine buffers and reconstructed 3D scenes into bidirectional and causal video models.</details> | 2026.11 | arXiv 2026 | Engine proxy, control, distillation | Photorealistic, Game | [🌐](https://www.inclusion-ai.org/CodeWorldModel/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/inclusionAI/CodeWorldModel) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/inclusionAI/invoker-render-1.0) |
| [Streaming CWM](https://github.com/TingtingLiao/streaming-code-world-model)<details><summary>Contribution</summary><strong>Streaming Code World Model</strong><br>Consumes depth and semantic proxies from an executable CWM scene as they arrive, reusing cached history across chunks.</details> | 2026.10 | GitHub 2026 | Memory, distillation | Photorealistic, Game | - | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/TingtingLiao/streaming-code-world-model) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/Luffuly/streaming-code-world-model) |

<a name="surveys"></a>

## 2. 📚 Surveys

| Paper | Time | Venue | Coverage | Page | Code | Model |
|---|:---:|---|---|:---:|:---:|:---:|
| [Code World Models Survey](https://arxiv.org/abs/2612.01249)<details><summary>Guide</summary><strong>Code World Models: Architectures, Capabilities, and Evaluation</strong><br>Start here for the roles of executable state, simulation and verification.</details> | 2026.12 | arXiv 2026 | Cross-domain | - | - | - |

<a name="benchmarks"></a>

## 3. 📊 Benchmarks

These benchmarks evaluate executable visual scenes, their rendered videos or both. Links point to the papers that introduce them. A separate [dataset list](#datasets-and-example-packs) links directly to downloadable examples.

| Benchmark | Time | Venue | Focus | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [CARLA-Revisit](https://arxiv.org/abs/2612.06486)<details><summary>Task</summary>Compare video generated from CARLA proxies with past views and simulator ground truth.</details> | 2026.12 | arXiv 2026 | Memory | Game | [🌐](https://leduy99.github.io/MemCWM/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/leduy99/MemCWM) | - |
| [FastCWM-Bench](https://arxiv.org/abs/2612.01144)<details><summary>Task</summary>Evaluate how edits to executable world programs affect generated video. The interactive gaming subset is in scope.</details> | 2026.12 | arXiv 2026 | Control, dynamics | Mixed | [🌐](https://alexander-wu.github.io/FastCWM/) | - | - |
| [WorldDraft](https://arxiv.org/abs/2611.16217)<details><summary>Task</summary>Separate preservation of executable 4D events from appearance binding across 432 cases.</details> | 2026.11 | arXiv 2026 | Proxy fidelity, appearance binding | Photorealistic | [🌐](https://haroldchen19.github.io/WorldDraft-site/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/KevinHuge/WorldDraft) | - |
| [VibePrevisBench](https://arxiv.org/abs/2611.15789)<details><summary>Task</summary>Inspect executable Blender scenes and their rendered proxy videos.</details> | 2026.11 | arXiv 2026 | Video, coding agent | CG graybox | [🌐](https://vibeprevisbench.github.io/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/vibeprevisbench/vibeprevisbench) | - |
| [VibeVideoBench](https://arxiv.org/abs/2610.35864)<details><summary>Task</summary>Evaluate finished videos produced with code and media tools across 239 tasks.</details> | 2026.10 | arXiv 2026 | Video, coding agent | Graphics, CG | [🌐](https://vibevideobench.github.io/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/vibevideobench/VibeVideoBench) | - |
| [GameCode4D](https://arxiv.org/abs/2610.05033)<details><summary>Task</summary>Evaluate generated game code, rendered footage and playable builds across ten game briefs.</details> | 2026.10 | arXiv 2026 | Control | Game | [🌐](https://aigeeksgroup.github.io/Code2Games/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/AIGeeksGroup/Code2Games) | - |

<a name="datasets-and-example-packs"></a>

## 4. 🗃️ Datasets and example packs

| Resource | Time | Venue | Style | Page | Code | Model |
|---|:---:|---|---|:---:|:---:|:---:|
| [CodeVideoBench](https://huggingface.co/datasets/code-video-model/CodeVideoBench)<details><summary>Contents</summary>22 cases with Three.js scenes, proxy videos, references and prompts. Compare code-guided generation.</details> | 2026.10 | [Report 2026](https://code-video-model.github.io/tech_report.pdf) | Photorealistic, Stylized | [🌐](https://code-video-model.github.io/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/code-video-model/CodeVideoModel) | - |
| [CWM examples](https://huggingface.co/datasets/NTU-yiwen/code-world-model-inference-examples-40)<details><summary>Contents</summary><strong>CWM inference examples</strong><br>40 compact examples for the original CWM pipeline. Reproduce rendering runs.</details> | 2026.08 | [arXiv 2026](https://arxiv.org/abs/2608.25927) | Photorealistic, Game | [🌐](https://buaacyw.github.io/cwm/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/buaacyw/code-world-model) | - |

<a name="code-video-models"></a>

## 5. 🎬 Code Video Models

Here the deliverable is a clip or editable animation. A program can specify every frame of a shot without supporting a new intervention or an ongoing world.

<a name="direct-code-rendering"></a>

### 5.1 Direct code rendering

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [VibeVideoAgent](https://arxiv.org/abs/2611.34237)<details><summary>Contribution</summary>Runs rendering programs, inspects their video output and revises the editable project.</details> | 2026.11 | arXiv 2026 | Coding agent, verification | Graphics, CG | - | - | - |
| [Code2Video](https://arxiv.org/abs/2510.01174)<details><summary>Contribution</summary>Executes animation code to draw educational videos with precise diagrams and transitions.</details> | 2025.10 | [ICML 2026](https://proceedings.mlr.press/v306/chen26bx.html) | Coding agent | Graphics | [🌐](https://showlab.github.io/Code2Video/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/showlab/Code2Video) | - |

<a name="simulation-conditioned-video-generation"></a>

### 5.2 Simulation-conditioned video generation

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [CodeV](https://arxiv.org/abs/2612.07890)<details><summary>Contribution</summary>Executes scene code to generate spatial and temporal proxies for a diffusion video model.</details> | 2026.12 | arXiv 2026 | Coding agent | Photorealistic | [🌐](https://codev-project.github.io/) | - | - |
| [Coda-DaVinci](https://arxiv.org/abs/2611.26595)<details><summary>Contribution</summary>When a shot needs explicit control, a Blender script simulates motion and renders a preview to guide video synthesis.</details> | 2026.11 | arXiv 2026 | Coding agent, verification | Photorealistic | [🌐](https://coda-davinci.github.io/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/FrankYang-17/Coda) | - |
| [Video-Coder](https://arxiv.org/abs/2611.09894)<details><summary>Contribution</summary>Runs Blender scripts to render drafts for MiniMax-H3. Execution and final video quality guide agent training.</details> | 2026.11 | arXiv 2026 | Coding agent, verification | Photorealistic | [🌐](https://cywang735.github.io/Video-Coder/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/CYWang735/Video-Coder) | [<img src="assets/huggingface.svg" width="20" height="18" alt="Hugging Face">](https://huggingface.co/Video-Coder/Video-Coder-9B) |
| [Code Video Model](https://code-video-model.github.io/tech_report.pdf)<details><summary>Contribution</summary>Uses a Three.js preview to guide early denoising of a finite clip.</details> | 2026.10 | Report 2026 | Coding agent, offline | Photorealistic, Stylized | [🌐](https://code-video-model.github.io/) | [<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.svg"><img src="assets/github-light.svg" width="18" height="18" alt="GitHub"></picture>](https://github.com/code-video-model/CodeVideoModel) | - |

<a name="video-to-code-reconstruction"></a>

### 5.3 Video-to-code reconstruction

| Paper | Time | Venue | Also | Style | Page | Code | Model |
|---|:---:|---|---|---|:---:|:---:|:---:|
| [VideoCoS](https://arxiv.org/abs/2611.35375)<details><summary>Contribution</summary>Reconstructs a Blender scene from video. In the hybrid experiments, a rendered motion plan guides MiniMax-H3.</details> | 2026.11 | arXiv 2026 | Reconstruction, coding agent | CG, Photorealistic | [🌐](https://videocos.github.io/) | - | - |

<a name="contributing"></a>

## 6. 🤝 Contributing

[Suggest a paper](https://github.com/Tommy-Bie/Awesome-Video-Code-World-Models/issues/new) or open a pull request. Include the paper, a link to representative outputs, and a sentence explaining what the program executes. Choose one primary section based on the main experiment and list secondary topics under **Also**.

<a name="related-awesome-lists"></a>

## 7. 🔗 Related Awesome Lists

- [pinglmlcv/Awesome-Code-World-Models](https://github.com/pinglmlcv/Awesome-Code-World-Models)
- [FreedomIntelligence/Awesome-Code-World-Model](https://github.com/FreedomIntelligence/Awesome-Code-World-Model)