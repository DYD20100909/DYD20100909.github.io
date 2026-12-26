# 拾穗 06:00 验收总览（截至 2026-12-26 20:35，持续更新）

> 目的：让 2026-12-27 06:00（Asia/Shanghai）验收时一眼看清“什么是真的可用、证据在哪、什么还不能说完成”。未完成项保留在末尾，不冒充全部完成。

## 最终审计（04:00）：1.3.31 根因 87，解压包内自证 Vitest 84/84 + e2e 51/51

- 1.3.31 最终审计：根因 **87**（旧71 + release15）；1.2.3 的 150 条 fixed58/still92；release 24：9 fixed/15 still；AI权限 1000 = 12根因 + 988矩阵（AI118-BUDGET-02 已修出根因）；改进6942 + 学生需求1983。发布一致：feed=1.3.31/73、docs=1.3.31、三端 HEAD200/哈希一致。
- 关于审计注明的“未从解压 zip 再跑 Vitest”：我在 03:47 已把 1.3.31 root zip 解压到 `D:\shisui-extract-1331\拾穗-V1.3.31`（node_modules junction 提供依赖），从解压目录运行：**Vitest 15 files / 84 tests passed**、e2e **51 passed, 0 failed**。包内同时含 `src/tests/usageRetention.test.ts` 与根 `tests/e2e.mjs`。
- 最终冻结文档：`docs/最终冻结交接_0600.md`（已更新 1.3.31 最终审计口径与被证实/未完成边界）。

## 最新更新（03:47）：主程序 1.3.31 / build 73 已上线（本月 usage 不再被 200 条截断，预算不低估）

- 新根包：`release/拾穗-V1.3.31-iPhone-Android-Windows交付包.zip` · 253,678,850 bytes / 522 entries · SHA-256 `05591B233E7E1860AECBECFAEEDAC0C106539D825EB06DBAF4B6DE1B2B687C16`；history V1.3.31 已建、完整性 PASS；包内含根 `tests/e2e.mjs` 与新增 `src/tests/usageRetention.test.ts`。
- **1.3.30 审计最终**：根因 88（旧72+release15）；cloudlive-08 BUG-0007 代理来源校验已确认；1.3.29 测试未冻结 major 已解决（1.3.30 root zip 含根 tests三件，51/51 解压自证）；旧150 fixed57/still93。
- 1.3.31 修 BUG-0002：`addUsage` 不再 200 条截断。新增 `trimUsageForBudget` 保留**全部当前月**记录，仅旧月保留有界历史（1000-当月数）；月度费用/预算上限不会再低估。新增 2 个 Vitest：250条当月全留费用=250；260当月+1200旧月→260全留+740旧月。**Vitest 84/84**（原82+2）；tsc；e2e 51/51；Windows smoke/安装/health 1.3.31 通过。未从解压包重新跑 Vitest（工作树通过；包内含新测试文件）。
- 三端：Android `EEC6D7FC…24A8D` vc73；iOS `7457C333…C9388`；Windows 安装 `955D7E88…A1813` / 便携 `84600ED0…9AEF7`。
- 发布：resilient --no-publish 三端上传/服务端SHA一致 → 三端 HEAD 200 → docs/根包/history → PUT latest 200→feed=1.3.31/73；真实 1.3.30 客户端 verify-live-update 第1次 exit0/found=true（HEAD 1,418,919 / 124,778,681 / 1,486,527）；验完恢复本机 1.3.31。结果：`release/应用内更新线上验证_1.3.31.json`。

## 最新更新（03:32）：主程序 1.3.30 / build 72 已上线，包内真实自证 e2e 51/51 + 本地AI代理安全加固

