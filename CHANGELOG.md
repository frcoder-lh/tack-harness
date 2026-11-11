# Changelog

本文件（中文）与 `CHANGELOG.en.md`（English）是 tack harness 变更说明的双语单一事实源：

- 每个发布版本一节，标题格式 `## Vx.y.z (YYYY-MM-DD)`，条目为面向用户的功能点（按 新增/优化/修复 标注），不堆 commit
- 中英两份文件同版本条目一一对应、同步维护；`release.sh` 发版时校验目标 tag 在两份文件中均有对应段落，任一缺失即中止
- CI 创建 GitHub Release 时分别抽取两份文件的对应段落拼接为双语 Release body；`check-update.sh` 检查提醒与 `update` 命令展示「本次更新内容」均同时以两份文件为来源

## V0.0.25 (2026-11-11)

- 优化: 规划阶段的文档修改只落在目标 story 的 `spec.md` 与 `plan.md`——`spec` / `plan` / `fix` 不修改 `doc/tech-design.md`，spec/plan 变更后也不自动同步该文件。
- 优化: `tech-design` 仅在用户主动要求正式评审时生成或更新，内容必须全部来自 spec/plan，不出现两份文档中没有的描述；`code` 阶段以 spec/plan 为实现依据，tech-design 只作评审呈现。

## V0.0.24 (2026-11-01)

- 新增: `ask` 生成的分析文档正文新增「总结」小节置于最前，依次为「总结」「梳理结论」「问答记录」；回答、总结与核实分支在结论变化时同步刷新「总结」与「梳理结论」。
- 优化: 读取粒度按文档结构区分——项目 wiki 按索引命中片段读取，`doc/analysis/` 等结构固定的工作区分析文档直接整篇读取；`spec` 的输入加载同步该口径。
- 优化: CI 仅响应目标分支推送并自动取消旧运行，release 工作流增加步骤超时与固定 action SHA。
- 修复: 命令回归测试统一以 UTF-8 读取文件，修复 Windows CI 因解码差异导致的误报失败。

## V0.0.23 (2026-10-31)

- 优化: `work` 新建工作区明确 `<workflow>` 取值规则，并合并建区与登记步骤；开场知识清单改由 `command-context.sh roster` 一次取回（wiki 文件、冷仓库、已有 story 与分析文档新鲜度），新建与切换口径一致。
- 优化: `work` 分支操作复用 `work-create` 建区，新增 `branch-op.sh register` 一次写入 `branch_op` 区块、状态与临时分支登记，不再手工编辑 status.yaml；工作区名直接取 `bop-<a>-to-<b>`。
- 优化: `ask` 四个分支统一分析文档头部，多仓库逐仓库记录 `仓库@hash` 基准；新增 `command-context.sh analysis` 一次取回文档主题与新鲜度；收尾改用 `command-batch.sh finish`，无文档变更时不回写不提交；证据约束收敛到 `wiki-read.md`；回答流程先查项目 wiki 术语表与锚点、明确术语归属仓库，按结构/链路模板检索，大文件先建符号索引，聊天只给速览。
- 修复: `record` 版本检查前移到落盘之前，「先 update 再沉淀」的提醒得以生效；草稿审阅合并为落盘前一次确认，验证改用 lint-harness 与 `scan-routes show`。
- 优化: `evolution` 复用一次 lint-harness 的可移植性与脚本签名结果，不再重复跑子检查；脚本正文只精读机检命中、本次变更与候选涉及的脚本；修正 close 审查范围与登记位置的过时描述。
- 修复: 版本检查、安装与升级的网络请求统一加连接与总时长超时（可用 `TACK_NET_TIMEOUT`/`TACK_DOWNLOAD_TIMEOUT` 调整），断网或代理挂起不再卡住 close/record/help/evolution 收尾；更新说明按最新 tag 拉取，与提醒版本严格对应。
- 修复: 空间锁残留自动回收——持锁进程已退出时在回收守卫内复核 pid 后清除，无需手工删除 `.tack/lock`；登记写入与提交全程持锁并按调用方文件清单精确暂存，任务 TSV 改用调用独占临时路径，并发工作区不再互相导入任务。
- 优化: 路由兜底——`scan-routes` 自身剥离 `/tack` 前缀与「请/帮我」等口语前缀，中文触发词后直接接参数（如「提交代码」「推送代码」）按最长中文触发词命中；无命中时紧凑索引只带首句短描述，注入量约减半。
- 优化: close 的归档/wiki 提炼与 guidance 自进化、work 的分支操作拆为按需加载的子流程文件，命中命令时注入正文更小；子流程纳入脚本签名检查。
- 优化: Release tar.gz 通过 export-ignore 排除 `.github/`、`docs/` 等仓库工具文件，与 zip 包内容一致。
- 新增: CI 三平台命令回归，在隔离空间与本地 bare origin 中验证路由、Git 边界与工作树保护、任务依赖、run 恢复、重命名回滚、缓存、关闭归档和升级定制保护；每个平台上传 JUnit 报告，支持本地定向运行。
- 修复: Git helpers 校验物理仓库根，脏 worktree 移除保留改动并返回失败；多词触发词按最长前缀路由，run 校验与执行共用规范化清单。
- 修复: 工作区重命名事务同步子区关联并支持回滚，对账检查悬空关联；建区支持空工作流与已定义的自定义工作流；级联关闭统一提交父子删除，pending guidance 处置完成后关闭，知识沉淀同步提交来源状态。
- 修复: story 确认与评审缓存纳入项目 wiki 和多 story 技术方案；任务删除使用全量替换并校验依赖，编码先恢复已领取任务；冲突由 solve 统一继续，合并完成态以远端或平台实际合并证据为准；文档签名检查兼容含空格路径。
- 优化: 全部 28 个命令减少模型往返——最小上下文包、规则与证据复用、集中审阅、增量规划/评审/知识沉淀；help 定向查详情，Git 准备与推送减少重复检查，fetch、登记、worktree 与阶段收尾批量执行。
- 新增: story 任务增量导入、保留已有状态和验收信息，原子 claim / complete-next 与依赖校验；story 文档确认回执和包含暂存/未暂存/未跟踪改动的评审指纹。
- 新增: run 清单执行器，支持依赖校验、失败停止、日志、人工步骤确认和显式续跑；输入变化要求重新审阅，中断步骤需核对副作用后重试。
- 优化: 升级保存出厂原件并做三方比较，批量采用纯上游变化、保护本地定制；双方改动、删除与缺少基线的差异集中裁决，`cmd/` 与 `AGENTS.md` 同样逐文件裁决；旧流程空间可用 `harness-resync.sh` 一次性重建（先备份、迁移旧登记后覆盖，支持 `-n` 预览）。
- 修复: skill 升级分发清单漏装、覆盖中途失败无回滚；`harness-diff.sh` 临时文件改落 `.tack/tmp`。
- 修复: 初始化显式补齐缺失骨架文件，避免 macOS 在跳过已有文件时返回非零导致重复初始化中断。

