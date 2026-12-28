# 更新日志

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## v1.02（2026-12-28）

截图反馈的界面术语与 F1 中文术语修订，累计修改 **169 条 / 147 条独立文本**。

**首批修订（71 条 / 66 条独立文本）**

- 轮胎：`Slicks`→光头胎、`Wets`→雨胎。
- 比赛数据：`Sectors/Sector`→计时段、`Stops`→进站次数、`Leader`→领先者、
  `Form` 系列统一为状态（`Driver Form`→车手状态、`In Form`→状态正佳、
  `Bad Form`→状态低迷等）。
- 图表与筛选：`Lap Charts`→分圈图表、`Lap Slider`→圈数滑块、
  `Gap To Leader (Graph)`→与领先者差距（图）、`Track Water`→赛道积水、
  `Track Rubber`→赛道橡胶、`Rank`→排名。
- 进站与目标：`Pitlane Time`→维修区通道用时、`Mini Tyre History`→轮胎记录简表、
  `Paused`→已暂停、`Breakdown`→耗时明细/明细、`Off Target`→未达标、
  `On Target`→达标、`Sponsor Objective`→赞助商目标。
- 其他：`Create New Team`→创建新车队，并重写创建车队说明、进站人数规则说明等长句。

**第二批修订（100 条 / 83 条独立文本）**

- 经理与员工：`Player`→经理、`Player Stats`→经理统计、`Chairman's Happiness`→董事长满意度、
  `Happiness`→满意度、`Team Player`→团队合作者、`Free Agent`→待业车手。
- 赛车零件：`Spec Gearboxes` 等 `Spec` 系列统一译为“统一规格…”；
  `Fit Parts`→安装零件、`The breakdown of your team.`→你的车队概况。
- 对比与车队管理：`Compare Driver`→对比车手、`Compare Designer`→对比设计师、
  `Compare Mechanic`→对比技师、`Renew Contact`→续签合同、`Fire`→解雇、`Number 1`→1号。
- 比赛数据与进站：`Points`→积分、`Total`→总计、`F Jack/R Jack`→前/后千斤顶、
  `Mistake Chance`→失误率、`Fixing`→维修、`Fuel Burn`→燃油消耗、
  `{WeeksUntilRace} Days...` 改为“距离{CircuitName}大奖赛开始还有{WeeksUntilRace}天”。
- 赞助与事件：`Sponsor Appeal`→赞助商吸引力、`Slot 1–6`→赞助位1–6、`Home Bonus`→主场奖金、
  `None`→无、`Dilemmas/Dilemma`→两难事件；`GMA` 统一保留缩写。
- 其他长句：统一 `Spec` 文章、目标倒计时与赞助商说明的译法。

**源码**

- 同步更新 `trans/zh_cache.jsonl` 与 `tools/glossary.py`（两批合计 169 条词条、
  147 条独立文本；流水线重建结果与已安装补丁的 14 张本地化表逐行一致）。

---

## v1.01（2026-12-28）

术语审查与显示修正，累计修改 **921 条**本地化词条（873 条独立文本）。

**F1 与赛道术语**

- 统一深度 F1 术语：Pole→杆位、Pit Crew→进站团队、Pit Lane/Pits→维修区通道/维修区、
  Pitwall→维修区指挥墙、Tyre Compound→轮胎配方、Intermediate→半雨胎、Wet→雨胎、
  Slick→光头胎、Safety Car→安全车、Steward→赛事干事、Scrutineering→车检、
  Drive-Through Penalty→通过维修区罚时、Stop-Go Penalty→停站罚时、Retired→退赛、
  Nose→鼻锥、Front Wing→前翼、Rear Wing→尾翼、Chassis→底盘、Floor→底板、
  ERS→ERS（能量回收）、Setup→调校、Stint→一段跑圈、Team Principal→车队领队、
  Reserve Driver→储备车手、Qualifying→排位赛、Practice→练习赛、
  Brake Bias→刹车平衡、Launch Control→起步控制、Pit Exit→维修区出口、
  Pit Stacking→双车排队进站、Pit Ranking→进站排名、Blue Flag→蓝旗 等。