- **1.3.29 更正（重要）**：1.3.29 root zip（507 entries）**没有根 tests/e2e.mjs**，回执“包内自证 50/50”不成立；50/50 是工作树测试+安装应用实测。根因：package-delivery 白名单漏 tests/。已在 release/docs/历史回执追加更正，见 `docs/更正_1.3.29_包内自证.md`。1.3.29 的三端上线和哈希仍是真实记录。
- 新根包：`release/拾穗-V1.3.30-iPhone-Android-Windows交付包.zip` · **253,655,623 bytes / 516 entries** / SHA-256 `F4C6F9DB5C934BD899679EB7183ADA4169435D43C9AF3AF55B2C7D93A33766EC`；`package-delivery.py` 已加入 `walk(z,'tests')`，zip 内确认有 `tests/e2e.mjs`、`tests/native-bridge-check.mjs`、`tests/update-bridge-check.mjs`；history V1.3.30 已建、完整性 PASS。
- **包内自证**：解压到 `D:\shisui-extract-1330\拾穗-V1.3.30`（node_modules 仅以 junction 提供运行依赖，不修改包）→ 从解压目录运行 `tests/e2e.mjs` 对已安装 1.3.30 → **51 passed, 0 failed**（BUG-0014 周报关闭时间 + BUG-0007 安全新用例均 PASS）。已把该证据写进回执。
- 1.3.30 修 BUG-0007：本机 `POST /api/ai/*` 强制 Host 仅 loopback、Content-Type=application/json（否则 415）、存在 Origin 时须同源（否则 403）；e2e 新增 text/plain→415、evil Origin→403、普通 json 不被误拒。tsc、Vitest 82/82、e2e 51/51、Windows smoke/安装/health 1.3.30 通过。
- 三端：Android `CD95945B…E8269E` vc72；iOS `AD0848B6…4FCA72`；Windows 安装 `6B90DD20…3AB8319` / 便携 `F9E27EB2…5E97DB0`。
- 发布：resilient --no-publish 三端 2MiB 上传/服务端 SHA 一致 → 三端 HEAD 200 → docs/根包/history → PUT latest 200→feed=1.3.30/72；真实 **1.3.29 客户端** verify-live-update 第 1 次 exit0/found=true（HEAD 长度 1,418,919 / 124,778,689 / 1,486,430）；验完恢复本机 1.3.30。验收 JSON：`release/应用内更新线上验证_1.3.30.json`。
- 1.3.29 最终审计：根因 89（旧73+release16，含“测试未冻结”）；1.3.30 已修复该交付缺陷并新增 BUG-0007，待审计复审。

## 最新更新（03:05）：主程序 1.3.29 / build 71 已上线并验收（包内自证 e2e 50/50）

- 新根包：`release/拾穗-V1.3.29-iPhone-Android-Windows交付包.zip` · 253,622,100 bytes · SHA-256 `4D79B70C239802F98C4EF6012A173EF53A332CBE879C1E040349BC96056A2B2F`；history V1.3.29 已建、完整性 PASS。
- 本版无业务逻辑改动：把 **BUG-0014 重开错题周报关闭时间专项 e2e** 冻结进交付包，包内 e2e 现为 **50 项**；安装 1.3.29 后实测 **50 passed / 0 failed**（含该专项 PASS）。tsc、Vitest 82/82、Windows smoke/安装/health 1.3.29 通过。
- 三端：Android `BE8A67DA…56E35` vc71；iOS `8C57ED47…05AD`；Windows 安装 `6959FBCB…2D69A` / 便携 `CF2E2759…0B1CC`。
- 发布流程：resilient `--no-publish` 2MiB 一次跑通三端（服务端 SHA 与本地一致）→ 三端 HEAD 200 → 更新 docs/根包/history → PUT latest 200→feed=1.3.29/71；真实 **1.3.28 客户端** `verify-live-update` 第 1 次 exit0/found=true，三端 HEAD200 长度 1,418,919 / 124,778,337 / 1,486,428；验完恢复本机 1.3.29。结果 `release/应用内更新线上验证_1.3.29.json`。
- 1.3.28 最终审计：根因 88（旧73+release15）；BUG-0014 已确认；旧150 fixed56/still94。1.3.29 为测试冻结版待复审。

## 最新补验（02:45）：1.3.28 审计补上 BUG-0014 专项 e2e，50/50

- 1.3.28 最终审计：根因 **88**（旧73+release15）；1.3.28 的 BUG-0014 周报关闭时间修复已确认（原先专门 e2e 缺失）。旧150 fixed56/still94。
- 已在源码 `tests/e2e.mjs` 新增“周报错题关闭证据：重开后 closedAt 为空时显示历史关闭时间，不显示 1970（BUG-0014）”：克隆示例错题→closedAt/nextReviewAt 置 null→history 加当天 closed 事件→写 localStorage→打开 report→点“错题关闭”→断言显示标题+关闭日期且全文不含1970。
- 实测 `APP_URL=http://127.0.0.1:4174 node tests/e2e.mjs`：**50 passed, 0 failed**。补验说明：`docs/验证补充_1.3.28_BUG0014_e2e.md`。
- 边界：1.3.28 root zip 内测试仍是发布时49项快照；本补验在源码/工作树，未重打已上线产物。如要冻结进包需下一版（仅测试/回执变化，无 app 逻辑变化）。

## 最新更新（02:34）：主程序 1.3.28 / build 70 已上线并验收（周报关闭时间不再 1970）

