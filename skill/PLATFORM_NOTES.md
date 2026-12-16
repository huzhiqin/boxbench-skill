# PLATFORM_NOTES — 推理引擎×芯片平台经验库

> **目的**：避免重复踩坑。同一引擎+芯片的盒子，测过的坑、规则、可用模型直接复用，不重新探索。
> **索引键**：`引擎名+芯片`（见下方目录）。**每次实测完成后必须回写本文件**（SKILL.md 第 6 步）。
> 本文件是事实记录（全部来自实测），与 SPEC.md（规范）、HARDWARE_MODEL_MATRIX.md（分档）互补。

## 目录

| 平台键 | 芯片 | 引擎 | 状态 |
|---|---|---|---|
| `houmo-HLIELLama-xh2` | MTT E300K / M1000 NPU | HLIELLama (llama.cpp 衍生) | ✅ 已验证（ZYSJ-E300K，2026-11-11） |
| `strix-halo` | AMD Ryzen AI Max+ 395 / Radeon 8060S (gfx1151) | llama.cpp Vulkan (RADV) | ✅ 已验证（KyserAI 盒子，2026-12-08） |
| `strix-halo-win` | AMD Ryzen AI Max+ 395 / Radeon 8060S | llama.cpp Vulkan (Windows AMD 驱动) | ✅ 已验证（联想 E300，2026-12-14） |
| `llama.cpp-cuda-nvidia` | NVIDIA RTX 5060 Ti ×2 (32G 合计) | llama.cpp CUDA (1.1.1-dev ef7927c) | ✅ 已验证（联想 AI Box，2026-12-16） |

---

## `houmo-HLIELLama-xh2` — 后摩 M1000/E300K + HLIELLama 引擎

**验证设备**：ZYSJ-E300K（m1000，8核AArch64 2.65GHz + M1000 NPU 50TOPS，32GB LPDDR5，推理内存~30GB）
**引擎版本**：v1.5.0（2026-08-24 构建）

### 🚫 已踩坑（直接避）

1. **NPU 只认 HiModel_xh2 转换格式**。普通 HuggingFace GGUF 用 `-dev 0` 加载必崩（GGML_ASSERT(buft) 失败）；纯 CPU 可跑但无意义。→ 选型时必须确认模型有 xh2 转换版。
2. **`-dev all` 参数不对**，必须 `-dev 0`。
3. **带 `-mm` 视觉编码器启动必挂**（v1.5.0 复测依旧）。多模态在该引擎暂不可用，报告标注"引擎限制未测"。
4. **SSH 命令含括号/引号会被通道吃掉**（scp 上传脚本后 md5 校验确认完整性；或用 base64 编码传输）。
5. **2chips 模型在 1chip 设备上不可用**（云端模型列表会标 chips 数，先核对）。
6. **llama-server blocks 值含换行**会导致 JSON 组装失败（v1.2 已在脚本内修复，注意旧数据）。
7. **NPU 利用率计数器不可用**（2026-11-11 实测）：mthreads-gmi -q 的 `Gpu:` 与 mthreads-smi 的 `gpu utilization` 在 LLM 推理全程（含 prefill/并发）恒 0.0%——驱动 5.2.2-M1000 未实现该计数器，不代表 NPU 未工作（引擎计时/输出正常）。本平台算力利用证据链 = C2/C4 吞吐 + 显存/温度占用。温度读数正常可用。
8. **后台采样器 + 裸 `wait` 死锁**（boxbench v1.5 首测踩坑）：util_start 的永循环后台子 shell 会让 C6/C7 并发段的裸 `wait` 永远等下去。修复：并发 curl 记录 `$!` 后 `wait $PIDS`；采样器启动必须 `> /dev/null 2>&1 &` 防止 stdout 污染结果文件。任何在测试期间加"后台监控进程"的改造都要检查所有裸 wait。
9. **thinking 开启 = 空回复 + 工具调用失效**（2026-11-09 E300 实测）：思考模型（如 Qwen3.6）开启 thinking 时，思考内容会挤占输出 token，导致 content 为空、function calling 无法触发。接入智能体框架或跑 C8 工具调用必须显式 `chat_template_kwargs: {"enable_thinking": false}`（boxbench.sh 已内置）。需要 thinking 输出时，必须相应放大 max_tokens 预算。
10. **空 content 先查 `reasoning_content` 字段**（2026-11-09 排查经验）：响应 content 为空时，先检查 message 里是否有 `reasoning_content`（reasoning 模型可能把输出放进该字段）及 `finish_reason`，再怀疑服务/模板问题。排查顺序：message keys → reasoning_content/content 特殊 token → finish_reason。
11. **阶段 E 自动安装需要 sudo**（2026-11-18 实测）：官方 `install.sh` 要更新包索引/装 build tools/配 NodeSource 源，全部走 sudo。dev 账号无免密 sudo 时在第 1 步即中止，`phase_e` 落 `openclaw_autoinstall_failed`，渲染器措辞写成"网络受限或依赖缺失"，**实际是权限问题**——排查先看 `boxbench_run_*.log` 里的 `sudo: a terminal is required`。测前若想跑通阶段 E：先配免密 sudo，或手工装好 OpenClaw 后用 `BOX_OPENCLAW=$(which openclaw)`；只想跑 C 阶段可 `BOX_AGENT_SKIP=1` 省 1~3 分钟。
12. **阶段 E 的 CLI 形式随版本漂移**（2026-11-18 实测）：boxbench.sh 早期用 `openclaw --non-interactive --message "..."` 发对话，但 OpenClaw 2026.5.x 起该顶层形式已不存在，报 `Error: Unknown command: openclaw hi`（把 message 误当子命令）。正确形式：`openclaw agent --session-id <key> --message "..."`（`agent` 子命令经网关跑一轮对话，stdout 为纯文本回复）。`oc_send` 已改为按 `--help` 是否含 `--non-interactive` 自动选新旧形式，且**每条用例独立 `--session-id`**——共用 session 会累积历史，后续请求越来越慢并污染判据。
13. **`oc_send` 副作用变量被命令替换子 shell 吞掉 → JSON 组装失败**（2026-11-18 连踩两轮）：`wall_s` 靠全局 `OC_WALL_S` 传回，但调用方 `R=$(oc_send ...)` 捕获 stdout 时整个函数在子 shell 里跑，`OC_WALL_S` 赋值丢失 → phase_e 里 `"wall_s":` 后为空 → 最终 `python3 json.loads` 报 `Expecting value: line N`。修复：`oc_send` 结尾把耗时 `printf` 落盘 `$TMPD/oc_wall`，调用方 `OC_WALL_S=$(cat "$TMPD/oc_wall")` 读回。**"函数副作用全局变量 + `$(...)` 捕获 stdout" 的组合必踩此坑**；且 `OC_WALL_S` 的 `printf` 必须在计时 T1 计算之后（先写=写空值）。
14. **非交互 SSH 下 `openclaw`/`node` 不在 PATH**（2026-11-18 实测）：用户态 Node 在 `~/.local/node/bin`、openclaw 在 `~/.local/bin`，非交互 SSH 默认 PATH 不含这两处 → `command -v openclaw` 为空，且 openclaw shebang 是 `#!/usr/bin/env node`，直接报 `env: "node": 没有那个文件或目录`。修复：`phase_agent` 开头把 `~/.local/node/bin`、`~/.local/bin`、`~/.npm-global/bin`、`/usr/local/bin` 依次补进 PATH 再探测；远程命令里显式 `export PATH=$HOME/.local/node/bin:$HOME/.local/bin:$PATH`。

