# AGENTS.md

给在本仓工作的 AI 编码代理的约束。人类读者先看 [README.md](README.md)。

## 这是什么仓

企企管理云「智元平台开发」方向的两个 Agent Skill。**技能正文就是产品**，`skills/` 下的 `.md` 直接被安装分发，没有构建、编译、测试步骤。

| 技能 | 职责 |
| --- | --- |
| `skills/qiqi-zhianyuan-dev/` | 前/后端脚本编写与排查：`SKILL.md`（路由 + 三条铁律 + 决策树 + A 级冲突）+ `references/`（9 份官方文档逐字切片 + 1 份手写 restapi 载荷）+ `notes.md`（三方分工、实测路径） |
| `skills/qiqi-delivery-docs/` | 交付两份文档的编排与校验：`SKILL.md`（顺序 + 四条红线）+ `templates/`（两份模板 + 两份检查清单）+ `references/` |

## 硬约束

1. **`skills/` 是唯一编辑入口。** `~/.agents/skills/` 下是安装产物（整目录复制），改了会被下次安装覆盖 —— 不要在那里修 bug。
2. **不引入第二副本。** 模板、检查清单、契约切片都只有 `skills/` 这一份；不要在仓库根或工作区重建 `templates/`、不要复制 `references/` 内容到 `SKILL.md` 里造成双源漂移。
3. **不加生成器/校验脚本/源文档。** README 已明确移除生成器与源文档指针（源文档《智元平台开发说明文档》不在仓内）。新增工具链请先确认是需求，而不是默认动作。
4. **不含本地相关内容。** 技能会被整目录复制到别人的机器上，任何只在你这台机器、你这个租户成立的路径、标识、地址、名称都不得写入 —— 详见下节 §技能中不得出现本地相关内容。
5. **跨仓引用只写技能名或乐享条目码**（如 `qiqi-product-knowledge`、`[PL-311]`），不写相对路径 —— 各仓独立演进，路径会断链。
6. **只产本地 `.md`。** `qiqi-delivery-docs` 不建飞书在线文档、不在方案里留在线链接（其红线第 4 条）。

## 技能中不得出现本地相关内容

**判据**：这条内容换一台机器、换一个租户、换一个人安装之后，是否还成立？只对某台机器/某个租户成立的，一律换成占位或通用表述。

### 禁止写入

| 类别 | 具体形态 | 处理 |
| --- | --- | --- |
| 本机绝对路径 | `C:\Users\<真实用户名>\…`、带盘符的项目目录、`/Users/xxx/…`、桌面/下载目录下的具体文件 | 改相对路径或 `.\<客户>\<期次>\…`；必须给的写成 `~/.agents/skills/…` 这类跨机器通用路径 |
| 个人与机器标识 | Windows 用户名、主机名、个人邮箱、飞书 `open_id`、`--profile <你的环境名>` 的真实值 | 改为 `<环境名>` 占位；确有必要时只写角色，不写人 |
| 客户与租户标识 | 客户/公司名、租户 ID、租户集群域名实例、租户自定义对象/字段/脚本名、记录 ID、真实业务数据 | 改占位：`<TID>`、`<集群域名>`、`<对象名>`、`<自定义单据A>`、`csFieldA`、`TestJsfA/B/C` |
| 内部环境地址 | 具体集群域名、内网 IP 与端口、带个人 token 的内部链接 | 改 `<集群域名>`；内部 wiki 链接只在确实需要时保留，并注明「需登录」 |
| 本机产物 | 本机安装目录、本地调试产物、只在本机存在的素材原件路径 | 不写路径，只写「原件不在本仓，需时按 §11.2 查在线原页」 |

### 允许保留

- **跨机器成立的环境说明**：`~/.agents/skills/`、`%USERPROFILE%`、`$env:TEMP` 的用法说明（安装位置对所有安装者一致）。
- **官方在线文档域名**：`front.openapi.77hub.com`、`openapi.77hub.com` —— 它们是契约来源，不是某台机器的地址。
- **官方切片里的原文**：`references/` 的逐字切片保留了官方示例中的脚本名/字段名（如 `ReimburseApperoveUser`），这类属官方原文，保留并在该处标注来源；**本仓新增的 📌 实测段落必须脱敏**。