## V0.0.22 (2026-10-31)

- 新增: 空间登记独立到 `tack.yaml`——`AGENTS.md` 瘦身为常驻入口（路由、核心约束、数据来源），项目名、关键词、服务仓库映射与工作区登记迁至空间根 `tack.yaml`；`project.sh` 新增 `space-info` / `project-get` / `repo-list` / `work-list` / `work-get` 等按范围查询子命令，`init` / `work` / `close` / `evolution` / `update` 统一经脚本读写，老空间的项目信息区块在查询或升级时自动迁移到 `tack.yaml`
- 新增: `repo` 命令（简写 `rp`，触发词「新建仓库 / 建仓 / 更新仓库 / 拉取仓库 / repo / repo fetch」）——承接代码主仓库的新建与更新；`repo fetch` 支持更新全部或指定主仓库（复用 `git-fetch-helper.sh sync`），原 `create-repo` 触发词继续路由到新命令
- 新增: `ask` 分支流程目录化——入口只保留公共准入与分支选择，按需加载 `summarize` / `answer` / `verify` / `overview` 四条流程；分析产物统一落 `doc/analysis/`，文件名不再限定 `-analysis` 后缀
- 新增: 新增 `script-catalog`（脚本清单按用途分组）、`record-lifecycle`（guidance 采集与固化生命周期）、`workspace-layout`（工作区目录布局）三份规则，`AGENTS.md` 与命令中的重复说明收敛为按名称引用
- 优化: 路由与 Hook 按需加载——显式命令命中后直接输出指令正文，不再加载全量命令表；`SessionStart` 只注入空间位置，`UserPromptSubmit` 按路由结果注入紧凑索引或指令正文，降低常驻上下文
- 优化: 检索与证据口径——`wiki-read` 增加一轮并行取回与检索准确性规则，分析文档统一使用 `仓库/路径#L12-L15` 式证据锚点；`ask` 的状态回写与阶段提交统一交由脚本完成
- 优化: `tack/.gitignore` 默认忽略所有点开头目录（如 `.trae/`、`.claude/`），`update` 兜底规则同步调整；双语 README、站点文档与命令/规则引用同步新结构

## V0.0.21 (2026-10-30)

