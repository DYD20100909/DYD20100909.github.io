# 拾穗 V1.0 · 应用内更新发布接口需求（给后端）

- 文档日期：2026-12-26
- 适用产品：拾穗学习 V1.0（App / Windows / Android / iOS）
- 待发布版本：**1.3.12 / build 54**（当前最新正式版）
- 客户端更新入口已做好，**缺的是服务端可写入的发布入口或有人代为上线**。

---

## 1. 一句话说明

拾穗 App 的「设置 → 软件更新」已经会读取生产清单、比较 build、下载安装包并校验大小/SHA-256。  
问题只有一个：**线上 `GET /api/app-updates/latest` 一直返回旧版 1.0.3 / build 8、`downloads:{}`，三个安装包地址全 404**，所以任何新版都推不出去。

需要后端提供以下任意一项：

1. **按本文实现发布写接口**，并把写权限/token 安全交给发布方（推荐，可自动化）；或
2. 由有服务器权限的同学按第 3 节**直接把已备好的 1.3.12 文件上线**（最小操作）。

不需要改 App 的默认更新地址，也不需要新建第二个只读地址。

---

## 2. 当前实测现状（2026-12-26 18:49）

| 项目 | 当前结果 |
|---|---|
| `GET https://api.dyd20100909.online/api/app-updates/latest` | HTTP 200，仍返回 `version:"1.0.3", build:8, downloads:{}` |
| `POST/PUT/PATCH/DELETE` 到同一地址 | 404 |
| `/downloads/Shisui-1.3.12-*.…` 三端文件 | 404（尚未上传） |
| 客户端下载 URL 白名单 | 只接受 `https://api.dyd20100909.online/...` 的 HTTPS 直链（本机 loopback 测试例外）。**不能直接填 GitHub Pages 等其他域名**，否则会被客户端安全校验拒绝。 |
| 公开读取鉴权 | `GET latest` 无需登录，允许 CORS（App 原生/Web 都可能读） |
| 写权限 | 目前没有找到可用的发布 API、管理员 token 或 PocketBase 超管凭据 |

> 对比：拾光 Lumi 已经上线了类似的 `PUT /admin/releases/{platform}/latest.json`，写入后公开 `latest.json` 立刻生效，三端更新已真实推送成功。拾穗需要的是**同类能力**，但拾穗客户端只认 `api.dyd20100909.online`，因此拾穗的安装包仍需由这个域名/后端提供下载。

---

## 3. 最小上线方案（不用写新接口，后端运营即可完成）

现成材料已备好在：

```
S:\app-source\shisui-update-1.3.12\
  manifest.json                  1,315 B
  Shisui-1.3.12-android.apk      1,414,823 B
  Shisui-1.3.12-setup.exe        124,776,731 B
  Shisui-1.3.12-unsigned.ipa     1,483,958 B
  SHA256SUMS.txt
```

（仓库同份：`D:\DeepSeek工作区\进阶学习软件_V1.0\release\app-updates\1.3.12\`）

**只需两步：**

1. 把三个安装包**按原文件名**放到 `https://api.dyd20100909.online/downloads/` 下，要求公网 `GET`/`HEAD` 返回文件本体 200，`Content-Length` 等于清单里的 `size`，SHA-256 等于清单里的 `sha256`。
   - `Shisui-1.3.12-android.apk`
   - `Shisui-1.3.12-setup.exe`（必须是 **安装程序**，不是便携版）
   - `Shisui-1.3.12-unsigned.ipa`
2. 把 `GET https://api.dyd20100909.online/api/app-updates/latest` 的响应替换为 `manifest.json` 的完整内容（版本替换为 1.3.12/build 54），HTTP 200、`Content-Type: application/json; charset=utf-8`。发布后最好清缓存或返回 `Cache-Control: no-store`。

做完后，已安装的旧版客户端（build < 54）在「设置 → 软件更新」应能发现 1.3.12。

---

## 4. 推荐实现：可写入的发布接口

接口名称/路径可由后端按现有项目风格确定，但需要提供以下**等价能力**。下面给出一套最贴近现有拾穗结构的最小设计（不做管理网页也可以，curl 可用即可）。

### 4.1 读取清单（已有，保持兼容）

```http
GET /api/app-updates/latest
```

- 公开，无需 Authorization。
- 返回第 5 节的 manifest JSON。
- 建议响应头：`Content-Type: application/json; charset=utf-8`、`Cache-Control: no-store`（或发布后主动失效缓存；目前有 `max-age=300` 可能最多 5 分钟仍旧清单）。
- 不能返回 HTML、登录页或 404。

### 4.2 发布/替换当前清单（需要新增）

```http
PUT /api/app-updates/latest
Authorization: Bearer <SHISUI_UPDATE_PUBLISH_TOKEN>
Content-Type: application/json; charset=utf-8

<manifest.json 原文>
```