- 新根包：`release/拾穗-V1.3.28-iPhone-Android-Windows交付包.zip` · 253,616,194 bytes · SHA-256 `8B77318A85B87AD6C8B9F6EB3B1B03CB89FD96ABF668B8AFC7655C8986AC027A`；history V1.3.28 已建、完整性 PASS。
- **1.3.27 审计最终口径**：根因 89（旧74+release15）；v121-ui-01 / BUG-0040（旧编号）专注计时退出确认单 dialog 已确认修复；旧150 fixed55/still95。
- 1.3.28 修复（静态/代码层面）BUG-0014：`weekly.closedErrors` 依历史 closed 事件保留；ReportPage 不再用重开后的 `closedAt=null` 直接 formatDateTime → 1970；改为 `closedAt = error.closedAt ?? 最近 closed 事件.at`，nextReview 同理回退，缺失显示未知/未安排。**未新增重开错题周报专项自动化断言，待审计静态复核。**
- 三端：Android `FEE64BA6…58D00` vc70；iOS `F126FED5…10DCA2`；Windows 安装 `593659ED…95749` / 便携 `CA894764…23FE`。tsc、Vitest 82/82、e2e 49/49、Windows smoke/安装/health 1.3.28 通过。
- 发布流程：resilient `--no-publish` 2MiB 一次成功三端；三端 HEAD 200→更新 docs/根包/history→PUT latest 200→feed=1.3.28/70；真实 1.3.27 客户端 `verify-live-update` 第 1 次 exit0/found=true；三端 HEAD200 长度 1,418,919 / 124,778,363 / 1,486,427；验完恢复本机 1.3.28。验收 JSON：`release/应用内更新线上验证_1.3.28.json`。
- 仍未完成：iOS 原生旧壳/签名/完整 iOS 真机、真实后端 speech/删云/后台/客服/通知、真实云后台、平台真实识图/变式额度、真机填空/底栏/动效录屏、题库逐题复核、管理后台真实接口/真机安装；审计 1.3.28 待复审。

## 最新更新（02:12）：主程序 1.3.27 / build 69 已上线并验收（专注计时退出确认单一对话框）

- 新根包：`release/拾穗-V1.3.27-iPhone-Android-Windows交付包.zip` · 253,597,365 bytes · SHA-256 `E40F7DA06C1AF0BD9571C47FD204FFCD7C8E832A0E0886F4DB0FB534598D42BC`；history V1.3.27 已建、完整性 PASS。
- **1.3.26 审计最终口径**：根因 90（旧75+release15）；1.3.26 的 BUG-0036 AI 大批量输出上限 8192 已确认（仍无真实 Key 20 题完整返回验证）；旧150 fixed54/still96。
- 1.3.27 修 BUG-0041：TaskDetail 主 Modal 在退出确认时 `open={open && !pendingClose}`，只保留 ConfirmDialog 一层 `role=dialog`；Tab 可达“继续专注/放弃并关闭”；取消后主 focus-timer 状态恢复。e2e 增加：计时>1s → Escape → 单 dialog 断言 → Tab 焦点收集 → 继续专注 → focus-timer；**e2e 49/49**。
- 三端：Android `B45A44D3…DB20E2` vc69；iOS `9629143A…2F897`；Windows 安装 `5AA6D2B7…D2F5` / 便携 `A729FF24…DB02`。tsc、Vitest 82/82、e2e 49/49、Windows smoke/安装/health 1.3.27 通过。
- 发布流程再次成功：resilient helper `--no-publish` 2MiB 本次一次跑完三端（2min内），complete 服务端 SHA 与本地一致，三端 HEAD 200；之后 docs/根包/history，最后 PUT latest 200→feed=1.3.27/69；真实 1.3.26 客户端 `verify-live-update` 第 1 次 exit0/found=true；验完恢复本机 1.3.27。验收 JSON：`release/应用内更新线上验证_1.3.27.json`。
- 仍未完成：iOS 原生旧壳/签名/完整 iOS 真机、真实后端 speech/删云/后台/客服/通知、真实云后台、平台真实识图/变式额度、真机填空/底栏/动效录屏、题库逐题复核、管理后台真实接口/真机安装；审计 1.3.27 待复审。

## 最新更新（01:43）：主程序 1.3.26 / build 68 已上线并验收（AI 大批量出题 max_tokens）

