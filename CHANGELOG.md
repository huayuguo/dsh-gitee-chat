# 更新日志

本文件记录 dsh-gitee-chat 的版本变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)；日期为本地（Asia/Shanghai）日期。

## [0.5.8] - 2026-12-28

**适配 DSH 0.4.0-rc.1**。DSH 0.4 移除了 workflow / Ralph 工具与 workflowEngine 服务，
工作区改由「环境」持有目录（`Workspace.path` 移除），Cordis 跟到 4.3；本版把版本声明、
开发依赖、preset 与运行期调用点一起跟到 0.4，**不再支持 0.3.x 及更早宿主**
（仓库政策：跟随最新 DSH）。

### 变更

- `engines.dsh` → `^0.4.0-rc.1`（Node 要求不变：`^24.22.3 || >=26.13.1`）；
  `@deepseek-ai/dsh-*` 的 peer/dev 依赖全部跟到 `0.4.0-rc.1`，
  `@deepseek-ai/cordis` 跟到 4.3.0，`cordis-plugin-include` / `cordis-plugin-loader` 跟到 1.3.0。
- `presets/gitee.patch.yml` 跟着 DSH 0.3.0-rc.3 的 workflow/Ralph 移除：删掉已不存在的
  `dsh-workflow-ptc`、`dsh-tool-workflow`、`dsh-tool-ralph` 三行和只服务它们的
  `workflowEngine` 隔离分组；委派工具行改为直接挂在 preset 下（同 0.4 standard preset）。

### 修复

- `listSessions` 解析工作区目录改用 `workspaceRegistry.environments.mainDirectory(defaultEnvironmentId)`
  （DSH 0.4 移除了 `Workspace.path`），会话投递清单的工作区名不再丢失。
- 冒烟脚本的 Node 要求提示同步到「DSH 0.4 宿主」。

### 兼容性

- 支持范围：DSH `^0.4.0-rc.1`（0.4.x），Node `^24.22.3 || >=26.13.1`；不兼容 0.3.x 及更早。
- 旧发布版 0.5.7（npm）仍针对 DSH `^0.3.0-rc.1`，需继续用 0.3 宿主者留在 0.5.7。

## [0.5.7] - 2026-12-15

**适配 DSH 0.3.0-rc.1**。DSH 0.3 要求 Node 24.22.3+、客户端切到 React 19、
工具执行契约改为批量、WebServer 路由默认要求鉴权；本版把版本声明、开发依赖与
运行期调用点一起跟到 0.3，**不再支持 0.2.x 宿主**（仓库政策：跟随最新 DSH）。

### 变更

- `engines.dsh` → `^0.3.0-rc.1`、`engines.node` → `^24.22.3 || >=26.13.1`（与宿主一致）；
  CI 矩阵与发布工作流的 Node 从 22 提到 `^24.22.3`。
- `@deepseek-ai/dsh-*` 的 peer/dev 依赖全部跟到 `0.3.0-rc.1`，`@deepseek-ai/cordis` 跟到 4.2.0；
  移除宿主已删除的 `@deepseek-ai/dsh-invariants`，补齐 `dsh-attachment`、`dsh-session-data`、
  `dsh-client-ui-renderer`、`dsh-error`、`dsh-host-webserver` 的精确镜像。
- React 19：devDependencies 的 `react`/`react-dom` 钉 19.3.1、`@types/react(-dom)` 用 `~19.3`，
  peerDependencies 的 React 要求收紧为 `^19.3.1`；客户端 esbuild 构建保持 external。
- `presets/gitee.patch.yml` 跟 0.3 的 `tool-subagent` 配置键：`modelSelectionSettings` → `modelSelection`，
  删除已移除的 `backgroundMode`（0.3 下被静默忽略，模型选择会无声关闭）。

### 修复

- 无进程级直连 MCP 客户端时的文档取数降级路径改用 0.3 的 `tools.execute` 批量契约
  （`calls` → `results`），旧单调用形状在 0.3 已不存在。
- `session/disposed` 监听改为单参（0.3 只传 session）；`webServer.register` 显式声明
  `auth: 'required'`（0.3 默认已是 required，写明避免依赖默认值）。
- 冒烟增加 `engines.node` 断言，防止版本声明再次漂移。

### 兼容性

- 支持范围：DSH `^0.3.0-rc.1`（0.3.x），Node `^24.22.3 || >=26.13.1`；不兼容 0.2.x。
- 旧发布版 0.5.6（npm）仍针对 DSH `^0.2.0-rc.2`，需继续用旧宿主者留在 0.5.6。

