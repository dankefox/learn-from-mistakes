# 在错误中成长

**教你的AI编程助手学会反思。**

我们每个人都是在犯错中成长的——你的AI编程助手也可以。

这篇教程会教你搭建一套"反思钩子"系统：一条轻量级的流水线，能捕捉编码过程中的失误，把它们提炼成可复用的经验，在你的AI助手下次要犯同样错误之前，轻轻提醒它一句。

不需要硬编码规则，不需要死板的护栏。只需要一个能跟你一起成长的系统。

## 问题在哪？

AI编程助手很强大，但它们记不住昨天的教训。每次对话都是从零开始。这意味着：

- 同一个 bug 模式反复出现
- 代码审查的反馈在对话结束后就丢了
- 你的助手总是在同一个项目特有的坑上栽跟头

## 解决方案：五层反思架构

与其写几百条死规则，不如让系统自己学：

### 第一层：证据收集
捕捉真实发生的事情——失败的测试、被撤回的修改、审查意见。不是聊天记录，不是完整对话。只记录"这里出了问题"的具体证据。

### 第二层：候选提取
用语言模型把证据提炼成候选经验。这些是草稿，不是定论——它们先进入待审池，而不是直接生效。

### 第三层：质量关卡
自动过滤掉噪音：
- 触发词太模糊（`if`、`return`、`app`）
- 占位符式的经验（"在这里补上具体修复方案"）
- 跟现有规则重复的条目
- 模型名称造成的误匹配

这一层应该是确定性的代码逻辑，不要再套一层模型调用。

### 第四层：人工审核
由人类（就是你！）来决定哪些候选经验真的有用。候选项静静地躺在队列里，等待你的审批。只有被提升的经验才会影响助手的行为。

```bash
python hooks/lesson_review.py list
python hooks/lesson_review.py promote <id>
python hooks/lesson_review.py reject <id>
```

### 第五层：编辑校验
当你的助手修改代码时，一个后置钩子会把 diff 跟你审核通过的经验做比对。先从警告开始，等信心建立起来了再升级为阻断。

## 快速上手

### 最小目录结构

```text
reflection-hook/
  hooks/
    validate_edit.py          # 检查 diff 是否触发经验规则
    review_to_candidate.py    # 从审查中提取候选经验
    lesson_quality.py         # 质量关卡过滤器
    edit_reversal_logger.py   # 可选：追踪快速撤回
  data/
    lessons.json              # 审核通过的规则（人工批准）
    lesson_candidates.json    # 候选池（等待审核）
  tests/
    test_validate_edit.py
    test_lesson_quality.py
```

### 数据格式

**审核通过的经验**（正式规则）：
```json
{
  "lessons": [
    {
      "scope": "*.py",
      "triggers": ["unsafe_pattern("],
      "lesson": "Use safe_pattern() instead — unsafe_pattern() skips input validation.",
      "weight": 3,
      "source": "human_review",
      "created": "2026-07-01",
      "hits": 0
    }
  ]
}
```

**候选经验**（等待审核）：
```json
{
  "review:unsafe_pattern(:*.py": {
    "source": "review",
    "scope": "*.py",
    "trigger": "unsafe_pattern(",
    "lesson": "Use safe_pattern() instead of unsafe_pattern().",
    "hits": 1,
    "auto_score": 8,
    "auto_verdict": "recommended"
  }
}
```

### 一步一步来

**从小处着手。** 不要第一天就把整条流水线全接上。

1. **第一周：只写手动经验。** 把你心里最清楚的3-5条规则写下来。让 `validate_edit.py` 跑起来，先只出警告，不阻断。

2. **第二周：加上候选提取。** 把 `review_to_candidate.py` 接到你的审查日志上。让候选经验慢慢积累。先别急着提升——只是观察。

3. **第三周：质量关卡 + 首批提升。** 打开质量过滤器。审查活下来的候选项。把真正有用的提升为正式规则。

4. **持续迭代：让它自己长。** 系统会越用越聪明。更多审查 → 更多候选 → 更多正式经验 → 更少重复犯错。

## 钩子注册

注册你的钩子，让它们在每次编辑后自动运行。具体配置取决于你的 agent 运行时，但模式是通用的：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {"type": "command", "command": "python hooks/validate_edit.py"},
          {"type": "command", "command": "python hooks/edit_reversal_logger.py"}
        ]
      }
    ]
  }
}
```

小贴士：
- `validate_edit.py` 可以在高严重度匹配时阻断操作
- `edit_reversal_logger.py` 必须故障放行——永远不要因为日志记录而阻塞正常工作
- 分析脚本用定时任务或手动跑，不要挂在每次编辑上

## 常见踩坑

| 坑 | 会怎样 | 怎么修 |
|-----|--------|--------|
| 把思维链当 JSON 解析 | `json.loads` 在推理 token 上直接崩 | 结构化请求时关闭 thinking；只解析 `content` |
| 贪婪正则提取 JSON | `[P0]` 或 markdown 被吞进你的 JSON | 用 `JSONDecoder.raw_decode` 代替 |
| API 失败时仍推进游标 | 审查丢失，再也不会重试 | 只在成功时才推进游标 |
| 自动提升候选项 | 钩子变得很吵，到处是误报 | 提升操作必须经过人工审核 |
| 触发词太宽泛 | `return`、`if`、`app` 什么都匹配 | 最小长度 + 黑名单 + 作用域限制 |

## 隐私与安全

这些是底线，没得商量：

- **永远不要提交 API 密钥。** 用环境变量或 `.env` 文件（加到 gitignore 里）。
- **永远不要记录完整的聊天记录。** 证据应该是最小化的、有明确范围的。
- **未经同意，永远不要把私有代码发给第三方模型。**
- **默认走演练模式。** 写入候选/经验文件应该需要显式的标志。
- **提升前先备份。** 每次往 `lessons.json` 里提升新规则，都应该先创建备份。

## 设计哲学

这套系统的目标不是让你的AI助手变得完美，而是让它变成**你的**。

每个项目都有自己的怪癖、约定和血泪教训。反思钩子系统把这些教训变成持久的东西——不是锁在明天就消失的聊天记录里，而是编码成活的规则，跟你的代码库一起成长。

从你已经知道的开始。让系统帮你发现你还不知道的。在任何东西变成规则之前，先审查它。

**你的助手不需要完美。它只需要不再犯同样的错误就好。**

---

由 [dankefox](https://github.com/dankefox) 用爱搭建——一只学会在错误中成长的狐狸。🦊
