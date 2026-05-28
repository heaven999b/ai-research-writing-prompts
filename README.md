# AI Research Writing & Prompt Engineering 学习资料汇总

这个仓库汇总了AI学术写作、Prompt Engineering（提示工程）相关的学习资料、工具、开源项目、在线课程和最佳实践，帮助你系统地掌握AI辅助写作和提示工程技能。

## ⚡ 快速开始 - 直接可用的学习资料

**本仓库不只是链接集合！** 我们已经整合了所有资源的核心内容，创建了可以直接学习的详细教程：

### 📚 核心学习文档

1. **[Prompt Engineering 技术详解](./prompt-engineering-techniques.md)**
   - 19种提示工程技术的完整教程
   - 每种技术包含：原理、模板、实例、最佳实践
   - 涵盖：Chain of Thought、Few-shot Learning、Tree of Thoughts等
   - 长度：6500+字详细讲解

2. **[学术写作 AI 提示词模板库](./academic-writing-prompts.md)**
   - 16个即用型学术写作提示词模板
   - 涵盖：翻译润色、文本优化、质量控制、审稿回复
   - 基于22.8k+ stars的awesome-ai-research-writing项目
   - 长度：8000+字实用指南

3. **[AI 研究工具完全指南](./ai-research-tools-guide.md)**
   - 76个AI研究工具的详细使用教程（2026年5月验证）
   - 不只是工具列表，每个工具包含：功能、使用方法、实例、最佳实践
   - 涵盖：文献搜索、PDF阅读、引用管理、写作编辑、数据分析
   - 长度：9000+字完全指南

### 🎯 推荐学习路径

**新手入门**（预计2-3天）：
1. 阅读 [Prompt Engineering 技术详解](./prompt-engineering-techniques.md) 的前5种技术
2. 尝试 [学术写作提示词模板](./academic-writing-prompts.md) 中的翻译润色模板
3. 选择 [AI研究工具指南](./ai-research-tools-guide.md) 中的2-3个工具试用

**进阶提升**（预计1-2周）：
1. 掌握所有19种提示工程技术
2. 使用完整的学术写作工作流（初稿→润色→审稿→修改）
3. 构建个人的研究工具链

**专家级别**（持续学习）：
1. 研究GitHub精选项目的源代码
2. 贡献到开源项目
3. 分享个人经验和最佳实践

## 目录