## [0.5.6] - 2026-11-10

**桌面版修复：拉起子智能体失败**。0.5.5 在桌面版（应用内置 DSH）上报
「拉起子智能体失败：Cannot read properties of undefined (reading 'id')」，AI 审核与 AI 起草两条链路都不可用。

### 修复

- **`startActivation` 的参数形状**：DSH 0.2.2-rc.1 有两个构建 —— 桌面版（应用内置 `app.asar`）把
  spec 拍平成 `{ parent, prompt, … }`，全局 CLI 版用嵌套的 `{ request: { parent, prompt, … } }`。
  插件原来只给嵌套形状，桌面版读 `spec.parent.id` 时 `parent` 是 `undefined`，于是抛 TypeError。
  现在两种形状同时给（两个构建都不校验未知键），谁认哪个都能跑。
- **错误提示**：形状不匹配时不再让人去猜「是不是会话关了」，直接说明宿主与插件的接口形状不一致。

### 安全与权限

- **AI 审核子智能体真的只读**：子智能体继承所选主会话的完整工具集，此前「只读」只写在 prompt 里，
  实测两个审核子智能体自己调了 `comment_enterprise_pull`，往真实 PR 贴了结论。现在插件在
  `prSubagent` 拉起后登记 childId，全局门禁对它只放行只读工具（读文件 / 搜代码 / `list_*` `get_*`
  这类 MCP 读接口），`comment_*`、`merge_*`、`review_*`、`test_*`、写文件、跑命令一律硬拒绝。
- **token 文件按 0o600 落盘**：`~/.dsh/.gitee-chat/token` 是整家企业的凭证，同机其他用户不该能读；
  Windows 上 `mode` 被忽略，Linux/mac 生效（与同仓 `localSettings` / `snapshotStore` 同口径）。
- **切企业 / 换 token 后立刻清读缓存**：读缓存的键没有企业维度，原来切企业后最多 30 秒内面板还会
  回上一家的 PR 与工作项。现在 `/enterprise` 与 `/token` 成功后直接 `invalidateReadCaches`。
- **门禁取参字段修正**：宿主 dsh-tools 的 `createExecution` 只把入参 snapshot 到 `exec.arguments`，
  之前按 `exec.args` 取，拿到的是 `undefined` —— 于是所有写工具都被当成"只读"放行。现在
  `exec.arguments ?? exec.args`，`/debug/review-sessions` 的探针会额外回显 `argsFrom`。
- **AI 审核 prompt 不再要求发评论**：审核模板原来第 3 条写「用 `comment_enterprise_pull`
  把结论发到这个 PR」，与「子智能体只读」直接冲突。现在结论只作为最终回复返回，由人在面板里决定
  是否贴到 PR；「自动通过」也只对「投到主会话」生效（子智能体路径上开关置灰）。
- **`/debug/review-sessions` 增加门禁探针**：回显最近 20 次 guard 判定的输入（工具名、取到的会话
  id、是否登记、判定结果），排查「登记了但没拦住」时不用再猜。
- **合并请求页签默认「全部状态」**：原来默认 `opened`，已合并 / 已关闭的 PR 在界面上永远找不到
  （用户当天就搜不到自己刚合并的那个 PR）。待我审核 / 待我测试仍按 `opened` 口径统计。

## [0.5.5] - 2026-11-10

**宿主 0.2.2 兼容 + AI 起草链路修复版**。0.5.4 之后宿主升到 0.2.2，`agents.get(sessionId)` 只返回
活着的 Agent；同时 AI 起草在真实数据下拿不到 diff、结论里混着过程自述。这一版把投递与起草两条链路
补齐，并给「设置写不进去」补上可读错误。

### 修复

- **AI 审核 / AI 起草投递给空闲会话**：所选目标会话当前没在跑时，先经宿主
  `sessionController.resolveAgent()` 把它恢复成活 Agent 再挂子智能体；会话真不存在时返回 404
  `session-not-found`，不再与「没在跑」混报 409 `session-not-live`。实测投给空闲的 Greeting 会话
  → 200 `dispatched`，约 50 秒收到结论。
- **AI 起草拿不到 diff**：企业版 `compare` 的 `diffs[].patch` 是对象 `{ diff, too_large, … }` 而非字符串，
  旧代码 `String(patch)` 得到 `"[object Object]"`，prompt 里没有任何真实改动，模型只能写「待补充」。
  改为取 `patch.diff`（`too_large` 时留空）；同一对比实测 17 个文件里 13 个带真实 hunk、0 处占位。
