# academic-ppt-editor Skill

把一篇科研论文组织成**可讲、可核验、可编辑、可迭代**的学术 PPT，并支持**按指令局部
编辑（压缩/扩写/换受众/换语言）、图表插入、多轮版本迭代与回退**。核心链路：论文主线
抽取 → 页级主张与证据映射 → 模板占位符成稿 → 局部编辑 → 逐页 diff → 渲染与复核。

## 目录

```
SKILL.md                       技能主文档（工作流、验证、异常处理、预算）
README.md                      本文件
SUBMISSION.md                  提交说明（好任务/好作品/好效果）
GITHUB_URL.txt                 作品公开链接
scripts/pptx_lib.py            纯标准库 OOXML 读写器（占位符继承版式 + 读写/deck 定位/改字）
scripts/build_pptx.py          slideplan.json + 模板 -> deck.pptx
scripts/edit_deck.py           局部编辑：只改指定页/备注，输出新文件
scripts/diff_deck.py           逐页 diff（added/removed/notes_changed）
scripts/version.py             版本快照 / 列表 / 回退
scripts/pdf_extract.py         论文 PDF -> 页面锚定文本摘要（图/表/公式编号检测）
scripts/validate_pptx.py       deck 结构自检
scripts/render.py              deck -> PDF/PNG 预览（soffice 优先）
scripts/check_result_contract.py  result.json 与 output_contract 核对
scripts/run_all.py             编排：start/extract/inspect-template/build/edit/diff/version/render/finalize
references/result-contract.md  result.json 字段与状态语义
references/slide-plan-schema.md slideplan.json 契约
references/narrative-mapping.md 论文主线提取与页结构设计
references/evidence-rules.md    证据定位、图表插入（引用原图 vs 重绘）与保真规则
references/template-rules.md    模板占位符/字号/配色/溢出规则
references/speaker-notes.md     讲解备注写法
references/edit-rules.md        局部编辑操作与换受众/换语言规则
references/version-rules.md     版本迭代、逐页 diff 与回退
references/ppt-checklist.md     交付前核对清单
assets/demo/                    合成最小示例（明确标注虚构）
```

## 依赖与版本

- Python 3.10+（仅标准库：`zipfile`、`xml.etree.ElementTree`、`json`、`os`、`re`、`difflib`、`subprocess`）。
- **不依赖** python-pptx、pip、LibreOffice。沙箱无 python-pptx/pip 时仍能生成与编辑 deck；
  渲染预览由平台 `office-renderer` 兜底。
- PDF 抽取优先复用已装的 PyMuPDF/pdfplumber/pypdf，无则提示用 `pdf-text-tool`。

## 适用条件与范围

- 输入：一篇论文 PDF（或已抽取文本）、一个 PPTX 模板**或**已有 deck、`case.json`（含
  `case_id`、`output_contract`、可选 `audience/time/max_slides`）。
- 输出：可编辑 `deck.pptx`（占位符继承版式 + 讲解备注）、`deck-edited.pptx`（编辑后）、
  `deck-diff.json`（逐页 diff）、渲染预览、`evidence_map.json`、`slideplan.json`、
  `paper_digest.md`、版本记录与 `result.json`。
- 只负责「论文内容如何变成可讲、可核验、可编辑、可迭代的学术 PPT」；不负责论文精读结论
  生成、科研绘图算法本身、学术写作润色、PPT 软件开发。

## 完整调用步骤

```bash
SKILL_DIR=/skills/weekly-skill

python3 "$SKILL_DIR/scripts/run_all.py" start --root /input --work /app/work --out /app/output
python3 "$SKILL_DIR/scripts/run_all.py" extract --root /input --work /app/work
python3 "$SKILL_DIR/scripts/run_all.py" inspect-template --root /input --work /app/work
# （模型）读 paper_digest.md + template.json，写 work/slideplan.json
python3 "$SKILL_DIR/scripts/run_all.py" build --root /input --work /app/work --out /app/output
python3 "$SKILL_DIR/scripts/version.py" save --deck /app/output/deck.pptx --work /app/work --label "v1 generate"
# （模型，如需编辑）写 work/editplan.json
python3 "$SKILL_DIR/scripts/run_all.py" edit --root /input --work /app/work --out /app/output
python3 "$SKILL_DIR/scripts/run_all.py" diff --root /input --work /app/work --out /app/output
python3 "$SKILL_DIR/scripts/version.py" save --deck /app/output/deck-edited.pptx --work /app/work --label "v2 edited"
python3 "$SKILL_DIR/scripts/run_all.py" render --out /app/output
# （模型）写 evidence_map.json 并回填 result.json 契约字段
python3 "$SKILL_DIR/scripts/validate_pptx.py" /app/output/deck.pptx
python3 "$SKILL_DIR/scripts/check_result_contract.py" --case /input/case.json --result /app/output/result.json --check-files
```

## 关键设计（为什么这样做）

1. **纯标准库 OOXML 写入**：评测沙箱无 python-pptx/pip。`pptx_lib.py` 复制模板 zip 逐字节
   保留母版/版式/主题，占位符只写 `<p:ph type/idx>` 继承几何字号；自动注册
   `[Content_Types].xml`/`_rels`/`sldIdLst`/notesSlides/media。
2. **局部编辑不动母版**：`edit_deck.py` 只改指定页（及备注），输出到新文件，逐条记录
   `changes`，上一版保留可 diff/回退。
3. **逐页 diff + 版本回退**：`diff_deck.py` 输出每页 `added/removed/notes_changed`；
   `version.py` 快照版本并维护 changelog，改坏可回退，说清哪版是交付版。
4. **证据可回溯 + 图表甄别**：每页回指论文图/表/公式/章节/页码，`insertion` 区分
   `cited_original / redrawn_from_data / text_only`，数字单位逐字保真。
5. **模板继承 + 渲染复核**：占位符继承、不覆盖母版配色页脚；结构自检 + 渲染预览，
   换机不崩版。

## 限制与失败处理

- 见 `SKILL.md` 的「异常处理」表：PDF 加密/扫描件、论文缺图、公式为图片、模板损坏、
  字体缺失、页数超限、编辑越界等各有明确处置，均写入 `result.json` 的状态与不确定性。
- 渲染依赖 soffice 或平台 `office-renderer`；两者皆无时 deck 仍交付但预览缺失，状态降级。

## 最小调用示例

`assets/demo/` 是合成输入（虚构论文 + 示例 case + 示例 slideplan + 示例 editplan）：

```bash
python3 scripts/pdf_extract.py --text-file assets/demo/paper.txt --out-dir /tmp/demo
python3 scripts/build_pptx.py --template /path/to/template.pptx \
    --plan assets/demo/slideplan.example.json --out /tmp/demo/demo.pptx
python3 scripts/edit_deck.py --deck /tmp/demo/demo.pptx \
    --plan assets/demo/editplan.example.json --out /tmp/demo/demo-edited.pptx
python3 scripts/diff_deck.py --before /tmp/demo/demo.pptx \
    --after /tmp/demo/demo-edited.pptx --out /tmp/demo/demo-diff.json
```

示意输出标明为示例，不冒充正式案例结果。