### ✅ 已验证可用

- **引擎启动**：`LD_LIBRARY_PATH=<engine>/lib llama-server -m <model.gguf> -dev 0 -ngl 999 --host 0.0.0.0 --port 17701 --jinja --ctx-size 8192`
- **模型获取**：引擎自带 `model-cli`（bin/ 目录）：
  - `model-cli query "target=xh2"` 列云端模型（140+，含 Stable/Temporary 状态、chips 数、W4A8 量化）
  - `model-cli pull <ID>` 下载（自动 MD5 校验）
  - `model-cli list` / `ps` / `run` / `stop` 管理本地模型
- **1chip Stable 可跑大模型**（2026-11 快照）：Qwen3.6-35b-a3b（W4A8）、Qwen3.8-27b-mtp（W4A8）、GPT-OSS_20b、Gemma4_26b-a4b、Qwen3.5_9b
- **磁盘清理参考**：旧版模型/tar 包在 `~/houmoAI/houmo/` 下，当前版本模型在 `1_model/`，删除旧版不影响现役服务
- **OpenClaw 阶段 E 接入本地模型（2026-11-18 跑通，5/5）**：设备 OpenClaw 2026.5.7（用户态装于 `~/.local`，Node v22.14.0）。接法：① `openclaw config patch --file xx.json5` 写 `models.providers.houmo`（`baseUrl=http://127.0.0.1:17701/v1`、`api=openai-completions`、`apiKey` 任意占位、models[0] 用**短 id** + `compat.toolSchemaProfile="llamacpp"` + `supportsTools=true` + `reasoning:false` + `contextWindow/maxTokens`），`agents.defaults.model.primary=houmo/<短id>`；② `nohup openclaw gateway --allow-unconfigured > ~/oc_gateway.log 2>&1 &`（首次自动生成 gateway token 存 config，端口 18789 回环）；③ 阶段 E 用 `openclaw agent --session-id bb_<ts> --message "..."` 发用例。llama-server 真实 model id 是完整长文件名，provider 里用短 id 由 OpenClaw 映射即可，无需匹配。

### 📊 实测基线（可用作跨设备对比锚点）

| 模型 | 加载 | 解码（usage 口径） | TTFT | 并发4路 | 显存 | 温度峰值 |
|---|---|---|---|---|---|---|
| Qwen3.6-35B-A3B(W4A8) v1.5.0 | 130s | 23.6 tok/s | 0.40s | ✅ 无衰减 | 3.6G/31.4G | 32.9℃ |
| Qwen3.8-27b-mtp(W4A8) 20260911 | 136s | 4.8 tok/s | 1.12s | ✅ 无衰减 | 5.8G/31.4G | 34.5℃ |

