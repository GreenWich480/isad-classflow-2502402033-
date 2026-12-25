# CHANGELOG · ClassFlow 期末项目

> 语义化版本：v1.0 = 课程组基线；v1.1 = Week 15 实施（A4 + A5 + A2 初版）；v1.2 = 2026-12-18 复核修订（A1、A2 补强、内联同源、A5 口径更正、测试 73 断言、文档一致性）；v1.3 = 2026-12-22 双机联动扩展 + 苏州大学风格单文件最终成果网页 + 打开即用优化（局域网中继 + 双角色网站 + 真实代码桥接器 + 本机免口令/零输入进入/一键发布，01–11 与 73 断言零回归）。
> 作者：2502402033-张辰宇｜提交仓库：`https://github.com/GreenWich480/isad-classflow-2502402033`
> 所有示例数据均为虚构；未对生产云端执行写入/删除；未提交真实 PII 或 PAT；基线 `classflow-cloud.js:17` 的明文 `teacherCode` 为继承项（A3 未实施，不宣称源码零明文）。

## [v1.3] - 2026-12-22 · 双机联动扩展（现场双机演示）

### 改动原因
现场演示改为**两台机器联动**：一台答题，另一台软件需实时反映对端情况。原有 `10`/`11` 演示台均为单机内存 Mock，无法跨机；直接写课程线上云端三表又违反考试 1.2 第 3 条数据边界。故新增零依赖局域网中继与双角色网站，且**不修改**已通过 73 断言的 `05-实施成果/` 源码。

### 新增文件（均在 `12-双机联动/`）
- `server.js`：Node 原生 HTTP + SSE 中继；单调递增 `rev` 广播与 `?since=rev` 补拉去重；服务端教师口令校验与会话令牌（仅 Authorization 头 / SSE token 参数，不用 Cookie，避免同浏览器双标签权限串台）；答案键/解释/正确率/他人答卷明细仅教师令牌可见；在线心跳、弹幕、题目、答卷、签到、统计口径与 core 一致；快照持久化到 `data/rooms/`（`.gitignore`）；静态站点服务。
- `relay-sdk.js`：预注入 `window.WorkBuddyCloud` 的兼容桥接器，SSE 镜像 + POST 动作，使未改动的 `classflow.js` / `classflow-cloud.js` 可直接双机运行。
- `relay-auth-adapter.js`：运行时清空基线明文 `teacherCode` 并改由服务端同步校验，联动模式下实现 A3 要求（基线文件本身不动，边界如实说明）。
- `index.html` / `styles.css` / `app.js`：双角色实时网站（教师控制台、学生答题端、大屏总览），mobile-first、浅/深主题、a11y；A1/A4/A5 复用 `05-实施成果/classflow-core.js`；含空状态、降级提示、CSV、9 文件档案包与隐私自检。
- `classflow-real.html`：真实 `classflow.js` + `classflow-cloud.js` + 桥接器的双机联动页。
- `使用指南.md`：双机启动、局域网/热点/同机双窗口预案、7 分钟演示流程、Q&A、故障排查与诚实边界。
- `tests/run-relay-tests.js`（54 断言，含根路径最终成果首页与本机免口令边界）、`tests/browser-check.js`（headless Edge + CDP 32 断言）、`tests/final-page-check.js`（11 断言）、`tests/standalone-check.js`（20 断言，file:// 双击离线场景）、`tests/standalone-http-check.js`（9 断言，HTTP 直连中继发题与学生链接直达）、`screenshots/`（8 张真实渲染截图）。

### 最终成果首页（单文件完整版）
- `E:\ClassFlow-最终成果-独立完整版.html`（同步为 `E:\index.html`，站点根 `/`）：**零外部依赖单文件**，内嵌全部 CSS/JS、压缩截图（base64）、文档摘要，以及两套可运行工作区（双机联动台 + 真实代码联动页），通过页内 iframe 与 `postMessage` 切换，**点击任何按钮都不会跳转外部文件**；双击 `file://` 即可离线浏览全部成果，启动中继后填写教师机地址即可双机联动。
- 视觉：苏州大学元素致敬——双圆徽记与「养天地正气，法古今完人」校训、东吴绛红与鎏金配色、东吴门与钟楼线稿、江南水波与花窗纹样；三角色直达、课堂号联动、中继状态探测、成果矩阵、真实截图灯箱、演示流程与交付物索引；深浅主题、mobile-first、打印友好；非官方标识文件，页脚已如实标注。
- 构建链：`12-双机联动/home-template.html` + `tests/build-standalone.js` + `tests/compress-thumbs.js` 可幂等重建；`server.js` 根路径 `/` 指向该首页；`12-双机联动/index.html` 顶栏补「← 成果首页」入口。

