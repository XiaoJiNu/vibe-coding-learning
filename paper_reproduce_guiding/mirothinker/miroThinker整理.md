# 适用于任意 ML 论文的 Vibe Coding 标准流程模板

> **本模板用于** ：在 Cursor / Claude Code / Copilot / codex 等环境中，对任意一篇 **机器学习论文** 进行「vibe coding 式论文复现」——从读论文、拆需求，到代码实现、验证与迭代。
>
> **使用方式** ：每次复现新论文时，复制本文件，按提示填写 `[TODO]` 部分即可。

---

## 0. 项目信息与目标

* **项目 ID** ：`[TODO: 如 2026-02-14_paper-short-name_v1]`
* **论文标题** ：`[TODO]`
* **论文链接** ：`[TODO]`
* **论文领域/任务** ：`[TODO: 如 图像分类 / 文本生成 / 强化学习]`
* **目标框架** ：`[TODO: 如 PyTorch / TensorFlow / JAX / 纯 Numpy]`
* **实现语言** ：`[TODO: 如 Python 3.11]`
* **最终目标等级** ：

* [ ] 仅复现核心算法逻辑（不追求指标）
* [ ] 复现核心算法 + 基本实验结果（粗略接近论文）
* [ ] 尽量完整复现实验（接近论文指标）

---

## 1. 整体流程概览（SOP）

> **核心闭环** ：
>
> **Research（拆论文） → Plan（设架构） → Implement（实现 & Toy-first） → Validate（对照论文） → Iterate（多轮反思式修订）**

* **原则 1：Toy-first** ：
  先实现一个「结构正确、可跑通」的精简版，再扩展为论文级完整版本。
* **原则 2：Paper Fingerprint（论文指纹）** ：
  把论文转成一份「可 True/False 判断的原子检查清单」。
* **原则 3：Observability（可观测性）** ：
  关键步骤必须有日志 / 中间结果打印，方便对照论文与调试。

---

## 2. Stage 1：Research —— 生成 Paper Fingerprint

### 2.1 本阶段目标

不是「完全看懂论文理论」，而是将论文转化为：

* 一份 **算法实现说明书**
* 一份 **可验证的原子级检查清单（Paper Fingerprint）**

### 2.2 输出物

1. **算法总览**

   * 算法名称：`[TODO]`
   * 输入/输出：`[TODO: 形状、类型]`
   * 一句话总结：`[TODO]`
2. **算法步骤（伪代码级）**

   * `[TODO: 用 3–10 个步骤，描述整体推理/训练流程]`
3. **关键公式（代码友好版）**

   * `[TODO: 把关键 loss / 更新公式改写成 pseudo-code 或 numpy / torch 风格]`
4. **配置与实验设定**

   * 数据集：`[TODO: 名称、链接、预处理]`
   * 模型结构关键参数：`[TODO: 层数、隐藏维度、头数等]`
   * 训练超参：`[TODO: lr, batch size, epoch, optimizer, scheduler]`
   * 评估指标：`[TODO: 精度、F1、BLEU、回报等]`
5. **Paper Fingerprint（论文指纹）**

   > 形式：一系列  **可 True/False 判断的原子事实** ，每条有来源和分类。
   >

   **示例格式（请复制此格式）：**
   **Markdown**

   ```
   ### 2.2.5 Paper Fingerprint 列表

   #### 算法流程相关
   - [FP-001] 模型输入为形状 (batch_size, seq_len) 的整数 token ID (来源：第3页第2段)
   - [FP-002] 使用位置编码加到 token embedding 上，而不是拼接 (来源：第4页公式(2))

   #### 模型结构相关
   - [FP-010] 使用多头自注意力，头数为 8 (来源：第5页 Table 1)
   - [FP-011] 每个注意力头的维度为 d_model / 8 (来源：第5页第3段)

   #### 训练配置相关
   - [FP-020] 优化器为 Adam，初始学习率 1e-4 (来源：第6页第1段)
   - [FP-021] Batch size 为 32 (来源：附录 A.1)

   #### 数据与预处理相关
   - [FP-030] 训练数据进行小写转换 (来源：第3页数据预处理部分) [不确定]
   - [FP-031] 句子截断到最大长度 128 (来源：第3页第4段)

   #### 评估与指标相关
   - [FP-040] 使用 Top-1 Accuracy 作为主评估指标 (来源：第7页 Table 2)
   - [FP-041] 在验证集上选择最优模型 (来源：第6页 early stopping 描述)
   ```

### 2.3 实践提示

* 每篇论文至少写出 20–50 条 FP 条目
* 对论文中模糊/含糊之处，显式加 `[不确定]` 便于后续决策
* 记录大致页码或段落位置，方便回查原文

---

## 3. Stage 2：Plan —— 设计代码架构与 Toy 版本

### 3.1 本阶段目标

将 Fingerprint 和算法骨架变成工程可落地的项目结构：

* 目录结构
* 文件职责
* Toy / Full 两级实现方案
* 初步验证计划

### 3.2 推荐项目结构模板

**Plaintext**

```
[PROJECT_ROOT]/
  ├─ data/
  │    ├─ datasets.py        # 数据集封装 & DataLoader
  │    └─ preprocess.py      # 预处理 & 特征工程
  ├─ models/
  │    ├─ model.py           # 主模型入口（组合子模块）
  │    ├─ blocks.py          # 各种网络块（注意力/卷积等）
  │    └─ layers.py          # 通用层（Norm/MLP等）
  ├─ core/
  │    ├─ algorithm.py       # 论文核心算法流程（训练/推断逻辑）
  │    └─ losses.py          # 损失函数实现
  ├─ trainers/
  │    ├─ trainer.py         # 训练循环、日志、checkpoint
  │    └─ optimizer.py       # 优化器与学习率调度
  ├─ config/
  │    ├─ default.yaml       # 默认配置（Toy）
  │    └─ full.yaml          # 完整实验配置
  ├─ experiments/
  │    ├─ train_toy.py       # Toy 版入口脚本
  │    └─ train_full.py      # 完整版复现脚本
  ├─ tests/
  │    ├─ test_models.py     # 模型单元测试
  │    └─ test_algorithm.py  # 算法流程测试
  ├─ scripts/
  │    ├─ download_data.sh
  │    └─ run_toy.sh
  ├─ requirements.txt
  ├─ CLAUDE.md               # 给代码智能体的项目说明
  └─ README.md
```

*将上面树形结构复制到你的项目，按需要增删文件。*

### 3.3 Toy 版本设计说明

 **Toy 版本目标** ：用更小的数据 / 更简单的模型 / 更短训练，验证：

1. 输入输出维度是否正确
2. 前向/后向流程是否按论文描述执行
3. 关键 FP 条目行为正确

请在此明确 Toy 与 Full 的差异：

**Markdown**

```
#### Toy 版保留的 FP
- [ ] FP-001 `[TODO]`
- [ ] FP-002 `[TODO]`
- [ ] FP-010 `[TODO]`
- [ ] FP-020 `[TODO]`
（勾选必须在 toy 阶段就满足的关键 FP）

#### Toy 版可简化的地方
- 模型层数：`[TODO: 如 12 → 2]`
- 隐藏维度：`[TODO: 如 768 → 128]`
- 训练步数：`[TODO: 如 100k → 1k]`
- 数据规模：`[TODO: 如全量 → 1% 子集]`
```