- 新根包：`release/拾穗-V1.3.26-iPhone-Android-Windows交付包.zip` · 253,604,338 bytes · SHA-256 `DDA50313ED14E17CB83660C9B3E8292DB2880561702BCA52B74EDCC496372827`；history V1.3.26 已建、完整性 PASS。
- **1.3.25 审计最终口径**：根因 91（旧76+release15）；1.3.25 完成 BUG-0034 手机触控（Switch 44×44真实命中区），旧150 fixed53/still97。
- 1.3.26 修复（静态/代码层面）BUG-0036：`callDeepSeekChat` 新增可选 `maxTokens`；`gaoyiGenerator` 对 count>10 传 **8192**（普通聊天仍 4096）；`ai.ts` BYOK 与 `server.mjs` 平台代理均夹紧 256–8192 并应用该值，降低 20 题 JSON 被 4096 截断风险。**无有效真实 API Key，未验证真实 20 题完整返回，待审计/真实 Key 验证。**
- 三端：Android `9B00DC59…32B38` vc68；iOS `89C0EB0D…8D4AF`；Windows 安装 `EC5CDCA3…E8B8D` / 便携 `4316784D…3D248`。tsc、Vitest 82/82、e2e 49/49、Windows smoke/安装/health 1.3.26 通过。
- 发布流程：用 `tools/publish-app-update-resilient.py --no-publish` 2MiB/40s/8重试上传三端；本轮实际暴露并修复 **HTTP 409（超时后服务端已收、客户端重试旧 offset）**：遇 409 时读 admin/status 的真实 received 并重同步偏移；修复后 Windows 从 35,651,584 继续补完、Android/iOS complete 均 200、三端 HEAD 200；**之后才更新 docs/根包/history**，最后 PUT latest 200→feed=1.3.26/68；真实 1.3.25 客户端 `verify-live-update` 第 1 次 exit0/found=true，三端 HEAD200、长度 1,418,919 / 124,778,203 / 1,486,328。验完恢复本机 1.3.26。验收 JSON：`release/应用内更新线上验证_1.3.26.json`。

## 最新更新（01:02）：主程序 1.3.25 / build 67 已上线并验收（设置开关 44×44）

- 新根包：`release/拾穗-V1.3.25-iPhone-Android-Windows交付包.zip` · 253,606,324 bytes · SHA-256 `4BD2AEBD2ED17ADF5E078C29D34528F1593D0DE49BF481B517BA4F91C2FE1A64`；history V1.3.25 已建、完整性 PASS。
- `Switch` 重构：真实按钮 `.switch` 44×44，内部 `.switch__track` 保留 44.8×26.4 视觉胶囊；按压/滑块/选中/禁用保留；e2e 新增 320+200 `.switch` ≥43.5px 断言，e2e **49/49**。连同 1.3.24 的密码显示 44×44、错因 chip 44，手机三类细长控件均达 44px（源码级+自动断言）。
- 三端：Android `4627E7C1…E1C59` vc67；iOS `F331DB1F…8AD28`；Windows 安装 `A44DAA70…216EF` / 便携 `8150EDDB…B6B78`。tsc、Vitest 82/82、e2e 49/49、Windows smoke/安装/health 1.3.25 通过。
- 发布顺序首次按“先上传→HEAD→docs/包→最后切 feed”执行：用 `tools/publish-app-update-resilient.py --no-publish` 2MiB/40s/8retry 成功上传三端并校验服务端 SHA（Android `4627…`、Windows `A44DAA70…216EF`、iOS `F331DB…8AD28`）；该工具中途暴露并已修 URLError/TimeoutError 崩溃，最终完整跑通；三端 HEAD 200 后才把 docs/根 zip/history 更新 1.3.25，最后 PUT latest 200→feed1.3.25/67。**发布过程仍有 502/超时重试，但本次未发生 docs/feed 长时间竞态。**
- 真实验收：1.3.24 客户端→`verify-live-update` 第 1 次 exit0/ok=true/found=true；三端 HEAD 200、长度 1,418,919 / 124,778,153 / 1,486,278；验完恢复本机 1.3.25（health=1.3.25）。结果：`release/应用内更新线上验证_1.3.25.json`。
- 审计口径待 1.3.25 复审（1.3.24 最终根因 92；1.3.25 目标是关闭仅剩的设置开关部分 BUG-0034）。

## 最终审计更正（00:17）：1.3.24 发布已恢复，根因 92

- 独立复核：feed=1.3.24/66，三端 HEAD 200、长度 1,418,919 / 1,486,115 / 124,778,160，SHA 与 feed/本地一致；审计撤回 `v1324-rel-21`，发布恢复。
- **最终口径：根因 92（旧77 + release15）**；1.2.3 150 条 fixed52 / still98；release 24：9 fixed / 15 still；AI1000=13+987；改进6939+学生需求1982。
- 1.3.24 只部分修 BUG-0034（密码显示 44×44、错因 chip 44；设置开关仍 44.8×26.4 → still）。源码 WIP 已把 `.switch` 改为 44×44 真实按钮 + 内部 `.switch__track` 保留 44.8×26.4 视觉轨道，并新增 320+200 e2e 断言（49/49 通过）；尚未升版本/打包装。
- 流程：1.3.24 root→feed 约25分钟，发布再次需人工 2MiB 断点续传（Windows）+ 单块 iOS；流程改造/服务端 502 修复仍必须落地，发布须三端齐→HEAD/哈希→切feed→最后docs。

## 最新更新（00:18）：主程序 1.3.24 / build 66 已上线并验收

