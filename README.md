# bailu — 白露 GPT-SoVITS v1 音色模型（非商用）

> **⛔ 禁止商用**：本项目仅供个人学习、研究与非商业同人使用。禁止付费配音、直播打赏、广告、付费 TTS 服务/API、商品化及其他任何商业用途。
> 游戏及相关角色“白露”的著作权、商标权等归原权利人（米哈游 / miHoYo 等）所有；声音来自原配音演员。本项目与官方无关，未获官方授权或背书。详见 [LICENSE-MODEL.md](LICENSE-MODEL.md)。

这是一个“白露 bailu”音色实验的开源发行版：基于 **GPT-SoVITS v1**，只微调 S2（SoVITS）解码器，GPT 使用未微调的官方 v1 预训练 S1。仓库带推荐的 **epoch 8 / step 168** 权重（`weights/bailu_e8_s168.pth`，与原线上 9880 白露服务使用的是同一个权重）。原始训练素材（27 条）不随仓库分发。

## 仓库内容

```text
tts.py                     一键 TTS 命令行（短句/长文，自动分段、离线解码、不附加 300 ms 静音）
weights/
  bailu_e8_s168.pth        推荐的 v1 S2 权重（epoch 8 / step 168，约 81 MB）
reference/
  bailu_ref_v2.wav          参考音频（5.77 s，32 kHz 单声道 16 bit，峰值 −2.6 dBFS）
  prompt_text.txt           参考文本：“不过也就一方小小的天地，却感觉可以比平时更加自由的呼吸。”
samples/
  sample_seed43.wav         示例：“累了的话，就靠在我肩上休息一会儿吧。今天也辛苦了。”（seed 43）
MODEL_CARD.md             模型信息、训练参数与校验记录
LICENSE                   代码 MIT 许可
LICENSE-MODEL.md          模型权重/音频的非商业许可（禁止商用）
FRIEND_PROMPT.md          可直接发给朋友的介绍与提示词
```

## 快速开始（Windows）

### 1. 准备 GPT-SoVITS 整合包

本项目依赖 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（MIT）。下载它的 Windows 整合包（本项目使用 `GPT-SoVITS-v3lora-20250228` 训练包，Python 3.9 + torch 2.0.0+cu118），解压到例如 `D:\GPT-SoVITS`。确认以下目录/文件存在：

```text
D:\GPT-SoVITS\runtime\python.exe
D:\GPT-SoVITS\api.py
D:\GPT-SoVITS\GPT_SoVITS\configs\tts_infer.yaml
D:\GPT-SoVITS\GPT_SoVITS\pretrained_models\s1bert25hz-2kh-longer-epoch=68e-step=50232.ckpt
D:\GPT-SoVITS\GPT_SoVITS\pretrained_models\s2G488k.pth
D:\GPT-SoVITS\GPT_SoVITS\pretrained_models\s2D488k.pth
D:\GPT-SoVITS\GPT_SoVITS\pretrained_models\chinese-roberta-wwm-ext-large\
D:\GPT-SoVITS\GPT_SoVITS\pretrained_models\chinese-hubert-base\
```

（整合包里自带的 pretrained_models 通常已经齐全；如果你是精简包，请按 GPT-SoVITS 官方说明补齐。）

### 2. 获取本仓库

```bat
git clone https://github.com/YuzeChen-ppp/bailu-sovits.git
cd bailu-sovits
```

### 3. 生成一句试试

```bat
D:\GPT-SoVITS\runtime\python.exe -B -u tts.py --gptsovits D:\GPT-SoVITS --text "累了的话，就靠在我肩上休息一会儿吧。今天也辛苦了。" -o out.wav
```

默认使用 `weights/bailu_e8_s168.pth`、`reference/bailu_ref_v2.wav`、`reference/prompt_text.txt` 和 **seed 43**。首次运行会把模型加载到内存，约 10–20 秒；之后每条按文本长度再需几秒到几十秒。

### 4. 朗读长文

把文章保存为 UTF-8 的 `article.txt`（可以带换行分段），然后：

```bat
D:\GPT-SoVITS\runtime\python.exe -B -u tts.py --gptsovits D:\GPT-SoVITS --text-file article.txt -o article.wav
```