### 3.4 验证计划草案

**Markdown**

```
#### Fingerprint → 验证方式映射
- FP-001：输入形状规范
  - 验证方式：在 `core/algorithm.py` 中打印 batch 形状，并在 `tests/test_algorithm.py` 中写断言。
- FP-010：多头注意力结构
  - 验证方式：在 `models/model.py` 的 `__init__` 中打印 head 数，单测中检查参数维度。
- FP-020：学习率与优化器配置
  - 验证方式：在 `trainers/trainer.py` 初始化时打印当前 lr 与 optimizer 类型。
- FP-040：评估指标定义
  - 验证方式：`utils/metrics.py` 中实现对应公式，并在单测中用玩具数据验证。
```

---

## 4. Stage 3：Implement —— 骨架 + Toy 实现 + 可观测性

### 4.1 代码骨架约定

在开始填业务逻辑前，先为每个关键文件写好「函数/类签名 + docstring + FP 注释」。

**示范模板：**

**Python**

```
# 文件：models/model.py

"""
主模型定义
关联 Fingerprint:
- FP-010: 多头注意力机制
- FP-011: d_model 与 head 数关系
"""
from typing import Tuple
import torch
import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self, d_model: int, num_heads: int):
        """
        Args:
            d_model: 模型隐藏维度 (FP-011)
            num_heads: 注意力头数 (FP-010)
        """
        super().__init__()
        # TODO: 填充具体结构

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """
        Args:
            x: 输入张量，形状 (batch, seq_len) (FP-001)
        Returns:
            输出张量
        """
        # TODO: 实现前向逻辑
        raise NotImplementedError
```

### 4.2 可观测性规范（强烈建议）

在实现 Toy 版本时，每个关键步骤至少打印：

* 步骤名
* 张量形状
* 若干统计量（mean/std/min/max 或指标值）
* 对应的 FP ID

**示例：**

**Python**

```
# core/algorithm.py
def train_step(batch):
    x, y = batch
    print(f"[TrainStep][FP-001] x.shape={x.shape}, y.shape={y.shape}")
  
    logits = model(x)
    print(f"[TrainStep] logits.shape={logits.shape}")
  
    loss = criterion(logits, y)
    print(f"[TrainStep][FP-020] loss={loss.item():.4f}")
    return loss
```

建议统一前缀格式，如：`[FP-XXX] [模块名] 关键信息=...`，便于后续 grep 与自动解析。

### 4.3 Toy 训练脚本模板

**Python**

```
# experiments/train_toy.py
"""
Toy 版训练脚本：
- 使用小数据 / 小模型 / 少量 step
- 验证关键流程是否正确执行
"""

def main():
    # 1. 加载配置
    # 2. 构建数据集与 DataLoader
    # 3. 构建模型、优化器、损失函数
    # 4. 运行少量 step 并打印日志
    pass

if __name__ == "__main__":
    main()
```

---

## 5. Stage 4：Validate —— 对照论文与 Fingerprint 检查

### 5.1 手工 + AI 结合的验证表格

在本节维护一份持续更新的表格：

#### Fingerprint 满足情况追踪

| **FP-ID** | **描述**       | **状态** | **说明 / 证据**               |
| --------------- | -------------------- | -------------- | ----------------------------------- |
| FP-001          | 输入为整数 token ID  | ✅             | 见 data/datasets.py 第 30 行        |
| FP-002          | 使用位置编码相加     | ✅             | 见 models/model.py forward 第 50 行 |
| FP-010          | 多头注意力，头数为 8 | ❓             | 目前 Toy 设为 2 头                  |
| FP-020          | Adam 优化器，lr=1e-4 | ✅             | 见 trainers/trainer.py 第 45 行     |
| FP-030          | 训练文本小写转换     | ❌             | 尚未实现                            |

 **状态含义** ：

* ✅ 明确满足
* ❓ Toy 版或部分满足，Full 版再补
* ❌ 未满足或与论文不一致

### 5.2 与论文结果对比的说明

在此记录：

1. 论文给出的主结果（直接抄 Table）
2. 自己当前的最优结果
3. 简要差异分析（从 Fingerprint 角度）

#### 论文结果（摘自 Table 1）

| **模型** | **数据集** | **指标** | **成绩** |
| -------------- | ---------------- | -------------- | -------------- |
| OurModel       | X                | Acc            | 92.3           |

#### 当前复现结果

| **模型** | **数据集** | **指标** | **成绩** |
| -------------- | ---------------- | -------------- | -------------- |
| OurModel       | X                | Acc            | 89.1           |

**差异分析：**

* 可能相关 Fingerprint：
  * FP-010：Toy 中使用 2 头注意力（论文 8 头）
  * FP-021：Batch size 从 32 改为 8
  * FP-030：未做小写转换

---

## 6. Stage 5：Iterate —— 多轮反思式修订

### 6.1 迭代策略与上限

建议采用「最多 4 轮反思式迭代」的策略：

1. 每一轮：运行实验（Toy 或 Full）
2. 更新 Fingerprint 状态表
3. 记录本轮问题与计划修复项
4. 只做小步、局部代码修改（如 ≤ 30 行）

**超过 3–4 轮效果通常边际收益变低，可考虑：**

* 接受当前偏差
* 或重新审视整体架构 / 实验设定

### 6.2 每一轮的迭代记录模板

**Markdown**

```
---
## 第 N 轮迭代记录

### 1. 本轮目标
- [TODO: 如「让 Toy 版全部 FP ✅」/「提升验证集 Acc 接近 90%」]

### 2. 现状问题（来自上一轮验证）
- [ ] FP-010 头数与论文不一致
- [ ] FP-030 未实现小写转换
- [ ] 训练不稳定，loss 震荡

### 3. 本轮修改计划（小步修改）
- 修改 1：`models/model.py`
  - 内容：将注意力头数从 2 改为 8（FP-010）
- 修改 2：`data/preprocess.py`
  - 内容：增加文本小写转换（FP-030）
- 修改 3：`trainers/trainer.py`
  - 内容：增加学习率 warmup（新 FP，如 FP-050）

### 4. 实验结果摘要
- 配置：`[TODO: 记录关键超参]`
- 指标：`[TODO: 如 Toy Acc: 0.86 → 0.90]`
- 关键日志片段：`[TODO: 贴几行核心日志]`

### 5. Fingerprint 状态更新
- [ ] FP-010：❓ → ✅
- [ ] FP-030：❌ → ✅
- [ ] FP-020：保持 ✅

### 6. 下轮建议
- [TODO: 写 1–3 条]
---
```

---

## 7. 环境与依赖可复现性规范

结合当前研究，AI 生成代码的「可运行」比例并不高，必须显式管理依赖与环境。

### 7.1 最低要求

在项目根目录维护：

**Plaintext**

```
requirements.txt      # 显式依赖（你手动写的）
environment.yaml/pyproject.toml (可选)

scripts/run_toy.sh    # 一键运行 Toy
scripts/run_full.sh   # 一键运行 Full
```

在 README 或本文件中写清：

**环境说明**

* Python 版本：3.11
* 必需依赖安装：
  **Bash**

  ```
  pip install -r requirements.txt
  ```
