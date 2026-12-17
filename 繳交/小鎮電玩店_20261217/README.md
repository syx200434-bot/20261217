---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://syx200434-bot.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://syx200434-bot.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/syx200434-bot/20261217
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:24:05

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以用 "three" 載入本機的 lib/three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定：移除預設邊距與捲軸 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布填滿整個視窗 */
    #scene-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* 畫面下方中央的操作提示文字（電腦版） */
    #prompt {
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      padding: 12px 24px;
      background: rgba(0, 0, 0, 0.72);
      color: #ffffff;
      font-size: 20px;
      font-weight: bold;
      border-radius: 999px;
      border: 2px solid #ff4d4d;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s ease;
      z-index: 10;
      white-space: nowrap;
    }

    #prompt.show {
      opacity: 1;
    }

    /* 闖關完成的橫幅（畫面上方中央） */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      padding: 14px 28px;
      background: linear-gradient(135deg, #ff3b3b, #ff9900);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.35s ease, transform 0.35s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #banner.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 進門與出門時的黑色淡入淡出遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.55s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* p5.js 遊戲的全螢幕 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      display: none;
      z-index: 30;
      background: #000000;
    }

    #game-frame.show {
      display: block;
    }

    /* 手機觸控控制區（預設隱藏，在窄螢幕或觸控裝置顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 12;
    }

    /* 左下角十字方向鍵容器 */
    .dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 52px);
      grid-template-rows: repeat(3, 52px);
      pointer-events: auto;
    }

    .dpad button,
    #btn-action {
      border: 2px solid rgba(255, 255, 255, 0.7);
      background: rgba(0, 0, 0, 0.45);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      touch-action: none;
    }

    .dpad button:active,
    #btn-action:active {
      background: rgba(255, 77, 77, 0.8);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }

    /* 右下角圓形「E」按鈕 */
    #btn-action {
      position: fixed;
      right: 28px;
      bottom: 52px;
      width: 72px;
      height: 72px;
      border-radius: 50%;
      font-size: 28px;
      background: rgba(220, 40, 40, 0.72);
      pointer-events: auto;
    }

    /* 手機尺寸或觸控螢幕時：顯示觸控按鈕，並把提示文字移到畫面上方 */
    @media (max-width: 900px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      #prompt {
        bottom: auto;
        top: 20px;
        font-size: 18px;
        padding: 10px 20px;
      }
      #banner {
        top: 72px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 小鎮畫面 -->
  <canvas id="scene-canvas"></canvas>

  <!-- 互動提示文字 -->
  <div id="prompt">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="banner"></div>

  <!-- 轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="往前">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-right" aria-label="右轉">→</button>
      <button id="btn-down" aria-label="往後">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 內嵌 p5.js 遊戲的 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 基本場景、相機與渲染器設定 ====================
    const canvas = document.getElementById('scene-canvas');
    const promptEl = document.getElementById('prompt');
    const bannerEl = document.getElementById('banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天藍色背景
    scene.fog = new THREE.Fog(0x87ceeb, 28, 70);  // 淡淡的遠景霧氣

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;

    // 燈光：環境光 + 太陽光（方向光）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xffffff, 0.9);
    sunLight.position.set(16, 28, 18);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 70;
    const d = 24;
    sunLight.shadow.camera.left = -d;
    sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d;
    sunLight.shadow.camera.bottom = -d;
    scene.add(sunLight);

    // 儲存所有房子的碰撞箱（AABB），用來防止主角穿牆
    const colliders = [];

    // ==================== 2. 40×40 草地與十字道路 ====================
    const TOWN_SIZE = 40;
    const TOWN_HALF = TOWN_SIZE / 2;

    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5ca95c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x4b4f54 });
    const roadX = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 6), roadMat);
    roadX.rotation.x = -Math.PI / 2;
    roadX.position.y = 0.01;
    roadX.receiveShadow = true;
    scene.add(roadX);

    const roadZ = new THREE.Mesh(new THREE.PlaneGeometry(6, TOWN_SIZE), roadMat);
    roadZ.rotation.x = -Math.PI / 2;
    roadZ.position.y = 0.01;
    roadZ.receiveShadow = true;
    scene.add(roadZ);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 4) continue; // 十字路口中心不畫虛線
      const dashX = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.2), lineMat);
      dashX.rotation.x = -Math.PI / 2;
      dashX.position.set(i, 0.02, 0);
      scene.add(dashX);

      const dashZ = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 2), lineMat);
      dashZ.rotation.x = -Math.PI / 2;
      dashZ.position.set(0, 0.02, i);
      scene.add(dashZ);
    }

    // ==================== 3. 製作房子、電玩店與招牌 ====================
    // 製作一般房子（方塊身體 + 四角錐屋頂 + 小門 + 窗戶）
    function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotY = 0 }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 牆壁方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（ConeGeometry 設定 4 個邊）
      const roofHeight = 2.6;
      const roofRadius = Math.max(width, depth) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofHeight, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 裝飾用門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.1),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.set(0, 1.0, depth / 2 + 0.03);
      group.add(door);

      // 裝飾用窗戶
      const winMat = new THREE.MeshBasicMaterial({ color: 0xdff6ff });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.1), winMat);
      winL.position.set(-width * 0.28, height * 0.58, depth / 2 + 0.03);
      group.add(winL);

      const winR = winL.clone();
      winR.position.x = width * 0.28;
      group.add(winR);

      scene.add(group);

      // 加入碰撞範圍（稍微加大一點避免主角貼進牆壁）
      colliders.push({
        minX: x - width / 2 - 0.45,
        maxX: x + width / 2 + 0.45,
        minZ: z - depth / 2 - 0.45,
        maxZ: z + depth / 2 + 0.45,
      });
    }

    // 在小鎮放置 3 棟不同顏色的一般房子
    createHouse({ x: 10, z: -10, width: 5, height: 3.6, depth: 5, wallColor: 0xf4e3b2, roofColor: 0xc05640 });
    createHouse({ x: -10, z: 10, width: 5.4, height: 3.8, depth: 4.8, wallColor: 0xb7d5e5, roofColor: 0x456280 });
    createHouse({ x: 11, z: 10, width: 4.8, height: 3.4, depth: 5.2, wallColor: 0xd9c2f0, roofColor: 0x6b4b8a });

    // 製作「GAME 電玩店」霓虹紅字看板的 CanvasTexture
    function createArcadeSignTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 160;
      const ctx = c.getContext('2d');

      // 深色底板
      ctx.fillStyle = '#181020';
      ctx.fillRect(0, 0, c.width, c.height);

      // 霓虹外框
      ctx.strokeStyle = '#ff2a2a';
      ctx.lineWidth = 10;
      ctx.shadowColor = '#ff0000';
      ctx.shadowBlur = 18;
      ctx.strokeRect(12, 12, c.width - 24, c.height - 24);

      // 霓虹紅字「GAME 電玩店」
      ctx.fillStyle = '#ff4d4d';
      ctx.font = 'bold 62px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('GAME 電玩店', c.width / 2, c.height / 2 + 4);

      const texture = new THREE.CanvasTexture(c);
      texture.needsUpdate = true;
      return texture;
    }

    // 電玩店位置與尺寸（紅磚色大房子，位於左上區塊，朝南面對道路）
    const ARCADE_X = -9;
    const ARCADE_Z = -9;
    const ARCADE_W = 8;
    const ARCADE_H = 5.2;
    const ARCADE_D = 6.5;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 紅磚色主體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x9e3b2e })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 門框後方黑色室內入口（開門後可以看到黑黑的店內）
    const doorWidth = 2.0;
    const doorHeight = 3.0;
    const interior = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x0b0b12 })
    );
    interior.position.set(0, doorHeight / 2, ARCADE_D / 2 + 0.02);
    arcadeGroup.add(interior);

    // 可以旋轉打開的門：用 Group 當作「門軸」（放在門的左側邊緣）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, ARCADE_D / 2 + 0.05);

    const doorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0x3b2314 })
    );
    doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
    doorPanel.castShadow = true;
    doorPivot.add(doorPanel);

    // 門把（金色小球）
    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.6, roughness: 0.3 })
    );
    knob.position.set(doorWidth - 0.28, 1.35, 0.11);
    doorPivot.add(knob);

    arcadeGroup.add(doorPivot);

    // 屋頂看板（使用 CanvasTexture）
    const signMat = new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() });
    const signSideMat = new THREE.MeshLambertMaterial({ color: 0x222222 });
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.4, 2.0, 0.35),
      [signSideMat, signSideMat, signSideMat, signSideMat, signMat, signSideMat]
    );
    signBoard.position.set(0, ARCADE_H + 1.2, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(signBoard);

    // 看板兩側的支撐柱
    const poleGeo = new THREE.CylinderGeometry(0.1, 0.1, 1.4, 8);
    const poleL = new THREE.Mesh(poleGeo, signSideMat);
    poleL.position.set(-2.3, ARCADE_H + 0.3, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(poleL);
    const poleR = poleL.clone();
    poleR.position.x = 2.3;
    arcadeGroup.add(poleR);

    // 電玩店兩側發光的櫥窗
    const neonWinMat = new THREE.MeshBasicMaterial({ color: 0x33e6ff });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.6, 1.5, 0.08), neonWinMat);
    aWinL.position.set(-2.5, 2.1, ARCADE_D / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.5;
    arcadeGroup.add(aWinR);

    scene.add(arcadeGroup);

    // 加入電玩店碰撞範圍
    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2 - 0.45,
      maxX: ARCADE_X + ARCADE_W / 2 + 0.45,
      minZ: ARCADE_Z - ARCADE_D / 2 - 0.45,
      maxZ: ARCADE_Z + ARCADE_D / 2 + 0.45,
    });

    // 電玩店門口偵測點（用來判斷是否顯示「按 E 開門」）
    const DOOR_TRIGGER_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // ==================== 4. 製作 8 棵樹 ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      // 圓柱樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.36, 2.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x7c4a26 })
      );
      trunk.position.y = 1.0;
      trunk.castShadow = true;
      tree.add(trunk);

      // 圓錐樹葉
      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 3.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x2d7d3a })
      );
      leaves.position.y = 3.2;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      // 樹幹碰撞範圍
      colliders.push({
        minX: x - 0.6,
        maxX: x + 0.6,
        minZ: z - 0.6,
        maxZ: z + 0.6,
      });
    }

    const treePositions = [
      [-16, -6], [-16, -15], [5, -16], [16, -6],
      [-16, 6],  [-5, 16],   [5, 16],  [16, 15],
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // ==================== 5. 製作主角（方塊身體、球形頭、圓柱手腳、黑帽子） ====================
    const hero = new THREE.Group();
    hero.position.set(0, 0, 5); // 初始位置在十字路口南邊，面向電玩店方向
    hero.rotation.y = Math.PI;  // 預設朝北（-Z 方向）

    // 身體（方塊）
    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.7, 0.9, 0.42),
      new THREE.MeshLambertMaterial({ color: 0x2f6df6 })
    );
    bodyMesh.position.y = 1.05;
    bodyMesh.castShadow = true;
    hero.add(bodyMesh);

    // 頭部（球形）
    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.32, 16, 16),
      new THREE.MeshLambertMaterial({ color: 0xffd1a9 })
    );
    headMesh.position.y = 1.82;
    headMesh.castShadow = true;
    hero.add(headMesh);

    // 眼睛（幫助分辨正面方向）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
    eyeL.position.set(-0.11, 1.85, 0.28);
    hero.add(eyeL);
    const eyeR = eyeL.clone();
    eyeR.position.x = 0.11;
    hero.add(eyeR);

    // 黑色帽子（帽沿 + 帽身）
    const hatMat = new THREE.MeshLambertMaterial({ color: 0x181818 });
    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.45, 0.06, 16), hatMat);
    hatBrim.position.y = 2.04;
    hatBrim.castShadow = true;
    hero.add(hatBrim);
    const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.3, 0.28, 16), hatMat);
    hatTop.position.y = 2.2;
    hatTop.castShadow = true;
    hero.add(hatTop);

    // 製作手臂與腿部的關節 Pivot（放在肩膀和髖部，擺動時才自然）
    const armMat = new THREE.MeshLambertMaterial({ color: 0xffd1a9 });
    const legMat = new THREE.MeshLambertMaterial({ color: 0x333b48 });

    function makeLimb(radius, length, mat, px, py) {
      const pivot = new THREE.Group();
      pivot.position.set(px, py, 0);
      const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, length, 10), mat);
      mesh.position.y = -length / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      hero.add(pivot);
      return pivot;
    }

    const leftArm = makeLimb(0.1, 0.65, armMat, -0.47, 1.42);
    const rightArm = makeLimb(0.1, 0.65, armMat, 0.47, 1.42);
    const leftLeg = makeLimb(0.12, 0.62, legMat, -0.18, 0.62);
    const rightLeg = makeLimb(0.12, 0.62, legMat, 0.18, 0.62);

    scene.add(hero);

    // ==================== 6. 鍵盤與手機觸控輸入管理 ====================
    const input = { forward: false, backward: false, left: false, right: false };
    let state = 'roam'; // 狀態：'roam'(自由走動) | 'entering'(進門中) | 'playing'(玩遊戲中) | 'exiting'(過關跑出來)

    function handleKey(e, isDown) {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') input.forward = isDown;
      if (k === 'arrowdown' || k === 's') input.backward = isDown;
      if (k === 'arrowleft' || k === 'a') input.left = isDown;
      if (k === 'arrowright' || k === 'd') input.right = isDown;
      if (isDown && k === 'e') tryEnterArcade();
    }

    window.addEventListener('keydown', (e) => {
      if (state === 'playing') return;
      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(e.key)) {
        e.preventDefault();
      }
      handleKey(e, true);
    });
    window.addEventListener('keyup', (e) => handleKey(e, false));

    // 綁定手機觸控按鈕（使用 pointer 事件同時相容滑鼠與手指）
    function bindHoldButton(id, key) {
      const btn = document.getElementById(id);
      const down = (e) => { e.preventDefault(); input[key] = true; };
      const up = (e) => { e.preventDefault(); input[key] = false; };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointercancel', up);
      btn.addEventListener('pointerleave', up);
    }

    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      tryEnterArcade();
    });

    // ==================== 7. 碰撞偵測與邊界檢查 ====================
    function canMoveTo(nx, nz) {
      // 不能走出 40×40 小鎮邊界
      const margin = 0.8;
      if (nx < -TOWN_HALF + margin || nx > TOWN_HALF - margin || nz < -TOWN_HALF + margin || nz > TOWN_HALF - margin) {
        return false;
      }
      // 不能穿過房子與樹幹
      for (const box of colliders) {
        if (nx > box.minX && nx < box.maxX && nz > box.minZ && nz < box.maxZ) {
          return false;
        }
      }
      return true;
    }

    // ==================== 8. 開門進店與遊戲 postMessage 互通 ====================
    let doorTargetAngle = 0; // 0 為關門，-Math.PI * 0.6 為往外轉開
    let animTimer = 0;
    let bannerTimeout = null;

    function isNearDoor() {
      const dist = Math.hypot(hero.position.x - DOOR_TRIGGER_POS.x, hero.position.z - DOOR_TRIGGER_POS.z);
      return dist <= 2.2;
    }

    function tryEnterArcade() {
      if (state !== 'roam' || !isNearDoor()) return;
      state = 'entering';
      animTimer = 0;
      promptEl.classList.remove('show');
      input.forward = input.backward = input.left = input.right = false;
      doorTargetAngle = -Math.PI * 0.62; // 門繞著門邊轉開
    }

    function launchGame() {
      state = 'playing';
      gameFrame.src = 'game/index.html';
      gameFrame.classList.add('show');
      gameFrame.onload = () => {
        // 載入完成後讓遊戲取得鍵盤焦點
        gameFrame.focus();
        try {
          gameFrame.contentWindow.focus();
        } catch (err) {
          // 忽略跨來源限制
        }
      };
    }

    function showBanner(score) {
      bannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      bannerEl.classList.add('show');
      if (bannerTimeout) clearTimeout(bannerTimeout);
      bannerTimeout = setTimeout(() => {
        bannerEl.classList.remove('show');
      }, 6000);
    }

    // 監聽 game/index.html 傳回的過關訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      // 關掉遊戲 iframe
      gameFrame.classList.remove('show');
      gameFrame.src = 'about:blank';
      window.focus();

      // 把主角放回門內，準備往外跑出來並跳起舉手
      hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.3);
      hero.rotation.y = 0; // 面向南方（門外）
      doorPivot.rotation.y = -Math.PI * 0.62;
      doorTargetAngle = -Math.PI * 0.62;

      state = 'exiting';
      animTimer = 0;
      fadeOverlay.classList.remove('active');
      showBanner(data.score ?? 0);
    });

    // ==================== 9. 主動畫迴圈 ====================
    const clock = new THREE.Clock();
    let walkPhase = 0;

    function updateCamera() {
      // 相機在主角後上方平滑跟隨
      const backDist = 7.5;
      const height = 4.6;
      const targetPos = new THREE.Vector3(
        hero.position.x - Math.sin(hero.rotation.y) * backDist,
        hero.position.y + height,
        hero.position.z - Math.cos(hero.rotation.y) * backDist
      );
      camera.position.lerp(targetPos, 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 門平滑開關
      doorPivot.rotation.y += (doorTargetAngle - doorPivot.rotation.y) * Math.min(1, dt * 6);

      if (state === 'roam') {
        // 轉彎
        const turnSpeed = 2.6;
        if (input.left) hero.rotation.y += turnSpeed * dt;
        if (input.right) hero.rotation.y -= turnSpeed * dt;

        // 前進 / 後退
        const moveSpeed = 6.0;
        let moveDir = 0;
        if (input.forward) moveDir += 1;
        if (input.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const nx = hero.position.x + Math.sin(hero.rotation.y) * moveSpeed * moveDir * dt;
          const nz = hero.position.z + Math.cos(hero.rotation.y) * moveSpeed * moveDir * dt;
          if (canMoveTo(nx, nz)) {
            hero.position.x = nx;
            hero.position.z = nz;
          }
          // 走路時手腳擺動
          walkPhase += dt * 11;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else {
          // 站立時手腳歸位
          leftArm.rotation.x *= 0.8;
          rightArm.rotation.x *= 0.8;
          leftLeg.rotation.x *= 0.8;
          rightLeg.rotation.x *= 0.8;
        }

        hero.position.y = 0;

        // 靠近門口顯示「按 E 開門」
        promptEl.classList.toggle('show', isNearDoor());
      } else if (state === 'entering') {
        animTimer += dt;
        // 前 0.45 秒先開門，接著主角自動走進門內並淡出成黑畫面
        if (animTimer > 0.45 && animTimer < 1.35) {
          const targetX = ARCADE_X;
          const targetZ = ARCADE_Z + ARCADE_D / 2 - 0.5;
          hero.position.x += (targetX - hero.position.x) * Math.min(1, dt * 6);
          hero.position.z += (targetZ - hero.position.z) * Math.min(1, dt * 6);
          hero.rotation.y = Math.PI;
          walkPhase += dt * 12;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        }
        if (animTimer > 0.85) {
          fadeOverlay.classList.add('active');
        }
        if (animTimer > 1.55) {
          launchGame();
        }
      } else if (state === 'exiting') {
        animTimer += dt;
        // 主角從門裡往外跑出來
        if (animTimer < 0.75) {
          hero.position.z += 4.2 * dt;
          walkPhase += dt * 16;
          const swing = Math.sin(walkPhase) * 0.8;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else if (animTimer < 1.45) {
          // 跳起來並舉起雙手慶祝
          const p = (animTimer - 0.75) / 0.7;
          hero.position.y = Math.sin(p * Math.PI) * 1.4;
          leftArm.rotation.x = -Math.PI * 0.88;
          rightArm.rotation.x = -Math.PI * 0.88;
          leftLeg.rotation.x = 0.25;
          rightLeg.rotation.x = -0.25;
        } else {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
          doorTargetAngle = 0; // 關門
          state = 'roam';
        }
      }

      updateCamera();
      renderer.render(scene, camera);
    }

    // 視窗縮放時更新渲染器與相機比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
:::info
**math/index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>數學闖關測驗</title>
  <style>
    /* 基本版面設定：置中卡片與深色電玩風背景 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #1f2a48, #0d111c);
      color: #ffffff;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      padding: 20px;
    }

    /* 測驗主卡片 */
    .card {
      width: 100%;
      max-width: 520px;
      background: rgba(255, 255, 255, 0.08);
      border: 2px solid rgba(255, 255, 255, 0.18);
      border-radius: 20px;
      padding: 28px 24px;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
      text-align: center;
    }

    /* 頂部狀態列：題號與得分 */
    .status-bar {
      display: flex;
      justify-content: space-between;
      font-size: 16px;
      color: #a8c0ff;
      margin-bottom: 18px;
    }

    /* 數學題目顯示區 */
    .question {
      font-size: 40px;
      font-weight: bold;
      letter-spacing: 2px;
      margin: 16px 0 24px;
      color: #ffd166;
    }

    /* 選項按鈕網格（2x2） */
    .options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .opt-btn {
      padding: 16px;
      font-size: 22px;
      font-weight: bold;
      color: #ffffff;
      background: rgba(59, 130, 246, 0.25);
      border: 2px solid rgba(96, 165, 250, 0.6);
      border-radius: 14px;
      cursor: pointer;
      transition: transform 0.1s ease, background 0.2s ease;
    }

    .opt-btn:hover {
      background: rgba(59, 130, 246, 0.45);
      transform: translateY(-2px);
    }

    .opt-btn:active {
      transform: scale(0.98);
    }

    /* 作答回饋訊息 */
    .feedback {
      min-height: 28px;
      margin-top: 18px;
      font-size: 18px;
      font-weight: bold;
    }

    .feedback.ok {
      color: #4ade80;
    }

    .feedback.no {
      color: #f87171;
    }

    /* 結束畫面按鈕 */
    .restart-btn {
      margin-top: 20px;
      padding: 12px 24px;
      font-size: 18px;
      font-weight: bold;
      color: #0d111c;
      background: #4ade80;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="card" id="quiz-card">
    <!-- 動態由 JavaScript 渲染題目與結果 -->
  </div>

  <script>
    // ==================== 1. 數學題庫設定 ====================
    // 每題包含題目文字、四個選項與正確答案
    const QUESTIONS = [
      { q: '12 + 8 = ?', options: [18, 20, 22, 24], ans: 20 },
      { q: '15 × 3 = ?', options: [35, 40, 45, 50], ans: 45 },
      { q: '36 ÷ 4 = ?', options: [6, 8, 9, 12], ans: 9 },
      { q: '25 - 9 = ?', options: [14, 15, 16, 17], ans: 16 },
      { q: '7 × 8 + 4 = ?', options: [56, 58, 60, 62], ans: 60 },
    ];

    let currentIndex = 0; // 目前第幾題（從 0 開始）
    let score = 0;        // 目前答對幾題
    let locked = false;   // 作答後短暫鎖定，避免連點

    const cardEl = document.getElementById('quiz-card');

    // ==================== 2. 渲染目前題目 ====================
    function renderQuestion() {
      locked = false;
      const item = QUESTIONS[currentIndex];

      cardEl.innerHTML = `
        <div class="status-bar">
          <span>第 ${currentIndex + 1} / ${QUESTIONS.length} 題</span>
          <span>得分：${score}</span>
        </div>
        <div class="question">${item.q}</div>
        <div class="options">
          ${item.options
            .map(
              (opt, idx) =>
                `<button class="opt-btn" data-val="${opt}">${idx + 1}. ${opt}</button>`
            )
            .join('')}
        </div>
        <div class="feedback" id="feedback">點選選項或按鍵盤 1～4 作答</div>
      `;

      // 綁定每個選項按鈕的點擊事件
      cardEl.querySelectorAll('.opt-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          chooseAnswer(Number(btn.dataset.val));
        });
      });
    }

    // ==================== 3. 判斷答案與切換下一題 ====================
    function chooseAnswer(val) {
      if (locked) return;
      locked = true;

      const item = QUESTIONS[currentIndex];
      const fbEl = document.getElementById('feedback');

      if (val === item.ans) {
        score++;
        fbEl.textContent = '答對了！太棒了 🎉';
        fbEl.className = 'feedback ok';
      } else {
        fbEl.textContent = `答錯囉！正確答案是 ${item.ans}`;
        fbEl.className = 'feedback no';
      }

      // 0.9 秒後進入下一題或結算畫面
      setTimeout(() => {
        currentIndex++;
        if (currentIndex < QUESTIONS.length) {
          renderQuestion();
        } else {
          renderResult();
        }
      }, 900);
    }

    // ==================== 4. 顯示結算畫面 ====================
    function renderResult() {
      cardEl.innerHTML = `
        <div class="status-bar">
          <span>測驗完成</span>
          <span>共 ${QUESTIONS.length} 題</span>
        </div>
        <div class="question">得分 ${score} / ${QUESTIONS.length}</div>
        <div class="feedback ok">
          ${score === QUESTIONS.length ? '全對通關！你是數學小高手！' : '完成挑戰！想再刷一次分數嗎？'}
        </div>
        <button class="restart-btn" id="restart-btn">再玩一次</button>
      `;

      document.getElementById('restart-btn').addEventListener('click', () => {
        currentIndex = 0;
        score = 0;
        renderQuestion();
      });
    }

    // ==================== 5. 支援鍵盤 1～4 快速作答 ====================
    window.addEventListener('keydown', (e) => {
      if (currentIndex >= QUESTIONS.length || locked) return;
      const num = Number(e.key);
      if (num >= 1 && num <= 4) {
        const btns = cardEl.querySelectorAll('.opt-btn');
        if (btns[num - 1]) {
          chooseAnswer(Number(btns[num - 1].dataset.val));
        }
      }
    });

    // 啟動第一題
    renderQuestion();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 14:49:47

:::success
```tex!
可以幫我加入一些路人以及寵物 然後可以切換手機板與電腦版的按鈕

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以用 "three" 載入本機的 lib/three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定：移除預設邊距與捲軸 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布填滿整個視窗 */
    #scene-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* 右上角「電腦版 / 手機版」模式切換按鈕 */
    #mode-toggle {
      position: fixed;
      top: 16px;
      right: 16px;
      padding: 10px 16px;
      background: rgba(20, 24, 36, 0.82);
      color: #ffffff;
      font-size: 15px;
      font-weight: bold;
      border: 2px solid rgba(255, 255, 255, 0.65);
      border-radius: 999px;
      cursor: pointer;
      z-index: 25;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
      transition: transform 0.12s ease, background 0.2s ease;
    }

    #mode-toggle:hover {
      background: rgba(40, 48, 72, 0.95);
    }

    #mode-toggle:active {
      transform: scale(0.96);
    }

    /* 畫面下方中央的操作提示文字（電腦版預設） */
    #prompt {
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      padding: 12px 24px;
      background: rgba(0, 0, 0, 0.72);
      color: #ffffff;
      font-size: 20px;
      font-weight: bold;
      border-radius: 999px;
      border: 2px solid #ff4d4d;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s ease;
      z-index: 10;
      white-space: nowrap;
    }

    #prompt.show {
      opacity: 1;
    }

    /* 闖關完成的橫幅（畫面上方中央） */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      padding: 14px 28px;
      background: linear-gradient(135deg, #ff3b3b, #ff9900);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.35s ease, transform 0.35s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #banner.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 進門與出門時的黑色淡入淡出遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.55s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* p5.js 遊戲的全螢幕 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      display: none;
      z-index: 30;
      background: #000000;
    }

    #game-frame.show {
      display: block;
    }

    /* 手機觸控控制區（預設隱藏，啟用手機模式或窄螢幕時顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 12;
    }

    /* 左下角十字方向鍵容器 */
    .dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 52px);
      grid-template-rows: repeat(3, 52px);
      pointer-events: auto;
    }

    .dpad button,
    #btn-action {
      border: 2px solid rgba(255, 255, 255, 0.7);
      background: rgba(0, 0, 0, 0.45);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      touch-action: none;
    }

    .dpad button:active,
    #btn-action:active {
      background: rgba(255, 77, 77, 0.8);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }

    /* 右下角圓形「E」按鈕 */
    #btn-action {
      position: fixed;
      right: 28px;
      bottom: 52px;
      width: 72px;
      height: 72px;
      border-radius: 50%;
      font-size: 28px;
      background: rgba(220, 40, 40, 0.72);
      pointer-events: auto;
    }

    /* 手機模式 class（可由按鈕切換） */
    body.force-mobile #mobile-controls {
      display: block;
    }
    body.force-mobile #prompt {
      bottom: auto;
      top: 64px;
      font-size: 18px;
      padding: 10px 20px;
    }
    body.force-mobile #banner {
      top: 116px;
      font-size: 18px;
      padding: 10px 20px;
    }

    /* 強制電腦版 class（即使在窄螢幕也能切回電腦版） */
    body.force-desktop #mobile-controls {
      display: none !important;
    }
    body.force-desktop #prompt {
      top: auto !important;
      bottom: 32px !important;
      font-size: 20px !important;
      padding: 12px 24px !important;
    }
    body.force-desktop #banner {
      top: 24px !important;
      font-size: 22px !important;
      padding: 14px 28px !important;
    }

    /* 自動偵測手機寬度或粗指標（若未強制指定模式） */
    @media (max-width: 900px), (pointer: coarse) {
      body:not(.force-desktop) #mobile-controls {
        display: block;
      }
      body:not(.force-desktop) #prompt {
        bottom: auto;
        top: 64px;
        font-size: 18px;
        padding: 10px 20px;
      }
      body:not(.force-desktop) #banner {
        top: 116px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 小鎮畫面 -->
  <canvas id="scene-canvas"></canvas>

  <!-- 電腦版 / 手機版 切換按鈕 -->
  <button id="mode-toggle" type="button">目前：電腦版（點我切手機版）</button>

  <!-- 互動提示文字 -->
  <div id="prompt">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="banner"></div>

  <!-- 轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="往前">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-right" aria-label="右轉">→</button>
      <button id="btn-down" aria-label="往後">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 內嵌 p5.js 遊戲的 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 基本場景、相機與渲染器設定 ====================
    const canvas = document.getElementById('scene-canvas');
    const promptEl = document.getElementById('prompt');
    const bannerEl = document.getElementById('banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');
    const modeToggleBtn = document.getElementById('mode-toggle');

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天藍色背景
    scene.fog = new THREE.Fog(0x87ceeb, 28, 70);  // 淡淡的遠景霧氣

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;

    // 燈光：環境光 + 太陽光（方向光）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xffffff, 0.9);
    sunLight.position.set(16, 28, 18);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 70;
    const d = 24;
    sunLight.shadow.camera.left = -d;
    sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d;
    sunLight.shadow.camera.bottom = -d;
    scene.add(sunLight);

    // 儲存所有房子的碰撞箱（AABB），用來防止主角與路人穿牆
    const colliders = [];

    // ==================== 2. 40×40 草地與十字道路 ====================
    const TOWN_SIZE = 40;
    const TOWN_HALF = TOWN_SIZE / 2;

    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5ca95c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x4b4f54 });
    const roadX = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 6), roadMat);
    roadX.rotation.x = -Math.PI / 2;
    roadX.position.y = 0.01;
    roadX.receiveShadow = true;
    scene.add(roadX);

    const roadZ = new THREE.Mesh(new THREE.PlaneGeometry(6, TOWN_SIZE), roadMat);
    roadZ.rotation.x = -Math.PI / 2;
    roadZ.position.y = 0.01;
    roadZ.receiveShadow = true;
    scene.add(roadZ);

    // 道路中央白色虛線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 4) continue; // 十字路口中心不畫虛線
      const dashX = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.2), lineMat);
      dashX.rotation.x = -Math.PI / 2;
      dashX.position.set(i, 0.02, 0);
      scene.add(dashX);

      const dashZ = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 2), lineMat);
      dashZ.rotation.x = -Math.PI / 2;
      dashZ.position.set(0, 0.02, i);
      scene.add(dashZ);
    }

    // ==================== 3. 製作房子、電玩店與招牌 ====================
    // 製作一般房子（方塊身體 + 四角錐屋頂 + 小門 + 窗戶）
    function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotY = 0 }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      // 牆壁方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（ConeGeometry 設定 4 個邊）
      const roofHeight = 2.6;
      const roofRadius = Math.max(width, depth) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofHeight, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 裝飾用門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.1),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.set(0, 1.0, depth / 2 + 0.03);
      group.add(door);

      // 裝飾用窗戶
      const winMat = new THREE.MeshBasicMaterial({ color: 0xdff6ff });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.1), winMat);
      winL.position.set(-width * 0.28, height * 0.58, depth / 2 + 0.03);
      group.add(winL);

      const winR = winL.clone();
      winR.position.x = width * 0.28;
      group.add(winR);

      scene.add(group);

      // 加入碰撞範圍（稍微加大一點避免主角貼進牆壁）
      colliders.push({
        minX: x - width / 2 - 0.45,
        maxX: x + width / 2 + 0.45,
        minZ: z - depth / 2 - 0.45,
        maxZ: z + depth / 2 + 0.45,
      });
    }

    // 在小鎮放置 3 棟不同顏色的一般房子
    createHouse({ x: 10, z: -10, width: 5, height: 3.6, depth: 5, wallColor: 0xf4e3b2, roofColor: 0xc05640 });
    createHouse({ x: -10, z: 10, width: 5.4, height: 3.8, depth: 4.8, wallColor: 0xb7d5e5, roofColor: 0x456280 });
    createHouse({ x: 11, z: 10, width: 4.8, height: 3.4, depth: 5.2, wallColor: 0xd9c2f0, roofColor: 0x6b4b8a });

    // 製作「GAME 電玩店」霓虹紅字看板的 CanvasTexture
    function createArcadeSignTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 160;
      const ctx = c.getContext('2d');

      // 深色底板
      ctx.fillStyle = '#181020';
      ctx.fillRect(0, 0, c.width, c.height);

      // 霓虹外框
      ctx.strokeStyle = '#ff2a2a';
      ctx.lineWidth = 10;
      ctx.shadowColor = '#ff0000';
      ctx.shadowBlur = 18;
      ctx.strokeRect(12, 12, c.width - 24, c.height - 24);

      // 霓虹紅字「GAME 電玩店」
      ctx.fillStyle = '#ff4d4d';
      ctx.font = 'bold 62px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('GAME 電玩店', c.width / 2, c.height / 2 + 4);

      const texture = new THREE.CanvasTexture(c);
      texture.needsUpdate = true;
      return texture;
    }

    // 電玩店位置與尺寸（紅磚色大房子，位於左上區塊，朝南面對道路）
    const ARCADE_X = -9;
    const ARCADE_Z = -9;
    const ARCADE_W = 8;
    const ARCADE_H = 5.2;
    const ARCADE_D = 6.5;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 紅磚色主體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x9e3b2e })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 門框後方黑色室內入口（開門後可以看到黑黑的店內）
    const doorWidth = 2.0;
    const doorHeight = 3.0;
    const interior = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x0b0b12 })
    );
    interior.position.set(0, doorHeight / 2, ARCADE_D / 2 + 0.02);
    arcadeGroup.add(interior);

    // 可以旋轉打開的門：用 Group 當作「門軸」（放在門的左側邊緣）
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, ARCADE_D / 2 + 0.05);

    const doorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0x3b2314 })
    );
    doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
    doorPanel.castShadow = true;
    doorPivot.add(doorPanel);

    // 門把（金色小球）
    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.6, roughness: 0.3 })
    );
    knob.position.set(doorWidth - 0.28, 1.35, 0.11);
    doorPivot.add(knob);

    arcadeGroup.add(doorPivot);

    // 屋頂看板（使用 CanvasTexture）
    const signMat = new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() });
    const signSideMat = new THREE.MeshLambertMaterial({ color: 0x222222 });
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.4, 2.0, 0.35),
      [signSideMat, signSideMat, signSideMat, signSideMat, signMat, signSideMat]
    );
    signBoard.position.set(0, ARCADE_H + 1.2, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(signBoard);

    // 看板兩側的支撐柱
    const poleGeo = new THREE.CylinderGeometry(0.1, 0.1, 1.4, 8);
    const poleL = new THREE.Mesh(poleGeo, signSideMat);
    poleL.position.set(-2.3, ARCADE_H + 0.3, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(poleL);
    const poleR = poleL.clone();
    poleR.position.x = 2.3;
    arcadeGroup.add(poleR);

    // 電玩店兩側發光的櫥窗
    const neonWinMat = new THREE.MeshBasicMaterial({ color: 0x33e6ff });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.6, 1.5, 0.08), neonWinMat);
    aWinL.position.set(-2.5, 2.1, ARCADE_D / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.5;
    arcadeGroup.add(aWinR);

    scene.add(arcadeGroup);

    // 加入電玩店碰撞範圍
    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2 - 0.45,
      maxX: ARCADE_X + ARCADE_W / 2 + 0.45,
      minZ: ARCADE_Z - ARCADE_D / 2 - 0.45,
      maxZ: ARCADE_Z + ARCADE_D / 2 + 0.45,
    });

    // 電玩店門口偵測點（用來判斷是否顯示「按 E 開門」）
    const DOOR_TRIGGER_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // ==================== 4. 製作 8 棵樹 ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      // 圓柱樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.36, 2.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x7c4a26 })
      );
      trunk.position.y = 1.0;
      trunk.castShadow = true;
      tree.add(trunk);

      // 圓錐樹葉
      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 3.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x2d7d3a })
      );
      leaves.position.y = 3.2;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      // 樹幹碰撞範圍
      colliders.push({
        minX: x - 0.6,
        maxX: x + 0.6,
        minZ: z - 0.6,
        maxZ: z + 0.6,
      });
    }

    const treePositions = [
      [-16, -6], [-16, -15], [5, -16], [16, -6],
      [-16, 6],  [-5, 16],   [5, 16],  [16, 15],
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // ==================== 5. 製作主角（方塊身體、球形頭、圓柱手腳、黑帽子） ====================
    function createCharacterModel({ shirtColor, pantsColor, hatColor, skinColor = 0xffd1a9 }) {
      const charGroup = new THREE.Group();

      // 身體（方塊）
      const bodyMesh = new THREE.Mesh(
        new THREE.BoxGeometry(0.7, 0.9, 0.42),
        new THREE.MeshLambertMaterial({ color: shirtColor })
      );
      bodyMesh.position.y = 1.05;
      bodyMesh.castShadow = true;
      charGroup.add(bodyMesh);

      // 頭部（球形）
      const headMesh = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 16, 16),
        new THREE.MeshLambertMaterial({ color: skinColor })
      );
      headMesh.position.y = 1.82;
      headMesh.castShadow = true;
      charGroup.add(headMesh);

      // 眼睛（幫助分辨正面方向）
      const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
      const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
      eyeL.position.set(-0.11, 1.85, 0.28);
      charGroup.add(eyeL);
      const eyeR = eyeL.clone();
      eyeR.position.x = 0.11;
      charGroup.add(eyeR);

      // 帽子（帽沿 + 帽身）
      if (hatColor !== null) {
        const hatMat = new THREE.MeshLambertMaterial({ color: hatColor });
        const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.45, 0.06, 16), hatMat);
        hatBrim.position.y = 2.04;
        hatBrim.castShadow = true;
        charGroup.add(hatBrim);
        const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.3, 0.28, 16), hatMat);
        hatTop.position.y = 2.2;
        hatTop.castShadow = true;
        charGroup.add(hatTop);
      }

      // 手臂與腿部關節 Pivot
      const armMat = new THREE.MeshLambertMaterial({ color: skinColor });
      const legMat = new THREE.MeshLambertMaterial({ color: pantsColor });

      function makeLimb(radius, length, mat, px, py) {
        const pivot = new THREE.Group();
        pivot.position.set(px, py, 0);
        const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, length, 10), mat);
        mesh.position.y = -length / 2;
        mesh.castShadow = true;
        pivot.add(mesh);
        charGroup.add(pivot);
        return pivot;
      }

      const leftArm = makeLimb(0.1, 0.65, armMat, -0.47, 1.42);
      const rightArm = makeLimb(0.1, 0.65, armMat, 0.47, 1.42);
      const leftLeg = makeLimb(0.12, 0.62, legMat, -0.18, 0.62);
      const rightLeg = makeLimb(0.12, 0.62, legMat, 0.18, 0.62);

      return { group: charGroup, leftArm, rightArm, leftLeg, rightLeg };
    }

    const heroRig = createCharacterModel({
      shirtColor: 0x2f6df6,
      pantsColor: 0x333b48,
      hatColor: 0x181818,
    });
    const hero = heroRig.group;
    const { leftArm, rightArm, leftLeg, rightLeg } = heroRig;
    hero.position.set(0, 0, 5); // 初始位置在十字路口南邊，面向電玩店方向
    hero.rotation.y = Math.PI;  // 預設朝北（-Z 方向）
    scene.add(hero);

    // ==================== 6. 製作路人（NPC）與小寵物 ====================
    const npcs = [];
    const npcConfigs = [
      { x: -1.5, z: -3, shirtColor: 0xff7b54, pantsColor: 0x2d3a4b, hatColor: 0xffd166, speed: 2.0 },
      { x: 2.2,  z: 2,  shirtColor: 0x43aa8b, pantsColor: 0x3d405b, hatColor: null,     speed: 1.8 },
      { x: -12, z: -1, shirtColor: 0xf9844a, pantsColor: 0x4a4e69, hatColor: 0xe63946, speed: 1.7 },
      { x: 7,   z: 1.5, shirtColor: 0x9b5de5, pantsColor: 0x2b2d42, hatColor: 0xf15bb5, speed: 2.1 },
    ];

    npcConfigs.forEach((cfg, idx) => {
      const rig = createCharacterModel({
        shirtColor: cfg.shirtColor,
        pantsColor: cfg.pantsColor,
        hatColor: cfg.hatColor,
      });
      rig.group.position.set(cfg.x, 0, cfg.z);
      rig.group.rotation.y = idx * 1.2;
      scene.add(rig.group);

      npcs.push({
        rig,
        speed: cfg.speed,
        turnTimer: 1.5 + idx * 0.7,
        walkPhase: idx * 2.1,
      });
    });

    // 製作小寵物（小狗/小貓造型：身體、頭、耳朵、四條腿、會搖的尾巴）
    function createPet({ x, z, furColor, earColor, scale = 1 }) {
      const petGroup = new THREE.Group();
      petGroup.position.set(x, 0, z);
      petGroup.scale.setScalar(scale);

      const furMat = new THREE.MeshLambertMaterial({ color: furColor });
      const earMat = new THREE.MeshLambertMaterial({ color: earColor });

      // 身體
      const body = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.34, 0.62), furMat);
      body.position.y = 0.34;
      body.castShadow = true;
      petGroup.add(body);

      // 頭部
      const head = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.34, 0.34), furMat);
      head.position.set(0, 0.56, 0.34);
      head.castShadow = true;
      petGroup.add(head);

      // 左右耳朵
      const earGeo = new THREE.ConeGeometry(0.09, 0.2, 4);
      const earL = new THREE.Mesh(earGeo, earMat);
      earL.position.set(-0.12, 0.78, 0.34);
      petGroup.add(earL);
      const earR = earL.clone();
      earR.position.x = 0.12;
      petGroup.add(earR);

      // 鼻子
      const nose = new THREE.Mesh(
        new THREE.BoxGeometry(0.08, 0.06, 0.06),
        new THREE.MeshBasicMaterial({ color: 0x222222 })
      );
      nose.position.set(0, 0.54, 0.52);
      petGroup.add(nose);

      // 四條小腿
      const legGeo = new THREE.BoxGeometry(0.09, 0.2, 0.09);
      const legs = [];
      const legCoords = [
        [-0.14, 0.1, 0.2],
        [0.14,  0.1, 0.2],
        [-0.14, 0.1, -0.2],
        [0.14,  0.1, -0.2],
      ];
      legCoords.forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(legGeo, furMat);
        leg.position.set(lx, ly, lz);
        leg.castShadow = true;
        petGroup.add(leg);
        legs.push(leg);
      });

      // 尾巴關節（用來左右搖尾巴）
      const tailPivot = new THREE.Group();
      tailPivot.position.set(0, 0.44, -0.32);
      const tailMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.32, 8), earMat);
      tailMesh.rotation.x = -Math.PI / 4;
      tailMesh.position.set(0, 0.1, -0.1);
      tailPivot.add(tailMesh);
      petGroup.add(tailPivot);

      scene.add(petGroup);
      return { group: petGroup, legs, tailPivot };
    }

    // 寵物 1：跟隨主角的小黃狗；寵物 2：在小鎮散步的小橘貓
    const followDog = createPet({ x: 1.2, z: 5.5, furColor: 0xf4a261, earColor: 0x8d5524, scale: 1.0 });
    const strayCat  = createPet({ x: -5.5, z: -2.5, furColor: 0xffb703, earColor: 0xfb8500, scale: 0.85 });
    let catTurnTimer = 2.0;
    let petPhase = 0;

    // ==================== 7. 模式切換（電腦版 / 手機版）與輸入管理 ====================
    let viewMode = 'auto'; // 'auto' | 'desktop' | 'mobile'

    function isMobileLayoutActive() {
      if (viewMode === 'mobile') return true;
      if (viewMode === 'desktop') return false;
      return window.matchMedia('(max-width: 900px), (pointer: coarse)').matches;
    }

    function refreshModeButtonLabel() {
      const mobileNow = isMobileLayoutActive();
      modeToggleBtn.textContent = mobileNow
        ? '目前：手機版（點我切電腦版）'
        : '目前：電腦版（點我切手機版）';
    }

    modeToggleBtn.addEventListener('click', () => {
      const currentlyMobile = isMobileLayoutActive();
      document.body.classList.remove('force-mobile', 'force-desktop');
      if (currentlyMobile) {
        viewMode = 'desktop';
        document.body.classList.add('force-desktop');
      } else {
        viewMode = 'mobile';
        document.body.classList.add('force-mobile');
      }
      refreshModeButtonLabel();
    });

    window.addEventListener('resize', refreshModeButtonLabel);
    refreshModeButtonLabel();

    const input = { forward: false, backward: false, left: false, right: false };
    let state = 'roam'; // 狀態：'roam'(自由走動) | 'entering'(進門中) | 'playing'(玩遊戲中) | 'exiting'(過關跑出來)

    function handleKey(e, isDown) {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') input.forward = isDown;
      if (k === 'arrowdown' || k === 's') input.backward = isDown;
      if (k === 'arrowleft' || k === 'a') input.left = isDown;
      if (k === 'arrowright' || k === 'd') input.right = isDown;
      if (isDown && k === 'e') tryEnterArcade();
    }

    window.addEventListener('keydown', (e) => {
      if (state === 'playing') return;
      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(e.key)) {
        e.preventDefault();
      }
      handleKey(e, true);
    });
    window.addEventListener('keyup', (e) => handleKey(e, false));

    // 綁定手機觸控按鈕（使用 pointer 事件同時相容滑鼠與手指）
    function bindHoldButton(id, key) {
      const btn = document.getElementById(id);
      const down = (e) => { e.preventDefault(); input[key] = true; };
      const up = (e) => { e.preventDefault(); input[key] = false; };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointercancel', up);
      btn.addEventListener('pointerleave', up);
    }

    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      tryEnterArcade();
    });

    // ==================== 8. 碰撞偵測與邊界檢查 ====================
    function canMoveTo(nx, nz, margin = 0.8) {
      // 不能走出 40×40 小鎮邊界
      if (nx < -TOWN_HALF + margin || nx > TOWN_HALF - margin || nz < -TOWN_HALF + margin || nz > TOWN_HALF - margin) {
        return false;
      }
      // 不能穿過房子與樹幹
      for (const box of colliders) {
        if (nx > box.minX && nx < box.maxX && nz > box.minZ && nz < box.maxZ) {
          return false;
        }
      }
      return true;
    }

    // ==================== 9. 開門進店與遊戲 postMessage 互通 ====================
    let doorTargetAngle = 0; // 0 為關門，-Math.PI * 0.6 為往外轉開
    let animTimer = 0;
    let bannerTimeout = null;

    function isNearDoor() {
      const dist = Math.hypot(hero.position.x - DOOR_TRIGGER_POS.x, hero.position.z - DOOR_TRIGGER_POS.z);
      return dist <= 2.2;
    }

    function tryEnterArcade() {
      if (state !== 'roam' || !isNearDoor()) return;
      state = 'entering';
      animTimer = 0;
      promptEl.classList.remove('show');
      input.forward = input.backward = input.left = input.right = false;
      doorTargetAngle = -Math.PI * 0.62; // 門繞著門邊轉開
    }

    function launchGame() {
      state = 'playing';
      gameFrame.src = 'game/index.html';
      gameFrame.classList.add('show');
      gameFrame.onload = () => {
        // 載入完成後讓遊戲取得鍵盤焦點
        gameFrame.focus();
        try {
          gameFrame.contentWindow.focus();
        } catch (err) {
          // 忽略跨來源限制
        }
      };
    }

    function showBanner(score) {
      bannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      bannerEl.classList.add('show');
      if (bannerTimeout) clearTimeout(bannerTimeout);
      bannerTimeout = setTimeout(() => {
        bannerEl.classList.remove('show');
      }, 6000);
    }

    // 監聽 game/index.html 傳回的過關訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      // 關掉遊戲 iframe
      gameFrame.classList.remove('show');
      gameFrame.src = 'about:blank';
      window.focus();

      // 把主角放回門內，準備往外跑出來並跳起舉手
      hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.3);
      hero.rotation.y = 0; // 面向南方（門外）
      doorPivot.rotation.y = -Math.PI * 0.62;
      doorTargetAngle = -Math.PI * 0.62;

      state = 'exiting';
      animTimer = 0;
      fadeOverlay.classList.remove('active');
      showBanner(data.score ?? 0);
    });

    // ==================== 10. 路人與寵物更新函式 ====================
    function updateNpcsAndPets(dt) {
      petPhase += dt * 12;

      // 更新每位路人：在街區散步、碰到障礙或邊界就轉向
      for (const npc of npcs) {
        npc.turnTimer -= dt;
        if (npc.turnTimer <= 0) {
          npc.rig.group.rotation.y += (Math.random() - 0.5) * Math.PI * 1.3;
          npc.turnTimer = 1.6 + Math.random() * 2.2;
        }

        const nx = npc.rig.group.position.x + Math.sin(npc.rig.group.rotation.y) * npc.speed * dt;
        const nz = npc.rig.group.position.z + Math.cos(npc.rig.group.rotation.y) * npc.speed * dt;

        if (canMoveTo(nx, nz, 1.0)) {
          npc.rig.group.position.x = nx;
          npc.rig.group.position.z = nz;
          npc.walkPhase += dt * 9;
          const s = Math.sin(npc.walkPhase) * 0.55;
          npc.rig.leftArm.rotation.x = s;
          npc.rig.rightArm.rotation.x = -s;
          npc.rig.leftLeg.rotation.x = -s;
          npc.rig.rightLeg.rotation.x = s;
        } else {
          npc.rig.group.rotation.y += Math.PI * 0.65;
        }
      }

      // 小黃狗：跟隨在主角身後附近，並搖尾巴與動腿
      const desiredDogX = hero.position.x - Math.sin(hero.rotation.y) * 1.6 + 0.7;
      const desiredDogZ = hero.position.z - Math.cos(hero.rotation.y) * 1.6 + 0.5;
      const dx = desiredDogX - followDog.group.position.x;
      const dz = desiredDogZ - followDog.group.position.z;
      const distToGoal = Math.hypot(dx, dz);

      followDog.tailPivot.rotation.z = Math.sin(petPhase * 1.8) * 0.55;

      if (distToGoal > 0.35) {
        followDog.group.rotation.y = Math.atan2(dx, dz);
        const step = Math.min(distToGoal, 5.2 * dt);
        const nextDogX = followDog.group.position.x + (dx / distToGoal) * step;
        const nextDogZ = followDog.group.position.z + (dz / distToGoal) * step;
        if (canMoveTo(nextDogX, nextDogZ, 0.5)) {
          followDog.group.position.x = nextDogX;
          followDog.group.position.z = nextDogZ;
        }
        followDog.group.position.y = Math.abs(Math.sin(petPhase)) * 0.08;
        const legSwing = Math.sin(petPhase) * 0.5;
        followDog.legs[0].rotation.x = legSwing;
        followDog.legs[1].rotation.x = -legSwing;
        followDog.legs[2].rotation.x = -legSwing;
        followDog.legs[3].rotation.x = legSwing;
      } else {
        followDog.group.position.y = 0;
        followDog.legs.forEach((l) => { l.rotation.x *= 0.8; });
      }

      // 小橘貓：在附近悠閒走動與搖尾巴
      catTurnTimer -= dt;
      if (catTurnTimer <= 0) {
        strayCat.group.rotation.y += (Math.random() - 0.5) * Math.PI;
        catTurnTimer = 1.4 + Math.random() * 2.0;
      }
      const catNx = strayCat.group.position.x + Math.sin(strayCat.group.rotation.y) * 1.4 * dt;
      const catNz = strayCat.group.position.z + Math.cos(strayCat.group.rotation.y) * 1.4 * dt;
      if (canMoveTo(catNx, catNz, 0.6)) {
        strayCat.group.position.x = catNx;
        strayCat.group.position.z = catNz;
        const cSwing = Math.sin(petPhase * 0.85) * 0.45;
        strayCat.legs[0].rotation.x = cSwing;
        strayCat.legs[1].rotation.x = -cSwing;
        strayCat.legs[2].rotation.x = -cSwing;
        strayCat.legs[3].rotation.x = cSwing;
      } else {
        strayCat.group.rotation.y += Math.PI * 0.7;
      }
      strayCat.tailPivot.rotation.z = Math.cos(petPhase * 1.3) * 0.4;
    }

    // ==================== 11. 主動畫迴圈 ====================
    const clock = new THREE.Clock();
    let walkPhase = 0;

    function updateCamera() {
      // 相機在主角後上方平滑跟隨
      const backDist = 7.5;
      const height = 4.6;
      const targetPos = new THREE.Vector3(
        hero.position.x - Math.sin(hero.rotation.y) * backDist,
        hero.position.y + height,
        hero.position.z - Math.cos(hero.rotation.y) * backDist
      );
      camera.position.lerp(targetPos, 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      // 門平滑開關
      doorPivot.rotation.y += (doorTargetAngle - doorPivot.rotation.y) * Math.min(1, dt * 6);

      // 更新路人與寵物動畫
      updateNpcsAndPets(dt);

      if (state === 'roam') {
        // 轉彎
        const turnSpeed = 2.6;
        if (input.left) hero.rotation.y += turnSpeed * dt;
        if (input.right) hero.rotation.y -= turnSpeed * dt;

        // 前進 / 後退
        const moveSpeed = 6.0;
        let moveDir = 0;
        if (input.forward) moveDir += 1;
        if (input.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const nx = hero.position.x + Math.sin(hero.rotation.y) * moveSpeed * moveDir * dt;
          const nz = hero.position.z + Math.cos(hero.rotation.y) * moveSpeed * moveDir * dt;
          if (canMoveTo(nx, nz)) {
            hero.position.x = nx;
            hero.position.z = nz;
          }
          // 走路時手腳擺動
          walkPhase += dt * 11;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else {
          // 站立時手腳歸位
          leftArm.rotation.x *= 0.8;
          rightArm.rotation.x *= 0.8;
          leftLeg.rotation.x *= 0.8;
          rightLeg.rotation.x *= 0.8;
        }

        hero.position.y = 0;

        // 靠近門口顯示「按 E 開門」
        promptEl.classList.toggle('show', isNearDoor());
      } else if (state === 'entering') {
        animTimer += dt;
        // 前 0.45 秒先開門，接著主角自動走進門內並淡出成黑畫面
        if (animTimer > 0.45 && animTimer < 1.35) {
          const targetX = ARCADE_X;
          const targetZ = ARCADE_Z + ARCADE_D / 2 - 0.5;
          hero.position.x += (targetX - hero.position.x) * Math.min(1, dt * 6);
          hero.position.z += (targetZ - hero.position.z) * Math.min(1, dt * 6);
          hero.rotation.y = Math.PI;
          walkPhase += dt * 12;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        }
        if (animTimer > 0.85) {
          fadeOverlay.classList.add('active');
        }
        if (animTimer > 1.55) {
          launchGame();
        }
      } else if (state === 'exiting') {
        animTimer += dt;
        // 主角從門裡往外跑出來
        if (animTimer < 0.75) {
          hero.position.z += 4.2 * dt;
          walkPhase += dt * 16;
          const swing = Math.sin(walkPhase) * 0.8;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else if (animTimer < 1.45) {
          // 跳起來並舉起雙手慶祝
          const p = (animTimer - 0.75) / 0.7;
          hero.position.y = Math.sin(p * Math.PI) * 1.4;
          leftArm.rotation.x = -Math.PI * 0.88;
          rightArm.rotation.x = -Math.PI * 0.88;
          leftLeg.rotation.x = 0.25;
          rightLeg.rotation.x = -0.25;
        } else {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
          doorTargetAngle = 0; // 關門
          state = 'roam';
        }
      }

      updateCamera();
      renderer.render(scene, camera);
    }

    // 視窗縮放時更新渲染器與相機比例
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---

## 詢問AI_3

> 需求卡｜結果：成功｜2026/12/17 14:57:18

:::success
```tex!
再馬路上加入斑馬線 紅綠燈 奢子 騎腳踏車的人

【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店</title>

  <!-- 設定 importmap，讓程式可以用 "three" 載入本機的 lib/three.module.js，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕版面設定：移除預設邊距與捲軸 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布填滿整個視窗 */
    #scene-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* 右上角「電腦版 / 手機版」模式切換按鈕 */
    #mode-toggle {
      position: fixed;
      top: 16px;
      right: 16px;
      padding: 10px 16px;
      background: rgba(20, 24, 36, 0.82);
      color: #ffffff;
      font-size: 15px;
      font-weight: bold;
      border: 2px solid rgba(255, 255, 255, 0.65);
      border-radius: 999px;
      cursor: pointer;
      z-index: 25;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
      transition: transform 0.12s ease, background 0.2s ease;
    }

    #mode-toggle:hover {
      background: rgba(40, 48, 72, 0.95);
    }

    #mode-toggle:active {
      transform: scale(0.96);
    }

    /* 畫面下方中央的操作提示文字（電腦版預設） */
    #prompt {
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      padding: 12px 24px;
      background: rgba(0, 0, 0, 0.72);
      color: #ffffff;
      font-size: 20px;
      font-weight: bold;
      border-radius: 999px;
      border: 2px solid #ff4d4d;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s ease;
      z-index: 10;
      white-space: nowrap;
    }

    #prompt.show {
      opacity: 1;
    }

    /* 闖關完成的橫幅（畫面上方中央） */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      padding: 14px 28px;
      background: linear-gradient(135deg, #ff3b3b, #ff9900);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.35s ease, transform 0.35s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #banner.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 進門與出門時的黑色淡入淡出遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.55s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* p5.js 遊戲的全螢幕 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      border: none;
      display: none;
      z-index: 30;
      background: #000000;
    }

    #game-frame.show {
      display: block;
    }

    /* 手機觸控控制區（預設隱藏，啟用手機模式或窄螢幕時顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 12;
    }

    /* 左下角十字方向鍵容器 */
    .dpad {
      position: fixed;
      left: 20px;
      bottom: 24px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 52px);
      grid-template-rows: repeat(3, 52px);
      pointer-events: auto;
    }

    .dpad button,
    #btn-action {
      border: 2px solid rgba(255, 255, 255, 0.7);
      background: rgba(0, 0, 0, 0.45);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      border-radius: 12px;
      touch-action: none;
    }

    .dpad button:active,
    #btn-action:active {
      background: rgba(255, 77, 77, 0.8);
    }

    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }

    /* 右下角圓形「E」按鈕 */
    #btn-action {
      position: fixed;
      right: 28px;
      bottom: 52px;
      width: 72px;
      height: 72px;
      border-radius: 50%;
      font-size: 28px;
      background: rgba(220, 40, 40, 0.72);
      pointer-events: auto;
    }

    /* 手機模式 class（可由按鈕切換） */
    body.force-mobile #mobile-controls {
      display: block;
    }
    body.force-mobile #prompt {
      bottom: auto;
      top: 64px;
      font-size: 18px;
      padding: 10px 20px;
    }
    body.force-mobile #banner {
      top: 116px;
      font-size: 18px;
      padding: 10px 20px;
    }

    /* 強制電腦版 class（即使在窄螢幕也能切回電腦版） */
    body.force-desktop #mobile-controls {
      display: none !important;
    }
    body.force-desktop #prompt {
      top: auto !important;
      bottom: 32px !important;
      font-size: 20px !important;
      padding: 12px 24px !important;
    }
    body.force-desktop #banner {
      top: 24px !important;
      font-size: 22px !important;
      padding: 14px 28px !important;
    }

    /* 自動偵測手機寬度或粗指標（若未強制指定模式） */
    @media (max-width: 900px), (pointer: coarse) {
      body:not(.force-desktop) #mobile-controls {
        display: block;
      }
      body:not(.force-desktop) #prompt {
        bottom: auto;
        top: 64px;
        font-size: 18px;
        padding: 10px 20px;
      }
      body:not(.force-desktop) #banner {
        top: 116px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 小鎮畫面 -->
  <canvas id="scene-canvas"></canvas>

  <!-- 電腦版 / 手機版 切換按鈕 -->
  <button id="mode-toggle" type="button">目前：電腦版（點我切手機版）</button>

  <!-- 互動提示文字 -->
  <div id="prompt">按 E 開門</div>

  <!-- 闖關完成橫幅 -->
  <div id="banner"></div>

  <!-- 轉場黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="往前">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-right" aria-label="右轉">→</button>
      <button id="btn-down" aria-label="往後">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 內嵌 p5.js 遊戲的 iframe -->
  <iframe id="game-frame" title="角色闖關測驗"></iframe>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 基本場景、相機與渲染器設定 ====================
    const canvas = document.getElementById('scene-canvas');
    const promptEl = document.getElementById('prompt');
    const bannerEl = document.getElementById('banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');
    const modeToggleBtn = document.getElementById('mode-toggle');

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天藍色背景
    scene.fog = new THREE.Fog(0x87ceeb, 28, 70);  // 淡淡的遠景霧氣

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;

    // 燈光：環境光 + 太陽光（方向光）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xffffff, 0.9);
    sunLight.position.set(16, 28, 18);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 70;
    const d = 24;
    sunLight.shadow.camera.left = -d;
    sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d;
    sunLight.shadow.camera.bottom = -d;
    scene.add(sunLight);

    // 儲存所有房子的碰撞箱（AABB），用來防止主角與路人穿牆
    const colliders = [];

    // ==================== 2. 40×40 草地、十字道路與斑馬線 ====================
    const TOWN_SIZE = 40;
    const TOWN_HALF = TOWN_SIZE / 2;

    const grassGeo = new THREE.PlaneGeometry(TOWN_SIZE, TOWN_SIZE);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x5ca95c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路（寬度 6，中心在 (0, 0)）
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x4b4f54 });
    const roadX = new THREE.Mesh(new THREE.PlaneGeometry(TOWN_SIZE, 6), roadMat);
    roadX.rotation.x = -Math.PI / 2;
    roadX.position.y = 0.01;
    roadX.receiveShadow = true;
    scene.add(roadX);

    const roadZ = new THREE.Mesh(new THREE.PlaneGeometry(6, TOWN_SIZE), roadMat);
    roadZ.rotation.x = -Math.PI / 2;
    roadZ.position.y = 0.01;
    roadZ.receiveShadow = true;
    scene.add(roadZ);

    // 道路中央白色虛線（避開十字路口與斑馬線區域）
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 6.5) continue;
      const dashX = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.2), lineMat);
      dashX.rotation.x = -Math.PI / 2;
      dashX.position.set(i, 0.02, 0);
      scene.add(dashX);

      const dashZ = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 2), lineMat);
      dashZ.rotation.x = -Math.PI / 2;
      dashZ.position.set(0, 0.02, i);
      scene.add(dashZ);
    }

    // 十字路口四個方向的斑馬線
    const zebraMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
    function addCrosswalk(centerX, centerZ, horizontal) {
      // 畫 6 條白色斑馬線條紋
      for (let k = -2.25; k <= 2.25; k += 0.9) {
        const stripe = horizontal
          ? new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.42), zebraMat)
          : new THREE.Mesh(new THREE.PlaneGeometry(0.42, 1.4), zebraMat);
        stripe.rotation.x = -Math.PI / 2;
        if (horizontal) {
          stripe.position.set(centerX, 0.025, centerZ + k);
        } else {
          stripe.position.set(centerX + k, 0.025, centerZ);
        }
        scene.add(stripe);
      }
    }
    addCrosswalk(-4.2, 0, true);   // 西側斑馬線
    addCrosswalk(4.2, 0, true);    // 東側斑馬線
    addCrosswalk(0, -4.2, false);  // 北側斑馬線
    addCrosswalk(0, 4.2, false);   // 南側斑馬線

    // ==================== 3. 十字路口紅綠燈 ====================
    const trafficLights = [];
    function createTrafficLight(x, z, rotY) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      const poleMat = new THREE.MeshLambertMaterial({ color: 0x334155 });
      // 垂直燈桿
      const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.13, 4.2, 10), poleMat);
      pole.position.y = 2.1;
      pole.castShadow = true;
      group.add(pole);

      // 橫臂
      const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 1.6, 8), poleMat);
      arm.rotation.z = Math.PI / 2;
      arm.position.set(0.75, 4.0, 0);
      group.add(arm);

      // 燈箱
      const box = new THREE.Mesh(
        new THREE.BoxGeometry(0.42, 1.1, 0.36),
        new THREE.MeshLambertMaterial({ color: 0x1e293b })
      );
      box.position.set(1.45, 3.9, 0);
      box.castShadow = true;
      group.add(box);

      // 紅、黃、綠三顆燈號
      const redMat = new THREE.MeshBasicMaterial({ color: 0x450a0a });
      const yellowMat = new THREE.MeshBasicMaterial({ color: 0x422006 });
      const greenMat = new THREE.MeshBasicMaterial({ color: 0x052e16 });

      const lightGeo = new THREE.SphereGeometry(0.13, 12, 12);
      const redBulb = new THREE.Mesh(lightGeo, redMat);
      redBulb.position.set(1.45, 4.22, 0.19);
      group.add(redBulb);

      const yellowBulb = new THREE.Mesh(lightGeo, yellowMat);
      yellowBulb.position.set(1.45, 3.9, 0.19);
      group.add(yellowBulb);

      const greenBulb = new THREE.Mesh(lightGeo, greenMat);
      greenBulb.position.set(1.45, 3.58, 0.19);
      group.add(greenBulb);

      scene.add(group);
      trafficLights.push({ redMat, yellowMat, greenMat });
    }

    // 在十字路口四角放置 4 座紅綠燈
    createTrafficLight(-3.6, -3.6, 0);
    createTrafficLight(3.6, -3.6, -Math.PI / 2);
    createTrafficLight(3.6, 3.6, Math.PI);
    createTrafficLight(-3.6, 3.6, Math.PI / 2);

    // ==================== 4. 製作房子、電玩店與招牌 ====================
    function createHouse({ x, z, width, height, depth, wallColor, roofColor, rotY = 0 }) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);
      group.rotation.y = rotY;

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roofHeight = 2.6;
      const roofRadius = Math.max(width, depth) * 0.78;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofHeight, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.1),
        new THREE.MeshLambertMaterial({ color: 0x5c3a21 })
      );
      door.position.set(0, 1.0, depth / 2 + 0.03);
      group.add(door);

      const winMat = new THREE.MeshBasicMaterial({ color: 0xdff6ff });
      const winL = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.1), winMat);
      winL.position.set(-width * 0.28, height * 0.58, depth / 2 + 0.03);
      group.add(winL);

      const winR = winL.clone();
      winR.position.x = width * 0.28;
      group.add(winR);

      scene.add(group);

      colliders.push({
        minX: x - width / 2 - 0.45,
        maxX: x + width / 2 + 0.45,
        minZ: z - depth / 2 - 0.45,
        maxZ: z + depth / 2 + 0.45,
      });
    }

    createHouse({ x: 10, z: -10, width: 5, height: 3.6, depth: 5, wallColor: 0xf4e3b2, roofColor: 0xc05640 });
    createHouse({ x: -10, z: 10, width: 5.4, height: 3.8, depth: 4.8, wallColor: 0xb7d5e5, roofColor: 0x456280 });
    createHouse({ x: 11, z: 10, width: 4.8, height: 3.4, depth: 5.2, wallColor: 0xd9c2f0, roofColor: 0x6b4b8a });

    function createArcadeSignTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 160;
      const ctx = c.getContext('2d');

      ctx.fillStyle = '#181020';
      ctx.fillRect(0, 0, c.width, c.height);

      ctx.strokeStyle = '#ff2a2a';
      ctx.lineWidth = 10;
      ctx.shadowColor = '#ff0000';
      ctx.shadowBlur = 18;
      ctx.strokeRect(12, 12, c.width - 24, c.height - 24);

      ctx.fillStyle = '#ff4d4d';
      ctx.font = 'bold 62px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('GAME 電玩店', c.width / 2, c.height / 2 + 4);

      const texture = new THREE.CanvasTexture(c);
      texture.needsUpdate = true;
      return texture;
    }

    const ARCADE_X = -9;
    const ARCADE_Z = -9;
    const ARCADE_W = 8;
    const ARCADE_H = 5.2;
    const ARCADE_D = 6.5;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshLambertMaterial({ color: 0x9e3b2e })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    const doorWidth = 2.0;
    const doorHeight = 3.0;
    const interior = new THREE.Mesh(
      new THREE.PlaneGeometry(doorWidth, doorHeight),
      new THREE.MeshBasicMaterial({ color: 0x0b0b12 })
    );
    interior.position.set(0, doorHeight / 2, ARCADE_D / 2 + 0.02);
    arcadeGroup.add(interior);

    const doorPivot = new THREE.Group();
    doorPivot.position.set(-doorWidth / 2, 0, ARCADE_D / 2 + 0.05);

    const doorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, doorHeight, 0.14),
      new THREE.MeshLambertMaterial({ color: 0x3b2314 })
    );
    doorPanel.position.set(doorWidth / 2, doorHeight / 2, 0);
    doorPanel.castShadow = true;
    doorPivot.add(doorPanel);

    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.11, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.6, roughness: 0.3 })
    );
    knob.position.set(doorWidth - 0.28, 1.35, 0.11);
    doorPivot.add(knob);

    arcadeGroup.add(doorPivot);

    const signMat = new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() });
    const signSideMat = new THREE.MeshLambertMaterial({ color: 0x222222 });
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(6.4, 2.0, 0.35),
      [signSideMat, signSideMat, signSideMat, signSideMat, signMat, signSideMat]
    );
    signBoard.position.set(0, ARCADE_H + 1.2, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(signBoard);

    const poleGeo = new THREE.CylinderGeometry(0.1, 0.1, 1.4, 8);
    const poleL = new THREE.Mesh(poleGeo, signSideMat);
    poleL.position.set(-2.3, ARCADE_H + 0.3, ARCADE_D / 2 - 0.4);
    arcadeGroup.add(poleL);
    const poleR = poleL.clone();
    poleR.position.x = 2.3;
    arcadeGroup.add(poleR);

    const neonWinMat = new THREE.MeshBasicMaterial({ color: 0x33e6ff });
    const aWinL = new THREE.Mesh(new THREE.BoxGeometry(1.6, 1.5, 0.08), neonWinMat);
    aWinL.position.set(-2.5, 2.1, ARCADE_D / 2 + 0.03);
    arcadeGroup.add(aWinL);
    const aWinR = aWinL.clone();
    aWinR.position.x = 2.5;
    arcadeGroup.add(aWinR);

    scene.add(arcadeGroup);

    colliders.push({
      minX: ARCADE_X - ARCADE_W / 2 - 0.45,
      maxX: ARCADE_X + ARCADE_W / 2 + 0.45,
      minZ: ARCADE_Z - ARCADE_D / 2 - 0.45,
      maxZ: ARCADE_Z + ARCADE_D / 2 + 0.45,
    });

    const DOOR_TRIGGER_POS = new THREE.Vector3(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 + 0.6);

    // ==================== 5. 製作 8 棵樹 ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.36, 2.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x7c4a26 })
      );
      trunk.position.y = 1.0;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 3.0, 8),
        new THREE.MeshLambertMaterial({ color: 0x2d7d3a })
      );
      leaves.position.y = 3.2;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);

      colliders.push({
        minX: x - 0.6,
        maxX: x + 0.6,
        minZ: z - 0.6,
        maxZ: z + 0.6,
      });
    }

    const treePositions = [
      [-16, -6], [-16, -15], [5, -16], [16, -6],
      [-16, 6],  [-5, 16],   [5, 16],  [16, 15],
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // ==================== 6. 製作主角（方塊身體、球形頭、圓柱手腳、黑帽子） ====================
    function createCharacterModel({ shirtColor, pantsColor, hatColor, skinColor = 0xffd1a9 }) {
      const charGroup = new THREE.Group();

      const bodyMesh = new THREE.Mesh(
        new THREE.BoxGeometry(0.7, 0.9, 0.42),
        new THREE.MeshLambertMaterial({ color: shirtColor })
      );
      bodyMesh.position.y = 1.05;
      bodyMesh.castShadow = true;
      charGroup.add(bodyMesh);

      const headMesh = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 16, 16),
        new THREE.MeshLambertMaterial({ color: skinColor })
      );
      headMesh.position.y = 1.82;
      headMesh.castShadow = true;
      charGroup.add(headMesh);

      const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
      const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeMat);
      eyeL.position.set(-0.11, 1.85, 0.28);
      charGroup.add(eyeL);
      const eyeR = eyeL.clone();
      eyeR.position.x = 0.11;
      charGroup.add(eyeR);

      if (hatColor !== null) {
        const hatMat = new THREE.MeshLambertMaterial({ color: hatColor });
        const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.45, 0.06, 16), hatMat);
        hatBrim.position.y = 2.04;
        hatBrim.castShadow = true;
        charGroup.add(hatBrim);
        const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.3, 0.28, 16), hatMat);
        hatTop.position.y = 2.2;
        hatTop.castShadow = true;
        charGroup.add(hatTop);
      }

      const armMat = new THREE.MeshLambertMaterial({ color: skinColor });
      const legMat = new THREE.MeshLambertMaterial({ color: pantsColor });

      function makeLimb(radius, length, mat, px, py) {
        const pivot = new THREE.Group();
        pivot.position.set(px, py, 0);
        const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, length, 10), mat);
        mesh.position.y = -length / 2;
        mesh.castShadow = true;
        pivot.add(mesh);
        charGroup.add(pivot);
        return pivot;
      }

      const leftArm = makeLimb(0.1, 0.65, armMat, -0.47, 1.42);
      const rightArm = makeLimb(0.1, 0.65, armMat, 0.47, 1.42);
      const leftLeg = makeLimb(0.12, 0.62, legMat, -0.18, 0.62);
      const rightLeg = makeLimb(0.12, 0.62, legMat, 0.18, 0.62);

      return { group: charGroup, leftArm, rightArm, leftLeg, rightLeg };
    }

    const heroRig = createCharacterModel({
      shirtColor: 0x2f6df6,
      pantsColor: 0x333b48,
      hatColor: 0x181818,
    });
    const hero = heroRig.group;
    const { leftArm, rightArm, leftLeg, rightLeg } = heroRig;
    hero.position.set(0, 0, 5);
    hero.rotation.y = Math.PI;
    scene.add(hero);

    // ==================== 7. 路人（NPC）、小寵物、馬路上的車子與騎腳踏車的人 ====================
    const npcs = [];
    const npcConfigs = [
      { x: -1.5, z: -3, shirtColor: 0xff7b54, pantsColor: 0x2d3a4b, hatColor: 0xffd166, speed: 2.0 },
      { x: 2.2,  z: 2,  shirtColor: 0x43aa8b, pantsColor: 0x3d405b, hatColor: null,     speed: 1.8 },
      { x: -12, z: -1, shirtColor: 0xf9844a, pantsColor: 0x4a4e69, hatColor: 0xe63946, speed: 1.7 },
      { x: 7,   z: 1.5, shirtColor: 0x9b5de5, pantsColor: 0x2b2d42, hatColor: 0xf15bb5, speed: 2.1 },
    ];

    npcConfigs.forEach((cfg, idx) => {
      const rig = createCharacterModel({
        shirtColor: cfg.shirtColor,
        pantsColor: cfg.pantsColor,
        hatColor: cfg.hatColor,
      });
      rig.group.position.set(cfg.x, 0, cfg.z);
      rig.group.rotation.y = idx * 1.2;
      scene.add(rig.group);

      npcs.push({
        rig,
        speed: cfg.speed,
        turnTimer: 1.5 + idx * 0.7,
        walkPhase: idx * 2.1,
      });
    });

    function createPet({ x, z, furColor, earColor, scale = 1 }) {
      const petGroup = new THREE.Group();
      petGroup.position.set(x, 0, z);
      petGroup.scale.setScalar(scale);

      const furMat = new THREE.MeshLambertMaterial({ color: furColor });
      const earMat = new THREE.MeshLambertMaterial({ color: earColor });

      const body = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.34, 0.62), furMat);
      body.position.y = 0.34;
      body.castShadow = true;
      petGroup.add(body);

      const head = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.34, 0.34), furMat);
      head.position.set(0, 0.56, 0.34);
      head.castShadow = true;
      petGroup.add(head);

      const earGeo = new THREE.ConeGeometry(0.09, 0.2, 4);
      const earL = new THREE.Mesh(earGeo, earMat);
      earL.position.set(-0.12, 0.78, 0.34);
      petGroup.add(earL);
      const earR = earL.clone();
      earR.position.x = 0.12;
      petGroup.add(earR);

      const nose = new THREE.Mesh(
        new THREE.BoxGeometry(0.08, 0.06, 0.06),
        new THREE.MeshBasicMaterial({ color: 0x222222 })
      );
      nose.position.set(0, 0.54, 0.52);
      petGroup.add(nose);

      const legGeo = new THREE.BoxGeometry(0.09, 0.2, 0.09);
      const legs = [];
      const legCoords = [
        [-0.14, 0.1, 0.2],
        [0.14,  0.1, 0.2],
        [-0.14, 0.1, -0.2],
        [0.14,  0.1, -0.2],
      ];
      legCoords.forEach(([lx, ly, lz]) => {
        const leg = new THREE.Mesh(legGeo, furMat);
        leg.position.set(lx, ly, lz);
        leg.castShadow = true;
        petGroup.add(leg);
        legs.push(leg);
      });

      const tailPivot = new THREE.Group();
      tailPivot.position.set(0, 0.44, -0.32);
      const tailMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.32, 8), earMat);
      tailMesh.rotation.x = -Math.PI / 4;
      tailMesh.position.set(0, 0.1, -0.1);
      tailPivot.add(tailMesh);
      petGroup.add(tailPivot);

      scene.add(petGroup);
      return { group: petGroup, legs, tailPivot };
    }

    const followDog = createPet({ x: 1.2, z: 5.5, furColor: 0xf4a261, earColor: 0x8d5524, scale: 1.0 });
    const strayCat  = createPet({ x: -5.5, z: -2.5, furColor: 0xffb703, earColor: 0xfb8500, scale: 0.85 });
    let catTurnTimer = 2.0;
    let petPhase = 0;

    // 製作馬路上的車子（車身、車頂、車窗與四個輪子）
    function createCar(bodyColor) {
      const car = new THREE.Group();

      // 車身下方
      const chassis = new THREE.Mesh(
        new THREE.BoxGeometry(1.45, 0.65, 2.7),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      chassis.position.y = 0.52;
      chassis.castShadow = true;
      car.add(chassis);

      // 車頂座艙
      const cabin = new THREE.Mesh(
        new THREE.BoxGeometry(1.2, 0.55, 1.45),
        new THREE.MeshLambertMaterial({ color: bodyColor })
      );
      cabin.position.set(0, 1.08, -0.15);
      cabin.castShadow = true;
      car.add(cabin);

      // 車窗玻璃
      const glass = new THREE.Mesh(
        new THREE.BoxGeometry(1.24, 0.36, 1.2),
        new THREE.MeshBasicMaterial({ color: 0x93c5fd })
      );
      glass.position.set(0, 1.08, -0.15);
      car.add(glass);

      // 車頭燈
      const headLightMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
      const hlL = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.16, 0.08), headLightMat);
      hlL.position.set(-0.48, 0.55, 1.36);
      car.add(hlL);
      const hlR = hlL.clone();
      hlR.position.x = 0.48;
      car.add(hlR);

      // 四個輪子
      const wheels = [];
      const wheelGeo = new THREE.CylinderGeometry(0.32, 0.32, 0.24, 12);
      wheelGeo.rotateZ(Math.PI / 2);
      const wheelMat = new THREE.MeshLambertMaterial({ color: 0x1e293b });
      const wheelPos = [
        [-0.74, 0.32, 0.85],
        [0.74,  0.32, 0.85],
        [-0.74, 0.32, -0.85],
        [0.74,  0.32, -0.85],
      ];
      wheelPos.forEach(([wx, wy, wz]) => {
        const w = new THREE.Mesh(wheelGeo, wheelMat);
        w.position.set(wx, wy, wz);
        w.castShadow = true;
        car.add(w);
        wheels.push(w);
      });

      return { group: car, wheels };
    }

    // 兩輛在十字道路上循環行駛的車子（一輛沿 X 軸、一輛沿 Z 軸）
    const carEW = createCar(0xef4444); // 紅色車：東西向道路行駛
    carEW.group.rotation.y = Math.PI / 2;
    carEW.group.position.set(-18, 0, -1.4);
    scene.add(carEW.group);

    const carNS = createCar(0x3b82f6); // 藍色車：南北向道路行駛
    carNS.group.position.set(1.4, 0, -18);
    scene.add(carNS.group);

    // 製作騎腳踏車的人（前後輪、車架、把手、騎士身體/頭/手腳）
    function createCyclist({ shirtColor, bikeColor }) {
      const root = new THREE.Group();

      const frameMat = new THREE.MeshLambertMaterial({ color: bikeColor });
      const tireMat = new THREE.MeshLambertMaterial({ color: 0x1e293b });
      const wheelGeo = new THREE.TorusGeometry(0.38, 0.06, 8, 18);

      // 前後輪
      const rearWheel = new THREE.Mesh(wheelGeo, tireMat);
      rearWheel.position.set(0, 0.38, -0.58);
      rearWheel.castShadow = true;
      root.add(rearWheel);

      const frontWheel = new THREE.Mesh(wheelGeo, tireMat);
      frontWheel.position.set(0, 0.38, 0.58);
      frontWheel.castShadow = true;
      root.add(frontWheel);

      // 車架與把手
      const frame = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.1, 1.15), frameMat);
      frame.position.set(0, 0.56, 0);
      root.add(frame);

      const seatPost = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.35, 8), frameMat);
      seatPost.position.set(0, 0.72, -0.22);
      root.add(seatPost);

      const seat = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.08, 0.3), tireMat);
      seat.position.set(0, 0.9, -0.22);
      root.add(seat);

      const handleBar = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.07, 0.07), tireMat);
      handleBar.position.set(0, 0.96, 0.48);
      root.add(handleBar);

      // 騎士身體與頭部
      const torso = new THREE.Mesh(
        new THREE.BoxGeometry(0.46, 0.62, 0.28),
        new THREE.MeshLambertMaterial({ color: shirtColor })
      );
      torso.position.set(0, 1.25, -0.12);
      torso.rotation.x = 0.25;
      torso.castShadow = true;
      root.add(torso);

      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.24, 14, 14),
        new THREE.MeshLambertMaterial({ color: 0xffd1a9 })
      );
      head.position.set(0, 1.72, 0.02);
      head.castShadow = true;
      root.add(head);

      // 騎士左右腿（踩踏板用）
      const legGeo = new THREE.CylinderGeometry(0.08, 0.08, 0.48, 8);
      const legMat = new THREE.MeshLambertMaterial({ color: 0x334155 });
      const legL = new THREE.Mesh(legGeo, legMat);
      legL.position.set(-0.16, 0.78, 0.02);
      root.add(legL);

      const legR = legL.clone();
      legR.position.x = 0.16;
      root.add(legR);

      return { group: root, rearWheel, frontWheel, legL, legR };
    }

    // 兩位騎腳踏車的人在馬路上騎行
    const cyclist1 = createCyclist({ shirtColor: 0x10b981, bikeColor: 0xf59e0b });
    cyclist1.group.rotation.y = -Math.PI / 2;
    cyclist1.group.position.set(17, 0, 1.5);
    scene.add(cyclist1.group);

    const cyclist2 = createCyclist({ shirtColor: 0xf43f5e, bikeColor: 0x06b6d4 });
    cyclist2.group.rotation.y = Math.PI;
    cyclist2.group.position.set(-1.5, 0, 17);
    scene.add(cyclist2.group);

    let trafficPhase = 0;

    // ==================== 8. 模式切換（電腦版 / 手機版）與輸入管理 ====================
    let viewMode = 'auto';

    function isMobileLayoutActive() {
      if (viewMode === 'mobile') return true;
      if (viewMode === 'desktop') return false;
      return window.matchMedia('(max-width: 900px), (pointer: coarse)').matches;
    }

    function refreshModeButtonLabel() {
      const mobileNow = isMobileLayoutActive();
      modeToggleBtn.textContent = mobileNow
        ? '目前：手機版（點我切電腦版）'
        : '目前：電腦版（點我切手機版）';
    }

    modeToggleBtn.addEventListener('click', () => {
      const currentlyMobile = isMobileLayoutActive();
      document.body.classList.remove('force-mobile', 'force-desktop');
      if (currentlyMobile) {
        viewMode = 'desktop';
        document.body.classList.add('force-desktop');
      } else {
        viewMode = 'mobile';
        document.body.classList.add('force-mobile');
      }
      refreshModeButtonLabel();
    });

    window.addEventListener('resize', refreshModeButtonLabel);
    refreshModeButtonLabel();

    const input = { forward: false, backward: false, left: false, right: false };
    let state = 'roam';

    function handleKey(e, isDown) {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') input.forward = isDown;
      if (k === 'arrowdown' || k === 's') input.backward = isDown;
      if (k === 'arrowleft' || k === 'a') input.left = isDown;
      if (k === 'arrowright' || k === 'd') input.right = isDown;
      if (isDown && k === 'e') tryEnterArcade();
    }

    window.addEventListener('keydown', (e) => {
      if (state === 'playing') return;
      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', ' '].includes(e.key)) {
        e.preventDefault();
      }
      handleKey(e, true);
    });
    window.addEventListener('keyup', (e) => handleKey(e, false));

    function bindHoldButton(id, key) {
      const btn = document.getElementById(id);
      const down = (e) => { e.preventDefault(); input[key] = true; };
      const up = (e) => { e.preventDefault(); input[key] = false; };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointercancel', up);
      btn.addEventListener('pointerleave', up);
    }

    bindHoldButton('btn-up', 'forward');
    bindHoldButton('btn-down', 'backward');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      tryEnterArcade();
    });

    // ==================== 9. 碰撞偵測與邊界檢查 ====================
    function canMoveTo(nx, nz, margin = 0.8) {
      if (nx < -TOWN_HALF + margin || nx > TOWN_HALF - margin || nz < -TOWN_HALF + margin || nz > TOWN_HALF - margin) {
        return false;
      }
      for (const box of colliders) {
        if (nx > box.minX && nx < box.maxX && nz > box.minZ && nz < box.maxZ) {
          return false;
        }
      }
      return true;
    }

    // ==================== 10. 開門進店與遊戲 postMessage 互通 ====================
    let doorTargetAngle = 0;
    let animTimer = 0;
    let bannerTimeout = null;

    function isNearDoor() {
      const dist = Math.hypot(hero.position.x - DOOR_TRIGGER_POS.x, hero.position.z - DOOR_TRIGGER_POS.z);
      return dist <= 2.2;
    }

    function tryEnterArcade() {
      if (state !== 'roam' || !isNearDoor()) return;
      state = 'entering';
      animTimer = 0;
      promptEl.classList.remove('show');
      input.forward = input.backward = input.left = input.right = false;
      doorTargetAngle = -Math.PI * 0.62;
    }

    function launchGame() {
      state = 'playing';
      gameFrame.src = 'game/index.html';
      gameFrame.classList.add('show');
      gameFrame.onload = () => {
        gameFrame.focus();
        try {
          gameFrame.contentWindow.focus();
        } catch (err) {
          // 忽略跨來源限制
        }
      };
    }

    function showBanner(score) {
      bannerEl.textContent = `闖關完成！得分 ${score} / 3`;
      bannerEl.classList.add('show');
      if (bannerTimeout) clearTimeout(bannerTimeout);
      bannerTimeout = setTimeout(() => {
        bannerEl.classList.remove('show');
      }, 6000);
    }

    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      gameFrame.classList.remove('show');
      gameFrame.src = 'about:blank';
      window.focus();

      hero.position.set(ARCADE_X, 0, ARCADE_Z + ARCADE_D / 2 - 0.3);
      hero.rotation.y = 0;
      doorPivot.rotation.y = -Math.PI * 0.62;
      doorTargetAngle = -Math.PI * 0.62;

      state = 'exiting';
      animTimer = 0;
      fadeOverlay.classList.remove('active');
      showBanner(data.score ?? 0);
    });

    // ==================== 11. 路人、寵物、紅綠燈、車子與腳踏車更新 ====================
    function updateWorldEntities(dt) {
      petPhase += dt * 12;
      trafficPhase += dt;

      // 紅綠燈每 8 秒切換一次紅燈 / 綠燈
      const isGreen = Math.floor(trafficPhase / 8) % 2 === 0;
      for (const tl of trafficLights) {
        tl.redMat.color.setHex(isGreen ? 0x450a0a : 0xff3b30);
        tl.greenMat.color.setHex(isGreen ? 0x22c55e : 0x052e16);
        tl.yellowMat.color.setHex(0x422006);
      }

      // 車子在馬路上循環行駛並轉動輪子
      carEW.group.position.x += 6.5 * dt;
      if (carEW.group.position.x > 19) carEW.group.position.x = -19;
      carEW.wheels.forEach((w) => { w.rotation.x += 12 * dt; });

      carNS.group.position.z += 5.5 * dt;
      if (carNS.group.position.z > 19) carNS.group.position.z = -19;
      carNS.wheels.forEach((w) => { w.rotation.x += 10 * dt; });

      // 騎腳踏車的人在馬路上前進、轉動車輪與踩腳踏板
      cyclist1.group.position.x -= 4.2 * dt;
      if (cyclist1.group.position.x < -19) cyclist1.group.position.x = 19;
      cyclist1.frontWheel.rotation.x += 9 * dt;
      cyclist1.rearWheel.rotation.x += 9 * dt;
      cyclist1.legL.rotation.x = Math.sin(trafficPhase * 9) * 0.45;
      cyclist1.legR.rotation.x = -Math.sin(trafficPhase * 9) * 0.45;

      cyclist2.group.position.z -= 3.8 * dt;
      if (cyclist2.group.position.z < -19) cyclist2.group.position.z = 19;
      cyclist2.frontWheel.rotation.x += 8 * dt;
      cyclist2.rearWheel.rotation.x += 8 * dt;
      cyclist2.legL.rotation.x = Math.sin(trafficPhase * 8) * 0.45;
      cyclist2.legR.rotation.x = -Math.sin(trafficPhase * 8) * 0.45;

      // 更新每位路人
      for (const npc of npcs) {
        npc.turnTimer -= dt;
        if (npc.turnTimer <= 0) {
          npc.rig.group.rotation.y += (Math.random() - 0.5) * Math.PI * 1.3;
          npc.turnTimer = 1.6 + Math.random() * 2.2;
        }

        const nx = npc.rig.group.position.x + Math.sin(npc.rig.group.rotation.y) * npc.speed * dt;
        const nz = npc.rig.group.position.z + Math.cos(npc.rig.group.rotation.y) * npc.speed * dt;

        if (canMoveTo(nx, nz, 1.0)) {
          npc.rig.group.position.x = nx;
          npc.rig.group.position.z = nz;
          npc.walkPhase += dt * 9;
          const s = Math.sin(npc.walkPhase) * 0.55;
          npc.rig.leftArm.rotation.x = s;
          npc.rig.rightArm.rotation.x = -s;
          npc.rig.leftLeg.rotation.x = -s;
          npc.rig.rightLeg.rotation.x = s;
        } else {
          npc.rig.group.rotation.y += Math.PI * 0.65;
        }
      }

      // 小黃狗跟隨主角
      const desiredDogX = hero.position.x - Math.sin(hero.rotation.y) * 1.6 + 0.7;
      const desiredDogZ = hero.position.z - Math.cos(hero.rotation.y) * 1.6 + 0.5;
      const dx = desiredDogX - followDog.group.position.x;
      const dz = desiredDogZ - followDog.group.position.z;
      const distToGoal = Math.hypot(dx, dz);

      followDog.tailPivot.rotation.z = Math.sin(petPhase * 1.8) * 0.55;

      if (distToGoal > 0.35) {
        followDog.group.rotation.y = Math.atan2(dx, dz);
        const step = Math.min(distToGoal, 5.2 * dt);
        const nextDogX = followDog.group.position.x + (dx / distToGoal) * step;
        const nextDogZ = followDog.group.position.z + (dz / distToGoal) * step;
        if (canMoveTo(nextDogX, nextDogZ, 0.5)) {
          followDog.group.position.x = nextDogX;
          followDog.group.position.z = nextDogZ;
        }
        followDog.group.position.y = Math.abs(Math.sin(petPhase)) * 0.08;
        const legSwing = Math.sin(petPhase) * 0.5;
        followDog.legs[0].rotation.x = legSwing;
        followDog.legs[1].rotation.x = -legSwing;
        followDog.legs[2].rotation.x = -legSwing;
        followDog.legs[3].rotation.x = legSwing;
      } else {
        followDog.group.position.y = 0;
        followDog.legs.forEach((l) => { l.rotation.x *= 0.8; });
      }

      // 小橘貓散步
      catTurnTimer -= dt;
      if (catTurnTimer <= 0) {
        strayCat.group.rotation.y += (Math.random() - 0.5) * Math.PI;
        catTurnTimer = 1.4 + Math.random() * 2.0;
      }
      const catNx = strayCat.group.position.x + Math.sin(strayCat.group.rotation.y) * 1.4 * dt;
      const catNz = strayCat.group.position.z + Math.cos(strayCat.group.rotation.y) * 1.4 * dt;
      if (canMoveTo(catNx, catNz, 0.6)) {
        strayCat.group.position.x = catNx;
        strayCat.group.position.z = catNz;
        const cSwing = Math.sin(petPhase * 0.85) * 0.45;
        strayCat.legs[0].rotation.x = cSwing;
        strayCat.legs[1].rotation.x = -cSwing;
        strayCat.legs[2].rotation.x = -cSwing;
        strayCat.legs[3].rotation.x = cSwing;
      } else {
        strayCat.group.rotation.y += Math.PI * 0.7;
      }
      strayCat.tailPivot.rotation.z = Math.cos(petPhase * 1.3) * 0.4;
    }

    // ==================== 12. 主動畫迴圈 ====================
    const clock = new THREE.Clock();
    let walkPhase = 0;

    function updateCamera() {
      const backDist = 7.5;
      const height = 4.6;
      const targetPos = new THREE.Vector3(
        hero.position.x - Math.sin(hero.rotation.y) * backDist,
        hero.position.y + height,
        hero.position.z - Math.cos(hero.rotation.y) * backDist
      );
      camera.position.lerp(targetPos, 0.12);
      camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      doorPivot.rotation.y += (doorTargetAngle - doorPivot.rotation.y) * Math.min(1, dt * 6);
      updateWorldEntities(dt);

      if (state === 'roam') {
        const turnSpeed = 2.6;
        if (input.left) hero.rotation.y += turnSpeed * dt;
        if (input.right) hero.rotation.y -= turnSpeed * dt;

        const moveSpeed = 6.0;
        let moveDir = 0;
        if (input.forward) moveDir += 1;
        if (input.backward) moveDir -= 1;

        if (moveDir !== 0) {
          const nx = hero.position.x + Math.sin(hero.rotation.y) * moveSpeed * moveDir * dt;
          const nz = hero.position.z + Math.cos(hero.rotation.y) * moveSpeed * moveDir * dt;
          if (canMoveTo(nx, nz)) {
            hero.position.x = nx;
            hero.position.z = nz;
          }
          walkPhase += dt * 11;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else {
          leftArm.rotation.x *= 0.8;
          rightArm.rotation.x *= 0.8;
          leftLeg.rotation.x *= 0.8;
          rightLeg.rotation.x *= 0.8;
        }

        hero.position.y = 0;
        promptEl.classList.toggle('show', isNearDoor());
      } else if (state === 'entering') {
        animTimer += dt;
        if (animTimer > 0.45 && animTimer < 1.35) {
          const targetX = ARCADE_X;
          const targetZ = ARCADE_Z + ARCADE_D / 2 - 0.5;
          hero.position.x += (targetX - hero.position.x) * Math.min(1, dt * 6);
          hero.position.z += (targetZ - hero.position.z) * Math.min(1, dt * 6);
          hero.rotation.y = Math.PI;
          walkPhase += dt * 12;
          const swing = Math.sin(walkPhase) * 0.65;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        }
        if (animTimer > 0.85) {
          fadeOverlay.classList.add('active');
        }
        if (animTimer > 1.55) {
          launchGame();
        }
      } else if (state === 'exiting') {
        animTimer += dt;
        if (animTimer < 0.75) {
          hero.position.z += 4.2 * dt;
          walkPhase += dt * 16;
          const swing = Math.sin(walkPhase) * 0.8;
          leftArm.rotation.x = swing;
          rightArm.rotation.x = -swing;
          leftLeg.rotation.x = -swing;
          rightLeg.rotation.x = swing;
        } else if (animTimer < 1.45) {
          const p = (animTimer - 0.75) / 0.7;
          hero.position.y = Math.sin(p * Math.PI) * 1.4;
          leftArm.rotation.x = -Math.PI * 0.88;
          rightArm.rotation.x = -Math.PI * 0.88;
          leftLeg.rotation.x = 0.25;
          rightLeg.rotation.x = -0.25;
        } else {
          hero.position.y = 0;
          leftArm.rotation.x = 0;
          rightArm.rotation.x = 0;
          leftLeg.rotation.x = 0;
          rightLeg.rotation.x = 0;
          doorTargetAngle = 0;
          state = 'roam';
        }
      }

      updateCamera();
      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_3]()

---


## 作業檢核清單

> 完成 3 / 8 項（打包時間：2026/12/17 15:27:00）

- [x] 有詢問 AI 的筆記紀錄（3 段）
- [ ] 驗收條件全部通過（4 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