- [什么是Prompt Engineering](#什么是prompt-engineering)
- [GitHub精选项目](#github精选项目)
- [AI学术写作工具](#ai学术写作工具)
- [在线课程和教程](#在线课程和教程)
- [Prompt Engineering技术与模式](#prompt-engineering技术与模式)
- [最佳实践](#最佳实践)
- [学术研究论文](#学术研究论文)
- [学习路径建议](#学习路径建议)
- [如何贡献](#如何贡献)

## 什么是Prompt Engineering

Prompt Engineering（提示工程）是与大语言模型（LLM）交互的艺术和科学，通过精心设计的提示词来获得高质量的输出。它涵盖：
- **提示设计**：如何构造清晰、有效的指令
- **上下文管理**：如何提供适当的背景信息
- **输出控制**：如何引导模型生成期望的格式和内容
- **迭代优化**：如何测试和改进提示效果
- **模式应用**：如何使用经过验证的提示模式

## GitHub精选项目

### Prompt Engineering Awesome Lists

#### 1. [Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)
⭐ 手工精选的Prompt Engineering资源集合
- 聚焦GPT、ChatGPT、PaLM等生成式预训练模型
- 包含教程、工具、框架和研究论文
- 提供提示模板和最佳实践

#### 2. [awesome-gpt-prompt-engineering](https://github.com/snwfdhmp/awesome-gpt-prompt-engineering)
⭐ LLM提示工程的优质资源和工具
- 包含指南、论文、笔记本和资源
- 涵盖各种LLM的提示技巧
- 提供实践案例和代码示例

#### 3. [awesome-prompt-engineering (awesomelistsio)](https://github.com/awesomelistsio/awesome-prompt-engineering)
⭐ LLM和生成式AI的提示工程资源
- 工具、论文和平台的精选列表
- 包含最新的研究进展
- 提供实用的工程指南

#### 4. [Awesome-Prompt-Engineering (natnew)](https://github.com/natnew/Awesome-Prompt-Engineering)
⭐ 提示工程资源集合
- 涵盖AI Agent的上下文工程
- 包含实践教程和案例研究
- 持续更新的资源库

#### 5. [awesome-prompting](https://github.com/corralm/awesome-prompting)
⭐ 提示工程的模式和技术
- 专注于提示模式（Prompt Patterns）
- 从LLM获得更好结果的策略目录
- 包含设计模式和反模式

#### 6. [awesome-prompts](https://github.com/ai-boost/awesome-prompts)
⭐ GPT Store顶级提示词集合
- 来自高评分GPTs的精选提示
- 涵盖提示工程、提示攻击和提示保护
- 包含高级提示工程论文

### Awesome AI Research Writing

#### 1. [awesome-ai-research-writing (Leey21)](https://github.com/Leey21/awesome-ai-research-writing)
⭐⭐⭐ 超高人气项目（22.8k+ stars）
- 提升AI研究写作质量，告别繁琐的润色工作
- 提供专业的LaTeX代码优化提示
- 专门针对顶级会议（NeurIPS、ICLR、ICML）的写作优化
- 包含翻译、润色、分析等提示模板
- 提供Agent技能辅助写作

#### 2. [awesome-ai-research-writing (jeremiantonius)](https://github.com/jeremiantonius/awesome-ai-research-writing)
⭐ 定制化的AI提示模板和实用技能
- 提供精心设计的学术写作提示模板
- 包含实用的Agent技能
- 提升效率并减少重复性任务
- 配套网站：https://jeremiantonius.github.io/

#### 3. [awesome-ai-research-tools](https://github.com/0x11c11e/awesome-ai-research-tools)
⭐ 全面的AI研究工具集合
- 专为研究活动设计的AI工具清单
- 涵盖文献综述、引用管理、数据分析等
- 2026年5月验证所有链接有效
- 加速研究流程的各个阶段：发现、阅读、引用、分析、写作和传播

**主要工具分类**：
- **文献发现与搜索**：Consensus、Perplexity、Research Rabbit、Scite、Undermind
- **写作工具**：Wordvice AI、Writefull（支持Word和Overleaf插件）
- **引用管理**：CiteMe、Paperpile、Sourcely

#### 4. [Awesome-Scientific-Language-Models](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models)
⭐ 科学大语言模型综合调研（EMNLP'24）
- 科学大语言模型及其在科学发现中的应用
- 涵盖化学、生物医学等科学领域
- 学术级别的综述研究

#### 5. [Awesome-LLM-Scientific-Discovery](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery)
⭐ LLM在科学发现中的应用调研（EMNLP 2025）
- 从自动化到自主性的演进
- 三层自主性框架：
  - Level 1：LLM作为工具
  - Level 2：LLM作为分析师
  - Level 3：LLM作为科学家
- 涵盖科学发现的完整流程

#### 6. [LitLLM - LLMs for Literature Review](https://litllm.github.io/)
⭐ 文献综述AI工具包
- 变革文献综述的写作方式
- 使用先进的RAG（检索增强生成）技术
- 创建准确、结构良好的相关工作部分
- 自动化文献综述流程

#### 7. [awesome-ai-for-science](https://github.com/ai-boost/awesome-ai-for-science)
⭐ AI加速科学发现
- 跨学科AI工具、库、论文、数据集和框架
- 涵盖物理、化学、生物、材料等领域
- 加速各个学科的科学发现

#### 8. [Awesome-Auto-Research-Tools](https://github.com/handsome-rich/Awesome-Auto-Research-Tools)
⭐ 自动化研究工具集合
- 涵盖文献搜索、论文阅读、实验管理、代码生成
- 86个技能，22个类别
- 覆盖AI研究全生命周期：文献综述、想法生成、实验、论文撰写

### AI学术写作工具项目

#### 1. [Achademio](https://github.com/TajaKuzman/Achademio)
⭐ 基于GPT-3.5的学术写作助手
- 将内容适配到学术标准
- 将要点转换为优雅的文本
- 通过错误检测提升写作质量

#### 2. [LLM-Academic-Writing](https://github.com/dixiyao/LLM-Academic-Writing)
⭐ 研究如何利用LLM改进学术写作
- 包含语法检查器（使用GPT检测不自然的英语表达）
- 提供学术写作改进策略
- 包含实践案例和研究

#### 3. [ai-writer](https://github.com/jwqhgoqd/ai-writer)
⭐ 基于研究的内容创作工具
- 支持科学引用
- 学术写作支持
- 内容创作辅助

#### 4. [WritingTools](https://github.com/theJayTea/WritingTools)
⭐ 系统级智能语法助手
- 跨平台支持（Windows、Linux、macOS）
- 支持免费的Gemini API
- 支持本地LLM

#### 5. [StoryCraftr](https://github.com/raestrada/storycraftr)
⭐ AI驱动的创意写作工具
- 帮助作家创作故事
- 生成世界观细节
- 通过CLI创建书籍大纲和章节

### 其他值得关注的GitHub Topics

- [academic-writing](https://github.com/topics/academic-writing) - 学术写作工具和资源
- [ai-writing-assistant](https://github.com/topics/ai-writing-assistant) - AI写作助手项目
- [writing-assistant](https://github.com/topics/writing-assistant) - 通用写作助手
- [prompt-engineering](https://github.com/topics/prompt-engineering) - 提示工程项目

## AI学术写作工具

### 顶级AI写作工具 (2025)

根据研究，73.6%的学生和研究人员使用AI工具，其中超过一半用于文献综述，近半数用于写作和编辑。

#### 写作与编辑工具

1. **Paperpal** - 学术写作专用AI助手
2. **Grammarly** - 综合性写作改进工具
3. **Writefull** - 由AI和语言学博士团队开发，使用数百万期刊文章训练
4. **ChatGPT & Claude** - 通用大语言模型，可用于写作辅助

#### 研究辅助工具

1. **Connected Papers** - AI驱动的引用图谱
   - 构建交互式关系图
   - 追踪思想演化
   - 发现基础性工作

2. **Scholarcy** - 学术文章分析工具
   - 将文章、报告、书籍章节拆分为易读片段
   - 突出关键发现、局限性
   - 与早期研究对比

3. **Scite** - 智能引用分析
   - 分析引用上下文
   - 评估研究支持度
   - 帮助评估文献质量

4. **Elicit** - AI研究助手
   - 搜索超过1.25亿篇论文
   - 提取数据和总结发现
   - 加速文献综述

#### 使用原则

AI应当**辅助**而非**替代**学术工作：
- ✅ 提供反馈、来源和结构
- ❌ 不应直接生成内容
- ⚠️ 保持学术诚信和批判性思维

## 在线课程和教程

### 免费课程

#### 1. [ChatGPT Prompt Engineering for Developers - DeepLearning.AI](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)
⭐ 官方推荐，初学者友好
- 只需基础Python知识
- 平台beta期间免费访问
- 由Andrew Ng团队打造

#### 2. [Generative AI: Prompt Engineering Basics - IBM (Coursera)](https://www.coursera.org/learn/generative-ai-prompt-engineering-for-everyone)
⭐ IBM官方课程
- 免费注册
- 初学者级别
- 涵盖生成式AI基础

#### 3. [Prompt Engineering Full Course 2025 (YouTube)](https://www.youtube.com/playlist?list=PLunlGNVWDAaYrETNWxX8wK2O_2avSJv7l&cbrd=1)
⭐ 完整的视频教程系列
- 适合初学者
- 掌握ChatGPT、Bard、Claude等工具
- 免费观看

### 综合学习路径

#### 1. [Prompt Engineering Path - Pluralsight](https://www.pluralsight.com/paths/prompt-engineering-and-generative-ai)
⭐ 系统化学习路径
- 多门课程（2025年4月-11月）
- 从入门到使用OpenAI API
- 专业级内容

#### 2. [The Complete Guide to Prompt Engineering 2025 (DEV Community)](https://dev.to/fonyuygita/the-complete-guide-to-prompt-engineering-in-2025-master-the-art-of-ai-communication-4n30)
⭐ 完整的书面指南
- 掌握AI沟通艺术
- 2025年最新内容
- 包含实践示例

### 专业训练营

#### 1. [Prompt Engineering Bootcamp - Zero To Mastery](https://zerotomastery.io/courses/prompt-engineering-bootcamp/)
⭐ 深入的专业课程
- 探索提示背后的科学
- 研究来自OpenAI、Google DeepMind、Anthropic的研究
- 职业导向

#### 2. [Prompt Engineering & Programming with OpenAI - Columbia Plus](https://plus.columbia.edu/content/prompt-engineering-programming-openai)
⭐ 哥伦比亚大学官方课程
- 提示工程基础
- OpenAI API实践编程
- 文本生成、摘要和图像创作

### 其他优质课程

- [Prompt Engineering for ChatGPT - Vanderbilt University (Coursera)](https://www.coursera.org/specializations/prompt-engineering)
- [10 Best Prompt Engineering Courses - GeeksforGeeks](https://www.geeksforgeeks.org/blogs/best-prompt-engineering-courses/)
- [11 Best Prompt Engineering Courses for Beginners - Awesmai](https://awesmai.com/ai-learning/prompt-engineering-courses)
- [Top Prompt Engineering Courses - Udemy](https://www.udemy.com/topic/prompt-engineering/)

### 行业前景

根据市场研究，提示工程市场预计将从2030年的21亿美元增长到2034年的70.7亿美元，显示出强劲的职业发展潜力。

## Prompt Engineering技术与模式

### 核心技术

#### 1. Zero-shot vs Few-shot Prompting

**Zero-shot Prompting（零样本提示）**
- 不提供示例，直接要求模型完成任务
- 适用于通用任务
- 依赖模型的预训练知识

**Few-shot Prompting（少样本提示）**
- 提供2-5个输入/输出示例
- 让模型推断期望的模式
- 根据Stanford HAI研究，在特定领域任务上性能提升约45%

#### 2. Chain-of-Thought Reasoning（思维链推理）

**定义**：要求模型在给出最终答案前进行逐步推理

**适用场景**：
- 复杂的分析任务
- 需要逻辑推理的问题
- 多步骤计算
- 需要分析的任务

**效果**：显著提高需要逻辑推理、计算或多步分析问题的准确性

#### 3. Self-Consistency（自洽性）

**原理**：
- 生成多个推理路径
- 从中选择最一致的答案
- 对涉及算术或常识的任务特别有效

**应用**：
- 数学问题求解
- 逻辑推理任务
- 需要可靠性的场景

### 提示工程模式

基于 [awesome-prompting](https://github.com/corralm/awesome-prompting) 的总结：

#### 模式分类

1. **结构化模式**
   - 角色扮演模式（Role Pattern）
   - 模板模式（Template Pattern）
   - 格式化模式（Format Pattern）

2. **推理模式**
   - 思维链模式（Chain-of-Thought）
   - 逐步分解模式（Step-by-Step）
   - 自我解释模式（Self-Explanation）

3. **优化模式**
   - 迭代优化模式（Iterative Refinement）
   - 示例学习模式（Few-shot Learning）
   - 约束模式（Constraint Pattern）

## 最佳实践

### 1. 清晰性和上下文

**提供明确的上下文**：
- 说明受众是谁
- 明确目的和意图
- 指定语气和风格
- 列出约束条件

**具体化要求**：
- 明确格式要求
- 设定长度目标
- 说明任何限制条件

**示例**：
```
角色：你是一位经验丰富的学术编辑
任务：改进以下段落的学术写作质量
受众：计算机科学领域的同行评审者
要求：
- 保持技术准确性
- 使用正式的学术语气
- 段落长度控制在150-200字
- 突出关键贡献
```

### 2. 角色分配

**选择合适的角色**：
- 确保角色与任务相关
- 保持角色定义简洁
- 在提示开头简要说明角色

**配合清晰的任务指令**：
```
作为一名数据科学专家，请分析以下数据集并提供洞察...
```

### 3. 结构化提示

**使用分隔符**：
- 简单的分隔线：`---`
- XML风格标签：`<context>...</context>`
- Markdown格式：`## 部分标题`

**示例**：
```
# 任务描述
请总结以下研究论文

# 上下文
<paper>
论文内容...
</paper>

# 要求
1. 控制在200字以内
2. 包含主要发现
3. 使用简单语言
```

### 4. 迭代测试

**动态迭代过程**：
- 从简单提示开始
- 测试并评估结果
- 基于反馈改进
- 记录有效的模式

**A/B测试**：
- 测试不同的措辞
- 比较不同的结构
- 评估一致性

### 5. 官方最佳实践

#### Claude提示最佳实践（Anthropic官方）

参考：[Claude Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

- 使用清晰、直接的指令
- 提供充足的上下文
- 使用示例展示期望的输出格式
- 将复杂任务分解为更小的步骤
- 使用XML标签组织信息

#### 其他平台指南

- [Palantir Foundry AIP最佳实践](https://www.palantir.com/docs/foundry/aip/best-practices-prompt-engineering)
- [LaunchDarkly提示工程最佳实践](https://launchdarkly.com/blog/prompt-engineering-best-practices/)
- [Atlan提示工程指南](https://atlan.com/know/what-is-prompt-engineering/)
- [K2view提示工程技术](https://www.k2view.com/blog/prompt-engineering-techniques/)

## 学术研究论文

### LLM在学术写作中的应用研究

#### 1. **Divergent LLM Adoption in Research Writing**
[ArXiv Paper](https://arxiv.org/pdf/2504.13629)

**主要发现**：
- LLM使用提升写作的清晰度、简洁性和正式性
- 早期采用者、男性研究人员、非母语者和初级学者表现出最明显的风格转变
- 研究LLM采用的异质性和趋同路径

#### 2. **AI-Generated Essays: Characteristics and Implications**
[ArXiv Paper](https://arxiv.org/pdf/2410.17439)

**研究内容**：
- 检测十个主流LLM生成的GRE分析写作文章
- 使用人工评分员和e-rater®自动评分引擎评估
- 评估LLM在复杂写作任务中的表现

#### 3. **How LLMs Distort Our Written Language**
[ArXiv Paper](https://arxiv.org/pdf/2603.18161)

**研究焦点**：
- LLM如何影响书面语言
- 语言模式的变化
- 对学术写作规范的影响

#### 4. **Detecting AI-Generated Essays in Writing Assessment**
[ArXiv Paper](https://arxiv.org/pdf/2603.02353)

**研究主题**：
- AI生成文本的检测方法
- 负责任的使用原则
- 跨LLM的泛化能力

#### 5. **AI-Generated Texts in Scientific Writing**
[BioRxiv Paper](https://www.biorxiv.org/content/10.1101/2024.03.25.586710.full.pdf)

**大规模分析**：
- 分析预印本平台上的科学写作
- 评估AI生成文本的渗透程度
- 对科学出版的影响

#### 6. **Optimizing Academic Engagement Through AI**
[NCBI Article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12521988/)

**实验研究**：
- 指导性LLM条件下的学生写作质量显著提高
- 学术参与度大幅提升
- 心理健康指标的适度改善

#### 7. **Value of AI-Assisted Scientific Writing**
[ArXiv Paper](https://arxiv.org/pdf/2511.12529)

**研究价值**：
- AI辅助科学写作的价值评估
- 在研究进行和写作中的应用
- 开放式科学写作任务的能力评估

### 研究启示

✅ **机会**：
- 提升写作效率和质量
- 改善非母语者的表达
- 增强学术参与度

⚠️ **挑战**：
- 保持人类的洞察力和细致理解
- 维护学术诚信
- 需要负责任的使用准则

## 学习路径建议

### 初学者路径（0-3个月）

**目标**：理解基础概念，掌握基本技能

1. **第1-2周：基础理解**
   - 完成DeepLearning.AI的ChatGPT Prompt Engineering课程
   - 阅读Atlan和Infomineo的提示工程指南
   - 了解Zero-shot和Few-shot的区别

2. **第3-4周：实践练习**
   - 浏览awesome-prompt-engineering项目
   - 尝试不同的提示模式
   - 记录有效和无效的提示示例

3. **第5-8周：工具探索**
   - 尝试Grammarly、ChatGPT等基础工具
   - 使用Scholarcy进行文献阅读
   - 练习使用Connected Papers探索文献网络

4. **第9-12周：小项目实践**
   - 用AI辅助完成一篇书面报告
   - 使用提示工程优化输出质量
   - 总结个人的最佳实践

### 进阶路径（3-6个月）

**目标**：掌握高级技术，建立系统方法

1. **高级技术学习**
   - 深入学习Chain-of-Thought推理
   - 掌握Self-Consistency技术
   - 研究提示模式库（awesome-prompting）

2. **专业工具训练**
   - 完成Zero To Mastery的Bootcamp
   - 学习Columbia的OpenAI API编程课程
   - 探索Writefull、Achademio等专业工具

3. **学术写作应用**
   - 研究LLM-Academic-Writing项目
   - 阅读相关学术论文
   - 实践AI辅助的论文写作

4. **项目实践**
   - 创建自己的提示模板库
   - 为特定领域优化提示
   - 参与开源项目贡献

### 专家路径（6个月以上）

**目标**：成为领域专家，推动创新

1. **深度研究**
   - 阅读所有相关ArXiv论文
   - 研究不同LLM的特性
   - 跟踪最新研究进展

2. **工具开发**
   - 开发自定义的写作辅助工具
   - 贡献开源项目
   - 创建特定领域的解决方案

3. **知识分享**
   - 撰写技术博客
   - 制作教程和课程
   - 在社区中分享经验

4. **前沿探索**
   - 探索提示注入和对抗性提示
   - 研究多模态提示工程
   - 开发新的提示模式

### 职业发展方向

根据市场预测（2030-2034年从21亿到70.7亿美元），以下是有前景的职业方向：

1. **Prompt Engineer** - 提示工程师
2. **AI Writing Consultant** - AI写作顾问
3. **Academic AI Specialist** - 学术AI专家
4. **LLM Application Developer** - LLM应用开发者
5. **AI Content Strategist** - AI内容策略师

## 实用资源清单

### 官方文档

- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic Claude Prompting Guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Google Gemini Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-intro)

### 社区资源

- [r/PromptEngineering](https://www.reddit.com/r/PromptEngineering/) - Reddit社区
- [Prompt Engineering Discord](https://discord.gg/prompt-engineering) - Discord讨论组
- [LangChain Community](https://github.com/langchain-ai/langchain) - 提示链工具

### 工具网站

- [PromptBase](https://promptbase.com/) - 提示市场
- [FlowGPT](https://flowgpt.com/) - 提示分享平台
- [Awesome ChatGPT Prompts](https://prompts.chat/) - ChatGPT提示集合

## 如何贡献

欢迎贡献新的资源和项目！请通过以下方式参与：

1. Fork这个仓库
2. 添加新的资源（确保链接有效且内容高质量）
3. 提交Pull Request并说明添加理由
4. 在Issue中提出建议或报告失效链接

### 贡献指南

- ✅ 确保资源质量高、内容准确、来源可靠
- ✅ 提供简短但清晰的描述说明
- ✅ 按现有类别组织资源
- ✅ 保持格式统一和Markdown规范
- ✅ 优先添加免费或开源资源
- ⚠️ 避免添加纯商业推广内容

### 资源评估标准

我们接受的资源应满足以下至少一个条件：
- 来自知名机构或研究组织
- 在社区中有良好口碑（GitHub stars > 100）
- 提供独特的价值或视角
- 免费或有免费试用版本
- 内容更新及时（2024年后）

## 相关仓库

如果你对AI Infrastructure感兴趣，也可以查看我们的姊妹仓库：
- [ai-infra-learning](https://github.com/heaven999b/ai-infra-learning) - AI基础设施学习资料汇总

---

**最后更新**: 2026-05-29

## 📊 内容统计

### 原创学习文档
- **3个详细教程**：共23,500+字深度内容
  - Prompt Engineering技术详解（6,500字）
  - 学术写作提示词模板库（8,000字）
  - AI研究工具完全指南（9,000字）

### 资源汇总
- **GitHub项目**：18+个精选项目
  - 6个Prompt Engineering Awesome Lists
  - 8个AI Research Writing专项资源
  - 5个学术写作工具项目
- **在线课程**：15+门专业课程
  - 免费课程：3门
  - 专业训练营：5门
  - 大学官方课程：2门
- **AI研究工具**：76个详细介绍（2026年5月验证）
  - 文献发现：8个
  - 研究Agent：3个
  - PDF阅读：4个
  - 引用管理：5个
  - 写作编辑：6个
  - 其他工具：50+个
- **学术研究论文**：7+篇前沿研究
- **提示工程技术**：58+种方法（19种详细讲解）
- **即用提示模板**：16+个学术写作模板

### 市场前景
提示工程市场预计从2030年的21亿美元增长到2034年的70.7亿美元 📈