* Toy 版运行：
  **Bash**

  ```
  bash scripts/run_toy.sh
  ```

### 7.2 依赖分层记录（可选，但推荐）

在 `requirements.txt` 开头以注释形式维护三层依赖概念：

**Plaintext**

```
# --- Claimed dependencies（显式声明，用于安装） ---
torch==2.3.0
numpy==1.26.0

# --- Working dependencies（实际需要，运行中发现） ---
# 通过 pipdeptree 或运行日志补充
# 例如:
# torchvision==0.18.0

# --- Runtime notes（运行时观测） ---
# 首次完整跑通后，把 pip freeze 输出存档到 `dependency_snapshot.txt`
```

---

## 8. 给代码智能体的说明文件骨架（CLAUDE.md / AI_CONFIG.md）

建议每个项目都维护一份类似 `CLAUDE.md` 的配置文件，明确告知 AI 助手你的架构与规则。

**推荐最小骨架：**

**Markdown**

```
# 项目说明（给 AI 编码助手看的）

## 1. 项目概述
- 论文：`[论文标题]`
- 目标：复现论文中的 `[TODO: 哪些部分，如核心模型 / 训练策略 / ablation]`
- 当前进度：Toy 版 [已完成/进行中]，Full 版 [未开始/进行中]

## 2. 架构原则
- 目录结构如 README 所示，不要随意新增顶级目录
- 所有论文相关逻辑集中在：
  - `models/` （模型结构）
  - `core/algorithm.py` （整体训练/推断流程）
- 工程通用工具放在 `utils/`

## 3. Paper Fingerprint 摘要（Top N 条）
- FP-001: `[简短描述]`
- FP-010: `[简短描述]`
- FP-020: `[简短描述]`
- ...

## 4. 开发规范
- 使用 Python 3.11 + PyTorch 2.3
- 使用类型注解
- 关键函数必须打印张量形状与 FP-ID
- 测试：
  - `pytest tests/` 必须通过

## 5. 你（AI 助手）在本项目中的角色
- 优先任务：
  - 帮助补全函数实现，而不是重构整个项目
  - 在修改代码时，保留现有注释和 FP 标注
- 禁止事项：
  - 不要改动 `requirements.txt` 中未标记为 TODO 的行
  - 不要删除日志打印（尤其带 FP-ID 的）

## 6. 常用命令
```bash
# 安装依赖
pip install -r requirements.txt

# 运行 Toy 训练
bash scripts/run_toy.sh