### 打开即用优化（现场演示友好性，2026-12-22 追加）
针对现场「复制口令 → 登录 → 填表发题 → 学生手输昵称」步骤多、易出错的问题，做了 6 处减负，且不削弱安全边界：
- **教师机本机免口令**：`/api/teacher/login` 接受 `{auto:true}`，仅当请求来源是环回地址或本机自己的网卡 IP 时，签发/复用在用教师令牌（幂等、不挤掉已登录教师）；远程设备仍返回 403 并要求口令；`CF_TEACHER_AUTO=0` 可一键关闭。登录成功后前端自动隐藏口令入口。
- **学生机链接自动带局域网 IP**：`/api/health` 增 `port` / `lanBase` / `autoLogin`；教师端用 `127.0.0.1` 打开时，学生机链接与「演示三步」里的地址自动替换为局域网 IP（多网卡时提供下拉切换），短链 `http://<IP>:<PORT>/?room=<课堂>&view=student`。
- **学生打开即答题（零输入）**：`?view=student` 直达工作区，前端自动分配/沿用「同学NN」昵称并加入课堂；教师端隐藏口令入口与「复制双机链接」，避免学生误点。
- **一键发布示例题**：`填充示例题` 改为「一键发布示例题」，单击直接推送（内置 3 道示例题循环），自定义题目表单折叠为可选。
- **教师端「演示三步」引导条**：① 学生机打开链接（可复制，学生进入自动打勾）→ ② 一键发布示例题 → ③ 看统计 / 发起签到；每步完成自动打勾并显示实时人数。
- **连接与隔离稳健性**：中继未启动时不再反复建 SSE，改为每 3 秒探测并显示「中继未启动」友好提示，服务器启动后自动连上；`clientId` / 昵称 / 角色 / 令牌改为标签页级 `sessionStorage` 隔离（同浏览器「教师窗口 + 学生窗口」是两个独立设备，不再互相覆盖在线状态或串用令牌），并修复了浏览器测试中偶发的在线人数抖动。
- 控制台输出改为两条「点开即用」地址（① 教师机 `/?view=teacher`，② 学生机局域网地址），口令降级为远程设备备用。

### 验证命令与结果（真实执行，Node v22.23.4）
```
node --check 12-双机联动/server.js relay-sdk.js relay-auth-adapter.js app.js  → OK
node 12-双机联动/tests/run-relay-tests.js                                    → PASS=54 FAIL=0 TOTAL=54
node 12-双机联动/tests/browser-check.js                                      → PASS=32 FAIL=0 TOTAL=32
node 12-双机联动/tests/final-page-check.js                                   → PASS=11 FAIL=0 TOTAL=11
node 12-双机联动/tests/standalone-check.js                                   → PASS=20 FAIL=0 TOTAL=20
node 12-双机联动/tests/standalone-http-check.js                              → PASS=9  FAIL=0 TOTAL=9
node 05-实施成果/tests/run-tests.js                                          → PASS=73 FAIL=0 TOTAL=73（零回归）
合计 199 断言，FAIL=0
```
真实输出归档：`08-AI交互过程证明/D8-07-双机联动实际运行输出-2026-12-22.txt`。

### 兼容性、边界与本期仍不做
- `05-实施成果/` 与 `01`–`11` 全部保留未改（仅 `10-课堂演示指南.md` 增加 12 索引）；v1.0 五类功能不受影响；73 断言零回归。
- 不写课程线上生产云端；课堂快照仅存教师本机 `12-双机联动/data/rooms/`（含答案键，已忽略，不入仓）。
- 「本机免口令」仅对教师机本机来源生效（环回或本机网卡 IP），关闭开关 `CF_TEACHER_AUTO=0` 后所有设备都要口令；测试覆盖「关闭后自动鉴权 403」「自动鉴权不返回明文口令」「复用令牌不挤掉已有教师会话」。
- 联动模式新增公平机制：同一昵称对同题仅可提交一次；签到同一场次不可重复。
- 基线 `classflow-cloud.js:17` 的明文教师口令仍在（Week 15 未改动交付物）；本模式运行时清空并服务端校验，不混同宣称。
- 未实现 HTTPS/账号体系、万人并发；在线状态基于 25 秒心跳超时。

