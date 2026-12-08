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

I’m **Xiaoyu Zhang** (BBuf), a core developer of SGLang working on LLM inference at RadixArk. I build profiling tools for coding agents and keep a notebook on GPU kernels.

The cover replays SGLang’s git history. Each building is a file, and it turns orange when one of my commits touches it. Claude wrote the code for the interactive city and its companion film. [Explore the city →](https://bbuf.github.io/sglang-rings/?u=BBuf&lang=en)

## Selected projects

- **[tvm_mlir_learn](https://github.com/BBuf/tvm_mlir_learn)** · My compiler notebook. Follow a matrix multiply through MLIR lowering, or change a TVM schedule and inspect the generated code.
- **[how-to-optim-algorithm-in-cuda](https://github.com/BBuf/how-to-optim-algorithm-in-cuda)** · My CUDA notebook. I trace memory accesses in handwritten kernels and collect the CuTe, Triton and PTX articles I return to. [Field notes](https://github.com/BBuf/how-to-optim-algorithm-in-cuda/blob/master/large-language-model/README.md) · [Reading list](https://github.com/BBuf/how-to-optim-algorithm-in-cuda/blob/master/RESOURCES.md)
- **[SGLang](https://github.com/sgl-project/sglang)** · I work on serving and diffusion. For SANA-Video, I fused the operations that apply rotary embeddings to queries and keys. [Read the patch](https://github.com/sgl-project/sglang/pull/55573)
- **[cache-dit](https://github.com/vipshop/cache-dit)** · I contributed a fix for a FLUX.2 hang. Removing a rank-local cache kept every GPU rank participating in the same collective. [Read the fix](https://github.com/vipshop/cache-dit/pull/761)

## How I work with agents

When I give a coding agent a Torch trace, I want to see which kernel supports its recommendation. A contributor caught our profiler suggesting MoE fusion on a dense model because names like `silu` and `topk` matched. The skill now checks for MoE evidence before making that suggestion. [Profiler skill](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/tree/main/skills/llm-torch-profiler-analysis) · [The bug and its regression tests](https://github.com/BBuf/AI-Infra-Auto-Driven-SKILLS/pull/204)

## Elsewhere

[Zhihu column](https://www.zhihu.com/column/giantpandacv) · [RedNote](https://www.xiaohongshu.com/user/profile/69df06060000000034019365) · [WeChat Official Account](https://open.weixin.qq.com/qr/code?username=BBuf233) · [Bilibili](https://space.bilibili.com/30455390)
