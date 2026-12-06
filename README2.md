---
title: 第十二周作業筆記撰寫.md
tags: [115網頁教材設計與實作(數位碩專班)]

---

---
title: 第十二周作業筆記撰寫
tags: [115網頁教材設計與實作(數位碩專班)]

---


# 第十二周作業筆記撰寫

## 詢問AI_1

:::success
```tex!
請使用 three.js 與 p5.js 製作一個3D島嶼場景，採用日系、低多邊形的美術風格，將平台設置於水面上，加入建築、樹木及道路，並使用球體與膠囊體製作大頭公仔角色，讓角色可以透過鍵盤及滑鼠點擊移動，加入走路動畫及碰撞判斷。使用透視攝影機，從右上方45度往下看，滑鼠上下移動可以改變20至50度的俯角，滾輪可以縮放，按住左鍵可以旋轉視角。
```
:::






---

## 詢問AI_2

:::success
```tex!
請加入日夜循環系統，設定現實時間五分鐘為遊戲中的一天，包含黎明、白天、黃昏及夜晚，根據時間改變天空及場景的光線。白天出現蝴蝶，夜晚出現螢火蟲，兩個時段都會出現貓咪。另外，請加入可以手動切換時間的功能。
```
:::

---

## 詢問AI_3

:::success
```tex!
我想將這個遊戲改成台灣歷史學習遊戲，將不同歷史時代分成不同的島嶼，每座島嶼具有符合當時歷史背景的建築及景物。加入傳送門，強制玩家按照歷史順序移動，每座島嶼設置 Past 與 Future 兩個傳送點，過去使用紅色，未來使用藍色，並在地面加入發光效果。
```
:::


---

## 詢問AI_4

:::success
```tex!
請在每座島嶼加入一道歷史題目及三隻隨機出沒的貓咪，捕捉一隻貓咪可以獲得一點，答對一道題目可以獲得三點，每兩點可以兌換一項造型。請計算遊戲中的總點數及適合設計的商品數量，並加入集點卡。玩家走到指定地點時會跳出題目，答錯時畫面震動並顯示正確答案，答對時播放三秒彩帶動畫，之後顯示解析。另外，請加入符合當時歷史背景的NPC，透過對話提供歷史知識及答題提示，而不是直接公布答案。
```
:::

---

## 詢問AI_5

:::success
```tex!
請加入角色自訂及換裝功能，遊戲開始時可以輸入姓名，選擇長髮或短髮、白色裙子或短褲，不使用具有性別暗示的外觀。可以兌換的商品包含髮型、衣服、背包及寵物，其中寵物有三種貓咪可以選擇，不能與島嶼上的貓咪重複。換裝介面左側為商品選擇，右側為可以360度旋轉的角色預覽。每座島嶼以特色建築作為商店，並加入背包功能，方便更換造型及查看集點卡。
```
:::

---

## 詢問AI_6

:::success
```tex!
切換至下一座島嶼時，希望攝影機先拉近，以人物為中心，並將人物傳送至特色建築門口，以建築作為背景。畫面上顯示該歷史時代的名稱，三秒後逐漸淡出，攝影機再恢復正常視角。請將主要程式放在 sketch.js 中，並提供完整且可以直接複製貼上的程式碼。
```
:::

---

## 詢問AI_7

:::success
```tex!
請在玩家輸入姓名後提供簡單的遊戲操作說明，並加入略過功能。歷史時間軸及時間控制介面平時縮小或收合，需要查看時再展開，避免遮擋遊戲畫面。另外，目前的傳送點不夠明顯，希望增加發光及粒子效果。考量未來可能發展成多人遊戲，島嶼的空間不能太小，並且希望加入題目收藏功能，方便日後複習。
```
:::

---

## 詢問AI_8

:::success
```tex!
我希望將遊戲開頭設計成一本書，玩家可以在書上寫下自己的名字並選擇角色外觀，確認後書本翻開並發出一道光，接著畫面變成全白，再進入歷史地圖。請將這個開頭動畫與原本的遊戲功能整合，提供完整的 index.html、style.css 及 sketch.js 程式碼。
```
:::

---

## 詢問AI_9

:::success
```tex!
目前雲朵與島嶼重疊，島嶼的景觀也不夠豐富，希望進行修正。切換島嶼時，人物與建築應以正面入鏡，歷史時代名稱需要放大並增加設計感。雖然每座島嶼應維持一致的美術風格，但可以使用不同色調、建築形式及特色景物呈現各個歷史時代，不要只有相似的房屋，NPC的外觀也應隨著時代改變。
```
:::



