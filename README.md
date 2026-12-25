# Operating System Lab - 作業系統模擬器專題

GitHub Pages 網址：https://tivontai-art.github.io/OS-Simulator-Project/

作業系統彈性學習，把課本上的 CPU 排程、程序同步跟頁面置換做成三個可以直接在瀏覽器操作的網頁模擬器，希望能透過實際點按鈕跟看動畫，讓演算法跑起來的過程更好懂。

## 三個模擬器內容與操作

### Task 1：CPU Scheduling（CPU 排程）
可以自己輸入每個程序的 Arrival Time 跟 Burst Time，也能隨時新增或刪除程序。支援 FCFS、SJF（非搶先）和 RR（可調 Time Quantum），跑完會畫出 Gantt Chart，並算出每個程序的 Finish Time、Turnaround Time、Waiting Time 和平均值。

操作時填好時間或直接點預設案例，可以選「單一演算法時間軸」一秒一秒看誰在 CPU 跑、誰在 Ready Queue 等；也可以切到「三演算法同步對決」一次比較三種排程的快慢。

### Task 2：Process Synchronization（程序同步）
模擬 Thread A 和 Thread B 一起修改同一個共享變數 counter（初值為 0）。支援「無鎖模式」和「Mutex 鎖定模式」，可以手動控制兩個 Thread 輪流執行 LOAD、ADD、STORE（加鎖模式會有 LOCK 和 UNLOCK）。

操作時選好模式後，輪流按 Thread A 或 Thread B 的按鈕看兩個 Thread 怎麼搶資源；不想一步一步按的話，也可以直接點上方的一鍵劇本重現碰撞或排隊過程。

### Task 3：Page Replacement（頁面置換）
輸入一串 Reference String（限 0 到 9999 的整數）跟 Frame 數量（1 到 8），支援 FIFO、LRU 和額外做的 Clock（Second-Chance）演算法，會列出每一步 Frame 裡裝了什麼頁，並統計 Page Hit 和 Page Fault 次數。

操作時輸入序列或點預設案例後，可以一次看全部結果、逐步播放，或是開「FIFO vs. LRU 同步對照」直接看兩種策略的差別。

## 自己加的小設計

1. Task 1 先猜再看結果與雙指標標示：在三演算法對決模式裡加了「先猜哪個平均等待時間最短」的小互動，揭曉結果時會同時把平均 Waiting Time 最短和平均 Turnaround 最短的標出來。
2. Task 2 碰撞紅字提醒與安全交錯對照：無鎖模式如果發生後寫蓋掉前寫，會跳紅字提醒 Lost Update；另外多做了一個「沒加鎖但剛好沒撞到」的劇本，用來對照 Race Condition 有時候會正常、有時候會出錯的特性。Mutex 模式則會把搶不到鎖的 Thread 放進 Waiting Queue。
3. Task 3 白話提示與 Clock 指標：每一步都會簡單寫出為什麼 Hit 或換掉哪一頁，也把 Clock 演算法的指標跟 R-bit 變化畫出來，並放了 Belady's Anomaly 的案例方便直接測試。

## 測試紀錄

### Task 1：CPU Scheduling
- 案例 A（6 程序比較）：輸入 P1(0,7)、P2(2,4)、P3(4,1)、P4(5,4)、P5(0,3)、P6(0,9)，RR Quantum = 2。預期 SJF 平均等待時間最短。實際結果：FCFS 平均 WT 12.00（TAT 16.67）、SJF 平均 WT 6.33（TAT 11.00，最短）、RR 平均 WT 12.83（TAT 17.50）。
- 案例 B（含 CPU 空閒）：輸入 P1(1,5)、P2(3,3)、P3(10,4)、P4(11,2)，RR Quantum = 2。預期 t=0~1 和 t=9~10 顯示 IDLE。實際結果：正確顯示兩段 IDLE，FCFS 跟 SJF 平均 WT 都是 1.50，RR 是 2.00。

### Task 2：Process Synchronization
- 無鎖模式（Lost Update）：依序執行 A:LOAD -> B:LOAD -> A:ADD -> B:ADD -> A:STORE -> B:STORE。預期 Thread B 蓋掉 A 的結果，最後 counter = 1。實際結果：畫面跳出 Lost Update 提醒，最終 counter = 1。
- Mutex 鎖定模式：依序執行 A:LOCK -> B:LOCK -> A 做完並 UNLOCK -> B 接手並 UNLOCK。預期 B 搶不到鎖會進 Waiting Queue，最後 counter = 2。實際結果：B 在第 2 步進入 BLOCKED，等 A 解鎖後才繼續，最終 counter = 2。

### Task 3：Page Replacement
- 案例 A（FIFO vs. LRU）：輸入 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2，Frames = 3。預期 LRU 的 Page Fault 比 FIFO 少。實際結果：FIFO 為 10 Faults、3 Hits；LRU 為 9 Faults、4 Hits（同組測 Clock 為 9 Faults、4 Hits）。
- 案例 B（Belady's Anomaly）：輸入 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5，演算法選 FIFO。預期 Frame 變多時 Fault 反而增加（9 -> 10）。實際結果：Frame = 3 時為 9 Faults，調成 Frame = 4 變成 10 Faults。
- 輸入防呆測試：輸入 -1、3.14、abc 或 99999。預期擋下來並跳錯誤提示。實際結果：頁面出現紅字錯誤訊息且不會往下算。

## AI 協作與自己修改的過程

這次主要是跟 NotebookLM 以及 Antigravity 協作完成三個模擬器的 HTML、CSS 和 JavaScript，架構出來之後，我自己跑過各種案例，並透過 Antigravity 進行功能測試、修正功能問題與調整畫面排版：

1. Task 1 甘特圖與比較邏輯：一開始測甘特圖時，發現相鄰兩格的時間數字會黏在一起（像是 77、1111），後來改成每格只顯示左邊起始時間，最後一格才補上結束時間；另外也補上了 Turnaround 最短的標示和先猜結果的功能。
2. Task 2 步驟驗證：手動測試無鎖交錯跟 Mutex 阻擋／喚醒的順序，確認每一步 reg 跟 counter 的數字都跟手算一樣，並多加了一個「無鎖安全交錯」按鈕來做對比。
3. Task 3 輸入防呆與案例整理：初版連負數、小數和英文都能輸入照跑，後來改成嚴格限制只能輸 0 到 9999 的整數；測試預設按鈕時也發現原本案例 B 跟 C 重複了，最後精簡成保留經典對照跟 Belady's Anomaly 兩組，以及使用Antigravity修正逐步播放功能無法正常執行的問題。
4. 頁面修正與最後測試：依自己整理的資料夾結構修改 index.html 的跳轉路徑，並用 Antigravity 進行整體功能測試，修正部分功能與Task 2及Task 3的畫面排版，確認三個模擬器、頁面互動與「返回首頁」都能正常顯示與運作，最後再次由我進行最後測試。
5. 使用NotebookLM生成README後由我自行確認及修改內容

## 參考資料

- 專題題目與規格：OS_彈性學習_GitHub創意模擬器.pdf
- 介面與互動設計參考：NITK OS Simulator v2（https://github.com/RVBilimagga/OS-simulator-v2）
  僅參考他們做 OS 教學模擬器的方向，沒有複製任何程式碼或樣式。版面改成由上到下的單欄設計，Task 2 也是照這次題目需求重寫成 Thread A/B 的 LOAD、ADD、STORE 交錯和 Lost Update 觀察。