> 2026-11-11 boxbench v1.5 复测（usage 口径覆盖旧估算值）。NPU 利用率计数器不可用（见已踩坑 #7）。
> 2026-11-17 再次复测（同一台 m1000，v1.9.1 脚本 collect 模式）：C2 解码 174tok/7.26s≈24 tok/s、TTFT 0.4s、显存 3.8G/31.4G、并发 2/4 全过、温度峰值 28.6℃——与基线一致，复现稳定。注意并发段 usage.completion_tokens 返回 0（引擎并发响应不回 usage），并发速度只能按 wall_s 判衰减。
> 2026-11-17 三次复测（同一台 m1000，192.168.81.82，v1.10.1 脚本 collect 模式，SPEC v1.4）：C2 解码 164tok/6.92s=23.7 tok/s、TTFT 0.40s、显存 3880MiB/31367MiB、并发 2 路 9.6s / 4 路 22.4s 全过、工具调用/多轮召回通过、温度峰值 29.9℃、设备档位 D4——与基线一致，复现稳定（当天第三次独立验证）。HTML 报告已产出并过脱敏/离线自检。
> 2026-11-18 复测（同一台 m1000，192.168.81.82，v1.10.3 脚本 collect 模式，SPEC v1.5）：设备冷启动后首次测试，服务健康探测 503→200 用时约 105s（开机负载 8.0，GNOME 桌面占用 CPU）。C2 解码 165tok/6.87s=**24.0 tok/s**、TTFT 0.36s、显存 4478MiB/31367MiB、并发 2 路 10.5s / 4 路 20.6s 全过、工具调用/多轮通过、温度峰值 35.3℃、档位 D4——与基线一致。注意：本机磁盘仅余 11G（95G 用 89%），多模型测试的前置预检会因此跳过部分模型；本机未装 OpenClaw，阶段 E 自动跳过。C5 补测（流式分段）：短上下文 52.0 char/s → 长上下文约6400字 43.1 char/s，衰减 17.2%（<20% 基线，通过）。
> 2026-11-18 正式测试（同一台 m1000，192.168.81.82，**v1.10.9 脚本 multi 模式**，SPEC v1.6）：按硬性规则 #12 用 multi 起服务计时 C1——**加载 111s**、C2 解码 179tok/7.37s=**24.3 tok/s**、TTFT 0.36s、C4 长上下文 1050tok/2.95s、并发 2 路 10.6s / 4 路 21.0s 全过、工具调用/多轮通过、显存 4538MiB/31367MiB、温度峰值 36.4℃、档位 D4，通过率 8/8——与基线一致。**新坑 #11：阶段 E 自动安装需 sudo**，dev 账号无免密 sudo，install.sh 在"更新包索引"即中止（脚本误报为"网络受限或依赖缺失"，实际是权限问题），phase_e 记为 openclaw_autoinstall_failed。
> 2026-11-18 **阶段 E 跑通**（同一台 m1000，192.168.81.82，脚本 v1.12.0 三修，SPEC v1.6，multi 取证轮）：设备 OpenClaw 2026.5.7 + 网关接本地 llama-server(17701)，**E1~E6 全过（5/5，独立分节不计 C 通过率）**——E2 端到端 79.6s（1+1=2）、E3 单工具 81.4s（无内置 calc，用 shell 算术得 3288）、E4 多步链 75.7s（590）、E5 输出预算 805 字符未截断、E6 纯文本回退 68.5s（北京）。端到端单轮 68~81s（35B 的 Agent 框架开销，正常）。同轮阶段 C：C1 加载 110s、C2 解码 170tok/7.04s≈24.1 tok/s、TTFT 0.36s、并发 2 路 10.2s / 4 路 19.7s 全过、工具/多轮过、显存 4810MiB/31367MiB、温度峰值 37.6℃、档位 D4。本轮修 3 坑（#12 CLI 形式 / #13 wall_s 子 shell / #14 PATH）；**前两轮阶段 E 其实全过但 JSON 组装失败无法归档**——教训：阶段 E "全过" 要用修复后 `json.loads` 能正常解析校验，不能只看各 ok 字段。

### ⚠️ 并发体验注意（2026-12-08 实测）

SLO 只约束 decode 速度，**未纳入并发下的首字延迟**。本机 Qwen3.6 实测（流式，同时发起）：

| 并发 | TTFT 中位 | TTFT 最大 | 折算单路 decode |
|---|---|---|---|
| 1 路 | 0.21s | 0.21s | 54.75 tok/s |
| 4 路 | 0.25s | 0.25s | 30.68 tok/s |
| 8 路 | **4.12s** | 5.11s | 14.48 tok/s |
| 16 路 | **9.12s** | 15.22s | 7.08 tok/s |

1→4 路 TTFT 几乎不变，**8 路起断崖恶化（20 倍）**——continuous batching 的 prefill 排队所致。
结论：decode 达标 ≠ 体验舒适；本机 8 路时 decode 14.48 仍可读，但用户要干等 4~5 秒首字。
同时发起是最坏情况（真实到达为泊松分布会好不少），但容量规划应按最坏情况留余量。

### 🎯 本平台选型结论（2026-11-11，利用率优先）

- **生产首选：Qwen3.6-35B-A3B(W4A8)**——解码 23.6 tok/s 是 27b-mtp 的 ~5 倍，显存仅占 3.6G/30G，4 路并发无衰减，设备跑它绰绰有余
- **27b-mtp 解码仅 4.8 tok/s**：MTP（multi-token prediction）在该引擎/芯片组合上未兑现速度优势，无场景需求不选
- **不要再向下测更小模型**（用户决策）：35B 都绰绰有余时，GPT-OSS_20b/Qwen3.5_9b 级别属于大材小用，浪费测试时间
- 有场景需求时按"特化方向"补测（如 Qwen-AgentWorld_35b-a3b 做 Agent 对比），而不是按"更小参数"补测

### ☁️ 云端可测模型全景（1chip Stable，2026-11-11 快照）

