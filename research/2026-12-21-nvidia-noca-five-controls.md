# Research pack: NVIDIA NOCA five controls

## 0. Meta
- Seed post: https://x.com/NVIDIAAI/status/2134419454968971293
- Date: 2026-12-21
- Status: draft

## 1. Primary sources
- Research blog: https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope (Dec 18, 2026)
- Repo: https://github.com/NVIDIA/NOCA (Apache 2.0)
- Official X post engagement ~7.5k likes

## 2. Key claims (fact vs analysis)
- Fact: Five named controls enforced outside model; architecture Host / OpenShell / Target.
- Fact: Self-reported scores (OSWorld 1.0 88.1% full, 2.1 44.4% full with Claude Opus 5.5).
- Analysis: This is a harness/research framework, not a model release.
- Hypothesis: Observation-bound + evidence-gated patterns transferable to other GUI agents.

## 3. Independent checks
- FourWeekMBA and Benchmark Almanac note self-reported status and comparison to Darwinx.
- Japanese coverage (Yahoo/Biz+IT) restates architecture diagram and numbers.

## 4. Gaps
- Full independent reproduction of benchmarks.
- Detailed adversarial evaluation results.
- Production case studies.
