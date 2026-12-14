# 2026 年开源 PR 与 Issue 贡献清单

GitHub 作者 [zhentaocc](https://github.com/zhentaocc) · 2026 年 1 月 1 日至 12 月 13 日（上海时间）。按 PR 和 issue 的创建时间统计。PR 状态截至 12 月 13 日，issue 状态核对于 12 月 14 日。

## 上游仓库汇总

| Repo | PR 总数 | 已合并 | Open | Draft | 已关闭未合并 | 本人创建的 Issue |
|---|---:|---:|---:|---:|---:|---:|
| [lightseekorg/tokenspeed](https://github.com/lightseekorg/tokenspeed) | 59 | 28 | 5 | 4 | 22 | 3 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 14 | 0 | 5 | 4 | 5 | 3 |
| [sgl-project/sglang](https://github.com/sgl-project/sglang) | 9 | 4 | 0 | 0 | 5 | 1 |
| [SemiAnalysisAI/InferenceX](https://github.com/SemiAnalysisAI/InferenceX) | 8 | 2 | 0 | 0 | 6 | 0 |
| [ROCm/aiter](https://github.com/ROCm/aiter) | 7 | 4 | 1 | 0 | 2 | 0 |
| [sgl-project/SpecForge](https://github.com/sgl-project/SpecForge) | 7 | 3 | 0 | 0 | 4 | 0 |
| [verl-project/verl-SpeCo](https://github.com/verl-project/verl-SpeCo) | 2 | 0 | 1 | 1 | 0 | 1 |
| [vllm-project/humming](https://github.com/vllm-project/humming) | 2 | 1 | 0 | 0 | 1 | 1 |
| [llvm/llvm-project](https://github.com/llvm/llvm-project) | 1 | 0 | 0 | 0 | 1 | 0 |
| [sgl-project/sgl-cookbook](https://github.com/sgl-project/sgl-cookbook) | 1 | 0 | 1 | 0 | 0 | 0 |
| **合计** | **110** | **42** | **13** | **9** | **46** | **9** |

## 本人创建的 Issue

由 zhentaocc 在 5 个上游仓库创建，共 9 个，其中 4 个 Open、5 个 Closed。

### lightseekorg/tokenspeed · 3 个 Issue

| 创建日期 | 主题 | 状态 | Issue | 标题 |
|---|---|---|---|---|
| 2026-12-13 | MI355X 解码性能回退 | Open | [Issue #4591](https://github.com/lightseekorg/tokenspeed/issues/4591) | [Perf][AMD] Non-speculative decode 17-21% slower on MI355X since #4426 (GDN retained history auto-enabled) |
| 2026-11-05 | EAGLE-4 / EAGLE-Harness 优化 | Open | [Issue #3068](https://github.com/lightseekorg/tokenspeed/issues/3068) | [Feature] EAGLE-4 / EAGLE-Harness performance on AMD MI355X (gfx950): optimization history and open items |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 适配 | Closed | [Issue #2758](https://github.com/lightseekorg/tokenspeed/issues/2758) | [Feature] EAGLE-4 / EAGLE-Harness on AMD MI355X (gfx950): summary and open items |

### vllm-project/vllm · 3 个 Issue

| 创建日期 | 主题 | 状态 | Issue | 标题 |
|---|---|---|---|---|
| 2026-10-21 | 滑动窗口 Attention 正确性 | Closed | [Issue #62828](https://github.com/vllm-project/vllm/issues/62828) | [Bug][ROCm]: ROCM_ATTN sliding-window kernels output NaN when an out-of-window KV slot holds NaN/Inf |
| 2026-10-20 | Unified Attention 正确性 | Closed | [Issue #62606](https://github.com/vllm-project/vllm/issues/62606) | [Bug][ROCm]: ROCM_AITER_UNIFIED_ATTN gives wrong output on gfx950 when a layer's KV cache is 2–4 GiB |
| 2026-10-15 | DFlash2 推测解码性能 | Open | [Issue #61761](https://github.com/vllm-project/vllm/issues/61761) | [RFC]: DFlash2 speculative decoding performance on ROCm (MI355X) |

### sgl-project/sglang · 1 个 Issue

| 创建日期 | 主题 | 状态 | Issue | 标题 |
|---|---|---|---|---|
| 2026-04-18 | InferenceX / Qwen3.5 FP8 精度 | Closed | [Issue #23084](https://github.com/sgl-project/sglang/issues/23084) | [Bug][ROCm][MI355X] Qwen3.5-397B-A17B-FP8 accuracy drop when tp=2 ep=2 with shared_experts_fusion is enabled |

### verl-project/verl-SpeCo · 1 个 Issue

| 创建日期 | 主题 | 状态 | Issue | 标题 |
|---|---|---|---|---|
| 2026-11-03 | verl-SpeCo 在线协同训练 | Open | [Issue #140](https://github.com/verl-project/verl-SpeCo/issues/140) | Tracking: DFlash co-training on ROCm (MI355X) and SGLang 0.5.16 |

### vllm-project/humming · 1 个 Issue

| 创建日期 | 主题 | 状态 | Issue | 标题 |
|---|---|---|---|---|
| 2026-10-29 | Humming 量化 | Closed | [Issue #181](https://github.com/vllm-project/humming/issues/181) | [RFC] ROCm (AMD MI355X / gfx950) support |

## 主题索引

| 主题 | PR 数 |
|---|---:|
| EAGLE-4 / EAGLE-Harness 优化 | 28 |
| vLLM 推测解码与 Attention | 13 |
| ROCm GEMM / GEMV 调优 | 11 |
| InferenceX 基准与优化 | 8 |
| 低精度推理与量化 | 7 |
| DeepSeek / MLA 优化 | 6 |
| Attention 与 KV cache | 5 |
| DFlash / EAGLE3 / Domino 训练 | 5 |
| Qwen3.5 推理优化 | 5 |
| ROCm 算子与运行时 | 4 |
| GLM-5.3-Flash 推测解码 | 4 |
| Qwen4 / DFlash2 适配 | 2 |
| verl-SpeCo 在线协同训练 | 2 |
| Humming 量化 | 2 |
| 训练数据与运行环境 | 2 |
| SGLang / AITER 算子融合 | 2 |
| Muse Spark MoE 推理 | 1 |
| 推测采样 | 1 |
| LLVM 寄存器溢出修复 | 1 |
| SGLang 推测解码 | 1 |

## 按仓库查看

每个仓库先列已合并、Open 和 Draft 的 PR，再单列已关闭未合并的 PR。各组按创建时间从近到远排列。“关闭关联”表示 GitHub 将 PR 列为可关闭该 issue。“—”表示未核实到相关公开 issue。

### [lightseekorg/tokenspeed](https://github.com/lightseekorg/tokenspeed) · 59 个 PR

#### 已合并、Open 和 Draft · 37 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-12-11 | EAGLE-4 / EAGLE-Harness 优化 | Open [PR #4548](https://github.com/lightseekorg/tokenspeed/pull/4548) | eagle_harness: serve trees up to 256 requests per rank on AMD, in CUDA graphs | 正文提及 [lightseekorg/tokenspeed#4591](https://github.com/lightseekorg/tokenspeed/issues/4591) |
| 2026-12-10 | Qwen4 / DFlash2 适配 | Open [PR #4444](https://github.com/lightseekorg/tokenspeed/pull/4444) | refactor(models): share aux hidden-state capture through a mixin | — |
| 2026-12-08 | ROCm GEMM / GEMV 调优 | Merged [PR #4333](https://github.com/lightseekorg/tokenspeed/pull/4333) | perf(amd): tune hipBLASLt for the Qwen3.8-27B TP1/TP2 GEMMs on gfx950 | 交叉引用 [lightseekorg/tokenspeed#4591](https://github.com/lightseekorg/tokenspeed/issues/4591) |
| 2026-12-07 | EAGLE-4 / EAGLE-Harness 优化 | Open [PR #4328](https://github.com/lightseekorg/tokenspeed/pull/4328) | feat(eagle-4): verify one request at the narrowest width bucket on ROCm | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-12-07 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #4327](https://github.com/lightseekorg/tokenspeed/pull/4327) | perf(gdn): verify ReplaySSM trees of up to 32 nodes in the chunked form on gfx950 | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-12-07 | EAGLE-4 / EAGLE-Harness 优化 | Open [PR #4323](https://github.com/lightseekorg/tokenspeed/pull/4323) | perf(gdn): take a 16-bit state as raw MMA operands in the AMD tree verify | — |
| 2026-12-07 | Qwen4 / DFlash2 适配 | Merged [PR #4315](https://github.com/lightseekorg/tokenspeed/pull/4315) | feat(spec): support DFlash2 drafts for Qwen4-35B-A3B | 关闭关联 [lightseekorg/tokenspeed#4293](https://github.com/lightseekorg/tokenspeed/issues/4293) |
| 2026-12-07 | 低精度推理与量化 | Draft [PR #4312](https://github.com/lightseekorg/tokenspeed/pull/4312) | perf(moe): use the compact FP8 pipeline for medium exact block-FP8 batches on gfx950 | 交叉引用 [lightseekorg/tokenspeed#4604](https://github.com/lightseekorg/tokenspeed/issues/4604) |
| 2026-11-30 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #4012](https://github.com/lightseekorg/tokenspeed/pull/4012) | fix(eagle4): accept draft_moe_quantization in the EAGLE-4 draft config | — |
| 2026-11-30 | EAGLE-4 / EAGLE-Harness 优化 | Open [PR #3985](https://github.com/lightseekorg/tokenspeed/pull/3985) | perf(eagle4): select the gfx950 candidate shard top-k in two launches | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-28 | 低精度推理与量化 | Draft [PR #3886](https://github.com/lightseekorg/tokenspeed/pull/3886) | feat(kv-cache): MXFP4 MLA latent KV cache for Kimi-K3.1 DSA sparse MLA on gfx950 | — |
| 2026-11-26 | 低精度推理与量化 | Draft [PR #3805](https://github.com/lightseekorg/tokenspeed/pull/3805) | feat(attention): add MXFP4 KV cache for paged MHA | — |
| 2026-11-24 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3772](https://github.com/lightseekorg/tokenspeed/pull/3772) | feat(amd): Gluon draft-tree decode over BF16 and FP8 E4M3 KV on gfx950 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-24 | Attention 与 KV cache | Merged [PR #3760](https://github.com/lightseekorg/tokenspeed/pull/3760) | feat(mha): serve head dim 256 through the gfx950 Gluon extend | — |
| 2026-11-19 | ROCm GEMM / GEMV 调优 | Merged [PR #3610](https://github.com/lightseekorg/tokenspeed/pull/3610) | perf(gemm): gfx950 GEMV buckets for wide Qwen3.8 decode projections, 32-row TunableOp picks | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-19 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3607](https://github.com/lightseekorg/tokenspeed/pull/3607) | perf(conv): run every draft-tree token of a request in one tree conv program | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-19 | Attention 与 KV cache | Merged [PR #3606](https://github.com/lightseekorg/tokenspeed/pull/3606) | perf(amd): run head dim 256 MHA decode on the gfx950 Gluon kernel | — |
| 2026-11-19 | ROCm 算子与运行时 | Merged [PR #3603](https://github.com/lightseekorg/tokenspeed/pull/3603) | fix(conv1d): don't key causal conv1d binaries on the state pool size | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-19 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3602](https://github.com/lightseekorg/tokenspeed/pull/3602) | fix(eagle-harness): refuse cost data measured at another TP size | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) |
| 2026-11-19 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3601](https://github.com/lightseekorg/tokenspeed/pull/3601) | fix(eagle-harness): refuse chain cost measurements narrower than 16 tokens | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) |
| 2026-11-19 | ROCm 算子与运行时 | Merged [PR #3600](https://github.com/lightseekorg/tokenspeed/pull/3600) | fix(gdn): plan chunk indices for every chunk size from the host length hint | — |
| 2026-11-18 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3580](https://github.com/lightseekorg/tokenspeed/pull/3580) | ci(amd): add a Qwen3.8-27B EAGLE-4 server smoke task on MI355 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) |
| 2026-11-17 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3523](https://github.com/lightseekorg/tokenspeed/pull/3523) | fix(eagle4): accept the decode_monokernel key startup sets on draft configs | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-16 | Attention 与 KV cache | Merged [PR #3460](https://github.com/lightseekorg/tokenspeed/pull/3460) | fix(gfx950): stop recompiling rel-MHA prefill kernels per batch size | 正文提及 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-10 | ROCm GEMM / GEMV 调优 | Draft [PR #3251](https://github.com/lightseekorg/tokenspeed/pull/3251) | feat(kernel): opt-in online autotune of gfx950 BF16 GEMV routing | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-09 | 推测采样 | Merged [PR #3219](https://github.com/lightseekorg/tokenspeed/pull/3219) | feat(sampling): speculative sampling on the triton backend | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-07 | ROCm GEMM / GEMV 调优 | Merged [PR #3117](https://github.com/lightseekorg/tokenspeed/pull/3117) | perf(amd): route Qwen3.8-27B decode projections to the Gluon GEMVs on gfx950 | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-07 | ROCm GEMM / GEMV 调优 | Merged [PR #3116](https://github.com/lightseekorg/tokenspeed/pull/3116) | feat(gemm): replay committed offline-tuned TunableOp BLAS solutions for dense GEMMs on ROCm | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-07 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #3115](https://github.com/lightseekorg/tokenspeed/pull/3115) | perf(mha): target verify: fold the verify rows per request in the Triton MHA decode | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-03 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #2972](https://github.com/lightseekorg/tokenspeed/pull/2972) | perf(mha): draft tree lanes: run the lane prefix as one Triton decode per request, with batch-shaped key splits | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-03 | ROCm 算子与运行时 | Merged [PR #2962](https://github.com/lightseekorg/tokenspeed/pull/2962) | perf(layernorm): run GemmaRMSNorm through fused Triton kernels on AMD | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-03 | Attention 与 KV cache | Merged [PR #2942](https://github.com/lightseekorg/tokenspeed/pull/2942) | perf(gfx950): stop recompiling MHA prefill kernels per batch size | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-03 | Attention 与 KV cache | Merged [PR #2941](https://github.com/lightseekorg/tokenspeed/pull/2941) | fix(amd): run short prefill requests through the regular tile path on gfx950 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-29 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #2809](https://github.com/lightseekorg/tokenspeed/pull/2809) | feat(amd): run the EAGLE-Harness tree and policy kernels on gfx950 with Triton | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #2767](https://github.com/lightseekorg/tokenspeed/pull/2767) | feat(kernel): Gluon EAGLE-4 candidate shard top-k and tail for gfx950 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Merged [PR #2755](https://github.com/lightseekorg/tokenspeed/pull/2755) | feat(amd): tree attention cascade in the mha backend | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | ROCm 算子与运行时 | Merged [PR #2753](https://github.com/lightseekorg/tokenspeed/pull/2753) | fix(kernel): write strided output rows in the Triton rmsnorm | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |

#### 已关闭未合并 · 22 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-12-08 | ROCm GEMM / GEMV 调优 | Closed [PR #4332](https://github.com/lightseekorg/tokenspeed/pull/4332) | perf(amd): tune hipBLASLt for the Qwen3.8-27B TP1/TP2 GEMMs on gfx950 | 正文提及 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-12-06 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #4291](https://github.com/lightseekorg/tokenspeed/pull/4291) | feat(eagle-harness): opt-in per-round trace of depth, verify width and GPU time | 正文提及 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-12-06 | 低精度推理与量化 | Closed [PR #4290](https://github.com/lightseekorg/tokenspeed/pull/4290) | perf(moe): use the compact FP8 pipeline for medium exact block-FP8 batches on gfx950 | — |
| 2026-11-30 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #3984](https://github.com/lightseekorg/tokenspeed/pull/3984) | perf(conv): run every draft-tree token of a request in one tree conv program | — |
| 2026-11-25 | Muse Spark MoE 推理 | Closed [PR #3794](https://github.com/lightseekorg/tokenspeed/pull/3794) | feat(muse-spark): decode monokernel under MoE EP8 via a MoE TP8 expert copy | — |
| 2026-11-25 | 低精度推理与量化 | Closed [PR #3793](https://github.com/lightseekorg/tokenspeed/pull/3793) | perf(amd): MXFP4 route tiles for 129-256 rows of Muse Spark TP8 experts | — |
| 2026-11-25 | ROCm GEMM / GEMV 调优 | Closed [PR #3779](https://github.com/lightseekorg/tokenspeed/pull/3779) | perf(qwen3.8-flash): gfx950 decode GEMM and GEMV entries for the TP1 projections | — |
| 2026-11-25 | ROCm GEMM / GEMV 调优 | Closed [PR #3778](https://github.com/lightseekorg/tokenspeed/pull/3778) | perf(amd): skinny BF16 GEMM for Muse Spark TP8 verify-row projections on gfx950 | — |
| 2026-11-23 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #3748](https://github.com/lightseekorg/tokenspeed/pull/3748) | perf(eagle4): optimize candidate head GEMV and greedy token selection | — |
| 2026-11-23 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #3741](https://github.com/lightseekorg/tokenspeed/pull/3741) | perf(eagle4): add draft decode monokernel | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-20 | ROCm GEMM / GEMV 调优 | Closed [PR #3653](https://github.com/lightseekorg/tokenspeed/pull/3653) | fix(rocm): link torch's amdgpu.ids so MI355X loads its device tuned GEMM file | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-19 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #3611](https://github.com/lightseekorg/tokenspeed/pull/3611) | perf(eagle4): select the gfx950 candidate shard top-k in two launches | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-18 | 低精度推理与量化 | Closed [PR #3565](https://github.com/lightseekorg/tokenspeed/pull/3565) | feat(mha): read a per-tensor scaled FP8 KV cache in the portable Triton kernels and the draft-tree cascade | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) |
| 2026-11-17 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #3533](https://github.com/lightseekorg/tokenspeed/pull/3533) | feat(eagle4): support drafts that ship only the full LM head | 交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-11-10 | ROCm GEMM / GEMV 调优 | Closed [PR #3250](https://github.com/lightseekorg/tokenspeed/pull/3250) | feat(kernel): offline tuner for the gfx950 BF16 GEMV routing tables | — |
| 2026-11-10 | 低精度推理与量化 | Closed [PR #3231](https://github.com/lightseekorg/tokenspeed/pull/3231) | feat(mha): serve an FP8 E4M3 KV cache through the portable Triton MHA kernels on AMD, draft trees included | — |
| 2026-11-09 | ROCm GEMM / GEMV 调优 | Closed [PR #3215](https://github.com/lightseekorg/tokenspeed/pull/3215) | feat(amd): add research Gluon GEMMs for Qwen3.8-27B decode projections | — |
| 2026-11-03 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #2976](https://github.com/lightseekorg/tokenspeed/pull/2976) | perf(eagle4): score static tree candidates from the candidate head's draft top-k | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #2771](https://github.com/lightseekorg/tokenspeed/pull/2771) | feat(amd): native HIP EAGLE-Harness kernels and device chain for gfx950, dispatched through the registry | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #2757](https://github.com/lightseekorg/tokenspeed/pull/2757) | feat(amd): serve EAGLE-Harness on gfx950 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #2756](https://github.com/lightseekorg/tokenspeed/pull/2756) | feat(amd): build the EAGLE-Harness kernels and run its rounds on gfx950 | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |
| 2026-10-28 | EAGLE-4 / EAGLE-Harness 优化 | Closed [PR #2754](https://github.com/lightseekorg/tokenspeed/pull/2754) | feat(kernel/amd): run the EAGLE-4 candidate head ops on AMD | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) |

### [vllm-project/vllm](https://github.com/vllm-project/vllm) · 14 个 PR

#### 已合并、Open 和 Draft · 9 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-10-29 | vLLM 推测解码与 Attention | Open [PR #64325](https://github.com/vllm-project/vllm/pull/64325) | \[ROCm\]\[Perf\] Defer GDN spec decode state stores in the Triton MTP kernel | 交叉引用 [vllm-project/vllm#47572](https://github.com/vllm-project/vllm/issues/47572)<br>交叉引用 [vllm-project/vllm#49232](https://github.com/vllm-project/vllm/issues/49232)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761)<br>交叉引用 [vllm-project/vllm#69152](https://github.com/vllm-project/vllm/issues/69152)<br>交叉引用 [vllm-project/vllm#69375](https://github.com/vllm-project/vllm/issues/69375)<br>交叉引用 [vllm-project/vllm#71747](https://github.com/vllm-project/vllm/issues/71747) |
| 2026-10-22 | GLM-5.3-Flash 推测解码 | Draft [PR #63073](https://github.com/vllm-project/vllm/pull/63073) | \[Perf\]\[ROCm\]\[GLM-5.3-Flash\] Gluon KDA spec decode kernel for gfx950 | 交叉引用 [vllm-project/vllm#49232](https://github.com/vllm-project/vllm/issues/49232)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-22 | GLM-5.3-Flash 推测解码 | Draft [PR #63071](https://github.com/vllm-project/vllm/pull/63071) | \[Perf\]\[ROCm\]\[GLM-5.3-Flash\] Defer KDA spec decode state writes | 交叉引用 [vllm-project/vllm#49232](https://github.com/vllm-project/vllm/issues/49232)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-22 | GLM-5.3-Flash 推测解码 | Draft [PR #63070](https://github.com/vllm-project/vllm/pull/63070) | \[Perf\]\[ROCm\]\[GLM-5.3-Flash\] Default to breakable CUDA graphs on ROCm | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-22 | vLLM 推测解码与 Attention | Draft [PR #63069](https://github.com/vllm-project/vllm/pull/63069) | \[Bugfix\]\[ROCm\] Let ROCM_ATTN share the BLHNC KV cache layout | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-20 | vLLM 推测解码与 Attention | Open [PR #62605](https://github.com/vllm-project/vllm/pull/62605) | \[ROCm\]\[Perf\] prefix_prefill: run mixed batches on all XCDs and skip empty query blocks | — |
| 2026-10-15 | vLLM 推测解码与 Attention | Open [PR #61760](https://github.com/vllm-project/vllm/pull/61760) | \[Kernel\]\[Attention\] Split-K for non-causal speculative rows; window segments for multi-query rows | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-13 | vLLM 推测解码与 Attention | Open [PR #61434](https://github.com/vllm-project/vllm/pull/61434) | \[Perf\]\[Spec Decode\] Defer GDN spec decode state stores to the next step | 交叉引用 [vllm-project/vllm#47572](https://github.com/vllm-project/vllm/issues/47572)<br>交叉引用 [vllm-project/vllm#49232](https://github.com/vllm-project/vllm/issues/49232)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761)<br>交叉引用 [vllm-project/vllm#69152](https://github.com/vllm-project/vllm/issues/69152)<br>交叉引用 [vllm-project/vllm#69375](https://github.com/vllm-project/vllm/issues/69375)<br>交叉引用 [vllm-project/vllm#71747](https://github.com/vllm-project/vllm/issues/71747) |
| 2026-10-13 | vLLM 推测解码与 Attention | Open [PR #61433](https://github.com/vllm-project/vllm/pull/61433) | \[ROCm\]\[Spec Decode\] Rank unified attention above ROCM_ATTN for spec decode and hybrid models | 正文提及 [vllm-project/vllm#54438](https://github.com/vllm-project/vllm/issues/54438)<br>正文提及 [vllm-project/vllm#64680](https://github.com/vllm-project/vllm/issues/64680)<br>正文提及 [vllm-project/vllm#70172](https://github.com/vllm-project/vllm/issues/70172)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761)<br>交叉引用 [vllm-project/vllm#62606](https://github.com/vllm-project/vllm/issues/62606)<br>交叉引用 [vllm-project/vllm#62828](https://github.com/vllm-project/vllm/issues/62828)<br>交叉引用 [vllm-project/vllm#71503](https://github.com/vllm-project/vllm/issues/71503) |

#### 已关闭未合并 · 5 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-10-22 | GLM-5.3-Flash 推测解码 | Closed [PR #63072](https://github.com/vllm-project/vllm/pull/63072) | \[ROCm\]\[GLM-5.3-Flash\] Pass precomputed chunk indices to chunk_kda | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-21 | vLLM 推测解码与 Attention | Closed [PR #62813](https://github.com/vllm-project/vllm/pull/62813) | \[ROCm\] Rank TRITON_ATTN above unified attention on gfx950 until the aiter pin has the #62606 fix | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761)<br>交叉引用 [vllm-project/vllm#62606](https://github.com/vllm-project/vllm/issues/62606)<br>交叉引用 [vllm-project/vllm#62828](https://github.com/vllm-project/vllm/issues/62828) |
| 2026-10-19 | vLLM 推测解码与 Attention | Closed [PR #62415](https://github.com/vllm-project/vllm/pull/62415) | \[ROCm\]\[Bugfix\] Zero out-of-window V in ROCM_ATTN's sliding-window kernels | 关闭关联 [vllm-project/vllm#62828](https://github.com/vllm-project/vllm/issues/62828)<br>交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-19 | vLLM 推测解码与 Attention | Closed [PR #62381](https://github.com/vllm-project/vllm/pull/62381) | \[ROCm\]\[Perf\] Skip the AITER packed GDN path under speculative decoding | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-13 | vLLM 推测解码与 Attention | Closed [PR #61429](https://github.com/vllm-project/vllm/pull/61429) | \[Perf\]\[Spec Decode\] Faster vocab top-k when flashinfer is unavailable (Triton, aiter topk_plain on ROCm) | 交叉引用 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |

### [sgl-project/sglang](https://github.com/sgl-project/sglang) · 9 个 PR

#### 已合并、Open 和 Draft · 4 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-03-26 | SGLang / AITER 算子融合 | Merged [PR #21421](https://github.com/sgl-project/sglang/pull/21421) | \[AMD\]Integrate aiter's fused_topk for softmax scoring in topk function | — |
| 2026-03-17 | Qwen3.5 推理优化 | Merged [PR #20736](https://github.com/sgl-project/sglang/pull/20736) | \[AMD\] Enable share expert fusion with router experts for Qwen3.5 BF16 & FP8 | — |
| 2026-02-11 | DeepSeek / MLA 优化 | Merged [PR #18624](https://github.com/sgl-project/sglang/pull/18624) | \[AMD\] DSR1/V3 use fp8 bmm in MLA for MI300X | — |
| 2026-02-04 | DeepSeek / MLA 优化 | Merged [PR #18242](https://github.com/sgl-project/sglang/pull/18242) | \[ROCm\] Optimize Deepseek R1 on MI300X | — |

#### 已关闭未合并 · 5 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-04-22 | SGLang 推测解码 | Closed [PR #23388](https://github.com/sgl-project/sglang/pull/23388) | \[Speculative\]\[ROCm/MI355X\] Enable DFlash speculative decoding on ROCm/MI355X | 交叉引用 [XinyuJiangCMU/miles#1](https://github.com/XinyuJiangCMU/miles/issues/1)<br>交叉引用 [sgl-project/sglang#23494](https://github.com/sgl-project/sglang/issues/23494)<br>交叉引用 [sgl-project/sglang#35003](https://github.com/sgl-project/sglang/issues/35003)<br>交叉引用 [sgl-project/sglang#46462](https://github.com/sgl-project/sglang/issues/46462) |
| 2026-04-16 | DeepSeek / MLA 优化 | Closed [PR #22938](https://github.com/sgl-project/sglang/pull/22938) | \[AMD\]\[MI30X\] Restore DeepSeek MLA MI300X paths after MLA refactor (#19122) | — |
| 2026-03-16 | Qwen3.5 推理优化 | Closed [PR #20667](https://github.com/sgl-project/sglang/pull/20667) | \[AMD\]feat: Implement fused qk_norm and RoPE caching for improving Qwen3.5 BF16 | 交叉引用 [sgl-project/sglang#21302](https://github.com/sgl-project/sglang/issues/21302) |
| 2026-03-10 | SGLang / AITER 算子融合 | Closed [PR #20242](https://github.com/sgl-project/sglang/pull/20242) | \[AMD\] Add aiter backend for GemmaRMSNorm, causal_conv1d and topk_softmax | — |
| 2026-03-09 | Qwen3.5 推理优化 | Closed [PR #20147](https://github.com/sgl-project/sglang/pull/20147) | \[AMD\] optimize qwen3_5 by integrating aiter for gemma_rmsnorm and fused_qk_norm_mrope_cache_quant | — |

### [SemiAnalysisAI/InferenceX](https://github.com/SemiAnalysisAI/InferenceX) · 8 个 PR

#### 已合并、Open 和 Draft · 2 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-04-16 | InferenceX 基准与优化 | Merged [PR #1036](https://github.com/SemiAnalysisAI/InferenceX/pull/1036) | \[AMD\]\[MI35X\]Update qwen3.5 perf | 交叉引用 [sgl-project/sglang#19633](https://github.com/sgl-project/sglang/issues/19633) |
| 2026-04-01 | InferenceX 基准与优化 | Merged [PR #986](https://github.com/SemiAnalysisAI/InferenceX/pull/986) | \[AMD\]\[MI30X\]Update Qwen3.5 perf | — |

#### 已关闭未合并 · 6 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-03-30 | InferenceX 基准与优化 | Closed [PR #980](https://github.com/SemiAnalysisAI/InferenceX/pull/980) | \[AMD\]\[MI35X\]Update  qwen3.5 perf | — |
| 2026-03-26 | InferenceX 基准与优化 | Closed [PR #946](https://github.com/SemiAnalysisAI/InferenceX/pull/946) | \[AMD\] \[Don't Merge\] Update cli args qwen | — |
| 2026-03-25 | InferenceX 基准与优化 | Closed [PR #942](https://github.com/SemiAnalysisAI/InferenceX/pull/942) | \[WIP\]\[AMD\]feat: enhance Qwen benchmark scripts with additional parameters | — |
| 2026-02-26 | InferenceX 基准与优化 | Closed [PR #810](https://github.com/SemiAnalysisAI/InferenceX/pull/810) | Enable self hosted runners | — |
| 2026-02-26 | InferenceX 基准与优化 | Closed [PR #809](https://github.com/SemiAnalysisAI/InferenceX/pull/809) | Enable self hosted runners | — |
| 2026-02-05 | InferenceX 基准与优化 | Closed [PR #645](https://github.com/SemiAnalysisAI/InferenceX/pull/645) | \[WIP\]\[AMD\] Include latest MI300X results | — |

### [ROCm/aiter](https://github.com/ROCm/aiter) · 7 个 PR

#### 已合并、Open 和 Draft · 5 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-10-28 | vLLM 推测解码与 Attention | Open [PR #7069](https://github.com/ROCm/aiter/pull/7069) | \[Triton/Gluon\] GDR decode: optional deferred spec-decode state | 页面提及 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-10-19 | vLLM 推测解码与 Attention | Merged [PR #6661](https://github.com/ROCm/aiter/pull/6661) | \[Triton/Gluon\] Fix unified_attention gfx950 wrong output when packed KV cache is 2–4 GiB | 页面提及 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761)<br>页面提及 [vllm-project/vllm#62606](https://github.com/vllm-project/vllm/issues/62606)<br>页面提及 [vllm-project/vllm#65611](https://github.com/vllm-project/vllm/issues/65611) |
| 2026-10-15 | vLLM 推测解码与 Attention | Merged [PR #6586](https://github.com/ROCm/aiter/pull/6586) | \[HIP\] \[Fix\]\[Perf\] topk_plain: correct multi-block fp16/bf16 results, graph-capturable and faster small-batch merge | 页面提及 [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) |
| 2026-03-06 | Qwen3.5 推理优化 | Merged [PR #2199](https://github.com/ROCm/aiter/pull/2199) | Enhance fused_qk_norm_rope_cache_quant functions by adding rotary_dim | 页面提及 [sgl-project/sglang#21302](https://github.com/sgl-project/sglang/issues/21302) |
| 2026-02-11 | DeepSeek / MLA 优化 | Merged [PR #2024](https://github.com/ROCm/aiter/pull/2024) | \[gfx942\]Add new GEMM configuration files for DSKR1 | — |

#### 已关闭未合并 · 2 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-06-09 | DeepSeek / MLA 优化 | Closed [PR #3629](https://github.com/ROCm/aiter/pull/3629) | \[DSV4\]\[CK\]\[MI35X\] fp8 blockwise batched_gemm for dsv4 wo_a | — |
| 2026-01-12 | DeepSeek / MLA 优化 | Closed [PR #1815](https://github.com/ROCm/aiter/pull/1815) | \[Bug fix\] Fix memory access fault when bs >64 in fp8 mqa logits | — |

### [sgl-project/SpecForge](https://github.com/sgl-project/SpecForge) · 7 个 PR

#### 已合并、Open 和 Draft · 3 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-08-20 | DFlash / EAGLE3 / Domino 训练 | Merged [PR #779](https://github.com/sgl-project/SpecForge/pull/779) | perf(rocm): enable Liger fused RMSNorm/SwiGLU for AMD DFlash configs | — |
| 2026-08-19 | DFlash / EAGLE3 / Domino 训练 | Merged [PR #773](https://github.com/sgl-project/SpecForge/pull/773) | fix(dflash): gate flex_attention BACKEND=TRITON on torch>=2.11 (fixes ROCm) | — |
| 2026-07-17 | 训练数据与运行环境 | Merged [PR #698](https://github.com/sgl-project/SpecForge/pull/698) | \[ROCm\] AMD ROCm enablement — tutorial + managed_local Mooncake teardown/pin fixes | — |

#### 已关闭未合并 · 4 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-08-20 | 训练数据与运行环境 | Closed [PR #777](https://github.com/sgl-project/SpecForge/pull/777) | fix(data): skip zero-message conversations before apply_chat_template | — |
| 2026-07-17 | DFlash / EAGLE3 / Domino 训练 | Closed [PR #701](https://github.com/sgl-project/SpecForge/pull/701) | rocm: Domino support (validated + example) | — |
| 2026-07-17 | DFlash / EAGLE3 / Domino 训练 | Closed [PR #700](https://github.com/sgl-project/SpecForge/pull/700) | rocm: DFlash support (validated + example) | — |
| 2026-07-17 | DFlash / EAGLE3 / Domino 训练 | Closed [PR #699](https://github.com/sgl-project/SpecForge/pull/699) | rocm: EAGLE3 support (lazy yunchang + graceful fa/usp errors + example) | — |

### [verl-project/verl-SpeCo](https://github.com/verl-project/verl-SpeCo) · 2 个 PR

#### 已合并、Open 和 Draft · 2 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-11-03 | verl-SpeCo 在线协同训练 | Draft [PR #139](https://github.com/verl-project/verl-SpeCo/pull/139) | fix(sglang): collect drafter hidden states on SGLang v0.5.13-v0.5.16, including DFlash spec-v2 | 交叉引用 [verl-project/verl-SpeCo#140](https://github.com/verl-project/verl-SpeCo/issues/140) |
| 2026-09-15 | verl-SpeCo 在线协同训练 | Open [PR #83](https://github.com/verl-project/verl-SpeCo/pull/83) | \[Speco\] Enable ROCm/MI355X for DFlash drafter co-training (SGLang + vLLM) | 交叉引用 [verl-project/verl-SpeCo#140](https://github.com/verl-project/verl-SpeCo/issues/140) |

### [vllm-project/humming](https://github.com/vllm-project/humming) · 2 个 PR

#### 已合并、Open 和 Draft · 1 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-10-29 | Humming 量化 | Merged [PR #180](https://github.com/vllm-project/humming/pull/180) | fix: use 64-bit element offsets in weight quant / pack kernels | 交叉引用 [vllm-project/humming#181](https://github.com/vllm-project/humming/issues/181) |

#### 已关闭未合并 · 1 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-10-30 | Humming 量化 | Closed [PR #182](https://github.com/vllm-project/humming/pull/182) | \[ROCm\] AMD MI355X (gfx950) support | 交叉引用 [vllm-project/humming#181](https://github.com/vllm-project/humming/issues/181) |

### [llvm/llvm-project](https://github.com/llvm/llvm-project) · 1 个 PR

#### 已关闭未合并 · 1 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-11-03 | LLVM 寄存器溢出修复 | Closed [PR #238213](https://github.com/llvm/llvm-project/pull/238213) | \[InlineSpiller\] Preserve slot lanes when spilling a partial split def | 交叉引用 [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758)<br>交叉引用 [llvm/llvm-project#225054](https://github.com/llvm/llvm-project/issues/225054) |

### [sgl-project/sgl-cookbook](https://github.com/sgl-project/sgl-cookbook) · 1 个 PR

#### 已合并、Open 和 Draft · 1 个 PR

| 创建日期 | 主题 | PR | 标题 | 相关 issue |
|---|---|---|---|---|
| 2026-04-15 | Qwen3.5 推理优化 | Open [PR #242](https://github.com/sgl-project/sgl-cookbook/pull/242) | \[AMD\]\[MI30X\]Update qwen35 cookbook to use aiter backend | — |

## PR 引用或关联的 issue 索引

- [XinyuJiangCMU/miles#1](https://github.com/XinyuJiangCMU/miles/issues/1) — \[Roadmap\] Miles AMD Development
- [lightseekorg/tokenspeed#2758](https://github.com/lightseekorg/tokenspeed/issues/2758) — \[Feature\] EAGLE-4 / EAGLE-Harness on AMD MI355X (gfx950): summary and open items
- [lightseekorg/tokenspeed#3068](https://github.com/lightseekorg/tokenspeed/issues/3068) — \[Feature\] EAGLE-4 / EAGLE-Harness performance on AMD MI355X (gfx950): optimization history and open items
- [lightseekorg/tokenspeed#4293](https://github.com/lightseekorg/tokenspeed/issues/4293) — \[Feature\] Qwen4-35B-A3B: DFLASH speculative decoding with the public RadixArk/Qwen4-35B-A3B-Dflash2 draft
- [lightseekorg/tokenspeed#4591](https://github.com/lightseekorg/tokenspeed/issues/4591) — \[Perf\]\[AMD\] Non-speculative decode 17-21% slower on MI355X since #4426 (GDN retained history auto-enabled)
- [lightseekorg/tokenspeed#4604](https://github.com/lightseekorg/tokenspeed/issues/4604) — \[Feature\] Qwen3.8-Flash-Next-FP8 on gfx950: block-FP8 experts in the Gluon MoE and the decode monokernel
- [llvm/llvm-project#225054](https://github.com/llvm/llvm-project/issues/225054) — \[InlineSpiller\] hoistSpillInsideBB: partial-subregister split shares spill slot→ full-width store corrupts loop-carried sibling (gfx950 miscompile)
- [sgl-project/sglang#19633](https://github.com/sgl-project/sglang/issues/19633) — \[Bug\] ROCm MI355 Qwen 3.5 397B FP8 Perf Worse than BF16
- [sgl-project/sglang#21302](https://github.com/sgl-project/sglang/issues/21302) — \[AITER-Upgrade\] PR readiness
- [sgl-project/sglang#23494](https://github.com/sgl-project/sglang/issues/23494) — AMD Development Roadmap (2026 Q2)
- [sgl-project/sglang#35003](https://github.com/sgl-project/sglang/issues/35003) — AMD Development Roadmap (2026 Q3)
- [sgl-project/sglang#46462](https://github.com/sgl-project/sglang/issues/46462) — AMD Development Roadmap (2026 Q4)
- [verl-project/verl-SpeCo#140](https://github.com/verl-project/verl-SpeCo/issues/140) — Tracking: DFlash co-training on ROCm (MI355X) and SGLang 0.5.16
- [vllm-project/humming#181](https://github.com/vllm-project/humming/issues/181) — \[RFC\] ROCm (AMD MI355X / gfx950) support
- [vllm-project/vllm#47572](https://github.com/vllm-project/vllm/issues/47572) — \[RFC\]: ReplaySSM: cache SSM inputs instead of state for faster standard and speculative decode (Mamba2 + GDN)
- [vllm-project/vllm#49232](https://github.com/vllm-project/vllm/issues/49232) — \[RFC\]: ReplaySSM: cache SSM inputs instead of state for faster standard and speculative decode (Mamba2 + GDN)
- [vllm-project/vllm#54438](https://github.com/vllm-project/vllm/issues/54438) — \[Performance\]: gfx1100 ranks ROCM_ATTN above TRITON_ATTN for a custom kernel it does not use at head_size 256
- [vllm-project/vllm#61761](https://github.com/vllm-project/vllm/issues/61761) — \[RFC\]: DFlash2 speculative decoding performance on ROCm (MI355X)
- [vllm-project/vllm#62606](https://github.com/vllm-project/vllm/issues/62606) — \[Bug\]\[ROCm\]: ROCM_AITER_UNIFIED_ATTN gives wrong output on gfx950 when a layer's KV cache is 2–4 GiB
- [vllm-project/vllm#62828](https://github.com/vllm-project/vllm/issues/62828) — \[Bug\]\[ROCm\]: ROCM_ATTN sliding-window kernels output NaN when an out-of-window KV slot holds NaN/Inf
- [vllm-project/vllm#64680](https://github.com/vllm-project/vllm/issues/64680) — \[Bug\]: ROCM_AITER_FA crashes with draft_model/EAGLE drafters in extend_forward (None prefix in merge_attn_states; cp_mha_gather_cache illegal address)
- [vllm-project/vllm#65611](https://github.com/vllm-project/vllm/issues/65611) — \[Bug\]: gpt-oss-20b + nebius/EAGLE3-gpt-oss-20b gives corrupted greedy output at num_speculative_tokens >= 5 on MI355X (correct with --enforce-eager)
- [vllm-project/vllm#69152](https://github.com/vllm-project/vllm/issues/69152) — \[Performance\]: Fused CUDA GDN MTP decode kernel stores a full recurrent state per draft token
- [vllm-project/vllm#69375](https://github.com/vllm-project/vllm/issues/69375) — \[Perf\]\[Spec Decode\] Support draft windows above 8 tokens in GDN/KDA spec-decode kernels (T=9 for DSpark, T=16 for DFlash/DSpine)
- [vllm-project/vllm#70172](https://github.com/vllm-project/vllm/issues/70172) — \[ROCm\]\[Performance\]: --kv-cache-dtype-skip-layers makes fp8 KV decode ~14x slower on MI300X (custom paged attention disabled by stride-padded blocks)
- [vllm-project/vllm#71503](https://github.com/vllm-project/vllm/issues/71503) — \[Performance\]\[ROCm\] CDNA ranks ROCM_ATTN first for models with sliding-window layers, where it runs the Triton paged-attention fallback (~10x slower than ROCM_AITER_UNIFIED_ATTN on MI355X at 100k context)
- [vllm-project/vllm#71747](https://github.com/vllm-project/vllm/issues/71747) — \[RFC\]: Enable deferred GDN state stores with prefix caching