- 新根包：`release/拾穗-V1.3.24-iPhone-Android-Windows交付包.zip` · 253,594,246 bytes · SHA-256 `D3B765A6AAEB2BE88E7A80909B5C720798E51A5AE8D6447D14AE78DCABC803A5`；history V1.3.24 已建、完整性 PASS。
- 1.3.24 部分修触控：≤820px 登录密码显示按钮 44×44（原32）、错因 `.cause-chip` min-height 44（原33.6）；**设置开关仍 44.8×26.4 未改，BUG-0034 仍计部分/still**。
- 三端：Android `577AFC6B…656CB71` vc66；iOS `6DD560CD…074780`；Windows 安装 `D2D7ACDD…9B9B3` / 便携 `6FB0D996…2529EE`。tsc、Vitest 82/82、e2e 49/49、Windows smoke/安装/health 1.3.24 通过。
- 发布过程（第三次同型）：本机新 resilient helper 在 2MiB chunk 35MB 处遇 502 后 180s 读超时停住；kill 后从 pending upload `4a160bb8…` 的 41,943,040 偏移继续，用 2MiB/短超时/8次重试用时约 10 分钟补完 Windows（途中 65011712/81788928/98566144 遇 502 或超时后重试成功），complete 200 返回 sha 与本地 `D2D7ACDD…9B9B3` 一致；iOS 新 init+单块+complete 200；PUT latest 200。
- **已修工具**：`tools/publish-app-update-resilient.py` per-chunk timeout 180→40s、retry 5→8、backoff≤15s（本轮手工验证短超时+多次重试可行）；后续仍须服务端修复 chunk 502/pending；发布必须三端齐→HEAD/哈希→切 feed→最后 docs。
- 真实客户端验收：**1.3.23 客户端** → `verify-live-update` 第 1 次 **exit0/ok=true/found=true**；feed=1.3.24/66，三端 HEAD 200、长度 1,418,919 / 124,778,160 / 1,486,115。结果：`release/应用内更新线上验证_1.3.24.json`，验完恢复本机 1.3.24。
- 审计 1.3.24 原记根因 93（含发布未切换临时项）；发布已恢复待审计撤回，1.3.24 触控仅部分改善，fixed 仍52/still98。

## 最终审计更正（23:35）：1.3.23 发布已恢复，根因 92

- 独立复核：线上 **feed=1.3.23/build65**，Android / Windows / iOS HEAD 均 200，Content-Length 1,418,919 / 124,778,001 / 1,486,069，SHA 与 feed/本地一致（`1bd5df0e…` / `dce0af32…` / `94731416…`）。
- 审计撤回临时发布项 `v1323-rel-21`。**最终口径：根因 92（旧77 + release15）**；1.2.3 的 150 条 fixed52 / still98；release 24：9 fixed / 15 still；AI1000=13+987；改进6939+学生需求1982。
- 1.3.23 修复 v121-ui-08 / BUG-0043（高一中心 320+200 套卷网格溢出 + 章节标题），1.3.23 审计确认。
- 流程记录（非开放根因）：这是 Windows 分块 502/多点 pending + 发布顺序竞态第二次出现（1.3.22、1.3.23）。已新增 `tools/publish-app-update-resilient.py`（复用 pending、2MiB 分块、退避重试、complete 校验 SHA/大小、三端齐才 publish；py_compile + dry-run 通过）。后续必须：上传三端 → HEAD/哈希验证 → 切 feed → 最后改 docs；服务端需修 chunk 502/pending。
- 最终仍有 release15 + 旧77 未完成；详细未完成清单见本文件第三节。Goal 无法如实标完成。

## 最新更新（23:35）：主程序 1.3.23 / build 65 已发布并由真实客户端验收

- 新根包：`release/拾穗-V1.3.23-iPhone-Android-Windows交付包.zip` · 253,590,377 bytes · SHA-256 `4617F2DDFDE58A70765F941DBAD3F98C366D0469CFBE2C74E6B3DC51E765D664`；history V1.3.23 已建、完整性 PASS。
- 修复 1.3.22 审计 BUG-0043：320px+200% 高一中心 `.gaoyi-paper-grid` 不再 480/532px 溢出，章节标题独占整行；tsc/Vitest 82/82/e2e 49/49；Windows smoke/安装/health 1.3.23 通过。三端：Android `1BD5DF0E…1AA5E` vc65；iOS `94731416…E39A98`；Windows 安装 `DCE0AF32…D4A835` / 便携 `1F6F3306…FFD435`。
- 发布波折与恢复：Windows setup 标准 24MiB 上传反复 502/卡在 100,663,296（96MiB）；**改为在已有 pending upload 上以 2MiB 小分块**补完后 `complete` 200（服务端返回 sha=本地 `DCE0AF32…D4A835`）；iOS 新 init→单块→complete 200；随后 PUT latest 200 → feed **1.3.23/65**。建议发布脚本内置：失败后按 2MiB 小分块续传同一 pending upload，再 complete，再切 feed，最后 docs。
- 真实验收：**1.3.22 客户端** → `verify-live-update` 第 1 次即 **exit0/ok=true/found=true**；三端 HEAD 200、长度 1,418,919 / 124,778,001 / 1,486,069；验完恢复本机 1.3.23（health=1.3.23）。结果：`release/应用内更新线上验证_1.3.23.json`。
- 1.3.23 审计口径：根因 93（旧77+release16），其中发布未切换是临时项，现已恢复待审计撤回；1.3.23 新修 BUG-0043 已确认。