### 名单 / 多学生 / 点名导出修复与增强（2026-12-22 晚）
- **名单外部文件导入**：新增真实文件选择 + 拖拽导入（`.xlsx` / `.csv` / `.tsv` / `.txt`，自动识别 UTF-8 / GBK 与表头别名；零依赖解析 `.xlsx` 第一个工作表），校验后自动保存到课堂；修复原 `validateRosterRows` 字段名错配导致预览/档案包名单为空的问题。
- **多学生同时测试**：新增「＋新开一个学生窗口」（独立身份）、名单学生「全部进入 / 模拟提交当前题（随机或指定选项）/ 模拟全员签到 / 清除模拟数据」；复制标签页时通过 BroadcastChannel 探测并自动换发 clientId 与自动昵称；服务端拒绝在线重名顶号。
- **点名表与导出**：签到卡片按名单逐人显示已签到/未签到/请假，汇总应到/已签到/未签到，支持教师「补签 / 撤销」；新增「导出点名表 CSV」（逐人状态、时间、方式、是否在名单）与「导出班级名单 CSV」，UTF-8 带 BOM 可直接用 Excel 打开。
- **数据边界**：名单仅教师快照可见（学生快照不下发）；模拟数据带 `simulated` 标记，清除模拟不影响真实作答/签到/教师人工补签；重置课堂保留名单。
- **新增测试**：`tests/roster-sim-tests.js`（40 断言）与 `tests/roster-ui-check.js`（26 断言，含真实 ZIP+sharedStrings 的 `.xlsx` 导入与导出文件内容校验），合计 **265 断言 FAIL=0**；重新构建单文件成果页（同步 `E://index.html`）。

## [v1.2] - 2026-12-18 · 复核修订

### 改动文件
- `05-实施成果/classflow.js`（A1 接入、A2 游标/去重/防重叠、A5 答案键隔离与盐弹窗/下载、统计与归档函数）
- `05-实施成果/classflow-cloud.js`（`poll` 降级/防重叠/幂等；业务方法签名不变）
- `05-实施成果/classflow-core.js`（`validateRosterRows`、`sanitizeQuestions/sanitizeStats/archiveStatsCsv`、`computeStats` 空答案键修复、`utf8Length` 浏览器兼容、`privacyCheck`）
- `05-实施成果/tools/sync-inline-core.js`（**新增**：从 core 生成 `classflow.js` 内联块，含 `privacyCheck`）
- `05-实施成果/tests/run-tests.js`（**扩展至 73 条断言**；新增 A1、内联一致性、A2、schema、3 条回归）
- `05-实施成果/tests/demo-fixture.js`（**新增**：5 学生/3 弹幕/1 题/11 答卷，A 正确）
- `05-实施成果/tests/make-sample.js`（**新增**：清理旧样本后由 `buildArchive()` 重生成）
- `05-实施成果/schema/archive-fields.json`（**新增**：9 文件字段/禁带字段/隐私约束；`file_list` 覆盖其余 8 文件）
- `05-实施成果/data/classflow/demo-isad/demo-001/*`（**重生成**：9 文件；A=6/10=60%；无答案键）
- `05-实施成果/README.md`（文件清单、部署、落点、边界与证据更新）
- `04-详细设计.md`（答案键隔离、`answers.csv` 假名化明细、手动 Git、公平机制、“42501”出处、时序/异常态、缺陷与 73 断言）
- `06-测试报告.md`（73 断言、16 用例执行状态、4 个真实缺陷、回归与待现场项）
- `07-部署交付.md`（自建仓库/remote 安全流程、数据入仓、回滚、监控、工时、Issue/现场模板、检查清单）
- `08-AI交互过程证明.md`（新增 D8-06；D8-01~05 保留并注明历史；核验证据更新）
- `09-网页设计原型.html`（改为加载真实 `classflow-core.js`，对齐样本 A=6/10=60%、答案键隔离、下载全部）
- `10-课堂演示台.html`、`10-课堂演示指南.md`、`10` 相关 6 张截图（真实 core 逻辑、本地 mock、A1/A4/A5/空状态/隐私反例）
- `11-真实代码演示台.html`、`11-mock-sdk.js`、`11-demo.css`、`11-真实代码演示说明.md`、`11` 相关 4 张截图（真实 `classflow.js`/`classflow-cloud.js` + 假 SDK）
- `CHANGELOG.md`、`最终成果总览.md`（本文件与总览更新）

