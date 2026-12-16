# OPPO Find X8 精簡清單

# ⚠️ X8 升級到 ColorOS 17 後，必須把系統語言設置為英文，才能在開發者選項裡看到「禁用權限監控」開關。Shizuku 在 OPPO 類機型上必須打開這個開關，否則用不了。


| 包名 | 可卸載 | 說明 |
|---|---|---|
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
| `com.oplus.aicall` | ✅ 可卸 | AI 通話助手，不用就卸/停用，正常打電話不受影響 |
| `com.oplus.aiwidgets` | ✅ 可卸 | AI 小組件，不用桌面 AI 組件就卸 |
| `com.oplus.deepthinker` | ✅ 建議停用 | AI 行為分析，建議停用 |
