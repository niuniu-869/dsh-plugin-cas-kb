# dsh-plugin-cas-kb

[English](README.md) | 中文

给 DeepSeek Harness 用的中国财会知识组合包。装上之后，agent 能按条取《企业会计准则》
《小企业会计准则》与税法的原文，并且 —— 更要紧的 —— 不会拿着真原文编出一个没有条款锚的结论。

数据来自[账面 Quaesto 开放知识库](https://open.accountingllm.site)：53 篇可寻址文书 ——
企业会计准则 43 篇（含被替代的历史版本共 59 个版本文本）、小企业会计准则及划型标准规定、
税法 8 部法律与实施条例 —— 合计 1832 条原文；其中 50 篇另带逐步挂条款锚的判断决策程序
（1681 步）。免注册、无鉴权、只读。

## 装上之后多了什么

**七个工具**（经 `@deepseek-ai/dsh-mcp-client` 注册，名字是 `mcp__quaesto_kb__*`）：

| 工具 | 回答什么 |
|---|---|
| `list_standards` | 库里有哪些文书，可按体系过滤（`CAS` / `ASSE` / `TAX`） |
| `search_kb` | 在原文条与判断步骤里全文检索（中文已做多级降级匹配） |
| `get_article` | 按准则号 + 条号取原文逐字文本 |
| `get_decision_procedure` | 这件事怎么一步步判，每步挂着原文条款锚 |
| `check_applicability` | 这家主体该执行哪套体系 —— 企业规模是**算出来**的，不是声明的 |
| `get_tax_treatment` | 税前扣除标准、税率与征收率、进项不得抵扣情形、小微优惠 |
| `get_tax_accounting_diff` | 同一事项会计与税法差在哪，属永久性还是暂时性差异 |

**一个 skill** —— `china-accounting-standards`。只挂工具是不够的：模型拿着真原文照样可能
给出没有锚的结论，那等于用知识库的可信度给幻觉背书。skill 把四条硬规矩交给模型：

1. 给不出逐字出处就不挂条款锚 —— 实务共识不是准则原话。
2. 判断层是 AI 生成的研究草案，未经注册会计师核定；原文层是官方发布的转录副本，两者引用分量不同。
3. 企业规模由 `(行业, 营业收入, 从业人员, 资产总额)` 算出，不能自己声明 —— 划型阈值按行业不同。
4. 税法公告层（L3）尚未收录；标 `l3_dependency` 的条目必须提示核对现行公告。

## 安装

```sh
dsh plugin --profile <name> add dsh-plugin-cas-kb
```

或直接从 git 装（建议锁 commit）：

```sh
dsh plugin --profile <name> add github:niuniu-869/dsh-plugin-cas-kb#<sha>
```

包内是纯 ESM，没有构建步骤，所以 git 安装不需要 `allowBuilds` 授权。

## 实测记录

`dsh --profile headless "业务招待费在企业所得税前能扣多少？给出条款依据。"`
—— 这次会话日志里真实的工具调用顺序：

```
1. skill                              {"name": "china-accounting-standards"}
2. mcp__quaesto_kb__list_standards    {"framework": "TAX"}
3. mcp__quaesto_kb__search_kb         {"q": "业务招待费 税前扣除"}
4. mcp__quaesto_kb__get_tax_treatment {"category": "税前扣除"}
5. mcp__quaesto_kb__get_tax_treatment {"id": "cit-deduct-entertainment"}
6. mcp__quaesto_kb__get_article       {"ref": "中华人民共和国企业所得税法实施条例", "article_no": 43}
```

回答逐字引了实施条例第四十三条，把「超支不得结转」标注为对条文的对比阅读而非条文原话，
指出差异性质为永久性，并提示「当年销售（营业）收入」的口径在公告层、本库尚未收录。

## 覆盖范围与已知缺口

- **原文层** —— 官方发布的转录副本（casc.org.cn、gov.cn、fgk.chinatax.gov.cn），带来源
  链接、抓取时间与内容校验值；历史版本单独保留，废止文书有明确标注。
- **判断层** —— 50 篇判断决策程序 / 1681 步，**全部 AI 生成、未经 CPA 复核**，每一篇在接口
  返回里都带着 `requires_human_confirmation` 标记。它们过了一组自动校验门（条号必须真实
  存在、每个数字必须在被引条文里逐字找得到、交叉引用必须能解析），这能挡住编造引用，
  但不等于专业意见。
- **不收录**：税法公告层（财税文件与税务总局公告 —— 大量现行优惠口径在这一层）、准则应用
  指南与实施问答、任何有著作权的出版物。准则解释只在判断步骤里被引用，尚未作为独立文书
  对外提供。

## 配置覆盖

两行都可以在你自己 profile 的 `cordis.patch.yml` 里按 `id` 覆盖，例如指向自建镜像。
注意 patch 是整段替换 `config` 而不是逐键合并，覆盖时要把需要的键写全：

```yaml
- id: quaesto-kb-mcp
  config:
    serverName: quaesto_kb
    transport: streamable-http
    url: https://your-mirror.example.com/mcp
    toolCallTimeoutMs: 30000
    failOnStartupError: false
```

`serverName` 同时出现在两行和 skill 正文里，改就要一起改，否则 skill 会教模型去调一个
不存在的工具。

## 数据与隐私

工具调用会发到 `api.accountingllm.site`，也就是你的查询内容会离开本机。服务端不要求账号、
不存用户身份，但会记录工具名、调用参数和按日轮换盐的 IP 哈希，用于用量统计与防滥用，
并按 IP 限流 120 次/分钟。插件本身不做任何额外遥测。

## 免责

原文层为转录副本，以财政部与国家税务总局官方发布为准；判断层为研究草案，未经注册会计师
核定，不构成会计或税务意见。

MIT 协议。[账面 Quaesto](https://open.accountingllm.site) —— 面向 AI Agent 的会计基础设施。
