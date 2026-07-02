<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Precision Stopwatch — A professional stopwatch web app with lap tracking, best/worst analysis, and smooth animations." />
  <title>Precision Stopwatch — SkillCraft Task 02</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <div class="app-bg">
    <div class="bg-orb bg-orb-1"></div>
    <div class="bg-orb bg-orb-2"></div>
  </div>

  <main class="app-shell">

    <header class="app-header">
      <div class="app-brand">
        <span class="brand-icon">⏱</span>
        <h1 class="brand-title">Precision Stopwatch</h1>
      </div>
      <p class="app-subtitle">Track every millisecond with precision</p>
    </header>

    <!-- TIME DISPLAY -->
    <section class="timer-section" aria-label="Stopwatch timer display">
      <div class="ring-container" id="ring-container" aria-hidden="true">
        <svg class="ring-svg" viewBox="0 0 260 260" fill="none" aria-hidden="true">
          <!-- Track -->
          <circle class="ring-track" cx="130" cy="130" r="118" />
          <!-- Progress arc -->
          <circle class="ring-progress" id="ring-progress" cx="130" cy="130" r="118"
            stroke-dasharray="741.4"
            stroke-dashoffset="741.4" />
          <!-- Tick marks -->
          <g class="ring-ticks" id="ring-ticks"></g>
        </svg>

        <div class="ring-inner">
          <div class="time-display" id="time-display" role="timer" aria-label="Elapsed time" aria-live="off">
            <span class="time-hms" id="time-hms">00:00</span><span class="time-ms" id="time-ms">.000</span>
          </div>
          <div class="time-label" id="status-label" aria-live="polite">Ready</div>
        </div>
      </div>
    </section>

    <!-- CONTROLS -->
    <section class="controls-section" aria-label="Stopwatch controls">
      <button class="ctrl-btn btn-secondary-ctrl" id="btn-reset" aria-label="Reset stopwatch" disabled>
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 .49-3.51"/></svg>
        Reset
      </button>

      <button class="ctrl-btn btn-primary-ctrl" id="btn-start-stop" aria-label="Start stopwatch">
        <svg class="btn-icon-play" width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><polygon points="5 3 19 12 5 21 5 3"/></svg>
        <svg class="btn-icon-pause" width="22" height="22" viewBox="0 0 24 24" fill="currentColor" style="display:none"><rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/></svg>
        <span id="btn-start-label">Start</span>
      </button>

      <button class="ctrl-btn btn-secondary-ctrl" id="btn-lap" aria-label="Record lap time" disabled>
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
        Lap
      </button>
    </section>

    <!-- LAP SECTION -->
    <section class="laps-section" aria-label="Lap times">
      <div class="laps-header" id="laps-header" hidden>
        <div class="lap-col-head">#</div>
        <div class="lap-col-head">Lap Time</div>
        <div class="lap-col-head">Total Time</div>
        <div class="lap-col-head">Δ from Best</div>
      </div>

      <div class="laps-list" id="laps-list" role="list" aria-label="Recorded lap times">
        <div class="laps-empty" id="laps-empty" aria-live="polite">
          <span class="empty-icon">🏁</span>
          <span>Lap times will appear here</span>
        </div>
      </div>

      <!-- Summary stats (shown when ≥2 laps) -->
      <div class="laps-summary" id="laps-summary" hidden>
        <div class="summary-card" id="sum-best">
          <div class="sum-label">🏆 Best Lap</div>
          <div class="sum-value" id="sum-best-val">—</div>
        </div>
        <div class="summary-card" id="sum-worst">
          <div class="sum-label">🐢 Slowest Lap</div>
          <div class="sum-value" id="sum-worst-val">—</div>
        </div>
        <div class="summary-card">
          <div class="sum-label">📊 Average Lap</div>
          <div class="sum-value" id="sum-avg-val">—</div>
        </div>
      </div>
    </section>

  </main>

  <script src="app.js"></script>
</body>
</html>
