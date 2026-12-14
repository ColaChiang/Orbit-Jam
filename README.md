# Orbit Jam · 星軌節奏機

把四種樂器排成星軌，讓指針每轉一圈，演奏一小節。

[下載單檔版](https://raw.githubusercontent.com/ColaChiang/Orbit-Jam/main/index.html)（若顯示原始碼，請另存為 index.html），用瀏覽器開啟即可。無須安裝套件、登入或連網。

## 試試看

1. 播放「月球漫步」，從最外圈到最內圈依序是星鈴、貝斯、踩鈸、大鼓。
2. 點一下「大鼓」旁的 ↻，讓鼓點延後一格。再按復原，聽聽重拍位置的差別。
3. 點星點增減音符，點樂器名稱切換靜音，或用隨機變奏換一組節奏。
4. 調整 BPM，匯出兩小節 WAV。編輯狀態會在瀏覽器允許時保存在本機。

## 實作

單頁 HTML、SVG 和原生 JavaScript。每小節 16 格，每格時長為 15 / BPM 秒。Web Audio API 以音訊時鐘排程，畫面以 requestAnimationFrame 同步。星鈴與貝斯的音高由格子決定，旋轉這兩軌也會改變旋律。

OfflineAudioContext 先合成三小節，略過暖機的第一小節，讓前一圈的尾音自然延續到匯出的開頭。輸出為單聲道 44.1 kHz、16-bit PCM WAV。切換到背景分頁時會停止播放。