**LLM（文本生成）**：
| 模型 | ID | 参数 | 量化 | 上下文 | 备注 |
|---|---|---|---|---|---|
| Qwen3.6_35b-a3b | 6 | 35B | W4A8 | 256k | ✅ 已测，生产首选 |
| Qwen3.8_27b-mtp | 9 | 27B | W4A8 | 128k | ✅ 已测 |
| Qwen-AgentWorld_35b-a3b | 59 | 35B | W4A8 | 256k | Agent 特化，引擎要求 1.4.0（本机 1.5.0 兼容） |
| GPT-OSS_20b | 91 | 20B | W4A8 | 256k | 引擎 1.4.0 |
| Gemma4_26b-a4b | 79 | 26B | W4A8 | 256k | 视觉档(768×2520)，⚠️ 引擎 -mm 必挂坑可能影响 |
| Qwen3.5_9b | 98 | 9B | W4A8 | 256k | 视觉档(448×448) |
| Qwen3-Coder-30B | — | 30B | — | — | ❌ 云端无 xh2 版，本机不可测 |

**多模态/语音/嵌入式配套**：Z-Image-Turbo_6b（ID 12，文生图）、PaddleOCR-VL_0.9b（ID 11）、Qwen3-Embedding_8b（ID 64）、Qwen3-Reranker_8b（ID 67）、Qwen3-ASR_1.7b（ID 62）、Qwen3-TTS_1.7b（ID 4）、GLM-ASR_1.9b（ID 61）、Whisper-Turbo_0.8b（ID 66）等——RAG/语音/OCR 场景配套，按需选测。

**2chips+ 专属（1chip 设备不可跑）**：Qwen3.6_35b W8A8/W5A8（ID 56/57）、Qwen3-Next_80b-a3b（ID 7）、Qwen3.5_122b-a10b（ID 13）、GPT-OSS_120b（ID 117）、Gemma4_31b（ID 88）

---

<!-- BOXBENCH-COMMONS:BEGIN platform=houmo-HLIELLama-xh2 -->
> 🤖 公共经验池自动同步（机器生成，勿手改；与本机冲突时以本地实测为准）

### BoxBench Commons — houmo-HLIELLama-xh2

> Auto-generated from the public Commons. Trust tiers: verified (≥2 independent sources) / curated (operator-confirmed).
> Local measurements always win on conflict; Commons entries are advisory.

#### Capabilities (works)
- ran on houmo-HLIELLama-xh2 [curated ×1]

#### Baselines
- Qwen3.8-27b-mtp(W4A8): **2.16 tok/s** [curated ×1]
- Qwen3.6-35B-A3B(W4A8) w4a8: **23.59 tok/s** [curated ×3]
- unknown: **24.02 tok/s** [verified ×2]
<!-- BOXBENCH-COMMONS:END -->



---

## `strix-halo` — AMD Ryzen AI Max+ 395 (8060S iGPU) + llama.cpp Vulkan

**验证设备**：KyserAI 盒子（Ryzen AI Max+ 395 / 124GB 统一内存 / NVMe 947G；Buildroot 2025.11.3）
**引擎版本**：llama.cpp Vulkan b12359（KyserAI v10.26.4 容器内置）+ RADV (Mesa) 驱动
**验证日期**：2026-12-08（GPU offload 修正后全流程实测）

### 🚫 已踩坑（直接避）

1. **【最大坑】临时容器不挂 RADV 驱动 → llama.cpp 静默回落 CPU-only。**
   症状：速度只有真实值的一半，但**不报任何错**。判据：`--list-devices` 输出为空、`-lv 5` 日志出现 `layer 0..83 assigned to device CPU`。
   修复：容器除 `--device /dev/dri/*` 外，必须挂载驱动卷（与 KyserAI 主容器一致，从 `/run/kyseros-artifacts/mounts/*/0/usr/...` 取）：
   `libvulkan_radeon.so`、`libdrm.so.2`、`libdrm_amdgpu.so.1`、`/usr/share/vulkan/icd.d`。
   **注意**：`libdrm.so.2` 与 `libdrm_amdgpu.so.1` 必须**同时挂到 `/usr/lib` 和 `/usr/lib/x86_64-linux-gnu`**，只挂前者时 `vkEnumeratePhysicalDevices` 返回 -3（初始化失败）。
   验证通过标志：`--list-devices` 显示 `Vulkan0: Radeon 8060S Graphics (RADV STRIX_HALO)`。

2. **`-dev 0` 参数 Vulkan 版 llama-server 不接受**（要求设备名而非序号），传了秒死；叠加 `--rm` + 日志重定向会把现场抹掉。引擎包装脚本须过滤 `-dev/-ngl`。

3. **系统 Shmem 泄漏**：被杀容器会遗留 amdgpu GEM buffer，表现为 `Shmem` 46G 但无进程持有、`/dev/shm` 为空，驱动侧 `mem_info_vram_used` 却是 0。后果：87G 模型容器 OOM(137)，日志报 `radv/amdgpu: Failed to allocate a buffer: size 1030955008`。**只能重启回收**。

4. **重启会清空 `/home/kyseros`**（overlay 根分区）：脚本必须重新 scp；`/mnt/kyseros-data` 数据盘上的模型完好。

5. **跑 boxbench 前必须 `docker rm -f boxbench-llama`**：残留容器占用 17701 端口时，boxbench 探测即通 → 误判"服务就绪"、**C1 加载时间记为 0s**、后续请求全失败 + JSON 组装报错。

6. **Buildroot 的 `date` 不支持 `%N`**：`date +%s.%N` 输出字面量 `%N`，计时全崩。新版 boxbench.sh 分发到此类设备后必须重跑 `patch_bb.py`（把 25 处换成 `python3 -c 'import time;print(time.time())'`），再 `bash -n` 校验。

