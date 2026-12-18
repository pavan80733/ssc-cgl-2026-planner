[index.html](https://github.com/user-attachments/files/36548309/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>SSC CGL 2026 Smart Planner — Tier 1 &amp; Tier 2</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      --font-sans: 'Inter', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    body {
      font-family: var(--font-sans);
      background:
        radial-gradient(circle at 0% 0%, rgba(124, 58, 237, 0.13), transparent 38%),
        radial-gradient(circle at 100% 4%, rgba(236, 72, 153, 0.11), transparent 36%),
        radial-gradient(circle at 85% 65%, rgba(16, 185, 129, 0.10), transparent 40%),
        radial-gradient(circle at 10% 85%, rgba(245, 158, 11, 0.09), transparent 38%),
        #f8fafc;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }
    .hero-header {
      background: linear-gradient(125deg, #1e1b4b 0%, #4338ca 38%, #7c3aed 72%, #c026d3 100%);
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(226, 232, 240, 0.9);
      border-radius: 20px;
      box-shadow: 0 8px 24px -8px rgba(79, 70, 229, 0.09), 0 2px 6px -2px rgba(15, 23, 42, 0.04);
      transition: box-shadow 0.2s ease, transform 0.2s ease, border-color 0.2s ease;
    }
    .kpi-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 14px 30px -8px rgba(124, 58, 237, 0.18);
    }
    .tab-btn {
      transition: all 0.2s ease;
    }
    .tab-btn.active {
      color: #ffffff !important;
      box-shadow: 0 6px 16px -3px rgba(15, 23, 42, 0.35);
      transform: translateY(-1px);
    }
    .tab-btn[data-tab="dashboard"].active { background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%); }
    .tab-btn[data-tab="cbt"].active { background: linear-gradient(135deg, #0d9488 0%, #10b981 100%); }
    .tab-btn[data-tab="syllabus"].active { background: linear-gradient(135deg, #9333ea 0%, #ec4899 100%); }
    .tab-btn[data-tab="habits"].active { background: linear-gradient(135deg, #f97316 0%, #f43f5e 100%); }
    .tab-btn[data-tab="practice"].active { background: linear-gradient(135deg, #059669 0%, #06b6d4 100%); }
    .tab-btn[data-tab="errors"].active { background: linear-gradient(135deg, #e11d48 0%, #db2777 100%); }
    .tab-btn[data-tab="roadmaps"].active { background: linear-gradient(135deg, #2563eb 0%, #0ea5e9 100%); }
    .mobile-nav-btn {
      transition: all 0.16s ease;
    }
    .mobile-nav-btn.active {
      color: #6d28d9;
      background: linear-gradient(135deg, #ede9fe 0%, #fce7f3 100%);
    }
    .habit-cell {
      width: 28px;
      height: 28px;
      min-width: 28px;
      transition: transform 0.12s ease, background-color 0.15s ease;
    }
    .habit-cell:active {
      transform: scale(0.92);
    }
    .fc-stage {
      perspective: 1100px;
    }
    .fc-card-anim {
      transform-style: preserve-3d;
      will-change: transform;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }
    .fc-card-anim:hover {
      transform: translateY(-2px);
      box-shadow: 0 16px 32px -10px rgba(124, 58, 237, 0.22);
    }
    .fc-flip-out {
      transition: transform 0.14s cubic-bezier(0.55, 0.06, 0.68, 0.19) !important;
      transform: rotateY(90deg) scale(0.97) !important;
    }
    .fc-flip-prep {
      transition: none !important;
      transform: rotateY(-90deg) scale(0.97) !important;
    }
    .fc-flip-in {
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1) !important;
      transform: rotateY(0deg) scale(1) !important;
    }
    .fc-back-font {
      font-family: 'Lora', Georgia, 'Cambria', 'Times New Roman', serif;
      letter-spacing: 0.01em;
      line-height: 1.65;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Roadmap Quest Map & Celebration FX */
    @keyframes rmPulseRing {
      0% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(99, 102, 241, 0); }
      100% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0); }
    }
    .rm-node-active { animation: rmPulseRing 2s infinite; }
    @keyframes rmConfettiFall {
      0% { opacity: 1; transform: translate(0, 0) rotate(0deg) scale(1); }
      100% { opacity: 0; transform: translate(var(--dx, 40px), var(--dy, -90px)) rotate(360deg) scale(0.4); }
    }
    .rm-confetti-dot {
      position: fixed;
      width: 8px;
      height: 8px;
      border-radius: 2px;
      pointer-events: none;
      z-index: 9999;
      animation: rmConfettiFall 0.85s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen antialiased pb-24 md:pb-8">
  <!-- Top App Bar (Adaptive Mobile + Desktop) -->
  <header class="sticky top-0 z-30 hero-header text-white border-b border-indigo-900/60 shadow-lg">
    <div class="max-w-7xl mx-auto px-3.5 sm:px-6 py-3 flex items-center justify-between gap-2.5">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-indigo-500 to-violet-600 flex items-center justify-center shrink-0 shadow-md ring-2 ring-white/15">
          <i data-lucide="target" class="w-5 h-5 text-white"></i>
        </div>
        <div class="min-w-0">
          <h1 class="text-sm sm:text-lg font-extrabold tracking-tight truncate">SSC CGL 2026 Smart Planner</h1>
          <p class="text-[11px] sm:text-xs text-indigo-200/90 truncate">Tier 1 &amp; Tier 2 • AIR 1 System • 90% Gate</p>
        </div>
      </div>

      <!-- Desktop Toolbar -->
      <div class="hidden md:flex items-center gap-2">
        <div class="flex items-center gap-2 bg-white/15 backdrop-blur-md border border-white/20 rounded-xl px-3 py-1.5 text-xs shadow-sm">
          <i data-lucide="calendar-clock" class="w-4 h-4 text-amber-300"></i>
          <input id="targetDateInput" type="date" class="bg-transparent text-white font-semibold focus:outline-none cursor-pointer" />
          <span id="daysRemainingBadge" class="px-2 py-0.5 rounded-full bg-amber-300 text-slate-950 font-extrabold">-- d</span>
        </div>
        <button id="autoSyncNowBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-gradient-to-r from-amber-400 to-orange-400 hover:from-amber-300 hover:to-orange-300 text-xs font-extrabold text-slate-950 shadow-sm transition" title="Pull latest rows from Google Sheets">
          <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>
          <span id="liveSyncBadge">Auto-Sync</span>
        </button>
        <div class="flex items-center gap-1 bg-slate-950/25 border border-white/15 rounded-xl p-1">
          <button id="openSyncModalBtn" type="button" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg hover:bg-white/15 text-[11px] font-semibold text-white/90 transition" title="Sheet Sync Settings">
            <i data-lucide="settings-2" class="w-3.5 h-3.5 text-sky-200"></i>
            <span class="hidden xl:inline">Sheet Sync</span>
          </button>
          <button id="exportBtn" type="button" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg hover:bg-white/15 text-[11px] font-semibold text-white/90 transition" title="Backup JSON">
            <i data-lucide="download" class="w-3.5 h-3.5 text-emerald-200"></i>
            <span class="hidden xl:inline">Backup</span>
          </button>
          <label for="importInput" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg hover:bg-white/15 text-[11px] font-semibold text-white/90 cursor-pointer transition" title="Restore JSON">
            <i data-lucide="upload" class="w-3.5 h-3.5 text-violet-200"></i>
            <span class="hidden xl:inline">Restore</span>
            <input id="importInput" type="file" accept=".json" class="hidden" />
          </label>
          <button id="openResetModalBtn" type="button" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg hover:bg-rose-500/35 text-[11px] font-semibold text-rose-200 transition" title="Reset Data">
            <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
          </button>
        </div>
      </div>

      <!-- Mobile Compact Actions -->
      <div class="flex md:hidden items-center gap-1.5 shrink-0">
        <span id="mobileDaysBadge" class="px-2.5 py-1 rounded-full bg-amber-400/20 text-amber-200 text-[11px] font-extrabold">-- d</span>
        <button id="mobileMenuToggleBtn" type="button" class="p-2 rounded-xl bg-white/10 border border-white/15 text-white" aria-label="Open tools menu">
          <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Collapsible Tools Drawer -->
    <div id="mobileToolsDrawer" class="hidden md:hidden px-3.5 pb-3 pt-1 border-t border-white/10 space-y-2.5 bg-slate-950/50">
      <div class="flex items-center justify-between gap-2 bg-white/10 rounded-xl px-3 py-2 text-xs">
        <span class="text-indigo-200 font-semibold">Exam Target Date</span>
        <input id="mobileTargetDateInput" type="date" class="bg-transparent text-white font-bold focus:outline-none" />
      </div>
      <div class="grid grid-cols-2 gap-2 text-xs">
        <button id="mobileSyncBtn" type="button" class="flex items-center justify-center gap-1.5 py-2.5 rounded-xl bg-indigo-500 text-white font-bold">
          <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i> Sync Sheet Now
        </button>
        <button id="mobileExportBtn" type="button" class="flex items-center justify-center gap-1.5 py-2.5 rounded-xl bg-white/10 text-white font-semibold border border-white/15">
          <i data-lucide="download" class="w-3.5 h-3.5"></i> Backup JSON
        </button>
        <button id="mobileImportBtn" type="button" class="flex items-center justify-center gap-1.5 py-2.5 rounded-xl bg-white/10 text-white font-semibold border border-white/15">
          <i data-lucide="upload" class="w-3.5 h-3.5"></i> Restore JSON
        </button>
        <button id="mobileResetBtn" type="button" class="flex items-center justify-center gap-1.5 py-2.5 rounded-xl bg-rose-500/25 text-rose-200 font-semibold border border-rose-400/30">
          <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> Reset Sync
        </button>
      </div>
    </div>

    <!-- Desktop Navigation Tabs -->
    <div class="hidden md:block bg-slate-950/30 backdrop-blur-md border-t border-white/15">
      <div class="max-w-7xl mx-auto px-6 py-2 flex items-center justify-between gap-1.5 overflow-x-auto no-scrollbar" id="navTabs">
        <button type="button" data-tab="dashboard" class="tab-btn active shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-white/85 hover:text-white hover:bg-white/15">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i> Command Center
        </button>
        <button type="button" data-tab="cbt" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-emerald-200 hover:text-white hover:bg-white/15">
          <i data-lucide="monitor-check" class="w-4 h-4"></i> CBT Tests
        </button>
        <button type="button" data-tab="syllabus" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-fuchsia-200 hover:text-white hover:bg-white/15">
          <i data-lucide="book-open-check" class="w-4 h-4"></i> Syllabus (166)
        </button>
        <button type="button" data-tab="habits" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-amber-200 hover:text-white hover:bg-white/15">
          <i data-lucide="flame" class="w-4 h-4"></i> Routine &amp; Habits
        </button>
        <button type="button" data-tab="practice" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-cyan-200 hover:text-white hover:bg-white/15">
          <i data-lucide="shield-check" class="w-4 h-4"></i> 90% Gate Log
        </button>
        <button type="button" data-tab="errors" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-rose-200 hover:text-white hover:bg-white/15">
          <i data-lucide="layers" class="w-4 h-4"></i> AIR 1 Error Log
        </button>
        <button type="button" data-tab="roadmaps" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-sky-200 hover:text-white hover:bg-white/15">
          <i data-lucide="map" class="w-4 h-4"></i> Roadmaps &amp; Calc
        </button>
        <button type="button" data-tab="typing" class="tab-btn shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs lg:text-sm font-bold text-amber-200 hover:text-white hover:bg-white/15">
          <i data-lucide="keyboard" class="w-4 h-4"></i> Typing &amp; DEST
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-3.5 sm:px-6 py-4 sm:py-6 space-y-5 sm:space-y-6">
    <!-- TAB 1: COMMAND CENTER -->
    <section id="view-dashboard" class="space-y-5 sm:space-y-6">
      <!-- Quick-Launch Action Strip -->
      <div class="rounded-2xl bg-gradient-to-r from-indigo-600 via-fuchsia-600 to-amber-500 text-white p-5 sm:p-6 shadow-lg flex flex-col sm:flex-row sm:items-center justify-between gap-4 ring-1 ring-white/20">
        <div class="min-w-0">
          <div id="bannerEyebrow" class="text-[11px] font-bold uppercase tracking-wider text-indigo-100">Today's Command Brief</div>
          <h2 id="bannerTitle" class="text-base sm:text-lg font-extrabold mt-0.5">Loading next milestone...</h2>
          <p id="bannerSub" class="text-xs text-indigo-100/95 mt-0.5">Checking pending CBT tests &amp; active error cards...</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 shrink-0">
          <button type="button" data-jump-tab="cbt" class="jump-tab-btn inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-emerald-400 text-slate-950 hover:bg-emerald-300 text-xs font-extrabold shadow-sm">
            <i data-lucide="monitor-check" class="w-3.5 h-3.5"></i> <span id="bannerCbtBtnText">Start CBT</span>
          </button>
          <button id="openPocketRevBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-amber-300 text-slate-950 hover:bg-amber-200 text-xs font-extrabold shadow-sm">
            <i data-lucide="zap" class="w-3.5 h-3.5"></i> 5-Min Pocket Rev
          </button>
          <button type="button" data-jump-tab="errors" class="jump-tab-btn inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white text-indigo-900 hover:bg-indigo-50 text-xs font-extrabold shadow-sm">
            <i data-lucide="layers" class="w-3.5 h-3.5"></i> Study Flashcards
          </button>
          <button type="button" data-jump-tab="practice" class="jump-tab-btn inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white border border-white/25 text-xs font-extrabold">
            <i data-lucide="plus" class="w-3.5 h-3.5"></i> Log Maths Sheet
          </button>
        </div>
      </div>

      <!-- Live Daily Autopilot (Auto Clock + Active Week + Auto-Sync) -->
      <div id="autopilotCard" class="glass-card p-4 sm:p-5 border border-indigo-200/70 bg-gradient-to-br from-white via-indigo-50/30 to-amber-50/20">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-200/70">
          <div class="flex items-center gap-2">
            <span class="inline-flex h-2.5 w-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
            <h3 class="text-sm font-extrabold text-slate-900">Live Autopilot</h3>
            <span id="autopilotClockBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-900 text-white">--:--</span>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="autopilotStatusPill" class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800">Checking schedule...</span>
            <button type="button" id="autopilotOpenWeekBtn" class="text-[11px] font-extrabold px-2.5 py-1 rounded-lg bg-indigo-600 text-white hover:bg-indigo-700 transition">Open Active Week →</button>
          </div>
        </div>
        <div id="autopilotSlots" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 mt-3"></div>
        <div id="autopilotWeekBar" class="mt-3 pt-2.5 border-t border-slate-200/70 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600"></div>
      </div>



      <!-- Cross-System Live Pulse Strip (All 11 Data Stores Linked) -->
      <div id="dashPulseWrap" class="space-y-2.5">
        <div id="dashPulseStrip" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5"></div>
        <div class="flex flex-wrap items-center justify-between gap-2 px-3.5 py-2.5 rounded-2xl bg-white border border-slate-200 shadow-xs text-xs">
          <div id="dashSmartNext" class="font-semibold text-slate-700 min-w-0">Scanning your weakest due priority...</div>
          <div class="flex items-center gap-2 shrink-0">
            <button type="button" id="dashSmartNextBtn" class="px-3 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-extrabold transition">Go →</button>
            <button type="button" id="dashBackupNudgeBtn" class="hidden px-2.5 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 border border-amber-300 text-[11px] font-extrabold transition">Backup JSON</button>
          </div>
        </div>
      </div>      <!-- KPI Row -->
      <div class="grid grid-cols-2 lg:grid-cols-5 gap-3 sm:gap-4" id="dashboardKpis"></div>

      <!-- Charts Row -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-7 glass-card p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h3 class="text-sm font-extrabold text-slate-900">Practice Accuracy Trend vs. 90% Mastery Gate</h3>
              <p class="text-xs text-slate-500">Latest 16 logged runs (Paper Maths + CBT %)</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <div id="trendModeBtns" class="inline-flex rounded-xl bg-slate-100 p-0.5 border border-slate-200 text-[11px] font-bold">
                <button type="button" data-trend-mode="All" class="trend-mode-btn px-2.5 py-1 rounded-lg bg-indigo-600 text-white shadow-2xs">All</button>
                <button type="button" data-trend-mode="CBT" class="trend-mode-btn px-2.5 py-1 rounded-lg text-slate-600 hover:text-slate-900">CBT</button>
                <button type="button" data-trend-mode="Paper Maths" class="trend-mode-btn px-2.5 py-1 rounded-lg text-slate-600 hover:text-slate-900">Paper Maths</button>
              </div>
              <span class="text-xs font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-1 rounded-full">Gate: 90%</span>
            </div>
          </div>
          <div class="relative h-64 sm:h-72">
            <canvas id="trendChart"></canvas>
          </div>
        </div>
        <div class="lg:col-span-5 glass-card p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h3 class="text-sm font-extrabold text-slate-900">Subject-Wise Syllabus Mastery</h3>
              <p class="text-xs text-slate-500">166 topics (Quant 6 stages • Others 4 stages)</p>
            </div>
          </div>
          <div class="relative h-64 sm:h-72">
            <canvas id="syllabusChart"></canvas>
          </div>
        </div>
      </div>

      <!-- AIR 1 Tier 2 Score Targets -->
      <div class="glass-card p-4 sm:p-5 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
              <i data-lucide="trophy" class="w-4 h-4 text-amber-500"></i>
              AIR 1 Tier 2 Score Targets
            </h2>
            <span class="text-xs font-extrabold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 shrink-0">368–375+ / 390</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs">
              <thead>
                <tr class="border-b border-slate-200 text-slate-500">
                  <th class="py-2 pr-2 font-semibold">Module</th>
                  <th class="py-2 px-2 font-semibold text-right">Max</th>
                  <th class="py-2 px-2 font-semibold text-right">AIR 1</th>
                  <th class="py-2 pl-2 font-semibold">Key Rule</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr>
                  <td class="py-2.5 pr-2 font-bold text-slate-800">Maths</td>
                  <td class="py-2.5 px-2 text-right text-slate-600">90</td>
                  <td class="py-2.5 px-2 text-right font-extrabold text-indigo-700">87–90</td>
                  <td class="py-2.5 pl-2 text-slate-600">0 conceptual errors; 100% calc acc</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-2 font-bold text-slate-800">Reasoning</td>
                  <td class="py-2.5 px-2 text-right text-slate-600">90</td>
                  <td class="py-2.5 px-2 text-right font-extrabold text-sky-700">87–90</td>
                  <td class="py-2.5 pl-2 text-slate-600">&lt;18 min speed; target 30/30</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-2 font-bold text-slate-800">English</td>
                  <td class="py-2.5 px-2 text-right text-slate-600">135</td>
                  <td class="py-2.5 px-2 text-right font-extrabold text-emerald-700">130–135</td>
                  <td class="py-2.5 pl-2 text-slate-600">Zero Vocab/Grammar ambiguity</td>
                </tr>
                <tr>
                  <td class="py-2.5 pr-2 font-bold text-slate-800">GK / GA</td>
                  <td class="py-2.5 px-2 text-right text-slate-600">75</td>
                  <td class="py-2.5 px-2 text-right font-extrabold text-amber-700">60–65+</td>
                  <td class="py-2.5 pl-2 text-slate-600">NCERT + Static + Current Affairs</td>
                </tr>
                <tr class="bg-indigo-50/70 font-bold">
                  <td class="py-2.5 pr-2 text-slate-900 rounded-l-lg pl-2">Total Merit</td>
                  <td class="py-2.5 px-2 text-right text-slate-900">390</td>
                  <td class="py-2.5 px-2 text-right text-emerald-700">368–375+</td>
                  <td class="py-2.5 pl-2 text-slate-700 rounded-r-lg">AIR &lt;1000 floor: 340+</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="pt-2 text-xs text-slate-500 flex items-center justify-between border-t border-slate-100">
            <span>Standalone Friend Edition · 100% Local Browser Storage</span>
            <span>Day 1 Clean Start</span>
          </div>
        </div>
    </section>

    <!-- TAB 2: ROUTINE & HABITS -->
    <section id="view-habits" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Sprint Timer -->
        <div class="lg:col-span-4 glass-card p-4 sm:p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
              <i data-lucide="timer" class="w-4 h-4 text-indigo-600"></i>
              Maths &amp; Calc Timer
            </h2>
            <span id="timerStatusBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600">Ready</span>
          </div>
          <div class="text-center py-5 bg-gradient-to-br from-slate-900 to-indigo-950 rounded-2xl text-white shadow-inner">
            <div id="timerDisplay" class="text-4xl sm:text-5xl font-extrabold tracking-wider font-mono">20:00</div>
            <div id="timerLabel" class="text-xs text-indigo-200 mt-1.5">Calc Booster / Paper Maths Drill</div>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" data-preset-min="15" data-preset-label="Calc Booster (15m Target)" class="timer-preset-btn py-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-900 text-xs font-bold border border-amber-200">15m Calc</button>
            <button type="button" data-preset-min="20" data-preset-label="50-PYQ Blind Sprint (20m)" class="timer-preset-btn py-2 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-900 text-xs font-bold border border-indigo-200">20m PYQ</button>
            <button type="button" data-preset-min="45" data-preset-label="Maths Deep Block (45m)" class="timer-preset-btn py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-900 text-xs font-bold border border-emerald-200">45m Maths</button>
          </div>
          <div class="flex items-center gap-2">
            <button id="timerStartBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold shadow-sm">Start</button>
            <button id="timerPauseBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold">Pause</button>
            <button id="timerResetBtn" type="button" class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">Reset</button>
          </div>
        </div>

        <!-- Monthly Habit Summary + Quick Mobile Check-In -->
        <div class="lg:col-span-8 glass-card p-4 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-extrabold text-slate-900">Dec 2026 Habit Consistency</h2>
              <p class="text-xs text-slate-500">Tap any habit below for today or use the 31-day consistency matrix.</p>
            </div>
            <button id="markTodayBtn" type="button" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-sm">Toggle All Today</button>
          </div>
          <div id="habitStatsRow" class="grid grid-cols-2 sm:grid-cols-4 gap-3"></div>
          <div id="weeklyHabitBars" class="grid grid-cols-2 sm:grid-cols-5 gap-2.5"></div>
          <!-- Mobile-Friendly Today Quick Check-In -->
          <div class="space-y-2 pt-1">
            <div class="text-xs font-bold text-slate-700">Today's 9 Habits — Quick Tap</div>
            <div id="todayHabitsQuickGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2"></div>
          </div>
        </div>
      </div>

      <!-- 9-Habit Interactive 31-Day Matrix -->
      <div class="glass-card p-4 sm:p-5 overflow-x-auto">
        <div class="text-xs font-bold text-slate-600 mb-2">Full Dec 2026 Matrix (Scroll horizontally on mobile)</div>
        <table class="w-full text-xs border-collapse" id="habitTable"></table>
      </div>
    </section>

    <!-- TAB 3: 90% GATE PRACTICE LOG -->
    <section id="view-practice" class="hidden space-y-5">
      <div class="glass-card p-4 sm:p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">90% Mastery Gate Practice Sheet Log</h2>
            <p class="text-xs text-slate-500">Strict Rule: Any sheet scoring <strong>&lt;90%</strong> stays locked in <strong>Re-Drill</strong> until passed blind.</p>
          </div>
          <button id="togglePracticeFormBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-sm">
            <i data-lucide="plus" class="w-4 h-4"></i> Log Practice Sheet
          </button>
        </div>

        <!-- Add Sheet Form (Collapsible) -->
        <form id="addPracticeForm" class="hidden p-4 rounded-2xl bg-slate-50 border border-slate-200 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
          <div>
            <label class="block font-bold text-slate-700 mb-1">Date</label>
            <input id="pfDate" type="date" required class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Subject</label>
            <select id="pfSubject" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white">
              <option value="Quant">Quant</option>
              <option value="Reasoning">Reasoning</option>
              <option value="English">English</option>
              <option value="General Awareness">General Awareness</option>
              <option value="Computer & DEST">Computer &amp; DEST</option>
            </select>
          </div>
          <div class="sm:col-span-2">
            <label class="block font-bold text-slate-700 mb-1">Day Practice Topic</label>
            <input id="pfTopic" type="text" required placeholder="e.g., Verbs Basic Blind Test (50 PYQs)" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Correct</label>
            <input id="pfCorrect" type="number" min="0" required placeholder="46" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Total Questions</label>
            <input id="pfTotal" type="number" min="1" value="50" required class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Time Taken</label>
            <input id="pfTime" type="text" placeholder="20 mins" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Key Takeaway / Leak</label>
            <input id="pfTakeaway" type="text" placeholder="Main mistake pattern or win" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div class="sm:col-span-2 lg:col-span-4 flex justify-end gap-2 pt-1">
            <button id="cancelPracticeFormBtn" type="button" class="px-3.5 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold">Cancel</button>
            <button type="submit" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold">Save &amp; Evaluate 90% Gate</button>
          </div>
        </form>

        <!-- Filters -->
        <div class="flex flex-wrap items-center gap-2">
          <select id="practiceSubjectFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="All">All Subjects</option>
            <option value="Quant">Quant</option>
            <option value="Reasoning">Reasoning</option>
            <option value="English">English</option>
            <option value="General Awareness">General Awareness</option>
          </select>
          <select id="practiceGateFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="All">All Gate Statuses</option>
            <option value="Mastered">Mastered (≥90%)</option>
            <option value="Re-Drill">Re-Drill (&lt;90%)</option>
          </select>
          <select id="practiceModeFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="All">All Modes (Paper + CBT)</option>
            <option value="CBT">CBT Only</option>
            <option value="Paper Maths">Paper Maths Only</option>
          </select>
          <span id="practiceCountBadge" class="ml-auto text-xs font-bold text-slate-500"></span>
        </div>

        <!-- Mobile Card List -->
        <div id="practiceMobileCards" class="md:hidden space-y-2.5"></div>

        <!-- Desktop Table -->
        <div class="hidden md:block overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead>
              <tr class="border-b border-slate-200 bg-slate-50 text-slate-600">
                <th class="py-2.5 px-3 font-semibold">Date</th>
                <th class="py-2.5 px-3 font-semibold">Subject</th>
                <th class="py-2.5 px-3 font-semibold">Day Practice Topic</th>
                <th class="py-2.5 px-3 font-semibold text-right">Score</th>
                <th class="py-2.5 px-3 font-semibold text-right">%</th>
                <th class="py-2.5 px-3 font-semibold">Time</th>
                <th class="py-2.5 px-3 font-semibold">90% Gate</th>
                <th class="py-2.5 px-3 font-semibold">Key Takeaway</th>
              </tr>
            </thead>
            <tbody id="practiceTableBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- TAB 4: ROADMAPS & CALC LADDER -->
    <section id="view-roadmaps" class="hidden space-y-6">
      <!-- 6-Month Quant & GK/GS Quest Roadmap (Campaign Command) -->
      <div class="space-y-4">
        <!-- Dark Hero Campaign Command Banner -->
        <div class="rounded-3xl p-4 sm:p-6 bg-gradient-to-br from-slate-900 via-indigo-950 to-slate-900 text-white shadow-xl border border-indigo-500/20 space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div class="space-y-1">
              <div class="flex items-center gap-2 flex-wrap">
                <span id="rmRankBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-amber-400 text-slate-950 tracking-wide">⚡ RECRUIT</span>
                <span id="rmPaceBadge" class="text-[11px] font-extrabold text-emerald-300 bg-emerald-500/20 border border-emerald-400/30 px-2.5 py-0.5 rounded-full">On Track</span>
                <span id="rmDaysLeftBadge" class="text-[11px] font-bold text-indigo-200 bg-white/10 px-2.5 py-0.5 rounded-full">181d to Jun 17</span>
              </div>
              <h2 class="text-lg sm:text-xl font-extrabold tracking-tight flex items-center gap-2">
                <i data-lucide="map" class="w-5 h-5 text-amber-400"></i>
                SSC CGL 2026 Battle Map — Quant &amp; GK/GS
              </h2>
              <p class="text-[11px] text-indigo-200/90">Clear 24 weekly missions &amp; 6 monthly Boss Gates (Dec 17 – Jun 17). Reasoning, English &amp; Computer/DEST self-managed.</p>
            </div>
            <div class="grid grid-cols-3 gap-2 text-center shrink-0">
              <div class="px-3 py-2 rounded-2xl bg-white/10 border border-white/10">
                <div id="rmWeekCountBadge" class="text-sm font-extrabold text-white">0 / 24 Weeks</div>
                <div class="text-[10px] text-indigo-200">Missions</div>
              </div>
              <div class="px-3 py-2 rounded-2xl bg-white/10 border border-white/10">
                <div id="roadmapProgressText" class="text-sm font-extrabold text-emerald-300">0 / 6 Done</div>
                <div class="text-[10px] text-indigo-200">Boss Gates</div>
              </div>
              <div class="px-3 py-2 rounded-2xl bg-amber-400/15 border border-amber-400/30">
                <div id="rmXpValue" class="text-sm font-extrabold text-amber-300">0 XP</div>
                <div class="text-[10px] text-amber-200/80">Next Rank</div>
              </div>
            </div>
          </div>

          <!-- XP Progress Bar -->
          <div class="space-y-1.5">
            <div class="flex items-center justify-between text-[11px]">
              <span id="rmXpCaption" class="font-bold text-indigo-200">0 / 1,000 XP to Inspector Trainee</span>
              <span class="text-amber-300 font-bold">+250 XP/week · +500 XP/boss · +100 XP/score stamp</span>
            </div>
            <div class="w-full bg-white/15 rounded-full h-3 overflow-hidden">
              <div id="roadmapProgressBar" class="bg-gradient-to-r from-amber-400 via-emerald-400 to-cyan-400 h-3 rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>

          <!-- Interactive 6-Milestone Quest Map Track -->
          <div class="pt-1 overflow-x-auto">
            <div id="rmQuestTrack" class="flex items-center justify-between min-w-[540px] gap-1 px-1 py-2"></div>
          </div>
        </div>

        <!-- View Switcher Bar -->
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div id="rmViewBar" class="inline-flex p-1 rounded-2xl bg-slate-200/80 gap-1">
            <button type="button" data-rm-view="cards" class="rm-view-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-white text-indigo-700 shadow-sm transition">🗺 Quest Cards</button>
            <button type="button" data-rm-view="timeline" class="rm-view-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">🕒 24-Week Timeline</button>
            <button type="button" data-rm-view="mission" class="rm-view-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">🎯 Active Mission</button>
          </div>
          <span class="text-[11px] font-semibold text-slate-500">Tap any milestone above to jump straight to that month</span>
        </div>

        <!-- Dynamic Roadmap Container -->
        <div id="roadmapList" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>
      </div>

      <!-- Calculation Booster Fraction Ladder -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-7 glass-card p-4 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
                <i data-lucide="zap" class="w-4 h-4 text-amber-500"></i>
                Calc Booster — Stage 1 Unit Fractions (1/2 to 1/30)
              </h2>
              <p class="text-xs text-slate-500">Tap each fraction once you recall it in &lt;2 seconds. Stage 2 unlocks at 90% (27/29).</p>
            </div>
            <span id="stage1Badge" class="text-xs font-extrabold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800">0 / 29</span>
          </div>
          <div id="fractionGrid" class="grid grid-cols-3 sm:grid-cols-5 md:grid-cols-6 gap-2"></div>
        </div>

        <div class="lg:col-span-5 space-y-5">
          <!-- Calc Lab v2 Multi-Mode Speed Quizzer -->
          <div id="calcLabCard" class="glass-card p-4 sm:p-5 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="text-sm font-extrabold text-slate-900 flex items-center gap-1.5">
                  <i data-lucide="calculator" class="w-4 h-4 text-indigo-600"></i>
                  Calc Lab v2 — Speed &amp; Recall
                </h3>
              </div>
              <div class="flex items-center gap-1.5">
                <span id="clBestBadge" class="text-[11px] font-bold text-amber-700 bg-amber-50 border border-amber-200 px-2 py-0.5 rounded-full">Best 60s: 0</span>
                <span id="quizScoreBadge" class="text-xs font-bold text-emerald-700 bg-emerald-50 px-2.5 py-0.5 rounded-full">0 / 0</span>
              </div>
            </div>

            <!-- 6-Mode Pill Bar -->
            <div id="clModeBar" class="flex flex-wrap gap-1.5">
              <button type="button" data-cl-mode="frac_pct" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-indigo-600 text-white transition">Frac → %</button>
              <button type="button" data-cl-mode="pct_frac" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">% → Frac</button>
              <button type="button" data-cl-mode="squares" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Squares 11–40</button>
              <button type="button" data-cl-mode="cubes" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Cubes 2–20</button>
              <button type="button" data-cl-mode="vedic" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Vedic 1000−x</button>
              <button type="button" data-cl-mode="hcf" class="cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Diff-HCF</button>
            </div>

            <!-- Timed 60s Sprint Controls -->
            <div class="flex flex-wrap items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-50 border border-slate-200 text-[11px]">
              <div class="flex items-center gap-2">
                <button id="clSprintBtn" type="button" class="px-2.5 py-1 rounded-lg bg-amber-500 hover:bg-amber-600 text-white font-extrabold transition">⚡ Start 60s Sprint</button>
                <span id="clSprintTimer" class="font-extrabold text-slate-800 tabular-nums">60s</span>
              </div>
              <div class="text-slate-600 font-semibold">
                Avg: <span id="clAvgSec" class="font-extrabold text-indigo-700 tabular-nums">—</span>
              </div>
            </div>

            <div class="p-5 rounded-2xl bg-gradient-to-br from-slate-900 to-indigo-950 text-center text-white shadow-inner">
              <div id="clPromptLabel" class="text-[11px] text-indigo-200 uppercase tracking-wider font-bold">Convert to %</div>
              <div id="quizQuestion" class="text-4xl font-extrabold my-2 tracking-tight">1/7</div>
              <div id="quizFeedback" class="text-xs text-amber-300 min-h-[18px]">Type to 2 decimals (e.g. 14.29%) or press Enter</div>
            </div>
            <div class="flex gap-2">
              <input id="quizInput" type="text" placeholder="Enter % (e.g. 14.29)" autocomplete="off" class="flex-1 px-3 py-2.5 rounded-xl border border-slate-300 text-xs bg-white" />
              <button id="quizCheckBtn" type="button" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">Check</button>
              <button id="quizRevealBtn" type="button" class="px-3.5 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold">Next</button>
            </div>

            <!-- Weak Leaks Auto-Tracker -->
            <div id="clWeakLeaksBox" class="pt-2 border-t border-slate-200/80 space-y-1.5">
              <div class="flex items-center justify-between text-[11px]">
                <span class="font-extrabold text-rose-700">Weak Leaks (tap to drill)</span>
                <button id="clClearLeaksBtn" type="button" class="text-[10px] font-bold text-slate-500 hover:text-rose-600">Clear</button>
              </div>
              <div id="clWeakLeaksList" class="flex flex-wrap gap-1.5 text-[11px] text-slate-500">
                <span>No misses logged yet.</span>
              </div>
            </div>
          </div>

          <!-- Stage 2 Families -->
          <div class="glass-card p-4 sm:p-5 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-sm font-extrabold text-slate-900">Stage 2 — Denominator Families</h3>
              <span id="stage2LockBadge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-rose-50 text-rose-700">Locked (&lt;90% Stage 1)</span>
            </div>
            <div id="stage2List" class="grid grid-cols-2 gap-2 text-xs"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 5: 166-TOPIC SYLLABUS TRACKER -->
    <section id="view-syllabus" class="hidden space-y-5">
      <div class="glass-card p-4 sm:p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-1.5" id="syllabusSubjectBtns"></div>
          <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
            <input id="syllabusSearch" type="text" placeholder="Search topic..." class="flex-1 sm:flex-none px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white sm:w-44" />
            <select id="syllabusPriorityFilter" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white font-semibold">
              <option value="All">All Priorities</option>
              <option value="High">High Priority</option>
              <option value="InProgress">In Progress (&gt;0%)</option>
              <option value="Mastered">100% Mastered</option>
            </select>
          </div>
        </div>
        <div id="syllabusSubjectSummary" class="text-xs text-slate-600 bg-indigo-50/60 border border-indigo-100 rounded-xl p-3 flex flex-wrap items-center justify-between gap-2"></div>
        <div id="syllabusMobileCards" class="md:hidden space-y-2.5"></div>
        <div class="hidden md:block overflow-x-auto">
          <table class="w-full text-left text-xs" id="syllabusTable"></table>
        </div>
      </div>
    </section>

    <!-- TAB 6: AIR 1 ERROR AUTOPSY & FLASHCARDS -->
    <section id="view-errors" class="hidden space-y-5">
      <div class="glass-card p-4 sm:p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">AIR 1 Error Flashcards &amp; Autopsy</h2>
            <p class="text-xs text-slate-500">Flip each card blind to lock the micro-rule before marking <strong>Fixed</strong>.</p>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200 text-xs">
              <button id="errModeFlashBtn" type="button" class="px-3 py-1.5 rounded-lg font-bold bg-indigo-600 text-white shadow-xs">Flashcards</button>
              <button id="errModeListBtn" type="button" class="px-3 py-1.5 rounded-lg font-semibold text-slate-600 hover:text-slate-900">All Cards</button>
            </div>
            <button id="toggleErrorFormBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold shadow-sm">
              <i data-lucide="plus" class="w-4 h-4"></i> Add Error Cluster
            </button>
          </div>
        </div>

        <!-- Add Error Form -->
        <form id="addErrorForm" class="hidden p-4 rounded-2xl bg-rose-50/60 border border-rose-200 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
          <div>
            <label class="block font-bold text-slate-700 mb-1">Subject</label>
            <select id="efSubject" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white">
              <option value="Quant">Quant</option>
              <option value="Reasoning">Reasoning</option>
              <option value="English">English</option>
              <option value="General Awareness">General Awareness</option>
            </select>
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Topic / Cluster</label>
            <input id="efTopic" type="text" required placeholder="e.g., Verbs (Did + V1)" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Error Bucket</label>
            <select id="efBucket" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white">
              <option value="Concept Gap">Concept Gap</option>
              <option value="Reading/Calc Slip">Reading/Calc Slip</option>
              <option value="Time / Pattern Gap">Time / Pattern Gap</option>
            </select>
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Miss Count</label>
            <input id="efMisses" type="number" min="1" value="1" required class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div class="sm:col-span-2 lg:col-span-3">
            <label class="block font-bold text-slate-700 mb-1">Micro-Rule / Fix</label>
            <input id="efRule" type="text" required placeholder="Exact rule to drill before next test" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div>
            <label class="block font-bold text-slate-700 mb-1">Sample Q#s</label>
            <input id="efSamples" type="text" placeholder="e.g., Dec 17 Q4, Q19" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white" />
          </div>
          <div class="sm:col-span-2 lg:col-span-4 flex justify-end gap-2">
            <button id="cancelErrorFormBtn" type="button" class="px-3.5 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold">Cancel</button>
            <button type="submit" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-extrabold">Log Error Cluster</button>
          </div>
        </form>

        <!-- Error Filters -->
        <div class="flex flex-wrap items-center gap-2">
          <select id="errorSubjectFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="All">All Subjects</option>
            <option value="Quant">Quant</option>
            <option value="Reasoning">Reasoning</option>
            <option value="English">English</option>
            <option value="General Awareness">General Awareness</option>
          </select>
          <select id="errorBucketFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="All">All Buckets</option>
            <option value="Concept Gap">Concept Gap</option>
            <option value="Reading/Calc Slip">Reading/Calc Slip</option>
            <option value="Time / Pattern Gap">Time / Pattern Gap</option>
          </select>
          <select id="errorStatusFilter" class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
            <option value="Active">Active Leaks Only</option>
            <option value="All">All Statuses</option>
            <option value="Fixed">Fixed Only</option>
          </select>
          <span id="errorCountBadge" class="ml-auto text-xs font-bold text-slate-500"></span>
        </div>

        <!-- Interactive Flashcard Study Mode -->
        <div id="errorFlashcardPanel" class="space-y-3.5 max-w-3xl mx-auto">
          <!-- SRS Stats & Quick Mode Bar -->
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs bg-slate-50 border border-slate-200/80 rounded-2xl px-3.5 py-2.5">
            <div class="flex flex-wrap items-center gap-2">
              <span id="fcCounter" class="font-extrabold text-indigo-700 bg-indigo-50 border border-indigo-200 px-3 py-1 rounded-full">Card 1 / 16</span>
              <span id="fcSideBadge" class="font-bold text-slate-600 bg-white border border-slate-200 px-3 py-1 rounded-full">Front • Recall Prompt</span>
              <span id="fcSrsDueBadge" class="font-extrabold text-rose-700 bg-rose-50 border border-rose-200 px-2.5 py-1 rounded-full">Due: 0</span>
              <span id="fcSrsRevBadge" class="font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-1 rounded-full">Reviewed: 0</span>
              <span id="fcSrsStreakBadge" class="font-bold text-amber-800 bg-amber-50 border border-amber-200 px-2.5 py-1 rounded-full">🔥 0</span>
            </div>
            <div class="flex items-center gap-1.5">
              <button id="fcUndoBtn" type="button" title="Undo last rating (Z)" class="hidden inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold">
                ↩ Undo
              </button>
              <button id="fcShuffleBtn" type="button" title="Shuffle deck (S)" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white hover:bg-slate-100 text-slate-700 font-bold border border-slate-200">
                <i data-lucide="shuffle" class="w-3.5 h-3.5"></i> Shuffle
              </button>
            </div>
          </div>
          <!-- Due / Active / Fixed / All Pill Toggle -->
          <div id="fcDeckModeBar" class="flex flex-wrap items-center justify-between gap-2 text-[11px]">
            <div class="inline-flex bg-slate-100 p-1 rounded-xl gap-1">
              <button type="button" data-fc-mode="due" class="fc-mode-pill px-3 py-1 rounded-lg font-extrabold bg-indigo-600 text-white shadow-xs">Due Today</button>
              <button type="button" data-fc-mode="active" class="fc-mode-pill px-3 py-1 rounded-lg font-bold text-slate-600 hover:text-slate-900">Active</button>
              <button type="button" data-fc-mode="fixed" class="fc-mode-pill px-3 py-1 rounded-lg font-bold text-slate-600 hover:text-slate-900">Fixed</button>
              <button type="button" data-fc-mode="all" class="fc-mode-pill px-3 py-1 rounded-lg font-bold text-slate-600 hover:text-slate-900">All</button>
            </div>
            <span class="hidden sm:inline text-slate-400 font-semibold">Keys: <kbd class="px-1.5 py-0.5 bg-slate-100 border border-slate-200 rounded">Space</kbd> flip · <kbd class="px-1.5 py-0.5 bg-slate-100 border border-slate-200 rounded">1–4</kbd> rate · <kbd class="px-1.5 py-0.5 bg-slate-100 border border-slate-200 rounded">←/→</kbd> nav · <kbd class="px-1.5 py-0.5 bg-slate-100 border border-slate-200 rounded">Z</kbd> undo</span>
          </div>
          <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
            <div id="fcProgressBar" class="h-2 bg-gradient-to-r from-indigo-600 to-violet-500 rounded-full transition-all duration-200" style="width: 0%"></div>
          </div>
          <div class="fc-stage">
            <div id="fcCardBox" class="fc-card-anim cursor-pointer rounded-3xl border-2 border-indigo-200 bg-gradient-to-br from-white via-white to-indigo-50/60 p-5 sm:p-8 min-h-[250px] flex flex-col justify-between shadow-md">
              <div id="fcCardContent" class="space-y-3"></div>
              <div id="fcCardFooter" class="pt-4 mt-4 border-t border-slate-200/80 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500"></div>
            </div>
          </div>
          <!-- Nav Row -->
          <div class="grid grid-cols-3 gap-2">
            <button id="fcPrevBtn" type="button" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold">← Prev</button>
            <button id="fcFlipBtn" type="button" class="py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold shadow-sm">Flip Card (Space)</button>
            <button id="fcNextBtn" type="button" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold">Next →</button>
          </div>
          <!-- 4-Button Spaced Repetition Rating Row -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            <button id="fcRateAgainBtn" type="button" data-srs-rate="again" class="py-2.5 px-3 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-900 text-xs font-extrabold border border-rose-200">1 • Again<span class="block text-[10px] font-semibold opacity-80">Repeat now</span></button>
            <button id="fcRateHardBtn" type="button" data-srs-rate="hard" class="py-2.5 px-3 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-extrabold border border-amber-200">2 • Hard<span class="block text-[10px] font-semibold opacity-80">+1 day</span></button>
            <button id="fcRateGoodBtn" type="button" data-srs-rate="good" class="py-2.5 px-3 rounded-xl bg-sky-100 hover:bg-sky-200 text-sky-900 text-xs font-extrabold border border-sky-200">3 • Good<span class="block text-[10px] font-semibold opacity-80">+3 days</span></button>
            <button id="fcRateEasyBtn" type="button" data-srs-rate="easy" class="py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-sm">4 • Easy<span class="block text-[10px] font-semibold opacity-90">+7 days (Fix)</span></button>
          </div>
          <!-- Backward-compat hidden anchors for legacy listeners -->
          <div class="hidden">
            <button id="fcStillTrickyBtn" type="button"></button>
            <button id="fcMarkFixedBtn" type="button"></button>
          </div>
          <!-- Drill in CBT quick jump (shown when matching remediation set exists) -->
          <div id="fcDrillCbtWrap" class="hidden flex justify-center">
            <button id="fcDrillCbtBtn" type="button" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-extrabold shadow-sm">
              🎯 Drill This Weak Cluster in CBT →
            </button>
          </div>
        </div>

        <div id="errorCardsGrid" class="hidden grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>
      </div>
    </section>

    <!-- TAB 7: PAPERLESS SSC CBT TESTS -->
    <section id="view-cbt" class="hidden space-y-5">
      <!-- CBT Sub-Mode Switcher (Simulator vs Word Power Vocab Builder) -->
      <div id="cbtSubModeBar" class="flex flex-wrap items-center justify-between gap-2 bg-white/90 rounded-2xl p-2 border border-slate-200 shadow-xs">
        <div class="inline-flex p-1 rounded-xl bg-slate-100 gap-1">
          <button type="button" data-cbt-sub="tests" class="cbt-sub-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold bg-white text-indigo-700 shadow-sm transition">🖥 CBT Tests (0 Sets)</button>
          <button type="button" data-cbt-sub="vocab" class="cbt-sub-btn px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition">📖 Word Power Vocab Builder (18 Sessions)</button>
        </div>
        <div class="flex items-center gap-2 px-1">
          <button type="button" id="openCustomCbtModalBtn" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-xs transition">+ Add Topic CBT</button>
        </div>
      </div>

      <!-- Embedded Word Power Made Easy Vocab Builder Panel -->
      <div id="cbtVocabPanel" class="hidden space-y-5">
        <div class="rounded-3xl p-4 sm:p-6 bg-gradient-to-br from-emerald-950 via-slate-900 to-indigo-950 text-white shadow-xl border border-emerald-500/20 space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div class="space-y-1">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-emerald-400 text-slate-950">WORD POWER MADE EASY METHOD</span>
                <span class="text-[11px] font-bold text-emerald-200 bg-white/10 px-2.5 py-0.5 rounded-full">146 High-Yield SSC CGL Words</span>
              </div>
              <h2 class="text-lg sm:text-xl font-extrabold tracking-tight flex items-center gap-2">
                <i data-lucide="book-open-check" class="w-5 h-5 text-emerald-400"></i>
                Word Power Vocab Builder — Explain, Repeat &amp; Drill
              </h2>
              <p class="text-[11px] text-slate-300">Read the conversational root story → repeat each word aloud &amp; check pronunciation → spot confusing-pair traps → pass all 4 WPME exercises.</p>
            </div>
            <div class="grid grid-cols-3 gap-2 text-center shrink-0">
              <div class="px-3 py-2 rounded-2xl bg-white/10 border border-white/10">
                <div id="vbSessionsDone" class="text-sm font-extrabold text-emerald-300">0 / 18</div>
                <div class="text-[10px] text-slate-300">Sessions</div>
              </div>
              <div class="px-3 py-2 rounded-2xl bg-white/10 border border-white/10">
                <div id="vbWordsMastered" class="text-sm font-extrabold text-amber-300">0 / 146</div>
                <div class="text-[10px] text-slate-300">Mastered</div>
              </div>
              <div class="px-3 py-2 rounded-2xl bg-white/10 border border-white/10">
                <div id="vbBestScore" class="text-sm font-extrabold text-cyan-300">—</div>
                <div class="text-[10px] text-slate-300">Last Score</div>
              </div>
            </div>
          </div>
          <div id="vbSessionPills" class="flex flex-wrap gap-2"></div>
        </div>

        <!-- Daily 10-Min Mission Card & Streak -->
        <div id="vbDailyMissionCard" class="rounded-2xl p-3.5 sm:p-4 bg-gradient-to-r from-indigo-50 via-white to-emerald-50 border border-indigo-200 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
          <div class="space-y-1">
            <div class="flex items-center gap-2 flex-wrap">
              <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-indigo-600 text-white">TODAY'S 10-MIN MISSION</span>
              <span id="vbStreakBadge" class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-100 text-amber-800 border border-amber-200">🔥 0d Streak</span>
              <span id="vbDailyProgText" class="text-[11px] font-extrabold text-emerald-700">0 / 4 Done</span>
            </div>
            <div id="vbDailyMissionText" class="text-xs font-semibold text-slate-700">Loading today's target...</div>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 shrink-0">
            <button type="button" id="vbQuickBossBtn" class="px-3 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-[11px] font-extrabold shadow-xs transition">🎯 20-Q Exam Boss</button>
            <button type="button" id="vbMarkDailyBtn" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-extrabold transition">✓ Log Today</button>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2">
          <div id="vbModeBar" class="flex flex-wrap p-1 rounded-2xl bg-slate-200/80 gap-1">
            <button type="button" data-vb-mode="study" class="vb-mode-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-white text-emerald-700 shadow-sm transition">📖 Explain &amp; Repeat</button>
            <button type="button" data-vb-mode="exercise" class="vb-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">📝 WPME Exercises</button>
            <button type="button" data-vb-mode="idioms" class="vb-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">🎭 Idioms (50)</button>
            <button type="button" data-vb-mode="homonyms" class="vb-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">⚖️ Homonyms (30)</button>
            <button type="button" data-vb-mode="ows" class="vb-mode-btn px-3 py-1.5 rounded-xl text-xs font-bold text-slate-600 hover:text-slate-900 transition">🎯 OWS (40)</button>
          </div>
          <input id="vbSearchInput" type="text" placeholder="Search root, word, syn/ant..." class="px-3 py-1.5 rounded-xl border border-slate-300 bg-white text-xs w-52 sm:w-64" />
        </div>

        <div id="vbContent" class="space-y-4"></div>
      </div>

      <!-- CBT Home: Test Selector -->
      <div id="cbtHomeView" class="space-y-4">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-xs flex flex-col lg:flex-row lg:items-center justify-between gap-3">
          <div>
            <div class="text-[11px] font-extrabold uppercase tracking-wider text-emerald-700">Paperless SSC CGL Exam Simulator</div>
            <h2 class="text-base sm:text-lg font-extrabold text-slate-900 mt-0.5">Daily Paperless CBT Practice (Zero Printing)</h2>
            <p class="text-xs text-slate-500 mt-0.5">Keep Maths on paper; solve Reasoning, English &amp; Polity here with live per-Q timer, Tier 1/2 scoring, instant 90% gate + flashcard sync &amp; 1-click mistake re-drill.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2 shrink-0">
            <div id="cbtHomeTierToggle" class="inline-flex rounded-xl bg-slate-100 p-0.5 border border-slate-200 text-[11px] font-extrabold">
              <button type="button" data-cbt-tier="T1" class="cbt-tier-btn px-2.5 py-1.5 rounded-lg bg-indigo-600 text-white">Tier 1 (+2/-0.5)</button>
              <button type="button" data-cbt-tier="T2" class="cbt-tier-btn px-2.5 py-1.5 rounded-lg text-slate-600 hover:text-slate-900">Tier 2 (+3/-1)</button>
            </div>
            <button id="cbtGlobalRedrillBtn" type="button" class="hidden px-3 py-1.5 rounded-xl bg-gradient-to-r from-rose-600 to-pink-600 hover:from-rose-700 hover:to-pink-700 text-white text-xs font-extrabold shadow-xs">Re-Drill Mistakes</button>
            <button id="cbtAutoLogBtn" type="button" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs font-extrabold shrink-0 transition" title="Paste Google Apps Script Web App URL once for 100% automatic Sheet logging">Auto-Log Setup</button>
            <div id="cbtOverallBadge" class="px-3 py-1.5 rounded-xl bg-slate-100 text-slate-800 text-xs font-extrabold shrink-0">0 / 4 Completed</div>
          </div>
        </div>
        <div id="cbtCategorySwitch" class="grid grid-cols-3 gap-2">
          <button type="button" id="cbtTabRemBtn" data-cbt-cat="remediation" class="flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-rose-500 bg-rose-600 text-white font-extrabold text-[11px] sm:text-sm shadow-xs transition">
            <span class="truncate">Remediation</span>
            <span id="cbtTabRemCount" class="px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-white/20 text-white shrink-0">0 / 4</span>
          </button>
          <button type="button" id="cbtTabDayBtn" data-cbt-cat="day_practice" class="flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 hover:border-indigo-300 font-extrabold text-[11px] sm:text-sm shadow-xs transition">
            <span class="truncate">Subject Practice</span>
            <span id="cbtTabDayCount" class="px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-slate-100 text-slate-700 shrink-0">0 / 3</span>
          </button>
          <button type="button" id="cbtTabHistBtn" data-cbt-cat="history" class="flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 hover:border-slate-400 font-extrabold text-[11px] sm:text-sm shadow-xs transition">
            <span class="truncate">Attempt History</span>
            <span id="cbtTabHistCount" class="px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-slate-100 text-slate-700 shrink-0">0</span>
          </button>
        </div>
        <div id="cbtTestsGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </div>

      <!-- CBT Active Runner (Testbook / SSC TCS iON Exam Interface) -->
      <div id="cbtRunnerView" class="hidden space-y-3">
        <!-- Top Testbook Navy Header -->
        <div class="bg-[#0f2544] text-white rounded-2xl px-4 py-3 shadow-md flex flex-wrap items-center justify-between gap-2.5 border border-sky-900/60">
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-sky-500/25 border border-sky-400/40 text-[10px] font-extrabold uppercase tracking-wider text-sky-200">CBT Exam Mode</span>
              <span id="cbtRunSection" class="text-[11px] font-bold text-slate-300 truncate">Section</span>
            </div>
            <h3 id="cbtRunTitle" class="text-sm sm:text-base font-extrabold truncate mt-0.5">Test Title</h3>
          </div>
          <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 shrink-0">
            <span id="cbtRunMarkPill" class="hidden sm:inline-flex items-center px-2.5 py-1 rounded-lg bg-white/10 border border-white/15 text-[11px] font-extrabold text-emerald-300">+2.0 / -0.5</span>
            <div class="flex items-center gap-1.5 px-3 py-1 rounded-xl bg-slate-950/60 border border-amber-400/40">
              <span class="text-[10px] font-bold uppercase text-slate-300">Time Left</span>
              <span class="font-mono text-sm font-extrabold text-amber-300" id="cbtTimerDisplay">00:00</span>
            </div>
            <button id="cbtFullscreenBtn" type="button" class="hidden sm:inline-flex px-2.5 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold" title="Full Screen Exam Mode">⛶ Fullscreen</button>
            <button id="cbtMobilePaletteBtn" type="button" class="lg:hidden px-2.5 py-1.5 rounded-xl bg-sky-500 hover:bg-sky-400 text-slate-950 text-xs font-extrabold">Palette</button>
            <button id="cbtPauseBtn" type="button" class="px-2.5 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold">Pause</button>
            <button id="cbtRunLastResBtn" type="button" class="hidden px-2.5 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold">Last Result</button>
            <button id="cbtExitBtn" type="button" class="px-2.5 py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-xs font-bold">Exit</button>
            <button id="cbtSubmitBtn" type="button" class="px-3.5 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-extrabold shadow-xs">Submit Test</button>
          </div>
        </div>

        <!-- Clickable Testbook Section Tabs Bar -->
        <div id="cbtSectionTabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar bg-white rounded-xl border border-slate-200 p-1.5 shadow-2xs"></div>

        <!-- Main Split Workspace: Question Pane (Left 8) + Testbook Palette (Right 4) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-3.5 items-start">
          <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-xs flex flex-col overflow-hidden">
            <!-- Question Meta Strip -->
            <div class="bg-slate-50 border-b border-slate-200 px-4 py-2.5 flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2 flex-wrap">
                <span id="cbtQCounter" class="px-2.5 py-1 rounded-lg bg-[#0f2544] text-white text-xs font-extrabold">Question No. 1</span>
                <span id="cbtQTimeChip" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-slate-700 font-mono text-xs font-extrabold">⏱ 0s</span>
                <span id="cbtQStatusPill" class="px-2 py-0.5 rounded-full bg-slate-200/80 text-slate-700 text-[11px] font-bold">Unanswered</span>
              </div>
              <div class="flex items-center gap-1">
                <span class="text-[10px] font-bold text-slate-400 mr-1 hidden sm:inline">Keys: 1-4 / A-D · M · ← →</span>
                <button id="cbtFontMinusBtn" type="button" class="w-7 h-7 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-xs font-extrabold text-slate-700" title="Smaller text">A−</button>
                <button id="cbtFontPlusBtn" type="button" class="w-7 h-7 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-xs font-extrabold text-slate-700" title="Larger text">A+</button>
              </div>
            </div>

            <!-- Question Body -->
            <div class="p-4 sm:p-6 space-y-4 min-h-[290px]">
              <div id="cbtPassageBox" class="hidden rounded-xl bg-amber-50/60 border border-amber-200 border-l-4 border-l-amber-500 p-3.5 text-xs sm:text-sm text-slate-800 leading-relaxed"></div>
              <div id="cbtQText" class="text-[15px] sm:text-base font-extrabold text-slate-900 leading-relaxed whitespace-pre-line"></div>
              <div id="cbtOptionsBox" class="space-y-2.5 pt-1"></div>
            </div>

            <!-- Classic Testbook Sticky Bottom Action Bar -->
            <div class="bg-slate-50 border-t border-slate-200 px-3.5 sm:px-5 py-3 flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <button id="cbtMarkBtn" type="button" class="px-3 py-2 rounded-xl border-2 border-purple-500 bg-purple-50 hover:bg-purple-100 text-purple-800 text-xs font-extrabold transition">Mark for Review</button>
                <button id="cbtClearBtn" type="button" class="px-3 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs font-bold transition">Clear Response</button>
              </div>
              <div class="flex items-center gap-2">
                <button id="cbtPrevBtn" type="button" class="px-3.5 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-800 text-xs font-extrabold disabled:opacity-40 transition">← Previous</button>
                <button id="cbtNextBtn" type="button" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-extrabold shadow-xs transition">Save &amp; Next →</button>
              </div>
            </div>
          </div>

          <!-- Classic Testbook 5-State Question Palette Sidebar -->
          <div id="cbtPalettePanel" class="hidden lg:block lg:col-span-4 fixed inset-x-3 bottom-16 z-50 lg:static lg:z-auto bg-white rounded-2xl border border-slate-200 shadow-2xl lg:shadow-xs overflow-hidden">
            <div class="bg-sky-50 border-b border-sky-200/80 px-4 py-2.5 flex items-center justify-between">
              <h4 class="text-xs font-extrabold uppercase tracking-wider text-slate-800">Question Palette</h4>
              <div class="flex items-center gap-2">
                <span id="cbtPaletteStats" class="text-[11px] font-extrabold text-sky-800">0 / 0 answered</span>
                <button id="cbtClosePaletteBtn" type="button" class="lg:hidden px-2 py-0.5 rounded-lg bg-slate-200 text-slate-700 text-[11px] font-extrabold">✕</button>
              </div>
            </div>
            <!-- Live 5-State Legend Counters -->
            <div id="cbtPaletteLegend" class="p-3 bg-slate-50/70 border-b border-slate-200 grid grid-cols-2 gap-1.5 text-[11px] font-bold text-slate-700"></div>
            <div class="p-3.5">
              <div id="cbtPaletteGrid" class="grid grid-cols-7 sm:grid-cols-10 lg:grid-cols-6 gap-1.5 max-h-[260px] lg:max-h-[340px] overflow-y-auto pr-1"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- CBT Result & Error Review -->
      <div id="cbtResultView" class="hidden space-y-4">
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div>
              <div id="cbtResGateBadge" class="inline-block px-3 py-1 rounded-full text-xs font-extrabold mb-1.5">90% Gate</div>
              <h3 id="cbtResTitle" class="text-base sm:text-lg font-extrabold text-slate-900">Test Scorecard</h3>
              <p id="cbtResMeta" class="text-xs text-slate-500 mt-0.5"></p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <div id="cbtResTierToggle" class="inline-flex rounded-xl bg-slate-100 p-0.5 border border-slate-200 text-[11px] font-extrabold">
                <button type="button" data-cbt-tier="T1" class="cbt-tier-btn px-2.5 py-1.5 rounded-lg bg-indigo-600 text-white">Tier 1 (+2/-0.5)</button>
                <button type="button" data-cbt-tier="T2" class="cbt-tier-btn px-2.5 py-1.5 rounded-lg text-slate-600 hover:text-slate-900">Tier 2 (+3/-1)</button>
              </div>
              <button id="cbtRedrillBtn" type="button" class="hidden px-3.5 py-2 rounded-xl bg-gradient-to-r from-rose-600 to-pink-600 hover:from-rose-700 hover:to-pink-700 text-white text-xs font-extrabold">Re-Drill Mistakes</button>
              <button id="cbtLogGateBtn" type="button" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold">Log to Gate + Errors</button>
              <button id="cbtCopySummaryBtn" type="button" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">Copy Misses for Gemini</button>
              <button id="cbtRetakeBtn" type="button" class="px-3 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold">Retake Blind</button>
              <button id="cbtBackHomeBtn" type="button" class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold">All Tests</button>
            </div>
          </div>
          <div id="cbtResKpis" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5"></div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-xs space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h4 class="text-sm font-extrabold text-slate-900">Answer Review &amp; Error Autopsy</h4>
            <div class="flex flex-wrap items-center gap-1.5 text-xs">
              <button type="button" data-rev-filter="misses" class="cbt-rev-filter px-3 py-1.5 rounded-lg bg-rose-600 text-white font-bold">Wrong &amp; Skipped</button>
              <button type="button" data-rev-filter="wrong" class="cbt-rev-filter px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 font-bold">Wrong Only</button>
              <button type="button" data-rev-filter="slow" class="cbt-rev-filter px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 font-bold">Slow (&gt;45s)</button>
              <button type="button" data-rev-filter="all" class="cbt-rev-filter px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 font-bold">All Questions</button>
            </div>
          </div>
          <div id="cbtReviewList" class="space-y-3"></div>
        </div>
      </div>
    </section>

    <!-- ======================= TYPING & DEST HUB ======================= -->
    <section id="view-typing" class="hidden space-y-5">
      <!-- Hero Banner -->
      <div class="rounded-3xl bg-gradient-to-r from-[#0f2544] via-indigo-900 to-slate-900 text-white p-5 sm:p-6 shadow-md">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div>
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-amber-400/20 text-amber-200 text-[11px] font-extrabold border border-amber-300/30">SSC CGL Tier 2 • DEST Practice</span>
            <h2 class="text-xl sm:text-2xl font-black mt-2 tracking-tight">Typing Drills, Games &amp; Speed Tracker</h2>
            <p class="text-xs sm:text-sm text-slate-200/90 mt-1">Target: <b>2,000 key depressions / 15 min</b> (~27 WPM net) • Aim for <b>35+ WPM &amp; 98%+ accuracy</b></p>
          </div>
          <div id="tyDestStatusBadge" class="px-4 py-2.5 rounded-2xl bg-white/10 border border-white/20 text-center">
            <div class="text-[10px] uppercase tracking-wider text-slate-300 font-bold">DEST Status</div>
            <div class="text-sm font-black text-amber-300 mt-0.5">Warming Up</div>
          </div>
        </div>
        <!-- Sub-Mode Switcher -->
        <div class="flex flex-wrap gap-2 mt-4">
          <button type="button" data-ty-mode="drill" class="ty-mode-btn px-4 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-900 shadow-xs">⏱ Timed Drill</button>
          <button type="button" data-ty-mode="drop" class="ty-mode-btn px-4 py-2 rounded-xl text-xs font-bold bg-white/15 text-white hover:bg-white/25">🎮 Sky Drop Game</button>
          <button type="button" data-ty-mode="blitz" class="ty-mode-btn px-4 py-2 rounded-xl text-xs font-bold bg-white/15 text-white hover:bg-white/25">⚡ 60s Sprint Blitz</button>
          <button type="button" data-ty-mode="tracker" class="ty-mode-btn px-4 py-2 rounded-xl text-xs font-bold bg-white/15 text-white hover:bg-white/25">📈 Speed Tracker</button>
        </div>
      </div>

      <!-- KPI Strip (Always visible) -->
      <div class="grid grid-cols-2 sm:grid-cols-5 gap-3">
        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
          <div class="text-[10px] font-bold uppercase text-slate-400">Best WPM</div>
          <div id="tyKpiBest" class="text-2xl font-black text-indigo-700 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
          <div class="text-[10px] font-bold uppercase text-slate-400">Avg Net WPM</div>
          <div id="tyKpiAvgNet" class="text-2xl font-black text-emerald-700 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
          <div class="text-[10px] font-bold uppercase text-slate-400">Avg Accuracy</div>
          <div id="tyKpiAcc" class="text-2xl font-black text-sky-700 mt-1">0%</div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
          <div class="text-[10px] font-bold uppercase text-slate-400">Sessions Done</div>
          <div id="tyKpiCount" class="text-2xl font-black text-slate-800 mt-1">0</div>
        </div>
        <div class="col-span-2 sm:col-span-1 bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
          <div class="text-[10px] font-bold uppercase text-slate-400">Peak KDPH</div>
          <div id="tyKpiKdph" class="text-2xl font-black text-amber-700 mt-1">0</div>
        </div>
      </div>

      <!-- SUB-VIEW 1: TIMED TYPING DRILL -->
      <div id="tyPanelDrill" class="bg-white rounded-3xl border border-slate-200 p-4 sm:p-6 shadow-xs space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <select id="tyPassageSelect" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-slate-50">
              <optgroup label="Numbers &amp; Symbols (Basic → Advanced)">
                <option value="ns_l1">L1 Basic: Numbers Left Hand (1 2 3 4 5)</option>
                <option value="ns_l2">L2 Basic: Numbers Full Row (1–9, 0)</option>
                <option value="ns_l3">L3 Inter: Punctuation (, . ; : &apos; &quot; ? !)</option>
                <option value="ns_l4">L4 Inter: Shift Symbols (! @ # $ % ^ &amp; * ( ))</option>
                <option value="ns_l5">L5 Adv: Math &amp; Brackets (+ - = / _ [ ] { } &lt; &gt;)</option>
                <option value="ns_l6">L6 Master: Full Mixed Official DEST Data</option>
              </optgroup>
              <optgroup label="Full SSC DEST Passages">
                <option value="dest_govt">SSC DEST: Public Services &amp; Governance</option>
                <option value="polity">Indian Polity: Constitution &amp; Rights</option>
                <option value="economy">Economy: Budget &amp; Financial Inclusion</option>
                <option value="homerow">Accuracy Warm-Up: Home Row &amp; Punctuation</option>
              </optgroup>
            </select>
            <select id="tyDurationSelect" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-slate-50">
              <option value="60">1 min Sprint</option>
              <option value="120" selected>2 min Drill</option>
              <option value="300">5 min Practice</option>
              <option value="900">15 min Full DEST</option>
            </select>
          </div>
          <div class="flex items-center gap-2">
            <span id="tyDrillTimer" class="font-mono text-lg font-black text-rose-600 bg-rose-50 border border-rose-200 px-3 py-1 rounded-xl">02:00</span>
            <button id="tyDrillResetBtn" type="button" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-extrabold">Restart</button>
          </div>
        </div>

        <!-- Live Drill Metrics -->
        <div class="grid grid-cols-4 gap-2 text-center bg-slate-50 border border-slate-200 rounded-2xl p-2.5 text-xs">
          <div><div class="text-[10px] font-bold text-slate-400">WPM</div><div id="tyLiveWpm" class="text-base font-black text-indigo-700">0</div></div>
          <div><div class="text-[10px] font-bold text-slate-400">Net WPM</div><div id="tyLiveNet" class="text-base font-black text-emerald-700">0</div></div>
          <div><div class="text-[10px] font-bold text-slate-400">Accuracy</div><div id="tyLiveAcc" class="text-base font-black text-sky-700">100%</div></div>
          <div><div class="text-[10px] font-bold text-slate-400">Errors</div><div id="tyLiveErr" class="text-base font-black text-rose-600">0</div></div>
        </div>

        <!-- Finger Guide for Number & Symbol Row (Opposite-Hand Shift Rule) -->
        <div id="tyFingerGuide" class="rounded-2xl bg-indigo-50/70 border border-indigo-200/80 px-3.5 py-2.5 text-[11px] text-slate-700 space-y-1">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="font-extrabold text-indigo-900">Number &amp; Symbol Finger Rule (hold <b>Shift</b> with the OPPOSITE pinky):</span>
            <span class="text-[10px] font-bold text-indigo-700 bg-white px-2 py-0.5 rounded-full border border-indigo-200">Eyes on screen, not keyboard</span>
          </div>
          <div class="flex flex-wrap gap-1.5 font-mono text-[10px]">
            <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-900 font-bold">L-Pinky: 1! `~</span>
            <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-900 font-bold">L-Ring: 2@</span>
            <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 font-bold">L-Mid: 3#</span>
            <span class="px-2 py-0.5 rounded bg-sky-100 text-sky-900 font-bold">L-Idx: 4$ 5%</span>
            <span class="px-2 py-0.5 rounded bg-sky-100 text-sky-900 font-bold">R-Idx: 6^ 7&amp;</span>
            <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 font-bold">R-Mid: 8*</span>
            <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-900 font-bold">R-Ring: 9(</span>
            <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-900 font-bold">R-Pinky: 0) -_ =+ [{ ]} ;: &apos;&quot; /?</span>
          </div>
        </div>

        <!-- Highlighted Passage Display -->
        <div id="tyPassageDisplay" class="font-mono text-sm sm:text-base leading-relaxed p-4 rounded-2xl border-2 border-indigo-100 bg-slate-50/70 select-none min-h-[120px] max-h-[240px] overflow-y-auto whitespace-pre-wrap"></div>

        <!-- Input Box -->
        <textarea id="tyDrillInput" rows="3" spellcheck="false" autocomplete="off" autocapitalize="off" placeholder="Start typing here to begin the timer automatically…" class="w-full font-mono text-sm p-3.5 rounded-2xl border-2 border-slate-300 focus:border-indigo-500 focus:outline-none"></textarea>
        <div id="tyDrillResultBox" class="hidden rounded-2xl bg-emerald-50 border border-emerald-200 p-4 text-xs text-emerald-900 font-semibold"></div>
      </div>

      <!-- SUB-VIEW 2: SKY DROP FALLING WORDS GAME -->
      <div id="tyPanelDrop" class="hidden bg-white rounded-3xl border border-slate-200 p-4 sm:p-6 shadow-xs space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-2 text-xs">
            <span class="px-3 py-1 rounded-full bg-indigo-50 text-indigo-800 font-extrabold">Score: <span id="tdScore">0</span></span>
            <span class="px-3 py-1 rounded-full bg-amber-50 text-amber-800 font-extrabold">Combo: <span id="tdCombo">0</span>x</span>
            <span class="px-3 py-1 rounded-full bg-rose-50 text-rose-800 font-extrabold">Lives: <span id="tdLives">❤️❤️❤️</span></span>
          </div>
          <div class="flex items-center gap-2">
            <select id="tdSpeedSelect" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-bold bg-slate-50">
              <option value="0.55">Slow</option>
              <option value="0.9" selected>Normal</option>
              <option value="1.35">Fast</option>
            </select>
            <button id="tdStartBtn" type="button" class="px-4 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">Start Game</button>
          </div>
        </div>
        <div id="tdArena" class="relative w-full h-72 rounded-2xl bg-gradient-to-b from-slate-900 via-indigo-950 to-slate-900 overflow-hidden border-2 border-indigo-900">
          <div id="tdOverlay" class="absolute inset-0 flex flex-col items-center justify-center text-white/90 text-sm font-bold p-4 text-center">
            Type falling words before they hit the bottom line!<br/>
            <span class="text-xs text-slate-300 mt-1">Click "Start Game" to begin.</span>
          </div>
        </div>
        <input id="tdInput" type="text" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="Type any falling word to blast it…" class="w-full font-mono text-sm px-4 py-3 rounded-2xl border-2 border-slate-300 focus:border-indigo-500 focus:outline-none" />
      </div>

      <!-- SUB-VIEW 3: 60s SPRINT BLITZ -->
      <div id="tyPanelBlitz" class="hidden bg-white rounded-3xl border border-slate-200 p-4 sm:p-6 shadow-xs space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-2 text-xs">
            <span class="px-3 py-1 rounded-full bg-indigo-50 text-indigo-800 font-extrabold">Words: <span id="tbWords">0</span></span>
            <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-800 font-extrabold">Streak: <span id="tbStreak">0</span></span>
            <span class="px-3 py-1 rounded-full bg-rose-50 text-rose-800 font-mono font-black" id="tbTimer">60s</span>
          </div>
          <button id="tbStartBtn" type="button" class="px-4 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-extrabold">Start 60s Blitz</button>
        </div>
        <div class="rounded-2xl bg-slate-50 border-2 border-slate-200 py-8 px-4 text-center space-y-2">
          <div class="text-[11px] font-bold uppercase text-slate-400">Type this word fast</div>
          <div id="tbTargetWord" class="font-mono text-3xl sm:text-4xl font-black tracking-wide text-indigo-900">READY</div>
          <div id="tbNextWords" class="font-mono text-xs text-slate-400 pt-1">Click "Start 60s Blitz" to launch</div>
        </div>
        <input id="tbInput" type="text" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="Type word here — auto-advances on exact match or Space!" class="w-full font-mono text-base text-center px-4 py-3 rounded-2xl border-2 border-slate-300 focus:border-amber-500 focus:outline-none" />
      </div>

      <!-- SUB-VIEW 4: TYPING MASTER SPEED TRACKER -->
      <div id="tyPanelTracker" class="hidden space-y-4">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="lg:col-span-2 bg-white rounded-3xl border border-slate-200 p-4 sm:p-5 shadow-xs">
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-sm font-black text-slate-900">WPM &amp; Net WPM Progress</h3>
              <span class="text-[11px] font-bold text-slate-400">Last 15 sessions • Offline SVG Chart</span>
            </div>
            <div id="tyChartBox" class="w-full h-48 flex items-center justify-center text-xs text-slate-400 bg-slate-50 rounded-2xl border border-slate-200/80">
              Complete a drill or game to plot your speed curve!
            </div>
          </div>
          <div class="bg-white rounded-3xl border border-slate-200 p-4 sm:p-5 shadow-xs space-y-3">
            <h3 class="text-sm font-black text-slate-900">Weak Keys Heatmap</h3>
            <p class="text-[11px] text-slate-500">Top mistyped keys recorded automatically during drills:</p>
            <div id="tyWeakKeysBox" class="flex flex-wrap gap-2 text-xs">
              <span class="text-slate-400">No key errors recorded yet.</span>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-3xl border border-slate-200 p-4 sm:p-5 shadow-xs">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm font-black text-slate-900">Recent Session History</h3>
            <button id="tyClearHistBtn" type="button" class="text-[11px] font-bold text-rose-600 hover:underline">Clear History</button>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs">
              <thead>
                <tr class="border-b border-slate-200 text-[10px] uppercase text-slate-400">
                  <th class="py-2 pr-3">Date</th>
                  <th class="py-2 pr-3">Mode</th>
                  <th class="py-2 pr-3">WPM</th>
                  <th class="py-2 pr-3">Net WPM</th>
                  <th class="py-2 pr-3">Acc %</th>
                  <th class="py-2 pr-3">Errors</th>
                  <th class="py-2">KDPH</th>
                </tr>
              </thead>
              <tbody id="tyHistoryBody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- 5-Minute Pocket Revision Modal -->
  <div id="pocketRevModal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-4">
    <div class="bg-white rounded-3xl border border-slate-200 shadow-2xl w-full max-w-lg overflow-hidden">
      <div class="bg-gradient-to-r from-indigo-600 via-violet-600 to-fuchsia-600 text-white px-5 py-4 flex items-center justify-between gap-3">
        <div>
          <div class="text-[10px] font-extrabold uppercase tracking-wider text-indigo-100">Active Recall Sprint</div>
          <h3 class="text-base font-extrabold">5-Minute Pocket Revision</h3>
        </div>
        <div class="flex items-center gap-2">
          <span id="prTimerDisplay" class="px-2.5 py-1 rounded-xl bg-white/15 font-mono text-sm font-extrabold text-amber-200">05:00</span>
          <button id="prTimerToggleBtn" type="button" class="px-2.5 py-1 rounded-xl bg-white/20 hover:bg-white/30 text-xs font-extrabold">Start</button>
          <button id="prTimerResetBtn" type="button" class="px-2 py-1 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold" title="Reset 5:00">↺</button>
          <button id="closePocketRevBtn" type="button" class="w-8 h-8 rounded-xl bg-white/15 hover:bg-white/25 flex items-center justify-center text-sm font-extrabold">✕</button>
        </div>
      </div>
      <div class="p-4 sm:p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap gap-1.5">
            <button type="button" data-pr-deck="fractions" class="pr-deck-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-indigo-600 text-white">Stage 1 Fractions</button>
            <button type="button" data-pr-deck="errors" class="pr-deck-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200">Active Errors</button>
            <button type="button" data-pr-deck="cbtRules" class="pr-deck-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200">CBT Rules</button>
          </div>
          <button id="prShuffleBtn" type="button" class="px-2.5 py-1.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-extrabold">Shuffle</button>
        </div>

        <div class="fc-stage"><button id="prCard" type="button" class="fc-card-anim w-full min-h-[200px] rounded-2xl border-2 border-indigo-100 bg-gradient-to-br from-indigo-50/70 via-white to-fuchsia-50/60 p-5 text-left flex flex-col justify-between transition hover:border-indigo-300 cursor-pointer">
          <div class="flex items-center justify-between gap-2 w-full">
            <span id="prCardTag" class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 text-[10px] font-extrabold uppercase">Deck</span>
            <span id="prCardSideBadge" class="text-[11px] font-bold text-slate-400">Tap card to flip</span>
          </div>
          <div id="prCardBody" class="my-4 text-base sm:text-lg font-extrabold text-slate-900 leading-snug">Loading...</div>
          <div id="prCardFoot" class="text-[11px] font-semibold text-slate-500">Tap anywhere on card to reveal answer</div>
        </button></div>

        <div class="flex items-center justify-between gap-2 pt-1">
          <button id="prPrevBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-extrabold">← Prev</button>
          <span id="prCounter" class="text-xs font-extrabold text-slate-600">0 / 0</span>
          <button id="prNextBtn" type="button" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">Next →</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Mobile Sticky Bottom Navigation Bar -->
  <nav id="mobileBottomNav" class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 shadow-[0_-4px_20px_rgba(15,23,42,0.08)] px-1.5 py-1.5">
    <div class="grid grid-cols-8 gap-0.5">
      <button type="button" data-tab="dashboard" class="mobile-nav-btn active flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="layout-dashboard" class="w-4 h-4 mb-0.5"></i>
        <span>Home</span>
      </button>
      <button type="button" data-tab="habits" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="flame" class="w-4 h-4 mb-0.5"></i>
        <span>Habits</span>
      </button>
      <button type="button" data-tab="practice" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="shield-check" class="w-4 h-4 mb-0.5"></i>
        <span>Gate</span>
      </button>
      <button type="button" data-tab="roadmaps" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="map" class="w-4 h-4 mb-0.5"></i>
        <span>Plans</span>
      </button>
      <button type="button" data-tab="syllabus" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="book-open-check" class="w-4 h-4 mb-0.5"></i>
        <span>166</span>
      </button>
      <button type="button" data-tab="errors" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-slate-500">
        <i data-lucide="layers" class="w-4 h-4 mb-0.5"></i>
        <span>Cards</span>
      </button>
      <button type="button" data-tab="cbt" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-emerald-700">
        <i data-lucide="monitor-check" class="w-4 h-4 mb-0.5"></i>
        <span>CBT</span>
      </button>
      <button type="button" data-tab="typing" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[10px] font-bold text-amber-700">
        <i data-lucide="keyboard" class="w-4 h-4 mb-0.5"></i>
        <span>Type</span>
      </button>
    </div>
  </nav>

  <!-- Google Sheet Sync Hub Modal -->
  <div id="syncModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-5 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
          <i data-lucide="sheet" class="w-4 h-4 text-emerald-600"></i>
          Google Sheet Sync Hub
        </h3>
        <button id="closeSyncModalBtn" type="button" class="text-slate-400 hover:text-slate-700 text-lg font-bold leading-none">&times;</button>
      </div>
      <div class="p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200 text-xs space-y-1.5">
        <div class="flex items-center justify-between">
          <span class="font-bold text-emerald-950">100% Standalone Mode</span>
          <span class="px-2 py-0.5 rounded-full bg-emerald-600 text-white text-[10px] font-bold">Private Local</span>
        </div>
        <p class="text-emerald-800">All your progress is saved privately in <strong>this browser only</strong>. Use the weekly <strong>Backup JSON</strong> button to save or move your data across devices.</p>
      </div>
      <details class="rounded-2xl border border-slate-200 bg-slate-50 overflow-hidden text-xs">
        <summary class="px-3.5 py-2.5 font-bold text-slate-800 cursor-pointer select-none hover:bg-slate-100">Optional: Google Sheet CSV Import / TSV Export</summary>
        <div class="p-3.5 pt-1 space-y-2.5">
          <div class="p-3 rounded-xl bg-white border border-slate-200 space-y-2">
            <div class="font-bold text-slate-800">1. Import CSV from Your Own Sheet</div>
            <p class="text-slate-600">In Google Sheets, click <em>File → Download → CSV</em> on your <strong>Error Log</strong> or <strong>Practice Log</strong>, then import it here.</p>
            <div class="flex flex-wrap items-center gap-2">
              <select id="csvImportType" class="px-2.5 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
                <option value="errors">AIR 1 Error Log CSV</option>
                <option value="practice">Practice Sheet Log CSV</option>
              </select>
              <label for="csvImportInput" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold cursor-pointer">
                Import CSV
                <input id="csvImportInput" type="file" accept=".csv" class="hidden" />
              </label>
            </div>
          </div>
          <div class="p-3 rounded-xl bg-white border border-slate-200 space-y-2">
            <div class="font-bold text-slate-800">2. Copy Error Log Rows (TSV)</div>
            <p class="text-slate-600">Copies active error clusters in tab-separated format to paste straight into your own spreadsheet.</p>
            <button id="copyErrorsTsvBtn" type="button" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold">Copy Active Errors (TSV)</button>
          </div>
        </div>
      </details>
      <div class="flex justify-end">
        <button id="doneSyncModalBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold">Done</button>
      </div>
    </div>
  </div>

  <!-- Reset Confirmation Modal -->
  <div id="resetModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-sm w-full p-5 shadow-2xl space-y-4">
      <h3 class="text-base font-extrabold text-slate-900">Reset Planner to Day 1?</h3>
      <p class="text-xs text-slate-600">This clears your local edits and resets the planner back to a fresh Day 1 start.</p>
      <div class="flex justify-end gap-2">
        <button id="cancelResetBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">Cancel</button>
        <button id="confirmResetBtn" type="button" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-extrabold">Reset Data</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="hidden fixed bottom-20 md:bottom-5 right-4 z-50 bg-slate-900 text-white text-xs font-bold px-4 py-2.5 rounded-2xl shadow-xl border border-indigo-500/40"></div>

  <!-- + Add Topic CBT Modal (Zero-Tech Gemini JSON Importer) -->
  <div id="customCbtModal" class="hidden fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[92vh] overflow-y-auto p-5 sm:p-6 shadow-2xl space-y-4">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-emerald-100 text-emerald-800">NO NETLIFY / NO ZIP NEEDED</span>
          <h3 class="text-base sm:text-lg font-extrabold text-slate-900 mt-1">Add New Topic CBT Set (via Gemini)</h3>
          <p class="text-xs text-slate-500">Step 1: Copy the Gemini prompt → Step 2: Paste Gemini's JSON reply below → Instant live CBT test!</p>
        </div>
        <button type="button" id="closeCustomCbtModalBtn" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">Close</button>
      </div>

      <!-- Step 1: Prompt Builder -->
      <div class="p-3.5 rounded-2xl bg-indigo-50/70 border border-indigo-200 space-y-2.5">
        <div class="text-xs font-extrabold text-indigo-900">Step 1 — Generate Prompt for Gemini</div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <input id="ccTopicInput" type="text" placeholder="Topic (e.g. Fundamental Rights)" class="sm:col-span-1 px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs" />
          <select id="ccSubjectSel" class="px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs font-semibold">
            <option value="General Awareness">General Awareness</option>
            <option value="English">English</option>
            <option value="Reasoning">Reasoning</option>
          </select>
          <select id="ccCountSel" class="px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs font-semibold">
            <option value="15">15 Qs (10 min)</option>
            <option value="30" selected>30 Qs (20 min)</option>
            <option value="50">50 Qs (30 min)</option>
          </select>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="ccCopyPromptBtn" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold transition">📋 Copy Gemini Prompt</button>
          <select id="ccCategorySel" class="px-2.5 py-2 rounded-xl border border-indigo-200 bg-white text-xs font-semibold">
            <option value="day_practice">Practice Set (85% gate)</option>
            <option value="remediation">Remediation Set (90% gate)</option>
          </select>
        </div>
      </div>

      <!-- Step 2: Paste JSON -->
      <div class="space-y-2">
        <div class="flex items-center justify-between">
          <label for="ccJsonInput" class="text-xs font-extrabold text-slate-900">Step 2 — Paste Gemini's JSON Reply</label>
          <div class="flex items-center gap-3">
            <button type="button" id="ccExtractJsonBtn" class="px-2 py-0.5 rounded-lg bg-amber-100 hover:bg-amber-200 text-[11px] font-bold text-amber-900 transition">✂️ Extract JSON</button>
            <button type="button" id="ccSampleBtn" class="text-[11px] font-bold text-indigo-600 hover:underline">Load tiny 2-Q sample</button>
          </div>
        </div>
        <textarea id="ccJsonInput" rows="7" placeholder='Paste JSON here (markdown ```json fences are stripped automatically)...' class="w-full p-3 rounded-2xl border border-slate-300 bg-slate-50 font-mono text-[11px] focus:ring-2 focus:ring-emerald-400 focus:outline-none"></textarea>
        <div id="ccStatusMsg" class="hidden text-xs font-bold p-2.5 rounded-xl"></div>
        <div class="flex justify-end gap-2">
          <button type="button" id="ccImportBtn" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-sm">✓ Add to My CBT Tests</button>
        </div>
      </div>

      <!-- Manage Existing Custom Sets -->
      <div class="pt-3 border-t border-slate-200 space-y-2">
        <div class="text-xs font-extrabold text-slate-800">My Added Custom CBT Sets</div>
        <div id="ccCustomList" class="space-y-1.5 text-xs text-slate-500">No custom sets added yet.</div>
      </div>
    </div>
  </div>


  <script>
    const INITIAL_DATA = {"targetDate": "2027-09-01", "habits": [{"id": 1, "name": "🌅 4:00 AM / Morning Routine & Fresh Up", "days": {}}, {"id": 2, "name": "🧘 Meditation / Mindfulness (1 hr)", "days": {}}, {"id": 3, "name": "⚡ Calculation Booster Practice (1 hr)", "days": {}}, {"id": 4, "name": "📐 Quant Class + Practice Sheet", "days": {}}, {"id": 5, "name": "🧠 Reasoning Class + Practice", "days": {}}, {"id": 6, "name": "📖 English Class + Vocab + RC/Cloze/PJ", "days": {}}, {"id": 7, "name": "💪 Workout / Physical Fitness (1 hr)", "days": {}}, {"id": 8, "name": "🌍 GK / GS & Science Revision", "days": {}}, {"id": 9, "name": "🌙 Dinner & On-Time Sleep", "days": {}}], "syllabus": {"Quant": [{"id": "qua_1", "topic": "Arithmetic: Number System (Divisibility, Unit Digit & Remainder Theorem)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_2", "topic": "Arithmetic: Simplification, Fractions & Decimals", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_3", "topic": "Arithmetic: Surds, Indices & Square/Cube Roots", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_4", "topic": "Arithmetic: HCF & LCM", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_5", "topic": "Arithmetic: Percentage (Successive, Election & Population Problems)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_6", "topic": "Arithmetic: Profit, Loss & Dishonest Shopkeeper", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_7", "topic": "Arithmetic: Discount & Marked Price", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_8", "topic": "Arithmetic: Simple Interest (Installments & Rate/Time)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_9", "topic": "Arithmetic: Compound Interest (Half-Yearly, Quarterly & Installments)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_10", "topic": "Arithmetic: Ratio & Proportion (Coins, Income & Variations)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_11", "topic": "Arithmetic: Partnership", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Low"}, {"id": "qua_12", "topic": "Arithmetic: Mixture & Alligation", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_13", "topic": "Arithmetic: Average & Age Problems", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Low"}, {"id": "qua_14", "topic": "Arithmetic: Time & Work (Efficiency, Alternate Days & MDH)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_15", "topic": "Arithmetic: Pipes & Cisterns", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_16", "topic": "Arithmetic: Time, Speed & Distance (Average Speed & Relative Speed)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_17", "topic": "Arithmetic: Trains & Platform Problems", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_18", "topic": "Arithmetic: Boats & Streams and Races", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_19", "topic": "Algebra: Algebraic Identities & Basic Formulas", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_20", "topic": "Algebra: Linear Equations in One & Two Variables", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_21", "topic": "Algebra: Quadratic Equations, Polynomials & Maxima/Minima", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Low"}, {"id": "qua_22", "topic": "Geometry: Lines, Angles & Parallel Lines", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_23", "topic": "Geometry: Triangles (Congruence, Similarity & Centres)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_24", "topic": "Geometry: Quadrilaterals & Polygons", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_25", "topic": "Geometry: Circles (Chords, Tangents & Cyclic Quadrilaterals)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_26", "topic": "Mensuration: 2D Areas & Perimeters (Triangles, Rectangles, Circles)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_27", "topic": "Mensuration: 3D Solids (Cube, Cuboid, Cylinder, Cone, Sphere)", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_28", "topic": "Mensuration: Prism, Pyramid & Frustum of a Cone", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_29", "topic": "Trigonometry: Trigonometric Ratios, Identities & Standard Angles", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_30", "topic": "Trigonometry: Maxima, Minima & Complements", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_31", "topic": "Trigonometry: Heights & Distances", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_32", "topic": "Coordinate Geometry: Distance, Section, Midpoint & Line Equations", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "High"}, {"id": "qua_33", "topic": "Data Interpretation: Bar Graphs, Pie Charts, Line Graphs & Tables", "tier": "Tier 1 & 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_34", "topic": "Statistics: Mean, Median, Mode & Range", "tier": "Tier 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_35", "topic": "Statistics: Variance & Standard Deviation", "tier": "Tier 2", "stages": [false, false, false, false, false, false], "priority": "Medium"}, {"id": "qua_36", "topic": "Probability: Basic Probability, Coins, Dice & Cards", "tier": "Tier 2", "stages": [false, false, false, false, false, false], "priority": "Low"}], "Reasoning": [{"id": "rea_1", "topic": "Verbal: Semantic & Number Analogy", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_2", "topic": "Verbal: Odd One Out / Classification (Word, Number & Letter)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_3", "topic": "Verbal: Number Series (Missing & Wrong Number)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_4", "topic": "Verbal: Alphabet & Repeated Letter Series", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_5", "topic": "Verbal: Coding-Decoding (Letter, Number & Chinese Coding)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_6", "topic": "Verbal: Blood Relations (Pointing, Coded & Family Tree)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_7", "topic": "Verbal: Direction & Distance (Shadows & Turns)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_8", "topic": "Verbal: Syllogism (2 & 3 Statements, Either-Or)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_9", "topic": "Verbal: Venn Diagrams (Logical & Data-Based)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_10", "topic": "Verbal: Order & Ranking", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_11", "topic": "Verbal: Sitting Arrangement (Linear & Circular)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_12", "topic": "Verbal: Floor, Box & Comparison Puzzles", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_13", "topic": "Verbal: Mathematical Operations & BODMAS Sign Interchange", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_14", "topic": "Verbal: Missing Number in Matrix / Figures", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_15", "topic": "Verbal: Word Arrangement (Dictionary Order & Logical Sequence)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_16", "topic": "Verbal: Calendar (Odd Days & Day of Week)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_17", "topic": "Verbal: Clock (Angles, Coincidence & Mirror Time)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_18", "topic": "Verbal: Coded & Direct Inequalities", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_19", "topic": "Critical: Statement & Conclusions", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_20", "topic": "Critical: Statement & Assumptions / Arguments", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_21", "topic": "Critical: Cause & Effect / Course of Action", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_22", "topic": "Non-Verbal: Mirror & Water Images", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_23", "topic": "Non-Verbal: Paper Folding & Cutting", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_24", "topic": "Non-Verbal: Cubes & Dice (Open & Closed Dice)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_25", "topic": "Non-Verbal: Counting of Figures (Triangles, Squares, Lines)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_26", "topic": "Non-Verbal: Embedded Figures", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_27", "topic": "Non-Verbal: Figure Series & Pattern Completion", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_28", "topic": "Non-Verbal: Dot Situation & Figure Matrix", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "rea_29", "topic": "Critical: Emotional & Social Intelligence", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "rea_30", "topic": "Critical: Eligibility & Decision Making", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "rea_31", "topic": "Verbal: Address & Date Matching", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}], "English": [{"id": "eng_1", "topic": "Grammar: Nouns & Numbers/Cases", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_2", "topic": "Grammar: Pronouns & Reflexive/Relative Rules", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_3", "topic": "Grammar: Verbs (Finite, Non-Finite, Gerunds & Infinitives)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_4", "topic": "Grammar: Tenses & Conditional Sentences", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_5", "topic": "Grammar: Subject-Verb Agreement", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_6", "topic": "Grammar: Adjectives & Degrees of Comparison", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_7", "topic": "Grammar: Adverbs & Inversion Rules", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "eng_8", "topic": "Grammar: Articles (A, An, The & Omission)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "eng_9", "topic": "Grammar: Prepositions & Fixed Prepositions", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_10", "topic": "Grammar: Conjunctions & Parallelism", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_11", "topic": "Grammar: Question Tags & Modals", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "eng_12", "topic": "Transformation: Active & Passive Voice", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_13", "topic": "Transformation: Direct & Indirect Speech (Narration)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_14", "topic": "Application: Spot the Error Practice", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_15", "topic": "Application: Sentence Improvement / No Substitution", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_16", "topic": "Application: Single & Double Fill in the Blanks", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_17", "topic": "Vocabulary: High-Frequency Synonyms", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_18", "topic": "Vocabulary: High-Frequency Antonyms", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_19", "topic": "Vocabulary: One-Word Substitution (OWS)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_20", "topic": "Vocabulary: Idioms & Phrases", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_21", "topic": "Vocabulary: Spelling Correction", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_22", "topic": "Vocabulary: Phrasal Verbs", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_23", "topic": "Vocabulary: Homonyms, Homophones & Confusing Words", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_24", "topic": "Comprehension: Cloze Test (Grammar & Context)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "eng_25", "topic": "Comprehension: Para Jumbles (PQRS / Sentence Rearrangement)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "eng_26", "topic": "Comprehension: Reading Comprehension (Story, Editorial & Factual Passages)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}], "General Awareness": [{"id": "gen_1", "topic": "Ancient History: Indus Valley Civilization & Prehistoric Age", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_2", "topic": "Ancient History: Vedic Period, Buddhism & Jainism", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_3", "topic": "Ancient History: Mahajanapadas, Mauryan & Post-Mauryan Empire", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_4", "topic": "Ancient History: Gupta Period & Sangam Age", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_5", "topic": "Ancient History: Post-Gupta Dynasties & Ancient Architecture/Literature", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_6", "topic": "Medieval History: Early Medieval Kingdoms (Cholas, Palas, Rashtrakutas, Rajputs)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_7", "topic": "Medieval History: Delhi Sultanate (Slave, Khilji, Tughlaq, Sayyid, Lodi)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_8", "topic": "Medieval History: Bhakti & Sufi Movements, Vijayanagara & Bahmani", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_9", "topic": "Medieval History: Mughal Empire, Marathas & Advent of Europeans", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_10", "topic": "Modern History: British Expansion, Governor-Generals & Viceroys", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_11", "topic": "Modern History: Revolt of 1857 & Socio-Religious Reform Movements", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_12", "topic": "Modern History: Indian National Movement (1885–1919)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_13", "topic": "Modern History: Gandhian Era (1919–1942) & Revolutionary Movements", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_14", "topic": "Modern History: Quit India, Independence & Constitutional Acts (1773–1947)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_15", "topic": "Polity: Making of Constitution, Preamble & Salient Features", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_16", "topic": "Polity: Union & Territory, Citizenship & Schedules", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_17", "topic": "Polity: Fundamental Rights, DPSP & Fundamental Duties", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_18", "topic": "Polity: President, Vice-President, PM & Council of Ministers", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_19", "topic": "Polity: Parliament (Lok Sabha, Rajya Sabha, Bills & Committees)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_20", "topic": "Polity: State Government (Governor, CM & State Legislature)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_21", "topic": "Polity: Judiciary (Supreme Court, High Courts & Writs)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_22", "topic": "Polity: Constitutional & Non-Constitutional Bodies, Panchayati Raj & Amendments", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_23", "topic": "Geography: Solar System, Earth Motions, Latitudes & Longitudes", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_24", "topic": "Geography: Geomorphology (Rocks, Earthquakes, Volcanoes, Landforms)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_25", "topic": "Geography: Atmosphere, Climate, Winds & Ocean Currents", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_26", "topic": "Geography: Physiographic Divisions of India (Himalayas, Plains, Plateaus, Islands)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_27", "topic": "Geography: Indian Drainage System (Himalayan & Peninsular Rivers, Lakes)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_28", "topic": "Geography: Indian Climate, Monsoon, Soils & Natural Vegetation", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_29", "topic": "Geography: Indian Agriculture, Minerals, Energy & Transport/Census", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_30", "topic": "Economics: Micro vs Macro Basics, Demand-Supply & Market Structures", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_31", "topic": "Economics: National Income (GDP, GNP, NNP, Per Capita Income)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_32", "topic": "Economics: Five-Year Plans, NITI Aayog & Economic Reforms (1991)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_33", "topic": "Economics: Money, Banking, RBI & Monetary Policy", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_34", "topic": "Economics: Inflation, Poverty, Unemployment & Government Schemes", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_35", "topic": "Economics: Union Budget, Fiscal Policy, Taxation (GST) & Balance of Payments", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_36", "topic": "Physics: Units, Dimensions, Motion & Laws of Newton", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_37", "topic": "Physics: Work, Energy, Power, Gravitation & Properties of Matter", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_38", "topic": "Physics: Heat, Thermodynamics, Waves & Sound", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_39", "topic": "Physics: Optics (Reflection, Refraction, Lenses, Mirrors & Human Eye)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_40", "topic": "Physics: Electricity, Magnetism & Modern/Nuclear Physics", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_41", "topic": "Chemistry: Matter, Atomic Structure & Periodic Table", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_42", "topic": "Chemistry: Chemical Bonding, Reactions, Acids, Bases & Salts", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_43", "topic": "Chemistry: Metals, Non-Metals, Alloys & Metallurgy", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_44", "topic": "Chemistry: Carbon Compounds, Everyday Chemistry, Polymers & Fuels", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "gen_45", "topic": "Biology: Cell Structure, Genetics & Classification of Organisms", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_46", "topic": "Biology: Human Systems (Digestive, Respiratory, Circulatory, Excretory, Nervous)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_47", "topic": "Biology: Vitamins, Nutrition, Hormones & Endocrine Glands", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_48", "topic": "Biology: Human Diseases (Viral, Bacterial, Fungal, Protozoan) & Immunity", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_49", "topic": "Biology: Plant Kingdom, Photosynthesis, Plant Hormones & Ecology/Environment", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "gen_50", "topic": "Static GK: Classical & Folk Dances, Music Gharanas & Instruments", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_51", "topic": "Static GK: Fairs, Festivals, Temples & UNESCO World Heritage Sites", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_52", "topic": "Static GK: National Parks, Wildlife Sanctuaries, Tiger Reserves & Ramsar Sites", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_53", "topic": "Static GK: Books & Authors, Important Days & International Organizations", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_54", "topic": "Static GK: Awards & Honours (Padma, Bharat Rotna, Nobel, Sports Awards)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_55", "topic": "Static GK: Sports Terms, Cups, Trophies, Olympics & Key Constitution Articles", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_56", "topic": "Current Affairs: Last 12 Months (Appointments, Schemes, Indices, Defence, Space, Sports)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "gen_57", "topic": "Polity & Law: New Criminal Laws (BNS, BNSS & BSA 2023)", "tier": "Tier 1 & 2", "stages": [false, false, false, false], "priority": "High"}], "Computer & DEST": [{"id": "com_1", "topic": "Basics: Evolution, Generations & Types of Computers", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "com_2", "topic": "Basics: Computer Architecture & Organization (Von Neumann)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Low"}, {"id": "com_3", "topic": "Hardware: CPU, ALU, Control Unit & Registers", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "com_4", "topic": "Hardware: Primary Memory (RAM, ROM, Cache) & Secondary Storage", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_5", "topic": "Hardware: Input/Output Devices, Ports & Memory Units (Bits to YB)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_6", "topic": "Software: System vs Application Software & Operating Systems", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "com_7", "topic": "Software: Windows Explorer, File Extensions & Keyboard Shortcuts", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_8", "topic": "MS Office: MS Word (Formatting, Mail Merge & Shortcuts)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_9", "topic": "MS Office: MS Excel (Formulas, Functions, Charts & Shortcuts)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_10", "topic": "MS Office: MS PowerPoint (Slides, Animations & Shortcuts)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "com_11", "topic": "Networking: LAN, MAN, WAN, Topologies & OSI/TCP-IP Models", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_12", "topic": "Networking: Network Devices (Router, Switch, Hub, Modem, Gateway)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "com_13", "topic": "Internet: Protocols (HTTP, HTTPS, FTP, SMTP, POP3, IMAP), IP & DNS", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_14", "topic": "Internet: Browsers, Email, Cloud Computing & E-Banking/UPI", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "Medium"}, {"id": "com_15", "topic": "Security: Malware, Viruses, Worms, Trojans, Phishing & Firewalls", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}, {"id": "com_16", "topic": "DEST: Data Entry Speed Test Practice (2000 Key Depressions / 15 Mins, 27 WPM)", "tier": "Tier 2", "stages": [false, false, false, false], "priority": "High"}]}, "practiceLog": [], "errors": [{"id": 181, "subject": "General Awareness", "topic": "Polity: Who Regulates Citizenship (Art. 11) & Judiciary Split (Art. 50)?", "rule": "Art. 11 -> Parliament (NOT Home Ministry/President) has exclusive power to regulate citizenship. Art. 50 -> Separation of Judiciary from Executive ('50-50 split'; Art. 49 is monuments).", "samples": "Dec 16 Polity R17 (Skip), R20 (Wrong)", "bucket": "Concept Gap", "misses": 2, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 182, "subject": "General Awareness", "topic": "Polity: RS Retirement Fraction & Min Age (Art. 84), Joint Sitting Chair & 84th Amend?", "rule": "RS 1/3 members retire every 2 yrs (NOT 2/3). RS min age = 30 yrs (LS = 25, Pres/VP/Gov = 35). Speaker of LS presides over Joint Sitting Art. 108 (President summons). 84th Amend (2001) froze LS seats until 2026 (42nd froze until 2000).", "samples": "Dec 16 Polity Q29, Q31, Q33, Q41", "bucket": "Concept Gap", "misses": 4, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 183, "subject": "General Awareness", "topic": "Polity: Who Certifies Money Bill, RS Detention Limit, Budget Art. & Arts. 248/249?", "rule": "Speaker of LS certifies Money Bill (Art. 110); RS can detain max 14 days. Budget = Art. 112 (Annual Financial Statement). Art. 249 = RS 2/3 present & voting lets Parliament legislate on State List. Art. 248 =…", "samples": "Dec 16 Polity Q34, Q36–Q40 (1W / 5S)", "bucket": "Concept Gap", "misses": 6, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 184, "subject": "General Awareness", "topic": "Polity: SC Original/Review/Advisory Arts (131, 137, 143), HC Writs & 1993 Collegium?", "rule": "Art. 131 = SC Original Jurisdiction (Centre-State disputes). Art. 137 = SC Review of own judgments. Art. 143 = President seeks Advisory opinion from SC. Art. 226 = HC Writs (broader than SC Art. 32). Second…", "samples": "Dec 16 Polity Q43, Q45–Q48 (5 Skips)", "bucket": "Concept Gap", "misses": 5, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 185, "subject": "Quant", "topic": "Discount: Net % from Remaining %, Single vs Successive Diff & CP/MP Ratio?", "rule": "Ratio Chain: CP:MP = (100−D) : (100+P) (M45–M50) • Net Disc%: MP:SP fraction chain → Disc% = 100 − Rem% (M28: 125:63 → 49.6%) • Diff Shortcut: Single vs (a,b)% = (a×b)/100 % of MP (M37) • Zero-Disc Trap:…", "samples": "M28, M30, M37, M41, M45-M50", "bucket": "Concept Gap", "misses": 9, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 165, "subject": "English", "topic": "Vocab: Atheist vs Theist, Fratricide vs Patricide, 'By leaps and bounds' & 'Through thick and thin'?", "rule": "Root & Idiom Slips: Atheist = no God vs Theist = believes in God (V10); Fratricide = brother (frater) vs Patricide = father (V17); By leaps and bounds = very rapidly (V23); Through thick and thin = in all circumstances (V32).", "samples": "Dec 15 Vocab V10, V17, V23, V32 (Wrong)", "bucket": "Concept Gap", "misses": 4, "lastMissed": "2026-12-15", "status": "Active"}, {"id": 166, "subject": "General Awareness", "topic": "Polity: 1999 FD Legal Committee, Other Democracy with FDs & Arts. 51A(g)/(h)/(i)/(j)?", "rule": "J.S. Verma Committee (1999) reviewed legal FD enforcement (Swaran Singh = 1976 • penalty suggested by Swaran Singh was dropped by 42nd Amend) • Japan is the only other major democratic constitution with FDs", "samples": "Dec 15 Polity P10, P12 (Skip), P13, P31, P32, P50", "bucket": "Concept Gap", "misses": 6, "lastMissed": "2026-12-15", "status": "Active"}, {"id": 167, "subject": "General Awareness", "topic": "Polity: Arts. 16, 35, 39A, 45 vs 21A, 44th Amend (300A) & Champakam Dorairajan?", "rule": "Art. 35 = exclusive Parliament FR law power (Art. 33 = armed forces) • Art. 16 = equality in public employment (Art. 15 = non-discrimination) • Art. 226 = HC writs", "samples": "Dec 15 Polity P5, P6, P8, P18, P19, P34 (Skip), P48", "bucket": "Concept Gap", "misses": 7, "lastMissed": "2026-12-15", "status": "Active"}, {"id": 168, "subject": "General Awareness", "topic": "Polity: 4th vs 10th Schedule, Objective Resolution Dates, 1st Amend & 36th Amend (Sikkim)?", "rule": "10th Schedule = Anti-Defection (52nd Amend • 9th = land reforms) • 4th Schedule = Rajya Sabha seats (3rd = oaths) • Objective Resolution moved 13 Dec 1946, adopted 22 Jan 1947", "samples": "Dec 15 Polity P15, P16, P26, P42, P46", "bucket": "Reading/Calc Slip", "misses": 5, "lastMissed": "2026-12-15", "status": "Active"}, {"id": 169, "subject": "Quant", "topic": "Calc: Quick Mental Splits for 29×7, 28×7, 67×73 & 96×94?", "rule": "Mental Split (round to 10): 29×7 = (30−1)×7 = 203 • 28×7 = 196 • Vedic (a−d)(a+d) = a²−d² (borrow 1 from a²!): 67×73 = 70²−3² = 4891 • 96×94 = (9×10)|(6×4) = 9024", "samples": "Dec 16 Calc Q2, Q8, Q26, Q30, Q39, Q40", "bucket": "Reading/Calc Slip", "misses": 6, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 170, "subject": "Quant", "topic": "Calc: What are 2/15 & 4/15 in % + Fastest HCF Step for (84×180)/(48×120)?", "rule": "Base Ratio 1/15 = 6.67%: 2/15 = 13.33% | 4/15 = 26.67% • Pair Clean Ratios First (1-step HCF): (84/48)×(180/120) = (7/4)×(3/2) = 21/8 • (96/64)×(150/75) = (3/2)×2 = 3", "samples": "Dec 16 Calc Q57, Q58", "bucket": "Time / Pattern Gap", "misses": 2, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 171, "subject": "Quant", "topic": "P&L Type 04: Selling N items gives Loss/Gain = k items' CP or SP — Formulas?", "rule": "Direct Fraction Lock: Loss on CP → k/N (M4: 2/14 = 1/7 = 14.3%) • Gain on SP → k/(N−k) (M6: 7/35 = 1/5 = 20%) • Loss on SP → k/(N+k) (M3: 5/30 = 1/6 = 16.67%)", "samples": "Dec 16 Maths M4, M6, M7, M8, M10 (Wrong); M9, M11, M12 (Skip)", "bucket": "Concept Gap", "misses": 8, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 172, "subject": "Quant", "topic": "P&L Types 05 & 06: Profit/Loss % on SP & m·SP − CP = n(SP − CP)?", "rule": "Ratio First (check 'on SP'!): 12.5% on SP = 1/8 → CP:SP = 7:8 (M7: 7/8×32000 = 28000) • 16% on SP = 4/25 → CP:SP = 21:25 (M8: 50000) • Direct SP Ratio: (p/q)SP = (100−L) → SP = (100−L)×q/p (no 66.66% decimals!)", "samples": "Dec 16 Maths M22 (Wrong); M15, M16, M17, M18, M23, M24 (Skip)", "bucket": "Time / Pattern Gap", "misses": 7, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 173, "subject": "Quant", "topic": "P&L Types 10–11: Weighted Avg Ratio, Alligation Base & Equal SP Loss Formula?", "rule": "Weighted Ratio: Reduce qty first (e.g. 2:1 above +20:−5 → (40−5)/3 = 11.67%) • Alligation: Convert SP→CP first (M24) • Arrow-Gap Ratio: SP₁ ←(Lu)— CP —(Pu)→ SP₂ (M22: 5:4 → 9u=gap) • Equal SP ±x%: k=(100/x)² →…", "samples": "Dec 16 Maths M28, M36, M41, M46, M48 (Wrong); M30, M37, M42, M45, M47, M49, M50 (Skip)", "bucket": "Concept Gap", "misses": 12, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 174, "subject": "Reasoning", "topic": "Reasoning: n³−n² for 7, Japan Currency, Frugal Antonym, Prime after 7 & +3/Opp Coding?", "rule": "Lock n³-n² series (R11: 7³-7²=294); Japan=Yen (not Yuan, R21); Frugal antonym=Extravagant (not Thrifty, R23); next prime after 7 is 11 (R25: 7×11=77); double-check coding sums & +3 shift (Q29 STAR opp=50, Q42 BAT×2=46, Q48 N+3=Q).", "samples": "Dec 16 Reasoning R11 (Skip), R21, R23, R25, Q29, Q42, Q48 (Wrong)", "bucket": "Reading/Calc Slip", "misses": 7, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 175, "subject": "English", "topic": "English: Can 'will' go inside provided that / unless / until / suppose clauses?", "rule": "NEVER put 'will' inside provided that, unless, until, or suppose clauses (Type 1 -> V1; Type 2 Suppose -> V2). Also 'unless' never takes 'not'.", "samples": "Dec 16 English R12, R18, Q34, Q43, Q48", "bucket": "Concept Gap", "misses": 5, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 176, "subject": "English", "topic": "English: Inverted Type 1 (Should+S+?), 'would rather + than + ?' & 'as if + ?'", "rule": "Don't cross out valid No Error on Inverted Type 1 (Should+S+V1) & Mixed Cond (had+V3 -> would+V1 today); 'would rather + V1 + than + bare V1' (no 'to'); 'as if + V2' (knew).", "samples": "Dec 16 English R6, R7, R11, Q49", "bucket": "Concept Gap", "misses": 4, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 177, "subject": "English", "topic": "English: Hardly/Scarcely pairs with? & 'It is high time + Subject' takes which verb?", "rule": "Hardly/Scarcely ALWAYS pair with 'when' (NOT 'than' — only No sooner takes 'than'); 'It is high time + Subject + V2' (started, NOT have started).", "samples": "Dec 16 English Q28, Q44, Q45", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 178, "subject": "English", "topic": "English: 'since + past year' tense, 'for' vs 'since', 'It is I who ___' & Fraction SVA?", "rule": "Duration takes 'for' (for five years) & 'since + past year' requires Present Perfect Continuous (has been teaching); 'It is I who am' (antecedent I); Fraction SVA follows noun ('book' -> has).", "samples": "Dec 16 English R20, Q30, Q39, Q47", "bucket": "Concept Gap", "misses": 4, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 179, "subject": "English", "topic": "Vocab Polarity: Antonyms of Frugal, Diligent, Ubiquitous, Mitigate & Synonym of Equivocal?", "rule": "Circle ANT/SYN first: Frugal ANT=Extravagant (not Thrifty), Diligent ANT=Indolent, Equivocal SYN=Ambiguous (not Clear), Ubiquitous ANT=Scarce, Mitigate ANT=Aggravate (not Lessen).", "samples": "Dec 16 Vocab R3, R5 (Skip), R13, R14 (Skip), Q37", "bucket": "Reading/Calc Slip", "misses": 5, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 180, "subject": "English", "topic": "Vocab Pairs: Eulogy vs Elegy & Anachronism vs Chronology?", "rule": "EU-logy = good/praise speech for dead (eu=good); Elegy = sad poem of mourning; Anachronism = out of proper time period (ana=against + chron=time), NOT Chronology (time order).", "samples": "Dec 16 Vocab R8, R9, Q18", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-16", "status": "Active"}, {"id": 208, "subject": "General Awareness", "topic": "Aditya-L1: Rocket, Orbit & L1 vs L2?", "rule": "PSLV-C57 (2 Sep 2023) • Halo orbit at Sun–Earth L1 (~1.5M km) • 7 payloads (VELC=corona) • L2 = JWST.", "samples": "Dec 17 Solar Q41, Q42, Q44", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 209, "subject": "General Awareness", "topic": "Star Birth Sequence & Hottest Star Class?", "rule": "Nebula → Protostar (NO fusion yet) → Main Sequence (fusion starts). O-type = hottest (blue); M-type = coolest (red).", "samples": "Dec 17 Solar Q12, Q14, Q15, Q16", "bucket": "Concept Gap", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 210, "subject": "General Awareness", "topic": "Universe Numbers: Age vs Diameter vs 1 Light-Year?", "rule": "Age ≈ 13.8B yrs • Observable Ø ≈ 93B ly • 1 LY = 9.461×10¹² km (distance!) • 1 AU = 1.496×10⁸ km.", "samples": "Dec 17 Solar Q2, Q3, Q7, Q50", "bucket": "Reading/Calc Slip", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 211, "subject": "General Awareness", "topic": "Dwarf Planets (Haumea/Eris) & Halley's Comet?", "rule": "Haumea = oval/ellipsoid • Eris = most massive • Ceres = Asteroid Belt • Halley's (~76 yrs): 1986 → 2061.", "samples": "Dec 17 Solar Q35, Q38, Q47", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 201, "subject": "English", "topic": "Irregular V1–V2–V3: lie/lay, fall/fell, found, broadcast, bear?", "rule": "lie-lay-lain (recline) • lay-laid-laid (put) • fall-fell-fallen • found-founded (setup) • broadcast (same V1/V2/V3) • bear-borne (endure).", "samples": "Dec 17 Verbs Q29, Q36–Q39", "bucket": "Concept Gap", "misses": 5, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 202, "subject": "English", "topic": "Primary Aux & SVA: committee, news, the police?", "rule": "Divided collective noun → plural ('committee were') • 'news' → singular ('has') • 'the police' → plural ('have been').", "samples": "Dec 17 Verbs Q4, Q10, Q13", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 203, "subject": "English", "topic": "Stative Verbs: When NOT to use -ing?", "rule": "State/opinion/possession/sense quality = NO -ing: believe, own, belong, contain, seem, tastes good, smells nice.", "samples": "Dec 17 Verbs Q45, Q49, Q50", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 205, "subject": "English", "topic": "Vocab Polarity & Spelling Traps (Set 5)?", "rule": "A-cc-o-mm-o-date (double c, double m) • Benevolent ANT=Malevolent • Obstinate ANT=Flexible • Meticulous SYN=Thorough.", "samples": "Dec 17 Vocab Q18–Q20, Q25, Q29, Q30", "bucket": "Reading/Calc Slip", "misses": 6, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 206, "subject": "English", "topic": "PQRS Connector Ordering Trick?", "rule": "Find noun intro first → link 'They/such/That' → contrast ('However/In contrast') → close with 'Therefore/Finally'.", "samples": "Dec 17 Vocab Q31, Q32, Q38", "bucket": "Speed / Skip", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 207, "subject": "English", "topic": "Cloze/RC: Tone Match & Main Lesson Rule?", "rule": "Match exact verb collocation ('remediate mistakes', 'compound gains'). In RC, trust the final sentence for main lesson.", "samples": "Dec 17 Vocab Q44, Q46", "bucket": "Reading/Calc Slip", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 212, "subject": "Reasoning", "topic": "Pointing / Introducing Questions: Fast Decode?", "rule": "Always solve BACKWARDS from 'MY': 'only son of my father' = speaker (if male); 'daughter's father' = speaker.", "samples": "Dec 17 BR Q20, Q21, Q26, Q29–Q33", "bucket": "Reading/Calc Slip", "misses": 6, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 213, "subject": "Reasoning", "topic": "Coded Blood Relations (+ / − / × / ÷)?", "rule": "Draw generation arrow right away (+1 parent, 0 sibling/spouse, −1 child) + M/F tag. Check gender of LAST letter carefully!", "samples": "Dec 17 BR Q41, Q42", "bucket": "Concept Gap", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 214, "subject": "Reasoning", "topic": "Family Tree Counting & Minimum Children Trap?", "rule": "Count males = father + sons + grandsons separately (don't skip in-laws' gender!). Never assume gender unless stated.", "samples": "Dec 17 BR Q14, Q46, Q48–Q50", "bucket": "Speed / Skip", "misses": 4, "lastMissed": "2026-12-17", "status": "Active"}], "roadmap": [{"id": 1, "days": "Month 1", "dates": "Dec 17 – Jan 16", "phase": "Foundation & #1 Weightage Locks", "focus": "Quant: Close Calc Stage 1 leaks (1/22–1/29, 4.17%, 26.67%, Vedic borrow, HCF) + Mensuration 2D/3D (3.96/shift, 100%) + Simplification & Surds (3.33/shift, 96%) | GA: Static GK (4.50/shift, 100%) + Polity up to Fundamental Duties (2.71/shift, 92%)", "goal": "Lock the #1 guaranteed marks in Quant & GA and eliminate calculation leakage before Geometry", "gate": "Calc Stage 1 ≥ 54/60 (90%+) • Drills 45+/50", "done": false, "weeks": [{"week": "Week 1", "dates": "Dec 17 – Dec 23", "quant": "Calc Booster Stage 1 leak lock (1/22–1/29, 4.17%, 26.67%, Vedic borrow, HCF) + Mensuration 2D (Triangles, Quadrilaterals, Circles, Sectors)", "ga": "Polity Part I–III: Historical Background, Making of Constitution, Preamble & Fundamental Rights (Art. 12–35)", "target": "Calc Stage 1 ≥ 54/60 (90%+) • 2D Drill 45+/50", "done": false}, {"week": "Week 2", "dates": "Dec 24 – Dec 30", "quant": "Mensuration 2D Mixed PYQs + 3D Basics (Cube, Cuboid, Cylinder, Cone, Sphere & Hemisphere formulas)", "ga": "Polity Part IV–IV(A): DPSP (Art. 36–51), Fundamental Duties (Art. 51A) + Static GK: Classical Dances, Folk Dances & Festivals", "target": "3D Formula blind recall < 3s • Polity FD Quiz 90%+", "done": false}, {"week": "Week 3", "dates": "Dec 31 – Jan 6", "quant": "Mensuration 3D Advanced (Frustum, Prism, Pyramid, Melted/Recast solids & ratio scaling) — high 2026 weightage", "ga": "Static GK High-Frequency: Musical Instruments/Gharanas, Awards & Honours, Books & Authors, National Parks & Ramsar Sites", "target": "Mensuration 2D/3D Mixed 50 PYQs ≥ 45/50", "done": false}, {"week": "Week 4", "dates": "Jan 7 – Jan 16", "quant": "Simplification & Surds/Indices (3.33/shift, 96%): BODMAS, nested roots, rationalization & approximation + Month 1 Blind Revision", "ga": "Static GK: Sports Terms/Trophies, Important Days, UNESCO Sites, HQ/Intl Orgs + Month 1 Polity & Static Mixed Test", "target": "Simplification Drill ≥ 45/50 • GA Static Test ≥ 85%", "done": false}]}, {"id": 2, "days": "Month 2", "dates": "Jan 17 – Feb 16", "phase": "2026 Shockers & New Criminal Laws", "focus": "Quant: Geometry & Coordinate (3.08/shift, 100%) + Trigonometry & Heights & Distances (2.46/shift, 96%) | GA: Polity core sub-clauses & Amendments + BNS / BNSS / BSA 2023 Criminal Laws (1.33/shift, 83%)", "goal": "Neutralize the 2026 high-impact shockers (3D/Geometry/Trig & new criminal laws)", "gate": "45+/50 (90%+) blind • Quant + GA baseline steady", "done": false, "weeks": [{"week": "Week 1", "dates": "Jan 17 – Jan 23", "quant": "Geometry Part 1: Lines, Angles, Triangles (Congruency, Similarity, Incentre/Circumcentre/Centroid/Orthocentre)", "ga": "Polity Core: President, PM, Parliament, Bills, Supreme Court/High Court, Writs & Constitutional Bodies", "target": "Triangle Theorems blind drill ≥ 45/50", "done": false}, {"week": "Week 2", "dates": "Jan 24 – Jan 30", "quant": "Geometry Part 2: Circles (Chords, Tangents, Cyclic Quad), Polygons & Coordinate Geometry (Slope, Distance, Area, Midpoint)", "ga": "Polity Amendments (42nd, 44th, 73rd, 74th, 86th, 101st–106th), Schedules, Emergency & Panchayati Raj", "target": "Geometry + Coordinate 50 PYQs ≥ 45/50", "done": false}, {"week": "Week 3", "dates": "Jan 31 – Feb 6", "quant": "Trigonometry: Ratios, Standard Angles, Identities, Value Putting, Maxima/Minima & Complementary Pairs", "ga": "BNS 2023 (Bharatiya Nyaya Sanhita): Key sections replacing IPC, definitions, offences against women/body/property", "target": "Trig Identities 50 PYQs ≥ 45/50 • BNS Flashcards 90%+", "done": false}, {"week": "Week 4", "dates": "Feb 7 – Feb 16", "quant": "Heights & Distances (ratio triangles 30°-60°-90°, 45°-45°-90°) + Month 2 Advance Maths Mixed Blind Test", "ga": "BNSS 2023 (FIR, Zero FIR, Bail, Arrest, Chargesheet) & BSA 2023 (Electronic Evidence) + Criminal Law PYQ Sprint", "target": "H&D ≥ 45/50 • BNS/BNSS/BSA Quiz ≥ 90%", "done": false}]}, {"id": 3, "days": "Month 3", "dates": "Feb 17 – Mar 16", "phase": "Arithmetic Core & Current Affairs", "focus": "Quant: TSD (1.38/shift) + Ratio, Mixture & Ages (1.29/shift) + SI & CI (1.21/shift, 79%) + P&L/Discount weekly maintenance (already 90% remediation) | GA: Current Affairs & Govt Schemes (2.71/shift, 83%) + Geography & River Basins (2.46/shift, 92%)", "goal": "Finish top Arithmetic chapters with ratio/100-base speed and lock CA + Geography", "gate": "45+/50 (90%+) • Arithmetic ≤ 45s/Q", "done": false, "weeks": [{"week": "Week 1", "dates": "Feb 17 – Feb 23", "quant": "TSD (Time, Speed & Distance): Ratio of speed/time, Avg Speed, Relative Speed, Trains, Races & Boats/Streams", "ga": "Current Affairs (Last 6 Months): Appointments, Awards, Sports Winners, Summits, Defence Exercises & Indexes", "target": "TSD 50 PYQs ≥ 45/50 in ≤ 40m", "done": false}, {"week": "Week 2", "dates": "Feb 24 – Mar 2", "quant": "Ratio & Proportion, Partnership, Ages & Mixture/Alligation (cross-ratio method & replacement chains)", "ga": "Govt Schemes & Ministries (2014–2026 flagship schemes, launch years, eligibility & nodal ministries) + Budget/Eco Survey highlights", "target": "Ratio/Mix/Ages Drill ≥ 45/50 • Schemes Quiz 90%+", "done": false}, {"week": "Week 3", "dates": "Mar 3 – Mar 9", "quant": "Simple Interest & Compound Interest: Tree/Effective-rate %, Half-yearly/Quarterly, Installments & CI−SI gap shortcuts", "ga": "Indian Geography: Himalayan & Peninsular River Basins, Tributaries, Dams, Passes, Peaks, Soils & Monsoon", "target": "SI/CI 50 PYQs ≥ 45/50 • Rivers Map Recall 90%+", "done": false}, {"week": "Week 4", "dates": "Mar 10 – Mar 16", "quant": "P&L/Discount Speed Maintenance (58 PYQs refresh) + Arithmetic Mixed Timed Drill (TSD + Ratio + SI/CI + P&L)", "ga": "World Geography & Environment: Latitudes/Longitudes, Ocean Currents, Atmosphere Layers, Biospheres, Biodiversity & Climate Protocols", "target": "Mixed Arithmetic ≤ 45s/Q • Geo Test ≥ 85%", "done": false}]}, {"id": 4, "days": "Month 4", "dates": "Mar 17 – Apr 16", "phase": "Work/Pipes, Economics & History", "focus": "Quant: Time & Work / Pipes & Cisterns (1.12/shift, 83%) + Mixed Arithmetic timed speed sets (45s/Q cap) | GA: Economics & Planning (2.21/shift, 96%) + History Timeline (1.33/shift, 75%)", "goal": "Complete core Arithmetic, Economics concepts & chronological History recall", "gate": "45+/50 (90%+) • Quant 38+/50 timed", "done": false, "weeks": [{"week": "Week 1", "dates": "Mar 17 – Mar 23", "quant": "Time & Work: Efficiency ratio, LCM method, Alternate Days, Men-Women-Days (MDH) & Work/Wages split", "ga": "Economics Part 1: Five-Year Plans, NITI Aayog, GDP/GNP/NNP, Inflation, Unemployment & Fiscal Policy/FRBM", "target": "Time & Work 50 PYQs ≥ 45/50", "done": false}, {"week": "Week 2", "dates": "Mar 24 – Mar 30", "quant": "Pipes & Cisterns (inlet/outlet/leakage) + Mixed T&W timed speed sets (35–40s/Q target)", "ga": "Economics Part 2: RBI Monetary Policy (Repo/Reverse/CRR/SLR), Banking Reforms, Balance of Payments, Demand/Supply & Market Types", "target": "Pipes ≥ 45/50 • Economics PYQ Test ≥ 88%", "done": false}, {"week": "Week 3", "dates": "Mar 31 – Apr 6", "quant": "Full Arithmetic Revision Sprint #1 (P&L, TSD, Ratio, SI/CI, T&W) — Error Log weak-type targeting", "ga": "Ancient & Medieval History Timeline: Indus Valley, Vedic, Buddhism/Jainism, Maurya/Gupta, Delhi Sultanate & Mughal Architecture/Books", "target": "Arithmetic 50 Qs ≥ 42/50 timed", "done": false}, {"week": "Week 4", "dates": "Apr 7 – Apr 16", "quant": "Quant Sectional Timed Mocks (25 Qs in 22 min) + Advance Maths revision (Mensuration + Geometry weak spots)", "ga": "Modern History (1857–1947): Revolt, INC Sessions, Governor-Generals, Social Reformers, Acts (1909/1919/1935) & Freedom Movements", "target": "Quant Sectional 38+/50 • History Timeline ≥ 85%", "done": false}]}, {"id": 5, "days": "Month 5", "dates": "Apr 17 – May 16", "phase": "Low-Weightage Sweep & General Science", "focus": "Quant: DI (0.96/shift, 54%) + Number System (0.88) + Algebra (0.71) + Average/Stats & Percentage (0.63 combined) | GA: General Science sweep — Biology (0.92), Physics (0.67), Chemistry (0.38/shift)", "goal": "Reach 100% syllabus coverage across Quant & GK/GS with zero skipped chapters", "gate": "Syllabus 100% • Quant 42+/50 & GA 30+/50", "done": false, "weeks": [{"week": "Week 1", "dates": "Apr 17 – Apr 23", "quant": "Data Interpretation (Bar, Pie, Table, Line): Ratio/approximation speed without full multiplication", "ga": "Biology (highest Sci weightage 0.92/shift): Cell, Vitamins/Diseases, Blood/Heart, Hormones, Plant/Animal Kingdoms & Genetics", "target": "DI 20 sets ≥ 90% • Bio PYQs ≥ 88%", "done": false}, {"week": "Week 2", "dates": "Apr 24 – Apr 30", "quant": "Number System: Divisibility (7,11,13,72,88,99), Remainder Theorem, Unit Digit, Factors, LCM/HCF & AP/GP", "ga": "Physics (0.67/shift): SI Units, Optics (Mirrors/Lenses), Electricity (Ohm's/Power), Sound, Waves, Gravitation & Discoveries", "target": "Number System 50 PYQs ≥ 45/50", "done": false}, {"week": "Week 3", "dates": "May 1 – May 7", "quant": "Algebra: Standard identities (x+1/x, a³+b³+c³−3abc), Symmetry/Value-putting & Linear/Quadratic equations", "ga": "Chemistry (0.38/shift): Periodic Table, Acids/Bases/Salts (pH), Metals/Alloys/Ores, Chemical Formulas & Everyday Chemistry", "target": "Algebra 50 PYQs ≥ 45/50 • Chem Formulas 90%+", "done": false}, {"week": "Week 4", "dates": "May 8 – May 16", "quant": "Average/Mean-Median-Mode & Percentage sweep + Full Quant Syllabus Gap Audit", "ga": "General Science Mixed Blind Test + Current Affairs 2-month catch-up (Mar–May)", "target": "Full Syllabus 100% • Quant 42+/50 & GA 30+/50", "done": false}]}, {"id": 6, "days": "Month 6", "dates": "May 17 – Jun 17", "phase": "Full-Shift Blind Mocks & Peak Revision", "focus": "Quant: Daily 2026-pattern blind mocks (<25 min target) + 3D Mensuration/Geometry/Trig formula sprints + Error Log flashcard zero-out | GA: Daily blind mocks (<10 min target) + BNS/BNSS/BSA sections, Static GK & CA revision sprints", "goal": "Lock exam temperament, strict time caps (<25m Quant, <10m GA) & AIR 1 accuracy", "gate": "Quant 45+/50 • GA 34+/50 • 90%+ Acc", "done": false, "weeks": [{"week": "Week 1", "dates": "May 17 – May 23", "quant": "1 Blind Quant Sectional/day (25 Qs in 25m) + Mensuration 2D/3D & Geometry formula sheet revision + same-day Error Log", "ga": "1 Blind GA Sectional/day (25 Qs in 10m) + Full Static GK & Polity Articles rapid revision", "target": "Quant avg 40+/50 (<25m) • GA avg 28+/50", "done": false}, {"week": "Week 2", "dates": "May 24 – May 30", "quant": "Alternate 2026-pattern Full Mocks + Arithmetic speed re-drills (top 10 slowest mistake types from mocks)", "ga": "BNS / BNSS / BSA 2023 final recall + Govt Schemes + Geography River Basins rapid flashcard sprint", "target": "Quant avg 42+/50 • GA avg 30+/50", "done": false}, {"week": "Week 3", "dates": "May 31 – Jun 6", "quant": "Zero-out all pending Quant flashcards in AIR 1 Error Log + Trig/Algebra/Number System short-trick refresh", "ga": "Economics + History Timeline + General Science one-liner rapid revision + Final 6-month CA mega-quiz", "target": "Error Log Pending = 0 • Quant 44+/50", "done": false}, {"week": "Week 4", "dates": "Jun 7 – Jun 17", "quant": "Peak Taper: Light timed drills (alternate days), formula glance only, skip new topics, protect sleep & confidence", "ga": "Peak Taper: High-yield lists only (Amendments, BNS sections, Dances, Awards, Schemes, Biology diseases)", "target": "Exam-Ready: Quant 45+/50 • GA 34+/50 • 90%+ Acc", "done": false}]}]};
    const STORAGE_KEY = 'ssc_smart_planner_v1';

    const STAGE2_FAMILIES = [
      { id: 'f7', name: '/7 Family', sample: '2/7=28.57%, 3/7=42.86%, 4/7=57.14%' },
      { id: 'f86', name: '/8 & /6 Family', sample: '3/8=37.5%, 5/8=62.5%, 5/6=83.33%' },
      { id: 'f911', name: '/9 & /11 Family', sample: '4/9=44.44%, 5/11=45.45%' },
      { id: 'f12', name: '/12 Family', sample: '5/12=41.67%, 7/12=58.33%' },
      { id: 'f15', name: '/15 Family', sample: '2/15=13.33%, 4/15=26.67%, 7/15=46.67%' },
      { id: 'f16', name: '/16 Family', sample: '3/16=18.75%, 5/16=31.25%' }
    ];

    const UNIT_FRACTIONS = Array.from({ length: 29 }, (_, i) => {
      const d = i + 2;
      const pct = +(100 / d).toFixed(2);
      return { d, label: `1/${d}`, pct };
    });

    const SUBJECT_BADGE = {
      'Quant': 'bg-indigo-600 text-white',
      'Reasoning': 'bg-sky-600 text-white',
      'English': 'bg-emerald-600 text-white',
      'General Awareness': 'bg-amber-600 text-white',
      'Computer & DEST': 'bg-violet-600 text-white'
    };

    function defaultState() {
      const clone = JSON.parse(JSON.stringify(INITIAL_DATA));
      clone.stage1Done = {};
      clone.stage2Done = {};
      return clone;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.syllabus && parsed.practiceLog && parsed.habits) {
            if (parsed.priorityVersion !== '2026_cgl_audit_166') {
              Object.keys(INITIAL_DATA.syllabus).forEach(sub => {
                const initList = INITIAL_DATA.syllabus[sub] || [];
                const pMap = {};
                initList.forEach(t => { pMap[t.id] = t.priority; });
                if (!Array.isArray(parsed.syllabus[sub])) parsed.syllabus[sub] = [];
                const existingIds = new Set();
                parsed.syllabus[sub].forEach(t => {
                  existingIds.add(t.id);
                  if (pMap[t.id]) t.priority = pMap[t.id];
                });
                initList.forEach(t => {
                  if (!existingIds.has(t.id)) {
                    parsed.syllabus[sub].push(JSON.parse(JSON.stringify(t)));
                  }
                });
              });
              parsed.priorityVersion = '2026_cgl_audit_166';
              try { localStorage.setItem(STORAGE_KEY, JSON.stringify(parsed)); } catch (e) {}
            }
            if (parsed.roadmapVersion !== '2026_quant_gk_6months_weekly') {
              parsed.roadmap = JSON.parse(JSON.stringify(INITIAL_DATA.roadmap));
              parsed.roadmapVersion = '2026_quant_gk_6months_weekly';
              try { localStorage.setItem(STORAGE_KEY, JSON.stringify(parsed)); } catch (e) {}
            }
            return parsed;
          }
        }
      } catch (e) {}
      const fresh = defaultState();
      fresh.priorityVersion = '2026_cgl_audit_166';
      fresh.roadmapVersion = '2026_quant_gk_6months_weekly';
      return fresh;
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
    }

    let state = loadState();
    let activeTab = 'dashboard';
    let activeSyllabusSubject = 'Quant';
    let trendChartInst = null;
    let syllabusChartInst = null;
    let trendModeFilter = 'All';

    function getSheetMode(s) {
      if (s.mode === 'CBT') return 'CBT';
      if ((s.revTopic && String(s.revTopic).toLowerCase().includes('cbt')) || (s.takeaway && String(s.takeaway).toLowerCase().startsWith('cbt'))) return 'CBT';
      return 'Paper Maths';
    }

    function copyTextSafe(txt, successMsg) {
      const done = () => showToast(successMsg);
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(txt).then(done).catch(() => {
          const ta = document.createElement('textarea');
          ta.value = txt;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          try { document.execCommand('copy'); done(); } catch (e) { showToast('Copy failed — please copy manually'); }
          document.body.removeChild(ta);
        });
      } else {
        const ta = document.createElement('textarea');
        ta.value = txt;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); done(); } catch (e) { showToast('Copy failed — please copy manually'); }
        document.body.removeChild(ta);
      }
    }

    let timerSeconds = 20 * 60;
    let timerPresetSeconds = 20 * 60;
    let timerInterval = null;

    let currentQuizIdx = 5;
    let quizCorrect = 0;
    let quizAttempts = 0;

    let errorViewMode = 'flashcards';
    let fcIndex = 0;
    let fcFlipped = false;
    let fcOrder = [];

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(el._t);
      el._t = setTimeout(() => el.classList.add('hidden'), 2400);
    }

    function playChime() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(660, ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.18);
        gain.gain.setValueAtTime(0.15, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.45);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.45);
      } catch (e) {}
    }

    function esc(str) {
      return String(str ?? '').replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
    }

    function getSheetPct(s) {
      if (s.dayTotal && s.dayTotal > 0 && s.dayCorrect !== null && s.dayCorrect !== undefined) {
        return (s.dayCorrect / s.dayTotal) * 100;
      }
      if (s.revTotal && s.revTotal > 0 && s.revCorrect !== null && s.revCorrect !== undefined) {
        return (s.revCorrect / s.revTotal) * 100;
      }
      return 0;
    }

    function getTodayIso() {
      const d = new Date();
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    const DAILY_AUTOPILOT_SLOTS = [
      { id: 'calc', startMin: 360, endMin: 375, time: '6:00 – 6:15 AM', title: 'Calc Booster Stage 1', desc: '1/22–1/29, 4.17%, 26.67%, Vedic & HCF', tab: 'roadmaps', color: 'amber' },
      { id: 'mens', startMin: 420, endMin: 510, time: '7:00 – 8:30 AM', title: 'Session 2: Mensuration', desc: '2D → 3D mastery (3.96 Qs/shift #1)', tab: 'roadmaps', color: 'indigo' },
      { id: 'live', startMin: 600, endMin: 720, time: '10:00 AM – 12:00 PM', title: 'Session 1: Live Class', desc: 'Quant Core Concept Class (+ Practice Notes)', tab: 'syllabus', color: 'emerald' },
      { id: 'night', startMin: 1260, endMin: 1280, time: '9:00 – 9:20 PM', title: 'Night Lock Re-Drill', desc: 'Blind retry of wrong & slow Qs', tab: 'errors', color: 'rose' }
    ];

    function parseMonthDayRange(rangeStr, baseYear) {
      if (!rangeStr) return null;
      const m = String(rangeStr).match(/([A-Za-z]{3})\s+(\d{1,2})\s*[–-]\s*(?:([A-Za-z]{3})\s+)?(\d{1,2})/);
      if (!m) return null;
      const months = { Jan:0, Feb:1, Mar:2, Apr:3, May:4, Jun:5, Jul:6, Aug:7, Sep:8, Oct:9, Nov:10, Dec:11 };
      const sm = months[m[1]];
      const em = m[3] ? months[m[3]] : sm;
      if (sm === undefined || em === undefined) return null;
      const sd = Number(m[2]);
      const ed = Number(m[4]);
      const sy = (sm === 11 && em === 0) ? baseYear : (sm === 11 ? baseYear : (em < sm ? baseYear : baseYear));
      let sYear = baseYear;
      let eYear = baseYear;
      if (sm >= 11 && em <= 5) { eYear = baseYear + 1; }
      else if (sm <= 5 && em <= 5) { sYear = 2027; eYear = 2027; }
      else if (sm === 11) { sYear = 2026; eYear = 2026; }
      if (m[1] === 'Dec') sYear = 2026;
      if (m[3] === 'Dec' || (!m[3] && m[1] === 'Dec')) eYear = 2026;
      if (['Jan','Feb','Mar','Apr','May','Jun'].includes(m[1])) sYear = 2027;
      if (['Jan','Feb','Mar','Apr','May','Jun'].includes(m[3] || m[1])) eYear = 2027;
      const start = new Date(sYear, sm, sd, 0, 0, 0);
      const end = new Date(eYear, em, ed, 23, 59, 59);
      return { start, end };
    }

    function getActiveRoadmapPosition() {
      const now = new Date();
      const baseYear = now.getFullYear();
      const list = Array.isArray(state.roadmap) ? state.roadmap : [];
      for (let mIdx = 0; mIdx < list.length; mIdx++) {
        const mr = parseMonthDayRange(list[mIdx].dates, baseYear);
        if (mr && now >= mr.start && now <= mr.end) {
          const weeks = Array.isArray(list[mIdx].weeks) ? list[mIdx].weeks : [];
          let activeWIdx = 0;
          for (let wIdx = 0; wIdx < weeks.length; wIdx++) {
            const wr = parseMonthDayRange(weeks[wIdx].dates, baseYear);
            if (wr && now >= wr.start && now <= wr.end) {
              activeWIdx = wIdx;
              break;
            }
          }
          return { mIdx, wIdx: activeWIdx };
        }
      }
      return { mIdx: 0, wIdx: 0 };
    }

    function renderAutopilot() {
      const card = document.getElementById('autopilotCard');
      if (!card) return;
      const now = new Date();
      const curMin = now.getHours() * 60 + now.getMinutes();
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      const h12 = now.getHours() % 12 || 12;
      const ampm = now.getHours() >= 12 ? 'PM' : 'AM';
      const clockBadge = document.getElementById('autopilotClockBadge');
      if (clockBadge) clockBadge.textContent = `${h12}:${mm} ${ampm}`;

      let activeSlot = null;
      let nextSlot = null;
      let nextDiff = Infinity;
      DAILY_AUTOPILOT_SLOTS.forEach(s => {
        if (curMin >= s.startMin && curMin < s.endMin) {
          activeSlot = s;
        } else if (s.startMin > curMin && (s.startMin - curMin) < nextDiff) {
          nextDiff = s.startMin - curMin;
          nextSlot = s;
        }
      });

      const statusPill = document.getElementById('autopilotStatusPill');
      if (statusPill) {
        if (activeSlot) {
          statusPill.textContent = `NOW: ${activeSlot.title}`;
          statusPill.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800';
        } else if (nextSlot) {
          const hrs = Math.floor(nextDiff / 60);
          const mins = nextDiff % 60;
          const waitStr = hrs > 0 ? `${hrs}h ${mins}m` : `${mins}m`;
          statusPill.textContent = `Next: ${nextSlot.title} in ${waitStr}`;
          statusPill.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800';
        } else {
          statusPill.textContent = 'All today slots complete • Tomorrow 6:00 AM Calc';
          statusPill.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-700';
        }
      }

      const colorMap = {
        amber: 'bg-amber-50 border-amber-200 text-amber-900',
        indigo: 'bg-indigo-50 border-indigo-200 text-indigo-900',
        emerald: 'bg-emerald-50 border-emerald-200 text-emerald-900',
        rose: 'bg-rose-50 border-rose-200 text-rose-900'
      };
      const slotsEl = document.getElementById('autopilotSlots');
      if (slotsEl) {
        slotsEl.innerHTML = DAILY_AUTOPILOT_SLOTS.map(s => {
          const isNow = activeSlot && activeSlot.id === s.id;
          const isDone = curMin >= s.endMin;
          return `
            <button type="button" data-jump-tab="${s.tab}" class="jump-tab-btn text-left p-2.5 rounded-xl border transition ${isNow ? 'ring-2 ring-emerald-500 shadow-sm ' + colorMap[s.color] : isDone ? 'bg-slate-50/70 border-slate-200 opacity-70 hover:opacity-100' : 'bg-white border-slate-200 hover:border-indigo-300'}">
              <div class="flex items-center justify-between gap-1">
                <span class="text-[10px] font-extrabold uppercase tracking-wide ${isNow ? 'text-emerald-700' : 'text-slate-500'}">${s.time}</span>
                ${isNow ? '<span class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-emerald-600 text-white">LIVE</span>' : isDone ? '<span class="text-[9px] font-bold text-slate-500">Done</span>' : ''}
              </div>
              <div class="text-xs font-extrabold text-slate-900 mt-0.5">${s.title}</div>
              <div class="text-[10px] text-slate-600 mt-0.5 leading-snug">${s.desc}</div>
            </button>
          `;
        }).join('');
      }

      const weekBar = document.getElementById('autopilotWeekBar');
      if (weekBar && Array.isArray(state.roadmap) && state.roadmap.length > 0) {
        const pos = getActiveRoadmapPosition();
        const m = state.roadmap[pos.mIdx];
        const w = (m.weeks && m.weeks[pos.wIdx]) ? m.weeks[pos.wIdx] : null;
        weekBar.innerHTML = w ? `
          <div class="flex flex-wrap items-center gap-1.5">
            <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-slate-900 text-white">AUTO-TRACKING: ${esc(m.days)} • ${esc(w.week)} (${esc(w.dates)})</span>
            <span class="text-[11px] font-semibold text-indigo-700">Quant: ${esc(w.quant.slice(0, 62))}${w.quant.length > 62 ? '…' : ''}</span>
            <span class="text-slate-300">|</span>
            <span class="text-[11px] font-semibold text-amber-700">GA: ${esc(w.ga.slice(0, 56))}${w.ga.length > 56 ? '…' : ''}</span>
          </div>
          <span class="text-[10px] font-bold text-emerald-700">Gate: ${esc(w.target)}</span>
        ` : '';
      }
    }

    function updateCountdown() {
      const val = state.targetDate || '2027-09-01';
      document.getElementById('targetDateInput').value = val;
      document.getElementById('mobileTargetDateInput').value = val;
      const now = new Date();
      const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const target = new Date(val + 'T00:00:00');
      const diff = Math.max(0, Math.ceil((target - today) / (1000 * 60 * 60 * 24)));
      document.getElementById('daysRemainingBadge').textContent = `${diff} Days`;
      document.getElementById('mobileDaysBadge').textContent = `${diff}d left`;
    }

    function computeSyllabusStats() {
      const perSubject = {};
      let totalPctSum = 0;
      let totalTopics = 0;
      let masteredCount = 0;
      Object.entries(state.syllabus).forEach(([subj, items]) => {
        let sSum = 0;
        let sMastered = 0;
        items.forEach(item => {
          const stages = item.stages || [];
          const pct = stages.length > 0 ? (stages.filter(Boolean).length / stages.length) * 100 : 0;
          sSum += pct;
          if (pct >= 100) sMastered++;
        });
        const avg = items.length > 0 ? sSum / items.length : 0;
        perSubject[subj] = { count: items.length, mastered: sMastered, avg };
        totalPctSum += sSum;
        totalTopics += items.length;
        masteredCount += sMastered;
      });
      return {
        perSubject,
        totalTopics,
        masteredCount,
        overallPct: totalTopics > 0 ? totalPctSum / totalTopics : 0
      };
    }

    function computeHabitStats() {
      const totalPossible = state.habits.length * 31;
      let checked = 0;
      const dayScores = Array(31).fill(0);
      state.habits.forEach(h => {
        for (let d = 1; d <= 31; d++) {
          if (h.days[String(d)]) {
            checked++;
            dayScores[d - 1]++;
          }
        }
      });
      const consistency = totalPossible > 0 ? (checked / totalPossible) * 100 : 0;
      const strongDays = dayScores.filter(c => state.habits.length > 0 && (c / state.habits.length) >= 0.75).length;
      const perfectDays = dayScores.filter(c => c === state.habits.length).length;
      return { checked, totalPossible, consistency, dayScores, strongDays, perfectDays };
    }

    var __plannerAllModulesReady = false;
    const BACKUP_TS_KEY = 'ssc_smart_last_backup_v1';

    function autoTickHabitByKeyword(keyword) {
      if (typeof state === 'undefined' || !Array.isArray(state.habits)) return false;
      const re = new RegExp(keyword, 'i');
      const h = state.habits.find(x => re.test(String(x.name || '')));
      if (!h) return false;
      if (!h.days || typeof h.days !== 'object') h.days = {};
      const dayKey = String(new Date().getDate());
      if (h.days[dayKey]) return false;
      h.days[dayKey] = true;
      if (typeof saveState === 'function') saveState();
      if (typeof renderHabits === 'function') renderHabits();
      return true;
    }

    function renderDashboardPulse() {
      if (!__plannerAllModulesReady) return;
      const strip = document.getElementById('dashPulseStrip');
      if (!strip) return;

      // 1. SRS Flashcards Due Today
      const activeErrs = (state.errors || []).filter(e => e.status === 'Active');
      const todayIso = new Date().toISOString().slice(0, 10);
      let srsDue = 0;
      if (typeof fcSrsState !== 'undefined' && fcSrsState && fcSrsState.cards) {
        activeErrs.forEach(c => {
          const rec = fcSrsState.cards[String(c.id)];
          if (!rec || !rec.due || rec.due <= todayIso) srsDue++;
        });
      } else {
        srsDue = activeErrs.length;
      }

      // 2. Vocab Lab Streak & Review Due Sessions
      const vbSessArr = (typeof VOCAB_SESSIONS !== 'undefined' && Array.isArray(VOCAB_SESSIONS)) ? VOCAB_SESSIONS : [];
      const vbState = (typeof vocabState !== 'undefined' && vocabState) ? vocabState : { sessionScores: {}, streak: 0, masteredWords: {} };
      const vbDone = vbSessArr.filter(s => (vbState.sessionScores && vbState.sessionScores[s.id] || 0) >= 80).length;
      const vbReviewDue = (typeof isSessionReviewDue === 'function') ? vbSessArr.filter(s => isSessionReviewDue(s.id)).length : 0;
      const vbStreak = vbState.streak || 0;

      // 3. Calc Lab Best 60s & Stage 1 %
      const s1Total = (typeof UNIT_FRACTIONS !== 'undefined' && UNIT_FRACTIONS.length) ? UNIT_FRACTIONS.length : 29;
      const s1Done = state.stage1Done ? Object.values(state.stage1Done).filter(Boolean).length : 0;
      const s1Pct = Math.round((s1Done / s1Total) * 100);
      const clBest = (typeof calcLabState !== 'undefined' && calcLabState) ? (calcLabState.best60 || 0) : 0;

      // 4. Typing & DEST Net WPM vs 27 WPM target
      const tySessions = (typeof typingState !== 'undefined' && typingState && Array.isArray(typingState.sessions)) ? typingState.sessions : [];
      const bestNetWpm = tySessions.length ? Math.max(...tySessions.map(s => Number(s.netWpm || s.wpm || 0))) : 0;

      // 5. Syllabus Completion %
      let sylTotal = 0, sylChecked = 0;
      if (state.syllabus && typeof state.syllabus === 'object') {
        Object.values(state.syllabus).forEach(arr => {
          if (!Array.isArray(arr)) return;
          arr.forEach(t => {
            const st = Array.isArray(t.stages) ? t.stages : [];
            sylTotal += st.length;
            sylChecked += st.filter(Boolean).length;
          });
        });
      }
      const sylPct = sylTotal > 0 ? Math.round((sylChecked / sylTotal) * 100) : 0;

      // 6. Today's Habits %
      const dayKey = String(new Date().getDate());
      const hTotal = Array.isArray(state.habits) ? state.habits.length : 0;
      const hDone = hTotal > 0 ? state.habits.filter(h => h.days && h.days[dayKey]).length : 0;
      const hPct = hTotal > 0 ? Math.round((hDone / hTotal) * 100) : 0;

      const pills = [
        { tab: 'errors', label: 'SRS Due', val: `${srsDue} cards`, sub: `${activeErrs.length} active`, cls: srsDue > 0 ? 'bg-rose-50 border-rose-200 text-rose-900' : 'bg-emerald-50 border-emerald-200 text-emerald-900' },
        { tab: 'cbt', subAction: 'vocab', label: 'Vocab Lab', val: `${vbDone}/${vbSessArr.length || 18} · 🔥${vbStreak}d`, sub: vbReviewDue > 0 ? `${vbReviewDue} review due` : 'On schedule', cls: vbReviewDue > 0 ? 'bg-amber-50 border-amber-200 text-amber-900' : 'bg-emerald-50 border-emerald-200 text-emerald-900' },
        { tab: 'roadmaps', label: 'Calc Lab v2', val: `${s1Pct}% S1`, sub: `Best 60s: ${clBest}`, cls: s1Pct >= 90 ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-indigo-50 border-indigo-200 text-indigo-900' },
        { tab: 'typing', label: 'DEST Typing', val: `${bestNetWpm} WPM`, sub: bestNetWpm >= 27 ? '27 WPM met ✓' : 'Target: 27 WPM', cls: bestNetWpm >= 27 ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-violet-50 border-violet-200 text-violet-900' },
        { tab: 'syllabus', label: 'Syllabus', val: `${sylPct}%`, sub: `${sylChecked}/${sylTotal} stages`, cls: 'bg-sky-50 border-sky-200 text-sky-900' },
        { tab: 'habits', label: "Today's Habits", val: `${hDone}/${hTotal}`, sub: `${hPct}% locked`, cls: hPct >= 75 ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-slate-50 border-slate-200 text-slate-900' }
      ];

      strip.innerHTML = pills.map(p => `
        <button type="button" data-pulse-tab="${p.tab}" data-pulse-sub="${p.subAction || ''}" class="dash-pulse-btn p-3 rounded-2xl border text-left transition hover:shadow-sm ${p.cls}">
          <div class="text-[10px] font-extrabold uppercase tracking-wider opacity-75">${esc(p.label)}</div>
          <div class="text-sm font-extrabold mt-0.5 tabular-nums">${esc(p.val)}</div>
          <div class="text-[10px] font-semibold opacity-80 truncate">${esc(p.sub)}</div>
        </button>
      `).join('');

      // Smart "What Next?" Priority Router
      const pendingRem = (Array.isArray(CBT_TESTS) && typeof getCbtSession === 'function')
        ? CBT_TESTS.filter(t => !getCbtSession(t.id).submitted && (t.category === 'remediation' || /rem/i.test(t.id)))
        : [];
      let msg = '🎉 All daily systems caught up — push one Typing or Mock drill!';
      let goTab = 'typing';
      let goSub = '';
      if (srsDue > 0) {
        msg = `Next Priority: Clear <strong>${srsDue} SRS Flashcards due today</strong> to lock weak concepts.`;
        goTab = 'errors';
      } else if (vbReviewDue > 0) {
        msg = `Next Priority: <strong>${vbReviewDue} Vocab session(s) due for spaced recall</strong> (Day 1/3/7).`;
        goTab = 'cbt'; goSub = 'vocab';
      } else if (pendingRem.length > 0) {
        msg = `Next Priority: Complete <strong>${esc(pendingRem[0].title)}</strong> (${pendingRem[0].questions.length} Qs).`;
        goTab = 'cbt';
      } else if (s1Pct < 90) {
        msg = `Next Priority: Push <strong>Calc Stage 1 (${s1Pct}% / 90%)</strong> with a quick 60s Sprint.`;
        goTab = 'roadmaps';
      }
      const snEl = document.getElementById('dashSmartNext');
      const snBtn = document.getElementById('dashSmartNextBtn');
      if (snEl) snEl.innerHTML = msg;
      if (snBtn) { snBtn.dataset.goTab = goTab; snBtn.dataset.goSub = goSub; }

      // Backup Safety Nudge (>= 3 days or never backed up)
      const bkBtn = document.getElementById('dashBackupNudgeBtn');
      if (bkBtn) {
        const lastBk = localStorage.getItem(BACKUP_TS_KEY);
        if (!lastBk) {
          bkBtn.textContent = '⚠ Backup JSON (Never saved)';
          bkBtn.classList.remove('hidden');
        } else {
          const days = Math.floor((Date.now() - new Date(lastBk).getTime()) / 86400000);
          if (days >= 3) {
            bkBtn.textContent = `⚠ Last backup: ${days}d ago`;
            bkBtn.classList.remove('hidden');
          } else {
            bkBtn.classList.add('hidden');
          }
        }
      }
    }

    function renderDashboard() {
      const syl = computeSyllabusStats();
      const hab = computeHabitStats();
      const sheets = state.practiceLog;
      const dayPcts = sheets.map(getSheetPct);
      const avgPractice = dayPcts.length > 0 ? dayPcts.reduce((a, b) => a + b, 0) / dayPcts.length : 0;
      const mastered90 = dayPcts.filter(p => p >= 90).length;
      const activeErrors = state.errors.filter(e => e.status === 'Active').length;

      renderDashboardPulse();
      // Dynamic Command Center Banner
      const todayLabel = new Date().toLocaleDateString('en-IN', { weekday: 'short', day: 'numeric', month: 'short' });
      const pendingCbt = (Array.isArray(CBT_TESTS) && typeof getCbtSession === 'function' && typeof cbtStore === 'object' && cbtStore !== null)
        ? CBT_TESTS.filter(t => !getCbtSession(t.id).submitted)
        : [];
      const nextMile = (state.roadmap || []).find(r => !r.done);
      const bEye = document.getElementById('bannerEyebrow');
      const bTitle = document.getElementById('bannerTitle');
      const bSub = document.getElementById('bannerSub');
      const bCbtTxt = document.getElementById('bannerCbtBtnText');
      const totalCbtCount = Array.isArray(CBT_TESTS) ? CBT_TESTS.length : 0;
      if (bEye && bTitle && bSub) {
        bEye.textContent = `${todayLabel} • ${totalCbtCount === 0 ? 'Add Your First CBT Set' : (pendingCbt.length ? `${pendingCbt.length} CBT Test${pendingCbt.length > 1 ? 's' : ''} Pending` : 'All CBT Sets Completed 🎉')}`;
        bTitle.textContent = nextMile
          ? `${nextMile.days}: ${nextMile.focus.length > 74 ? nextMile.focus.slice(0, 74) + '…' : nextMile.focus}`
          : 'All 14-Day Roadmap Milestones Completed! 🎯';
        bSub.textContent = totalCbtCount === 0
          ? `Use "+ Add Topic CBT" to import custom topic tests • ${activeErrors} active error flashcards ready.`
          : (pendingCbt.length
            ? `Pending CBT: ${pendingCbt.map(t => `${t.subject === 'General Awareness' ? 'Polity' : t.subject} (${t.questions.length})`).join(', ')} • ${activeErrors} active error flashcards ready.`
            : `All ${totalCbtCount} CBT sets finished • ${activeErrors} active error flashcards ready for a 5-min drill.`);
      }
      if (bCbtTxt) {
        bCbtTxt.textContent = totalCbtCount === 0 ? 'Open CBT Hub' : (pendingCbt.length ? `Start CBT (${pendingCbt.length})` : 'Review CBT');
      }

      const kpis = [
        { label: 'Syllabus Mastery', val: `${syl.overallPct.toFixed(1)}%`, sub: `${syl.masteredCount} / ${syl.totalTopics} topics 100%`, color: 'text-violet-700', cardBg: 'bg-gradient-to-br from-violet-50/95 via-white to-fuchsia-50/70 border-violet-200/80', iconBg: 'bg-gradient-to-br from-violet-600 to-fuchsia-600 text-white shadow-sm', border: 'border-t-violet-500', icon: 'book-open' },
        { label: 'Sheets Logged', val: `${sheets.length}`, sub: `Avg ${avgPractice.toFixed(1)}% accuracy`, color: 'text-sky-700', cardBg: 'bg-gradient-to-br from-sky-50/95 via-white to-indigo-50/70 border-sky-200/80', iconBg: 'bg-gradient-to-br from-sky-500 to-blue-600 text-white shadow-sm', border: 'border-t-sky-500', icon: 'file-check-2' },
        { label: '90% Gate Passes', val: `${mastered90} / ${sheets.length}`, sub: `${sheets.length - mastered90} locked in Re-Drill`, color: 'text-emerald-700', cardBg: 'bg-gradient-to-br from-emerald-50/95 via-white to-teal-50/70 border-emerald-200/80', iconBg: 'bg-gradient-to-br from-emerald-500 to-teal-600 text-white shadow-sm', border: 'border-t-emerald-500', icon: 'shield-check' },
        { label: 'Active Error Leaks', val: `${activeErrors}`, sub: `${state.errors.length - activeErrors} fixed recently`, color: 'text-rose-700', cardBg: 'bg-gradient-to-br from-rose-50/95 via-white to-pink-50/70 border-rose-200/80', iconBg: 'bg-gradient-to-br from-rose-500 to-pink-600 text-white shadow-sm', border: 'border-t-rose-500', icon: 'alert-triangle' },
        { label: 'Dec Habit Score', val: `${hab.consistency.toFixed(1)}%`, sub: `${hab.checked} / ${hab.totalPossible} check-ins`, color: 'text-amber-700', cardBg: 'bg-gradient-to-br from-amber-50/95 via-white to-orange-50/70 border-amber-200/80', iconBg: 'bg-gradient-to-br from-amber-500 to-orange-500 text-white shadow-sm', border: 'border-t-amber-500', icon: 'flame' }
      ];

      document.getElementById('dashboardKpis').innerHTML = kpis.map(k => `
        <div class="glass-card kpi-card ${k.cardBg} border-t-4 ${k.border} p-4 flex flex-col justify-between">
          <div class="flex items-center justify-between gap-2">
            <span class="text-[11px] sm:text-xs font-extrabold uppercase tracking-wide text-slate-600">${k.label}</span>
            <span class="w-8 h-8 rounded-xl ${k.iconBg} flex items-center justify-center shrink-0">
              <i data-lucide="${k.icon}" class="w-4 h-4"></i>
            </span>
          </div>
          <div class="mt-2.5">
            <div class="text-2xl sm:text-[26px] font-black tracking-tight ${k.color}">${k.val}</div>
            <div class="text-[11px] font-medium text-slate-600 mt-0.5">${k.sub}</div>
          </div>
        </div>
      `).join('');

      const trendSheets = trendModeFilter === 'All'
        ? sheets
        : sheets.filter(s => getSheetMode(s) === trendModeFilter);
      const recent = trendSheets.slice(-16);
      const labels = recent.map(s => `${s.date.slice(5)} ${s.subject.slice(0, 3)}${getSheetMode(s) === 'CBT' ? '•C' : ''}`);
      const values = recent.map(s => +getSheetPct(s).toFixed(1));
      const gateLine = recent.map(() => 90);

      if (trendChartInst) trendChartInst.destroy();
      const trendCtx = document.getElementById('trendChart');
      if (trendCtx && window.Chart) {
        trendChartInst = new Chart(trendCtx, {
          type: 'line',
          data: {
            labels,
            datasets: [
              {
                label: 'Score %',
                data: values,
                borderColor: '#4f46e5',
                backgroundColor: 'rgba(79,70,229,0.12)',
                fill: true,
                tension: 0.3,
                pointRadius: 4,
                pointBackgroundColor: values.map(v => v >= 90 ? '#10b981' : '#e11d48')
              },
              {
                label: '90% Mastery Gate',
                data: gateLine,
                borderColor: '#10b981',
                borderDash: [6, 4],
                borderWidth: 2,
                pointRadius: 0,
                fill: false
              }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
              y: { min: 30, max: 100, ticks: { callback: v => v + '%' } },
              x: { ticks: { maxRotation: 45, minRotation: 30, font: { size: 10 } } }
            },
            plugins: { legend: { position: 'bottom', labels: { boxWidth: 12, font: { size: 11 } } } }
          }
        });
      }

      if (syllabusChartInst) syllabusChartInst.destroy();
      const sylCtx = document.getElementById('syllabusChart');
      if (sylCtx && window.Chart) {
        const subjs = Object.keys(syl.perSubject);
        syllabusChartInst = new Chart(sylCtx, {
          type: 'bar',
          data: {
            labels: subjs.map(s => s === 'General Awareness' ? 'GK / GA' : s === 'Computer & DEST' ? 'Computer' : s),
            datasets: [{
              label: 'Mastery %',
              data: subjs.map(s => +syl.perSubject[s].avg.toFixed(1)),
              backgroundColor: ['#4f46e5', '#0ea5e9', '#10b981', '#f59e0b', '#8b5cf6'],
              borderRadius: 10
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
              y: { min: 0, max: 100, ticks: { callback: v => v + '%' } }
            },
            plugins: { legend: { display: false } }
          }
        });
      }
    }

    function renderHabits() {
      const hab = computeHabitStats();
      document.getElementById('habitStatsRow').innerHTML = `
        <div class="p-3 rounded-2xl bg-indigo-50 border border-indigo-100">
          <div class="text-[11px] font-bold text-indigo-700">Consistency</div>
          <div class="text-xl font-extrabold text-indigo-950">${hab.consistency.toFixed(1)}%</div>
        </div>
        <div class="p-3 rounded-2xl bg-emerald-50 border border-emerald-100">
          <div class="text-[11px] font-bold text-emerald-700">Check-Ins</div>
          <div class="text-xl font-extrabold text-emerald-950">${hab.checked} / ${hab.totalPossible}</div>
        </div>
        <div class="p-3 rounded-2xl bg-amber-50 border border-amber-100">
          <div class="text-[11px] font-bold text-amber-700">Strong (≥75%)</div>
          <div class="text-xl font-extrabold text-amber-950">${hab.strongDays} d</div>
        </div>
        <div class="p-3 rounded-2xl bg-slate-100 border border-slate-200">
          <div class="text-[11px] font-bold text-slate-600">Perfect (100%)</div>
          <div class="text-xl font-extrabold text-slate-900">${hab.perfectDays} d</div>
        </div>
      `;

      const weeks = [
        { label: 'Wk 1 (1–7)', start: 1, end: 7 },
        { label: 'Wk 2 (8–14)', start: 8, end: 14 },
        { label: 'Wk 3 (15–21)', start: 15, end: 21 },
        { label: 'Wk 4 (22–28)', start: 22, end: 28 },
        { label: 'Wk 5 (29–31)', start: 29, end: 31 }
      ];
      document.getElementById('weeklyHabitBars').innerHTML = weeks.map(w => {
        let c = 0;
        const max = (w.end - w.start + 1) * state.habits.length;
        for (let d = w.start; d <= w.end; d++) c += hab.dayScores[d - 1];
        const pct = max > 0 ? (c / max) * 100 : 0;
        return `
          <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200">
            <div class="flex justify-between text-[11px] font-bold text-slate-700 mb-1">
              <span>${w.label}</span>
              <span>${pct.toFixed(0)}%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-200 rounded-full overflow-hidden">
              <div class="h-1.5 bg-indigo-600 rounded-full" style="width:${pct.toFixed(1)}%"></div>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('todayHabitsQuickGrid').innerHTML = state.habits.map((h, idx) => {
        const done = !!h.days['16'];
        return `
          <button type="button" data-quick-habit="${idx}" class="quick-habit-btn text-left p-2.5 rounded-xl border text-xs font-semibold flex items-center justify-between gap-2 transition ${done ? 'bg-emerald-50 border-emerald-300 text-emerald-950' : 'bg-white border-slate-200 text-slate-700 hover:border-indigo-300'}">
            <span class="truncate">${esc(h.name)}</span>
            <span class="w-5 h-5 rounded-md flex items-center justify-center shrink-0 text-[11px] font-extrabold ${done ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-400'}">${done ? '✓' : ''}</span>
          </button>
        `;
      }).join('');

      let head = '<thead><tr class="border-b border-slate-200 text-slate-500"><th class="py-2 pr-3 text-left sticky left-0 bg-white z-10 min-w-[210px]">Daily Habit (9 Slots)</th>';
      for (let d = 1; d <= 31; d++) {
        const isToday = d === 16;
        head += `<th class="py-2 px-0.5 text-center font-semibold ${isToday ? 'text-indigo-700 bg-indigo-50 rounded-t' : ''}">${d}</th>`;
      }
      head += '<th class="py-2 pl-3 text-right font-semibold">%</th></tr></thead>';

      let body = '<tbody class="divide-y divide-slate-100">';
      state.habits.forEach((h, idx) => {
        let count = 0;
        let row = `<tr><td class="py-2 pr-3 font-medium text-slate-800 sticky left-0 bg-white z-10">${esc(h.name)}</td>`;
        for (let d = 1; d <= 31; d++) {
          const checked = !!h.days[String(d)];
          if (checked) count++;
          row += `<td class="py-1.5 px-0.5 text-center">
            <button type="button" data-habit-idx="${idx}" data-day="${d}" class="habit-cell rounded-lg border flex items-center justify-center mx-auto ${checked ? 'bg-emerald-500 border-emerald-600 text-white font-bold' : 'bg-slate-50 border-slate-200 text-transparent hover:border-indigo-400'}">✓</button>
          </td>`;
        }
        const pct = (count / 31) * 100;
        row += `<td class="py-2 pl-3 text-right font-bold text-slate-700">${pct.toFixed(0)}%</td></tr>`;
        body += row;
      });
      body += '</tbody>';
      document.getElementById('habitTable').innerHTML = head + body;
    }

    function renderPractice() {
      const subjFilter = document.getElementById('practiceSubjectFilter').value;
      const gateFilter = document.getElementById('practiceGateFilter').value;
      const modeFilterEl = document.getElementById('practiceModeFilter');
      const modeFilter = modeFilterEl ? modeFilterEl.value : 'All';
      const rows = [...state.practiceLog].reverse().filter(s => {
        if (subjFilter !== 'All' && s.subject !== subjFilter) return false;
        const pct = getSheetPct(s);
        const gate = pct >= 90 ? 'Mastered' : 'Re-Drill';
        if (gateFilter !== 'All' && gate !== gateFilter) return false;
        if (modeFilter !== 'All' && getSheetMode(s) !== modeFilter) return false;
        return true;
      });
      document.getElementById('practiceCountBadge').textContent = `Showing ${rows.length} of ${state.practiceLog.length}`;

      // Mobile cards
      document.getElementById('practiceMobileCards').innerHTML = rows.map(s => {
        const pct = getSheetPct(s);
        const passed = pct >= 90;
        const scoreText = s.dayTotal ? `${s.dayCorrect}/${s.dayTotal}` : (s.revTotal ? `${s.revCorrect}/${s.revTotal}` : '—');
        const topicText = s.dayTopic && s.dayTopic !== '—' ? s.dayTopic : s.revTopic;
        const badge = SUBJECT_BADGE[s.subject] || 'bg-slate-800 text-white';
        return `
          <div class="p-3.5 rounded-2xl border ${passed ? 'border-emerald-200 bg-emerald-50/30' : 'border-slate-200 bg-white'} space-y-1.5">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-1.5">
                <span class="px-2 py-0.5 rounded-md text-[10px] font-bold ${badge}">${esc(s.subject)}</span>
                <span class="px-1.5 py-0.5 rounded-md text-[9px] font-extrabold ${getSheetMode(s) === 'CBT' ? 'bg-teal-100 text-teal-800' : 'bg-slate-100 text-slate-600'}">${getSheetMode(s) === 'CBT' ? 'CBT' : 'Paper'}</span>
                <span class="text-[11px] font-semibold text-slate-500">${esc(s.date)}</span>
              </div>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${passed ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">${scoreText} • ${pct.toFixed(1)}%</span>
            </div>
            <div class="text-xs font-bold text-slate-900">${esc(topicText)}</div>
            ${s.takeaway ? `<p class="text-[11px] text-slate-600 leading-relaxed">${esc(s.takeaway)}</p>` : ''}
          </div>
        `;
      }).join('') || '<div class="py-6 text-center text-xs text-slate-500">No sheets match this filter.</div>';

      // Desktop table
      document.getElementById('practiceTableBody').innerHTML = rows.map(s => {
        const pct = getSheetPct(s);
        const passed = pct >= 90;
        const scoreText = s.dayTotal ? `${s.dayCorrect}/${s.dayTotal}` : (s.revTotal ? `${s.revCorrect}/${s.revTotal} (Rev)` : '—');
        const topicText = s.dayTopic && s.dayTopic !== '—' ? s.dayTopic : s.revTopic;
        return `
          <tr class="hover:bg-slate-50">
            <td class="py-2.5 px-3 font-medium text-slate-600 whitespace-nowrap">${esc(s.date)}</td>
            <td class="py-2.5 px-3 font-bold text-slate-800 whitespace-nowrap">${esc(s.subject)}</td>
            <td class="py-2.5 px-3 text-slate-800 max-w-xs">${esc(topicText)}</td>
            <td class="py-2.5 px-3 text-right font-extrabold text-slate-900 whitespace-nowrap">${scoreText}</td>
            <td class="py-2.5 px-3 text-right font-extrabold ${passed ? 'text-emerald-700' : 'text-rose-700'}">${pct.toFixed(1)}%</td>
            <td class="py-2.5 px-3 text-slate-600 whitespace-nowrap">${esc(s.time)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold ${passed ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">${passed ? 'Mastered ≥90%' : 'Re-Drill'}</span>
            </td>
            <td class="py-2.5 px-3 text-slate-600 max-w-sm">${esc(s.takeaway)}</td>
          </tr>
        `;
      }).join('') || '<tr><td colspan="8" class="py-6 text-center text-slate-500">No sheets match this filter.</td></tr>';
    }

    const expandedRoadmapMonths = new Set(); let roadmapAutoExpanded = false;

    // ==================== CALC LAB v2 & ROADMAP EXTRAS ====================
    const CALCLAB_STORAGE_KEY = 'ssc_smart_calclab_v1';
    let calcLabState = loadCalcLabState();
    let clActiveMode = 'frac_pct';
    let clCurrentPrompt = null; // { mode, key, promptLabel, question, answerStr, answerNum, hint }
    let clSprintActive = false;
    let clSprintLeft = 60;
    let clSprintInterval = null;
    let clSprintScore = 0;
    let clSprintAttempts = 0;
    let clQStartTs = Date.now();
    let clTotalMs = 0;
    let clTimedCount = 0;
    let clAutoNextTimer = null;

    function loadCalcLabState() {
      try {
        const raw = localStorage.getItem(CALCLAB_STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          return {
            best60: Number(parsed.best60 || 0),
            weakLeaks: parsed.weakLeaks && typeof parsed.weakLeaks === 'object' ? parsed.weakLeaks : {},
            weekScores: parsed.weekScores && typeof parsed.weekScores === 'object' ? parsed.weekScores : {}
          };
        }
      } catch (e) {}
      return { best60: 0, weakLeaks: {}, weekScores: {} };
    }

    function saveCalcLabState() {
      try { localStorage.setItem(CALCLAB_STORAGE_KEY, JSON.stringify(calcLabState)); } catch (e) {}
    }

    function gcdInt(a, b) {
      a = Math.abs(a); b = Math.abs(b);
      while (b) { const t = a % b; a = b; b = t; }
      return a;
    }

    function buildCalcQuestion(mode, forcedKey) {
      const m = mode || clActiveMode;
      if (m === 'frac_pct') {
        const item = forcedKey
          ? (UNIT_FRACTIONS.find(f => f.label === forcedKey) || UNIT_FRACTIONS[Math.floor(Math.random() * UNIT_FRACTIONS.length)])
          : UNIT_FRACTIONS[Math.floor(Math.random() * UNIT_FRACTIONS.length)];
        return {
          mode: 'frac_pct', key: item.label, promptLabel: 'Convert to %',
          question: item.label, answerNum: Number(item.pct), answerStr: item.pct + '%',
          fracD: item.d, placeholder: 'Enter % (e.g. 14.29)', hint: 'Type to 2 decimals (e.g. 14.29%)'
        };
      }
      if (m === 'pct_frac') {
        const item = forcedKey
          ? (UNIT_FRACTIONS.find(f => f.label === forcedKey) || UNIT_FRACTIONS[Math.floor(Math.random() * UNIT_FRACTIONS.length)])
          : UNIT_FRACTIONS[Math.floor(Math.random() * UNIT_FRACTIONS.length)];
        return {
          mode: 'pct_frac', key: item.label, promptLabel: 'Convert % → Unit Fraction',
          question: item.pct + '%', answerNum: null, answerStr: item.label,
          fracD: item.d, placeholder: 'Enter fraction (e.g. 1/7)', hint: 'Type as 1/n (e.g. 1/7)'
        };
      }
      if (m === 'squares') {
        let n = 11 + Math.floor(Math.random() * 30);
        if (forcedKey && /^\d+²$/.test(forcedKey)) n = parseInt(forcedKey, 10);
        return {
          mode: 'squares', key: n + '²', promptLabel: 'Square (11²–40²)',
          question: n + '²', answerNum: n * n, answerStr: String(n * n),
          placeholder: 'Enter square (e.g. 729)', hint: 'Exact integer value'
        };
      }
      if (m === 'cubes') {
        let n = 2 + Math.floor(Math.random() * 19);
        if (forcedKey && /^\d+³$/.test(forcedKey)) n = parseInt(forcedKey, 10);
        return {
          mode: 'cubes', key: n + '³', promptLabel: 'Cube (2³–20³)',
          question: n + '³', answerNum: n * n * n, answerStr: String(n * n * n),
          placeholder: 'Enter cube (e.g. 2197)', hint: 'Exact integer value'
        };
      }
      if (m === 'vedic') {
        let x = 101 + Math.floor(Math.random() * 889);
        if (forcedKey && forcedKey.startsWith('1000−')) {
          const parsed = parseInt(forcedKey.replace('1000−', ''), 10);
          if (!isNaN(parsed)) x = parsed;
        }
        return {
          mode: 'vedic', key: '1000−' + x, promptLabel: 'Vedic Complement (All from 9, last from 10)',
          question: '1000 − ' + x, answerNum: 1000 - x, answerStr: String(1000 - x),
          placeholder: 'Enter result', hint: 'Subtract digits from 9, last from 10'
        };
      }
      // Diff-HCF
      let a = 24, b = 36;
      if (forcedKey && forcedKey.startsWith('HCF(')) {
        const parts = forcedKey.slice(4, -1).split(',').map(s => parseInt(s.trim(), 10));
        if (parts.length === 2 && !isNaN(parts[0]) && !isNaN(parts[1])) { a = parts[0]; b = parts[1]; }
      } else {
        const gPool = [4, 6, 7, 8, 9, 11, 12, 13, 14, 15, 16, 18];
        const g = gPool[Math.floor(Math.random() * gPool.length)];
        const m1 = 3 + Math.floor(Math.random() * 8);
        let m2 = m1 + 1 + Math.floor(Math.random() * 4);
        while (gcdInt(m1, m2) !== 1) m2++;
        a = g * m1; b = g * m2;
      }
      const gAns = gcdInt(a, b);
      return {
        mode: 'hcf', key: `HCF(${a},${b})`, promptLabel: 'Difference Method HCF',
        question: `HCF(${a}, ${b})`, answerNum: gAns, answerStr: String(gAns),
        placeholder: 'Enter HCF', hint: `Diff = ${Math.abs(b - a)} — find largest factor dividing both`
      };
    }

    function renderCalcLabWeakLeaks() {
      const box = document.getElementById('clWeakLeaksList');
      if (!box) return;
      const entries = Object.entries(calcLabState.weakLeaks || {})
        .filter(([, v]) => v && v.count > 0)
        .sort((a, b) => b[1].count - a[1].count)
        .slice(0, 6);
      if (!entries.length) {
        box.innerHTML = '<span>No misses logged yet.</span>';
        return;
      }
      box.innerHTML = entries.map(([k, v]) => `
        <button type="button" data-leak-key="${esc(k)}" data-leak-mode="${esc(v.mode || 'frac_pct')}" class="cl-leak-btn px-2 py-0.5 rounded-full bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-800 font-bold transition">
          ${esc(k)} <span class="text-rose-500">(${v.count})</span>
        </button>
      `).join('');
    }

    function renderCalcLabHUD() {
      const bestEl = document.getElementById('clBestBadge');
      if (bestEl) bestEl.textContent = `Best 60s: ${calcLabState.best60 || 0}`;
      const avgEl = document.getElementById('clAvgSec');
      if (avgEl) avgEl.textContent = clTimedCount > 0 ? (clTotalMs / clTimedCount / 1000).toFixed(1) + 's/Q' : '—';
      const timerEl = document.getElementById('clSprintTimer');
      if (timerEl) timerEl.textContent = `${clSprintLeft}s`;
      document.querySelectorAll('#clModeBar .cl-mode-btn').forEach(btn => {
        const active = btn.dataset.clMode === clActiveMode;
        btn.className = `cl-mode-btn px-2.5 py-1 rounded-full text-[11px] font-bold transition ${active ? 'bg-indigo-600 text-white' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}`;
      });
      renderCalcLabWeakLeaks();
    }

    function setCalcMode(mode) {
      clActiveMode = mode;
      nextQuizQuestion();
      renderCalcLabHUD();
    }

    function stopCalcSprint(saveBest) {
      if (clSprintInterval) { clearInterval(clSprintInterval); clSprintInterval = null; }
      const wasActive = clSprintActive;
      clSprintActive = false;
      const btn = document.getElementById('clSprintBtn');
      if (btn) {
        btn.textContent = '⚡ Start 60s Sprint';
        btn.className = 'px-2.5 py-1 rounded-lg bg-amber-500 hover:bg-amber-600 text-white font-extrabold transition';
      }
      if (saveBest && wasActive) {
        if (clSprintScore > (calcLabState.best60 || 0)) {
          calcLabState.best60 = clSprintScore;
          saveCalcLabState();
          showToast(`New 60s Calc Sprint Best: ${clSprintScore}!`);
        } else {
          if (autoTickHabitByKeyword('calc')) showToast(`60s Sprint done + Calc Habit ticked!`); else showToast(`60s Sprint done: ${clSprintScore}/${clSprintAttempts} correct`);
        }
        const fb = document.getElementById('quizFeedback');
        if (fb) fb.textContent = `Sprint finished: ${clSprintScore}/${clSprintAttempts} correct · Best: ${calcLabState.best60}`;
      }
      clSprintLeft = 60;
      renderCalcLabHUD();
    }

    function startCalcSprint() {
      if (clSprintActive) { stopCalcSprint(false); return; }
      clSprintActive = true;
      clSprintLeft = 60;
      clSprintScore = 0;
      clSprintAttempts = 0;
      clTotalMs = 0;
      clTimedCount = 0;
      const btn = document.getElementById('clSprintBtn');
      if (btn) {
        btn.textContent = '■ Stop Sprint';
        btn.className = 'px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-700 text-white font-extrabold transition';
      }
      nextQuizQuestion();
      renderCalcLabHUD();
      const inp = document.getElementById('quizInput');
      if (inp) inp.focus();
      clSprintInterval = setInterval(() => {
        clSprintLeft--;
        const timerEl = document.getElementById('clSprintTimer');
        if (timerEl) timerEl.textContent = `${clSprintLeft}s`;
        if (clSprintLeft <= 0) stopCalcSprint(true);
      }, 1000);
    }

    let rmViewMode = 'cards'; // 'cards' | 'timeline' | 'mission'
    const RM_MONTH_THEMES = [
      { ring: 'border-indigo-400', badge: 'bg-indigo-600 text-white', soft: 'bg-indigo-50 text-indigo-800 border-indigo-200', bar: 'bg-indigo-600', icon: '🏗️', short: 'Foundation' },
      { ring: 'border-sky-400', badge: 'bg-sky-600 text-white', soft: 'bg-sky-50 text-sky-800 border-sky-200', bar: 'bg-sky-600', icon: '📐', short: 'Geometry' },
      { ring: 'border-emerald-400', badge: 'bg-emerald-600 text-white', soft: 'bg-emerald-50 text-emerald-800 border-emerald-200', bar: 'bg-emerald-600', icon: '⚡', short: 'Speed Core' },
      { ring: 'border-amber-400', badge: 'bg-amber-600 text-white', soft: 'bg-amber-50 text-amber-800 border-amber-200', bar: 'bg-amber-500', icon: '🧬', short: 'Deep GA' },
      { ring: 'border-rose-400', badge: 'bg-rose-600 text-white', soft: 'bg-rose-50 text-rose-800 border-rose-200', bar: 'bg-rose-600', icon: '🔥', short: 'Mock Push' },
      { ring: 'border-violet-400', badge: 'bg-violet-600 text-white', soft: 'bg-violet-50 text-violet-800 border-violet-200', bar: 'bg-violet-600', icon: '🏆', short: 'Final Lock' }
    ];
    const RM_RANKS = [
      { min: 0, name: 'RECRUIT', icon: '⚡' },
      { min: 1000, name: 'INSPECTOR TRAINEE', icon: '🛡️' },
      { min: 2250, name: 'SUB-INSPECTOR', icon: '⭐' },
      { min: 3500, name: 'TIER-1 CONTENDER', icon: '🔥' },
      { min: 5000, name: 'ASO FINALIST', icon: '💎' },
      { min: 6500, name: 'AIR-1 CANDIDATE', icon: '👑' },
      { min: 8000, name: 'SSC CGL CONQUEROR', icon: '🏆' }
    ];

    function spawnRmConfetti(originEl) {
      const rect = originEl ? originEl.getBoundingClientRect() : { left: window.innerWidth / 2, top: window.innerHeight / 2 };
      const colors = ['#f59e0b', '#10b981', '#6366f1', '#06b6d4', '#f43f5e', '#eab308'];
      for (let i = 0; i < 18; i++) {
        const dot = document.createElement('span');
        dot.className = 'rm-confetti-dot';
        dot.style.left = (rect.left + (rect.width || 0) / 2) + 'px';
        dot.style.top = (rect.top + (rect.height || 0) / 2) + 'px';
        dot.style.background = colors[i % colors.length];
        const angle = (Math.PI * 2 * i) / 18 + (Math.random() * 0.3);
        const dist = 45 + Math.random() * 65;
        dot.style.setProperty('--dx', `${Math.round(Math.cos(angle) * dist)}px`);
        dot.style.setProperty('--dy', `${Math.round(Math.sin(angle) * dist - 35)}px`);
        document.body.appendChild(dot);
        setTimeout(() => dot.remove(), 900);
      }
    }

    function computeRmXp(list) {
      let doneWeeks = 0;
      let doneMonths = 0;
      list.forEach(m => {
        if (m.done) doneMonths++;
        (Array.isArray(m.weeks) ? m.weeks : []).forEach(w => { if (w.done) doneWeeks++; });
      });
      const stamped = Object.values((calcLabState && calcLabState.weekScores) || {}).filter(v => String(v || '').trim().length > 0).length;
      const xp = doneWeeks * 250 + doneMonths * 500 + stamped * 100;
      let rank = RM_RANKS[0];
      let nextRank = RM_RANKS[1];
      for (let i = 0; i < RM_RANKS.length; i++) {
        if (xp >= RM_RANKS[i].min) {
          rank = RM_RANKS[i];
          nextRank = RM_RANKS[i + 1] || null;
        }
      }
      return { xp, rank, nextRank, doneWeeks, doneMonths, stamped };
    }

    function renderRmQuestTrack(list, activePos) {
      const track = document.getElementById('rmQuestTrack');
      if (!track) return;
      const parts = [];
      list.forEach((m, idx) => {
        const theme = RM_MONTH_THEMES[idx % RM_MONTH_THEMES.length];
        const isDone = !!m.done;
        const isActive = idx === activePos.mIdx && !isDone;
        const weeks = Array.isArray(m.weeks) ? m.weeks : [];
        const wd = weeks.filter(w => w.done).length;
        const nodeCls = isDone
          ? 'bg-emerald-500 border-emerald-300 text-slate-950'
          : (isActive ? 'bg-indigo-600 border-amber-300 text-white rm-node-active' : 'bg-slate-800 border-slate-600 text-slate-300 hover:border-indigo-400');
        parts.push(`
          <button type="button" data-rm-jump="${idx}" class="rm-jump-btn flex flex-col items-center gap-1 shrink-0 group focus:outline-none" title="${esc(m.days)} — ${esc(m.phase)}">
            <span class="w-11 h-11 rounded-2xl border-2 flex items-center justify-center text-base font-extrabold transition group-hover:scale-105 ${nodeCls}">
              ${isDone ? '✓' : theme.icon}
            </span>
            <span class="text-[10px] font-extrabold ${isActive ? 'text-amber-300' : (isDone ? 'text-emerald-300' : 'text-indigo-200/80')}">${esc(m.days.replace('Month ', 'M'))} · ${theme.short}</span>
            <span class="text-[9px] font-bold ${isActive ? 'text-white bg-indigo-500/80 px-1.5 rounded-full' : 'text-slate-400'}">${isActive ? 'YOU ARE HERE' : `${wd}/${weeks.length || 4} wks`}</span>
          </button>
        `);
        if (idx < list.length - 1) {
          parts.push(`<div class="flex-1 h-1.5 rounded-full min-w-[24px] ${isDone ? 'bg-gradient-to-r from-emerald-400 to-cyan-400' : 'bg-white/15'}"></div>`);
        }
      });
      parts.push(`
        <div class="flex-1 h-1.5 rounded-full min-w-[20px] ${list.every(m => m.done) ? 'bg-amber-400' : 'bg-white/15'}"></div>
        <div class="flex flex-col items-center gap-1 shrink-0">
          <span class="w-11 h-11 rounded-2xl border-2 flex items-center justify-center text-lg ${list.every(m => m.done) ? 'bg-amber-400 border-amber-200' : 'bg-slate-800 border-amber-500/40'}">🏆</span>
          <span class="text-[10px] font-extrabold text-amber-300">Jun 17</span>
          <span class="text-[9px] font-bold text-slate-400">Exam Ready</span>
        </div>
      `);
      track.innerHTML = parts.join('');
    }

    function updateRoadmapExtras(activePos) {
      const list = Array.isArray(state.roadmap) ? state.roadmap : [];
      let totalWeeks = 0;
      let doneWeeks = 0;
      list.forEach(m => {
        const ws = Array.isArray(m.weeks) ? m.weeks : [];
        totalWeeks += ws.length;
        doneWeeks += ws.filter(w => w.done).length;
      });
      const wkBadge = document.getElementById('rmWeekCountBadge');
      if (wkBadge) wkBadge.textContent = `${doneWeeks} / ${totalWeeks || 24} Weeks`;

      const { xp, rank, nextRank } = computeRmXp(list);
      const rankEl = document.getElementById('rmRankBadge');
      if (rankEl) rankEl.textContent = `${rank.icon} ${rank.name}`;
      const xpEl = document.getElementById('rmXpValue');
      if (xpEl) xpEl.textContent = `${xp.toLocaleString()} XP`;
      const xpCap = document.getElementById('rmXpCaption');
      if (xpCap) {
        xpCap.textContent = nextRank
          ? `${xp.toLocaleString()} / ${nextRank.min.toLocaleString()} XP to ${nextRank.name}`
          : `${xp.toLocaleString()} XP · MAX RANK UNLOCKED 🏆`;
      }
      const endDt = new Date(2027, 5, 17); // Jun 17, 2027
      const nowDt = new Date();
      nowDt.setHours(0, 0, 0, 0);
      const daysLeft = Math.max(0, Math.ceil((endDt - nowDt) / 86400000));
      const dlEl = document.getElementById('rmDaysLeftBadge');
      if (dlEl) dlEl.textContent = `${daysLeft}d to Jun 17`;

      const paceBadge = document.getElementById('rmPaceBadge');
      if (paceBadge) {
        const start = new Date(2026, 11, 17); // Dec 17, 2026
        const daysElapsed = Math.floor((nowDt - start) / 86400000);
        const expected = Math.max(0, Math.min(totalWeeks || 24, daysElapsed < 0 ? 0 : Math.floor(daysElapsed / 7) + 1));
        const diff = doneWeeks - expected;
        if (diff > 0) {
          paceBadge.textContent = `Ahead +${diff} wk`;
          paceBadge.className = 'text-[11px] font-extrabold text-cyan-200 bg-cyan-500/20 border border-cyan-400/30 px-2.5 py-0.5 rounded-full';
        } else if (diff === 0) {
          paceBadge.textContent = 'On Track';
          paceBadge.className = 'text-[11px] font-extrabold text-emerald-300 bg-emerald-500/20 border border-emerald-400/30 px-2.5 py-0.5 rounded-full';
        } else {
          paceBadge.textContent = `Behind ${diff} wk`;
          paceBadge.className = 'text-[11px] font-extrabold text-rose-200 bg-rose-500/25 border border-rose-400/40 px-2.5 py-0.5 rounded-full';
        }
      }
      renderRmQuestTrack(list, activePos);
      document.querySelectorAll('#rmViewBar .rm-view-btn').forEach(btn => {
        const act = btn.dataset.rmView === rmViewMode;
        btn.className = `rm-view-btn px-3 py-1.5 rounded-xl text-xs transition ${act ? 'font-extrabold bg-white text-indigo-700 shadow-sm' : 'font-bold text-slate-600 hover:text-slate-900'}`;
      });
    }

    function checkCalcLabAnswer() {
      if (!clCurrentPrompt) { nextQuizQuestion(); return; }
      const inp = document.getElementById('quizInput');
      const raw = (inp ? inp.value : '').trim();
      if (!raw) return;

      const elapsed = Math.min(60000, Math.max(100, Date.now() - clQStartTs));
      clTotalMs += elapsed;
      clTimedCount++;
      quizAttempts++;
      if (clSprintActive) clSprintAttempts++;

      let ok = false;
      if (clCurrentPrompt.mode === 'frac_pct') {
        const val = parseFloat(raw.replace('%', ''));
        ok = !isNaN(val) && Math.abs(val - clCurrentPrompt.answerNum) <= 0.15;
        if (ok && clCurrentPrompt.fracD) {
          state.stage1Done[String(clCurrentPrompt.fracD)] = true;
          saveState();
          renderRoadmaps();
        }
      } else if (clCurrentPrompt.mode === 'pct_frac') {
        const norm = raw.replace(/\s+/g, '');
        ok = norm === clCurrentPrompt.answerStr;
        if (!ok && norm.includes('/')) {
          const [p1, p2] = norm.split('/').map(Number);
          if (p1 && p2 && clCurrentPrompt.fracD && Math.abs(p1 / p2 - 1 / clCurrentPrompt.fracD) < 0.0001) ok = true;
        }
      } else {
        const val = parseFloat(raw);
        ok = !isNaN(val) && Math.abs(val - clCurrentPrompt.answerNum) < 0.001;
      }

      const fb = document.getElementById('quizFeedback');
      if (ok) {
        quizCorrect++;
        if (clSprintActive) clSprintScore++;
        if (calcLabState.weakLeaks[clCurrentPrompt.key]) {
          calcLabState.weakLeaks[clCurrentPrompt.key].count = Math.max(0, calcLabState.weakLeaks[clCurrentPrompt.key].count - 1);
          if (calcLabState.weakLeaks[clCurrentPrompt.key].count === 0) delete calcLabState.weakLeaks[clCurrentPrompt.key];
          saveCalcLabState();
        }
        if (fb) fb.textContent = `✓ Spot on! ${clCurrentPrompt.question} = ${clCurrentPrompt.answerStr} (${(elapsed / 1000).toFixed(1)}s)`;
        if (clAutoNextTimer) clearTimeout(clAutoNextTimer);
        clAutoNextTimer = setTimeout(() => { nextQuizQuestion(); }, clSprintActive ? 220 : 650);
      } else {
        const prev = calcLabState.weakLeaks[clCurrentPrompt.key] || { mode: clCurrentPrompt.mode, count: 0 };
        prev.count += 1;
        prev.mode = clCurrentPrompt.mode;
        calcLabState.weakLeaks[clCurrentPrompt.key] = prev;
        saveCalcLabState();
        if (fb) fb.textContent = `✗ Exact: ${clCurrentPrompt.question} = ${clCurrentPrompt.answerStr} (added to Weak Leaks)`;
      }

      document.getElementById('quizScoreBadge').textContent = `${quizCorrect} / ${quizAttempts}`;
      renderCalcLabHUD();
    }

    function renderRoadmaps() {
      const activePos = getActiveRoadmapPosition();
      if (!roadmapAutoExpanded && Array.isArray(state.roadmap) && state.roadmap.length > 0) {
        expandedRoadmapMonths.add(activePos.mIdx);
        roadmapAutoExpanded = true;
      }
      const done = state.roadmap.filter(r => r.done).length;
      const pct = state.roadmap.length > 0 ? (done / state.roadmap.length) * 100 : 0;
      document.getElementById('roadmapProgressText').textContent = `${done} / ${state.roadmap.length} Months Done (${pct.toFixed(0)}%)`;
      document.getElementById('roadmapProgressBar').style.width = `${pct}%`;
      updateRoadmapExtras(activePos);

      const roadmapSubjectStyle = (label) => {
        const l = (label || '').toLowerCase();
        if (l.includes('quant')) return 'bg-indigo-100 text-indigo-800 border-indigo-200';
        if (l.includes('reasoning')) return 'bg-sky-100 text-sky-800 border-sky-200';
        if (l.includes('english')) return 'bg-emerald-100 text-emerald-800 border-emerald-200';
        if (l === 'ga' || l.includes('general awareness')) return 'bg-amber-100 text-amber-800 border-amber-200';
        if (l.includes('computer') || l.includes('dest')) return 'bg-violet-100 text-violet-800 border-violet-200';
        return 'bg-slate-200 text-slate-800 border-slate-300';
      };

      const rmContainer = document.getElementById('roadmapList');
      if (rmViewMode === 'timeline') {
        rmContainer.className = 'relative pl-5 space-y-2.5 border-l-2 border-indigo-200 ml-2';
        rmContainer.innerHTML = state.roadmap.flatMap((r, idx) => {
          const theme = RM_MONTH_THEMES[idx % RM_MONTH_THEMES.length];
          const weeks = Array.isArray(r.weeks) ? r.weeks : [];
          return weeks.map((w, wIdx) => {
            const isCurr = idx === activePos.mIdx && wIdx === activePos.wIdx;
            const scoreVal = (calcLabState.weekScores && calcLabState.weekScores[idx + '_' + wIdx]) || '';
            return `
              <div class="relative p-3.5 rounded-2xl border transition ${w.done ? 'bg-emerald-50/70 border-emerald-200' : (isCurr ? 'bg-indigo-50/70 border-indigo-400 ring-2 ring-indigo-200' : 'bg-white border-slate-200')}">
                <span class="absolute -left-[27px] top-4 w-3.5 h-3.5 rounded-full border-2 border-white ${w.done ? 'bg-emerald-500' : (isCurr ? 'bg-indigo-600 rm-node-active' : 'bg-slate-300')}"></span>
                <div class="flex items-start justify-between gap-3">
                  <div class="space-y-1 min-w-0 flex-1">
                    <div class="flex items-center gap-1.5 flex-wrap">
                      <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${theme.badge}">${esc(r.days)} · ${esc(w.week)}</span>
                      <span class="text-[10px] font-semibold text-slate-500">${esc(w.dates)}</span>
                      ${isCurr ? '<span class="px-2 py-0.5 rounded-full text-[9px] font-extrabold bg-amber-400 text-slate-950">ACTIVE MISSION</span>' : ''}
                      ${scoreVal ? `<span class="px-2 py-0.5 rounded-full text-[9px] font-extrabold bg-slate-800 text-amber-300">${esc(scoreVal)}</span>` : ''}
                    </div>
                    <div class="text-xs text-slate-700 ${w.done ? 'line-through text-slate-400' : ''}"><span class="font-extrabold text-indigo-700">Quant:</span> ${esc(w.quant)}</div>
                    <div class="text-xs text-slate-700 ${w.done ? 'line-through text-slate-400' : ''}"><span class="font-extrabold text-amber-700">GA:</span> ${esc(w.ga)}</div>
                    <div class="text-[10px] font-bold text-emerald-700">Gate: ${esc(w.target)}</div>
                  </div>
                  <input type="checkbox" data-roadmap-idx="${idx}" data-week-idx="${wIdx}" ${w.done ? 'checked' : ''} class="roadmap-week-chk w-5 h-5 accent-emerald-600 cursor-pointer shrink-0 mt-1" />
                </div>
              </div>
            `;
          });
        }).join('');
        renderCalcLabHUD();
        return;
      }

      if (rmViewMode === 'mission') {
        rmContainer.className = 'grid grid-cols-1 gap-4';
        const m = state.roadmap[activePos.mIdx];
        const w = m && Array.isArray(m.weeks) ? m.weeks[activePos.wIdx] : null;
        if (m && w) {
          const theme = RM_MONTH_THEMES[activePos.mIdx % RM_MONTH_THEMES.length];
          const scoreVal = (calcLabState.weekScores && calcLabState.weekScores[activePos.mIdx + '_' + activePos.wIdx]) || '';
          rmContainer.innerHTML = `
            <div class="rounded-3xl p-5 sm:p-6 bg-white border-2 ${theme.ring} shadow-lg space-y-4">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="px-3 py-1 rounded-full text-xs font-extrabold ${theme.badge}">${theme.icon} ${esc(m.days)} · ${esc(w.week)}</span>
                  <span class="text-xs font-bold text-slate-500">${esc(w.dates)}</span>
                  <span class="px-2.5 py-0.5 rounded-full text-[10px] font-extrabold bg-amber-400 text-slate-950">CURRENT FOCUS</span>
                </div>
                <label class="inline-flex items-center gap-2 text-xs font-extrabold text-emerald-700 cursor-pointer bg-emerald-50 px-3 py-1.5 rounded-xl border border-emerald-200">
                  <input type="checkbox" data-roadmap-idx="${activePos.mIdx}" data-week-idx="${activePos.wIdx}" ${w.done ? 'checked' : ''} class="roadmap-week-chk w-4 h-4 accent-emerald-600" />
                  ${w.done ? 'Mission Cleared (+250 XP)!' : 'Mark Week Cleared (+250 XP)'}
                </label>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div class="p-4 rounded-2xl bg-indigo-50/80 border border-indigo-200 space-y-1">
                  <div class="text-[11px] font-extrabold uppercase tracking-wider text-indigo-700">Quant Objective</div>
                  <div class="text-sm font-semibold text-slate-800 leading-snug">${esc(w.quant)}</div>
                </div>
                <div class="p-4 rounded-2xl bg-amber-50/80 border border-amber-200 space-y-1">
                  <div class="text-[11px] font-extrabold uppercase tracking-wider text-amber-800">GK/GS Objective</div>
                  <div class="text-sm font-semibold text-slate-800 leading-snug">${esc(w.ga)}</div>
                </div>
              </div>
              <div class="flex flex-wrap items-center justify-between gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200">
                <div class="text-xs font-extrabold text-emerald-700">Boss Gate: ${esc(w.target)}</div>
                <div class="flex items-center gap-1.5">
                  <input type="text" data-score-key="${activePos.mIdx}_${activePos.wIdx}" value="${esc(scoreVal)}" placeholder="Stamp score (e.g. Calc 54/60)" class="rm-score-input w-48 px-2.5 py-1.5 rounded-xl border border-slate-300 bg-white text-xs" />
                  <button type="button" data-score-save="${activePos.mIdx}_${activePos.wIdx}" class="rm-score-save-btn px-3 py-1.5 rounded-xl bg-slate-900 hover:bg-indigo-600 text-white text-xs font-extrabold">Save (+100 XP)</button>
                </div>
              </div>
              <div class="flex flex-wrap gap-2">
                <button type="button" data-rm-launch="calc_sprint" class="rm-launch-btn px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-extrabold shadow-sm">⚡ Launch 60s Calc Sprint</button>
                <button type="button" data-rm-launch="flashcards" class="rm-launch-btn px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow-sm">🗂 GA Flashcards</button>
                <button type="button" data-rm-launch="cbt" class="rm-launch-btn px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold shadow-sm">🖥 Open GA CBT</button>
                <button type="button" data-rm-launch="typing" class="rm-launch-btn px-3.5 py-2 rounded-xl bg-violet-600 hover:bg-violet-700 text-white text-xs font-extrabold shadow-sm">⌨ DEST Typing Drill</button>
              </div>
            </div>
          `;
        }
        renderCalcLabHUD();
        return;
      }

      rmContainer.className = 'grid grid-cols-1 md:grid-cols-2 gap-3.5';
      rmContainer.innerHTML = state.roadmap.map((r, idx) => {
        const parts = String(r.focus || '').split('|').map(p => p.trim()).filter(Boolean);
        const focusHtml = parts.map(part => {
          const colonIdx = part.indexOf(':');
          if (colonIdx > 0 && colonIdx < 24) {
            const subLabel = part.slice(0, colonIdx).trim();
            const subDetail = part.slice(colonIdx + 1).trim();
            return `<div class="flex items-start gap-2 text-xs leading-snug ${r.done ? 'line-through text-slate-400' : 'text-slate-700'}">
              <span class="px-2 py-0.5 rounded-md text-[10px] font-extrabold border shrink-0 mt-0.5 ${roadmapSubjectStyle(subLabel)}">${esc(subLabel)}</span>
              <span>${esc(subDetail)}</span>
            </div>`;
          }
          return `<div class="text-xs font-bold text-slate-800 ${r.done ? 'line-through text-slate-400' : ''}">${esc(part)}</div>`;
        }).join('');

        const weeks = Array.isArray(r.weeks) ? r.weeks : [];
        const weeksDone = weeks.filter(w => w.done).length;
        const isOpen = expandedRoadmapMonths.has(idx);
        const weeksHtml = weeks.length > 0 && isOpen ? `
          <div class="mt-3 pt-3 border-t border-slate-200/80 grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            ${weeks.map((w, wIdx) => `
              <div class="p-3 rounded-xl border transition ${w.done ? 'bg-emerald-50/70 border-emerald-200' : 'bg-slate-50/80 border-slate-200 hover:border-indigo-300'}">
                <div class="flex items-start justify-between gap-2">
                  <div class="w-full min-w-0 space-y-1.5">
                    <div class="flex items-center gap-1.5 flex-wrap">
                      <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-slate-800 text-white">${esc(w.week)}</span>
                      <span class="text-[10px] font-semibold text-slate-500">${esc(w.dates)}</span>
                      ${idx === activePos.mIdx && wIdx === activePos.wIdx ? '<span class="px-1.5 py-0.5 rounded-full text-[9px] font-extrabold bg-indigo-600 text-white">THIS WEEK</span>' : ''}
                    </div>
                    <div class="flex items-start gap-1.5 text-[11px] leading-snug ${w.done ? 'line-through text-slate-400' : 'text-slate-700'}">
                      <span class="px-1.5 py-0.5 rounded text-[9px] font-extrabold border shrink-0 mt-0.5 bg-indigo-100 text-indigo-800 border-indigo-200">Quant</span>
                      <span>${esc(w.quant)}</span>
                    </div>
                    <div class="flex items-start gap-1.5 text-[11px] leading-snug ${w.done ? 'line-through text-slate-400' : 'text-slate-700'}">
                      <span class="px-1.5 py-0.5 rounded text-[9px] font-extrabold border shrink-0 mt-0.5 bg-amber-100 text-amber-800 border-amber-200">GA</span>
                      <span>${esc(w.ga)}</span>
                    </div>
                    <div class="text-[10px] font-bold text-emerald-700 pt-0.5">Gate: ${esc(w.target)}</div>
                    <div class="flex items-center gap-1.5 pt-1">
                      <input type="text" data-score-key="${idx}_${wIdx}" value="${esc((calcLabState.weekScores && calcLabState.weekScores[idx + '_' + wIdx]) || '')}" placeholder="Score stamp (e.g. Calc 54/60 · M2D 44/50)" class="rm-score-input flex-1 min-w-0 px-2 py-1 rounded-lg border border-slate-200 bg-white text-[10px] text-slate-700" />
                      <button type="button" data-score-save="${idx}_${wIdx}" class="rm-score-save-btn px-2 py-1 rounded-lg bg-slate-800 hover:bg-indigo-600 text-white text-[10px] font-bold shrink-0">Save</button>
                    </div>
                    ${idx === activePos.mIdx && wIdx === activePos.wIdx ? `
                      <div class="flex flex-wrap gap-1 pt-1">
                        <button type="button" data-rm-launch="calc_sprint" class="rm-launch-btn px-2 py-0.5 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-900 text-[9px] font-extrabold">⚡ 60s Calc Sprint</button>
                        <button type="button" data-rm-launch="flashcards" class="rm-launch-btn px-2 py-0.5 rounded-full bg-emerald-100 hover:bg-emerald-200 text-emerald-900 text-[9px] font-extrabold">🗂 GA Flashcards</button>
                        <button type="button" data-rm-launch="cbt" class="rm-launch-btn px-2 py-0.5 rounded-full bg-indigo-100 hover:bg-indigo-200 text-indigo-900 text-[9px] font-extrabold">🖥 GA CBT</button>
                        <button type="button" data-rm-launch="typing" class="rm-launch-btn px-2 py-0.5 rounded-full bg-violet-100 hover:bg-violet-200 text-violet-900 text-[9px] font-extrabold">⌨ DEST Typing</button>
                      </div>
                    ` : ''}
                  </div>
                  <input type="checkbox" data-roadmap-idx="${idx}" data-week-idx="${wIdx}" ${w.done ? 'checked' : ''} class="roadmap-week-chk w-4 h-4 accent-emerald-600 cursor-pointer shrink-0 mt-0.5" title="Mark ${esc(w.week)} complete" />
                </div>
              </div>
            `).join('')}
          </div>
        ` : '';

        const theme = RM_MONTH_THEMES[idx % RM_MONTH_THEMES.length];
        const segBar = weeks.length > 0 ? `<div class="grid grid-cols-${weeks.length} gap-1 mt-2">${weeks.map(w => `<span class="h-1.5 rounded-full ${w.done ? 'bg-emerald-500' : 'bg-slate-200'}"></span>`).join('')}</div>` : '';
        return `
        <div id="rmMonthCard_${idx}" class="${isOpen ? 'md:col-span-2 ring-2 ring-indigo-200' : ''} p-4 rounded-2xl border-l-4 ${r.done ? 'border-l-emerald-500 bg-emerald-50/70 border-emerald-200' : `border-l-indigo-500 bg-white border-slate-200 hover:shadow-md`} border transition">
          <div data-roadmap-toggle="${idx}" class="flex items-start justify-between gap-2 cursor-pointer select-none">
            <div class="w-full min-w-0">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold ${r.done ? 'bg-emerald-600 text-white' : theme.badge}">${r.done ? '✓' : theme.icon} ${esc(r.days)} • ${esc(r.dates)}</span>
                <span class="text-[11px] font-extrabold text-slate-800">${esc(r.phase)}</span>
                ${weeks.length > 0 ? `<span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${weeksDone === weeks.length ? 'bg-emerald-100 text-emerald-800' : theme.soft} border">${weeksDone}/${weeks.length} wks</span>` : ''}
              </div>
              ${segBar}
              <div class="mt-2.5 space-y-1.5">${focusHtml}</div>
              <p class="text-[11px] text-slate-600 mt-2.5"><strong>Goal:</strong> ${esc(r.goal)}</p>
              <div class="flex items-center justify-between gap-2 flex-wrap mt-1.5">
                <div class="text-[11px] font-bold text-emerald-700">Gate: ${esc(r.gate)}</div>
                ${weeks.length > 0 ? `<span class="inline-flex items-center gap-1 text-[11px] font-extrabold text-indigo-600 hover:text-indigo-800">${isOpen ? 'Hide 4-Week Breakdown ▲' : 'Click for 4-Week Breakdown ▼'}</span>` : ''}
              </div>
            </div>
            <input type="checkbox" data-roadmap-idx="${idx}" ${r.done ? 'checked' : ''} class="roadmap-chk w-5 h-5 accent-emerald-600 cursor-pointer shrink-0 mt-1" title="Mark ${esc(r.days)} complete" />
          </div>
          ${weeksHtml}
        </div>`;
      }).join('');

      const s1Count = UNIT_FRACTIONS.filter(f => state.stage1Done[String(f.d)]).length;
      const s1Pct = (s1Count / UNIT_FRACTIONS.length) * 100;
      document.getElementById('stage1Badge').textContent = `${s1Count} / ${UNIT_FRACTIONS.length} (${s1Pct.toFixed(2)}%)`;

      document.getElementById('fractionGrid').innerHTML = UNIT_FRACTIONS.map(f => {
        const doneF = !!state.stage1Done[String(f.d)];
        return `
          <button type="button" data-frac-d="${f.d}" class="frac-btn p-2.5 rounded-xl border text-center transition ${doneF ? 'bg-emerald-50 border-emerald-300 text-emerald-900 shadow-xs' : 'bg-slate-50 border-slate-200 text-slate-700 hover:border-indigo-400'}">
            <div class="text-xs font-extrabold">${f.label}</div>
            <div class="text-[11px] ${doneF ? 'text-emerald-700 font-bold' : 'text-slate-500'}">${f.pct}%</div>
          </button>
        `;
      }).join('');

      const stage2Unlocked = s1Pct >= 90;
      const lockBadge = document.getElementById('stage2LockBadge');
      lockBadge.textContent = stage2Unlocked ? 'Unlocked! 1 Family/Day' : `Locked (${s1Pct.toFixed(2)}% / 90%)`;
      lockBadge.className = `text-xs font-bold px-2.5 py-0.5 rounded-full ${stage2Unlocked ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-50 text-rose-700'}`;

      document.getElementById('stage2List').innerHTML = STAGE2_FAMILIES.map(f => {
        const done2 = !!state.stage2Done[f.id];
        return `
          <button type="button" data-s2-id="${f.id}" ${stage2Unlocked ? '' : 'disabled'} class="s2-btn text-left p-2.5 rounded-xl border transition ${!stage2Unlocked ? 'bg-slate-100 border-slate-200 opacity-55 cursor-not-allowed' : (done2 ? 'bg-emerald-50 border-emerald-300' : 'bg-white border-slate-200 hover:border-indigo-400')}">
            <div class="font-bold text-slate-800 flex items-center justify-between">
              <span>${f.name}</span>
              <span>${done2 ? '✓' : (stage2Unlocked ? '○' : '🔒')}</span>
            </div>
            <div class="text-[10px] text-slate-500 mt-0.5">${f.sample}</div>
          </button>
        `;
      }).join('');
      renderCalcLabHUD();
    }

    function renderSyllabus() {
      const sylThemes = {
        'Quant': { active: 'bg-gradient-to-r from-indigo-600 to-blue-600 text-white shadow-md', idle: 'bg-indigo-50 text-indigo-800 hover:bg-indigo-100 border border-indigo-200/70', banner: 'bg-gradient-to-r from-indigo-50 via-blue-50 to-white border-indigo-200', bar: 'bg-gradient-to-r from-indigo-500 to-blue-500', text: 'text-indigo-700', chk: 'accent-indigo-600', th: 'bg-indigo-50/90 text-indigo-900 border-indigo-200' },
        'Reasoning': { active: 'bg-gradient-to-r from-violet-600 to-purple-600 text-white shadow-md', idle: 'bg-violet-50 text-violet-800 hover:bg-violet-100 border border-violet-200/70', banner: 'bg-gradient-to-r from-violet-50 via-purple-50 to-white border-violet-200', bar: 'bg-gradient-to-r from-violet-500 to-purple-500', text: 'text-violet-700', chk: 'accent-violet-600', th: 'bg-violet-50/90 text-violet-900 border-violet-200' },
        'English': { active: 'bg-gradient-to-r from-emerald-600 to-teal-600 text-white shadow-md', idle: 'bg-emerald-50 text-emerald-800 hover:bg-emerald-100 border border-emerald-200/70', banner: 'bg-gradient-to-r from-emerald-50 via-teal-50 to-white border-emerald-200', bar: 'bg-gradient-to-r from-emerald-500 to-teal-500', text: 'text-emerald-700', chk: 'accent-emerald-600', th: 'bg-emerald-50/90 text-emerald-900 border-emerald-200' },
        'General Awareness': { active: 'bg-gradient-to-r from-amber-500 to-orange-500 text-white shadow-md', idle: 'bg-amber-50 text-amber-900 hover:bg-amber-100 border border-amber-200/70', banner: 'bg-gradient-to-r from-amber-50 via-orange-50 to-white border-amber-200', bar: 'bg-gradient-to-r from-amber-500 to-orange-500', text: 'text-amber-700', chk: 'accent-amber-600', th: 'bg-amber-50/90 text-amber-900 border-amber-200' },
        'Computer & DEST': { active: 'bg-gradient-to-r from-rose-500 to-pink-600 text-white shadow-md', idle: 'bg-rose-50 text-rose-800 hover:bg-rose-100 border border-rose-200/70', banner: 'bg-gradient-to-r from-rose-50 via-pink-50 to-white border-rose-200', bar: 'bg-gradient-to-r from-rose-500 to-pink-500', text: 'text-rose-700', chk: 'accent-rose-600', th: 'bg-rose-50/90 text-rose-900 border-rose-200' }
      };
      const theme = sylThemes[activeSyllabusSubject] || sylThemes['Quant'];
      const subjects = Object.keys(state.syllabus);
      document.getElementById('syllabusSubjectBtns').innerHTML = subjects.map(s => {
        const st = sylThemes[s] || sylThemes['Quant'];
        return `<button type="button" data-syl-subj="${s}" class="syl-subj-btn px-3.5 py-2 rounded-xl text-xs font-extrabold transition ${s === activeSyllabusSubject ? st.active : st.idle}">
          ${s} <span class="opacity-80">(${state.syllabus[s].length})</span>
        </button>`;
      }).join('');

      const q = (document.getElementById('syllabusSearch').value || '').toLowerCase();
      const prio = document.getElementById('syllabusPriorityFilter').value;
      const allItems = state.syllabus[activeSyllabusSubject] || [];
      const isQuant = activeSyllabusSubject === 'Quant';
      const stageLabels = isQuant
        ? ['Class', 'C-Sheet', 'P-Sheet', 'Test', 'Rev 1', 'Rev 2']
        : ['Class', 'Test', 'Rev 1', 'Rev 2'];

      const filtered = allItems.filter(item => {
        if (q && !item.topic.toLowerCase().includes(q)) return false;
        const pct = item.stages.length ? (item.stages.filter(Boolean).length / item.stages.length) * 100 : 0;
        if (prio === 'High' && item.priority !== 'High') return false;
        if (prio === 'InProgress' && pct <= 0) return false;
        if (prio === 'Mastered' && pct < 100) return false;
        return true;
      });

      const avgPct = allItems.length
        ? allItems.reduce((acc, it) => acc + (it.stages.filter(Boolean).length / it.stages.length) * 100, 0) / allItems.length
        : 0;
      const summaryEl = document.getElementById('syllabusSubjectSummary');
      summaryEl.className = `text-xs text-slate-700 border rounded-2xl p-3.5 flex flex-wrap items-center justify-between gap-3 ${theme.banner}`;
      summaryEl.innerHTML = `
        <div class="flex items-center gap-2.5 flex-wrap">
          <span class="font-extrabold text-sm text-slate-900">${activeSyllabusSubject}</span>
          <span class="px-2.5 py-0.5 rounded-full bg-white/80 border border-slate-200 text-[11px] font-bold text-slate-700">Showing ${filtered.length} of ${allItems.length} topics</span>
        </div>
        <div class="flex items-center gap-3">
          <div class="w-28 sm:w-36 h-2.5 rounded-full bg-white/90 border border-slate-200 overflow-hidden">
            <div class="h-full rounded-full ${theme.bar} transition-all" style="width:${avgPct.toFixed(1)}%"></div>
          </div>
          <span class="font-black text-sm ${theme.text}">${avgPct.toFixed(1)}%</span>
        </div>
      `;

      let head = `<thead><tr class="border-b ${theme.th}">
        <th class="py-3 px-2.5 font-extrabold text-center w-10">#</th>
        <th class="py-3 px-3 font-extrabold min-w-[220px]">Topic Name</th>`;
      stageLabels.forEach(l => head += `<th class="py-3 px-2 text-center font-extrabold">${l}</th>`);
      head += `<th class="py-3 px-2 text-right font-extrabold">Mastery</th><th class="py-3 px-2 font-extrabold text-center">Priority</th></tr></thead>`;

      let body = '<tbody class="divide-y divide-slate-100">';
      filtered.forEach((item, idx) => {
        const pct = item.stages.length ? (item.stages.filter(Boolean).length / item.stages.length) * 100 : 0;
        const prioBadge = item.priority === 'High'
          ? 'bg-gradient-to-r from-rose-500 to-pink-500 text-white shadow-2xs'
          : item.priority === 'Medium'
            ? 'bg-gradient-to-r from-amber-400 to-orange-400 text-slate-950'
            : 'bg-slate-100 text-slate-600';
        const rowHighlight = pct >= 100 ? 'bg-emerald-50/45 hover:bg-emerald-50/80' : 'hover:bg-indigo-50/35';
        body += `<tr class="${rowHighlight} transition-colors">
          <td class="py-2.5 px-2.5 text-center font-bold text-slate-400">${idx + 1}</td>
          <td class="py-2.5 px-3">
            <div class="font-bold text-slate-800 leading-snug">${esc(item.topic)}</div>
          </td>`;
        item.stages.forEach((checked, sIdx) => {
          body += `<td class="py-2.5 px-2 text-center">
            <input type="checkbox" data-topic-id="${item.id}" data-stage-idx="${sIdx}" ${checked ? 'checked' : ''} class="syl-stage-chk w-4 h-4 ${theme.chk} cursor-pointer rounded" />
          </td>`;
        });
        body += `<td class="py-2.5 px-2 text-right whitespace-nowrap">
            <span class="inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-extrabold ${pct >= 100 ? 'bg-emerald-100 text-emerald-800' : pct > 0 ? 'bg-indigo-100 text-indigo-800' : 'bg-slate-100 text-slate-400'}">${pct.toFixed(0)}%</span>
          </td>
          <td class="py-2.5 px-2 text-center"><span class="px-2.5 py-0.5 rounded-full text-[10px] font-extrabold ${prioBadge}">${esc(item.priority)}</span></td>
        </tr>`;
      });
      body += '</tbody>';
      document.getElementById('syllabusTable').innerHTML = head + body;

      const mobEl = document.getElementById('syllabusMobileCards');
      if (mobEl) {
        mobEl.innerHTML = filtered.map((item, idx) => {
          const pct = item.stages.length ? (item.stages.filter(Boolean).length / item.stages.length) * 100 : 0;
          const prioBadge = item.priority === 'High'
            ? 'bg-gradient-to-r from-rose-500 to-pink-500 text-white'
            : item.priority === 'Medium'
              ? 'bg-gradient-to-r from-amber-400 to-orange-400 text-slate-950'
              : 'bg-slate-100 text-slate-600';
          const chkGrid = item.stages.map((checked, sIdx) => `
            <label class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl border ${checked ? 'border-emerald-300 bg-emerald-50/70 text-emerald-900' : 'border-slate-200 bg-slate-50/60 text-slate-700'} text-[11px] font-bold cursor-pointer">
              <input type="checkbox" data-topic-id="${item.id}" data-stage-idx="${sIdx}" ${checked ? 'checked' : ''} class="syl-stage-chk w-4 h-4 ${theme.chk} rounded" />
              <span>${stageLabels[sIdx]}</span>
            </label>
          `).join('');
          return `
            <div class="rounded-2xl border ${pct >= 100 ? 'border-emerald-200 bg-emerald-50/35' : 'border-slate-200 bg-white'} p-3.5 space-y-2.5 shadow-2xs">
              <div class="flex items-start justify-between gap-2">
                <div class="text-xs font-extrabold text-slate-900 leading-snug"><span class="text-slate-400 mr-1">#${idx + 1}</span>${esc(item.topic)}</div>
                <div class="flex items-center gap-1.5 shrink-0">
                  <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${pct >= 100 ? 'bg-emerald-100 text-emerald-800' : pct > 0 ? 'bg-indigo-100 text-indigo-800' : 'bg-slate-100 text-slate-500'}">${pct.toFixed(0)}%</span>
                  <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${prioBadge}">${esc(item.priority)}</span>
                </div>
              </div>
              <div class="grid ${isQuant ? 'grid-cols-3' : 'grid-cols-2'} gap-1.5">${chkGrid}</div>
            </div>
          `;
        }).join('') || '<div class="py-6 text-center text-xs text-slate-500">No topics match this filter.</div>';
      }
    }

    function makeErrorKey(e) {
      return `${String(e.subject || '').trim().toLowerCase()}|${String(e.topic || '').trim().toLowerCase()}`;
    }

    function markErrorFixedPersist(e, fixed = true) {
      if (!state.fixedErrorKeys || typeof state.fixedErrorKeys !== 'object') state.fixedErrorKeys = {};
      const k = makeErrorKey(e);
      if (fixed) {
        e.status = 'Fixed';
        state.fixedErrorKeys[k] = true;
      } else {
        e.status = 'Active';
        delete state.fixedErrorKeys[k];
      }
    }

    function isRemediationTestObj(t) {
      return !!(t && (t.category === 'remediation' || (!t.category && /remediation|\brem\b/i.test(t.title || ''))));
    }

    function autoFixErrorsFromRemediation(t, sess) {
      if (!isRemediationTestObj(t)) return 0;
      const g = gradeCbt(t, sess);
      const stopWords = new Set(['the','and','for','with','from','that','this','into','when','what','which','your','have','been','were','will','they','them','their','only','then','than','also','more','less','each','both','some','find','part','type','rule','trap','slip','error','check','pyqs','cgl','ssc','dec','2026','remediation','day','set','basic','full','blind']);
      const tokenize = (s) => new Set(
        String(s || '').toLowerCase().replace(/[^a-z0-9]+/g, ' ').split(' ').filter(w => w.length >= 3 && !stopWords.has(w))
      );

      const rightQs = t.questions.filter(q => sess.answers[q.id] === q.ans);
      const wrongQs = t.questions.filter(q => sess.answers[q.id] !== q.ans);
      const rightTokens = new Set();
      const rightIds = new Set();
      rightQs.forEach(q => {
        rightIds.add(String(q.id || '').toLowerCase());
        tokenize(`${q.section || ''} ${q.q || ''}`).forEach(tok => rightTokens.add(tok));
      });
      const wrongTokens = new Set();
      wrongQs.forEach(q => tokenize(`${q.section || ''} ${q.q || ''}`).forEach(tok => wrongTokens.add(tok)));

      let fixedCount = 0;
      (state.errors || []).forEach(e => {
        if (e.status !== 'Active') return;
        const sameSubj = String(e.subject || '').trim().toLowerCase() === String(t.subject || '').trim().toLowerCase()
          || (t.subject === 'General Awareness' && /polity|ga|gk/i.test(e.subject || ''));
        if (!sameSubj) return;

        const errTokens = tokenize(`${e.topic || ''} ${e.rule || ''} ${e.samples || ''}`);
        let rightHits = 0;
        let wrongHits = 0;
        errTokens.forEach(tok => {
          if (rightTokens.has(tok)) rightHits++;
          if (wrongTokens.has(tok)) wrongHits++;
        });
        const sampleStr = String(e.samples || '').toLowerCase();
        const idHit = [...rightIds].some(id => id && sampleStr.includes(id));

        if ((idHit || rightHits >= 2 || (g.passed && rightHits >= 1)) && wrongHits === 0) {
          markErrorFixedPersist(e, true);
          fixedCount++;
        } else if (g.passed && wrongQs.length === 0) {
          markErrorFixedPersist(e, true);
          fixedCount++;
        }
      });

      if (fixedCount > 0) {
        saveState();
        renderErrors();
      }
      return fixedCount;
    }

    function getFilteredErrors() {
      const subj = document.getElementById('errorSubjectFilter').value;
      const bucket = document.getElementById('errorBucketFilter').value;
      const status = document.getElementById('errorStatusFilter').value;
      const filtered = state.errors.filter(e => {
        if (subj !== 'All' && e.subject !== subj) return false;
        if (bucket !== 'All' && e.bucket !== bucket) return false;
        if (status !== 'All' && e.status !== status) return false;
        return true;
      });
      if (fcOrder.length > 0) {
        const map = new Map(filtered.map(x => [x.id, x]));
        const ordered = fcOrder.map(id => map.get(id)).filter(Boolean);
        filtered.forEach(x => { if (!fcOrder.includes(x.id)) ordered.push(x); });
        return ordered;
      }
      return filtered;
    }

    function renderMathExpr(raw, allowFrac = true) {
      let html = esc(raw);
      if (!allowFrac) return html;
      const fracRe = /(\([^()]+\)|[A-Za-z0-9²³.%·]+)\s*\/\s*(\([^()]+\)|[A-Za-z0-9²³.%·]+)/g;
      const nonMathWord = /^(since|for|and|or|to|of|in|on|at|by|with|from|until|unless|provided|suppose|original|review|advisory|hardly|scarcely|antonym|synonym|polarity|concept|speed|careless|active|fixed)$/i;
      html = html.replace(fracRe, (full, num, den) => {
        const cleanNum = (num.startsWith('(') && num.endsWith(')')) ? num.slice(1, -1).trim() : num.trim();
        const cleanDen = (den.startsWith('(') && den.endsWith(')')) ? den.slice(1, -1).trim() : den.trim();
        if (!cleanNum || !cleanDen) return full;
        if (nonMathWord.test(cleanNum) || nonMathWord.test(cleanDen)) return full;
        if (/^[a-z]$/.test(cleanNum) && /^[a-z]$/.test(cleanDen) && num.startsWith('(')) return full;
        const okSide = s => /^\d+(?:\.\d+)?%?$/.test(s) || /^(?:CP|MP|SP|SI|CI|LCM|HCF|AVG|2S|[a-zA-Z])$/.test(s) || /[+−\-×÷²³%=]/.test(s);
        if (!okSide(cleanNum) || !okSide(cleanDen)) return full;
        return `<span class="inline-flex flex-col items-center align-middle mx-1 leading-tight text-[0.9em] font-mono"><span class="px-1.5 pb-0.5 border-b-2 border-slate-800">${cleanNum}</span><span class="px-1.5 pt-0.5">${cleanDen}</span></span>`;
      });
      return html;
    }

    function formatRuleHtml(ruleText, compact = false, allowFrac = false) {
      const normalized = String(ruleText || '')
        .replace(/->/g, '→')
        .replace(/\s*•\s*/g, '\n• ')
        .replace(/\s*\|\s*(?=(?:Q|R|M|C)\d+\b)/g, '\n• ')
        .replace(/\s*;\s*/g, '\n');
      const parts = normalized
        .split(/\n+/)
        .map(s => s.trim())
        .filter(Boolean);
      if (parts.length === 0) return '';
      return `<div class="${compact ? 'space-y-1.5 pt-1' : 'space-y-2 pt-2'}">${parts.map(part => {
        const isBullet = /^•\s*/.test(part);
        const clean = part.replace(/^•\s*/, '').trim();
        const qMatch = clean.match(/^((?:Q|R|M|C)\d+)\s*(\([^)]*\))?:\s*(.+)$/i);
        if (qMatch) {
          const qTag = qMatch[1].toUpperCase();
          const meta = qMatch[2] ? qMatch[2].trim() : '';
          const body = qMatch[3].trim();
          const isSkip = /skip/i.test(meta);
          const tagCls = isSkip
            ? 'bg-amber-100 text-amber-900 border-amber-300'
            : 'bg-indigo-100 text-indigo-800 border-indigo-200';
          return `<div class="${compact ? 'rounded-lg px-2.5 py-1.5 text-xs' : 'rounded-xl px-3.5 py-2.5 text-sm sm:text-[15px] shadow-2xs'} bg-white/95 border border-slate-200/90 flex items-start gap-2.5">
            <span class="inline-flex items-center px-2 py-0.5 rounded-md border text-[11px] font-extrabold shrink-0 mt-0.5 ${tagCls}">${esc(qTag)}</span>
            <div class="min-w-0 flex-1 space-y-0.5">
              ${meta ? `<div class="text-[11px] font-bold text-rose-700 leading-snug">${esc(meta.replace(/^\(|\)$/g, ''))}</div>` : ''}
              <div class="text-slate-800 font-semibold leading-snug">${renderMathExpr(body, allowFrac)}</div>
            </div>
          </div>`;
        }
        const m = clean.match(/^([A-Za-z0-9 ./+%&()'-]{2,28}):\s*(.+)$/);
        let label = '';
        let body = clean;
        if (m) {
          label = m[1].trim();
          body = m[2].trim();
        }
        const isTrap = /trap|watch|avoid|never|slip/i.test(label);
        const isEx = /^ex\b|example/i.test(label);
        const isIntro = /^\d+\s+miss/i.test(clean);
        const isMath = !isIntro && /[=×÷²³]|\bCP\b|\bSP\b|\bMP\b|\d+\/\d+/.test(body);
        const badgeCls = isTrap
          ? 'bg-rose-100 text-rose-800 border-rose-200'
          : isEx
            ? 'bg-sky-100 text-sky-800 border-sky-200'
            : 'bg-emerald-100 text-emerald-800 border-emerald-200';
        if (isIntro) {
          return `<div class="${compact ? 'text-[11px]' : 'text-xs sm:text-sm'} font-extrabold text-slate-600 pb-0.5">${esc(clean.replace(/:$/, ''))}</div>`;
        }
        const rowCls = isMath
          ? (compact
              ? 'rounded-lg bg-slate-50 border border-slate-200/80 px-2.5 py-1.5 text-xs text-slate-900'
              : 'rounded-xl bg-white/90 border border-emerald-200/80 px-3 py-2 text-sm sm:text-[15px] text-slate-900 shadow-2xs')
          : (compact ? 'text-xs text-slate-700 leading-relaxed' : 'text-sm sm:text-base text-slate-800 leading-relaxed px-1');
        const bodyCls = isMath ? 'font-mono font-semibold tracking-tight' : 'font-semibold';
        return `<div class="${rowCls} flex items-start gap-2">
          ${isBullet && !label ? '<span class="text-emerald-600 font-extrabold shrink-0 mt-0.5">•</span>' : ''}
          ${label ? `<span class="inline-block px-2 py-0.5 rounded-md border text-[11px] font-extrabold shrink-0 mt-0.5 ${badgeCls}">${esc(label)}</span>` : ''}
          <span class="${bodyCls}">${renderMathExpr(body, allowFrac)}</span>
        </div>`;
      }).join('')}</div>`;
    }

    function getEnrichedFlashcardRule(e) {
      const raw = String((e && e.rule) || '');
      if (!e || /Solution:/i.test(raw)) return raw;
      if (typeof CBT_TESTS === 'undefined' || !Array.isArray(CBT_TESTS)) return raw;
      const topic = String(e.topic || '').replace(/^[A-Za-z]+\d+:\s*/, '').replace(/…$/, '').trim().toLowerCase();
      if (topic.length < 8) return raw;
      const probe = topic.slice(0, 36);
      for (const t of CBT_TESTS) {
        for (const q of (t.questions || [])) {
          const qt = String(q.q || '').replace(/\s+/g, ' ').trim().toLowerCase();
          if (q.exp && (qt.startsWith(probe) || (topic.length > 15 && qt.includes(probe)))) {
            return raw + '\nSolution: ' + q.exp;
          }
        }
      }
      return raw;
    }

        // === Flashcards SRS v2 Engine ===
    const FC_SRS_KEY = 'ssc_smart_fc_srs_v1';
    const FC_BANK_VER_KEY = 'ssc_smart_fc_bank_ver_v1';
    const FC_BANK_VER = '2026_12_18_srs_v2';
    const DEC17_MICRO_CARDS = [{"id": 208, "subject": "General Awareness", "topic": "Aditya-L1: Rocket, Orbit & L1 vs L2?", "rule": "PSLV-C57 (2 Sep 2023) • Halo orbit at Sun–Earth L1 (~1.5M km) • 7 payloads (VELC=corona) • L2 = JWST.", "samples": "Dec 17 Solar Q41, Q42, Q44", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 209, "subject": "General Awareness", "topic": "Star Birth Sequence & Hottest Star Class?", "rule": "Nebula → Protostar (NO fusion yet) → Main Sequence (fusion starts). O-type = hottest (blue); M-type = coolest (red).", "samples": "Dec 17 Solar Q12, Q14, Q15, Q16", "bucket": "Concept Gap", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 210, "subject": "General Awareness", "topic": "Universe Numbers: Age vs Diameter vs 1 Light-Year?", "rule": "Age ≈ 13.8B yrs • Observable Ø ≈ 93B ly • 1 LY = 9.461×10¹² km (distance!) • 1 AU = 1.496×10⁸ km.", "samples": "Dec 17 Solar Q2, Q3, Q7, Q50", "bucket": "Reading/Calc Slip", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 211, "subject": "General Awareness", "topic": "Dwarf Planets (Haumea/Eris) & Halley's Comet?", "rule": "Haumea = oval/ellipsoid • Eris = most massive • Ceres = Asteroid Belt • Halley's (~76 yrs): 1986 → 2061.", "samples": "Dec 17 Solar Q35, Q38, Q47", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 201, "subject": "English", "topic": "Irregular V1–V2–V3: lie/lay, fall/fell, found, broadcast, bear?", "rule": "lie-lay-lain (recline) • lay-laid-laid (put) • fall-fell-fallen • found-founded (setup) • broadcast (same V1/V2/V3) • bear-borne (endure).", "samples": "Dec 17 Verbs Q29, Q36–Q39", "bucket": "Concept Gap", "misses": 5, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 202, "subject": "English", "topic": "Primary Aux & SVA: committee, news, the police?", "rule": "Divided collective noun → plural ('committee were') • 'news' → singular ('has') • 'the police' → plural ('have been').", "samples": "Dec 17 Verbs Q4, Q10, Q13", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 203, "subject": "English", "topic": "Stative Verbs: When NOT to use -ing?", "rule": "State/opinion/possession/sense quality = NO -ing: believe, own, belong, contain, seem, tastes good, smells nice.", "samples": "Dec 17 Verbs Q45, Q49, Q50", "bucket": "Concept Gap", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 205, "subject": "English", "topic": "Vocab Polarity & Spelling Traps (Set 5)?", "rule": "A-cc-o-mm-o-date (double c, double m) • Benevolent ANT=Malevolent • Obstinate ANT=Flexible • Meticulous SYN=Thorough.", "samples": "Dec 17 Vocab Q18–Q20, Q25, Q29, Q30", "bucket": "Reading/Calc Slip", "misses": 6, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 206, "subject": "English", "topic": "PQRS Connector Ordering Trick?", "rule": "Find noun intro first → link 'They/such/That' → contrast ('However/In contrast') → close with 'Therefore/Finally'.", "samples": "Dec 17 Vocab Q31, Q32, Q38", "bucket": "Speed / Skip", "misses": 3, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 207, "subject": "English", "topic": "Cloze/RC: Tone Match & Main Lesson Rule?", "rule": "Match exact verb collocation ('remediate mistakes', 'compound gains'). In RC, trust the final sentence for main lesson.", "samples": "Dec 17 Vocab Q44, Q46", "bucket": "Reading/Calc Slip", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 212, "subject": "Reasoning", "topic": "Pointing / Introducing Questions: Fast Decode?", "rule": "Always solve BACKWARDS from 'MY': 'only son of my father' = speaker (if male); 'daughter's father' = speaker.", "samples": "Dec 17 BR Q20, Q21, Q26, Q29–Q33", "bucket": "Reading/Calc Slip", "misses": 6, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 213, "subject": "Reasoning", "topic": "Coded Blood Relations (+ / − / × / ÷)?", "rule": "Draw generation arrow right away (+1 parent, 0 sibling/spouse, −1 child) + M/F tag. Check gender of LAST letter carefully!", "samples": "Dec 17 BR Q41, Q42", "bucket": "Concept Gap", "misses": 2, "lastMissed": "2026-12-17", "status": "Active"}, {"id": 214, "subject": "Reasoning", "topic": "Family Tree Counting & Minimum Children Trap?", "rule": "Count males = father + sons + grandsons separately (don't skip in-laws' gender!). Never assume gender unless stated.", "samples": "Dec 17 BR Q14, Q46, Q48–Q50", "bucket": "Speed / Skip", "misses": 4, "lastMissed": "2026-12-17", "status": "Active"}];
    let fcDeckMode = 'active'; // 'due' | 'active' | 'fixed' | 'all'
    let fcUndoStack = [];
    let fcSrsState = (function() {
      try { return JSON.parse(localStorage.getItem(FC_SRS_KEY) || '{}') || {}; }
      catch (e) { return {}; }
    })();
    if (!fcSrsState.cards) fcSrsState.cards = {};
    if (!fcSrsState.stats) fcSrsState.stats = { reviewedToday: 0, streak: 0, lastDate: '' };

    function fcTodayIso() {
      const d = new Date();
      return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }
    function fcAddDaysIso(days) {
      const d = new Date();
      d.setDate(d.getDate() + days);
      return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }
    function saveFcSrs() {
      try { localStorage.setItem(FC_SRS_KEY, JSON.stringify(fcSrsState)); } catch (e) {}
    }
    function getCardSrs(cardId) {
      return fcSrsState.cards[String(cardId)] || { due: fcTodayIso(), interval: 0, reps: 0, lastRated: '' };
    }
    function isCardDue(card) {
      const s = getCardSrs(card.id);
      return !s.due || s.due <= fcTodayIso();
    }
    function getMatchingCbtRemId(card) {
      if (!card) return null;
      const t = ((card.subject || '') + ' ' + (card.topic || '') + ' ' + (card.samples || '')).toLowerCase();
      if (t.includes('solar') || t.includes('aditya') || t.includes('dwarf') || t.includes('halley') || t.includes('polity') || card.subject === 'General Awareness') return 'dec18_geo_solar_rem';
      if (t.includes('vocab') || t.includes('pqrs') || t.includes('cloze') || t.includes('ows') || t.includes('polarity')) return 'dec18_eng_vocab_rem';
      if (card.subject === 'English') return 'dec18_eng_verbs_rem';
      if (card.subject === 'Reasoning') return 'dec18_reasoning_br_rem';
      return null; // Never route Quant/Maths to CBT per standing rule
    }
    function migrateDec17MicroCards() {
      if (typeof state === 'undefined' || !Array.isArray(state.errors)) return;
      if (localStorage.getItem(FC_BANK_VER_KEY) === FC_BANK_VER) return;
      const existingIds = new Set(state.errors.map(x => Number(x.id)));
      let added = 0;
      DEC17_MICRO_CARDS.forEach(nc => {
        if (!existingIds.has(Number(nc.id))) {
          state.errors.push(Object.assign({}, nc));
          added++;
        }
      });
      if (added > 0 && typeof saveState === 'function') saveState();
      localStorage.setItem(FC_BANK_VER_KEY, FC_BANK_VER);
    }
    function getFcDeckList(baseList) {
      let deck = Array.isArray(baseList) ? baseList.slice() : [];
      if (fcDeckMode === 'due') deck = deck.filter(e => e.status !== 'Fixed' || isCardDue(e)).filter(isCardDue);
      else if (fcDeckMode === 'active') deck = deck.filter(e => e.status !== 'Fixed');
      else if (fcDeckMode === 'fixed') deck = deck.filter(e => e.status === 'Fixed');
      return deck;
    }
    function updateFcSrsHud(baseList) {
      const today = fcTodayIso();
      if (fcSrsState.stats.lastDate !== today) {
        fcSrsState.stats.reviewedToday = 0;
        fcSrsState.stats.lastDate = today;
      }
      const dueCount = (baseList || []).filter(e => e.status !== 'Fixed' && isCardDue(e)).length;
      const dueEl = document.getElementById('fcSrsDueBadge');
      const revEl = document.getElementById('fcSrsRevBadge');
      const strEl = document.getElementById('fcSrsStreakBadge');
      const undoBtn = document.getElementById('fcUndoBtn');
      if (dueEl) dueEl.textContent = `Due: ${dueCount}`;
      if (revEl) revEl.textContent = `Reviewed: ${fcSrsState.stats.reviewedToday}`;
      if (strEl) strEl.textContent = `🔥 ${fcSrsState.stats.streak}`;
      if (undoBtn) undoBtn.classList.toggle('hidden', fcUndoStack.length === 0);

      document.querySelectorAll('.fc-mode-pill').forEach(btn => {
        const active = btn.getAttribute('data-fc-mode') === fcDeckMode;
        btn.className = active
          ? 'fc-mode-pill px-3 py-1 rounded-lg font-extrabold bg-indigo-600 text-white shadow-xs'
          : 'fc-mode-pill px-3 py-1 rounded-lg font-bold text-slate-600 hover:text-slate-900';
      });
    }
    function rateFlashcardSrs(rating) {
      const base = getFilteredErrors();
      const deck = getFcDeckList(base);
      if (!deck.length) return;
      const cur = deck[Math.min(fcIndex, deck.length - 1)];
      const err = state.errors.find(x => x.id === cur.id);
      if (!err) return;

      const today = fcTodayIso();
      const prevSrs = Object.assign({}, getCardSrs(err.id));
      const prevStatus = err.status;
      const prevStats = Object.assign({}, fcSrsState.stats);
      fcUndoStack.push({ id: err.id, prevSrs, prevStatus, prevStats });
      if (fcUndoStack.length > 20) fcUndoStack.shift();

      if (fcSrsState.stats.lastDate !== today) {
        fcSrsState.stats.reviewedToday = 0;
        fcSrsState.stats.lastDate = today;
      }
      fcSrsState.stats.reviewedToday += 1;

      if (rating === 'again') {
        fcSrsState.cards[String(err.id)] = { due: today, interval: 0, reps: 0, lastRated: today };
        err.status = 'Active';
        fcSrsState.stats.streak = 0;
        // Move card 3 spots ahead in fcOrder so it returns in this session
        const ids = state.errors.map(x => x.id);
        let order = fcOrder.length ? fcOrder.filter(id => ids.includes(id)) : ids;
        ids.forEach(id => { if (!order.includes(id)) order.push(id); });
        const pos = order.indexOf(err.id);
        if (pos !== -1) {
          order.splice(pos, 1);
          order.splice(Math.min(pos + 3, order.length), 0, err.id);
        }
        fcOrder = order;
        showToast('Again — card queued back in this session');
      } else if (rating === 'hard') {
        fcSrsState.cards[String(err.id)] = { due: fcAddDaysIso(1), interval: 1, reps: Math.max(0, prevSrs.reps), lastRated: today };
        err.status = 'Active';
        fcSrsState.stats.streak += 1;
        fcIndex = fcIndex + 1;
        showToast('Hard — scheduled for tomorrow (+1d)');
      } else if (rating === 'good') {
        const newReps = (prevSrs.reps || 0) + 1;
        fcSrsState.cards[String(err.id)] = { due: fcAddDaysIso(3), interval: 3, reps: newReps, lastRated: today };
        fcSrsState.stats.streak += 1;
        if (newReps >= 2) {
          if (typeof markErrorFixedPersist === 'function') markErrorFixedPersist(err, true);
          else err.status = 'Fixed';
          showToast('Good (+3d) — graduated to Fixed!');
        } else {
          err.status = 'Active';
          fcIndex = fcIndex + 1;
          showToast('Good — scheduled in +3 days');
        }
      } else if (rating === 'easy') {
        fcSrsState.cards[String(err.id)] = { due: fcAddDaysIso(7), interval: 7, reps: (prevSrs.reps || 0) + 1, lastRated: today };
        fcSrsState.stats.streak += 1;
        if (typeof markErrorFixedPersist === 'function') markErrorFixedPersist(err, true);
        else err.status = 'Fixed';
        showToast('Easy (+7d) — marked Fixed!');
      }

      saveFcSrs();
      saveState();
      fcFlipped = false;
      renderErrors();
      if (typeof renderDashboard === 'function') renderDashboard();
    }
    function undoFlashcardRating() {
      if (!fcUndoStack.length) return;
      const last = fcUndoStack.pop();
      const err = state.errors.find(x => x.id === last.id);
      if (err) {
        err.status = last.prevStatus;
        if (typeof markErrorFixedPersist === 'function') markErrorFixedPersist(err, last.prevStatus === 'Fixed');
      }
      fcSrsState.cards[String(last.id)] = last.prevSrs;
      fcSrsState.stats = last.prevStats;
      saveFcSrs();
      saveState();
      fcFlipped = false;
      renderErrors();
      if (typeof renderDashboard === 'function') renderDashboard();
      showToast('Undid last flashcard rating');
    }

    // ==================== BLOOD RELATIONS SVG FAMILY TREE SOLUTIONS ====================
    function getBloodRelationFamilyTreeSvg(e) {
      if (!e) return '';
      const id = Number(e.id || 0);
      const blob = `${e.subject || ''} ${e.topic || ''} ${e.rule || ''}`.toLowerCase();
      const isBR = [212, 213, 214].includes(id) || /blood relation|family tree|pointing|coded blood|daughter-in-law|in-law|grandson|grandfather/.test(blob);
      if (!isBR) return '';

      const legend = `
        <div class="flex flex-wrap items-center gap-2 text-[10px] font-bold text-slate-600 pt-2 border-t border-slate-200/80">
          <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded-xs bg-sky-100 border border-sky-500 inline-block"></span>Male [+]</span>
          <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded-full bg-rose-100 border border-rose-500 inline-block"></span>Female [−]</span>
          <span class="inline-flex items-center gap-1"><span class="w-3 h-3 rounded-xs bg-amber-100 border border-dashed border-amber-600 inline-block"></span>Unknown [?]</span>
          <span>═ Married</span>
          <span>─ Sibling</span>
          <span>│ Child</span>
        </div>`;

      // Tree 1: Pointing / Introducing (id 212 or pointing)
      if (id === 212 || /pointing|introducing/.test(blob)) {
        return `
          <div class="mt-3 p-3 rounded-2xl bg-slate-50 border border-indigo-200 space-y-1.5">
            <div class="flex items-center justify-between text-[10px] font-extrabold uppercase tracking-wider text-indigo-700">
              <span>Family Tree • Reverse Decode from "MY"</span>
              <span class="text-emerald-700">Step 3 → 2 → 1</span>
            </div>
            <svg viewBox="0 0 360 175" class="w-full max-w-[380px] mx-auto block" role="img" aria-label="Pointing blood relation family tree">
              <defs>
                <marker id="brArr" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
                  <path d="M0,0 L6,3 L0,6 Z" fill="#4f46e5"/>
                </marker>
              </defs>
              <!-- Gen +1: Father -->
              <rect x="115" y="10" width="130" height="34" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
              <text x="180" y="25" text-anchor="middle" font-size="10" font-weight="700" fill="#0c4a6e">Speaker's Father [+]</text>
              <text x="180" y="38" text-anchor="middle" font-size="8.5" fill="#0369a1">Gen +1 ("my father")</text>

              <!-- Vertical line Father -> Speaker -->
              <line x1="180" y1="44" x2="180" y2="72" stroke="#475569" stroke-width="2"/>
              <text x="188" y="61" font-size="8" font-weight="700" fill="#475569">only son</text>

              <!-- Gen 0: Speaker -->
              <rect x="115" y="72" width="130" height="34" rx="6" fill="#dcfce7" stroke="#059669" stroke-width="2.2"/>
              <text x="180" y="87" text-anchor="middle" font-size="10" font-weight="800" fill="#064e3b">SPEAKER / "ME" [+]</text>
              <text x="180" y="100" text-anchor="middle" font-size="8.5" fill="#047857">Gen 0 ("only son of...")</text>

              <!-- Vertical line Speaker -> Daughter -->
              <line x1="180" y1="106" x2="180" y2="132" stroke="#475569" stroke-width="2"/>

              <!-- Gen -1: Target Person (Daughter) -->
              <rect x="115" y="132" width="130" height="34" rx="17" fill="#ffe4e6" stroke="#e11d48" stroke-width="2"/>
              <text x="180" y="147" text-anchor="middle" font-size="10" font-weight="700" fill="#881337">Target Girl [−]</text>
              <text x="180" y="160" text-anchor="middle" font-size="8.5" fill="#be123c">Gen −1 (Daughter)</text>

              <!-- Backward arrow showing reverse reading -->
              <path d="M 88 89 C 58 89, 58 27, 108 27" fill="none" stroke="#4f46e5" stroke-width="1.6" stroke-dasharray="4,2" marker-end="url(#brArr)"/>
              <text x="48" y="61" text-anchor="middle" font-size="8" font-weight="800" fill="#4338ca">Start at</text>
              <text x="48" y="71" text-anchor="middle" font-size="8" font-weight="800" fill="#4338ca">"MY"</text>
              <text x="302" y="152" text-anchor="middle" font-size="8.5" font-weight="800" fill="#047857">Answer: Father</text>
            </svg>
            ${legend}
          </div>`;
      }

      // Tree 2: Coded Blood Relations (id 213 or coded)
      if (id === 213 || /coded/.test(blob)) {
        return `
          <div class="mt-3 p-3 rounded-2xl bg-slate-50 border border-indigo-200 space-y-1.5">
            <div class="flex items-center justify-between text-[10px] font-extrabold uppercase tracking-wider text-indigo-700">
              <span>Family Tree • Example: A + B × C</span>
              <span class="text-rose-700">Check LAST Letter Gender!</span>
            </div>
            <svg viewBox="0 0 360 165" class="w-full max-w-[380px] mx-auto block" role="img" aria-label="Coded blood relations family tree">
              <!-- Generation labels -->
              <text x="12" y="34" font-size="9" font-weight="800" fill="#64748b">Gen +1</text>
              <text x="12" y="106" font-size="9" font-weight="800" fill="#64748b">Gen 0</text>
              <line x1="56" y1="68" x2="345" y2="68" stroke="#cbd5e1" stroke-width="1" stroke-dasharray="4,3"/>

              <!-- A (Father) -->
              <rect x="92" y="14" width="90" height="34" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
              <text x="137" y="29" text-anchor="middle" font-size="10.5" font-weight="800" fill="#0c4a6e">A [+]</text>
              <text x="137" y="42" text-anchor="middle" font-size="8.5" fill="#0369a1">Father (+1)</text>

              <!-- Vertical link A -> B -->
              <line x1="137" y1="48" x2="137" y2="86" stroke="#475569" stroke-width="2"/>
              <text x="145" y="63" font-size="8" font-weight="700" fill="#4f46e5">A + B</text>

              <!-- B (Son / Husband) -->
              <rect x="92" y="86" width="90" height="34" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
              <text x="137" y="101" text-anchor="middle" font-size="10.5" font-weight="800" fill="#0c4a6e">B [+]</text>
              <text x="137" y="114" text-anchor="middle" font-size="8.5" fill="#0369a1">Son / Husband</text>

              <!-- Double married line B == C -->
              <line x1="182" y1="100" x2="236" y2="100" stroke="#e11d48" stroke-width="2"/>
              <line x1="182" y1="106" x2="236" y2="106" stroke="#e11d48" stroke-width="2"/>
              <text x="209" y="94" text-anchor="middle" font-size="8" font-weight="700" fill="#e11d48">B × C</text>

              <!-- C (Wife) - LAST LETTER -->
              <rect x="236" y="86" width="96" height="34" rx="17" fill="#fef3c7" stroke="#d97706" stroke-width="2" stroke-dasharray="4,2"/>
              <text x="284" y="101" text-anchor="middle" font-size="10.5" font-weight="800" fill="#92400e">C [? / −]</text>
              <text x="284" y="114" text-anchor="middle" font-size="8" fill="#b45309">Check gender!</text>

              <!-- Bottom takeaway -->
              <text x="180" y="148" text-anchor="middle" font-size="9" font-weight="700" fill="#334155">Decode left → right • Only mark [+] / [−] if the symbol DEFINES gender</text>
            </svg>
            ${legend}
          </div>`;
      }

      // Tree 3: Family Tree Counting & Minimum Children (id 214)
      return `
        <div class="mt-3 p-3 rounded-2xl bg-slate-50 border border-indigo-200 space-y-1.5">
          <div class="flex items-center justify-between text-[10px] font-extrabold uppercase tracking-wider text-indigo-700">
            <span>3-Gen Family Tree • Count M / F Separately</span>
            <span class="text-emerald-700">M = 3 • F = 3</span>
          </div>
          <svg viewBox="0 0 360 185" class="w-full max-w-[380px] mx-auto block" role="img" aria-label="Three generation counting family tree">
            <!-- Gen +2 -->
            <rect x="85" y="10" width="84" height="30" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
            <text x="127" y="29" text-anchor="middle" font-size="9.5" font-weight="800" fill="#0c4a6e">G-Father [+]</text>
            <line x1="169" y1="22" x2="193" y2="22" stroke="#e11d48" stroke-width="2"/>
            <line x1="169" y1="28" x2="193" y2="28" stroke="#e11d48" stroke-width="2"/>
            <rect x="193" y="10" width="84" height="30" rx="15" fill="#ffe4e6" stroke="#e11d48" stroke-width="2"/>
            <text x="235" y="29" text-anchor="middle" font-size="9.5" font-weight="800" fill="#881337">G-Mother [−]</text>

            <!-- Drop down to Gen +1 -->
            <line x1="181" y1="40" x2="181" y2="58" stroke="#475569" stroke-width="2"/>
            <line x1="115" y1="58" x2="255" y2="58" stroke="#475569" stroke-width="2"/>
            <line x1="115" y1="58" x2="115" y2="74" stroke="#475569" stroke-width="2"/>
            <line x1="255" y1="58" x2="255" y2="74" stroke="#475569" stroke-width="2"/>

            <!-- Gen +1: Son == Daughter-in-law, Daughter -->
            <rect x="75" y="74" width="80" height="30" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
            <text x="115" y="93" text-anchor="middle" font-size="9.5" font-weight="800" fill="#0c4a6e">Son [+]</text>
            <line x1="155" y1="86" x2="173" y2="86" stroke="#e11d48" stroke-width="2"/>
            <line x1="155" y1="92" x2="173" y2="92" stroke="#e11d48" stroke-width="2"/>
            <rect x="173" y="74" width="60" height="30" rx="15" fill="#ffe4e6" stroke="#e11d48" stroke-width="2"/>
            <text x="203" y="93" text-anchor="middle" font-size="8.5" font-weight="800" fill="#881337">D-in-law[−]</text>

            <rect x="242" y="74" width="84" height="30" rx="15" fill="#ffe4e6" stroke="#e11d48" stroke-width="2"/>
            <text x="284" y="93" text-anchor="middle" font-size="9" font-weight="800" fill="#881337">Daughter [−]</text>

            <!-- Drop down to Gen 0: Grandson -->
            <line x1="159" y1="104" x2="159" y2="128" stroke="#475569" stroke-width="2"/>
            <rect x="115" y="128" width="88" height="30" rx="6" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
            <text x="159" y="147" text-anchor="middle" font-size="9.5" font-weight="800" fill="#0c4a6e">Grandson [+]</text>

            <!-- Count summary -->
            <rect x="226" y="128" width="114" height="30" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.5"/>
            <text x="283" y="141" text-anchor="middle" font-size="8.5" font-weight="800" fill="#065f46">Males: 3 • Females: 3</text>
            <text x="283" y="152" text-anchor="middle" font-size="7.5" fill="#047857">(Never drop in-law gender!)</text>
          </svg>
          ${legend}
        </div>`;
    }

    function renderFlashcard(list) {
      const panel = document.getElementById('errorFlashcardPanel');
      const grid = document.getElementById('errorCardsGrid');
      const isFlash = errorViewMode === 'flashcards';
      panel.classList.toggle('hidden', !isFlash);
      grid.classList.toggle('hidden', isFlash);

      const fBtn = document.getElementById('errModeFlashBtn');
      const lBtn = document.getElementById('errModeListBtn');
      fBtn.className = isFlash ? 'px-3 py-1.5 rounded-lg font-bold bg-indigo-600 text-white shadow-xs' : 'px-3 py-1.5 rounded-lg font-semibold text-slate-600 hover:text-slate-900';
      lBtn.className = !isFlash ? 'px-3 py-1.5 rounded-lg font-bold bg-indigo-600 text-white shadow-xs' : 'px-3 py-1.5 rounded-lg font-semibold text-slate-600 hover:text-slate-900';

      if (!isFlash) return;
      if (typeof updateFcSrsHud === 'function') updateFcSrsHud(list);
      list = (typeof getFcDeckList === 'function') ? getFcDeckList(list) : list.filter(e => e.status !== 'Fixed');
      if (list.length === 0) {
        document.getElementById('fcCounter').textContent = '0 / 0';
        document.getElementById('fcProgressBar').style.width = '0%';
        document.getElementById('fcCardContent').innerHTML = '<div class="text-center py-8 text-sm font-semibold text-slate-500">All error clusters in this filter are cleared! 🎉</div>';
        document.getElementById('fcCardFooter').innerHTML = '<span>Switch pill to Active, Fixed, or All to review other cards.</span>';
        return;
      }
      if (fcIndex >= list.length) fcIndex = 0;
      if (fcIndex < 0) fcIndex = list.length - 1;
      const e = list[fcIndex];
      const subjBadge = SUBJECT_BADGE[e.subject] || 'bg-slate-900 text-white';
      const bucketColor = e.bucket === 'Concept Gap' ? 'bg-rose-100 text-rose-800' : e.bucket === 'Reading/Calc Slip' ? 'bg-amber-100 text-amber-800' : 'bg-indigo-100 text-indigo-800';
      document.getElementById('fcCounter').textContent = `Card ${fcIndex + 1} / ${list.length}`;
      document.getElementById('fcProgressBar').style.width = `${((fcIndex + 1) / list.length) * 100}%`;
      document.getElementById('fcSideBadge').textContent = fcFlipped ? 'Back • Exact Rule & Fix' : 'Front • Recall Prompt';
      document.getElementById('fcSideBadge').className = fcFlipped
        ? 'font-bold text-emerald-700 bg-emerald-100 px-3 py-1 rounded-full'
        : 'font-bold text-slate-600 bg-slate-100 px-3 py-1 rounded-full';

      const box = document.getElementById('fcCardBox');
      box.className = fcFlipped
        ? 'fc-card-anim cursor-pointer rounded-3xl border-2 border-emerald-300 bg-gradient-to-br from-white via-white to-emerald-50/70 p-5 sm:p-8 min-h-[250px] flex flex-col justify-between shadow-md'
        : 'fc-card-anim cursor-pointer rounded-3xl border-2 border-indigo-200 bg-gradient-to-br from-white via-white to-indigo-50/60 p-5 sm:p-8 min-h-[250px] flex flex-col justify-between shadow-md';

      if (!fcFlipped) {
        document.getElementById('fcCardContent').innerHTML = `
          <div class="flex items-center gap-2 flex-wrap">
            <span class="px-2.5 py-0.5 rounded-lg text-xs font-extrabold ${subjBadge}">${esc(e.subject)}</span>
            <span class="px-2.5 py-0.5 rounded-lg text-xs font-bold ${bucketColor}">${esc(e.bucket)}</span>
            <span class="text-xs font-semibold text-slate-500">${e.misses} miss(es) • ${esc(e.lastMissed)}</span>
          </div>
          <div class="pt-2">
            <div class="text-[11px] uppercase tracking-wider font-extrabold text-indigo-600">Test Your Recall Blind</div>
            <h3 class="text-lg sm:text-2xl font-extrabold text-slate-900 mt-1 leading-snug">${renderMathExpr(e.topic, /^(Quant|Calc)$/i.test(e.subject))}</h3>
            ${e.samples ? `<p class="text-xs text-slate-600 mt-2.5"><strong>Where you slipped:</strong> ${esc(e.samples)}</p>` : ''}
          </div>
        `;
        document.getElementById('fcCardFooter').innerHTML = `
          <span>Recall the exact rule first, then tap to reveal.</span>
          <span class="font-extrabold text-indigo-700 shrink-0 ml-2">Tap to Flip ↻</span>
        `;
      } else {
        document.getElementById('fcCardContent').innerHTML = `
          <div class="flex items-center gap-2 flex-wrap">
            <span class="px-2.5 py-0.5 rounded-lg text-xs font-extrabold bg-emerald-600 text-white">RULE &amp; FIX</span>
            <span class="text-xs font-bold text-slate-700">${esc(e.subject)} — ${renderMathExpr(e.topic, /^(Quant|Calc)$/i.test(e.subject))}</span>
          </div>
          <div class="fc-back-font text-[15px] sm:text-base text-slate-800">${formatRuleHtml(getEnrichedFlashcardRule(e), false, /^(Quant|Calc)$/i.test(e.subject))}</div>
          ${getBloodRelationFamilyTreeSvg(e)}
          ${e.samples ? `<div class="text-xs text-slate-500 pt-1"><strong>Sample Q#s:</strong> ${esc(e.samples)}</div>` : ''}
        `;
        document.getElementById('fcCardFooter').innerHTML = `
          <span>Status: <strong class="${e.status === 'Active' ? 'text-rose-700' : 'text-emerald-700'}">${esc(e.status)}</strong></span>
          <span class="font-extrabold text-emerald-700 shrink-0 ml-2">Tap for Front ↺</span>
        `;
      }
      const markBtn = document.getElementById('fcMarkFixedBtn');
      if (markBtn) markBtn.textContent = e.status === 'Active' ? 'Got It (Fixed)' : 'Re-Open';
      const drillWrap = document.getElementById('fcDrillCbtWrap');
      const drillBtn = document.getElementById('fcDrillCbtBtn');
      if (drillWrap && drillBtn && typeof getMatchingCbtRemId === 'function') {
        const remId = getMatchingCbtRemId(e);
        if (remId && fcFlipped) {
          drillBtn.setAttribute('data-cbt-target', remId);
          drillWrap.classList.remove('hidden');
        } else {
          drillWrap.classList.add('hidden');
        }
      }
    }

    function renderErrors() {
      const list = getFilteredErrors();
      document.getElementById('errorCountBadge').textContent = `${list.length} cluster(s)`;
      renderFlashcard(list);

      document.getElementById('errorCardsGrid').innerHTML = list.map(e => {
        const isActive = e.status === 'Active';
        const subjBadge = SUBJECT_BADGE[e.subject] || 'bg-slate-900 text-white';
        const bucketColor = e.bucket === 'Concept Gap' ? 'bg-rose-100 text-rose-800' : e.bucket === 'Reading/Calc Slip' ? 'bg-amber-100 text-amber-800' : 'bg-indigo-100 text-indigo-800';
        return `
          <div class="p-4 rounded-2xl border ${isActive ? 'bg-white border-slate-200' : 'bg-emerald-50/50 border-emerald-200'} space-y-2">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${subjBadge}">${esc(e.subject)}</span>
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${bucketColor}">${esc(e.bucket)}</span>
                <span class="text-[11px] font-semibold text-slate-500">${e.misses} miss(es) • ${esc(e.lastMissed)}</span>
              </div>
              <button type="button" data-error-id="${e.id}" class="toggle-error-btn px-2.5 py-1 rounded-xl text-[11px] font-bold ${isActive ? 'bg-emerald-600 hover:bg-emerald-700 text-white' : 'bg-slate-200 hover:bg-slate-300 text-slate-700'}">
                ${isActive ? 'Mark Fixed' : 'Re-Open'}
              </button>
            </div>
            <h3 class="text-sm font-extrabold text-slate-900">${renderMathExpr(e.topic, /^(Quant|Calc)$/i.test(e.subject))}</h3>
            ${formatRuleHtml(e.rule, true, /^(Quant|Calc)$/i.test(e.subject))}
            ${e.samples ? `<div class="text-[11px] text-slate-500"><strong>Samples:</strong> ${esc(e.samples)}</div>` : ''}
          </div>
        `;
      }).join('') || '<div class="col-span-2 py-8 text-center text-xs text-slate-500">No error clusters match this filter.</div>';
    }

    function renderAll() {
      updateCountdown();
      renderDashboard();
      renderHabits();
      renderPractice();
      renderRoadmaps();
      renderSyllabus();
      renderErrors();
      if (window.lucide) lucide.createIcons();
    }

    function switchTab(tab) {
      activeTab = tab;
      if (tab !== 'cbt' && typeof stopBossTimer === 'function') stopBossTimer();
      if (tab !== 'roadmaps' && typeof clSprintActive !== 'undefined' && clSprintActive && typeof stopCalcSprint === 'function') stopCalcSprint(false);
      ['dashboard', 'habits', 'practice', 'roadmaps', 'syllabus', 'errors', 'cbt', 'typing'].forEach(t => {
        document.getElementById('view-' + t).classList.toggle('hidden', t !== tab);
      });
      document.querySelectorAll('#navTabs .tab-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tab);
      });
      document.querySelectorAll('#mobileBottomNav .mobile-nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tab);
      });
      if (tab === 'dashboard') renderDashboard();
      if (tab === 'typing' && typeof renderTypingHub === 'function') renderTypingHub();
      if (tab === 'cbt') renderCbtHome();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateTimerUI() {
      const m = String(Math.floor(timerSeconds / 60)).padStart(2, '0');
      const s = String(timerSeconds % 60).padStart(2, '0');
      document.getElementById('timerDisplay').textContent = `${m}:${s}`;
    }

    function nextQuizQuestion(forcedMode, forcedKey) {
      if (forcedMode) clActiveMode = forcedMode;
      clCurrentPrompt = buildCalcQuestion(clActiveMode, forcedKey);
      const qIdx = UNIT_FRACTIONS.findIndex(f => f.label === clCurrentPrompt.key);
      if (qIdx >= 0) currentQuizIdx = qIdx;
      const lbl = document.getElementById('clPromptLabel');
      if (lbl) lbl.textContent = clCurrentPrompt.promptLabel;
      document.getElementById('quizQuestion').textContent = clCurrentPrompt.question;
      const inp = document.getElementById('quizInput');
      if (inp) {
        inp.value = '';
        inp.placeholder = clCurrentPrompt.placeholder || 'Enter answer';
      }
      document.getElementById('quizFeedback').textContent = clCurrentPrompt.hint || 'Press Enter or tap Check';
      clQStartTs = Date.now();
    }

    function triggerBackupDownload() {
      const blob = new Blob([JSON.stringify(Object.assign({}, state, { __fcSrs: (typeof fcSrsState !== 'undefined' ? fcSrsState : null), __typing: (typeof typingState !== 'undefined' ? typingState : null), __calcLab: (typeof calcLabState !== 'undefined' ? calcLabState : null), __vocab: (typeof vocabState !== 'undefined' ? vocabState : null), __cbtStore: (typeof cbtStore !== 'undefined' ? cbtStore : null), __customCbt: (typeof customCbtSets !== 'undefined' ? customCbtSets : null) }), null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'ssc_cgl_2026_smart_planner_backup.json';
      a.click();
      URL.revokeObjectURL(url);
      try { localStorage.setItem(BACKUP_TS_KEY, new Date().toISOString()); } catch (e) {}
      renderDashboardPulse();
      showToast('Backup JSON downloaded');
    }

    // Navigation & Mobile Drawer
    document.getElementById('navTabs').addEventListener('click', e => {
      const btn = e.target.closest('.tab-btn');
      if (btn && btn.dataset.tab) switchTab(btn.dataset.tab);
    });
    document.getElementById('mobileBottomNav').addEventListener('click', e => {
      const btn = e.target.closest('.mobile-nav-btn');
      if (btn && btn.dataset.tab) switchTab(btn.dataset.tab);
    });
    document.querySelectorAll('.jump-tab-btn').forEach(btn => {
      btn.addEventListener('click', () => switchTab(btn.dataset.jumpTab));
    });
    document.getElementById('mobileMenuToggleBtn').addEventListener('click', () => {
      document.getElementById('mobileToolsDrawer').classList.toggle('hidden');
    });

    document.getElementById('mobileExportBtn').addEventListener('click', () => {
      document.getElementById('mobileToolsDrawer').classList.add('hidden');
      triggerBackupDownload();
    });
    document.getElementById('mobileImportBtn').addEventListener('click', () => {
      document.getElementById('mobileToolsDrawer').classList.add('hidden');
      document.getElementById('importInput').click();
    });
    document.getElementById('mobileResetBtn').addEventListener('click', () => {
      document.getElementById('mobileToolsDrawer').classList.add('hidden');
      document.getElementById('resetModal').classList.remove('hidden');
    });

    document.getElementById('targetDateInput').addEventListener('change', e => {
      state.targetDate = e.target.value || '2027-09-01';
      saveState();
      updateCountdown();
      showToast('Exam target date updated');
    });
    document.getElementById('mobileTargetDateInput').addEventListener('change', e => {
      state.targetDate = e.target.value || '2027-09-01';
      saveState();
      updateCountdown();
      showToast('Exam target date updated');
    });



    document.getElementById('todayHabitsQuickGrid').addEventListener('click', e => {
      const btn = e.target.closest('.quick-habit-btn');
      if (!btn) return;
      const idx = Number(btn.dataset.quickHabit);
      state.habits[idx].days['16'] = !state.habits[idx].days['16'];
      saveState();
      renderHabits();
      renderDashboard();
    });

    document.getElementById('habitTable').addEventListener('click', e => {
      const btn = e.target.closest('.habit-cell');
      if (!btn) return;
      const hIdx = Number(btn.dataset.habitIdx);
      const day = btn.dataset.day;
      state.habits[hIdx].days[day] = !state.habits[hIdx].days[day];
      saveState();
      renderHabits();
      renderDashboard();
    });

    document.getElementById('markTodayBtn').addEventListener('click', () => {
      const allDone = state.habits.every(h => h.days['16']);
      state.habits.forEach(h => h.days['16'] = !allDone);
      saveState();
      renderHabits();
      renderDashboard();
      showToast(allDone ? 'Cleared today\'s check-ins' : 'Marked all 9 habits done for today');
    });

    document.querySelectorAll('.timer-preset-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        clearInterval(timerInterval);
        timerInterval = null;
        timerPresetSeconds = Number(btn.dataset.presetMin) * 60;
        timerSeconds = timerPresetSeconds;
        document.getElementById('timerLabel').textContent = btn.dataset.presetLabel;
        document.getElementById('timerStatusBadge').textContent = 'Ready';
        updateTimerUI();
      });
    });

    document.getElementById('timerStartBtn').addEventListener('click', () => {
      if (timerInterval) return;
      document.getElementById('timerStatusBadge').textContent = 'Running';
      timerInterval = setInterval(() => {
        if (timerSeconds > 0) {
          timerSeconds--;
          updateTimerUI();
        } else {
          clearInterval(timerInterval);
          timerInterval = null;
          document.getElementById('timerStatusBadge').textContent = 'Time Up!';
          playChime();
          showToast('Sprint complete! Log your score in 90% Gate Log.');
        }
      }, 1000);
    });

    document.getElementById('timerPauseBtn').addEventListener('click', () => {
      clearInterval(timerInterval);
      timerInterval = null;
      document.getElementById('timerStatusBadge').textContent = 'Paused';
    });

    document.getElementById('timerResetBtn').addEventListener('click', () => {
      clearInterval(timerInterval);
      timerInterval = null;
      timerSeconds = timerPresetSeconds;
      document.getElementById('timerStatusBadge').textContent = 'Ready';
      updateTimerUI();
    });

    document.getElementById('togglePracticeFormBtn').addEventListener('click', () => {
      document.getElementById('addPracticeForm').classList.toggle('hidden');
    });
    document.getElementById('cancelPracticeFormBtn').addEventListener('click', () => {
      document.getElementById('addPracticeForm').classList.add('hidden');
    });
    document.getElementById('practiceSubjectFilter').addEventListener('change', renderPractice);
    document.getElementById('practiceGateFilter').addEventListener('change', renderPractice);
    document.getElementById('practiceModeFilter').addEventListener('change', renderPractice);
    document.getElementById('trendModeBtns').addEventListener('click', e => {
      const btn = e.target.closest('.trend-mode-btn');
      if (!btn) return;
      trendModeFilter = btn.dataset.trendMode;
      document.querySelectorAll('.trend-mode-btn').forEach(b => {
        const active = b.dataset.trendMode === trendModeFilter;
        b.className = active
          ? 'trend-mode-btn px-2.5 py-1 rounded-lg bg-indigo-600 text-white shadow-2xs'
          : 'trend-mode-btn px-2.5 py-1 rounded-lg text-slate-600 hover:text-slate-900';
      });
      renderDashboard();
    });

    document.getElementById('addPracticeForm').addEventListener('submit', e => {
      e.preventDefault();
      const correct = Number(document.getElementById('pfCorrect').value);
      const total = Math.max(1, Number(document.getElementById('pfTotal').value));
      state.practiceLog.push({
        id: Date.now(),
        date: document.getElementById('pfDate').value,
        subject: document.getElementById('pfSubject').value,
        revTopic: '—',
        revCorrect: null,
        revTotal: null,
        dayTopic: document.getElementById('pfTopic').value.trim(),
        dayCorrect: correct,
        dayTotal: total,
        time: document.getElementById('pfTime').value.trim() || 'Untimed',
        takeaway: document.getElementById('pfTakeaway').value.trim()
      });
      saveState();
      e.target.reset();
      document.getElementById('pfDate').value = getTodayIso();
      document.getElementById('pfTotal').value = '50';
      document.getElementById('addPracticeForm').classList.add('hidden');
      renderPractice();
      renderDashboard();
      const pct = (correct / total) * 100;
      showToast(pct >= 90 ? `Mastered (${pct.toFixed(1)}%) — 90% Gate Passed!` : `Logged (${pct.toFixed(1)}%) — Locked in Re-Drill (<90%)`);
    });

    document.getElementById('roadmapList').addEventListener('click', e => {
      if (e.target.classList.contains('roadmap-chk') || e.target.classList.contains('roadmap-week-chk')) return;
      const toggle = e.target.closest('[data-roadmap-toggle]');
      if (!toggle) return;
      const idx = Number(toggle.dataset.roadmapToggle);
      if (expandedRoadmapMonths.has(idx)) {
        expandedRoadmapMonths.delete(idx);
      } else {
        expandedRoadmapMonths.add(idx);
      }
      renderRoadmaps();
    });

    document.getElementById('roadmapList').addEventListener('change', e => {
      if (e.target.classList.contains('roadmap-chk')) {
        const idx = Number(e.target.dataset.roadmapIdx);
        const checked = e.target.checked;
        state.roadmap[idx].done = checked;
        if (Array.isArray(state.roadmap[idx].weeks)) {
          state.roadmap[idx].weeks.forEach(w => { w.done = checked; });
        }
        saveState();
        renderRoadmaps();
        return;
      }
      if (e.target.classList.contains('roadmap-week-chk')) {
        const idx = Number(e.target.dataset.roadmapIdx);
        const wIdx = Number(e.target.dataset.weekIdx);
        if (Array.isArray(state.roadmap[idx].weeks) && state.roadmap[idx].weeks[wIdx]) {
          const wasMonthDone = !!state.roadmap[idx].done;
          state.roadmap[idx].weeks[wIdx].done = e.target.checked;
          state.roadmap[idx].done = state.roadmap[idx].weeks.every(w => w.done);
          saveState();
          renderRoadmaps();
          if (e.target.checked) {
            spawnRmConfetti(e.target);
            if (!wasMonthDone && state.roadmap[idx].done) {
              showToast(`Boss Gate Cleared! +750 XP (${state.roadmap[idx].days})`);
            } else {
              showToast(`Mission Cleared! +250 XP (${state.roadmap[idx].weeks[wIdx].week})`);
            }
          }
        }
      }
    });

    document.getElementById('fractionGrid').addEventListener('click', e => {
      const btn = e.target.closest('.frac-btn');
      if (!btn) return;
      const d = btn.dataset.fracD;
      state.stage1Done[d] = !state.stage1Done[d];
      saveState();
      renderRoadmaps();
    });

    document.getElementById('stage2List').addEventListener('click', e => {
      const btn = e.target.closest('.s2-btn');
      if (!btn || btn.disabled) return;
      const id = btn.dataset.s2Id;
      state.stage2Done[id] = !state.stage2Done[id];
      saveState();
      renderRoadmaps();
    });

    document.getElementById('quizCheckBtn').addEventListener('click', checkCalcLabAnswer);
    document.getElementById('quizInput').addEventListener('keydown', e => {
      if (e.key === 'Enter') { e.preventDefault(); checkCalcLabAnswer(); }
    });
    document.getElementById('quizRevealBtn').addEventListener('click', () => nextQuizQuestion());

    const clModeBarEl = document.getElementById('clModeBar');
    if (clModeBarEl) clModeBarEl.addEventListener('click', e => {
      const btn = e.target.closest('.cl-mode-btn');
      if (btn && btn.dataset.clMode) setCalcMode(btn.dataset.clMode);
    });
    const clSprintBtnEl = document.getElementById('clSprintBtn');
    if (clSprintBtnEl) clSprintBtnEl.addEventListener('click', startCalcSprint);
    const clLeaksListEl = document.getElementById('clWeakLeaksList');
    if (clLeaksListEl) clLeaksListEl.addEventListener('click', e => {
      const btn = e.target.closest('.cl-leak-btn');
      if (btn && btn.dataset.leakKey) {
        nextQuizQuestion(btn.dataset.leakMode || 'frac_pct', btn.dataset.leakKey);
        renderCalcLabHUD();
        document.getElementById('quizInput').focus();
      }
    });
    const clClearLeaksEl = document.getElementById('clClearLeaksBtn');
    if (clClearLeaksEl) clClearLeaksEl.addEventListener('click', () => {
      calcLabState.weakLeaks = {};
      saveCalcLabState();
      renderCalcLabHUD();
      showToast('Weak leaks cleared');
    });

    const rmListEl = document.getElementById('roadmapList');
    if (rmListEl) rmListEl.addEventListener('click', e => {
      const saveBtn = e.target.closest('.rm-score-save-btn');
      if (saveBtn) {
        const key = saveBtn.dataset.scoreSave;
        const inp = rmListEl.querySelector(`.rm-score-input[data-score-key="${key}"]`);
        if (inp) {
          calcLabState.weekScores[key] = inp.value.trim();
          saveCalcLabState();
          showToast('Weekly gate score saved (+100 XP)'); renderRoadmaps();
        }
        return;
      }
      const launchBtn = e.target.closest('.rm-launch-btn');
      if (launchBtn) {
        const target = launchBtn.dataset.rmLaunch;
        if (target === 'calc_sprint') {
          const card = document.getElementById('calcLabCard');
          if (card) card.scrollIntoView({ behavior: 'smooth', block: 'center' });
          if (!clSprintActive) startCalcSprint();
        } else if (target === 'flashcards') {
          switchTab('errors');
          const fc = document.getElementById('fcCardBox');
          if (fc) setTimeout(() => fc.scrollIntoView({ behavior: 'smooth', block: 'center' }), 150);
        } else if (target === 'cbt') {
          switchTab('cbt');
        } else if (target === 'typing') {
          switchTab('typing');
        }
      }
    });

    document.getElementById('syllabusSubjectBtns').addEventListener('click', e => {
      const btn = e.target.closest('.syl-subj-btn');
      if (!btn) return;
      activeSyllabusSubject = btn.dataset.sylSubj;
      renderSyllabus();
    });
    document.getElementById('syllabusSearch').addEventListener('input', renderSyllabus);
    document.getElementById('syllabusPriorityFilter').addEventListener('change', renderSyllabus);
    function handleSyllabusStageChange(e) {
      if (!e.target.classList.contains('syl-stage-chk')) return;
      const tid = e.target.dataset.topicId;
      const sIdx = Number(e.target.dataset.stageIdx);
      const item = state.syllabus[activeSyllabusSubject].find(t => t.id === tid);
      if (item) {
        item.stages[sIdx] = e.target.checked;
        saveState();
        renderSyllabus();
        renderDashboard();
      }
    }
    document.getElementById('syllabusTable').addEventListener('change', handleSyllabusStageChange);
    document.getElementById('syllabusMobileCards').addEventListener('change', handleSyllabusStageChange);

    document.getElementById('toggleErrorFormBtn').addEventListener('click', () => {
      document.getElementById('addErrorForm').classList.toggle('hidden');
    });
    document.getElementById('cancelErrorFormBtn').addEventListener('click', () => {
      document.getElementById('addErrorForm').classList.add('hidden');
    });
    document.getElementById('errorSubjectFilter').addEventListener('change', renderErrors);
    document.getElementById('errorBucketFilter').addEventListener('change', renderErrors);
    document.getElementById('errorStatusFilter').addEventListener('change', renderErrors);

    document.getElementById('addErrorForm').addEventListener('submit', e => {
      e.preventDefault();
      state.errors.unshift({
        id: Date.now(),
        subject: document.getElementById('efSubject').value,
        topic: document.getElementById('efTopic').value.trim(),
        rule: document.getElementById('efRule').value.trim(),
        samples: document.getElementById('efSamples').value.trim(),
        bucket: document.getElementById('efBucket').value,
        misses: Math.max(1, Number(document.getElementById('efMisses').value)),
        lastMissed: getTodayIso(),
        status: 'Active'
      });
      saveState();
      e.target.reset();
      document.getElementById('addErrorForm').classList.add('hidden');
      fcIndex = 0;
      fcFlipped = false;
      renderErrors();
      renderDashboard();
      showToast('Error cluster added to Flashcard Deck');
    });

    document.getElementById('errModeFlashBtn').addEventListener('click', () => {
      errorViewMode = 'flashcards';
      fcFlipped = false;
      renderErrors();
      if (window.lucide) lucide.createIcons();
    });
    document.getElementById('errModeListBtn').addEventListener('click', () => {
      errorViewMode = 'list';
      renderErrors();
    });
    function animateCardFlip(cardEl, onMidpoint) {
      if (!cardEl || cardEl.dataset.flipping === '1') return;
      cardEl.dataset.flipping = '1';
      cardEl.classList.remove('fc-flip-in', 'fc-flip-prep');
      cardEl.classList.add('fc-flip-out');
      setTimeout(() => {
        onMidpoint();
        cardEl.classList.remove('fc-flip-out');
        cardEl.classList.add('fc-flip-prep');
        void cardEl.offsetWidth;
        cardEl.classList.remove('fc-flip-prep');
        cardEl.classList.add('fc-flip-in');
        setTimeout(() => {
          cardEl.classList.remove('fc-flip-in');
          cardEl.dataset.flipping = '';
        }, 210);
      }, 140);
    }

    function flipErrorFlashcard() {
      animateCardFlip(document.getElementById('fcCardBox'), () => {
        fcFlipped = !fcFlipped;
        renderErrors();
      });
    }
    document.getElementById('fcCardBox').addEventListener('click', flipErrorFlashcard);
    document.getElementById('fcFlipBtn').addEventListener('click', flipErrorFlashcard);
    document.getElementById('fcPrevBtn').addEventListener('click', () => {
      const list = (typeof getFcDeckList === 'function') ? getFcDeckList(getFilteredErrors()) : getFilteredErrors();
      if (!list.length) return;
      fcIndex = (fcIndex - 1 + list.length) % list.length;
      fcFlipped = false;
      renderErrors();
    });
    document.getElementById('fcNextBtn').addEventListener('click', () => {
      const list = (typeof getFcDeckList === 'function') ? getFcDeckList(getFilteredErrors()) : getFilteredErrors();
      if (!list.length) return;
      fcIndex = (fcIndex + 1) % list.length;
      fcFlipped = false;
      renderErrors();
    });
    document.getElementById('fcStillTrickyBtn').addEventListener('click', () => {
      const list = getFilteredErrors();
      if (!list.length) return;
      fcIndex = (fcIndex + 1) % list.length;
      fcFlipped = false;
      renderErrors();
      showToast('Kept Active — next card loaded');
    });
    document.getElementById('fcMarkFixedBtn').addEventListener('click', () => {
      const list = getFilteredErrors().filter(e => e.status !== 'Fixed');
      if (!list.length) return;
      const cur = list[Math.min(fcIndex, list.length - 1)];
      const err = state.errors.find(x => x.id === cur.id);
      if (err) {
        markErrorFixedPersist(err, err.status === 'Active');
        saveState();
        fcFlipped = false;
        renderErrors();
        renderDashboard();
        showToast(err.status === 'Fixed' ? 'Marked Fixed! Next card ready.' : 'Re-opened for Re-Drill');
      }
    });
    document.getElementById('fcShuffleBtn').addEventListener('click', () => {
      const ids = state.errors.map(x => x.id);
      for (let i = ids.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [ids[i], ids[j]] = [ids[j], ids[i]];
      }
      fcOrder = ids;
      fcIndex = 0;
      fcFlipped = false;
      renderErrors();
      showToast('Flashcard deck shuffled');
    });

    document.getElementById('errorCardsGrid').addEventListener('click', e => {
      const btn = e.target.closest('.toggle-error-btn');
      if (!btn) return;
      const id = Number(btn.dataset.errorId);
      const err = state.errors.find(x => x.id === id);
      if (err) {
        markErrorFixedPersist(err, err.status === 'Active');
        saveState();
        renderErrors();
        renderDashboard();
        showToast(err.status === 'Fixed' ? 'Marked Fixed!' : 'Re-opened for Re-Drill');
      }
    });

    // Export / Import / Reset / Sync
    document.getElementById('exportBtn').addEventListener('click', triggerBackupDownload);

    document.getElementById('importInput').addEventListener('change', e => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (parsed && parsed.syllabus && parsed.practiceLog) {
            if (parsed.__fcSrs && typeof fcSrsState !== 'undefined') {
              fcSrsState = parsed.__fcSrs;
              if (typeof saveFcSrs === 'function') saveFcSrs();
              delete parsed.__fcSrs;
            }
            if (parsed.__typing && typeof typingState !== 'undefined') {
              typingState = parsed.__typing;
              if (typeof saveTypingState === 'function') saveTypingState();
              delete parsed.__typing;
            }
            if (parsed.__calcLab && typeof calcLabState !== 'undefined') {
              calcLabState = parsed.__calcLab;
              if (typeof saveCalcLabState === 'function') saveCalcLabState();
              delete parsed.__calcLab;
            }
            if (parsed.__vocab && typeof vocabState !== 'undefined') {
              vocabState = parsed.__vocab;
              if (typeof saveVocabState === 'function') saveVocabState();
              delete parsed.__vocab;
            }
            if (parsed.__cbtStore && typeof cbtStore !== 'undefined') {
              cbtStore = parsed.__cbtStore;
              if (typeof saveCbtStore === 'function') saveCbtStore();
              delete parsed.__cbtStore;
            }
            if (Array.isArray(parsed.__customCbt) && typeof customCbtSets !== 'undefined') {
              customCbtSets = parsed.__customCbt;
              if (typeof saveCustomCbtSets === 'function') saveCustomCbtSets();
              if (typeof mergeCustomCbtSets === 'function') mergeCustomCbtSets();
              delete parsed.__customCbt;
            }
            state = parsed;
            saveState();
            renderAll();
            showToast('Backup restored successfully');
          } else {
            showToast('Invalid backup file format');
          }
        } catch (err) {
          showToast('Could not parse backup JSON');
        }
      };
      reader.readAsText(file);
    });

    document.getElementById('openResetModalBtn').addEventListener('click', () => {
      document.getElementById('resetModal').classList.remove('hidden');
    });
    document.getElementById('cancelResetBtn').addEventListener('click', () => {
      document.getElementById('resetModal').classList.add('hidden');
    });
    document.getElementById('confirmResetBtn').addEventListener('click', () => {
      state = defaultState();
      saveState();
      document.getElementById('resetModal').classList.add('hidden');
      renderAll();
      showToast('Planner reset to fresh Day 1 start');
    });

    function parseCsvLine(line) {
      const res = [];
      let cur = '', inQ = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          if (inQ && line[i + 1] === '"') { cur += '"'; i++; }
          else inQ = !inQ;
        } else if (ch === ',' && !inQ) {
          res.push(cur.trim()); cur = '';
        } else {
          cur += ch;
        }
      }
      res.push(cur.trim());
      return res;
    }

    function copyTextFallback(text) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast('Copied active errors (TSV) — paste into Sheet')).catch(() => {
          const ta = document.createElement('textarea');
          ta.value = text;
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast('Copied active errors (TSV) — paste into Sheet');
        });
      } else {
        const ta = document.createElement('textarea');
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        showToast('Copied active errors (TSV) — paste into Sheet');
      }
    }

    document.getElementById('openSyncModalBtn').addEventListener('click', () => {
      document.getElementById('syncModal').classList.remove('hidden');
      if (window.lucide) lucide.createIcons();
    });
    document.getElementById('closeSyncModalBtn').addEventListener('click', () => {
      document.getElementById('syncModal').classList.add('hidden');
    });
    document.getElementById('doneSyncModalBtn').addEventListener('click', () => {
      document.getElementById('syncModal').classList.add('hidden');
    });

    document.getElementById('copyErrorsTsvBtn').addEventListener('click', () => {
      const rows = state.errors.filter(e => e.status === 'Active').map(e =>
        [e.subject, e.topic, e.rule, e.samples, e.bucket, e.misses, e.lastMissed, e.status].join('\t')
      );
      copyTextFallback(rows.join('\n'));
    });

    document.getElementById('csvImportInput').addEventListener('change', e => {
      const file = e.target.files[0];
      if (!file) return;
      const mode = document.getElementById('csvImportType').value;
      const reader = new FileReader();
      reader.onload = ev => {
        const lines = String(ev.target.result || '').split(/\r?\n/).filter(l => l.trim());
        let added = 0;
        if (mode === 'errors') {
          const existingKeys = new Set(state.errors.map(x => `${x.subject}|${x.topic}|${x.samples}`));
          lines.forEach(line => {
            const cols = parseCsvLine(line);
            if (cols.length >= 8 && ['Quant', 'Reasoning', 'English', 'General Awareness', 'Computer & DEST'].includes(cols[0])) {
              const key = `${cols[0]}|${cols[1]}|${cols[3]}`;
              if (!existingKeys.has(key)) {
                state.errors.unshift({
                  id: Date.now() + added,
                  subject: cols[0],
                  topic: cols[1],
                  rule: cols[2],
                  samples: cols[3],
                  bucket: cols[4] || 'Concept Gap',
                  misses: Math.max(1, parseInt(cols[5], 10) || 1),
                  lastMissed: cols[6] || getTodayIso(),
                  status: cols[7] || 'Active'
                });
                existingKeys.add(key);
                added++;
              }
            }
          });
        } else {
          const existingKeys = new Set(state.practiceLog.map(x => `${x.date}|${x.subject}|${x.dayTopic}`));
          lines.forEach(line => {
            const cols = parseCsvLine(line);
            if (cols.length >= 10 && /^\d{4}-\d{2}-\d{2}/.test(cols[0]) && cols[1]) {
              const key = `${cols[0].slice(0, 10)}|${cols[1]}|${cols[6]}`;
              if (!existingKeys.has(key)) {
                state.practiceLog.push({
                  id: Date.now() + added,
                  date: cols[0].slice(0, 10),
                  subject: cols[1],
                  revTopic: cols[2] || '—',
                  revCorrect: cols[3] ? parseInt(cols[3], 10) : null,
                  revTotal: cols[4] ? parseInt(cols[4], 10) : null,
                  dayTopic: cols[6] || '—',
                  dayCorrect: cols[7] ? parseInt(cols[7], 10) : null,
                  dayTotal: cols[8] ? parseInt(cols[8], 10) : null,
                  time: cols[10] || 'Untimed',
                  takeaway: cols[12] || ''
                });
                existingKeys.add(key);
                added++;
              }
            }
          });
        }
        if (cbtTbl && Array.isArray(cbtTbl.rows) && cbtTbl.rows.length > 0) {
          const byId = new Map();
          const notesById = new Map(CBT_TESTS.map(t => [t.id, { notesTitle: t.notesTitle, notes: t.notes }]));
          cbtTbl.rows.forEach(row => {
            const c = row.c || [];
            const tid = String(cellVal(c[0]) || '').trim();
            const qid = String(cellVal(c[5]) || '').trim();
            const qText = String(cellVal(c[7]) || '').trim();
            const ans = String(cellVal(c[12]) || '').trim().toUpperCase();
            if (!tid || !qid || !qText || !['A','B','C','D'].includes(ans)) return;
            if (!byId.has(tid)) {
              const prevNotes = notesById.get(tid) || {};
              byId.set(tid, {
                id: tid,
                date: fmtIsoDate(cellVal(c[1])) || '2026-12-17',
                subject: String(cellVal(c[2]) || 'General').trim(),
                title: String(cellVal(c[3]) || tid).trim(),
                shortDesc: 'Live synced from Google Sheet (Daily CBT tab)',
                durationMin: Math.max(5, Number(cellVal(c[4]) || 20)),
                notesTitle: prevNotes.notesTitle || '',
                notes: prevNotes.notes || [],
                questions: []
              });
            }
            const qObj = {
              id: qid,
              section: String(cellVal(c[6]) || 'Practice').trim(),
              q: qText,
              opts: [
                String(cellVal(c[8]) || '').trim(),
                String(cellVal(c[9]) || '').trim(),
                String(cellVal(c[10]) || '').trim(),
                String(cellVal(c[11]) || '').trim()
              ],
              ans
            };
            const pas = String(cellVal(c[13]) || '').trim();
            if (pas) qObj.passage = pas;
            byId.get(tid).questions.push(qObj);
          });
          const liveTests = Array.from(byId.values()).filter(t => t.questions.length > 0);
          if (liveTests.length > 0) {
            CBT_TESTS = liveTests;
            if (activeTab === 'cbt' && !activeCbtId) renderCbtHome();
          }
        }

        saveState();
        if (typeof syncSheetAttemptsToHistory === 'function') syncSheetAttemptsToHistory();
        renderAll();
        if (typeof renderCbtHome === 'function') renderCbtHome();
        e.target.value = '';
        showToast(added > 0 ? `Merged ${added} new row(s) from CSV!` : 'No new rows found in CSV');
      };
      reader.readAsText(file);
    });

    // Live Google Sheets Auto-Sync (GViz JSONP - zero CORS issues on mobile & PC)
    const LIVE_SHEET_ID = '';
    let syncInFlight = false;

    function gvizJsonp(sheetName, rangeStr, handlerName) {
      return new Promise((resolve, reject) => {
        const cbName = '__gvizCb_' + handlerName + '_' + Date.now();
        const timer = setTimeout(() => {
          delete window[cbName];
          script.remove();
          reject(new Error('Timeout'));
        }, 9000);
        window[cbName] = resp => {
          clearTimeout(timer);
          delete window[cbName];
          script.remove();
          if (resp && resp.status === 'ok' && resp.table) resolve(resp.table);
          else reject(new Error('Sheet not public or unavailable'));
        };
        const script = document.createElement('script');
        const params = new URLSearchParams({
          sheet: sheetName,
          tqx: `out:json;responseHandler:${cbName}`
        });
        if (rangeStr) params.set('range', rangeStr);
        script.src = `https://docs.google.com/spreadsheets/d/${LIVE_SHEET_ID}/gviz/tq?${params.toString()}`;
        script.onerror = () => {
          clearTimeout(timer);
          delete window[cbName];
          script.remove();
          reject(new Error('Network/Permission blocked'));
        };
        document.head.appendChild(script);
      });
    }

    function cellVal(cell) {
      if (!cell) return null;
      if (cell.f !== undefined && cell.f !== null && typeof cell.v === 'string' && cell.v.startsWith('Date(')) return cell.f;
      if (typeof cell.v === 'string' && cell.v.startsWith('Date(')) {
        const m = cell.v.match(/Date\((\d+),(\d+),(\d+)\)/);
        if (m) {
          const y = m[1], mo = String(Number(m[2]) + 1).padStart(2, '0'), d = String(Number(m[3])).padStart(2, '0');
          return `${y}-${mo}-${d}`;
        }
      }
      return cell.v !== undefined ? cell.v : null;
    }

    function fmtIsoDate(v) {
      if (!v) return '';
      const s = String(v).trim();
      if (/^\d{4}-\d{2}-\d{2}/.test(s)) return s.slice(0, 10);
      const d = new Date(s);
      if (!isNaN(d.getTime())) return d.toISOString().slice(0, 10);
      return s;
    }

    async function syncFromLiveGoogleSheet(silent = false) {
      if (!LIVE_SHEET_ID) {
        if (!silent) showToast('Standalone mode — use Backup JSON or optional CSV import.');
        return;
      }
      if (syncInFlight) return;
      syncInFlight = true;
      const badge = document.getElementById('liveSyncBadge');
      if (badge) badge.textContent = 'Syncing...';
      try {
        const [errTbl, pracTbl, cbtTbl] = await Promise.all([
          gvizJsonp('AIR 1 Error Log', 'A50:H500', 'err'),
          gvizJsonp('Practice Sheet Log', 'A6:M250', 'prac'),
          gvizJsonp('Daily CBT', 'A2:O500', 'cbt').catch(() => null)
        ]);

        // Parse Errors (keep latest 35 rows in reverse chronological order so newest flashcards appear first)
        const parsedErrors = [];
        (errTbl.rows || []).forEach((row, idx) => {
          const c = row.c || [];
          const subj = cellVal(c[0]);
          const topic = cellVal(c[1]);
          const rule = cellVal(c[2]);
          if (!subj || !topic || !rule) return;
          parsedErrors.push({
            id: 50 + idx,
            subject: String(subj).trim(),
            topic: String(topic).trim(),
            rule: String(rule).trim(),
            samples: String(cellVal(c[3]) || '').trim(),
            bucket: String(cellVal(c[4]) || 'Concept Gap').trim(),
            misses: Math.max(1, Number(cellVal(c[5]) || 1)),
            lastMissed: fmtIsoDate(cellVal(c[6])) || getTodayIso(),
            status: String(cellVal(c[7]) || 'Active').trim()
          });
        });
        if (parsedErrors.length > 0) {
          const fixedMap = (state.fixedErrorKeys && typeof state.fixedErrorKeys === 'object') ? state.fixedErrorKeys : {};
          parsedErrors.forEach(e => {
            if (fixedMap[makeErrorKey(e)]) e.status = 'Fixed';
          });
          // Prioritize recent active rows + keep deck focused (newest first)
          const activeNewest = parsedErrors.filter(e => e.status === 'Active').reverse();
          const fixedRecent = parsedErrors.filter(e => e.status !== 'Active').slice(-10).reverse();
          state.errors = [...activeNewest.slice(0, 30), ...fixedRecent];
        }

        // Parse Practice Sheet Log
        const parsedPractice = [];
        (pracTbl.rows || []).forEach((row, idx) => {
          const c = row.c || [];
          const dt = fmtIsoDate(cellVal(c[0]));
          const subj = cellVal(c[1]);
          if (!dt || !subj) return;
          const rc = cellVal(c[3]), rt = cellVal(c[4]);
          const dc = cellVal(c[7]), dtot = cellVal(c[8]);
          parsedPractice.push({
            id: idx + 1,
            date: dt,
            subject: String(subj).trim(),
            revTopic: String(cellVal(c[2]) || '—').trim(),
            revCorrect: rc !== null && rc !== '' ? Number(rc) : null,
            revTotal: rt !== null && rt !== '' ? Number(rt) : null,
            dayTopic: String(cellVal(c[6]) || '—').trim(),
            dayCorrect: dc !== null && dc !== '' ? Number(dc) : null,
            dayTotal: dtot !== null && dtot !== '' ? Number(dtot) : null,
            time: String(cellVal(c[10]) || 'Untimed').trim(),
            takeaway: String(cellVal(c[12]) || '').trim()
          });
        });
        if (parsedPractice.length > 0) {
          state.practiceLog = parsedPractice;
        }

        // Keep the 12-week all-subject 2026 roadmap intact (do not overwrite with legacy English!A32:G39 rows).

        saveState();
        renderAll();
        const now = new Date();
        const hhmm = now.toTimeString().slice(0, 5);
        if (badge) badge.textContent = `Live · ${hhmm}`;
        if (!silent) showToast(`Live Synced: ${state.practiceLog.length} sheets, ${state.errors.filter(e => e.status === 'Active').length} active flashcards`);
      } catch (err) {
        if (badge) badge.textContent = 'Auto-Sync';
        if (!silent) showToast('Set Sheet sharing to "Anyone with link -> Viewer" for auto-sync');
      } finally {
        syncInFlight = false;
      }
    }

    document.getElementById('autoSyncNowBtn').addEventListener('click', () => syncFromLiveGoogleSheet(false));
    document.getElementById('mobileSyncBtn').addEventListener('click', () => {
      document.getElementById('mobileToolsDrawer').classList.add('hidden');
      syncFromLiveGoogleSheet(false);
    });

    const pfDateEl = document.getElementById('pfDate');
    if (pfDateEl && !pfDateEl.value) pfDateEl.value = getTodayIso();

    const openWeekBtn = document.getElementById('autopilotOpenWeekBtn');
    if (openWeekBtn) {
      openWeekBtn.addEventListener('click', () => {
        const pos = getActiveRoadmapPosition();
        expandedRoadmapMonths.add(pos.mIdx);
        roadmapAutoExpanded = true;
        renderRoadmaps();
        if (typeof switchTab === 'function') switchTab('roadmaps');
      });
    }

    // Update badge wording on live sync success to reflect automatic mode
    // Bind pill modes, SRS rating buttons, Undo & Drill-in-CBT
    document.querySelectorAll('.fc-mode-pill').forEach(btn => {
      btn.addEventListener('click', () => {
        fcDeckMode = btn.getAttribute('data-fc-mode') || 'active';
        fcIndex = 0;
        fcFlipped = false;
        renderErrors();
      });
    });
    document.querySelectorAll('[data-srs-rate]').forEach(btn => {
      btn.addEventListener('click', () => rateFlashcardSrs(btn.getAttribute('data-srs-rate')));
    });
    const fcUndoBtnEl = document.getElementById('fcUndoBtn');
    if (fcUndoBtnEl) fcUndoBtnEl.addEventListener('click', undoFlashcardRating);
    const fcDrillBtnEl = document.getElementById('fcDrillCbtBtn');
    if (fcDrillBtnEl) fcDrillBtnEl.addEventListener('click', () => {
      const targetId = fcDrillBtnEl.getAttribute('data-cbt-target');
      if (!targetId) return;
      const tabBtn = document.querySelector('[data-tab="cbt"]');
      if (tabBtn) tabBtn.click();
      setTimeout(() => {
        cbtActiveCat = 'remediation';
        if (typeof startCbtTest === 'function') startCbtTest(targetId);
      }, 60);
    });
    // Flashcard keyboard shortcuts (Space, Left/Right, 1-4, S, Z)
    document.addEventListener('keydown', (ev) => {
      const tag = (ev.target && ev.target.tagName || '').toLowerCase();
      if (tag === 'input' || tag === 'textarea' || tag === 'select') return;
      const runner = document.getElementById('cbtRunnerView');
      if (runner && !runner.classList.contains('hidden')) return;
      const panel = document.getElementById('errorFlashcardPanel');
      if (!panel || panel.classList.contains('hidden')) return;
      const rect = panel.getBoundingClientRect();
      if (rect.width === 0 && rect.height === 0) return;

      if (ev.code === 'Space') {
        ev.preventDefault();
        flipErrorFlashcard();
      } else if (ev.key === 'ArrowRight') {
        ev.preventDefault();
        document.getElementById('fcNextBtn').click();
      } else if (ev.key === 'ArrowLeft') {
        ev.preventDefault();
        document.getElementById('fcPrevBtn').click();
      } else if (ev.key === '1') {
        rateFlashcardSrs('again');
      } else if (ev.key === '2') {
        rateFlashcardSrs('hard');
      } else if (ev.key === '3') {
        rateFlashcardSrs('good');
      } else if (ev.key === '4') {
        rateFlashcardSrs('easy');
      } else if (ev.key === 's' || ev.key === 'S') {
        document.getElementById('fcShuffleBtn').click();
      } else if (ev.key === 'z' || ev.key === 'Z') {
        undoFlashcardRating();
      }
    });
    migrateDec17MicroCards();

    renderAll();
    renderAutopilot();
    updateTimerUI();
    syncFromLiveGoogleSheet(true);

    // Live Autopilot clock tick every 30s
    setInterval(() => {
      renderAutopilot();
      updateCountdown();
    }, 30000);

    // Fully Automatic Background Google Sheet Sync: every 3 min + on tab focus + on reconnect
    setInterval(() => {
      if (document.visibilityState === 'visible') syncFromLiveGoogleSheet(true);
    }, 180000);
    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible') {
        renderAutopilot();
        updateCountdown();
        syncFromLiveGoogleSheet(true);
      }
    });
    window.addEventListener('online', () => syncFromLiveGoogleSheet(true));

    // ==================== PAPERLESS SSC CBT ENGINE ====================
    var CBT_TESTS = [];
    const CBT_STORE_KEY = 'ssc_smart_cbt_v1';
    const CBT_TIER_KEY = 'ssc_smart_cbt_tier_v1';
    var cbtStore = {};
    try { cbtStore = JSON.parse(localStorage.getItem(CBT_STORE_KEY) || '{}') || {}; } catch (e) { cbtStore = {}; }
    function saveCbtStore() { try { localStorage.setItem(CBT_STORE_KEY, JSON.stringify(cbtStore)); } catch (e) {} }
    const CBT_HISTORY_KEY = 'ssc_smart_cbt_history_v1';
    const CBT_ATTEMPTS_KEY = 'ssc_smart_cbt_attempts_v1';
    var cbtHistory = {};
    var cbtAttempts = [];
    var cbtViewingAttempt = null;
    try { cbtHistory = JSON.parse(localStorage.getItem(CBT_HISTORY_KEY) || '{}') || {}; } catch (e) { cbtHistory = {}; }
    try { cbtAttempts = JSON.parse(localStorage.getItem(CBT_ATTEMPTS_KEY) || '[]') || []; } catch (e) { cbtAttempts = []; }
    if (!Array.isArray(cbtAttempts)) cbtAttempts = [];
    function saveCbtHistory() { try { localStorage.setItem(CBT_HISTORY_KEY, JSON.stringify(cbtHistory)); } catch (e) {} }
    function saveCbtAttempts() { try { localStorage.setItem(CBT_ATTEMPTS_KEY, JSON.stringify(cbtAttempts)); } catch (e) {} }

    function syncSheetAttemptsToHistory() {
      if (!Array.isArray(state.practiceLog) || !state.practiceLog.length) return false;
      let changed = false;
      const pushCloudEntry = (idTag, date, subject, title, right, total, timeStr, takeaway) => {
        if (!title || !total || total <= 0 || right === null || right === undefined) return;
        const r = Number(right), t = Number(total);
        if (Number.isNaN(r) || Number.isNaN(t)) return;
        const norm = s => String(s || '').toLowerCase().replace(/[^a-z0-9]/g, '');
        const sig = `sheet_${idTag}_${date}_${norm(title)}_${r}_${t}`;
        const alreadyHas = cbtAttempts.some(a =>
          a._sig === sig ||
          (a.source === 'sheet' && a.date === date && norm(a.title) === norm(title) && a.right === r && a.total === t) ||
          (a.source !== 'sheet' && a.date === date && a.right === r && a.total === t && (norm(a.title).includes(norm(title).slice(0, 12)) || norm(title).includes(norm(a.title).slice(0, 12))))
        );
        if (alreadyHas) return;
        const pct = Math.round((r / t) * 1000) / 10;
        const wrong = Math.max(0, t - r);
        const t1Score = Math.round((r * 2 - wrong * 0.5) * 10) / 10;
        const t2Score = r * 3 - wrong;
        cbtAttempts.push({
          attemptId: 'cloud_' + sig.slice(0, 48),
          testId: 'cloud_sheet',
          attemptNum: 1,
          source: 'sheet',
          date: String(date || getTodayIso()),
          time: 'Cloud',
          subject: String(subject || 'General'),
          title: String(title),
          right: r,
          wrong: wrong,
          skipped: 0,
          total: t,
          pct: pct,
          passed: pct >= 90,
          t1Score: t1Score,
          t1Max: t * 2,
          t2Score: t2Score,
          t2Max: t * 3,
          usedMin: String(timeStr || '—').replace(/\s*m(in)?$/i, '') || '—',
          takeaway: String(takeaway || ''),
          _sig: sig,
          sess: null
        });
        changed = true;
      };

      state.practiceLog.forEach((p, i) => {
        if (p.dayTopic && p.dayTotal > 0 && p.dayCorrect !== null && p.dayCorrect !== undefined) {
          pushCloudEntry(`d${i}`, p.date, p.subject, p.dayTopic, p.dayCorrect, p.dayTotal, p.time, p.takeaway);
        }
        if (p.revTopic && p.revTopic !== '—' && p.revTotal > 0 && p.revCorrect !== null && p.revCorrect !== undefined) {
          pushCloudEntry(`r${i}`, p.date, p.subject, `${p.revTopic} (Remediation)`, p.revCorrect, p.revTotal, p.time, p.takeaway);
        }
      });

      if (changed) {
        cbtAttempts.sort((a, b) => {
          const da = String(a.date || ''), db = String(b.date || '');
          if (da !== db) return db.localeCompare(da);
          if ((a.source === 'sheet') !== (b.source === 'sheet')) return a.source === 'sheet' ? 1 : -1;
          return 0;
        });
        if (cbtAttempts.length > 120) cbtAttempts = cbtAttempts.slice(0, 120);
        saveCbtAttempts();
      }
      return changed;
    }
    function archiveCbtSession(testId, sess) {
      if (!sess || !sess.submitted) return;
      const snap = JSON.parse(JSON.stringify(sess));
      cbtHistory[testId] = snap;
      saveCbtHistory();
      const t = typeof getCbtTestById === 'function' ? getCbtTestById(testId) : null;
      const sig = JSON.stringify(snap.answers || {}) + '|' + (snap.completedAt || '');
      const exists = cbtAttempts.some(a => a.testId === testId && a._sig === sig);
      if (!exists && t) {
        const g = typeof gradeCbt === 'function' ? gradeCbt(t, snap) : { right: 0, wrong: 0, skipped: 0, total: t.questions.length, pct: 0, passed: false, t1Score: 0, t1Max: 0, t2Score: 0, t2Max: 0 };
        const usedMin = Math.max(1, Math.round(((t.durationMin * 60) - (snap.remainingSec || 0)) / 60));
        const attemptNum = cbtAttempts.filter(a => a.testId === testId).length + 1;
        cbtAttempts.unshift({
          attemptId: 'att_' + Date.now() + '_' + Math.floor(Math.random() * 9999),
          _sig: sig,
          testId,
          attemptNum,
          subject: t.subject,
          title: t.title,
          date: new Date().toISOString().slice(0, 10),
          time: snap.completedAt || new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
          right: g.right,
          wrong: g.wrong,
          skipped: g.skipped,
          total: g.total,
          pct: g.pct,
          passed: g.passed,
          t1Score: g.t1Score,
          t1Max: g.t1Max,
          t2Score: g.t2Score,
          t2Max: g.t2Max,
          usedMin,
          sess: snap
        });
        if (cbtAttempts.length > 100) cbtAttempts = cbtAttempts.slice(0, 100);
        saveCbtAttempts();
        if (typeof pushCbtToGoogleSheet === 'function') pushCbtToGoogleSheet(t, g, snap, usedMin);
      }
    }

    const CBT_AUTOLOG_KEY = 'ssc_smart_autolog_url_v1';
    const DEFAULT_AUTOLOG_URL = '';
    function getAutoLogUrl() {
      try {
        const saved = localStorage.getItem(CBT_AUTOLOG_KEY);
        if (saved === 'OFF') return '';
        return String(saved || DEFAULT_AUTOLOG_URL).trim();
      } catch (e) { return DEFAULT_AUTOLOG_URL; }
    }
    function refreshAutoLogBtn() {
      const btn = document.getElementById('cbtAutoLogBtn');
      if (!btn) return;
      const url = getAutoLogUrl();
      if (url) {
        btn.textContent = 'Auto-Log ON';
        btn.className = 'px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shrink-0 transition';
      } else {
        btn.textContent = 'Auto-Log Setup';
        btn.className = 'px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs font-extrabold shrink-0 transition';
      }
    }
    function pushCbtToGoogleSheet(test, g, snap, usedMin) {
      const url = getAutoLogUrl();
      if (!url) return;
      const totalSec = (test.questions || []).reduce((acc, q) => acc + (Number((snap.qTimes || {})[q.id]) || 0), 0);
      const avgSec = g.total > 0 ? Math.round(totalSec / g.total) : 0;
      const payload = {
        date: typeof getTodayIso === 'function' ? getTodayIso() : new Date().toISOString().slice(0, 10),
        subject: test.subject,
        title: test.title,
        right: g.right,
        wrong: g.wrong,
        skipped: g.skipped,
        total: g.total,
        pct: g.pct,
        passed: g.passed,
        t1Score: g.t1Score,
        t1Max: g.t1Max,
        usedMin: usedMin,
        avgSec: avgSec,
        slowCount: g.slowCount || 0,
        missesCount: (g.misses || []).length,
        misses: (g.misses || []).map(m => ({
          id: m.id,
          q: m.q,
          chose: m.chosen || '-',
          correct: m.correct,
          skipped: m.status === 'Skipped',
          sec: Number((snap.qTimes || {})[m.id]) || 0,
          exp: m.exp || ''
        }))
      };
      fetch(url, {
        method: 'POST',
        mode: 'no-cors',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify(payload)
      }).then(() => {
        showToast('Auto-log request sent (no-cors: unverified until Sheet refreshes)');
        setTimeout(() => { if (typeof syncFromLiveGoogleSheet === 'function') syncFromLiveGoogleSheet(true); }, 3500);
      }).catch(() => {
        showToast('Auto-log failed — check your Web App URL');
      });
    }
    function getLastResultSession(testId) {
      const cur = cbtStore[testId];
      if (cur && cur.submitted) return cur;
      return cbtHistory[testId] || null;
    }

    var dynamicCbtTests = {};
    let cbtTierMode = localStorage.getItem(CBT_TIER_KEY) === 'T2' ? 'T2' : 'T1';
    let activeCbtId = null;
    let cbtQIdx = 0;
    let cbtTimerHandle = null;
    let cbtPaused = false;
    let cbtRevFilter = 'misses';

    function getCbtTestById(testId) {
      return CBT_TESTS.find(x => x.id === testId) || dynamicCbtTests[testId] || null;
    }

    function getCbtSession(testId) {
      const t = getCbtTestById(testId);
      if (!cbtStore[testId]) {
        cbtStore[testId] = {
          answers: {},
          marked: {},
          qTimes: {},
          remainingSec: (t ? t.durationMin : 20) * 60,
          submitted: false,
          loggedToGate: false,
          completedAt: null
        };
      }
      if (!cbtStore[testId].qTimes) cbtStore[testId].qTimes = {};
      return cbtStore[testId];
    }

    function gradeCbt(test, sess) {
      let right = 0, wrong = 0, skipped = 0, slowCount = 0, timedSum = 0, timedCnt = 0;
      const misses = [];
      const qTimes = sess.qTimes || {};
      test.questions.forEach((q, idx) => {
        const chosen = sess.answers[q.id] || null;
        const sec = qTimes[q.id] || 0;
        if (sec > 0) { timedSum += sec; timedCnt++; }
        if (sec > 45) slowCount++;
        if (!chosen) {
          skipped++;
          misses.push({ idx: idx + 1, id: q.id, status: 'Skipped', chosen: null, correct: q.ans, q: q.q, opts: q.opts, section: q.section, passage: q.passage || null, exp: q.exp || '', sec });
        } else if (chosen === q.ans) {
          right++;
        } else {
          wrong++;
          misses.push({ idx: idx + 1, id: q.id, status: 'Wrong', chosen, correct: q.ans, q: q.q, opts: q.opts, section: q.section, passage: q.passage || null, exp: q.exp || '', sec });
        }
      });
      const total = test.questions.length;
      const pct = total ? Math.round((right / total) * 1000) / 10 : 0;
      const att = right + wrong;
      const attAcc = att ? Math.round((right / att) * 1000) / 10 : 0;
      const t1Score = Math.round((right * 2 - wrong * 0.5) * 10) / 10;
      const t1Max = total * 2;
      const t2Score = Math.round((right * 3 - wrong * 1) * 10) / 10;
      const t2Max = total * 3;
      const totalElapsed = Math.max(0, (test.durationMin * 60) - (sess.remainingSec || 0));
      const avgSecPerQ = timedCnt > 0 ? Math.round(timedSum / timedCnt) : (att > 0 ? Math.round(totalElapsed / att) : 0);
      return { right, wrong, skipped, total, pct, att, attAcc, t1Score, t1Max, t2Score, t2Max, slowCount, avgSecPerQ, passed: pct >= 90, misses };
    }

    function fmtClock(sec) {
      const s = Math.max(0, Math.floor(sec));
      const m = String(Math.floor(s / 60)).padStart(2, '0');
      const r = String(s % 60).padStart(2, '0');
      return `${m}:${r}`;
    }

    function stopCbtTimer() {
      if (cbtTimerHandle) { clearInterval(cbtTimerHandle); cbtTimerHandle = null; }
    }

    function syncTierButtons() {
      document.querySelectorAll('.cbt-tier-btn').forEach(btn => {
        const active = btn.dataset.cbtTier === cbtTierMode;
        btn.className = active
          ? 'cbt-tier-btn px-2.5 py-1.5 rounded-lg bg-indigo-600 text-white shadow-2xs'
          : 'cbt-tier-btn px-2.5 py-1.5 rounded-lg text-slate-600 hover:text-slate-900';
      });
    }

    function updateQTimeChip(sec) {
      const chip = document.getElementById('cbtQTimeChip');
      if (!chip) return;
      const curT = (typeof activeCbtId !== 'undefined' && activeCbtId) ? getCbtTestById(activeCbtId) : null;
      const isReas = curT && /reason/i.test(curT.subject || '');
      const warnAt = isReas ? 45 : 30;
      const slowAt = isReas ? 65 : 45;
      if (sec > slowAt) {
        chip.className = 'px-2.5 py-1 rounded-lg bg-rose-100 text-rose-800 border border-rose-300 font-mono text-xs font-extrabold';
        chip.textContent = `⏱ ${sec}s • Skip?`;
      } else if (sec > warnAt) {
        chip.className = 'px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 border border-amber-300 font-mono text-xs font-extrabold';
        chip.textContent = `⏱ ${sec}s • Pace`;
      } else {
        chip.className = 'px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 border border-slate-200 font-mono text-xs font-extrabold';
        chip.textContent = `⏱ ${sec}s`;
      }
    }

    function getAllSubmittedCbtMisses() {
      const collected = [];
      CBT_TESTS.forEach(t => {
        const sess = getCbtSession(t.id);
        if (!sess.submitted) return;
        const g = gradeCbt(t, sess);
        g.misses.forEach(m => {
          collected.push({
            id: `${t.subject.slice(0, 3).toUpperCase()}-${m.id}`,
            section: `${t.subject} • ${m.section}`,
            q: m.q,
            opts: m.opts,
            ans: m.correct,
            passage: m.passage || null
          });
        });
      });
      return collected;
    }

    function launchRedrillCbt(title, subject, questions) {
      if (!questions || !questions.length) return showToast('No mistakes to re-drill!');
      const rid = 'redrill_active';
      const dur = Math.max(5, Math.ceil(questions.length * 0.75));
      dynamicCbtTests[rid] = {
        id: rid,
        date: new Date().toISOString().slice(0, 10),
        subject: subject || 'Mixed',
        title,
        shortDesc: `${questions.length} wrong & skipped questions re-drill`,
        durationMin: dur,
        isRedrill: true,
        questions
      };
      startCbtTest(rid, true);
    }


    // Missed-Only Quick Retry (avoids re-solving already-correct questions)
    function openCbtMissedOnlyModal(testId) {
      const t = getCbtTestById(testId);
      if (!t) return;
      const sess = getCbtSession(testId);
      const missed = t.questions.filter(q => (sess.answers && sess.answers[q.id]) !== q.ans);
      if (!missed.length) { showToast('Zero misses in this set!'); return; }
      let idx = 0, fixed = 0, answered = false;
      let overlay = document.getElementById('cbtMissedOnlyOverlay');
      if (!overlay) {
        overlay = document.createElement('div');
        overlay.id = 'cbtMissedOnlyOverlay';
        overlay.className = 'fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-xs flex items-center justify-center p-4';
        document.body.appendChild(overlay);
      }
      const render = () => {
        const q = missed[idx];
        if (!q) {
          overlay.innerHTML = `<div class="bg-white rounded-3xl p-6 max-w-md w-full text-center space-y-4 shadow-2xl">
            <div class="text-xl font-extrabold text-emerald-700">⚡ Missed-Only Drill Done: ${fixed} / ${missed.length} Fixed!</div>
            <p class="text-xs text-slate-600">You skipped re-doing ${t.questions.length - missed.length} questions you already knew.</p>
            <button type="button" id="moCloseBtn" class="px-5 py-2.5 rounded-xl bg-slate-900 text-white text-xs font-extrabold">Done</button>
          </div>`;
          document.getElementById('moCloseBtn').addEventListener('click', () => overlay.remove());
          return;
        }
        overlay.innerHTML = `<div class="bg-white rounded-3xl p-5 max-w-xl w-full space-y-4 shadow-2xl max-h-[90vh] overflow-y-auto">
          <div class="flex items-center justify-between text-xs font-extrabold">
            <span class="text-rose-700">⚡ Missed-Only Drill • ${idx + 1} / ${missed.length}</span>
            <span class="text-emerald-700">Fixed: ${fixed}</span>
            <button type="button" id="moCloseBtn" class="text-slate-500 hover:text-rose-600">Close</button>
          </div>
          <div class="text-sm font-bold text-slate-900 leading-relaxed">${esc(q.q || q.question || '')}</div>
          <div class="grid grid-cols-1 gap-2">
            ${(q.options || q.opts || []).map((opt, oi) => `<button type="button" data-mo-opt="${oi}" class="mo-opt-btn p-3 rounded-xl border border-slate-300 text-left text-xs font-semibold hover:border-indigo-500 transition">${esc(opt)}</button>`).join('')}
          </div>
          <div id="moFb" class="hidden p-3 rounded-xl text-xs font-semibold"></div>
          <div class="flex justify-end"><button type="button" id="moNextBtn" class="hidden px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Next →</button></div>
        </div>`;
        document.getElementById('moCloseBtn').addEventListener('click', () => overlay.remove());
        document.getElementById('moNextBtn').addEventListener('click', () => { idx++; answered = false; render(); });
        overlay.querySelectorAll('.mo-opt-btn').forEach(btn => btn.addEventListener('click', () => {
          if (answered) return;
          answered = true;
          const pick = Number(btn.dataset.moOpt);
          const ansIdx = q.ans;
          const ok = pick === ansIdx;
          if (ok) fixed++;
          overlay.querySelectorAll('.mo-opt-btn').forEach((b, bi) => {
            if (bi === ansIdx) b.className = 'mo-opt-btn p-3 rounded-xl border-2 border-emerald-500 bg-emerald-50 text-emerald-900 text-left text-xs font-extrabold';
            else if (bi === pick && !ok) b.className = 'mo-opt-btn p-3 rounded-xl border-2 border-rose-500 bg-rose-50 text-rose-900 text-left text-xs font-bold';
          });
          const fb = document.getElementById('moFb');
          fb.className = `p-3 rounded-xl text-xs font-semibold ${ok ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'}`;
          fb.textContent = (ok ? '✓ Fixed! ' : '✗ Still missed. ') + (q.sol || q.explanation || '');
          document.getElementById('moNextBtn').classList.remove('hidden');
        }));
      };
      render();
    }

    // Auto-push missed Vocab / Idioms / Homonyms / OWS items straight to SRS Flashcards
    function pushVocabMissToSrs(topic, rule, samples) {
      if (typeof state === 'undefined' || !Array.isArray(state.errors)) return;
      const cleanTopic = String(topic || '').trim();
      if (!cleanTopic) return;
      const existing = state.errors.find(e => String(e.topic || '').trim().toLowerCase() === cleanTopic.toLowerCase());
      const today = new Date().toISOString().slice(0, 10);
      if (existing) {
        existing.misses = Number(existing.misses || 1) + 1;
        existing.lastMissed = today;
        existing.status = 'Active';
      } else {
        const maxId = state.errors.reduce((m, e) => Math.max(m, Number(e.id || 0)), 300);
        state.errors.push({
          id: maxId + 1,
          subject: 'English',
          topic: cleanTopic,
          rule: String(rule || ''),
          samples: String(samples || 'CBT Vocab Builder'),
          bucket: 'Vocab Quiz Miss',
          misses: 1,
          lastMissed: today,
          status: 'Active'
        });
      }
      if (typeof saveState === 'function') saveState();
      if (typeof renderErrors === 'function') renderErrors();
    }

    function renderCbtHome() {
      cbtViewingAttempt = null;
      stopCbtTimer();
      syncTierButtons();
      document.getElementById('cbtHomeView').classList.remove('hidden');
      const _subBarH = document.getElementById('cbtSubModeBar'); if (_subBarH) _subBarH.classList.remove('hidden');
      const _vPanH = document.getElementById('cbtVocabPanel'); if (_vPanH) _vPanH.classList.add('hidden');
      document.getElementById('cbtRunnerView').classList.add('hidden');
      document.getElementById('cbtResultView').classList.add('hidden');

      let doneCount = 0;
      let totalMisses = 0;
      const isRemTest = (t) => t.category === 'remediation' || (!t.category && /remediation|\brem\b/i.test(t.title || ''));
      const renderCard = (t) => {
        const sess = getCbtSession(t.id);
        const answeredCount = Object.keys(sess.answers || {}).length;
        const g = sess.submitted ? gradeCbt(t, sess) : null;
        if (sess.submitted) {
          doneCount++;
          totalMisses += g.misses.length;
        }
        const CBT_SUBJ_THEME = {
          'Quant': {
            card: 'border-indigo-200 border-t-4 border-t-indigo-600 bg-gradient-to-br from-white via-white to-indigo-50/70',
            badge: 'bg-indigo-600 text-white',
            btn: 'bg-indigo-600 hover:bg-indigo-700 text-white',
            notes: 'bg-indigo-50/60 border-indigo-200',
            notesSummary: 'text-indigo-800'
          },
          'Reasoning': {
            card: 'border-sky-200 border-t-4 border-t-sky-600 bg-gradient-to-br from-white via-white to-sky-50/70',
            badge: 'bg-sky-600 text-white',
            btn: 'bg-sky-600 hover:bg-sky-700 text-white',
            notes: 'bg-sky-50/60 border-sky-200',
            notesSummary: 'text-sky-800'
          },
          'English': {
            card: 'border-emerald-200 border-t-4 border-t-emerald-600 bg-gradient-to-br from-white via-white to-emerald-50/70',
            badge: 'bg-emerald-600 text-white',
            btn: 'bg-emerald-600 hover:bg-emerald-700 text-white',
            notes: 'bg-emerald-50/60 border-emerald-200',
            notesSummary: 'text-emerald-800'
          },
          'General Awareness': {
            card: 'border-amber-200 border-t-4 border-t-amber-500 bg-gradient-to-br from-white via-white to-amber-50/70',
            badge: 'bg-amber-600 text-white',
            btn: 'bg-amber-600 hover:bg-amber-700 text-white',
            notes: 'bg-amber-50/60 border-amber-200',
            notesSummary: 'text-amber-800'
          },
          'Computer & DEST': {
            card: 'border-violet-200 border-t-4 border-t-violet-600 bg-gradient-to-br from-white via-white to-violet-50/70',
            badge: 'bg-violet-600 text-white',
            btn: 'bg-violet-600 hover:bg-violet-700 text-white',
            notes: 'bg-violet-50/60 border-violet-200',
            notesSummary: 'text-violet-800'
          }
        };
        const st = CBT_SUBJ_THEME[t.subject] || {
          card: 'border-slate-200 border-t-4 border-t-slate-600 bg-white',
          badge: SUBJECT_BADGE[t.subject] || 'bg-slate-900 text-white',
          btn: 'bg-slate-800 hover:bg-slate-900 text-white',
          notes: 'bg-slate-50 border-slate-200',
          notesSummary: 'text-slate-800'
        };
        const tierTxt = g
          ? (cbtTierMode === 'T2' ? `T2: ${g.t2Score}/${g.t2Max}` : `T1: ${g.t1Score}/${g.t1Max}`)
          : '';
        const statusHtml = sess.submitted
          ? `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold ${g.passed ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">${g.right}/${g.total} (${g.pct}%) • ${tierTxt}</span>`
          : answeredCount > 0
            ? `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800">In Progress (${answeredCount}/${t.questions.length})</span>`
            : `<span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-white/90 border border-slate-200 text-slate-600">Not Started</span>`;
        const notesHtml = (t.notes && t.notes.length)
          ? `<details class="rounded-xl ${st.notes} border p-3 text-xs text-slate-700">
               <summary class="font-extrabold ${st.notesSummary} cursor-pointer select-none">Quick Study Notes: ${esc(t.notesTitle || 'Rules')}</summary>
               <ul class="list-disc pl-4 mt-2 space-y-1">${t.notes.map(n => `<li>${esc(n)}</li>`).join('')}</ul>
             </details>`
          : '';
        return `
          <div class="rounded-2xl border ${st.card} p-4 sm:p-5 shadow-xs flex flex-col justify-between gap-3">
            <div class="space-y-2.5">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <span class="px-2.5 py-0.5 rounded-lg text-[11px] font-extrabold ${st.badge}">${esc(t.subject)}</span>
                ${statusHtml}
              </div>
              <div>
                <h3 class="text-sm sm:text-base font-extrabold text-slate-900">${esc(t.title)}</h3>
                <p class="text-xs text-slate-600 mt-0.5">${esc(t.shortDesc)} • <strong>${t.questions.length} Qs</strong> • <strong>${t.durationMin} min</strong></p>
              </div>
              ${notesHtml}
            </div>
            <div class="flex items-center gap-2 pt-1">
              ${sess.submitted
                ? (() => {
                    const missedN = t.questions.filter(q => (sess.answers && sess.answers[q.id]) !== q.ans).length;
                    return `<button type="button" data-cbt-review="${t.id}" class="flex-1 py-2.5 px-3 rounded-xl ${st.btn} text-xs font-extrabold">View Scorecard</button>` +
                      (missedN > 0 ? `<button type="button" data-cbt-missed-only="${t.id}" class="py-2.5 px-3 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-extrabold">⚡ Missed (${missedN})</button>` : '') +
                      `<button type="button" data-cbt-retake="${t.id}" class="py-2.5 px-3 rounded-xl bg-white/90 border border-slate-200 hover:bg-slate-100 text-slate-800 text-xs font-bold">Retake</button>`;
                  })()
                : `<button type="button" data-cbt-start="${t.id}" class="flex-1 py-2.5 px-3 rounded-xl ${st.btn} text-xs font-extrabold">${answeredCount > 0 ? 'Resume CBT Test' : 'Start Blind CBT'}</button>${cbtHistory[t.id] ? `<button type="button" data-cbt-review="${t.id}" class="py-2.5 px-3 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-extrabold">Last Result</button>` : ''}`
              }
            </div>
          </div>
        `;
      };

      const remTests = CBT_TESTS.filter(isRemTest);
      const dayTests = CBT_TESTS.filter(t => !isRemTest(t));
      const remDone = remTests.filter(t => getCbtSession(t.id).submitted).length;
      const dayDone = dayTests.filter(t => getCbtSession(t.id).submitted).length;

      const remBtn = document.getElementById('cbtTabRemBtn');
      const dayBtn = document.getElementById('cbtTabDayBtn');
      const histBtn = document.getElementById('cbtTabHistBtn');
      const remCnt = document.getElementById('cbtTabRemCount');
      const dayCnt = document.getElementById('cbtTabDayCount');
      const histCnt = document.getElementById('cbtTabHistCount');
      if (remCnt) remCnt.textContent = `${remDone} / ${remTests.length}`;
      if (dayCnt) dayCnt.textContent = `${dayDone} / ${dayTests.length}`;
      if (histCnt) histCnt.textContent = `${cbtAttempts.length}`;
      const actCat = (typeof cbtActiveCat === 'undefined' ? 'remediation' : cbtActiveCat);
      const isRemActive = actCat === 'remediation';
      const isDayActive = actCat === 'day_practice';
      const isHistActive = actCat === 'history';
      if (remBtn && dayBtn && histBtn) {
        remBtn.className = isRemActive
          ? 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-rose-500 bg-rose-600 text-white font-extrabold text-[11px] sm:text-sm shadow-xs transition'
          : 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 hover:border-rose-300 font-extrabold text-[11px] sm:text-sm shadow-xs transition';
        if (remCnt) remCnt.className = isRemActive ? 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-white/20 text-white shrink-0' : 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-rose-50 text-rose-700 shrink-0';
        dayBtn.className = isDayActive
          ? 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-indigo-500 bg-indigo-600 text-white font-extrabold text-[11px] sm:text-sm shadow-xs transition'
          : 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 hover:border-indigo-300 font-extrabold text-[11px] sm:text-sm shadow-xs transition';
        if (dayCnt) dayCnt.className = isDayActive ? 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-white/20 text-white shrink-0' : 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-indigo-50 text-indigo-700 shrink-0';
        histBtn.className = isHistActive
          ? 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-800 bg-slate-900 text-white font-extrabold text-[11px] sm:text-sm shadow-xs transition'
          : 'flex items-center justify-between gap-1.5 px-3 sm:px-4 py-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 hover:border-slate-400 font-extrabold text-[11px] sm:text-sm shadow-xs transition';
        if (histCnt) histCnt.className = isHistActive ? 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-white/20 text-white shrink-0' : 'px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] bg-slate-100 text-slate-700 shrink-0';
      }
      if (isHistActive) {
        if (!cbtAttempts.length) {
          document.getElementById('cbtTestsGrid').innerHTML = '<div class="col-span-full bg-white rounded-2xl border border-slate-200 p-8 text-center text-xs font-semibold text-slate-500">No archived attempts yet. Every CBT test you submit will be saved here (Attempt 1, Attempt 2, Attempt 3…) with full scorecard &amp; solutions.</div>';
        } else {
          document.getElementById('cbtTestsGrid').innerHTML = cbtAttempts.map(a => {
            const subjBadge = SUBJECT_BADGE[a.subject] || 'bg-slate-800 text-white';
            const tierTxt = cbtTierMode === 'T2' ? `T2: ${a.t2Score}/${a.t2Max}` : `T1: ${a.t1Score}/${a.t1Max}`;
            return `
              <div class="col-span-full bg-white rounded-2xl border border-slate-200 p-4 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="space-y-1 min-w-0">
                  <div class="flex items-center gap-2 flex-wrap">
                    <span class="px-2 py-0.5 rounded-lg text-[10px] font-extrabold ${subjBadge}">${esc(a.subject)}</span>
                    ${a.source === 'sheet'
                      ? '<span class="px-2 py-0.5 rounded-lg text-[10px] font-extrabold bg-sky-100 text-sky-800">Cloud Synced</span>'
                      : `<span class="px-2 py-0.5 rounded-lg text-[10px] font-extrabold bg-slate-100 text-slate-700">Attempt #${a.attemptNum}</span>`}
                    <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold ${a.passed ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">${a.right}/${a.total} (${a.pct}%) • ${tierTxt}</span>
                    <span class="text-[11px] font-semibold text-slate-400">${esc(a.date)} • ${esc(a.time)} • ${esc(a.usedMin)}m</span>
                  </div>
                  <div class="text-sm font-extrabold text-slate-900 truncate">${esc(a.title)}</div>
                  <div class="text-xs text-slate-500 font-semibold">${a.source === 'sheet' && a.takeaway ? esc(a.takeaway) : `${a.right} Right • ${a.wrong} Wrong • ${a.skipped} Skipped`}</div>
                </div>
                ${a.source === 'sheet'
                  ? `<button type="button" data-cbt-open-attempt="${esc(a.attemptId)}" class="shrink-0 py-2 px-3.5 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-extrabold">Sheet Summary</button>`
                  : `<button type="button" data-cbt-open-attempt="${esc(a.attemptId)}" class="shrink-0 py-2 px-3.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold">View Scorecard &amp; Solutions</button>`}
              </div>
            `;
          }).join('');
        }
      } else {
        const visibleTests = isRemActive ? remTests : dayTests;
        const gatePct = isRemActive ? 90 : 85;
        const isMasteredSet = (t) => {
          const s = getCbtSession(t.id);
          if (!s.submitted) return false;
          let r = 0;
          t.questions.forEach(q => { if (s.answers && s.answers[q.id] === q.ans) r++; });
          return t.questions.length > 0 && ((r / t.questions.length) * 100) >= gatePct;
        };
        const activeSets = visibleTests.filter(t => !isMasteredSet(t));
        const masteredSets = visibleTests.filter(isMasteredSet);
        const gridEl = document.getElementById('cbtTestsGrid');
        if (!visibleTests.length) {
          gridEl.innerHTML = '<div class="col-span-full bg-white rounded-2xl border border-dashed border-slate-300 p-8 text-center space-y-1.5"><div class="text-sm font-extrabold text-slate-800">No CBT sets added yet</div><div class="text-xs text-slate-500">Click <span class="font-bold text-emerald-700">+ Add Topic CBT</span> above to generate a custom SSC CGL test with Gemini and paste the JSON here.</div></div>';
        } else {
          const activeHtml = activeSets.length
            ? activeSets.map(renderCard).join('')
            : `<div class="col-span-full bg-emerald-50 border border-emerald-200 rounded-2xl p-4 text-center text-xs font-extrabold text-emerald-800">🎉 All ${isRemActive ? 'remediation' : 'practice'} sets cleared ≥${gatePct}%! Focus on Revision, SRS Flashcards, or Typing today.</div>`;
          const masteredHtml = masteredSets.length
            ? `<details class="col-span-full rounded-2xl border border-emerald-200 bg-emerald-50/40 p-3">
                 <summary class="cursor-pointer select-none text-xs font-extrabold text-emerald-800 flex items-center justify-between">
                   <span>✅ Mastered Shelf (${masteredSets.length} set${masteredSets.length > 1 ? 's' : ''} ≥${gatePct}%) — Collapsed to prevent unnecessary repeats</span>
                   <span class="text-[10px] text-emerald-600">Tap to expand ▼</span>
                 </summary>
                 <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5 mt-3">${masteredSets.map(renderCard).join('')}</div>
               </details>`
            : '';
          gridEl.innerHTML = activeHtml + masteredHtml;
        }
      }

      document.getElementById('cbtOverallBadge').textContent = `${doneCount} / ${CBT_TESTS.length} Completed`;
      const globalBtn = document.getElementById('cbtGlobalRedrillBtn');
      if (globalBtn) {
        if (totalMisses > 0) {
          globalBtn.classList.remove('hidden');
          globalBtn.textContent = `Re-Drill All Mistakes (${totalMisses})`;
        } else {
          globalBtn.classList.add('hidden');
        }
      }
    }

    function startCbtTest(testId, reset = false) {
      const t = getCbtTestById(testId);
      if (!t) return;
      if (reset) {
        if (cbtStore[testId] && cbtStore[testId].submitted) {
          archiveCbtSession(testId, cbtStore[testId]);
        }
        delete cbtStore[testId];
        saveCbtStore();
      }
      activeCbtId = testId;
      cbtQIdx = 0;
      cbtPaused = false;
      const sessObj = getCbtSession(testId);
      if (isRemediationTestObj(t)) {
        if (!Array.isArray(sessObj.qOrder) || sessObj.qOrder.length !== t.questions.length) {
          const ids = t.questions.map(q => q.id);
          for (let i = ids.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [ids[i], ids[j]] = [ids[j], ids[i]];
          }
          sessObj.qOrder = ids;
          saveCbtStore();
        }
        const byQid = new Map(t.questions.map(q => [q.id, q]));
        const ordered = sessObj.qOrder.map(id => byQid.get(id)).filter(Boolean);
        if (ordered.length === t.questions.length) t.questions = ordered;
      }
      document.getElementById('cbtHomeView').classList.add('hidden');
      const _subBarR = document.getElementById('cbtSubModeBar'); if (_subBarR) _subBarR.classList.add('hidden');
      const _vPanR = document.getElementById('cbtVocabPanel'); if (_vPanR) _vPanR.classList.add('hidden');
      document.getElementById('cbtResultView').classList.add('hidden');
      document.getElementById('cbtRunnerView').classList.remove('hidden');
      document.getElementById('cbtRunTitle').textContent = t.title;
      const lastResBtn = document.getElementById('cbtRunLastResBtn');
      if (lastResBtn) lastResBtn.classList.toggle('hidden', !cbtHistory[testId]);
      document.getElementById('cbtPauseBtn').textContent = 'Pause';
      const panel = document.getElementById('cbtPalettePanel');
      if (panel) panel.classList.add('hidden');
      renderCbtQuestion();
      stopCbtTimer();
      cbtTimerHandle = setInterval(() => {
        if (cbtPaused) return;
        const testObj = getCbtTestById(activeCbtId);
        if (!testObj) return;
        const s = getCbtSession(activeCbtId);
        if (s.remainingSec > 0) {
          s.remainingSec--;
          const curQ = testObj.questions[cbtQIdx];
          if (curQ) {
            s.qTimes[curQ.id] = (s.qTimes[curQ.id] || 0) + 1;
            updateQTimeChip(s.qTimes[curQ.id]);
          }
          document.getElementById('cbtTimerDisplay').textContent = fmtClock(s.remainingSec);
          if (s.remainingSec % 5 === 0) saveCbtStore();
        } else {
          submitActiveCbt(true);
        }
      }, 1000);
    }

    let cbtFontScale = 0; // -1, 0, +1, +2
    function applyCbtFontScale() {
      const qEl = document.getElementById('cbtQText');
      if (!qEl) return;
      const classes = ['text-sm', 'text-[15px] sm:text-base', 'text-base sm:text-lg', 'text-lg sm:text-xl'];
      qEl.className = classes[Math.max(0, Math.min(classes.length - 1, cbtFontScale + 1))] + ' font-extrabold text-slate-900 leading-relaxed whitespace-pre-line';
    }

    function renderCbtQuestion() {
      const t = getCbtTestById(activeCbtId);
      if (!t) return;
      const sess = getCbtSession(activeCbtId);
      if (!sess.visited || typeof sess.visited !== 'object') sess.visited = {};
      const q = t.questions[cbtQIdx];
      sess.visited[q.id] = true;

      document.getElementById('cbtRunSection').textContent = q.section;
      document.getElementById('cbtTimerDisplay').textContent = fmtClock(sess.remainingSec);
      const markPill = document.getElementById('cbtRunMarkPill');
      if (markPill) {
        markPill.textContent = cbtTierMode === 'T2' ? '+3.0 / -1.0' : '+2.0 / -0.5';
      }
      document.getElementById('cbtQCounter').textContent = `Question No. ${cbtQIdx + 1} / ${t.questions.length} (${q.id})`;
      updateQTimeChip(sess.qTimes[q.id] || 0);
      applyCbtFontScale();

      const chosen = sess.answers[q.id] || null;
      const isMarked = !!sess.marked[q.id];
      const pillEl = document.getElementById('cbtQStatusPill');
      if (pillEl) {
        if (isMarked && chosen) {
          pillEl.textContent = `Answered & Marked (${chosen})`;
          pillEl.className = 'px-2.5 py-0.5 rounded-full bg-purple-100 text-purple-800 text-[11px] font-extrabold';
        } else if (isMarked) {
          pillEl.textContent = 'Marked for Review';
          pillEl.className = 'px-2.5 py-0.5 rounded-full bg-purple-100 text-purple-800 text-[11px] font-extrabold';
        } else if (chosen) {
          pillEl.textContent = `Answered (${chosen})`;
          pillEl.className = 'px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 text-[11px] font-extrabold';
        } else {
          pillEl.textContent = 'Not Answered';
          pillEl.className = 'px-2.5 py-0.5 rounded-full bg-rose-100 text-rose-800 text-[11px] font-extrabold';
        }
      }
      document.getElementById('cbtMarkBtn').textContent = isMarked ? 'Unmark Review' : 'Mark for Review';

      // Render clickable Testbook Section Tabs
      const secTabsEl = document.getElementById('cbtSectionTabs');
      if (secTabsEl) {
        const secOrder = [];
        const secMap = {};
        t.questions.forEach((item, idx) => {
          const sName = item.section || 'General';
          if (!secMap[sName]) {
            secMap[sName] = { name: sName, firstIdx: idx, total: 0, ans: 0 };
            secOrder.push(sName);
          }
          secMap[sName].total++;
          if (sess.answers[item.id]) secMap[sName].ans++;
        });
        secTabsEl.innerHTML = secOrder.map(name => {
          const info = secMap[name];
          const isCurSec = (q.section || 'General') === name;
          const shortName = name.split(':')[0].trim().slice(0, 22);
          return `<button type="button" data-cbt-sec-jump="${info.firstIdx}" class="shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-extrabold transition ${isCurSec ? 'bg-sky-600 text-white shadow-2xs' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">
            <span>${esc(shortName)}</span>
            <span class="px-1.5 py-0.2 rounded text-[10px] ${isCurSec ? 'bg-white/25 text-white' : 'bg-white text-slate-600'}">${info.ans}/${info.total}</span>
          </button>`;
        }).join('');
      }

      const pBox = document.getElementById('cbtPassageBox');
      if (q.passage) {
        pBox.classList.remove('hidden');
        pBox.textContent = q.passage;
      } else {
        pBox.classList.add('hidden');
      }

      document.getElementById('cbtQText').textContent = q.q;
      document.getElementById('cbtOptionsBox').innerHTML = q.opts.map((optText, i) => {
        const lbl = 'ABCD'[i];
        const selected = chosen === lbl;
        return `
          <button type="button" data-cbt-opt="${lbl}" class="w-full text-left px-4 py-3 rounded-xl border-2 transition flex items-center gap-3 ${selected ? 'border-sky-600 bg-sky-50 text-sky-950 font-bold shadow-2xs' : 'border-slate-200 hover:border-sky-300 hover:bg-slate-50/70 bg-white text-slate-800 font-semibold'}">
            <span class="w-5 h-5 rounded-full border-2 flex items-center justify-center shrink-0 ${selected ? 'border-sky-600 bg-sky-600' : 'border-slate-300 bg-white'}">
              ${selected ? '<span class="w-2 h-2 rounded-full bg-white"></span>' : ''}
            </span>
            <span class="text-xs font-extrabold text-slate-500 w-4 shrink-0">${lbl}.</span>
            <span class="text-sm leading-snug">${esc(optText)}</span>
          </button>
        `;
      }).join('');

      document.getElementById('cbtPrevBtn').disabled = cbtQIdx === 0;
      document.getElementById('cbtNextBtn').textContent = cbtQIdx === t.questions.length - 1 ? 'Save & Review' : 'Save & Next →';

      // Compute exact Testbook 5-state counts
      let nAns = 0, nNotAns = 0, nNotVis = 0, nMark = 0, nAnsMark = 0;
      t.questions.forEach(item => {
        const hasAns = !!sess.answers[item.id];
        const mk = !!sess.marked[item.id];
        const vis = !!sess.visited[item.id];
        if (mk && hasAns) nAnsMark++;
        else if (mk) nMark++;
        else if (hasAns) nAns++;
        else if (vis) nNotAns++;
        else nNotVis++;
      });

      const totalAnswered = nAns + nAnsMark;
      document.getElementById('cbtPaletteStats').textContent = `${totalAnswered} / ${t.questions.length} answered`;
      const mobBtn = document.getElementById('cbtMobilePaletteBtn');
      if (mobBtn) mobBtn.textContent = `Palette (${totalAnswered}/${t.questions.length})`;

      const legendEl = document.getElementById('cbtPaletteLegend');
      if (legendEl) {
        legendEl.innerHTML = `
          <div class="flex items-center gap-1.5"><span class="w-5 h-5 rounded-md bg-emerald-600 text-white text-[10px] font-extrabold inline-flex items-center justify-center">${nAns}</span><span>Answered</span></div>
          <div class="flex items-center gap-1.5"><span class="w-5 h-5 rounded-md bg-rose-500 text-white text-[10px] font-extrabold inline-flex items-center justify-center">${nNotAns}</span><span>Not Answered</span></div>
          <div class="flex items-center gap-1.5"><span class="w-5 h-5 rounded-md bg-purple-600 text-white text-[10px] font-extrabold inline-flex items-center justify-center">${nMark}</span><span>Marked</span></div>
          <div class="flex items-center gap-1.5"><span class="w-5 h-5 rounded-md bg-slate-200 text-slate-700 text-[10px] font-extrabold inline-flex items-center justify-center">${nNotVis}</span><span>Not Visited</span></div>
          <div class="col-span-2 flex items-center gap-1.5"><span class="relative w-5 h-5 rounded-md bg-purple-600 text-white text-[10px] font-extrabold inline-flex items-center justify-center">${nAnsMark}<span class="absolute -bottom-0.5 -right-0.5 w-2 h-2 rounded-full bg-emerald-400 border border-white"></span></span><span>Answered &amp; Marked for Review</span></div>
        `;
      }

      document.getElementById('cbtPaletteGrid').innerHTML = t.questions.map((item, idx) => {
        const hasAns = !!sess.answers[item.id];
        const mk = !!sess.marked[item.id];
        const vis = !!sess.visited[item.id];
        const cur = idx === cbtQIdx;
        let cls = 'bg-slate-100 text-slate-700 border border-slate-300/80 hover:bg-slate-200';
        let dot = '';
        if (mk && hasAns) {
          cls = 'relative bg-purple-600 text-white';
          dot = '<span class="absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 rounded-full bg-emerald-400 border border-white"></span>';
        } else if (mk) {
          cls = 'bg-purple-600 text-white';
        } else if (hasAns) {
          cls = 'bg-emerald-600 text-white';
        } else if (vis) {
          cls = 'bg-rose-500 text-white';
        }
        return `<button type="button" data-cbt-jump="${idx}" class="h-8 rounded-lg text-xs font-extrabold ${cls} ${cur ? 'ring-2 ring-offset-1 ring-sky-600' : ''}">${idx + 1}${dot}</button>`;
      }).join('');
    }

    function submitActiveCbt(auto = false) {
      const t = getCbtTestById(activeCbtId);
      if (!t) return;
      const sess = getCbtSession(activeCbtId);
      if (!auto) {
        const unans = t.questions.length - Object.keys(sess.answers).length;
        const subBtn = document.getElementById('cbtSubmitBtn');
        if (unans > 0 && subBtn && subBtn.dataset.armed !== '1') {
          subBtn.dataset.armed = '1';
          showToast(`${unans} unanswered Q(s) — click Submit again to confirm`);
          setTimeout(() => { if (subBtn) subBtn.dataset.armed = ''; }, 5000);
          return;
        }
        if (subBtn) subBtn.dataset.armed = '';
      }
      stopCbtTimer();
      sess.submitted = true;
      sess.completedAt = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      saveCbtStore();
      archiveCbtSession(activeCbtId, sess);
      const autoFixed = autoFixErrorsFromRemediation(t, sess);
      if (autoFixed > 0) {
        showToast(`Remediation cleared: ${autoFixed} error card(s) marked Fixed & removed from Flashcards!`);
      }
      renderDashboard();
      renderCbtResult(activeCbtId);
    }

    function renderCbtResult(testId, forcedSess = null) {
      stopCbtTimer();
      syncTierButtons();
      activeCbtId = testId;
      if (forcedSess) cbtViewingAttempt = forcedSess;
      else cbtViewingAttempt = null;
      const t = getCbtTestById(testId);
      if (!t) return renderCbtHome();
      const sess = cbtViewingAttempt || getLastResultSession(testId) || getCbtSession(testId);
      const g = gradeCbt(t, sess);

      document.getElementById('cbtHomeView').classList.add('hidden');
      document.getElementById('cbtRunnerView').classList.add('hidden');
      document.getElementById('cbtResultView').classList.remove('hidden');

      const badge = document.getElementById('cbtResGateBadge');
      badge.textContent = g.passed ? '90% MASTERY GATE PASSED 🎉' : 'LOCKED IN RE-DRILL (TARGET 90%+)';
      badge.className = g.passed
        ? 'inline-block px-3 py-1 rounded-full text-xs font-extrabold mb-1.5 bg-emerald-100 text-emerald-800'
        : 'inline-block px-3 py-1 rounded-full text-xs font-extrabold mb-1.5 bg-rose-100 text-rose-800';

      document.getElementById('cbtResTitle').textContent = t.title;
      const usedMin = Math.max(1, Math.round(((t.durationMin * 60) - sess.remainingSec) / 60));
      document.getElementById('cbtResMeta').textContent = `Time used: ~${usedMin} min of ${t.durationMin} min • Attempted: ${g.att}/${g.total} • Avg ${g.avgSecPerQ}s/Q`;

      const isT2 = cbtTierMode === 'T2';
      const tierLabel = isT2 ? 'SSC T2 (+3/-1)' : 'SSC T1 (+2/-0.5)';
      const tierVal = isT2 ? `${g.t2Score} / ${g.t2Max}` : `${g.t1Score} / ${g.t1Max}`;

      document.getElementById('cbtResKpis').innerHTML = `
        <div class="rounded-xl bg-slate-50 border border-slate-200 p-3"><div class="text-[11px] font-bold text-slate-500">Raw Score</div><div class="text-xl font-extrabold text-slate-900">${g.right} / ${g.total}</div></div>
        <div class="rounded-xl bg-indigo-50 border border-indigo-200 p-3"><div class="text-[11px] font-bold text-indigo-700">Raw Accuracy</div><div class="text-xl font-extrabold text-indigo-900">${g.pct}%</div></div>
        <div class="rounded-xl bg-emerald-50 border border-emerald-200 p-3"><div class="text-[11px] font-bold text-emerald-700">Attempted Acc.</div><div class="text-xl font-extrabold text-emerald-900">${g.attAcc}%</div></div>
        <div class="rounded-xl bg-amber-50 border border-amber-200 p-3"><div class="text-[11px] font-bold text-amber-700">${tierLabel}</div><div class="text-xl font-extrabold text-amber-900">${tierVal}</div></div>
        <div class="rounded-xl bg-rose-50 border border-rose-200 p-3"><div class="text-[11px] font-bold text-rose-700">Wrong / Skipped</div><div class="text-xl font-extrabold text-rose-900">${g.wrong}W / ${g.skipped}S</div></div>
        <div class="rounded-xl bg-violet-50 border border-violet-200 p-3"><div class="text-[11px] font-bold text-violet-700">Speed / Slow (&gt;45s)</div><div class="text-xl font-extrabold text-violet-900">${g.avgSecPerQ}s <span class="text-xs font-bold text-rose-600">(${g.slowCount} slow)</span></div></div>
      `;

      const redrillBtn = document.getElementById('cbtRedrillBtn');
      if (redrillBtn) {
        if (g.misses.length > 0) {
          redrillBtn.classList.remove('hidden');
          redrillBtn.textContent = `Re-Drill ${g.misses.length} Mistake${g.misses.length > 1 ? 's' : ''}`;
        } else {
          redrillBtn.classList.add('hidden');
        }
      }

      const logBtn = document.getElementById('cbtLogGateBtn');
      logBtn.textContent = sess.loggedToGate ? 'Logged to Gate & Errors ✓' : 'Log to Gate + Errors';

      renderCbtReviewList(t, sess);
    }

    function renderCbtReviewList(t, sess) {
      document.querySelectorAll('.cbt-rev-filter').forEach(b => {
        const active = b.dataset.revFilter === cbtRevFilter;
        b.className = active
          ? 'cbt-rev-filter px-3 py-1.5 rounded-lg bg-indigo-600 text-white font-bold'
          : 'cbt-rev-filter px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700 font-bold';
      });

      const qTimes = sess.qTimes || {};
      const rows = t.questions.map((q, idx) => {
        const chosen = sess.answers[q.id] || null;
        const isCorrect = chosen === q.ans;
        const status = !chosen ? 'skipped' : isCorrect ? 'correct' : 'wrong';
        const sec = qTimes[q.id] || 0;
        return { q, idx: idx + 1, chosen, status, sec };
      }).filter(r => {
        if (cbtRevFilter === 'wrong') return r.status === 'wrong';
        if (cbtRevFilter === 'misses') return r.status !== 'correct';
        if (cbtRevFilter === 'slow') return r.sec > 45;
        return true;
      });

      document.getElementById('cbtReviewList').innerHTML = rows.map(r => {
        const corrText = r.q.opts['ABCD'.indexOf(r.q.ans)];
        const chText = r.chosen ? r.q.opts['ABCD'.indexOf(r.chosen)] : 'Skipped';
        const pill = r.status === 'correct'
          ? '<span class="px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800 text-[11px] font-extrabold">Right</span>'
          : r.status === 'wrong'
            ? '<span class="px-2 py-0.5 rounded-md bg-rose-100 text-rose-800 text-[11px] font-extrabold">Wrong</span>'
            : '<span class="px-2 py-0.5 rounded-md bg-amber-100 text-amber-800 text-[11px] font-extrabold">Skipped</span>';
        const timePill = `<span class="px-2 py-0.5 rounded-md font-mono text-[11px] font-bold ${r.sec > 45 ? 'bg-rose-100 text-rose-800' : 'bg-slate-100 text-slate-600'}">⏱ ${r.sec}s${r.sec > 45 ? ' Slow' : ''}</span>`;
        return `
          <div class="rounded-xl border border-slate-200 p-3.5 space-y-1.5">
            <div class="flex items-center justify-between gap-2 flex-wrap">
              <span class="text-xs font-extrabold text-slate-700">${esc(r.q.id)} • ${esc(r.q.section)}</span>
              <div class="flex items-center gap-1.5">${timePill}${pill}</div>
            </div>
            <div class="text-xs sm:text-sm font-bold text-slate-900 whitespace-pre-line">${esc(r.q.q)}</div>
            <div class="text-xs flex flex-wrap gap-3 pt-1">
              <span class="${r.status === 'correct' ? 'text-emerald-700 font-bold' : 'text-rose-700 font-bold'}">Your Ans: ${r.chosen ? `(${r.chosen}) ${esc(chText)}` : 'Skipped'}</span>
              <span class="text-emerald-800 font-extrabold">Correct: (${r.q.ans}) ${esc(corrText)}</span>
            </div>
            ${r.q.exp ? `<div class="mt-1.5 rounded-lg bg-indigo-50/75 border border-indigo-200/80 px-3 py-2 text-xs text-slate-800 leading-relaxed"><span class="font-extrabold text-indigo-800">Solution:</span> ${esc(r.q.exp)}</div>` : ''}
          </div>
        `;
      }).join('') || '<div class="text-center py-6 text-xs font-bold text-emerald-700">Zero questions in this filter! 🎉</div>';
    }

    let cbtActiveCat = 'remediation';
    const cbtCatSwitchEl = document.getElementById('cbtCategorySwitch');
    if (cbtCatSwitchEl) {
      cbtCatSwitchEl.addEventListener('click', (ev) => {
        const btn = ev.target.closest('[data-cbt-cat]');
        if (!btn) return;
        cbtActiveCat = btn.getAttribute('data-cbt-cat');
        renderCbtHome();
      });
    }
    document.getElementById('cbtTestsGrid').addEventListener('click', (ev) => {
      const aBtn = ev.target.closest('[data-cbt-open-attempt]');
      if (aBtn) {
        const att = cbtAttempts.find(x => x.attemptId === aBtn.dataset.cbtOpenAttempt);
        if (att && att.sess) return renderCbtResult(att.testId, att.sess);
        if (att && att.source === 'sheet') {
          showToast(`${att.title}: ${att.right}/${att.total} (${att.pct}%) • ${att.takeaway || 'Synced from Google Sheet'}`);
          if (typeof switchTab === 'function') switchTab('practice');
          return;
        }
      }
      const sBtn = ev.target.closest('[data-cbt-start]');
      if (sBtn) return startCbtTest(sBtn.dataset.cbtStart, false);
      const rBtn = ev.target.closest('[data-cbt-review]');
      if (rBtn) return renderCbtResult(rBtn.dataset.cbtReview);
      const missedOnlyBtn = ev.target.closest('[data-cbt-missed-only]');
      if (missedOnlyBtn) {
        openCbtMissedOnlyModal(missedOnlyBtn.dataset.cbtMissedOnly);
        return;
      }
      const tBtn = ev.target.closest('[data-cbt-retake]');
      if (tBtn) {
        if (tBtn.dataset.armed !== '1') {
          tBtn.dataset.armed = '1';
          const orig = tBtn.textContent;
          tBtn.textContent = 'Confirm?';
          showToast('Tap Confirm? within 5s to retake (last result stays saved)');
          setTimeout(() => { if (tBtn) { tBtn.dataset.armed = ''; tBtn.textContent = orig; } }, 5000);
          return;
        }
        tBtn.dataset.armed = '';
        return startCbtTest(tBtn.dataset.cbtRetake, true);
      }
    });

    document.getElementById('view-cbt').addEventListener('click', (ev) => {
      const tierBtn = ev.target.closest('.cbt-tier-btn');
      if (!tierBtn) return;
      cbtTierMode = tierBtn.dataset.cbtTier;
      try { localStorage.setItem(CBT_TIER_KEY, cbtTierMode); } catch (e) {}
      syncTierButtons();
      if (!document.getElementById('cbtResultView').classList.contains('hidden') && activeCbtId) {
        renderCbtResult(activeCbtId);
      } else if (!document.getElementById('cbtHomeView').classList.contains('hidden')) {
        renderCbtHome();
      }
    });

    refreshAutoLogBtn();
    const autoLogBtnEl = document.getElementById('cbtAutoLogBtn');
    if (autoLogBtnEl) {
      autoLogBtnEl.addEventListener('click', () => {
        const cur = getAutoLogUrl();
        const entered = prompt(
          'Paste your Google Apps Script Web App URL (ends in /exec) once to auto-log every CBT submission to Google Sheets.\nLeave blank to turn OFF:',
          cur
        );
        if (entered === null) return;
        const clean = entered.trim();
        try {
          if (clean) localStorage.setItem(CBT_AUTOLOG_KEY, clean);
          else localStorage.setItem(CBT_AUTOLOG_KEY, 'OFF');
        } catch (e) {}
        refreshAutoLogBtn();
        showToast(clean ? 'Auto-Log ON! Every future CBT submit writes straight to Google Sheets.' : 'Auto-Log turned OFF.');
      });
    }

    document.getElementById('cbtGlobalRedrillBtn').addEventListener('click', () => {
      const allMisses = getAllSubmittedCbtMisses();
      launchRedrillCbt(`Global Mistake Re-Drill (${allMisses.length} Qs)`, 'Mixed', allMisses);
    });

    document.getElementById('cbtRedrillBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      if (!t) return;
      const sess = getCbtSession(activeCbtId);
      const g = gradeCbt(t, sess);
      const qs = g.misses.map(m => ({
        id: m.id,
        section: m.section,
        q: m.q,
        opts: m.opts,
        ans: m.correct,
        passage: m.passage || null
      }));
      launchRedrillCbt(`Re-Drill: ${t.title}`, t.subject, qs);
    });

    document.getElementById('cbtMobilePaletteBtn').addEventListener('click', () => {
      document.getElementById('cbtPalettePanel').classList.toggle('hidden');
    });
    document.getElementById('cbtClosePaletteBtn').addEventListener('click', () => {
      document.getElementById('cbtPalettePanel').classList.add('hidden');
    });

    document.getElementById('cbtOptionsBox').addEventListener('click', (ev) => {
      const btn = ev.target.closest('[data-cbt-opt]');
      if (!btn || !activeCbtId) return;
      const t = getCbtTestById(activeCbtId);
      const q = t.questions[cbtQIdx];
      const sess = getCbtSession(activeCbtId);
      sess.answers[q.id] = btn.dataset.cbtOpt;
      saveCbtStore();
      renderCbtQuestion();
    });

    const secTabsWire = document.getElementById('cbtSectionTabs');
    if (secTabsWire) {
      secTabsWire.addEventListener('click', (ev) => {
        const btn = ev.target.closest('[data-cbt-sec-jump]');
        if (!btn || !activeCbtId) return;
        cbtQIdx = Number(btn.dataset.cbtSecJump);
        renderCbtQuestion();
      });
    }

    const fmBtn = document.getElementById('cbtFontMinusBtn');
    const fpBtn = document.getElementById('cbtFontPlusBtn');
    if (fmBtn) fmBtn.addEventListener('click', () => { cbtFontScale = Math.max(-1, cbtFontScale - 1); applyCbtFontScale(); });
    if (fpBtn) fpBtn.addEventListener('click', () => { cbtFontScale = Math.min(2, cbtFontScale + 1); applyCbtFontScale(); });

    const fsBtn = document.getElementById('cbtFullscreenBtn');
    if (fsBtn) {
      fsBtn.addEventListener('click', () => {
        if (!document.fullscreenElement) {
          document.documentElement.requestFullscreen && document.documentElement.requestFullscreen().catch(() => {});
          fsBtn.textContent = '⛶ Exit Full';
        } else {
          document.exitFullscreen && document.exitFullscreen().catch(() => {});
          fsBtn.textContent = '⛶ Fullscreen';
        }
      });
    }

    document.addEventListener('keydown', (ev) => {
      const runner = document.getElementById('cbtRunnerView');
      if (!runner || runner.classList.contains('hidden') || !activeCbtId) return;
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes((ev.target && ev.target.tagName) || '')) return;
      const k = ev.key.toLowerCase();
      const map = { '1': 'A', '2': 'B', '3': 'C', '4': 'D', 'a': 'A', 'b': 'B', 'c': 'C', 'd': 'D' };
      const t = getCbtTestById(activeCbtId);
      if (!t) return;
      if (map[k]) {
        const q = t.questions[cbtQIdx];
        const sess = getCbtSession(activeCbtId);
        sess.answers[q.id] = map[k];
        saveCbtStore();
        renderCbtQuestion();
      } else if (k === 'arrowright' || k === 'enter') {
        if (cbtQIdx < t.questions.length - 1) { cbtQIdx++; renderCbtQuestion(); }
      } else if (k === 'arrowleft') {
        if (cbtQIdx > 0) { cbtQIdx--; renderCbtQuestion(); }
      } else if (k === 'm') {
        const q = t.questions[cbtQIdx];
        const sess = getCbtSession(activeCbtId);
        sess.marked[q.id] = !sess.marked[q.id];
        saveCbtStore();
        renderCbtQuestion();
      }
    });

    document.getElementById('cbtPaletteGrid').addEventListener('click', (ev) => {
      const btn = ev.target.closest('[data-cbt-jump]');
      if (!btn) return;
      cbtQIdx = Number(btn.dataset.cbtJump);
      if (window.innerWidth < 1024) {
        document.getElementById('cbtPalettePanel').classList.add('hidden');
      }
      renderCbtQuestion();
    });

    document.getElementById('cbtClearBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      const sess = getCbtSession(activeCbtId);
      delete sess.answers[t.questions[cbtQIdx].id];
      saveCbtStore();
      renderCbtQuestion();
    });

    document.getElementById('cbtMarkBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      const sess = getCbtSession(activeCbtId);
      const qid = t.questions[cbtQIdx].id;
      sess.marked[qid] = !sess.marked[qid];
      saveCbtStore();
      renderCbtQuestion();
    });

    document.getElementById('cbtPrevBtn').addEventListener('click', () => {
      if (cbtQIdx > 0) { cbtQIdx--; renderCbtQuestion(); }
    });

    document.getElementById('cbtNextBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      if (cbtQIdx < t.questions.length - 1) {
        cbtQIdx++;
        renderCbtQuestion();
      } else {
        submitActiveCbt(false);
      }
    });

    document.getElementById('cbtPauseBtn').addEventListener('click', () => {
      cbtPaused = !cbtPaused;
      document.getElementById('cbtPauseBtn').textContent = cbtPaused ? 'Resume' : 'Pause';
    });

    document.getElementById('cbtExitBtn').addEventListener('click', () => {
      saveCbtStore();
      renderCbtHome();
    });

    document.getElementById('cbtSubmitBtn').addEventListener('click', () => submitActiveCbt(false));
    document.getElementById('cbtBackHomeBtn').addEventListener('click', () => renderCbtHome());
    document.getElementById('cbtRetakeBtn').addEventListener('click', (ev) => {
      const btn = ev.currentTarget;
      if (btn.dataset.armed !== '1') {
        btn.dataset.armed = '1';
        const orig = btn.textContent;
        btn.textContent = 'Click Again to Confirm Retake';
        showToast('Click Retake again within 5s to start fresh — your last result stays saved!');
        setTimeout(() => { if (btn) { btn.dataset.armed = ''; btn.textContent = orig; } }, 5000);
        return;
      }
      btn.dataset.armed = '';
      startCbtTest(activeCbtId, true);
    });
    const cbtRunLastResBtnEl = document.getElementById('cbtRunLastResBtn');
    if (cbtRunLastResBtnEl) {
      cbtRunLastResBtnEl.addEventListener('click', () => {
        if (activeCbtId && cbtHistory[activeCbtId]) renderCbtResult(activeCbtId);
      });
    }

    document.getElementById('cbtCopySummaryBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      const sess = getCbtSession(activeCbtId);
      const g = gradeCbt(t, sess);
      const usedMin = Math.max(1, Math.round(((t.durationMin * 60) - sess.remainingSec) / 60));
      const tierStr = cbtTierMode === 'T2' ? `T2 ${g.t2Score}/${g.t2Max}` : `T1 ${g.t1Score}/${g.t1Max}`;
      const missStr = g.misses.map(m => `${m.id} (${m.status}: chose ${m.chosen || '-'}, ans ${m.correct}, ${m.sec}s)`).join('; ');
      const txt = `CBT Result | ${t.title} | Score: ${g.right}/${g.total} (${g.pct}%, ${g.right}R/${g.wrong}W/${g.skipped}S, Att Acc ${g.attAcc}%, ${tierStr}, Avg ${g.avgSecPerQ}s/Q, ${g.slowCount} slow, Time ${usedMin}m) | Misses: ${missStr || 'None'}`;
      copyTextSafe(txt, 'Copied score & misses! Paste in Gemini chat to sync Sheet.');
    });

    document.getElementById('cbtLogGateBtn').addEventListener('click', () => {
      const t = getCbtTestById(activeCbtId);
      const sess = getCbtSession(activeCbtId);
      if (sess.loggedToGate) return showToast('Already logged to 90% Gate & Error Log!');
      const g = gradeCbt(t, sess);
      const usedMin = Math.max(1, Math.round(((t.durationMin * 60) - sess.remainingSec) / 60));
      state.practiceLog.push({
        id: Date.now(),
        date: t.date,
        subject: t.subject === 'Mixed' ? 'Reasoning' : t.subject,
        mode: 'CBT',
        revTopic: 'CBT Paperless',
        revCorrect: null,
        revTotal: null,
        dayTopic: t.title,
        dayCorrect: g.right,
        dayTotal: g.total,
        time: `${usedMin} min`,
        takeaway: `CBT ${g.right}/${g.total} (${g.pct}%), ${g.wrong}W/${g.skipped}S, Avg ${g.avgSecPerQ}s/Q`
      });

      let addedErrors = 0;
      const nextBaseId = state.errors.reduce((mx, e) => Math.max(mx, Number(e.id) || 0), 200) + 1;
      g.misses.forEach((m, i) => {
        const subj = t.subject === 'Mixed' ? 'Reasoning' : t.subject;
        const cleanQ = m.q.replace(/\s+/g, ' ').trim();
        const topicStr = `${m.id}: ${cleanQ.slice(0, 88)}${cleanQ.length > 88 ? '…' : ''}`;
        const exists = state.errors.some(e => e.subject === subj && e.topic === topicStr);
        if (exists) return;
        const corrText = m.opts['ABCD'.indexOf(m.correct)] || '';
        const chText = m.chosen ? (m.opts['ABCD'.indexOf(m.chosen)] || '') : '';
        state.errors.push({
          id: nextBaseId + i,
          subject: subj,
          topic: topicStr,
          rule: `Correct: (${m.correct}) ${corrText}` + (m.chosen ? ` | You chose: (${m.chosen}) ${chText}` : ' | Skipped in CBT') + (m.exp ? `\nSolution: ${m.exp}` : ''),
          samples: `${t.date} ${t.title.slice(0, 34)} (${m.id} ${m.status}, ${m.sec}s)`,
          bucket: m.status === 'Skipped' ? 'Speed / Skip' : 'Concept Gap',
          misses: 1,
          lastMissed: t.date,
          status: 'Active'
        });
        addedErrors++;
      });

      sess.loggedToGate = true;
      saveState();
      saveCbtStore();
      renderAll();
      document.getElementById('cbtLogGateBtn').textContent = 'Logged to Gate & Errors ✓';
      showToast(`Logged to 90% Gate + ${addedErrors} Error Flashcard${addedErrors === 1 ? '' : 's'}!`);
    });

    document.querySelectorAll('.cbt-rev-filter').forEach(btn => {
      btn.addEventListener('click', () => {
        cbtRevFilter = btn.dataset.revFilter;
        const t = getCbtTestById(activeCbtId);
        if (t) renderCbtReviewList(t, getCbtSession(activeCbtId));
      });
    });

    // ==================== 5-MINUTE POCKET REVISION MODE ====================
    let prDeckKey = 'fractions';
    let prCards = [];
    let prIdx = 0;
    let prFlipped = false;
    let prSec = 300;
    let prTimer = null;

    function buildPocketDeck(key) {
      if (key === 'fractions') {
        return UNIT_FRACTIONS.map(f => ({
          tag: 'Stage 1 Fraction',
          front: `What is ${f.label} as a percentage?`,
          back: `${f.pct}%  (Decimal: ${(1 / f.d).toFixed(4)})`,
          foot: `Denominator ${f.d} • Target: instant recall (<2s)`
        }));
      }
      if (key === 'errors') {
        const active = state.errors.filter(e => e.status === 'Active');
        return active.map(e => ({
          tag: `Error • ${e.subject}`,
          front: e.topic,
          back: e.rule,
          foot: `${e.bucket} • ${e.samples || 'Active leak'}`
        }));
      }
      const ruleCards = [];
      CBT_TESTS.forEach(t => {
        (t.notes || []).forEach((n, idx) => {
          ruleCards.push({
            tag: `CBT Rule • ${t.subject}`,
            front: `${t.notesTitle || t.title} — Rule #${idx + 1}`,
            back: n,
            foot: `From ${t.title}`
          });
        });
      });
      return ruleCards;
    }

    function renderPocketCard() {
      document.querySelectorAll('.pr-deck-btn').forEach(b => {
        const active = b.dataset.prDeck === prDeckKey;
        b.className = active
          ? 'pr-deck-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-indigo-600 text-white'
          : 'pr-deck-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200';
      });
      if (!prCards.length) {
        document.getElementById('prCardTag').textContent = 'Empty Deck';
        document.getElementById('prCardSideBadge').textContent = '';
        document.getElementById('prCardBody').textContent = 'No cards in this deck yet!';
        document.getElementById('prCardFoot').textContent = 'Switch deck or log CBT mistakes first.';
        document.getElementById('prCounter').textContent = '0 / 0';
        return;
      }
      const c = prCards[prIdx];
      document.getElementById('prCardTag').textContent = c.tag;
      document.getElementById('prCardSideBadge').textContent = prFlipped ? 'ANSWER' : 'QUESTION • Tap to flip';
      const prBody = document.getElementById('prCardBody');
      prBody.textContent = prFlipped ? c.back : c.front;
      prBody.className = prFlipped
        ? 'my-4 text-base sm:text-lg font-semibold text-emerald-950 fc-back-font'
        : 'my-4 text-base sm:text-lg font-extrabold text-slate-900 leading-snug';
      document.getElementById('prCardFoot').textContent = prFlipped ? c.foot : 'Tap card to reveal answer';
      document.getElementById('prCard').className = prFlipped
        ? 'fc-card-anim w-full min-h-[200px] rounded-2xl border-2 border-emerald-300 bg-gradient-to-br from-emerald-50 via-white to-teal-50 p-5 text-left flex flex-col justify-between transition cursor-pointer'
        : 'fc-card-anim w-full min-h-[200px] rounded-2xl border-2 border-indigo-100 bg-gradient-to-br from-indigo-50/70 via-white to-fuchsia-50/60 p-5 text-left flex flex-col justify-between transition hover:border-indigo-300 cursor-pointer';
      document.getElementById('prCounter').textContent = `${prIdx + 1} / ${prCards.length}`;
    }

    function stopPocketTimer() {
      if (prTimer) { clearInterval(prTimer); prTimer = null; }
      const btn = document.getElementById('prTimerToggleBtn');
      if (btn) btn.textContent = 'Start';
    }

    function openPocketRevision(deckKey = 'fractions') {
      prDeckKey = deckKey;
      prCards = buildPocketDeck(deckKey);
      prIdx = 0;
      prFlipped = false;
      document.getElementById('prTimerDisplay').textContent = fmtClock(prSec);
      renderPocketCard();
      document.getElementById('pocketRevModal').classList.remove('hidden');
    }

    document.getElementById('openPocketRevBtn').addEventListener('click', () => openPocketRevision('fractions'));
    document.getElementById('closePocketRevBtn').addEventListener('click', () => {
      stopPocketTimer();
      document.getElementById('pocketRevModal').classList.add('hidden');
    });
    document.getElementById('pocketRevModal').addEventListener('click', (e) => {
      if (e.target.id === 'pocketRevModal') {
        stopPocketTimer();
        document.getElementById('pocketRevModal').classList.add('hidden');
      }
    });
    document.querySelectorAll('.pr-deck-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        prDeckKey = btn.dataset.prDeck;
        prCards = buildPocketDeck(prDeckKey);
        prIdx = 0;
        prFlipped = false;
        renderPocketCard();
      });
    });
    document.getElementById('prCard').addEventListener('click', () => {
      if (!prCards.length) return;
      animateCardFlip(document.getElementById('prCard'), () => {
        prFlipped = !prFlipped;
        renderPocketCard();
      });
    });
    document.getElementById('prPrevBtn').addEventListener('click', () => {
      if (!prCards.length) return;
      prIdx = (prIdx - 1 + prCards.length) % prCards.length;
      prFlipped = false;
      renderPocketCard();
    });
    document.getElementById('prNextBtn').addEventListener('click', () => {
      if (!prCards.length) return;
      prIdx = (prIdx + 1) % prCards.length;
      prFlipped = false;
      renderPocketCard();
    });
    document.getElementById('prShuffleBtn').addEventListener('click', () => {
      for (let i = prCards.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [prCards[i], prCards[j]] = [prCards[j], prCards[i]];
      }
      prIdx = 0;
      prFlipped = false;
      renderPocketCard();
      showToast('Deck shuffled!');
    });
    document.getElementById('prTimerToggleBtn').addEventListener('click', () => {
      if (prTimer) {
        stopPocketTimer();
      } else {
        if (prSec <= 0) prSec = 300;
        document.getElementById('prTimerToggleBtn').textContent = 'Pause';
        prTimer = setInterval(() => {
          if (prSec > 0) {
            prSec--;
            document.getElementById('prTimerDisplay').textContent = fmtClock(prSec);
          } else {
            stopPocketTimer();
            playChime();
            showToast('5-Minute Pocket Revision Complete! 🔥');
          }
        }, 1000);
      }
    });
    document.getElementById('prTimerResetBtn').addEventListener('click', () => {
      stopPocketTimer();
      prSec = 300;
      document.getElementById('prTimerDisplay').textContent = fmtClock(prSec);
    });

    // Backfill any already-submitted CBT sessions into Attempt History once
    syncSheetAttemptsToHistory();
    if (cbtAttempts.length === 0 && typeof cbtStore === 'object' && cbtStore) {
      Object.keys(cbtStore).forEach(tid => {
        if (cbtStore[tid] && cbtStore[tid].submitted) archiveCbtSession(tid, cbtStore[tid]);
      });
    }
    // Refresh banner now that CBT_TESTS & getCbtSession are initialized
    renderDashboard();
    if (window.lucide) lucide.createIcons();
  

    // === Flashcard Mobile Touch-Swipe (Right = Good, Left = Again) ===
    (function bindFcTouchSwipe() {
      const box = document.getElementById('fcCardBox');
      if (!box) return;
      let startX = 0, startY = 0, moved = false;
      box.addEventListener('touchstart', (e) => {
        if (!e.touches || !e.touches.length) return;
        startX = e.touches[0].clientX;
        startY = e.touches[0].clientY;
        moved = false;
      }, { passive: true });
      box.addEventListener('touchend', (e) => {
        if (!e.changedTouches || !e.changedTouches.length) return;
        const dx = e.changedTouches[0].clientX - startX;
        const dy = e.changedTouches[0].clientY - startY;
        if (Math.abs(dx) > 65 && Math.abs(dx) > Math.abs(dy) * 1.4) {
          moved = true;
          if (dx > 0) rateFlashcardSrs('good');
          else rateFlashcardSrs('again');
        }
      }, { passive: true });
      box.addEventListener('click', (e) => {
        if (moved) { e.stopImmediatePropagation(); moved = false; }
      }, true);
    })();

    // === Typing & DEST Hub Engine (Drills, Sky Drop, 60s Blitz, Tracker) ===
    const TYPING_STORE_KEY = 'ssc_smart_typing_v1';
    let typingState = (function() {
      try {
        const raw = JSON.parse(localStorage.getItem(TYPING_STORE_KEY) || '{}') || {};
        return {
          sessions: Array.isArray(raw.sessions) ? raw.sessions : [],
          weakKeys: (raw.weakKeys && typeof raw.weakKeys === 'object') ? raw.weakKeys : {}
        };
      } catch (e) {
        return { sessions: [], weakKeys: {} };
      }
    })();
    function saveTypingState() {
      try { localStorage.setItem(TYPING_STORE_KEY, JSON.stringify(typingState)); } catch (e) {}
    }

    const TY_PASSAGES = {
      ns_l1: "11 22 33 44 55 55 44 33 22 11 12 23 34 45 54 43 32 21 13 24 35 14 25 15 123 234 345 543 432 321 1234 2345 12345 54321 135 242 351 412 523 145 213 324 435 514 1122 3344 5511 1235 2341 3452 4513 5124 1425 2531 3142 4253 5314",
      ns_l2: "66 77 88 99 00 00 99 88 77 66 67 78 89 90 09 98 87 76 12345 67890 09876 54321 1947 1950 1973 1986 2006 2023 2026 2061 10 20 30 40 50 60 70 80 90 100 365 499 1728 3375 9604 4225 1225 576 841 1496 384400 98765 43210 102938 475601 2026-12-18 06:00 09:30 15:45 21:00",
      ns_l3: "Hello, world. Good morning! Are you ready? Yes, I am. Art. 14, Art. 17, and Art. 21: equality, dignity, and life. Dr. Sharma said, 'Practice daily; review weekly.' Notice the difference: comma, period, semicolon; colon: quote 'abc' and \"xyz\". Wait! Check e.g., i.e., No. 12, Vol. 3, and Dept. of Finance. Slow is smooth; smooth is fast. Keep your accuracy above 95%!",
      ns_l4: "1! 2@ 3# 4$ 5% 6^ 7& 8* 9( 0) !@ #$ %^ &* () 10% 12.5% 16.67% 37.5% 83.33% 90% 100% contact@ssc.gov.in info#2026 $500 $1,250 & more! (a) (b) (c) (d) Item #1: (50% off!). Wait: is 2^3 = 8? Yes! Note *important* rules & deadlines (18/12/2026). Hold Shift with the opposite pinky: !@#$% ^&*().",
      ns_l5: "a + b = c; x - y = z; p * q = r; 12 / 4 = 3; 25 + 75 = 100; 144 - 56 = 88; (a+b)^2 = a^2 + 2ab + b^2; user_id = 409; file_name = ssc_cgl_2026.pdf; [1, 2, 3, 4] {CP:MP = 4:5} <target >= 90%> C:\\SSC\\Notes\\2026 3/8 = 37.5% | 5/6 = 83.33% | 1/7 = 14.29% | 4/15 = 26.67% (done!) [OK] {pass: true} _underscore_ -hyphen- =equals=",
      ns_l6: "Ref. No. SSC/CGL/2026-27 (Tier-2): Dated 18/12/2026. Subject: Data Entry Speed Test (DEST) - Target 2,000 key depressions in 15 min (~27 WPM net; aim 35+ WPM & >=98% accuracy). Fee: $25 / Rs. 100 (exempt: SC/ST/PwD). Contact: helpdesk@ssc.gov.in | Helpline: 1800-112-2026 (9:30 AM - 5:30 PM). Allocation: 37.5% (3/8) -> Quant, 26.67% (4/15) -> GK/GS, 16.67% -> English & 19.16% -> Reasoning. Formula: Net WPM = (Chars/5 - Errors) / Min; [Check: 98.5% >= 95.0%].",
      dest_govt: "Public service delivery depends on transparency, speed, and reliability across every district office in India. When digital records replace manual registers, citizens receive certificates, welfare benefits, and grievance updates within predictable timelines. Consistent monitoring ensures that public funds reach the intended beneficiary without delay or leakage, strengthening trust between government institutions and the people they serve. Accurate data entry requires calm focus, steady rhythm, and minimal error correction so that official reports remain spotless under strict examination deadlines.",
      polity: "The Constitution of India establishes a sovereign, socialist, secular, democratic republic that secures justice, liberty, equality, and fraternity for all citizens. Fundamental Rights under Part Three protect individuals against arbitrary state action, while Directive Principles under Part Four guide legislation toward social and economic welfare. The Supreme Court acts as the guardian of the Constitution through judicial review, ensuring that every law respects the basic structure doctrine laid down in the landmark Kesavananda Bharati judgment of 1973.",
      economy: "Financial inclusion transforms household savings into productive capital for long term economic growth. Digital payment rails, low cost bank accounts, and direct benefit transfers allow millions of rural entrepreneurs to access credit and insurance without heavy paperwork. Stable inflation, disciplined fiscal policy, and strong infrastructure investment keep employment expanding steadily while protecting vulnerable families from external price shocks and seasonal income swings across both agriculture and urban services.",
      homerow: "ask all lads; a sad fall; flash a glad smile; add half a glass; pass a tall flag; dash fast as a hawk; dark lake; glad jar; fall flat; a safe hall; jar of jams; half a page; dad had a salad; a black bag; ask a lad; pass the data; 12, 34, 56, 78, 90; read carefully, type cleanly, and keep both wrists relaxed while your eyes stay fixed on the next word ahead."
    };

    const TY_WORDS = [
      "constitution","parliament","judiciary","amendment","preamble","sovereign","fraternity","equity",
      "economy","inflation","fiscal","revenue","budget","subsidy","banking","reserve","capital","growth",
      "velocity","equinox","eclipse","asteroid","comet","nebula","galaxy","corona","horizon","gravity",
      "triangle","cylinder","pyramid","hemisphere","radius","diameter","tangent","chord","angle","prism",
      "accurate","diligent","frugal","meticulous","pragmatic","ubiquitous","benevolent","candid","ephemeral",
      "discipline","strategy","revision","accuracy","speed","routine","target","focus","mastery","tracker",
      "keyboard","document","schedule","progress","analysis","summary","formula","concept","pattern","memory"
    ];

    let tyActiveMode = 'drill';
    let tyDrillTimerH = null, tyDrillStarted = false, tyDrillSecLeft = 120, tyDrillDur = 120, tyDrillDone = false;
    let tdRunning = false, tdRaf = null, tdSpawnH = null, tdWords = [], tdScore = 0, tdCombo = 0, tdLives = 3, tdLastTs = 0;
    let tbRunning = false, tbTimerH = null, tbSec = 60, tbWordCount = 0, tbStreak = 0, tbTarget = '', tbQueue = [];

    function tyFormatTime(s) {
      const m = Math.floor(s / 60), r = s % 60;
      return String(m).padStart(2, '0') + ':' + String(r).padStart(2, '0');
    }

    function tyRecordSession(mode, durSec, grossWpm, netWpm, acc, errors, chars) {
      const d = new Date();
      const dateStr = d.getFullYear() + '-' + String(d.getMonth()+1).padStart(2,'0') + '-' + String(d.getDate()).padStart(2,'0');
      const kdph = durSec > 0 ? Math.round((chars / durSec) * 3600) : 0;
      typingState.sessions.unshift({
        date: dateStr,
        mode,
        durSec,
        wpm: Math.round(grossWpm),
        netWpm: Math.max(0, Math.round(netWpm)),
        acc: Number(acc.toFixed(1)),
        errors,
        kdph
      });
      if (typingState.sessions.length > 60) typingState.sessions.length = 60;
      saveTypingState();
      renderTypingStats();
    }

    function renderTypingStats() {
      const ss = typingState.sessions || [];
      const best = ss.length ? Math.max(...ss.map(x => x.wpm)) : 0;
      const avgNet = ss.length ? Math.round(ss.reduce((a, x) => a + x.netWpm, 0) / ss.length) : 0;
      const avgAcc = ss.length ? (ss.reduce((a, x) => a + x.acc, 0) / ss.length).toFixed(1) : '0';
      const peakKdph = ss.length ? Math.max(...ss.map(x => x.kdph || 0)) : 0;

      const setT = (id, v) => { const el = document.getElementById(id); if (el) el.textContent = v; };
      setT('tyKpiBest', best);
      setT('tyKpiAvgNet', avgNet);
      setT('tyKpiAcc', avgAcc + '%');
      setT('tyKpiCount', ss.length);
      setT('tyKpiKdph', peakKdph.toLocaleString());

      const badge = document.getElementById('tyDestStatusBadge');
      if (badge) {
        const ready = avgNet >= 30 && Number(avgAcc) >= 95 && ss.length >= 2;
        const close = avgNet >= 25 && Number(avgAcc) >= 90;
        const label = ready ? 'DEST READY ✅' : (close ? 'Almost Ready' : (ss.length ? 'Building Speed' : 'Warming Up'));
        const col = ready ? 'text-emerald-300' : (close ? 'text-sky-300' : 'text-amber-300');
        badge.innerHTML = `<div class="text-[10px] uppercase tracking-wider text-slate-300 font-bold">DEST Status</div><div class="text-sm font-black ${col} mt-0.5">${label}</div>`;
      }

      // Render Weak Keys Heatmap
      const wkBox = document.getElementById('tyWeakKeysBox');
      if (wkBox) {
        const entries = Object.entries(typingState.weakKeys || {}).sort((a, b) => b[1] - a[1]).slice(0, 10);
        if (!entries.length) {
          wkBox.innerHTML = '<span class="text-slate-400">No key errors recorded yet.</span>';
        } else {
          wkBox.innerHTML = entries.map(([k, cnt]) => {
            const disp = k === ' ' ? 'Space' : k;
            const cls = cnt >= 8 ? 'bg-rose-100 text-rose-800 border-rose-300' : cnt >= 4 ? 'bg-amber-100 text-amber-900 border-amber-300' : 'bg-slate-100 text-slate-800 border-slate-300';
            return `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-xl border font-mono font-black ${cls}">${disp}<span class="text-[10px] font-sans opacity-75">×${cnt}</span></span>`;
          }).join('');
        }
      }

      // Render History Table
      const tb = document.getElementById('tyHistoryBody');
      if (tb) {
        if (!ss.length) {
          tb.innerHTML = '<tr><td colspan="7" class="py-6 text-center text-slate-400">No sessions logged yet — complete a timed drill or game!</td></tr>';
        } else {
          tb.innerHTML = ss.slice(0, 20).map(s => `
            <tr class="hover:bg-slate-50">
              <td class="py-2 pr-3 font-semibold text-slate-600">${s.date}</td>
              <td class="py-2 pr-3 font-bold text-slate-800">${s.mode}</td>
              <td class="py-2 pr-3 font-black text-indigo-700">${s.wpm}</td>
              <td class="py-2 pr-3 font-black text-emerald-700">${s.netWpm}</td>
              <td class="py-2 pr-3 font-bold ${s.acc >= 95 ? 'text-emerald-700' : 'text-amber-700'}">${s.acc}%</td>
              <td class="py-2 pr-3 text-rose-600 font-semibold">${s.errors}</td>
              <td class="py-2 font-mono text-slate-600">${(s.kdph || 0).toLocaleString()}</td>
            </tr>`).join('');
        }
      }

      // Render Offline SVG Chart
      const chartBox = document.getElementById('tyChartBox');
      if (chartBox) {
        const recent = ss.slice(0, 15).reverse();
        if (recent.length < 2) {
          chartBox.innerHTML = '<span>Complete at least 2 sessions to plot your WPM speed curve!</span>';
        } else {
          const W = 520, H = 160, pad = 28;
          const maxV = Math.max(40, ...recent.map(x => x.wpm)) + 5;
          const xStep = (W - 2 * pad) / (recent.length - 1);
          const yOf = v => H - pad - ((v / maxV) * (H - 2 * pad));
          const ptsW = recent.map((s, i) => `${(pad + i * xStep).toFixed(1)},${yOf(s.wpm).toFixed(1)}`).join(' ');
          const ptsN = recent.map((s, i) => `${(pad + i * xStep).toFixed(1)},${yOf(s.netWpm).toFixed(1)}`).join(' ');
          const destY = yOf(27).toFixed(1);
          chartBox.innerHTML = `
            <svg viewBox="0 0 ${W} ${H}" class="w-full h-full">
              <line x1="${pad}" y1="${destY}" x2="${W-pad}" y2="${destY}" stroke="#f59e0b" stroke-dasharray="4 3" stroke-width="1.2"/>
              <text x="${W-pad}" y="${destY-4}" text-anchor="end" font-size="9" fill="#b45309" font-weight="bold">DEST 27 WPM</text>
              <polyline fill="none" stroke="#4f46e5" stroke-width="2.5" points="${ptsW}"/>
              <polyline fill="none" stroke="#059669" stroke-width="2.5" points="${ptsN}"/>
              ${recent.map((s,i)=>`<circle cx="${(pad+i*xStep).toFixed(1)}" cy="${yOf(s.wpm).toFixed(1)}" r="3.2" fill="#4f46e5"/>`).join('')}
              <text x="${pad}" y="14" font-size="9" fill="#4f46e5" font-weight="bold">● Gross WPM</text>
              <text x="${pad+80}" y="14" font-size="9" fill="#059669" font-weight="bold">● Net WPM</text>
            </svg>`;
        }
      }
    }

    function renderDrillPassage() {
      const key = (document.getElementById('tyPassageSelect') || {}).value || 'dest_govt';
      const target = TY_PASSAGES[key] || TY_PASSAGES.dest_govt;
      const typed = (document.getElementById('tyDrillInput') || {}).value || '';
      const disp = document.getElementById('tyPassageDisplay');
      if (!disp) return;
      let html = '';
      for (let i = 0; i < target.length; i++) {
        const ch = target[i] === '<' ? '&lt;' : target[i] === '>' ? '&gt;' : target[i] === '&' ? '&amp;' : target[i];
        if (i < typed.length) {
          html += typed[i] === target[i]
            ? `<span class="text-emerald-700 bg-emerald-50">${ch}</span>`
            : `<span class="text-rose-700 bg-rose-200 rounded-xs">${ch}</span>`;
        } else if (i === typed.length) {
          html += `<span class="bg-indigo-200 text-indigo-950 underline decoration-2">${ch}</span>`;
        } else {
          html += `<span class="text-slate-500">${ch}</span>`;
        }
      }
      disp.innerHTML = html;
    }

    function resetTypingDrill() {
      clearInterval(tyDrillTimerH); tyDrillTimerH = null;
      tyDrillStarted = false; tyDrillDone = false;
      tyDrillDur = Number((document.getElementById('tyDurationSelect') || {}).value) || 120;
      tyDrillSecLeft = tyDrillDur;
      const inp = document.getElementById('tyDrillInput');
      if (inp) { inp.value = ''; inp.disabled = false; }
      const res = document.getElementById('tyDrillResultBox');
      if (res) res.classList.add('hidden');
      const tEl = document.getElementById('tyDrillTimer');
      if (tEl) tEl.textContent = tyFormatTime(tyDrillSecLeft);
      ['tyLiveWpm', 'tyLiveNet', 'tyLiveErr'].forEach(id => { const el = document.getElementById(id); if (el) el.textContent = '0'; });
      const aEl = document.getElementById('tyLiveAcc'); if (aEl) aEl.textContent = '100%';
      renderDrillPassage();
    }

    function finishTypingDrill() {
      if (tyDrillDone) return;
      tyDrillDone = true;
      clearInterval(tyDrillTimerH); tyDrillTimerH = null;
      const inp = document.getElementById('tyDrillInput');
      if (inp) inp.disabled = true;
      const key = (document.getElementById('tyPassageSelect') || {}).value || 'dest_govt';
      const target = TY_PASSAGES[key] || TY_PASSAGES.dest_govt;
      const typed = inp ? inp.value : '';
      let errs = 0;
      for (let i = 0; i < typed.length; i++) {
        if (typed[i] !== target[i]) errs++;
      }
      const elapsed = Math.max(1, tyDrillDur - tyDrillSecLeft);
      const mins = elapsed / 60;
      const grossWpm = (typed.length / 5) / mins;
      const netWpm = Math.max(0, grossWpm - (errs / mins));
      const acc = typed.length ? ((typed.length - errs) / typed.length) * 100 : 100;
      const kdph = Math.round((typed.length / elapsed) * 3600);
      tyRecordSession(`Drill (${Math.round(tyDrillDur/60)}m)`, elapsed, grossWpm, netWpm, acc, errs, typed.length);
      const res = document.getElementById('tyDrillResultBox');
      if (res) {
        res.innerHTML = `✅ Drill Saved! <b>Gross:</b> ${Math.round(grossWpm)} WPM • <b>Net:</b> ${Math.round(netWpm)} WPM • <b>Acc:</b> ${acc.toFixed(1)}% • <b>Errors:</b> ${errs} • <b>KDPH:</b> ${kdph.toLocaleString()}`;
        res.classList.remove('hidden');
      }
      showToast('Typing drill logged to Speed Tracker!');
    }

    function stopSkyDrop() {
      tdRunning = false;
      cancelAnimationFrame(tdRaf); tdRaf = null;
      clearInterval(tdSpawnH); tdSpawnH = null;
    }

    function startSkyDrop() {
      stopSkyDrop();
      const arena = document.getElementById('tdArena');
      const ov = document.getElementById('tdOverlay');
      if (!arena) return;
      if (ov) ov.classList.add('hidden');
      arena.querySelectorAll('.td-word').forEach(el => el.remove());
      tdWords = []; tdScore = 0; tdCombo = 0; tdLives = 3; tdRunning = true; tdLastTs = performance.now();
      document.getElementById('tdScore').textContent = '0';
      document.getElementById('tdCombo').textContent = '0';
      document.getElementById('tdLives').textContent = '❤️❤️❤️';
      const inp = document.getElementById('tdInput');
      if (inp) { inp.value = ''; inp.focus(); }

      const spawnWord = () => {
        if (!tdRunning) return;
        const word = TY_WORDS[Math.floor(Math.random() * TY_WORDS.length)];
        const el = document.createElement('div');
        el.className = 'td-word absolute font-mono text-xs sm:text-sm font-black px-2.5 py-1 rounded-lg bg-indigo-500/90 text-white border border-indigo-300/60 shadow-lg';
        el.textContent = word;
        const maxLeft = Math.max(20, arena.clientWidth - 130);
        el.style.left = Math.floor(12 + Math.random() * maxLeft) + 'px';
        el.style.top = '-28px';
        arena.appendChild(el);
        tdWords.push({ word, y: -28, el });
      };
      spawnWord();
      tdSpawnH = setInterval(spawnWord, 1900);

      const step = (ts) => {
        if (!tdRunning) return;
        const dt = Math.min(0.05, (ts - tdLastTs) / 1000);
        tdLastTs = ts;
        const spd = Number((document.getElementById('tdSpeedSelect') || {}).value) || 0.9;
        const pxPerSec = 36 * spd;
        const limit = arena.clientHeight - 28;
        for (let i = tdWords.length - 1; i >= 0; i--) {
          const w = tdWords[i];
          w.y += pxPerSec * dt;
          w.el.style.top = w.y + 'px';
          if (w.y >= limit) {
            w.el.remove();
            tdWords.splice(i, 1);
            tdLives--;
            tdCombo = 0;
            document.getElementById('tdCombo').textContent = '0';
            document.getElementById('tdLives').textContent = '❤️'.repeat(Math.max(0, tdLives)) || '0';
            if (tdLives <= 0) {
              stopSkyDrop();
              const estWpm = Math.max(10, Math.round(tdScore / 5));
              tyRecordSession('Sky Drop', 60, estWpm, estWpm, 95, 3, tdScore * 5);
              if (ov) {
                ov.innerHTML = `<div class="text-lg font-black text-rose-300">Game Over! Score: ${tdScore}</div><div class="text-xs text-slate-300 mt-1">Logged to Speed Tracker. Click "Start Game" to play again.</div>`;
                ov.classList.remove('hidden');
              }
              return;
            }
          }
        }
        tdRaf = requestAnimationFrame(step);
      };
      tdRaf = requestAnimationFrame(step);
    }

    function stopBlitz() {
      tbRunning = false;
      clearInterval(tbTimerH); tbTimerH = null;
    }

    function pickNextBlitzWord() {
      if (tbQueue.length < 3) {
        for (let i = 0; i < 6; i++) tbQueue.push(TY_WORDS[Math.floor(Math.random() * TY_WORDS.length)]);
      }
      tbTarget = tbQueue.shift();
      const tw = document.getElementById('tbTargetWord');
      const nw = document.getElementById('tbNextWords');
      if (tw) tw.textContent = tbTarget;
      if (nw) nw.textContent = 'Up next: ' + tbQueue.slice(0, 3).join('  •  ');
    }

    function startBlitz() {
      stopBlitz();
      tbRunning = true; tbSec = 60; tbWordCount = 0; tbStreak = 0; tbQueue = [];
      document.getElementById('tbWords').textContent = '0';
      document.getElementById('tbStreak').textContent = '0';
      document.getElementById('tbTimer').textContent = '60s';
      pickNextBlitzWord();
      const inp = document.getElementById('tbInput');
      if (inp) { inp.value = ''; inp.disabled = false; inp.focus(); }
      tbTimerH = setInterval(() => {
        tbSec--;
        document.getElementById('tbTimer').textContent = tbSec + 's';
        if (tbSec <= 0) {
          stopBlitz();
          if (inp) inp.disabled = true;
          tyRecordSession('60s Blitz', 60, tbWordCount, tbWordCount, 100, 0, tbWordCount * 6);
          const tw = document.getElementById('tbTargetWord');
          if (tw) tw.textContent = `${tbWordCount} WPM!`;
          showToast(`60s Blitz done! ${tbWordCount} words logged.`);
        }
      }, 1000);
    }

    function setTypingSubMode(mode) {
      tyActiveMode = mode;
      stopSkyDrop(); stopBlitz();
      ['drill', 'drop', 'blitz', 'tracker'].forEach(m => {
        const cap = m.charAt(0).toUpperCase() + m.slice(1);
        const panel = document.getElementById('tyPanel' + cap);
        if (panel) panel.classList.toggle('hidden', m !== mode);
      });
      document.querySelectorAll('.ty-mode-btn').forEach(btn => {
        const active = btn.getAttribute('data-ty-mode') === mode;
        btn.className = active
          ? 'ty-mode-btn px-4 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-900 shadow-xs'
          : 'ty-mode-btn px-4 py-2 rounded-xl text-xs font-bold bg-white/15 text-white hover:bg-white/25';
      });
      if (mode === 'drill') renderDrillPassage();
      if (mode === 'tracker') renderTypingStats();
    }

    function renderTypingHub() {
      renderTypingStats();
      setTypingSubMode(tyActiveMode || 'drill');
      if (window.lucide) lucide.createIcons();
    }

    // Bind Typing Hub events
    document.querySelectorAll('.ty-mode-btn').forEach(btn => {
      btn.addEventListener('click', () => setTypingSubMode(btn.getAttribute('data-ty-mode')));
    });
    const tyPassEl = document.getElementById('tyPassageSelect');
    if (tyPassEl) tyPassEl.addEventListener('change', resetTypingDrill);
    const tyDurEl = document.getElementById('tyDurationSelect');
    if (tyDurEl) tyDurEl.addEventListener('change', resetTypingDrill);
    const tyResetEl = document.getElementById('tyDrillResetBtn');
    if (tyResetEl) tyResetEl.addEventListener('click', resetTypingDrill);
    const tyInpEl = document.getElementById('tyDrillInput');
    if (tyInpEl) tyInpEl.addEventListener('input', (ev) => {
      if (tyDrillDone) return;
      if (!tyDrillStarted) {
        tyDrillStarted = true;
        tyDrillTimerH = setInterval(() => {
          tyDrillSecLeft--;
          const tEl = document.getElementById('tyDrillTimer');
          if (tEl) tEl.textContent = tyFormatTime(Math.max(0, tyDrillSecLeft));
          if (tyDrillSecLeft <= 0) finishTypingDrill();
        }, 1000);
      }
      const key = (document.getElementById('tyPassageSelect') || {}).value || 'dest_govt';
      const target = TY_PASSAGES[key] || TY_PASSAGES.dest_govt;
      const typed = tyInpEl.value;
      const idx = typed.length - 1;
      if (idx >= 0 && idx < target.length && typed[idx] !== target[idx]) {
        const expected = target[idx].toLowerCase();
        typingState.weakKeys[expected] = (typingState.weakKeys[expected] || 0) + 1;
        saveTypingState();
      }
      let errs = 0;
      for (let i = 0; i < typed.length; i++) if (typed[i] !== target[i]) errs++;
      const elapsed = Math.max(1, tyDrillDur - tyDrillSecLeft);
      const mins = elapsed / 60;
      const gross = (typed.length / 5) / mins;
      const net = Math.max(0, gross - (errs / mins));
      const acc = typed.length ? ((typed.length - errs) / typed.length) * 100 : 100;
      document.getElementById('tyLiveWpm').textContent = Math.round(gross);
      document.getElementById('tyLiveNet').textContent = Math.round(net);
      document.getElementById('tyLiveAcc').textContent = acc.toFixed(0) + '%';
      document.getElementById('tyLiveErr').textContent = errs;
      renderDrillPassage();
      if (typed.length >= target.length) finishTypingDrill();
    });

    const tdStartEl = document.getElementById('tdStartBtn');
    if (tdStartEl) tdStartEl.addEventListener('click', startSkyDrop);
    const tdInpEl = document.getElementById('tdInput');
    if (tdInpEl) tdInpEl.addEventListener('input', () => {
      if (!tdRunning) return;
      const val = tdInpEl.value.trim().toLowerCase();
      const hitIdx = tdWords.findIndex(w => w.word === val);
      if (hitIdx !== -1) {
        const hit = tdWords[hitIdx];
        hit.el.remove();
        tdWords.splice(hitIdx, 1);
        tdCombo++;
        tdScore += 10 + tdCombo * 2;
        document.getElementById('tdScore').textContent = tdScore;
        document.getElementById('tdCombo').textContent = tdCombo;
        tdInpEl.value = '';
      }
    });

    const tbStartEl = document.getElementById('tbStartBtn');
    if (tbStartEl) tbStartEl.addEventListener('click', startBlitz);
    const tbInpEl = document.getElementById('tbInput');
    if (tbInpEl) tbInpEl.addEventListener('input', () => {
      if (!tbRunning) return;
      const val = tbInpEl.value.trim().toLowerCase();
      if (val === tbTarget) {
        tbWordCount++; tbStreak++;
        document.getElementById('tbWords').textContent = tbWordCount;
        document.getElementById('tbStreak').textContent = tbStreak;
        tbInpEl.value = '';
        pickNextBlitzWord();
      }
    });

    const tyClearEl = document.getElementById('tyClearHistBtn');
    if (tyClearEl) tyClearEl.addEventListener('click', () => {
      if (!confirm('Clear all saved typing history and weak keys?')) return;
      typingState = { sessions: [], weakKeys: {} };
      saveTypingState();
      renderTypingStats();
      showToast('Typing history cleared');
    });


    // ==================== VOCAB LAB (WORD POWER MADE EASY × SSC CGL) ====================
    const VOCAB_STORAGE_KEY = 'ssc_smart_vocab_v1';
    const VOCAB_SESSIONS = [{"id": "s1", "num": 1, "title": "Personality & Ego", "subtitle": "How people think about themselves & mankind", "roots": [{"root": "EGO", "origin": "Latin", "meaning": "I / Self"}, {"root": "ALTER", "origin": "Latin", "meaning": "Other"}, {"root": "VERT", "origin": "Latin", "meaning": "To turn"}, {"root": "ANTHROP", "origin": "Greek", "meaning": "Mankind"}, {"root": "PHIL / MIS", "origin": "Greek", "meaning": "Love / Hate"}, {"root": "GYN", "origin": "Greek", "meaning": "Woman"}], "words": [{"w": "egoist", "pos": "n.", "roots": "EGO + IST", "mean": "One who puts self-interest first; selfish", "syn": ["self-seeker", "narcissist"], "ant": ["altruist", "selfless"], "ex": "An egoist asks, 'What is in this for me?'"}, {"w": "egotist", "pos": "n.", "roots": "EGO + T + IST", "mean": "One who boasts constantly about achievements", "syn": ["braggart", "boaster"], "ant": ["modest", "humble"], "ex": "Notice the 't' for Talk — an egotist talks only of himself."}, {"w": "altruist", "pos": "n.", "roots": "ALTER + IST", "mean": "One devoted to the welfare of others", "syn": ["philanthropist", "benefactor"], "ant": ["egoist", "miser"], "ex": "Mother Teresa is remembered as a true altruist."}, {"w": "introvert", "pos": "n.", "roots": "INTRO + VERT", "mean": "Shy person whose thoughts turn inward", "syn": ["reserved", "recluse"], "ant": ["extrovert", "gregarious"], "ex": "As an introvert, she recharges best alone with books."}, {"w": "extrovert", "pos": "n.", "roots": "EXTRA + VERT", "mean": "Outgoing person energized by others", "syn": ["sociable", "gregarious"], "ant": ["introvert", "reticent"], "ex": "The extrovert befriended everyone at the seminar in minutes."}, {"w": "ambivert", "pos": "n.", "roots": "AMBI + VERT", "mean": "Person with traits of both introvert & extrovert", "syn": ["balanced", "versatile"], "ant": ["extreme introvert"], "ex": "Most effective leaders are ambiverts who adapt to any room."}, {"w": "misanthrope", "pos": "n.", "roots": "MIS + ANTHROP", "mean": "One who hates or distrusts mankind", "syn": ["cynic", "recluse"], "ant": ["philanthropist", "humanitarian"], "ex": "After repeated betrayals, the hermit became a misanthrope."}, {"w": "philanthropist", "pos": "n.", "roots": "PHIL + ANTHROP", "mean": "Lover of mankind who donates generously", "syn": ["benefactor", "donor"], "ant": ["misanthrope", "miser"], "ex": "The philanthropist funded free schools across three states."}, {"w": "misogynist", "pos": "n.", "roots": "MIS + GYN", "mean": "One who hates or shows prejudice against women", "syn": ["sexist", "chauvinist"], "ant": ["feminist", "philogynist"], "ex": "The novel exposed the bias of a bitter misogynist."}], "yesno": [{"q": "Does an egotist constantly talk about his own achievements?", "ans": true, "exp": "Yes — think 't' for Talk."}, {"q": "Would an altruist normally refuse to help a stranger in need?", "ans": false, "exp": "No — alter means 'other'; altruists live to help others."}, {"q": "Is a misanthrope someone who loves donating to humanity?", "ans": false, "exp": "No — mis = hate, anthrop = mankind."}, {"q": "Does an ambivert share traits of both introverts and extroverts?", "ans": true, "exp": "Yes — ambi means 'both' (as in ambidextrous)."}, {"q": "Does the Greek root 'gyn' relate to women?", "ans": true, "exp": "Yes — as in gynecology and misogynist."}], "recall": [{"clue": "MIS + ANTHROP → One who hates mankind", "ans": "misanthrope"}, {"clue": "ALTER + IST → One who puts others' welfare first", "ans": "altruist"}, {"clue": "AMBI + VERT → Both inward and outward turned", "ans": "ambivert"}, {"clue": "MIS + GYN → One who hates women", "ans": "misogynist"}], "mcq": [{"q": "Choose the SYNONYM of 'philanthropist':", "opts": ["Benefactor", "Cynic", "Braggart", "Recluse"], "ans": 0}, {"q": "Choose the ANTONYM of 'egoist':", "opts": ["Narcissist", "Altruist", "Egotist", "Misanthrope"], "ans": 1}, {"q": "One who turns thoughts outward is an:", "opts": ["Introvert", "Egoist", "Extrovert", "Misogynist"], "ans": 2}]}, {"id": "s2", "num": 2, "title": "Speech, Silence & Brevity", "subtitle": "Talkative speakers, silent thinkers & crisp writing", "roots": [{"root": "LOQU / LOCUT", "origin": "Latin", "meaning": "To speak / talk"}, {"root": "TACIT", "origin": "Latin", "meaning": "Silent"}, {"root": "VERB", "origin": "Latin", "meaning": "Word"}, {"root": "LACON", "origin": "Greek", "meaning": "Spartan (brief)"}, {"root": "GARR", "origin": "Latin", "meaning": "Chatter / babble"}, {"root": "GRAND / MAGN", "origin": "Latin", "meaning": "Big / elevated"}], "words": [{"w": "loquacious", "pos": "adj.", "roots": "LOQU + ACIOUS", "mean": "Very talkative", "syn": ["garrulous", "voluble"], "ant": ["taciturn", "reticent"], "ex": "The loquacious passenger chatted throughout the entire flight."}, {"w": "eloquent", "pos": "adj.", "roots": "E (out) + LOQU", "mean": "Fluent, persuasive & expressive in speech", "syn": ["articulate", "persuasive"], "ant": ["inarticulate", "halting"], "ex": "Her eloquent speech silenced the entire courtroom."}, {"w": "taciturn", "pos": "adj.", "roots": "TACIT + URN", "mean": "Habitually silent; speaking very little", "syn": ["reticent", "reserved"], "ant": ["loquacious", "garrulous"], "ex": "The taciturn officer answered every question with a nod."}, {"w": "reticent", "pos": "adj.", "roots": "RE + TIC (silent)", "mean": "Reluctant to reveal thoughts or feelings", "syn": ["reserved", "secretive"], "ant": ["candid", "forthcoming"], "ex": "He remained reticent about his exam strategy."}, {"w": "verbose", "pos": "adj.", "roots": "VERB + OSE", "mean": "Using more words than needed", "syn": ["wordy", "prolix"], "ant": ["concise", "laconic"], "ex": "The verbose essay lost marks for failing to stay crisp."}, {"w": "laconic", "pos": "adj.", "roots": "LACON (Sparta)", "mean": "Using very few words; brief & sharp", "syn": ["concise", "terse"], "ant": ["verbose", "garrulous"], "ex": "Asked for a status update, he gave a laconic reply: 'Done.'"}, {"w": "garrulous", "pos": "adj.", "roots": "GARR + ULOUS", "mean": "Excessively talkative, often on trivial matters", "syn": ["loquacious", "chatty"], "ant": ["taciturn", "laconic"], "ex": "The garrulous neighbor delayed us for half an hour."}, {"w": "grandiloquent", "pos": "adj.", "roots": "GRAND + LOQU", "mean": "Pompous or extravagant in speech", "syn": ["bombastic", "pompous"], "ant": ["simple", "plain"], "ex": "His grandiloquent words hid a lack of real facts."}], "yesno": [{"q": "Is a laconic reply long and rambling?", "ans": false, "exp": "No — Spartans of Laconia were famous for ultra-brief replies."}, {"q": "Is a garrulous person typically quiet and reserved?", "ans": false, "exp": "No — garrulous means excessively chatty."}, {"q": "Does 'verbose' mean using more words than necessary?", "ans": true, "exp": "Yes — verb = word, -ose = full of."}, {"q": "Can someone be eloquent without speaking poorly?", "ans": true, "exp": "Yes — e (out) + loqu (speak) = speaking fluently."}, {"q": "Is 'taciturn' the opposite of 'loquacious'?", "ans": true, "exp": "Yes — taciturn = silent; loquacious = talkative."}], "recall": [{"clue": "LACON (Spartan) → Using very few words", "ans": "laconic"}, {"clue": "TACIT + URN → Habitually silent", "ans": "taciturn"}, {"clue": "VERB + OSE → Wordy; too many words", "ans": "verbose"}, {"clue": "GRAND + LOQU → Pompous / showy speech", "ans": "grandiloquent"}], "mcq": [{"q": "Choose the ANTONYM of 'laconic':", "opts": ["Terse", "Concise", "Verbose", "Brief"], "ans": 2}, {"q": "Choose the SYNONYM of 'eloquent':", "opts": ["Articulate", "Taciturn", "Reticent", "Bombastic"], "ans": 0}, {"q": "Which word means 'excessively talkative on trivial things'?", "opts": ["Reticent", "Garrulous", "Laconic", "Taciturn"], "ans": 1}]}, {"id": "s3", "num": 3, "title": "Money, Thrift & Excess", "subtitle": "Most-tested SSC CGL spectrum: miser to spendthrift", "roots": [{"root": "PARSI", "origin": "Latin", "meaning": "Sparing / stingy"}, {"root": "FRUG", "origin": "Latin", "meaning": "Thrift / fruit"}, {"root": "MUNI", "origin": "Latin", "meaning": "Gift / generous"}, {"root": "PRODIG", "origin": "Latin", "meaning": "Lavish / wasteful"}, {"root": "AVAR", "origin": "Latin", "meaning": "Greed"}, {"root": "PENUR", "origin": "Latin", "meaning": "Poverty / want"}], "words": [{"w": "parsimonious", "pos": "adj.", "roots": "PARSI + MONIOUS", "mean": "Extremely stingy; unwilling to spend", "syn": ["miserly", "stingy"], "ant": ["munificent", "generous"], "ex": "The parsimonious landlord refused to fix the broken tap."}, {"w": "frugal", "pos": "adj.", "roots": "FRUG + AL", "mean": "Economical & wise with money (positive)", "syn": ["thrifty", "economical"], "ant": ["extravagant", "prodigal"], "ex": "Living a frugal life helped her build an emergency fund fast."}, {"w": "munificent", "pos": "adj.", "roots": "MUNI + FIC", "mean": "Extremely generous in giving", "syn": ["generous", "magnanimous"], "ant": ["parsimonious", "stingy"], "ex": "The college received a munificent grant from an alumnus."}, {"w": "prodigal", "pos": "adj.", "roots": "PRO + AG (drive)", "mean": "Wastefully extravagant with resources", "syn": ["spendthrift", "lavish"], "ant": ["frugal", "thrifty"], "ex": "He squandered his inheritance in a prodigal year."}, {"w": "avaricious", "pos": "adj.", "roots": "AVAR + ICIOUS", "mean": "Extremely greedy for wealth", "syn": ["covetous", "rapacious"], "ant": ["generous", "altruistic"], "ex": "The avaricious trader hoarded grain during the drought."}, {"w": "extravagant", "pos": "adj.", "roots": "EXTRA + VAG (wander)", "mean": "Spending beyond reasonable limits", "syn": ["lavish", "improvident"], "ant": ["frugal", "sparing"], "ex": "An extravagant lifestyle drained his salary every month."}, {"w": "penurious", "pos": "adj.", "roots": "PENUR + IOUS", "mean": "Extremely poor; also stingy", "syn": ["destitute", "impoverished"], "ant": ["affluent", "wealthy"], "ex": "The family survived a penurious childhood before succeeding."}], "yesno": [{"q": "Is a frugal person recklessly wasteful with money?", "ans": false, "exp": "No — frugal is wise thrift; prodigal is wasteful."}, {"q": "Is 'munificent' a synonym of 'parsimonious'?", "ans": false, "exp": "No — they are exact antonyms (generous vs stingy)."}, {"q": "Does 'avaricious' describe someone greedy for wealth?", "ans": true, "exp": "Yes — avar = greed (as in avarice)."}, {"q": "Could a 'prodigal' heir quickly run out of money?", "ans": true, "exp": "Yes — prodigal means recklessly spendthrift."}, {"q": "Does 'penurious' refer to extreme poverty?", "ans": true, "exp": "Yes — penury means extreme want/poverty."}], "recall": [{"clue": "MUNI + FIC → Extremely generous", "ans": "munificent"}, {"clue": "PARSI → Extremely stingy / miserly", "ans": "parsimonious"}, {"clue": "AVAR → Greedy for wealth", "ans": "avaricious"}, {"clue": "PENUR → Extremely poor / destitute", "ans": "penurious"}], "mcq": [{"q": "Choose the ANTONYM of 'parsimonious':", "opts": ["Stingy", "Miserly", "Munificent", "Penurious"], "ans": 2}, {"q": "Choose the SYNONYM of 'frugal':", "opts": ["Thrifty", "Prodigal", "Extravagant", "Avaricious"], "ans": 0}, {"q": "A recklessly wasteful spender is called:", "opts": ["Frugal", "Prodigal", "Penurious", "Parsimonious"], "ans": 1}]}, {"id": "s4", "num": 4, "title": "Time, Change & Truth", "subtitle": "High-frequency Cloze & Error-spotting words", "roots": [{"root": "CHRON", "origin": "Greek", "meaning": "Time"}, {"root": "VER", "origin": "Latin", "meaning": "True"}, {"root": "MEND", "origin": "Latin", "meaning": "False / lie"}, {"root": "CAND", "origin": "Latin", "meaning": "White / open / honest"}, {"root": "EPHEMER", "origin": "Greek", "meaning": "Lasting one day"}, {"root": "PERENN", "origin": "Latin", "meaning": "Through the years"}], "words": [{"w": "chronological", "pos": "adj.", "roots": "CHRON + LOG", "mean": "Arranged in order of time", "syn": ["sequential", "ordered"], "ant": ["random", "disordered"], "ex": "List the Mughal emperors in chronological order."}, {"w": "anachronism", "pos": "n.", "roots": "ANA (against) + CHRON", "mean": "Something placed in the wrong time period", "syn": ["misplacement", "relic"], "ant": ["contemporary"], "ex": "A wristwatch in a Mahabharata film is an anachronism."}, {"w": "veracious", "pos": "adj.", "roots": "VER + ACIOUS", "mean": "Habitually truthful and accurate", "syn": ["truthful", "honest"], "ant": ["mendacious", "deceitful"], "ex": "The judge trusted the veracious witness instantly."}, {"w": "mendacious", "pos": "adj.", "roots": "MEND + ACIOUS", "mean": "Not telling the truth; lying", "syn": ["deceitful", "dishonest"], "ant": ["veracious", "candid"], "ex": "The mendacious claim collapsed under cross-examination."}, {"w": "candid", "pos": "adj.", "roots": "CAND + ID", "mean": "Frank, honest and straightforward", "syn": ["frank", "blunt"], "ant": ["evasive", "deceitful"], "ex": "She gave a candid review of the mock test errors."}, {"w": "ephemeral", "pos": "adj.", "roots": "EPI + HEMER (day)", "mean": "Lasting for a very short time", "syn": ["transient", "fleeting"], "ant": ["perennial", "eternal"], "ex": "Viral social media fame is often ephemeral."}, {"w": "perennial", "pos": "adj.", "roots": "PER + ANN (year)", "mean": "Lasting or recurring throughout the years", "syn": ["enduring", "constant"], "ant": ["ephemeral", "temporary"], "ex": "Traffic congestion is a perennial problem in metro cities."}, {"w": "contemporaneous", "pos": "adj.", "roots": "CON + TEMP", "mean": "Existing or occurring at the same time", "syn": ["concurrent", "simultaneous"], "ant": ["anachronistic"], "ex": "Ashoka and several Greek rulers were contemporaneous."}], "yesno": [{"q": "Is a 'mendacious' statement completely truthful?", "ans": false, "exp": "No — mendacious means lying/untruthful (opposite of veracious)."}, {"q": "Does 'ephemeral' mean permanent and everlasting?", "ans": false, "exp": "No — it lasts only briefly (from Greek for 'one day')."}, {"q": "Would a smartphone in a 1700s movie be an anachronism?", "ans": true, "exp": "Yes — ana (against) + chron (time)."}, {"q": "Is a 'candid' answer frank and honest?", "ans": true, "exp": "Yes — candid means open and straightforward."}, {"q": "Are perennial rivers flowing throughout the year?", "ans": true, "exp": "Yes — per (through) + ann (year)."}], "recall": [{"clue": "ANA + CHRON → Out of its proper time period", "ans": "anachronism"}, {"clue": "MEND + ACIOUS → Habitually lying", "ans": "mendacious"}, {"clue": "EPI + HEMER → Short-lived; fleeting", "ans": "ephemeral"}, {"clue": "VER + ACIOUS → Habitually truthful", "ans": "veracious"}], "mcq": [{"q": "Choose the ANTONYM of 'ephemeral':", "opts": ["Fleeting", "Transient", "Perennial", "Momentary"], "ans": 2}, {"q": "Choose the SYNONYM of 'mendacious':", "opts": ["Candid", "Veracious", "Deceitful", "Honest"], "ans": 2}, {"q": "Events occurring at the same time are:", "opts": ["Chronological", "Contemporaneous", "Perennial", "Ephemeral"], "ans": 1}]}, {"id": "s5", "num": 5, "title": "Beliefs, Gods & Rule", "subtitle": "Classic One-Word Substitution (OWS) goldmine", "roots": [{"root": "THE", "origin": "Greek", "meaning": "God"}, {"root": "A / AN", "origin": "Greek", "meaning": "Without / not"}, {"root": "OMNI", "origin": "Latin", "meaning": "All"}, {"root": "CRACY", "origin": "Greek", "meaning": "Rule / government"}, {"root": "ICON + CLAST", "origin": "Greek", "meaning": "Image + breaker"}, {"root": "PLUT", "origin": "Greek", "meaning": "Wealth"}], "words": [{"w": "atheist", "pos": "n.", "roots": "A + THE + IST", "mean": "One who believes God does not exist", "syn": ["non-believer", "disbeliever"], "ant": ["theist", "believer"], "ex": "An atheist rejects the existence of any deity."}, {"w": "agnostic", "pos": "n.", "roots": "A + GNOS (know)", "mean": "One who believes God's existence is unknown/unknowable", "syn": ["skeptic", "doubter"], "ant": ["gnostic", "devout"], "ex": "Unlike an atheist, an agnostic simply says 'I cannot know.'"}, {"w": "theist", "pos": "n.", "roots": "THE + IST", "mean": "One who believes in the existence of God", "syn": ["believer", "deist"], "ant": ["atheist"], "ex": "A monotheist is a theist who worships one God."}, {"w": "iconoclast", "pos": "n.", "roots": "ICON + CLAST", "mean": "One who attacks cherished beliefs or traditions", "syn": ["rebel", "nonconformist"], "ant": ["conformist", "traditionalist"], "ex": "The young reformer was labeled an iconoclast by elders."}, {"w": "omnipotent", "pos": "adj.", "roots": "OMNI + POT (power)", "mean": "Having unlimited power; almighty", "syn": ["almighty", "supreme"], "ant": ["impotent", "powerless"], "ex": "Devotees describe God as omnipotent."}, {"w": "omniscient", "pos": "adj.", "roots": "OMNI + SCI (know)", "mean": "Knowing everything", "syn": ["all-knowing", "wise"], "ant": ["ignorant", "unaware"], "ex": "A third-person omniscient narrator sees every character's mind."}, {"w": "omnipresent", "pos": "adj.", "roots": "OMNI + PRESENT", "mean": "Present everywhere at the same time", "syn": ["ubiquitous", "pervasive"], "ant": ["rare", "scarce"], "ex": "Smartphones have become omnipresent in daily life."}, {"w": "autocracy", "pos": "n.", "roots": "AUTO + CRACY", "mean": "Government ruled by one person with absolute power", "syn": ["dictatorship", "tyranny"], "ant": ["democracy"], "ex": "The constitution replaced autocracy with elected rule."}, {"w": "plutocracy", "pos": "n.", "roots": "PLUT + CRACY", "mean": "Government controlled by the wealthy class", "syn": ["oligarchy"], "ant": ["democracy"], "ex": "Critics warned the city was sliding into plutocracy."}], "yesno": [{"q": "Does an agnostic firmly claim that God definitely does not exist?", "ans": false, "exp": "No — that's an atheist; an agnostic says it's unknown/unknowable."}, {"q": "Does 'omniscient' mean all-powerful?", "ans": false, "exp": "No — sci = know (all-knowing). All-powerful is omnipotent."}, {"q": "Is a 'plutocracy' ruled by the wealthy?", "ans": true, "exp": "Yes — plut = wealth, cracy = rule."}, {"q": "Does an iconoclast challenge traditional beliefs?", "ans": true, "exp": "Yes — literally 'image-breaker'."}, {"q": "Is 'ubiquitous' a synonym of 'omnipresent'?", "ans": true, "exp": "Yes — both mean present everywhere."}], "recall": [{"clue": "OMNI + SCI → All-knowing", "ans": "omniscient"}, {"clue": "PLUT + CRACY → Rule by the wealthy", "ans": "plutocracy"}, {"clue": "ICON + CLAST → Breaker of traditions", "ans": "iconoclast"}, {"clue": "A + GNOS → Unsure if God exists", "ans": "agnostic"}], "mcq": [{"q": "One who is present everywhere (OWS):", "opts": ["Omnipotent", "Omniscient", "Omnipresent", "Autocrat"], "ans": 2}, {"q": "Government by one absolute ruler:", "opts": ["Plutocracy", "Autocracy", "Democracy", "Theocracy"], "ans": 1}, {"q": "Choose the SYNONYM of 'iconoclast':", "opts": ["Conformist", "Traditionalist", "Nonconformist", "Believer"], "ans": 2}]}, {"id": "s6", "num": 6, "title": "Mind, Sound & Sleep", "subtitle": "Feeling, belief & sensory words repeatedly asked in SSC", "roots": [{"root": "PATH", "origin": "Greek", "meaning": "Feeling / suffering"}, {"root": "CRED", "origin": "Latin", "meaning": "Believe / trust"}, {"root": "SOMN / AMBU", "origin": "Latin", "meaning": "Sleep / walk"}, {"root": "EU", "origin": "Greek", "meaning": "Good / pleasant"}, {"root": "CACO", "origin": "Greek", "meaning": "Bad / harsh"}, {"root": "PHON", "origin": "Greek", "meaning": "Sound"}], "words": [{"w": "apathy", "pos": "n.", "roots": "A + PATH", "mean": "Lack of interest, emotion or concern", "syn": ["indifference", "detachment"], "ant": ["empathy", "enthusiasm"], "ex": "Voter apathy led to a record low turnout."}, {"w": "empathy", "pos": "n.", "roots": "EM (in) + PATH", "mean": "Ability to understand & share another's feelings", "syn": ["compassion", "understanding"], "ant": ["apathy", "callousness"], "ex": "Good teachers lead with both discipline and empathy."}, {"w": "antipathy", "pos": "n.", "roots": "ANTI + PATH", "mean": "Deep-seated dislike or hostility", "syn": ["hostility", "aversion"], "ant": ["affinity", "sympathy"], "ex": "There was strong antipathy between the two rival teams."}, {"w": "credulous", "pos": "adj.", "roots": "CRED + ULOUS", "mean": "Too ready to believe things; gullible", "syn": ["gullible", "naive"], "ant": ["incredulous", "skeptical"], "ex": "The scam targeted credulous buyers with fake promises."}, {"w": "incredulous", "pos": "adj.", "roots": "IN + CRED", "mean": "Unwilling or unable to believe something", "syn": ["skeptical", "disbelieving"], "ant": ["credulous", "gullible"], "ex": "She gave an incredulous stare when he said he skipped revision."}, {"w": "somnambulist", "pos": "n.", "roots": "SOMN + AMBU", "mean": "A person who walks in their sleep", "syn": ["sleepwalker"], "ant": [], "ex": "The locked balcony kept the somnambulist safe at night."}, {"w": "insomnia", "pos": "n.", "roots": "IN + SOMN", "mean": "Habitual inability to sleep", "syn": ["sleeplessness"], "ant": ["somnolence"], "ex": "Late-night caffeine triggered severe insomnia before mocks."}, {"w": "euphemism", "pos": "n.", "roots": "EU + PHEM (speak)", "mean": "Mild/pleasant expression replacing a harsh one", "syn": ["understatement"], "ant": ["dysphemism", "bluntness"], "ex": "'Passed away' is a euphemism for 'died.'"}, {"w": "cacophony", "pos": "n.", "roots": "CACO + PHON", "mean": "Harsh, discordant mixture of sounds", "syn": ["din", "racket"], "ant": ["euphony", "harmony"], "ex": "The traffic jam erupted into a cacophony of horns."}], "yesno": [{"q": "Is a 'credulous' person deeply skeptical of everything?", "ans": false, "exp": "No — credulous = gullible (opposite of incredulous)."}, {"q": "Does 'cacophony' refer to sweet, harmonious music?", "ans": false, "exp": "No — caco = bad, phon = sound (harsh noise)."}, {"q": "Does a somnambulist walk during sleep?", "ans": true, "exp": "Yes — somn (sleep) + ambu (walk)."}, {"q": "Is 'passed away' an example of a euphemism?", "ans": true, "exp": "Yes — eu = good/mild speaking."}, {"q": "Does 'apathy' mean total indifference or lack of feeling?", "ans": true, "exp": "Yes — a (without) + path (feeling)."}], "recall": [{"clue": "CACO + PHON → Harsh discordant noise", "ans": "cacophony"}, {"clue": "SOMN + AMBU → One who walks in sleep", "ans": "somnambulist"}, {"clue": "EU + PHEM → Mild term for a harsh reality", "ans": "euphemism"}, {"clue": "ANTI + PATH → Deep-seated dislike", "ans": "antipathy"}], "mcq": [{"q": "Choose the ANTONYM of 'credulous':", "opts": ["Gullible", "Naive", "Incredulous", "Trusting"], "ans": 2}, {"q": "Choose the SYNONYM of 'apathy':", "opts": ["Indifference", "Empathy", "Passion", "Antipathy"], "ans": 0}, {"q": "Harsh mixture of unpleasant sounds:", "opts": ["Euphony", "Euphemism", "Cacophony", "Symphony"], "ans": 2}]}, {"id": "s7", "num": 7, "title": "Killing, Death & Afterlife", "subtitle": "Most-repeated SSC CGL One-Word Substitution (-CIDE) pack", "roots": [{"root": "CIDE", "origin": "Latin", "meaning": "Killing / killer"}, {"root": "MORT", "origin": "Latin", "meaning": "Death"}, {"root": "REG / FRAT / PAT", "origin": "Latin", "meaning": "King / brother / father"}, {"root": "UXOR / MATR", "origin": "Latin", "meaning": "Wife / mother"}, {"root": "POST", "origin": "Latin", "meaning": "After"}], "words": [{"w": "regicide", "pos": "n.", "roots": "REG + CIDE", "mean": "Killing of a king or monarch", "syn": ["assassination"], "ant": [], "ex": "The rebels were executed for plotting regicide."}, {"w": "genocide", "pos": "n.", "roots": "GENO + CIDE", "mean": "Deliberate killing of a large ethnic/national group", "syn": ["massacre", "extermination"], "ant": [], "ex": "International law treats genocide as a grave crime."}, {"w": "homicide", "pos": "n.", "roots": "HOMI + CIDE", "mean": "Killing of one human being by another", "syn": ["manslaughter", "murder"], "ant": [], "ex": "Police opened a homicide investigation immediately."}, {"w": "patricide", "pos": "n.", "roots": "PATR + CIDE", "mean": "Killing of one's own father", "syn": [], "ant": [], "ex": "Think 'paternal' — patricide is killing one's father."}, {"w": "matricide", "pos": "n.", "roots": "MATR + CIDE", "mean": "Killing of one's own mother", "syn": [], "ant": [], "ex": "Think 'maternal' — matricide is killing one's mother."}, {"w": "fratricide", "pos": "n.", "roots": "FRATR + CIDE", "mean": "Killing of one's own brother or sister", "syn": [], "ant": [], "ex": "Civil wars are often described as tragic fratricide."}, {"w": "uxoricide", "pos": "n.", "roots": "UXOR + CIDE", "mean": "Killing of one's own wife", "syn": [], "ant": [], "ex": "SSC loves this tricky Latin root: uxor = wife."}, {"w": "posthumous", "pos": "adj.", "roots": "POST + HUM (earth)", "mean": "Happening or awarded after a person's death", "syn": ["after-death"], "ant": ["living"], "ex": "The brave soldier received a posthumous gallantry award."}], "yesno": [{"q": "Does 'regicide' mean killing a king?", "ans": true, "exp": "Yes — reg (royal/king) + cide (kill)."}, {"q": "Is 'uxoricide' the killing of one's brother?", "ans": false, "exp": "No — uxor = wife; brother is fratricide."}, {"q": "Is a posthumous award given while the person is still alive?", "ans": false, "exp": "No — post = after death."}, {"q": "Does 'fratricide' link to the word 'fraternity' (brotherhood)?", "ans": true, "exp": "Yes — both come from Latin frater (brother)."}, {"q": "Does 'genocide' refer to destroying a whole ethnic or national group?", "ans": true, "exp": "Yes — geno (race/kind) + cide (kill)."}], "recall": [{"clue": "REG + CIDE → Killing of a king", "ans": "regicide"}, {"clue": "UXOR + CIDE → Killing of one's wife", "ans": "uxoricide"}, {"clue": "FRATR + CIDE → Killing of one's brother", "ans": "fratricide"}, {"clue": "POST + HUM → Awarded after death", "ans": "posthumous"}], "mcq": [{"q": "Killing of one's own father (OWS):", "opts": ["Matricide", "Patricide", "Fratricide", "Regicide"], "ans": 1}, {"q": "Awarded after a person's death:", "opts": ["Posthumous", "Mortal", "Homicide", "Postscript"], "ans": 0}, {"q": "Killing of a whole race/community:", "opts": ["Homicide", "Uxoricide", "Genocide", "Fratricide"], "ans": 2}]}, {"id": "s8", "num": 8, "title": "Fears & Manias", "subtitle": "PHOBIA (intense fear) & MANIA (obsession) exam staples", "roots": [{"root": "PHOBIA", "origin": "Greek", "meaning": "Extreme fear"}, {"root": "MANIA", "origin": "Greek", "meaning": "Obsession / craze"}, {"root": "CLAUSTRO / ACRO", "origin": "Latin/Greek", "meaning": "Closed / height"}, {"root": "PYRO / KLEPTO", "origin": "Greek", "meaning": "Fire / steal"}, {"root": "XENO / HYDRO", "origin": "Greek", "meaning": "Foreigner / water"}], "words": [{"w": "claustrophobia", "pos": "n.", "roots": "CLAUSTRO + PHOBIA", "mean": "Extreme fear of small or enclosed spaces", "syn": [], "ant": ["agoraphobia"], "ex": "He avoided crowded elevators due to claustrophobia."}, {"w": "acrophobia", "pos": "n.", "roots": "ACRO + PHOBIA", "mean": "Extreme fear of heights", "syn": [], "ant": [], "ex": "Remember 'acrobat' — acrophobia is fear of heights."}, {"w": "xenophobia", "pos": "n.", "roots": "XENO + PHOBIA", "mean": "Fear or hatred of strangers or foreigners", "syn": ["bigotry", "prejudice"], "ant": ["tolerance"], "ex": "Trade and travel help reduce xenophobia."}, {"w": "hydrophobia", "pos": "n.", "roots": "HYDRO + PHOBIA", "mean": "Extreme fear of water (also a sign of rabies)", "syn": ["aquaphobia"], "ant": [], "ex": "Hydrophobia is commonly tested in both English & Bio."}, {"w": "kleptomania", "pos": "n.", "roots": "KLEPTO + MANIA", "mean": "Compulsive urge to steal without needing the item", "syn": [], "ant": [], "ex": "The wealthy collector suffered from kleptomania."}, {"w": "pyromania", "pos": "n.", "roots": "PYRO + MANIA", "mean": "Obsessive urge to start fires", "syn": [], "ant": [], "ex": "Pyro means fire — just like pyrotechnics (fireworks)."}, {"w": "bibliomania", "pos": "n.", "roots": "BIBLIO + MANIA", "mean": "Obsessive passion for collecting books", "syn": [], "ant": [], "ex": "His tiny room was packed because of his bibliomania."}, {"w": "megalomania", "pos": "n.", "roots": "MEGA + MANIA", "mean": "Delusion/obsession with one's own power or greatness", "syn": ["egomania"], "ant": ["humility"], "ex": "Absolute power fueled the dictator's megalomania."}], "yesno": [{"q": "Is acrophobia the fear of water?", "ans": false, "exp": "No — acro = height; water is hydrophobia."}, {"q": "Does a kleptomaniac have an obsessive urge to steal?", "ans": true, "exp": "Yes — klepto = steal."}, {"q": "Does 'pyromania' involve fire?", "ans": true, "exp": "Yes — pyro = fire."}, {"q": "Is claustrophobia fear of open spaces?", "ans": false, "exp": "No — claustro = enclosed/small spaces (open spaces is agoraphobia)."}, {"q": "Does 'xenophobia' mean fear of foreigners or strangers?", "ans": true, "exp": "Yes — xeno = stranger/foreigner."}], "recall": [{"clue": "ACRO + PHOBIA → Fear of heights", "ans": "acrophobia"}, {"clue": "KLEPTO + MANIA → Obsessive urge to steal", "ans": "kleptomania"}, {"clue": "PYRO + MANIA → Obsessive urge to set fires", "ans": "pyromania"}, {"clue": "XENO + PHOBIA → Fear of foreigners", "ans": "xenophobia"}], "mcq": [{"q": "Fear of enclosed spaces (OWS):", "opts": ["Acrophobia", "Claustrophobia", "Hydrophobia", "Xenophobia"], "ans": 1}, {"q": "Obsession with collecting books:", "opts": ["Bibliomania", "Pyromania", "Kleptomania", "Megalomania"], "ans": 0}, {"q": "Fear of water:", "opts": ["Xenophobia", "Acrophobia", "Hydrophobia", "Claustrophobia"], "ans": 2}]}, {"id": "s9", "num": 9, "title": "Law, War & Peace", "subtitle": "Legal & conflict vocabulary frequently tested in Cloze & OWS", "roots": [{"root": "BELL", "origin": "Latin", "meaning": "War"}, {"root": "PAC", "origin": "Latin", "meaning": "Peace"}, {"root": "JUR / LEG", "origin": "Latin", "meaning": "Law / right"}, {"root": "PER + JUR", "origin": "Latin", "meaning": "False oath"}, {"root": "AMNEST", "origin": "Greek", "meaning": "Forgetfulness / pardon"}], "words": [{"w": "bellicose", "pos": "adj.", "roots": "BELL + OSE", "mean": "Eager to fight; aggressively warlike", "syn": ["aggressive", "pugnacious"], "ant": ["pacifist", "peaceful"], "ex": "The bellicose speech escalated border tensions."}, {"w": "belligerent", "pos": "adj.", "roots": "BELL + GER (wage)", "mean": "Hostile and aggressive; engaged in war", "syn": ["hostile", "combative"], "ant": ["peaceable", "amicable"], "ex": "The belligerent customer argued with every clerk."}, {"w": "pacifist", "pos": "n.", "roots": "PAC + IFY + IST", "mean": "One who believes war & violence are unjustifiable", "syn": ["peacemaker", "dove"], "ant": ["warmonger", "bellicose"], "ex": "Mahatma Gandhi is admired globally as a pacifist."}, {"w": "armistice", "pos": "n.", "roots": "ARM + STICE (stop)", "mean": "Formal agreement to stop fighting; truce", "syn": ["truce", "ceasefire"], "ant": ["war", "hostility"], "ex": "Both nations signed an armistice to halt the conflict."}, {"w": "amnesty", "pos": "n.", "roots": "A + MNES (memory)", "mean": "Official pardon for political offenses", "syn": ["pardon", "reprieve"], "ant": ["punishment", "conviction"], "ex": "The government granted general amnesty to minor offenders."}, {"w": "perjury", "pos": "n.", "roots": "PER + JUR", "mean": "Lying willfully under oath in a court of law", "syn": ["falsehood", "deceit"], "ant": ["truthfulness"], "ex": "The witness was charged with perjury for lying under oath."}, {"w": "jurisprudence", "pos": "n.", "roots": "JUR + PRUDENCE", "mean": "The theory, science or philosophy of law", "syn": ["legal theory"], "ant": [], "ex": "Law students study jurisprudence in their first year."}, {"w": "litigation", "pos": "n.", "roots": "LITIG (dispute)", "mean": "The process of taking legal action in court", "syn": ["lawsuit", "prosecution"], "ant": ["settlement"], "ex": "Mediation helped both firms avoid costly litigation."}], "yesno": [{"q": "Is a 'pacifist' eager to start wars?", "ans": false, "exp": "No — pac = peace; pacifists oppose violence."}, {"q": "Does 'perjury' mean telling a lie under oath in court?", "ans": true, "exp": "Yes — per (false) + jur (law/oath)."}, {"q": "Is an 'armistice' a temporary ceasefire or truce?", "ans": true, "exp": "Yes — arms + stice (stand still)."}, {"q": "Is 'bellicose' a synonym of 'peaceful'?", "ans": false, "exp": "No — bell = war; bellicose means warlike."}, {"q": "Does 'amnesty' mean an official pardon?", "ans": true, "exp": "Yes — literally 'forgetting' the offense."}], "recall": [{"clue": "PER + JUR → Lying under oath in court", "ans": "perjury"}, {"clue": "BELL + OSE → Warlike and eager to fight", "ans": "bellicose"}, {"clue": "A + MNES → Official pardon for offenses", "ans": "amnesty"}, {"clue": "ARM + STICE → Formal ceasefire / truce", "ans": "armistice"}], "mcq": [{"q": "Official pardon granted to political offenders:", "opts": ["Perjury", "Amnesty", "Armistice", "Litigation"], "ans": 1}, {"q": "Choose the ANTONYM of 'belligerent':", "opts": ["Hostile", "Bellicose", "Amicable", "Combative"], "ans": 2}, {"q": "The science or philosophy of law:", "opts": ["Jurisprudence", "Litigation", "Amnesty", "Armistice"], "ans": 0}]}, {"id": "s10", "num": 10, "title": "Books, Writing & Study", "subtitle": "High-scoring GRAPH / BIBLIO / SCRIP roots", "roots": [{"root": "BIBLIO", "origin": "Greek", "meaning": "Book"}, {"root": "GRAPH", "origin": "Greek", "meaning": "Write / draw"}, {"root": "CALLI / CACO", "origin": "Greek", "meaning": "Beautiful / bad"}, {"root": "MANU + SCRIP", "origin": "Latin", "meaning": "Hand + write"}, {"root": "LEX", "origin": "Greek", "meaning": "Word"}], "words": [{"w": "bibliophile", "pos": "n.", "roots": "BIBLIO + PHIL", "mean": "A person who loves or collects books", "syn": ["book-lover"], "ant": ["bibliophobe"], "ex": "Every bibliophile has a stack of unread books."}, {"w": "calligraphy", "pos": "n.", "roots": "CALLI + GRAPH", "mean": "Art of beautiful decorative handwriting", "syn": ["penmanship"], "ant": ["cacography"], "ex": "She won first prize for her neat calligraphy."}, {"w": "cacography", "pos": "n.", "roots": "CACO + GRAPH", "mean": "Bad or illegible handwriting / spelling", "syn": ["scrawl"], "ant": ["calligraphy"], "ex": "The pharmacist struggled with the doctor's cacography."}, {"w": "biography", "pos": "n.", "roots": "BIO + GRAPH", "mean": "Account of a person's life written by someone else", "syn": ["life story"], "ant": [], "ex": "He read a detailed biography of APJ Abdul Kalam."}, {"w": "autobiography", "pos": "n.", "roots": "AUTO + BIO + GRAPH", "mean": "Account of a person's life written by themselves", "syn": ["memoir"], "ant": [], "ex": "'Wings of Fire' is an inspiring autobiography."}, {"w": "lexicon", "pos": "n.", "roots": "LEX + ICON", "mean": "Dictionary or vocabulary of a language/subject", "syn": ["dictionary", "glossary"], "ant": [], "ex": "A lexicographer is a person who compiles a lexicon."}, {"w": "manuscript", "pos": "n.", "roots": "MANU + SCRIPT", "mean": "A book or document written by hand (or unpublished draft)", "syn": ["draft", "text"], "ant": [], "ex": "The ancient palm-leaf manuscript was preserved in a museum."}, {"w": "plagiarism", "pos": "n.", "roots": "PLAGI (kidnap)", "mean": "Stealing another writer's work/ideas as one's own", "syn": ["piracy", "copying"], "ant": ["originality"], "ex": "Strict software caught plagiarism in the thesis."}], "yesno": [{"q": "Is 'cacography' beautiful artistic handwriting?", "ans": false, "exp": "No — caco = bad; beautiful handwriting is calligraphy."}, {"q": "Does a 'bibliophile' love books?", "ans": true, "exp": "Yes — biblio (book) + phil (love)."}, {"q": "Is an 'autobiography' written by someone else?", "ans": false, "exp": "No — auto = self."}, {"q": "Does 'manuscript' literally mean handwritten?", "ans": true, "exp": "Yes — manu (hand) + script (written)."}, {"q": "Is 'plagiarism' passing off someone else's work as your own?", "ans": true, "exp": "Yes — a classic SSC CGL OWS question."}], "recall": [{"clue": "CALLI + GRAPH → Beautiful handwriting", "ans": "calligraphy"}, {"clue": "BIBLIO + PHIL → Lover of books", "ans": "bibliophile"}, {"clue": "MANU + SCRIPT → Document written by hand", "ans": "manuscript"}, {"clue": "CACO + GRAPH → Bad handwriting", "ans": "cacography"}], "mcq": [{"q": "Practice of stealing others' literary ideas (OWS):", "opts": ["Lexicon", "Plagiarism", "Calligraphy", "Manuscript"], "ans": 1}, {"q": "Choose the ANTONYM of 'calligraphy':", "opts": ["Penmanship", "Autobiography", "Cacography", "Biography"], "ans": 2}, {"q": "One who compiles a dictionary is a:", "opts": ["Lexicographer", "Bibliophile", "Calligrapher", "Plagiarist"], "ans": 0}]}, {"id": "s11", "num": 11, "title": "Good vs Bad Prefixes", "subtitle": "Instant polarity decoders: BEN / EU vs MAL / DYS", "roots": [{"root": "BEN", "origin": "Latin", "meaning": "Good / well"}, {"root": "MAL", "origin": "Latin", "meaning": "Bad / evil"}, {"root": "EU", "origin": "Greek", "meaning": "Good / praise"}, {"root": "DYS", "origin": "Greek", "meaning": "Bad / faulty"}], "words": [{"w": "benevolent", "pos": "adj.", "roots": "BEN + VOL (wish)", "mean": "Kind, generous and well-meaning", "syn": ["kind", "charitable"], "ant": ["malevolent", "cruel"], "ex": "The benevolent donor paid for every child's textbooks."}, {"w": "malevolent", "pos": "adj.", "roots": "MAL + VOL (wish)", "mean": "Wishing evil or harm to others", "syn": ["malicious", "spiteful"], "ant": ["benevolent", "kind"], "ex": "The villain shot a malevolent glare across the hall."}, {"w": "benefactor", "pos": "n.", "roots": "BEN + FAC (do)", "mean": "One who gives money or help to a good cause", "syn": ["patron", "donor"], "ant": ["malefactor"], "ex": "An anonymous benefactor funded the rural library."}, {"w": "malefactor", "pos": "n.", "roots": "MAL + FAC (do)", "mean": "A person who commits a crime or wrongdoing", "syn": ["wrongdoer", "villain"], "ant": ["benefactor"], "ex": "The court sentenced the malefactor to five years."}, {"w": "benign", "pos": "adj.", "roots": "BEN + GN (born)", "mean": "Gentle, kind; medically non-cancerous/harmless", "syn": ["harmless", "gentle"], "ant": ["malignant", "harmful"], "ex": "Thankfully, the lab confirmed the tumor was benign."}, {"w": "malignant", "pos": "adj.", "roots": "MAL + GN", "mean": "Evil in nature; medically cancerous/dangerous", "syn": ["harmful", "lethal"], "ant": ["benign", "harmless"], "ex": "Early detection helps treat malignant growths."}, {"w": "eulogy", "pos": "n.", "roots": "EU + LOG (speak)", "mean": "Speech of high praise, often at a funeral", "syn": ["tribute", "encomium"], "ant": ["criticism", "tirade"], "ex": "His mentor delivered a moving eulogy."}, {"w": "dystopia", "pos": "n.", "roots": "DYS + TOP (place)", "mean": "Imagined state where everything is unjust or miserable", "syn": ["nightmare state"], "ant": ["utopia"], "ex": "Many sci-fi novels warn of a surveillance dystopia."}], "yesno": [{"q": "Is a 'benign' tumor dangerous and cancerous?", "ans": false, "exp": "No — benign = harmless; malignant = cancerous."}, {"q": "Does a 'malefactor' do good deeds for charity?", "ans": false, "exp": "No — mal (bad) + fac (do) = wrongdoer."}, {"q": "Is a 'eulogy' a speech of high praise?", "ans": true, "exp": "Yes — eu (good) + log (speak)."}, {"q": "Is 'dystopia' the opposite of 'utopia'?", "ans": true, "exp": "Yes — dys = bad/faulty place."}, {"q": "Do 'benevolent' and 'malevolent' share the root 'vol' (wish)?", "ans": true, "exp": "Yes — wishing good vs wishing evil."}], "recall": [{"clue": "BEN + VOL → Wishing good / kind", "ans": "benevolent"}, {"clue": "MAL + FAC → Wrongdoer / criminal", "ans": "malefactor"}, {"clue": "EU + LOG → Speech of praise", "ans": "eulogy"}, {"clue": "DYS + TOP → Imagined miserable society", "ans": "dystopia"}], "mcq": [{"q": "Choose the ANTONYM of 'benign':", "opts": ["Gentle", "Harmless", "Malignant", "Benevolent"], "ans": 2}, {"q": "A speech of high praise for someone:", "opts": ["Eulogy", "Dystopia", "Malefactor", "Tirade"], "ans": 0}, {"q": "One who wishes evil to others:", "opts": ["Benevolent", "Benefactor", "Malevolent", "Benign"], "ans": 2}]}, {"id": "s12", "num": 12, "title": "Sight, Speech & Action Traps", "subtitle": "High-frequency SPEC / DICT / PAN roots in SSC Tier-1/2", "roots": [{"root": "SPEC / SPECT", "origin": "Latin", "meaning": "Look / see"}, {"root": "DICT", "origin": "Latin", "meaning": "Say / speak"}, {"root": "TRACT", "origin": "Latin", "meaning": "Pull / draw"}, {"root": "PAN", "origin": "Greek", "meaning": "All / every"}], "words": [{"w": "introspect", "pos": "v.", "roots": "INTRO + SPECT", "mean": "Examine one's own thoughts and feelings", "syn": ["reflect", "self-examine"], "ant": [], "ex": "After a poor mock score, introspect before changing books."}, {"w": "retrospect", "pos": "n.", "roots": "RETRO + SPECT", "mean": "Looking back at past events or situations", "syn": ["hindsight", "review"], "ant": ["foresight"], "ex": "In retrospect, daily calculation drills saved huge time."}, {"w": "circumspect", "pos": "adj.", "roots": "CIRCUM + SPECT", "mean": "Cautious & careful; looking all around before acting", "syn": ["cautious", "prudent"], "ant": ["reckless", "rash"], "ex": "Be circumspect with wild guesses because of negative marking."}, {"w": "contradict", "pos": "v.", "roots": "CONTRA + DICT", "mean": "Deny the truth of a statement; say the opposite", "syn": ["oppose", "refute"], "ant": ["confirm", "agree"], "ex": "The new data seemed to contradict his earlier claim."}, {"w": "predict", "pos": "v.", "roots": "PRE + DICT", "mean": "Say what will happen in the future", "syn": ["forecast", "prophesy"], "ant": [], "ex": "Experts tried to predict the Tier-1 cut-off trend."}, {"w": "retract", "pos": "v.", "roots": "RE + TRACT", "mean": "Pull back or withdraw a statement/promise", "syn": ["withdraw", "recant"], "ant": ["affirm", "maintain"], "ex": "The newspaper had to retract the inaccurate report."}, {"w": "panacea", "pos": "n.", "roots": "PAN + ACEA (cure)", "mean": "A cure-all remedy for every disease or problem", "syn": ["cure-all", "elixir"], "ant": [], "ex": "There is no single panacea for weak fundamentals."}, {"w": "pandemonium", "pos": "n.", "roots": "PAN + DEMON", "mean": "Wild, noisy uproar and total chaos", "syn": ["chaos", "uproar"], "ant": ["order", "calm"], "ex": "Pandemonium broke out when the results crashed the server."}], "yesno": [{"q": "Is a 'circumspect' person reckless and careless?", "ans": false, "exp": "No — circum (around) + spect (look) = cautious."}, {"q": "Does 'panacea' mean a cure for all diseases or problems?", "ans": true, "exp": "Yes — pan (all) + acea (remedy)."}, {"q": "Does 'retract' mean to withdraw or pull back a statement?", "ans": true, "exp": "Yes — re (back) + tract (pull)."}, {"q": "Does 'retrospect' mean predicting the future?", "ans": false, "exp": "No — retro = backward (looking back)."}, {"q": "Does 'pandemonium' mean calm silence and order?", "ans": false, "exp": "No — it means wild chaos ('all demons')."}], "recall": [{"clue": "CIRCUM + SPECT → Cautious; looks around", "ans": "circumspect"}, {"clue": "PAN + ACEA → Cure for all ills", "ans": "panacea"}, {"clue": "RE + TRACT → Pull back / withdraw a claim", "ans": "retract"}, {"clue": "PAN + DEMON → Wild chaos and uproar", "ans": "pandemonium"}], "mcq": [{"q": "A remedy for all diseases (OWS):", "opts": ["Pandemonium", "Panacea", "Retrospect", "Perjury"], "ans": 1}, {"q": "Choose the ANTONYM of 'circumspect':", "opts": ["Prudent", "Cautious", "Reckless", "Careful"], "ans": 2}, {"q": "To withdraw a previous statement:", "opts": ["Predict", "Contradict", "Retract", "Introspect"], "ans": 2}]}, {"id": "s13", "num": 13, "title": "Science, Earth & Measure", "subtitle": "High-yield GK + English overlap roots (GEO / METR / BIO)", "roots": [{"root": "GEO / SEISM", "origin": "Greek", "meaning": "Earth / earthquake"}, {"root": "THERM / BARO", "origin": "Greek", "meaning": "Heat / pressure"}, {"root": "METR", "origin": "Greek", "meaning": "Measure"}, {"root": "SYM + BIO", "origin": "Greek", "meaning": "Together + life"}, {"root": "PHOTO", "origin": "Greek", "meaning": "Light"}], "words": [{"w": "seismograph", "pos": "n.", "roots": "SEISM + GRAPH", "mean": "Instrument that records earthquake waves", "syn": ["tremor recorder"], "ant": [], "ex": "The seismograph registered a 5.2 magnitude tremor."}, {"w": "barometer", "pos": "n.", "roots": "BARO + METER", "mean": "Instrument measuring atmospheric pressure", "syn": ["pressure gauge"], "ant": [], "ex": "A falling barometer often signals a storm."}, {"w": "thermometer", "pos": "n.", "roots": "THERM + METER", "mean": "Instrument measuring temperature", "syn": ["heat gauge"], "ant": [], "ex": "Clinical thermometers measure body temperature accurately."}, {"w": "symbiosis", "pos": "n.", "roots": "SYM + BIO", "mean": "Mutually beneficial living together of two organisms", "syn": ["mutualism", "cooperation"], "ant": ["parasitism"], "ex": "Lichens are a classic example of symbiosis."}, {"w": "biodiversity", "pos": "n.", "roots": "BIO + DIVERSE", "mean": "Variety of plant & animal life in a habitat", "syn": ["ecological variety"], "ant": ["monoculture"], "ex": "The Western Ghats are rich in biodiversity."}, {"w": "photosynthesis", "pos": "n.", "roots": "PHOTO + SYNTHESIS", "mean": "Process by which green plants make food using light", "syn": [], "ant": [], "ex": "Chlorophyll traps sunlight for photosynthesis."}, {"w": "metrology", "pos": "n.", "roots": "METR + LOGY", "mean": "The scientific study of measurement", "syn": ["measurement science"], "ant": [], "ex": "Don't confuse metrology (measuring) with meteorology (weather)."}, {"w": "geology", "pos": "n.", "roots": "GEO + LOGY", "mean": "Study of Earth's physical structure, rocks & history", "syn": ["earth science"], "ant": [], "ex": "Geology explains how Himalayan fold mountains formed."}], "yesno": [{"q": "Does a barometer measure temperature?", "ans": false, "exp": "No — baro = atmospheric pressure; temperature is thermometer."}, {"q": "Does 'seismograph' record earthquake vibrations?", "ans": true, "exp": "Yes — seism = shake/earthquake."}, {"q": "Is 'metrology' the study of weather?", "ans": false, "exp": "No — metrology = measurement; meteorology = weather."}, {"q": "Does 'symbiosis' mean living together for mutual benefit?", "ans": true, "exp": "Yes — sym (together) + bio (life)."}, {"q": "Does 'photo-' in photosynthesis mean light?", "ans": true, "exp": "Yes — Greek photos = light."}], "recall": [{"clue": "BARO + METER → Measures atmospheric pressure", "ans": "barometer"}, {"clue": "SEISM + GRAPH → Records earthquakes", "ans": "seismograph"}, {"clue": "SYM + BIO → Mutually beneficial coexistence", "ans": "symbiosis"}, {"clue": "METR + LOGY → Science of measurement", "ans": "metrology"}], "mcq": [{"q": "Instrument to measure atmospheric pressure:", "opts": ["Thermometer", "Barometer", "Seismograph", "Hygrometer"], "ans": 1}, {"q": "The scientific study of measurement is:", "opts": ["Meteorology", "Geology", "Metrology", "Symbiosis"], "ans": 2}, {"q": "Which root means 'together' in symbiosis?", "opts": ["Bio", "Sym", "Geo", "Photo"], "ans": 1}]}, {"id": "s14", "num": 14, "title": "Government, Power & Rule", "subtitle": "Polity + English OWS booster (-CRACY / -ARCHY)", "roots": [{"root": "DEM", "origin": "Greek", "meaning": "People"}, {"root": "OLIG", "origin": "Greek", "meaning": "Few"}, {"root": "THEO", "origin": "Greek", "meaning": "God / religion"}, {"root": "AN + ARCH", "origin": "Greek", "meaning": "Without + rule"}, {"root": "BUREAU", "origin": "French", "meaning": "Desk / office"}], "words": [{"w": "democracy", "pos": "n.", "roots": "DEM + CRACY", "mean": "Government by the people through elected reps", "syn": ["republic", "self-rule"], "ant": ["autocracy", "tyranny"], "ex": "Universal adult franchise anchors Indian democracy."}, {"w": "oligarchy", "pos": "n.", "roots": "OLIG + ARCHY", "mean": "Government controlled by a small group of people", "syn": ["junta", "clique"], "ant": ["democracy"], "ex": "Wealthy merchants ruled the city-state as an oligarchy."}, {"w": "theocracy", "pos": "n.", "roots": "THEO + CRACY", "mean": "Government ruled by priests in the name of God", "syn": ["religious state"], "ant": ["secular state"], "ex": "A secular nation rejects theocracy."}, {"w": "anarchy", "pos": "n.", "roots": "AN + ARCHY", "mean": "Absence of government; lawless disorder", "syn": ["chaos", "lawlessness"], "ant": ["order", "governance"], "ex": "The collapse of authority plunged the province into anarchy."}, {"w": "bureaucracy", "pos": "n.", "roots": "BUREAU + CRACY", "mean": "Administration run by appointed officials/civil servants", "syn": ["civil service", "officialdom"], "ant": [], "ex": "SSC CGL recruits officers into India's central bureaucracy."}, {"w": "hegemony", "pos": "n.", "roots": "HEGEM (leader)", "mean": "Dominant leadership or influence of one state/group", "syn": ["dominance", "supremacy"], "ant": ["subordination"], "ex": "Cultural hegemony shapes global trends."}, {"w": "tyranny", "pos": "n.", "roots": "TYRANN", "mean": "Cruel and oppressive absolute rule", "syn": ["oppression", "despotism"], "ant": ["liberty", "democracy"], "ex": "Citizens united to overthrow the king's tyranny."}, {"w": "sovereign", "pos": "adj.", "roots": "SUPER (above)", "mean": "Supreme and independent in authority", "syn": ["independent", "autonomous"], "ant": ["dependent", "subservient"], "ex": "India is a sovereign, socialist, secular, democratic republic."}], "yesno": [{"q": "Does 'oligarchy' mean rule by the people?", "ans": false, "exp": "No — olig = few; people = democracy."}, {"q": "Is 'anarchy' the complete absence of government or law?", "ans": true, "exp": "Yes — an (without) + archy (rule)."}, {"q": "Does 'theocracy' refer to rule by religious leaders?", "ans": true, "exp": "Yes — theo = God/religion."}, {"q": "Is a 'sovereign' nation controlled by a foreign power?", "ans": false, "exp": "No — sovereign means completely independent."}, {"q": "Does 'bureaucracy' refer to rule by civil service officials?", "ans": true, "exp": "Yes — literally 'desk rule'."}], "recall": [{"clue": "OLIG + ARCHY → Rule by a small group", "ans": "oligarchy"}, {"clue": "AN + ARCHY → Absence of government / lawlessness", "ans": "anarchy"}, {"clue": "THEO + CRACY → Rule by religious authorities", "ans": "theocracy"}, {"clue": "BUREAU + CRACY → Rule by appointed officials", "ans": "bureaucracy"}], "mcq": [{"q": "A state with no government or law (OWS):", "opts": ["Democracy", "Anarchy", "Theocracy", "Oligarchy"], "ans": 1}, {"q": "Government by a few powerful people:", "opts": ["Oligarchy", "Bureaucracy", "Democracy", "Autocracy"], "ans": 0}, {"q": "Choose the SYNONYM of 'hegemony':", "opts": ["Subordination", "Dominance", "Anarchy", "Weakness"], "ans": 1}]}, {"id": "s15", "num": 15, "title": "Character, Praise & Blame", "subtitle": "Top SSC CGL Tier-1/2 Synonym & Antonym adjectives", "roots": [{"root": "LAUD", "origin": "Latin", "meaning": "Praise"}, {"root": "CULP", "origin": "Latin", "meaning": "Blame / guilt"}, {"root": "VIND", "origin": "Latin", "meaning": "Revenge / claim"}, {"root": "PROB", "origin": "Latin", "meaning": "Honest / test"}, {"root": "SAG", "origin": "Latin", "meaning": "Wise"}], "words": [{"w": "laudable", "pos": "adj.", "roots": "LAUD + ABLE", "mean": "Deserving praise and commendation", "syn": ["praiseworthy", "admirable"], "ant": ["blameworthy", "reprehensible"], "ex": "Her daily revision consistency is truly laudable."}, {"w": "culpable", "pos": "adj.", "roots": "CULP + ABLE", "mean": "Deserving blame; guilty of a fault", "syn": ["guilty", "blameworthy"], "ant": ["innocent", "blameless"], "ex": "Negligence made the contractor culpable for the delay."}, {"w": "vindictive", "pos": "adj.", "roots": "VIND + ICTIVE", "mean": "Having a strong, unreasonable desire for revenge", "syn": ["vengeful", "spiteful"], "ant": ["forgiving", "merciful"], "ex": "A vindictive attitude harms peace of mind more than rivals."}, {"w": "probity", "pos": "n.", "roots": "PROB + ITY", "mean": "Strong moral principles; complete honesty & integrity", "syn": ["integrity", "uprightness"], "ant": ["corruption", "dishonesty"], "ex": "Civil servants are expected to act with total probity."}, {"w": "sagacious", "pos": "adj.", "roots": "SAG + ACIOUS", "mean": "Showing keen mental discernment and wisdom", "syn": ["wise", "astute"], "ant": ["foolish", "naive"], "ex": "The sagacious mentor advised focusing on weak areas first."}, {"w": "magnanimous", "pos": "adj.", "roots": "MAGN + ANIM (soul)", "mean": "Generous and forgiving, especially toward a rival", "syn": ["noble", "generous"], "ant": ["petty", "vindictive"], "ex": "The winner was magnanimous in praising his opponent."}, {"w": "adamant", "pos": "adj.", "roots": "A + DAM (subdue)", "mean": "Refusing to be persuaded or change one's mind", "syn": ["unyielding", "stubborn"], "ant": ["flexible", "yielding"], "ex": "She was adamant about clearing Tier-1 on her first attempt."}, {"w": "resilient", "pos": "adj.", "roots": "RE + SAL (leap)", "mean": "Able to recover quickly from setbacks or tough times", "syn": ["adaptable", "tough"], "ant": ["fragile", "brittle"], "ex": "Resilient aspirants bounce back immediately after a low mock."}], "yesno": [{"q": "Is a 'culpable' person completely innocent of blame?", "ans": false, "exp": "No — culp = blame/guilt (as in culprit)."}, {"q": "Does 'laudable' mean deserving praise?", "ans": true, "exp": "Yes — laud = praise (as in applaud)."}, {"q": "Is a 'magnanimous' leader petty and vengeful?", "ans": false, "exp": "No — magn (great) + anim (soul) = noble and forgiving."}, {"q": "Does 'sagacious' describe a wise, sharp thinker?", "ans": true, "exp": "Yes — think 'sage'."}, {"q": "Does 'probity' mean honesty and integrity?", "ans": true, "exp": "Yes — a classic Tier-2 synonym."}], "recall": [{"clue": "LAUD + ABLE → Deserving praise", "ans": "laudable"}, {"clue": "CULP + ABLE → Deserving blame / guilty", "ans": "culpable"}, {"clue": "MAGN + ANIM → Great-souled & forgiving", "ans": "magnanimous"}, {"clue": "SAG + ACIOUS → Wise and astute", "ans": "sagacious"}], "mcq": [{"q": "Choose the ANTONYM of 'vindictive':", "opts": ["Spiteful", "Vengeful", "Forgiving", "Culpable"], "ans": 2}, {"q": "Choose the SYNONYM of 'probity':", "opts": ["Corruption", "Integrity", "Folly", "Stubbornness"], "ans": 1}, {"q": "Able to bounce back quickly from setbacks:", "opts": ["Adamant", "Culpable", "Resilient", "Vindictive"], "ans": 2}]}, {"id": "s16", "num": 16, "title": "Motion, Force & Change", "subtitle": "Core verb roots unlocking dozens of Cloze Test blanks", "roots": [{"root": "MIT / MISS", "origin": "Latin", "meaning": "Send"}, {"root": "DUC / DUCT", "origin": "Latin", "meaning": "Lead"}, {"root": "RUPT", "origin": "Latin", "meaning": "Break"}, {"root": "CED / CESS", "origin": "Latin", "meaning": "Go / yield"}, {"root": "SOLV", "origin": "Latin", "meaning": "Loosen / free"}], "words": [{"w": "emit", "pos": "v.", "roots": "E (out) + MIT", "mean": "Send out or discharge (light, gas, sound)", "syn": ["release", "discharge"], "ant": ["absorb", "retain"], "ex": "LED bulbs emit bright light using minimal power."}, {"w": "omit", "pos": "v.", "roots": "O (away) + MIT", "mean": "Leave out or exclude intentionally/accidentally", "syn": ["exclude", "skip"], "ant": ["include", "insert"], "ex": "Never omit the sign check in algebra questions."}, {"w": "deduce", "pos": "v.", "roots": "DE (down) + DUC", "mean": "Arrive at a logical conclusion by reasoning", "syn": ["infer", "conclude"], "ant": ["guess"], "ex": "From the clues, we can deduce the final answer."}, {"w": "induce", "pos": "v.", "roots": "IN + DUC", "mean": "Persuade or bring about an effect", "syn": ["cause", "persuade"], "ant": ["deter", "prevent"], "ex": "Heavy meals late at night induce sluggishness."}, {"w": "disrupt", "pos": "v.", "roots": "DIS + RUPT", "mean": "Interrupt by causing sudden trouble or disorder", "syn": ["disturb", "interrupt"], "ant": ["maintain", "organize"], "ex": "Phone notifications disrupt deep study blocks."}, {"w": "abrupt", "pos": "adj.", "roots": "AB (off) + RUPT", "mean": "Sudden and unexpected, sometimes curt", "syn": ["sudden", "hasty"], "ant": ["gradual", "smooth"], "ex": "The meeting came to an abrupt end."}, {"w": "concede", "pos": "v.", "roots": "CON + CEDE", "mean": "Admit something is true after resisting; yield", "syn": ["admit", "yield"], "ant": ["deny", "refuse"], "ex": "He finally had to concede his earlier calculation error."}, {"w": "absolve", "pos": "v.", "roots": "AB + SOLVE", "mean": "Declare free from guilt, blame or responsibility", "syn": ["acquit", "exonerate"], "ant": ["condemn", "blame"], "ex": "New CCTV footage helped absolve the innocent clerk."}], "yesno": [{"q": "Does 'emit' mean to absorb or soak up?", "ans": false, "exp": "No — e (out) + mit (send) = release/send out."}, {"q": "Does 'absolve' mean to free someone from blame?", "ans": true, "exp": "Yes — ab (away) + solve (loosen)."}, {"q": "Is an 'abrupt' change slow and gradual?", "ans": false, "exp": "No — rupt = break (sudden break)."}, {"q": "Does 'concede' mean to admit or yield?", "ans": true, "exp": "Yes — con + cede (yield/go)."}, {"q": "Does 'omit' mean to leave something out?", "ans": true, "exp": "Yes — opposite of include."}], "recall": [{"clue": "AB + SOLVE → Free from guilt or blame", "ans": "absolve"}, {"clue": "AB + RUPT → Sudden and unexpected", "ans": "abrupt"}, {"clue": "CON + CEDE → Admit truth / yield", "ans": "concede"}, {"clue": "E + MIT → Send out / release", "ans": "emit"}], "mcq": [{"q": "Choose the ANTONYM of 'abrupt':", "opts": ["Sudden", "Hasty", "Gradual", "Curt"], "ans": 2}, {"q": "To declare someone free from guilt:", "opts": ["Disrupt", "Absolve", "Induce", "Omit"], "ans": 1}, {"q": "Choose the SYNONYM of 'deduce':", "opts": ["Infer", "Skip", "Release", "Interrupt"], "ans": 0}]}, {"id": "s17", "num": 17, "title": "Size, Number & Shape", "subtitle": "High-scoring prefix decoders (MONO / BI / POLY / MORPH / EQU)", "roots": [{"root": "MONO / BI", "origin": "Greek/Latin", "meaning": "One / two"}, {"root": "POLY", "origin": "Greek", "meaning": "Many"}, {"root": "MORPH", "origin": "Greek", "meaning": "Form / shape"}, {"root": "MACRO / MICRO", "origin": "Greek", "meaning": "Large / tiny"}, {"root": "EQU", "origin": "Latin", "meaning": "Equal / fair"}], "words": [{"w": "monopoly", "pos": "n.", "roots": "MONO + POLY (sell)", "mean": "Exclusive control of a market/supply by one seller", "syn": ["exclusivity", "cartel"], "ant": ["competition"], "ex": "Open competition broke the company's monopoly."}, {"w": "bilateral", "pos": "adj.", "roots": "BI + LATER (side)", "mean": "Involving two sides, parties or countries", "syn": ["two-sided", "mutual"], "ant": ["unilateral"], "ex": "India and Japan signed a bilateral trade pact."}, {"w": "polygamy", "pos": "n.", "roots": "POLY + GAM (marriage)", "mean": "Practice of having more than one spouse", "syn": [], "ant": ["monogamy"], "ex": "Compare: monogamy (one), bigamy (two), polygamy (many)."}, {"w": "amorphous", "pos": "adj.", "roots": "A + MORPH", "mean": "Without a clearly defined shape or structure", "syn": ["shapeless", "formless"], "ant": ["structured", "definite"], "ex": "Glass is scientifically an amorphous solid."}, {"w": "metamorphosis", "pos": "n.", "roots": "META + MORPH", "mean": "Complete change of form, structure or character", "syn": ["transformation"], "ant": ["stagnation"], "ex": "A caterpillar undergoes metamorphosis into a butterfly."}, {"w": "macrocosm", "pos": "n.", "roots": "MACRO + COSM", "mean": "The whole universe or a large complex system", "syn": ["universe"], "ant": ["microcosm"], "ex": "A city street often mirrors the wider macrocosm."}, {"w": "equilibrium", "pos": "n.", "roots": "EQU + LIBR (balance)", "mean": "State of physical or emotional balance", "syn": ["balance", "stability"], "ant": ["imbalance"], "ex": "Calm breathing restores mental equilibrium during mocks."}, {"w": "equivocal", "pos": "adj.", "roots": "EQU + VOC (voice)", "mean": "Unclear or open to more than one interpretation", "syn": ["ambiguous", "vague"], "ant": ["unequivocal", "clear"], "ex": "Give a clear answer, not an equivocal reply."}], "yesno": [{"q": "Does 'bilateral' mean involving only one side?", "ans": false, "exp": "No — bi = two sides (one side is unilateral)."}, {"q": "Is an 'amorphous' solid completely shapeless?", "ans": true, "exp": "Yes — a (without) + morph (shape)."}, {"q": "Does 'equivocal' mean crystal clear and unambiguous?", "ans": false, "exp": "No — 'equal voice' for two meanings = ambiguous/vague."}, {"q": "Is 'equilibrium' a state of balance?", "ans": true, "exp": "Yes — equ (equal) + libr (balance/scale)."}, {"q": "Does 'metamorphosis' mean a total transformation in form?", "ans": true, "exp": "Yes — meta (change) + morph (shape)."}], "recall": [{"clue": "A + MORPH → Without clear shape", "ans": "amorphous"}, {"clue": "EQU + VOC → Ambiguous / two meanings", "ans": "equivocal"}, {"clue": "BI + LATER → Involving two sides", "ans": "bilateral"}, {"clue": "EQU + LIBR → State of balance", "ans": "equilibrium"}], "mcq": [{"q": "Choose the SYNONYM of 'equivocal':", "opts": ["Clear", "Ambiguous", "Certain", "Unilateral"], "ans": 1}, {"q": "Complete change in form or nature (OWS):", "opts": ["Monopoly", "Equilibrium", "Metamorphosis", "Polygamy"], "ans": 2}, {"q": "Choose the ANTONYM of 'amorphous':", "opts": ["Shapeless", "Structured", "Vague", "Formless"], "ans": 1}]}, {"id": "s18", "num": 18, "title": "Memory, Clarity & Renewal", "subtitle": "Closing mastery pack: FIN / NOV / MNEM / LUC", "roots": [{"root": "FIN", "origin": "Latin", "meaning": "End / limit"}, {"root": "NOV", "origin": "Latin", "meaning": "New"}, {"root": "VITA", "origin": "Latin", "meaning": "Life"}, {"root": "MNEM", "origin": "Greek", "meaning": "Memory"}, {"root": "LUC", "origin": "Latin", "meaning": "Light / clear"}], "words": [{"w": "finite", "pos": "adj.", "roots": "FIN + ITE", "mean": "Having definite limits or bounds", "syn": ["limited", "bounded"], "ant": ["infinite", "endless"], "ex": "Exam prep time is finite — invest every hour wisely."}, {"w": "innovate", "pos": "v.", "roots": "IN + NOV + ATE", "mean": "Introduce new ideas, methods or products", "syn": ["invent", "pioneer"], "ant": ["stagnate", "imitate"], "ex": "Startups innovate to solve old problems faster."}, {"w": "revitalize", "pos": "v.", "roots": "RE + VITA + IZE", "mean": "Give new life, energy or vigor to something", "syn": ["rejuvenate", "renew"], "ant": ["weaken", "exhaust"], "ex": "A crisp morning walk can revitalize your focus."}, {"w": "mnemonic", "pos": "n.", "roots": "MNEM + ONIC", "mean": "Memory aid (rhyme, acronym, visual) to recall facts", "syn": ["memory aid"], "ant": [], "ex": "Use a mnemonic to lock Constitutional Schedules fast."}, {"w": "lucid", "pos": "adj.", "roots": "LUC + ID", "mean": "Expressed clearly; easy to understand", "syn": ["clear", "coherent"], "ant": ["obscure", "confusing"], "ex": "His lucid explanation cracked the geometry theorem in 2 minutes."}, {"w": "elucidate", "pos": "v.", "roots": "E (out) + LUC", "mean": "Make something clear by explaining in detail", "syn": ["clarify", "explain"], "ant": ["obscure", "confuse"], "ex": "The chart helped elucidate the exact trend."}, {"w": "novice", "pos": "n.", "roots": "NOV + ICE", "mean": "Beginner who is new to a job or skill", "syn": ["beginner", "amateur"], "ant": ["veteran", "expert"], "ex": "Every topper started as a complete novice."}, {"w": "infinite", "pos": "adj.", "roots": "IN + FIN + ITE", "mean": "Limitless; impossible to measure", "syn": ["boundless", "endless"], "ant": ["finite", "limited"], "ex": "Consistent small improvements compound with infinite upside."}], "yesno": [{"q": "Does 'lucid' mean muddy and confusing?", "ans": false, "exp": "No — luc = light (clear & easy to understand)."}, {"q": "Is a 'mnemonic' a tool to help memory recall?", "ans": true, "exp": "Yes — Greek mnem = memory."}, {"q": "Does 'elucidate' mean to make something clearer?", "ans": true, "exp": "Yes — literally 'bring into the light'."}, {"q": "Is a 'novice' a highly experienced veteran?", "ans": false, "exp": "No — nov = new (beginner)."}, {"q": "Does 'revitalize' mean to drain of energy?", "ans": false, "exp": "No — re (again) + vita (life) = restore energy."}], "recall": [{"clue": "E + LUC → Make clear / explain", "ans": "elucidate"}, {"clue": "MNEM + ONIC → Memory-aid trick", "ans": "mnemonic"}, {"clue": "RE + VITA → Give new life/energy", "ans": "revitalize"}, {"clue": "NOV + ICE → Beginner / newcomer", "ans": "novice"}], "mcq": [{"q": "Choose the SYNONYM of 'lucid':", "opts": ["Obscure", "Vague", "Clear", "Complex"], "ans": 2}, {"q": "Choose the ANTONYM of 'novice':", "opts": ["Beginner", "Amateur", "Veteran", "Trainee"], "ans": 2}, {"q": "To clarify or explain something thoroughly:", "opts": ["Elucidate", "Innovate", "Omit", "Obscure"], "ans": 0}]}];
    let vocabState = loadVocabState();
    const WPME_META = {"s1": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Just like Chapter 1 of <em>Word Power Made Easy</em>, this session asks one psychological question: <em>Where does a person point their attention?</em> Every word uses just four ancient building blocks: Latin <strong>ego</strong> (<em>I / self</em>), <strong>alter</strong> (<em>other</em>), <strong>vert</strong> (<em>to turn</em>), and Greek <strong>anthrop</strong> (<em>mankind</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>egoist</strong> (<em>ego</em> + <em>-ist</em>) = selfish in <em>behavior</em>; asks 'What do I get?'</li><li><strong>egotist</strong> (<em>ego</em> + <strong>t</strong> + <em>-ist</em>) = boastful in <em>speech</em>. Memorize: <strong>T = Talk</strong>.</li><li><strong>altruist</strong> (<em>alter</em> = other + <em>-ist</em>) = puts others' welfare first (same root as <em>alternative</em> and <em>alteration</em>).</li><li><strong>introvert / extrovert / ambivert</strong> (<em>vert</em> = turn): thoughts turn <em>in</em> (intro-), <em>out</em> (extra-), or <em>both ways</em> (ambi-, just like <em>ambidextrous</em>).</li><li><strong>misanthrope / philanthropist</strong> (<em>anthrop</em> = mankind): prefix <em>mis-</em> (hate) vs <em>phil-</em> (love). Swap <em>anthrop</em> for <em>gyn</em> (woman) to unlock <strong>misogynist</strong>.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> In OWS &amp; Synonyms, SSC pairs <strong>altruist ↔ philanthropist</strong> as near-synonyms and <strong>egoist ↔ altruist</strong> as exact antonyms. Never confuse <em>egoist</em> (acts selfishly) with <em>egotist</em> (talks boastfully).</p></div>", "traps": ["<strong>Egoist vs Egotist:</strong> Both come from <em>ego</em> (self). <strong>Egoist</strong> = selfish in <em>actions</em>; <strong>egotist</strong> = boastful in <em>talk</em> (remember <strong>T = Talk</strong>).", "<strong>Misanthrope vs Misogynist:</strong> Both begin with <em>mis-</em> (hate). <em>Anthrop</em> = all mankind; <em>gyn</em> = women specifically."], "pron": {"egoist": "EE-go-ist", "egotist": "EE-go-tist", "altruist": "AL-troo-ist", "introvert": "IN-tro-vurt", "extrovert": "EX-tro-vurt", "ambivert": "AM-bi-vurt", "misanthrope": "MIS-an-throhp", "philanthropist": "fi-LAN-thro-pist", "misogynist": "mi-SOJ-i-nist"}}, "s2": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> This session maps the full spectrum of <strong>human speech — from nonstop chatter to razor-sharp silence</strong>. Latin <strong>loqu / locut</strong> means <em>to speak</em> (think <em>eloquence, colloquial, soliloquy</em>). Opposite it sit Latin <strong>tacit</strong> (<em>silent</em>) and Greek <strong>Laconia</strong> (ancient Sparta, famed for one-word replies).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>loquacious</strong> (<em>loqu</em> + <em>-acious</em> = full of talking): someone who loves talking endlessly.</li><li><strong>eloquent</strong> (<em>e-</em> out + <em>loqu</em>): words pour <em>out</em> smoothly and persuasively — quality speech, not just quantity.</li><li><strong>grandiloquent</strong> (<em>grand</em> big + <em>loqu</em>): overblown, pompous words used to sound impressive.</li><li><strong>garrulous</strong> (<em>garr</em> = chatter/babble): talks excessively about trivial things — slightly negative shade.</li><li><strong>taciturn</strong> (<em>tacit</em> = silent): quiet by personality/habit. <strong>reticent</strong>: chooses to hold back thoughts or secrets.</li><li><strong>verbose</strong> (<em>verb</em> = word + <em>-ose</em> = full of words) vs <strong>laconic</strong> (Spartan brevity — e.g., when warned 'If we invade, we'll destroy you', Spartans replied: <em>'If.'</em>).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Top SSC antonym pair: <strong>laconic ↔ verbose</strong> and <strong>taciturn ↔ loquacious / garrulous</strong>. Notice <em>eloquent</em> is always a positive quality word in Cloze Tests.</p></div>", "traps": ["<strong>Loquacious vs Garrulous:</strong> Both mean talkative, but <strong>garrulous</strong> carries a mild negative shade (chattering endlessly about trivial things).", "<strong>Taciturn vs Reticent:</strong> <strong>Taciturn</strong> = silent by habit/nature; <strong>reticent</strong> = choosing not to reveal secrets or feelings right now."], "pron": {"loquacious": "lo-KWAY-shus", "eloquent": "EL-o-kwent", "taciturn": "TAS-i-turn", "reticent": "RET-i-sent", "verbose": "vur-BOHS", "laconic": "la-KON-ik", "garrulous": "GAR-u-lus", "grandiloquent": "gran-DIL-o-kwent"}}, "s3": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Build a clean 5-step <strong>Money Ladder</strong> in your head. On the extreme tight side sits Latin <strong>parsi</strong> (<em>sparing</em>); in the healthy middle sits <strong>frug</strong> (<em>thrift / wise use of fruit</em>); at the generous top sits <strong>muni</strong> (<em>gift</em>); and on the reckless side sit <strong>extravag</strong> (<em>wandering outside limits</em>) and <strong>prodig</strong> (<em>driving wealth away</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>parsimonious</strong>: refuses to spend even when needed — strictly <em>negative</em> (miserly/stingy).</li><li><strong>frugal</strong>: spends smartly and avoids waste — strictly <em>positive</em> (thrifty/economical).</li><li><strong>munificent</strong> (<em>muni</em> + <em>fic</em> = making gifts): hugely generous (like a grand scholarship donor).</li><li><strong>extravagant</strong> (<em>extra</em> beyond + <em>vag</em> wander): spending far beyond sensible bounds.</li><li><strong>prodigal</strong>: recklessly wasteful — famously tied to the 'Prodigal Son' story.</li><li><strong>avaricious</strong> (<em>avar</em> = greed): intense hunger for wealth. <strong>penurious</strong> (<em>penur</em> = want): destitute / extremely poor.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> In Cloze Tests, tone solves the blank instantly: positive context → <strong>frugal</strong> or <strong>munificent</strong>; negative stingy context → <strong>parsimonious</strong>; negative wasteful context → <strong>prodigal / extravagant</strong>.</p></div>", "traps": ["<strong>Frugal vs Parsimonious:</strong> <strong>Frugal</strong> is a <em>compliment</em> (economical & wise). <strong>Parsimonious</strong> is an <em>insult</em> (miserly/stingy).", "<strong>Penurious</strong> means <em>extremely poor</em> (like penury), though SSC occasionally tests it for stinginess too."], "pron": {"parsimonious": "par-si-MOH-ni-us", "frugal": "FROO-gal", "munificent": "myoo-NIF-i-sent", "prodigal": "PROD-i-gal", "avaricious": "av-a-RISH-us", "extravagant": "ex-TRAV-a-gant", "penurious": "pe-NYOOR-i-us"}}, "s4": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Two courtroom concepts drive this session: <strong>Time</strong> (Greek <em>chron</em>, as in <em>chronometer</em>) and <strong>Truth</strong> (Latin <em>ver</em>, as in <em>verify, verdict, veritable</em>). Pair them with <em>mend</em> (falsehood) and <em>ephemer</em> (living a single day, like a mayfly).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>chronological</strong> (<em>chron</em> + <em>log</em>): arranged in exact time sequence (oldest → newest).</li><li><strong>anachronism</strong> (<em>ana-</em> against + <em>chron</em>): something stuck in the wrong century (e.g., sunglasses in a 16th-century painting).</li><li><strong>contemporaneous</strong> (<em>con-</em> together + <em>temp</em> time): happening or living at the same historical time.</li><li><strong>veracious</strong> (<em>ver</em> = true): habitually truthful — <em>never</em> mix up with <em>voracious</em> (<em>vor</em> = eat greedily!).</li><li><strong>mendacious</strong> (<em>mend</em> = lie): deliberately untruthful. <strong>candid</strong> (<em>cand</em> = white/clear): open, frank, unguarded.</li><li><strong>ephemeral</strong> (<em>epi-</em> upon + <em>hemer</em> day) vs <strong>perennial</strong> (<em>per-</em> through + <em>ann</em> year): one-day fleeting vs year-round enduring.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> <strong>Ephemeral ↔ Perennial</strong> and <strong>Veracious ↔ Mendacious</strong> are among the highest-repeat antonym pairs in SSC Tier-1/2.</p></div>", "traps": ["<strong>Veracious vs Voracious:</strong> Watch the spelling! <strong>Ver-acious</strong> (<em>ver</em> = true) = truthful. <strong>Vor-acious</strong> (<em>vor</em> = eat) = greedy appetite.", "<strong>Ephemeral vs Perennial:</strong> Direct SSC antonym pair — one-day fleeting vs year-round enduring."], "pron": {"chronological": "kron-o-LOJ-i-kal", "anachronism": "a-NAK-ro-niz-am", "veracious": "ve-RAY-shus", "mendacious": "men-DAY-shus", "candid": "KAN-did", "ephemeral": "i-FEM-er-al", "perennial": "pe-REN-i-al", "contemporaneous": "con-tem-po-RAY-ni-us"}}, "s5": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Master two Greek/Latin power families used heavily in <strong>One-Word Substitution (OWS)</strong>: <strong>the</strong> (<em>God</em>, as in <em>theology</em>), <strong>cracy</strong> (<em>rule</em>), and Latin <strong>omni</strong> (<em>all</em>, as in <em>omnibus</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>theist</strong> (<em>the</em> + <em>-ist</em>) = believes God exists; <strong>atheist</strong> (<em>a-</em> without) = definitely rejects God's existence.</li><li><strong>agnostic</strong> (<em>a-</em> not + <em>gnos</em> know) = says God's existence is <em>unknowable</em> (same root as <em>diagnosis, prognosis</em>).</li><li><strong>iconoclast</strong> (<em>icon</em> image + <em>clast</em> break) = rebel who challenges sacred beliefs or traditions.</li><li><strong>omnipotent</strong> (<em>omni</em> all + <em>pot</em> power = almighty — think <em>potential</em>).</li><li><strong>omniscient</strong> (<em>omni</em> all + <em>sci</em> know = all-knowing — think <em>science</em>).</li><li><strong>omnipresent</strong> (<em>omni</em> all + <em>present</em> = everywhere at once — synonym: <strong>ubiquitous</strong>).</li><li><strong>autocracy</strong> (<em>auto</em> self = one absolute ruler) vs <strong>plutocracy</strong> (<em>plut</em> wealth = rule by the rich).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Repeat the 3-way anchor: <strong>POT = Power (omnipotent)</strong>, <strong>SCI = Science/Know (omniscient)</strong>, <strong>PRESENT = Everywhere (omnipresent)</strong>.</p></div>", "traps": ["<strong>Atheist vs Agnostic:</strong> <strong>Atheist</strong> = definite 'No God'. <strong>Agnostic</strong> = 'Cannot be known'.", "<strong>Omnipotent vs Omniscient:</strong> <em>Pot</em> (potential/power) = all-powerful; <em>Sci</em> (science/know) = all-knowing."], "pron": {"atheist": "AY-thee-ist", "agnostic": "ag-NOS-tik", "theist": "THEE-ist", "iconoclast": "eye-KON-o-klast", "omnipotent": "om-NIP-o-tent", "omniscient": "om-NISH-ent", "omnipresent": "om-ni-PREZ-ent", "autocracy": "aw-TOK-ra-see", "plutocracy": "ploo-TOK-ra-see"}}, "s6": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> This session blends four vivid human-experience roots: Greek <strong>path</strong> (<em>feeling / suffering</em>), Latin <strong>cred</strong> (<em>believe</em>, think <em>credit, incredible</em>), Latin <strong>somn / ambu</strong> (<em>sleep / walk</em>), and Greek sound polarity <strong>eu</strong> (<em>good</em>) vs <strong>caco</strong> (<em>bad</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>apathy</strong> (<em>a-</em> without + <em>path</em>): zero interest or emotion (indifference). <strong>empathy</strong> (<em>em-</em> into + <em>path</em>): stepping inside someone's feelings. <strong>antipathy</strong> (<em>anti-</em> against + <em>path</em>): active dislike/hostility.</li><li><strong>credulous</strong> (<em>cred</em> + <em>-ulous</em>): believes too easily (gullible person). <strong>incredulous</strong> (<em>in-</em> not): refuses to believe (skeptical person).</li><li><strong>somnambulist</strong> (<em>somn</em> sleep + <em>ambu</em> walk): sleepwalker. <strong>insomnia</strong> (<em>in-</em> not + <em>somn</em>): chronic inability to sleep.</li><li><strong>euphemism</strong> (<em>eu-</em> good/mild + <em>phem</em> speak): polite phrase softening a harsh truth ('passed away' for 'died').</li><li><strong>cacophony</strong> (<em>caco-</em> bad + <em>phon</em> sound): harsh, grating noise (opposite: <em>euphony</em>).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Trap alert: <strong>Credulous</strong> (gullible <em>person</em>) ≠ <strong>Credible</strong> (believable <em>story/source</em>). And <strong>Apathy</strong> (doesn't care) ≠ <strong>Antipathy</strong> (actively dislikes).</p></div>", "traps": ["<strong>Apathy vs Antipathy:</strong> <strong>Apathy</strong> = neutral / doesn't care. <strong>Antipathy</strong> = actively hates / dislikes.", "<strong>Credulous vs Credible:</strong> <strong>Credulous</strong> describes a <em>person</em> (gullible); <strong>credible</strong> describes a <em>story/source</em> (believable)."], "pron": {"apathy": "AP-a-thee", "empathy": "EM-pa-thee", "antipathy": "an-TIP-a-thee", "credulous": "KRED-yu-lus", "incredulous": "in-KRED-yu-lus", "somnambulist": "som-NAM-byu-list", "insomnia": "in-SOM-ni-a", "euphemism": "YOO-fe-miz-am", "cacophony": "ka-KOF-o-nee"}}, "s7": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Latin <strong>-cide</strong> (from <em>caedere</em>, to cut/kill) powers almost every killing OWS question in SSC CGL. Simply pair the Latin victim noun with <strong>-cide</strong>, and finish with <strong>posthumous</strong> (<em>post</em> = after, <em>humus</em> = earth/grave).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>regicide</strong> (<em>reg</em> = king/royal, think <em>regal</em>) = killing a monarch.</li><li><strong>genocide</strong> (<em>geno</em> = race/community) = systematic destruction of an ethnic/national group.</li><li><strong>homicide</strong> (<em>homi</em> = human, think <em>Homo sapiens</em>) = killing a human being.</li><li><strong>patricide / matricide / fratricide</strong>: remember <em>paternal</em> (father), <em>maternal</em> (mother), <em>fraternity</em> (brother).</li><li><strong>uxoricide</strong> (<em>uxor</em> = wife — high-frequency exam trap!). Compare with <em>mariticide</em> (husband).</li><li><strong>posthumous</strong>: published, born, or awarded <em>after death</em> (e.g., Param Vir Chakra awarded posthumously).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Quick mental flash: <strong>P</strong>atricide = <strong>P</strong>apa, <strong>M</strong>atricide = <strong>M</strong>om, <strong>F</strong>ratricide = <strong>F</strong>raternity/Brother, <strong>U</strong>xoricide = Wife, <strong>R</strong>egicide = <strong>R</strong>oyal/King.</p></div>", "traps": ["<strong>Uxoricide vs Mariticide:</strong> <em>Uxor</em> = wife; <em>Marit</em> = husband. Don't flip them!", "<strong>Infanticide vs Genocide:</strong> <em>Infant</em> = baby; <em>Geno</em> = whole ethnic/national group."], "pron": {"regicide": "REJ-i-side", "genocide": "JEN-o-side", "homicide": "HOM-i-side", "patricide": "PAT-ri-side", "matricide": "MAT-ri-side", "fratricide": "FRAT-ri-side", "uxoricide": "uk-SOR-i-side", "posthumous": "POS-tyoo-mus"}}, "s8": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Think of Greek <strong>-phobia</strong> (<em>fleeing in terror</em>) as the push away, and <strong>-mania</strong> (<em>obsessive pull toward</em>) as the magnet. Almost every SSC OWS fear/obsession word is a direct 2-piece Greek formula.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>claustrophobia</strong> (<em>claustro</em> = shut/bolt, think <em>cloister/close</em>): fear of enclosed lifts or small rooms.</li><li><strong>acrophobia</strong> (<em>acro</em> = tip/height, think <em>acrobat, Acropolis</em>): fear of high places.</li><li><strong>xenophobia</strong> (<em>xeno</em> = stranger/foreigner): irrational fear or dislike of outsiders.</li><li><strong>hydrophobia</strong> (<em>hydro</em> = water): fear of water — also tested in Biology as a classic symptom of rabies.</li><li><strong>kleptomania</strong> (<em>klepto</em> = steal): uncontrollable urge to steal items you don't even need.</li><li><strong>pyromania</strong> (<em>pyro</em> = fire, think <em>pyrotechnics</em>): compulsion to start fires.</li><li><strong>bibliomania</strong> (<em>biblio</em> = books): extreme obsession with hoarding books.</li><li><strong>megalomania</strong> (<em>mega</em> = huge): delusion/obsession with absolute power and greatness.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Don't confuse <strong>claustrophobia</strong> (enclosed spaces) with <strong>agoraphobia</strong> (wide open/crowded public spaces), or <strong>bibliophile</strong> (book lover) with <strong>bibliomania</strong> (compulsive hoarding).</p></div>", "traps": ["<strong>Claustrophobia vs Agoraphobia:</strong> Enclosed spaces vs wide open/public spaces.", "<strong>Bibliophile vs Bibliomania:</strong> Healthy love of books vs unhealthy obsession with collecting them."], "pron": {"claustrophobia": "klos-tro-FOH-bi-a", "acrophobia": "ak-ro-FOH-bi-a", "xenophobia": "zen-o-FOH-bi-a", "hydrophobia": "hy-dro-FOH-bi-a", "kleptomania": "klep-to-MAY-ni-a", "pyromania": "py-ro-MAY-ni-a", "bibliomania": "bib-li-o-MAY-ni-a", "megalomania": "meg-a-lo-MAY-ni-a"}}, "s9": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Conflict and courtroom English rely on four Latin roots: <strong>bell</strong> (<em>war</em>, think <em>rebel</em>), <strong>pac</strong> (<em>peace</em>, think <em>pacify, Pacific Ocean</em>), <strong>jur / litig</strong> (<em>law / dispute</em>), and Greek <strong>amnes</strong> (<em>forgetting</em>, same root as <em>amnesia</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>bellicose</strong> (<em>bell</em> + <em>-ose</em> = full of war): naturally quarrelsome and eager to fight.</li><li><strong>belligerent</strong> (<em>bell</em> + <em>ger</em> = wage war): actively hostile, aggressive, or at war.</li><li><strong>pacifist</strong> (<em>pac</em> + <em>-ist</em>): strongly believes peace is right and war is always wrong.</li><li><strong>armistice</strong> (<em>arm</em> weapons + <em>stice</em> stand still): formal truce / ceasefire stopping active combat.</li><li><strong>amnesty</strong> (<em>a-</em> + <em>mnes</em> forget): official government pardon erasing punishment for past offenses.</li><li><strong>perjury</strong> (<em>per-</em> false/through + <em>jur</em> oath): deliberately lying under oath in court.</li><li><strong>jurisprudence</strong> (<em>jur</em> law + <em>prudence</em> wisdom): theory/science of law. <strong>litigation</strong>: fighting a dispute via lawsuits.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Classic SSC distinction: <strong>Armistice</strong> stops a <em>war/fight</em> (truce); <strong>Amnesty</strong> forgives an <em>offense</em> (official pardon).</p></div>", "traps": ["<strong>Amnesty vs Armistice:</strong> <strong>Amnesty</strong> = official pardon for offenses. <strong>Armistice</strong> = agreement to stop fighting (truce).", "<strong>Bellicose vs Belligerent:</strong> Both mean warlike; <em>bellicose</em> = temperament, <em>belligerent</em> = actively fighting/hostile."], "pron": {"bellicose": "BEL-i-kohs", "belligerent": "be-LIJ-er-ent", "pacifist": "PAS-i-fist", "armistice": "AR-mi-stis", "amnesty": "AM-nes-tee", "perjury": "PUR-juh-ree", "jurisprudence": "joor-is-PROO-dens", "litigation": "lit-i-GAY-shun"}}, "s10": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Words about books and writing reveal a neat partnership: Greek <strong>biblio</strong> (<em>book</em>) and <strong>graph</strong> (<em>write/draw</em>) combine with quality tags <strong>calli-</strong> (<em>beautiful</em>) and <strong>caco-</strong> (<em>bad</em>). Latin gives <strong>manu</strong> (<em>hand</em>) + <strong>script</strong> (<em>written</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>bibliophile</strong> (<em>biblio</em> + <em>phil</em> love): genuine lover/collector of books.</li><li><strong>calligraphy</strong> (<em>calli</em> beautiful + <em>graph</em>): art of elegant decorative handwriting.</li><li><strong>cacography</strong> (<em>caco</em> bad + <em>graph</em>): terrible, illegible handwriting or poor spelling.</li><li><strong>biography</strong> (<em>bio</em> life + <em>graph</em>): someone's life written by <em>another person</em>. Add <strong>auto-</strong> (<em>self</em>) → <strong>autobiography</strong>.</li><li><strong>lexicon</strong> (<em>lex</em> word): dictionary/vocabulary (and a <em>lexicographer</em> compiles one!).</li><li><strong>manuscript</strong> (<em>manu</em> hand + <em>script</em>): handwritten document or an author's unpublished draft.</li><li><strong>plagiarism</strong> (<em>plagi</em> kidnap/steal): stealing another person's words or ideas as your own.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> SSC loves testing the <strong>object vs person</strong> pair: <strong>lexicon</strong> (dictionary) vs <strong>lexicographer</strong> (compiler), and <strong>plagiarism</strong> (act of literary theft) as a direct OWS favorite.</p></div>", "traps": ["<strong>Biography vs Autobiography:</strong> Written by someone else vs written by oneself.", "<strong>Lexicon vs Lexicographer:</strong> The book/dictionary vs the person who compiles it."], "pron": {"bibliophile": "BIB-li-o-file", "calligraphy": "ka-LIG-ra-fee", "cacography": "ka-KOG-ra-fee", "biography": "by-OG-ra-fee", "autobiography": "aw-to-by-OG-ra-fee", "lexicon": "LEK-si-kon", "manuscript": "MAN-yu-skript", "plagiarism": "PLAY-ja-riz-am"}}, "s11": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> This is the single fastest <strong>MCQ elimination hack</strong> in SSC English: two prefix pairs act like instant green/red traffic lights. Latin <strong>BEN-</strong> &amp; Greek <strong>EU-</strong> always signal <strong>GOOD / WELL</strong>; Latin <strong>MAL-</strong> &amp; Greek <strong>DYS-</strong> always signal <strong>BAD / FAULTY</strong>.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>benevolent</strong> (<em>ben</em> good + <em>vol</em> wish) ↔ <strong>malevolent</strong> (<em>mal</em> evil + <em>vol</em> wish): wishing kindness vs wishing harm.</li><li><strong>benefactor</strong> (<em>ben</em> + <em>fac</em> do) ↔ <strong>malefactor</strong> (<em>mal</em> + <em>fac</em> do): donor/helper vs criminal/wrongdoer.</li><li><strong>benign</strong> (<em>ben</em> + <em>gn</em> born) ↔ <strong>malignant</strong> (<em>mal</em> + <em>gn</em>): gentle/harmless (non-cancerous) vs dangerous/cancerous.</li><li><strong>eulogy</strong> (<em>eu-</em> good + <em>log</em> speak): high-praise tribute speech (often at a memorial).</li><li><strong>dystopia</strong> (<em>dys-</em> bad + <em>top</em> place): nightmarish, oppressive society (opposite of <em>utopia</em>).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Even if you've never seen a word before in a Cloze Test, spotting <strong>ben-/eu-</strong> vs <strong>mal-/dys-</strong> immediately tells you whether the word is positive or negative — letting you cut 2 wrong options in 2 seconds.</p></div>", "traps": ["<strong>Benign vs Malignant:</strong> Direct medical/literary antonym pair — harmless vs dangerous/cancerous.", "<strong>Benefactor vs Malefactor:</strong> One who does good (donor) vs one who does evil (criminal)."], "pron": {"benevolent": "be-NEV-o-lent", "malevolent": "ma-LEV-o-lent", "benefactor": "BEN-e-fak-tor", "malefactor": "MAL-e-fak-tor", "benign": "bi-NYNE", "malignant": "ma-LIG-nant", "eulogy": "YOO-lo-jee", "dystopia": "dis-TOH-pi-a"}}, "s12": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Four compact roots drive this entire session: Latin <strong>spect</strong> (<em>look</em>, think <em>spectacles, inspect</em>), <strong>dict</strong> (<em>say</em>, think <em>dictate, dictionary</em>), <strong>tract</strong> (<em>pull</em>, think <em>tractor, attract</em>), and Greek <strong>pan</strong> (<em>all / every</em>, think <em>panorama, pandemic</em>).</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>introspect</strong> (<em>intro-</em> inside + <em>spect</em>): look inward at your own thoughts and mistakes.</li><li><strong>retrospect</strong> (<em>retro-</em> back + <em>spect</em>): look back on past events with hindsight.</li><li><strong>circumspect</strong> (<em>circum-</em> around + <em>spect</em>): look carefully all around before acting — hence <em>cautious/prudent</em>.</li><li><strong>contradict</strong> (<em>contra-</em> against + <em>dict</em>): speak the opposite / refute. <strong>predict</strong> (<em>pre-</em> before + <em>dict</em>): forecast ahead.</li><li><strong>retract</strong> (<em>re-</em> back + <em>tract</em>): pull back or withdraw a previous statement.</li><li><strong>panacea</strong> (<em>pan</em> all + <em>acea</em> cure): universal remedy for every ill. <strong>pandemonium</strong> (<em>pan</em> all + <em>demon</em>): wild, noisy chaos.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Watch the <strong>-spect</strong> compass: <strong>in-</strong> (inside), <strong>retro-</strong> (behind), <strong>circum-</strong> (all around = cautious). That single image locks 3 exam words forever.</p></div>", "traps": ["<strong>Introspect vs Retrospect:</strong> Looking <em>inside</em> yourself vs looking <em>back</em> in time.", "<strong>Retract vs Contradict:</strong> Pulling back your own statement vs denying someone else's statement."], "pron": {"introspect": "IN-tro-spekt", "retrospect": "RET-ro-spekt", "circumspect": "SUR-kum-spekt", "contradict": "kon-tra-DIKT", "predict": "pri-DIKT", "retract": "ri-TRAKT", "panacea": "pan-a-SEE-a", "pandemonium": "pan-de-MOH-ni-um"}}, "s13": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> This session doubles as both <strong>English OWS and Static GK/Science</strong>! Greek combining roots let you decode lab instruments and earth-science terms without rote memorization.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>seismograph</strong> (<em>seism</em> shake + <em>graph</em> write): records earthquake shockwaves.</li><li><strong>barometer</strong> (<em>baro</em> pressure + <em>meter</em> measure): measures atmospheric pressure (low reading warns of storms).</li><li><strong>thermometer</strong> (<em>therm</em> heat + <em>meter</em> measure): measures temperature.</li><li><strong>metrology</strong> (<em>metr</em> measure + <em>logy</em> study): scientific study of measurement — <em>never</em> mix with <strong>meteorology</strong> (weather).</li><li><strong>symbiosis</strong> (<em>sym</em> together + <em>bio</em> life): mutually beneficial partnership between two species (e.g., lichens).</li><li><strong>biodiversity</strong>: rich variety of ecosystems and species. <strong>photosynthesis</strong> (<em>photo</em> light + <em>synthesis</em> make): how green plants build glucose.</li><li><strong>geology</strong> (<em>geo</em> earth + <em>logy</em> study): study of Earth's rocks, crust, and history.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Top spelling &amp; meaning trap: <strong>Metrology</strong> (no <em>eo</em> = measurement) vs <strong>Meteorology</strong> (with <em>eo</em> = weather &amp; meteors).</p></div>", "traps": ["<strong>Metrology vs Meteorology:</strong> Measurement science vs weather/atmosphere science.", "<strong>Barometer vs Thermometer:</strong> Atmospheric pressure vs temperature."], "pron": {"seismograph": "SIZE-mo-graf", "barometer": "ba-ROM-e-ter", "thermometer": "ther-MOM-e-ter", "symbiosis": "sim-by-OH-sis", "biodiversity": "by-o-di-VUR-si-tee", "photosynthesis": "foh-to-SIN-the-sis", "metrology": "me-TROL-o-jee", "geology": "jee-OL-o-jee"}}, "s14": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Directly links your <strong>Indian Polity</strong> revision to English OWS! Greek <strong>-cracy</strong> and <strong>-archy</strong> both mean <em>rule/government</em> — simply read the first half to name who holds power.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>democracy</strong> (<em>dem</em> people): elected rule by citizens (compare <em>demographics</em> = people stats).</li><li><strong>oligarchy</strong> (<em>olig</em> few): power tightly held by a tiny elite group.</li><li><strong>theocracy</strong> (<em>theo</em> God): laws run by religious authorities in the name of God.</li><li><strong>anarchy</strong> (<em>an-</em> without): zero government, lawlessness, total breakdown of order.</li><li><strong>bureaucracy</strong> (<em>bureau</em> office/desk): administration run by permanent appointed civil servants.</li><li><strong>hegemony</strong> (<em>hegem</em> leader): overwhelming dominance of one nation/group over others.</li><li><strong>tyranny</strong>: cruel oppressive rule. <strong>sovereign</strong> (<em>super</em> above): completely independent supreme authority.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Polity + English combo: Preamble terms like <strong>Sovereign</strong> and <strong>Democracy</strong> appear verbatim in SSC Tier-1 Reading Comprehension and OWS sets.</p></div>", "traps": ["<strong>Anarchy vs Oligarchy:</strong> Zero government/chaos vs rule by a tiny elite group.", "<strong>Autocracy vs Bureaucracy:</strong> One absolute ruler vs appointed civil-service officials."], "pron": {"democracy": "di-MOK-ra-see", "oligarchy": "OL-i-gar-kee", "theocracy": "thee-OK-ra-see", "anarchy": "AN-ar-kee", "bureaucracy": "byoo-ROK-ra-see", "hegemony": "hi-JEM-o-nee", "tyranny": "TIR-a-nee", "sovereign": "SOV-rin"}}, "s15": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> High-frequency <strong>Tier-2 adjectives</strong> describing character, ethics, and leadership. Group them into Praise/Strength vs Blame/Bitterness so their emotional shade sticks naturally.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>laudable</strong> (<em>laud</em> praise, think <em>applaud</em>) ↔ <strong>culpable</strong> (<em>culp</em> guilt/blame, think <em>culprit</em>).</li><li><strong>vindictive</strong> (<em>vind</em> revenge): holds grudges and craves payback — opposite of <strong>magnanimous</strong> (<em>magn</em> great + <em>anim</em> soul = noble &amp; forgiving).</li><li><strong>probity</strong> (<em>prob</em> honest/test, think <em>probe, probation</em>): rock-solid moral integrity and incorruptibility.</li><li><strong>sagacious</strong> (<em>sag</em> wise, think <em>sage</em>): sharp judgment and practical wisdom.</li><li><strong>adamant</strong> (<em>a-</em> not + <em>dam</em> subdue): unyielding, refuses to budge.</li><li><strong>resilient</strong> (<em>re-</em> back + <em>sal</em> leap): bends under pressure and leaps back fast after setbacks.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> <strong>Probity</strong> (integrity), <strong>Magnanimous</strong> (generous/forgiving), and <strong>Vindictive</strong> (vengeful) are top repeat words in SSC CGL Tier-1/2 Synonyms &amp; Antonyms.</p></div>", "traps": ["<strong>Laudable vs Culpable:</strong> Praiseworthy vs blameworthy (direct antonym pair).", "<strong>Adamant vs Resilient:</strong> Refusing to bend/change vs bending and bouncing back stronger."], "pron": {"laudable": "LAW-da-bul", "culpable": "KUL-pa-bul", "vindictive": "vin-DIK-tiv", "probity": "PROH-bi-tee", "sagacious": "sa-GAY-shus", "magnanimous": "mag-NAN-i-mus", "adamant": "AD-a-mant", "resilient": "ri-ZIL-yent"}}, "s16": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Five everyday Latin verb roots build hundreds of formal exam verbs. Learn the physical gesture behind each root and you'll decode unfamiliar Cloze blanks effortlessly.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>mit</strong> (<em>send</em>): <strong>emit</strong> (<em>e-</em> out = discharge/send out) vs <strong>omit</strong> (leave out/skip).</li><li><strong>duc</strong> (<em>lead</em>): <strong>deduce</strong> (lead down from facts to conclusion) vs <strong>induce</strong> (lead into / cause or persuade).</li><li><strong>rupt</strong> (<em>break</em>, think <em>erupt, bankrupt</em>): <strong>disrupt</strong> (break apart flow) and <strong>abrupt</strong> (sudden sharp break).</li><li><strong>cede</strong> (<em>yield / go</em>): <strong>concede</strong> (admit defeat or truth after resisting).</li><li><strong>solve</strong> (<em>loosen / free</em>): <strong>absolve</strong> (free someone completely from guilt or blame).</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Pair check: <strong>Abrupt ↔ Gradual</strong> and <strong>Absolve ↔ Condemn</strong>. Knowing <em>rupt = break</em> also unlocks <em>rupture, corrupt, interrupt</em> automatically.</p></div>", "traps": ["<strong>Emit vs Omit:</strong> Release/send out vs leave out/skip.", "<strong>Absolve vs Concede:</strong> Clear someone of guilt vs admit a truth or yield."], "pron": {"emit": "ee-MIT", "omit": "oh-MIT", "deduce": "di-DYOOS", "induce": "in-DYOOS", "disrupt": "dis-RUPT", "abrupt": "a-BRUPT", "concede": "kon-SEED", "absolve": "ab-ZOLV"}}, "s17": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Greek number, shape, and balance prefixes let you solve unfamiliar OWS and Synonyms with math-like precision: <strong>mono (1)</strong>, <strong>bi (2)</strong>, <strong>poly (many)</strong>, <strong>morph (shape)</strong>, <strong>equ (equal)</strong>.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>monopoly</strong> (1 seller) • <strong>bilateral</strong> (2 sides, vs <em>unilateral</em> 1 side) • <strong>polygamy</strong> (many spouses, vs <em>monogamy</em> 1, <em>bigamy</em> 2).</li><li><strong>amorphous</strong> (<em>a-</em> without + <em>morph</em> shape): completely shapeless/formless (like glass or clay).</li><li><strong>metamorphosis</strong> (<em>meta-</em> change + <em>morph</em> shape): total transformation in structure or character.</li><li><strong>macrocosm</strong> (large universe) ↔ <strong>microcosm</strong> (tiny miniature version).</li><li><strong>equilibrium</strong> (<em>equ</em> equal + <em>libr</em> balance): steady stability. <strong>equivocal</strong> (<em>equ</em> equal + <em>voc</em> voice): giving equal weight to two meanings = <em>ambiguous / vague</em>.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> One of SSC's sneakiest traps: <strong>equivocal</strong> does <em>not</em> mean 'equal/fair' — it means <strong>ambiguous/unclear</strong>! Its opposite is <strong>unequivocal</strong> (crystal clear).</p></div>", "traps": ["<strong>Equivocal vs Unequivocal:</strong> Ambiguous/vague vs crystal-clear/unmistakable.", "<strong>Macrocosm vs Microcosm:</strong> Big system/universe vs tiny miniature model."], "pron": {"monopoly": "mo-NOP-o-lee", "bilateral": "by-LAT-er-al", "polygamy": "po-LIG-a-mee", "amorphous": "a-MOR-fus", "metamorphosis": "met-a-MOR-fo-sis", "macrocosm": "MAK-ro-koz-am", "equilibrium": "ee-kwi-LIB-ri-um", "equivocal": "i-KWIV-o-kal"}}, "s18": {"narrative": "<div class=\"space-y-2.5\"><p><strong class=\"text-slate-900\">Core Idea &amp; Origin:</strong> Close the 18-session builder with roots of <strong>clarity, limits, memory, and fresh energy</strong> — ideal for both exam prose and your own study mindset.</p><div><strong class=\"text-slate-900\">Word-by-Word Root Build (read aloud slowly):</strong><ul class=\"list-disc pl-5 mt-1 space-y-1\"><li><strong>finite</strong> (<em>fin</em> end/limit, think <em>finish, final</em>) ↔ <strong>infinite</strong> (<em>in-</em> not = boundless/endless).</li><li><strong>novice</strong> (<em>nov</em> new, think <em>novel, renovate</em>): beginner ↔ <em>veteran</em>. <strong>innovate</strong>: introduce something genuinely new.</li><li><strong>revitalize</strong> (<em>re-</em> again + <em>vita</em> life): restore fresh energy and vigor (same root as <em>vital, vitamin</em>).</li><li><strong>mnemonic</strong> (Greek <em>mnem</em> memory — silent <strong>m</strong>!): rhyme, acronym, or visual hook that speeds recall.</li><li><strong>lucid</strong> (<em>luc</em> light, think <em>translucent</em>): bright, clear, effortless to read.</li><li><strong>elucidate</strong> (<em>e-</em> out + <em>luc</em> light): bring an idea out into the light by explaining it clearly.</li></ul></div><p class=\"pt-1 border-t border-amber-200/80\"><strong class=\"text-emerald-800\">SSC CGL Memory Hook:</strong> Watch the silent-letter spelling trap: <strong>mnemonic</strong> starts with <strong>M-N</strong> (<em>m-n-e-m-o-n-i-c</em>) — frequently tested in SSC CGL Spelling Error questions!</p></div>", "traps": ["<strong>Lucid vs Elucidate:</strong> Adjective (clear) vs verb (to make clear/explain).", "<strong>Finite vs Infinite:</strong> Bounded/limited vs endless/limitless."], "pron": {"finite": "FY-nite", "innovate": "IN-o-vate", "revitalize": "re-VY-ta-lize", "mnemonic": "ni-MON-ik", "lucid": "LOO-sid", "elucidate": "i-LOO-si-date", "novice": "NOV-is", "infinite": "IN-fi-nit"}}};
    let vbRepeated = {};
    let vbActiveIdx = 0;
    let vbMode = 'study'; // 'study' | 'exercise'
    let vbSearch = '';
    let vbYesNoAnswers = {}; // qIdx -> true/false
    let vbMatchSelections = {}; // word -> chosen mean
    let vbMcqSelections = {}; // qIdx -> optIdx

    function loadVocabState() {
      try {
        const raw = localStorage.getItem(VOCAB_STORAGE_KEY);
        if (raw) {
          const p = JSON.parse(raw);
          return {
            masteredWords: p.masteredWords && typeof p.masteredWords === 'object' ? p.masteredWords : {},
            sessionScores: p.sessionScores && typeof p.sessionScores === 'object' ? p.sessionScores : {},
            sessionDates: p.sessionDates && typeof p.sessionDates === 'object' ? p.sessionDates : {},
            repeated: p.repeated && typeof p.repeated === 'object' ? p.repeated : {},
            streak: Number(p.streak || 0),
            lastPracticeDate: p.lastPracticeDate || '',
            dailyChecks: p.dailyChecks && typeof p.dailyChecks === 'object' ? p.dailyChecks : {},
            lastScore: p.lastScore || ''
          };
        }
      } catch (e) {}
      return { masteredWords: {}, sessionScores: {}, sessionDates: {}, repeated: {}, streak: 0, lastPracticeDate: '', dailyChecks: {}, lastScore: '' };
    }

    function saveVocabState() {
      try { localStorage.setItem(VOCAB_STORAGE_KEY, JSON.stringify(vocabState)); } catch (e) {}
    }


    const IDIOMS_50 = [{"c": "Colors", "i": "Once in a blue moon", "m": "Very rarely", "e": "He visits his hometown once in a blue moon."}, {"c": "Colors", "i": "White elephant", "m": "Costly but useless possession", "e": "The empty stadium became a white elephant."}, {"c": "Colors", "i": "Red-letter day", "m": "Very important or memorable day", "e": "Joining service will be a red-letter day."}, {"c": "Colors", "i": "In black and white", "m": "In writing; clearly documented", "e": "Put the agreement in black and white."}, {"c": "Colors", "i": "Out of the blue", "m": "Unexpectedly; without warning", "e": "The surprise test came out of the blue."}, {"c": "Colors", "i": "Red tape", "m": "Excessive official paperwork/delay", "e": "Red tape slowed the project approval."}, {"c": "Colors", "i": "Green with envy", "m": "Extremely jealous", "e": "She was green with envy at his rank."}, {"c": "Colors", "i": "Show the white feather", "m": "Show cowardice", "e": "The brave cadet refused to show the white feather."}, {"c": "Animals", "i": "A dark horse", "m": "Unexpected winner with hidden talent", "e": "He proved a dark horse in the final mock."}, {"c": "Animals", "i": "Wild goose chase", "m": "Foolish, hopeless search", "e": "Chasing rumors online is a wild goose chase."}, {"c": "Animals", "i": "Kill two birds with one stone", "m": "Achieve two goals with one effort", "e": "Drills build speed and accuracy — two birds, one stone."}, {"c": "Animals", "i": "Let the cat out of the bag", "m": "Reveal a secret accidentally", "e": "He let the cat out of the bag before the launch."}, {"c": "Animals", "i": "Smell a rat", "m": "Suspect deception or trickery", "e": "The officer smelled a rat in the forged receipt."}, {"c": "Animals", "i": "Crocodile tears", "m": "Fake, insincere sorrow", "e": "He shed crocodile tears after cheating."}, {"c": "Animals", "i": "A lion's share", "m": "The largest portion", "e": "Quant takes a lion's share of daily practice."}, {"c": "Animals", "i": "Hold your horses", "m": "Wait and be patient", "e": "Hold your horses before marking Option A."}, {"c": "Animals", "i": "A wolf in sheep's clothing", "m": "Dangerous person pretending to be harmless", "e": "Beware a flatterer — a wolf in sheep's clothing."}, {"c": "Animals", "i": "Bark up the wrong tree", "m": "Accuse or pursue the wrong person/path", "e": "Blaming the book is barking up the wrong tree."}, {"c": "Body Parts", "i": "Break a leg", "m": "Good luck (especially before performance)", "e": "Break a leg on your Tier-1 exam!"}, {"c": "Body Parts", "i": "Bite the bullet", "m": "Face a painful/difficult task bravely", "e": "She bit the bullet and revised Geometry."}, {"c": "Body Parts", "i": "Cold feet", "m": "Loss of nerve or sudden fear", "e": "He got cold feet right before the interview."}, {"c": "Body Parts", "i": "Burn the midnight oil", "m": "Study or work late into the night", "e": "Toppers rarely burn the midnight oil blindly."}, {"c": "Body Parts", "i": "Keep at arm's length", "m": "Maintain distance; avoid intimacy", "e": "Keep distractions at arm's length."}, {"c": "Body Parts", "i": "Turn a blind eye", "m": "Pretend not to notice something wrong", "e": "Don't turn a blind eye to recurring mistakes."}, {"c": "Body Parts", "i": "Pay through the nose", "m": "Pay an excessively high price", "e": "We paid through the nose for last-minute tickets."}, {"c": "Body Parts", "i": "Get out of hand", "m": "Become uncontrollable", "e": "Backlogs get out of hand without weekly resets."}, {"c": "Body Parts", "i": "Pull someone's leg", "m": "Joke or tease someone playfully", "e": "Relax, I was only pulling your leg."}, {"c": "Body Parts", "i": "Cost an arm and a leg", "m": "Be very expensive", "e": "Private coaching can cost an arm and a leg."}, {"c": "Action & Strategy", "i": "Hit the nail on the head", "m": "Identify the exact truth or cause", "e": "Your error log hit the nail on the head."}, {"c": "Action & Strategy", "i": "Cut corners", "m": "Do something cheaply or carelessly", "e": "Never cut corners on revision."}, {"c": "Action & Strategy", "i": "Burn bridges", "m": "Destroy relationships permanently", "e": "Stay polite; don't burn bridges."}, {"c": "Action & Strategy", "i": "Cry over spilt milk", "m": "Regret something that cannot be undone", "e": "Stop crying over spilt milk and fix tomorrow."}, {"c": "Action & Strategy", "i": "Face the music", "m": "Accept unpleasant consequences", "e": "He faced the music after skipping mocks."}, {"c": "Action & Strategy", "i": "Feather one's own nest", "m": "Enrich oneself dishonestly", "e": "The corrupt clerk feathered his own nest."}, {"c": "Action & Strategy", "i": "Leave no stone unturned", "m": "Try every possible effort", "e": "She left no stone unturned in preparation."}, {"c": "Action & Strategy", "i": "Call a spade a spade", "m": "Speak plainly and bluntly", "e": "A mentor calls a spade a spade."}, {"c": "Action & Strategy", "i": "Take with a pinch of salt", "m": "View skeptically; don't fully believe", "e": "Take viral cut-off rumors with a pinch of salt."}, {"c": "Action & Strategy", "i": "Throw in the towel", "m": "Give up or admit defeat", "e": "A tough mock is no reason to throw in the towel."}, {"c": "Action & Strategy", "i": "Go the extra mile", "m": "Make extra effort beyond expectations", "e": "Night-lock drills mean going the extra mile."}, {"c": "Action & Strategy", "i": "Under the weather", "m": "Feeling slightly ill", "e": "He skipped the run because he felt under the weather."}, {"c": "Classic PYQ", "i": "At sixes and sevens", "m": "In total confusion or disorder", "e": "His desk notes were at sixes and sevens."}, {"c": "Classic PYQ", "i": "By leaps and bounds", "m": "Very rapidly", "e": "Her typing speed grew by leaps and bounds."}, {"c": "Classic PYQ", "i": "A bolt from the blue", "m": "Sudden, unexpected shock", "e": "The exam date change was a bolt from the blue."}, {"c": "Classic PYQ", "i": "Bone of contention", "m": "Cause of dispute or quarrel", "e": "Water sharing was the bone of contention."}, {"c": "Classic PYQ", "i": "Gift of the gab", "m": "Natural talent for fluent speaking", "e": "The debater clearly has the gift of the gab."}, {"c": "Classic PYQ", "i": "In a nutshell", "m": "In brief; summarized concisely", "e": "In a nutshell: revise more, hoard less."}, {"c": "Classic PYQ", "i": "Make both ends meet", "m": "Earn just enough to pay expenses", "e": "Many students work part-time to make both ends meet."}, {"c": "Classic PYQ", "i": "Read between the lines", "m": "Understand the hidden meaning", "e": "RC questions ask you to read between the lines."}, {"c": "Classic PYQ", "i": "Spill the beans", "m": "Reveal confidential information", "e": "Don't spill the beans about the surprise test."}, {"c": "Classic PYQ", "i": "Through thick and thin", "m": "In both good times and bad times", "e": "Stay consistent through thick and thin."}];
    const HOMONYMS_30 = [{"a": "Accept", "am": "To receive willingly", "b": "Except", "bm": "Excluding / other than", "q": "Everyone passed the gate ___ one student.", "ans": "Except"}, {"a": "Affect", "am": "Verb: to influence", "b": "Effect", "bm": "Noun: result / outcome", "q": "Sleep loss will ___ your calculation speed.", "ans": "Affect"}, {"a": "Principal", "am": "Head of school / main / sum of money", "b": "Principle", "bm": "Fundamental rule or belief", "q": "Honesty is a core ___ of good leadership.", "ans": "Principle"}, {"a": "Compliment", "am": "Expression of praise", "b": "Complement", "bm": "Something that completes/matches", "q": "Accuracy and speed ___ each other.", "ans": "Complement"}, {"a": "Stationary", "am": "Not moving; fixed", "b": "Stationery", "bm": "Writing materials (pens, paper)", "q": "Buy notebooks from the ___ shop.", "ans": "Stationery"}, {"a": "Council", "am": "Official advisory group", "b": "Counsel", "bm": "Advice / legal advisor", "q": "Follow the mentor's wise ___.", "ans": "Counsel"}, {"a": "Elicit", "am": "To draw out (a response)", "b": "Illicit", "bm": "Illegal or forbidden", "q": "Police seized ___ goods at the border.", "ans": "Illicit"}, {"a": "Allusion", "am": "Indirect reference", "b": "Illusion", "bm": "False impression / mirage", "q": "The poem made an ___ to Greek myth.", "ans": "Allusion"}, {"a": "Eminent", "am": "Famous and respected", "b": "Imminent", "bm": "About to happen very soon", "q": "Dark clouds signaled an ___ storm.", "ans": "Imminent"}, {"a": "Adapt", "am": "Adjust to new conditions", "b": "Adopt", "bm": "Take up / accept legally", "q": "We must ___ quickly to online CBT mode.", "ans": "Adapt"}, {"a": "Adept", "am": "Very skilled / expert", "b": "Adopt", "bm": "Take up as one's own", "q": "She is ___ at mental approximation.", "ans": "Adept"}, {"a": "Bare", "am": "Uncovered / minimal", "b": "Bear", "bm": "Carry / endure / animal", "q": "He could not ___ the sudden loss.", "ans": "Bear"}, {"a": "Break", "am": "Shatter / pause", "b": "Brake", "bm": "Device to stop a vehicle", "q": "The cyclist jammed the front ___.", "ans": "Brake"}, {"a": "Cite", "am": "Quote or mention as proof", "b": "Site", "bm": "Location / place", "q": "Always ___ verified PYQ sources.", "ans": "Cite"}, {"a": "Coarse", "am": "Rough in texture", "b": "Course", "bm": "Path / syllabus / class", "q": "The sack was made of ___ jute.", "ans": "Coarse"}, {"a": "Descent", "am": "Going downward / origin", "b": "Dissent", "bm": "Disagreement with authority", "q": "Two judges recorded their ___.", "ans": "Dissent"}, {"a": "Desert", "am": "Dry region / abandon", "b": "Dessert", "bm": "Sweet dish after a meal", "q": "Gulab jamun was served for ___.", "ans": "Dessert"}, {"a": "Discreet", "am": "Careful & tactful (privacy)", "b": "Discrete", "bm": "Separate & distinct", "q": "Break the syllabus into ___ targets.", "ans": "Discrete"}, {"a": "Ensure", "am": "Make certain", "b": "Insure", "bm": "Protect financially via policy", "q": "Daily drills ___ faster recall.", "ans": "Ensure"}, {"a": "Loose", "am": "Not tight / free", "b": "Lose", "bm": "Misplace / fail to win", "q": "Don't ___ marks to silly errors.", "ans": "Lose"}, {"a": "Patrol", "am": "Guard an area regularly", "b": "Petrol", "bm": "Fuel for vehicles", "q": "Security officers ___ the campus at night.", "ans": "Patrol"}, {"a": "Peace", "am": "Calm / absence of war", "b": "Piece", "bm": "A portion or fragment", "q": "Solve one ___ of the puzzle at a time.", "ans": "Piece"}, {"a": "Precedent", "am": "Earlier example/rule", "b": "President", "bm": "Head of a republic/body", "q": "The court verdict set a new ___.", "ans": "Precedent"}, {"a": "Prescribe", "am": "Recommend medically/officially", "b": "Proscribe", "bm": "Forbid or ban officially", "q": "The doctor will ___ rest and fluids.", "ans": "Prescribe"}, {"a": "Right", "am": "Correct / entitlement", "b": "Rite", "bm": "Religious ceremony/ritual", "q": "They performed the traditional ___.", "ans": "Rite"}, {"a": "Role", "am": "Function or part played", "b": "Roll", "bm": "List of names / move by turning", "q": "Revision plays a vital ___ in Tier-2.", "ans": "Role"}, {"a": "Soar", "am": "Fly or rise high quickly", "b": "Sore", "bm": "Painful / tender", "q": "Confidence will ___ after 90% gates.", "ans": "Soar"}, {"a": "Tail", "am": "Rear part of an animal", "b": "Tale", "bm": "Story or narrative", "q": "The old captain told an exciting ___.", "ans": "Tale"}, {"a": "Waive", "am": "Give up a right or fee", "b": "Wave", "bm": "Gesture / sea swell", "q": "The board agreed to ___ the late fee.", "ans": "Waive"}, {"a": "Weather", "am": "Atmospheric condition", "b": "Whether", "bm": "Conjunction: if / choice", "q": "Check ___ the formula holds for negatives.", "ans": "Whether"}];
    const OWS_40 = [{"c": "Places", "w": "Apiary", "d": "A place where bees are kept"}, {"c": "Places", "w": "Aviary", "d": "A large cage or building where birds are kept"}, {"c": "Places", "w": "Aquarium", "d": "A glass tank where fish and aquatic life are kept"}, {"c": "Places", "w": "Arsenal", "d": "A place where weapons and ammunition are stored"}, {"c": "Places", "w": "Granary", "d": "A storehouse for threshed grain"}, {"c": "Places", "w": "Hangar", "d": "A large building where aircraft are housed"}, {"c": "Places", "w": "Archives", "d": "A place where historical records/documents are kept"}, {"c": "Places", "w": "Mint", "d": "A place where coins/currency are officially made"}, {"c": "Groups", "w": "Constellation", "d": "A group of stars forming a recognizable pattern"}, {"c": "Groups", "w": "Fleet", "d": "A group of ships or vehicles under one command"}, {"c": "Groups", "w": "Cavalcade", "d": "A formal procession of people on horses or in cars"}, {"c": "Groups", "w": "Shoal", "d": "A large group of fish swimming together"}, {"c": "Groups", "w": "Bouquet", "d": "An arranged bunch of flowers"}, {"c": "Groups", "w": "Troupe", "d": "A group of dancers, actors, or performers"}, {"c": "Groups", "w": "Jury", "d": "A body of people sworn to give a verdict in court"}, {"c": "Groups", "w": "Caravan", "d": "A group of travelers crossing a desert together"}, {"c": "People", "w": "Stoic", "d": "One who endures pain or hardship without complaining"}, {"c": "People", "w": "Veteran", "d": "A person with long experience in a field or military"}, {"c": "People", "w": "Fastidious", "d": "Hard to please; overly attentive to small details"}, {"c": "People", "w": "Connoisseur", "d": "An expert judge in matters of art, food, or taste"}, {"c": "People", "w": "Dilettante", "d": "A dabbler in art/knowledge lacking serious commitment"}, {"c": "People", "w": "Mercenary", "d": "A soldier who fights purely for money"}, {"c": "People", "w": "Polyglot", "d": "A person who knows and speaks several languages"}, {"c": "People", "w": "Ambidextrous", "d": "Able to use both hands with equal skill"}, {"c": "People", "w": "Teetotaller", "d": "One who completely abstains from alcoholic drinks"}, {"c": "People", "w": "Samaritan", "d": "A charitable person who helps strangers in distress"}, {"c": "People", "w": "Novice", "d": "A beginner or newcomer inexperienced in a job"}, {"c": "People", "w": "Cartographer", "d": "A person who draws or produces maps"}, {"c": "Misc PYQ", "w": "Verbatim", "d": "In exactly the same words as originally used"}, {"c": "Misc PYQ", "w": "Redundant", "d": "No longer needed or useful; superfluous"}, {"c": "Misc PYQ", "w": "Inevitable", "d": "Certain to happen; unavoidable"}, {"c": "Misc PYQ", "w": "Infallible", "d": "Incapable of making mistakes or failing"}, {"c": "Misc PYQ", "w": "Illegible", "d": "Handwriting that cannot be read"}, {"c": "Misc PYQ", "w": "Indelible", "d": "Making marks that cannot be removed or erased"}, {"c": "Misc PYQ", "w": "Incorrigible", "d": "Too bad to be corrected, improved, or reformed"}, {"c": "Misc PYQ", "w": "Extempore", "d": "Spoken or done without prior preparation"}, {"c": "Misc PYQ", "w": "Solemn", "d": "Formal, dignified, and deeply sincere"}, {"c": "Misc PYQ", "w": "Ubiquitous", "d": "Present, appearing, or found everywhere"}, {"c": "Misc PYQ", "w": "Obituary", "d": "A notice of a person's death with a brief bio"}, {"c": "Misc PYQ", "w": "Pseudonym", "d": "A fictitious name used by an author"}];
    let vbExtraQuiz = null; // { kind, items, idx, score, answered, done }

    function startExtraPackQuiz(kind) {
      const pick = (arr, n) => arr.slice().sort(() => Math.random() - 0.5).slice(0, n);
      if (kind === 'idioms') {
        const chosen = pick(IDIOMS_50, 10);
        vbExtraQuiz = {
          kind, idx: 0, score: 0, answered: false,
          items: chosen.map(it => {
            const wrong = pick(IDIOMS_50.filter(x => x.i !== it.i), 3).map(x => x.m);
            const opts = [it.m, ...wrong].sort(() => Math.random() - 0.5);
            return { prompt: `Meaning of: "${it.i}"`, opts, ans: opts.indexOf(it.m), exp: it.e };
          })
        };
      } else if (kind === 'homonyms') {
        const chosen = pick(HOMONYMS_30, 10);
        vbExtraQuiz = {
          kind, idx: 0, score: 0, answered: false,
          items: chosen.map(it => {
            const opts = [it.a, it.b].sort(() => Math.random() - 0.5);
            return { prompt: it.q, opts, ans: opts.indexOf(it.ans), exp: `${it.a} = ${it.am} | ${it.b} = ${it.bm}` };
          })
        };
      } else {
        const chosen = pick(OWS_40, 10);
        vbExtraQuiz = {
          kind, idx: 0, score: 0, answered: false,
          items: chosen.map(it => {
            const wrong = pick(OWS_40.filter(x => x.w !== it.w), 3).map(x => x.w);
            const opts = [it.w, ...wrong].sort(() => Math.random() - 0.5);
            return { prompt: it.d, opts, ans: opts.indexOf(it.w), exp: `Exact OWS: ${it.w} (${it.c})` };
          })
        };
      }
      renderVocabLab();
    }

    function renderExtraPack(container, kind) {
      if (vbExtraQuiz && vbExtraQuiz.kind === kind) {
        const q = vbExtraQuiz.items[vbExtraQuiz.idx];
        if (!q) {
          const pct = Math.round((vbExtraQuiz.score / vbExtraQuiz.items.length) * 100);
          container.innerHTML = `
            <div class="glass-card p-6 text-center space-y-3">
              <div class="text-2xl font-extrabold ${pct >= 80 ? 'text-emerald-700' : 'text-amber-700'}">Quiz Complete: ${vbExtraQuiz.score} / ${vbExtraQuiz.items.length} (${pct}%)</div>
              <div class="flex justify-center gap-2">
                <button type="button" id="vbExRetryBtn" class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-extrabold">Try New 10-Q Set</button>
                <button type="button" id="vbExExitBtn" class="px-4 py-2 rounded-xl bg-slate-200 text-slate-800 text-xs font-bold">Back to List</button>
              </div>
            </div>`;
          document.getElementById('vbExRetryBtn').addEventListener('click', () => startExtraPackQuiz(kind));
          document.getElementById('vbExExitBtn').addEventListener('click', () => { vbExtraQuiz = null; renderVocabLab(); });
          return;
        }
        container.innerHTML = `
          <div class="glass-card p-5 space-y-4">
            <div class="flex items-center justify-between text-xs font-extrabold">
              <span class="text-indigo-700">Q${vbExtraQuiz.idx + 1} / ${vbExtraQuiz.items.length}</span>
              <span class="text-emerald-700">Score: ${vbExtraQuiz.score}</span>
              <button type="button" id="vbExExitBtn" class="text-slate-500 hover:text-rose-600">Exit Quiz</button>
            </div>
            <div class="p-4 rounded-2xl bg-slate-900 text-white text-sm sm:text-base font-extrabold">${esc(q.prompt)}</div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              ${q.opts.map((opt, oi) => `<button type="button" data-vb-exq-opt="${oi}" class="vb-exq-btn p-3 rounded-xl border border-slate-300 bg-white hover:border-indigo-500 text-left text-xs font-bold transition">${esc(opt)}</button>`).join('')}
            </div>
            <div id="vbExqFb" class="hidden text-xs font-bold p-3 rounded-xl"></div>
            <div class="flex justify-end">
              <button type="button" id="vbExqNextBtn" class="hidden px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Next →</button>
            </div>
          </div>`;
        document.getElementById('vbExExitBtn').addEventListener('click', () => { vbExtraQuiz = null; renderVocabLab(); });
        document.getElementById('vbExqNextBtn').addEventListener('click', () => {
          vbExtraQuiz.idx++; vbExtraQuiz.answered = false; renderVocabLab();
        });
        container.querySelectorAll('.vb-exq-btn').forEach(btn => btn.addEventListener('click', () => {
          if (vbExtraQuiz.answered) return;
          vbExtraQuiz.answered = true;
          const picked = Number(btn.dataset.vbExqOpt);
          const ok = picked === q.ans;
          if (ok) vbExtraQuiz.score++;
          else pushVocabMissToSrs(q.prompt, q.exp, `CBT ${kind.toUpperCase()} 10-Q Quiz`);
          container.querySelectorAll('.vb-exq-btn').forEach((b, bi) => {
            if (bi === q.ans) b.className = 'vb-exq-btn p-3 rounded-xl border-2 border-emerald-500 bg-emerald-50 text-emerald-900 text-left text-xs font-extrabold';
            else if (bi === picked && !ok) b.className = 'vb-exq-btn p-3 rounded-xl border-2 border-rose-500 bg-rose-50 text-rose-900 text-left text-xs font-bold';
          });
          const fb = document.getElementById('vbExqFb');
          fb.className = `text-xs font-bold p-3 rounded-xl ${ok ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'}`;
          fb.textContent = `${ok ? '✓ Correct! ' : '✗ '}${q.exp}`;
          document.getElementById('vbExqNextBtn').classList.remove('hidden');
        }));
        return;
      }

      const sq = (vbSearch || '').trim().toLowerCase();
      if (kind === 'idioms') {
        const list = IDIOMS_50.filter(x => !sq || `${x.i} ${x.m} ${x.c}`.toLowerCase().includes(sq));
        container.innerHTML = `
          <div class="glass-card p-4 flex flex-wrap items-center justify-between gap-2 border-l-4 border-l-amber-500">
            <div><h3 class="text-sm font-extrabold text-slate-900">Top 50 SSC CGL Idioms &amp; Phrases (Grouped by Theme)</h3><p class="text-[11px] text-slate-500">Learn in theme clusters (Colors, Animals, Body Parts) instead of alphabetical lists.</p></div>
            <button type="button" id="vbStartPackQuiz" class="px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-extrabold">⚡ Start 10-Q Blind Quiz</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
            ${list.map(x => `<div class="p-3.5 rounded-2xl bg-white border border-slate-200 space-y-1">
              <div class="flex items-center justify-between gap-2"><span class="text-xs font-extrabold text-slate-900">${esc(x.i)}</span><span class="px-1.5 py-0.5 rounded bg-amber-50 text-amber-800 border border-amber-200 text-[9px] font-extrabold shrink-0">${esc(x.c)}</span></div>
              <div class="text-xs font-semibold text-emerald-800">${esc(x.m)}</div>
              <div class="text-[11px] italic text-slate-500">"${esc(x.e)}"</div>
            </div>`).join('')}
          </div>`;
      } else if (kind === 'homonyms') {
        const list = HOMONYMS_30.filter(x => !sq || `${x.a} ${x.am} ${x.b} ${x.bm}`.toLowerCase().includes(sq));
        container.innerHTML = `
          <div class="glass-card p-4 flex flex-wrap items-center justify-between gap-2 border-l-4 border-l-sky-500">
            <div><h3 class="text-sm font-extrabold text-slate-900">Top 30 SSC CGL Homonym &amp; Confusing Pairs</h3><p class="text-[11px] text-slate-500">Side-by-side contrasts to eliminate negative marking in Fill-in-the-Blanks.</p></div>
            <button type="button" id="vbStartPackQuiz" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-extrabold">⚡ Start 10-Q Fill-in Quiz</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            ${list.map(x => `<div class="p-3.5 rounded-2xl bg-white border border-slate-200 space-y-1.5">
              <div class="grid grid-cols-2 gap-2 text-xs">
                <div class="p-2 rounded-xl bg-sky-50 border border-sky-200"><div class="font-extrabold text-sky-900">${esc(x.a)}</div><div class="text-[10px] text-slate-700">${esc(x.am)}</div></div>
                <div class="p-2 rounded-xl bg-rose-50 border border-rose-200"><div class="font-extrabold text-rose-900">${esc(x.b)}</div><div class="text-[10px] text-slate-700">${esc(x.bm)}</div></div>
              </div>
              <div class="text-[11px] text-slate-600">Cue: <span class="italic">"${esc(x.q)}"</span> → <strong class="text-emerald-700">${esc(x.ans)}</strong></div>
            </div>`).join('')}
          </div>`;
      } else {
        const list = OWS_40.filter(x => !sq || `${x.w} ${x.d} ${x.c}`.toLowerCase().includes(sq));
        container.innerHTML = `
          <div class="glass-card p-4 flex flex-wrap items-center justify-between gap-2 border-l-4 border-l-violet-500">
            <div><h3 class="text-sm font-extrabold text-slate-900">Top 40 Non-Root One-Word Substitutions (OWS)</h3><p class="text-[11px] text-slate-500">Places, Groups, People &amp; Misc PYQ terms not covered by root words.</p></div>
            <button type="button" id="vbStartPackQuiz" class="px-3.5 py-2 rounded-xl bg-violet-600 hover:bg-violet-700 text-white text-xs font-extrabold">⚡ Start 10-Q OWS Quiz</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-2.5">
            ${list.map(x => `<div class="p-3 rounded-2xl bg-white border border-slate-200 space-y-1">
              <div class="flex items-center justify-between gap-2"><span class="text-xs font-extrabold text-violet-900">${esc(x.w)}</span><span class="px-1.5 py-0.5 rounded bg-violet-50 text-violet-700 border border-violet-200 text-[9px] font-extrabold shrink-0">${esc(x.c)}</span></div>
              <div class="text-[11px] text-slate-700">${esc(x.d)}</div>
            </div>`).join('')}
          </div>`;
      }
      const startQ = document.getElementById('vbStartPackQuiz');
      if (startQ) startQ.addEventListener('click', () => startExtraPackQuiz(kind));
    }


    // Offline Browser SpeechSynthesis Audio Pronunciation
    function speakVocabWord(word) {
      if (!word || typeof window === 'undefined' || !('speechSynthesis' in window)) {
        showToast('Audio not supported in this browser');
        return;
      }
      try {
        window.speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(String(word));
        u.lang = 'en-IN';
        u.rate = 0.88;
        window.speechSynthesis.speak(u);
      } catch (e) {}
    }

    function bumpVocabStreak() {
      const today = new Date().toISOString().slice(0, 10);
      if (vocabState.lastPracticeDate === today) return;
      const y = new Date();
      y.setDate(y.getDate() - 1);
      const yStr = y.toISOString().slice(0, 10);
      vocabState.streak = (vocabState.lastPracticeDate === yStr) ? (Number(vocabState.streak || 0) + 1) : 1;
      vocabState.lastPracticeDate = today;
      saveVocabState();
    }

    function isSessionReviewDue(sessionId) {
      const sc = vocabState.sessionScores && vocabState.sessionScores[sessionId];
      const dtStr = vocabState.sessionDates && vocabState.sessionDates[sessionId];
      if (!sc || sc < 80 || !dtStr) return false;
      const days = Math.floor((Date.now() - new Date(dtStr).getTime()) / 86400000);
      return days === 1 || days === 3 || days >= 7;
    }

    let vbBossTimerId = null;
    function stopBossTimer() {
      if (vbBossTimerId) { clearInterval(vbBossTimerId); vbBossTimerId = null; }
    }

    function startVocabExamBossQuiz() {
      stopBossTimer();
      const pool = [];
      const pick = (arr, n) => arr.slice().sort(() => Math.random() - 0.5).slice(0, n);
      // Mix from all 18 root sessions
      const allRootWords = [];
      VOCAB_SESSIONS.forEach(s => s.words.forEach(w => allRootWords.push({ ...w, sNum: s.num })));
      pick(allRootWords, 8).forEach(w => {
        const wrong = pick(allRootWords.filter(x => x.w !== w.w), 3).map(x => x.mean);
        const opts = [w.mean, ...wrong].sort(() => Math.random() - 0.5);
        pool.push({ tag: `Root S${w.sNum}`, prompt: `Meaning of "${w.w}" (${w.roots})?`, opts, ans: opts.indexOf(w.mean), exp: `${w.w}: ${w.mean}` });
      });
      pick(IDIOMS_50, 4).forEach(it => {
        const wrong = pick(IDIOMS_50.filter(x => x.i !== it.i), 3).map(x => x.m);
        const opts = [it.m, ...wrong].sort(() => Math.random() - 0.5);
        pool.push({ tag: 'Idiom', prompt: `Idiom: "${it.i}"`, opts, ans: opts.indexOf(it.m), exp: it.e });
      });
      pick(HOMONYMS_30, 4).forEach(it => {
        const opts = [it.a, it.b].sort(() => Math.random() - 0.5);
        pool.push({ tag: 'Homonym', prompt: it.q, opts, ans: opts.indexOf(it.ans), exp: `${it.a}: ${it.am} | ${it.b}: ${it.bm}` });
      });
      pick(OWS_40, 4).forEach(it => {
        const wrong = pick(OWS_40.filter(x => x.w !== it.w), 3).map(x => x.w);
        const opts = [it.w, ...wrong].sort(() => Math.random() - 0.5);
        pool.push({ tag: 'OWS', prompt: it.d, opts, ans: opts.indexOf(it.w), exp: `OWS: ${it.w}` });
      });
      vbMode = 'boss';
      vbExtraQuiz = { kind: 'boss', items: pool.sort(() => Math.random() - 0.5), idx: 0, score: 0, answered: false, timeLeft: 15 };
      renderVocabLab();
    }

    function renderDailyMissionHUD() {
      const today = new Date().toISOString().slice(0, 10);
      const streakEl = document.getElementById('vbStreakBadge');
      if (streakEl) streakEl.textContent = `🔥 ${vocabState.streak || 0}d Streak`;
      const doneRec = (vocabState.dailyChecks && vocabState.dailyChecks[today]) || {};
      const nextSess = VOCAB_SESSIONS.find(s => (vocabState.sessionScores[s.id] || 0) < 80) || VOCAB_SESSIONS[0];
      const checks = [
        !!doneRec.session || (vocabState.sessionScores[nextSess.id] >= 80 && vocabState.sessionDates[nextSess.id] === today),
        !!doneRec.idioms,
        !!doneRec.homonyms,
        !!doneRec.ows
      ];
      const doneN = checks.filter(Boolean).length;
      const progEl = document.getElementById('vbDailyProgText');
      if (progEl) progEl.textContent = `${doneN} / 4 Done`;
      const txtEl = document.getElementById('vbDailyMissionText');
      if (txtEl) {
        txtEl.innerHTML = `Target: <strong>S${nextSess.num} (${esc(nextSess.title)})</strong> + <strong>5 Idioms</strong> + <strong>3 Homonyms</strong> + <strong>5 OWS</strong>`;
      }
    }

    function renderVocabLab() {
      vbRepeated = vocabState.repeated || {};
      renderDailyMissionHUD();
      const totalWords = VOCAB_SESSIONS.reduce((acc, s) => acc + s.words.length, 0);
      const masteredCount = Object.keys(vocabState.masteredWords || {}).filter(k => vocabState.masteredWords[k]).length;
      const doneSessions = VOCAB_SESSIONS.filter(s => (vocabState.sessionScores[s.id] || 0) >= 80).length;

      const sdEl = document.getElementById('vbSessionsDone');
      if (sdEl) sdEl.textContent = `${doneSessions} / ${VOCAB_SESSIONS.length}`;
      const wmEl = document.getElementById('vbWordsMastered');
      if (wmEl) wmEl.textContent = `${masteredCount} / ${totalWords}`;
      const bsEl = document.getElementById('vbBestScore');
      if (bsEl) bsEl.textContent = vocabState.lastScore || '—';

      const pillsEl = document.getElementById('vbSessionPills');
      if (pillsEl) {
        pillsEl.innerHTML = VOCAB_SESSIONS.map((s, idx) => {
          const active = idx === vbActiveIdx;
          const sc = vocabState.sessionScores[s.id];
          const passed = sc !== undefined && sc >= 80;
          return `<button type="button" data-vb-sidx="${idx}" class="vb-session-btn px-3 py-1.5 rounded-xl text-xs font-bold transition ${active ? 'bg-emerald-400 text-slate-950 font-extrabold' : (passed ? 'bg-emerald-500/20 text-emerald-200 border border-emerald-400/30' : 'bg-white/10 text-slate-200 hover:bg-white/20')}">
            ${isSessionReviewDue(s.id) ? '🔁 ' : (passed ? '✓ ' : '')}S${s.num}: ${esc(s.title)}${sc !== undefined ? ` (${sc}%)` : ''}${isSessionReviewDue(s.id) ? ' · Due' : ''}
          </button>`;
        }).join('');
      }

      document.querySelectorAll('#vbModeBar .vb-mode-btn').forEach(btn => {
        const act = btn.dataset.vbMode === vbMode;
        btn.className = `vb-mode-btn px-3.5 py-1.5 rounded-xl text-xs transition ${act ? 'font-extrabold bg-white text-emerald-700 shadow-sm' : 'font-bold text-slate-600 hover:text-slate-900'}`;
      });

      const container = document.getElementById('vbContent');
      if (!container) return;

      if (vbMode === 'boss' && vbExtraQuiz && vbExtraQuiz.kind === 'boss') {
        const q = vbExtraQuiz.items[vbExtraQuiz.idx];
        stopBossTimer();
        if (!q) {
          const pct = Math.round((vbExtraQuiz.score / vbExtraQuiz.items.length) * 100);
          bumpVocabStreak();
          container.innerHTML = `<div class="glass-card p-6 text-center space-y-3">
            <div class="text-2xl font-extrabold ${pct >= 75 ? 'text-emerald-700' : 'text-amber-700'}">🎯 Exam Boss Done: ${vbExtraQuiz.score} / ${vbExtraQuiz.items.length} (${pct}%)</div>
            <p class="text-xs text-slate-600">All misses were auto-sent to your SRS Flashcards deck.</p>
            <div class="flex justify-center gap-2">
              <button type="button" id="vbBossRetry" class="px-4 py-2 rounded-xl bg-rose-600 text-white text-xs font-extrabold">Run New 20-Q Boss</button>
              <button type="button" id="vbBossExit" class="px-4 py-2 rounded-xl bg-slate-200 text-slate-800 text-xs font-bold">Back to Sessions</button>
            </div>
          </div>`;
          document.getElementById('vbBossRetry').addEventListener('click', startVocabExamBossQuiz);
          document.getElementById('vbBossExit').addEventListener('click', () => { vbMode = 'study'; vbExtraQuiz = null; renderVocabLab(); });
          return;
        }
        vbExtraQuiz.timeLeft = 15;
        container.innerHTML = `<div class="glass-card p-5 space-y-4 border-l-4 border-l-rose-600">
          <div class="flex items-center justify-between text-xs font-extrabold flex-wrap gap-2">
            <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800">🎯 Exam Boss • ${esc(q.tag)} • Q${vbExtraQuiz.idx + 1}/${vbExtraQuiz.items.length}</span>
            <span id="vbBossTimer" class="px-2.5 py-0.5 rounded-full bg-slate-900 text-amber-300 font-mono">⏱ 15s</span>
            <span class="text-emerald-700">Score: ${vbExtraQuiz.score}</span>
            <button type="button" id="vbBossExit" class="text-slate-500 hover:text-rose-600">Exit</button>
          </div>
          <div class="p-4 rounded-2xl bg-slate-900 text-white text-sm sm:text-base font-extrabold">${esc(q.prompt)}</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            ${q.opts.map((opt, oi) => `<button type="button" data-vb-boss-opt="${oi}" class="vb-boss-btn p-3 rounded-xl border border-slate-300 bg-white hover:border-indigo-500 text-left text-xs font-bold transition">${esc(opt)}</button>`).join('')}
          </div>
          <div id="vbBossFb" class="hidden text-xs font-bold p-3 rounded-xl"></div>
          <div class="flex justify-end"><button type="button" id="vbBossNext" class="hidden px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Next →</button></div>
        </div>`;
        vbBossTimerId = setInterval(() => {
          if (!vbExtraQuiz || vbExtraQuiz.answered) return;
          vbExtraQuiz.timeLeft--;
          const tEl = document.getElementById('vbBossTimer');
          if (tEl) {
            tEl.textContent = `⏱ ${Math.max(0, vbExtraQuiz.timeLeft)}s`;
            if (vbExtraQuiz.timeLeft <= 5) tEl.className = 'px-2.5 py-0.5 rounded-full bg-rose-600 text-white font-mono';
          }
          if (vbExtraQuiz.timeLeft <= 0) {
            stopBossTimer();
            vbExtraQuiz.answered = true;
            pushVocabMissToSrs(q.prompt, q.exp, `CBT Boss ${q.tag}`);
            const fb = document.getElementById('vbBossFb');
            if (fb) {
              fb.className = 'text-xs font-bold p-3 rounded-xl bg-rose-50 text-rose-800 border border-rose-200';
              fb.textContent = `⏱ Time up! ${q.exp}`;
            }
            const nx = document.getElementById('vbBossNext');
            if (nx) nx.classList.remove('hidden');
          }
        }, 1000);
        document.getElementById('vbBossExit').addEventListener('click', () => { stopBossTimer(); vbMode = 'study'; vbExtraQuiz = null; renderVocabLab(); });
        document.getElementById('vbBossNext').addEventListener('click', () => { vbExtraQuiz.idx++; vbExtraQuiz.answered = false; renderVocabLab(); });
        container.querySelectorAll('.vb-boss-btn').forEach(btn => btn.addEventListener('click', () => {
          if (vbExtraQuiz.answered) return;
          stopBossTimer();
          vbExtraQuiz.answered = true;
          const pick = Number(btn.dataset.vbBossOpt);
          const ok = pick === q.ans;
          if (ok) vbExtraQuiz.score++;
          else pushVocabMissToSrs(q.prompt, q.exp, `CBT Boss ${q.tag}`);
          container.querySelectorAll('.vb-boss-btn').forEach((b, bi) => {
            if (bi === q.ans) b.className = 'vb-boss-btn p-3 rounded-xl border-2 border-emerald-500 bg-emerald-50 text-emerald-900 text-left text-xs font-extrabold';
            else if (bi === pick && !ok) b.className = 'vb-boss-btn p-3 rounded-xl border-2 border-rose-500 bg-rose-50 text-rose-900 text-left text-xs font-bold';
          });
          const fb = document.getElementById('vbBossFb');
          fb.className = `text-xs font-bold p-3 rounded-xl ${ok ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'}`;
          fb.textContent = `${ok ? '✓ Correct! ' : '✗ '}${q.exp}`;
          document.getElementById('vbBossNext').classList.remove('hidden');
        }));
        return;
      }

      if (vbMode === 'idioms' || vbMode === 'homonyms' || vbMode === 'ows') {
        renderExtraPack(container, vbMode);
        return;
      }

      // Global search across all 50 words
      const q = (vbSearch || '').trim().toLowerCase();
      if (q) {
        const hits = [];
        VOCAB_SESSIONS.forEach(s => {
          s.words.forEach(wd => {
            const blob = `${wd.w} ${wd.roots} ${wd.mean} ${(wd.syn||[]).join(' ')} ${(wd.ant||[]).join(' ')} ${s.title}`.toLowerCase();
            if (blob.includes(q)) hits.push({ ...wd, sessionNum: s.num, sessionTitle: s.title });
          });
        });
        if (!hits.length) {
          container.innerHTML = `<div class="glass-card p-6 text-center text-sm text-slate-500">No matches for "${esc(q)}".</div>`;
          return;
        }
        container.innerHTML = `<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">${hits.map(wd => renderVocabWordCard(wd, true)).join('')}</div>`;
        return;
      }

      const session = VOCAB_SESSIONS[vbActiveIdx];
      if (!session) return;

      if (vbMode === 'study') {
        const meta = WPME_META[session.id] || { narrative: '', traps: [], pron: {} };
        const repDone = session.words.filter(wd => vbRepeated[wd.w]).length;
        container.innerHTML = `
          <!-- Step 1: Conversational Root Explanation (Norman Lewis Style) -->
          <div class="glass-card p-4 sm:p-5 space-y-3 border-l-4 border-l-emerald-500">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <span class="text-[10px] font-extrabold uppercase tracking-wider text-emerald-700">Step 1 · Session Explanation</span>
                <h3 class="text-base font-extrabold text-slate-900">Session ${session.num}: ${esc(session.title)}</h3>
                <p class="text-xs text-slate-500">${esc(session.subtitle)}</p>
              </div>
              <button type="button" id="vbStartExBtn" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold">Skip to Drills →</button>
            </div>
            <div class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200 text-xs sm:text-[13px] leading-relaxed text-slate-800">
              ${meta.narrative}
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2 pt-1">
              ${session.roots.map(r => `
                <div class="p-2.5 rounded-xl bg-emerald-50/80 border border-emerald-200 text-center">
                  <div class="text-xs font-extrabold text-emerald-900">${esc(r.root)}</div>
                  <div class="text-[9px] uppercase font-bold text-emerald-600">${esc(r.origin)}</div>
                  <div class="text-[11px] font-semibold text-slate-700 mt-0.5">${esc(r.meaning)}</div>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- Step 2: Say It Aloud / Repeat Check -->
          <div class="glass-card p-4 sm:p-5 space-y-2.5 border-l-4 border-l-indigo-500">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <span class="text-[10px] font-extrabold uppercase tracking-wider text-indigo-700">Step 2 · Repeat &amp; Pronounce Aloud</span>
                <p class="text-xs text-slate-600">Read each word out loud with its syllable beat, then tap to check it off (${repDone}/${session.words.length} repeated).</p>
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              ${session.words.map(wd => {
                const done = !!vbRepeated[wd.w];
                const pr = (meta.pron && meta.pron[wd.w]) || wd.w.toUpperCase();
                return `<button type="button" data-vb-rep="${esc(wd.w)}" class="vb-rep-btn px-3 py-1.5 rounded-xl border text-left transition ${done ? 'bg-emerald-600 border-emerald-600 text-white' : 'bg-indigo-50/70 border-indigo-200 text-indigo-900 hover:bg-indigo-100'}">
                  <span class="text-xs font-extrabold capitalize">${done ? '✓ ' : ''}${esc(wd.w)}</span>
                  <span class="text-[10px] ml-1 ${done ? 'text-emerald-100' : 'text-indigo-500'}">(${esc(pr)})</span>
                </button>`;
              }).join('')}
            </div>
          </div>

          <!-- Step 3: Confusing Pairs & SSC Traps -->
          ${meta.traps && meta.traps.length ? `
            <div class="glass-card p-4 sm:p-5 space-y-2 border-l-4 border-l-rose-500 bg-rose-50/30">
              <span class="text-[10px] font-extrabold uppercase tracking-wider text-rose-700">Step 3 · Confusing Pairs (Don't Lose Negative Marks)</span>
              <ul class="space-y-1.5 text-xs text-slate-800 list-disc pl-5">
                ${meta.traps.map(t => `<li>${t}</li>`).join('')}
              </ul>
            </div>
          ` : ''}

          <!-- Word Cards with Root, Synonyms, Antonyms & Example -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3.5">
            ${session.words.map(wd => renderVocabWordCard(wd, false)).join('')}
          </div>
          <div class="flex justify-end">
            <button type="button" id="vbBottomExBtn" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-extrabold shadow-sm">Step 4: Start WPME Exercises (4 Drills) →</button>
          </div>
        `;
        const startEx = document.getElementById('vbStartExBtn');
        if (startEx) startEx.addEventListener('click', () => { vbMode = 'exercise'; renderVocabLab(); });
        const bottomEx = document.getElementById('vbBottomExBtn');
        if (bottomEx) bottomEx.addEventListener('click', () => { vbMode = 'exercise'; renderVocabLab(); window.scrollTo({ top: 0, behavior: 'smooth' }); });
      } else {
        renderVocabExercises(container, session);
      }
    }

    function renderVocabWordCard(wd, showSessionTag) {
      const mastered = !!vocabState.masteredWords[wd.w];
      return `
        <div class="p-4 rounded-2xl border transition space-y-2 ${mastered ? 'bg-emerald-50/60 border-emerald-300' : 'bg-white border-slate-200 hover:border-emerald-300'}">
          <div class="flex items-start justify-between gap-2">
            <div>
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="text-base font-extrabold text-slate-900 capitalize">${esc(wd.w)}</span><button type="button" data-vb-speak="${esc(wd.w)}" class="vb-speak-btn ml-1 px-1.5 py-0.5 rounded bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-[10px] font-bold" title="Hear pronunciation">🔊</button>
                <span class="text-[10px] font-bold text-slate-400 italic">${esc(wd.pos)}</span>
                ${showSessionTag ? `<span class="text-[9px] font-extrabold px-1.5 py-0.5 rounded bg-indigo-100 text-indigo-700">S${wd.sessionNum}</span>` : ''}
              </div>
              <div class="text-[10px] font-extrabold text-emerald-700 mt-0.5">${esc(wd.roots)}</div>
            </div>
            <button type="button" data-vb-master="${esc(wd.w)}" class="vb-master-btn px-2 py-1 rounded-lg text-[10px] font-extrabold transition ${mastered ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600 hover:bg-emerald-100 hover:text-emerald-800'}">${mastered ? '✓ Known' : 'Mark Known'}</button>
          </div>
          <p class="text-xs font-semibold text-slate-800 leading-snug">${esc(wd.mean)}</p>
          <div class="flex flex-wrap gap-1 text-[10px]">
            ${(wd.syn || []).map(x => `<span class="px-1.5 py-0.5 rounded bg-sky-50 text-sky-800 border border-sky-200 font-bold">Syn: ${esc(x)}</span>`).join('')}
            ${(wd.ant || []).map(x => `<span class="px-1.5 py-0.5 rounded bg-rose-50 text-rose-800 border border-rose-200 font-bold">Ant: ${esc(x)}</span>`).join('')}
          </div>
          <p class="text-[11px] text-slate-500 italic border-t border-slate-100 pt-1.5">"${esc(wd.ex)}"</p>
        </div>
      `;
    }

    function renderVocabExercises(container, session) {
      const matchWords = session.words.slice(0, 6);
      const shuffledMeans = matchWords.map(x => x.mean).slice().sort((a, b) => a.localeCompare(b));
      container.innerHTML = `
        <div class="space-y-4">
          <div id="vbGradeBanner" class="hidden p-4 rounded-2xl border text-sm font-extrabold"></div>

          <!-- Exercise A: Match the Column -->
          <div class="glass-card p-4 sm:p-5 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-900">Exercise A — Match the Column (6 Words)</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5">
              ${matchWords.map(wd => `
                <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-50 border border-slate-200">
                  <span class="text-xs font-extrabold text-slate-900 capitalize w-28 shrink-0">${esc(wd.w)}</span>
                  <select data-vb-match="${esc(wd.w)}" class="vb-match-sel flex-1 min-w-0 px-2 py-1.5 rounded-lg border border-slate-300 bg-white text-[11px]">
                    <option value="">Select meaning...</option>
                    ${shuffledMeans.map(m => `<option value="${esc(m)}" ${vbMatchSelections[wd.w] === m ? 'selected' : ''}>${esc(m)}</option>`).join('')}
                  </select>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- Exercise B: Signature WPME Yes/No Rapid Recall -->
          <div class="glass-card p-4 sm:p-5 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-900">Exercise B — YES / NO Rapid Check (WPME Signature)</h3>
            <div class="space-y-2">
              ${session.yesno.map((item, i) => `
                <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-200">
                  <span class="text-xs font-semibold text-slate-800 flex-1 min-w-[200px]">${i + 1}. ${esc(item.q)}</span>
                  <div class="flex items-center gap-1.5 shrink-0">
                    <button type="button" data-vb-yn-idx="${i}" data-vb-yn-val="true" class="vb-yn-btn px-3 py-1 rounded-lg text-[11px] font-extrabold border transition ${vbYesNoAnswers[i] === true ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-700 border-slate-300'}">YES</button>
                    <button type="button" data-vb-yn-idx="${i}" data-vb-yn-val="false" class="vb-yn-btn px-3 py-1 rounded-lg text-[11px] font-extrabold border transition ${vbYesNoAnswers[i] === false ? 'bg-rose-600 text-white border-rose-600' : 'bg-white text-slate-700 border-slate-300'}">NO</button>
                  </div>
                  <div id="vbYnFb_${i}" class="w-full text-[11px] font-semibold hidden"></div>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- Exercise C: Root Clue Recall -->
          <div class="glass-card p-4 sm:p-5 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-900">Exercise C — Root Clue Recall (Type the Word)</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5">
              ${session.recall.map((item, i) => `
                <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 space-y-1.5">
                  <div class="text-xs font-bold text-slate-700">${esc(item.clue)}</div>
                  <input type="text" data-vb-rec-idx="${i}" placeholder="Type exact word..." class="vb-rec-inp w-full px-2.5 py-1.5 rounded-lg border border-slate-300 bg-white text-xs" />
                  <div id="vbRecFb_${i}" class="text-[11px] font-bold hidden"></div>
                </div>
              `).join('')}
            </div>
          </div>

          <!-- Exercise D: SSC Synonym / Antonym / OWS MCQ -->
          <div class="glass-card p-4 sm:p-5 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-900">Exercise D — SSC CGL Exam MCQ</h3>
            <div class="space-y-3">
              ${session.mcq.map((item, i) => `
                <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                  <div class="text-xs font-extrabold text-slate-800">${i + 1}. ${esc(item.q)}</div>
                  <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5">
                    ${item.opts.map((opt, oi) => `
                      <button type="button" data-vb-mcq-idx="${i}" data-vb-mcq-opt="${oi}" class="vb-mcq-btn px-2.5 py-1.5 rounded-lg text-[11px] font-bold border text-left transition ${vbMcqSelections[i] === oi ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-white text-slate-700 border-slate-300 hover:border-indigo-400'}">${esc(opt)}</button>
                    `).join('')}
                  </div>
                  <div id="vbMcqFb_${i}" class="text-[11px] font-bold hidden"></div>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2">
            <button type="button" id="vbBackStudyBtn" class="px-3.5 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold">← Back to Study Notes</button>
            <button type="button" id="vbGradeBtn" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-extrabold shadow-md">Grade Session ${session.num} Exercises</button>
          </div>
        </div>
      `;

      const backBtn = document.getElementById('vbBackStudyBtn');
      if (backBtn) backBtn.addEventListener('click', () => { vbMode = 'study'; renderVocabLab(); });
      const gradeBtn = document.getElementById('vbGradeBtn');
      if (gradeBtn) gradeBtn.addEventListener('click', () => gradeVocabSession(session, gradeBtn));
    }

    function gradeVocabSession(session, originBtn) {
      let correct = 0;
      let total = 0;
      const matchWords = session.words.slice(0, 6);
      matchWords.forEach(wd => {
        total++;
        const sel = document.querySelector(`.vb-match-sel[data-vb-match="${wd.w}"]`);
        const val = sel ? sel.value : '';
        if (val === wd.mean) {
          correct++;
          if (sel) sel.className = 'vb-match-sel flex-1 min-w-0 px-2 py-1.5 rounded-lg border-2 border-emerald-500 bg-emerald-50 text-[11px] font-bold';
        } else {
          if (sel) sel.className = 'vb-match-sel flex-1 min-w-0 px-2 py-1.5 rounded-lg border-2 border-rose-400 bg-rose-50 text-[11px]';
        }
      });

      session.yesno.forEach((item, i) => {
        total++;
        const ok = vbYesNoAnswers[i] === item.ans;
        if (ok) correct++;
        const fb = document.getElementById(`vbYnFb_${i}`);
        if (fb) {
          fb.classList.remove('hidden');
          fb.className = `w-full text-[11px] font-semibold ${ok ? 'text-emerald-700' : 'text-rose-700'}`;
          fb.textContent = `${ok ? '✓' : '✗'} ${item.exp}`;
        }
      });

      session.recall.forEach((item, i) => {
        total++;
        const inp = document.querySelector(`.vb-rec-inp[data-vb-rec-idx="${i}"]`);
        const val = (inp ? inp.value : '').trim().toLowerCase();
        const ok = val === item.ans.toLowerCase();
        if (ok) correct++;
        const fb = document.getElementById(`vbRecFb_${i}`);
        if (fb) {
          fb.classList.remove('hidden');
          fb.className = `text-[11px] font-bold ${ok ? 'text-emerald-700' : 'text-rose-700'}`;
          fb.textContent = ok ? `✓ Exact: ${item.ans}` : `✗ Answer: ${item.ans}`;
          if (!ok) pushVocabMissToSrs(item.clue, `Word: ${item.ans}`, `WPME Session ${session.num} Recall`);
        }
      });

      session.mcq.forEach((item, i) => {
        total++;
        const ok = vbMcqSelections[i] === item.ans;
        if (ok) correct++;
        const fb = document.getElementById(`vbMcqFb_${i}`);
        if (fb) {
          fb.classList.remove('hidden');
          fb.className = `text-[11px] font-bold ${ok ? 'text-emerald-700' : 'text-rose-700'}`;
          fb.textContent = ok ? `✓ Correct: ${item.opts[item.ans]}` : `✗ Correct: ${item.opts[item.ans]}`;
        }
      });

      const pct = Math.round((correct / total) * 100);
      vocabState.sessionScores[session.id] = Math.max(vocabState.sessionScores[session.id] || 0, pct);
      if (pct >= 80) vocabState.sessionDates[session.id] = new Date().toISOString().slice(0, 10);
      bumpVocabStreak();
      vocabState.lastScore = `${correct}/${total} (${pct}%)`;
      if (pct >= 80) {
        session.words.forEach(wd => { vocabState.masteredWords[wd.w] = true; });
        if (typeof spawnRmConfetti === 'function') spawnRmConfetti(originBtn);
      }
      saveVocabState();
      const banner = document.getElementById('vbGradeBanner');
      if (banner) {
        banner.classList.remove('hidden');
        banner.className = `p-4 rounded-2xl border text-sm font-extrabold ${pct >= 80 ? 'bg-emerald-50 border-emerald-300 text-emerald-900' : 'bg-amber-50 border-amber-300 text-amber-900'}`;
        banner.textContent = pct >= 80
          ? `🎉 Session ${session.num} Cleared! Score: ${correct} / ${total} (${pct}%) — All ${session.words.length} words marked Mastered!`
          : `Score: ${correct} / ${total} (${pct}%). Aim for 80%+ to lock this session — check highlighted corrections below.`;
        banner.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
      document.getElementById('vbSessionsDone').textContent = `${VOCAB_SESSIONS.filter(s => (vocabState.sessionScores[s.id] || 0) >= 80).length} / ${VOCAB_SESSIONS.length}`;
      const totalW = VOCAB_SESSIONS.reduce((acc, s) => acc + s.words.length, 0);
      document.getElementById('vbWordsMastered').textContent = `${Object.keys(vocabState.masteredWords).filter(k => vocabState.masteredWords[k]).length} / ${totalW}`;
      document.getElementById('vbBestScore').textContent = vocabState.lastScore;
    }


    const vbPillsEl = document.getElementById('vbSessionPills');
    if (vbPillsEl) vbPillsEl.addEventListener('click', e => {
      const btn = e.target.closest('.vb-session-btn');
      if (!btn) return;
      vbActiveIdx = Number(btn.dataset.vbSidx);
      vbYesNoAnswers = {}; vbMatchSelections = {}; vbMcqSelections = {};
      vbSearch = '';
      const sInp = document.getElementById('vbSearchInput');
      if (sInp) sInp.value = '';
      renderVocabLab();
    });
    const vbModeEl = document.getElementById('vbModeBar');
    if (vbModeEl) vbModeEl.addEventListener('click', e => {
      const btn = e.target.closest('.vb-mode-btn');
      if (btn && btn.dataset.vbMode) { if (typeof stopBossTimer === 'function') stopBossTimer(); vbMode = btn.dataset.vbMode; vbExtraQuiz = null; renderVocabLab(); }
    });
    const vbSearchEl = document.getElementById('vbSearchInput');
    if (vbSearchEl) vbSearchEl.addEventListener('input', () => {
      vbSearch = vbSearchEl.value;
      renderVocabLab();
    });
    const vbContentEl = document.getElementById('vbContent');
    if (vbContentEl) {
      vbContentEl.addEventListener('click', e => {
        const repBtn = e.target.closest('.vb-rep-btn');
        const spkBtn = e.target.closest('.vb-speak-btn');
        if (spkBtn) {
          speakVocabWord(spkBtn.dataset.vbSpeak);
          return;
        }
        if (repBtn) {
          const rw = repBtn.dataset.vbRep;
          vocabState.repeated = vocabState.repeated || {};
          vocabState.repeated[rw] = !vocabState.repeated[rw];
          vbRepeated = vocabState.repeated;
          if (vocabState.repeated[rw]) { speakVocabWord(rw); bumpVocabStreak(); }
          saveVocabState();
          renderVocabLab();
          return;
        }
        const mBtn = e.target.closest('.vb-master-btn');
        if (mBtn) {
          const w = mBtn.dataset.vbMaster;
          vocabState.masteredWords[w] = !vocabState.masteredWords[w];
          saveVocabState();
          renderVocabLab();
          return;
        }
        const ynBtn = e.target.closest('.vb-yn-btn');
        if (ynBtn) {
          const idx = Number(ynBtn.dataset.vbYnIdx);
          const val = ynBtn.dataset.vbYnVal === 'true';
          vbYesNoAnswers[idx] = val;
          renderVocabLab();
          return;
        }
        const mcqBtn = e.target.closest('.vb-mcq-btn');
        if (mcqBtn) {
          const idx = Number(mcqBtn.dataset.vbMcqIdx);
          const opt = Number(mcqBtn.dataset.vbMcqOpt);
          vbMcqSelections[idx] = opt;
          renderVocabLab();
          return;
        }
      });
      vbContentEl.addEventListener('change', e => {
        if (e.target.classList.contains('vb-match-sel')) {
          vbMatchSelections[e.target.dataset.vbMatch] = e.target.value;
        }
      });
    }

    // CBT Sub-Mode Switcher: CBT Tests vs Embedded Word Power Vocab Builder
    const cbtSubBarEl = document.getElementById('cbtSubModeBar');
    if (cbtSubBarEl) cbtSubBarEl.addEventListener('click', e => {
      const btn = e.target.closest('.cbt-sub-btn');
      if (!btn) return;
      const mode = btn.dataset.cbtSub;
      const homeEl = document.getElementById('cbtHomeView');
      const runEl = document.getElementById('cbtRunnerView');
      const revEl = document.getElementById('cbtResultView');
      const vEl = document.getElementById('cbtVocabPanel');
      cbtSubBarEl.querySelectorAll('.cbt-sub-btn').forEach(b => {
        const act = b.dataset.cbtSub === mode;
        b.className = `cbt-sub-btn px-3.5 py-1.5 rounded-lg text-xs transition ${act ? 'font-extrabold bg-white text-indigo-700 shadow-sm' : 'font-bold text-slate-600 hover:text-slate-900'}`;
      });
      if (mode === 'vocab') {
        if (homeEl) homeEl.classList.add('hidden');
        if (runEl) runEl.classList.add('hidden');
        if (revEl) revEl.classList.add('hidden');
        if (vEl) vEl.classList.remove('hidden');
        renderVocabLab();
      } else {
        if (typeof stopBossTimer === 'function') stopBossTimer();
        if (vEl) vEl.classList.add('hidden');
        if (homeEl) homeEl.classList.remove('hidden');
      }
    });
    renderVocabLab();

    const vbBossBtnEl = document.getElementById('vbQuickBossBtn');
    if (vbBossBtnEl) vbBossBtnEl.addEventListener('click', startVocabExamBossQuiz);
    const vbMarkDailyEl = document.getElementById('vbMarkDailyBtn');
    if (vbMarkDailyEl) vbMarkDailyEl.addEventListener('click', () => {
      const today = new Date().toISOString().slice(0, 10);
      vocabState.dailyChecks = vocabState.dailyChecks || {};
      vocabState.dailyChecks[today] = { session: true, idioms: true, homonyms: true, ows: true };
      bumpVocabStreak();
      saveVocabState();
      renderDailyMissionHUD();
      autoTickHabitByKeyword('english|vocab');
      showToast(`Today's Vocab Mission logged! 🔥 ${vocabState.streak}d Streak`);
    });
    const dashPulseEl = document.getElementById('dashPulseStrip');
    if (dashPulseEl) dashPulseEl.addEventListener('click', e => {
      const btn = e.target.closest('.dash-pulse-btn');
      if (!btn) return;
      switchTab(btn.dataset.pulseTab);
      if (btn.dataset.pulseSub === 'vocab') {
        const vbBtn = document.querySelector('#cbtSubModeBar .cbt-sub-btn[data-cbt-sub="vocab"]');
        if (vbBtn) vbBtn.click();
      }
    });
    const dashNextBtnEl = document.getElementById('dashSmartNextBtn');
    if (dashNextBtnEl) dashNextBtnEl.addEventListener('click', () => {
      switchTab(dashNextBtnEl.dataset.goTab || 'errors');
      if (dashNextBtnEl.dataset.goSub === 'vocab') {
        const vbBtn = document.querySelector('#cbtSubModeBar .cbt-sub-btn[data-cbt-sub="vocab"]');
        if (vbBtn) vbBtn.click();
      }
    });
    const dashBkBtnEl = document.getElementById('dashBackupNudgeBtn');
    if (dashBkBtnEl) dashBkBtnEl.addEventListener('click', triggerBackupDownload);

    // ==================== + ADD TOPIC CBT (ZERO-TECH GEMINI JSON IMPORTER) ====================
    const CUSTOM_CBT_KEY = 'ssc_smart_custom_cbt_v1';
    let customCbtSets = loadCustomCbtSets();

    function loadCustomCbtSets() {
      try {
        const raw = localStorage.getItem(CUSTOM_CBT_KEY);
        const arr = raw ? JSON.parse(raw) : [];
        return Array.isArray(arr) ? arr : [];
      } catch (e) { return []; }
    }

    function saveCustomCbtSets() {
      try { localStorage.setItem(CUSTOM_CBT_KEY, JSON.stringify(customCbtSets)); } catch (e) {}
    }

    function mergeCustomCbtSets() {
      if (typeof CBT_TESTS === 'undefined' || !Array.isArray(CBT_TESTS)) return;
      const existing = new Set(CBT_TESTS.map(t => t.id));
      customCbtSets.forEach(s => {
        if (s && s.id && !existing.has(s.id)) CBT_TESTS.push(s);
      });
      const subTestBtn = document.querySelector('#cbtSubModeBar .cbt-sub-btn[data-cbt-sub="tests"]');
      if (subTestBtn) subTestBtn.textContent = `🖥 CBT Tests (${CBT_TESTS.length} Sets)`;
    }

    function normalizeImportedAns(val) {
      if (typeof val === 'number' && val >= 0 && val <= 3) return ['A', 'B', 'C', 'D'][val];
      const s = String(val || '').trim().toUpperCase();
      if (['A', 'B', 'C', 'D'].includes(s)) return s;
      if (['0', '1', '2', '3'].includes(s)) return ['A', 'B', 'C', 'D'][Number(s)];
      return 'A';
    }

    function renderCustomCbtList() {
      const box = document.getElementById('ccCustomList');
      if (!box) return;
      if (!customCbtSets.length) {
        box.innerHTML = '<div class="text-slate-500">No custom sets added yet.</div>';
        return;
      }
      box.innerHTML = customCbtSets.map(s => `
        <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-50 border border-slate-200">
          <div class="min-w-0">
            <div class="font-extrabold text-slate-900 truncate">${esc(s.title)}</div>
            <div class="text-[10px] text-slate-500">${esc(s.subject)} • ${s.questions.length} Qs • ${s.durationMin}m • ${s.category === 'remediation' ? 'Remediation (90%)' : 'Practice (85%)'}</div>
          </div>
          <button type="button" data-del-custom-cbt="${esc(s.id)}" class="cc-del-btn px-2.5 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-[10px] font-extrabold shrink-0">Delete</button>
        </div>
      `).join('');
    }

    function showCcStatus(msg, ok) {
      const el = document.getElementById('ccStatusMsg');
      if (!el) return;
      el.className = `text-xs font-bold p-2.5 rounded-xl ${ok ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'}`;
      el.textContent = msg;
    }

    mergeCustomCbtSets();
    renderCustomCbtList();

    const openCcBtn = document.getElementById('openCustomCbtModalBtn');
    const closeCcBtn = document.getElementById('closeCustomCbtModalBtn');
    const ccModal = document.getElementById('customCbtModal');
    if (openCcBtn && ccModal) openCcBtn.addEventListener('click', () => { renderCustomCbtList(); ccModal.classList.remove('hidden'); });
    if (closeCcBtn && ccModal) closeCcBtn.addEventListener('click', () => ccModal.classList.add('hidden'));

    const ccCopyBtn = document.getElementById('ccCopyPromptBtn');
    if (ccCopyBtn) ccCopyBtn.addEventListener('click', async () => {
      const topic = (document.getElementById('ccTopicInput').value || 'Fundamental Rights').trim();
      const subj = document.getElementById('ccSubjectSel').value;
      const cnt = Number(document.getElementById('ccCountSel').value || 30);
      const cat = document.getElementById('ccCategorySel').value;
      const dur = cnt === 15 ? 10 : (cnt === 50 ? 30 : 20);
      const gate = cat === 'remediation' ? 90 : 85;
      const promptTxt = `Generate a single valid JSON object (no extra text outside JSON) for an SSC CGL Tier-1/2 CBT practice test on "${topic}" (${subj}), exactly ${cnt} PYQ-level MCQs with 1-line solutions. Use this exact schema:
{
  "title": "${topic} (${cnt} Qs)",
  "subject": "${subj}",
  "category": "${cat}",
  "shortDesc": "High-yield SSC CGL PYQ drill on ${topic}",
  "durationMin": ${dur},
  "targetPass": ${gate},
  "questions": [
    {
      "id": "Q1",
      "section": "${topic}",
      "q": "Question text?",
      "opts": ["Option A", "Option B", "Option C", "Option D"],
      "ans": "A",
      "exp": "Concise 1-line explanation."
    }
  ]
}`;
      try {
        await navigator.clipboard.writeText(promptTxt);
        showCcStatus('✓ Prompt copied! Paste it into Gemini, then paste Gemini\'s JSON reply below.', true);
      } catch (e) {
        document.getElementById('ccJsonInput').value = promptTxt;
        showCcStatus('Clipboard blocked — prompt placed in box below so you can copy it manually.', true);
      }
    });

    const ccSampleBtn = document.getElementById('ccSampleBtn');
    if (ccSampleBtn) ccSampleBtn.addEventListener('click', () => {
      document.getElementById('ccJsonInput').value = JSON.stringify({
        title: "Sample Polity Quick Drill (2 Qs)",
        subject: "General Awareness",
        category: "day_practice",
        shortDesc: "Tiny test import to verify CBT importer.",
        durationMin: 3,
        targetPass: 85,
        questions: [
          { id: "Q1", section: "Polity", q: "Which Article abolishes Untouchability in India?", opts: ["Article 14", "Article 17", "Article 19", "Article 21"], ans: "B", exp: "Article 17 abolishes Untouchability." },
          { id: "Q2", section: "Polity", q: "Which Article guarantees Right to Life & Personal Liberty?", opts: ["Article 21", "Article 15", "Article 32", "Article 18"], ans: "A", exp: "Article 21 protects life and personal liberty." }
        ]
      }, null, 2);
      showCcStatus('Sample JSON loaded — click "Add to My CBT Tests" to test it!', true);
    });

    function extractJsonSlice(text) {
      let s = String(text || '').trim();
      s = s.replace(/^```(?:json)?\s*/i, '').replace(/\s*```$/i, '').trim();
      const first = s.indexOf('{');
      const last = s.lastIndexOf('}');
      if (first !== -1 && last !== -1 && last > first) {
        return s.slice(first, last + 1).trim();
      }
      return s;
    }

    const ccExtractBtn = document.getElementById('ccExtractJsonBtn');
    if (ccExtractBtn) ccExtractBtn.addEventListener('click', () => {
      const box = document.getElementById('ccJsonInput');
      const raw = (box.value || '').trim();
      if (!raw) { showCcStatus("Paste Gemini's reply first, then click Extract JSON.", false); return; }
      const sliced = extractJsonSlice(raw);
      if (sliced === raw && !(raw.startsWith('{') && raw.endsWith('}'))) {
        showCcStatus('No {...} JSON object found in the pasted text.', false);
        return;
      }
      box.value = sliced;
      try {
        JSON.parse(sliced);
        showCcStatus('✓ Clean JSON extracted and validated! Click "Add to My CBT Tests".', true);
      } catch (e) {
        showCcStatus('Extracted {...} block, but JSON still has a syntax issue. Check commas/quotes.', false);
      }
    });

    const ccImportBtn = document.getElementById('ccImportBtn');
    if (ccImportBtn) ccImportBtn.addEventListener('click', () => {
      let raw = (document.getElementById('ccJsonInput').value || '').trim();
      if (!raw) { showCcStatus('Paste JSON first.', false); return; }
      raw = extractJsonSlice(raw);
      let obj;
      try { obj = JSON.parse(raw); } catch (e) { showCcStatus('Invalid JSON — try clicking "Extract JSON" or check for missing commas/quotes.', false); return; }
      if (!obj || !Array.isArray(obj.questions) || obj.questions.length === 0) {
        showCcStatus('JSON must contain a non-empty "questions" array.', false); return;
      }
      const cat = obj.category === 'remediation' ? 'remediation' : 'day_practice';
      const newSet = {
        id: 'custom_' + Date.now(),
        date: new Date().toISOString().slice(0, 10),
        subject: obj.subject || document.getElementById('ccSubjectSel').value || 'General Awareness',
        category: cat,
        title: String(obj.title || 'Custom CBT Set').trim(),
        shortDesc: String(obj.shortDesc || 'Added via Gemini JSON Importer').trim(),
        durationMin: Number(obj.durationMin || Math.max(5, Math.round(obj.questions.length * 0.65))),
        targetPass: Number(obj.targetPass || (cat === 'remediation' ? 90 : 85)),
        custom: true,
        questions: obj.questions.map((q, i) => ({
          id: q.id || ('Q' + (i + 1)),
          section: String(q.section || obj.title || 'Custom'),
          q: String(q.q || q.question || '').trim(),
          opts: Array.isArray(q.opts || q.options) ? (q.opts || q.options).slice(0, 4).map(String) : ['A', 'B', 'C', 'D'],
          ans: normalizeImportedAns(q.ans),
          exp: String(q.exp || q.explanation || q.sol || '').trim()
        })).filter(q => q.q.length > 0)
      };
      if (!newSet.questions.length) { showCcStatus('No valid questions found in JSON.', false); return; }
      customCbtSets.push(newSet);
      saveCustomCbtSets();
      mergeCustomCbtSets();
      renderCustomCbtList();
      if (typeof renderCbtHome === 'function') { cbtActiveCat = cat; renderCbtHome(); }
      document.getElementById('ccJsonInput').value = '';
      showCcStatus(`🎉 Added "${newSet.title}" (${newSet.questions.length} Qs) straight to CBT Tests!`, true);
      showToast(`Added CBT: ${newSet.title}`);
    });

    const ccListEl = document.getElementById('ccCustomList');
    if (ccListEl) ccListEl.addEventListener('click', e => {
      const del = e.target.closest('.cc-del-btn');
      if (!del) return;
      const did = del.dataset.delCustomCbt;
      customCbtSets = customCbtSets.filter(s => s.id !== did);
      saveCustomCbtSets();
      const idx = CBT_TESTS.findIndex(t => t.id === did);
      if (idx !== -1) CBT_TESTS.splice(idx, 1);
      const subTestBtn = document.querySelector('#cbtSubModeBar .cbt-sub-btn[data-cbt-sub="tests"]');
      if (subTestBtn) subTestBtn.textContent = `🖥 CBT Tests (${CBT_TESTS.length} Sets)`;
      renderCustomCbtList();
      if (typeof renderCbtHome === 'function') renderCbtHome();
      showToast('Custom CBT set deleted');
    });

    __plannerAllModulesReady = true;
    renderDashboardPulse();
    const rmViewBarEl = document.getElementById('rmViewBar');
    if (rmViewBarEl) rmViewBarEl.addEventListener('click', e => {
      const btn = e.target.closest('.rm-view-btn');
      if (btn && btn.dataset.rmView) {
        rmViewMode = btn.dataset.rmView;
        renderRoadmaps();
      }
    });
    const rmTrackEl = document.getElementById('rmQuestTrack');
    if (rmTrackEl) rmTrackEl.addEventListener('click', e => {
      const btn = e.target.closest('.rm-jump-btn');
      if (!btn) return;
      const idx = Number(btn.dataset.rmJump);
      rmViewMode = 'cards';
      expandedRoadmapMonths.add(idx);
      renderRoadmaps();
      setTimeout(() => {
        const el = document.getElementById(`rmMonthCard_${idx}`);
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }, 60);
    });
    nextQuizQuestion('frac_pct');
    renderCalcLabHUD();
  </script>


</body>
</html>