- 新增: 项目 wiki 索引化——项目 wiki 改为 `index.md` 总索引 + `biz/`、`code/`、`rule/`、`config/`、`history/` 分类小文件，14 个分类模板随 harness 分发；新增公共 `wiki-read` / `wiki-write` 规则，`init` / `record` / `close` / `ask` / `evolution` 的 wiki 读写统一按该规则执行；新增 `wiki-index.sh` 校验索引完整性（支持目录覆盖与遗漏文件），`evolution` 运行时自动补录未登记文件
- 新增: 工作区按 `context.md` + `story/<story>/(analysis|spec|plan)` + `doc/` 分层——一个工作区可承载多个研发 story；`ask` 产物与易变分析落 `doc/analysis/`（按主题分文件）；`spec` / `plan` 改为按 story 执行，`tech-design` 把目标 story 已确认的 spec/plan 重组为 `doc/tech-design.md`
- 新增: `analyze` 命令（简写 `an`，触发词「需求分析 / 分析需求 / 需求可行性 / 需求兼容性 / requirement analysis / analyze requirement / feasibility analysis」）——建区后必经，前置为用户已提供需求内容或需求文档；按需求内容 → `doc/analysis/` 与项目 wiki → 代码的顺序检索，按「完整闭环功能」拆研发 story，产出 `story/<story>/analysis.md`（现有实现、可行性、兼容性、待确认问题）；需求可多条分批追加，多轮讨论就地融合
- 优化: 工作区全懒加载——`work` 建区只创建 `status.yaml` 与 `context.md`，`story/`、`doc/`、`run/`、`repo/` 目录与 worktree 按需创建；检索代码先读主仓库 `repo/`，需要修改代码时才检出 worktree；`ask` 与上下文加载改为工作区代码优先、主仓库兜底
- 优化: 命名规则统一——新增 `naming` 规则，明确目录、文件、分支、函数、变量、命令与工作流命名原则，命令与规则按需引用
- 优化: 双语 README、站点文档与 AGENTS.md 同步新结构（分析链路、工作区分层、索引化 wiki、命令与脚本清单），FAQ 补充「为什么不按 project 组织目录」

## V0.0.20 (2026-10-29)

- 新增: `run` 指令目录化——`run/run.md` 只负责指令识别、索引与编排，不再记录脚本细节；每条指令独立目录 `run/<指令>/`，内含 `run.md`、脚本与数据，敏感配置只落该目录的 `local/`（gitignored）；`run` 命令按「初始化索引 / 新增或更新指令 / 识别并编排执行」三种模式自动分流
- 新增: `workspace-archive.sh`（`list` / `move`）——关闭工作区时列出标准产物外的文件供用户决定是否保留，并把产物安全移入归档目录；拒绝越界路径，目标已存在时不覆盖
- 优化: `close` 归档改为工作区同名目录 `wiki/<project>/history/<workspace>/`：自动判定后生成固定名 `summary.md`，并把 `$work/run/` 整体移入同目录的 `run/`（`local/` 仍不入库）；替代原先按需求名平铺的 `<需求名>.md`，同时保留关联工作区级联关闭与断点续跑
- 优化: `run-plan.sh` 校验对象改为单个指令目录；新增 `run-instruction.md` 模板；`test` 的系统测试脚本统一落 `run/<指令>/`，凭据来源标注同步为 `run/<指令>/local/`
- 优化: 凭据落位与扫描收敛——`scan-secrets` 忽略任意层级 `local/`，wiki/ask/record/security 规则与双语 README、站点文档同步新路径；升级后旧版 `run/` 布局不自动迁移，需按新结构整理

## V0.0.19 (2026-10-24)