7. **【并发口径坑，v1.11.4 已修】并发档位的 `usage.completion_tokens` 采集失败 → 舒适并发虚高一档。**
   根因：`boxbench.sh` 里 `T=$(python3 -c '...open("'$TMPD'/par_${i}.json")...')` 把 `${i}` 留在了**单引号段内**，shell 不展开，
   所有路都去读不存在的字面量文件 `par_${i}.json` → `completion_tokens=0` → 判定逻辑静默退回 `200*n/wall`（`max_tokens` 上限）。
   而实测每路常提前 EOS 只生成 ~134 token，用 200 估算使 `per_tok_s` **虚高约 49%**：
   本机 Qwen3.6 的 16 路被误判 10.52 tok/s（真实 6.84 < SLO 8），舒适并发 16→**8**；gufo 8 路误判 9.69（真实 6.49），8→**4**。
   修复：路径改用 `sys.argv` 传入；采不到 usage 一律判 `no_usage` 并终止上探，**不再用 max_tokens 估算**。
   判据：JSON 里并发档位 `completion_tokens` 若为 0，该档 `per_tok_s` 不可信。
8. **mmproj 错配**：模型与视觉编码器 n_embd 不一致时启动即崩（2048 vs 2560）。查找顺序须**优先模型同目录**，再退到其他位置。

9. **【v1.11.6】并发首字延迟必须纳入 SLO**：只判 decode 会把"点下去干等几秒"的档位误判为舒适。
   本机 Qwen3.6 实测 8 路 decode 14.4 tok/s，但首字中位 2.22s / 最大 5.01s（1 路 0.16s、4 路 0.38s），
   断崖来自 continuous batching 的 prefill 排队。现行判定 = 折算单路 ≥16 tok/s **且** TTFT 中位 ≤2.0s（`BOXBENCH_SLO_TTFT` 可调）。

10. **【v1.11.6】并发阶梯两个新坑**：① 并发线程编号必须 **1-based**（`range(1, n+1)`），否则基准结果文件 `par_1_1.json` 读不到 → 阶梯被整段跳过；
    ② 用 **N 个 curl + 管道** 逐个 fork 会把进程启动延迟算进 TTFT（4 路中位 0.58s vs 单进程多线程 0.32s），已改为单进程多线程驱动。

11. **容器化引擎 pkill 打不到容器内进程**：残留容器占端口时 boxbench 健康探测"秒通"→ 误判加载 0s、后续请求全失败，
    且失败时 C2 会把 Python `None` 直接写进 JSON 导致组装崩溃（已改 `json.dumps` 输出 `null`）。
    用 v1.11.6 新增钩子 `BOX_STOP_CMD="docker rm -f boxbench-llama"` 让停服务时先清容器。

12. **Buildroot 无 `timeout` 命令**：`collect_engine_info` 的 `timeout 10 "$ENGINE" --version` 会把 "timeout: command not found" 写进 `engine_name`，
    渲染前须手工修正为 `llama.cpp (Vulkan b12359, RADV GPU offload, docker kyserai)`。

### ✅ 已验证可用

- GPU offload：`-ngl 99`，模型全量进 8060S 统一内存（124GB 共享）
- C11 视觉：`--mmproj mmproj-F16.gguf`（Qwen3.6 同目录）/ `mmproj-BF16.gguf`（gufo 在**上级目录**）
- 推测解码/其他参数（GPU 下实测，**均无增益，不要折腾**）：
  `--spec-type draft-mtp`（模型自带 `blk.40.nextn`，接受率 37~46%）**负收益** 54.6 vs 基线 60.1；
  `-fa on` +1%（噪声内）；`-ctk q8_0 -ctv q8_0` +1.6%；`--spec-type ngram-simple` 无变化；`--poll 0` 略降；
  `-t 8` 掉到 19.6（CPU 侧有计算）、`-t 24/32` 略降，默认 16 最优；ctx 4096 无变化；GPU 频率强制 high 无变化（auto 已跑满 2900/1000MHz）

### 📊 实测基线（ctx 8192，GPU offload，2026-12-08）

| 模型 | 体积 | 加载 C1 | 解码 C2 均值/峰值 | TTFT | C5 长上下文 decode | 舒适并发 | C11 视觉 |
|---|---|---|---|---|---|---|---|
| Qwen3.6-35B-A3B-MTP (UD-IQ4_XS) | 18.2G | 15~33s | **55.4~57.6 / 70.2~72.7 tok/s** | 0.15~0.18s | 88.6 tok/s | **4 路**（双维度 SLO） | ✅ 0.83~1.16s |
| gufo-Qwen3.8-Flash-Next (UD-Q4_K_XL) | 87G | 85~115s | 23.0~23.1 / 48.8 tok/s | 0.31~0.32s | 41.1 tok/s | 2 路（双维度 SLO） | ✅ 1.58~1.64s（mmproj 在上级目录，需手工补测） |

> **CPU-only 口径对照**（驱动未挂时的旧数据，全部作废）：Qwen3.6 均值 28.9 / 峰值 46.3、TTFT 0.34s、并发 4 路；gufo 均值 2.4、TTFT 4.46s、并发 1 路。
> 修正 GPU 后分别提升 **1.9×** 与 **9.6×**。此前基于 CPU-only 数据得出的"87G 不推荐"结论**已反转**。

### ⚠️ 并发体验（v1.11.6 双维度 SLO，2026-12-08 复测）

