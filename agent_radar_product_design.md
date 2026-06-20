# Agent Radar 产品设计文档

版本：v0.2
日期：2026-06-20
定位：Agent 应用工程师的个人资讯与项目消化助手

## 1. 产品概述

Agent Radar 是一个面向 Agent 应用工程师的本地 Web 工具。它每隔 6 小时自动从 GitHub、Hacker News、arXiv、RSS、人工策展 newsletter、awesome-* lists、MCP registry 等来源采集 Agent 工程生态和 AI 行业资讯,并通过多个 subagent 完成清洗、去重、分类、排序、结构化分析和摘要整理。

它的核心价值不是"帮你看到更多",而是"**agent 替你把每条内容读懂,替你把每个项目整理好**":
- 资讯:agent 替你做事实提取、工程影响分析、噪音过滤、可操作建议,而不是贴标题+链接。
- GitHub:agent 替你做 README 关键提取、集成物料生成、同类对比、工程评估,而不是贴 star+description。
- agent 做准备和分析,用户做试用和决策。agent 不替用户安装、运行、试跑项目。

一句话定义:

> Agent Radar 是一个每 6 小时更新的个人资讯与项目消化助手。它让 Agent 工程师少刷网页,但更重要的是,让每条被展示的内容都已经被 agent 充分分析过,而不只是被采集过来。

## 2. 设计原则

- **少而准**:每轮精选,不做无限信息流。
- **agent 替你消化**:每条内容必须经过 agent 结构化分析,不是原始来源的搬运。
- **agent 不替你试**:agent 准备物料和分析,用户决定是否试用。
- **可追溯**:所有分析必须能回到原始来源。
- **不替用户决策**:agent 给影响分析、给可操作建议,不给采用/放弃结论。
- **复用现有方案**:不自己从零做采集,优先接入已人工/半人工策展的源。
- **个人本地优先**:不做多用户、注册、协作、商业化。

## 3. 数据源

数据源分两类:**已策展源**(人工/半人工筛过,质量较高)和**原始源**(需要 agent 自己筛)。

### 3.1 已策展源(优先接入)

**资讯类**
- TLDR AI / Ben's Bites / The Rundown — 人工筛过的 AI 资讯 newsletter
- Hacker News API — 关键词过滤后
- Reddit r/LocalLLaMA, r/MachineLearning — 高质量讨论
- 官方博客 RSS:Anthropic / OpenAI / Google / Mistral / DeepSeek / Qwen
- awesome-* lists 的最近更新(awesome-ai-agents, awesome-llm-apps 等)

**GitHub 类**
- GitHub Trending(按语言/主题/时间窗口)
- GitHub Search API(关键词 + 最近 push 时间)
- MCP registry / awesome-mcp-servers
- awesome-claude-skills / awesome-agent-skills
- 用户自定义 watchlist(长期关注项目)

### 3.2 原始源(辅助)

- arXiv API(Agent / RAG / memory / tool use 相关)
- 官方文档 release notes(主要 SDK / framework)
- Hugging Face papers / models

### 3.3 不做的数据源

- X / Twitter(第一版不接,内容噪音大)
- 微信公众号(无可靠 API)
- YouTube transcript(投入产出比低)
- 自建爬虫平台

## 4. 两大核心页面

产品只有两个主页面:**资讯页** 和 **GitHub 页**。其他能力(配置、偏好记忆、Harness 查看)作为这两个页面的子模块或顶部下拉,不独立成页。

### 4.1 资讯页

资讯页是 AI 行业动向和 Agent 工程生态新闻的主页面。

页面目标:

> 用户打开后,看到的是 agent 已经消化过的资讯,而不是原始标题列表。每条资讯都说明:事实是什么、来源是什么、工程影响、噪音过滤、个人相关、可操作建议、相关链接。

#### 4.1.1 顶部状态栏

```text
最近扫描:18:00
下一次扫描:00:00
本轮新增:126
去重后:74
入选展示:18
采集失败源:1
[手动刷新] [查看本轮 pipeline]
```

#### 4.1.2 顶部信号条

参考资讯终端,展示主题热度信号。信号不是金融指数,而是按过去 24 小时事件数量、可信来源、讨论热度和用户关注匹配度计算的主题热度。

```text
模型/API        8.7  +12%  sparkline
Agent 产品      7.9  +6%   sparkline
开源模型        7.2  -3%   sparkline
平台/协议       6.8  +4%   sparkline
政策/安全       5.1  +1%   sparkline
```