- 新增: `auto` 命令（简写 `au`，触发词「自动执行 / 全自动 / 自动流转 / 自动开发」）——自动执行当前工作流剩余环节到终态：开始前一次性补齐缺失信息并确认全流程，确认后连续执行不中断，结束时汇总关键决策与结果；默认到 merged / completed，可指定一并 close
- 新增: 多项目空间与项目级知识隔离——AGENTS.md 项目信息改为 `projects` 数组，工作条目与 `status.yaml` 记录所属项目；项目知识只读写 `wiki/<project>/`，能力进 harness、项目参数进项目 wiki、工作区参数进 `status.yaml`
- 新增: `close` 自动判定需求归档价值，应归档的写入 `wiki/<project>/history/<需求名>.md`；ask 分析记录按业务名词、代码导航、代码外事实、项目决策与需求特定背景分流归档，不原样复制
- 新增: 任务/部署状态机与 Git 事实层能力——`work-status.sh` 新增 tasks / guidance / deploy 子命令（任务依赖校验、就绪列表、部署 upsert 与状态回写）；新增 `git-facts`、`git-commit-helper`、`git-push-helper`、`harness-diff`、`harness-backup`；`work.sh rename` 改为带回滚事务；`scan-secrets --changed` 接入空间自动提交
- 新增: 安全分支清理 `branch-clean.sh`——默认 dry-run、仅处理 `status.yaml` 登记分支、自动 fetch 后优先以 `origin/<主干>` 判定合并；未合并主分支、保护分支、被 worktree 占用的分支与主干不明项只列出不删除，远端分支不自动删除；`close` 统一经该脚本清理
- 新增: 文档-脚本调用签名检查 `lint-doc-scripts.sh`（检查脚本存在性、固定子命令、必需位置参数与明确 flag，随 `lint-harness` 运行）与 `run-plan.sh check`（只读校验 `run.md` 清单、脚本、必需文件与依赖顺序）
- 新增: `common.sh` 统一安装/升级共享能力（agent 预设、分发清单、下载回退、版本提取、SHA-256 校验）；`install.sh` 默认解析最新 Release 并强制核验 SHA-256，新增 `--branch` 开发版入口；Release 产出 tar.gz 与 .sha256；CI 增加 `sh -n`、三项 lint 与三平台矩阵
- 优化: `merge` 改为纯分支合并——fetch 最新后按本地/远程源合入目标分支，冲突转 `solve`，完成后提交并推送；当前工作区为源分支时新建关联工作区并记录 `parent_workspace`，`close` 级联关闭关联工作区
- 优化: `spec` / `plan` / `tech-design` 定位对齐——`spec` 升级为顶层设计与公共契约（产品/测试决策在本环节关闭），`plan` 升级为详细设计与施工图（接口/SQL/验证方式/上线流程/任务依赖），`tech-design` 改为按需环节，仅在正式评审时重组已确认的 spec/plan，不新增设计决策
- 优化: `update` 对 `rule/` 文件改为逐文件交用户裁决（采用新版 / 保留本地 / 融合），未裁决保持原样，不静默跳过、不自动覆盖；新增 rule 文件随 ADDED 正常分发
- 优化: Git 规范拆出 `git-standards.md`（分支命名、提交信息、代码审查与相关禁令）；`coding-standards.md` 补充函数内聚、减少嵌套、数据源单次获取与异常日志要求；`coding-standards-shell.md` 沉淀目录绝对路径归一、删除后校验、特殊文件名 NUL 处理、glob 枚举、动态值不进 sed 地址、flag 任意位置、共享逻辑单一事实源与 BSD awk 固定 C locale 等约束
- 修复: 分支名含 `/` 时工作区目录扁平化为 `-`（git 分支保留 `/`），同步修复 `work` / `project` / `scan-routes` / `work-status` 相关处理；`rm -rf` 相对路径假成功、`scan-secrets` 对中文/空格/引号文件名漏扫、含空格分组路由失败一并修复
- 修复: `deploy` upsert 命中 `(repo, env, lane)` 复合键时整条替换，避免重复条目；空间仓库自动提交因多余 pathspec 被阻断修复；`work-status` 状态字段收敛为 `pending/applied/rejected`
- 修复: macOS BSD awk 在 UTF-8 locale 下读取长中文行触发 `towc` 多字节转换失败，`lint-harness` 与 `lint-doc-scripts` 的结构解析固定 `LC_ALL=C`
- 优化: 文档与站点——项目 wiki 模板按语义/理由/约定/查询入口收敛；站点资源迁至 `docs/`；中英 README 补充能力范围、项目 wiki 结构与新增命令说明；联系方式新增抖音群（群号 978398534393）并更新双群二维码；CI 升级 actions/checkout v5

## V0.0.18 (2026-10-20)

- 新增: `lint-shell-portability.sh` 三平台可移植性机检——扫描 `harness/script/` 下全部脚本，检出裸 `mktemp`、GNU 专有工具选项、bashism、sed 块末命令缺少分号等问题，并接入 `lint-harness` 与 `evolution` 作为硬门禁
- 新增: `evolution` 支持源仓库模式——在 tack-harness 源仓库（`tack/harness`）内运行时自动跳过工作区校准与版本检查，审查仍完整执行；同时新增文档-脚本调用签名一致性（interface）候选，防止文档参数顺序与脚本实现漂移
- 优化: 全部 harness 脚本按 Linux（GNU）、macOS（BSD）、Windows（Git for Windows）三平台基线收敛——裸 `mktemp` 全部改为带模板、`--ssl-no-revoke` 仅在 Windows 回退、`repo.sh link` 在 Windows 改用目录 junction；`coding-standards-shell.md` 固化三平台兼容基线
- 修复: `project.sh` 的 sed 块末命令补分号，修复 macOS BSD sed 下的语法错误；`init-tack.sh`、`update.md` 等处的过时描述与笔误一并清理

## V0.0.17 (2026-10-12)