并发档位同时采 decode 与每路首字延迟（流式，首个 content delta）：

| 模型 | 并发 | 折算单路 decode | 首字中位 / 最大 | 判定 |
|---|---|---|---|---|
| Qwen3.6-35B-A3B | 2 路 | 38.3 tok/s | 0.46s / 0.53s | ✅ |
| Qwen3.6-35B-A3B | 4 路 | 28.8 tok/s | 0.38s / 0.38s | ✅ |
| Qwen3.6-35B-A3B | 8 路 | 14.4 tok/s | **2.22s / 5.01s** | ❌ 双维度均破线 |
| gufo-Qwen3.8 | 2 路 | 16.5 tok/s | 0.89s / 1.02s | ✅ |
| gufo-Qwen3.8 | 4 路 | 12.7 tok/s | 0.73s / 0.73s | ❌ decode 破线 |

结论：decode 达标 ≠ 体验舒适——8 路时用户点下去要干等 2~5 秒才见首字。舒适并发 Qwen3.6 **4 人**、gufo **2 人**。
同时发起是最坏情况（真实到达为泊松分布会好不少），但容量规划应按最坏情况留余量。

### 🎯 本平台选型结论（2026-12-08）

- 甜点区仍是 **17~22G 的 A3B 级 MoE**：Qwen3.6-35B-A3B 以 18.2G 拿到 55.4 tok/s + **4 路舒适并发**（SLO 16 tok/s；全成功上限 16 路）。
- gufo-Qwen3.8-Flash-Next（87G / 512 专家）GPU 下 23.0 tok/s 已可实用，但**体积 4.8× 只换来 0.42× 速度**，性价比低。
- 该平台 decode 是统一内存带宽 bound，调线程/ubatch/KV 量化均无效，唯一大杠杆是**确保 GPU 真的在用**。


---

## `strix-halo-win` — AMD Ryzen AI Max+ 395 (8060S iGPU) + llama.cpp Vulkan on Windows

**验证设备**：联想 E300（Ryzen AI Max+ 395 / 64GB 统一内存 / Win11 家庭版 build 26200 / AMD 驱动 32.0.22018.5）
**引擎版本**：llama.cpp Vulkan b13171（1.1.1-dev, commit 88405c1af），手动部署 D:\tools\llama，无容器
**验证日期**：2026-12-14

### 🚫 已踩坑（直接避）

1. **首次部署无 VC++ 运行库**：llama-cli 报 exit 0xC0000135（STATUS_DLL_NOT_FOUND），下载安装 vc_redist.x64 后恢复。新装 Windows 必装。
2. **设备无 Python**：boxbench_windows.py 无法运行。解决：本机下 python-3.12.7-embed-amd64.zip（华为镜像，python.org 直连超时）→ scp 到 D:\tools\py 解压即可，标准库够用。
3. **SSH 登录是 `27663@IP` + 密钥 ~/.ssh/e300_new_ed25519，但 IP 会 DHCP 变动**（本次 192.168.82.229→192.168.80.220）。找不到时用 /22 全段 nc 扫 22 端口定位。
4. **机器 CPU 侧（尤其 WMI 查询 / 128K prefill）负载高时 SSH banner 握手会超时、HTTP 8080 无响应，但 ping 正常**。不要误判死机，等 30~60s 再连；跑长测试（C13 128K）时 SSH 会话会被掐断，须从服务端日志取证。
5. **boxbench_windows.py 引擎误报**：识别成 "LM Studio ... llama.cpp CUDA12 backend"（因路径含 LM Studio 残留 + 无 nvidia-smi）。渲染前须手工修正 JSON engine 段为 llama.cpp Vulkan b13171 + 真实启动命令行（同 strix-halo 规则）。
6. **Set-ScheduledTask / Register-ScheduledTask 改任务报 0x80004005 / "未指定的错误"**：改用 `schtasks /Create /TN X /TR "cmd /c ..." /SC ONLOGON /RL HIGHEST /F` + `schtasks /Run` 可靠（中文系统输出 GBK 乱码不影响结果）。
7. **思考模型 Qwen3.6 默认输出全在 reasoning_content**：llama.cpp 上 `reasoning_effort:"none"` 与 `chat_template_kwargs:{enable_thinking:false}` 均有效（与 LM Studio 不同，后者只认前者）。boxbench_windows.py 默认 `--thinking none` 注入前者，实测有效。
8. **C13 128K 上下文性能悬崖**：ctx 131072 可加载，但 prefill 在 ~24K token 后从 630 tok/s 骤降到 39~58 tok/s（KV cache 超显存边界回退），80K token 耗时 962s（平均 84 tok/s）。**标称 256K 窗口不具实用性，实用窗口约 32K**（32K 档 634 tok/s、召回准确）。

### ✅ 已验证可用

- `-ngl 99` 全量 GPU offload（`--list-devices` 显示 `Vulkan0: AMD Radeon(TM) 8060S Graphics (98123 MiB)`）；显存专用 21.5GB @ ctx 8K
- 常驻方式：schtasks 计划任务（cmd /c 启动 llama-server），开机自启
- 思考控制：`reasoning_effort:"none"` 有效（content 返回正文，reasoning_content=null）
- 8K/32K/128K 上下文阶梯均可加载并接受长输入（32K 以下召回准确）

### 📊 实测基线（ctx 4096，Vulkan GPU offload，2026-12-14）