#### 4.1.3 过滤器

```text
类型:全部 / 模型API / Agent产品 / 平台协议 / 开源模型 / 算力平台 / 政策安全 / 投融资
排序:相关 / 最新 / 热度 / 可信度
时间:6h / 24h / 7d / 30d
```

#### 4.1.4 资讯列表

两列卡片布局,左上优先展示本轮最重要事件。卡片高度允许不一致,保留资讯自然层次。

每张资讯卡的字段见 [5.1 资讯卡 schema](#51-资讯卡-schema)。

卡片交互:
- 点击进入详情(右侧大抽屉)
- 收藏 / 稍后读 / 隐藏 / 隐藏类似
- 加入长期关注
- 打开原文

#### 4.1.5 资讯详情(右侧大抽屉)

详情页结构:

```text
Header
- 类型图标 + 资讯详情
- 标题
- 一句话摘要
- 主题标签
- 来源、发布时间、采集时间
- 可信度、热度、相关性

Tabs
- 相关对象
- 摘要解读
- 相关方向
- 延伸阅读
- 事件进展
- 原始来源
```

各 Tab 内容见 [5.1 资讯卡 schema](#51-资讯卡-schema) 的详情扩展字段。

#### 4.1.6 阅读队列

按阅读状态和轻量标签聚合:

```text
优先看
正在升温
官方来源
关注项更新
稍后读
已收藏
```

### 4.2 GitHub 页

GitHub 页是开源项目发现和监控的主页面。

页面目标:

> 用户打开后,看到的是 agent 已经整理好的项目档案和集成物料,而不是 GitHub Trending 的简单镜像。每个推荐项目都说明:是什么、解决什么、怎么集成、与当前 stack 关系、最近变化、工程评估。

它和资讯页的区别:GitHub 页偏项目发现、趋势监控、已知项目更新;资讯页偏事件性新闻。

#### 4.2.1 顶部状态栏

```text
本轮 Rising:12
本轮 Watchlist 更新:5
最近扫描:18:00
下一次扫描:00:00
[手动刷新]
```

#### 4.2.2 核心视图

```text
Rising        — 最近快速升温的新项目
Watchlist     — 长期关注项目的重要更新
Known         — 高星知名项目档案
```

#### 4.2.3 过滤器

```text
类型:全部 / MCP Server / Skill / Agent Framework / Memory / Tool Use / Eval / Coding Agent / Browser Agent / RAG / Runtime
时间:24h / 7d / 30d
排序:相关 / 增长最快 / star 最高 / 最近更新
```

#### 4.2.4 GitHub 卡字段

见 [5.2 GitHub 卡 schema](#52-github-卡-schema)。

#### 4.2.5 GitHub 详情页

点击卡片进入详情页(独立页面或右侧大抽屉)。

```text
Header
- repo 名称
- stars / forks / license / language
- 24h / 7d / 30d 增长
- 用户状态(未看/已读/收藏/长期关注/隐藏)

Overview       — 是什么、解决什么、适合什么场景
Trend          — star 增长、热度来源、被哪些渠道提到
Engineering    — README 质量、examples、release 节奏、issue 响应、权限/安全/license 风险
Integration    — 集成物料(按项目类型,见 5.2)
Recent         — releases、important commits、important issues/PRs、discussion
Comparison     — 同类项目对比表
My Notes       — 已读/收藏/长期关注/隐藏、阅读备注
```

#### 4.2.6 阅读动作

- 打开 GitHub 原文
- 稍后读 / 收藏 / 加入长期关注 / 隐藏 / 隐藏类似
- 加入 Components(把项目沉淀到个人资料库)

## 5. Agent 分析契约

这是产品的核心。每条内容必须经过 agent 结构化分析,字段缺一不可。Harness 会校验这些字段,缺了就重跑。

### 5.1 资讯卡 schema

#### 5.1.1 列表卡字段(精简版,用于卡片渲染)

```text
title                资讯标题
type                 模型API / Agent产品 / 平台协议 / 开源模型 / 算力平台 / 政策安全 / 投融资
published_at         原始发布时间
fetched_at           本系统采集时间
one_line_summary     一句话摘要(agent 生成,非原文搬运)
engineering_impact    工程影响一句话(agent 生成)
related_directions   相关方向标签(Tool Use / Memory / MCP / Framework 等)
source_name          来源站点名
source_url           原始链接
reading_tags         阅读标签(官方来源/正在升温/可深挖/多源提及/待确认)
credibility          可信度分(0-1)
relevance            个人相关性分(0-1)
heat                 热度分(0-1)
```

#### 5.1.2 详情卡扩展字段

```text
facts                事实摘要 — 从原始来源提取,不是媒体转述
  - 事实是什么(已确认)
  - 事实是什么(仍待确认)

sources              原始来源列表
  - 官方发布链接
  - 媒体报道链接
  - 社区讨论链接
  - 是否多源交叉验证

engineering_impact_detail
  - 对选型的影响
  - 对 latency 的影响
  - 对工具调用的影响
  - 对 memory/context 设计的影响
  - 对成本的影响

noise_filter         噪音过滤
  - 哪些是营销话术
  - 哪些是已验证能力
  - 哪些是过度解读

personal_relevance   个人相关
  - 命中用户哪些关注点(MCP/memory/framework/tool use/...)
  - 是否影响用户当前 stack
  - 相关度评分依据

actionable           可操作建议
  - 应该升级 SDK?
  - 应该改 schema?
  - 应该评估替代方案?
  - 应该暂时无视?
  - 注意:agent 给建议,不给采用/放弃结论

related_objects      相关对象
  - 相关模型(GPT/Claude/Gemini/Qwen/DeepSeek 等)
  - 相关产品(ChatGPT Agent/Claude Code/Cursor/Devin 等)
  - 相关组件(MCP/tool calling/memory/eval/runtime)
  - 相关公司或开源项目

timeline             事件进展
  - 时间线
  - 官方发布
  - 社区讨论
  - 后续修正

extended_reading     延伸阅读
  - 官方发布
  - 深度报道
  - 社区讨论
  - 相关文档/release notes

ranking_explanation   排序解释
  - freshness_reason
  - trend_reason
  - credibility_reason
  - relevance_reason
```

#### 5.1.3 资讯 agent 输入输出契约

输入:
- 原始来源 URL / HTML / 正文
- 用户偏好记忆(关注点、stack、负偏好)
- 历史已采集内容(用于去重和事件聚类)

输出:
- 上述 schema 全部字段
- 缺字段则 harness 触发重跑

### 5.2 GitHub 卡 schema

#### 5.2.1 项目档案(通用字段)

```text
repo_full_name       owner/name
description          repo description
github_url
homepage_url
language
license
topics
stars
forks
open_issues
star_growth_24h
star_growth_7d
star_growth_30d
last_release_tag
last_release_at
last_commit_at
readme_quality       README 质量分(0-1)
example_quality      examples 质量分(0-1)
maintenance_score    维护活跃度分(0-1)
engineering_fit      工程契合度分(0-1,基于用户 stack)
tracking_status      unseen/saved/to_try/tried/tracking/ignored
first_seen_at
last_seen_at
```

#### 5.2.2 agent 生成的分析字段

```text
what_is              是什么(agent 一句话总结,非 README 搬运)
what_problem_solves  解决什么问题
fit_scenarios       适合什么场景
why_trending         为什么突然火 / 为什么重要(Rising 用)
engineering_review   工程评估
  - README 是否清楚
  - examples 是否可运行(基于文件结构判断,不实际运行)
  - release 节奏
  - issue 响应(关闭率、平均响应时间)
  - 权限/安全/license 风险
comparison           同类项目对比表
  - 同类项目列表
  - 各自 stars / 最近更新 / 主要差异 / 适用场景
stack_relation       与用户当前 stack 的关系
  - 命中用户哪些关注点
  - 是否替代用户现有方案
  - 是否补充用户现有方案
readme_key_sections  README 关键部分提取
  - 安装部分
  - 核心用法部分
  - 配置部分
  - 注意:提取关键部分,不是全文
best_example_file    examples/ 目录中最有用的文件标识
recent_changes       最近 3 个重要 commit/release 摘要
issue_health         issue 健康度
  - 关闭率
  - 平均响应时间
  - 活跃讨论数
```

#### 5.2.3 Integration 物料(按项目类型)

agent 替用户准备好的集成物料,用户自己复制粘贴试用。agent 不执行安装或运行。

**MCP Server 类**
```text
mcp_config_json     Claude Code / Cursor 的 MCP 配置 JSON(可直接粘贴)
  - 示例:
    {
      "mcpServers": {
        "example-mcp": {
          "command": "npx",
          "args": ["-y", "@example/mcp-server"],
          "env": { "API_KEY": "<your-key>" }
        }
      }
    }
tools_provided      该 MCP server 提供的工具能力列表
permissions_needed  需要的权限(token 范围、文件系统访问、网络访问)
safety_analysis    安全分析
  - 该 server 能访问什么
  - 风险点
  - 建议的最小权限配置
alternatives        同类替代 MCP server 列表
example_tool_call   示例 tool call(agent 生成,不执行)
```

**Skill 类**
```text
skill_install_path   建议安装路径(如 ~/.claude/skills/<skill-name>)
file_structure       skill 包含的文件结构(agent 从 repo 抽取)
  - SKILL.md
  - scripts/
  - examples/
example_invocation   示例调用方式(基于 SKILL.md 中的 frontmatter)
duplicate_check      与用户已装 skill 的重复检测
  - 用户已装 skill 列表(从本地扫描)
  - 重复项识别
  - 差异分析
compatibility        兼容性
  - Claude Code
  - Cursor
  - 其他
```

**Agent Framework / AI 项目类**
```text
install_command      安装命令(pip install / npm install / uv add 等)
minimal_snippet      最小集成代码片段(可粘贴,agent 生成,不执行)
  - 示例:
    from example_framework import Agent, tool

    @tool
    def search(query: str) -> str:
        ...

    agent = Agent(tools=[search])
    agent.run("...")
stack_comparison    与用户当前 stack 的对比
  - vs LangGraph
  - vs CrewAI
  - vs 自研
  - 主要差异点
production_readiness 生产就绪评估
  - 是否适合生产
  - 已知风险
  - 推荐使用场景
```

**通用类(所有 GitHub 项目)**
```text
readme_key_sections   见 5.2.2
best_example_file     见 5.2.2
recent_changes        见 5.2.2
issue_health          见 5.2.2
action_recommendation agent 给的可操作建议(看一眼 / 试一下 / 长期关注 / 暂时无视)
  - 注意:agent 给建议,不给采用/放弃结论
```

#### 5.2.4 Watchlist 更新卡字段(用于已知项目更新)

```text
repo_full_name
update_type          Release / Breaking Change / Major Feature / Security Fix / License Change / Roadmap / Important Issue / Important PR / Maintenance Risk
version_or_ref       版本号 / PR / issue
published_at
change_summary       变化摘要(agent 生成)
engineering_impact   工程影响(agent 生成,与资讯卡 engineering_impact 类似)
  - 是否影响用户当前 stack
  - 是否需要迁移
  - 是否需要升级
breaking_details     breaking change 详情(如果是)
migration_guide      迁移指南(从 release notes / discussion 提取)
related_directions
reading_tags
source_links         GitHub Release / changelog / migration guide / issue discussion
```

### 5.3 agent 分析的硬约束

1. **不能只贴原文**:每个字段必须是 agent 生成的分析或结构化提取,不能是原始 HTML/markdown 的搬运。
2. **必须保留来源**:所有分析必须能回到原始链接。
3. **必须区分事实与推断**:事实摘要要标注"已确认"和"待确认"。
4. **必须过滤噪音**:不能把营销话术当技术突破。
5. **不给采用/放弃结论**:agent 给影响分析、给可操作建议,不给"你应该用这个"或"你不应该用这个"。
6. **不执行**:agent 不安装、不运行、不试跑、不调用 MCP tool。agent 只准备物料和分析,用户做试用。

## 6. Harness

Harness 是 Agent Radar 的执行控制器。它的职责是约束 agent 按流程执行并产出 schema 合法的输出。它不是评测平台,不是回归系统,不是 golden set 管理器。

### 6.1 Harness 的四个职责

#### 6.1.1 工作流编排

保证每个 agent 按顺序执行,前一步输出喂给后一步。

```text
Collector → Cleaner → Dedup → Classifier → Component Extractor → Ranking → Analysis → Report
```

每个阶段的输入输出都有 schema,Harness 校验 schema 合法性。

#### 6.1.2 输出 schema 校验

每个 item 在每个阶段都必须产出符合 schema 的输出。缺字段或字段格式错误时:

- 第一次失败:重跑该 agent(最多 2 次)
- 重跑仍失败:降级处理(用规则兜底或标记为低质量)
- 降级仍失败:跳过该 item,记录到错误日志

校验范围:
- 资讯卡:见 5.1
- GitHub 卡:见 5.2
- 必填字段不能为空
- 分值字段必须在 0-1 范围
- 链接字段必须是合法 URL

#### 6.1.3 错误恢复

- 某个数据源失败:不影响其他源,记录失败原因,下一轮重试
- 某个 agent 失败:跳过该 item,不阻塞 pipeline
- LLM 调用失败:重试 + 降级模型
- 整轮 pipeline 失败:保留上一轮结果,不覆盖

#### 6.1.4 状态留存

每轮 pipeline 的输入、输出、中间状态都留快照:

```text
pipeline_run_id
started_at / finished_at
run_type: scheduled / manual / replay
source_stats       每个数据源的抓取状态
pipeline_config    本轮使用的配置
model_config       本轮使用的模型
prompt_versions    本轮使用的 prompt 版本
item_count         输入 item 数
deduped_count      去重后数
selected_count     入选展示数
errors             错误列表
intermediate_state 中间状态快照(用于调试)
```

### 6.2 Harness 不做的事

- 不做回归 eval set
- 不做 golden set 管理
- 不做 prompt/model A/B test
- 不做分类准确率/去重质量/摘要质量的多维评估
- 不做自动 eval case 生成
- 不做记忆污染检测

这些都是企业级 AI 系统的需求,个人工具不需要。

### 6.3 Harness 查看

在资讯页和 GitHub 页的顶部状态栏,可以打开本轮 pipeline 的查看面板:

```text
本轮 pipeline
- 各阶段输入输出
- 错误列表
- 重新跑某个阶段
- 回放本轮
```

不独立成页,作为顶部下拉或抽屉。

## 7. 偏好记忆

偏好记忆让系统从"定时资讯摘要器"变成"越来越懂我的助手"。简化版,只保留核心几类。

### 7.1 记忆类型

```text
Stable Preferences
长期稳定偏好,比如关注 MCP、skills、memory、agent framework。

Recent Interests
近期临时关注,比如最近两周重点看 browser agent。带过期时间。

Negative Preferences
不想看什么,比如纯营销、融资新闻、无代码论文。

Stack Memory
当前技术栈,比如 Python、TypeScript、LangGraph、MCP、OpenAI、Anthropic、SQLite、vector DB。

Interaction Memory
用户点击、收藏、隐藏、深挖、已读、加入长期关注的记录。

Report Style
用户喜欢的报告风格,比如中文、短摘要、保留来源、少行业八卦。
```

### 7.2 记忆写入规则

不是所有交互都立即写入长期记忆。分层写入:

| 用户行为 | 记忆动作 |
| --- | --- |
| 收藏 | 增强相关主题权重 |
| 深挖 | 增强相关主题和内容类型权重 |
| 加入长期关注 | 写入 stable preference 或 stack-adjacent interest |
| 隐藏 | 写入 negative preference candidate |
| 隐藏类似内容 | 写入 negative preference |
| 标记有用 | 增强来源、标签、排序模式 |
| 标记无用 | 降低来源、标签或模式权重 |
| 已读 | 写入 reading history |

长期记忆写入遵循:
- 多次重复信号才固化
- 明确用户指令优先级最高
- 短期行为先进入 recent interests
- 负反馈要谨慎泛化
- 可撤销、可编辑、可解释

### 7.3 记忆读取场景

偏好记忆在以下环节被调用:

- 采集前:扩展关键词,选择数据源
- 分类时:提高用户关心标签权重
- 排序时:计算个人相关性
- 报告时:选择用户最关心的角度
- 隐藏时:避免重复出现同类低价值内容

### 7.4 记忆结构草案

```yaml
preference_memory:
  stable_interests:
    - topic: "MCP servers"
      weight: 0.95
      evidence:
        - "user saved 8 MCP items"
        - "user deep-dived 3 MCP repos"
    - topic: "Agent memory frameworks"
      weight: 0.88

  recent_interests:
    - topic: "browser agents"
      weight: 0.82
      expires_at: "2026-07-04"

  negative_preferences:
    - pattern: "pure funding news without engineering impact"
      confidence: 0.86
    - pattern: "papers without code unless highly influential"
      confidence: 0.72

  stack:
    languages:
      - Python
      - TypeScript
    agent_frameworks:
      - LangGraph
      - custom agents
    protocols:
      - MCP
    priorities:
      - practical integration
      - production control
      - memory design

  report_style:
    language: "zh-CN"
    density: "high"
    prefer:
      - "engineering impact"
      - "action recommendation"
      - "source traceability"
    avoid:
      - "marketing tone"
      - "generic AI hype"
```

### 7.5 记忆治理

在设置面板(不独立成页)提供记忆管理:
- 查看系统记住了什么
- 编辑偏好
- 删除偏好
- 合并重复偏好
- 设置偏好过期时间
- 将近期兴趣提升为长期偏好
- 查看某条内容排序引用了哪些记忆

设计原则:
- 用户可见、可改、可删除
- 排序解释要能说明引用了哪些偏好
- 不把一次点击过度解释成长期偏好
- 负偏好需要更谨慎

## 8. Agent 分工

```text
Coordinator Agent
负责调度、任务拆分、状态管理、失败重试。

Source Collector Agents
从已策展源和原始源采集信息。第一版:
- GitHub Collector:Trending、Search、repo metadata、releases、commits、issues、PR、discussion
- HN Collector:API + 关键词过滤
- arXiv Collector:API + 关键词过滤
- RSS Collector:订阅的官方博客和 newsletter
- Awesome Lists Collector:跟踪 awesome-* lists 的最近更新
- MCP Registry Collector:跟踪 MCP registry 和 awesome-mcp-servers 更新

Cleaner Agent
清洗 HTML、正文、元数据、时间、作者、链接。

Dedup Agent
合并重复新闻、重复 repo、相似事件。

Classifier Agent
分类到 MCP、Skills、Framework、Memory、GitHub、Industry 等领域。

Component Extractor Agent
从内容中识别组件、项目、框架、工具、协议和能力。

Ranking Agent
计算新鲜度、趋势度、相关性、可信度和来源多样性等排序信号。

News Analysis Agent
对每条资讯做结构化分析,产出 5.1 schema 的全部字段。

GitHub Analysis Agent
对每个 GitHub 项目做结构化分析和物料准备,产出 5.2 schema 的全部字段。
按项目类型(MCP/Skill/Framework/其他)分别走不同的子流程。

Report Agent
生成 6 小时快报、早报、晚报、周报。

Preference Agent
根据用户反馈调整权重和排序策略。

Memory Agent
从用户行为中提取偏好候选,进行短期/长期/负偏好固化。
```

### 8.1 系统架构

```mermaid
flowchart LR
  UI["Web (News + GitHub)"] --> API["Backend API"]
  API --> DB["SQLite / Local DB"]
  Scheduler["Scheduler (6h)"] --> Coordinator["Coordinator Agent"]
  Coordinator --> Collectors["Collectors"]
  Collectors --> Raw["Raw Items"]
  Raw --> Pipeline["Clean / Dedup / Classify / Score"]
  Pipeline --> Analysis["News Analysis + GitHub Analysis"]
  Analysis --> DB
  DB --> Report["Report Agent"]
  Report --> DB
  DB --> Harness["Harness (workflow + schema validation)"]
  DB --> Memory["Preference Memory"]
  Memory --> Pipeline
  Memory --> Analysis
  Memory --> Report
  Harness --> Pipeline
  Harness --> Analysis
  Harness --> Report
  API --> Report
  UI --> Feedback["User Feedback"]
  Feedback --> API
  API --> Pref["Preference Model"]
  Pref --> Memory
```

## 9. 数据模型

### 9.1 Item(通用)

```text
id
type: news | repo | repo_update | paper | blog | component | release
title
summary
url
source
published_at
fetched_at
raw_content
language
authors
tags
radar_ids
cluster_id
scores
status
analysis_payload    完整的 agent 分析输出(对应 5.1 或 5.2 schema)
created_at
updated_at
```

### 9.2 GitHubRepo

```text
id
owner
name
full_name
description
github_url
homepage_url
language
license
topics
stars
forks
open_issues
star_growth_24h
star_growth_7d
star_growth_30d
last_release_tag
last_release_at
last_commit_at
readme_quality
example_quality
maintenance_score
engineering_fit_score
tracking_status: unseen | saved | to_try | tried | tracking | ignored
analysis_payload    见 5.2 schema
first_seen_at
last_seen_at
created_at
updated_at
```

### 9.3 Report

```text
id
report_type: six_hour | morning | evening | weekly
title
period_start
period_end
summary
sections
item_ids
created_at
```

### 9.4 Feedback

```text
id
item_id
action: useful | not_useful | save | ignore | deep_dive | track | tried | blacklist
note
created_at
```

### 9.5 Memory

```text
id
memory_type: stable_preference | recent_interest | negative_preference | stack | report_style
subject
content
weight
confidence
evidence
expires_at
created_at
updated_at
```

### 9.6 PipelineRun

```text
id
run_type: scheduled | manual | replay
started_at
finished_at
status
source_stats
pipeline_config
model_config
prompt_versions
item_count
selected_count
errors
intermediate_state
```

## 10. 排序信号

排序只用于减少浏览成本,不代表系统替用户做决策。

### 10.1 基础排序信号

| 信号 | 含义 |
| --- | --- |
| Freshness 新鲜度 | 最近 6-24 小时是否新出现或显著升温 |
| Trend 趋势度 | GitHub stars、讨论热度、多源出现、增长速度 |
| Relevance 个人相关性 | 是否匹配用户关注雷达、关键词和阅读偏好 |
| Credibility 可信度 | 来源质量、官方程度、交叉验证情况 |
| Source Diversity 来源多样性 | 是否被多个独立来源提到 |
| Maintenance 成熟度 | 项目维护、release、issue 响应、社区活跃度 |

### 10.2 排序公式

```text
display_score =
  relevance
  * freshness_factor
  * trend_factor
  * credibility_factor
  * source_diversity_factor
```

### 10.3 排序解释

每个排序信号都需要保存解释:

```text
ranking_signals:
  freshness: 0.92
  freshness_reason: "过去 6 小时首次出现,GitHub release 发布于今日"
  trend: 0.81
  trend_reason: "24h star 增长较快,并出现在 HN 讨论中"
  credibility: 0.84
  credibility_reason: "来源为 GitHub release 和 HN 讨论"
  relevance: 0.94
  relevance_reason: "匹配用户 MCP、Agent Framework、Tool Use 雷达"
```

### 10.4 轻量阅读标签

| 条件 | 阅读标签 |
| --- | --- |
| 高相关 + 高可信 | 优先看 |
| 高趋势 + 中相关 | 正在升温 |
| 高新鲜 + 低可信 | 待确认 |
| 多源重复出现 | 多源提及 |
| 官方发布 / release | 官方来源 |
| 长期关注项目更新 | 关注项更新 |
| 可能代表新方法/新范式 | SOTA 候选 |

## 11. 6 小时采集循环

每天执行 4 次:00:00 / 06:00 / 12:00 / 18:00。

每轮流程:

```mermaid
flowchart TD
  A["定时触发"] --> B["读取用户偏好记忆"]
  B --> C["多源采集(已策展源 + 原始源)"]
  C --> D["内容清洗"]
  D --> E["去重与事件聚类"]
  E --> F["分类到技术域"]
  F --> G["组件/新闻/项目结构化抽取"]
  G --> H["排序信号计算"]
  H --> I["News Analysis Agent + GitHub Analysis Agent"]
  I --> J["Harness schema 校验"]
  J --> K["生成卡片和快报"]
  K --> L["更新 Web(资讯页 + GitHub 页)"]
  L --> M["等待用户反馈"]
  M --> N["更新偏好记忆"]
```

## 12. 报告

报告作为资讯页和 GitHub 页之外的输出形态,用户可以从顶部菜单生成或定时推送。

### 12.1 报告类型

- 6 小时快报
- 早报(每日 08:30)
- 晚报(每日 20:30)
- 周报(周日 21:00)

### 12.2 6 小时快报结构

```text
过去 6 小时 Agent 技术与行业快报

1. 最强信号(3-5 条)
2. 资讯:新 MCP / Skills / Framework / Memory / 模型API / Agent 产品
3. GitHub:快速升温项目 + Watchlist 重要更新
4. SOTA 候选
5. 阅读队列
```

### 12.3 早报结构

```text
今日 Agent 开发者早报

1. 今天最值得浏览的 5 个信号
2. 新组件与新项目
3. GitHub 趋势项目
4. 模型/API/平台变化
5. 今日可深挖内容
```

### 12.4 晚报结构

```text
今日 Agent 生态晚报

1. 今日热点回顾
2. 趋势上升最快的方向
3. 今天发现的好项目
4. 行业新闻摘要
5. 明日继续观察
```

### 12.5 周报结构

```text
本周 Agent 生态与行业趋势

1. 本周最强信号
2. Agent 工程生态趋势
3. 行业平台变化
4. 长期关注项目更新
5. 下周观察清单
```

## 13. 本地配置

YAML 配置示例:

```yaml
profile:
  role: "Agent development engineer"
  languages:
    - Python
    - TypeScript
  stack:
    llm_providers:
      - OpenAI
      - Anthropic
      - Local LLM
    agent_frameworks:
      - LangGraph
      - custom agents
    memory:
      - vector_db
      - user_preference_memory
    tools:
      - MCP
      - browser
      - github
  interests:
    - MCP
    - agent skills
    - agent frameworks
    - memory frameworks
    - AI coding agents
    - evaluation
  avoid:
    - pure marketing
    - low quality repost
    - generic AI news

schedule:
  scan_interval_hours: 6
  morning_report: "08:30"
  evening_report: "20:30"
  weekly_report: "Sunday 21:00"

sources:
  curated:
    - tldr_ai
    - bens_bites
    - the_rundown
    - hackernews
    - reddit_localllama
    - reddit_machinelearning
    - anthropic_blog
    - openai_blog
    - google_ai_blog
    - mistral_blog
    - deepseek_blog
    - qwen_blog
    - awesome_ai_agents
    - awesome_llm_apps
    - mcp_registry
    - awesome_mcp_servers
    - awesome_claude_skills
  raw:
    - arxiv
    - github_trending
    - github_search
    - github_releases
    - github_issues
    - github_prs

github:
  watchlist:
    - "langchain-ai/langgraph"
    - "microsoft/autogen"
    - "crewAIInc/crewAI"
    - "All-Hands-AI/OpenHands"
  min_stars: 100
  min_24h_star_growth: 25
  tracked_topics:
    - agent
    - mcp
    - llm
    - ai-agent
    - coding-agent
    - browser-agent

llm:
  provider: "anthropic"
  model: "claude-sonnet-4-6"
  analysis_model: "claude-sonnet-4-6"
  fallback_model: "claude-haiku-4-5-20251001"
```

## 14. 产品气质

Agent Radar 应该像一个安静、专业、可靠的工程助手,而不是一个热闹的信息门户。

关键词:
- 低噪音
- 高相关
- agent 已消化
- 可追溯
- 可调整
- 不替用户决策

用户打开后,第一眼就应该知道:

1. 现在有什么新东西值得看,且每条都已被 agent 充分分析过。
2. 哪些 GitHub 项目正在升温,且每个都已有集成物料和工程评估。
3. 原始来源在哪里。
4. agent 给的可操作建议是什么(但不替用户做采用决策)。

## 15. 后续路线

### Phase 1:基础闭环
- 资讯页 + GitHub 页两个主页面
- 已策展源 + 原始源接入
- News Analysis Agent + GitHub Analysis Agent
- Harness 工作流 + schema 校验
- 6 小时快报
- 基础偏好记忆(稳定兴趣 + 近期兴趣 + 负偏好 + stack)
- 收藏 / 隐藏 / 稍后读 / 长期关注

### Phase 2:GitHub 深化
- GitHub 项目详情页(Overview / Trend / Engineering / Integration / Recent / Comparison)
- Watchlist 更新摘要
- MCP server 安全与权限分析
- Agent framework 资料对比
- 同类项目对比表
- skill 重复检测(扫描本地已装 skill)

### Phase 3:偏好记忆增强
- 反馈驱动排序
- 来源质量学习
- 关键词权重学习
- 短期兴趣自动过期
- 长期偏好合并
- 负偏好治理

### Phase 4:报告与导出
- 早报 / 晚报 / 周报
- Markdown 导出
- 报告中 item 一键加入收藏/长期关注

## 16. 最小可用体验

最小可用体验可以定义为:

> 用户配置自己关注的 Agent 技术方向后,系统每 6 小时自动采集并筛选已策展源和原始源,每条资讯都经过 News Analysis Agent 生成事实/来源/工程影响/噪音过滤/可操作建议,每个 GitHub 项目都经过 GitHub Analysis Agent 生成项目档案/集成物料/同类对比/工程评估。用户打开资讯页和 GitHub 页,看到的是 agent 已消化的内容,而不是原始标题和链接列表。

只要这个体验成立,产品就有继续演进价值。