# 运行测试
pytest tests/
```

---

## 9. 使用建议

* **每次复现新论文** ：

1. **复制本 Markdown 模板** 为 `<paper_name>_workflow.md`
2. 先完整写完  **Stage 1 & 2** （不要急着写代码）
3. 再进入 **Stage 3** 的代码实现
4. 每完成一轮迭代，就回来更新 Stage 4 & 5 中的表格与记录

* **这样做的长期收益** ：
* 你会逐渐积累一套「 **个人 ML 论文复现档案库** 」
* 每篇论文都有清晰的 Fingerprint 和决策过程，方便日后复用或写博客/报告

下面是结合你上传的 `ml-vibe-coding-standard-process.md` 和你之前那份「适用于任意 ML 论文的 Vibe Coding 标准流程模板」，重新整合后的**论文复现 vibe-coding 模板（增强版）**。
 特点：

- 保留你原先模板中「0–9 阶段骨架 + Fingerprint + Toy-first + 可观测性」的结构
- 融合文档里那套「Phase 流程 + 前置检查 + Prompt 库 + 质量检查清单」的优点
- 每个关键阶段都暗含了可以直接拿去喂 Claude / Cursor 的使用方式，但不刻意堆满 Prompt，保持模板本身干净

你可以直接复制整份作为 v2 版本，以后每篇论文都建一个 `<paper_name>_workflow.md`。

---

# 适用于任意 ML 论文的 Vibe Coding 论文复现模板（v2）

> **用途**：在 Cursor / Claude Code / Copilot / Codex 等环境中，对任意一篇 **机器学习论文** 做「vibe coding 式复现」：从读论文、拆需求，到工程实现、验证、迭代与复盘。
> **使用方式**：每次复现新论文时，复制本文件，按提示填写 `[TODO]` 部分。
> **建议**：复现过程中始终维护本文件，视作「项目单一真实来源（Single Source of Truth）」。

---

## 0. 项目信息与目标

### 0.1 基本信息

- **项目 ID**：`[TODO: 如 2026-02-14_paper-short-name_v1]`
- **论文标题**：`[TODO]`
- **论文链接**：`[TODO: 论文 PDF 链接]`
- **发表 venue**：`[TODO: 如 NeurIPS 2024 / ICLR 2025]`
- **论文领域/任务**：`[TODO: 如 图像分类 / 文本生成 / 强化学习 / 语义分割]`
- **目标框架**：`[TODO: 如 PyTorch 2.x / TensorFlow 2.x / JAX / 纯 Numpy]`
- **实现语言与版本**：`[TODO: 如 Python 3.11]`

### 0.2 复现复杂度等级

- **轻量版（Quick & Dirty）**
- FP 条目：约 10–20 条
- 只做 Toy 版，不追求论文级指标
- 单测与脚本可简化
- **标准版（推荐默认）**
- FP 条目：约 30–50 条
- Toy + Full 版本
- 基本单元测试 + 依赖管理 + 结果对比
- **完整版（Report / 开源级）**
- FP 条目：50 条以上
- 完整 Toy + Full + 关键消融
- 完整测试、环境快照、复现报告

### 0.3 复现目标等级

- 仅复现核心算法逻辑（不追求指标）
- 复现核心算法 + 基本实验结果（粗略接近论文）
- 尽量完整复现实验（指标接近论文主结果 ± 少量误差）

### 0.4 前置检查清单

在动手前先确认：

- 已下载论文 PDF 及补充材料（Supplementary）
- 已查看作者是否提供官方代码仓库（GitHub/GitLab）
- 论文所用数据集可获取，或有合理替代数据集
- 预计算力足够（GPU 型号 / 显存 / CPU / 存储）
- 已配置至少一个 AI 编程助手（Claude Code / Cursor / Copilot 等）

---

## 1. 整体流程概览（SOP）

> 闭环：
> **Research（拆论文） → Plan（设架构） → Implement（实现 & Toy-first）
> → Validate（对照论文与 Fingerprint） → Iterate（多轮反思式修订）**

- **原则 1：Toy-first**
  - 先做「结构正确、可跑通」的 **Toy 版本**，再拉满到论文规模。
- **原则 2：Paper Fingerprint**
  - 把论文转成一份「可 True/False 判断的原子检查清单」；后续所有实现与验证都围绕 FP 展开。
- **原则 3：Observability**
  - 关键步骤必须有日志 / 中间结果 / 统计量输出，便于对照论文和调试。
- **原则 4：文档驱动 & 知识沉淀**
  - 本文件 + `CLAUDE.md` + README + 复现报告，统一记录所有决策与差异。

---

## 2. Stage 1：Research —— 拆论文，生成 Paper Fingerprint

### 2.1 论文信息卡（快速索引）

markdownCopy

## 论文基本信息

- 标题：
- 作者：
- 发表会议/期刊：
- 年份：
- 官方代码链接（如有）：
- 论文 PDF 链接：

## 任务定义

- 问题类型：[分类 / 回归 / 生成 / RL / 其它]
- 输入：
- 输出：
- 主评估指标：

### 2.2 算法实现视角总结

1. **算法总览**

   - 算法名称：`[TODO]`
   - 输入张量及形状：`[TODO: 如 (B, C, H, W) / (B, L)` 等]`
   - 输出张量及形状：`[TODO]`
   - 一句话总结（偏工程角度）：`[TODO]`
2. **算法步骤（伪代码级）**

   `[TODO: 用 3–10 个步骤，描述核心推理/训练流程]`
3. **关键公式（代码友好版）**

   `[TODO: 将损失、更新规则等写成 pseudo-code 或 numpy/torch 风格]`
4. **配置与实验设定**

   - 数据集：`[名称、下载链接、论文中提到的预处理]`
   - 模型结构关键参数：`[层数、hidden dim、head 数、激活函数等]`
   - 训练超参：`[optimizer, lr, batch size, epoch, scheduler, weight decay 等]`
   - 评估指标：`[如 Top-1 Acc, F1, mAP, BLEU, return 等]`

### 2.3 Paper Fingerprint（论文指纹）

> 要求：
>
> - 每条 FP 都是 **单一、可判断的原子事实**
> - 能写成「是/否」问题
> - 有大致来源（页码/段落/表格/公式）

**示例结构（复制后填）**：

markdownCopy

### 2.3.1 Paper Fingerprint 列表

#### 算法流程相关

- [FP-001] 模型输入为形状 (batch_size, seq_len) 的整数 token ID来源：第3页第2段
- [FP-002] 使用位置编码与 token embedding 相加（不是拼接）
  来源：第4页公式(2)

#### 模型结构相关

- [FP-010] 使用多头自注意力，头数为 8来源：第5页 Table 1
- [FP-011] 每个注意力头的维度为 d_model / 8
  来源：第5页第3段

#### 训练配置相关

- [FP-020] 优化器为 Adam，初始 lr=1e-4来源：第6页第1段
- [FP-021] Batch size 为 32
  来源：附录 A.1

#### 数据与预处理相关

- [FP-030] 训练数据统一转为小写来源：第3页数据预处理部分  【不确定】
- [FP-031] 最大序列长度为 128，超出截断
  来源：第3页第4段

#### 评估与指标相关

- [FP-040] 主指标为 Top-1 Accuracy来源：第7页 Table 2
- [FP-041] 使用验证集选择最优模型（early stopping）
  来源：第6页 early stopping 描述

### 2.4 实践约束

- 轻量版：至少 10–20 条 FP
- 标准版：至少 30–50 条 FP
- 完整版：50 条以上 FP
- 不清楚的地方标记 `[不确定]`，以后要么查代码、要么用领域经验补全。

---

## 3. Stage 2：Plan —— 项目架构 + Toy 方案 + 验证设计

### 3.1 目标

- 把 Stage 1 的 Fingerprint & 算法骨架，映射成：
  - 明确的目录结构 & 文件职责
  - 一个「Toy / Full 两级实现方案」
  - 初步的 Fingerprint → 验证方式 映射表

### 3.2 推荐项目结构（可按需微调）

plaintextCopy

```
[PROJECT_ROOT]/  ├─ data/  │    ├─ datasets.py        # 数据集封装 & DataLoader  │    └─ preprocess.py      # 预处理 & 特征工程  ├─ models/  │    ├─ model.py           # 主模型入口（组合子模块）  │    ├─ blocks.py          # 网络块（注意力 / 卷积 / RNN 等）  │    └─ layers.py          # 通用层（Norm / MLP / Dropout 等）  ├─ core/  │    ├─ algorithm.py       # 论文核心算法流程（训练 / 推断）  │    └─ losses.py          # 损失函数与正则项  ├─ trainers/  │    ├─ trainer.py         # 训练循环、日志、checkpoint  │    └─ optimizer.py       # 优化器 & 学习率调度封装  ├─ config/  │    ├─ default.yaml       # 默认配置（Toy）  │    └─ full.yaml          # 完整实验配置（尽量贴近论文）  ├─ experiments/  │    ├─ train_toy.py       # Toy 版入口  │    └─ train_full.py      # Full 版入口  ├─ tests/  │    ├─ test_models.py     # 模型结构 & 前向单测  │    └─ test_algorithm.py  # 核心算法流程单测  ├─ scripts/  │    ├─ download_data.sh  │    └─ run_toy.sh  ├─ requirements.txt  ├─ CLAUDE.md               # 给代码智能体看的说明  └─ README.md
```

### 3.3 Toy 版本设计

markdownCopy

#### Toy 版必须保留的 Fingerprint（结构 / 流程核心）

- [ ] FP-001 `[TODO: 比如「输入格式 / 形状」]`
- [ ] FP-002 `[TODO: 比如「位置编码方式」]`
- [ ] FP-010 `[TODO: 比如「多头注意力」]`
- [ ] FP-020 `[TODO: 比如「优化器类型 / lr」]`
  （原则：Toy 必须能体现论文的核心思想与结构）

#### Toy 版可简化的地方

- 模型层数：`[TODO: 如 12 → 2]`
- 隐藏维度：`[TODO: 如 768 → 128]`
- 训练步数：`[TODO: 如 100k → 1k]`
- 数据规模：`[TODO: 全量 → 1% / subset]`
- 正则 / trick：`[TODO: 如先不加复杂正则与 data augmentation]`

### 3.4 Fingerprint → 验证方式映射（草案）

markdownCopy

#### Fingerprint → 验证方式映射（初版）

- FP-001：输入形状规范

  - 验证方式：
    - 在 `core/algorithm.py` 中打印 batch 形状；
    - 在 `tests/test_algorithm.py` 中用玩具 batch 写断言。
- FP-010：多头注意力结构

  - 验证方式：
    - 在 `models/model.py.__init__` 打印 head 数；
    - 用 `tests/test_models.py` 检查参数维度是否满足 d_model / num_heads。
- FP-020：学习率与优化器配置

  - 验证方式：
    - 在 `trainers/trainer.py` 初始化时打印当前 lr 与 optimizer 类型；
    - 检查是否与配置文件 `config/default.yaml` 一致。
- FP-040：评估指标定义

  - 验证方式：
    - 在 `utils/metrics.py` 中实现对应公式；
    - 在 `tests/test_metrics.py` 中构造简单数据手算对比。

---

## 4. Stage 3：Implement —— 骨架 + Toy 实现 + 可观测性

### 4.1 代码骨架约定

在写任何业务逻辑前，先为关键模块写「类/函数签名 + docstring + FP 注释」。

pythonCopy

# 文件：models/model.py

"""
主模型定义

关联 Fingerprint:

- FP-010: 多头注意力机制
- FP-011: d_model 与 head 数关系
  """
  from typing import Tuple
  import torch
  import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self, d_model: int, num_heads: int):
        """
        Args:
            d_model: 模型隐藏维度 (FP-011)
            num_heads: 注意力头数 (FP-010)
        """
        super().__init__()
        # TODO: 按论文结构搭建子模块

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """
        Args:
            x: 输入张量，形状 (batch, seq_len) (FP-001)
        Returns:
            输出张量
        """
        # TODO: 实现前向逻辑
        raise NotImplementedError