| 模型 | 体积 | 加载 C1 | 解码 C2 均值/峰值 | TTFT | C5 长上下文 decode | 舒适并发 | 显存 |
|---|---|---|---|---|---|---|---|
| Qwen3.6-35B-A3B-UD-Q4_K_M | 20.61G | 6.22s | **58.5 / 62.8 tok/s** | 0.07s | 63.8 tok/s（drop -8.7%） | **8 路** | 21.5 GB |

> 与 Linux/RADV 的 strix-halo 基线（IQ4_XS 55.4~57.6 tok/s，4 路舒适并发）接近：Windows AMD 驱动下吞吐持平，并发 SLO 口径不同（本机脚本 slo_tps=8，Linux 为 16，不可直接横比并发数）。
> C13：8K prefill 1183 tok/s、32K 634 tok/s、128K 84 tok/s（性能悬崖）；标称窗口 262144，实用 32768。

---

## `llama.cpp-cuda-nvidia` — NVIDIA 消费级双卡（RTX 5060 Ti ×2）+ llama.cpp CUDA

**验证设备**：联想 AI Box（Ubuntu 26.04 / Intel Ultra 7 270K Plus 24C / 62GB DDR5 / **RTX 5060 Ti 16G ×2 合计 32G** / 驱动 580.196.11 / CUDA 13.0），2026-12-16 首次验证
**引擎版本**：llama.cpp 1.1.1-dev（commit ef7927c，本地编译，CUDA 后端）

### 🚫 已踩坑（直接避）

1. **【最大坑】双卡 ≠ 双倍速度，只是"装得下"**。35B（17G）能整模型塞进 32G，`-ngl 99` 跑 **117.5 tok/s**；而 78G 的 3.8-Flash 只能塞 25/62 层，剩余层走 CPU 内存，`-ngl 25` 仅 **13.4 tok/s**——同机差距 8.8 倍。**判断能否跑快看的是"整个模型是否装得进显存"，不是参数量的绝对值**。78G 模型在 32G 显存上做任何调优都到不了 30 tok/s。
2. **`-ngl` 不能取中间值**。35B 实测 ngl 20→25.6 / 24→29.1 / 30→35.5，到 40 突然跳到 82.9，99（全量）117.5。断崖来自"超过阈值后 KV cache 与 MoE 专家权重才真正进显存"，中间档大量专家仍在 CPU。**能全量就全量（99），不要扫中间值当优化**。
3. **boxbench.sh 内置 `start_model_service` 硬编码 `-dev 0`**，会把 offload 限制到单张 16G 卡 → 35B 装不下直接失败。解法：写一个包装脚本接管 `-dev` 参数（见下方"已验证可用"第 2 条），`BOX_ENGINE` 指向包装脚本。
4. **boxbench.sh 的 A5/C10/classify 只认 `mthreads-gmi`（摩尔线程），NVIDIA 会误采或采空**（v1.11.6 实测）：
   - A5 加速卡回退到 `ls /dev/dri` → 只拿到 `card0 card1`，没有型号/显存/驱动
   - classify 只取**第一张卡**显存 → 双 16G 被误判成 D3（15G），正确应是 D4（31G）
   - C10 显存为空字符串 → 报告"显存数据未返回"
   
   已在 v1.11.6 本地补丁修掉（加 `nvidia-smi` 分支 + 多卡显存合计）。**上游脚本若未修，测 NVIDIA 前必须先打这三个补丁**，否则分档和显存数据全错。
5. **`pgrep -fc "openclaw"` 会匹配到 pgrep 自身**（其 cmdline 含 openclaw），且部分环境返回多行 `0\n0` → bash 报 `[: 0\n0: 需要整数`，阶段E 被误判"未运行"。改 `pgrep -f openclaw | grep -v "^$$" | wc -l`。
6. **OpenClaw 装完但 `command -v openclaw` 找不到**（非交互 SSH shell 的 PATH 不含 `~/.local/bin`，`~/.profile` 只在登录 shell 生效）→ 被误判"未安装"反复重装。补 PATH 时**`~/.local/node/bin` 必须排在前面**：openclaw 的 shebang 是 `#!/usr/bin/env node`，node 不在 PATH 时会报 `env: 'node': No such file or directory`（看着像文件损坏，其实是缺 node）。
7. **`--version` 输出被整段当成引擎名**。llama.cpp 输出 `version: 1.1.1-dev (build 1, commit ef7927c) built with GNU 15.2.0...`，直接塞进 `engine_name` 会让报告出现一整行编译信息。需正则解析成 `llama.cpp (v1.1.1-dev, commit ef7927c)`。
8. **C5 长上下文 decode 在短输出时会失真**。实测 30 token / 0.141s 窗口算出 213 tok/s（比 C2 的 107.7 高一倍），`drop_pct` 变成 -96.7%（负衰减）。根因：首 chunk 到末 chunk 的窗口太小，被 chunk 边界和 burst 输出主导。**C5 的 completion_tokens < 50 时不可信，长上下文解码参考 C2 均值**。
9. **H3（sd.cpp）与 LLM 显存互斥**：MiniMax-H3 占 29G、3.8-Flash 占 29.5G，32G 装不下两个，必须串行切换。
10. **仅 2.4GHz WiFi 时内网传输 15-47MB/s**（5GHz 同名 AP 信号 -76dBm 反而更差），拉 78G 模型约 1.5 小时。大模型搬运优先走有线或就近同网段（本次从 220 内网直拉 18G 用 8 分钟）。

### ✅ 已验证可用

