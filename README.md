<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>午餐轉盤</title>

<style>
/* =============================
   版面與基本 UI 樣式
   ============================= */
body {
  font-family: "Microsoft JhengHei", sans-serif;
  text-align: center;
  background-color: #fff7ed;
  padding: 50px;
  color: #4b2e05;
}

h1 {
  color: #b91c1c;
}

#result {
  font-size: 36px;
  font-weight: bold;
  margin: 40px 0;
  color: #b91c1c;
  background: #fef3c7;
}

/* 按鈕樣式 */
button {
  background-color: #b91c1c;
  color: white;
  border: none;
  padding: 10px 20px;
  margin: 5px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

button:hover {
  background-color: #e11d48;
}

/* 抽選動畫（文字閃爍） */
.rolling {
  animation: blink 0.1s linear infinite;
}

@keyframes blink {
  0%, 100% { opacity: 0.8; }
  50% { opacity: 1; }
}
</style>
</head>

<body>
<h1>午餐轉盤</h1>
<p>不知道吃什麼？按下按鈕幫你決定！</p>

<!-- 轉盤 Canvas -->
<canvas id="wheelCanvas" width="300" height="300"></canvas>

<!-- 抽選結果 -->
<div id="result">等待抽籤中...</div>

<!-- 功能按鈕 -->
<div>
  <button id="draw">抽午餐！</button>
  <button id="reset">重設</button>
</div>
<hr>

<script>
/* ============================================================
   1. 餐廳列表與狀態變數
   ============================================================ */

const shops = [
  "麥當勞", "7-11", "包子商行", "玩米食",
  "自助餐", "丼物園", "四海遊龍", "滷味",
  "蒲家廚房", "趙班長飯卷", "涼麵", "拉手"
];

let lastPick = null;            // 記錄上一個抽到的（可選）
let remaining = [...shops];     // 未被抽過的餐廳列表（不重複抽）

const result = document.getElementById("result");
const drawBtn = document.getElementById("draw");
const resetBtn = document.getElementById("reset");

/* ============================================================
   2. 轉盤繪製（Canvas）
   ============================================================ */

const wheelCanvas = document.getElementById("wheelCanvas");
const ctx = wheelCanvas.getContext("2d");

let startAngle = 0;                             // 目前轉盤旋轉角度
const arc = Math.PI * 2 / shops.length;         // 每一個格子的角度（等分 12 格）

function drawWheel() {
  const R = 140;                                 // 轉盤半徑
  const textR = 100;                             // 文字半徑（字貼在外圈 100px）

  ctx.clearRect(0, 0, 300, 300);                 // 清除畫面