# Model Card — bailu（GPT-SoVITS v1，e8_s168）

## 基本信息

| 项 | 值 |
|---|---|
| 模型类型 | GPT-SoVITS v1 SoVITS (S2) 微调权重；GPT (S1) 不微调 |
| 权重 | `weights/bailu_e8_s168.pth`（84,932,160 bytes，SHA-256 `86b8ab6c04666018d48c3f669a260bffa93ff7be91a1461370dee5fe4540dfa2`） |
| 训练信息 | v1；`info = 8epoch_168iteration`；673 个张量全部 finite；`text_embedding` 行数 322 |
| 参考音频 | `reference/bailu_ref_v2.wav`（5.77 s，32 kHz，单声道，16 bit PCM，峰值 −2.6 dBFS） |
| 参考文本 | `不过也就一方小小的天地，却感觉可以比平时更加自由的呼吸。` |
| 预训练 | S2 初始化：`s2G488k.pth` + `s2D488k.pth`；S1：`s1bert25hz-2kh-longer-epoch=68e-step=50232.ckpt`（v1，冻结） |
| 与线上的关系 | 与原 9880 白露服务加载的 `SoVITS_weights/bailu_e8_s168.pth` 相同（哈希与备份清单一致） |
| 许可 | 非商业（`LICENSE-MODEL.md`）；代码 MIT |

## 训练数据（不随仓库分发）

- 27 条语音片段（`logs/bailu/2-name2text.txt` 为 27 行；`logs/bailu/5-wav32k` 27 个文件）；原始游戏语音素材不随仓库公开。
- 预处理产物：`3-bert`、`4-cnhubert`、`5-wav32k` 与 `6-name2semantic.tsv`（均为 27 条）保留在原训练包中。

## 训练配置

- `logs/bailu/config.json`：v1、`epochs=8`、`batch_size=4`、`learning_rate=0.0001`、fp16、`seed=1234`、`save_every_epoch=4`、`if_save_latest=true`、`if_save_every_weights=true`；S2 预训练 `s2G488k.pth` / `s2D488k.pth`。
- 产出两个可用推理权重：`bailu_e4_s84.pth`（4epoch_84iteration，84,932,160 bytes）与 `bailu_e8_s168.pth`（8epoch_168iteration，84,932,160 bytes）；本仓库采用 e8_s168（原线上版本）。

## 校验与示例（2026-12-27）

- 权重校验：`config.model.version = v1`、`text_embedding` 行数 322、673 个张量全部 `torch.isfinite`、`info` 与 epoch/step 一致。
- 示例：`samples/sample_seed43.wav`（4.44 s，seed 43；文本“累了的话，就靠在我肩上休息一会儿吧。今天也辛苦了。”）；本地 Paraformer ASR 结果为“累了的话就靠在我肩上休息一会儿吧今天也辛苦了”，与文本逐字一致。
- 没有做 150 条固定文本评测，也没有人工试听；其他文本/seed 的表现未系统评估。

## 已知局限

- 未做人工听感评测；自然度、音色主观相似度、句尾气声等未验证。
- 素材只有 27 条，覆盖范围有限；跨文本/跨参考音频的泛化未测试。
- 与所有 GPT-SoVITS 模型一样，换 seed 会产生不同版本；部分样本可能在句首多出语气词或出现较长停顿。
- 非商业用途；角色、声音与参考音频的权利归原权利人（详见 `LICENSE-MODEL.md`）。