- 新增: close 收尾彻底注销工作区——移除 worktree、按 branches 登记簿清理分支后，经 `work.sh purge` 删除整个 `space/<workspace>/` 目录并经 `project.sh work-remove` 移除 AGENTS.md 项目信息区块的 work 条目（过程文档不保留，跨工作区知识已先行沉淀至 wiki/harness）；purge 设三道安全门禁：仅接受单层目录名（拒绝分隔符、空白与 `.`/`..`）、目标物理路径经 `pwd -P` 确认位于 `space/` 内（防 symlink 逃逸）、`repo/` 下不得残留有效 worktree，任一不满足即拒绝删除；收尾中断支持断点续跑（worktree 已移除、目录已删而条目残留两类断点自动接续）
- 新增: evolution 新增「工作区登记校准」步骤（第 3 步）——`project.sh` 新增 `work-reconcile` / `work-remove` / `work-path` 三个子命令：reconcile 对账 AGENTS.md work 条目与 `space/` 实际目录（只报告、零写入），输出 MISSING_DIR（条目在、目录缺失 → 移除孤儿条目）、UNREGISTERED（目录在、无条目 → 按 status.yaml 概要补登记）、STALE_COMPLETED（旧版 close 归档残留 → 确认后 purge 并移除）、PATH_MISMATCH（登记路径与磁盘不符 → 以实际目录为准经 work-path 校准）四类差异，逐类经用户确认后由脚本落盘；work 列表与切换改为只以 AGENTS.md 登记为事实源，不扫描磁盘
- 优化: development 工作流终态由「置 completed」改为「close 注销」——状态流转止于 merged，close 后工作区目录与登记一并移除；close 不再写无消费者的 cleaned 状态、不再询问过程文档是否保留，删除由收尾统一提交
- 优化: 执行效率纪律沉淀——tack/AGENTS.md 核心约束新增第 14 条「省往返、省上下文」（信息收集先 grep/glob 定位、只读命中片段，独立检索同轮并行，list/扫描类输出先在 shell 侧裁剪，同文件关联改动先列映射再整块编辑，删除/归档/重命名类需求先确认关联面）；源仓库 AGENTS.md 新增开发时「执行效率纪律」节（连带语义先问清、E2E 用例最小化、Windows 下直接用 Git for Windows sh.exe 绝对路径等六条）

## V0.0.16 (2026-10-11)

- 新增: 工作区分支登记簿与关闭时统一清理——`status.yaml` 新增 `branches` 列表（repo/name/role[main|tmp]/source/cleaned），work 新建工作区、worktree 补建、branch-op prepare 产生的分支全部自动登记（`work.sh` 新增 `NEW_BRANCHES` 结果行、`git-worktree-helper.sh create` 输出 `BRANCH_CREATED`，登记经 `work-status.sh branch register` 脚本化）；close 移除 worktree 后遍历登记簿清理：tmp 分支直接删除，main 分支先经 `branch-merged` 实时判定合并状态（不落字段），已合并用 `-d` 安全删除、未合并列出由用户选择 force 删除或保留，每条删除后 `branch mark ... cleaned`；用户手工创建、未登记的分支不自动删除
- 新增: 工作区触发词（trigger_words）机制——AGENTS.md 项目信息区块 work 条目新增 `trigger_words` 字段，创建工作区时自动从目的描述分词提取（中文去停用词、保留短语与核心词；英文小写去停用词），`project.sh` 新增 `work-trigger` 子命令（自动去重、跳过与 work_id/branch 相同的词）；切换工作区改为四级匹配：work_id/branch 精确 → 触发词精确 → 触发词子串 → 描述包含，多候选选中后把查询词追加为触发词形成正反馈，工作区列表展示触发词
- 新增: 项目主页（GitHub Pages）上线——仓库根新增 `index.html` 中英双语产品落地页（首屏字体预加载、导航交互、移动端首屏适配、站点图标）；中英 README 标题链接由 GitHub 仓库页改指 `https://frcoder-lh.github.io/tack-harness/`
- 优化: testcode 核心原则新增第 4 条——改动已有断言前先回 spec/plan 反向核对，先判定「单测过时」还是「代码实现有问题」，需求不清晰时询问用户，不自行改断言去适配代码
- 修复: branches 登记簿 `register` 在空列表首次登记时误判为重复而跳过（awk 单一 found 标志同时承担去重命中与已追加两种语义，拆为 dup/emitted 双标志），隔离临时仓库 E2E 16 项断言通过

## V0.0.15 (2026-10-07)