- **起草结论解析**：子智能体常在 JSON 前写大段过程自述（实测 9.5K 回复里前 6.8K 是过程），
  旧的「第一个 `{` 到最后一个 `}`」必然解析失败、表单不回填。改为把每个 `{` 当候选起点、从后往前试解析；
  prompt 里同时钉死「最终回复第一行第一个字符必须是 `{`」。
- **设置落盘失败给人话**：Windows 上 `config.json` 被杀软/编辑器占用时 `renameSync` 抛 `EPERM`，
  设置页只看到英文 errno。统一成 `SettingsWriteError`（`code=settings-write-failed`）+ 中文提示 +
  按平台 hint，临时文件自动清理；「按仓库记住投递目标」降级为尽力而为，写不进去不影响起草。

### 变更

- README 增加中英切换（默认中文），版本号推进到 0.5.5。

## [0.5.4] - 2026-10-27

**合并请求全流程 + 面板重构版**。0.5.3 只有「看板 + 工作项写回 + 固定分析」，PR 相关的事都得回 Gitee
网页做；这一版把 PR 从「发现 → 读 diff → 审核 → 测试 → 合并」整条链路搬进插件，并把面板重排成六个页签。

### 新增

- **面板六个页签**：`概述` / `项目` / `我的工作项` / `合并请求` / `知识库` / `固定分析`。
  概述是新的：四张 KPI 卡 + 状态分布环图 + 项目进度 + 归我处理的风险 + PR 待办。
- **「我的工作项」页签**：企业内「我是负责人 + 我是协作者」的工作项聚合，在 payload 里算好（零额外请求）。
- **仓库下钻页**：点项目里的仓库卡片进入三栏（项目列表 / 该项目仓库列表可切换 / 仓库详情：工作项·合并请求·WIKI），
  栏宽可拖动并记住。
- **合并请求页签与 PR 详情抽屉**：四种筛选（待我审核 / 待我测试 / 我提出的 / 全部）× 四种状态；
  抽屉里看信息、文件 diff、评论，并直接做审核/测试/合并。
- **新建 PR 弹窗**：仓库下拉、源/目标分支下拉（源=目标时禁止创建，并说明原因）、标题、描述、
  一键套用模板、审查/测试人数、草稿；**AI 起草**把 diff 交给所选会话的子智能体产出标题+描述并回填。
- **AI 审核**：PR 详情里起一个子智能体读 diff，给出阻断/重要/次要分级结论，可一键「提交评论并驳回」，
  或只提交评论再人工决定。
- **写回补全**：工作项新建（负责人、优先级、计划时间起止三项必填）、改状态、改派、评论；
  PR 审核通过/拒绝/重置、测试通过/失败、合并、评论。
- **设置项**：「设置 → Gitee 企业项目」内的 token / 当前企业 / **缓存与后台刷新**（agent 可读快照、落盘、TTL 秒、
  后台刷新开关·间隔秒·空闲分钟）。
- **`gitee_board_snapshot` 工具**：会话可直接读面板快照（带 `fetchedAt` / `ageSeconds` / `stale` / `ttlSeconds`），
  不必为看一眼数据重翻 4 页 API。
- **缓存与快路径**：读路由 30s TTL + 单飞；面板在本地有仓库克隆时用本地 diff，避免远端 compare 的往返。

### 变更

- **去掉「会话模式」门禁**：任何会话都能打开面板与调用写路由，不再要求会话由 Gitee preset 创建。
  preset（`Gitee 项目管理`）仍负责注入人格与三档能力说明，只是不再是使用前提。
- **能力档位改为按 token 的云端角色动态判定**（管理者 / 负责人 / 执行），只读部署下写工具硬拦；
  「无删除入口」的表述纠正为「面板没有删除入口，删除走 MCP（不可逆）」。
- 随包企业版 MCP 升到上游 **v0.2.5**（`0.2.5-dsh.7`，55 个工具），PR 子资源参数统一为 `pull_request_iid`
  （0.5.3 及更早是 `pull_request_id`）。
- 类型声明改按 DSH 官方包约定放在 `lib/types/`，随 `lib` 一起发布；发布物不再单独发 `src/`。

### 修复

- **人格注入在会话启动时可能拿到空值**：`systemPrompt` 的同步读取撞上异步解析，改成注入后再读（`ctx.inject`）。
- **只读部署仍能通过面板写路由改数据**：`/write`、`/pr/create`、`/pr/action` 等统一按 `allowWrites` 硬拦。
- 面板时间戳不再显示 UTC（曾出现「少了 8 小时」）。
- 仓库列表点选会被「默认仓库」弹回、拖动栏宽被布局上限卡死、写操作后整页重拉导致闪动 —— 均已修。

