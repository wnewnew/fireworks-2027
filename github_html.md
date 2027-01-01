<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>2027 정미년 롯데월드타워 불꽃쇼</title>

  <!-- 오픈그래프(OG) 메타 태그: 카톡/인스타/DM 링크 공유 미리보기 -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="2027 정미년 롯데월드타워 불꽃쇼">
  <meta property="og:description" content="내 이름을 넣어 나만의 불꽃놀이를 쏘고 공유해보세요! 🎆🐑">
  <meta property="og:url" content="https://wnewnew.github.io/fireworks-2027/">
  <meta property="og:image" content="https://wnewnew.github.io/fireworks-2027/thumbnail.jpg">

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #050814;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans KR", sans-serif;
      color: #f8fafc;
      user-select: none;
    }

    canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      display: block;
      z-index: 1;
      touch-action: none;
      cursor: crosshair;
    }

    .top-bar {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      padding: 16px;
      pointer-events: none;
      z-index: 20;
      gap: 12px;
    }

    .title-group {
      max-width: 58%;
      pointer-events: none;
    }

    .app-title {
      font-size: clamp(16px, 4.2vw, 22px);
      font-weight: 800;
      color: #ffffff;
      letter-spacing: -0.02em;
      text-shadow: 0 2px 12px rgba(0, 0, 0, 0.85);
      line-height: 1.25;
    }

    .app-subtitle {
      margin-top: 4px;
      font-size: clamp(11px, 2.7vw, 13px);
      color: rgba(203, 213, 225, 0.86);
      text-shadow: 0 1px 8px rgba(0, 0, 0, 0.85);
      line-height: 1.3;
    }

    .promo-badge {
      pointer-events: auto;
      cursor: pointer;
      flex-shrink: 0;
      text-align: right;
      background: rgba(15, 23, 42, 0.55);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(251, 191, 36, 0.45);
      border-radius: 14px;
      padding: 7px 12px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);
      transition: transform 0.18s ease, border-color 0.18s ease, background 0.18s ease;
    }

    .promo-badge:hover {
      transform: translateY(-1px);
      border-color: rgba(252, 211, 77, 0.8);
      background: rgba(22, 32, 56, 0.72);
    }

    .promo-badge:active {
      transform: scale(0.97);
    }

    .badge-name-row {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: clamp(13px, 3.6vw, 16px);
      font-weight: 800;
      color: #fef3c7;
      letter-spacing: 0.03em;
      white-space: nowrap;
      line-height: 1.2;
    }

    .edit-pencil {
      font-size: 12px;
      color: #fbbf24;
      opacity: 0.9;
    }

    .badge-sub {
      margin-top: 2px;
      font-size: clamp(9.5px, 2.3vw, 11px);
      color: rgba(254, 243, 199, 0.82);
      white-space: nowrap;
      letter-spacing: 0.02em;
    }

    .modal-overlay {
      position: fixed;
      inset: 0;
      z-index: 60;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      background: rgba(4, 7, 15, 0.65);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 320px;
      background: rgba(15, 23, 42, 0.92);
      border: 1px solid rgba(251, 191, 36, 0.45);
      border-radius: 18px;
      padding: 20px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65);
      text-align: center;
    }

    .modal-title {
      font-size: 15px;
      font-weight: 700;
      color: #fef3c7;
      margin-bottom: 12px;
    }

    .modal-input {
      width: 100%;
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(255, 255, 255, 0.08);
      color: #ffffff;
      font-size: 14px;
      text-align: center;
      outline: none;
      margin-bottom: 14px;
    }

    .modal-input:focus {
      border-color: rgba(252, 211, 77, 0.85);
      background: rgba(255, 255, 255, 0.12);
    }

    .modal-actions {
      display: flex;
      gap: 8px;
    }

    .modal-btn {
      flex: 1;
      padding: 9px 12px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      background: rgba(255, 255, 255, 0.08);
      color: #e2e8f0;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    .modal-btn.apply {
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.35), rgba(245, 158, 11, 0.28));
      border-color: rgba(252, 211, 77, 0.78);
      color: #fef3c7;
    }

    .toast-msg {
      position: fixed;
      top: 76px;
      left: 50%;
      transform: translateX(-50%) translateY(-8px);
      z-index: 50;
      padding: 8px 16px;
      border-radius: 9999px;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(251, 191, 36, 0.45);
      color: #fef3c7;
      font-size: 12.5px;
      font-weight: 600;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.24s ease, transform 0.24s ease;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
    }

    .toast-msg.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .controls-wrapper {
      position: fixed;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 24px);
      max-width: 560px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      z-index: 20;
      pointer-events: none;
    }

    .pill-row {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 6px 8px;
      max-width: 100%;
      overflow-x: auto;
      scrollbar-width: none;
      -ms-overflow-style: none;
      border-radius: 9999px;
      background: rgba(10, 15, 30, 0.62);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.48);
      pointer-events: auto;
    }

    .pill-row::-webkit-scrollbar {
      display: none;
    }

    .ctrl-btn {
      appearance: none;
      border: 1px solid rgba(255, 255, 255, 0.16);
      background: rgba(255, 255, 255, 0.08);
      color: #f1f5f9;
      font-size: 12px;
      font-weight: 600;
      padding: 7px 12px;
      border-radius: 9999px;
      cursor: pointer;
      white-space: nowrap;
      flex-shrink: 0;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background 0.18s ease, border-color 0.18s ease, transform 0.14s ease;
    }

    .ctrl-btn:hover {
      background: rgba(255, 255, 255, 0.16);
      border-color: rgba(255, 255, 255, 0.34);
    }

    .ctrl-btn:active {
      transform: scale(0.95);
    }

    .ctrl-btn.active {
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.3), rgba(245, 158, 11, 0.22));
      border-color: rgba(252, 211, 77, 0.78);
      color: #fef3c7;
      box-shadow: 0 0 12px rgba(251, 191, 36, 0.25);
    }

    .ctrl-btn[data-shell="sheep"].active {
      background: linear-gradient(135deg, rgba(225, 29, 72, 0.42), rgba(251, 191, 36, 0.32));
      border-color: rgba(253, 164, 175, 0.88);
      color: #fff1f2;
      box-shadow: 0 0 14px rgba(244, 63, 94, 0.4);
    }

    .ctrl-btn.action-primary {
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.22), rgba(249, 115, 22, 0.2));
      border-color: rgba(253, 186, 116, 0.48);
      color: #fff7ed;
    }

    .ctrl-btn.share-btn {
      background: linear-gradient(135deg, rgba(244, 63, 94, 0.34), rgba(251, 146, 60, 0.26));
      border-color: rgba(253, 164, 175, 0.6);
      color: #fff1f2;
    }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: rgba(148, 163, 184, 0.6);
    }

    .ctrl-btn.active .status-dot {
      background: #fcd34d;
      box-shadow: 0 0 8px #fcd34d;
    }

    .creator-credit {
      font-size: 11px;
      color: rgba(255, 255, 255, 0.65);
      letter-spacing: 0.5px;
      text-align: center;
      text-shadow: 0 1px 6px rgba(0, 0, 0, 0.85);
      pointer-events: none;
    }

    @media (max-width: 480px) {
      .top-bar { padding: 12px; }
      .pill-row { padding: 5px 6px; gap: 5px; }
      .ctrl-btn { font-size: 11px; padding: 6px 10px; }
    }
  </style>