### 4.2 可观测性规范（强烈建议）

- 关键函数中至少打印：
  - 步骤名
  - 张量形状
  - 重要统计量：mean / std / min / max 或损失 / 指标
  - 对应 FP ID

pythonCopy

```
# core/algorithm.py def train_step(batch):    x, y = batch    print(f"[TrainStep][FP-001] x.shape={x.shape}, y.shape={y.shape}")        logits = model(x)    print(f"[TrainStep] logits.shape={logits.shape}")        loss = criterion(logits, y)    print(f"[TrainStep][FP-020] loss={loss.item():.4f}")    return loss
```

> 建议统一日志前缀：`[FP-XXX][模块名] 关键信息=...`，便于后续 grep 和自动分析。

### 4.3 Toy 训练脚本骨架

pythonCopy

# experiments/train_toy.py

"""
Toy 版训练脚本：

- 使用小数据 / 小模型 / 少量 step
- 验证关键流程和若干核心 FP 是否正确执行
  """

def main():
    # 1. 解析配置（config/default.yaml）
    # 2. 构建 Dataset & DataLoader
    # 3. 构建模型 / 优化器 / 损失函数
    # 4. 运行少量 step，打印日志 & 指标

if __name__ == "__main__":
    main()

---

## 5. Stage 4：Validate —— 对照论文与 Fingerprint 检查

### 5.1 Fingerprint 满足情况追踪表

markdownCopy

### 5.1 Fingerprint 满足情况追踪

| FP-ID  | 描述                 | 状态 | 说明 / 证据                       |
| ------ | -------------------- | ---- | --------------------------------- |
| FP-001 | 输入为整数 token ID  | ✅   | data/datasets.py 第 30 行         |
| FP-002 | 使用位置编码相加     | ✅   | models/model.py forward 第 50 行  |
| FP-010 | 多头注意力，头数为 8 | ❓   | Toy 版用 2 头，Full 版计划用 8 头 |
| FP-020 | Adam 优化器，lr=1e-4 | ✅   | trainers/trainer.py 第 45 行      |
| FP-030 | 训练文本小写转换     | ❌   | 预处理未实现该步骤                |

- ✅：明确满足
- ❓：Toy 部分满足 / 信息不足，Full 版再补
- ❌：未满足或与论文不一致

### 5.2 与论文结果对比

markdownCopy

#### 论文结果（摘自 Table 1）

| 模型     | 数据集 | 指标 | 成绩 |
| -------- | ------ | ---- | ---- |
| OurModel | X      | Acc  | 92.3 |

#### 当前复现结果（最新 Full 版）

| 模型     | 数据集 | 指标 | 成绩 |
| -------- | ------ | ---- | ---- |
| OurModel | X      | Acc  | 89.1 |

**差异分析（从 FP 角度猜可能原因）：**

- FP-010：当前使用 4 头注意力（论文 8 头）
- FP-021：Batch size 从 32 改为 8（显存限制）
- FP-030：未实现小写转换与部分数据增强
- 训练轮数略少（论文 200 epoch，本实现 100 epoch）

---

## 6. Stage 5：Iterate —— 多轮反思式修订

### 6.1 迭代策略

- 建议最多 **3–4 轮** 实验迭代：
  1. 跑实验（Toy / Full）
  2. 更新 Fingerprint 状态表 & 结果对比表
  3. 记录问题与修订计划
  4. 做「小步、局部」修改（单次修改 ≲ 30 行）
- 若 4 轮后仍差异较大，考虑：
  - 接受当前差异，并在复现报告中写清原因
  - 或重新审视整体架构 / 超参设定 / 数据处理

### 6.2 每轮迭代记录模板

markdownCopy

---

## 第 N 轮迭代记录

### 1. 本轮目标

- [TODO: 如「Toy 版所有结构类 FP ✅」/「验证集 Acc ≥ 90%」]

### 2. 上一轮暴露的问题

- [ ] FP-010：注意力头数与论文不一致
- [ ] FP-030：未实现小写转换
- [ ] 训练不稳定，loss 震荡较大

### 3. 本轮修改计划（尽量局部 & 小步）

- 修改 1：`models/model.py`
  - 将注意力 head 数从 2 调整为 8（FP-010）
- 修改 2：`data/preprocess.py`
  - 增加文本小写转换 & 基本清洗（FP-030）
- 修改 3：`trainers/trainer.py`
  - 增加 lr warmup 调度（新 FP，如 FP-050）

### 4. 实验结果摘要

- 配置重点：`[TODO: 记录关键超参（如 lr / batch / epoch）]`
- 指标变化：`[TODO: 如 Val Acc: 0.86 → 0.90]`
- 关键日志片段：`[TODO: 贴若干代表性日志]`

### 5. FP 状态更新

- [ ] FP-010：❓ → ✅
- [ ] FP-030：❌ → ✅
- [ ] FP-020：保持 ✅

### 6. 下轮建议

- [TODO: 写 1–3 条，如「尝试恢复原论文 batch size」「加长训练轮数」]

---

---

## 7. 环境与依赖可复现性规范

### 7.1 最低要求

项目根目录需包含：

plaintextCopy

```
requirements.txt           # 主要依赖（显式声明） environment.yaml / pyproject.toml  # 可选，更细粒度环境快照 scripts/run_toy.sh         # 一键 Toy 版 scripts/run_full.sh        # 一键 Full 版
```

### 7.2 环境说明（建议写在 README 或本文件中）

markdownCopy

`### 环境说明 - Python 版本：3.11 - 主要依赖安装：  ```bash  pip install -r requirements.txt`

- 运行 Toy 版：

  bashCopy

  `bash scripts/run_toy.sh`
- 运行 Full 版：

  bashCopy

  `bash scripts/run_full.sh`

Copy

### 7.3 依赖分层记录（推荐）

在 `requirements.txt` 顶部用注释维护三层依赖视角：

```plaintext
# --- Claimed dependencies（显式声明，用于安装） ---
torch==2.3.0
numpy==1.26.0

# --- Working dependencies（实际需要，在调试中发现） ---
# 例如:
# torchvision==0.18.0

# --- Runtime notes（运行时观测） ---
# 首次完整跑通后，执行：
#   pip freeze > dependency_snapshot.txt
```

---

## 8. 给 AI 编码助手的说明文件骨架（CLAUDE.md / AI_CONFIG.md）

建议每个复现项目都单独维护一份 `CLAUDE.md`，与本 workflow 搭配。

**最小骨架示例：**

markdownCopy

# 项目说明（给 AI 编码助手看的）

## 1. 项目概述

- 论文：`[论文标题]`
- 目标：复现 `[如：核心模型 / 训练策略 / 主实验 + 关键 ablation]`
- 当前进度：
  - Toy 版：[未开始 / 进行中 / 已完成]
  - Full 版：[未开始 / 进行中 / 已完成]

## 2. 架构原则

- 顶层目录结构按 README 所示，不要新建额外顶级目录
- 论文相关逻辑集中在：
  - `models/`：模型结构
  - `core/algorithm.py`：整体训练 / 推断流程
- 工程通用工具集中在 `utils/`，禁止混入论文特定逻辑

## 3. Paper Fingerprint 摘要（Top N 条）

- FP-001: `[简要描述，如「输入为整数 token ID」]`
- FP-010: `[如「多头注意力，头数为 8」]`
- FP-020: `[如「Adam 优化器，lr=1e-4」]`
- ...

## 4. 开发规范

- 使用 Python 3.11 + PyTorch 2.3
- 所有 public 函数必须带类型注解
- 关键函数中需打印张量形状与 FP-ID
- 测试：
  - `pytest tests/` 必须通过（至少基础用例）

## 5. 你（AI 助手）的角色

- 优先任务：
  - 补全已有函数内部实现
  - 在不破坏结构的前提下优化代码
- 禁止事项：
  - 不要改动 `requirements.txt` 中**未标记为 TODO** 的行
  - 不要删除任何带 FP-ID 的日志或注释
  - 不要随意重构项目目录结构

## 6. 常用命令

```bash
# 安装依赖
pip install -r requirements.txt

