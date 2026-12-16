# 精簡清單｜OPPO Find X8

# ⚠️ X8 升級到 ColorOS 17 後，必須把系統語言設置為英文，才能在開發者選項裡看到「禁用權限監控」開關。Shizuku 在 OPPO 類機型上必須打開這個開關，否則用不了。


工具：[Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api)｜[Canta](https://play.google.com/store/apps/details?id=io.github.samolego.canta)

| 名稱 | 包名 | 可卸載 | 說明 |
|---|---|---|---|
| 聯通系統助手 | `com.mobiletools.systemhelper` | ✅ 可卸 | 中國聯通運營商組件，向運營商登記手機信息，國行獨有，新加坡用不上 |
| 移動註冊服務 | `com.coloros.regservice` | ✅ 可卸 | 中國移動運營商組件，向運營商登記手機信息，國行獨有，新加坡用不上 |
| 電信自註冊 | `com.oppo.ctautoregist` | ✅ 可卸 | 中國電信運營商組件，向運營商登記手機信息，國行獨有，新加坡用不上 |
| 系統統計 | `com.oplus.statistics.rom` | ✅ 可卸 | 廣告遙測 |
| 數據平台 | `com.oplus.dmp` | ✅ 可卸 | 廣告遙測 |
| 行為追蹤 | `com.oplus.onetrace` | ✅ 可卸 | 用戶行為追蹤/遙測 |
| 智能應用檢測 | `com.oplus.thirdkit` | ✅ 可卸 | 智能應用檢測/第三方雲檢測 |
| 廣告服務 | `com.android.adservices.api` | ✅ 可卸 | Privacy Sandbox/AdServices，卸了廣告不會消失 |
| 設備端個性化 | `com.android.ondevicepersonalization.services` | ✅ 可卸 | 設備端個性化（推薦/廣告） |
| 聯邦計算 | `com.android.federatedcompute.services` | ✅ 可卸 | 聯邦計算/設備端 ML |
| 智慧雲加速 | `com.oplus.acc.gac` | ✅ 可卸 | 智慧雲加速，國行用不上，還可能頂掉自己的 VPN，建議卸 |
| 電子身份 | `com.oplus.eid` | ✅ 可卸 | eID 電子身份，國行用不上 |
| 快應用 | `com.oppo.instant.local.service` | ✅ 建議凍結 | 快應用本地服務，廣告靠它跳轉，建議凍結 |
| 設備ID服務 | `com.heytap.openid` | ✅ 可停用 | 設備 ID 服務 |
| 工程模式 | `com.oplus.engineermode` | ✅ 可卸 | 工程模式 |
| 工程相機 | `com.oplus.engineercamera` | ✅ 可卸 | 工程相機 |
| 工程網絡 | `com.oplus.engineernetwork` | ✅ 可卸 | 工程網絡測試 |
| 藍牙測試 | `com.oplus.bttestmode` | ✅ 可卸 | 藍牙測試模式 |
| 日誌工具 | `com.debug.loggerui` | ✅ 可卸 | 調試日誌 UI |
| 定位工程測試 | `com.mediatek.lbs.em2.ui` | ✅ 可卸 | GPS/AGPS 工程測試工具，定位本身不受影響 |
| GNSS調試報告 | `com.mediatek.gnssdebugreport` | ✅ 可卸 | GNSS 調試報告 |
| 系統追蹤 | `com.android.traceur` | ✅ 可卸 | 系統追蹤（開發者診斷） |
| 虛擬化測試 | `com.android.microdroid.empty_payload` | ✅ 可卸 | 虛擬化測試載荷 |
| Android彩蛋 | `com.android.egg` | ✅ 可卸 | Android 彩蛋 |
| 安全檢測 | `com.oplus.stdsp` | ✅ 可卸 | 安全檢測（不是音頻 DSP）；停用後非 Play 更新的安全掃描窗消失 |
| 使用手冊 | `com.coloros.operationManual` | ✅ 可卸 | 手機使用手冊 |
| 開放能力服務 | `com.coloros.ocs.opencapabilityservice` | ✅ 可卸 | 開放能力認證 |
| 地圖組件 | `com.coloros.mapcom.frame` | ✅ 可卸 | 地圖組件框架，Google 地圖不受影響 |
| 運營商默認應用 | `com.android.carrierdefaultapp` | ✅ 可卸 | 運營商欠費跳轉處理，與通話/上網/VoLTE 無關 |
| SoftSIM橋 | `com.android.vendors.bridge.softsim` | ✅ 可卸 | SoftSIM 虛擬 SIM 橋，實體 SIM 不受影響 |
| 微軟跨設備服務 | `com.microsoft.deviceintegrationservice` | ✅ 可卸 | Phone Link 跨設備服務，不用就卸 |
| 微軟跨設備代理 | `com.microsoftsdk.crossdeviceservicebroker` | ✅ 可卸 | Phone Link 組件，同上一起卸 |
| 會員服務 | `com.oplus.vip` | ✅ 可卸 | OPPO 會員/VIP 服務，不用就卸 |
| 無障礙選單 | `com.android.systemui.accessibility.accessibilitymenu` | ✅ 可卸 | 無障礙選單，不用無障礙功能就卸 |
| AI通話助手 | `com.oplus.aicall` | ✅ 可卸 | AI 通話助手，不用就卸/停用，正常打電話不受影響 |
| AI小組件 | `com.oplus.aiwidgets` | ✅ 可卸 | AI 小組件，不用桌面 AI 組件就卸 |
| AI行為分析 | `com.oplus.deepthinker` | ✅ 建議停用 | AI 行為分析，建議停用 |
| 全域搜尋 | `com.heytap.quicksearchbox` | 🔒 只能凍結 | 國行版桌面下拉搜尋，被系統保護、Canta 卸不掉，只能凍結/停用；凍了下拉搜尋沒了 |