### 提交前自查

```powershell
# 盘符路径、用户目录、内网集群、常见邮箱/凭据形态
# （盘符写法收紧了，避免把 http:// 里的 "p:/" 也算进来）
Get-ChildItem skills -Recurse -Include *.md, *.manifest |
  Select-String -Pattern '[A-Za-z]:\\[^\\/]|[A-Za-z]:/[A-Za-z]|/Users/|/home/|cn-[a-z]+-[0-9]|@[a-z0-9.-]+\.(com|cn|net)'

# 客户名与租户专属对象名（按当前接手的客户补关键词）
Get-ChildItem skills -Recurse -Include *.md |
  Select-String -Pattern '<客户名>|Cs[A-Z][A-Za-z]{2,}Dan|tenantId'
```

命中后逐条判断属上表哪一类：属「官方切片原文」的保留，其余改为占位。历史上有 `chore(security): 脱敏` 专门修正此类问题（见 `LICENSE` 第 3 条、`references/sources.md` 头部声明）。

## 知识与权威边界

改内容前先确认该由谁回答，不要把结论混写：

| 问题 | 权威源 |
| --- | --- |
| API 契约（函数名、参数、入口点）、开发方法论、交付文档模板 | 本仓 |
| 产品定义（数据项类型、预置规则、某能力哪期上线） | `qiqi-product-knowledge`（乐享「企企产品知识库」） |
| 租户事实（是否开通、字段真实 API 名、脚本实际内容与编译产物） | `qiqi-cli` 实测 |

冲突裁决：**实测 > 客开内部文档 🔒 > 在线文档 + 知识库（取发布日期较晚者）**。文档自相矛盾（`references/risk-control.md` §10.1 的 A1–A13）不得凭常识二选一，标注 `🔬 待实测` 并保留两种写法。

## 改 `references/` 时

它们是《智元平台开发说明文档》的逐字切片，头部带源行区间与 `sha256`：

- 怀疑契约过期：先按 `references/sources.md` §11.2 的 URL 核对在线原页，再改文件；不要凭记忆改写签名。
- 改完同步该文件头部 `sha256` 与 `slices.manifest`（仅作追溯，不阻断编辑）。
- `references/restapi-endpoints.md` 是唯一手写件，只收请求载荷与自查顺序；端点清单以乐享 `[PL-311]` 为准。
- 每条结论保留证据等级标记：⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档。

## 改 `SKILL.md` 时

先读该文件的「权威边界」与路由表，保持自洽：

- 路由表每一行都必须指向 `references/`（或 `templates/`）中真实存在的文件与章节号。
- 新增契约要点写进 `references/`，`SKILL.md` 只留导航与判据 —— 它常驻上下文，别把它写成手册。
- `qiqi-delivery-docs` 的编号承接、覆盖状态、流程与需求对齐，改完按 `references/check-rules.md` 自查。

## 验证与提交

无构建、无测试。提交前自查三点（README §提交前）：

1. `SKILL.md` 路由表与 `references/`、`templates/` 实际文件一一对应；
2. 两份交付文档的编号承接按 `check-rules.md` 核对；
3. 改动已推送 —— 未推送等于别人装到旧版。

提交信息用 Conventional Commits + 中文摘要，`scope` 用技能目录名：

```
docs(qiqi-zhianyuan-dev): 补充聚合查询 group by 用法
chore(security): 脱敏 qiqi-zhianyuan-dev 中的客户与租户标识
```

只在明确要求时提交；不要自行 `git commit` 或改 git 配置。

## 常用命令

```bash
npx --yes skills@latest add bug-yuan/qiqi-dev-skills -g -a universal -y   # 本地验证安装效果
npx --yes skills@latest ls -g --json                                      # 比对 skillFolderHash 查漂移
```