- 新增: 「非必要的反向描述不保留」升级为全仓库硬约束——tack/AGENTS.md 核心约束新增第 13 条，源仓库根 AGENTS.md 新增「文档与注释写作纪律」节：生成或修改任何 markdown 文件与代码注释时，事实被取消且无明确禁止意图即直接删除相关描述，不留「不再做 X」式反向描述、不追加否定补丁，否定表述只用于当下仍可能发生且必须阻止的真实禁令；evolution 的 cleanup 候选改为引用该硬约束，规则单一事实源
- 优化: evolution 审查新增两项要求——① 新增 cleanup 候选：被取消的事实若无明确禁止意图，相关描述整段删除，不保留「不再做 X」式反向描述、不追加否定句补丁（删除前 grep 确认无真实消费者、删除后校验无悬空引用）；② sh 脚本审查从跨平台兼容升级为按 `harness/rule/coding-standards-shell.md` 全量编码规范审查，不符合项发现即当场修正（保持行为与退出码语义不变、改完必跑 `sh -n`），不再走候选确认，仅涉及行为/逻辑选择的修法降级为 script 候选
- 优化: README 联系方式二维码改用 GitHub raw 绝对链接（`https://raw.githubusercontent.com/frcoder-lh/tack-harness/master/contact.png`），安装包、本机升级与空间初始化不再分发或物化 `contact.png`——物化到 `harness/` 的 README 在任意目录阅读均可直接显示图片；`contact.png` 源文件保留在仓库根供链接引用
- 新增: `harness/rule/update-check.md` 统一版本检查口径——调用时机（close/evolution/record/help 收尾执行、会话加载时不检查）、三行输出协议（无输出静默 / 首行版本提醒加区间更新摘要 / 非零退出静默忽略）与双节流（7 天一次、同版本只提醒一次）收敛为单一事实源，四个命令文件中的重复说明瘦身为一行引用
- 新增: work-status.sh 新增 `guidance` 子命令——guidance 条目 distilled/dismissed 回写脚本化：替换或补写状态行与中文「落点:」行，distilled 必须带 ≥1 个落点、dismissed 拒绝落点，条目不存在返回退出码 3 并同步刷新 updated_at；close/record/evolution 中手工编辑 YAML 的步骤统一改为脚本调用
- 新增: project.sh 新增三个结构化回写子命令——`keywords`（覆盖写项目关键词）、`service-repo`（追加服务↔仓库映射，空 `[]` 自动展开为列表块）、`work-services`（回写 work 条目服务列表并可同步 status.yaml 顶层 services）；init/create-repo/worktree 中「直接编辑项目信息区块 YAML」的步骤全部改为脚本调用，区块维护入口收敛到 project.sh
- 优化: lint-harness.sh 新增 frontmatter 完整性检查（ERROR 级）——首行非 `---`（缺 frontmatter）、fence 仅出现一次（未闭合）均检出；reference/rule 等本无 frontmatter 的文件豁免，不误报
- 优化: code-review 方法论收敛为单一框架——统一以 reference/code-review.md 的「双轴」（改动内容事实组织 / Spec 轴含 bug 深化 / Standards 轴含安全性能兼容）为准，审查三视角（规范符合度 / bug 与正确性 / 约定与安全）明确标注为双轴的执行分解，命令文件、agent 文件与工作流映射不再两套框架并列
- 优化: 工作区状态回写口径对齐——testing/bugfix/merge-conflict 三工作流的「状态回写要求」统一为 `status` 按状态流转表加 `current.stage` 经 work-status.sh 回写的双写口径；`run` 命令 init 模式不再误置 progress.run，完成检验补 progress.run=true；work-status.yaml 模板 stage 枚举补 bugfix（reproduce/diagnose/fix/verify）与 merge-conflict（fetch/merge/resolve/push）取值
- 优化: `rule/security.md` 新增「工作区凭据落位」节（敏感数据落 run/local/、入库文档只标来源不写真值），run/test/development-workflow 等处散落说明收敛为引用；`rule/git-boundary.md` 明确「提交统一由 commit 命令完成、框架不代提代码仓库、空间仓库与代码仓库两类提交不合并」，六个命令文件的边界半句统一改为引用该规则
- 优化: spec/plan/code/testcode/fix 五个命令文件的「输入源与加载策略」重复样板收敛——统一口径（输入源清单、三级降级、防循环放大）以 development 工作流「上下文加载原则」节为单一事实源，各命令只保留本环节特化（首环节输入、复用搜索、任务级定位、修正点定位等）
- 优化: tack/AGENTS.md 核心约束第 7 条与第 11 条的 guidance 自动采集描述去重（第 7 条保留触发点、口径归第 11 条）；项目信息区块说明文字与 project.sh 内置模板同步
- 修复: 6 个脚本的 POSIX 兼容性问题（scan-routes.sh、work-status.sh 的 awk FNR 判定与分支闭合、git-bug-trace.sh、repo.sh、work.sh、git-diff-context.sh），Git for Windows（GNU 工具）与 macOS（BSD 工具）下行为一致
- 修复: 一批文档结构与悬空引用——study.md 三处失效的 `$root/SKILL.md` 引用、commit.md frontmatter 未闭合、development-workflow 环节映射表重编号（补「7 按需命令」行）、testcode.md 步骤交叉引用、tack/AGENTS.md 脚本清单漏列 git-fetch-helper、ask.md 残留的 progress.analysis 字段、context-loading.md 引用方数量；同步删除四处已失效的「跳过标记」反向描述
- 优化: 全仓 24 个 shell 脚本的变量引用统一为 `"${VAR}"`（双引号加花括号），按 `harness/rule/coding-standards-shell.md` 保留刻意分词、命令位置变量、awk 字段引用等豁免项，全部脚本 `sh -n` 通过；源仓库取消「存量代码不批量追溯」条款，evolution 的 sh 脚本审查即修边界升级为同一脚本内存量不符合项一次性全量修正

## V0.0.14 (2026-10-07)