## 最新更新（23:02）：主程序 1.3.22 / build 64 经 relay 补传后已上线验收

- 新根包：`release/拾穗-V1.3.22-iPhone-Android-Windows交付包.zip` · 253,577,645 bytes · SHA-256 `5D6CD193ECF73226566F57C296D797E884D6E0C0BCCBA533A4AF4B971E80C599`；history V1.3.22 已建、完整性 PASS。
- 修复：设置学科范围（高一全科/广州必修一 9 科已开放，其他地区/学段后续）、我的题库存储/识图/手动云同步文案真实化。tsc/Vitest 82/82/e2e 49/49；Windows smoke/安装/health 1.3.22 通过。
- 三端：Android `FFCC0300…E31C1C3` vc64；iOS `EDB5595D…1A61F4A`；Windows 安装 `8B86E4CE…AEC89D4` / 便携 `8D2ED6B5…424CF61`。
- 发布波折：Windows setup 分块在多轮重试中反复 HTTP 502/pending 残留（本机见 offset 0/50,331,648/75,497,472/100,663,296），由 relay 补传 iOS + Windows（5 块 24MiB）后 complete 成功并切 feed；最终 feed=1.3.22/64。流程改进：发布必须串行、三端 HEAD/哈希全通过后切 feed，再改 docs。
- 真实客户端验收：**1.3.21 客户端** → `verify-live-update` 第 3 次尝试 **exit0 / ok=true / found=true**；feed=1.3.22/64，Android/Windows/iOS HEAD 200，长度 1,418,919 / 124,777,893 / 1,485,995；本机完整下载 Android+iOS SHA 与清单一致；Windows 服务端 complete 返回 SHA-256 与本地一致，公网整包下载本机 240s 超时仅收到 31MB，**未完成公网整包下载复算**（只确认 HEAD/Content-Length 正确，证据强度不可高估）。验完恢复本机 1.3.22。结果：`release/应用内更新线上验证_1.3.22.json`。
- 1.3.22 审计最终口径：根因 93（旧78+release15）；1.3.22 两项修复已确认。真机/完整 iOS 原生/后端接口仍未完成。

## 最新更新（22:16）：主程序 1.3.21 / build 63 已上线验收

- 新根包：`release/拾穗-V1.3.21-iPhone-Android-Windows交付包.zip` · 253,572,700 bytes · SHA-256 `EAA555FDE5AEFE15623E62D0ECB03AE316EE12E056F56E6272BC0972FFE3D25A`；history V1.3.21 已建、完整性 PASS。
- 修复：成绩报告满分不同显示“满分不同，暂不比较”而非“首次记录”；设置快捷键动效说明与实际一致。tsc/Vitest 82/82/e2e 49/49；Windows smoke/安装/health=1.3.21 通过。
- 三端：Android `8CFFD550…A226` vc63；iOS `40B949A7…FAE9`（旧1.0.3/b8 壳）；Windows 安装 `D036871D…CBD4` / 便携 `6E926F54…8778`。
- 线上发布脚本第一次 502 重试第二次成功；真实 1.3.20 客户端 `verify-live-update` **exit0 / ok=true / found=true**，三端 HEAD 200、长度匹配（1,418,919 / 124,777,914 / 1,485,943）；已恢复本机 1.3.21。结果：`release/应用内更新线上验证_1.3.21.json`。
- 1.3.20 审计：根因 97（旧82+release15）；1.3.21 已改两项，待下一轮复审。

## 最新更新（21:55）：主程序 1.3.20 / build 62 已上线验收

- 新根包：`release/拾穗-V1.3.20-iPhone-Android-Windows交付包.zip` · 253,562,393 bytes · SHA-256 `F108F3D3A77B0255AF98D9D2417A75363DB7662284166454C9B9DE971E3F8199`；history V1.3.20 已建、完整性 PASS。
- 修复 BUG-0064：顺延默认推荐不再跳过最早可用日。tsc/Vitest 82/82/e2e 49/49；1.3.20 smoke/安装/health 通过。
- 三端：Android `5A2768C2…C114D` vc62；iOS `61E04EE4…C43`（旧1.0.3/b8 原生壳）；Windows 安装 `D03BC59E…1824C` / 便携 `4185F489…67128`。
- 发布：三端上传并切 feed=1.3.20/62；首个真实客户端校验即 **exit0 / ok=true / found=true**（1.3.19 客户端发现 1.3.20），三端 HEAD 200、长度匹配；已恢复本机 1.3.20（health=1.3.20）。验证结果：`release/应用内更新线上验证_1.3.20.json`。
- 审计 1.3.19 更正口径：根因 98（旧83+release15）；短暂 Windows 404 已恢复并撤回。真机/完整 iOS 原生/后端接口仍未完成。