# 运行 Toy 训练
bash scripts/run_toy.sh

# 运行 Full 训练
bash scripts/run_full.sh

# 运行测试
pytest tests/
```

Copy

---

## 9. 使用与沉淀建议

- **每篇新论文**：

  1. 复制本模板为 `<paper_name>_workflow.md`
  2. 认真完成 Stage 1 & 2（不要急着写代码）
  3. 按 Stage 3–5 推进实现与迭代
  4. 每次大调整后及时更新 FP 状态表与迭代记录
- **当做长期资产**：

  - 随着论文增多，你会形成一套「个人论文复现档案库」
  - 可以直接用作：
    - 博客 / 技术报告的素材
    - 团队内部知识分享
    - 日后再次实现类似方法时的参考基准

这份 v2 模板已经把你上传的通用流程文档里的「Phase 流程、结构化记录、质量检查清单」和你原先的「Research → Plan → Implement → Validate → Iterate + Fingerprint + Toy-first + Observability」统一到了一个文件里。
后续如果你有具体论文，我也可以基于这个模板帮你把 Stage 1–2 先填一版示例，方便你直接上手实战。




---

# 适用于任意 ML 论文的 Vibe Coding 论文复现模板（v2-gemini优化排版）

> **用途** ：在 Cursor / Claude Code / Copilot / Codex 等环境中，对任意一篇 **机器学习论文** 做「vibe coding 式复现」：从读论文、拆需求，到工程实现、验证、迭代与复盘。
>
> **使用方式** ：每次复现新论文时，复制本文件，按提示填写 `[TODO]` 部分。
>
> **建议** ：复现过程中始终维护本文件，视作「项目单一真实来源（Single Source of Truth）」。

---

## 0. 项目信息与目标

### 0.1 基本信息

* **项目 ID** ：`[TODO: 如 2026-02-14_paper-short-name_v1]`
* **论文标题** ：`[TODO]`
* **论文链接** ：`[TODO: 论文 PDF 链接]`
* **发表 venue** ：`[TODO: 如 NeurIPS 2024 / ICLR 2025]`
* **论文领域/任务** ：`[TODO: 如 图像分类 / 文本生成 / 强化学习 / 语义分割]`
* **目标框架** ：`[TODO: 如 PyTorch 2.x / TensorFlow 2.x / JAX / 纯 Numpy]`
* **实现语言与版本** ：`[TODO: 如 Python 3.11]`

### 0.2 复现复杂度等级

* **轻量版（Quick & Dirty）**
  * FP 条目：约 10–20 条
  * 只做 Toy 版，不追求论文级指标
  * 单测与脚本可简化
* **标准版（推荐默认）**
  * FP 条目：约 30–50 条
  * Toy + Full 版本
  * 基本单元测试 + 依赖管理 + 结果对比
* **完整版（Report / 开源级）**
  * FP 条目：50 条以上
  * 完整 Toy + Full + 关键消融
  * 完整测试、环境快照、复现报告

### 0.3 复现目标等级

* 仅复现核心算法逻辑（不追求指标）
* 复现核心算法 + 基本实验结果（粗略接近论文）
* 尽量完整复现实验（指标接近论文主结果 ± 少量误差）

### 0.4 前置检查清单

在动手前先确认：

* 已下载论文 PDF 及补充材料（Supplementary）
* 已查看作者是否提供官方代码仓库（GitHub/GitLab）
* 论文所用数据集可获取，或有合理替代数据集
* 预计算力足够（GPU 型号 / 显存 / CPU / 存储）
* 已配置至少一个 AI 编程助手（Claude Code / Cursor / Copilot 等）

---

## 1. 整体流程概览（SOP）

> 闭环：
>
> **Research（拆论文） → Plan（设架构） → Implement（实现 & Toy-first）
> → Validate（对照论文与 Fingerprint） → Iterate（多轮反思式修订）**

* **原则 1：Toy-first**
  * 先做「结构正确、可跑通」的  **Toy 版本** ，再拉满到论文规模。
* **原则 2：Paper Fingerprint**
  * 把论文转成一份「可 True/False 判断的原子检查清单」；后续所有实现与验证都围绕 FP 展开。
* **原则 3：Observability**
  * 关键步骤必须有日志 / 中间结果 / 统计量输出，便于对照论文和调试。
* **原则 4：文档驱动 & 知识沉淀**
  * 本文件 + `CLAUDE.md` + README + 复现报告，统一记录所有决策与差异。

---

## 2. Stage 1：Research —— 拆论文，生成 Paper Fingerprint

### 2.1 论文信息卡（快速索引）

**Markdown**

```
## 论文基本信息

- 标题：
- 作者：
- 发表会议/期刊：
- 年份：
- 官方代码链接（如有）：
- 论文 PDF 链接：

## 任务定义

