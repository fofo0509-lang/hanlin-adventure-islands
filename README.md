# 🏝️ 學習冒險群島（Learning Adventure Islands）
> **專為國小四、五、六年級打造的翰林版上學期互動式遊戲化複習平台**  
> 結合 3D 等距浮空島嶼地圖、即時音效合成、錯題特訓營、知識小抄與徽章扭蛋系統，讓複習課業就像玩 RPG 冒險一樣有趣！

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Zero Dependency](https://img.shields.io/badge/Deployment-Single_File_HTML-success?style=for-the-badge)

---

## ✨ 專案特色與亮點

* **🗺️ 三大主題 3D 等距浮空島嶼地圖**：
  * **🌋 數字火山（數學冒險島）**：幾何晶石、速率三角紀念碑與熔岩算數殿堂。
  * **🏡 寶島城堡（社會冒險島）**：紅磚三合院、淡水紅毛城、總統府塔樓、台北 101 與貿易港口。
  * **🍄 探險叢林（自然冒險島）**：巨大紅白斑點蘑菇、層狀岩石峽谷、電磁鐵線圈塔與彩虹瀑布。
* **📚 緊扣「翰林版國小上學期」課程進度**：
  * 涵蓋 **四年級、五年級、六年級** 共 **9 座獨立冒險島**、**90 道精選關卡**、**450 道圖文並茂題庫**（內建動態 SVG 幾何圖形、實驗器材圖、地形剖面圖與直式分數排版）。
* **🎮 完整遊戲化學習機制（Gamification）**：
  * **即時回饋與連勝 Combo**：答對觸發漂浮加分與音效，連續答對享額外積分加成。
  * **📕 智慧錯題本 & 一鍵重練**：答錯自動收錄並附上白話詳細解析，支援「單題重練」與「全部重練特訓營」。
  * **📜 隨身知識小抄**：內建各科公式定理、歷史時間軸與科學實驗對照表，隨時查閱複習。
  * **🥚 獎勵扭蛋機與畢業證書**：累積金幣抽取專屬主題徽章並佩戴於頭像旁；擊敗第 10 關最終 BOSS 可獲頒「小博士榮譽證書」。
* **💾 零後端純前端架構 & 自動存檔**：
  * 每個島嶼皆為獨立單一 `.html` 檔案，無需安裝任何套件或架設伺服器，透過瀏覽器 `localStorage` 自動保存各年級與各科目的闖關進度。

---

## 🗺️ 冒險群島檔案與課程對照表

將總大廳 `index.html` 與以下 9 個關卡檔案放置於同一根目錄下，即可透過介面自由穿梭：

| 年級 | 🌋 數字火山（數學） | 🏰 寶島城堡（社會） | 🍄 探險叢林（自然） |
| :---: | :--- | :--- | :--- |
| **四年級**<br>*(Grade 4)* | `math_volcano_g4.html`<br>真假帶分數、四則運算、二位小數、公里與公尺 | `formosa_castle_g4_social.html`<br>地圖方位地形、傳統建築飲食、節慶信仰、產業交通 | `explore_jungle_g4_science.html`<br>物質受熱溶解、可逆不可逆、防鏽保鮮、聲音與光學 |
| **五年級**<br>*(Grade 5)* | `math_volcano_g5.html`<br>異分母分數加減、多邊形面積、時間乘除、線對稱 | `formosa_castle_g5_social.html`<br>台灣地理環境、史前文化、荷西與鄭氏、清領開墾貿易 | `explore_jungle_g5_science.html`<br>水溶液溶解飽和、酸鹼試紙與導電、地球引力與摩擦力 |
| **六年級**<br>*(Grade 6)* | `math_volcano_g6.html`<br>圓周長與扇形面積、比與比值、速率三大公式與換算 | `formosa_castle_g6_social.html`<br>民主憲法與五權分立、選舉原則、消費保護、供需與貿易 | `explore_jungle_g6_science.html`<br>流水地形與三大岩類、地震防災、電流磁效應與電磁鐵 |

---

## 📁 專案目錄結構

```text
learning-adventure-islands/
├── index.html                        # 🏝️ 學習冒險群島總大廳（入口首頁）
├── math_volcano_g4.html              # 🌋 四年級數學・數字火山
├── math_volcano_g5.html              # 🌋 五年級數學・數字火山
├── math_volcano_g6.html              # 🌋 六年級數學・數字火山
├── formosa_castle_g4_social.html     # 🏡 四年級社會・寶島城堡
├── formosa_castle_g5_social.html     # 🏯 五年級社會・寶島城堡
├── formosa_castle_g6_social.html     # 🏛️ 六年級社會・寶島城堡
├── explore_jungle_g4_science.html    # 🍄 四年級自然・探險叢林
├── explore_jungle_g5_science.html    # 🧪 五年級自然・探險叢林
├── explore_jungle_g6_science.html    # 🧲 六年級自然・探險叢林
└── README.md                         # 📖 專案說明文件
```

---

## 🚀 快速部署至 GitHub Pages

1. 將上述全部 `.html` 檔案與本 `README.md` 上傳至您的 GitHub Repository 根目錄。
2. 進入 Repository 的 **Settings（設定）** ➔ 左側選單點選 **Pages**。
3. 在 **Build and deployment** 下的 **Source** 選擇 `Deploy from a branch`。
4. **Branch** 選擇 `main`（資料夾維持 `/ (root)`），點擊 **Save**。
5. 等待約 1～2 分鐘重新整理頁面，即可取得專屬的公開遊戲網址（`https://<你的帳號>.github.io/<專案名稱>/`），手機、平板與電腦皆可免安裝直接開啟遊玩！

---

## 🛠️ 技術架構說明

* **排版與視覺樣式**：使用 [Tailwind CSS](https://tailwindcss.com/) CDN 搭配自訂 CSS Keyframes 動畫（浮空島嶼懸浮、雲朵飄移、3D 立體按壓按鈕、彩帶慶祝特效）。
* **互動圖表與場景**：全站地圖場景、地形剖面、幾何圖形與實驗器材皆採用原生 **SVG** 向量繪製，任何螢幕尺寸縮放皆保持清晰銳利。
* **零外部音檔合成器**：內建原生 **Web Audio API** 音效引擎，無需額外載入 `.mp3` 音檔即可播放點擊、答對、答錯、抽扭蛋與輕快背景音樂（支援一鍵靜音切換）。