## [0.5.3] - 2026-10-12

**仓库面板与知识库面板整体 401 的修复版**。0.5.2 及更早：插件配置 `enterpriseId: 0`（自动档，
默认值）时，这两个面板会整体报 `[api_error] 401 企业未授权此应用进行访问`，而看板/人格/工作项
一切正常 —— 后者走 gq 脚本，脚本遇到 0 会自己回落读 `~/.dsh/.gitee-chat/config.json`，
**MCP 通道没有这层回落**，把字面量 `0` 当成企业 id 发了出去。

### 修复

- **`enterpriseId: 0` 被当成企业 id 发给 MCP ⇒ 仓库/知识库面板 401**（新增 `src/host/enterpriseId.ts`）：
  生效企业改为**每次现取**（插件配置钉住值 → 环境变量 → 本地配置文件 → token 唯一企业自动），
  不缓存（企业可在设置里随时切换）；**多家企业绝不自动挑一个**（与 gq 同一条纪律，静默取第一家
  会拿错公司的数据，宁可报可行动错误）。
- **那句 401 本身会把人带偏**（`src/host/mcpDocs.ts`）：实测 token 有效、企业 id 换成别家的
  也逐字报「企业未授权此应用进行访问」—— 所以它只表示"这个企业 id 不在当前 token 名下"。
  现在这句话会被翻译成"企业 id 不对、不用重配 token"，并写出本次用的是哪个 id、来源是什么；
  解析不出企业时改报 `no-enterprise`（含去哪儿选，而不是甩一句 MCP 原始报错）。
- **模型侧工具目录抬头写出生效企业 id 与来源**（`src/host/gateway.ts`、`src/index.ts`）：
  现取而非注册快照，且企业 id 为 0 时不写（避免模型照着 `enterprise_id: 0` 去调，重演同一个 401）。
- `src/host/routes.ts` 给 `no-enterprise` 映射 409、`src/host/docService.ts` 与
  `src/host/repoService.ts` 的缓存分层与返回值改用现取的生效企业。

### 测试

- `scripts/smoke.mjs`：新增「永不发 0」（钉住不探测 / 唯一企业自动用 / 多家报可行动错误 /
  顺序 flag>env>file）与「401 被翻译成可行动的话」两组用例，以及工具目录抬头的正反两例。

## [0.5.2] - 2026-10-12

**0.5.1 的修正版**。0.5.1 是从打 tag 的那个提交（f3cf5e2）构建的，里面缺了下面这批 Windows
修复 —— **Windows 上请用 0.5.2 取代 0.5.1**。

### 修复

- **Windows 上知识库文档的 workspace 链接恒失效**（`src/host/wikiCache.ts`）：判据写成了
  `cwd.startsWith('/')`，Windows 盘符路径永远不成立，`workspaceLink()` 直接返回 `null`，
  「把知识库文档挂进当前工作区」这条路径在 Windows 上等于没有；改判 `path.isAbsolute(cwd)`，
  建链接时按平台选 `junction`（普通用户即可创建；`symlink` 要开发者模式或管理员）。

### 构建与发布链

- `scripts/smoke.mjs`：Windows 上按平台造路径、PATH 分隔符、目录链接与可执行位断言，
  `pnpm run check` 在 Windows 开发机上不再假红。
- `scripts/gen-capabilities.mjs`：派生物比对忽略 CRLF（Windows 结账默认 `core.autocrlf=true`，
  否则能力矩阵会误报漂移）。
- `.github/workflows/release.yml`：缺 `NPM_TOKEN` 时给出可行动的报错（0.5.1 首次发布就是
  这么挂的，日志只有一句 `ENEEDAUTH`）；手动触发不再被 tag 门槛拦死，且无 tag 时不跑
  Release 附件步骤。
- 自此 CI 的 `windows-latest` 矩阵在 `check` 与 `release` 两个工作流上都全绿。

## [0.5.1] - 2026-10-10

**首个公开发布版本**，当前版本包含：

### 插件形态

- 三半结构：**host 半**（profile bundle：装配执行器、身份/人格解析、HTTP 路由、发布 `giteeChat` 服务）、
  **agent 半**（preset：触发型工具 + 人格注入 + 能力档门禁）、**client 半**（web bundle：
  `tool.call.toolview` 看板卡片 + 整屏标签页）。
