# LLM · 大模型技术架构与工程原理专题库

面向大规模 LLM 工程实践的系统架构与核心原理图解集合。全站采用纯静态单文件 HTML + 内联 SVG 构建，支持桌面超宽屏、平板与移动端自适应阅读，可零依赖离线打开或通过 GitHub Pages 直接访问。

- **在线阅读入口**：https://feworker.github.io/LLM/
- **仓库地址**：https://github.com/feworker/LLM

## 专题目录

| 编号 | 专题名称 | 状态 | 入口路径 | 核心内容 |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **MaaS 平台及服务** | 已上线 | [`topics/maas-platform/index.html`](topics/maas-platform/index.html) | 四层分层架构、Roofline 硬件本质、PD 分离、PagedAttention / RadixAttention / 分层 KV、MoE 大 EP + TBO + EPLB、投机解码、KV 感知路由与 24h 潮汐混部、两阶段 Token 流控与 PTU 隔离、Multi-LoRA 与 EvalOps、6 段延迟拆解与流式风控、Agentic / 多模态演进 |
| 02 | **预训练与分布式并行** | 已上线 | [`topics/pretraining-distributed/index.html`](topics/pretraining-distributed/index.html) | 万卡四层训练全景、16Ψ 显存账本与 Scaling Law / MFU 拆解、ZeRO-1/2/3 与 FSDP、TP+SP 算子切分、PP 流水线气泡消除（GPipe / 1F1B / VPP / ZeroBubble / DualPipe）、CP 长序列并行（Ring Attention vs Ulysses / USP）、MoE EP 与 Aux-Loss-Free 负载均衡、三级计算通信重叠、FP8 细粒度 Scaling、FlashAttention 与选择性重计算、NVSwitch / Rail-IB 拓扑映射与 Ring/Tree/NVLS、万卡故障容错、异步三级快照与 Loss Spike 数值稳定闭环 |
| 03 | **后训练与强化学习（SFT / RLVR）** | 已上线 | [`topics/post-training-rlvr/index.html`](topics/post-training-rlvr/index.html) | 后训练四层全景架构、Base→SFT→RLHF→RLVR 长思考涌现链路、SFT Sequence Packing 与块对角/回复掩码、PPO / GRPO / DPO 对齐算法对比、RLVR 数学符号与 gVisor/Firecracker 高并发代码沙箱流水线、分离式 vs 共置混布 HybridEngine、Rollout 长尾 Straggler 治理与 Partial Rollout/投机加速、Actor 权重秒级热同步（CUDA IPC + NCCL Broadcast）、有界陈旧度异步 Off-Policy RL 与 Dual-Clip、PRM/ORM 与 Dr.GRPO/DAPO 优势纠偏、Reward Hacking/熵坍缩/KL 失控治理闭环、多阶段推理配方与合成数据飞轮 |
| 04 | **Agent 系统与工具编排** | 已上线 | [`topics/agent-orchestration/index.html`](topics/agent-orchestration/index.html) | Agent 四层全景架构、Workflow DAG / ReAct / Plan-and-Execute / 持久化图状态机演进、上下文工程与 KV-Cache 前缀命中优化（分层压缩与 Artifact 指针外置）、约束解码 / 语义路由懒加载 / MCP 标准化协议、多工具并行扇出与幂等重试、Container / gVisor / Firecracker MicroVM / WASM 安全沙箱隔离、Durable Execution 断点续跑与零算力挂起、Working / Episodic / Semantic / Procedural 四级记忆架构、Coordinator-Subagent / Swarm / A2A 多 Agent 协同与上下文隔离、间接 Prompt Injection 五层防御与 HITL 权限分级、OpenTelemetry Trajectory 追踪与死循环/预算熔断、离线评测与线上轨迹自演化飞轮 |
| 05 | **评测体系与安全治理** | 已上线 | [`topics/eval-safety-governance/index.html`](topics/eval-safety-governance/index.html) | 四层评测与安全全景架构、评测金字塔与多维指标、数据污染检测（N-gram / MinHash / Min-K% Prob）与动态活题基准、LLM-as-a-Judge 五大偏置消除与多模型 Jury 校准、EvalOps 多级回归门禁与 Bootstrap/McNemar 显著性拦截、线上影子流量与 Bradley-Terry Elo 双盲评测、三段式原子事实核查（Claim Decomposition / NLI / Citation）、OWASP LLM Top 10 攻击面防御、&lt;15ms 输入并行 + 流式滑窗输出安全护栏、自动化红队攻防与对齐飞轮、PII 可逆脱敏 / 多租户硬隔离 / Zero Data Retention、红绿词表统计水印（Z-Score）/ C2PA 与企业级 AI 治理签核 |
| 06 | **模型核心架构与长上下文演进** | 已上线 | [`topics/model-architecture-long-context/index.html`](topics/model-architecture-long-context/index.html) | 大模型核心架构演进全景、现代 Decoder-Only Block 张量流与算子拆解（Pre-RMSNorm / SwiGLU / QK-Norm）、注意力 KV-Cache 压缩（MHA / MQA / GQA / MLA 低秩潜向量与权重吸收）、细粒度 Sparse MoE 与 Aux-Loss-Free 动态偏置均衡、RoPE / PI / NTK-Aware / YaRN 长上下文外推、StreamingLLM 与 NSA 原生稀疏注意力、FlashAttention-2/3 与 Ring Attention 序列并行、Mamba / Mamba-2 SSD 结构化对偶、Hybrid Full Attention + Linear/SSM 交错底座、超深网络数值稳定性、原生多模态 Early-Fusion 统一底座，以及 MTP / Block Diffusion / MoD 推理友好架构 |
| 07 | **数据工程与语料治理** | 已上线 | [`topics/data-engineering-corpus/index.html`](topics/data-engineering-corpus/index.html) | 大模型全生命周期数据工程四层全景、Data Scaling Law 与推理最优 Over-Training 及破墙路径、PB → 15T 多级解析与启发式清洗漏斗、Exact Hash / MinHash LSH / SemDedup 三级分布式去重引擎、KenLM / FastText / LLM Edu 模型驱动质量打分与防偏置、DoReMi / RegMix 配比寻优与 WSD 课程退火、Byte-Level BPE 预分词正则与词表压缩权衡、仓库级代码依赖拓扑拼接与 PDF/LaTeX 公式标准化、SFT 多样性/复杂度筛选与 RLVR 黄金难度分桶、可验证合成数据飞轮与防 Model Collapse、PB 级 Stateful Streaming DataLoader 零等待预取，以及不可变数据血缘、版权撤回与评测集反污染隔离墙 |
| 08 | AI 算力基础设施与互联存储 | 规划中 | — | GPU / NPU 微架构与集群拓扑、NVLink / IB / RoCEv2 集合通信、高吞吐存储与故障自愈 |
| 09 | 模型压缩、量化与端侧推理 | 规划中 | — | PTQ / QAT、FP8 / INT4 / AWQ / KV 量化、知识蒸馏剪枝与端侧 NPU 异构部署 |

