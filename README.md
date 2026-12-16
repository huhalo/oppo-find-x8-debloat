# OPPO Find X8 精簡清單

ColorOS 國行版逐個包查證＋實測的結論（2026-12-15/16）。

Canta 卸載只是對當前用戶卸載，卸錯在 Canta 第二個標籤頁恢復。建議分批卸，用一天沒問題再繼續。

## 別動
- `com.tencent.soter.soterserver` — 微信指紋支付靠它，卸了只能輸密碼
- `com.android.vending` / `com.google.android.gms` / `com.google.android.gsf` — Google 商店三件套，卸了商店就廢
- `com.heytap.htms` — 雲控本體同時是賬號同步地基，整包卸會出問題
- `com.oplus.customize.coreapp` — 主題核心，卸了主題/壁紙/字體切換可能出問題

## 先停用、實測沒問題再保持（不要直接卸）
- `com.oplus.credential` — OPPO 通行密鑰提供方，疑似搶彈窗的那個。停用後去 Ente 測通行密鑰創建/登錄，正常就保持停用，彈窗就只剩 Google/Bitwarden
- `com.oplus.qualityprotect` — 用途不明，停用試兩天，後台殺應用/耗電異常就啟用回來
- `com.mediatek.gbaservice` — 運營商網絡認證，停用後看通話上網
- `com.coloros.lockassistant` — 鎖屏助手，停用後看鎖屏快捷/通知
- `com.oplus.locationproxy` — 位置代理，停用後看地圖定位
- `com.fido.asm` — 舊 FIDO 組件，停用後測通行密鑰登錄
- `com.heytap.mcs` / `com.oplus.postmanservice` — 廠商推送通道。WhatsApp/Gmail 走 FCM 不受影響；微信/QQ/抖音被殺後可能收不到消息，先留著，廣告還多再卸 mcs 試，不正常就恢復

## 卸不掉、只能凍結/停用
- `com.opos.ads` — 廣告服務本體。先在設定「增強服務」關「商業服務」，再凍結
- `com.oplus.pay` — OPPO 安全支付，新加坡用不上，卸不掉就凍結
- `com.oplus.olc` — 日誌服務，ColorOS 專門保護，Canta/Shizuku 卸不掉也停用不了；免 root 只有 Dhizuku 通道，不折騰就留著
- `com.oplus.aiunit` — AI 服務引擎，小布 AI 底層單元（149MB），被系統保護、停用按鈕灰的，只能凍結；不用 OPPO 的 AI 功能就凍結

## 可以卸/停用，沒可見影響
廣告遙測：`com.oplus.statistics.rom`、`com.oplus.dmp`、`com.oplus.onetrace`、`com.oplus.thirdkit`、`com.android.adservices.api`、`com.android.ondevicepersonalization.services`、`com.android.federatedcompute.services`（`com.oplus.metis` 已移出此行，見文末 2026-12-16 更正）
國行用不上：`com.oplus.acc.gac`（智慧雲加速，還可能頂掉自己的 VPN，建議卸）、`com.oplus.eid`、`com.oppo.instant.local.service`（快應用，建議凍結）、`com.heytap.openid`（停用）
工程/調試：`com.oplus.engineermode`、`com.oplus.engineercamera`、`com.oplus.engineernetwork`、`com.oplus.bttestmode`、`com.debug.loggerui`、`com.mediatek.lbs.em2.ui`、`com.mediatek.gnssdebugreport`、`com.android.traceur`、`com.android.microdroid.empty_payload`、`com.android.egg`
其他：`com.oplus.stdsp`（安全檢測，不是音頻 DSP；停用後非 Play 更新的安全掃描窗消失）、`com.coloros.operationManual`、`com.coloros.ocs.opencapabilityservice`、`com.coloros.mapcom.frame`、`com.android.carrierdefaultapp`、`com.android.vendors.bridge.softsim`、`com.microsoft.deviceintegrationservice` + `com.microsoftsdk.crossdeviceservicebroker`（不用 Phone Link 就一起卸）、`com.oplus.vip`（OPPO 會員/VIP 服務，不用就卸）、`com.android.systemui.accessibility.accessibilitymenu`（無障礙選單，不用無障礙功能就卸）