</head>
<body>
  <canvas id="fireworksCanvas"></canvas>

  <header class="top-bar">
    <div class="title-group">
      <h1 class="app-title">롯데월드타워 불꽃놀이</h1>
      <p class="app-subtitle">화면을 터치해 불꽃을 발사해보세요</p>
    </div>

    <div id="promoBadge" class="promo-badge" role="button" tabindex="0" aria-label="이름 수정하기">
      <div class="badge-name-row">
        <span id="badgeNameText">장혁준</span>
        <span class="edit-pencil" aria-hidden="true">✎</span>
      </div>
      <div class="badge-sub">2027 정미년 불꽃쇼</div>
    </div>
  </header>

  <div id="nameModal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-card">
      <div id="modalTitle" class="modal-title">누구의 불꽃놀이로 꾸밀까요?</div>
      <input id="nameInput" class="modal-input" type="text" maxlength="16" placeholder="이름을 입력하세요" />
      <div class="modal-actions">
        <button type="button" id="modalCancelBtn" class="modal-btn">취소</button>
        <button type="button" id="modalApplyBtn" class="modal-btn apply">적용</button>
      </div>
    </div>
  </div>

  <div id="toastMsg" class="toast-msg" role="status" aria-live="polite"></div>

  <footer class="controls-wrapper">
    <div class="pill-row" role="group" aria-label="색상 팔레트">
      <button type="button" class="ctrl-btn palette-btn active" data-palette="rainbow">레인보우</button>
      <button type="button" class="ctrl-btn palette-btn" data-palette="neon">네온</button>
      <button type="button" class="ctrl-btn palette-btn" data-palette="gold">골드</button>
      <button type="button" class="ctrl-btn palette-btn" data-palette="ocean">오션</button>
      <button type="button" class="ctrl-btn palette-btn" data-palette="blossom">블로썸</button>
    </div>

    <div class="pill-row" role="group" aria-label="불꽃 기법">
      <button type="button" class="ctrl-btn shell-btn active" data-shell="chrysanthemum">국화</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="willow">버드나무</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="crackling">크랙클링</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="ring">링</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="palm">야자수</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="crossette">크로세트</button>
      <button type="button" class="ctrl-btn shell-btn" data-shell="sheep">양(2027)</button>
    </div>

    <div class="pill-row" role="group" aria-label="불꽃놀이 제어">
      <button type="button" id="replayBtn" class="ctrl-btn action-primary">다시 보기</button>
      <button type="button" id="autoLoopBtn" class="ctrl-btn active">
        <span class="status-dot"></span>
        <span>자동 반복</span>
      </button>
      <button type="button" id="finaleBtn" class="ctrl-btn action-primary">피날레 발사</button>
      <button type="button" id="shareBtn" class="ctrl-btn share-btn">공유하기</button>
    </div>

    <div class="creator-credit">Made by 장혁준</div>
  </footer>

  <script>
    (function () {
      'use strict';

      var DEFAULT_NAME = '장혁준';
      var STORAGE_KEY = 'lotte_tower_fireworks_name';

      var PALETTES = {
        rainbow: [
          { r: 255, g: 94, b: 120 },
          { r: 255, g: 184, b: 77 },
          { r: 255, g: 241, b: 118 },
          { r: 102, g: 235, b: 170 },
          { r: 86, g: 196, b: 255 },
          { r: 192, g: 132, b: 252 }
        ],
        neon: [
          { r: 255, g: 56, b: 198 },
          { r: 0, g: 245, b: 255 },
          { r: 140, g: 255, b: 82 },
          { r: 255, g: 230, b: 0 }
        ],
        gold: [
          { r: 255, g: 236, b: 179 },
          { r: 255, g: 204, b: 92 },
          { r: 255, g: 168, b: 64 },
          { r: 245, g: 130, b: 48 }
        ],
        ocean: [
          { r: 56, g: 189, b: 248 },
          { r: 34, g: 211, b: 238 },
          { r: 45, g: 212, b: 191 },
          { r: 129, g: 140, b: 248 }
        ],
        blossom: [
          { r: 255, g: 182, b: 205 },
          { r: 255, g: 122, b: 162 },
          { r: 255, g: 218, b: 228 },
          { r: 244, g: 114, b: 182 }
        ]
      };

      function initApp() {
        var canvas = document.getElementById('fireworksCanvas');
        var ctx = canvas.getContext('2d');

        var promoBadge = document.getElementById('promoBadge');
        var badgeNameText = document.getElementById('badgeNameText');
        var nameModal = document.getElementById('nameModal');
        var nameInput = document.getElementById('nameInput');
        var modalCancelBtn = document.getElementById('modalCancelBtn');
        var modalApplyBtn = document.getElementById('modalApplyBtn');
        var toastMsg = document.getElementById('toastMsg');

        var replayBtn = document.getElementById('replayBtn');
        var autoLoopBtn = document.getElementById('autoLoopBtn');
        var finaleBtn = document.getElementById('finaleBtn');
        var shareBtn = document.getElementById('shareBtn');
        var paletteButtons = document.querySelectorAll('.palette-btn');
        var shellButtons = document.querySelectorAll('.shell-btn');

        var width = window.innerWidth;
        var height = window.innerHeight;
        var dpr = 1;

        var currentPalette = 'rainbow';
        var currentShell = 'chrysanthemum';
        var autoLoop = true;
        var currentName = DEFAULT_NAME;

        var stars = [];
        var skyline = [];
        var tower = { cx: 0, baseY: 0, topY: 0, height: 0, baseWidth: 0, topWidth: 0, windows: [], tiers: [] };

        var sparks = [];
        var smoke = [];
        var skyGlow = { r: 255, g: 200, b: 110, intensity: 0 };
        var towerGlow = 0;

        var seqTime = 0;
        var seqFlags = {};
        var lastTime = performance.now();
        var toastTimer = null;

        function loadInitialName() {
          try {
            var params = new URLSearchParams(window.location.search);
            var urlName = (params.get('name') || '').trim();
            if (urlName) return urlName.slice(0, 16);
          } catch (e) {}
          try {
            var saved = (localStorage.getItem(STORAGE_KEY) || '').trim();
            if (saved) return saved.slice(0, 16);
          } catch (e) {}
          return DEFAULT_NAME;
        }

        function setCustomName(rawName, shouldToast) {
          var clean = (rawName || '').trim().slice(0, 16) || DEFAULT_NAME;
          currentName = clean;
          badgeNameText.textContent = currentName;
          try { localStorage.setItem(STORAGE_KEY, currentName); } catch (e) {}
          try {
            var url = new URL(window.location.href);
            if (currentName === DEFAULT_NAME) url.searchParams.delete('name');
            else url.searchParams.set('name', currentName);
            window.history.replaceState({}, '', url.toString());
          } catch (e) {}
          if (shouldToast) showToast(currentName + '님의 불꽃놀이로 설정되었습니다! 🎆');
        }

        function showToast(text) {
          toastMsg.textContent = text;
          toastMsg.classList.add('show');
          clearTimeout(toastTimer);
          toastTimer = setTimeout(function () {
            toastMsg.classList.remove('show');
          }, 2600);
        }

        function openModal() {
          nameInput.value = currentName;
          nameModal.classList.add('open');
          setTimeout(function () { nameInput.focus(); nameInput.select(); }, 30);
        }

        function closeModal() {
          nameModal.classList.remove('open');
        }

        function pickColor() {
          var list = PALETTES[currentPalette] || PALETTES.rainbow;
          return list[Math.floor(Math.random() * list.length)];
        }

        function blendSkyGlow(color, amount) {
          skyGlow.r = skyGlow.r * 0.5 + color.r * 0.5;
          skyGlow.g = skyGlow.g * 0.5 + color.g * 0.5;
          skyGlow.b = skyGlow.b * 0.5 + color.b * 0.5;
          skyGlow.intensity = Math.min(0.46, Math.max(skyGlow.intensity, amount));
        }

        function lerpColor(a, b, t) {
          return {
            r: Math.round(a.r + (b.r - a.r) * t),
            g: Math.round(a.g + (b.g - a.g) * t),
            b: Math.round(a.b + (b.b - a.b) * t)
          };
        }

        function getBlackbodyColor(metalColor, ratio) {
          var hotCore = { r: 255, g: 250, b: 235 };
          var coolEmber = { r: 220, g: 75, b: 35 };
          if (ratio > 0.72) return lerpColor(metalColor, hotCore, (ratio - 0.72) / 0.28);
          if (ratio > 0.28) return metalColor;
          return lerpColor(coolEmber, metalColor, ratio / 0.28);
        }

        function buildScene() {
          stars = [];
          var starCount = Math.floor(Math.min(140, (width * height) / 8500));
          for (var i = 0; i < starCount; i++) {
            stars.push({
              x: Math.random() * width,
              y: Math.random() * (height * 0.74),
              r: 0.6 + Math.random() * 1.4,
              phase: Math.random() * Math.PI * 2,
              speed: 0.015 + Math.random() * 0.03
            });
          }

          var cx = width * 0.5;
          var baseY = height * 0.93;
          var towerH = Math.min(height * 0.72, 620);
          var topY = baseY - towerH;
          var baseW = Math.max(54, Math.min(108, towerH * 0.165));
          var topW = baseW * 0.34;
          var tiers = [0.21, 0.36, 0.51, 0.66, 0.81].map(function (r) { return topY + towerH * r; });

          var windows = [];
          for (var w = 0; w < 120; w++) {
            var t = 0.07 + Math.random() * 0.88;
            var wy = topY + towerH * t;
            var wAtY = topW + (baseW - topW) * t;
            windows.push({
              x: cx + (Math.random() - 0.5) * wAtY * 0.72,
              y: wy,
              w: 1.5 + Math.random() * 2.4,
              h: 1.5 + Math.random() * 2,
              a: 0.16 + Math.random() * 0.54
            });
          }

          tower = { cx: cx, baseY: baseY, topY: topY, height: towerH, baseWidth: baseW, topWidth: topW, windows: windows, tiers: tiers };

          skyline = [];
          var bx = 0;
          while (bx < width + 40) {
            var bw = 26 + Math.random() * 48;
            var dist = Math.abs(bx + bw * 0.5 - cx) / (width * 0.5);
            var maxH = height * (0.08 + 0.07 * Math.min(1, dist));
            var bh = 28 + Math.random() * maxH;
            var bWin = [];
            for (var y = 10; y < bh - 8; y += 10) {
              for (var x = 6; x < bw - 6; x += 8) {
                if (Math.random() > 0.68) bWin.push({ x: x, y: y, a: 0.14 + Math.random() * 0.36 });
              }
            }
            skyline.push({ x: bx, w: bw, h: bh, windows: bWin });
            bx += bw + Math.random() * 5;
          }
        }

        function resize() {
          width = window.innerWidth;
          height = window.innerHeight;
          dpr = Math.min(window.devicePixelRatio || 1, 2);
          canvas.width = Math.floor(width * dpr);
          canvas.height = Math.floor(height * dpr);
          ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
          buildScene();
        }

        function spawnSpark(opts) {
          if (sparks.length > 2500) return;
          sparks.push({
            x: opts.x, y: opts.y, vx: opts.vx, vy: opts.vy,
            gravity: opts.gravity !== undefined ? opts.gravity : 0.048,
            drag: opts.drag !== undefined ? opts.drag : 0.968,
            terminalVy: opts.terminalVy || 4.0,
            windFactor: opts.windFactor !== undefined ? opts.windFactor : 0.22,
            life: opts.life || 1.2, maxLife: opts.life || 1.2,
            size: opts.size || 2.0,
            color: opts.color || { r: 255, g: 220, b: 140 },
            flicker: opts.flicker || 0,
            onDeath: opts.onDeath || null
          });
        }

        function spawnSmoke(x, y, color, radius) {
          if (smoke.length > 85) return;
          smoke.push({
            x: x, y: y,
            vx: (Math.random() - 0.5) * 0.22 + 0.08,
            vy: -0.18 - Math.random() * 0.2,
            r: radius || 20,
            life: 2.0 + Math.random() * 1.4,
            maxLife: 3.4,
            color: color
          });
        }

        function triggerShell(shellType, x, y, scale) {
          var sc = scale || 1.0;
          var primary = pickColor();
          var secondary = pickColor();

          blendSkyGlow(primary, 0.24 * sc);
          towerGlow = Math.max(towerGlow, 0.48 * sc);
          spawnSmoke(x, y, primary, 22 * sc);

          if (shellType === 'chrysanthemum') {
            var count = Math.floor(66 * sc);
            for (var i = 0; i < count; i++) {
              var a = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.08;
              var sp = (2.8 + Math.random() * 2.1) * sc;
              spawnSpark({
                x: x, y: y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp,
                gravity: 0.042, drag: 0.968, life: 1.25 + Math.random() * 0.45,
                size: 2.0 + Math.random() * 0.9, color: i % 3 === 0 ? secondary : primary
              });
            }
          } else if (shellType === 'willow') {
            var gold = { r: 255, g: 214, b: 120 };
            var wc = Math.floor(54 * sc);
            for (var w = 0; w < wc; w++) {
              var wa = (Math.PI * 2 * w) / wc + (Math.random() - 0.5) * 0.14;
              var wsp = (2.1 + Math.random() * 1.8) * sc;
              spawnSpark({
                x: x, y: y, vx: Math.cos(wa) * wsp, vy: Math.sin(wa) * wsp - 0.45,
                gravity: 0.056, drag: 0.955, terminalVy: 2.0, windFactor: 0.45,
                life: 2.1 + Math.random() * 0.85, size: 1.85 + Math.random() * 0.6,
                color: currentPalette === 'gold' ? gold : primary, flicker: 0.35
              });
            }
          } else if (shellType === 'crackling') {
            var cc = Math.floor(42 * sc);
            for (var c = 0; c < cc; c++) {
              var ca = Math.random() * Math.PI * 2;
              var csp = (2.0 + Math.random() * 3.0) * sc;
              spawnSpark({
                x: x, y: y, vx: Math.cos(ca) * csp, vy: Math.sin(ca) * csp,
                gravity: 0.048, drag: 0.962, life: 0.72 + Math.random() * 0.36,
                size: 2.3, color: c % 2 === 0 ? primary : secondary, flicker: 0.75,
                onDeath: function (s) {
                  for (var k = 0; k < 4; k++) {
                    var a2 = Math.random() * Math.PI * 2;
                    var s2 = 0.8 + Math.random() * 1.4;
                    spawnSpark({
                      x: s.x, y: s.y, vx: Math.cos(a2) * s2, vy: Math.sin(a2) * s2,
                      gravity: 0.07, drag: 0.94, life: 0.35 + Math.random() * 0.25,
                      size: 1.4, color: { r: 255, g: 244, b: 200 }, flicker: 0.85
                    });
                  }
                }
              });
            }
          } else if (shellType === 'ring') {
            var rc = Math.floor(48 * sc);
            var tilt = 0.55 + Math.random() * 0.32;
            for (var r = 0; r < rc; r++) {
              var ra = (Math.PI * 2 * r) / rc;
              var rsp = 3.2 * sc;
              spawnSpark({
                x: x, y: y, vx: Math.cos(ra) * rsp, vy: Math.sin(ra) * rsp * tilt,
                gravity: 0.028, drag: 0.972, life: 1.35 + Math.random() * 0.28,
                size: 2.2, color: r % 2 === 0 ? primary : secondary
              });
            }
          } else if (shellType === 'palm') {
            var branches = 7;
            for (var b = 0; b < branches; b++) {
              var ba = -Math.PI * 0.9 + (Math.PI * 0.8 * b) / (branches - 1);
              var bsp = (3.4 + Math.random() * 0.8) * sc;
              for (var p = 0; p < 7; p++) {
                var frac = 0.45 + p * 0.1;
                spawnSpark({
                  x: x, y: y, vx: Math.cos(ba) * bsp * frac, vy: Math.sin(ba) * bsp * frac,
                  gravity: 0.058, drag: 0.96, life: 1.55 + Math.random() * 0.4,
                  size: 2.4 - p * 0.16, color: primary, flicker: 0.25
                });
              }
            }
          } else if (shellType === 'crossette') {
            var xCount = 14;
            for (var xi = 0; xi < xCount; xi++) {
              var xa = (Math.PI * 2 * xi) / xCount;
              var xsp = (3.0 + Math.random() * 0.6) * sc;
              spawnSpark({
                x: x, y: y, vx: Math.cos(xa) * xsp, vy: Math.sin(xa) * xsp,
                gravity: 0.036, drag: 0.97, life: 0.62 + Math.random() * 0.12,
                size: 2.6, color: xi % 2 === 0 ? primary : secondary,
                onDeath: function (s) {
                  var baseA = Math.random() * Math.PI * 0.5;
                  for (var k = 0; k < 4; k++) {
                    var a2 = baseA + Math.PI * 0.5 * k;
                    var s2 = 2.0 + Math.random() * 0.45;
                    spawnSpark({
                      x: s.x, y: s.y, vx: Math.cos(a2) * s2, vy: Math.sin(a2) * s2,
                      gravity: 0.065, drag: 0.96, life: 0.85 + Math.random() * 0.3,
                      size: 1.9, color: s.color
                    });
                  }
                }
              });
            }
          } else if (shellType === 'sheep') {
            var warmRed = { r: 255, g: 76, b: 102 };
            var roseGold = { r: 255, g: 182, b: 162 };
            var whiteGold = { r: 255, g: 244, b: 214 };

            blendSkyGlow(warmRed, 0.36);
            towerGlow = Math.max(towerGlow, 0.72 * sc);

            var addPt = function (px, py, col, sz, lifeBase) {
              var spread = 0.062 * sc;
              spawnSpark({
                x: x, y: y,
                vx: px * spread + (Math.random() - 0.5) * 0.14,
                vy: py * spread + (Math.random() - 0.5) * 0.14,
                gravity: 0.014, drag: 0.956, terminalVy: 1.0, windFactor: 0.12,
                life: lifeBase + Math.random() * 0.65,
                size: sz + Math.random() * 0.5,
                color: col, flicker: 0.45
              });
            };

            var puffs = [
              { cx: -28, cy: -8, r: 17, n: 12 },
              { cx: -10, cy: -16, r: 19, n: 14 },
              { cx: 12, cy: -15, r: 18, n: 13 },
              { cx: 28, cy: -5, r: 15, n: 11 },
              { cx: -22, cy: 10, r: 15, n: 11 },
              { cx: 0, cy: 14, r: 16, n: 12 },
              { cx: 20, cy: 11, r: 14, n: 10 }
            ];
            puffs.forEach(function (pf, idx) {
              for (var i = 0; i < pf.n; i++) {
                var a = (Math.PI * 2 * i) / pf.n;
                var col = (i + idx) % 3 === 0 ? whiteGold : roseGold;
                addPt(pf.cx + Math.cos(a) * pf.r, pf.cy + Math.sin(a) * pf.r, col, 2.0, 2.25);
              }
            });

            var hx = 43, hy = -6;
            for (var hi = 0; hi < 20; hi++) {
              var ha = (Math.PI * 2 * hi) / 20;
              addPt(hx + Math.cos(ha) * 14, hy + Math.sin(ha) * 12, warmRed, 2.1, 2.45);
            }
            for (var ei = 0; ei < 7; ei++) {
              var et = ei / 6;
              addPt(hx - 8 - et * 10, hy - 6 + et * 12, warmRed, 1.9, 2.35);
              addPt(hx + 10 + et * 8, hy - 5 + et * 10, warmRed, 1.9, 2.35);
            }
            addPt(hx + 4, hy - 2, whiteGold, 2.6, 2.55);
            [-26, -12, 10, 24].forEach(function (lx) {
              for (var k = 0; k < 6; k++) addPt(lx, 26 + k * 4.2, roseGold, 1.85, 2.2);
            });
            for (var ti = 0; ti < 8; ti++) {
              var ta = (Math.PI * 2 * ti) / 8;
              addPt(-46 + Math.cos(ta) * 7, -4 + Math.sin(ta) * 6, whiteGold, 1.75, 2.2);
            }
          }
        }

        function triggerTierPlumes(scale) {
          var sc = scale || 1.0;
          var primary = pickColor();
          var secondary = pickColor();
          towerGlow = Math.max(towerGlow, 0.72);
          blendSkyGlow(primary, 0.28);

          tower.tiers.forEach(function (ty, idx) {
            var t = (ty - tower.topY) / tower.height;
            var halfW = (tower.topWidth + (tower.baseWidth - tower.topWidth) * t) * 0.5;
            [-1, 1].forEach(function (dir) {
              var ox = tower.cx + dir * halfW;
              for (var i = 0; i < 18; i++) {
                var a = dir === 1 ? (-0.45 + Math.random() * 0.42) : (Math.PI + 0.03 + Math.random() * 0.42);
                var sp = (2.6 + Math.random() * 2.1) * sc;
                spawnSpark({
                  x: ox, y: ty, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp - 0.55,
                  gravity: 0.052, drag: 0.96, life: 0.85 + Math.random() * 0.5,
                  size: 1.9 + Math.random() * 0.8, color: idx % 2 === 0 ? primary : secondary
                });
              }
            });
          });
        }

        function triggerBaseFountains(count) {
          var n = count || 14;
          var primary = pickColor();
          for (var i = 0; i < n; i++) {
            var dir = i % 2 === 0 ? -1 : 1;
            var ox = tower.cx + dir * (tower.baseWidth * 0.55 + Math.random() * 55);
            var a = -Math.PI * 0.5 + dir * (0.25 + Math.random() * 0.35);
            var sp = 4.2 + Math.random() * 2.4;
            spawnSpark({
              x: ox, y: tower.baseY - 4, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp,
              gravity: 0.082, drag: 0.975, life: 1.1 + Math.random() * 0.45,
              size: 1.85, color: primary
            });
          }
        }

        function spawnSideShells(type) {
          var offsetX = Math.min(width * 0.28, 220);
          var y1 = tower.topY + tower.height * (0.1 + Math.random() * 0.22);
          var y2 = tower.topY + tower.height * (0.14 + Math.random() * 0.22);
          triggerShell(type, tower.cx - offsetX, y1, 0.95);
          triggerShell(type, tower.cx + offsetX, y2, 0.95);
        }

        function triggerFinale() {
          towerGlow = 1.0;
          blendSkyGlow({ r: 255, g: 224, b: 150 }, 0.44);
          triggerTierPlumes(1.36);
          triggerBaseFountains(22);
          triggerShell('chrysanthemum', tower.cx, tower.topY + 10, 1.32);
          setTimeout(function () {
            triggerShell('sheep', tower.cx, tower.topY + tower.height * 0.14, 1.12);
          }, 260);
          setTimeout(function () {
            triggerShell('willow', tower.cx - tower.baseWidth * 1.4, tower.topY + tower.height * 0.25, 1.0);
            triggerShell('willow', tower.cx + tower.baseWidth * 1.4, tower.topY + tower.height * 0.25, 1.0);
          }, 520);
        }

        function resetSequence() {
          seqTime = 0;
          seqFlags = {};
          triggerTierPlumes(1.0);
          triggerBaseFountains(14);
        }

        function updateSequence(dt) {
          seqTime += dt;
          if (seqTime >= 1.2 && !seqFlags.s1) { seqFlags.s1 = true; triggerTierPlumes(1.12); spawnSideShells('chrysanthemum'); }
          if (seqTime >= 2.8 && !seqFlags.s2) { seqFlags.s2 = true; triggerBaseFountains(16); spawnSideShells('ring'); }
          if (seqTime >= 4.4 && !seqFlags.s3) { seqFlags.s3 = true; triggerTierPlumes(1.22); triggerShell('sheep', tower.cx, tower.topY + tower.height * 0.15, 1.08); }
          if (seqTime >= 6.4 && !seqFlags.s4) { seqFlags.s4 = true; spawnSideShells('palm'); }
          if (seqTime >= 8.0 && !seqFlags.finale) { seqFlags.finale = true; triggerFinale(); }
          if (seqTime >= 11.2 && autoLoop) { resetSequence(); }
        }

        function drawBackground() {
          ctx.globalCompositeOperation = 'source-over';
          ctx.fillStyle = 'rgba(5, 8, 20, 0.22)';
          ctx.fillRect(0, 0, width, height);

          if (skyGlow.intensity > 0.01) {
            var g = ctx.createRadialGradient(
              tower.cx, tower.topY + tower.height * 0.32, 10,
              tower.cx, tower.topY + tower.height * 0.32, Math.max(width, height) * 0.58
            );
            g.addColorStop(0, 'rgba(' + Math.round(skyGlow.r) + ',' + Math.round(skyGlow.g) + ',' + Math.round(skyGlow.b) + ',' + (skyGlow.intensity * 0.36).toFixed(3) + ')');
            g.addColorStop(1, 'rgba(5, 8, 20, 0)');
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, width, height);
          }

          stars.forEach(function (st) {
            st.phase += st.speed;
            var a = 0.22 + 0.58 * (0.5 + 0.5 * Math.sin(st.phase));
            ctx.fillStyle = 'rgba(255, 250, 235, ' + a.toFixed(3) + ')';
            ctx.beginPath();
            ctx.arc(st.x, st.y, st.r, 0, Math.PI * 2);
            ctx.fill();
          });
        }

        function drawTowerAndSkyline() {
          var cx = tower.cx, baseY = tower.baseY, topY = tower.topY, baseW = tower.baseWidth, topW = tower.topWidth;
          ctx.save();
          ctx.beginPath();
          ctx.moveTo(cx - baseW * 0.5, baseY);
          ctx.lineTo(cx - topW * 0.5, topY + 26);
          ctx.lineTo(cx - topW * 0.22, topY);
          ctx.lineTo(cx + topW * 0.22, topY);
          ctx.lineTo(cx + topW * 0.5, topY + 26);
          ctx.lineTo(cx + baseW * 0.5, baseY);
          ctx.closePath();

          var glowBoost = towerGlow * 0.4;
          var tGrad = ctx.createLinearGradient(cx - baseW * 0.5, topY, cx + baseW * 0.5, baseY);
          tGrad.addColorStop(0, 'rgba(' + Math.round(18 + skyGlow.r * glowBoost) + ',' + Math.round(24 + skyGlow.g * glowBoost) + ',' + Math.round(42 + skyGlow.b * glowBoost) + ',0.96)');
          tGrad.addColorStop(0.5, 'rgba(' + Math.round(28 + skyGlow.r * glowBoost * 1.15) + ',' + Math.round(35 + skyGlow.g * glowBoost * 1.15) + ',' + Math.round(58 + skyGlow.b * glowBoost * 1.15) + ',0.98)');
          tGrad.addColorStop(1, 'rgba(' + Math.round(14 + skyGlow.r * glowBoost) + ',' + Math.round(20 + skyGlow.g * glowBoost) + ',' + Math.round(36 + skyGlow.b * glowBoost) + ',0.96)');
          ctx.fillStyle = tGrad;
          ctx.fill();

          ctx.strokeStyle = 'rgba(' + Math.round(180 + skyGlow.r * 0.28) + ',' + Math.round(190 + skyGlow.g * 0.28) + ',' + Math.round(215 + skyGlow.b * 0.28) + ',' + (0.24 + towerGlow * 0.46).toFixed(3) + ')';
          ctx.lineWidth = 1.4;
          ctx.stroke();

          tower.windows.forEach(function (win) {
            ctx.fillStyle = 'rgba(255, 224, 150, ' + (win.a + towerGlow * 0.14).toFixed(3) + ')';
            ctx.fillRect(win.x, win.y, win.w, win.h);
          });

          skyline.forEach(function (b) {
            ctx.fillStyle = '#060913';
            ctx.fillRect(b.x, height - b.h, b.w, b.h);
            b.windows.forEach(function (w) {
              ctx.fillStyle = 'rgba(255, 226, 160, ' + w.a.toFixed(2) + ')';
              ctx.fillRect(b.x + w.x, height - b.h + w.y, 2.4, 3);
            });
          });
          ctx.restore();
        }

        function updateAndDrawParticles(dt) {
          ctx.globalCompositeOperation = 'source-over';
          for (var i = smoke.length - 1; i >= 0; i--) {
            var sm = smoke[i];
            sm.x += sm.vx; sm.y += sm.vy; sm.r += 0.26; sm.life -= dt;
            if (sm.life <= 0) { smoke.splice(i, 1); continue; }
            var sAlpha = (sm.life / sm.maxLife) * 0.11;
            var sg = ctx.createRadialGradient(sm.x, sm.y, 1, sm.x, sm.y, sm.r);
            sg.addColorStop(0, 'rgba(' + sm.color.r + ',' + sm.color.g + ',' + sm.color.b + ',' + sAlpha.toFixed(3) + ')');
            sg.addColorStop(1, 'rgba(0,0,0,0)');
            ctx.fillStyle = sg;
            ctx.beginPath();
            ctx.arc(sm.x, sm.y, sm.r, 0, Math.PI * 2);
            ctx.fill();
          }

          ctx.globalCompositeOperation = 'lighter';
          for (var j = sparks.length - 1; j >= 0; j--) {
            var sp = sparks[j];
            sp.vx = sp.vx * sp.drag + 0.008 * sp.windFactor;
            sp.vy = Math.min(sp.terminalVy, sp.vy * sp.drag + sp.gravity);
            sp.x += sp.vx; sp.y += sp.vy; sp.life -= dt;
            if (sp.life <= 0) {
              if (typeof sp.onDeath === 'function') { var cb = sp.onDeath; sp.onDeath = null; cb(sp); }
              sparks.splice(j, 1);
              continue;
            }
            var ratio = Math.max(0, sp.life / sp.maxLife);
            var flick = sp.flicker > 0 ? (1 - sp.flicker * 0.52 * Math.random()) : 1;
            var alpha = Math.min(1, ratio * 1.15) * flick;
            var r = sp.size * (0.55 + ratio * 0.55);
            var col = getBlackbodyColor(sp.color, ratio);

            ctx.fillStyle = 'rgba(' + col.r + ',' + col.g + ',' + col.b + ',' + (alpha * 0.72).toFixed(3) + ')';
            ctx.beginPath();
            ctx.arc(sp.x, sp.y, r * 1.85, 0, Math.PI * 2);
            ctx.fill();

            ctx.fillStyle = 'rgba(255, 250, 235, ' + (alpha * 0.9).toFixed(3) + ')';
            ctx.beginPath();
            ctx.arc(sp.x, sp.y, r * 0.72, 0, Math.PI * 2);
            ctx.fill();
          }
          ctx.globalCompositeOperation = 'source-over';
        }

        function animate(now) {
          var dt = Math.min(0.05, (now - lastTime) / 1000);
          lastTime = now;
          skyGlow.intensity *= 0.94;
          towerGlow *= 0.94;
          updateSequence(dt);
          drawBackground();
          drawTowerAndSkyline();
          updateAndDrawParticles(dt);
          requestAnimationFrame(animate);
        }

        function copyFallback(text) {
          var ta = document.createElement('textarea');
          ta.value = text;
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          try {
            document.execCommand('copy');
            showToast('링크가 복사되었습니다! 친구들과 공유해보세요 🎆');
          } catch (e) {
            showToast('복사에 실패했습니다. 주소를 직접 복사해주세요.');
          }
          document.body.removeChild(ta);
        }

        paletteButtons.forEach(function (btn) {
          btn.addEventListener('click', function () {
            paletteButtons.forEach(function (b) { b.classList.remove('active'); });
            btn.classList.add('active');
            currentPalette = btn.getAttribute('data-palette');
            triggerTierPlumes(1.0);
          });
        });

        shellButtons.forEach(function (btn) {
          btn.addEventListener('click', function () {
            shellButtons.forEach(function (b) { b.classList.remove('active'); });
            btn.classList.add('active');
            currentShell = btn.getAttribute('data-shell');
            triggerShell(currentShell, tower.cx, tower.topY + tower.height * 0.2, 1.0);
          });
        });

        replayBtn.addEventListener('click', resetSequence);
        autoLoopBtn.addEventListener('click', function () {
          autoLoop = !autoLoop;
          autoLoopBtn.classList.toggle('active', autoLoop);
        });
        finaleBtn.addEventListener('click', triggerFinale);

        promoBadge.addEventListener('click', openModal);
        promoBadge.addEventListener('keydown', function (e) {
          if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openModal(); }
        });
        modalCancelBtn.addEventListener('click', closeModal);
        modalApplyBtn.addEventListener('click', function () { setCustomName(nameInput.value, true); closeModal(); });
        nameInput.addEventListener('keydown', function (e) {
          if (e.key === 'Enter') { setCustomName(nameInput.value, true); closeModal(); }
          else if (e.key === 'Escape') { closeModal(); }
        });
        nameModal.addEventListener('click', function (e) { if (e.target === nameModal) closeModal(); });

        shareBtn.addEventListener('click', function () {
          var msg = currentName + '님의 2027 정미년 롯데월드타워 불꽃쇼!';
          var urlStr = window.location.href;
          try {
            var u = new URL(window.location.href);
            u.searchParams.set('name', currentName);
            urlStr = u.toString();
          } catch (e) {}

          if (navigator.share) {
            navigator.share({ title: msg, text: msg + ' 🎆🐑', url: urlStr }).catch(function () {});
            return;
          }
          var combined = msg + ' 🎆🐑\n' + urlStr;
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(combined).then(function () {
              showToast('링크가 복사되었습니다! 친구들과 공유해보세요 🎆');
            }).catch(function () { copyFallback(combined); });
          } else {
            copyFallback(combined);
          }
        });

        canvas.addEventListener('pointerdown', function (e) {
          var rect = canvas.getBoundingClientRect();
          triggerShell(currentShell, e.clientX - rect.left, e.clientY - rect.top, 1.05);
        });

        window.addEventListener('resize', resize);

        currentName = loadInitialName();
        badgeNameText.textContent = currentName;
        resize();
        ctx.fillStyle = '#050814';
        ctx.fillRect(0, 0, width, height);
        resetSequence();
        requestAnimationFrame(animate);
      }

      if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initApp);
      else initApp();
    })();
  </script>
</body>
</html>