- **请求体就是 manifest JSON 本身，不要包一层 `{"data": ...}`。**
- 建议单独的发布 token 放在后端环境变量/密钥里；不可放进 App 客户端、公开 JS、仓库或聊天正文。发给发布方时请放本地文件/环境变量。
- 服务端必须校验（见 4.5），通过后原子替换“current latest”。
- 成功示例：

```json
{
  "ok": true,
  "version": "1.3.12",
  "build": 54,
  "publicUrl": "https://api.dyd20100909.online/api/app-updates/latest",
  "publishedAt": "2026-12-26T18:50:00+08:00",
  "files": ["android", "windows", "ios"]
}
```

- 建议保留上一版/每个已发布 manifest 到历史（例如 `app-updates/history/1.3.12.json`），便于回滚和审计。
- 若要支持回滚/重发同 build：另加 `?allowDowngrade=1` 或独立回滚接口；默认拒绝 build 不递增，避免误发旧版。

### 4.3 发布前检查当前线上状态（可选但推荐）

```http
GET /api/app-updates/status
Authorization: Bearer <SHISUI_UPDATE_PUBLISH_TOKEN>
```

返回当前生效的 version/build/各平台 url+size+sha、最后发布时间、最近历史版本。  
（无此接口也可通过公开 `GET latest` 判断，但发布方无法确认自己写没写成功时就只能盲猜。）

### 4.4 上传安装包（可二选一）

**方式 A（最简单，推荐先这样）：** 大文件不用走新 API。由后端运营/文件服务器把三个文件放到 `/downloads/`，或用现有服务器目录/对象存储上传；API 只负责发布清单。  
**方式 B（全自动化）：**

```http
PUT /api/app-updates/files/{filename}
Authorization: Bearer <SHISUI_UPDATE_PUBLISH_TOKEN>
Content-Type: application/octet-stream

<安装包二进制>
```

- `filename` 仅允许清单引用的三端文件名（禁止路径穿越）；可设大小上限（Windows setup 约 125 MB）。
- 成功返回 `{ok:true, filename, size, sha256}`；写完后必须能通过 `/downloads/{filename}` 公网下载。
- 建议先上传文件、核对成功，再 `PUT latest` 切清单；这样用户不会看到指向 404 的更新。
- 若采用对象存储签名 URL，下载 URL 也必须在 `api.dyd20100909.online` 域名下，或同步修改客户端白名单重新发版（不建议本次做）。

### 4.5 服务端校验规则（重要）

1. `version` 非空字符串（如 `"1.3.12"`）；`build` 为正整数。**build 必须大于当前线上 build（当前是 8，本次 54）**，否则返回冲突而不覆盖。
2. `releasedAt` 合法 ISO 8601，不得为未来时间（可省略）。
3. `notes` 为字符串数组（或字符串）。
4. `downloads` 至少包含本次支持平台；键只接受 `android`、`windows`、`ios`。
5. 每个平台必须有：`url`（完整 HTTPS 直链，返回安装包本体而不是网页）、`sha256`（**64 位小写 hex**）、`size`（正整数、实际字节数）。
6. 建议写入前由服务端实际 `HEAD/GET` 验证文件存在、大小/哈希（至少写入后验证并报警）；不能把指向404的清单设为 latest。
7. 原子更新 + 历史备份；更新失败不要破坏上一版。
8. 成功/失败记审计日志（版本、build、操作者/IP，不记录 token）。

建议错误响应：

| HTTP | body 示例 | 含义 |
|---|---|---|
| 400 | `{"error":"invalid_manifest","field":"downloads.windows.sha256","message":"must be 64 lowercase hex"}` | 字段缺失/格式错误 |
| 401 | `{"error":"unauthorized"}` | token 错/缺失 |
| 409 | `{"error":"build_not_increasing","currentBuild":54}` | build 不大于线上 |
| 413 | `{"error":"file_too_large"}` | 上传文件过大（可选上传接口） |

### 4.6 下载接口要求（公开）

```http
GET /downloads/Shisui-1.3.12-android.apk
GET /downloads/Shisui-1.3.12-setup.exe
GET /downloads/Shisui-1.3.12-unsigned.ipa
```

- 无需登录；GET 与 HEAD 都 200；请返回真实文件流；`Content-Length` 精确、支持 `Accept-Ranges: bytes`/Range 更好（大安装包可断点续传）。
- 建议 `Cache-Control: no-cache` 或配置 CDN 时按文件名区分版本；不要用会导致旧版本缓存覆盖的固定文件名。
- 当前客户端会校验 size 与 SHA-256，不一致会拒绝安装。

---

## 5. 本次应发布的清单（1.3.12 / build 54）

来源：`S:\app-source\shisui-update-1.3.12\manifest.json`（以下值为最终成品真实哈希/大小）：

