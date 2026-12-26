# 拾穗 · 最终冻结交接（2026-12-27 03:52 Asia/Shanghai）

> 结论先说：**可自动验证的交付已冻结在 1.3.31 / build 73；尚未完成的真机、iOS 原生重编/签名、真实后端接口、真实付费 Key、管理后台生产接口必须按“未完成/阻塞”验收，不能当作已实现。**

## 1. 最终线上版本
- feed：`https://api.dyd20100909.online/api/app-updates/latest` → **1.3.31 / build 73**，三端 downloads 齐全。
- 根包：`release/拾穗-V1.3.31-iPhone-Android-Windows交付包.zip`
  - **253,678,850 bytes / 522 entries**
  - SHA-256 `05591B233E7E1860AECBECFAEEDAC0C106539D825EB06DBAF4B6DE1B2B687C16`
  - `release/历史版本/V1.3.31` 已建；`tools/verify-release-integrity.mjs` PASS；`release/SHA256SUMS.txt` 已更新。
- Android：`release/android/拾穗-Android-1.3.31.apk` 1,418,919 B / `EEC6D7FC…24A8D` vc73
- Windows：`release/windows/拾穗-1.3.31-安装程序.exe` 124,778,681 B / `955D7E88…A1813`；便携 112,759,259 B / `84600ED0…9AEF7`
- iOS：`release/ios/拾穗-iOS-1.3.31-未签名.ipa` 1,486,527 B / `7457C333…C9388`；Web/Info.plist=1.3.31/73；**原生二进制仍 1.0.3/build8 旧壳、未签名**
- 真实客户端验收：**1.3.30 旧客户端** → `verify-live-update` **exit0 / ok=true / found=true**；三端 HEAD 200（1,418,919 / 124,778,681 / 1,486,527）；验完已恢复本机 1.3.31、health=1.3.31。结果：`release/应用内更新线上验证_1.3.31.json`。

## 2. 包内可复现验证（已实际从解压包运行）
- 将 1.3.31 根 zip 解压到 `D:\shisui-extract-1331\拾穗-V1.3.31`；仅用 node_modules junction 提供运行依赖，测试文件均来自包内。
- 从解压目录运行：
  - `node node_modules/vitest/vitest.mjs run` → **15 test files / 84 tests passed**
  - `APP_URL=http://127.0.0.1:4173 node tests/e2e.mjs` → **51 passed, 0 failed**（含 BUG-0014 周报关闭时间、BUG-0007 本地代理防护）
- 包内已确认含：根 `tests/e2e.mjs`、`tests/native-bridge-check.mjs`、`tests/update-bridge-check.mjs`、`src/tests/usageRetention.test.ts`。
- tsc 通过；Windows 未打包 smoke exit0、安装 rc0、已安装 health=1.3.31 token=true。
- 1.3.29 更正：其根 zip 未包含根 tests，不能“包内自证”；50/50 是工作树结果。1.3.30 起根 tests 真正入包、解压自证 51/51；更正已追加至回执/history/docs。

## 3. 版本轨迹（1.3.16 → 1.3.31，全部真实 feed 发布 + 上一版客户端验收）
| 版本 | 主要内容 |
|---|---|
| 1.3.16 | 浏览器后退确认；真实更新 feed 首次上线；Windows setup 404 已恢复撤项 |
| 1.3.17 | 我的题库自建题可进入练习；缺题空态；文档同步 |
| 1.3.18 | 主程序液态玻璃底栏+活动胶囊滑动 |
| 1.3.19 | 记忆会话“再开一轮”不再静默；底栏玻璃 e2e 断言 |
| 1.3.20 | 顺延默认推荐最早可用日 |
| 1.3.21 | 报告满分不同口径；快捷键动效说明 |
| 1.3.22 | 设置学科范围 9 科、题库/OCR/同步文案 |
| 1.3.23 | 高一中心 320px+200% 套卷/章节标题破版 |
| 1.3.24 | 密码显示 44×44、错因 chip 44（部分触控） |
| 1.3.25 | 设置开关真实命中 44×44+内轨（手机触控完成） |
| 1.3.26 | AI 出题 >10 题输出上限 4096→8192（代码；真实 Key 待验） |
| 1.3.27 | 专注计时退出确认单 dialog、Tab 可达 |
| 1.3.28 | 周报重开错题关闭时间不再 1970 |
| 1.3.29 | 声明冻结测试的版本（包内未实际含根 tests，已更正；仅记录轨迹） |
| 1.3.30 | 本机 AI 代理 Host/Content-Type/Origin 校验；根 tests 真正入包+解压自证 51/51 |
| 1.3.31 | 本月 usage 不再 200 条截断，月度费用/预算不低估；Vitest 84、e2e 51 解压自证 |

