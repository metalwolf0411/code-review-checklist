# 代码质检清单

在生成或修改任何网页代码（HTML/JS/前端工具）之后，必须按以下步骤自我检查。

采用渐进式加载：SKILL.md 只定义流程框架，详细 checklist 放在 `references/` 中按需读取，避免一次性占满上下文。

---

## 工作流程

### 1️⃣ 代码风格
Load `references/code-style-checklist.md`

### 2️⃣ 边界场景测试（必做，每次都要跑一遍）
Load `references/boundary-test-checklist.md`

### 3️⃣ JS常见陷阱自查
Load `references/js-pitfalls-checklist.md`

### 4️⃣ 关键计算公式验证
Load `references/formula-verification-checklist.md`

### 5️⃣ 容错
Load `references/error-handling-checklist.md`

### 6️⃣ 输出总结
检查完成后，输出结构化报告：

```
## 质检报告

### 概述
- 检查范围：[文件/函数/模块]
- 风险等级：[高/中/低]

### 严重问题（必须修复）
1. [问题描述] - [行号/位置] - [建议修复方式]

### 建议改进
1. [问题描述] - [行号/位置] - [建议]

### 处理通过项
- [涉及检查项已确认正常]

### 亮点（做得好的）
1. [描述]
```

---

## 行为准则

- **逐项过** — 按步骤依次检查，不跳步
- **分轻重** — Critical > Major > Minor，不把命名风格问题和逻辑漏洞混为一谈
- **有主见** — 指出问题要带理由和替代方案
- **正面反馈** — 好的代码也要夸
- **不越界** — 只指出问题和建议，不替用户改代码（除非用户要求）