- 优化: Hook 空间/工作区解析改为无状态的当次 cwd 实时判定，移除 SessionStart 经 ENV_FILE 写入的 `TACK_ROOT`/`TACK_WORK` 路径环境变量——会话级缓存在多项目窗口、同一空间多工作区并行时无法表达「当次调用归属哪个空间/工作区」，且缓存校验只验自身有效、不查与 cwd 的从属关系，错配时不会触发回退；现三个 Hook 一律从 payload cwd 向上探测空间根，工作区先按 cwd 是否位于 `space/<name>/` 内精确命中（多工作区并行互不串扰），cwd 在工作区外时 SessionStart/UserPromptSubmit 回退最近活跃并提示确认、PreToolUse 留空且不扫描；拼命令改用注入文本中的绝对路径，`TACK_HOOK_LOG`/`TACK_HOOK_ENFORCE` 两个模式开关不变
- 新增: 英文版 README `README.en.md`——中文 README 的完整英文对照，两版顶部互链；安装（install.sh）、本机升级（skill-update.sh）、空间初始化（init-tack.sh）链路同步分发与物化中英双版 README
- 新增: 路由英文触发词——26 个命令与 5 个工作流的 front matter triggers 在保留中文的同时增补对应英文触发词，英文输入可直接路由（如 `requirement planning` → `spec`、`fix bug` → bugfix 工作流），中英 README 同步列出双语触发词
- 新增: CHANGELOG 双语与发版链路双语支持——新增 `CHANGELOG.en.md` 与中文条目一一对应；`release.sh` 发版前同时校验中英两份 CHANGELOG 段落齐备；CI Release body 中英双语拼接；`check-update.sh` 与 `update` 命令同时拉取并展示中英「本次更新内容」；`install.sh`/`skill-update.sh` 分发清单纳入中英 CHANGELOG

## V0.0.13 (2026-10-03)

- 新增: `code-review` 代码审查命令（简写 `rv`，触发词「代码审查/审查报告」）——以 `plan.md`/`tech-design.md` 为规范、与目标分支的三点 diff 为事实，按「仓库→文件→函数」逐函数分析改动内容（附代码锚点）、逻辑正确性、明显 bug 与代码层面危害（安全/性能/兼容性），并评估受影响接口与涉及业务场景，产出独立报告 `$work/code-review.md`；跨模块大改动可委派 code-reviewer 三视角并行，审查基准一致时 `merge` 门禁可复用报告结论
- 新增: `release-check` 上线检查命令（简写 `rc`，触发词「上线检查/发布检查」）——逐项识别数据库变更（给出可执行变更与回滚语句、执行环境与时机）、配置变更（给出键/值示例/生效环境模板）、新增接口调用（需申请的权限与白名单）、新增中间件（需提前申请配置的资源），另覆盖定时任务、凭据、灰度与回滚预案等兜底项，产出 `$work/release-check.md` 逐项打勾清单与上线顺序建议
- 新增: 共享脚本 `git-diff-context.sh`——解析目标分支（本地优先、回退 origin/、自动探测 master/main）、计算 merge-base 并导出三点 diff 与统计，为审查类命令提供确定性事实；E2E 覆盖本地/仅远端/无差异/错误路径
- 新增: Hook 统一日志——设置 `TACK_HOOK_LOG=1` 后三个 Hook 每次调用完整记录时间、事件、pid、cwd、环境变量、输入 payload 全文、注入/拦截输出全文、退出码与耗时到 `.tack/log/hook.log`（互斥锁整块串行追加、并发不交错）；关闭时 Hook 输出逐字节不变
- 优化: `TACK_ROOT`/`TACK_WORK` 接入实际消费——环境变量仅作 SessionStart 缓存，消费前校验空间标记、路径归属、工作区状态（非 completed），失效自动回退实时探测；UserPromptSubmit/PreToolUse 省去重复的向上探测与 space 全量扫描

## V0.0.12 (2026-10-01)

- 优化: `commit` 命令取消二次确认——用户发起命令即确认提交意图，提交信息自动生成（用户参数优先，否则结合实际 diff 与 `current.task`，Conventional Commits 风格）后直接提交，完成后如实汇报 commit hash、提交信息与改动文件清单；`push` 等影响远端的操作仍需用户明确指令
- 优化: 空间根 `.gitignore` 显式忽略任意层级 `local/` 目录（`local/` → `**/local/`，覆盖 `run/local/`、`space/*/local/` 等所有位置的敏感数据目录）
- 优化: `update` 指令融合空间根 `.gitignore`——新版模板与用户本地文件按新增/已修改/一致分类对比，走与 harness 文件一致的新增/覆盖/保留/融合流程；`.tack/` 条目为框架强制兜底，即便用户选择保留本地 `.gitignore` 也必须追加，防止运行时数据误入空间仓库

## V0.0.11 (2026-10-01)

