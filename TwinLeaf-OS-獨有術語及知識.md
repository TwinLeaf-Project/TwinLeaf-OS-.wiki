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

基於Fedora Linux 與 Hyprland ，採用最新或穩定組件，面向追求尖端體驗和高度定制的用戶，用戶可自由修改或更換組件。


# 技術與架構

### Fedora Remix 

**Fedora Remix** 是 Fedora Project（Fedora Linux 的管理機構）為社群衍生發行版提供的官方品牌選項。  
它允許基於 Fedora Linux 構建的第三方發行版以「Remix」形式標識自身，從而明確表示系統源自 Fedora，但並非 Fedora 官方版本。

使用 Fedora Remix 品牌代表對 Fedora 商標的尊重與遵守，同時保留衍生項目的獨立身份與自訂特色。

著名例子：  
**Asahi Linux**（中文暫譯：旭日 Linux），專門為蘋果 Apple Silicon 晶片提供 Linux 解決方案。其技術旗艦版本採用 Fedora Linux 為基底，因此官方命名為 **Fedora Asahi Remix**。

博藝工作室同樣出於對 Fedora 社群與專案的尊重，在 TwinLeaf OS Next 的品牌上加入「Fedora Remix」標識，以清楚表明系統基底來自 Fedora，並區別於官方 Fedora 發行版。

這不僅是對 Fedora 商標指引的遵循，更是對開源精神中「透明與致敬」的實踐。

### Hyprland （TwinLeaf UI 基底）

Hyprland 是 Linux 界最受歡迎的 Wayland 合成器（compositor），以極致性能、流暢動畫與高度可定制化著稱。

純 Hyprland 初始狀態通常為黑屏，因為它僅提供核心窗口管理，壁紙、任務欄、啟動器等需用戶自行安裝與配置。這帶來無限自由，但對新手門檻較高。

TwinLeaf UI 是博藝工作室基於 Hyprland 深度定制的桌面介面。

我們預先完成所有必要配置，讓用戶安裝後即可開箱即用，無需手動逐步搭建。

同時，完全保留 Hyprland 的模組化特性——用戶可隨時修改、替換或移除任何部分，甚至完全剷除 TwinLeaf UI，自行重建桌面環境。

這正是 TwinLeaf OS Next 的設計理念：

* 在極致自由與開箱即用之間，為每位用戶找到最適合的平衡。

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

博藝工作室（英語：Benmak Workshop），原本為香港交通工作室，由交通迷及泳員**博藝絆愛**於2019年9月17日創立，現設有YouTube頻道並仍在運作，現時為綜合系的工作室，主要研究及開發其Linux 計劃或產品。

博藝工作室現時為TwinLeaf OS 的策劃機構，由博藝工作室創辦人暨行政總裁博藝絆愛負責該項目。

### 系統維護委員會

系統維護委員會（英語：System Maintenance Committee，簡稱：SMC），由博藝工作室召集組織的 GitHub 委員會，負責官方級（例如Fuchan包倉庫）的包管理及履行原則（自由及私隱）。