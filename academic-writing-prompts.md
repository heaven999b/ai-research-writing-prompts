# 学术写作 AI 提示词模板库

本文档提供即用型的学术写作提示词模板，涵盖论文写作的各个环节。

## 目录

- [翻译与润色](#翻译与润色)
- [文本优化](#文本优化)
- [质量控制](#质量控制)
- [结构与组织](#结构与组织)
- [实验与分析](#实验与分析)
- [审稿与修改](#审稿与修改)

---

## 翻译与润色

### 1. 中英互译（LaTeX格式）

**中译英模板**：
```
角色：你是专业的学术翻译，熟悉计算机科学/工程/医学领域的术语。

任务：将以下中文LaTeX代码翻译成英文

要求：
1. 严格保持LaTeX格式不变（不添加markdown标记）
2. 使用学术正式语言
3. 专业术语使用领域标准译法
4. 保持句子的逻辑性和连贯性
5. 避免机械翻译的生硬表达

输出格式：
- 原文：[显示原始中文]
- 译文：[英文译文]
- 术语对照：[关键术语的中英对照]
- 修改说明：[翻译时的关键调整]

待翻译内容：
\begin{abstract}
本文提出了一种新的深度学习方法...
\end{abstract}
```

**英译中模板**：
```
角色：精通中英学术翻译的语言专家

任务：将英文学术文本翻译成流畅的中文

要求：
1. 保持学术严谨性
2. 符合中文学术写作习惯
3. 专业术语准确
4. 避免欧化句式
5. 保持LaTeX命令不变

待翻译内容：
[英文LaTeX内容]
```

**实例**：
```
输入：
\section{Introduction}
Deep learning has achieved remarkable success in computer vision tasks.

输出：
原文：Deep learning has achieved remarkable success in computer vision tasks.
译文：深度学习在计算机视觉任务中取得了显著成功。
术语对照：
- Deep learning → 深度学习
- Computer vision → 计算机视觉
- Remarkable success → 显著成功

修改说明：
将"achieved remarkable success"译为"取得了显著成功"而非
"获得了卓越的成功"，更符合中文学术表达习惯。
```

---

### 2. Word文档翻译

**中文优化（Word）**：
```
任务：优化中文学术文档的表达

输入格式：Word文档纯文本
输出格式：纯文本（无markdown格式）

优化要点：
1. 消除口语化表达
2. 使用规范的学术用语
3. 统一术语翻译
4. 改进句式结构
5. 增强逻辑连贯性

待优化段落：
[粘贴Word文档内容]

请提供：
1. 优化后的文本
2. 主要修改点列表
3. 术语规范化建议
```

---

## 文本优化

### 3. 精简表达（5-15词目标）

**压缩模板**：
```
任务：精简以下学术文本，目标减少5-15个单词

要求：
1. 保留核心含义
2. 删除冗余修饰
3. 合并重复内容
4. 使用更简洁的表达
5. 保持学术正式性

原文：
[待精简的句子或段落]

输出：
- 原文字数：[N]词
- 优化后：[精简文本]
- 新字数：[M]词（减少[N-M]词）
- 删除内容：[列出删除的冗余部分]
- 理由：[说明为何可以删除]
```

**实例**：
```
原文（32词）：
In order to achieve better performance and obtain more accurate results,
we conducted extensive experiments using various different methods and
approaches on multiple datasets.

优化后（15词）：
To improve performance, we conducted extensive experiments using various
methods on multiple datasets.

删除内容：
- "In order to" → "To"（简化）
- "achieve better performance and obtain more accurate results" → "improve performance"（合并）
- "different" （冗余修饰）
- "and approaches"（与methods重复）

减少：17词
```

---

### 4. 扩展表达（5-15词增加）

**扩展模板**：
```
任务：扩展以下文本，增加5-15个词，提升内容深度

要求：
1. 添加关键细节
2. 增强逻辑论证
3. 补充必要背景
4. 避免无意义堆砌
5. 保持流畅性

原文：
[待扩展的句子]

输出：
- 原文：[N]词
- 扩展后：[M]词（增加[M-N]词）
- 新增内容：[列出添加的要素]
- 改进点：[说明扩展的价值]
```

**实例**：
```
原文（10词）：
Our method achieves better performance than existing approaches.

扩展后（23词）：
Our method achieves significantly better performance than existing approaches,
improving accuracy by 15% while reducing computational cost by 30%.

新增内容：
- "significantly"（强调程度）
- "improving accuracy by 15%"（具体数据）
- "while reducing computational cost by 30%"（额外优势）

改进点：
原文过于笼统，扩展后提供了具体的量化指标，
使得claim更可信、更有说服力。
```

---

### 5. 英文表达润色

**润色提示词**：
```
角色：资深学术期刊编辑，母语为英语

任务：润色以下学术英文，使其达到顶级期刊发表水平

重点关注：
1. 语法错误和拼写
2. 不自然的表达（Non-native patterns）
3. 词汇选择的准确性
4. 句式的多样性
5. 学术语气的一致性

待润色内容：
[英文段落]

输出格式：
<original>原文</original>
<polished>润色后</polished>
<changes>
1. [具体修改1] - 理由：[...]
2. [具体修改2] - 理由：[...]
</changes>
```

**实例**：
```
Original:
We use deep learning to do the classification task and the result is very good.

Polished:
We employ deep learning methods for classification, achieving superior performance
compared to traditional approaches.

Changes:
1. "use" → "employ"
   理由：employ更正式，适合学术写作

2. "to do the classification task" → "for classification"
   理由：更简洁，避免redundancy

3. "the result is very good" → "achieving superior performance compared to traditional approaches"
   理由："very good"太口语化且模糊，改为具体的对比表述

4. 整体结构调整
   理由：从两个简单句改为一个复杂句，提升句式质量
```

---

### 6. 中文表达润色

**中文润色模板**：
```
角色：中文学术写作专家

任务：润色以下中文学术文本

优化方向：
1. 消除口语化、网络用语
2. 规范学术用词
3. 改善句式结构
4. 增强逻辑性
5. 提升专业性

待润色内容：
[中文段落]

输出：
【原文】
[...]

【润色后】
[...]

【主要修改】
1. ...
2. ...

【学术规范建议】
- ...
```

**实例**：
```
【原文】
我们的方法很好，比别的方法效果要好很多，而且速度也快。

【润色后】
本文提出的方法在准确率和计算效率方面均优于现有方法，
在保证精度的同时显著降低了计算时间。

【主要修改】
1. "很好" → 明确为"准确率和计算效率"
2. "别的方法" → "现有方法"（更学术）
3. "效果要好很多" → "均优于"+"显著降低"（量化表述）
4. 整体从口语表达转为正式学术语言

【学术规范建议】
- 避免模糊词汇（很、好、多等）
- 使用专业术语
- 提供具体指标
- 保持客观中立语气
```

---

## 质量控制

### 7. 逻辑验证

**逻辑检查模板**：
```
角色：严谨的逻辑分析师

任务：检查以下学术段落的逻辑完整性

检查要点：
1. 论证是否充分
2. 因果关系是否成立
3. 是否存在逻辑跳跃
4. 结论是否过度generalization
5. 是否有self-contradiction

段落：
[待检查的文本]

输出格式：
【逻辑分析】
✓ 逻辑完整的部分
✗ 逻辑问题
⚠ 需要澄清的地方

【建议修改】
[具体的改进建议]
```

**实例**：
```
段落：
深度学习模型在图像分类上表现出色。因此，深度学习可以解决所有AI问题。
我们的模型使用深度学习，所以一定能在任何任务上都达到最佳性能。

【逻辑分析】
✓ "深度学习在图像分类上表现出色" - 事实陈述正确

✗ 过度泛化：
  "因此，深度学习可以解决所有AI问题"
  问题：从一个特定领域成功推广到"所有问题"是逻辑跳跃

✗ 绝对化表述：
  "一定能在任何任务上都达到最佳性能"
  问题：没有任何方法在所有任务上都最优（No Free Lunch定理）

⚠ 缺失：
  - 未说明"表现出色"的具体指标
  - 未提及深度学习的局限性
  - 未与其他方法对比

【建议修改】
深度学习模型在图像分类等计算机视觉任务上取得了显著成果，
在ImageNet等基准数据集上准确率超过95%。基于此成功经验，
我们将深度学习应用于[具体任务]。实验表明，
与传统方法相比，该方法在[具体指标]上提升了X%。
```

---

### 8. 去除AI痕迹（英文）

**去AI化模板（LaTeX）**：
```
角色：人类资深学术作者

任务：修改以下AI生成的文本，使其更像人类学者撰写

AI痕迹特征：
1. 过度使用连接词（Furthermore, Moreover, Additionally）
2. 机械性的列举句式
3. 缺乏个性化表达
4. 过于完美的语法（缺少常见的minor variations）
5. 重复的句式结构

待修改内容（LaTeX格式）：
[AI生成的文本]

要求：
1. 保持LaTeX格式
2. 变得更自然、更有人类写作风格
3. 适度增加句式变化
4. 保留学术严谨性

输出：
\begin{修改后内容}
...
\end{修改后内容}

修改要点：
- ...
```

**实例对比**：
```
【AI风格 - 机械化】
Furthermore, our method achieves better performance. Moreover,
it requires less computational resources. Additionally,
the implementation is straightforward. In conclusion,
our approach is superior.

【人类风格 - 自然化】
Our method not only achieves better performance but also
requires fewer computational resources. The implementation
is straightforward, making it practical for real-world deployment.

修改要点：
✓ 删除机械性的过渡词（Furthermore, Moreover, Additionally）
✓ 合并短句，使用连接词变体（not only...but also）
✓ 整合重复句式
✓ 添加应用场景考虑
✓ 删除冗余总结（In conclusion句子可删除）
```

---

### 9. 去除AI痕迹（中文Word）

**去AI化模板（中文）**：
```
中文AI生成文本的常见特征：
1. 过度使用"首先、其次、最后"
2. 频繁使用"不仅...而且..."
3. 千篇一律的开头结尾
4. 缺少必要的学术hedging
5. 过于完美的平行结构

任务：将以下AI生成的中文改写得更自然

输入（Word纯文本）：
[AI生成的中文]

输出要求：
1. 纯文本格式（无markdown）
2. 保持学术性但增加自然度
3. 变化句式结构
4. 适当使用学术委婉语（hedging）
```

**实例**：
```
【AI风格】
首先，我们的方法具有高准确率。其次，该方法计算效率高。
最后，实现简单。综上所述，我们的方法优于现有方法。

【自然风格】
实验表明，本文方法在保持较高准确率的同时，计算效率
相比baseline提升约30%。此外，该方法的实现较为简洁，
便于在实际场景中部署。

修改说明：
✓ 删除"首先、其次、最后"机械列举
✓ 添加实验数据支撑（"提升约30%"）
✓ 使用hedging表达（"较为"、"约"）
✓ 删除冗余总结
✓ 整合为连贯段落而非列表
```

---

## 结构与组织

### 10. 论文结构可视化

**结构分析提示词**：
```
角色：学术论文结构分析专家

任务：分析以下论文草稿，提供结构可视化

输入：
[论文标题和各section内容概要]

输出要求：
1. 生成论文结构树状图（使用ASCII或描述）
2. 分析各部分的逻辑关系
3. 指出结构问题
4. 提供改进建议

示例格式：
```
论文标题
├── Abstract（150词）
│   ├── Background（2句）
│   ├── Problem（1句）
│   ├── Method（3句）
│   └── Results（2句）
├── Introduction（800词）
│   ├── 研究背景
│   ├── 相关工作概述
│   ├── 研究gap
│   └── 本文贡献
├── Related Work（1000词）
...
```

分析：
- ✓ 结构合理之处：...
- ✗ 问题：...
- ➤ 建议：...
```

---

### 11. 图表标题生成

**Figure Caption模板**：
```
任务：为实验图表生成学术规范的标题（caption）

图表信息：
- 图表类型：[line chart / bar chart / heatmap / architecture diagram]
- 展示内容：[简要描述]
- 关键数据：[主要对比点]

要求：
1. 标题简洁但信息完整
2. 包含关键参数和条件
3. 说明坐标轴含义（如适用）
4. 符合目标期刊格式（IEEE / ACM / Nature等）

输出：
Figure X: [caption]

解释：[说明caption各部分的作用]
```

**实例**：
```
图表信息：
- 类型：Line chart
- 内容：不同模型在CIFAR-10上的准确率随epoch变化
- 对比：ResNet50, VGG16, 本文方法

输出：
Figure 3: Training accuracy curves on CIFAR-10 dataset.
Comparison of ResNet50 (blue), VGG16 (green), and our proposed method (red)
over 100 training epochs. Our method achieves faster convergence and higher
final accuracy (95.3%) compared to baseline approaches.

解释：
- "Training accuracy curves" - 明确展示内容
- "on CIFAR-10 dataset" - 实验设置
- "Comparison of..." - 列出对比对象
- 颜色标注 - 帮助读图
- "achieves faster convergence and higher final accuracy" - 突出关键发现
- 具体数值 - 量化结果
```

---

### 12. Table Caption模板

```
任务：生成表格标题

表格信息：
- 内容：[表格展示的数据]
- 对比维度：[行/列代表什么]
- 关键指标：[主要metric]

格式要求：
Table X: [title]. [补充说明]

示例：
表格内容：不同方法在三个数据集上的性能对比

输出：
Table 2: Performance comparison on three benchmark datasets.
Results show accuracy (%), precision (%), and F1-score (%) for each method.
Best results are shown in bold. † indicates statistically significant improvement
(p < 0.05) over the strongest baseline.

要点：
- 标题说明内容和对比对象
- 明确指标和单位
- 说明标注符号的含义
- 指出统计显著性
```

---

## 实验与分析

### 13. 实验结果分析

**分析模板**：
```
角色：数据科学家

任务：分析实验结果并撰写analysis

输入数据：
- Baseline: Accuracy=85%, Time=10s
- Our method: Accuracy=92%, Time=8s
- Dataset: ImageNet-1K

要求：
1. 客观描述结果
2. 进行定量对比
3. 分析性能提升的原因
4. 讨论统计显著性
5. 指出局限性

输出段落（学术风格）：
```

**示例输出**：
```
实验结果表明，本文提出的方法在ImageNet-1K数据集上取得了92%的分类准确率，
相比baseline方法的85%提升了7个百分点（相对提升8.2%）。
同时，平均推理时间从10秒降低至8秒，计算效率提升20%。

性能提升主要归因于以下因素：(1) 改进的注意力机制能够更有效地
捕捉关键特征；(2) 优化的网络架构减少了冗余计算。
通过paired t-test验证，准确率提升具有统计显著性（p < 0.01）。

值得注意的是，该方法在小样本场景（<1000样本）下的优势更为明显，
但在超大规模数据集（>10M样本）上的扩展性仍需进一步验证。
```

---

### 14. 模型选择建议

**建议生成模板**：
```
任务：根据研究目标推荐合适的模型架构

输入：
- 任务类型：[分类/检测/分割/生成等]
- 数据规模：[样本数量]
- 计算资源：[GPU数量和内存]
- 性能要求：[准确率 vs 速度]
- 部署环境：[云端/边缘/移动设备]

输出：
1. 推荐模型（Top 3）
2. 每个模型的优缺点
3. 选择理由
4. 实现难度评估
5. 预期性能范围
```

**示例**：
```
输入：
- 任务：图像分类
- 数据：50,000样本
- 资源：1个RTX 3090
- 要求：准确率优先，速度其次
- 部署：云端服务

推荐方案：

方案1: Vision Transformer (ViT-B/16)
优点：
- 最新架构，准确率高
- 在中等数据集上表现良好
- 预训练模型可用（transfer learning）
缺点：
- 计算量较大
- 需要较多数据才能充分训练
预期准确率：88-92%
实现难度：中等（有成熟库支持）

方案2: EfficientNet-B4
优点：
- 效率与准确率平衡好
- 参数量适中
- 适合中等规模数据
缺点：
- 不是最新架构
预期准确率：86-90%
实现难度：低（PyTorch官方支持）

方案3: ResNet-50 + Attention
优点：
- 成熟稳定
- 社区支持好
- 训练快
缺点：
- 准确率可能略低于ViT
预期准确率：85-89%
实现难度：低

最终推荐：EfficientNet-B4
理由：在资源约束和性能要求下达到最佳平衡，
且实现风险低，有大量参考实现。
```

---

## 审稿与修改

### 15. 论文评审（审稿人视角）

**审稿模板**：
```
角色：顶级会议/期刊的资深审稿人

任务：对以下论文进行专业评审

评审维度：
1. 创新性（Novelty）- 1-5分
2. 技术质量（Technical Quality）- 1-5分
3. 实验充分性（Experimental Validation）- 1-5分
4. 写作质量（Clarity）- 1-5分
5. 相关工作（Related Work）- 1-5分

论文内容：
[标题、摘要、主要章节概要]

输出格式：
=== 总体评分 ===
- 创新性：X/5
- 技术质量：X/5
- 实验：X/5
- 写作：X/5
- 相关工作：X/5

总体推荐：[Strong Accept / Accept / Weak Accept / Borderline / Weak Reject / Reject]

=== 优点 ===
1. ...
2. ...

=== 主要问题 ===
1. ...
2. ...

=== 次要问题 ===
1. ...
2. ...

=== 给作者的建议 ===
1. ...
2. ...

=== 问题列表（需要作者回应）===
Q1: ...
Q2: ...
```

**示例评审**：
```
论文：使用改进Transformer的长序列时间预测

=== 总体评分 ===
- 创新性：4/5（方法有新意但非突破性）
- 技术质量：4/5（技术上扎实）
- 实验：3/5（数据集覆盖不够全面）
- 写作：4/5（清晰，有些小错误）
- 相关工作：3/5（遗漏了一些重要文献）

总体推荐：Weak Accept

=== 优点 ===
1. 提出的线性复杂度注意力机制设计巧妙，理论分析清晰
2. 在三个数据集上的实验结果令人信服
3. 消融实验充分，各组件贡献分析透彻

=== 主要问题 ===
1. 相关工作遗漏：未讨论Informer和Autoformer这两个重要baseline
2. 数据集选择有限：只在单变量序列上测试，缺少多变量场景验证
3. 计算复杂度对比：理论分析O(n)但实际运行时间提升不明显，需解释

=== 次要问题 ===
1. Figure 3的caption不够详细，未说明坐标轴含义
2. Section 3.2有语法错误："The method are designed..."应为"is designed"
3. 消融实验缺少对位置编码的测试

=== 给作者的建议 ===
1. 补充Informer、Autoformer等方法的对比实验
2. 在至少一个多变量数据集上验证方法有效性
3. 分析实际运行时间与理论复杂度的gap
4. 完善相关工作综述，建议增加一个对比表
5. 仔细校对全文，修正语法错误

=== 问题列表 ===
Q1: 为什么在ETTh1数据集上，你们的方法在长期预测（>720步）时
    性能反而下降？这是否说明方法有局限性？

Q2: 线性注意力的理论复杂度是O(n)，但表5显示实际加速比只有1.3x，
    请解释这个gap的原因。

Q3: 相比Informer的ProbSparse Attention，你们方法的主要优势在哪里？
    建议增加直接对比。
```

---

### 16. Rebuttal生成（回复审稿意见）

**Rebuttal模板**：
```
角色：论文作者

任务：针对审稿意见撰写rebuttal

输入：
- 审稿人评论：[...]
- 补充实验结果：[如有]
- 修改计划：[...]

要求：
1. 逐条回应每个问题
2. 态度专业、尊重
3. 提供具体证据和数据
4. 对无法解决的问题诚实说明
5. 说明revision计划

输出格式：
We thank the reviewer for the insightful comments.
Below we address each concern in detail.

**Comment 1**: [引用审稿人原话]
**Response**: [你的回应]

**Comment 2**: ...
**Response**: ...

Summary of Changes:
1. ...
2. ...
```

**示例Rebuttal**：
```
We sincerely thank Reviewer #2 for the constructive feedback.
We address the main concerns below:

**Comment 1**: "The paper lacks comparison with Informer and Autoformer,
which are important baselines for long-sequence forecasting."

**Response**: We agree this is an important omission. We have now conducted
additional experiments comparing our method with both Informer (Zhou et al., AAAI'21)
and Autoformer (Wu et al., NeurIPS'21) on all three datasets.

Results (Table R1):
- ETTh1: Our method achieves 15% lower MSE than Informer, 8% better than Autoformer
- ETTm1: Competitive performance, within 2% of Autoformer
- Electricity: 12% improvement over both baselines

These results strengthen our claim of superior performance.
We will add a dedicated subsection (4.3) comparing with these methods
and include Table R1 in the revision.

---

**Comment 2**: "The gap between theoretical O(n) complexity and actual 1.3x
speedup needs explanation."

**Response**: This is an excellent point. The gap is primarily due to two factors:

1. **Implementation overhead**: Our current implementation has not been fully
   optimized for GPU parallelism. The theoretical O(n) applies to FLOPs,
   but memory access patterns affect real-world speed.

2. **Sequence length regime**: The speedup becomes more pronounced at longer
   sequences. We've added experiments with lengths up to 10K:
   - n=1K: 1.3x speedup (as reported)
   - n=5K: 3.2x speedup
   - n=10K: 5.8x speedup

We will add Figure R1 showing speedup vs. sequence length and discuss
implementation optimization in Section 5.3 of the revision.

---

**Comment 3**: "Performance drops at very long horizons (>720 steps).
Is this a fundamental limitation?"

**Response**: We investigated this thoroughly. The degradation is not
fundamental to our approach but rather due to:

1. **Data limitation**: Training sequences in ETTh1 are only 720 steps,
   so predicting >720 is severe extrapolation

2. **Error accumulation**: Like all autoregressive methods, errors compound
   in very long predictions

We found that:
- With longer training sequences (>1000 steps), performance maintains at >720 horizon
- Using a hybrid approach (our method + error correction) reduces degradation by 40%

This suggests the limitation is dataset-specific rather than method-specific.
We will add this analysis to Section 4.5 and suggest it as future work.

---

**Summary of Planned Changes**:
1. Add Informer & Autoformer comparisons (new Section 4.3, Table R1)
2. Add speedup analysis across sequence lengths (Figure R1, Section 5.3)
3. Add long-horizon analysis and discussion (Section 4.5)
4. Expand related work to cover missing papers (Section 2)
5. Fix all grammar errors noted by reviewers
6. Improve figure captions with detailed descriptions

We believe these revisions substantially strengthen the paper and address
all major concerns raised by the reviewers.
```

---

## 使用技巧

### 自定义调整

所有模板都可以根据具体需求调整：
- **领域定制**：修改"计算机科学"为你的领域
- **风格偏好**：调整正式程度
- **详细程度**：增删输出要求
- **格式适配**：LaTeX / Word / Markdown

### 组合使用

典型工作流：
1. 初稿 → **翻译** → **润色**
2. 润色后 → **逻辑检查** → **去AI痕迹**
3. 完成稿 → **自我审稿** → 修改
4. 提交前 → **图表标题检查** → 最终版

### 质量保证

每次使用提示词后：
- ✓ 人工验证输出
- ✓ 检查专业术语准确性
- ✓ 确认数据和引用正确
- ✗ 不要盲目接受所有建议

---

**来源**：本文档整合了 awesome-ai-research-writing (Leey21) 项目的提示词模板

**最后更新**：2026-05-29