1. **llama-server 官方二进制在 `/data/llama.cpp/bin/llama-server`**（1.1.1-dev, commit ef7927c），25 层 78G 模型 + 全量 17G 模型均已跑通。
2. **绕开 boxbench 的 `-dev 0` 单卡限制**（关键）：写包装脚本，把 `-dev` 的值替换成 `CUDA0,CUDA1`：
   ```bash
   # /usr/local/bin/llama-boxwrap
   REAL=/data/llama.cpp/bin/llama-server
   export LD_LIBRARY_PATH=/data/llama.cpp/bin:${LD_LIBRARY_PATH:-}
   ARGS=(); DEV_SET=0
   while [ $# -gt 0 ]; do
     case "$1" in
       -dev|--device) shift; case "${1:-}" in -*|"") ;; *) shift ;; esac
                      ARGS+=(-dev CUDA0,CUDA1); DEV_SET=1 ;;
       *) ARGS+=("$1"); shift ;;
     esac
   done
   [ $DEV_SET -eq 0 ] && ARGS+=(-dev CUDA0,CUDA1)
   exec "$REAL" "${ARGS[@]}"
   ```
   用法：`BOX_ENGINE=/usr/local/bin/llama-boxwrap BOX_ENGINE_LIB=/data/llama.cpp/bin bash boxbench.sh multi "模型|路径"`
3. **sd.cpp 视频生成需精确锁 commit**：`unslothai/stable-diffusion.cpp @ e027360` + `leejet/ggml @ d803c238`。master 版与 MiniMax-H3 不兼容会**静默出纯噪声视频且 exit 0**（提示词被丢弃走空提示路径）；编译要加 `-DSD_CUDA_CUTLASS_PATH=`（tarball 无子模块）。
4. **H3 视频上限 720p**（22帧/8步）：480×288 单卡 47s；720×416 单卡 VAE OOM、**双卡 102s**（靠 `retrying with spatial tiling` 兜底）；1280×736 三种配置全败（单卡 DiT 采样 OOM / 双卡 VAE decode 彻底失败 537s+）。`--split-mode layer` 与 `row` 几乎无差（102 vs 103s）。
5. **llama-server 的 HTTP 接口单流测试必须加 `-np 1`**：默认 `-np 4` 时 4 slot 摊薄算力，decode 从 13.4 掉到 8.3-9.1 tok/s（曾误判为模型性能差）。
6. **C8 工具调用必须加 `--jinja`**：不加则 chat template 不启用工具解析，模型把 tools 当普通文本，`finish_reason=length` 且 tool_calls 为空。
7. **关思考正确姿势**：`"chat_template_kwargs":{"enable_thinking":false}`（顶层 `enable_thinking:false` 无效）。开/关对 decode 速度无影响（13.15 vs 13.22），只影响生成 token 量。

### 📊 实测基线

**设备档位 D4（双卡显存合计 31G）**，SPEC v1.8 / boxbench v1.11.6，ctx 8192，`--jinja`，双卡 `-dev CUDA0,CUDA1`：

| 模型 | 体积 | 加载 C1 | 解码 C2 均值/峰值 | TTFT | prefill C4 | 舒适并发 | 显存 |
|---|---|---|---|---|---|---|---|
| Qwen3.6-35B-A3B-UD-IQ4_XS（`-ngl 99` 全量） | 17G | **5s** | **107.7 / 128.4 tok/s** | 0.09s | 1050 tok / 3.0% util | **8 路**（16 路双维度破线） | 9.5+8.6 GB |
| Qwen3.8-Flash-Next-IQ3_S（`-ngl 25` 部分卸载） | 78G | — | **13.4 tok/s**（bench tg32 13.39） | — | 127 tok/s(pp128) | 未测 | 29.5 GB |

> 并发阶梯（35B，SLO 双维度 = 单路≥16 tok/s 且首字中位≤2.0s）：2路 91.8 / 4路 66.4 / 8路 31.8（首字 1.06s）**达标上限** / 16路 15.7 + 首字 3.21s **双破线**。
> 35B 仅用 18.1G/32G 显存（56%），**有上探空间**：可试 Q4_K_M（20.6G）拿更高精度，或 Q6_K（28.5G）逼近容量上限。
> H3 视频（sd.cpp，22帧/8步）：480×288 = 47s，720×416 双卡 = 102s，1280×736 不可用。
> 3.8-Flash 的 13.4 tok/s 是 78G 模型在 32G 显存上的物理上限，换量化（TQ1/IQ2 压到 54G）才能拉近 AMD 395 的 31 tok/s。

### 阶段 E（OpenClaw）状态

本次**未能执行**：openclaw CLI 可安装（v2026.5.7）但 Gateway 未部署（`systemd user not installed`）、无模型端点配置，`openclaw agent` 需网关在线。脚本已修好 PATH 与进程检测，下次若设备做了 onboard 配置可直跑。

---

测完新平台后追加：

```
## `<引擎名>-<芯片>` — <厂商/产品线> + <引擎>

**验证设备**：<型号>（<关键配置>）
**引擎版本**：<版本>

### 🚫 已踩坑（直接避）
1. ...

### ✅ 已验证可用
- ...

### 📊 实测基线
| 模型 | 加载 | 解码 | TTFT | 并发4路 | 显存 |
|---|---|---|---|---|---|
```

规则：
- 只记**实测验证过**的事实，标注验证日期；推测内容不写入
- 同平台复测发现新坑/旧坑已修，直接更新该条目并刷新验证日期
- 模型快照过时（云端列表变化）时更新"可跑大模型"清单
