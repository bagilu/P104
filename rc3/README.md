# P104 WhisperTour V0.004 — RC.3 手機聯機測試

測試網址： https://bagilu.github.io/P104/rc3/

> 獨立 GitHub Pages 測試路徑；沒有變更正式首頁 /P104/ 的檔案。匿名測試不代表正式驗收完成。

## 雙手機步驟
1. A 手機開啟測試網址，選「我是導遊」，按「建立群組及 QR Code」。
2. B 手機使用相機掃 A 手機的 QR Code，進入測試頁並加入。
3. A 按「開始語音導覽」，允許麥克風，講話。
4. B 按「啟用手機聲音」，確認可收聽（請使用耳機避免回音）。
5. A 測試靜音／取消靜音，B 應同步聽到靜音與恢復聲音。
6. A 暫時關閉分頁或中斷網路，五分鐘內以「恢復導遊」重新加入；檢查狀態。
7. A 按「結束全體導覽」，B 應於下一次狀態更新後收到結束通知。

## 目前尚未通過的門檻
- 尚未完成 Edge Function 實際 HTTP 回應、LiveKit 雙手機連線與 Apple Safari 權限測試。
- Cron 清理未設定（pg_net 尚未啟用）；五分鐘寬限監控取決於 maintenance cron 是否實際運作。
- 100 個名額為群組生命週期內不同遊客憑證配額，不是可釋放的同時在線名額。
- 測試頁對外可存取；勿在正式導覽使用，勿張貼 QR 公開宣傳。

## 部署定位
前端獨立：/rc3/index.html
後端測試：P104_secure_token_test
維護函式：P104_maintenance_test
資料庫：p104_secure_test，RLS + restricted RPC

測試結果紀錄：日期、設備（Android/iOS）、瀏覽器、步驟、是否通過、錯誤文字（勿記錄憑證或私人資料）。
