<div align="center">

# Yunzenn

**LLM infrastructure · agent engineering · robot evaluation**

I work where a system breaks: model serving, agent harnesses, evaluation pipelines.
Reproduce the failure, fix it upstream, then measure whether the fix is free.

[![site](https://img.shields.io/badge/site-yunzenn.github.io-1f3a5f?style=flat-square)](https://yunzenn.github.io)
[![mail](https://img.shields.io/badge/mail-yunzenn%40qq.com-1f3a5f?style=flat-square)](mailto:yunzenn@qq.com)

</div>

---

## Upstream

Three projects, four pull requests, two merged.

| Project | Change | Status |
|:--|:--|:--|
| **[vLLM-Omni](https://github.com/vllm-project/vllm-omni/pull/5071)** · vllm-project | Turned an unsupported default change into concurrency-tuning guidance for VoxCPM2: default stays at 8, 32 documented as the opt-in setting, and the measured trade-off written down — 33–47% more audio throughput for 6–11% higher median end-to-end latency. | ✅ merged |
| **[LeRobot #4964](https://github.com/huggingface/lerobot/pull/4964)** · huggingface | A cached decoder could be closed under a concurrent read. Pin the entry per path and defer the close to the last reader — the throughput cost against `main` went from −56% to −1%. | 🔍 in review |
| **[LeRobot #4958](https://github.com/huggingface/lerobot/pull/4958)** · huggingface | Reject non-positive ACT action horizons where the config is built instead of crashing later, with 40 regression tests. | 🔍 in review |
| **[VLA Evaluation Harness #167](https://github.com/allenai/vla-evaluation-harness/pull/167)** · allenai | Read YAML configs as UTF-8 so packaged pi0.5 configs load on non-UTF-8 hosts; 632 tests green. | ✅ merged |

## Building

**[Banxuan / 伴星](https://github.com/Yunzenn/Banxuan)** — a privacy-first companion agent for Android phones and watches. 67 commits, 47 pull requests, emulator CI, and a published 0.4.x preview APK.

**[looprise](https://github.com/Yunzenn/looprise)** — a contract checker for agent loops: declare `done_when`, then catch the runs that only claim they finished. 30 A/B runs moved completion from 33% to 60% and false "done" from 6 to 0.

**[LLM-Security-Audit-Demo](https://github.com/Yunzenn/LLM-Security-Audit-Demo)** — prompt-injection / jailbreak audit harness for locally served models: 15+ templates, heuristic risk grading, wheel-packaged.

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<div align="center"><sub>Hangzhou · <a href="https://yunzenn.github.io">yunzenn.github.io</a> · yunzenn@qq.com</sub></div>
