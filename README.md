# qiqi-dev-skills

企企管理云**智元平台开发**方向的两个 Agent Skill：

- `qiqi-zhianyuan-dev` —— 写 Form / List / VPage / JSF 脚本、排查「不生效 / 报错 / 行为不符」
- `qiqi-delivery-docs` —— 生成与校验交付两份文档（需求文档 / 解决方案）

> **内部资料，禁止外发。** 本仓含企企官方文档切片与客户租户名称，仅限上海交付团队内部使用。
> 详见 [LICENSE](LICENSE)。

## 受众

| 角色 | 是否用本仓 |
| --- | --- |
| 智元平台开发（写脚本、做扩展、交付文档） | ✅ |
| 纯实施（配置、培训、跑数） | ❌ 只用 `qiqi-product-knowledge` + `qiqi-cli` |

## 装之前：本仓不是自足的

两个技能都会在运行中路由到**其他仓**的技能。只装本仓，路由会指向不存在的技能——
**不会报错，只会让模型悄悄瞎猜**。所以先装这三件：

| 前置技能 | 在哪 | 为什么必须 |
| --- | --- | --- |
| `qiqi-product-knowledge` | `bug-yuan/qiqi-skills` | 两个技能查产品定义（字段类型、预置规则、哪期上线）都路由到它 |
| `qiqi-cli` | gitee `qiqihub/cli-skills` | 租户事实（是否开通、字段真实 API 名、脚本实际内容）只能实测 |
| `qiqi-business-foundations` | gitee `qiqihub/cli-skills` | 业务口径兜底，`qiqi-cli` 的问题常需要它一起看 |

> ⚠️ 该仓原名为 `bug-yuan/qiqi-product-knowledge`，现为 `bug-yuan/qiqi-skills`，且**同仓还装了
> `qiqi-graphql`**。所以装它时必须用 `-s qiqi-product-knowledge` 点名，否则会连 `qiqi-graphql`
> 一起装进来（那个还要连公司 VPN 才能用）。**技能名没变，变的只是仓库路径。**
>
> ```bash
> npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-product-knowledge -y
> ```

## 安装

需要 Node.js 22.20+ 与 `npx`。

```bash
# 先看仓里有什么，不安装
npx --yes skills@latest add bug-yuan/qiqi-dev-skills -l

# 全装（推荐）
npx --yes skills@latest add bug-yuan/qiqi-dev-skills -g -a universal -y

# 只装一个
npx --yes skills@latest add bug-yuan/qiqi-dev-skills -g -a universal -s qiqi-zhianyuan-dev -y
```

> ⚠️ **不要省略 `-a universal`。** 不加 `-a` 时 CLI 会按 `--yes` 默认装到它认识的**所有** Agent，
> 在用户目录下铺几十个 `.xxx` 文件夹。`-a universal` 只落 `~/.agents/skills/` 这一份。

### 装到哪、怎么生效

1. 文件落到 `~/.agents/skills/<技能名>/`（Windows：`%USERPROFILE%\.agents\skills\`）。
2. WorkBuddy 实际读取的是 `~/.workbuddy/skills/`，需有一条指向上面的软链：
   ```powershell
   New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.workbuddy\skills\qiqi-zhianyuan-dev" `
            -Target "$env:USERPROFILE\.agents\skills\qiqi-zhianyuan-dev"
   ```
   （`qiqi-delivery-docs` 同理。CLI 不认识 `workbuddy` 这个目标，这一步没有命令可代劳。）
3. **重启或刷新 Agent 会话**——技能清单在会话启动时组装，不重启读不到。

### 升级与卸载

安装是**复制**不是软链，改仓库不会自动生效：

```bash
npx --yes skills@latest update qiqi-zhianyuan-dev -g -y     # 单个升级
npx --yes skills@latest add bug-yuan/qiqi-dev-skills -g -a universal -y   # 全量覆盖
npx --yes skills@latest remove qiqi-delivery-docs -g -y     # 卸载
npx --yes skills@latest ls -g --json                        # 看已装清单与来源
```

CLI 没有版本/分支参数，装的是默认分支最新提交。团队一致性靠主分支纪律，
漂移靠 `ls -g --json` 里的 `skillFolderHash` 比对。

## 结构

```
qiqi-dev-skills/
├─ skills/
│  ├─ qiqi-delivery-docs/           # 模板正文在这里，工作区不留副本
│  │  ├─ SKILL.md                   # 编排层：顺序、编号、检查点、四条红线
│  │  ├─ templates/                 # 需求文档 / 解决方案模板 + 两份交付前检查清单
│  │  └─ references/                # mermaid 写法、跨文档校验规则
│  └─ qiqi-zhianyuan-dev/
│     ├─ SKILL.md                   # 常驻：路由 + 铁律 + 决策树 + 挂载点 + A 级冲突
│     ├─ notes.md                   # 按需：三方分工、实测路径、已知限制
│     ├─ references/                # 9 份官方文档逐字快照 + 1 份手写 restapi 载荷
│     └─ slices.manifest            # 追溯：各片源在源文档中的行区间与生成时 sha256
```

`skills/` 下两个目录就是全部内容：`skills add` 是整目录复制，所以本仓只放技能本体，
不含生成器、校验脚本或源文档指针。

## 维护

**本仓是这两个技能的唯一编辑入口。** `~/.agents/skills/` 下是安装产物，改了会被下次安装覆盖；
改完不推送，别人装到的仍是旧版。

### 改 `references/`

9 份逐字快照 + 1 份手写件，**都可直接编辑**。本仓已移除生成器、校验脚本与源文档指针，
提交推送即生效，安装方 `npx skills add` 拿到的新版不需要任何构建步骤。

- 怀疑某条契约过期：先按 `skills/qiqi-zhianyuan-dev/references/sources.md` §11.2 的 URL 核对在线原页，再改对应文件。
- 改完按需同步该文件头部 `sha256` 与 `slices.manifest`（仅作追溯，不构成编辑约束）。
- `references/restapi-endpoints.md` 是手写件，只收 `restapi` 请求载荷与自查顺序；**端点清单以乐享 `[PL-311]` 为准**（客开素材 `企企restapi.xlsx` 原件不在本仓）。

源文档《智元平台开发说明文档》（10,829 行）与抓取素材都不在仓内，也不随技能分发。

### 改 `SKILL.md` / `templates/`

直接改，改完按 `qiqi-delivery-docs/references/check-rules.md` 自查跨文档一致性。
模板即技能文件，**没有第二处副本**，不要在工作区重建模板目录。

### 提交前

无需构建或校验命令。自查三点：`SKILL.md` 的路由表与 `references/` 实际文件一一对应；
两份交付文档的编号承接按 `check-rules.md` 核对；改动已推送（未推送 = 别人装到旧版）。

## 与 `qiqi-product-knowledge` 的关系

| 问题 | 去哪 |
| --- | --- |
| API 契约、开发方法论、交付文档模板 | **本仓** |
| 产品定义（字段类型、预置规则、某能力哪年上线） | `qiqi-product-knowledge`（乐享「企企产品知识库」） |
| 租户事实（是否开通智元、字段真实 API 名、脚本实际内容） | `qiqi-cli` 实测 |

冲突裁决：**实测 > 客开内部文档 > 在线文档 + 知识库（取发布日期较晚者）**。

两个仓**独立演进**：`qiqi-product-knowledge`（仓 `bug-yuan/qiqi-skills`）跟乐享迭代，本仓跟官方文档版本。跨仓引用只走
「乐享条目码 + 内联标题」和「技能名」，不写相对路径，所以任何一边独立升级都不会断链。