---

## 詢問AI_10

:::success
```tex!
請參考我提供的圖片，將島嶼改成具有日系童話感的低多邊形場景，適度提高色彩飽和度，增加草坡、岩石、水池、瀑布、橋梁及其他符合當時歷史背景的景物，讓島嶼更加豐富。地形及建築的配置不能影響玩家移動，也要避免高樓遮擋道路。請保留先前設計的所有遊戲功能，並提供修改後完整且可以直接複製貼上的程式碼，不需要另外提供檔案。
```
:::

## 程式碼
:::spoiler index.html
```tex=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">
  <title>貓咪時光島</title>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.4/p5.min.js"></script>

  <script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
    }
  }
  </script>

  <link rel="stylesheet" href="style.css">
</head>
<body>
  <script type="module" src="sketch.js"></script>
</body>
</html>
```
:::

:::spoiler style.css
```t=
* {
  box-sizing: border-box;
}

:root {
  --paper: #fff9e9;
  --green: #dcecc9;
  --dark: #615647;
  --brown: #9d7654;
  --pink: #efc3bd;
}

body {
  margin: 0;
  overflow: hidden;
  background: #b6dce9;
  color: var(--dark);
  font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif;
}

button, input, select {
  font: inherit;
}

button {
  border: 0;
  padding: 10px 15px;
  border-radius: 10px;
  background: var(--green);
  color: var(--dark);
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #c7dfad;
  transform: translateY(-2px);
}

button:disabled {
  opacity: 0.45;
  cursor: default;
}

input, select {
  padding: 10px;
  border: 1px solid #d7c8ae;
  border-radius: 8px;
  background: #fffdf5;
  color: var(--dark);
  max-width: 100%;
}

input[type="range"] {
  width: 100%;
  accent-color: #92b777;
}

h1, h2, h3, p {
  margin-top: 0;
}

#world, #hud {
  position: fixed;
  inset: 0;
}

#world {
  z-index: 0;
}

#hud {
  z-index: 2;
  pointer-events: none;
}

#world canvas, #hud canvas {
  display: block;
}

.floating {
  position: fixed;
  z-index: 4;
  background: rgba(255, 250, 234, 0.95);
  border: 1px solid #ffffffaa;
  border-radius: 18px;
  box-shadow: 0 5px 20px #344c5022;
  padding: 16px;
}

#info {
  left: 14px;
  top: 14px;
  width: 205px;
  font-size: 13px;
  line-height: 1.8;
}

#info h3 {
  margin-bottom: 8px;
}

#info button {
  padding: 8px 10px;
  margin: 3px 0;
}

#clock {
  right: 14px;
  top: 14px;
  width: 155px;
}

#clockTime {
  font-size: 24px;
  cursor: pointer;
}

#clockDetail {
  display: none;
  margin-top: 12px;
}

#clockDetail button {
  margin: 3px;
  padding: 7px;
}

#controls {
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 12px;
  text-align: center;
  pointer-events: none;
  white-space: nowrap;
}

#nearby {
  position: fixed;
  bottom: 90px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 4;
  padding: 10px 20px;
  border-radius: 20px;
  background: #fff9e9;
  display: none;
  pointer-events: none;
}

.modal {
  position: fixed;
  inset: 0;
  z-index: 10;
  display: none;
  align-items: center;
  justify-content: center;
  background: #263c4b65;
  backdrop-filter: blur(5px);
}

.panel {
  position: relative;
  width: min(780px, 92vw);
  max-height: 88vh;
  overflow: auto;
  padding: 30px;
  background: var(--paper);
  border-radius: 22px;
  box-shadow: 0 18px 60px #263c4b44;
}

.close {
  position: absolute;
  top: 12px;
  right: 12px;
  border-radius: 50%;
  background: #ebdfce;
  width: 35px;
  height: 35px;
  padding: 0;
}

.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 22px;
}

.preview {
  height: 310px;
  min-width: 0;
  background: #e8efd9;
  border-radius: 16px;
  overflow: hidden;
}

.preview canvas {
  display: block;
  touch-action: none;
}

.item {
  display: block;
  width: 100%;
  text-align: left;
  margin: 7px 0;
}

.tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 16px;
}

.note {
  background: #f0e9d8;
  padding: 15px;
  border-radius: 12px;
  margin: 10px 0;
  line-height: 1.8;
}

.answer {
  width: 100%;
  margin: 6px 0;
  text-align: left;
}

.correct {
  background: #cde6ae !important;
}

.wrong {
  background: #efb9b2 !important;
}

#toast {
  position: fixed;
  z-index: 40;
  left: 50%;
  top: 22%;
  transform: translateX(-50%);
  background: #fff9e9;
  padding: 14px 25px;
  border-radius: 20px;
  box-shadow: 0 8px 25px #0002;
  opacity: 0;
  transition: opacity 0.3s;
  pointer-events: none;
}

#flash {
  position: fixed;
  inset: 0;
  background: white;
  opacity: 0;
  z-index: 50;
  pointer-events: none;
}

#opening {
  position: fixed;
  inset: 0;
  z-index: 30;
  display: flex;
  align-items: center;
  justify-content: center;
  perspective: 1800px;
  background:
    radial-gradient(ellipse at 50% 35%,
    #fff5d5, #a6c9b1 55%, #6c948e);
}

.book {
  position: relative;
  width: min(860px, 92vw);
  height: min(510px, 83vh);
  padding: 15px;
  border-radius: 15px;
  background: #927052;
  box-shadow: 0 25px 65px #314a4866;
  transform-style: preserve-3d;
}

.pages {
  display: grid;
  grid-template-columns: 1fr 1fr;
  height: 100%;
  border-radius: 8px;
  overflow: hidden;
  background: #fff6df;
}

.page {
  position: relative;
  padding: 28px;
  overflow: auto;
  background:
    repeating-linear-gradient(
      0deg,
      transparent 0px,
      transparent 27px,
      #ae967510 28px
    ),
    #fff7e3;
}

.leftPage {
  box-shadow: inset -12px 0 20px #987d4822;
}

.rightPage {
  box-shadow: inset 12px 0 20px #987d4822;
}

.cover {
  position: absolute;
  inset: 0;
  z-index: 3;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 12px solid #927052;
  border-radius: 14px;
  background: #a7bf93;
  box-shadow: inset 0 0 0 2px #e7d5a4;
  transform-origin: left center;
  transition: transform 1.1s, opacity 0.8s;
}

.cover.open {
  transform: rotateY(-155deg);
  opacity: 0;
  pointer-events: none;
}

.cover h1 {
  font-family: Georgia, serif;
  font-size: clamp(30px, 5vw, 55px);
  letter-spacing: 6px;
  color: #fff5d5;
  text-shadow: 1px 3px #6b8265;
}

.bookDecoration {
  font-size: 65px;
  margin-bottom: 15px;
}

.bookLight {
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0;
  background: radial-gradient(
    ellipse at center,
    white,
    #fff4bb99 25%,
    transparent 65%
  );
}

.book.travel .bookLight {
  animation: magicLight 1.6s forwards;
}

.book.travel .rightPage {
  animation: pageTurn 0.45s 3;
  transform-origin: left center;
}

@keyframes magicLight {
  from { opacity: 0; transform: scale(0.2); }
  to { opacity: 1; transform: scale(4); }
}

@keyframes pageTurn {
  0% { transform: rotateY(0deg); }
  50% { transform: rotateY(-85deg); }
  100% { transform: rotateY(0deg); }
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-9px); }
  75% { transform: translateX(9px); }
}

.shake {
  animation: shake 0.12s 5;
}

.stampRow {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  padding: 12px 0;
  border-bottom: 1px dashed #d8cbb5;
}

.stamp {
  font-size: 22px;
  opacity: 0.18;
  filter: grayscale(1);
}

.stamp.active {
  opacity: 1;
  filter: none;
}

.timelineEntry {
  position: relative;
  margin-left: 15px;
  padding: 12px 20px;
  border-left: 3px solid #a6bd90;
}

.timelineEntry::before {
  content: "";
  position: absolute;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: #a6bd90;
  left: -8px;
  top: 20px;
}

.timelineEntry.current {
  background: #e0edcf;
  border-radius: 0 12px 12px 0;
}

small {
  color: #958b7c;
}

@media (max-width: 650px) {
  #info {
    width: 150px;
    padding: 10px;
    font-size: 11px;
  }

  #clock {
    width: 120px;
    padding: 10px;
  }

  .split {
    grid-template-columns: 1fr;
  }

  .preview {
    height: 220px;
  }

  .page {
    padding: 12px;
  }

  .book {
    height: 85vh;
  }

  #controls {
    font-size: 9px;
    max-width: 95vw;
    white-space: normal;
  }
}
```
:::


## sketch.js因為字數不足移至筆記2