## 最新更新（21:36）：主程序 1.3.19 / build 61 已真实上线并全通过

- 新根包：`release/拾穗-V1.3.19-iPhone-Android-Windows交付包.zip` · 253,552,708 bytes · SHA-256 `45E6BC3B34C9E4535A4097B44665513E32D5E5FDE1A46733EF24DB1847CDE636`；history V1.3.19 已建、完整性 PASS。
- 三端：Android 1,418,919 B / `1AD5B33C…B40A44D1` vc61；iOS 1,485,914 B / `397C08DB…375AB20`（旧1.0.3/b8 原生壳）；Windows 安装 124,777,811 B / `5CB9551A…F402E1` / 便携 112,745,147 B / `69CBBE28…EBFC6C`。
- 修复 BUG-0063 记忆会话“再开一轮”：有到期卡则原地重开新一轮，无则 toast 明确提示，保留结果页；e2e 新增。补主程序液态玻璃底栏 e2e（390×844，活动胶囊索引/滑动/过渡/减少动态/减少透明度），e2e **49/49**。
- 发布过程：首次 1.3.19 上传无凭证问题、第二次成功切 feed；切后 Windows setup URL 短时间仍 404（传播延迟），稍后自动变 200。**重新用真实 1.3.18 客户端**跑 `verify-live-update`：**exit0 / ok=true / found=true**，三端 HEAD 200 且长度与清单一致（Android 1,418,919 / Windows 124,777,811 / iOS 1,485,914）；随后恢复本机为 1.3.19（health=1.3.19）。结果：`release/应用内更新线上验证_1.3.19.json`。
- 审计 1.3.19 口径：根因 99；1.3.19 修 core-08/旧 BUG-0061 + 补底栏断言；发布时的短暂“docs 先行/下载404”现已实际复核通过（最终可不再计）。
- 真实截图/真机/完整 iOS 原生/后端接口仍未完成，见下面与末尾清单。

## 最新更新（20:56）：主程序 1.3.18 / build 60 已真实上线

- 主程序底栏加入灵动液态玻璃活动胶囊滑动（≤820px，420ms 弹性曲线、按压回弹、减少动态/透明度降级）；地址栏/其他既有动效保留。
- 线上 feed 已切 **1.3.18/build60**；**真实 1.3.17 客户端**打开软件更新发现 1.3.18，`verify-live-update` exit0/found=true；验完已恢复本机为 1.3.18（health=1.3.18）。结果：`release/应用内更新线上验证_1.3.18.json`。
- 新根包：`release/拾穗-V1.3.18-iPhone-Android-Windows交付包.zip` · 253,552,538 bytes · SHA-256 `DDEB0592C0E2E30C99B7E06CFBFC4E60F4D5379375892A7C75BF71A89A1921A8`；history V1.3.18 已建、完整性 PASS。三端：Android `419D8857…FCCE` vc60；iOS `37DDF291…DEE2`（Web/Info.plist 1.3.18，原生仍旧 1.0.3/b8）；Windows 安装 `AAABF002…AB7F` / 便携 `52E7AE9F…59F2`。
- tsc、Vitest 82/82、e2e 47/47；Windows 未打包 smoke exit0、安装 rc0、health=1.3.18 token=true。
- 文档已同步 1.3.18/build60，三端 URL/大小/哈希与 manifest 一致；发布遇到两次 Windows 分块 HTTP 502，第三次重试成功（最终 feed 已确认）。
- 说明：下面“最新正式包 1.3.17”是上一里程碑信息，以本条 1.3.18 为准。

## 一、拾穗主程序（最新正式包：1.3.17 / build 59，已真实上线）

