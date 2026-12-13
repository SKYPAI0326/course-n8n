# n8n 課任務佇列

建立：2026-11-02。卡片格式、分派表、證據等級與運作規則以 `_規範/循環作業.md` 為準。
本課補充：n8n 課的 push 依記憶「Session 工作流規則 2」走三方驗證；純文字或純 HTML 改動、未涉及 workflow 或 builder 邏輯者可走一般流程。

---

## N-01 m1-2-tunnel 的 ngrok 免費方案限制已過時
- 類型：講義事實更新（不在分派表內，需人判斷用語）
- 來源：知識庫 V-02 重驗（2026-11-02），見知識庫 `01-維基/概念/課程與教學設計/外部 SaaS 免費門檻.md`
- 範圍：`courses/n8n/lessons/m1-2-tunnel.html:325` 的提示框
- 現況：寫「ngrok free plan 兩個限制：(1) 每次重啟 URL 會變（同 Quick Tunnel）；(2) 第一次用瀏覽器訪問會出現警告頁」。ngrok 官方定價頁（2026-11-02）顯示 Free 方案附一個帳號專屬的固定 dev domain，第 (1) 點已不成立；另有每月 1 GB 傳輸、2 萬次 HTTP/S 請求上限。第 (2) 點本次未查證。
- 預期變動：只有該頁提示框，加上依 `CLAUDE.md` 重建的搜尋索引與 sitemap
- 驗收：提示內容與 ngrok 官方頁一致（第 (2) 點一併查證）；若講義其他段落依賴「網址會變」的前提（例如每次重啟要重設 webhook），一併列出；`python3 docs/lint-page.py courses/n8n/lessons/m1-2-tunnel.html` 無 BLOCKER
- 證據要求：M（lint）加 H（用語與教學影響由使用者確認）
- 相依：無
- 狀態：done（2026-11-02 使用者確認用語；commit c63de44b、merge 4d8dcd80 推上 origin/main）
- 結果：分支 `claude/n8n-ngrok-n01-20261102`。提示框改為「ngrok 免費方案須知」：固定網址（形如 xxxx.ngrok-free.app）重啟不變、每月 1 GB 傳輸與 2 萬次請求；警告頁按繼續即可、7 天內不再出現，程式呼叫可加 header 跳過。第 (2) 點已依 ngrok 官方 free plan limits 文件查證屬實。依賴「網址會變」的段落：本頁第 203 行屬 Quick Tunnel、本來就正確；`m0-workflow-07-tunnel.html` 與 `tunnel-quick.command`／`.bat` 未提網址會變。lint 0 BLOCKER；搜尋索引與 sitemap 重建後無變動，實際變動只有本頁。已在瀏覽器確認排版（暫時隱藏密碼關卡檢視，未改原始檔）。
- 衍生：N-02

## N-02 ngrok 備用步驟缺少設定帳號 token
- 類型：講義與試跑包步驟（不在分派表內，需人判斷）
- 來源：N-01 處理時發現
- 範圍：`courses/n8n/lessons/m1-2-tunnel.html` 備用方案步驟 1–3；`courses/n8n/assets/n8n-starter-kit/tunnel-quick.command` 對話框文字（`.bat` 指向講義）
- 現況：步驟是「註冊 → 下載解壓 → `./ngrok http 5678`」。ngrok 官方入門與下載頁都在啟動前放 `ngrok config add-authtoken <token>` 一步（A 級證據，2026-11-02 搜尋 ngrok.com）；官方文件未寫明跳過時的錯誤行為，尚未實機驗證。
- 預期變動：講義步驟與腳本對話框文字；改到試跑包即重建下載包
- 驗收：真人在未設定 token 的機器實測 `ngrok http 5678` 的結果（E）；若確實需要，補上取得與設定 token 的單一步驟，並符合飛輪原則一（學員不需自行判斷）；lint 0 BLOCKER
- 證據要求：E 加 H；改到試跑包屬 starter-kit，依 n8n 課三方驗證規則
- 相依：N-01
- 狀態：done（2026-11-02 merge e8c7e773 推上 origin/main，線上已核對）
- 補充證據（2026-11-02）：ngrok 官方錯誤頁 ngrok.com/docs/errors/err_ngrok_4018 寫明「This ngrok session is not authenticated. ngrok requires an account and a valid credential to start a session.」並指向 dashboard 的 your-authtoken 頁。缺步驟一事已由官方文件證實；E 改為驗證補上步驟後學員能否走完。
- 進度（2026-11-02，三方驗證中）：本機分支 `local/n8n-ngrok-authtoken-20261102`，commit 85e8470e `[LOCAL ONLY · NOT FOR PUSH]`。講義補步驟 3（Your Authtoken 頁複製 token → `./ngrok config add-authtoken 你的token`）；腳本對話框同步（bash -n、osacompile 通過）；zip 只替換該腳本（755、12 成員、CRC 通過）；lint 0 BLOCKER；search-index 與 sitemap 無變動。待 Codex 審查結果與使用者實機驗證。
- Codex 獨立審查（2026-11-02，唯讀、fresh context，約 10 萬 tokens）：指令與網址、腳本引號、zip 一致性、變動範圍 4 項 PASS；1 項 medium：未說明要先 cd 到 ngrok 解壓資料夾。已修（commit 6710e77d，同樣 LOCAL ONLY）。剩使用者實機驗證（E）。
- 使用者實機（2026-11-02，E）：未裝 ngrok、無設定檔的 Mac（arm64）依新版講義走完，全部通過：ERR_NGROK_4018 重現、設定 token 後取得固定網址且重啟不變、瀏覽器警告頁可通過；未遇到 Gatekeeper 阻擋。
- 三方驗證完成，整理為 `feat/n8n-ngrok-authtoken-20261102`（commit 32431064）。2026-11-02 使用者決定直接併入 main：merge e8c7e773；Pages 部署後線上講義含 authtoken 步驟、線上 zip 雜湊與本機相同。狀態：done
