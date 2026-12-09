## 陌阡

十余年 Java / Python 后端，自由技术创业者。现在只做一件事：把 AI 智能体在垂直行业真正落地 —— 不是跑 Demo，而是企业敢用、能用、能持续用的那一段「最后一公里」。

北京 · [博客](https://www.51moqian.com) · [关于我](https://www.51moqian.com/about) · 公众号「陌阡的Agent笔记」

**从哪开始：** 想跑通一个 RAG → [售后知识助手](https://github.com/zhaoxuejie/moqian-rag-assistant)（Docker 一键）· 想学插件开发 → [在线教程](https://zhaoxuejie.github.io/dsh-plugin-learning-path/) · 想看完整产品代码 → [跨境客服智能体](https://github.com/zhaoxuejie/moqian-cbecom-assistant)

---

### 在做什么

企业不缺模型 API，卡在「敢不敢用」：业务知识怎么沉淀进系统、规则怎么变成智能体能执行的流程、出了异常谁兜底。这几年只做这一件事，并把过程摊开写下来。

- **业务知识进系统** —— 把散在老师傅脑子里的经验、手册与工单，拆成智能体能执行的流程与知识库
- **答案可核对** —— 检索 + 证据门 + 引用校验，每条结论点得回原文，资料里没有的就明说没有
- **异常有人兜底** —— 危险命令拦截、路径白名单、敏感文件黑名单、人工审批与审计留痕
- **流程不漂移** —— 文档闸门 + 增量任务卡 + 版本快照，把 AI 协作开发的流程锁死

### 精选开源

<table>
  <tr>
    <td width="44%" valign="top"><a href="https://github.com/zhaoxuejie/moqian-rag-assistant"><img src="assets/moqian-rag-assistant.svg" width="100%" alt="售后知识助手 moqian-rag-assistant"></a></td>
    <td valign="top"><b>售后知识助手</b><br>制造业设备售后问答。RAG 检索 + 证据门 + 引用校验，每条答案都能点回原文，资料里没有的就明说没有。<br>Docker 一键启动，自带 30 份演示语料。<br><a href="https://github.com/zhaoxuejie/moqian-rag-assistant">查看仓库 →</a></td>
  </tr>
  <tr>
    <td width="44%" valign="top"><a href="https://github.com/zhaoxuejie/moqian-cbecom-assistant"><img src="assets/moqian-cbecom-assistant.svg" width="100%" alt="跨境客服智能体 moqian-cbecom-assistant"></a></td>
    <td valign="top"><b>跨境客服智能体</b><br>跨境电商售前售后一体：RAG 引用问答、订单与物流工具调用、多语言回复，风险话术自动转人工。<br><a href="https://github.com/zhaoxuejie/moqian-cbecom-assistant">查看仓库 →</a></td>
  </tr>
  <tr>
    <td width="44%" valign="top"><a href="https://www.51bilitube.com"><img src="assets/moqian-bilitube.svg" width="100%" alt="B 站 AI 视频榜 moqian-bilitube"></a></td>
    <td valign="top"><b>B 站 AI 视频榜</b><br>从 3,652 个 AI 视频里筛出 1,360 个值得看的：分区×时长分位打分，再让模型读弹幕判断讲了什么。<br><a href="https://www.51bilitube.com">在线访问 →</a></td>
  </tr>
  <tr>
    <td width="44%" valign="top"><a href="https://github.com/zhaoxuejie/moqian-fin-lens"><img src="assets/moqian-fin-lens.svg" width="100%" alt="财报透视 moqian-fin-lens"></a></td>
    <td valign="top"><b>财报透视</b><br>A 股年报 PDF 一键解析成可核对的财务视图：三表、20 项核心指标、11 张趋势图，每个数字溯源到原文页码。<br><a href="https://github.com/zhaoxuejie/moqian-fin-lens">查看仓库 →</a></td>
  </tr>
  <tr>
    <td width="44%" valign="top"><a href="https://github.com/zhaoxuejie/moqian-wendy-translator"><img src="assets/moqian-wendy-translator.svg" width="100%" alt="温蒂英语 moqian-wendy-translator"></a></td>
    <td valign="top"><b>温蒂英语</b><br>给女儿做的英语学习应用：翻译、词典、单词本、AI 对话「小语」与单词游戏，支持语音输入与 OCR。<br><a href="https://github.com/zhaoxuejie/moqian-wendy-translator">查看仓库 →</a></td>
  </tr>
  <tr>
    <td width="44%" valign="top"><a href="https://zhaoxuejie.github.io/dsh-plugin-learning-path/"><img src="assets/dsh-plugin-learning-path.svg" width="100%" alt="插件开发教程 dsh-plugin-learning-path"></a></td>
    <td valign="top"><b>插件开发教程</b><br>DeepSeek Harness 插件开发在线教程：15 节课 + 4 个实战项目 + 发布课，纯静态单页，手机也能看。<br><a href="https://zhaoxuejie.github.io/dsh-plugin-learning-path/">在线学习 →</a></td>
  </tr>
</table>

其余 DSH 插件见 [moqian-dsh-plugin-list](https://github.com/zhaoxuejie/moqian-dsh-plugin-list)。协议：`moqian-rag-assistant`、`moqian-cbecom-assistant` 为 Apache-2.0，其余为 MIT。

### 推荐先读

- [Agent Harness 从零手写](https://www.51moqian.com/engineering/agent/agent-harness-from-scratch)
- [售后知识助手：RAG 落地全流程](https://www.51moqian.com/engineering/rag/rag-assistant)
- [财报透视：A 股年报 PDF 解析](https://www.51moqian.com/engineering/python-ai/fin-lens)
- [AI Agent 工程治理模板](https://www.51moqian.com/engineering/agent/ai-agent-governance-template)

### 技术栈

`Java` `Spring` `Python` `FastAPI` `Flask` `TypeScript` `Next.js` `PostgreSQL` `pgvector` `SQLite` `Docker` `LLM` `RAG` `Agent` `MCP`

### 找到我

- 博客：[www.51moqian.com](https://www.51moqian.com) —— 工程实战 / 学习笔记 / 行业前瞻 / GitHub 宝藏 / 浮生札记
- 公众号：陌阡的Agent笔记（[扫码关注](https://www.51moqian.com/wechat-qrcode.jpg)）
- 邮箱：见博客 [关于我](https://www.51moqian.com/about)