```json
{
  "version": "1.3.12",
  "build": 54,
  "releasedAt": "2026-12-26T18:38:00+08:00",
  "notes": [
    "平台托管下「我的题库」拍照识题与错题 AI 变式不再要求自备 DeepSeek Key：平台额度可用时自动使用平台托管，失败可重新检查；成功调用计入用量与类型（拍照识题 / AI 变式）。",
    "设置状态条与 AI 出题在平台模式下显示正确状态；保留 1.3.11/1.3.10 的填空数字键盘、提示不可选中、周计划分钟输入与 AI 教练 320+200 修复。",
    "套卷封面不再承诺不存在的暂停功能；README 的旧计数/旧说明清理并标记历史区块。"
  ],
  "downloads": {
    "android": {
      "url": "https://api.dyd20100909.online/downloads/Shisui-1.3.12-android.apk",
      "sha256": "e9975f53441b2725aaca0b6343f4274221b380178feed7af1c978aea0aa258bd",
      "size": 1414823
    },
    "windows": {
      "url": "https://api.dyd20100909.online/downloads/Shisui-1.3.12-setup.exe",
      "sha256": "64d540142757d898f64c402d91604993896a1ed6f55c594e64ff0cdeea451245",
      "size": 124776731
    },
    "ios": {
      "url": "https://api.dyd20100909.online/downloads/Shisui-1.3.12-unsigned.ipa",
      "sha256": "bff56872dbf6d25482766332ebe14ddac1070398f3875961a7cb05178f5d872b",
      "size": 1483958
    }
  }
}
```

字段约束：`releasedAt` 不要写未来；若后台上线时想改成实际发布时间可改该字段；其余版本号/build/文件哈希/大小必须与最终文件一致。

---

## 6. 发布后的验收（必须实测，不能只看写入返回）

1. 公开读取返回新清单：

```powershell
curl.exe -sS -H "Cache-Control: no-cache" "https://api.dyd20100909.online/api/app-updates/latest?ts=$(Get-Random)"
```

应为 `version:"1.3.12", build:54`，包含 android/windows/ios 三个下载对象。

2. 三端文件可用（HEAD 200、Content-Length/SHA 对得上）：

```powershell
curl.exe -sS -I "https://api.dyd20100909.online/downloads/Shisui-1.3.12-android.apk"
curl.exe -sS -I "https://api.dyd20100909.online/downloads/Shisui-1.3.12-setup.exe"
curl.exe -sS -I "https://api.dyd20100909.online/downloads/Shisui-1.3.12-unsigned.ipa"
```

3. 真实客户端「设置 → 软件更新」对 build<54 显示发现1.3.12，对 build54 显示已是最新，不出现“清单比当前版本旧”。仓库有真实验证脚本（最终以它退出码0 + 截图为准）：

```powershell
Set-Location 'D:\DeepSeek工作区\进阶学习软件_V1.0'
$env:APP_URL='http://127.0.0.1:4173'   # 启动当前已验证安装版后填对应URL
& 'C:\Users\16641\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe' tools/verify-live-update.mjs --out release/应用内更新线上验证_1.3.12.json
```

4. 重新检查 `Cache-Control` 不导致发布后长时间取旧值。

### 平台后续动作（告知即可）
- Android：App 内下载 APK → 校验SHA/大小 → 系统安装器；需要允许安装未知来源、同签名覆盖。
- Windows：App 内下载安装程序 → 校验 → NSIS 安装；安装程序未签名可能触发 SmartScreen，需用户确认。
- iOS：只打开下载链接到 Safari，未签名 IPA 仍需用「全能签」等重签安装（iOS不允许自覆盖）；当前原生壳仍1.0.3/build8，仅 Web/Info.plist 更新。
- 不要把用户登录 token/AppState/任何私密数据放进清单或下载接口。

---

## 7. 需要后端交回给我们什么

任一项即可：

1. **已实现好的接口**：可写 URL + 方法 + 请求体格式 + token/鉴权位置；token 请放本地受保护文件或环境变量，不要贴公开聊天。我们把已备好的 files+manifest 按接口发布并跑验收。
2. **服务器写权限**：`api.dyd20100909.online` 对应目录/发布命令实际可访问方式（如 `S:\app-server` 所在机器的 SSH/SMB/RDP 等）。
3. **由后端运营代发**：直接把 `S:\app-source\shisui-update-1.3.12\` 的清单+三个文件按第3节上线，告诉我们已发布，我们负责真客户端验收。

可顺带参考：拾光 Lumi 刚上线的同类接口已真实成功，可作为路径设计的现成范例：

```text
PUT https://lumi.dyd20100909.online/admin/releases/android/latest.json
Authorization: Bearer <owner accessToken>
Content-Type: application/json
请求体 = latest.android.json 原文
→ 200 {ok:true, platform, release, publicUrl}
公开：https://lumi.dyd20100909.online/lumi/releases/android/latest.json
```

拾穗只需要等价能力（建议 PUT `/api/app-updates/latest`），并保留拾穗自己的公开读取路径不变。
