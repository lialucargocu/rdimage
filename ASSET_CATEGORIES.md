# 音樂平台素材分類與 CDN

素材上傳到儲存庫後，再建立版本 Tag / Release。程式網址固定使用該版本，避免 @main 隨上傳變動。

| 分類 | 儲存庫目錄 |
| --- | --- |
| 背景與場景預覽 | `0backgroud/` |
| 地圖分層素材 | `0map/` |
| 建築 | `1house/` |
| 男生／女生角色與服裝 | `2boy/`、`3girl/` |
| 遊戲縮圖 | `4game/` |
| 特效與其他 | `5other/` |
| 直笛素材 | `6recorder/` |
| 經典寵物 | `7pet/` |
| 新寵物、扭蛋與水中動畫 | `7pet/gacha-v1/` |
| 樂譜 | `8mxl/` |
| 背景音樂與音效 | `9music/` |
| 遊戲專用素材 | `music-games/` |
| 音樂任務音檔 | `music-missions/audio/` |

## SuShi_v1.4 補傳素材

本次新增 `7pet/gacha-v1/deer-1-v2/`：

- `sprout-deer-1-idle.gif`：修正後待機動畫。
- `sprout-deer-1-walk.gif`：修正後走路動畫。
- `sprout-deer-1-still.webp`：修正後靜態圖。

CDN 範例：

`https://cdn.jsdelivr.net/gh/lialucargocu/rdimage@SuShi_v1.4/7pet/gacha-v1/deer-1-v2/sprout-deer-1-idle.gif`

新版本保留先前全部目錄與檔案；舊 Tag 不修改。ZIP 若只附在 Release 的附件，不會自動變成上述 CDN 路徑。
