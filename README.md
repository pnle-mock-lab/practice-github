# pnle-practice-github
An interactive, mobile-friendly web app for Philippine Nurse Licensure Examination (PNLE) review featuring NP1–NP5 situational exams with instant rationales.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PNLE Practice Exam Hub — Warm Cream Edition</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-cream: #FEF9E7;
      --card-cream: #FFFDF5;
      --accent-butter: #F9E79F;
      --accent-gold: #D4AC0D;
      --accent-gold-dark: #B7950B;
      --text-slate: #2C3E50;
      --text-muted: #566573;
      --border-warm: #EDE0B3;
      --correct-bg: #EAF7EE;
      --correct-border: #27AE60;
      --correct-text: #196F3D;
      --wrong-bg: #FDECEA;
      --wrong-border: #E74C3C;
      --wrong-text: #922B21;
    }

    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-cream);
      color: var(--text-slate);
      -webkit-font-smoothing: antialiased;
    }

    .cream-card {
      background-color: var(--card-cream);
      border: 1px solid var(--border-warm);
      box-shadow: 0 2px 10px rgba(183, 149, 11, 0.08);
    }

    .option-card {
      background-color: #FAF6E8;
      border: 1.5px solid #E8DCBA;
      transition: all 0.18s ease;
    }
    .option-card:hover:not(.locked) {
      background-color: #F7F0D6;
      border-color: #D4AC0D;
      transform: translateY(-1px);
    }
    .option-card.locked {
      cursor: default;
    }
    .option-card.is-correct {
      background-color: var(--correct-bg);
      border-color: var(--correct-border);
    }
    .option-card.is-wrong {
      background-color: var(--wrong-bg);
      border-color: var(--wrong-border);
    }

    /* 9-dot pattern lock */
    #pattern-pad {
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
    }
    .dot-ring {
      transition: r 0.12s ease, fill 0.12s ease, stroke 0.12s ease;
    }

    /* Smooth scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #FAF3D7; }
    ::-webkit-scrollbar-thumb { background: #D8C78B; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #C2AE68; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade { animation: fadeIn 0.25s ease forwards; }

    .badge-correct {
      background-color: #27AE60;
      color: #fff;
    }
    .badge-wrong {
      background-color: #E74C3C;
      color: #fff;
    }
    .badge-flag {
      background-color: #F39C12;
      color: #fff;
    }
  </style>
</head>
<body class="min-h-screen">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm"></div>

  <!-- Custom Confirmation / Info Modal (No native alert/confirm) -->
  <div id="modal-overlay" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/40 backdrop-blur-sm p-4">
    <div class="cream-card rounded-2xl max-w-md w-full p-6 animate-fade">
      <h3 id="modal-title" class="text-lg font-bold text-[#2C3E50] mb-2">Confirm</h3>
      <p id="modal-body" class="text-sm text-[#566573] mb-6 leading-relaxed"></p>
      <div class="flex justify-end gap-2">
        <button id="modal-cancel" class="px-4 py-2 rounded-xl text-sm font-semibold border border-[#E2D4A6] bg-[#FAF6E8] hover:bg-[#F3E9C6] transition">Cancel</button>
        <button id="modal-confirm" class="px-4 py-2 rounded-xl text-sm font-semibold bg-[#B7950B] text-white hover:bg-[#9A7D0A] transition">Confirm</button>
      </div>
    </div>
  </div>

  <!-- ==================== 1. AUTH SCREEN (USERNAME + 9-DOT PATTERN) ==================== -->
  <div id="auth-screen" class="min-h-screen flex items-center justify-center p-4 sm:p-6">
    <div class="cream-card rounded-3xl max-w-4xl w-full grid grid-cols-1 md:grid-cols-2 overflow-hidden shadow-xl animate-fade">
      <!-- Left Info Panel -->
      <div class="bg-[#F9E79F]/50 p-7 sm:p-10 flex flex-col justify-between border-b md:border-b-0 md:border-r border-[#E8D89E]">
        <div>
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-[#FFFDF5] border border-[#E5D38E] text-xs font-bold text-[#9A7D0A] mb-5">
            <span>🩺</span> PNLE Mock Board Reviewer
          </div>
          <h1 class="text-2xl sm:text-3xl font-extrabold text-[#2C3E50] leading-tight mb-3">
            Nursing Licensure Practice Hub
          </h1>
          <p class="text-sm text-[#566573] leading-relaxed mb-6">
            Warm, eye-friendly cream interface designed for long study sessions. Take randomized 100-item situational exams across <strong>Nursing Practice I–V</strong> with instant clinical rationales.
          </p>
          <ul class="space-y-2.5 text-sm text-[#2C3E50]">
            <li class="flex items-start gap-2.5"><span class="mt-0.5 text-[#1E8449] font-bold">✓</span><span><strong>100 items per exam</strong> — 20 clinical situations × 5 consecutive items each</span></li>
            <li class="flex items-start gap-2.5"><span class="mt-0.5 text-[#1E8449] font-bold">✓</span><span><strong>Instant rationales</strong> — Shows both your choice rationale &amp; correct answer rationale</span></li>
            <li class="flex items-start gap-2.5"><span class="mt-0.5 text-[#1E8449] font-bold">✓</span><span><strong>Fresh every retake</strong> — Shuffles situations, options (A–D), and patient variants</span></li>
            <li class="flex items-start gap-2.5"><span class="mt-0.5 text-[#1E8449] font-bold">✓</span><span><strong>9-Dot Pattern Lock</strong> — Quick, Samsung-style sign in synced per username</span></li>
          </ul>
        </div>
        <div class="mt-8 pt-4 border-t border-[#E5D38E] text-xs text-[#6E633A]">
          All accounts, scores, and exam history are saved locally on your device so you can pick up right where you left off.
        </div>
      </div>

      <!-- Right Auth Form Panel -->
      <div class="p-7 sm:p-10 flex flex-col justify-center">
        <!-- Toggle Tabs -->
        <div class="flex rounded-2xl bg-[#F4ECCD] p-1 mb-6">
          <button id="auth-tab-signin" class="flex-1 py-2.5 text-sm font-bold rounded-xl transition bg-[#FFFDF5] text-[#2C3E50] shadow-sm">
            Sign In
          </button>
          <button id="auth-tab-register" class="flex-1 py-2.5 text-sm font-bold rounded-xl transition text-[#6E633A] hover:text-[#2C3E50]">
            Create Account
          </button>
        </div>

        <h2 id="auth-heading" class="text-xl font-bold text-[#2C3E50] mb-1">Welcome back, Future RN</h2>
        <p id="auth-subheading" class="text-xs text-[#566573] mb-5">Enter your username and draw your 9-dot pattern to continue.</p>

        <!-- Username -->
        <div class="mb-4">
          <label for="auth-username" class="block text-xs font-bold uppercase tracking-wider text-[#566573] mb-1.5">Username</label>
          <input
            id="auth-username"
            type="text"
            autocomplete="off"
            placeholder="e.g. nurse_maria"
            class="w-full px-4 py-2.5 rounded-xl border border-[#DFCFA0] bg-[#FAF6E8] text-sm text-[#2C3E50] focus:outline-none focus:ring-2 focus:ring-[#D4AC0D] focus:bg-[#FFFDF5] transition"
          />
          <p id="username-status" class="text-xs mt-1.5 hidden"></p>
        </div>

        <!-- 9-Dot Pattern Lock -->
        <div class="mb-4">
          <div class="flex items-center justify-between mb-1.5">
            <label class="text-xs font-bold uppercase tracking-wider text-[#566573]">9-Dot Pattern Lock</label>
            <button id="btn-clear-pattern" type="button" class="text-xs font-semibold text-[#9A7D0A] hover:underline">
              Clear Pattern
            </button>
          </div>
          <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-3 flex flex-col items-center">
            <svg id="pattern-pad" viewBox="0 0 240 240" class="w-56 h-56 sm:w-60 sm:h-60 cursor-crosshair">
              <!-- Lines layer -->
              <g id="pattern-lines"></g>
              <!-- Live drag line -->
              <line id="pattern-live-line" x1="0" y1="0" x2="0" y2="0" stroke="#B7950B" stroke-width="5" stroke-linecap="round" opacity="0" />
              <!-- Dots layer injected by JS -->
              <g id="pattern-dots"></g>
            </svg>
            <div id="pattern-hint" class="text-xs text-[#6E633A] mt-1 font-medium">
              Drag across at least 4 dots to draw your pattern
            </div>
          </div>
        </div>

        <!-- Error / Message -->
        <div id="auth-error" class="hidden mb-4 p-3 rounded-xl bg-[#FDECEA] border border-[#F5B7B1] text-xs font-semibold text-[#922B21]"></div>

        <button id="auth-submit-btn" type="button" class="w-full py-3 rounded-xl bg-[#B7950B] hover:bg-[#9A7D0A] text-white font-bold text-sm shadow-md transition active:scale-[0.99]">
          Sign In
        </button>

        <p class="text-[11px] text-center text-[#7A704D] mt-4">
          Tip: You can create a unique username if it isn't taken yet. Minimum 4 connected dots required.
        </p>
      </div>
    </div>
  </div>

  <!-- ==================== 2. MAIN APP (DASHBOARD & EXAM) ==================== -->
  <div id="app-screen" class="hidden min-h-screen flex flex-col">

    <!-- Top Navigation Bar (Dashboard mode) -->
    <header id="dashboard-header" class="sticky top-0 z-30 bg-[#FFFDF5]/95 backdrop-blur border-b border-[#E9DBA9]">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-[#F9E79F] border border-[#E2C864] flex items-center justify-center text-xl">
            🩺
          </div>
          <div>
            <div class="font-extrabold text-base sm:text-lg leading-tight text-[#2C3E50]">PNLE Practice Exam Hub</div>
            <div class="text-xs text-[#566573]">Signed in as <strong id="current-user-label" class="text-[#9A7D0A]"></strong></div>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button id="btn-logout" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold border border-[#E2D4A6] bg-[#FAF6E8] hover:bg-[#F3E9C6] text-[#2C3E50] transition">
            Log Out
          </button>
        </div>
      </div>

      <!-- Exam Tabs (NP I – NP V) -->
      <div class="max-w-6xl mx-auto px-4 sm:px-6 overflow-x-auto">
        <nav id="np-tabs" class="flex gap-1.5 pb-2.5 min-w-max"></nav>
      </div>
    </header>

    <!-- DASHBOARD CONTENT -->
    <main id="dashboard-view" class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">
      <!-- Active NP Tab Hero Card -->
      <div id="np-hero-card" class="cream-card rounded-3xl p-6 sm:p-8 mb-6 animate-fade">
        <!-- Populated dynamically -->
      </div>

      <!-- Recent History / Attempts for Active NP Tab -->
      <section class="cream-card rounded-3xl p-6 animate-fade">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <h3 class="text-base sm:text-lg font-bold text-[#2C3E50]">Attempt History</h3>
          <span id="history-subtitle" class="text-xs text-[#566573]"></span>
        </div>
        <div id="history-list"></div>
      </section>
    </main>

    <!-- ==================== 3. ACTIVE EXAM VIEW ==================== -->
    <div id="exam-view" class="hidden flex-1 flex flex-col">
      <!-- Sticky Exam Bar -->
      <div class="sticky top-0 z-30 bg-[#FFFDF5]/95 backdrop-blur border-b border-[#E5D6A8] shadow-sm">
        <div class="max-w-5xl mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2.5 min-w-0">
            <button id="btn-exit-exam" title="Back to Dashboard" class="px-2.5 py-1.5 rounded-lg border border-[#E2D4A6] bg-[#FAF6E8] hover:bg-[#F3E9C6] text-xs font-bold text-[#2C3E50] transition">
              ← Tabs
            </button>
            <div class="min-w-0">
              <div id="exam-bar-title" class="text-sm sm:text-base font-extrabold text-[#2C3E50] truncate">Nursing Practice I</div>
              <div class="text-[11px] text-[#566573] flex items-center gap-2">
                <span id="exam-progress-text">0 / 100 answered</span>
                <span>•</span>
                <span id="exam-score-text" class="font-semibold text-[#1E8449]">Score: 0</span>
              </div>
            </div>
          </div>

          <div class="flex items-center gap-2">
            <!-- Timer -->
            <div class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-[#FAF6E8] border border-[#E2D4A6]">
              <span class="text-xs">⏱</span>
              <span id="exam-timer" class="text-xs sm:text-sm font-mono font-bold text-[#2C3E50]">02:00:00</span>
              <button id="btn-timer-toggle" class="ml-1 text-[11px] font-bold text-[#9A7D0A] hover:underline" title="Pause / Resume Timer">Pause</button>
            </div>
            <!-- Navigator Drawer Toggle -->
            <button id="btn-open-nav" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-[#F9E79F] hover:bg-[#F5DA6B] border border-[#DFC45E] text-[#2C3E50] transition">
              1–100 Grid
            </button>
            <!-- Finish Button -->
            <button id="btn-finish-exam" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-[#B7950B] hover:bg-[#9A7D0A] text-white transition">
              Finish
            </button>
          </div>
        </div>
        <!-- Progress Bar -->
        <div class="h-1.5 w-full bg-[#F3E9C6]">
          <div id="exam-progress-bar" class="h-full bg-[#27AE60] transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Review Mode Banner (shown after finishing or reviewing) -->
      <div id="review-banner" class="hidden bg-[#F9E79F]/70 border-b border-[#DFC45E]">
        <div class="max-w-5xl mx-auto px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
          <div class="font-semibold text-[#2C3E50]">
            📋 <strong>Review Mode:</strong> Viewing completed exam results and rationales.
          </div>
          <div class="flex items-center gap-2">
            <label class="inline-flex items-center gap-1.5 cursor-pointer font-semibold">
              <input id="toggle-all-rationales" type="checkbox" class="rounded accent-[#B7950B]" checked />
              <span>Show All Rationales</span>
            </label>
            <button id="btn-back-to-results" class="px-2.5 py-1 rounded-lg bg-[#FFFDF5] border border-[#DFC45E] font-bold hover:bg-[#FAF6E8]">
              Summary
            </button>
          </div>
        </div>
      </div>

      <!-- Questions List Container -->
      <div id="questions-container" class="max-w-4xl w-full mx-auto px-3 sm:px-5 py-6 space-y-6 pb-20">
        <!-- 20 Situations × 5 Items rendered here -->
      </div>
    </div>

    <!-- ==================== 4. RESULTS VIEW ==================== -->
    <div id="results-view" class="hidden max-w-5xl w-full mx-auto px-4 sm:px-6 py-8 animate-fade">
      <!-- Filled dynamically -->
    </div>
  </div>

  <!-- Quick 1–100 Question Navigator Drawer -->
  <div id="nav-drawer-overlay" class="fixed inset-0 z-40 hidden bg-slate-900/35 backdrop-blur-sm">
    <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-[#FFFDF5] border-l border-[#E5D6A8] shadow-2xl flex flex-col">
      <div class="p-4 border-b border-[#E5D6A8] flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base text-[#2C3E50]">Question Navigator (1–100)</h3>
          <p class="text-[11px] text-[#566573]">Click any item number to jump directly to it.</p>
        </div>
        <button id="btn-close-nav" class="p-2 rounded-lg hover:bg-[#F3E9C6] font-bold text-[#2C3E50]">✕</button>
      </div>
      <div class="px-4 py-2.5 bg-[#FAF6E8] border-b border-[#E5D6A8] flex flex-wrap gap-3 text-[11px] font-semibold">
        <span class="flex items-center gap-1"><span class="w-3 h-3 rounded bg-[#27AE60] inline-block"></span> Correct</span>
        <span class="flex items-center gap-1"><span class="w-3 h-3 rounded bg-[#E74C3C] inline-block"></span> Incorrect</span>
        <span class="flex items-center gap-1"><span class="w-3 h-3 rounded bg-[#F39C12] inline-block"></span> Flagged</span>
        <span class="flex items-center gap-1"><span class="w-3 h-3 rounded bg-[#EFE7CA] border border-[#D8C78B] inline-block"></span> Unanswered</span>
      </div>
      <div id="nav-grid" class="flex-1 overflow-y-auto p-4 grid grid-cols-5 sm:grid-cols-10 gap-2 content-start"></div>
    </div>
  </div>

  <script>
  (() => {
    'use strict';

    /* =====================================================================
       STORAGE & STATE
       ===================================================================== */
    const STORAGE_USERS_KEY = 'pnle_hub_users_v1';
    const STORAGE_SESSION_KEY = 'pnle_hub_session_v1';

    const NP_CATEGORIES = [
      {
        id: 'NP1',
        short: 'NP I',
        title: 'Nursing Practice I',
        subtitle: 'Community Health Nursing & Basic Care',
        icon: '🏘️',
        description: 'Covers primary health care, epidemiology, public health programs (EPI, NTP, Dengue), COPAR, vital statistics, and foundational nursing care.'
      },
      {
        id: 'NP2',
        short: 'NP II',
        title: 'Nursing Practice II',
        subtitle: 'Maternal & Child Health Nursing',
        icon: '🤰',
        description: 'Covers prenatal care, labor & delivery, postpartum complications, newborn resuscitation, pediatric growth/development, and communicable childhood illnesses.'
      },
      {
        id: 'NP3',
        short: 'NP III',
        title: 'Nursing Practice III',
        subtitle: 'Medical-Surgical Nursing I',
        icon: '🫀',
        description: 'Covers fluid & electrolytes, perioperative nursing, cardiovascular, respiratory, GI/hepatobiliary, and hematologic adult care with HOTS prioritization.'
      },
      {
        id: 'NP4',
        short: 'NP IV',
        title: 'Nursing Practice IV',
        subtitle: 'Medical-Surgical Nursing II',
        icon: '🧠',
        description: 'Covers endocrine, renal/urologic, neurologic, musculoskeletal, oncology, burns, emergency/triage, and sensory disorders.'
      },
      {
        id: 'NP5',
        short: 'NP V',
        title: 'Nursing Practice V',
        subtitle: 'Psychiatric, Mental Health & Nursing Leadership/Ethics',
        icon: '⚖️',
        description: 'Covers therapeutic communication, psychiatric disorders, crisis intervention, nursing jurisprudence (RA 9173), bioethics, delegation, and management.'
      }
    ];

    let usersDB = loadUsers();
    let currentUser = null; // username string
    let activeTabId = 'NP1';
    let authMode = 'signin'; // 'signin' | 'register'

    // Active exam session state
    let currentExam = null; // { npId, npTitle, attemptSeed, situations: [...], items: [...], answers: {}, flags: {}, startedAt, finishedAt, reviewMode, showAllRationales }
    let timerInterval = null;
    let remainingSeconds = 2 * 60 * 60; // 2 hours
    let timerPaused = false;

    function loadUsers() {
      try {
        const raw = localStorage.getItem(STORAGE_USERS_KEY);
        return raw ? JSON.parse(raw) : {};
      } catch (e) {
        return {};
      }
    }

    function saveUsers() {
      try {
        localStorage.setItem(STORAGE_USERS_KEY, JSON.stringify(usersDB));
      } catch (e) {
        showToast('Unable to save progress to local storage.', 'error');
      }
    }

    function getUserData() {
      return currentUser ? usersDB[currentUser] : null;
    }

    /* =====================================================================
       UI HELPERS (TOAST & CUSTOM MODAL)
       ===================================================================== */
    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = {
        info: 'bg-[#2C3E50] text-white',
        success: 'bg-[#1E8449] text-white',
        error: 'bg-[#922B21] text-white',
        warning: 'bg-[#B7950B] text-white'
      };
      el.className = `px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold shadow-lg animate-fade ${colors[type] || colors.info}`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 3000);
    }

    function showModal({ title, body, confirmText = 'Confirm', cancelText = 'Cancel', onConfirm }) {
      const overlay = document.getElementById('modal-overlay');
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').textContent = body;
      const btnConfirm = document.getElementById('modal-confirm');
      const btnCancel = document.getElementById('modal-cancel');
      btnConfirm.textContent = confirmText;
      btnCancel.textContent = cancelText;
      overlay.classList.remove('hidden');
      overlay.classList.add('flex');

      const close = () => {
        overlay.classList.add('hidden');
        overlay.classList.remove('flex');
      };
      btnCancel.onclick = close;
      btnConfirm.onclick = () => {
        close();
        if (onConfirm) onConfirm();
      };
    }

    /* =====================================================================
       9-DOT PATTERN LOCK (SAMSUNG-STYLE SVG + POINTER EVENTS)
       ===================================================================== */
    const DOT_COORDS = [
      { id: 0, x: 48, y: 48 },  { id: 1, x: 120, y: 48 },  { id: 2, x: 192, y: 48 },
      { id: 3, x: 48, y: 120 }, { id: 4, x: 120, y: 120 }, { id: 5, x: 192, y: 120 },
      { id: 6, x: 48, y: 192 }, { id: 7, x: 120, y: 192 }, { id: 8, x: 192, y: 192 }
    ];
    let selectedPattern = [];
    let isDrawingPattern = false;

    function initPatternPad() {
      const dotsGroup = document.getElementById('pattern-dots');
      dotsGroup.innerHTML = '';
      DOT_COORDS.forEach(d => {
        const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
        g.setAttribute('data-dot-id', d.id);

        const outer = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
        outer.setAttribute('cx', d.x);
        outer.setAttribute('cy', d.y);
        outer.setAttribute('r', '20');
        outer.setAttribute('fill', '#FFFDF5');
        outer.setAttribute('stroke', '#D5C38A');
        outer.setAttribute('stroke-width', '2.5');
        outer.setAttribute('class', 'dot-ring');
        outer.setAttribute('id', `dot-outer-${d.id}`);

        const inner = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
        inner.setAttribute('cx', d.x);
        inner.setAttribute('cy', d.y);
        inner.setAttribute('r', '6.5');
        inner.setAttribute('fill', '#9A7D0A');
        inner.setAttribute('id', `dot-inner-${d.id}`);

        g.appendChild(outer);
        g.appendChild(inner);
        dotsGroup.appendChild(g);
      });

      const svg = document.getElementById('pattern-pad');
      svg.addEventListener('pointerdown', handlePatternStart);
      svg.addEventListener('pointermove', handlePatternMove);
      window.addEventListener('pointerup', handlePatternEnd);
    }

    function getSVGCoords(evt) {
      const svg = document.getElementById('pattern-pad');
      const rect = svg.getBoundingClientRect();
      return {
        x: ((evt.clientX - rect.left) / rect.width) * 240,
        y: ((evt.clientY - rect.top) / rect.height) * 240
      };
    }

    function findHitDot(x, y) {
      for (const d of DOT_COORDS) {
        const dist = Math.hypot(x - d.x, y - d.y);
        if (dist <= 26) return d;
      }
      return null;
    }

    function renderPattern() {
      const linesGroup = document.getElementById('pattern-lines');
      linesGroup.innerHTML = '';

      for (let i = 0; i < selectedPattern.length - 1; i++) {
        const a = DOT_COORDS[selectedPattern[i]];
        const b = DOT_COORDS[selectedPattern[i + 1]];
        const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
        line.setAttribute('x1', a.x);
        line.setAttribute('y1', a.y);
        line.setAttribute('x2', b.x);
        line.setAttribute('y2', b.y);
        line.setAttribute('stroke', '#B7950B');
        line.setAttribute('stroke-width', '6');
        line.setAttribute('stroke-linecap', 'round');
        linesGroup.appendChild(line);
      }

      DOT_COORDS.forEach(d => {
        const active = selectedPattern.includes(d.id);
        const outer = document.getElementById(`dot-outer-${d.id}`);
        const inner = document.getElementById(`dot-inner-${d.id}`);
        if (active) {
          outer.setAttribute('fill', '#F9E79F');
          outer.setAttribute('stroke', '#B7950B');
          outer.setAttribute('r', '22');
          inner.setAttribute('fill', '#7D6608');
        } else {
          outer.setAttribute('fill', '#FFFDF5');
          outer.setAttribute('stroke', '#D5C38A');
          outer.setAttribute('r', '20');
          inner.setAttribute('fill', '#9A7D0A');
        }
      });

      const hint = document.getElementById('pattern-hint');
      if (selectedPattern.length === 0) {
        hint.textContent = 'Drag across at least 4 dots to draw your pattern';
        hint.className = 'text-xs text-[#6E633A] mt-1 font-medium';
      } else if (selectedPattern.length < 4) {
        hint.textContent = `${selectedPattern.length} dot${selectedPattern.length > 1 ? 's' : ''} connected — need at least 4`;
        hint.className = 'text-xs text-[#B7950B] mt-1 font-semibold';
      } else {
        hint.textContent = `Pattern ready (${selectedPattern.length} dots connected)`;
        hint.className = 'text-xs text-[#1E8449] mt-1 font-semibold';
      }
    }

    function clearPattern() {
      selectedPattern = [];
      isDrawingPattern = false;
      document.getElementById('pattern-live-line').setAttribute('opacity', '0');
      renderPattern();
    }

    function handlePatternStart(evt) {
      evt.preventDefault();
      clearPattern();
      isDrawingPattern = true;
      const pt = getSVGCoords(evt);
      const hit = findHitDot(pt.x, pt.y);
      if (hit) {
        selectedPattern.push(hit.id);
        renderPattern();
      }
    }

    function handlePatternMove(evt) {
      if (!isDrawingPattern) return;
      evt.preventDefault();
      const pt = getSVGCoords(evt);
      const hit = findHitDot(pt.x, pt.y);
      if (hit && !selectedPattern.includes(hit.id)) {
        selectedPattern.push(hit.id);
        renderPattern();
      }
      const live = document.getElementById('pattern-live-line');
      if (selectedPattern.length > 0) {
        const last = DOT_COORDS[selectedPattern[selectedPattern.length - 1]];
        live.setAttribute('x1', last.x);
        live.setAttribute('y1', last.y);
        live.setAttribute('x2', pt.x);
        live.setAttribute('y2', pt.y);
        live.setAttribute('opacity', '0.6');
      }
    }

    function handlePatternEnd() {
      if (!isDrawingPattern) return;
      isDrawingPattern = false;
      document.getElementById('pattern-live-line').setAttribute('opacity', '0');
    }

    /* =====================================================================
       AUTH LOGIC (SIGN IN / REGISTER)
       ===================================================================== */
    function hashPattern(arr) {
      // Deterministic lightweight hash for local pattern verification
      const str = 'pnle:' + arr.join('-');
      let h = 2166136261;
      for (let i = 0; i < str.length; i++) {
        h ^= str.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return (h >>> 0).toString(16);
    }

    function setAuthMode(mode) {
      authMode = mode;
      const tabIn = document.getElementById('auth-tab-signin');
      const tabReg = document.getElementById('auth-tab-register');
      const heading = document.getElementById('auth-heading');
      const sub = document.getElementById('auth-subheading');
      const btn = document.getElementById('auth-submit-btn');
      const err = document.getElementById('auth-error');
      err.classList.add('hidden');

      if (mode === 'signin') {
        tabIn.className = 'flex-1 py-2.5 text-sm font-bold rounded-xl transition bg-[#FFFDF5] text-[#2C3E50] shadow-sm';
        tabReg.className = 'flex-1 py-2.5 text-sm font-bold rounded-xl transition text-[#6E633A] hover:text-[#2C3E50]';
        heading.textContent = 'Welcome back, Future RN';
        sub.textContent = 'Enter your username and draw your 9-dot pattern to continue.';
        btn.textContent = 'Sign In';
      } else {
        tabReg.className = 'flex-1 py-2.5 text-sm font-bold rounded-xl transition bg-[#FFFDF5] text-[#2C3E50] shadow-sm';
        tabIn.className = 'flex-1 py-2.5 text-sm font-bold rounded-xl transition text-[#6E633A] hover:text-[#2C3E50]';
        heading.textContent = 'Create Your Account';
        sub.textContent = 'Pick a unique username and draw a 9-dot pattern (min 4 dots) as your password.';
        btn.textContent = 'Create Account & Start';
      }
      checkUsernameAvailability();
    }

    function checkUsernameAvailability() {
      const val = document.getElementById('auth-username').value.trim().toLowerCase();
      const status = document.getElementById('username-status');
      if (!val || authMode !== 'register') {
        status.classList.add('hidden');
        return;
      }
      status.classList.remove('hidden');
      if (usersDB[val]) {
        status.textContent = '✗ Username is already taken. Please choose another.';
        status.className = 'text-xs mt-1.5 font-semibold text-[#922B21]';
      } else {
        status.textContent = '✓ Username is available!';
        status.className = 'text-xs mt-1.5 font-semibold text-[#1E8449]';
      }
    }

    function handleAuthSubmit() {
      const usernameRaw = document.getElementById('auth-username').value.trim();
      const username = usernameRaw.toLowerCase();
      const errBox = document.getElementById('auth-error');
      errBox.classList.add('hidden');

      if (!username || username.length < 3) {
        errBox.textContent = 'Please enter a username (at least 3 characters).';
        errBox.classList.remove('hidden');
        return;
      }
      if (selectedPattern.length < 4) {
        errBox.textContent = 'Please draw a pattern connecting at least 4 dots.';
        errBox.classList.remove('hidden');
        return;
      }

      const patternHash = hashPattern(selectedPattern);

      if (authMode === 'register') {
        if (usersDB[username]) {
          errBox.textContent = `Username "${usernameRaw}" is already taken and cannot be used again.`;
          errBox.classList.remove('hidden');
          return;
        }
        usersDB[username] = {
          displayName: usernameRaw,
          patternHash,
          createdAt: new Date().toISOString(),
          history: { NP1: [], NP2: [], NP3: [], NP4: [], NP5: [] }
        };
        saveUsers();
        loginAs(username);
        showToast(`Account created! Welcome, ${usernameRaw}.`, 'success');
      } else {
        const user = usersDB[username];
        if (!user) {
          errBox.textContent = 'Account not found. Switch to "Create Account" to register this username.';
          errBox.classList.remove('hidden');
          return;
        }
        if (user.patternHash !== patternHash) {
          errBox.textContent = 'Incorrect 9-dot pattern. Please clear and try again.';
          errBox.classList.remove('hidden');
          return;
        }
        loginAs(username);
        showToast(`Welcome back, ${user.displayName}!`, 'success');
      }
    }

    function loginAs(username) {
      currentUser = username;
      localStorage.setItem(STORAGE_SESSION_KEY, username);
      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('app-screen').classList.remove('hidden');
      document.getElementById('current-user-label').textContent = usersDB[username].displayName;
      clearPattern();
      showDashboard();
    }

    function logout() {
      stopTimer();
      currentUser = null;
      currentExam = null;
      localStorage.removeItem(STORAGE_SESSION_KEY);
      document.getElementById('app-screen').classList.add('hidden');
      document.getElementById('auth-screen').classList.remove('hidden');
      document.getElementById('auth-username').value = '';
      clearPattern();
    }

    /* =====================================================================
       PNLE CORE QUESTION BANK & PROCEDURAL VARIANT ENGINE
       20 Situations × 5 Items = 100 Items per NP Tab (Shuffled every retake)
       ===================================================================== */
    function shuffleArray(arr) {
      const copy = arr.slice();
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function pickRandom(arr) {
      return arr[Math.floor(Math.random() * arr.length)];
    }

    // Core high-yield situational templates for NP I – NP V.
    // Each template represents a 5-item PNLE clinical situation with full rationales for all 4 choices.
    const SITUATION_BANK = {
      NP1: [
        {
          topic: 'Immunization & EPI Cold Chain',
          makeStem: (v) => `You are the Public Health Nurse (PHN) managing the Expanded Program on Immunization (EPI) at ${v.barangay}. A ${v.age}-month-old infant is brought by the mother for scheduled routine vaccines.`,
          items: [
            {
              stem: 'Which vaccine must be stored in the freezer compartment at -15°C to -25°C to maintain potency?',
              choices: [
                { text: 'Oral Polio Vaccine (OPV)', isCorrect: true, rationale: 'OPV is the most heat-sensitive EPI vaccine and is stored in the freezer compartment (-15°C to -25°C) in rural health units.' },
                { text: 'Hepatitis B vaccine', isCorrect: false, rationale: 'Hepatitis B is freeze-sensitive and is inactivated if frozen; it must be kept in the refrigerator body at +2°C to +8°C.' },
                { text: 'DPT / Pentavalent vaccine', isCorrect: false, rationale: 'Pentavalent vaccine contains toxoids and adjuvants that are damaged by freezing; store at +2°C to +8°C.' },
                { text: 'Tetanus Toxoid (TT)', isCorrect: false, rationale: 'Tetanus toxoid must never be frozen; it is stored at +2°C to +8°C.' }
              ]
            },
            {
              stem: 'The mother states the infant had a mild cold (37.6°C) yesterday and asks if vaccination should be postponed. What is the BEST nursing response?',
              choices: [
                { text: 'Proceed with vaccination; mild upper respiratory infection without high fever is not a contraindication', isCorrect: true, rationale: 'According to DOH/WHO guidelines, mild illness, low-grade fever, or diarrhea are not contraindications to immunization.' },
                { text: 'Reschedule all vaccines for 4 weeks later', isCorrect: false, rationale: 'Unnecessary deferral creates missed opportunities for immunization and leaves the infant vulnerable.' },
                { text: 'Give half-doses of all scheduled vaccines today', isCorrect: false, rationale: 'Half-doses do not elicit adequate immune protection and are never recommended.' },
                { text: 'Give oral antibiotics first for 7 days', isCorrect: false, rationale: 'Antibiotics are not indicated for mild viral colds and are not a prerequisite for vaccination.' }
              ]
            },
            {
              stem: 'Which route and site are correct when administering the Pentavalent vaccine to a 6-week-old infant?',
              choices: [
                { text: 'Intramuscular (IM) on the vastus lateralis (anterolateral thigh)', isCorrect: true, rationale: 'The anterolateral aspect of the thigh (vastus lateralis) is the safest, best-developed IM site in infants.' },
                { text: 'Intradermal (ID) on the right deltoid', isCorrect: false, rationale: 'Right deltoid ID administration is used for BCG, not Pentavalent.' },
                { text: 'Subcutaneous (SC) on the abdomen', isCorrect: false, rationale: 'Pentavalent requires deep IM injection; SC injection increases local abscess and nodule formation.' },
                { text: 'IM on the dorsogluteal muscle', isCorrect: false, rationale: 'The dorsogluteal site risks sciatic nerve injury and is avoided in infants.' }
              ]
            },
            {
              stem: 'After BCG vaccination, a small wheal appears at the injection site. How should the PHN advise the mother regarding the expected site reaction?',
              choices: [
                { text: 'A small papule develops in 2 weeks, ulcerates, and heals into a scar within 2–3 months; keep it clean and dry', isCorrect: true, rationale: 'This is the normal immune response to BCG; avoid squeezing or applying ointments.' },
                { text: 'Apply a warm compress and massage vigorously twice daily', isCorrect: false, rationale: 'Massaging can disperse the vaccine subcutaneously and cause lymphadenitis.' },
                { text: 'Apply povidone-iodine and cover tightly with occlusive tape', isCorrect: false, rationale: 'Antiseptics and tight dressings interfere with normal healing of the BCG lesion.' },
                { text: 'Return immediately for incision and drainage if a small ulcer forms', isCorrect: false, rationale: 'A small superficial ulcer is expected; only large abscesses or suppurative lymphadenitis need referral.' }
              ]
            },
            {
              stem: 'Which Vaccine Vial Monitor (VVM) appearance indicates that a vaccine vial must be DISCARDED immediately?',
              choices: [
                { text: 'The inner square is the same color or darker than the outer circle', isCorrect: true, rationale: 'At VVM Stage 3 or 4, cumulative heat exposure has reached or exceeded the discard point.' },
                { text: 'The inner square is lighter than the outer circle', isCorrect: false, rationale: 'Stages 1 and 2 (inner square lighter) indicate the vaccine is still potent if unexpired.' },
                { text: 'The outer circle is dark purple and inner square is pure white', isCorrect: false, rationale: 'This is VVM Stage 1, meaning optimal potency.' },
                { text: 'The label is slightly damp from condensation', isCorrect: false, rationale: 'Potency is judged by the VVM and expiration date, not mild condensation alone (though submersion risks contamination).' }
              ]
            }
          ]
        },
        {
          topic: 'Epidemiology & Outbreak Investigation',
          makeStem: (v) => `In ${v.barangay}, 28 residents presented at the health center over 48 hours with watery diarrhea, abdominal cramps, and vomiting after attending a community fiesta.`,
          items: [
            {
              stem: 'Which epidemiologic indicator should the nurse compute FIRST to describe the speed of spread during the fiesta outbreak?',
              choices: [
                { text: 'Attack rate', isCorrect: true, rationale: 'Attack rate (cases among exposed ÷ total exposed × 100) is the incidence proportion specifically used during acute outbreaks.' },
                { text: 'Crude birth rate', isCorrect: false, rationale: 'Crude birth rate measures fertility, not acute disease outbreaks.' },
                { text: 'Infant mortality rate', isCorrect: false, rationale: 'IMR reflects infant deaths per 1,000 live births and is unrelated to fiesta gastroenteritis.' },
                { text: 'Maternal mortality ratio', isCorrect: false, rationale: 'MMR tracks pregnancy-related deaths, not foodborne illness.' }
              ]
            },
            {
              stem: 'What is the PRIORITY nursing action for a 5-year-old child from this outbreak presenting with sunken eyes, restlessness, and drinks eagerly?',
              choices: [
                { text: 'Administer Oral Rehydration Salts (ORS) per WHO Plan B', isCorrect: true, rationale: 'These are classic signs of SOME dehydration; ORS Plan B is the priority life-saving intervention.' },
                { text: 'Keep the child strictly NPO for 24 hours', isCorrect: false, rationale: 'Withholding fluids worsens dehydration and can lead to hypovolemic shock.' },
                { text: 'Give an anti-motility drug like loperamide immediately', isCorrect: false, rationale: 'Anti-motility agents are contraindicated in young children because they trap toxins and risk paralytic ileus.' },
                { text: 'Send the child home with instructions to drink soda', isCorrect: false, rationale: 'Carbonated drinks are high in sugar and low in electrolytes, which can worsen osmotic diarrhea.' }
              ]
            },
            {
              stem: 'When constructing an epidemic curve (epi curve) for this foodborne event, what is plotted on the X-axis and Y-axis?',
              choices: [
                { text: 'Time of onset of illness on the X-axis; number of cases on the Y-axis', isCorrect: true, rationale: 'An epi curve is a histogram showing cases (Y) over time of onset (X) to identify point-source vs. propagated outbreaks.' },
                { text: 'Age of patients on the X-axis; temperature on the Y-axis', isCorrect: false, rationale: 'That does not show temporal clustering of disease.' },
                { text: 'Barangay name on the X-axis; ORS packets used on the Y-axis', isCorrect: false, rationale: 'This measures supply utilization, not outbreak progression.' },
                { text: 'Number of cases on the X-axis; food cost on the Y-axis', isCorrect: false, rationale: 'Incorrect variables for an epidemiologic curve.' }
              ]
            },
            {
              stem: 'Which level of prevention is demonstrated by inspecting food handlers and chlorinating the community water pump after the outbreak?',
              choices: [
                { text: 'Primary prevention', isCorrect: true, rationale: 'Sanitation, safe water, and food hygiene prevent new infections from occurring in susceptible individuals.' },
                { text: 'Secondary prevention', isCorrect: false, rationale: 'Secondary prevention focuses on early detection and prompt treatment (e.g., screening, ORS).' },
                { text: 'Tertiary prevention', isCorrect: false, rationale: 'Tertiary prevention limits disability and promotes rehabilitation after permanent sequelae.' },
                { text: 'Quaternary prevention', isCorrect: false, rationale: 'Not part of the classic three-level public health prevention framework for sanitation.' }
              ]
            },
            {
              stem: 'A sharp, single peak in the epi curve followed by a gradual decline suggests which type of outbreak?',
              choices: [
                { text: 'Point-source outbreak', isCorrect: true, rationale: 'A point-source outbreak occurs when people are exposed to the same contaminated source over a brief period (e.g., a single fiesta meal).' },
                { text: 'Propagated (person-to-person) outbreak', isCorrect: false, rationale: 'Propagated outbreaks show progressively taller waves separated by incubation periods.' },
                { text: 'Endemic baseline', isCorrect: false, rationale: 'Endemic means constant expected presence, not a sharp sudden peak.' },
                { text: 'Pandemic spread', isCorrect: false, rationale: 'A pandemic spans multiple countries or continents.' }
              ]
            }
          ]
        }
      ],
      NP2: [
        {
          topic: 'Prenatal Care & Preeclampsia',
          makeStem: (v) => `A ${v.age}-year-old G1P0 at 32 weeks AOG visits the prenatal clinic in ${v.barangay}. Her BP is 158/102 mmHg, urine dipstick shows +3 protein, and she reports persistent frontal headache and blurred vision.`,
          items: [
            {
              stem: 'What is the nurse’s PRIORITY interpretation of these findings?',
              choices: [
                { text: 'Preeclampsia with severe features requiring urgent medical management', isCorrect: true, rationale: 'BP ≥160/110 or BP ≥140/90 with severe features (headache, visual disturbances, proteinuria) indicates high risk for eclampsia.' },
                { text: 'Normal physiologic discomforts of the third trimester', isCorrect: false, rationale: 'Severe headache, blurred vision, and +3 proteinuria are danger signs, never normal.' },
                { text: 'Mild gestational diabetes mellitus', isCorrect: false, rationale: 'GDM presents with hyperglycemia, not severe hypertension and proteinuria.' },
                { text: 'Supine hypotensive syndrome', isCorrect: false, rationale: 'Supine hypotension causes low BP when lying flat, not hypertension.' }
              ]
            },
            {
              stem: 'The physician orders Magnesium Sulfate IV loading dose. Which bedside medication MUST the nurse have immediately available as the antidote?',
              choices: [
                { text: 'Calcium gluconate 10%', isCorrect: true, rationale: 'Calcium gluconate reverses magnesium-induced CNS and respiratory depression.' },
                { text: 'Protamine sulfate', isCorrect: false, rationale: 'Protamine sulfate is the antidote for heparin, not magnesium sulfate.' },
                { text: 'Naloxone', isCorrect: false, rationale: 'Naloxone reverses opioid toxicity, not hypermagnesemia.' },
                { text: 'Vitamin K', isCorrect: false, rationale: 'Vitamin K is the antidote for warfarin.' }
              ]
            },
            {
              stem: 'Before administering the next dose of Magnesium Sulfate, which finding requires the nurse to HOLD the infusion and notify the physician immediately?',
              choices: [
                { text: 'Respiratory rate of 10 breaths/min and absent deep tendon reflexes', isCorrect: true, rationale: 'Loss of patellar reflexes and RR <12/min are classic signs of magnesium toxicity.' },
                { text: 'Urine output of 45 mL/hr', isCorrect: false, rationale: 'Urine output ≥30 mL/hr is adequate for renal clearance of magnesium.' },
                { text: 'Warm flushing sensation during loading dose', isCorrect: false, rationale: 'Transient flushing and warmth are expected common side effects.' },
                { text: 'Fetal heart rate of 140 bpm with moderate variability', isCorrect: false, rationale: 'A reassuring fetal heart tracing is normal.' }
              ]
            },
            {
              stem: 'Which maternal position best promotes uteroplacental perfusion in this client?',
              choices: [
                { text: 'Left lateral recumbent position', isCorrect: true, rationale: 'Left lateral positioning relieves vena cava compression, improving cardiac return and placental blood flow.' },
                { text: 'Supine with legs flat', isCorrect: false, rationale: 'Supine position compresses the inferior vena cava and reduces uteroplacental perfusion.' },
                { text: 'High Fowler’s with knees tightly flexed', isCorrect: false, rationale: 'Not optimal for maximizing placental blood flow.' },
                { text: 'Prone position', isCorrect: false, rationale: 'Contraindicated in late pregnancy.' }
              ]
            },
            {
              stem: 'When evaluating effectiveness of seizure prophylaxis, which environmental modification is MOST appropriate?',
              choices: [
                { text: 'Dim lights, minimize noise, and pad side rails', isCorrect: true, rationale: 'Reducing sensory stimulation lowers the risk of triggering eclamptic seizures; padded rails protect from injury.' },
                { text: 'Place the client near the busy nurses’ station with bright lights', isCorrect: false, rationale: 'Excess noise and bright light can precipitate seizures.' },
                { text: 'Encourage frequent visits from extended family members', isCorrect: false, rationale: 'Limit visitors to reduce emotional and environmental stimulation.' },
                { text: 'Administer oral caffeine to counteract drowsiness', isCorrect: false, rationale: 'Caffeine is a CNS stimulant and could worsen hypertension and seizure risk.' }
              ]
            }
          ]
        },
        {
          topic: 'Labor, Delivery & Postpartum Hemorrhage',
          makeStem: (v) => `A ${v.age}-year-old G3P3 mother just delivered a 3.9 kg newborn vaginally. Two hours postpartum, the nurse notes the perineal pad is soaked in 15 minutes and the uterine fundus is soft and boggy.`,
          items: [
            {
              stem: 'What is the nurse’s FIRST immediate action?',
              choices: [
                { text: 'Perform firm fundal massage until the uterus contracts', isCorrect: true, rationale: 'Uterine atony is the #1 cause of early PPH; firm fundal massage stimulates contraction to compress bleeding vessels.' },
                { text: 'Document the finding and recheck in 1 hour', isCorrect: false, rationale: 'Delayed action can rapidly lead to hemorrhagic shock and death.' },
                { text: 'Prepare the client for immediate discharge', isCorrect: false, rationale: 'Completely unsafe during active postpartum hemorrhage.' },
                { text: 'Place the client in Trendelenburg position without assessing the uterus', isCorrect: false, rationale: 'Address the source of bleeding (atony) first while calling for help.' }
              ]
            },
            {
              stem: 'While massaging the fundus, you find the uterus is displaced to the right of the midline. What is the most likely cause?',
              choices: [
                { text: 'Distended urinary bladder', isCorrect: true, rationale: 'A full bladder prevents the uterus from contracting effectively and displaces it upward and to the right.' },
                { text: 'Retained placenta only', isCorrect: false, rationale: 'Retained fragments cause bleeding, though lateral displacement specifically points to bladder distention.' },
                { text: 'Normal involution', isCorrect: false, rationale: 'Normal involution keeps the fundus firm and midline.' },
                { text: 'Cervical laceration', isCorrect: false, rationale: 'Cervical laceration presents with a firm uterus and bright red bleeding.' }
              ]
            },
            {
              stem: 'Which medication is commonly prescribed as first-line uterotonic therapy to manage uterine atony?',
              choices: [
                { text: 'Oxytocin (Pitocin)', isCorrect: true, rationale: 'Oxytocin increases rhythmic uterine contractions and is the first-line agent for PPH due to atony.' },
                { text: 'Terbutaline', isCorrect: false, rationale: 'Terbutaline is a tocolytic that relaxes the uterus and would worsen bleeding.' },
                { text: 'Magnesium sulfate', isCorrect: false, rationale: 'Magnesium relaxes smooth muscle and inhibits uterine contraction.' },
                { text: 'Atropine', isCorrect: false, rationale: 'Atropine is an anticholinergic, not a uterotonic.' }
              ]
            },
            {
              stem: 'Which vital sign change is the EARLIEST indicator that the mother is developing hypovolemic shock?',
              choices: [
                { text: 'Tachycardia (rising heart rate)', isCorrect: true, rationale: 'The heart rate increases first to compensate for decreasing blood volume before blood pressure falls.' },
                { text: 'Severe hypotension', isCorrect: false, rationale: 'Hypotension is a late, decompensated sign of hypovolemic shock.' },
                { text: 'Bradycardia', isCorrect: false, rationale: 'Bradycardia is not an early compensatory response to hemorrhage.' },
                { text: 'Hypertension', isCorrect: false, rationale: 'Blood loss causes falling, not rising, arterial pressure.' }
              ]
            },
            {
              stem: 'Why is early breastfeeding recommended for this mother once stabilized?',
              choices: [
                { text: 'Infant suckling stimulates endogenous oxytocin release, keeping the uterus firm', isCorrect: true, rationale: 'Natural oxytocin helps sustain uterine involution and reduces postpartum blood loss.' },
                { text: 'It eliminates the need for vital signs monitoring', isCorrect: false, rationale: 'Ongoing close monitoring remains mandatory.' },
                { text: 'It increases maternal blood glucose only', isCorrect: false, rationale: 'The key postpartum benefit here is uterine contraction via oxytocin.' },
                { text: 'It replaces lost blood volume directly', isCorrect: false, rationale: 'IV fluids and blood products replace volume, not breastfeeding.' }
              ]
            }
          ]
        }
      ],
      NP3: [
        {
          topic: 'Fluid & Electrolytes — Hypokalemia',
          makeStem: (v) => `A ${v.age}-year-old client with chronic heart failure presents to the ED with severe vomiting, watery diarrhea for 3 days, generalized muscle weakness, and abdominal cramps. BP is 92/58 mmHg, HR 118 bpm irregular, K+ is 2.6 mEq/L, and Mg2+ is 1.2 mg/dL.`,
          items: [
            {
              stem: 'Which intravenous administration protocol is MANDATORY when replacing potassium chloride?',
              choices: [
                { text: 'Infuse diluted via an infusion pump at a controlled rate', isCorrect: true, rationale: 'IV KCl must always be diluted and infused slowly via pump to prevent fatal hyperkalemic dysrhythmias and severe vein irritation.' },
                { text: 'Administer IV push via central line', isCorrect: false, rationale: 'IV push potassium is lethal and causes immediate cardiac arrest.' },
                { text: 'Give intramuscularly into the gluteal muscle', isCorrect: false, rationale: 'KCl is never given IM; it causes severe tissue necrosis.' },
                { text: 'Mix in 5% dextrose bolus rapidly', isCorrect: false, rationale: 'Dextrose stimulates insulin release which shifts K+ into cells, and rapid boluses are dangerous.' }
              ]
            },
            {
              stem: 'Despite receiving 40 mEq of IV KCl, repeat serum potassium remains 2.7 mEq/L with persistent PVCs. Why does correcting hypomagnesemia (1.2 mg/dL) take priority?',
              choices: [
                { text: 'Magnesium blocks renal potassium wasting', isCorrect: true, rationale: 'Intracellular magnesium inhibits renal outer medullary potassium (ROMK) channels; without adequate Mg2+, kidneys continue wasting K+.' },
                { text: 'Magnesium binds albumin to hold potassium', isCorrect: false, rationale: 'Potassium is predominantly an intracellular cation rather than an albumin-bound serum electrolyte.' },
                { text: 'Magnesium shifts sodium into urine', isCorrect: false, rationale: 'That does not explain refractory hypokalemia.' },
                { text: 'Magnesium stimulates aldosterone release', isCorrect: false, rationale: 'Aldosterone promotes potassium excretion, which would worsen hypokalemia.' }
              ]
            },
            {
              stem: 'Which ECG change is classically associated with severe hypokalemia?',
              choices: [
                { text: 'Flattened T waves with prominent U waves', isCorrect: true, rationale: 'Hypokalemia delays ventricular repolarization, producing flattened/inverted T waves, ST depression, and U waves.' },
                { text: 'Tall, peaked T waves', isCorrect: false, rationale: 'Tall peaked T waves are the classic sign of hyperkalemia.' },
                { text: 'Sawtooth flutter waves', isCorrect: false, rationale: 'Sawtooth waves represent atrial flutter.' },
                { text: 'Widened QRS with absent P waves', isCorrect: false, rationale: 'More characteristic of severe hyperkalemia or ventricular rhythms.' }
              ]
            },
            {
              stem: 'Before hanging the next potassium-containing IV bag, which assessment finding is MOST critical to verify?',
              choices: [
                { text: 'Adequate urine output (at least 30 mL/hr)', isCorrect: true, rationale: 'Potassium is excreted primarily by the kidneys; giving K+ to an anuric client risks fatal hyperkalemia.' },
                { text: 'Normal body temperature', isCorrect: false, rationale: 'Temperature does not determine safe potassium clearance.' },
                { text: 'Negative Trousseau sign', isCorrect: false, rationale: 'Trousseau sign screens for hypocalcemia, not potassium safety.' },
                { text: 'Pupil reactivity', isCorrect: false, rationale: 'Not the primary prerequisite for safe IV K+ infusion.' }
              ]
            },
            {
              stem: 'Which dietary instruction helps prevent recurrent hypokalemia once the client recovers?',
              choices: [
                { text: 'Include potassium-rich foods such as bananas, oranges, potatoes, and spinach', isCorrect: true, rationale: 'Dietary potassium supports normal serum levels, especially for clients on loop diuretics.' },
                { text: 'Eliminate all fruits and vegetables from the diet', isCorrect: false, rationale: 'This severely lowers potassium intake and worsens deficiency.' },
                { text: 'Increase table salt intake significantly', isCorrect: false, rationale: 'High sodium worsens heart failure fluid retention and does not replace potassium.' },
                { text: 'Drink only distilled water with no solid food', isCorrect: false, rationale: 'Provides zero potassium replacement.' }
              ]
            }
          ]
        },
        {
          topic: 'Acute Coronary Syndrome & Chest Pain',
          makeStem: (v) => `A ${v.age}-year-old client arrives at the triage desk clutching his chest, diaphoretic, and complaining of crushing substernal pain radiating to the left jaw. SpO2 is 91% on room air.`,
          items: [
            {
              stem: 'Which medication is administered FIRST to reduce platelet aggregation during suspected acute myocardial infarction?',
              choices: [
                { text: 'Chewable aspirin (160–325 mg)', isCorrect: true, rationale: 'Chewing aspirin allows rapid buccal/gastric absorption to inhibit platelet aggregation and limit thrombus propagation.' },
                { text: 'Furosemide IV', isCorrect: false, rationale: 'Diuretics are used for pulmonary edema, not initial antiplatelet therapy.' },
                { text: 'Insulin regular IV', isCorrect: false, rationale: 'Not first-line for acute chest pain.' },
                { text: 'Oral calcium carbonate', isCorrect: false, rationale: 'Antacids do not treat coronary artery occlusion.' }
              ]
            },
            {
              stem: 'Before administering sublingual nitroglycerin, what MUST the nurse verify?',
              choices: [
                { text: 'Blood pressure is adequate and no recent PDE-5 inhibitor (e.g., sildenafil) use', isCorrect: true, rationale: 'Combining nitrates with PDE-5 inhibitors can cause life-threatening severe hypotension.' },
                { text: 'Bowel sounds are present in all quadrants', isCorrect: false, rationale: 'Not a contraindication for sublingual nitroglycerin.' },
                { text: 'Serum potassium is below 4.0 mEq/L', isCorrect: false, rationale: 'Not required prior to SL nitroglycerin.' },
                { text: 'The client has eaten a full meal', isCorrect: false, rationale: 'SL nitroglycerin is absorbed under the tongue regardless of meals.' }
              ]
            },
            {
              stem: 'Which cardiac biomarker is the MOST specific and sensitive indicator of myocardial cell necrosis?',
              choices: [
                { text: 'Cardiac Troponin I or T', isCorrect: true, rationale: 'Troponins are specific to cardiac muscle and remain elevated for days after MI.' },
                { text: 'Serum amylase', isCorrect: false, rationale: 'Amylase is used to diagnose acute pancreatitis.' },
                { text: 'Hemoglobin A1c', isCorrect: false, rationale: 'HbA1c tracks 3-month average blood glucose.' },
                { text: 'Serum bilirubin', isCorrect: false, rationale: 'Bilirubin reflects liver function or hemolysis.' }
              ]
            },
            {
              stem: 'The client asks why oxygen is being applied at 2–4 L/min via nasal cannula. What is the correct explanation?',
              choices: [
                { text: 'To improve myocardial oxygenation and reduce ischemic pain because SpO2 is below 94%', isCorrect: true, rationale: 'Supplemental O2 is indicated when SpO2 is <94% or the client is in respiratory distress.' },
                { text: 'To dissolve the blood clot inside the coronary artery', isCorrect: false, rationale: 'Oxygen does not dissolve clots; thrombolytics or PCI restore perfusion.' },
                { text: 'To lower blood sugar levels', isCorrect: false, rationale: 'Oxygen does not reduce glucose.' },
                { text: 'To sedate the client so he sleeps', isCorrect: false, rationale: 'Oxygen is not a sedative.' }
              ]
            },
            {
              stem: 'If ST-segment elevation is seen in leads II, III, and aVF, which wall of the heart is affected?',
              choices: [
                { text: 'Inferior wall', isCorrect: true, rationale: 'Leads II, III, and aVF view the inferior wall of the left ventricle (commonly supplied by the RCA).' },
                { text: 'Anterior wall', isCorrect: false, rationale: 'Anterior wall changes appear in leads V1–V4.' },
                { text: 'High lateral wall', isCorrect: false, rationale: 'Lateral wall changes appear in leads I, aVL, V5–V6.' },
                { text: 'Right atrium only', isCorrect: false, rationale: 'ST-elevation MI primarily describes ventricular wall involvement.' }
              ]
            }
          ]
        }
      ],
      NP4: [
        {
          topic: 'Endocrine — Diabetic Ketoacidosis (DKA)',
          makeStem: (v) => `A ${v.age}-year-old client with Type 1 Diabetes is brought to the ER with Kussmaul respirations, fruity-smelling breath, blood glucose of 520 mg/dL, serum pH 7.18, and serum ketones positive.`,
          items: [
            {
              stem: 'What is the nurse’s FIRST priority intervention upon arrival?',
              choices: [
                { text: 'Initiate rapid IV hydration with 0.9% Normal Saline (NSS)', isCorrect: true, rationale: 'Volume resuscitation with isotonic crystalloid (0.9% NaCl) restores tissue perfusion and lowers glucose before/alongside insulin.' },
                { text: 'Administer NPH insulin subcutaneously', isCorrect: false, rationale: 'Only IV regular insulin is used in DKA; NPH is intermediate-acting and inappropriate for emergencies.' },
                { text: 'Give oral orange juice', isCorrect: false, rationale: 'Glucose is dangerously high (520 mg/dL); juice would worsen hyperglycemia.' },
                { text: 'Encourage the client to walk in the hallway', isCorrect: false, rationale: 'The client is acutely unstable and acidotic.' }
              ]
            },
            {
              stem: 'Which type of insulin is given by continuous IV infusion in the management of DKA?',
              choices: [
                { text: 'Regular insulin (short-acting)', isCorrect: true, rationale: 'Regular insulin is the only standard insulin safe for continuous IV infusion to steadily lower blood glucose and clear ketones.' },
                { text: 'Insulin glargine (Lantus)', isCorrect: false, rationale: 'Glargine is long-acting and must never be given IV.' },
                { text: 'Insulin detemir', isCorrect: false, rationale: 'Not approved for IV infusion.' },
                { text: 'NPH insulin', isCorrect: false, rationale: 'Cloudy intermediate-acting insulin is never given IV.' }
              ]
            },
            {
              stem: 'As insulin therapy continues, why must the nurse closely monitor serum potassium levels?',
              choices: [
                { text: 'Insulin drives potassium back into cells, risking sudden hypokalemia', isCorrect: true, rationale: 'Even if initial K+ is normal/high due to acidosis, insulin causes intracellular K+ shift that can trigger cardiac dysrhythmias.' },
                { text: 'Insulin destroys potassium in the bloodstream', isCorrect: false, rationale: 'Insulin shifts potassium intracellularly; it does not destroy electrolytes.' },
                { text: 'Potassium rises uncontrollably with insulin', isCorrect: false, rationale: 'Insulin lowers, not raises, serum potassium.' },
                { text: 'Potassium is unrelated to acid-base balance', isCorrect: false, rationale: 'Acidosis and insulin both strongly influence potassium distribution.' }
              ]
            },
            {
              stem: 'The blood glucose falls to 240 mg/dL while ketones are still present. What fluid change is typically ordered next?',
              choices: [
                { text: 'Switch IV fluid to a dextrose-containing solution (e.g., D5 0.45% NaCl) while continuing insulin', isCorrect: true, rationale: 'Adding dextrose prevents hypoglycemia and cerebral edema while allowing insulin to continue clearing ketoacidosis.' },
                { text: 'Stop insulin completely right away', isCorrect: false, rationale: 'Stopping insulin before ketosis resolves causes rebound DKA.' },
                { text: 'Give a large bolus of D50W immediately', isCorrect: false, rationale: 'Reserved for severe hypoglycemia, not 240 mg/dL.' },
                { text: 'Withhold all IV fluids', isCorrect: false, rationale: 'Fluid management must continue until acidosis resolves.' }
              ]
            },
            {
              stem: 'What is the physiologic purpose of Kussmaul respirations (deep, rapid breathing) in DKA?',
              choices: [
                { text: 'To blow off carbon dioxide and compensate for metabolic acidosis', isCorrect: true, rationale: 'Hyperventilation lowers PaCO2 to raise blood pH toward normal.' },
                { text: 'To increase blood glucose concentration', isCorrect: false, rationale: 'Breathing does not raise blood glucose.' },
                { text: 'To trap acid inside the lungs', isCorrect: false, rationale: 'The lungs excrete volatile acid (CO2), they do not trap it.' },
                { text: 'To indicate impending respiratory paralysis', isCorrect: false, rationale: 'Kussmaul respirations are an active compensatory mechanism.' }
              ]
            }
          ]
        },
        {
          topic: 'Neurologic — Increased Intracranial Pressure (ICP)',
          makeStem: (v) => `A ${v.age}-year-old client with a traumatic brain injury is admitted to the Neuro ICU. Initial GCS is 10 (E3 V3 M4). Two hours later, BP rises from 120/76 to 176/68 mmHg, HR drops from 82 to 48 bpm, and respirations become irregular.`,
          items: [
            {
              stem: 'This triad of widening pulse pressure, bradycardia, and irregular respirations is known as:',
              choices: [
                { text: 'Cushing’s triad (late sign of increased ICP)', isCorrect: true, rationale: 'Cushing’s triad signals impending brainstem herniation and requires immediate intervention.' },
                { text: 'Beck’s triad', isCorrect: false, rationale: 'Beck’s triad (hypotension, JVD, muffled heart sounds) indicates cardiac tamponade.' },
                { text: 'Charcot’s triad', isCorrect: false, rationale: 'Charcot’s triad (fever, RUQ pain, jaundice) indicates ascending cholangitis.' },
                { text: 'Virchow’s triad', isCorrect: false, rationale: 'Virchow’s triad describes DVT risk factors.' }
              ]
            },
            {
              stem: 'Which head-of-bed positioning best promotes venous drainage and reduces ICP?',
              choices: [
                { text: 'Elevate head of bed 30 degrees with neck in neutral alignment', isCorrect: true, rationale: '30° elevation with neutral neck promotes jugular venous outflow without compromising cerebral perfusion.' },
                { text: 'Flat supine with head turned sharply to the left', isCorrect: false, rationale: 'Neck flexion/rotation compresses jugular veins and increases ICP.' },
                { text: 'Trendelenburg position', isCorrect: false, rationale: 'Head-down positioning dramatically spikes ICP.' },
                { text: 'High Fowler’s at 90 degrees with hips tightly flexed', isCorrect: false, rationale: 'Extreme hip flexion increases intra-abdominal and intrathoracic pressure, raising ICP.' }
              ]
            },
            {
              stem: 'Which osmotic diuretic is most commonly administered IV to acutely draw fluid out of brain tissue?',
              choices: [
                { text: 'Mannitol', isCorrect: true, rationale: 'Mannitol creates an osmotic gradient to pull fluid from cerebral interstitium into the bloodstream for renal excretion.' },
                { text: 'Furosemide orally', isCorrect: false, rationale: 'Oral loop diuretic is not the emergency osmotic agent of choice.' },
                { text: 'Spironolactone', isCorrect: false, rationale: 'Potassium-sparing diuretic does not acutely lower ICP.' },
                { text: 'Acetazolamide orally', isCorrect: false, rationale: 'Not first-line for acute herniation.' }
              ]
            },
            {
              stem: 'Which nursing action MUST be avoided because it directly raises ICP?',
              choices: [
                { text: 'Clustering stressful nursing procedures and prolonged endotracheal suctioning', isCorrect: true, rationale: 'Clustering care and suctioning >10–15 seconds trigger hypoxia and Valsalva-like spikes in ICP.' },
                { text: 'Keeping the room quiet and dimly lit', isCorrect: false, rationale: 'A calm environment helps keep ICP stable.' },
                { text: 'Administering prescribed stool softeners', isCorrect: false, rationale: 'Stool softeners prevent straining (Valsalva maneuver), which protects against ICP spikes.' },
                { text: 'Monitoring core temperature to prevent fever', isCorrect: false, rationale: 'Fever increases cerebral metabolic demand and ICP; treating fever is protective.' }
              ]
            },
            {
              stem: 'Why are hypotonic IV solutions (like D5W) generally avoided in clients with cerebral edema?',
              choices: [
                { text: 'They shift free water into brain cells, worsening cerebral edema', isCorrect: true, rationale: 'Hypotonic fluids lower plasma osmolality and drive water intracellularly into injured brain tissue.' },
                { text: 'They cause immediate pulmonary embolism', isCorrect: false, rationale: 'Not the primary mechanism.' },
                { text: 'They instantly lower ICP to dangerous levels', isCorrect: false, rationale: 'They worsen, not lower, ICP.' },
                { text: 'They only raise serum sodium', isCorrect: false, rationale: 'Hypotonic fluids lower serum sodium (hyponatremia).' }
              ]
            }
          ]
        }
      ],
      NP5: [
        {
          topic: 'Therapeutic Communication & Suicide Prevention',
          makeStem: (v) => `A ${v.age}-year-old client admitted for major depressive disorder tells you, "I’m just a burden to my family. Soon they won’t have to worry about me anymore."`,
          items: [
            {
              stem: 'What is the nurse’s MOST therapeutic response?',
              choices: [
                { text: '"You sound overwhelmed. Are you having thoughts of hurting or killing yourself?"', isCorrect: true, rationale: 'Direct, non-judgmental assessment of suicidal ideation is safe, therapeutic, and essential—asking does not plant the idea.' },
                { text: '"Don’t talk like that! Your family loves you and things will get better."', isCorrect: false, rationale: 'False reassurance dismisses the client’s distress and blocks open communication.' },
                { text: '"Why would you say such a selfish thing?"', isCorrect: false, rationale: 'Judgmental "why" questions trigger guilt and withdrawal.' },
                { text: '"Let’s change the subject and play a board game."', isCorrect: false, rationale: 'Changing the subject ignores a critical safety cue.' }
              ]
            },
            {
              stem: 'If the client discloses a specific suicide plan and intent, what is the nurse’s PRIORITY safety action?',
              choices: [
                { text: 'Initiate continuous one-to-one (1:1) observation and remove all potential hazards', isCorrect: true, rationale: 'Active suicidal intent demands immediate continuous observation and environmental safety.' },
                { text: 'Check on the client every 2 hours', isCorrect: false, rationale: 'Far too infrequent for active suicide intent.' },
                { text: 'Promise to keep the plan secret between the two of you', isCorrect: false, rationale: 'Safety overrides confidentiality; the nurse must notify the healthcare team.' },
                { text: 'Discharge the client with a pamphlet on coping skills', isCorrect: false, rationale: 'Completely unsafe.' }
              ]
            },
            {
              stem: 'Why must nurses be extra vigilant when a severely depressed client suddenly appears cheerful and calm after starting antidepressants?',
              choices: [
                { text: 'Energy may return before mood fully lifts, increasing risk of carrying out a suicide plan', isCorrect: true, rationale: 'A sudden calm mood after deep despair often signifies the client has resolved to act on a plan.' },
                { text: 'It guarantees the client is permanently cured', isCorrect: false, rationale: 'Depression requires ongoing monitoring and therapy.' },
                { text: 'Antidepressants cause instant cure within 24 hours', isCorrect: false, rationale: 'SSRIs typically take 2–4 weeks for full therapeutic effect.' },
                { text: 'It means the medication should be discontinued immediately', isCorrect: false, rationale: 'Abrupt discontinuation risks withdrawal; assess safety first.' }
              ]
            },
            {
              stem: 'Which ethical principle is upheld when the nurse informs the psychiatrist despite the client asking to keep the suicide plan secret?',
              choices: [
                { text: 'Beneficence (acting to protect the client’s life and best interest)', isCorrect: true, rationale: 'The duty to protect life outweighs confidentiality when a client poses imminent harm to self.' },
                { text: 'Fidelity above safety', isCorrect: false, rationale: 'Keeping a promise cannot supersede preventing imminent self-harm.' },
                { text: 'Veracity (lying to protect the family)', isCorrect: false, rationale: 'Veracity means truth-telling, not dishonesty.' },
                { text: 'Paternalism without clinical basis', isCorrect: false, rationale: 'Preventing imminent suicide is an established professional duty.' }
              ]
            },
            {
              stem: 'Which item poses the HIGHEST immediate ligature risk in an inpatient psychiatric room?',
              choices: [
                { text: 'Belts, shoelaces, and long charging cords', isCorrect: true, rationale: 'Belts, laces, and cords must be removed during safety searches to prevent self-strangulation.' },
                { text: 'Paper cups', isCorrect: false, rationale: 'Paper cups are low risk.' },
                { text: 'Foam stress balls', isCorrect: false, rationale: 'Safe sensory coping tools.' },
                { text: 'Plastic spoons under supervision', isCorrect: false, rationale: 'Much lower risk than ligature items.' }
              ]
            }
          ]
        },
        {
          topic: 'Nursing Leadership, Delegation & RA 9173',
          makeStem: (v) => `You are the charge nurse on a busy medical-surgical unit with a staffing mix of 1 newly hired RN, 1 experienced RN, and 2 nursing aides (UAPs).`,
          items: [
            {
              stem: 'Which task is MOST appropriate to delegate to a nursing aide (UAP)?',
              choices: [
                { text: 'Measuring and recording intake, output, and vital signs of a stable post-op client', isCorrect: true, rationale: 'Routine, non-invasive data collection for stable clients can be safely delegated to UAPs.' },
                { text: 'Initial admission assessment of a newly admitted chest pain client', isCorrect: false, rationale: 'Initial assessments require RN clinical judgment and cannot be delegated.' },
                { text: 'Administering IV push morphine', isCorrect: false, rationale: 'Medication administration requires licensed nursing scope.' },
                { text: 'Developing a nursing care plan for a diabetic client', isCorrect: false, rationale: 'Care planning is strictly an RN responsibility.' }
              ]
            },
            {
              stem: 'A client’s family requests a copy of the medical record from another patient in the same room. How should the nurse respond?',
              choices: [
                { text: 'Politely refuse and explain that patient information is confidential under privacy laws', isCorrect: true, rationale: 'Nurses are legally and ethically bound to protect patient confidentiality and data privacy.' },
                { text: 'Share the record verbally so there is no paper trail', isCorrect: false, rationale: 'Verbal disclosure is still a serious breach of confidentiality.' },
                { text: 'Allow them to take a photo of the chart', isCorrect: false, rationale: 'Violates privacy and institutional policy.' },
                { text: 'Ask the roommate for payment before showing it', isCorrect: false, rationale: 'Completely unethical and illegal.' }
              ]
            },
            {
              stem: 'Under the Philippine Nursing Act of 2002 (RA 9173), which body regulates nursing licensure and administers the PNLE?',
              choices: [
                { text: 'Board of Nursing (BON) under the Professional Regulation Commission (PRC)', isCorrect: true, rationale: 'RA 9173 establishes the PRC–BON as the licensing and regulatory authority for Philippine nurses.' },
                { text: 'Department of Education (DepEd)', isCorrect: false, rationale: 'DepEd oversees basic K–12 education.' },
                { text: 'Food and Drug Administration (FDA)', isCorrect: false, rationale: 'FDA regulates medicines, food, and medical devices.' },
                { text: 'Philippine Health Insurance Corporation (PhilHealth)', isCorrect: false, rationale: 'PhilHealth manages national health insurance.' }
              ]
            },
            {
              stem: 'When applying the Five Rights of Delegation, which factor reflects "Right Supervision"?',
              choices: [
                { text: 'Providing clear instructions, monitoring performance, and evaluating the outcome', isCorrect: true, rationale: 'The RN retains accountability and must provide feedback and follow-up evaluation.' },
                { text: 'Leaving the unit without checking if tasks were completed', isCorrect: false, rationale: 'Abandoning supervision violates patient safety standards.' },
                { text: 'Delegating all RN assessments to UAPs during night shift', isCorrect: false, rationale: 'Violates Right Task.' },
                { text: 'Assigning an unstable client to an untrained volunteer', isCorrect: false, rationale: 'Violates Right Person and Right Circumstance.' }
              ]
            },
            {
              stem: 'Which conflict-resolution strategy is considered the MOST effective win-win approach between two nurses disagreeing on shift assignments?',
              choices: [
                { text: 'Collaborating (working together to find a mutually satisfying solution)', isCorrect: true, rationale: 'Collaboration addresses both parties’ concerns openly and builds long-term team trust.' },
                { text: 'Avoiding the issue permanently', isCorrect: false, rationale: 'Avoidance leaves resentment unresolved and hurts unit morale.' },
                { text: 'Competing aggressively to force one side', isCorrect: false, rationale: 'Creates a win-lose dynamic.' },
                { text: 'Gossiping about the coworker at the desk', isCorrect: false, rationale: 'Unprofessional and destructive to teamwork.' }
              ]
            }
          ]
        }
      ]
    };

    const BARANGAYS = ['Barangay Malanday', 'Barangay Concepcion', 'Barangay Sto. Niño', 'Barangay Parang', 'Barangay San Roque', 'Barangay Poblacion', 'Barangay Tañong', 'Barangay Barangka'];
    const AGES_ADULT = [34, 42, 48, 55, 61, 68, 72];
    const AGES_MATERNAL = [21, 24, 27, 29, 32, 35];
    const AGES_INFANT = [2, 4, 6, 9, 12];

    // Procedural variant engine to build a complete 100-item exam (20 situations × 5 items each)
    function generate100ItemExam(npId) {
      const cat = NP_CATEGORIES.find(c => c.id === npId);
      const templates = SITUATION_BANK[npId] || SITUATION_BANK.NP1;

      const situations = [];
      const items = [];

      // Create 20 situational blocks by cycling/shuffling core templates with fresh patient variants
      for (let s = 0; s < 20; s++) {
        const tpl = templates[s % templates.length];
        const variant = {
          barangay: pickRandom(BARANGAYS),
          age: npId === 'NP1' && tpl.topic.includes('Immunization')
            ? pickRandom(AGES_INFANT)
            : npId === 'NP2'
              ? pickRandom(AGES_MATERNAL)
              : pickRandom(AGES_ADULT)
        };

        const sitNumber = s + 1;
        const startItem = s * 5 + 1;
        const endItem = startItem + 4;
        const sitStem = tpl.makeStem(variant);
        const variantLabel = s >= templates.length ? ` (Case Variant ${Math.floor(s / templates.length) + 1})` : '';

        situations.push({
          number: sitNumber,
          startItem,
          endItem,
          topic: tpl.topic + variantLabel,
          stem: sitStem
        });

        // Shuffle items slightly inside each situation after the first round, and ALWAYS shuffle choices A-D
        const orderedItems = s >= templates.length ? shuffleArray(tpl.items) : tpl.items;
        orderedItems.forEach((rawItem, idx) => {
          const itemNum = startItem + idx;
          const shuffledChoices = shuffleArray(rawItem.choices).map((ch, cIdx) => ({
            letter: ['A', 'B', 'C', 'D'][cIdx],
            text: ch.text,
            isCorrect: ch.isCorrect,
            rationale: ch.rationale
          }));
          items.push({
            number: itemNum,
            situationNumber: sitNumber,
            topic: tpl.topic,
            stem: rawItem.stem,
            choices: shuffledChoices
          });
        });
      }

      // Shuffle the order of situations so every retake feels completely different
      const sitOrder = shuffleArray([...Array(20).keys()]);
      const finalSituations = [];
      const finalItems = [];
      sitOrder.forEach((oldIdx, newIdx) => {
        const oldSit = situations[oldIdx];
        const newStart = newIdx * 5 + 1;
        const newEnd = newStart + 4;
        finalSituations.push({
          number: newIdx + 1,
          startItem: newStart,
          endItem: newEnd,
          topic: oldSit.topic,
          stem: oldSit.stem
        });
        const oldItems = items.filter(it => it.situationNumber === oldSit.number);
        oldItems.forEach((it, offset) => {
          finalItems.push({
            ...it,
            number: newStart + offset,
            situationNumber: newIdx + 1
          });
        });
      });

      return {
        npId,
        npTitle: cat.title,
        npSubtitle: cat.subtitle,
        startedAt: new Date().toISOString(),
        finishedAt: null,
        situations: finalSituations,
        items: finalItems,
        answers: {}, // itemNumber -> 'A'|'B'|'C'|'D'
        flags: {},   // itemNumber -> true
        reviewMode: false,
        showAllRationales: false
      };
    }

    /* =====================================================================
       DASHBOARD & TABS
       ===================================================================== */
    function renderTabs() {
      const nav = document.getElementById('np-tabs');
      nav.innerHTML = '';
      NP_CATEGORIES.forEach(cat => {
        const active = cat.id === activeTabId;
        const btn = document.createElement('button');
        btn.className = `px-4 py-2 rounded-t-xl text-xs sm:text-sm font-bold transition whitespace-nowrap border-b-2 ${
          active
            ? 'bg-[#F9E79F]/60 border-[#B7950B] text-[#2C3E50]'
            : 'border-transparent text-[#6E633A] hover:bg-[#FAF3D7] hover:text-[#2C3E50]'
        }`;
        btn.textContent = `${cat.icon} ${cat.short}`;
        btn.onclick = () => {
          activeTabId = cat.id;
          renderTabs();
          renderDashboardHero();
          renderHistory();
        };
        nav.appendChild(btn);
      });
    }

    function renderDashboardHero() {
      const cat = NP_CATEGORIES.find(c => c.id === activeTabId);
      const userData = getUserData();
      const history = (userData && userData.history && userData.history[activeTabId]) || [];
      const bestScore = history.length ? Math.max(...history.map(h => h.score)) : null;

      const hero = document.getElementById('np-hero-card');
      hero.innerHTML = `
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
          <div class="flex-1">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-[#F9E79F]/60 border border-[#E5D38E] text-xs font-bold text-[#7D6608] mb-3">
              <span>${cat.icon}</span> ${cat.short} • 100 Items • 20 Situations
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-[#2C3E50] mb-1">${cat.title}</h2>
            <p class="text-sm font-semibold text-[#9A7D0A] mb-3">${cat.subtitle}</p>
            <p class="text-sm text-[#566573] leading-relaxed max-w-2xl">${cat.description}</p>
          </div>
          <div class="flex flex-col sm:flex-row md:flex-col gap-3 min-w-[220px]">
            <div class="grid grid-cols-2 gap-2">
              <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-3 text-center">
                <div class="text-[11px] font-bold uppercase text-[#6E633A]">Best Score</div>
                <div class="text-xl font-extrabold text-[#1E8449] mt-0.5">${bestScore !== null ? bestScore + '/100' : '—'}</div>
              </div>
              <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-3 text-center">
                <div class="text-[11px] font-bold uppercase text-[#6E633A]">Attempts</div>
                <div class="text-xl font-extrabold text-[#2C3E50] mt-0.5">${history.length}</div>
              </div>
            </div>
            <button id="btn-start-exam" class="w-full py-3.5 px-5 rounded-2xl bg-[#B7950B] hover:bg-[#9A7D0A] text-white font-bold text-sm shadow-md transition active:scale-[0.98]">
              Start New 100-Item Exam
            </button>
          </div>
        </div>
      `;
      document.getElementById('btn-start-exam').onclick = () => startNewExam(activeTabId);
    }

    function renderHistory() {
      const cat = NP_CATEGORIES.find(c => c.id === activeTabId);
      const userData = getUserData();
      const history = (userData && userData.history && userData.history[activeTabId]) || [];
      document.getElementById('history-subtitle').textContent = `${history.length} recorded attempt${history.length === 1 ? '' : 's'} for ${cat.short}`;

      const list = document.getElementById('history-list');
      if (history.length === 0) {
        list.innerHTML = `
          <div class="rounded-2xl bg-[#FAF6E8] border border-dashed border-[#DFCFA0] p-8 text-center">
            <div class="text-2xl mb-2">📝</div>
            <div class="text-sm font-bold text-[#2C3E50]">No attempts yet for ${cat.short}</div>
            <div class="text-xs text-[#566573] mt-1">Click "Start New 100-Item Exam" above to take your first randomized mock board!</div>
          </div>
        `;
        return;
      }

      list.innerHTML = `<div class="space-y-2.5">${history.slice().reverse().map((h, idx) => {
        const dt = new Date(h.date).toLocaleString();
        const pass = h.score >= 75;
        return `
          <div class="rounded-2xl bg-[#FAF6E8] border border-[#E8DCBA] p-4 flex flex-wrap items-center justify-between gap-3">
            <div>
              <div class="text-sm font-bold text-[#2C3E50]">Attempt #${history.length - idx} — ${cat.title}</div>
              <div class="text-xs text-[#566573]">${dt} • Answered: ${h.answered}/100</div>
            </div>
            <div class="flex items-center gap-3">
              <span class="px-3 py-1 rounded-full text-xs font-bold ${pass ? 'bg-[#EAF7EE] text-[#196F3D] border border-[#27AE60]' : 'bg-[#FDECEA] text-[#922B21] border border-[#E74C3C]'}">
                ${pass ? 'PASSING' : 'NEEDS REVIEW'} • ${h.score}%
              </span>
            </div>
          </div>
        `;
      }).join('')}</div>`;
    }

    function showDashboard() {
      stopTimer();
      document.getElementById('dashboard-header').classList.remove('hidden');
      document.getElementById('dashboard-view').classList.remove('hidden');
      document.getElementById('exam-view').classList.add('hidden');
      document.getElementById('results-view').classList.add('hidden');
      renderTabs();
      renderDashboardHero();
      renderHistory();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /* =====================================================================
       EXAM TIMER
       ===================================================================== */
    function startTimer() {
      stopTimer();
      remainingSeconds = 2 * 60 * 60;
      timerPaused = false;
      updateTimerDisplay();
      document.getElementById('btn-timer-toggle').textContent = 'Pause';
      timerInterval = setInterval(() => {
        if (timerPaused) return;
        if (remainingSeconds > 0) {
          remainingSeconds--;
          updateTimerDisplay();
        } else {
          stopTimer();
          showToast('Time is up! Submitting your exam.', 'warning');
          finishExam();
        }
      }, 1000);
    }

    function stopTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
      }
    }

    function updateTimerDisplay() {
      const h = Math.floor(remainingSeconds / 3600);
      const m = Math.floor((remainingSeconds % 3600) / 60);
      const s = remainingSeconds % 60;
      const pad = n => String(n).padStart(2, '0');
      document.getElementById('exam-timer').textContent = `${pad(h)}:${pad(m)}:${pad(s)}`;
    }

    /* =====================================================================
       EXAM RENDERING & INTERACTIVE RATIONALES
       ===================================================================== */
    function startNewExam(npId) {
      currentExam = generate100ItemExam(npId);
      document.getElementById('dashboard-header').classList.add('hidden');
      document.getElementById('dashboard-view').classList.add('hidden');
      document.getElementById('results-view').classList.add('hidden');
      document.getElementById('review-banner').classList.add('hidden');
      document.getElementById('exam-view').classList.remove('hidden');
      document.getElementById('exam-bar-title').textContent = `${currentExam.npTitle} (${currentExam.npSubtitle})`;

      renderExamQuestions();
      updateExamHeaderStats();
      startTimer();
      window.scrollTo({ top: 0 });
      showToast('New randomized 100-item exam generated!', 'success');
    }

    function getExamStats() {
      let answered = 0;
      let correct = 0;
      currentExam.items.forEach(item => {
        const chosen = currentExam.answers[item.number];
        if (chosen) {
          answered++;
          const chObj = item.choices.find(c => c.letter === chosen);
          if (chObj && chObj.isCorrect) correct++;
        }
      });
      return { answered, correct, total: currentExam.items.length };
    }

    function updateExamHeaderStats() {
      const { answered, correct, total } = getExamStats();
      document.getElementById('exam-progress-text').textContent = `${answered} / ${total} answered`;
      document.getElementById('exam-score-text').textContent = `Score: ${correct}`;
      document.getElementById('exam-progress-bar').style.width = `${(answered / total) * 100}%`;
    }

    function renderExamQuestions() {
      const container = document.getElementById('questions-container');
      container.innerHTML = '';

      currentExam.situations.forEach(sit => {
        const sitItems = currentExam.items.filter(it => it.situationNumber === sit.number);
        const card = document.createElement('section');
        card.className = 'cream-card rounded-3xl overflow-hidden';
        card.id = `situation-${sit.number}`;

        // Situation Header matching the sample format
        const header = document.createElement('div');
        header.className = 'bg-[#F9E79F]/55 border-b border-[#E5D38E] px-5 py-4';
        header.innerHTML = `
          <div class="text-xs font-extrabold uppercase tracking-wider text-[#7D6608] mb-1">
            Situation ${sit.number} (Items ${sit.startItem}–${sit.endItem} — ${sit.topic})
          </div>
          <p class="text-sm text-[#2C3E50] leading-relaxed font-medium">${sit.stem}</p>
        `;
        card.appendChild(header);

        const body = document.createElement('div');
        body.className = 'divide-y divide-[#EDE2BC]';

        sitItems.forEach(item => {
          const itemEl = document.createElement('div');
          itemEl.className = 'p-5 sm:p-6 scroll-mt-24';
          itemEl.id = `item-${item.number}`;
          itemEl.innerHTML = buildItemHTML(item);
          body.appendChild(itemEl);
        });

        card.appendChild(body);
        container.appendChild(card);
      });

      bindQuestionEvents();
    }

    function buildItemHTML(item) {
      const selectedLetter = currentExam.answers[item.number] || null;
      const isFlagged = !!currentExam.flags[item.number];
      const isLocked = !!selectedLetter || currentExam.reviewMode;
      const showAllRat = currentExam.reviewMode && currentExam.showAllRationales;

      const optionsHTML = item.choices.map(ch => {
        const isSelected = selectedLetter === ch.letter;
        let classes = 'option-card rounded-2xl p-3.5 sm:p-4 text-left w-full';
        let badgeHTML = '';
        let rationaleHTML = '';

        if (isLocked) {
          classes += ' locked';
          if (ch.isCorrect) {
            classes += ' is-correct';
            badgeHTML = `<span class="badge-correct text-[11px] font-bold px-2.5 py-0.5 rounded-full ml-auto whitespace-nowrap">✓ Correct answer</span>`;
            rationaleHTML = `
              <div class="mt-2.5 pt-2.5 border-t border-[#27AE60]/30 text-xs sm:text-sm text-[#145A32] leading-relaxed">
                ${ch.rationale}
              </div>`;
          } else if (isSelected && !ch.isCorrect) {
            classes += ' is-wrong';
            badgeHTML = `<span class="badge-wrong text-[11px] font-bold px-2.5 py-0.5 rounded-full ml-auto whitespace-nowrap">✗ Incorrect</span>`;
            rationaleHTML = `
              <div class="mt-2.5 pt-2.5 border-t border-[#E74C3C]/30 text-xs sm:text-sm text-[#78281F] leading-relaxed">
                ${ch.rationale}
              </div>`;
          } else if (showAllRat) {
            rationaleHTML = `
              <div class="mt-2 pt-2 border-t border-[#DFCFA0] text-xs text-[#566573] leading-relaxed">
                ${ch.rationale}
              </div>`;
          }
        }

        const yourAnswerTag = isSelected ? `<span class="text-[11px] font-semibold text-[#566573] ml-1.5">(Your answer)</span>` : '';

        return `
          <button
            type="button"
            data-item="${item.number}"
            data-choice="${ch.letter}"
            class="${classes}"
            ${isLocked ? 'disabled' : ''}
          >
            <div class="flex items-start gap-2.5">
              <span class="font-extrabold text-sm text-[#2C3E50] mt-0.5">${ch.letter}.</span>
              <span class="text-sm font-medium text-[#2C3E50] leading-snug flex-1">${ch.text} ${yourAnswerTag}</span>
              ${badgeHTML}
            </div>
            ${rationaleHTML}
          </button>
        `;
      }).join('');

      return `
        <div class="flex items-start justify-between gap-3 mb-3.5">
          <div class="flex items-start gap-2">
            <span class="inline-flex items-center justify-center min-w-[32px] h-7 px-2 rounded-lg bg-[#F9E79F] text-[#7D6608] font-extrabold text-xs">
              ${item.number}
            </span>
            <p class="text-sm sm:text-base font-semibold text-[#2C3E50] leading-snug pt-0.5">${item.stem}</p>
          </div>
          <button
            type="button"
            data-flag="${item.number}"
            class="shrink-0 px-2.5 py-1 rounded-lg text-[11px] font-bold border transition ${
              isFlagged
                ? 'bg-[#F39C12] border-[#D68910] text-white'
                : 'bg-[#FAF6E8] border-[#DFCFA0] text-[#6E633A] hover:bg-[#F3E9C6]'
            }"
            title="Flag for review"
          >
            ${isFlagged ? '⚑ Flagged' : '⚐ Flag'}
          </button>
        </div>
        <div class="space-y-2.5">
          ${optionsHTML}
        </div>
      `;
    }

    function bindQuestionEvents() {
      const container = document.getElementById('questions-container');
      container.onclick = (e) => {
        const flagBtn = e.target.closest('button[data-flag]');
        if (flagBtn) {
          const num = Number(flagBtn.getAttribute('data-flag'));
          currentExam.flags[num] = !currentExam.flags[num];
          const item = currentExam.items.find(it => it.number === num);
          document.getElementById(`item-${num}`).innerHTML = buildItemHTML(item);
          return;
        }

        const optBtn = e.target.closest('button[data-choice]');
        if (optBtn && !optBtn.disabled) {
          const itemNum = Number(optBtn.getAttribute('data-item'));
          const letter = optBtn.getAttribute('data-choice');
          if (currentExam.answers[itemNum]) return; // already locked
          currentExam.answers[itemNum] = letter;
          const item = currentExam.items.find(it => it.number === itemNum);
          document.getElementById(`item-${itemNum}`).innerHTML = buildItemHTML(item);
          updateExamHeaderStats();
        }
      };
    }

    /* =====================================================================
       NAVIGATOR DRAWER (1–100 GRID)
       ===================================================================== */
    function openNavDrawer() {
      const grid = document.getElementById('nav-grid');
      grid.innerHTML = '';
      currentExam.items.forEach(item => {
        const btn = document.createElement('button');
        const ans = currentExam.answers[item.number];
        const flagged = !!currentExam.flags[item.number];
        let cls = 'bg-[#EFE7CA] border-[#D8C78B] text-[#2C3E50]';
        if (ans) {
          const chObj = item.choices.find(c => c.letter === ans);
          cls = chObj && chObj.isCorrect
            ? 'bg-[#27AE60] border-[#1E8449] text-white'
            : 'bg-[#E74C3C] border-[#C0392B] text-white';
        }
        if (flagged) {
          cls += ' ring-2 ring-[#F39C12]';
        }
        btn.className = `h-9 rounded-lg border text-xs font-bold transition hover:opacity-90 ${cls}`;
        btn.textContent = item.number;
        btn.onclick = () => {
          closeNavDrawer();
          const el = document.getElementById(`item-${item.number}`);
          if (el) el.scrollIntoView({ behavior: 'smooth', block: 'center' });
        };
        grid.appendChild(btn);
      });
      document.getElementById('nav-drawer-overlay').classList.remove('hidden');
    }

    function closeNavDrawer() {
      document.getElementById('nav-drawer-overlay').classList.add('hidden');
    }

    /* =====================================================================
       FINISH EXAM & RESULTS VIEW
       ===================================================================== */
    function finishExam() {
      stopTimer();
      currentExam.finishedAt = new Date().toISOString();
      const { answered, correct, total } = getExamStats();

      // Save to user history
      const userData = getUserData();
      if (userData) {
        if (!userData.history[currentExam.npId]) userData.history[currentExam.npId] = [];
        userData.history[currentExam.npId].push({
          date: currentExam.finishedAt,
          score: correct,
          answered,
          total
        });
        saveUsers();
      }

      renderResultsView();
    }

    function renderResultsView() {
      document.getElementById('exam-view').classList.add('hidden');
      const resView = document.getElementById('results-view');
      resView.classList.remove('hidden');

      const { answered, correct, total } = getExamStats();
      const pass = correct >= 75;

      // Breakdown by Situation topic
      const topicMap = {};
      currentExam.items.forEach(item => {
        if (!topicMap[item.topic]) topicMap[item.topic] = { correct: 0, total: 0 };
        topicMap[item.topic].total++;
        const ans = currentExam.answers[item.number];
        if (ans) {
          const chObj = item.choices.find(c => c.letter === ans);
          if (chObj && chObj.isCorrect) topicMap[item.topic].correct++;
        }
      });

      const breakdownHTML = Object.entries(topicMap).map(([topic, stats]) => {
        const pct = Math.round((stats.correct / stats.total) * 100);
        return `
          <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-4">
            <div class="flex items-center justify-between gap-2 mb-2">
              <div class="text-sm font-bold text-[#2C3E50]">${topic}</div>
              <div class="text-xs font-extrabold ${pct >= 75 ? 'text-[#1E8449]' : 'text-[#922B21]'}">${stats.correct}/${stats.total} (${pct}%)</div>
            </div>
            <div class="h-2 rounded-full bg-[#EDE2BC] overflow-hidden">
              <div class="h-full ${pct >= 75 ? 'bg-[#27AE60]' : 'bg-[#E74C3C]'}" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      resView.innerHTML = `
        <div class="cream-card rounded-3xl p-6 sm:p-8 text-center mb-6">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-bold mb-3 ${
            pass ? 'bg-[#EAF7EE] text-[#196F3D] border border-[#27AE60]' : 'bg-[#FDECEA] text-[#922B21] border border-[#E74C3C]'
          }">
            ${pass ? '🎉 PNLE Passing Rate Achieved!' : '📚 Keep Reviewing — You’ve Got This!'}
          </div>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-[#2C3E50] mb-1">${currentExam.npTitle} Results</h2>
          <p class="text-sm text-[#566573] mb-6">${currentExam.npSubtitle}</p>

          <div class="grid grid-cols-3 gap-3 max-w-lg mx-auto mb-6">
            <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-4">
              <div class="text-[11px] font-bold uppercase text-[#6E633A]">Score</div>
              <div class="text-2xl sm:text-3xl font-extrabold ${pass ? 'text-[#1E8449]' : 'text-[#922B21]'}">${correct}/${total}</div>
            </div>
            <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-4">
              <div class="text-[11px] font-bold uppercase text-[#6E633A]">Answered</div>
              <div class="text-2xl sm:text-3xl font-extrabold text-[#2C3E50]">${answered}</div>
            </div>
            <div class="rounded-2xl bg-[#FAF6E8] border border-[#E5D6A8] p-4">
              <div class="text-[11px] font-bold uppercase text-[#6E633A]">Percentage</div>
              <div class="text-2xl sm:text-3xl font-extrabold text-[#B7950B]">${correct}%</div>
            </div>
          </div>

          <div class="flex flex-wrap justify-center gap-3">
            <button id="btn-review-rationales" class="px-5 py-2.5 rounded-xl bg-[#B7950B] hover:bg-[#9A7D0A] text-white font-bold text-sm transition">
              Review All 100 Rationales
            </button>
            <button id="btn-retake-new" class="px-5 py-2.5 rounded-xl bg-[#F9E79F] hover:bg-[#F5DA6B] border border-[#DFC45E] text-[#2C3E50] font-bold text-sm transition">
              Retake (New Randomized Set)
            </button>
            <button id="btn-results-home" class="px-5 py-2.5 rounded-xl bg-[#FAF6E8] hover:bg-[#F3E9C6] border border-[#E2D4A6] text-[#2C3E50] font-bold text-sm transition">
              Back to Exam Tabs
            </button>
          </div>
        </div>

        <div class="cream-card rounded-3xl p-6">
          <h3 class="text-base sm:text-lg font-bold text-[#2C3E50] mb-4">Performance Breakdown by Topic</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">${breakdownHTML}</div>
        </div>
      `;

      document.getElementById('btn-review-rationales').onclick = () => {
        currentExam.reviewMode = true;
        currentExam.showAllRationales = true;
        document.getElementById('toggle-all-rationales').checked = true;
        document.getElementById('results-view').classList.add('hidden');
        document.getElementById('exam-view').classList.remove('hidden');
        document.getElementById('review-banner').classList.remove('hidden');
        renderExamQuestions();
        window.scrollTo({ top: 0 });
      };
      document.getElementById('btn-retake-new').onclick = () => startNewExam(currentExam.npId);
      document.getElementById('btn-results-home').onclick = showDashboard;
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /* =====================================================================
       BOOT & EVENT WIRING
       ===================================================================== */
    function init() {
      initPatternPad();

      document.getElementById('auth-tab-signin').onclick = () => setAuthMode('signin');
      document.getElementById('auth-tab-register').onclick = () => setAuthMode('register');
      document.getElementById('auth-username').addEventListener('input', checkUsernameAvailability);
      document.getElementById('btn-clear-pattern').onclick = clearPattern;
      document.getElementById('auth-submit-btn').onclick = handleAuthSubmit;
      document.getElementById('btn-logout').onclick = () => {
        showModal({
          title: 'Log Out',
          body: 'Return to the 9-dot pattern lock sign-in screen? Your completed exam scores remain safely saved.',
          confirmText: 'Log Out',
          onConfirm: logout
        });
      };

      document.getElementById('btn-exit-exam').onclick = () => {
        if (currentExam && !currentExam.finishedAt) {
          showModal({
            title: 'Leave Exam?',
            body: 'If you return to the exam tabs now, this in-progress attempt will not be recorded.',
            confirmText: 'Leave Exam',
            onConfirm: showDashboard
          });
        } else {
          showDashboard();
        }
      };

      document.getElementById('btn-timer-toggle').onclick = () => {
        timerPaused = !timerPaused;
        document.getElementById('btn-timer-toggle').textContent = timerPaused ? 'Resume' : 'Pause';
      };

      document.getElementById('btn-open-nav').onclick = openNavDrawer;
      document.getElementById('btn-close-nav').onclick = closeNavDrawer;
      document.getElementById('nav-drawer-overlay').onclick = (e) => {
        if (e.target.id === 'nav-drawer-overlay') closeNavDrawer();
      };

      document.getElementById('btn-finish-exam').onclick = () => {
        const { answered, total } = getExamStats();
        showModal({
          title: 'Finish & View Results?',
          body: `You have answered ${answered} of ${total} items. Submit now to see your score and topic breakdown?`,
          confirmText: 'Finish Exam',
          onConfirm: finishExam
        });
      };

      document.getElementById('toggle-all-rationales').onchange = (e) => {
        if (!currentExam) return;
        currentExam.showAllRationales = e.target.checked;
        renderExamQuestions();
      };
      document.getElementById('btn-back-to-results').onclick = renderResultsView;

      // Auto-restore session if previously signed in
      const savedSession = localStorage.getItem(STORAGE_SESSION_KEY);
      if (savedSession && usersDB[savedSession]) {
        loginAs(savedSession);
      }
    }

    window.addEventListener('DOMContentLoaded', init);
  })();
  </script>
</body>
</html>
