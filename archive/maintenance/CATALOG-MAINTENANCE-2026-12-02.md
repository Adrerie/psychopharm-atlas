# 目录与维护规范复核（2026-12-02）

本记录汇总本次维护审阅与实际修改，不构成新的药物研究轮次。

## 目录整理

- 对六个核心 ATC 目录的 294 个五级编码逐行检查，核对中文名称栏、档案链接与身份核验来源字段。
- 将 52 份药物档案标题中已有依据的中文名称或译名同步到目录。
- 将 14 条未指定完整成分的 ATC 复方类别改为描述性中文名称，不将其解释为具体药品产品。
- 其余 32 个药物条目没有可从现有档案确认的中文名称，继续保留「待核实」，不自行拟定译名。
- 将目录列名「中文标签」调整为「中文名／译名」，并说明目录名称不等同于中国药品监管核准名。
- 将「身份链接」调整为「身份核验来源」，因为单元格记录的是核验来源与链接状态，不是实际 URL。
- 修正 N06A 的身份核验统计。名称检索命中为 4 项，官方索引外的零命中为 1 项，合计覆盖 68 个编码。

## 入口与规范

- 修复 `catalog/index.md` 中指向旧 Wave 17 计划路径的链接，改为历史归档入口。
- 更新 `catalog/related.md` 的最后维护日期。
- 在药物模板中加入 `basic` 档案必需的「临床现状」与「研究处置」字段。
- 删除模板中指向不存在的 `analysis/example.md` 的示例链接，改为要求填写实际存在的专题链接。
- 统一 `AGENTS.md`、`STYLE.md`、`README.md` 对生命周期字段的说明。所有 `basic` 档案必须填写这两项；由 `basic` 升级的档案可以保留；直接建立为 `reviewed/indexed` 的档案不强制增加。
- 本次没有修改药物正文、证据等级、评分或药物总数。

## 验收记录

- 药物档案：384 份。
- 专题分析：30 份。
- 核心 ATC 五级编码：294 个。
- 核心 ATC 独立档案：280 份。
- 跨组补充目录：91 项，其中 89 项有对应药物档案，2 项为分类或待核实记录。
- 六个核心 ATC 目录中的药物档案链接均可在仓库树中解析。
- 根目录说明、六个 ATC 目录、目录索引、跨组目录、专题索引、检索记录、模板及历史归档文档的本地相对链接已检查。发现的模板示例链接已移除。
- 未发现仍指向已删除 Wave 17 计划路径的目录索引引用。

本次维护保留了尚无可靠中文名称的 32 个条目。后续只有在取得可核对的通行译名或官方中文名称来源时才更新。

## 保留待核实的中文名称

以下 32 项在现有药物档案中没有可核对的中文名称来源，目录继续保留英文通用名与「待核实」标记。后续如取得可靠的通行译名或官方中文名称，再单独更新。

- **N05A（16）**：`triflupromazine`、`chlorproethazine`、`dixyrazine`、`thiopropazate`、`acetophenazine`、`thioproperazine`、`butaperazine`、`trifluperidol`、`moperone`、`fluanisone`、`molindone`、`clopenthixol`、`sultopride`、`prothipendyl`、`mosapramine`、`xanomeline and trospium`。
- **N05B（3）**：`gedocarnil`、`etifoxine`、`fabomotizole`。
- **N05C（5）**：`vinbarbital`、`reposal`、`doxefazepam`、`bromisoval`、`carbromal`。
- **N06A（5）**：`opipramol`、`dibenzepin`、`iprindole`、`quinupramine`、`brexanolone`。
- **N06B（3）**：`pirisudanol`、`linopirdine`、`temgicoluril`。

## 远程分支

本次复核时，远程仍保留 23 条非 `main` 历史分支。此前逐一比较时均未发现领先于 `main` 的独有提交；当前分支列表仍显示这些分支。当前 GitHub 连接仅提供分支读取能力，没有远程分支删除操作。删除需由仓库维护者在本地执行 `git push origin --delete <branch>`，或使用具备删除分支权限的 GitHub 入口。