## 4. 管理后台 1.0.0（非生产演示版）
- 单包：`release/拾穗管理后台-1.0.0-三端交付包.zip` · 239,634,577 B / `2AD12BC2496338217B925341BAF9CCD50B5802DE7A60526ECB4761CAB4002823`（20 entries）
- 目录：`release/admin/`；三端包 Windows/Android/iOS + Web；截图 18 张已复制到 `release/admin/screenshots/`（`mobile-login.png`、`mobile-dashboard.png`、`mobile-support.png` 等）。
- `admin` tsc 通过；`admin/tests/e2e.mjs` 最终实跑 **24 项步骤全部通过**（11.7s）；绿色液态玻璃底栏/transition/reduced motion。
- **限制**：`GET /api/admin/users` 实测 **404**；没有真实管理 API/管理员登录，界面仅演示模式可浏览；没有用更新发布 token 越权访问管理 API。Android/iOS 未真机安装，iOS 未签名复用 LumiAdmin WebView 壳；无实机动画帧率证据。
- 验收说明：`docs/管理后台验收说明_1.0.0.md`、`release/admin/README-三端安装.md`。

## 5. 已证实与未完成边界（不得混写）
### 已证实
- 13 个正式版本真实 feed 上线（1.3.16→1.3.31 中除说明外），每版上一版真实客户端 `verify-live-update`；三端 HEAD/大小一致，关键 full SHA 校验（Android/iOS 完整下载；Windows complete 服务端 SHA/HEAD，部分版本公网整包下载未完成）。
- 包内自证（1.3.31）：Vitest 84/84、e2e 51/51；Windows 本地安装/smoke/health。
- 多轮 release 502/409 问题：已固化 `tools/publish-app-update-resilient.py`（pending 复用、2MiB、40s timeout、8 retries、409 offset resync、`--no-publish`串行）并在 1.3.25–1.3.31 实际跑通；服务端分块稳定性仍需后端修复。
### 未完成/阻塞（不能称完成）
1. **iOS 原生仍是 1.0.3/build8 旧壳**；无可用 Mac/Actions/签名，完整 iOS UI/原生重编未做；iOS 未签名。
2. 真机不可得：没有真机填空键盘输入修复复测、底栏/长按/动效帧率录屏/覆盖安装；无 Android/iOS 真机安装证据。
3. 真实后端 `speech` 转写、删除云端档案、管理后台、客服、通知等生产接口仍 404；真实云后台未做。真实付费 DeepSeek 成功调用、平台真实识图/变式、月度上限边界未全验；真实 Key 20 题输出完整性待验。
4. 题库 6,904 题仅结构+抽样，未逐题人工复核。
5. **1.3.31 最终审计（04:00）**：根因 **87**（旧71 + release15）；1.2.3 的 150 条 fixed58/still92；release 24：9 fixed/15 still；AI 权限 1000 = 12 根因 + 988 矩阵（AI118-BUDGET-02 已修出根因）；改进6942 + 学生需求1983。1.3.31 的 usage 保留修复已确认；旧账仍包括 AI 权限矩阵、多标签、备份恢复等。
6. 管理后台真实生产 API/管理员权限/真机三端安装/签名未完成。

## 6. 后续到 06:00 的建议
- 04:30 后停止新功能；仅保留已确认低风险修复或审计撤回更正。
- 只等待/接收审计结果：若有误报可补证据；若发现 1.3.31 新回归，优先稳定回滚/修补，不再扩张功能。
- 最终验收时以本文件 + `docs/验收总览_明早0600.md` + `release/SHA256SUMS.txt` + `release/应用内更新线上验证_1.3.31.json` 为准。