> 注：`01`/`02`/`03`/`docs/week14-handoff.md` 同步修订为 16 用例/7 故事/8 NFR/A1+A2 已实施；提交包外层的 `apply-to-baseline.ps1`、`提交说明.md`、`提交Issue正文.md` 不属于仓库内交付物。

### 改动原因
- **A1**：基线 `confirmImport()` 对重复学号仅静默跳过，非法学号（非 8–12 位数字）与专业缺失无反馈（P-05）；补齐行号提示、预览高亮、成功/跳过汇总与追加模式比对（FR-01/12）。
- **A2**：基线 `poll` 静默吞错、无降级/防重叠；窗口可见补拉曾重置游标且无显式去重，造成重复拉取/展示（P-03、D-BUG-02/04）。
- **A5 口径**：旧稿称 `questions.json` 含答案索引、`answers.csv` 不含个人明细、档案包沿用 `getOnlineSha/putOnline` 自动提交，均与实现/安全目标不符；统一为“答案键不入档、`answers.csv` 假名化明细、手动 Git 提交”（FR-03~06）。
- **内联/样本一致性**：旧内联核心缺 `privacyCheck`、`utf8Length` 依赖 `Buffer`，旧样本含答案键且与统计不一致（D-BUG-03）；改为同源生成 + 样本重生成 + 断言锁定。
- **测试可信度**：断言由 25 扩至 73，覆盖 A1/A2/内联/样本/schema 与 3 条回归；缺陷由 2 个增至 4 个真实记录。
- **文档一致性**：修正样本方向（B→A）、测试数字、A3/凭据/自动提交/防重复作答等表述，支撑现场与判卷复核。

### 关键实现
- **A1**：`classflow-core.js:validateRosterRows(rows, mapping, options)` 返回逐行 `flags/messages/skip/tableRow` 与 `summary{total, importable, skipped, duplicate, invalidId, missingMajor, empty, warnings}`；`classflow.js:refreshPreview` 按结果渲染汇总、行号提示、`cf-row-dup`/`cf-row-warn` 高亮与“确认导入（可导入 N 行）”；`confirmImport` 写入可导入行并 `showImportSuccess` 显示“成功 N 行 / 跳过 M 行”及明细；追加模式与现有名单比对重复；非法学号不跳过（按占位/缺省学号导入），专业缺失填“未填写”。
- **A2**：`classflow-cloud.js:poll` 增加 `consecutiveFails`/`MAX_FAILS=3`、`inFlight`、`degraded`、`classflow:degraded`（`detail:{on,fails}`）、`stop` 幂等；`classflow.js` 监听降级 toast；`startLiveSync(resetCursors)` 首次/切换身份重置、窗口可见 `startLiveSync(false)` 保留 `lastDm/lastQ`；`seenDm/seenQ` 显式去重；隐藏时 `stopLiveSync()` 暂停。
- **A4**：`computeStats` 先判答案键有效（`null/undefined/""/越界` → `correctRate=null`），有效=整数且 `0≤choice<n`，分母=有效作答人数；`statsToCsv`（教师主动导出，含正确项行）；`showStats` 展示有效/无效、占比、正确率、口径、空状态，缺失答案键显示 `N/A`；`statsCsv` 分支下载 `stats-q<qid>.csv`。
- **A5**：`openArchiveDialog`（校验教师/课堂、课程/课堂/盐、盐存本机 `localStorage`）→ `collectArchiveData`（弹幕/题目 100/页分页；逐题 `fetchAnswers` 上限 500；单题失败不阻断）→ `buildArchive`（9 文件；`manifest.file_list` 8 项）→ `exportArchive`（运行时姓名/学号/教师口令 `privacyCheck`，不通过即中止）→ `showArchiveResult`（逐个下载/下载全部 9 个）；**不自动下载、不自动提交**；`questions.json` 白名单剔除 `answer_index`/`explanation`；`stats.json` 无 `answerIndex`；`stats.csv` “合计”行给正确率；`answers.csv` 保留 id/题号/用户哈希/选项/提交时间（假名化明细）。
- **内联与工具**：`tools/sync-inline-core.js` 将 `classflow-core.js` 同步到 `classflow.js` 的 `BEGIN/END INLINE CORE` 块（含 `privacyCheck`）；`utf8Length` 用 `TextEncoder` 优先、`Buffer` 兼容、兜底；`classflow.js` 暴露 `window.ClassFlow.validateRows` 等供检查。
- **样本与规范**：`tests/demo-fixture.js` + `make-sample.js` 生成 5 学生/3 弹幕/1 题/11 答卷（10 有效 + 1 无效）、A=6/10=60%；`schema/archive-fields.json` 定义 9 文件字段、禁带字段与隐私约束；`manifest.file_list` 明确排除 manifest 自身、恰好覆盖其余 8 文件。
- **缺陷修复**：D-BUG-01 空答案键误算；D-BUG-02 轮询吞错空转；D-BUG-03 内联缺 `privacyCheck`/`Buffer` 依赖 + 旧样本答案键/不一致；D-BUG-04 可见补拉重置游标/无显式去重（详见 `06` §4）。