- preset 与 skill 都**随包分发**：两个 Gitee 模式是 `presets/gitee-*.patch.yml`（由
  `dsh.bundle.patch` 交付、装配期组合）；skill 由本包 `cordis.skills.patch.yml` 挂一个
  `skill-filesystem` provider 指向 `<包>/skills`，不往 `$DSH_HOME/skills` 拷文件。

### Gitee 企业 MCP

- **随包分发后端二进制**（linux / windows amd64，48 个工具 = 上游 0.2.1 的 37 个 + fork 独有 11 个，
  含 `create_program` 建项目）。安装时落地到**跨平台用户级 bin**（POSIX `$XDG_BIN_HOME` →
  `~/.local/bin`；Windows `%USERPROFILE%\.local\bin`）—— 公开的 MCP 后端不塞在插件私有目录，
  任何 MCP 客户端都能直接调 `mcp-gitee-ent`。落地前若目标已存在且不是随包版本，先备份成
  `<name>.bak`；使用者**不需要 Go 环境**。
- **公共 gateway `gitee_ent`**：host 半注册的全局工具（两级暴露 `op: list | schema | call`），
  任何 preset / 会话都能调 Gitee 企业 MCP，常驻成本约 1.2 KB/轮。Gitee 模式内仍用原生
  `mcp__gitee_ent__*` 工具，并由 `restrict` 隐藏 gateway，避免出现两个重复入口。
- **三档能力矩阵**：exec 34 ⊂ project 41 ⊂ manager 48，写工具并集 20。名单由
  `scripts/gitee/gq.mjs` 的 `TIERS` 派生（`src/generated/tierWrites.ts` + 两个 preset 的
  `--enabled-toolsets`），`--check` 防漂移。只读部署（`allowWrites: false`）在 gateway 层硬拦写工具。

### 能力

- 会话内**项目看板卡片**与**整屏标签页**（项目 / 仓库 / 固定分析 / 知识库）。
- **9 张固定分析卡**：项目健康度 / 成员负载 / 延期清单 / 停滞 / 规范体检 / 进度偏差 / 交付容量 /
  里程碑达成 / 交付趋势 —— 全部纯函数、确定性、可在冒烟里逐条断言，不消耗模型。
- **工作项详情与写回**（改状态 / 改派 / 评论）：全包唯一写入口；要求会话确实处于 Gitee 模式，
  且只能改当前身份有权限改的东西。
- **知识库文档与附件**：按需缓存 + 页级四态判定（`synced` / `remote-ahead` / `local-dirty` / `conflict`），
  端点全部委派 MCP，插件不自己拼 Gitee 文档端点；仓库 WIKI 走 git 克隆（Gitee 无对应 HTTP 接口）。

### 工程

- **类型声明自动生成**：`types/` 由 `tsc --emitDeclarationOnly` 从 `src/` 生成
  （`tsconfig.types.json`）；一致性守卫 `scripts/check-types.mjs --check` 重新生成后要求
  `git diff` 干净，挂在 `pnpm run check` 上。
- **CI 跑全量链**：`@deepseek-ai/*` 的 dev 树 peer 闭包以精确版本钉在 `devDependencies`，
  ubuntu + windows 两个矩阵都直接跑 `pnpm run check`（smoke / render-check / 能力矩阵 / preset /
  types / 随包 MCP），不再跳过任何一项。
- **包元数据**：`packageManager`（pnpm 版本）、`icon`、`dsh.manifestVersion`；单一锁文件
  （只保留 `pnpm-lock.yaml`）；`publishConfig` 钉到 `https://registry.npmjs.org/`。
- **发布**：打 `v*` tag 触发 `release.yml`，先重跑全量检查，再 `npm publish --provenance`，
  随附 `npm pack` 产物与 `SHA256SUMS.txt`。
- **仓库文档**：`AGENTS.md`（仓库规则）、`CONTRIBUTING.md`、`SECURITY.md`、`.editorconfig`、
  issue 模板（`.github/ISSUE_TEMPLATE/issue_report.yml`）。
- 自检全家桶：`scripts/smoke.mjs`（装配 / 工具 / 路由 / 缓存 / 门禁 / 写通道）、
  `scripts/render-check.mjs`（卡片与视图渲染回归）、`scripts/check-presets.mjs`（preset 交付）、
  `scripts/build-mcp.mjs --check`（随包二进制 sha256 与工具清单）。

[0.5.1]: https://github.com/huayuguo/dsh-gitee-chat/releases/tag/v0.5.1