## 看用不用該功能
- `com.heytap.colorfulengine` — 動態壁紙/手機精靈，不用就卸
- `com.coloros.weather.service` — 系統天氣後台，不用系統天氣就跟天氣 App 一起卸，別只卸一個
- `com.oplus.eyeprotect` — 護眼模式，用就留
- `com.oplus.lfeh` — OPPO 耳機低延遲，普通藍牙不受影響
- `com.oplus.ovoicemanager`（+ `.wakeup`）— 小布語音，不用就一起停用
- `com.oplus.obrain` — 小布 AI 引擎，不用 AI 功能就停用
- `com.coloros.securityguard` — 親情守護，不用就卸
- `com.coloros.scenemode` — 簡易模式（老年機大字體桌面），不用就卸
- `com.oplus.sauhelper` — 系統升級提醒，凍結就不彈，仍可手動檢查更新
- `com.oplus.powermonitor` — 卸了耗電排行可能不準，電池/充電不受影響
- `com.android.musicfx` — 系統均衡器，不用就卸
- `com.android.theme.font.notoserifsource` — 思源宋體字體包，不用就卸
- `com.android.systemui.overlay.fingerprint.anim.halo.press` — 指紋動畫樣式，卸了少一種樣式
- `com.android.virtualization.terminal` — Android 自帶 Linux 終端，默認關閉；愛折騰可留著跑命令

## 附帶結論
- Quetta/Ente 彈「開屏廣告」是 GKD「開屏廣告-全局」規則誤觸發，不是 App 有廣告。把該規則對 Quetta、Ente 禁用，或直接關掉全局規則只留針對具體 App 的。
- 國行 Find X8（PKB110）雙 Nano-SIM，沒有 eSIM 硬件，設置裡開不出來；要 eSIM 只能用 5ber 這類適配卡佔一個卡槽，買前先裝它的 App 檢測卡槽兼容。

## 2026-12-16 凌晨補問的
- `com.oplus.aicall` — AI 通話助手，不用就卸/停用，正常打電話不受影響
- `com.oplus.aiwidgets` — AI 小組件，不用桌面 AI 組件就卸
- `com.oplus.aiseal` — 意圖執行架構，AI Automate（一鍵執行）執行組件，佔 60.7 MB（2026-12-16 更正：要用小布指令，先別凍，見下）
- `com.oplus.deepthinker` — AI 行為分析，建議停用
- `com.oplus.pantanal.ums` — 智慧建議服務（小布建議/流體雲卡片），佔 303 MB，設置裡停用是灰的（2026-12-16 更正：先別凍，見下）
- `com.oplus.metis` — 智慧決策服務，佔 139 MB，拿了日曆/位置/電話/簡訊權限（2026-12-16 更正：先別凍，見下）

## 2026-12-16 更正：小布指令失效
實測：凍結後小布指令不能用了。上面「建議凍結」的結論對要用小布指令的人不成立，先恢復 `com.oplus.metis` 實測，還不行再恢復 `com.oplus.pantanal.ums`；`com.oplus.aiseal`（意圖執行）也先別凍。哪個恢復後好了就把哪個定為別動，其餘再逐個試。同理 `com.oplus.aiunit`、`com.oplus.obrain`、`com.oplus.ovoicemanager` 是小布底層/語音，要用小布指令就都留著。

2026-12-16 08:18 結論：恢復 `com.oplus.metis` 後小布指令就好了——metis 定為別動。`pantanal.ums`、`aiseal` 可再逐個試凍，凍完測一次小布指令。
- `com.oplus.metis`：不用小布指令就可以刪/凍；要用小布指令就別動（2026-12-16 實測，凍了小布指令報「支援服務版本過低」）。