### 验证命令与结果（2026-12-18 实际执行，Node v24.22.3）
| 命令 | 结果 |
| --- | --- |
| `node --check classflow.js` | OK（Exit 0） |
| `node --check classflow-cloud.js` | OK（Exit 0） |
| `node --check classflow-core.js` | OK（Exit 0） |
| `node --check tools/sync-inline-core.js` | OK（Exit 0） |
| `node tests/run-tests.js` | **PASS=73 FAIL=0 TOTAL=73**（Exit 0） |
| `node tests/make-sample.js` | 生成 9 文件；隐私自检 `{"ok":true,"hits":[]}` |
| 样本核对 | 5 学生/3 弹幕/1 题/11 答卷；A=6/10=60%；有效 10/无效 1；`answers.csv` 11 行；`manifest.file_list` 8 项；磁盘与 `buildArchive()` 输出逐字节一致 |
| 答案列隔离 | `questions.json` 无 `answer_index`/`explanation`；`stats.json` 无 `answerIndex`；`stats.csv` 含“合计”行且无答案索引 |
| 内联一致性 | 内联含 `privacyCheck`；内联 `buildArchive` 与独立 core 完全一致；A1 一致；3 条回归通过 |
| A2 轮询 | 3 次失败停止并派发 `degraded(on=true)`；慢请求并发 maxActive=1；stop 幂等；成功清零不误触发 |
| 凭据扫描 | 文档/样本/新增代码无口令字面量与 PAT；**基线 `classflow-cloud.js:17` 明文 `teacherCode` 仍在**（继承、未新增、不抄录值） |

> 完整输出存档：`08-AI交互过程证明/D8-06-实际运行输出-2026-12-18.txt`。**已执行**：本地 headless Edge 136 + CDP 真实浏览器验证 10/11（A1/A4/A5/A2；console errors=0；Mermaid 8/8）；截图见 `演示截图/`（6 张）、`演示截图-真实代码/`（4 张）。**未执行**：真实仓库推送/冲突演练、v1.0 剩余浏览器回归（文件选择/考勤/上传/本地弹幕/练习跳转）、真实云端列级权限请求（42501）、课堂现场演示；均在 `06` 标“待现场/待仓库/待测试课堂”。

### 兼容性
- v1.0 五类功能（名单导入、考勤标记、上传、弹幕、练习）的原函数均保留；A1/A2/A4/A5 为增量接入；未改云端三表结构与策略；未改教材 HTML。
- `classflow-cloud.js` 的 8 个业务方法签名/返回契约与 `poll(task, ms)` 返回停止函数的契约不变；`poll` 新增降级事件与防重叠为行为增强。
- `classflow.js` 覆盖根目录同名文件即可运行（内联核心同源）；独立 `classflow-core.js` 供 Node 测试与可选外链；`tools/sync-inline-core.js` 可在修改 core 后重新同步。
- `GH_REPO`/`GH_API` 指向自建仓库 `GreenWich480/isad-classflow-2502402033`；`performUpload` 仍只提交 `选课名单.json`；档案包不自动上传。
- 样本与 `schema` 为 v1.2 新口径（无答案键、`file_list` 8 项、`answers.csv` 假名化明细）；若旧档案已入仓，建议按 04 §3.2 重新生成或明确标注版本。

