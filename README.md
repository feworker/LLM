# LLM · 大模型技术架构与工程原理专题库

面向大规模 LLM 工程实践的系统架构与核心原理图解集合。全站采用纯静态单文件 HTML + 内联 SVG 构建，支持桌面超宽屏、平板与移动端自适应阅读，可零依赖离线打开或通过 GitHub Pages 直接访问。

- **在线阅读入口**：https://feworker.github.io/LLM/
- **仓库地址**：https://github.com/feworker/LLM

## 专题目录

| 编号 | 专题名称 | 状态 | 入口路径 | 核心内容 |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **MaaS 平台及服务** | 已上线 | [`topics/maas-platform/index.html`](topics/maas-platform/index.html) | 四层分层架构、Roofline 硬件本质、PD 分离、PagedAttention / RadixAttention / 分层 KV、MoE 大 EP + TBO + EPLB、投机解码、KV 感知路由与 24h 潮汐混部、两阶段 Token 流控与 PTU 隔离、Multi-LoRA 与 EvalOps、6 段延迟拆解与流式风控、Agentic / 多模态演进 |
| 02 | 预训练与分布式并行 | 规划中 | — | 3D 并行、通信重叠、FP8 训练、容错与 Checkpoint |
| 03 | 后训练与强化学习（SFT / RLVR） | 规划中 | — | 推理/训练混布、Rollout 加速、Reward 体系与对齐 |
| 04 | Agent 系统与工具编排 | 规划中 | — | 上下文工程、沙箱隔离、长程状态管理与记忆架构 |
| 05 | 评测体系与安全治理 | 规划中 | — | EvalOps、自动化回归门禁、内容安全与隐私合规 |

## 目录结构

```text
LLM/
├── index.html                        # 专题总览门户（自适应 Web 首页）
├── README.md                         # 项目说明与专题索引
└── topics/
    └── maas-platform/
        └── index.html                # 专题 01：MaaS 平台及服务原理图解（12 张内联 SVG）
```

## 本地阅读

直接用浏览器打开仓库根目录下的 `index.html` 或对应专题的 `topics/<topic-slug>/index.html` 即可，无需构建或联网依赖。
