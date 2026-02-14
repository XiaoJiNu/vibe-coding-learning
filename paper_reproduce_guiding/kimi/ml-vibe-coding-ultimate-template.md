# ML 论文 Vibe Coding 终极流程模板（Ultimate Edition）

> **版本**: v2.0 Ultimate  
> **融合来源**: 工程实践模板 + 学术研究方法论  
> **适用场景**: 任意机器学习/深度学习论文的系统性复现  
> **推荐工具**: Claude Code / OpenAI Codex / Cursor / GitHub Copilot

---

## 快速导航

| 章节 | 内容 | 预计耗时 |
|------|------|----------|
| [0. 项目初始化](#0-项目初始化) | 填写基本信息，设定目标 | 10 min |
| [1. Stage 1: Research](#1-stage-1-research--生成-paper-fingerprint) | 深度解析论文，生成Fingerprint | 2-4 h |
| [2. Stage 2: Plan](#2-stage-2-plan--架构设计与-toy-策略) | 设计架构，规划Toy版本 | 1-2 h |
| [3. Stage 3: Implement](#3-stage-3-implement--实现与可观测性) | 代码实现，日志追踪 | 4-8 h |
| [4. Stage 4: Validate](#4-stage-4-validate--验证与对照) | 对照论文，FP状态检查 | 2-4 h |
| [5. Stage 5: Iterate](#5-stage-5-iterate--多轮反思式修订) | 四轮迭代，持续改进 | 4-12 h |
| [6. 环境与依赖](#6-环境与依赖可复现性规范) | 环境配置，依赖管理 | 30 min |
| [7. AI协作配置](#7-代码智能体协作配置claudemd) | CLAUDE.md，Prompt库 | 20 min |
| [附录](#附录) | Prompt模板，检查清单，参考资源 | - |

---

## 核心理念

### 三大原则

1. **Paper Fingerprint（论文指纹）**
   > 将论文转化为「可 True/False 判断的原子检查清单」，每个实现决策都有可追溯的来源。

2. **Toy-first（先玩具，后完整）**
   > 先实现「结构正确、可跑通」的精简版验证核心逻辑，再扩展为论文级完整版本。

3. **Observability（可观测性）**
   > 关键步骤必须有标准化日志（`[FP-XXX] 信息=...`），便于对照论文与调试。

### 核心闭环

```
Research（拆论文） → Plan（设架构） → Implement（实现 & Toy-first） 
        ↑                                                    ↓
        └────────── Iterate（多轮反思式修订） ←── Validate（对照论文）
```

---

## 0. 项目初始化

### 0.1 项目信息

| 字段 | 填写内容 |
|------|----------|
| **项目 ID** | `[TODO: 如 2026-02-14_transformer-xla_v1]` |
| **论文标题** | `[TODO]` |
| **论文链接** | `[TODO: arXiv/ACL/OpenReview]` |
| **官方代码** | `[TODO: GitHub 链接，无则填"N/A"]` |
| **论文领域** | `[TODO: CV / NLP / RL / 多模态 / 其他]` |
| **具体任务** | `[TODO: 图像分类 / 文本生成 / 目标检测 / ...]` |
| **目标框架** | `[TODO: PyTorch 2.x / TensorFlow / JAX]` |
| **Python版本** | `[TODO: 3.10 / 3.11 / 3.12]` |

### 0.2 复现目标等级

> **重要**: 明确目标等级，决定投入深度和验收标准。

- [ ] **Level 1**: 仅复现核心算法逻辑（理解原理，不追求指标）
  - 验收: 代码能运行，输出形状正确
- [ ] **Level 2**: 复现核心算法 + 基本实验结果（粗略接近论文）
  - 验收: 关键指标达到论文的 80%+
- [x] **Level 3**: 尽量完整复现实验（接近论文指标）
  - 验收: 关键指标与论文误差 < 3%

### 0.3 前置检查清单

在开始之前，确认以下信息：

- [ ] 已获取论文 PDF 及补充材料（Supplementary）
- [ ] 检查官方代码仓库（如有，先浏览结构）
- [ ] 确认数据集可获取或可用替代数据
- [ ] 确认计算资源充足（GPU 显存 ≥ `[TODO]` GB）
- [ ] 已安装 AI 编程助手（Claude Code / Codex / Cursor）
- [ ] 已阅读论文至少一遍（了解大致内容）

---

## 1. Stage 1: Research —— 生成 Paper Fingerprint

### 1.1 本阶段目标

不是「完全看懂论文理论」，而是将论文转化为：
- 一份 **算法实现说明书**
- 一份 **可验证的原子级检查清单（Paper Fingerprint）**

### 1.2 三遍阅读法

| 遍数 | 目标 | 产出 | 时间 |
|------|------|------|------|
| **第1遍** | 理解核心贡献和问题 | 一句话总结论文 | 30 min |
| **第2遍** | 梳理方法论细节 | 模型架构图、公式清单 | 1-2 h |
| **第3遍** | 提取实验设置 | 超参数表格、数据集细节 | 1-2 h |

### 1.3 核心信息提取模板

```markdown
## 论文基本信息
- **标题**: [填写]
- **作者**: [填写]
- **发表**: [会议/期刊 + 年份]
- **官方代码**: [GitHub链接或N/A]
- **论文链接**: [arXiv/ACL/OpenReview]

## 任务定义
- **问题类型**: [分类/回归/生成/强化学习/其他]
- **输入**: [形状、类型、示例]
- **输出**: [形状、类型、示例]
- **评估指标**: [主指标 + 次要指标]

## 模型架构（关键！）
- **主干网络**: [Transformer/CNN/GNN等]
- **核心创新**: [论文的主要技术贡献]
- **关键组件**: 
  - [组件1]: [描述]
  - [组件2]: [描述]
- **参数量**: [如 125M / 1.5B]
- **计算复杂度**: [如 O(n²) 注意力]

## 训练配置（必须精确！）
- **优化器**: [Adam/AdamW/SGD + 参数]
- **学习率**: [初始值 + 调度策略]
- **Batch Size**: [全局/每卡]
- **训练轮数**: [epochs / steps]
- **正则化**: [Dropout/Weight Decay/Gradient Clip]
- **混合精度**: [FP16/BF16/否]
- **分布式**: [DDP/FSDP/数据并行]

## 数据集与预处理
- **训练集**: [名称 + 规模]
- **验证集**: [名称 + 规模]
- **测试集**: [名称 + 规模]
- **预处理**: 
  - [步骤1]: [描述]
  - [步骤2]: [描述]

## 论文报告结果（基准）
| 实验设置 | 指标 | 成绩 | 来源 |
|----------|------|------|------|
| [设置1] | [指标] | [值] | [Table X] |
| [设置2] | [指标] | [值] | [Table Y] |
```

### 1.4 Paper Fingerprint 生成（核心！）

> **定义**: 将论文中的关键事实转化为 `[FP-XXX]` 编码的原子化检查项，每条包含：
> - 唯一ID
> - 可True/False判断的描述
> - 论文来源（页码/段落/公式/表格）
> - 状态标记（✅/❓/❌）
> - 可选：`[不确定]` 标记

#### Fingerprint 分类体系

```markdown
### Paper Fingerprint 列表

#### 🔵 算法流程相关 (FP-A)
- [FP-A001] 模型输入为形状 (batch_size, seq_len) 的整数 token ID
  - 来源: 第3页第2段
  - 状态: [ ]
- [FP-A002] 使用位置编码加到 token embedding 上，而不是拼接
  - 来源: 第4页公式(2)
  - 状态: [ ]

#### 🟢 模型结构相关 (FP-M)
- [FP-M010] 使用多头自注意力，头数为 8
  - 来源: 第5页 Table 1
  - 状态: [ ]
- [FP-M011] 每个注意力头的维度为 d_model / 8
  - 来源: 第5页第3段
  - 状态: [ ]
- [FP-M012] 使用 Pre-LN 结构（LayerNorm 在残差连接之前）
  - 来源: 第6页第2段
  - 状态: [ ] [不确定]

#### 🟡 训练配置相关 (FP-T)
- [FP-T020] 优化器为 AdamW，初始学习率 1e-4
  - 来源: 第6页第1段
  - 状态: [ ]
- [FP-T021] Batch size 为 32（全局）
  - 来源: 附录 A.1
  - 状态: [ ]
- [FP-T022] 使用 CosineAnnealing 学习率调度，warmup 4000 steps
  - 来源: 第6页第3段
  - 状态: [ ]

#### 🟠 数据与预处理相关 (FP-D)
- [FP-D030] 训练数据进行小写转换
  - 来源: 第3页数据预处理部分
  - 状态: [ ] [不确定]
- [FP-D031] 句子截断到最大长度 128
  - 来源: 第3页第4段
  - 状态: [ ]

#### 🔴 评估与指标相关 (FP-E)
- [FP-E040] 使用 Top-1 Accuracy 作为主评估指标
  - 来源: 第7页 Table 2
  - 状态: [ ]
- [FP-E041] 在验证集上选择最优模型（early stopping patience=5）
  - 来源: 第6页 early stopping 描述
  - 状态: [ ]
```

#### Fingerprint 生成 Prompt（可直接使用）

```
角色: 你是一位资深机器学习研究员，擅长从论文中提取实现细节。

任务: 请仔细阅读以下论文内容，生成 Paper Fingerprint 列表。

论文内容:
[粘贴论文关键段落]

要求:
1. 提取所有可能影响复现结果的原子事实
2. 每条 Fingerprint 必须包含:
   - 唯一ID (如 FP-A001)
   - 可True/False判断的描述
   - 具体来源（页码/段落/公式/表格）
3. 对模糊/含糊之处，标记 [不确定]
4. 分类: 算法流程(FP-A)、模型结构(FP-M)、训练配置(FP-T)、数据预处理(FP-D)、评估指标(FP-E)

输出格式:
```markdown
### Paper Fingerprint

#### [分类名称] (FP-X)
- [FP-X001] [描述]
  - 来源: [页码/段落/公式]
  - 状态: [ ]
```
```

#### Fingerprint 数量建议

| 论文类型 | 最少FP数 | 典型FP数 |
|----------|----------|----------|
| 简单模型（如ResNet变体） | 15 | 25 |
| 中等复杂度（如BERT级Transformer） | 25 | 40 |
| 复杂系统（如GPT/Gemini级） | 40 | 60+ |

---

## 2. Stage 2: Plan —— 架构设计与 Toy 策略

### 2.1 本阶段目标

将 Fingerprint 和算法骨架变成工程可落地的：
- 目录结构
- 文件职责
- Toy / Full 两级实现方案
- 初步验证计划

### 2.2 推荐项目结构

```
[PROJECT_ROOT]/
├── 📁 config/                  # 配置文件
│    ├── default.yaml           # 默认配置
│    ├── toy.yaml               # Toy版本配置
│    └── full.yaml              # 完整实验配置
│
├── 📁 data/                    # 数据处理
│    ├── datasets.py            # Dataset封装
│    ├── preprocess.py          # 预处理逻辑
│    └── loaders.py             # DataLoader工厂
│
├── 📁 models/                  # 模型定义
│    ├── __init__.py
│    ├── model.py               # 主模型入口
│    ├── blocks.py              # 网络块（Attention/Conv等）
│    ├── layers.py              # 基础层（Norm/MLP等）
│    └── embeddings.py          # 嵌入层
│
├── 📁 core/                    # 核心算法逻辑
│    ├── algorithm.py           # 论文核心流程
│    ├── losses.py              # 损失函数
│    └── metrics.py             # 评估指标
│
├── 📁 trainers/                # 训练相关
│    ├── trainer.py             # 训练循环
│    ├── optimizer.py           # 优化器工厂
│    └── scheduler.py           # 学习率调度
│
├── 📁 utils/                   # 工具函数
│    ├── logging.py             # 日志工具
│    ├── checkpoint.py          # 检查点管理
│    └── reproducibility.py     # 可复现性设置
│
├── 📁 tests/                   # 单元测试
│    ├── test_models.py
│    ├── test_data.py
│    └── test_algorithm.py
│
├── 📁 experiments/             # 实验脚本
│    ├── train_toy.py           # Toy训练入口
│    ├── train_full.py          # 完整训练入口
│    └── evaluate.py            # 评估入口
│
├── 📁 scripts/                 # 便捷脚本
│    ├── download_data.sh
│    ├── run_toy.sh
│    └── run_full.sh
│
├── 📁 notebooks/               # 分析笔记本
│    └── analysis.ipynb
│
├── 📁 docs/                    # 文档
│    └── paper_notes.md         # 论文阅读笔记
│
├── CLAUDE.md                   # AI助手配置（关键！）
├── requirements.txt            # 依赖
├── README.md                   # 项目说明
└── REPRODUCIBILITY.md          # 复现报告
```

### 2.3 Toy 版本设计

> **Toy版本目标**: 用更小的数据/更简单的模型/更短训练，验证：
> 1. 输入输出维度是否正确
> 2. 前向/后向流程是否按论文描述执行
> 3. 关键 FP 条目行为正确

#### Toy vs Full 差异表

| 维度 | Toy版本 | Full版本 | 说明 |
|------|---------|----------|------|
| **模型层数** | `[TODO: 如 12 → 2]` | `[TODO: 如 12]` | 保持结构一致 |
| **隐藏维度** | `[TODO: 如 768 → 128]` | `[TODO: 如 768]` | 保持比例 |
| **注意力头数** | `[TODO: 如 12 → 2]` | `[TODO: 如 12]` | FP-M010 |
| **训练数据** | `[TODO: 如 1%子集]` | `[TODO: 如全量]` | 保持分布 |
| **训练步数** | `[TODO: 如 1k steps]` | `[TODO: 如 100k]` | 验证收敛 |
| **Batch Size** | `[TODO: 如 8]` | `[TODO: 如 32]` | FP-T021 |
| **学习率** | `[TODO: 同Full或调整]` | `[TODO: 如 1e-4]` | FP-T020 |

#### Toy 版保留的关键 FP

> 勾选必须在 Toy 阶段就满足的核心 FP

- [ ] `[FP-A001]` 输入形状规范
- [ ] `[FP-M010]` 注意力头数
- [ ] `[FP-T020]` 优化器配置
- [ ] `[FP-E040]` 评估指标定义
- [ ] `[TODO: 添加更多]`

### 2.4 验证计划草案

| FP-ID | 验证方式 | 测试位置 |
|-------|----------|----------|
| FP-A001 | 打印batch形状，断言检查 | `tests/test_data.py` |
| FP-M010 | 打印head数，检查参数维度 | `tests/test_models.py` |
| FP-T020 | 打印lr与optimizer类型 | `trainers/trainer.py` |
| FP-E040 | 用玩具数据验证指标计算 | `tests/test_metrics.py` |

### 2.5 架构设计 Prompt

```
角色: 你是一位资深ML工程师，专注于论文复现的架构设计。

任务: 基于以下Paper Fingerprint，设计项目架构。

关键FP:
[粘贴关键FP列表]

要求:
1. 设计模块化的代码结构
2. 识别潜在的技术难点
3. 制定Toy版本的简化策略
4. 提供每个核心模块的接口定义（函数签名+docstring）

输出格式:
- 目录结构
- 关键类/函数接口定义
- 技术难点分析
- 风险评估
```

---

## 3. Stage 3: Implement —— 实现与可观测性

### 3.1 代码骨架约定

在开始填业务逻辑前，先为每个关键文件写好「函数/类签名 + docstring + FP 注释」。

**示范模板:**

```python
# models/model.py
"""
主模型定义

关联 Fingerprint:
- FP-M010: 多头注意力机制
- FP-M011: d_model 与 head 数关系
- FP-M012: Pre-LN 结构
"""
from typing import Optional, Tuple
import torch
import torch.nn as nn


class MyModel(nn.Module):
    """
    [论文模型名称] 实现
    
    Args:
        d_model: 模型隐藏维度 (FP-M011)
        num_heads: 注意力头数 (FP-M010)
        num_layers: 层数
        dropout: Dropout概率 (FP-T023)
    """
    
    def __init__(
        self,
        d_model: int = 512,
        num_heads: int = 8,
        num_layers: int = 6,
        dropout: float = 0.1
    ):
        super().__init__()
        # TODO: 初始化各组件
        raise NotImplementedError("[FP-M010] 实现多头注意力")
    
    def forward(
        self,
        x: torch.Tensor,
        mask: Optional[torch.Tensor] = None
    ) -> torch.Tensor:
        """
        前向传播
        
        Args:
            x: 输入张量，形状 (batch, seq_len, d_model) (FP-A001)
            mask: 注意力mask，形状 (batch, seq_len)
            
        Returns:
            输出张量，形状 (batch, seq_len, vocab_size)
        """
        # TODO: 实现前向逻辑
        raise NotImplementedError("[FP-A001] 实现前向传播")
```

### 3.2 可观测性规范（强制！）

> **日志格式**: `[FP-XXX] [模块名] 关键信息=值 [统计量]`

**每个关键步骤必须打印:**
1. 步骤名
2. 张量形状
3. 若干统计量（mean/std/min/max）
4. 对应的 FP ID

**示例:**

```python
# core/algorithm.py
def train_step(model, batch, optimizer, criterion):
    x, y = batch
    print(f"[FP-A001] [TrainStep] x.shape={x.shape}, y.shape={y.shape}")
    
    logits = model(x)
    print(f"[FP-A002] [TrainStep] logits.shape={logits.shape}, "
          f"mean={logits.mean():.4f}, std={logits.std():.4f}")
    
    loss = criterion(logits, y)
    print(f"[FP-T020] [TrainStep] loss={loss.item():.4f}")
    
    loss.backward()
    grad_norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    print(f"[FP-T024] [TrainStep] grad_norm={grad_norm:.4f}")
    
    optimizer.step()
    print(f"[FP-T020] [TrainStep] lr={optimizer.param_groups[0]['lr']:.6f}")
    
    return loss.item()
```

**日志前缀规范:**

| 前缀 | 含义 | 示例 |
|------|------|------|
| `[FP-XXX]` | Fingerprint关联 | `[FP-M010]` |
| `[模块名]` | 代码位置 | `[TrainStep]`, `[Model]` |
| `shape=` | 张量形状 | `shape=(32, 128, 512)` |
| `mean=/std=` | 统计量 | `mean=0.5, std=1.2` |
| `val=` | 标量值 | `loss=2.34` |

### 3.3 单元测试模板

```python
# tests/test_models.py
import torch
import pytest
from models.model import MyModel


def test_model_forward_shape():
    """测试模型前向输出形状 [FP-A001]"""
    batch_size, seq_len, d_model = 2, 10, 512
    vocab_size = 1000
    
    model = MyModel(d_model=d_model, num_heads=8, vocab_size=vocab_size)
    x = torch.randint(0, vocab_size, (batch_size, seq_len))
    
    output = model(x)
    
    assert output.shape == (batch_size, seq_len, vocab_size), \
        f"Expected shape {(batch_size, seq_len, vocab_size)}, got {output.shape}"


def test_attention_heads():
    """测试注意力头数 [FP-M010]"""
    d_model, num_heads = 512, 8
    model = MyModel(d_model=d_model, num_heads=num_heads)
    
    # 检查注意力模块的头数
    assert model.attention.num_heads == num_heads


def test_gradient_flow():
    """测试梯度回传"""
    model = MyModel(d_model=128, num_heads=2, vocab_size=100)
    x = torch.randint(0, 100, (2, 10))
    
    output = model(x)
    loss = output.mean()
    loss.backward()
    
    # 检查是否有梯度
    has_grad = any(p.grad is not None for p in model.parameters())
    assert has_grad, "No gradients found!"


def test_model_save_load(tmp_path):
    """测试模型保存与加载"""
    model = MyModel(d_model=128, num_heads=2)
    
    save_path = tmp_path / "model.pt"
    torch.save(model.state_dict(), save_path)
    
    model_loaded = MyModel(d_model=128, num_heads=2)
    model_loaded.load_state_dict(torch.load(save_path))
    
    # 检查参数是否一致
    for p1, p2 in zip(model.parameters(), model_loaded.parameters()):
        assert torch.allclose(p1, p2)
```

### 3.4 代码生成 Prompt 库

#### Prompt A: 实现模型层

```
上下文:
[粘贴 CLAUDE.md 内容]

任务: 实现 [Layer Name] 层

关联 Fingerprint:
- [FP-M010] 多头注意力，头数=8
- [FP-M011] 每个头维度 = d_model / 8
- [FP-M012] 使用 Pre-LN 结构

数学公式:
[粘贴论文公式]

输入: (batch_size, seq_len, d_model)
输出: (batch_size, seq_len, d_model)

要求:
1. 包含类型注解
2. 包含详细 docstring（Google Style）
3. 包含输入验证（assert）
4. 打印关键张量形状（遵循可观测性规范）
5. 提供单元测试

输出: 完整的 Python 代码 + 测试用例
```

#### Prompt B: 实现数据加载器

```
任务: 实现数据加载器

关联 Fingerprint:
- [FP-D030] 训练数据小写转换
- [FP-D031] 句子截断到最大长度 128

数据集: [名称]
格式: [描述]

预处理流程:
1. [步骤1]
2. [步骤2]

要求:
- 支持多线程 (num_workers)
- 支持数据增强（如适用）
- 返回格式: {"input_ids": ..., "labels": ..., "attention_mask": ...}
- 打印 batch 形状（遵循可观测性规范）
```

#### Prompt C: 实现训练循环

```
任务: 实现训练循环

关联 Fingerprint:
- [FP-T020] 优化器 AdamW，lr=1e-4
- [FP-T022] CosineAnnealing + warmup 4000 steps
- [FP-T023] Dropout=0.1
- [FP-T024] Gradient Clipping max_norm=1.0

配置:
- 混合精度: FP16/BF16
- 分布式: DDP（如适用）
- 日志: TensorBoard + 控制台

要求:
- 包含 checkpoint 保存逻辑
- 包含 early stopping
- 打印每步关键指标（遵循可观测性规范）
- 支持 resume from checkpoint
```

---

## 4. Stage 4: Validate —— 验证与对照

### 4.1 验证金字塔

```
            ┌─────────────────┐
            │   数值验证      │  ← 与论文结果对比（误差<3%）
            │  (Numerical)   │     最终验收标准
            └────────┬────────┘
                     │
            ┌────────▼────────┐
            │   集成测试      │  ← 端到端流程验证
            │ (Integration)  │     损失曲线趋势
            └────────┬────────┘
                     │
            ┌────────▼────────┐
            │   单元测试      │  ← 底层模块正确性
            │   (Unit Test)  │     形状/维度/梯度
            └─────────────────┘
```

### 4.2 可复现性配置

```python
# utils/reproducibility.py
import torch
import numpy as np
import random


def set_seed(seed: int = 42) -> None:
    """设置随机种子确保可复现性"""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    
    # 确定性算法
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False
    
    # PyTorch 2.0+ 设置
    torch.use_deterministic_algorithms(True, warn_only=True)
    
    print(f"[Reproducibility] Random seed set to {seed}")


def get_device() -> torch.device:
    """自动选择可用设备"""
    if torch.cuda.is_available():
        device = torch.device("cuda")
        print(f"[Device] Using CUDA: {torch.cuda.get_device_name(0)}")
    elif torch.backends.mps.is_available():
        device = torch.device("mps")
        print("[Device] Using MPS")
    else:
        device = torch.device("cpu")
        print("[Device] Using CPU")
    return device
```

### 4.3 Fingerprint 满足情况追踪表

| **FP-ID** | **描述** | **状态** | **证据位置** | **备注** |
|-----------|----------|----------|--------------|----------|
| FP-A001 | 输入为整数token ID | ✅ | `data/datasets.py:30` | - |
| FP-A002 | 位置编码相加 | ✅ | `models/model.py:50` | - |
| FP-M010 | 多头注意力头数=8 | ❓ | `models/blocks.py:45` | Toy用2头 |
| FP-M011 | 头维度=d_model/8 | ✅ | `models/blocks.py:46` | - |
| FP-T020 | AdamW优化器lr=1e-4 | ✅ | `trainers/trainer.py:45` | - |
| FP-T021 | Batch size=32 | ❌ | `config/toy.yaml:12` | Toy用8 |
| FP-D030 | 文本小写转换 | ❌ | - | 尚未实现 |
| FP-E040 | Top-1 Accuracy | ✅ | `core/metrics.py:20` | - |

**状态说明**:
- ✅ **明确满足**: 已实现且验证通过
- ❓ **部分满足**: Toy版本满足，Full版本待确认
- ❌ **未满足**: 尚未实现或与论文不一致

### 4.4 与论文结果对比

#### 论文结果（基准）

| **实验设置** | **数据集** | **指标** | **论文成绩** | **来源** |
|--------------|------------|----------|--------------|----------|
| Base Model | Dataset X | Accuracy | 92.3% | Table 2 |
| + Augmentation | Dataset X | Accuracy | 93.1% | Table 2 |
| Large Model | Dataset X | Accuracy | 94.5% | Table 3 |

#### 当前复现结果

| **实验设置** | **数据集** | **指标** | **复现成绩** | **差异** | **状态** |
|--------------|------------|----------|--------------|----------|----------|
| Base Model | Dataset X | Accuracy | 91.8% | -0.5% | 🟡 接近 |
| + Augmentation | Dataset X | Accuracy | - | - | ⚪ 未开始 |
| Large Model | Dataset X | Accuracy | - | - | ⚪ 未开始 |

#### 差异分析

| **可能原因** | **相关FP** | **验证方法** | **行动计划** |
|--------------|------------|--------------|--------------|
| 注意力头数不足 | FP-M010 | 改为8头重跑 | 第2轮迭代 |
| Batch size较小 | FP-T021 | 增大batch size | 第2轮迭代 |
| 未做小写转换 | FP-D030 | 添加预处理 | 第2轮迭代 |
| 训练步数不足 | - | 延长训练 | 第3轮迭代 |

### 4.5 差异分析 Prompt

```
请帮我分析复现结果与论文的差异：

论文报告:
- Base Model Accuracy: 92.3%

我的结果:
- Base Model Accuracy: 91.8%

差异: -0.5%

当前FP状态:
- FP-M010 (头数=8): ❓ (Toy用2头)
- FP-T021 (batch=32): ❌ (Toy用8)
- FP-D030 (小写转换): ❌ (未实现)

请分析:
1. 最可能的原因（按概率排序）
2. 每个原因的验证方法
3. 建议的修复优先级
4. 预期修复后的指标提升

输出格式:
- 原因分析（带概率估计）
- 验证实验设计
- 修复优先级（P0/P1/P2）
```

---

## 5. Stage 5: Iterate —— 多轮反思式修订

### 5.1 迭代策略

> **策略**: 最多 4 轮反思式迭代
> 
> **每轮原则**:
> 1. 小步修改（单次 ≤ 30 行代码）
> 2. 明确假设 → 快速验证 → 记录结果
> 3. 更新 Fingerprint 状态表

**退出条件**:
- ✅ 达到目标等级（Level 1/2/3）
- ✅ 关键指标与论文误差 < 3%
- ⚠️ 超过4轮（边际收益递减，考虑接受当前结果）

### 5.2 迭代记录模板

```markdown
---
## 第 N 轮迭代记录

### 1. 本轮目标
- [ ] 目标1: [具体描述]
- [ ] 目标2: [具体描述]

### 2. 现状问题（来自上一轮验证）
- [ ] 问题1: [FP-M010] 头数与论文不一致
- [ ] 问题2: [FP-T021] Batch size较小
- [ ] 问题3: [FP-D030] 未实现小写转换

### 3. 本轮修改计划（小步修改）

#### 修改 1: `models/blocks.py`
- **内容**: 将注意力头数从 2 改为 8（FP-M010）
- **行数**: ~5 行
- **假设**: 头数增加会提升模型容量

#### 修改 2: `data/preprocess.py`
- **内容**: 增加文本小写转换（FP-D030）
- **行数**: ~10 行
- **假设**: 预处理与论文一致会提升指标

#### 修改 3: `config/toy.yaml`
- **内容**: Batch size 从 8 改为 32（FP-T021）
- **行数**: ~1 行
- **假设**: 更大的batch size带来更稳定的梯度

### 4. 实验配置
- **随机种子**: 42
- **训练步数**: 10k
- **学习率**: 1e-4
- **其他**: [记录关键超参]

### 5. 实验结果摘要

| 指标 | 上一轮 | 本轮 | 变化 |
|------|--------|------|------|
| Accuracy | 91.8% | 92.1% | +0.3% |
| Loss | 0.245 | 0.231 | -0.014 |

**关键日志片段**:
```
[FP-M010] [Model] num_heads=8 ✓
[FP-D030] [Preprocess] lowercase=True ✓
[FP-T021] [Config] batch_size=32 ✓
[Train] Final accuracy: 92.1%
```

### 6. Fingerprint 状态更新

| FP-ID | 上一轮 | 本轮 | 变化 |
|-------|--------|------|------|
| FP-M010 | ❓ | ✅ | 已修复 |
| FP-D030 | ❌ | ✅ | 已修复 |
| FP-T021 | ❌ | ✅ | 已修复 |

### 7. 下轮建议
- [ ] 延长训练步数到 50k（观察是否继续提升）
- [ ] 尝试学习率 warmup（FP-T022）
- [ ] 添加数据增强（FP-D031）
---
```

### 5.3 迭代决策流程图

```
开始迭代
    │
    ▼
运行实验 ──→ 收集指标 ──→ 对比论文
    │                        │
    │                   误差 < 3%?
    │                   /        \
    │               是 /          \ 否
    │                 /            \
    │            ✅ 完成         超过4轮?
    │                            /      \
    │                        是 /        \ 否
    │                          /          \
    │                    ⚠️ 接受结果      分析原因
    │                                        │
    │                                        ▼
    │                              确定修改计划
    │                              （小步，≤30行）
    │                                        │
    └────────────────────────────────────────┘
```

---

## 6. 环境与依赖可复现性规范

### 6.1 依赖分层记录

在 `requirements.txt` 中以注释形式维护三层依赖：

```txt
# =============================================================================
# Claimed Dependencies（显式声明，用于安装）
# =============================================================================
torch==2.3.0
torchvision==0.18.0
transformers==4.40.0
datasets==2.19.0
numpy==1.26.0
tqdm==4.66.0
wandb==0.17.0

# =============================================================================
# Working Dependencies（实际需要，运行中发现）
# =============================================================================
# 通过 pipdeptree 或运行日志补充
# tokenizers==0.19.0  (transformers依赖)
# accelerate==0.30.0  (分布式训练)
# sentencepiece==0.2.0  (某些tokenizer需要)

# =============================================================================
# Runtime Notes（运行时观测）
# =============================================================================
# 首次完整跑通后，执行: pip freeze > dependency_snapshot.txt
# 记录完整环境快照，用于问题复现
```

### 6.2 环境配置脚本

```bash
#!/bin/bash
# scripts/setup_env.sh

set -e

echo "[Setup] Creating Python environment..."
python3.11 -m venv venv
source venv/bin/activate

echo "[Setup] Installing dependencies..."
pip install --upgrade pip
pip install -r requirements.txt

echo "[Setup] Verifying installation..."
python -c "import torch; print(f'PyTorch: {torch.__version__}')"
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"

echo "[Setup] Done!"
```

### 6.3 一键运行脚本

```bash
#!/bin/bash
# scripts/run_toy.sh

set -e

echo "[Run] Starting Toy experiment..."

# 设置环境
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
export CUDA_VISIBLE_DEVICES=0

# 运行Toy训练
python experiments/train_toy.py \
    --config config/toy.yaml \
    --seed 42 \
    --output_dir outputs/toy_run_$(date +%Y%m%d_%H%M%S)

echo "[Run] Toy experiment completed!"
```

```bash
#!/bin/bash
# scripts/run_full.sh

set -e

echo "[Run] Starting Full experiment..."

export PYTHONPATH="${PYTHONPATH}:$(pwd)"
export CUDA_VISIBLE_DEVICES=0,1,2,3

python experiments/train_full.py \
    --config config/full.yaml \
    --seed 42 \
    --output_dir outputs/full_run_$(date +%Y%m%d_%H%M%S)

echo "[Run] Full experiment completed!"
```

---

## 7. 代码智能体协作配置（CLAUDE.md）

### 7.1 CLAUDE.md 完整模板

```markdown
# 项目说明（给 AI 编码助手看的）

## 1. 项目概述
- **论文**: [论文标题]
- **目标**: 复现论文中的 [核心模型 / 训练策略 / ablation]
- **当前进度**: 
  - Toy 版: [已完成/进行中]
  - Full 版: [未开始/进行中]
- **目标等级**: [Level 1/2/3]

## 2. 技术栈
- **框架**: PyTorch 2.3
- **Python**: 3.11
- **CUDA**: 11.8
- **关键库**: transformers, datasets, wandb

## 3. 架构原则
```
[PROJECT_ROOT]/
├── config/        # 配置文件（YAML）
├── data/          # 数据处理
├── models/        # 模型定义（核心）
├── core/          # 算法逻辑（核心）
├── trainers/      # 训练循环
├── utils/         # 工具函数
└── tests/         # 单元测试
```

**原则**:
- 论文相关逻辑集中在 `models/` 和 `core/`
- 工程工具放在 `utils/`
- 不要随意新增顶级目录

## 4. Paper Fingerprint 摘要（Top 10）
| FP-ID | 描述 | 状态 |
|-------|------|------|
| FP-A001 | 输入为整数token ID | ✅ |
| FP-M010 | 多头注意力头数=8 | ❓ |
| FP-T020 | AdamW优化器lr=1e-4 | ✅ |
| ... | ... | ... |

## 5. 开发规范
- **类型注解**: 所有函数必须有类型注解
- **Docstring**: Google Style
- **日志规范**: `[FP-XXX] [模块] 信息=值`
- **测试**: `pytest tests/` 必须通过
- **代码风格**: Black + isort

## 6. AI 助手角色边界

### ✅ 优先任务
- 补全函数实现（保留现有注释和FP标注）
- 修复具体bug（提供错误信息和相关代码）
- 编写单元测试
- 优化性能（在保持正确性的前提下）

### ❌ 禁止事项
- 不要重构整个项目结构
- 不要删除带 FP-ID 的日志打印
- 不要改动 `requirements.txt` 中未标记TODO的行
- 不要更改已通过测试的核心逻辑

## 7. 常用命令
```bash
# 安装依赖
pip install -r requirements.txt

# 运行测试
pytest tests/ -v

# 运行Toy训练
bash scripts/run_toy.sh

# 运行Full训练
bash scripts/run_full.sh

# 格式化代码
black . && isort .
```

## 8. 当前问题（待解决）
- [ ] 问题1: [描述]
- [ ] 问题2: [描述]
```

---

## 附录

### A. 完整 Prompt 模板库

#### A.1 生成 Paper Fingerprint

```
角色: 你是一位资深机器学习研究员，擅长从论文中提取实现细节。

任务: 请仔细阅读以下论文内容，生成 Paper Fingerprint 列表。

论文内容:
[粘贴论文关键段落或全文]

要求:
1. 提取所有可能影响复现结果的原子事实
2. 每条 Fingerprint 必须包含:
   - 唯一ID (格式: FP-[类别][编号]，如 FP-M010)
   - 可True/False判断的描述
   - 具体来源（页码/段落/公式/表格）
3. 对模糊/含糊之处，标记 [不确定]
4. 分类:
   - FP-A: 算法流程
   - FP-M: 模型结构
   - FP-T: 训练配置
   - FP-D: 数据预处理
   - FP-E: 评估指标

输出格式:
```markdown
### Paper Fingerprint

#### [分类名称] (FP-X)
- [FP-X001] [描述]
  - 来源: [页码/段落/公式]
  - 状态: [ ]
```
```

#### A.2 实现模型组件

```
上下文:
[粘贴 CLAUDE.md 内容]

任务: 实现 [组件名称]

关联 Fingerprint:
- [FP-XXX] [描述]
- [FP-XXX] [描述]

数学公式:
[粘贴论文公式]

接口定义:
```python
def [函数名]([参数]) -> [返回类型]:
    \"\"\"[docstring]\"\"\"
    pass
```

要求:
1. 严格遵循 Fingerprint 要求
2. 包含类型注解和详细 docstring
3. 添加输入验证（assert）
4. 打印关键张量形状（`[FP-XXX] [模块] shape=...`）
5. 提供 pytest 单元测试

输出: 完整的 Python 代码 + 测试用例
```

#### A.3 调试与修复

```
问题描述:
[描述现象]

错误信息:
```
[粘贴错误堆栈]
```

相关代码:
```python
[粘贴代码]
```

关联 Fingerprint:
- [FP-XXX] [描述]

已尝试:
- [尝试1]
- [尝试2]

请:
1. 分析根本原因
2. 提供修复方案
3. 说明如何验证修复
```

#### A.4 性能优化

```
任务: 优化 [模块名称] 的性能

当前性能:
- [指标1]: [值]
- [指标2]: [值]

目标:
- [指标1]: [目标值]

当前实现:
```python
[粘贴代码]
```

约束:
- 保持数值正确性（与原始实现误差 < 1e-6）
- 不引入额外依赖

请提供优化方案，包括:
1. 优化策略
2. 优化后代码
3. 预期性能提升
4. 正确性验证方法
```

### B. 代码审查清单

#### B.1 实现正确性
- [ ] 代码逻辑与论文公式一致
- [ ] 张量形状符合预期（有shape打印验证）
- [ ] 关键FP条目已实现并验证
- [ ] 与官方代码对比（如有）结构一致

#### B.2 代码质量
- [ ] 类型注解完整
- [ ] Docstring覆盖所有公共函数
- [ ] 无硬编码魔法数字
- [ ] 错误处理完善（try/except或assert）
- [ ] 日志打印遵循可观测性规范

#### B.3 测试覆盖
- [ ] 单元测试通过（`pytest tests/`）
- [ ] 梯度回传测试
- [ ] 模型保存/加载测试
- [ ] 数值稳定性测试（极端输入）

#### B.4 可复现性
- [ ] 随机种子固定
- [ ] 依赖版本锁定
- [ ] 配置文件完整
- [ ] 一键运行脚本可用

### C. 参考资源

#### C.1 核心论文

1. **A Survey on Code Generation with LLM-based Agents** (2025)
   - 作者: Yihong Dong et al.
   - 链接: [arXiv:2508.00083](https://arxiv.org/abs/2508.00083)
   - 价值: LLM代码生成Agent技术综述

2. **Paper2Code: Automating Code Generation from Scientific Papers** (2025)
   - 作者: Minju Seo et al.
   - 链接: [arXiv:2504.17192](https://arxiv.org/abs/2504.17192)
   - 价值: 论文到代码自动化的三阶段流水线

3. **What's Wrong with Your Code Generated by Large Language Models?** (2024)
   - 链接: [arXiv:2407.06153](https://arxiv.org/abs/2407.06153)
   - 价值: LLM代码Bug分类与Self-Critique方法

4. **Designing Empirical Studies on LLM-Based Code Generation** (2025)
   - 链接: [arXiv:2510.03862](https://arxiv.org/abs/2510.03862)
   - 价值: LLM代码生成实证研究方法论框架

5. **How AI Assistance Impacts the Formation of Coding Skills** (2026)
   - 链接: [Anthropic Research](https://www.anthropic.com/research/AI-assistance-coding-skills)
   - 价值: AI辅助编程对技能形成的认知研究

#### C.2 工具文档

- [Claude Code 官方文档](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
- [OpenAI Codex CLI](https://github.com/openai/codex)
- [Cursor 文档](https://docs.cursor.com/)

---

## 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v2.0 Ultimate | 2026-02-14 | 融合工程实践与学术方法论 |
| v1.0 | - | 初始版本 |

---

*本文档融合工程实践与学术研究，持续更新中。如有建议，欢迎反馈。*