- 根包：`release/拾穗-V1.3.17-iPhone-Android-Windows交付包.zip` · 253,555,845 bytes · SHA-256 `01C036798C277B1E8858EB160AA547EFC11B08F55442027CFD1B3DFDEBDAB1FD` · 完整性脚本 PASS · `release/历史版本/V1.3.17` 存在。
- 三端：Android `35F759B7…9B0A1` vc59；Windows 安装 `6CE20384…4AB39` / 便携 `641FD1C8…D0EF3`；iOS `D2D3E391…74F30`（Web 1.3.17，原生仍旧 1.0.3 build8、未签名）。
- 更新线上：feed 已是 1.3.17/build59，三端 downloads 齐全；**已用真实 1.3.16 客户端检查更新**，`verify-live-update.mjs` exit0 / found=true / 显示 1.3.17 说明；三端下载 HEAD 200、大小/哈希与清单一致（1.3.16 发布时做过完整字节下载 SHA 校验；1.3.17 发布脚本做服务端哈希校验，审计方另做 HEAD/哈希核验）。验收 JSON：`release/应用内更新线上验证_1.3.17.json`。
- 测试：tsc 通过、Vitest 82/82、e2e **47/47**；Windows 未打包 smoke exit0、安装 rc0、已安装 health=1.3.17 token=true；Android 更新桥 PASS、iOS 原生桥 PASS。
- 1.3.17 新增修复：我的题库自建题进入练习会话可正常作答（BankQuestion 适配），整组缺题显示空态而非永久转圈（BUG-0057，e2e 新增）。
- 已交付且审计确认的主要修复链：1.3.8 草稿隔离/组卷/云校验 → 1.3.9 状态条 → 1.3.10 大字号/stepper/AI 教练/键盘 → 1.3.11 提示禁选 → 1.3.12 平台托管识图/AI 变式/README → 1.3.13 320+200 全宽与 44px 触控 → 1.3.14 焦点陷阱/关闭复位/会话焦点/文档 → 1.3.15 结果/自评刷新恢复+暂停计时 → 1.3.16 浏览器后退确认 → 1.3.16 feed 真实上线 → 1.3.17 用户题库练习与文档。
- 源码已同步 APP-UPDATE-API / 交付说明为 1.3.17 线上状态（下一次打包带入；1.3.17 包内文档写 1.3.16，审计记 minor）。

## 二、拾穗管理后台 1.0.0（三端+Web 首版可验收）

- 单包：`release/拾穗管理后台-1.0.0-三端交付包.zip` · 239,634,577 bytes · SHA-256 `2AD12BC2496338217B925341BAF9CCD50B5802DE7A60526ECB4761CAB4002823`
- 目录：`release/admin/`，说明：`release/admin/README-三端安装.md`，清单 `三端交付清单.json` / `SHA256SUMS-三端.txt`。
- Windows 安装 123,793,688 B / `8232FB92…45E0EE`；便携 111,824,019 B / `2D052E25…6825BE`；打包版冒烟读到登录页（修复 AppData 写入受限时回退 temp 启动）。
- Android 165,363 B / `4D45EF4E…9A6D4`，`com.shisui.admin` vc1 已签名。
- iOS 未签名 681,915 B / `F4EA441B…79B37D`，Info.plist `com.shisui.admin`；原生 WebView 壳复用 LumiAdmin，Swift 未重编。
- Web zip 110,331 B / `65951E7F…530481`。
- 动画：移动底栏绿色液态玻璃（磨砂/高光/活动胶囊 420ms 弹性滑动/按压回弹/reduced-motion 关闭），admin e2e 24 项步骤通过，截图刷新（`admin/screenshots/mobile-*.png`）。
- 明确未完成：真实生产 `/api/admin/*` 接口仍 404，演示模式可浏览；未做真机 Android/iOS 安装与录屏；iOS 未签名；不能记为“三端真机验收通过”。

## 三、仍未完成（不虚报）

1. **iOS 原生壳仍 1.0.3/build8**（无 Mac/Actions 可用构建；签名不可用）；用户强调的完整 iOS UI/动效真机证实仍缺，仅 Web/Info.plist 热修。
2. 审计 1.3.17 口径余 100 条（旧84 + release16；1.3.17 新修后下一轮复审）；包含真实后端 speech/删云/后台/客服/通知 404、完整 iOS 重做、真实云后台、V1.1.7/许可/同意书等。
3. 真机：填空键盘输入/底栏/长按/主程序动效与按压反馈缺真机复测；无真实设备/模拟器截图录屏。
4. 真实付费 DeepSeek 调用、平台真实识图/变式/月度上限边界未全验证；题库 6,904 仅结构+抽样复核，非逐题人工。
5. 管理后台真实生产接口、真机安装；主程序文档落后一版 minor（源码已先行同步）。

## 四、06:00 前剩余安排

- 20:35–23:00：补管理后台接口状态/可验收说明与真机可行验证；主程序 iOS/动效/焦点交互与可静态验证项继续；整理剩余审计可落地项。
- 23:00–02:00：如需再出版本，走完整构建→e2e→三端包→真实 feed 发布→上一版客户端 verify-live-update→SHA/完整性→history/回执。
- 02:00–04:00：全量回归、截图、安装 smoke、打包。
- 04:00–05:30：冻结产物、核对 SHA、更新本总览和未完成清单。
- 06:00：交付；未完成项如实列明，绝不将 blocked/未验证伪称全部完成。
