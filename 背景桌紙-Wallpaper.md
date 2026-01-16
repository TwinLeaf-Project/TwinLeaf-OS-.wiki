# 背景桌紙 Wallpaper

TwinLeaf OS 採用Hyprland 官方的桌紙系統 Hyprpaper，用戶需要從終端（Terminal）經過GNU nano或Visual Studio Code（圖形化腳本修改工具）修改配置檔案。

## 修改方法（TwinLeaf OS 簡化版）

注意：官方介紹及詳細配置說明請見[Hyprland官網](https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper/#setting-wallpapers) 

所需材料：螢幕名稱、圖片（可從瀏覽器、curl等方法下載圖片），或需自己能熟悉的腳本修改工具（源代碼修改器）。

難度：⭐⭐（需要文字終端處理（特別是輸入命令））

1. **首先**，按Super+Q打開終端，在終端輸入 `nano ~/.config/hypr/hyprpaper.conf`，並回車（按Enter）。

**有關檔案或需自行建立：我們可能未有將預設配置檔案裝在安裝包，如無法從任何腳本修改工具進入或保存失敗，請透過建立指令或其他可行方式，建立新檔案。**


2. **之後**，在Nano修改器的畫面，寫上以下文字：

`preload=（目標圖片的路徑，例如：/usr（或者你的用戶名）/Downloads/Wallpaper01.jpg）`

`wallpaper=<monitor-name>,（目標圖片的路徑，例如：/usr（或者你的用戶名）/Downloads/Wallpaper01.jpg）`

（解釋：“preload”預載圖片/“wallpaper”啟動桌紙）

3. **其次**，檢查螢幕路徑，可另外打開一個終端，輸入`Hyprctl monitors`，檢查你的螢幕名稱、數量、螢幕比例、頻率等，記下參數並在步驟二，將檔案文字中的 `<monitor-name>` 改為你的螢幕名稱（例如：eDP-1）

4. **最後**，儲存（保存）你已寫好的檔案，退出腳本修改工具，在終端輸入`pkill hyprpaper && hyprpaper`，強制關閉並重啟hyprpaper，如系統背景有顏色或圖片，以及無報錯的情況下，桌紙將會啟動並使用你所選擇的背景照片。

## 問題解決

* 背景未能顯示圖片

解決方法：認真檢查路徑（例如目標圖片、螢幕等）、檢查是否能正確保存以修改的配置檔案。

* 未能保存配置檔案

解決方法：先搜尋位置（有可能路徑不一），如無，則需透過make directory（mkdir）命令處理`mkdir -p ~/.config/hypr/hyprpaper.conf`建立新檔案，並有機會需要剷除可能有的檔案。 

