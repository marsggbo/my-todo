# TODO 清单

> 默认共享文件：`~/.todo/todo.md`（纯文本真值，由 `todo` Skill 与 `todo_cli.py` 自动维护与渲染）。
> 可视化看板：`~/.todo/index.html`（支持列表/卡片切换、搜索、按标签/优先级/DDL 筛选）。

## 发版节奏（每周 1 版，稳步迭代）

- [ ] **【第 1 周发版】提交 `[2026-09-09] V16 ckpt-5500` 替换线上 `v13-dual`** `P0` `#release` `#asr` `created:2026-12-08` `ddl:2026-12-12`
  - 理由：最稳妥止血方案——400 静音幻觉率从 V13 的 14.50% 直降至 1.75%，同时内部业务总分 8.06% 全场第 1、开源中文/总分全面优于 V13。
- [ ] **【第 2 周发版】提交 `[2026-10-06] All V2 ckpt-36000` 全能主力升级** `P1` `#release` `#asr` `created:2026-12-08` `ddl:2026-12-19`
  - 理由：开源中/英/混全面大幅领先 V13（7.31% vs 8.13%），内部业务 8.24% 与 V13 持平且内部英/混更优，静音幻觉 2.25%。
- [ ] **【第 3 周发版】提交 `[2026-12-01] GradAlign V3 ckpt-55218`（或其与 V16/Base 的权重插值版）** `P1` `#release` `#asr` `created:2026-12-08` `ddl:2026-12-26`
  - 理由：开源总分 7.15%、开源混说 7.40%、静音幻觉 0.25% 均为全系最佳；发版前先做一次 V16/Base 插值补齐内部中文（5.62% → 目标 ~4%）。
- [ ] **【第 4 周+ 发版】带 `ja_train_mute`（19.8 万条静音）的新一轮实验模型** `P2` `#release` `#asr` `created:2026-12-08`
  - 候选：含 `online_curriculum` / `hard_replay` / `LoopRes` 收敛版及加入内部验证集的新一轮 GradAlign。

## 下一步实验路线（清晰版：区分“基于已有 ckpt 续训” vs “从基座从头跑”）

- [ ] **【数据前置】Hadoop 下载同事新数据 + 同步 `facemoji_mute_v1`（2 万条）并冻结新全量训练池** `P0` `#asr` `#data` `created:2026-12-10` `ddl:2026-12-12`
  - 现状：`ja_train_mute`（19.8 万条）已入库，`facemoji_mute_v1`（2 万条）已落盘本地 `/ssd3`；待从 Hadoop session 下载同事新数据并统一质检/对齐 `language None<asr_text>` 协议，合入新全量 YAML（作为阶段 2 全量重跑底座）。
- [ ] **【阶段 1 · 基于已有 ckpt 续训】跑通 `V18 ckpt-5500` 静音补丁（3,537 步）并测试差分 LoRA 跨版本移植** `P0` `#asr` `#mute` `created:2026-12-10` `ddl:2026-12-11`
  - 起跑方式：**基于 `V18 ckpt-5500` 续训**（`platform_mute_patch_from_v18_job.json`，`2:2:2:1:1` 定额采样，双机约 1.5h，**不等 Hadoop 新数据**）。
  - 下一步：跑完测四集，并用 `extract_lora_delta.py` 提取纯差分补丁移植至 `V16 / All-V2 / GradAlign-v2`，验证能否零重训成本快速上线止血。
- [ ] **【阶段 1 · 基于已有 ckpt 续训（备选）】`GradAlign-v2 ckpt-55218` / `V17 ckpt-2000` 静音补丁续训** `P1` `#asr` `#mute` `created:2026-12-10` `ddl:2026-12-13`
  - 起跑方式：**基于各自 SOTA ckpt 续训**（`platform_mute_patch_from_gradalign_v2_job.json` / `platform_mute_patch_from_v17_job.json`，3,537 步）；仅当 `V18` 差分补丁移植效果不够极致时补跑。
- [ ] **【阶段 2 · 从基座从头跑】`Static-v1` 新数据池版（固定配比 + 显式静音比例基线标尺）** `P1` `#asr` `#mixture` `created:2026-12-10` `ddl:2026-12-16`
  - 起跑方式：**从 `Qwen3-ASR-1.7B` 基座从头跑完整 1 轮（~55k 步）**（等 Hadoop 新数据 + `facemoji_mute_v1` 入池后开跑；注：原始 `All-V2` 不做配比会淹没静音，改用显式给静音留固定比例的 `Static-v1` 作为新池公平基线，或对 `All-V2` 静音组过采样）。
- [ ] **【阶段 2 · 从基座从头跑】`Static + Hard Replay` 新数据池版** `P1` `#asr` `#mixture` `created:2026-12-10` `ddl:2026-12-17`
  - 起跑方式：**从 `Qwen3-ASR-1.7B` 基座从头跑完整 1 轮**（旧池 16k 步已验证 `[p70, p98]` 难例回放收益极显著，等新池冻结后从头跑满收敛）。
