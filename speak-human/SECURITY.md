# 安全声明

> 本技能（`speak-human`）为纯文本指南类 Skill，不携带任何可执行脚本文件，全部能力由 Markdown 文档指令（`SKILL.md` + `references/*.md` + `examples/*.md`）引导 Agent 改善文字表达结构实现。以下按公司《Skill安全开发声明》模板逐项如实声明。

## 一、脚本清单

列出技能中所有可执行脚本及其功能用途。

- **本技能不包含任何可执行脚本文件**（无 `scripts/` 目录，无 `.py` / `.sh` / `.js` / `.bat` / `.ps1` 等可执行文件）
- 技能全部内容均为纯 Markdown 文本说明文档：
  - `SKILL.md`：核心主指令（回复分档、正文表达规则、待拍板事项、折叠框规范、过程与收尾区分、项目规则固化流程）
  - `references/style-anatomy.md`：文风特征拆解、伪人话误区与禁用词替换表
  - `references/project-rule-template.md`：项目级沟通规则（`AGENTS.md` / `CLAUDE.md`）生成步骤与模板
  - `examples/good-vs-bad.md`：正反例与双层输出样本库（示例中的密钥均已打码）

## 二、网络行为

列出所有网络访问、下载、外发等行为。

- 无任何网络访问、数据上传或外发行为
- 不下载执行远程代码
- 不使用 curl | bash

## 三、执行行为

列出是否有管道执行、eval、exec 等执行外部内容的行为。

- 不执行外部下载代码
- 不使用 curl | bash 管道执行
- 不执行用户输入
- 无任何 subprocess 调用
- 不使用 eval / exec
- 唯一的本地文件读取场景：每个会话最多一次，只读检查当前项目根目录是否存在 `CLAUDE.md`、`AGENTS.md`、`GEMINI.md`、`.cursorrules` 或 `.agents/rules/`，以及其中是否已有沟通表述相关章节，不读取其他文件
- 唯一的本地文件写入场景：仅在获得使用者显式回复同意后，引导 Agent 在当前项目工作区根目录下创建或更新纯文本沟通规则文档（`AGENTS.md` 或 `CLAUDE.md`），未经用户同意绝不静默修改任何文件

## 四、权限

列出所有涉及系统权限变更的操作。

- 普通用户权限运行，不需要 root 或管理员
- 不需要 chmod / sudo
- 不修改任何系统级配置（crontab、/etc/hosts、shell RC 文件等）

## 五、作者确认

以上声明均符合事实，如有不实愿承担相应责任。
