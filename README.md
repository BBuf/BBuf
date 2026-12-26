<p>
<a href="https://bbuf.github.io/sglang-rings/?u=BBuf&amp;lang=en">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/bbuf-dark-compact.png">
    <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/bbuf-light-compact.png">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/bbuf-dark.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/bbuf-light.png">
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/bbuf-dark-compact.gif">
    <source media="(max-width: 600px)" srcset="./assets/bbuf-light-compact.gif">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/bbuf-dark.gif">
    <img src="./assets/bbuf-light.gif" alt="BBuf, Xiaoyu Zhang. SGLang’s codebase grows into a city from January 2024 to November 2026. Orange buildings are files my commits touched. Open the interactive map." width="100%">
  </picture>
</a>
</p>

[Explore the city →](https://bbuf.github.io/sglang-rings/?u=BBuf&lang=en) Each building is a file in SGLang. Orange marks the files I’ve changed.

**Inference** · I maintain [SGLang](https://github.com/sgl-project/sglang) and contribute to [cache-dit](https://github.com/vipshop/cache-dit), mostly on GPU kernels and diffusion inference.

**Profiling** · I built [AI Infra Skills](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS). Try [four Qwen4 traces](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/main/skills/llm-torch-profiler-analysis/examples/qwen4-ple) to see when the fused kernel actually ran.

**Learning** · Work through my [CUDA exercises](https://github.com/BBuf/how-to-optim-algorithm-in-cuda/blob/master/cuda-kernels/learning-routes.md) or follow a program from [TVM and MLIR](https://github.com/BBuf/tvm_mlir_learn) to generated code.

<details>
<summary>How I work with agents</summary>

I ask an agent to [trace a model change back to its PR](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/main/model-pr-optimization-history), then [check which kernels actually ran](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/main/skills/llm-torch-profiler-analysis/examples/qwen4-ple). I review the outputs and [benchmark the same workload](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/main/skills/llm-serving-auto-benchmark) without the profiler before deciding what to keep.

Claude wrote the code for the interactive city and its companion film.

</details>

[Zhihu column](https://www.zhihu.com/column/giantpandacv) · [RedNote](https://www.xiaohongshu.com/user/profile/69df06060000000034019365) · [WeChat Official Account](https://open.weixin.qq.com/qr/code?username=BBuf233) · [Bilibili](https://space.bilibili.com/30455390)