## 目录结构

```text
LLM/
├── index.html                        # 专题总览门户（自适应 Web 首页）
├── README.md                         # 项目说明与专题索引
└── topics/
    ├── maas-platform/
    │   └── index.html                # 专题 01：MaaS 平台及服务原理图解（12 张内联 SVG）
    ├── pretraining-distributed/
    │   └── index.html                # 专题 02：预训练与分布式并行原理图解（12 张内联 SVG）
    ├── post-training-rlvr/
    │   └── index.html                # 专题 03：后训练与强化学习（SFT / RLVR）原理图解（12 张内联 SVG）
    ├── agent-orchestration/
    │   └── index.html                # 专题 04：Agent 系统与工具编排原理图解（12 张内联 SVG）
    ├── eval-safety-governance/
    │   └── index.html                # 专题 05：评测体系与安全治理原理图解（12 张内联 SVG）
    ├── model-architecture-long-context/
    │   └── index.html                # 专题 06：模型核心架构与长上下文演进原理图解（12 张内联 SVG）
    └── data-engineering-corpus/
        └── index.html                # 专题 07：数据工程与语料治理原理图解（12 张内联 SVG）
```

## 本地阅读

直接用浏览器打开仓库根目录下的 `index.html` 或对应专题的 `topics/<topic-slug>/index.html` 即可，无需构建或联网依赖。
