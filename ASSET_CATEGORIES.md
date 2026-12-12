# 音樂平台素材分類與 CDN

main 保留完整素材與原始路徑；舊 Tag 不變。jsDelivr 會檢查整個版本的素材總量，因此目前改用八個只含對應分類的分支與固定 Tag。這些分支重用既有素材，不是額外上傳八份完整儲存庫。

| 分類 | 分支 | 固定版本 Tag | 原有目錄 |
| --- | --- | --- | --- |
| 背景、地圖、建築 | cdn-world | SuShi_v1.4-world | 0backgroud、0map、1house |
| 角色、服裝 | cdn-characters | SuShi_v1.4-characters | 2boy、3girl |
| 遊戲素材 | cdn-games | SuShi_v1.4-games | 4game、music-games |
| 寵物與動畫 | cdn-pets | SuShi_v1.4-pets | 7pet |
| 音樂、音效 | cdn-music | SuShi_v1.4-music | 9music、music-missions |
| 其他、直笛、樂譜 | cdn-misc | SuShi_v1.4-misc | 5other、6recorder、8mxl、D-2.png、O4.png |
| 既有獎勵圖片第一組 | cdn-uploads-a | SuShi_v1.4-uploads-a | reward-images |
| 既有獎勵圖片第二組 | cdn-uploads-b | SuShi_v1.4-uploads-b | reward-images |

每個分類約 11～40 MiB，保留原始檔案路徑。5other/music-RPG.mp3 保留在 misc 分類；分類由原始路徑決定。

CDN 範例：

`https://cdn.jsdelivr.net/gh/lialucargocu/rdimage@SuShi_v1.4-pets/7pet/gacha-v1/deer-1-v2/sprout-deer-1-walk.gif`

本次只補傳三個修正後的小鹿檔案：idle.gif、walk.gif、still.webp，位於 7pet/gacha-v1/deer-1-v2/。其餘是既有素材。

student-avatar 是既有自選頭像目錄，沒有加入上述新 CDN 分類；原檔和原有連結保留。資料夾名稱不代表其中是學生本人照片。

SuShi_v1.4 Release 為版本索引；程式應使用表內帶分類後綴的 Tag。不要以整包 @SuShi_v1.4 當 CDN 根路徑。Release 附件 ZIP 不會自動變成上述 CDN 路徑。

日後只更新有變動的分類並建立新的固定 Tag；不修改舊 Tag，也不把程式的固定版本改成 @main。
