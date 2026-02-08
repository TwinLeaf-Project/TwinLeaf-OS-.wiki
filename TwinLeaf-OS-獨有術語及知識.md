# 獨有的知識及術語

以下介紹TwinLeaf OS 的獨有知識及術語，術語按用戶場景分類，方便閱讀。

[核心哲學與品牌](#核心哲學與品牌)

[產品及組件](#產品及組件)

[技術與架構](#技術與架構)

[社區與合作](#社區與合作)

# 核心哲學與品牌

### 用戶主權

TwinLeaf OS 的首要原則，此用戶在其設備和數碼環境中擁有絕對的**控制權**、**知情權**和**修改權**。

### 靜默私隱保護

TwinLeaf OS 的私隱標準，在系統設計上杜絕未經同意的資料收集，尤其是關鍵功能（例如自動化或Ai工具）默認本地運行，實現靜默守護。

### 類原子化

**類原子化** 是博藝工作室原創的概念，靈感來自當前熱門的「原子化系統」（如 Fedora Atomic、Bazzite等），但我們刻意不走完全不可變的路線。

它結合了原子化系統的**穩定性與回滾能力**，同時保留了**傳統 Linux 的自由度**：

- 用戶擁有完整權利，可直接修改內核、驅動、系統配置或其他核心組件（無需層級或容器限制）。

- 同時透過 btrfs snapshots + Timeshift 等工具，提供**一鍵回滾**能力：若新版本或自訂修改出現問題，可立即返回先前穩定狀態。

- 用戶也可自行決定是否跟隨上游更新，實施**無限期禁用更新**。

這是坊間目前尚未出現的平衡嘗試：

像原子化一樣安全可靠，卻不犧牲用戶的自主權與創作自由。

我們相信，真正的未來系統，不該強迫「不可變」，而是讓每位用戶都能在穩定與自由之間，找到屬於自己的平衡。

### Fuchan （ふーちゃん）

TwinLeaf OS 的官方吉祥物。



# 產品及組件

### TwinLeaf OS Next

TwinLeaf OS Next （中文暫譯：進化版），TwinLeaf OS家族的技術旗艦與未來探索版。

基於Fedora Linux 與 Wayland系桌面環境，採用最新或穩定組件，面向所有需求的用戶，用戶可自由修改或更換組件。


# 技術與架構

### Fedora Remix 

**Fedora Remix** 是 Fedora Project（Fedora Linux 的管理機構）為社群衍生發行版提供的官方品牌選項。  
它允許基於 Fedora Linux 構建的第三方發行版以「Remix」形式標識自身，從而明確表示系統源自 Fedora，但並非 Fedora 官方版本。

使用 Fedora Remix 品牌代表對 Fedora 商標的尊重與遵守，同時保留衍生項目的獨立身份與自訂特色。

著名例子：  
**Asahi Linux**（中文暫譯：旭日 Linux），專門為蘋果 Apple Silicon 晶片提供 Linux 解決方案。其技術旗艦版本採用 Fedora Linux 為基底，因此官方命名為 **Fedora Asahi Remix**。

博藝工作室同樣出於對 Fedora 社群與專案的尊重，在 TwinLeaf OS Next 的品牌上加入「Fedora Remix」標識，以清楚表明系統基底來自 Fedora，並區別於官方 Fedora 發行版。

這不僅是對 Fedora 商標指引的遵循，更是對開源精神中「透明與致敬」的實踐。

### COSMIC （TwinLeaf UI 基礎）

COSMIC（英文全稱：Computer Operating System Main Interface Components，即「電腦作業系統主介面元件」）是由美國 **Linux 消費級電腦製造商 System76** 開發的開源桌面環境，全面採用 **Rust** 語言打造。

COSMIC 從頭到尾以 Rust 為核心，極大提升了內存安全與穩定性，避免了傳統 C/C++ 桌面環境常見的崩潰與漏洞風險。它基於 Wayland 協議，提供現代化、流暢的桌面體驗，同時支援浮動與平鋪窗口模式（可自由切換），非常適合從 Windows 轉移的用戶。

**TwinLeaf OS Next 與 COSMIC 的關係**

**TwinLeaf OS Next** 決定以 COSMIC 作為第二版（TwinLeaf OS Next 2027）的核心桌面環境，取代原本計劃的 Hyprland及或取締KDE Plasma 6。 這一轉變源於博藝工作室對學習曲線、長期維護與穩定性的深思熟慮：

- Rust 語言讓 COSMIC 的核心更安全、更易維護，減輕了極大部分的開發負擔（無需每天 debug C++ 記憶體問題）。

- COSMIC 的模組化設計（面板、設定中心、應用皆可拆卸與自訂）高度符合用戶主權原則——您可以隨意修改、替換或重建環境，真正讓系統歸屬於自己。

TwinLeaf OS Next 將會在不久將來採用COSMIC（大約2027-28年度發布第二版），並根據香港本地化需要進行改造，以符合香港用戶所需。

### KDE Plasma （ TwinLeaf OS Next 2026 Sailor 默認桌面）

**KDE Plasma 6** 是由 KDE 組織開發的第六代 Plasma 桌面環境系列，以高品質、可靠、易用著稱，已被全球多家權威機構、企業與教育單位廣泛採用（如美國太空總署、CERN、Valve 等）。

為了確保 TwinLeaf OS 第一版穩定、可靠，並讓用戶能快速上手，我們選擇 **KDE Plasma 6** 作為默認桌面環境（即開機後的電腦介面）。這並非代表我們永遠綁定此環境，而是基於現階段的實際需求與長期發展考量所做的決定。

在 TwinLeaf OS 中，KDE Plasma 6 會經過深度本地化改造，包括：
- 預設 fcitx5-rime/Ibus 輸入法（包含速成及漢語拼音）
- 類原子化回滾機制（btrfs snapshots + Timeshift）
- 靜默私隱保護（預設禁用 telemetry）

未來版本（例如 TwinLeaf OS 2027 或分支）將持續評估其他桌面環境（如 COSMIC、Budgie 等）的成熟度與適合度，我們會根據用戶反饋、技術發展與項目願景，選擇最適合的介面。


### 官方級/社群級/系統級

TwinLeaf OS 關於系統維護的分級

* **官方級 （Official Level）**

由博藝工作室 TwinLeaf OS 負責人及系統維護委員會（SMC，系統維護委）負責以下：

•維護系統版本（如ISO檔案、更新軟件等）

•負責管理軟件包倉庫（Repo）

•官方 GitHub 、 Wiki 及支援頻道的管理。

•TwinLeaf OS Certified 認證計劃的審核工作與標識授權

* **社群級 （Community Level）**

歡迎任何社群（包括TwinLeaf OS 用戶、博藝工作室人員、開源愛好者等）參與：

•提出改善建議，完善用戶環境

•第三方軟件包的開發、測試與分享（放進Repo）

•美化 Rice 、主題、腳本的創作與交流

•對官方倉庫Pull Request 與討論

* **系統級（System Level）** 

最敏感、最私密的區域，完全屬於用戶個人，包括以下：

•自己個人設備的系統配置、行為記錄、檔案內容

•系統的私人日誌、快取、瀏覽記錄的細節

用戶報告問題時，我們無需要求你把整個系統的檔案給予我們修改，只需自己截圖或提供您認為有需要提供的檔案給我們即可。

TwinLeaf OS 官方及社群永遠不會要求用戶提供完整整個系統或提供個人身分證明文件。

### SELinux（Security-Enhanced Linux）

**SELinux**（中文：安全增強型 Linux）是由紅帽公司主導、美國國家安全局早期參與設計的 Linux 核心安全子系統。它透過 **強制存取控制（Mandatory Access Control，MAC）** 機制，嚴格限制程式與進程的權限，即使系統被入侵或惡意軟件感染，也能大幅降低破壞範圍。

簡單來說，SELinux 不會讓任何程式「為所欲為」——它會預先定義每個程式「允許做什麼、不允許做什麼」，從根源防止惡意行為擴散。

SELinux 現時已廣泛應用於：
- Red Hat Enterprise Linux（RHEL）
- CentOS、Rocky Linux 等企業級發行版
- Fedora（預設啟用）
- Android（Google 用它保護系統核心）

**TwinLeaf OS Next 與 SELinux 的關係**  

由於我們以 Fedora Linux 作為基底， **SELinux 已預設啟用並處於 Enforcing（強制）模式** 。  

這意味著從您開機的那一刻起，系統就自動受到這層強大的安全保護——無需額外設定，也不會影響日常使用（Fedora 已將 SELinux 調校得非常成熟）。

我們在 TwinLeaf OS Next 中不會關閉或弱化 SELinux，而是完全信任並借力這項技術，與 Fedora 社群共同守護您的系統安全與私隱。

這份靜默而堅定的保護，正是我們「從根源保障私隱」承諾的重要一環。


# 社區與合作

### 博藝工作室 （Benmak Workshop）

博藝工作室（英語：Benmak Workshop），原本類型為香港交通工作室，由交通迷及泳員**博藝絆愛**於2019年9月17日創立，現設有YouTube頻道並仍在運作，現時為綜合系的工作室，主要研究及開發其Linux 計劃或產品。

博藝工作室現時為TwinLeaf OS 的策劃機構，由博藝工作室創辦人暨行政總裁博藝絆愛負責該項目。

### 系統維護委員會

系統維護委員會（英語：System Maintenance Committee，簡稱：SMC），由博藝工作室召集組織的 GitHub 委員會，負責官方級（例如Fuchan包倉庫）的包管理及履行原則（自由及私隱）。