- 问题类型：[分类 / 回归 / 生成 / RL / 其它]
- 输入：
- 输出：
- 主评估指标：
```

### 2.2 算法实现视角总结

1. **算法总览**
   * 算法名称：`[TODO]`
   * 输入张量及形状：`[TODO: 如 (B, C, H, W) / (B, L)` 等]`
   * 输出张量及形状：`[TODO]`
   * 一句话总结（偏工程角度）：`[TODO]`
2. **算法步骤（伪代码级）**
   `[TODO: 用 3–10 个步骤，描述核心推理/训练流程]`
3. **关键公式（代码友好版）**
   `[TODO: 将损失、更新规则等写成 pseudo-code 或 numpy/torch 风格]`
4. **配置与实验设定**
   * 数据集：`[名称、下载链接、论文中提到的预处理]`
   * 模型结构关键参数：`[层数、hidden dim、head 数、激活函数等]`
   * 训练超参：`[optimizer, lr, batch size, epoch, scheduler, weight decay 等]`
   * 评估指标：`[如 Top-1 Acc, F1, mAP, BLEU, return 等]`

### 2.3 Paper Fingerprint（论文指纹）

> 要求：
>
> * 每条 FP 都是 **单一、可判断的原子事实**
> * 能写成「是/否」问题
> * 有大致来源（页码/段落/表格/公式）

 **示例结构（复制后填）** ：

#### 2.3.1 Paper Fingerprint 列表

**算法流程相关**

* [FP-001] 模型输入为形状 (batch_size, seq_len) 的整数 token ID
  * 来源：第3页第2段
* [FP-002] 使用位置编码与 token embedding 相加（不是拼接）
  * 来源：第4页公式(2)

**模型结构相关**

* [FP-010] 使用多头自注意力，头数为 8
  * 来源：第5页 Table 1
* [FP-011] 每个注意力头的维度为 d_model / 8
  * 来源：第5页第3段

**训练配置相关**

* [FP-020] 优化器为 Adam，初始 lr=1e-4
  * 来源：第6页第1段
* [FP-021] Batch size 为 32
  * 来源：附录 A.1

**数据与预处理相关**

* [FP-030] 训练数据统一转为小写
  * 来源：第3页数据预处理部分  【不确定】
* [FP-031] 最大序列长度为 128，超出截断
  * 来源：第3页第4段

**评估与指标相关**

* [FP-040] 主指标为 Top-1 Accuracy
  * 来源：第7页 Table 2
* [FP-041] 使用验证集选择最优模型（early stopping）
  * 来源：第6页 early stopping 描述

### 2.4 实践约束

* 轻量版：至少 10–20 条 FP
* 标准版：至少 30–50 条 FP
* 完整版：50 条以上 FP
* 不清楚的地方标记 `[不确定]`，以后要么查代码、要么用领域经验补全。

---

## 3. Stage 2：Plan —— 项目架构 + Toy 方案 + 验证设计

### 3.1 目标

* 把 Stage 1 的 Fingerprint & 算法骨架，映射成：
  * 明确的目录结构 & 文件职责
  * 一个「Toy / Full 两级实现方案」
  * 初步的 Fingerprint → 验证方式 映射表

### 3.2 推荐项目结构（可按需微调）

**Plaintext**

```
[PROJECT_ROOT]/
 ├─ data/
 │   ├─ datasets.py        # 数据集封装 & DataLoader
 │   └─ preprocess.py      # 预处理 & 特征工程
 ├─ models/
 │   ├─ model.py           # 主模型入口（组合子模块）
 │   ├─ blocks.py          # 网络块（注意力 / 卷积 / RNN 等）
 │   └─ layers.py          # 通用层（Norm / MLP / Dropout 等）
 ├─ core/
 │   ├─ algorithm.py       # 论文核心算法流程（训练 / 推断）
 │   └─ losses.py          # 损失函数与正则项
 ├─ trainers/
 │   ├─ trainer.py         # 训练循环、日志、checkpoint
 │   └─ optimizer.py       # 优化器 & 学习率调度封装
 ├─ config/
 │   ├─ default.yaml       # 默认配置（Toy）
 │   └─ full.yaml          # 完整实验配置（尽量贴近论文）
 ├─ experiments/
 │   ├─ train_toy.py       # Toy 版入口
 │   └─ train_full.py      # Full 版入口
 ├─ tests/
 │   ├─ test_models.py     # 模型结构 & 前向单测
 │   └─ test_algorithm.py  # 核心算法流程单测
 ├─ scripts/
 │   ├─ download_data.sh
 │   └─ run_toy.sh
 ├─ requirements.txt
 ├─ CLAUDE.md              # 给代码智能体看的说明
 └─ README.md
```

### 3.3 Toy 版本设计

#### Toy 版必须保留的 Fingerprint（结构 / 流程核心）

* [ ] FP-001 `[TODO: 比如「输入格式 / 形状」]`
* [ ] FP-002 `[TODO: 比如「位置编码方式」]`
* [ ] FP-010 `[TODO: 比如「多头注意力」]`
* [ ] FP-020 `[TODO: 比如「优化器类型 / lr」]`
  （原则：Toy 必须能体现论文的核心思想与结构）

#### Toy 版可简化的地方

* 模型层数：`[TODO: 如 12 → 2]`
* 隐藏维度：`[TODO: 如 768 → 128]`
* 训练步数：`[TODO: 如 100k → 1k]`
* 数据规模：`[TODO: 全量 → 1% / subset]`
* 正则 / trick：`[TODO: 如先不加复杂正则与 data augmentation]`

### 3.4 Fingerprint → 验证方式映射（草案）

#### Fingerprint → 验证方式映射（初版）

* **FP-001：输入形状规范**
  * 验证方式：
    * 在 `core/algorithm.py` 中打印 batch 形状；
    * 在 `tests/test_algorithm.py` 中用玩具 batch 写断言。
* **FP-010：多头注意力结构**
  * 验证方式：
    * 在 `models/model.py.__init__` 打印 head 数；
    * 用 `tests/test_models.py` 检查参数维度是否满足 d_model / num_heads。
* **FP-020：学习率与优化器配置**
  * 验证方式：
    * 在 `trainers/trainer.py` 初始化时打印当前 lr 与 optimizer 类型；
    * 检查是否与配置文件 `config/default.yaml` 一致。
* **FP-040：评估指标定义**
  * 验证方式：
    * 在 `utils/metrics.py` 中实现对应公式；
    * 在 `tests/test_metrics.py` 中构造简单数据手算对比。

---

## 4. Stage 3：Implement —— 骨架 + Toy 实现 + 可观测性

### 4.1 代码骨架约定

在写任何业务逻辑前，先为关键模块写「类/函数签名 + docstring + FP 注释」。

**Python**

```
# 文件：models/model.py

"""
主模型定义

关联 Fingerprint:

- FP-010: 多头注意力机制
- FP-011: d_model 与 head 数关系
  """
  from typing import Tuple
  import torch
  import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self, d_model: int, num_heads: int):
        """
        Args:
            d_model: 模型隐藏维度 (FP-011)
            num_heads: 注意力头数 (FP-010)
        """
        super().__init__()
        # TODO: 按论文结构搭建子模块

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """
        Args:
            x: 输入张量，形状 (batch, seq_len) (FP-001)
        Returns:
            输出张量
        """
        # TODO: 实现前向逻辑
        raise NotImplementedError
```

### 4.2 可观测性规范（强烈建议）

* 关键函数中至少打印：
  * 步骤名
  * 张量形状
  * 重要统计量：mean / std / min / max 或损失 / 指标
  * 对应 FP ID

**Python**

```
# core/algorithm.py 
def train_step(batch):
    x, y = batch
    print(f"[TrainStep][FP-001] x.shape={x.shape}, y.shape={y.shape}")
  
    logits = model(x)
    print(f"[TrainStep] logits.shape={logits.shape}")
  
    loss = criterion(logits, y)
    print(f"[TrainStep][FP-020] loss={loss.item():.4f}")
    return loss
```

> 建议统一日志前缀：`[FP-XXX][模块名] 关键信息=...`，便于后续 grep 和自动分析。

### 4.3 Toy 训练脚本骨架

**Python**

```
# experiments/train_toy.py

"""
Toy 版训练脚本：

- 使用小数据 / 小模型 / 少量 step
- 验证关键流程和若干核心 FP 是否正确执行
  """

def main():
    # 1. 解析配置（config/default.yaml）
    # 2. 构建 Dataset & DataLoader
    # 3. 构建模型 / 优化器 / 损失函数
    # 4. 运行少量 step，打印日志 & 指标

if __name__ == "__main__":
    main()
```

---

## 5. Stage 4：Validate —— 对照论文与 Fingerprint 检查

### 5.1 Fingerprint 满足情况追踪表

### 5.1 Fingerprint 满足情况追踪

| **FP-ID** | **描述**       | **状态** | **说明 / 证据**             |
| --------------- | -------------------- | -------------- | --------------------------------- |
| FP-001          | 输入为整数 token ID  | ✅             | data/datasets.py 第 30 行         |
| FP-002          | 使用位置编码相加     | ✅             | models/model.py forward 第 50 行  |
| FP-010          | 多头注意力，头数为 8 | ❓             | Toy 版用 2 头，Full 版计划用 8 头 |
| FP-020          | Adam 优化器，lr=1e-4 | ✅             | trainers/trainer.py 第 45 行      |
| FP-030          | 训练文本小写转换     | ❌             | 预处理未实现该步骤                |

* ✅：明确满足
* ❓：Toy 部分满足 / 信息不足，Full 版再补
* ❌：未满足或与论文不一致

### 5.2 与论文结果对比

#### 论文结果（摘自 Table 1）

| **模型** | **数据集** | **指标** | **成绩** |
| -------------- | ---------------- | -------------- | -------------- |
| OurModel       | X                | Acc            | 92.3           |

#### 当前复现结果（最新 Full 版）

| **模型** | **数据集** | **指标** | **成绩** |
| -------------- | ---------------- | -------------- | -------------- |
| OurModel       | X                | Acc            | 89.1           |

**差异分析（从 FP 角度猜可能原因）：**

* FP-010：当前使用 4 头注意力（论文 8 头）
* FP-021：Batch size 从 32 改为 8（显存限制）
* FP-030：未实现小写转换与部分数据增强
* 训练轮数略少（论文 200 epoch，本实现 100 epoch）

---

## 6. Stage 5：Iterate —— 多轮反思式修订

### 6.1 迭代策略

* 建议最多 **3–4 轮** 实验迭代：
  1. 跑实验（Toy / Full）
  2. 更新 Fingerprint 状态表 & 结果对比表
  3. 记录问题与修订计划
  4. 做「小步、局部」修改（单次修改 ≲ 30 行）
* 若 4 轮后仍差异较大，考虑：
  * 接受当前差异，并在复现报告中写清原因
  * 或重新审视整体架构 / 超参设定 / 数据处理

### 6.2 每轮迭代记录模板

---

## 第 N 轮迭代记录

### 1. 本轮目标

* [TODO: 如「Toy 版所有结构类 FP ✅」/「验证集 Acc ≥ 90%」]

### 2. 上一轮暴露的问题

* [ ] FP-010：注意力头数与论文不一致
* [ ] FP-030：未实现小写转换
* [ ] 训练不稳定，loss 震荡较大

### 3. 本轮修改计划（尽量局部 & 小步）

* 修改 1：`models/model.py`
  * 将注意力 head 数从 2 调整为 8（FP-010）
* 修改 2：`data/preprocess.py`
  * 增加文本小写转换 & 基本清洗（FP-030）
* 修改 3：`trainers/trainer.py`
  * 增加 lr warmup 调度（新 FP，如 FP-050）

### 4. 实验结果摘要

* 配置重点：`[TODO: 记录关键超参（如 lr / batch / epoch）]`
* 指标变化：`[TODO: 如 Val Acc: 0.86 → 0.90]`
* 关键日志片段：`[TODO: 贴若干代表性日志]`

### 5. FP 状态更新

* [ ] FP-010：❓ → ✅
* [ ] FP-030：❌ → ✅
* [ ] FP-020：保持 ✅

### 6. 下轮建议

* [TODO: 写 1–3 条，如「尝试恢复原论文 batch size」「加长训练轮数」]

---

---

## 7. 环境与依赖可复现性规范

### 7.1 最低要求

项目根目录需包含：

**Plaintext**

```
requirements.txt           # 主要依赖（显式声明）
environment.yaml / pyproject.toml  # 可选，更细粒度环境快照
scripts/run_toy.sh         # 一键 Toy 版
scripts/run_full.sh        # 一键 Full 版
```

### 7.2 环境说明（建议写在 README 或本文件中）

### 环境说明

* **Python 版本** ：3.11
* **主要依赖安装** ：
  **Bash**

```
  pip install -r requirements.txt
```

* **运行 Toy 版** ：
  **Bash**

```
  bash scripts/run_toy.sh
```

* **运行 Full 版** ：
  **Bash**

```
  bash scripts/run_full.sh
```

### 7.3 依赖分层记录（推荐）

在 `requirements.txt` 顶部用注释维护三层依赖视角：

**Plaintext**

```
# --- Claimed dependencies（显式声明，用于安装） ---
torch==2.3.0
numpy==1.26.0

# --- Working dependencies（实际需要，在调试中发现） ---
# 例如:
# torchvision==0.18.0

# --- Runtime notes（运行时观测） ---
# 首次完整跑通后，执行：
#   pip freeze > dependency_snapshot.txt
```

---

## 8. 给 AI 编码助手的说明文件骨架（CLAUDE.md / AI_CONFIG.md）

建议每个复现项目都单独维护一份 `CLAUDE.md`，与本 workflow 搭配。

**最小骨架示例：**

**Markdown**

```
# 项目说明（给 AI 编码助手看的）

## 1. 项目概述

- 论文：`[论文标题]`
- 目标：复现 `[如：核心模型 / 训练策略 / 主实验 + 关键 ablation]`
- 当前进度：
  - Toy 版：[未开始 / 进行中 / 已完成]
  - Full 版：[未开始 / 进行中 / 已完成]

## 2. 架构原则

- 顶层目录结构按 README 所示，不要新建额外顶级目录
- 论文相关逻辑集中在：
  - `models/`：模型结构
  - `core/algorithm.py`：整体训练 / 推断流程
- 工程通用工具集中在 `utils/`，禁止混入论文特定逻辑

## 3. Paper Fingerprint 摘要（Top N 条）

- FP-001: `[简要描述，如「输入为整数 token ID」]`
- FP-010: `[如「多头注意力，头数为 8」]`
- FP-020: `[如「Adam 优化器，lr=1e-4」]`
- ...

## 4. 开发规范

- 使用 Python 3.11 + PyTorch 2.3
- 所有 public 函数必须带类型注解
- 关键函数中需打印张量形状与 FP-ID
- 测试：
  - `pytest tests/` 必须通过（至少基础用例）

## 5. 你（AI 助手）的角色

- 优先任务：
  - 补全已有函数内部实现
  - 在不破坏结构的前提下优化代码
- 禁止事项：
  - 不要改动 `requirements.txt` 中**未标记为 TODO** 的行
  - 不要删除任何带 FP-ID 的日志或注释
  - 不要随意重构项目目录结构

## 6. 常用命令

```bash
# 安装依赖
pip install -r requirements.txt

# 运行 Toy 训练
bash scripts/run_toy.sh

# 运行 Full 训练
bash scripts/run_full.sh

# 运行测试
pytest tests/
```

---

## 9. 使用与沉淀建议

* **每篇新论文** ：

1. 复制本模板为 `<paper_name>_workflow.md`
2. 认真完成 Stage 1 & 2（不要急着写代码）
3. 按 Stage 3–5 推进实现与迭代
4. 每次大调整后及时更新 FP 状态表与迭代记录

* **当做长期资产** ：
* 随着论文增多，你会形成一套「个人论文复现档案库」
* 可以直接用作：
  * 博客 / 技术报告的素材
  * 团队内部知识分享
  * 日后再次实现类似方法时的参考基准
