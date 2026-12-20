# 学术 PPT 生成与编辑 Skill —— 提交说明

## 好任务

把科研材料「翻译」成幻灯片，是几乎每个科研人员反复要做的事：组会、开题与中期、答辩、
项目评审、基金申请。难点不在把段落复制进页面，而在**取舍与重排**——哪些结果值得单独
占一页、方法压到几条、图 3 和图 4 谁先出现、一页放几个要点听众才跟得上。

现有 AI 工具在这个场景的失败相当集中：把摘要/段落整段塞进文本框压满页面；关键数字抄错
或按印象取整、图注与图上标注对不上；图表放一张占位图或凭空生成的曲线；模板字体/配色/
页脚被覆盖；改一页时顺手改坏母版和后面所有页；导出 PDF 后字体被替换、文字溢出、图片被
裁掉；多轮迭代后无法回到上一版、说不清哪版是交付版。

这道题值得做，是因为它卡在「科研内容 → 可交付、可迭代的学术沟通」这一真实高频环节：
判断做对与否，不看页数与模板数量，而看——**主线是否与论文自身贡献一致；每页能否回溯到
论文的图/表/章节/数据；成品能否在指定模板中打开、播放、编辑，改得动、改坏能回退，并被
他人按逐页 diff 与版本记录复跑复核**。这是一个可复跑、可检查、可独立验证价值的最小单元。

## 好作品

本作品是一个可被 Agent 调用的 Skill（`academic-ppt-editor`），覆盖**生成 + 编辑 + 图表
插入 + 迭代**四段，输入论文与模板（或已有 deck），输出可编辑、可回溯、可复核、可回退的
学术演示。

**关键流程**

1. `start`：扫描输入，定位 case.json / task.md / 论文 PDF / 模板 PPTX，落盘 brief 与
   result.json 骨架（partial）。
2. `extract`：论文抽成页面锚定文本摘要，检测图/表/公式编号。
3. `inspect-template`：解析模板版式与占位符。
4. 模型按 `narrative-mapping.md` 设计页序与一页一主张，写 `slideplan.json`。
5. `build`：`pptx_lib.py` 用**纯标准库**生成 `deck.pptx`——复制模板 zip 保留母版/版式/
   主题，占位符只写 `<p:ph type/idx>` 继承几何字号。
6. `edit`（按需）：`edit_deck.py` 只改指定页/备注、输出新文件、不动母版；`diff_deck.py`
   出逐页 diff；`version.py` 快照与回退。
7. `render`：soffice 优先渲染 PDF/PNG，无则 office-renderer 兜底。
8. 模型写 `evidence_map.json` 并回填 `result.json` 契约字段。
9. `finalize`：结构自检 + 契约核对。

**输入输出**：输入 `/input/case.json`、`task.md`、论文 PDF、模板/起始 deck；输出
`deck.pptx`（可编辑、含备注）、`deck-edited.pptx`、`deck-diff.json`、渲染预览、
`evidence_map.json`、`slideplan.json`、`paper_digest.md`、版本记录、`result.json`。

**适用条件**：论文 PDF 或已抽取文本 + PPTX 模板（或已有 deck 要编辑）。只负责「论文内容
如何变成可讲、可核验、可编辑、可迭代的学术 PPT」。

## 好效果

**相对基础 Agent 的增益**：基础 Agent 通常直接调 python-pptx（沙箱不可用）或把段落切块
贴进页面，且改版无法 diff/回退；本 Skill 用纯标准库 OOXML 写入保证无 pip 环境可运行，
用占位符继承保证模板版式不崩，用局部编辑 + 逐页 diff + 版本回退保证多轮迭代可复核。

**关键改进点**（对应评分维度）：

- *页序规划与模板槽位填充*：一页一个 claim，页序「问题→做法→证据→结论」，占位符按
  `type/idx` 继承版式，处理无 type 的正文占位符。
- *图表数据绑定与局部编辑*：`evidence_map` 区分 `cited_original / redrawn_from_data /
  text_only`，防张冠李戴；`edit_deck.py` 只改目标页、不动母版。
- *逐页 diff 与版本记录*：`deck-diff.json` 记录每页增删与备注变化；`version.py` 快照 +
  changelog + rollback，说清交付版。
- *导出校验*：`validate_pptx.py` 结构自检 + 渲染预览，换机不崩版。
- *可核验性（逐页记录 + 质量门禁）*：`inspect_deck.py` 自动产出每页 `page_records`（版式/
  占位符/图/备注/偏差）与 `template_inheritance`（母版/版式/主题字体配色），写进 `result.json`
  供逐页复核；`check_plan.py` 在 build 前门禁 slideplan 完整性（claim/evidence/备注/页数），
  `finalize` 自动跑「check-plan + assemble + 结构 + 契约」四重核验，不依赖模型手写 result.json。

**公平对照方式**：同输入、同模板、同版本下，比较基础 Agent 与加载本 Skill 的结果，从
页级正确性、主线清晰度、版面合规、编辑可复核性量化（数字保真率、编号对齐率、结构校验
通过率、diff 完整性、返工/重排次数、端到端耗时）。文字自述不替代运行证据，正式对照由
平台以固定案例执行。

**资源可复用**：Skill 本体、纯标准库脚本、页级大纲模板、编辑计划模板、证据映射表模板、
版本/changelog 约定与核对清单均可独立复用；`assets/demo/` 提供最小调用示例（合成、已
标注虚构）。