- 新增: bugfix 工作流缺陷溯源环节——`harness/script/git-bug-trace.sh` 给定缺陷代码行，一键追溯引入缺陷的 commit、时间、作者、对应需求/工单 ID（`#123`/`MEEGO-456` 等）、commit 链接与合并到主干的 MR 链接（支持 GitHub/GitLab/Bitbucket）；结果写入 `status.yaml` 的 `bug_origin` 区块，诊断参考 `diagnosing-bugs.md` 新增对应阶段
- 新增: `test` 系统测试命令（把测试描述转化为 `$work/test.md` 可落地方案）与 `run` 脚本执行命令（`run/` 目录 + `run.md` 执行清单，敏感数据落 gitignored 的 `run/local/`）
- 新增: IDE Hook 可选加速层——`harness/script/hook/` 提供 SessionStart（预载路由表与工作区快照、导出 TACK_ROOT/TACK_WORK）、UserPromptSubmit（零往返 `scan-routes resolve` 注入 cmd/workflow 正文）、PreToolUse（边界观察：Git 双层边界/--force/--no-verify）三个事件；默认 observe 零拦截，`TACK_HOOK_LOG=1` 探针校准真实 payload，`TACK_HOOK_ENFORCE=1` 预留 deny 路径
- 新增: `install-hooks.sh` 初始化空间时自动生成 `.trae/hooks.json` 与 `.claude/settings.json`；需在 IDE「设置 > Hooks」手动启用后生效
- 优化: 工作区目录改为日期前缀命名 `space/<YYYYMMDD>-<branch>/`（如 `space/20261001-user-login/`），目录按名排序即按创建时间排序；git 分支名与 work_id 保持不带日期，`status.yaml` 新增 `work_dir` 字段，`work.sh` 末尾输出 `WORKSPACE`/`BRANCH` 结果行供调用方解析实际路径，`git-worktree-helper.sh` 与 `check-guidance.sh` 参数同步改为工作区目录名
- 优化: `testcode`/`test`/`run` 重定位为**按需命令**——移出 development 主链路环节映射，不占状态、不阻塞 commit/push/merge/close，AI 不在 code 完成后主动询问或引导；用户需要时直接触发或以 testing 工作流承接，不触发无需任何标记；删除 `testcode_skipped` 跳过机制与字段，三个命令的能力与产物保持不变
- 优化: 框架运行时数据统一收拢至 `.tack/`（log 日志 / backup 回滚备份 / tmp 临时文件 / state 本机状态），不入库、可随时清理
- 优化: skill 更新改为整体覆盖 `script/`、`template/`、`reference/`、`workflow/`（`cmd/` 只增补不覆盖、`rule/` 与 AGENTS.md 保留），临时产物统一落空间 .backup 并及时清理
- 优化: 修复空间标记探测的可靠性——`hook_grep_mark` 统一用 `LC_ALL=C grep` 纯字节匹配，规避 GNU grep 在 UTF-8 locale 下中文模式行为不稳定
- 修复: SKILL.md 与 hook 常量的空间标记文本与 AGENTS.md 实际文本不一致（缺空格），同步修正为「本空间由 tack harness 驱动」

## V0.0.10 (2026-09-30)

- 新增: check-update.sh 自动更新检查——close / evolution / record / help 命令收尾时静默检查新版本（7 天节流、同版本只提醒一次，不在会话开始时抢占任务），提醒附带「本机版本→最新版本」区间的全部更新内容
- 新增: release.sh 发版前校验 CHANGELOG 目标版本段落，缺失即中止；CI 创建 Release 时自动抽取对应段落作为 Release body
- 新增: 发版约定（根 AGENTS.md）——发版前由 AI 全仓扫描新增能力并融入 README（结构不动），覆盖 script/命令/工作流/核心特性四处落点
- 新增: git fetch 命令自动修复本地分支与远程同名分支的上游关联
- 修复: fetch 上游校验为同名分支，错名时自动纠正

## V0.0.9 (2026-09-30)

- 无功能性变更（发布流程维护）

## V0.0.8 (2026-09-29)

- 修复: update 命令补充本机 skill 更新步骤，修复更新后版本号不更新的设计缺口

## V0.0.7 (2026-09-29)

- 无功能性变更（发布流程维护）

## V0.0.6 (2026-09-29)

- 无功能性变更（发布流程维护）

## V0.0.5 (2026-09-29)

- 新增: install.sh 支持管道安装（`curl | sh` 免克隆一键安装，自动下载源码）
- 新增: 空间初始化时自动回填 skill_version 到 AGENTS.md 项目信息区块

## V0.0.4 (2026-09-29)

- 优化: 更新文档规范与配置，优化 wiki 内容定义

## V0.0.3 (2026-09-28)

- 无功能性变更（发布流程维护）

## V0.0.2 (2026-09-28)

- 新增: release.sh 发布脚本——自动压缩未推送提交、同步版本号、打 tag 并推送
- 优化: 重构 tack skill——workflow 状态机、依赖注入式路由与自进化机制
- 新增: workflow 约束——req-context 阶段禁改代码、develop 前置条件、worktree 内编辑

## V0.0.1 (2026-08-28)

- 新增: tack skill 初版——编程工作流引导、harness 骨架与安装脚本
- 新增: GitHub Actions release workflow（推 tag 自动打包发布）