长文本会按段落/句子自动切块（默认每块最多 120 字）；**块与块之间的静音是脚本插入的**：段间 550 ms、段内 220 ms，最后一段后不补；块内停顿由模型生成。某块若触及模型单次生成长度上限，会自动按句子再切分。

### 5. 常用参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `--gptsovits` | 环境变量 `GPT_SOVITS_HOME` | GPT-SoVITS 整合包根目录 |
| `--text` / `--text-file` | — | 直接文本 / UTF-8 文本文件（二选一） |
| `-o` / `--out` | `output.wav` | 输出 wav（32 kHz 单声道 16 bit）；同时写同名 `.json` 元数据 |
| `--seed` | `43` | 采样随机种子；换 seed 可得到不同语速/停顿/细节的版本 |
| `--weight` | `weights/bailu_e8_s168.pth` | S2 权重 |
| `--ref` | `reference/bailu_ref_v2.wav` | 参考音频 |
| `--prompt-file` | `reference/prompt_text.txt` | 参考文本（须与参考音频内容一致） |
| `--max-chars` | `120` | 每块最大字数（长文分段） |
| `--speed` | `1.0` | 语速（>1 更快） |

也可以把 `GPT_SOVITS_HOME` 设为整合包目录，然后省略 `--gptsovits`。

## 环境要求

- Windows 10/11，NVIDIA GPU（建议 ≥ 4 GB 显存；实测 RTX 4060 Laptop 8 GB 正常）。
- 使用 GPT-SoVITS 整合包里的 `runtime\python.exe` 运行本脚本（`tts.py` 需要其 torch / transformers / librosa / soundfile 等依赖）。
- 不需要联网（`HF_HUB_OFFLINE=1` / `TRANSFORMERS_OFFLINE=1`），前提是整合包内有上述预训练模型。

## 输出与使用约定

- 输出为 32 kHz、单声道、PCM16 wav，离线直接解码，**不追加 300 ms 静音**。
- 生成音频是对游戏角色声音的模仿。请在发布/分享时标注 **“AI 生成 / 非官方”**，不要用于冒充官方、商业配音、诈骗或误导他人。
- 本模型只允许非商业使用；商业用途请勿使用（详见 `LICENSE-MODEL.md`）。

## 模型信息摘要

- 权重：`weights/bailu_e8_s168.pth`，84,932,160 bytes，SHA-256 `86b8ab6c04666018d48c3f669a260bffa93ff7be91a1461370dee5fe4540dfa2`；`info = 8epoch_168iteration`，v1，673 个张量全部 finite。
- GPT：`s1bert25hz-2kh-longer-epoch=68e-step=50232.ckpt`（v1，未微调）；S2 从 `s2G488k.pth` + `s2D488k.pth` 起训。
- 训练配置（`logs/bailu/config.json`）：v1、8 epoch、`batch_size=4`、`learning_rate=1e-4`、fp16、每 4 epoch 存权重；素材 27 条（`logs/bailu/2-name2text.txt` 27 行）。详见 [MODEL_CARD.md](MODEL_CARD.md)。
- 参考音频：`reference/bailu_ref_v2.wav`，5.77 s，32 kHz，单声道，16 bit PCM，峰值 −2.6 dBFS。
- 参考文本：`不过也就一方小小的天地，却感觉可以比平时更加自由的呼吸。`

## 已知问题与说明

- **seed 43 只是默认偏好**：部分句子在 seed 43 下会在句首多出一个语气词（“啊/哼/唉/哎”）或出现较长停顿（主要来自 GPT 采样层的随机性）；换 `--seed`（如 17、101、7）可得到不同版本。
- 未做人工听感评测；本仓库只对单条示例做过 ASR 逐字核对（与文本一致）。
- 训练素材为游戏角色语音，仅作非商业同人用途；如权利人提出异议，会立即删除相关内容。

## 许可

- 代码（`tts.py` 等）：MIT，见 [LICENSE](LICENSE)。
- 模型权重、参考音频、示例音频、模型卡：**非商业许可**，见 [LICENSE-MODEL.md](LICENSE-MODEL.md)。
- GPT-SoVITS 及其预训练模型：遵循上游仓库（MIT）及原作者的说明。

## 致谢

- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（MIT）及其预训练模型作者。
- 白露音色的训练与参考音频来自原白露实验；本仓库只做发行与整理，不主张原素材/角色的任何权利。
