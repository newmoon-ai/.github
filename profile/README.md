<picture>
  <source media="(prefers-color-scheme: dark)" srcset="github-banner-dark.png">
  <img src="github-banner.png" alt="NewMoon AI · Code as a World" width="100%">
</picture>

<p align="center">
  <a href="https://newmoonai.org">newmoonai.org</a> · <a href="https://huggingface.co/newmoon-ai">Hugging Face</a> · <a href="https://www.modelscope.cn/organization/newmoonai">ModelScope</a> · <a href="https://x.com/newmoon_ai">X (@newmoon_ai)</a>
</p>

We believe data is the bottleneck of AI. It comes from many sources with no shared standard, which makes it hard to analyze together and hard to tell which data actually makes models better. Our approach is **Code as a World**: turn software into environments that can be run and verified, so data from every source can be attributed and analyzed by the same standard. From system design to infrastructure, everything NewMoon AI builds is open source.

我们相信，AI 的瓶颈在数据：来源五花八门，标准各不相同，很难放在一起分析，也说不清是哪些数据让模型变强。NewMoon AI 的思路是 **Code as a World**：把软件变成能运行、能验证的环境，让不同来源的数据用同一套标准归因和分析。从系统设计到基础设施，全部开源。

---

## Updates · 最新动态

| Date | Release | Details |
| --- | --- | --- |
| `2026-12-30` | **[LOOM](https://github.com/newmoon-ai/loom)** | Open-sourced the general verifiable-environment data system (MIT), 10 coding task pipelines, and datasets on [Hugging Face](https://huggingface.co/datasets/newmoon-ai/loom) & [ModelScope](https://www.modelscope.cn/datasets/newmoonai/loom-data).<br>开源面向可验证环境的通用编程任务数据系统（MIT）、10 条任务管线适配器及首批开源数据。 |
| `2026-12-30` | **[Repo2Env](https://github.com/newmoon-ai/repo2env)** | Open-sourced the offline superset Docker builder (MIT) across 9 ecosystems and 1,000 paired 24-month environments on [Hugging Face](https://huggingface.co/datasets/newmoon-ai/repo2env) & [ModelScope](https://www.modelscope.cn/datasets/newmoonai/repo2env-1k).<br>开源覆盖 9 大语言生态的超级 Docker 构建框架（MIT）及千仓 24 个月配对实验环境。 |
| `2026-12-30` | **[Code as a World](https://newmoonai.org/engineering/code-as-a-world/)** | Published our first engineering note on turning software into verifiable environments.<br>发布首篇工程博客，阐述把软件建成可验证环境与统一数据标准的思路。 |
| `Next` | **Papers & Scale-up** | LOOM & Repo2Env technical reports (arXiv coming soon) and ongoing expansion of multi-language environments and high-difficulty coding tasks.<br>即将公开 LOOM 与 Repo2Env 技术报告（arXiv），持续扩展多语言仓库环境与高难度编程任务规模。 |

---

## LOOM · General Data System for Verifiable Environments

<p>
  <a href="https://github.com/newmoon-ai/loom"><img src="https://img.shields.io/github/stars/newmoon-ai/loom?style=flat&logo=github&color=343E87&labelColor=191F3B&label=newmoon-ai%2Floom" alt="LOOM GitHub stars"></a>
  <a href="https://huggingface.co/datasets/newmoon-ai/loom"><img src="https://img.shields.io/badge/Hugging%20Face-newmoon--ai%2Floom-343E87?style=flat&logo=huggingface&labelColor=191F3B" alt="LOOM Hugging Face dataset"></a>
  <a href="https://www.modelscope.cn/datasets/newmoonai/loom-data"><img src="https://img.shields.io/badge/ModelScope-newmoonai%2Floom--data-343E87?style=flat&labelColor=191F3B" alt="LOOM ModelScope dataset"></a>
  <a href="https://github.com/newmoon-ai/loom/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-505C75?style=flat&labelColor=191F3B" alt="MIT license"></a>
</p>

While building multiple Agent data pipelines, we found that most workflows are highly similar and reusable. Building shared data infrastructure and a general evaluation adaptation mechanism is the key to advancing data systems in the Agent era: every upgrade to the shared infrastructure lifts synthesis quality across every pipeline at once, while general adapters translate benchmark requirements or target capabilities directly into the data system. Built on [Repo2Env](https://github.com/newmoon-ai/repo2env) (median **USD 0.04** per repository recipe), **LOOM** adapts **10 coding task pipelines**—including bug fixing, feature development, repository refactoring, dependency migration, test engineering and terminal tasks—following benchmark paradigms such as DeepSWE and ProgramBench at a mean DeepSeek V4.1 Flash model cost of **USD 1.51** per delivered task (**USD 1.57** including solver trials, excluding compute and storage). Synthesized tasks and trajectories are released on Hugging Face and ModelScope without filtering by model pass rate.

我们在构建多种数据管线时发现，绝大多数流程都是相似且可复用的。如何构建通用的数据基建和评估适配机制，是推动 Agent 时代数据系统发展的关键：通用数据基建的迭代与优化可以同时提升各类数据管线的合成质量，通用的评估适配机制同样能够高效地将 Benchmark 的要求或我们希望提升的能力落实到数据系统中。为此，我们提出 **LOOM**——一种面向可验证环境的通用数据系统设计。基于 [Repo2Env](https://github.com/newmoon-ai/repo2env) 构建的多语言离线 Docker 镜像（单仓配方费用中位数仅 **0.04 美元**），我们在统一基建上完成了缺陷修复、功能开发、仓库级重构、依赖与平台迁移、测试工程、终端操作等 **10 条数据管线**的适配，可参照 DeepSWE、ProgramBench 等基准的任务范式合成同类编程任务，单题合成的 DeepSeek V4.1 Flash 模型调用费用平均为 **1.51 美元**（计入求解试跑为 **1.57 美元**，不含算力与存储开销）。数据已开源至 Hugging Face 与 ModelScope，未按通过率筛选，欢迎社区优化提示词与判据持续合成更高质量的任务。

<a href="https://github.com/newmoon-ai/loom">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="loom-system-en-dark.svg">
    <img alt="LOOM shared data infrastructure: Repo2Env superset Docker image enters a two-agent, five-stage synthesis and Harbor replay loop, extending via lightweight adapters to ten coding task pipelines." src="loom-system-en.svg" width="100%">
  </picture>
</a>

<p align="center"><sub><a href="https://github.com/newmoon-ai/loom">Repository (English)</a> &nbsp;|&nbsp; <a href="https://github.com/newmoon-ai/loom/blob/main/README.zh-CN.md">中文文档与架构图</a> &nbsp;|&nbsp; <a href="https://huggingface.co/datasets/newmoon-ai/loom">Hugging Face</a> &nbsp;|&nbsp; <a href="https://www.modelscope.cn/datasets/newmoonai/loom-data">ModelScope</a></sub></p>

---

## Repo2Env · Verifiable Repository Environments

<p>
  <a href="https://github.com/newmoon-ai/repo2env"><img src="https://img.shields.io/github/stars/newmoon-ai/repo2env?style=flat&logo=github&color=343E87&labelColor=191F3B&label=newmoon-ai%2Frepo2env" alt="Repo2Env GitHub stars"></a>
  <a href="https://huggingface.co/datasets/newmoon-ai/repo2env"><img src="https://img.shields.io/badge/Hugging%20Face-newmoon--ai%2Frepo2env-343E87?style=flat&logo=huggingface&labelColor=191F3B" alt="Repo2Env Hugging Face dataset"></a>
  <a href="https://www.modelscope.cn/datasets/newmoonai/repo2env-1k"><img src="https://img.shields.io/badge/ModelScope-newmoonai%2Frepo2env--1k-343E87?style=flat&labelColor=191F3B" alt="Repo2Env ModelScope dataset"></a>
  <a href="https://github.com/newmoon-ai/repo2env/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-505C75?style=flat&labelColor=191F3B" alt="MIT license"></a>
</p>

Git preserves historical source code, but not the toolchains, system libraries or multi-era dependencies needed to build and test older revisions. **Repo2Env** packages Git history, toolchains and multi-era dependency groups into **one offline superset Docker image per repository** across nine ecosystems (Python, Node.js, Go, JVM, Rust, Ruby, PHP, .NET and C/C++). In a paired 24-month study over **1,000 repositories**, superset Docker images raise continuous offline build success from **32.0% (320 repos)** to **82.1% (821 repos)** at a median recipe cost of **USD 0.04** per repository—supplying the verifiable environment foundation behind LOOM.

Git 能找回历史代码，却没有保存当时能跑通构建和测试的工具链、系统库与历史依赖。**Repo2Env** 将仓库的完整 Git 历史、多版本工具链和跨时期依赖组统一打包进单份离线镜像（**超级 Docker**），覆盖 Python、Node.js、Go、JVM、Rust、Ruby、PHP、.NET、C/C++ 九个语言生态。在 **1,000 个仓库**上逐月回看 24 个月的配对实验中，超级 Docker 将全时段连续离线构建成功率从基线的 **32.0%（320 仓）提升至 82.1%（821 仓）**，单仓配方模型调用费用中位数仅为 **0.04 美元**，作为 LOOM 的底层可验证环境基座。

<a href="https://github.com/newmoon-ai/repo2env">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="repo2env-system-en-dark.svg">
    <img alt="Repo2Env build workflow: agents plan historical eras and author recipes, BuildKit builds and feeds logs back to the same agent, and a shared worker pool replays historical commits offline to deliver five-file checkpoints." src="repo2env-system-en.svg" width="100%">
  </picture>
</a>

<p align="center"><sub><a href="https://github.com/newmoon-ai/repo2env">Repository (English)</a> &nbsp;|&nbsp; <a href="https://github.com/newmoon-ai/repo2env/blob/main/README.zh-CN.md">中文文档与架构图</a> &nbsp;|&nbsp; <a href="https://huggingface.co/datasets/newmoon-ai/repo2env">Hugging Face</a> &nbsp;|&nbsp; <a href="https://www.modelscope.cn/datasets/newmoonai/repo2env-1k">ModelScope</a></sub></p>

---

## Contact · 联系我们

| Channel | Link |
| --- | --- |
| Website / 官网 | <https://newmoonai.org> |
| Email / 邮箱 | <hello@newmoonai.org> |
| Hugging Face | <https://huggingface.co/newmoon-ai> |
| ModelScope | <https://www.modelscope.cn/organization/newmoonai> |
| X | [@newmoon_ai](https://x.com/newmoon_ai) |