### 本期不做 / 明确不宣称
- **A3 教师身份改进不实施**：仅方案（口令哈希+服务端校验、一次性课堂码、登录令牌）与残余风险；基线明文 `teacherCode` 仍在，不宣称“源码零明文/已鉴权”。
- **档案包自动提交不做**：仍为 Could；`getOnlineSha/putOnline` 仅用于名单；档案包由教师按规范手动 Git 提交，冲突不 force push、不静默覆盖。
- **重复作答识别不做**：统计按答卷行计；无“每人一次”约束，也无 `user_hash+question_id` 去重；列为后续改进。
- **不做**：生产云端写入/删除；真实 PII 入仓；PAT/密钥硬编码；真实课堂数据；伪造截图/现场结果；归档撤回题目；单题答卷 >500 的全量分页；密码学级哈希（当前 FNV-1a 32 位为脱敏标识）。

## [v1.1] - 2026-12-18 · Week 15 实施初版

> 历史版本：当时结果 25 断言、2 个缺陷、样本正确项口径与归档字段尚未最终统一；已由 v1.2 取代，保留以便追溯演进。

### 改动文件
- `05-实施成果/classflow.js`（基于基线副本修改）
- `05-实施成果/classflow-cloud.js`（基于基线副本修改）
- `05-实施成果/classflow-core.js`（新增，纯逻辑核心，可 Node 测试）
- `05-实施成果/tests/run-tests.js`（新增，自动化测试脚本）
- `05-实施成果/data/classflow/demo-isad/demo-001/*`（新增，虚构测试课堂档案包，9 个文件）
- `04-详细设计.md`（新增）

### 改动原因
- A4（FR-07/08）：`showStats()` 原仅统计各选项人数占比，无正确率/CSV/空状态/口径，统计维度单一（P-04）。
- A5（FR-03~06）：名单/考勤/弹幕/题目/答卷/统计未入仓、不可追溯（P-01/P-06）。
- A2（FR-09）：轮询静默吞错、无降级、无可见性补拉（P-03）。

### 关键实现
- 新增纯逻辑模块 `classflow-core.js`：`computeStats`（统计口径：有效作答为分母）、`statsToCsv`、`stableHash`/`redactRoster`/`redactName`（脱敏）、`buildArchive`（9 文件档案包）、`privacyCheck`（隐私自检）。浏览器端 `classflow.js` 内联同源逻辑，覆盖原文件即可运行，无需改 HTML/新增依赖。
- `classflow.js`：悬浮条新增「档案包」按钮 → `exportArchive()`；教师发题时缓存 `answerKeys[qid]` 供正确率计算（不暴露给学生接口）；统计弹窗加「导出 CSV」；窗口可见时补拉一次（`bindVisibilityOnce`）。
- `classflow-cloud.js`：`poll()` 连续失败 3 次降级停空转并派发 `classflow:degraded` 事件；签名与返回契约不变。
- 修复真实缺陷：`computeStats` 原对 `answerIndex=null` 经 `Number()` 误转为 0，把 A 错当正确答案；已改为先判空再取值，核心与浏览器内联版同步修正。

### 验证命令与结果（当时实际执行）
| 命令 | 结果 |
| --- | --- |
| `node --check classflow.js` | OK（Exit 0） |
| `node --check classflow-cloud.js` | OK（Exit 0） |
| `node --check classflow-core.js` | OK（Exit 0） |
| `node tests/run-tests.js` | PASS=25 FAIL=0 TOTAL=25（Exit 0；**v1.2 已更新为 73**） |
| 生成虚构档案包（Node 调 `buildArchive`） | 写入 9 个文件到 `data/classflow/demo-isad/demo-001/` |
| `privacyCheck(pack, ["虚构学生甲","虚构学生乙"], ["2026000001","2026000002"])` | `{"ok":true,"hits":[]}` |
| 查看 `roster.csv` / `stats.csv` | 学号为哈希、无姓名明文；正确率 60%、分母 10、口径可见 |

### 兼容性
- v1.0 五类功能（名单导入、考勤标记、上传、弹幕、练习）的函数均保留未删改，`node --check` 通过；新增功能以增量方式接入，未改云端三表结构。
- 未破坏 `fetchAnswers`/`fetchQuestions` 等 8 个既有接口的签名与返回契约。

### 本期不做
- A3 教师身份改进（明文口令非鉴权）：本版不实施，方案与残余风险见 `04-详细设计.md` §6.2。
- 生产云端写入、真实 PII 入仓、PAT 硬编码、截图生成。

## [v1.0] - 2026-12-15 · Week 14 基线
- 完成 `01-规划与可行性.md`、`02-需求分析.md`、`03-总体设计.md`、`docs/week14-handoff.md`。
- 逐行核对课程组仓库 `main` 代码，建立编号字典与基线事实；无功能代码改动。