- 修正典型误译：安全赛车/物理安全车→安全车/实体安全车、化合物→轮胎配方、
  免下车服务罚款→通过维修区罚时、停走处罚→停站罚时、机箱→底盘、
  综合楼/楼面→底板、高级地球资源卫星→ERS、发射控制→起步控制、
  跨接起动→抢跑、离轨限制→赛道限制、剧透→尾翼/扰流板等。

**UI 与显示修正**

- 排名序数词 `1st`–`100th` 全部统一为“第1”–“第100”，修复原机翻的
  “月1”“月5”“45次”“60岁”“21 日”等错误。
- `Track Grip` 由“跟踪夹点”改为“赛道抓地力”；`PACE` 由“步伐”改为“配速”。
- 修正原 v1.0 中 5 个字体缺字词条（如“两难抉择”“分辨率”等），中文用字全部可正常显示。

**源码**

- 同步更新 `trans/zh_cache.jsonl`（873 条译文）与 `tools/glossary.py`（15 条整句覆盖），
  流水线重建结果与已安装补丁的 14 张本地化表逐行一致。

---

## v1.0（2026-10-12）

首个完整版本。

**汉化范围**

- 14 张本地化表全部翻译，共 **12,944 行 / 11,605 条独立文本**，覆盖率 100%，
  没有一条回退成英文。
- 覆盖界面与 HUD、邮件与消息、两难事件、赛前训话、赛事解说、媒体新闻、采访、
  社交媒体、教程、模拟与规则说明、车队电台字幕、国籍人名、挑战模式。

**字体**

- 重建 11 个 TextMesh Pro 字体图集，每个补上 **2,424 个中文字形**
  （含全角标点），图集从 1024² / 2048² 扩到 4096²。
- 原图集内容像素级保留；中文字形的五个度量与游戏自带拉丁字形的平均误差
  在 **0.15 像素**以内。
- 按字重分别使用 Medium / Bold / Regular / Light / Thin，对应游戏里不同的字体槽位。

**术语**

- 新增 `tools/glossary.py`：**607 条**整句覆盖 + **38 条**短语修正，
  修正通用翻译引擎在没有上下文时的误译（Drivers 译成司机、Race 译成种族、
  Suspension 译成悬浮液、Session 译成会话等）。
- 另有 **61 条**词条有意保留拉丁字母（按键名、F1-F12、赛事缩写、格式串），
  集中在 `KEEP_LATIN` 白名单里。

**工具链**

- `tools/markup.py`：把 `<标签>`、`{变量}`、换行统一转成 `{n}` 占位符。
  实测 `[[Vn]]` 会被引擎删掉或改写成日期，`%{`、`${`、`0{` 会被当成
  货币/千分位/printf 格式吃掉左花括号，所以改成「把紧贴占位符的无字母串并入占位符」。
- `tools/translate.py`：三轮降级翻译（整句、按行、按片段），带磁盘缓存、
  可断点续传、占位符完整性校验。第一轮即通过 98.6%。
- `tools/tmpfont.py`：TextMesh Pro 1.0 字体资产的手工序列化，
  与游戏原文件**逐字节对齐**（读一遍写一遍要求二进制完全一致）。
- `tools/sdf.py` / `tools/cjkfont.py`：距离场字形生成与图集打包。
- `tools/verify.py` / `tools/accept.py` / `tools/preview.py`：三层校验，
  其中 `accept.py` 的 42 项检查直接读已安装到游戏里的文件。

**安装**

- `installer/安装汉化.bat`：自动定位游戏（依次检查补丁目录附近、Steam 注册表、
  默认安装位置，最后提示手动输入），备份原文件，带「防止把汉化版误当原版备份」的保护。
- `installer/卸载还原.bat`：从备份还原英文原版。

**已知限制**

- 19 段 `MM_RadioMessage_*` 语音音效未替换（无法可靠对应台词，且无合适的中文 TTS 音源），
  对应的字幕文本已汉化。
- 玩家自定义名称的输入框仍不能输入中文（Unity 5.3 的 IME 限制）。
- 111 条（约 0.9%）句子里的变量在中文里的位置与英文不同，属按中文语序调整的结果。