- [ ] **【阶段 2 · 从基座从头跑】`GradAlign` 新数据池版（纳入内部业务验证集）** `P1` `#asr` `#mixture` `created:2026-12-10` `ddl:2026-12-18`
  - 起跑方式：**从 `Qwen3-ASR-1.7B` 基座从头跑完整 1 轮**（在 `validation.domains` 加入内部中文/英文/混说验证集，重新学习新池动态梯度配比）。
- [ ] **【阶段 2 · 从基座从头跑】`Online Curriculum` 新数据池版** `P1` `#asr` `#mixture` `created:2026-12-10` `ddl:2026-12-19`
  - 起跑方式：**从 `Qwen3-ASR-1.7B` 基座从头跑完整 1 轮**（旧任务排队期已暂停 0 ckpt，新池冻结后从基座起跑）。
- [ ] **【阶段 2 · 从基座从头跑】`LoopRes K2W2 LoRA` 新数据池版** `P2` `#asr` `#eval` `created:2026-12-10` `ddl:2026-12-21`
  - 起跑方式：**从 `Qwen3-ASR-1.7B` 基座从头跑完整 1 轮**（旧池 45k 步英文与内部混说极强，新池冻结后重跑并扫 `K=1,2,3` test-time scaling）。

## 进行中

- [ ] **重提 `SOV-Transcribe-1` 纯英文微调（从 `SOV-Transcribe-1` 基座从头跑）** `P0` `#asr` `#sov` `created:2026-12-07` `ddl:2026-12-11`
  - 现状：已修复 `lora_groups` YAML 缩进与多验证集收尾逻辑，最新可用代码版本 `20261210-174159_9b2f3ac`，已更新 `configs/platform_sov_en_job.json`（不依赖中文静音池，可随时提交）。
  - 下一步：在平台提交并观察前 1k 步 loss 和英文 eval。

## 待尝试（高优）

- [ ] **DraftMoE 补充消费级/工作站 GPU（RTX 4090 24GB & RTX A6000 48GB）泛化实验并替换论文 §6.1/§6.5 红色占位** `P1` `#paper` `#draftmoe` `#eval` `created:2026-12-07`
  - 原因：当前论文第 6 章以单卡 A100 为主力受控平台覆盖全量消融与扫参；获得 4090/A6000 后只需补跑 3 组定向硬件泛化实验，即可证明方法在真实消费级 24–48 GB 显存与不同 PCIe 主机上的可迁移性（已在 `sections/06_eval.tex` 用 `\textcolor{red}{...}` 占位）。
  - 下一步（拿到 4090/A6000 后按顺序执行）：① 跑启动 Roofline 标定（实测 $BW_{\max}, t_{\text{sync}}, B_e^{\min}$）与 decode/prefill 单双流反转验证；② 跑 `Qwen1.5-MoE`（28.6 GiB）与 `Qwen3-30B`（61 GiB）真实端到端吞吐与零 OOM 显存占用（对比 Native / ExpertFlow / Global-LRU / DraftMoE）；③ 跑 $B\in\{1,4\}$ 缓存命中率隔离测试，验证 `ElasticSlot-Pool` 在真实 24–48 GB 显存下避免 Global-LRU 0% 抖动悬崖，并将结果填入 `06_eval.tex` §6.1 & §6.5 替换红色占位。
- [ ] **GradAlign V3 与 V16 / Base 做 Adapter 权重插值（Model Soup）** `P1` `#asr` `#eval` `created:2026-12-07` `ddl:2026-12-12`
  - 原因：GradAlign V3 开源（7.24%）和静音防幻觉（0.25%）极强，V16 内部业务（8.06%）强、Base 内部中文（3.48%）强；用 `eval.py --lora_path2` 扫权重组合看能否兼得开源与内部（可同步叠加 `V18` 提取出的纯抗静音差分 LoRA）。

## 工程优化

- [ ] **简化 `launch.py` 命名参数：合并 `mix-name` 和 `run-tag` 为单个 `--run-name`** `P2` `#infra` `created:2026-12-07`
  - 原因：平台任务本来就有唯一任务名，同时传两遍太啰嗦；默认一级/二级目录直接同名，旧参数保留兼容。

## 已完成归档

- [x] **GradAlign V3 终版 `ckpt-55218` 同口径 7 维评测与 16 模型 Excel / HTML 看板更新** `#asr` `#eval` `done:2026-12-08`
  - 结果：开源总分 **7.15%**、开源混说 **7.40%**、静音幻觉 **0.25%** 均刷新全系最佳；内部业务 **8.80%** 偏弱，待做 V16/Base 权重插值。
- [x] **创建 GitHub 私有库 `marsggbo/my-todo` 并绑定 `~/.todo/` 自动同步** `#infra` `done:2026-12-07`
- [x] **修复 SOV-Transcribe-1 `en_sources_v3.yaml` 路径硬编码并发布独立目录 `20261207-111056_5b16bd9`** `#asr` `#sov` `done:2026-12-07`
- [x] **本地同口径评测 `GradAlign V3 ckpt-50000` 和 `LoopRes K2W2 ckpt-30000` 并更新 15 模型 Excel** `#asr` `#eval` `done:2026-12-07`
- [x] **实现解耦版 `online_curriculum`、`hard_replay` 与 `stage_schedule` 并生成 4 组平台 JSON** `#asr` `#mixture` `done:2026-12-04`
