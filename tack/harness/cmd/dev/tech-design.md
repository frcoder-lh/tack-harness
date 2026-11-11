---
command: tech-design
short: td
triggers: 技术方案, 技术文档, 技术评审, tech-design, technical design, tech doc, tech review
params: [story 目录名（可选，默认唯一 story 或由用户选择）]
summary: 仅当用户主动要求正式评审时，按技术模板将目标 story 已确认的 spec 与 plan 重组为技术评审文档 doc/tech-design.md（内容全部来自 spec/plan，不新增设计决策；用户未要求时不创建、不修改；多 story 需分别评审时按 story 命名）
---

# tech-design 技术评审文档（按需）

> development 工作流 planning 的按需环节：仅当用户主动要求正式评审时生成或更新。
> 定位：把 spec.md 与 plan.md 按技术模板重组为评审文档，内容全部来源于两者，不新增设计、不新增决策。
> 用户未主动要求时，任何环节都不创建、不修改本文件；spec/plan 变更后也不自动同步。
> code 阶段以 spec.md 与 plan.md 为实现依据，本文件只用于评审呈现。
> 发现评审所需信息缺失时，回补 spec/plan（走 `fix`）后重新生成，不在本文档另起口径。

## 前置准入条件

- 已确定当前工作区 `$work` 与目标 story（参数指定；未指定时只有一个 story 直接使用，多个时由用户选择）
- 目标 story 的 spec/plan 已确认且回执有效，缺失回执时按已有文档与授权补核
- 用户已主动要求生成或更新技术评审文档（未主动要求时不创建、不修改）

## 指令内容

按 `harness/rule/execution-efficiency.md` 先建立目标章节到已确认 spec/plan 小节的映射；迭代时只读取变化来源及受影响章节，统一审阅新增决策。目标 story 的准入按确认回执核对。

1. **回写环节状态**
   - 动作: 执行 `sh $root/harness/script/work-status.sh $work/status.yaml set stage tech-design next "生成并确认 doc/tech-design.md"`（自动刷新 updated_at）

2. **读取模板与分析产物**
   - 输入: `$root/harness/template/tech-design.md`、`$work/story/<story>/spec.md`、`$work/story/<story>/plan.md`（执行前重新读取，尊重本地最新内容）
   - 动作: 对照模板章节，必要时按 `harness/rule/wiki-read.md` 查阅 `$root/wiki/<project>/` 与 `$work/doc/analysis/` 中的服务与配置信息；核对 spec 与 plan 的口径一致
   - 加载纪律: 遵守 `harness/rule/context-loading.md`，按技术点关键词定位 wiki 小节与代码文件（数据模型、接口、配置）

3. **生成技术评审文档**
   - 动作: 在 **`$work/doc/tech-design.md`**（单一 story 评审）或 **`$work/doc/tech-design-<story>.md`**（工作区有多个 story、需分别评审）按模板输出：需求回顾与方案概述（来源 spec）、架构与模块划分、数据流、详细设计（数据模型/API/核心逻辑/异常处理）、技术选型、安全与性能设计、部署与上线方案（来源 plan）、风险与待确认
   - 来源要求: 每个章节标注来源（spec.md / plan.md 及对应位置），内容可在两份文档中找到依据；不得出现两份文档中没有的内容
   - 纪律: 只做评审化重组与呈现，不新增设计事实、不新增决策；确需补充时回补 spec/plan 后重新生成；本命令之外的环节（spec/plan/fix/code 等）不改动本文件，spec/plan 更新后仅在本命令被用户主动触发时重新生成
   - 多服务场景明确服务边界与调用关系，与 spec.md 的边界约定保持一致

4. **审阅与外链**
   - 输入: 用户审阅意见
   - 动作: 按意见修订并经用户确认；若团队用飞书等承载技术文档，执行 `sh $root/harness/script/work-status.sh $work/status.yaml set tech_doc_url "<url>"` 回填外链

5. **回写完成状态**
   - 动作: 执行 `sh $root/harness/script/work-status.sh $work/status.yaml set progress.tech-design true next "执行 code 开始逐任务开发"`

## 框架自动提交（无需用户操作）

- 动作: 执行 `sh $root/harness/script/space.sh commit $root "chore(tack): tech-design <branch>" "$work/doc/tech-design.md" "$work/doc/tech-design-<story>.md" "$work/status.yaml"`，把 `doc/tech-design*.md` 与 status.yaml 的变更自动提交到 tack 空间根仓库；无变更自动跳过
- 边界: 遵守 `harness/rule/git-boundary.md`

## 后置完成检验

- [ ] `$work/doc/tech-design.md`（或多 story 时的 `doc/tech-design-<story>.md`）章节与模板一致，覆盖 spec/plan 全部范围
- [ ] 用户主动要求了本次生成/更新；每个章节标注来源，内容可在 spec.md / plan.md 找到依据，无两份文档之外的内容与新增决策
- [ ] 影响的服务/仓库清单明确，边界与 spec 一致
- [ ] 用户/评审人已审阅确认；外链（如有）已回填
- [ ] `$work/status.yaml` 已同步（progress.tech-design=true）

## 下一步建议

- 执行 `code` 按 status.yaml 的 tasks 列表逐任务开发
