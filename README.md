# OPPO Find X8 精簡清單

# ⚠️ X8 升級到 ColorOS 17 後，必須把系統語言設置為英文，才能在開發者選項裡看到「禁用權限監控」開關。Shizuku 在 OPPO 類機型上必須打開這個開關，否則用不了。

ColorOS 國行版逐個包查證＋實測的結論（2026-12-15/16）。Canta 卸載只是對當前用戶卸載，卸錯在 Canta 第二個標籤頁恢復。建議分批卸，用一天沒問題再繼續。

| 包名 | 可卸載 | 說明 |
|---|---|---|
| `com.tencent.soter.soterserver` | ❌ 別動 | 微信指紋支付靠它，卸了只能輸密碼 |
| `com.android.vending` | ❌ 別動 | Google 商店，卸了商店就廢 |
| `com.google.android.gms` | ❌ 別動 | Google Play 服務，卸了商店就廢 |
| `com.google.android.gsf` | ❌ 別動 | Google 服務框架，卸了商店就廢 |
| `com.heytap.htms` | ❌ 別動 | 雲控本體同時是賬號同步地基，整包卸會出問題 |
| `com.oplus.customize.coreapp` | ❌ 別動 | 主題核心，卸了主題/壁紙/字體切換可能出問題 |
| `com.oplus.metis` | ⚠️ 看功能 | 智慧決策服務，139 MB，拿了日曆/位置/電話/簡訊權限。不用小布指令就可以刪/凍；要用小布指令就別動（2026-12-16 實測：凍了小布指令報「支援服務版本過低」，恢復即好） |
| `com.oplus.credential` | ⚠️ 先停用實測 | OPPO 通行密鑰提供方，疑似搶彈窗的那個。停用後測通行密鑰創建/登錄，正常就保持停用，彈窗就只剩 Google/Bitwarden |
| `com.oplus.qualityprotect` | ⚠️ 先停用實測 | 用途不明，停用試兩天，後台殺應用/耗電異常就啟用回來 |
| `com.mediatek.gbaservice` | ⚠️ 先停用實測 | 運營商網絡認證，停用後看通話上網 |
| `com.coloros.lockassistant` | ⚠️ 先停用實測 | 鎖屏助手，停用後看鎖屏快捷/通知 |
| `com.oplus.locationproxy` | ⚠️ 先停用實測 | 位置代理，停用後看地圖定位 |
| `com.fido.asm` | ⚠️ 先停用實測 | 舊 FIDO 組件，停用後測通行密鑰登錄 |
| `com.heytap.mcs` | ⚠️ 先留著 | 廠商推送通道。WhatsApp/Gmail 走 FCM 不受影響；微信/QQ/抖音被殺後可能收不到消息。廣告還多再卸試，不正常就恢復 |
| `com.oplus.postmanservice` | ⚠️ 先留著 | 廠商推送通道，同上 |
| `com.opos.ads` | 🔒 只能凍結 | 廣告服務本體，卸不掉。先在設定「增強服務」關「商業服務」，再凍結 |
| `com.oplus.pay` | 🔒 只能凍結 | OPPO 安全支付，新加坡用不上，卸不掉就凍結 |
| `com.oplus.olc` | 🔒 卸不掉 | 日誌服務，ColorOS 專門保護，Canta/Shizuku 卸不掉也停用不了；免 root 只有 Dhizuku 通道，不折騰就留著 |
| `com.oplus.aiunit` | 🔒 只能凍結 | AI 服務引擎，小布 AI 底層單元，149 MB，被系統保護、停用按鈕灰的。用小布指令就留著 |
| `com.oplus.statistics.rom` | ✅ 可卸 | 廣告遙測 |
| `com.oplus.dmp` | ✅ 可卸 | 廣告遙測 |
| `com.oplus.onetrace` | ✅ 可卸 | 用戶行為追蹤/遙測 |
| `com.oplus.thirdkit` | ✅ 可卸 | 智能應用檢測/第三方雲檢測 |
| `com.android.adservices.api` | ✅ 可卸 | Privacy Sandbox/AdServices，卸了廣告不會消失 |
| `com.android.ondevicepersonalization.services` | ✅ 可卸 | 設備端個性化（推薦/廣告） |
| `com.android.federatedcompute.services` | ✅ 可卸 | 聯邦計算/設備端 ML |
| `com.oplus.acc.gac` | ✅ 可卸 | 智慧雲加速，國行用不上，還可能頂掉自己的 VPN，建議卸 |
| `com.oplus.eid` | ✅ 可卸 | eID 電子身份，國行用不上 |
| `com.oppo.instant.local.service` | ✅ 建議凍結 | 快應用本地服務，廣告靠它跳轉，建議凍結 |
| `com.heytap.openid` | ✅ 可停用 | 設備 ID 服務 |
| `com.oplus.engineermode` | ✅ 可卸 | 工程模式 |
| `com.oplus.engineercamera` | ✅ 可卸 | 工程相機 |
| `com.oplus.engineernetwork` | ✅ 可卸 | 工程網絡測試 |
| `com.oplus.bttestmode` | ✅ 可卸 | 藍牙測試模式 |
| `com.debug.loggerui` | ✅ 可卸 | 調試日誌 UI |
| `com.mediatek.lbs.em2.ui` | ✅ 可卸 | GPS/AGPS 工程測試工具，定位本身不受影響 |
| `com.mediatek.gnssdebugreport` | ✅ 可卸 | GNSS 調試報告 |
| `com.android.traceur` | ✅ 可卸 | 系統追蹤（開發者診斷） |
| `com.android.microdroid.empty_payload` | ✅ 可卸 | 虛擬化測試載荷 |
| `com.android.egg` | ✅ 可卸 | Android 彩蛋 |
| `com.oplus.stdsp` | ✅ 可卸 | 安全檢測（不是音頻 DSP）；停用後非 Play 更新的安全掃描窗消失 |
| `com.coloros.operationManual` | ✅ 可卸 | 手機使用手冊 |
| `com.coloros.ocs.opencapabilityservice` | ✅ 可卸 | 開放能力認證 |
| `com.coloros.mapcom.frame` | ✅ 可卸 | 地圖組件框架，Google 地圖不受影響 |
| `com.android.carrierdefaultapp` | ✅ 可卸 | 運營商欠費跳轉處理，與通話/上網/VoLTE 無關 |
| `com.android.vendors.bridge.softsim` | ✅ 可卸 | SoftSIM 虛擬 SIM 橋，實體 SIM 不受影響 |
| `com.microsoft.deviceintegrationservice` | ✅ 可卸 | Phone Link 跨設備服務，不用就卸 |
| `com.microsoftsdk.crossdeviceservicebroker` | ✅ 可卸 | Phone Link 組件，同上一起卸 |
| `com.oplus.vip` | ✅ 可卸 | OPPO 會員/VIP 服務，不用就卸 |
| `com.android.systemui.accessibility.accessibilitymenu` | ✅ 可卸 | 無障礙選單，不用無障礙功能就卸 |
| `com.heytap.colorfulengine` | ⚠️ 看功能 | 多彩引擎，動態壁紙/手機精靈，不用就卸 |
| `com.coloros.weather.service` | ⚠️ 看功能 | 系統天氣後台，不用系統天氣就跟天氣 App 一起卸，別只卸一個 |
| `com.oplus.eyeprotect` | ⚠️ 看功能 | 護眼模式，用就留 |
| `com.oplus.lfeh` | ⚠️ 看功能 | OPPO 耳機低延遲，普通藍牙不受影響 |
| `com.oplus.ovoicemanager`（+ `.wakeup`） | ⚠️ 看功能 | 小布語音管理/喚醒。用小布指令就留著，不用就一起停用 |
| `com.oplus.obrain` | ⚠️ 看功能 | 小布 AI 引擎。用小布指令就留著，不用 AI 功能就停用 |
| `com.coloros.securityguard` | ⚠️ 看功能 | 親情守護，不用就卸 |
| `com.coloros.scenemode` | ⚠️ 看功能 | 簡易模式（老年機大字體桌面），不用就卸 |
| `com.oplus.sauhelper` | ⚠️ 看功能 | 系統升級提醒，凍結就不彈，仍可手動檢查更新 |
| `com.oplus.powermonitor` | ⚠️ 看功能 | 電量監控，卸了耗電排行可能不準，電池/充電不受影響 |
| `com.android.musicfx` | ⚠️ 看功能 | 系統均衡器，不用就卸 |
| `com.android.theme.font.notoserifsource` | ⚠️ 看功能 | 思源宋體字體包，不用就卸 |
| `com.android.systemui.overlay.fingerprint.anim.halo.press` | ⚠️ 看功能 | 指紋動畫樣式，卸了少一種樣式 |
| `com.android.virtualization.terminal` | ⚠️ 看功能 | Android 自帶 Linux 終端，默認關閉；愛折騰可留著跑命令 |
| `com.oplus.aicall` | ✅ 可卸 | AI 通話助手，不用就卸/停用，正常打電話不受影響 |
| `com.oplus.aiwidgets` | ✅ 可卸 | AI 小組件，不用桌面 AI 組件就卸 |
| `com.oplus.aiseal` | ⚠️ 看功能 | 意圖執行架構，AI Automate（一鍵執行）執行組件，60.7 MB。用小布指令先別凍，可逐個試凍、凍完測一次小布指令 |
| `com.oplus.deepthinker` | ✅ 建議停用 | AI 行為分析，建議停用 |
| `com.oplus.pantanal.ums` | ⚠️ 看功能 | 智慧建議服務（小布建議/流體雲卡片），303 MB，設置裡停用是灰的。用小布指令先別凍，可逐個試凍、凍完測一次小布指令 |

## 附帶結論
- 紅包助手不是獨立包，是藏在別的系統包裡的功能，Canta 裡搜不到；不用把設置裡的開關關掉即可，不佔後台。
- DBS digibank 檢測到無線調試（Shizuku 用的）會鎖定，用銀行前關掉無線調試和 USB 調試；已精簡的包不受影響。
- Quetta/Ente 彈「開屏廣告」是 GKD「開屏廣告-全局」規則誤觸發，不是 App 有廣告。把該規則對 Quetta、Ente 禁用，或直接關掉全局規則只留針對具體 App 的。
- 國行 Find X8（PKB110）雙 Nano-SIM，沒有 eSIM 硬件，設置裡開不出來；要 eSIM 只能用 5ber 這類適配卡佔一個卡槽，買前先裝它的 App 檢測卡槽兼容。
