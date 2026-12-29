---
ai_assisted: true
ai_role: "Codex 整理桌面版實機截圖、重現步驟與未解問題"
human_curator: "@jerry860416-del"
human_reviewed: false
---

# 月桂城的候鯨夜 · 桌面試玩筆記

**最想請人幫忙試的一件事**　從北門走到西側石凳，在按 F 前停下來看看。你第一眼覺得應該站在哪裡，先鬆開哪個夾子？歡迎把第一次的反應回報到 [054 共創單 #1022](https://github.com/waterdolphinkiller/sao-100-floors/issues/1022)，不用先讀完提示。

[遊戲更新 559da55](https://github.com/jerry860416-del/sao-100-floors/commit/559da55b28c6b9472b1e5043f4fde430f40da2d9) · [試玩說明與按鍵](https://github.com/jerry860416-del/sao-100-floors/blob/559da55b28c6b9472b1e5043f4fde430f40da2d9/docs/demos/floor-054/README.md) · [任務與設定](https://github.com/jerry860416-del/sao-100-floors/tree/559da55b28c6b9472b1e5043f4fde430f40da2d9/floors/floor-054)

這是公開審閱版的測試紀錄。要玩這版，請取遊戲分支，這個筆記分支只加了圖文。在電腦準備 Git、Python 3 和支援 WebGL 2 的瀏覽器。

```sh
git clone --depth 1 --filter=blob:none --sparse --branch feat/floor-054-starfall-trails https://github.com/jerry860416-del/sao-100-floors.git laurel-054
cd laurel-054
git sparse-checkout set docs/demos/floor-054 docs/demos/floor-001 docs/demos/floor-041 docs/shared
python -m http.server 7540 --bind 127.0.0.1
```

打開 [第 054 層練習模式](http://127.0.0.1:7540/docs/demos/floor-054/?practice=1)。要驗進度重讀，請在獨立瀏覽器設定檔使用[正常模式](http://127.0.0.1:7540/docs/demos/floor-054/)。不需要提供帳號或存檔。

![月桂城主街，可沿藍色鑲磚往北門。](arrival.jpg)

## 1　同一個石凳，停下來的地方會影響受傷結果

| 持續往前，抵達後等 3 秒 | 中途停約 2.27 秒，抵達後也等 3 秒 |
| --- | --- |
| ![內側一路走到石凳](route-east.jpg) | ![停過兩秒後在相同位置再次挨撞](route-pause.jpg) |
| HP 13,444，F 可用 | HP 11,244，途中及到達後各受 1,100 傷害 |

從內建北門起點 (0, −16.7) 面北。以每秒 60 個模擬步重播，按 W 74 步、A 55 步、W 111 步，最後等 180 步。右圖只在最後一段走完第 56 步時多等了 136 步。最終位置同為 (−4.125, −30.575)。兩次都尚未按 F。這項測試無法推論開著選單也會被打。

**再站久一點**　從同一起點再試，靠花徑的兩個位置各站 7 秒都損失 1,100 HP。繞到西側旗帶旁 (−6.45, −32)，等 7 秒仍滿血，F 也能用。下圖是這個位置。建議讓白布、旗帶與互動標籤帶路，再保留內側的直撲威脅。

![西側旗帶旁有足夠時間觀察，白布在主角右手邊，標籤偏向花徑。](route-rim.jpg)

## 2　看得到提示，還看不出該拉哪一邊

| 選哪一端 | 收好以後 |
| --- | --- |
| ![拆夾選單蓋住藤籃](ctrl-linen.jpg) | ![進度改為送到旅店南窗，白布仍在](ctrl-taken.jpg) |

先拆上風夾會顯示床單掛網，按「取回」立刻原地重試。[任務稿](https://github.com/jerry860416-del/sao-100-floors/blob/559da55b28c6b9472b1e5043f4fde430f40da2d9/floors/floor-054/quests/quest-last-sheet.md#L31)寫的退兩步取回還沒有對應動作。選對時進度已寫入，石凳上仍有白布。預期能看到布角迎風、掛網、取回與收空的藤籃。

![東側的手套試用點，兩排外觀相近。](ctrl-east-walk.jpg)

「誰把口袋縫歪了」的高低木釘外觀相近。店內交樣片後的兩個袋口很清楚，適合把同一種辨識方法用到戶外。

| 花冠鋪交件前 | 交件後 |
| --- | --- |
| ![櫃檯右側架上是樣片](ctrl-before.jpg) | ![紅綠兩只布兜換上高架](ctrl-after.jpg) |

## 3　釣台的亮光讓人想收竿

| 觀鯨時 | 回店看畫 |
| --- | --- |
| ![兩處都顯示回頭，竿尖也發亮](ctrl-glint.jpg) | ![回店後棧橋上多了一雙腳印](ctrl-return.jpg) |

首舞後在花冠鋪翻看取票旁的畫，再到星降湖釣台沿倒影望去。靜音看完後按 C 能解開謎題。希望先讓窗花和水光呼應，錯過時再追加中央提示，右上按鍵說明常駐。也歡迎回報第一次是否以為要收竿。

## 4　怪物的身體能不能比紅圈更早告訴你怎麼躲？

![第一隻花庭甲準備直撲，主角遮住部分甲殼。](final-charge.jpg)

| 第二隻，花冠門前 | 第三隻，往迴廊方向 |
| --- | --- |
| ![門前的展殼](ctrl-second.jpg) | ![門後的展殼](ctrl-third.jpg) |

兩次都從正面相距 1.7 開始，等 33 步再按 S 28 步，兩次都滿血。原地等 61 步則各扣 950 HP。想先用第三隻旁邊的花壇與側道改變走位，維持原有數值和預警時間。

| 西坡引到金紋石後 | 撞散露腹 |
| --- | --- |
| ![花團擋住捲瓣甲鬆爪的動作](ctrl-aim.jpg) | ![花團撞散後出現側腹反擊機會](ctrl-burst.jpg) |

西坡能整段繞過。想打時先引花團撞石，再繞上前打側腹。單純橫移能避傷，無法讓甲殼打開。希望鬆爪、離手、露腹的姿勢能更清楚。

## 接下來的分工建議

1. 石凳與木釘的互動位置、鏡頭和繞行路。先試從北門出發，途中停下仍能靠提示走到安全側。
2. 床單遇風和掛網的演出、收走後的空籃及旅店回訪。讀檔和重試都不應重複發錢。
3. 湖階視線、圓窗倒影和釣台提示。保留靜音、方向鍵和 C 鍵。
4. 直撲前的輪廓、第三隻花庭甲的站位、西坡捲瓣甲的鬆爪提示。逐一對照傷害與反擊結果。
5. 長衣兩種選擇的交班演出。確認未接支線仍能走主線，兩位舞伴和兩名出戰搭檔都能通關。

以上為待驗證的改善方向。願意試一小段的夥伴，可以留言說想接哪一項、用哪個版本試、在哪裡停下來。也歡迎只回報遊玩感受。

## 證據範圍與署名

這 16 張原圖取自同一批 054 遊戲程式的本機版本，桌面 Chromium，1152 × 648。拍攝時用原本機共用依賴，公開審閱分支沿用上游 de5cda2 的新版共用存檔和修訂過的試玩說明。北門走路測試使用內建入口、鍵盤及固定時間步，拍照前重置跟隨鏡頭。其他分段測試包含指定進度、機位、重設血量或定位敵人，僅用來驗證互動和判傷。尚無真人初玩統計。

造型與場景來自第 054 層作者 @jerry860416-del 和 [SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors) 專案貢獻者。圖文依專案 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 條款分享，第三方素材保留原署名與授權，詳見[本層來源](https://github.com/jerry860416-del/sao-100-floors/blob/559da55b28c6b9472b1e5043f4fde430f40da2d9/docs/demos/floor-054/README.md)。
