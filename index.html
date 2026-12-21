```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>MemoryRoom — Flashcards & Study Studio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            slatebg: '#0f172a',
            slatecard: '#1e293b',
            slateborder: '#334155',
            indigoaccent: '#6366f1',
            emeraldaccent: '#10b981',
          },
        },
      },
    };
  </script>
  <style>
    :root { color-scheme: dark; }
    body {
      background-color: #0f172a;
      color: #f8fafc;
      font-family: 'Inter', system-ui, sans-serif;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* 3D Card Flip Mechanics */
    .perspective-1200 { perspective: 1200px; }
    .preserve-3d { transform-style: preserve-3d; }
    .backface-hidden { backface-visibility: hidden; -webkit-backface-visibility: hidden; }
    .rotate-y-180 { transform: rotateY(180deg); }
    .card-transition { transition: transform 0.52s cubic-bezier(0.22, 1, 0.36, 1); }

    /* Subtle custom scrollbars */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0f172a; }
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #475569; }

    /* Toast animation */
    @keyframes toastIn {
      from { opacity: 0; transform: translateY(14px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .toast-anim { animation: toastIn 0.22s ease-out forwards; }
  </style>
</head>
<body class="min-h-screen bg-[#0f172a] text-slate-100 flex flex-col">

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-[#0f172a]/90 backdrop-blur-md border-b border-[#334155]">
    <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <button id="homeBtn" type="button" class="flex items-center gap-2.5 text-left group focus:outline-none">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-[#6366f1] to-[#10b981] flex items-center justify-center shadow-lg shadow-indigo-500/20 shrink-0">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
            </svg>
          </div>
          <div class="truncate">
            <span class="font-bold text-base sm:text-lg tracking-tight text-white">MemoryRoom</span>
            <span class="hidden sm:inline-block ml-2 text-[11px] font-medium px-2 py-0.5 rounded-full bg-[#1e293b] text-emerald-400 border border-[#334155]">Cap: 300/deck</span>
          </div>
        </button>
      </div>

      <div class="flex items-center gap-2">
        <button id="openInstallHelpBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-[#1e293b] hover:bg-[#334155] text-slate-200 border border-[#334155] transition">
          Install App
        </button>
        <button id="openNewDeckBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-[#6366f1] hover:bg-indigo-500 text-white shadow-sm transition">
          + New Deck
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 py-6 pb-20">

    <!-- LIBRARY VIEW -->
    <section id="libraryView" class="space-y-6">
      <!-- Stats & Folder Controls -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4">
          <p class="text-xs text-slate-400">Folders</p>
          <p id="statFolders" class="text-2xl font-bold text-white mt-1">0</p>
        </div>
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4">
          <p class="text-xs text-slate-400">Decks</p>
          <p id="statDecks" class="text-2xl font-bold text-white mt-1">0</p>
        </div>
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4">
          <p class="text-xs text-slate-400">Total Cards</p>
          <p id="statCards" class="text-2xl font-bold text-indigo-400 mt-1">0</p>
        </div>
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4">
          <p class="text-xs text-slate-400">Mastered</p>
          <p id="statMastered" class="text-2xl font-bold text-emerald-400 mt-1">0</p>
        </div>
      </div>

      <!-- Folders / Groups Bar -->
      <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h2 class="text-sm font-semibold uppercase tracking-wider text-slate-300">Folders &amp; Groups</h2>
          <button id="createFolderBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-[#0f172a] hover:bg-[#334155] text-emerald-400 border border-[#334155] transition">
            + New Folder
          </button>
        </div>
        <div id="folderChips" class="flex flex-wrap gap-2"></div>
        <div id="activeFolderActions" class="hidden flex-wrap items-center gap-2 pt-2 border-t border-[#334155]/70 text-xs">
          <span class="text-slate-400">Selected folder:</span>
          <span id="selectedFolderLabel" class="font-semibold text-white"></span>
          <button id="renameFolderBtn" type="button" class="px-2.5 py-1 rounded-md bg-[#0f172a] hover:bg-[#334155] text-slate-200 border border-[#334155]">Rename</button>
          <button id="deleteFolderBtn" type="button" class="px-2.5 py-1 rounded-md bg-rose-950/60 hover:bg-rose-900/70 text-rose-300 border border-rose-800/60">Delete</button>
        </div>
      </div>

      <!-- Search & Decks Grid -->
      <div class="space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <h1 class="text-xl font-bold text-white">Your Study Decks</h1>
          <input id="deckSearchInput" type="search" placeholder="Search decks or terms..." class="w-full sm:w-72 px-3.5 py-2 rounded-xl bg-[#1e293b] border border-[#334155] text-sm text-white placeholder-slate-400 focus:outline-none focus:border-[#6366f1]" />
        </div>
        <div id="decksGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </div>
    </section>

    <!-- DECK STUDIO VIEW -->
    <section id="studioView" class="hidden space-y-6">
      <!-- Deck Header -->
      <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4 sm:p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        <div class="space-y-1 min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <button id="backToLibraryBtn" type="button" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-[#0f172a] hover:bg-[#334155] text-slate-300 border border-[#334155]">
              ← Library
            </button>
            <span id="studioFolderBadge" class="text-xs font-medium px-2.5 py-1 rounded-lg bg-indigo-500/15 text-indigo-300 border border-indigo-500/30"></span>
            <span id="studioCapBadge" class="text-xs font-medium px-2.5 py-1 rounded-lg bg-[#0f172a] text-emerald-400 border border-[#334155]"></span>
          </div>
          <h1 id="studioTitle" class="text-2xl font-bold text-white truncate pt-1"></h1>
          <p id="studioDescription" class="text-sm text-slate-400"></p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <select id="studioFolderSelect" class="px-3 py-2 rounded-xl bg-[#0f172a] border border-[#334155] text-xs font-medium text-slate-200 focus:outline-none focus:border-[#6366f1]"></select>
          <button id="deleteDeckBtn" type="button" class="px-3 py-2 rounded-xl text-xs font-semibold bg-rose-950/60 hover:bg-rose-900/80 text-rose-300 border border-rose-800/60">
            Delete Deck
          </button>
        </div>
      </div>

      <!-- Study Mode Tabs -->
      <nav class="grid grid-cols-2 sm:grid-cols-5 gap-2 bg-[#1e293b] p-1.5 rounded-2xl border border-[#334155]">
        <button data-mode="flashcards" class="mode-tab py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition">Flashcards</button>
        <button data-mode="learn" class="mode-tab py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition">Learn</button>
        <button data-mode="match" class="mode-tab py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition">Match</button>
        <button data-mode="test" class="mode-tab py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition">Test</button>
        <button data-mode="manage" class="mode-tab col-span-2 sm:col-span-1 py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition">Manage Cards</button>
      </nav>

      <!-- MODE 1: FLASHCARDS -->
      <div id="mode-flashcards" class="mode-panel space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="text-sm text-slate-300 font-medium">
            Card <span id="fcIndexLabel" class="text-white font-bold">0</span> of <span id="fcTotalLabel" class="text-white font-bold">0</span>
            <span class="ml-2 text-xs text-emerald-400" id="fcMasteredLabel"></span>
          </div>
          <div class="flex items-center gap-2">
            <button id="fcShuffleBtn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-[#1e293b] hover:bg-[#334155] border border-[#334155] text-slate-200">Shuffle</button>
            <button id="fcSpeechBtn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-[#1e293b] hover:bg-[#334155] border border-[#334155] text-indigo-300">🔊 Speak</button>
          </div>
        </div>

        <div id="fcEmptyState" class="hidden bg-[#1e293b] border border-[#334155] rounded-2xl p-10 text-center space-y-3">
          <p class="text-slate-300 font-semibold">This deck has no cards yet.</p>
          <button type="button" onclick="switchMode('manage')" class="px-4 py-2 rounded-xl text-sm font-semibold bg-[#6366f1] text-white">Add Cards</button>
        </div>

        <div id="fcStage" class="space-y-5">
          <div class="perspective-1200 w-full max-w-2xl mx-auto">
            <div id="flashcard3D" class="relative h-72 sm:h-80 w-full cursor-pointer preserve-3d card-transition select-none">
              <!-- Front -->
              <div class="absolute inset-0 backface-hidden bg-[#1e293b] border-2 border-[#334155] hover:border-[#6366f1]/70 rounded-3xl p-6 sm:p-8 flex flex-col items-center justify-center text-center shadow-xl">
                <span class="text-[11px] uppercase tracking-widest text-indigo-400 font-semibold mb-3">Term · Tap to flip</span>
                <p id="fcFrontText" class="text-2xl sm:text-3xl font-bold text-white leading-snug"></p>
              </div>
              <!-- Back -->
              <div class="absolute inset-0 backface-hidden rotate-y-180 bg-[#1e293b] border-2 border-[#10b981]/60 rounded-3xl p-6 sm:p-8 flex flex-col items-center justify-center text-center shadow-xl">
                <span class="text-[11px] uppercase tracking-widest text-emerald-400 font-semibold mb-3">Definition · Tap to flip</span>
                <p id="fcBackText" class="text-xl sm:text-2xl font-semibold text-slate-100 leading-relaxed"></p>
              </div>
            </div>
          </div>

          <!-- Know It / Still Learning + Nav -->
          <div class="max-w-2xl mx-auto grid grid-cols-2 gap-3">
            <button id="fcStillLearningBtn" type="button" class="py-3 px-4 rounded-2xl font-semibold text-sm bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/40 transition">
              Still Learning
            </button>
            <button id="fcKnowItBtn" type="button" class="py-3 px-4 rounded-2xl font-semibold text-sm bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/40 transition">
              Know It ✓
            </button>
          </div>

          <div class="max-w-2xl mx-auto flex items-center justify-between gap-3">
            <button id="fcPrevBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-[#1e293b] hover:bg-[#334155] border border-[#334155] text-sm font-semibold">← Previous</button>
            <button id="fcFlipBtn" type="button" class="px-5 py-2.5 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white text-sm font-semibold">Flip</button>
            <button id="fcNextBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-[#1e293b] hover:bg-[#334155] border border-[#334155] text-sm font-semibold">Next →</button>
          </div>
        </div>
      </div>

      <!-- MODE 2: LEARN -->
      <div id="mode-learn" class="mode-panel hidden max-w-2xl mx-auto space-y-5">
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-5 space-y-4">
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span id="learnProgressText">Adaptive Round</span>
            <button id="learnResetBtn" type="button" class="text-indigo-400 hover:underline font-semibold">Reset Round</button>
          </div>
          <div class="w-full h-2 rounded-full bg-[#0f172a] overflow-hidden">
            <div id="learnProgressBar" class="h-full bg-[#10b981] transition-all duration-300" style="width:0%"></div>
          </div>

          <div id="learnQuestionArea" class="space-y-4 pt-1">
            <p class="text-xs uppercase tracking-wider text-indigo-400 font-semibold" id="learnPromptType"></p>
            <h3 id="learnPromptText" class="text-xl sm:text-2xl font-bold text-white"></h3>
            <div id="learnChoices" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
            <div id="learnTypedBox" class="hidden space-y-2.5">
              <input id="learnTypedInput" type="text" placeholder="Type your answer..." class="w-full px-4 py-3 rounded-xl bg-[#0f172a] border border-[#334155] text-white focus:outline-none focus:border-[#6366f1]" />
              <button id="learnSubmitTypedBtn" type="button" class="w-full py-2.5 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white font-semibold text-sm">Check Answer</button>
            </div>
            <div id="learnFeedback" class="hidden p-3.5 rounded-xl text-sm border"></div>
            <button id="learnNextBtn" type="button" class="hidden w-full py-2.5 rounded-xl bg-[#10b981] hover:bg-emerald-500 text-slate-950 font-bold text-sm">Continue →</button>
          </div>
        </div>
      </div>

      <!-- MODE 3: MATCH -->
      <div id="mode-match" class="mode-panel hidden space-y-4">
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-4 text-sm">
            <span>Time: <strong id="matchTimer" class="text-white font-mono">0.0s</strong></span>
            <span>Best: <strong id="matchBest" class="text-emerald-400 font-mono">—</strong></span>
            <span>Pairs Left: <strong id="matchLeft" class="text-indigo-400">0</strong></span>
          </div>
          <button id="matchRestartBtn" type="button" class="px-3.5 py-1.5 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white text-xs font-semibold">Restart Match</button>
        </div>
        <div id="matchGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3"></div>
      </div>

      <!-- MODE 4: TEST -->
      <div id="mode-test" class="mode-panel hidden max-w-3xl mx-auto space-y-5">
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-5 flex flex-wrap items-center justify-between gap-3">
          <div>
            <h3 class="font-bold text-white text-lg">Practice Test</h3>
            <p class="text-xs text-slate-400">Mixed Multiple Choice, True/False &amp; Written questions</p>
          </div>
          <div class="flex items-center gap-2">
            <select id="testCountSelect" class="px-3 py-2 rounded-xl bg-[#0f172a] border border-[#334155] text-xs text-slate-200">
              <option value="5">5 Questions</option>
              <option value="10" selected>10 Questions</option>
              <option value="20">20 Questions</option>
            </select>
            <button id="testGenerateBtn" type="button" class="px-4 py-2 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white text-xs font-semibold">New Test</button>
          </div>
        </div>
        <div id="testQuestionsContainer" class="space-y-4"></div>
        <button id="testGradeBtn" type="button" class="hidden w-full py-3 rounded-2xl bg-[#10b981] hover:bg-emerald-500 text-slate-950 font-bold text-sm">Grade Test</button>
        <div id="testResultsPanel" class="hidden bg-[#1e293b] border border-[#334155] rounded-2xl p-5 space-y-4"></div>
      </div>

      <!-- MODE 5: MANAGE CARDS -->
      <div id="mode-manage" class="mode-panel hidden space-y-5">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <!-- Single Add / Edit -->
          <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-5 space-y-3">
            <h3 id="cardFormTitle" class="font-bold text-white">Add Card</h3>
            <input id="editCardId" type="hidden" />
            <input id="cardTermInput" type="text" placeholder="Term / Front" class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]" />
            <textarea id="cardDefInput" rows="3" placeholder="Definition / Back" class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]"></textarea>
            <div class="flex gap-2">
              <button id="saveCardBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white text-sm font-semibold">Save Card</button>
              <button id="cancelEditCardBtn" type="button" class="hidden px-4 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-slate-300 text-sm">Cancel</button>
            </div>
          </div>

          <!-- Bulk Import & JSON Backup -->
          <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-5 space-y-3">
            <h3 class="font-bold text-white">Bulk Import (Term TAB or :: Definition)</h3>
            <textarea id="bulkImportText" rows="4" placeholder="Photosynthesis :: Process plants use to convert light into energy&#10;Mitosis :: Cell division producing two identical cells" class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]"></textarea>
            <div class="flex flex-wrap gap-2">
              <button id="bulkImportBtn" type="button" class="px-4 py-2 rounded-xl bg-[#10b981] hover:bg-emerald-500 text-slate-950 text-xs font-bold">Import Cards</button>
              <button id="exportJsonBtn" type="button" class="px-4 py-2 rounded-xl bg-[#0f172a] hover:bg-[#334155] border border-[#334155] text-slate-200 text-xs font-semibold">Export JSON</button>
              <label class="px-4 py-2 rounded-xl bg-[#0f172a] hover:bg-[#334155] border border-[#334155] text-slate-200 text-xs font-semibold cursor-pointer">
                Import JSON
                <input id="importJsonInput" type="file" accept="application/json" class="hidden" />
              </label>
            </div>
          </div>
        </div>

        <!-- Cards Table / List -->
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl overflow-hidden">
          <div class="px-5 py-3.5 border-b border-[#334155] flex items-center justify-between">
            <h3 class="font-bold text-white text-sm">Cards in Deck (<span id="manageCardCount">0</span>/300)</h3>
          </div>
          <div id="manageCardsList" class="divide-y divide-[#334155]/70"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- New Deck Modal -->
  <div id="newDeckModal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-[#1e293b] border border-[#334155] rounded-2xl w-full max-w-md p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-white">Create New Deck</h3>
        <button id="closeNewDeckBtn" type="button" class="text-slate-400 hover:text-white text-xl leading-none">&times;</button>
      </div>
      <input id="newDeckTitle" type="text" placeholder="Deck title (e.g., Biology Chapter 4)" class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]" />
      <textarea id="newDeckDesc" rows="2" placeholder="Optional description..." class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]"></textarea>
      <select id="newDeckFolder" class="w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white focus:outline-none focus:border-[#6366f1]"></select>
      <button id="createDeckSubmitBtn" type="button" class="w-full py-2.5 rounded-xl bg-[#6366f1] hover:bg-indigo-500 text-white font-semibold text-sm">Create Deck</button>
    </div>
  </div>

  <!-- Install / PWA Note Modal -->
  <div id="installHelpModal" class="hidden fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-[#1e293b] border border-[#334155] rounded-2xl w-full max-w-md p-5 space-y-3">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-white">Install MemoryRoom</h3>
        <button id="closeInstallHelpBtn" type="button" class="text-slate-400 hover:text-white text-xl leading-none">&times;</button>
      </div>
      <p class="text-sm text-slate-300 leading-relaxed">
        Once hosted on <strong>GitHub Pages</strong>, open your live URL in your mobile browser:
      </p>
      <ul class="text-sm text-slate-300 space-y-2 list-disc pl-5">
        <li><strong>iPhone (Safari):</strong> Tap <em>Share</em> → <em>Add to Home Screen</em>.</li>
        <li><strong>Android (Chrome):</strong> Tap <em>⋮ Menu</em> → <em>Add to Home screen</em> or <em>Install app</em>.</li>
      </ul>
      <p class="text-xs text-slate-400 pt-1">
        Tip: For full offline PWA caching on GitHub Pages, you can add a <code>manifest.webmanifest</code> and <code>sw.js</code> in the repo root alongside <code>index.html</code>.
      </p>
    </div>
  </div>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-[calc(100%-2rem)] pointer-events-none"></div>

  <script>
    const STORAGE_KEY = 'memoryroom_v2_state';
    const LEGACY_KEYS = ['memoryroom_v1_state', 'memoryroom_state'];
    const MAX_CARDS_PER_DECK = 300;

    function uid(prefix = 'id') {
      return `${prefix}_${Math.random().toString(36).slice(2, 9)}_${Date.now().toString(36)}`;
    }

    function escapeHtml(str = '') {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const colors = {
        info: 'bg-[#1e293b] border-[#6366f1] text-slate-100',
        success: 'bg-[#1e293b] border-[#10b981] text-emerald-200',
        warn: 'bg-amber-950/95 border-amber-500 text-amber-100',
        error: 'bg-rose-950/95 border-rose-500 text-rose-100',
      };
      const el = document.createElement('div');
      el.className = `toast-anim px-4 py-3 rounded-xl border text-xs sm:text-sm font-medium shadow-xl ${colors[type] || colors.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3400);
    }

    function createDefaultState() {
      const folderId = uid('fld');
      const deckId = uid('dck');
      return {
        folders: [
          { id: folderId, name: 'General Study' },
          { id: uid('fld'), name: 'Languages' },
        ],
        decks: [
          {
            id: deckId,
            folderId,
            title: 'Starter Study Deck',
            description: 'Sample cards to try Flashcards, Learn, Match, and Test.',
            bestMatchTime: null,
            cards: [
              { id: uid('crd'), term: 'Active Recall', definition: 'Retrieving information from memory rather than passively re-reading.', mastered: true },
              { id: uid('crd'), term: 'Spaced Repetition', definition: 'Reviewing material at increasing intervals right before forgetting.', mastered: false },
              { id: uid('crd'), term: 'PWA', definition: 'Progressive Web App that can be installed from a browser.', mastered: false },
              { id: uid('crd'), term: 'Deck Capacity', definition: 'Strict maximum of 300 flashcards per deck in MemoryRoom.', mastered: true },
            ],
          },
        ],
      };
    }

    function sanitizeDeck(rawDeck, folders, notices) {
      const validFolderIds = new Set(folders.map(f => f.id));
      const fallbackFolderId = folders[0]?.id || null;
      const rawCards = Array.isArray(rawDeck?.cards) ? rawDeck.cards : [];
      let cards = rawCards
        .filter(c => c && (c.term || c.definition))
        .map(c => ({
          id: c.id || uid('crd'),
          term: String(c.term || '').trim(),
          definition: String(c.definition || '').trim(),
          mastered: Boolean(c.mastered),
        }));

      if (cards.length > MAX_CARDS_PER_DECK) {
        const trimmed = cards.length - MAX_CARDS_PER_DECK;
        cards = cards.slice(0, MAX_CARDS_PER_DECK);
        notices.push(`Trimmed ${trimmed} card(s) from "${rawDeck?.title || 'Deck'}" to enforce the 300-card limit.`);
      }

      return {
        id: rawDeck?.id || uid('dck'),
        folderId: validFolderIds.has(rawDeck?.folderId) ? rawDeck.folderId : fallbackFolderId,
        title: String(rawDeck?.title || 'Untitled Deck').trim() || 'Untitled Deck',
        description: String(rawDeck?.description || '').trim(),
        bestMatchTime: typeof rawDeck?.bestMatchTime === 'number' ? rawDeck.bestMatchTime : null,
        cards,
      };
    }

    function loadState() {
      const notices = [];
      let raw = null;
      try {
        const current = localStorage.getItem(STORAGE_KEY);
        if (current) {
          raw = JSON.parse(current);
        } else {
          for (const key of LEGACY_KEYS) {
            const legacy = localStorage.getItem(key);
            if (legacy) {
              raw = JSON.parse(legacy);
              notices.push('Migrated your previous MemoryRoom data.');
              break;
            }
          }
        }
      } catch (err) {
        notices.push('Could not read saved data; started fresh.');
      }

      if (!raw || !Array.isArray(raw.decks)) {
        return { state: createDefaultState(), notices };
      }

      const folders = Array.isArray(raw.folders) && raw.folders.length
        ? raw.folders.map(f => ({ id: f.id || uid('fld'), name: String(f.name || 'Folder').trim() || 'Folder' }))
        : [{ id: uid('fld'), name: 'General Study' }];

      const decks = raw.decks.map(d => sanitizeDeck(d, folders, notices));
      return { state: { folders, decks }, notices };
    }

    const { state: initialState, notices: startupNotices } = loadState();
    let state = initialState;

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        showToast('Storage full or blocked in browser.', 'error');
      }
    }

    // UI State
    let selectedFolderFilter = 'ALL';
    let deckSearchQuery = '';
    let activeDeckId = null;
    let activeMode = 'flashcards';

    // Flashcards state
    let fcOrder = [];
    let fcPointer = 0;
    let fcFlipped = false;

    // Learn state
    let learnQueue = [];
    let learnCurrent = null;
    let learnAnswered = false;
    let learnCompletedIds = new Set();

    // Match state
    let matchSelected = null;
    let matchTimerInterval = null;
    let matchElapsed = 0;
    let matchMatchedIds = new Set();

    // Test state
    let currentTestQuestions = [];

    function getActiveDeck() {
      return state.decks.find(d => d.id === activeDeckId) || null;
    }

    function getFolderName(folderId) {
      return state.folders.find(f => f.id === folderId)?.name || 'Unassigned';
    }

    // --- LIBRARY RENDERING ---
    function renderLibrary() {
      document.getElementById('libraryView').classList.remove('hidden');
      document.getElementById('studioView').classList.add('hidden');

      const totalCards = state.decks.reduce((acc, d) => acc + d.cards.length, 0);
      const totalMastered = state.decks.reduce((acc, d) => acc + d.cards.filter(c => c.mastered).length, 0);
      document.getElementById('statFolders').textContent = state.folders.length;
      document.getElementById('statDecks').textContent = state.decks.length;
      document.getElementById('statCards').textContent = totalCards;
      document.getElementById('statMastered').textContent = totalMastered;

      // Folder chips
      const chips = document.getElementById('folderChips');
      chips.innerHTML = '';

      const makeChip = (id, label, active) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = label;
        btn.className = active
          ? 'px-3.5 py-1.5 rounded-xl text-xs font-semibold bg-[#6366f1] text-white'
          : 'px-3.5 py-1.5 rounded-xl text-xs font-medium bg-[#0f172a] hover:bg-[#334155] text-slate-300 border border-[#334155]';
        btn.addEventListener('click', () => {
          selectedFolderFilter = id;
          renderLibrary();
        });
        return btn;
      };

      chips.appendChild(makeChip('ALL', `All Decks (${state.decks.length})`, selectedFolderFilter === 'ALL'));
      state.folders.forEach(folder => {
        const count = state.decks.filter(d => d.folderId === folder.id).length;
        chips.appendChild(makeChip(folder.id, `${folder.name} (${count})`, selectedFolderFilter === folder.id));
      });

      const folderActions = document.getElementById('activeFolderActions');
      if (selectedFolderFilter !== 'ALL') {
        const folder = state.folders.find(f => f.id === selectedFolderFilter);
        if (folder) {
          folderActions.classList.remove('hidden');
          folderActions.classList.add('flex');
          document.getElementById('selectedFolderLabel').textContent = folder.name;
        }
      } else {
        folderActions.classList.add('hidden');
        folderActions.classList.remove('flex');
      }

      // Decks Grid
      const q = deckSearchQuery.trim().toLowerCase();
      const filteredDecks = state.decks.filter(d => {
        const matchesFolder = selectedFolderFilter === 'ALL' || d.folderId === selectedFolderFilter;
        const matchesQuery = !q
          || d.title.toLowerCase().includes(q)
          || d.description.toLowerCase().includes(q)
          || d.cards.some(c => c.term.toLowerCase().includes(q) || c.definition.toLowerCase().includes(q));
        return matchesFolder && matchesQuery;
      });

      const grid = document.getElementById('decksGrid');
      if (!filteredDecks.length) {
        grid.innerHTML = `
          <div class="col-span-full bg-[#1e293b] border border-[#334155] rounded-2xl p-10 text-center space-y-2">
            <p class="font-semibold text-slate-200">No decks match this view.</p>
            <p class="text-sm text-slate-400">Create a new deck or switch folders.</p>
          </div>`;
        return;
      }

      grid.innerHTML = filteredDecks.map(deck => {
        const mastered = deck.cards.filter(c => c.mastered).length;
        const pct = deck.cards.length ? Math.round((mastered / deck.cards.length) * 100) : 0;
        return `
          <div data-open-deck="${escapeHtml(deck.id)}" class="cursor-pointer bg-[#1e293b] hover:bg-[#1e293b]/90 border border-[#334155] hover:border-[#6366f1] rounded-2xl p-5 flex flex-col justify-between gap-4 transition shadow-sm">
            <div class="space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-indigo-500/15 text-indigo-300 border border-indigo-500/30">${escapeHtml(getFolderName(deck.folderId))}</span>
                <span class="text-xs font-mono ${deck.cards.length >= MAX_CARDS_PER_DECK ? 'text-amber-400' : 'text-slate-400'}">${deck.cards.length}/${MAX_CARDS_PER_DECK}</span>
              </div>
              <h3 class="text-lg font-bold text-white leading-snug">${escapeHtml(deck.title)}</h3>
              <p class="text-xs text-slate-400 line-clamp-2">${escapeHtml(deck.description || 'No description.')}</p>
            </div>
            <div class="space-y-1.5">
              <div class="flex justify-between text-xs text-slate-400">
                <span>Mastered: ${mastered}/${deck.cards.length}</span>
                <span class="text-emerald-400 font-semibold">${pct}%</span>
              </div>
              <div class="w-full h-1.5 rounded-full bg-[#0f172a] overflow-hidden">
                <div class="h-full bg-[#10b981]" style="width:${pct}%"></div>
              </div>
            </div>
          </div>`;
      }).join('');

      grid.querySelectorAll('[data-open-deck]').forEach(card => {
        card.addEventListener('click', () => openDeckStudio(card.getAttribute('data-open-deck')));
      });
    }

    // --- FOLDER ACTIONS ---
    document.getElementById('createFolderBtn').addEventListener('click', () => {
      const name = prompt('Enter folder/group name:');
      if (!name || !name.trim()) return;
      const folder = { id: uid('fld'), name: name.trim() };
      state.folders.push(folder);
      selectedFolderFilter = folder.id;
      saveState();
      renderLibrary();
      showToast(`Created folder "${folder.name}".`, 'success');
    });

    document.getElementById('renameFolderBtn').addEventListener('click', () => {
      const folder = state.folders.find(f => f.id === selectedFolderFilter);
      if (!folder) return;
      const name = prompt('Rename folder:', folder.name);
      if (!name || !name.trim()) return;
      folder.name = name.trim();
      saveState();
      renderLibrary();
      showToast('Folder renamed.', 'success');
    });

    document.getElementById('deleteFolderBtn').addEventListener('click', () => {
      const folder = state.folders.find(f => f.id === selectedFolderFilter);
      if (!folder) return;
      if (state.folders.length === 1) {
        showToast('Keep at least one folder.', 'warn');
        return;
      }
      const fallback = state.folders.find(f => f.id !== folder.id);
      state.decks.forEach(d => {
        if (d.folderId === folder.id) d.folderId = fallback.id;
      });
      state.folders = state.folders.filter(f => f.id !== folder.id);
      selectedFolderFilter = 'ALL';
      saveState();
      renderLibrary();
      showToast(`Deleted "${folder.name}". Decks moved to "${fallback.name}".`, 'info');
    });

    // --- DECK MODAL ---
    function populateFolderSelect(selectEl, selectedId) {
      selectEl.innerHTML = state.folders
        .map(f => `<option value="${escapeHtml(f.id)}" ${f.id === selectedId ? 'selected' : ''}>${escapeHtml(f.name)}</option>`)
        .join('');
    }

    document.getElementById('openNewDeckBtn').addEventListener('click', () => {
      populateFolderSelect(document.getElementById('newDeckFolder'), selectedFolderFilter !== 'ALL' ? selectedFolderFilter : state.folders[0]?.id);
      document.getElementById('newDeckTitle').value = '';
      document.getElementById('newDeckDesc').value = '';
      document.getElementById('newDeckModal').classList.remove('hidden');
    });

    document.getElementById('closeNewDeckBtn').addEventListener('click', () => {
      document.getElementById('newDeckModal').classList.add('hidden');
    });

    document.getElementById('createDeckSubmitBtn').addEventListener('click', () => {
      const title = document.getElementById('newDeckTitle').value.trim();
      if (!title) {
        showToast('Please enter a deck title.', 'warn');
        return;
      }
      const deck = {
        id: uid('dck'),
        folderId: document.getElementById('newDeckFolder').value || state.folders[0]?.id,
        title,
        description: document.getElementById('newDeckDesc').value.trim(),
        bestMatchTime: null,
        cards: [],
      };
      state.decks.unshift(deck);
      saveState();
      document.getElementById('newDeckModal').classList.add('hidden');
      showToast(`Created deck "${title}".`, 'success');
      openDeckStudio(deck.id);
    });

    // --- STUDIO & MODES ---
    function openDeckStudio(deckId) {
      stopMatchTimer();
      activeDeckId = deckId;
      const deck = getActiveDeck();
      if (!deck) return renderLibrary();

      document.getElementById('libraryView').classList.add('hidden');
      document.getElementById('studioView').classList.remove('hidden');

      document.getElementById('studioTitle').textContent = deck.title;
      document.getElementById('studioDescription').textContent = deck.description || 'No description.';
      document.getElementById('studioFolderBadge').textContent = getFolderName(deck.folderId);
      updateStudioCapBadge(deck);

      const folderSelect = document.getElementById('studioFolderSelect');
      populateFolderSelect(folderSelect, deck.folderId);
      folderSelect.onchange = () => {
        deck.folderId = folderSelect.value;
        document.getElementById('studioFolderBadge').textContent = getFolderName(deck.folderId);
        saveState();
        showToast('Deck folder updated.', 'success');
      };

      resetFlashcards(false);
      resetLearn();
      setupMatch();
      generateTest();
      renderManageCards();
      switchMode(activeMode);
    }

    function updateStudioCapBadge(deck) {
      const badge = document.getElementById('studioCapBadge');
      badge.textContent = `${deck.cards.length} / ${MAX_CARDS_PER_DECK} cards`;
      badge.className = deck.cards.length >= MAX_CARDS_PER_DECK
        ? 'text-xs font-medium px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 border border-amber-500/40'
        : 'text-xs font-medium px-2.5 py-1 rounded-lg bg-[#0f172a] text-emerald-400 border border-[#334155]';
    }

    function switchMode(mode) {
      activeMode = mode;
      document.querySelectorAll('.mode-tab').forEach(btn => {
        const isActive = btn.dataset.mode === mode;
        btn.className = `mode-tab ${mode === 'manage' && btn.dataset.mode === 'manage' ? 'col-span-2 sm:col-span-1 ' : ''}py-2.5 px-3 rounded-xl text-xs sm:text-sm font-semibold transition ` +
          (isActive ? 'bg-[#6366f1] text-white shadow' : 'text-slate-300 hover:bg-[#334155]/60');
      });
      document.querySelectorAll('.mode-panel').forEach(panel => {
        panel.classList.toggle('hidden', panel.id !== `mode-${mode}`);
      });
      if (mode !== 'match') stopMatchTimer();
      if (mode === 'manage') renderManageCards();
    }

    document.querySelectorAll('.mode-tab').forEach(btn => {
      btn.addEventListener('click', () => switchMode(btn.dataset.mode));
    });

    document.getElementById('backToLibraryBtn').addEventListener('click', () => {
      stopMatchTimer();
      activeDeckId = null;
      renderLibrary();
    });

    document.getElementById('deleteDeckBtn').addEventListener('click', () => {
      const deck = getActiveDeck();
      if (!deck) return;
      state.decks = state.decks.filter(d => d.id !== deck.id);
      saveState();
      showToast(`Deleted "${deck.title}".`, 'info');
      activeDeckId = null;
      renderLibrary();
    });

    // --- FLASHCARDS MODE ---
    function resetFlashcards(shuffle = false) {
      const deck = getActiveDeck();
      if (!deck) return;
      fcOrder = deck.cards.map(c => c.id);
      if (shuffle) {
        for (let i = fcOrder.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [fcOrder[i], fcOrder[j]] = [fcOrder[j], fcOrder[i]];
        }
      }
      fcPointer = 0;
      fcFlipped = false;
      renderFlashcard();
    }

    function renderFlashcard() {
      const deck = getActiveDeck();
      if (!deck) return;
      const empty = document.getElementById('fcEmptyState');
      const stage = document.getElementById('fcStage');

      if (!deck.cards.length) {
        empty.classList.remove('hidden');
        stage.classList.add('hidden');
        document.getElementById('fcIndexLabel').textContent = '0';
        document.getElementById('fcTotalLabel').textContent = '0';
        return;
      }

      empty.classList.add('hidden');
      stage.classList.remove('hidden');

      if (fcOrder.length !== deck.cards.length) {
        fcOrder = deck.cards.map(c => c.id);
        fcPointer = Math.min(fcPointer, Math.max(0, fcOrder.length - 1));
      }

      const cardId = fcOrder[fcPointer];
      const card = deck.cards.find(c => c.id === cardId) || deck.cards[0];

      document.getElementById('fcIndexLabel').textContent = String(fcPointer + 1);
      document.getElementById('fcTotalLabel').textContent = String(deck.cards.length);
      const masteredCount = deck.cards.filter(c => c.mastered).length;
      document.getElementById('fcMasteredLabel').textContent = `(${masteredCount} mastered)`;

      document.getElementById('fcFrontText').textContent = card.term;
      document.getElementById('fcBackText').textContent = card.definition;
      document.getElementById('flashcard3D').classList.toggle('rotate-y-180', fcFlipped);
    }

    function flipFlashcard() {
      fcFlipped = !fcFlipped;
      document.getElementById('flashcard3D').classList.toggle('rotate-y-180', fcFlipped);
    }

    document.getElementById('flashcard3D').addEventListener('click', flipFlashcard);
    document.getElementById('fcFlipBtn').addEventListener('click', flipFlashcard);
    document.getElementById('fcPrevBtn').addEventListener('click', () => {
      if (!fcOrder.length) return;
      fcFlipped = false;
      fcPointer = (fcPointer - 1 + fcOrder.length) % fcOrder.length;
      renderFlashcard();
    });
    document.getElementById('fcNextBtn').addEventListener('click', () => {
      if (!fcOrder.length) return;
      fcFlipped = false;
      fcPointer = (fcPointer + 1) % fcOrder.length;
      renderFlashcard();
    });
    document.getElementById('fcShuffleBtn').addEventListener('click', () => {
      resetFlashcards(true);
      showToast('Shuffled deck.', 'info');
    });
    document.getElementById('fcSpeechBtn').addEventListener('click', () => {
      const deck = getActiveDeck();
      if (!deck || !deck.cards.length || !('speechSynthesis' in window)) return;
      const card = deck.cards.find(c => c.id === fcOrder[fcPointer]) || deck.cards[0];
      const text = fcFlipped ? card.definition : card.term;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      window.speechSynthesis.speak(utter);
    });

    function markCurrentCard(mastered) {
      const deck = getActiveDeck();
      if (!deck || !fcOrder.length) return;
      const card = deck.cards.find(c => c.id === fcOrder[fcPointer]);
      if (!card) return;
      card.mastered = mastered;
      saveState();
      fcFlipped = false;
      fcPointer = (fcPointer + 1) % fcOrder.length;
      renderFlashcard();
      showToast(mastered ? 'Marked as Know It.' : 'Marked as Still Learning.', mastered ? 'success' : 'warn');
    }

    document.getElementById('fcKnowItBtn').addEventListener('click', () => markCurrentCard(true));
    document.getElementById('fcStillLearningBtn').addEventListener('click', () => markCurrentCard(false));

    // --- LEARN MODE ---
    function resetLearn() {
      const deck = getActiveDeck();
      learnCompletedIds = new Set();
      learnQueue = deck ? deck.cards.map(c => c.id) : [];
      learnAnswered = false;
      nextLearnQuestion();
    }

    function nextLearnQuestion() {
      const deck = getActiveDeck();
      const area = document.getElementById('learnQuestionArea');
      const feedback = document.getElementById('learnFeedback');
      const nextBtn = document.getElementById('learnNextBtn');
      feedback.classList.add('hidden');
      nextBtn.classList.add('hidden');
      learnAnswered = false;

      if (!deck || !deck.cards.length) {
        document.getElementById('learnProgressText').textContent = 'No cards in deck';
        document.getElementById('learnProgressBar').style.width = '0%';
        document.getElementById('learnPromptText').textContent = 'Add cards in Manage Cards to start Learn mode.';
        document.getElementById('learnChoices').innerHTML = '';
        document.getElementById('learnTypedBox').classList.add('hidden');
        return;
      }

      const pct = Math.round((learnCompletedIds.size / deck.cards.length) * 100);
      document.getElementById('learnProgressBar').style.width = `${pct}%`;
      document.getElementById('learnProgressText').textContent = `Mastered in round: ${learnCompletedIds.size} / ${deck.cards.length}`;

      if (!learnQueue.length) {
        document.getElementById('learnPromptType').textContent = 'Round Complete';
        document.getElementById('learnPromptText').textContent = 'You completed every card in this deck!';
        document.getElementById('learnChoices').innerHTML = '';
        document.getElementById('learnTypedBox').classList.add('hidden');
        return;
      }

      const targetId = learnQueue.shift();
      const card = deck.cards.find(c => c.id === targetId) || deck.cards[0];
      learnCurrent = card;

      const useTyped = deck.cards.length >= 2 && (card.mastered || Math.random() < 0.35);
      const choicesEl = document.getElementById('learnChoices');
      const typedBox = document.getElementById('learnTypedBox');

      document.getElementById('learnPromptType').textContent = useTyped ? 'Typed Recall' : 'Multiple Choice';
      document.getElementById('learnPromptText').textContent = card.term;

      if (useTyped || deck.cards.length < 2) {
        choicesEl.innerHTML = '';
        typedBox.classList.remove('hidden');
        const input = document.getElementById('learnTypedInput');
        input.value = '';
        input.focus();
      } else {
        typedBox.classList.add('hidden');
        const distractors = deck.cards
          .filter(c => c.id !== card.id)
          .sort(() => Math.random() - 0.5)
          .slice(0, 3);
        const options = [card, ...distractors].sort(() => Math.random() - 0.5);
        choicesEl.innerHTML = options.map(opt => `
          <button type="button" data-answer="${escapeHtml(opt.definition)}" class="learn-choice text-left p-3.5 rounded-xl bg-[#0f172a] hover:bg-[#334155] border border-[#334155] text-sm text-slate-100 transition">
            ${escapeHtml(opt.definition)}
          </button>
        `).join('');
        choicesEl.querySelectorAll('.learn-choice').forEach(btn => {
          btn.addEventListener('click', () => evaluateLearnAnswer(btn.getAttribute('data-answer')));
        });
      }
    }

    function evaluateLearnAnswer(userAnswer) {
      if (learnAnswered || !learnCurrent) return;
      learnAnswered = true;
      const deck = getActiveDeck();
      const expected = learnCurrent.definition.trim();
      const isCorrect = userAnswer.trim().toLowerCase() === expected.toLowerCase();

      const feedback = document.getElementById('learnFeedback');
      feedback.classList.remove('hidden');
      if (isCorrect) {
        feedback.className = 'p-3.5 rounded-xl text-sm border bg-emerald-500/15 border-emerald-500/40 text-emerald-200';
        feedback.textContent = 'Correct!';
        learnCompletedIds.add(learnCurrent.id);
        learnCurrent.mastered = true;
      } else {
        feedback.className = 'p-3.5 rounded-xl text-sm border bg-rose-500/15 border-rose-500/40 text-rose-200';
        feedback.textContent = `Not quite. Answer: ${expected}`;
        learnQueue.push(learnCurrent.id);
      }
      if (deck) saveState();
      document.getElementById('learnNextBtn').classList.remove('hidden');
    }

    document.getElementById('learnSubmitTypedBtn').addEventListener('click', () => {
      evaluateLearnAnswer(document.getElementById('learnTypedInput').value);
    });
    document.getElementById('learnNextBtn').addEventListener('click', nextLearnQuestion);
    document.getElementById('learnResetBtn').addEventListener('click', resetLearn);

    // --- MATCH MODE ---
    function stopMatchTimer() {
      if (matchTimerInterval) {
        clearInterval(matchTimerInterval);
        matchTimerInterval = null;
      }
    }

    function setupMatch() {
      stopMatchTimer();
      const deck = getActiveDeck();
      const grid = document.getElementById('matchGrid');
      matchSelected = null;
      matchMatchedIds = new Set();
      matchElapsed = 0;
      document.getElementById('matchTimer').textContent = '0.0s';
      document.getElementById('matchBest').textContent = deck?.bestMatchTime != null ? `${deck.bestMatchTime.toFixed(1)}s` : '—';

      if (!deck || deck.cards.length < 2) {
        document.getElementById('matchLeft').textContent = '0';
        grid.innerHTML = `<div class="col-span-full bg-[#1e293b] border border-[#334155] rounded-2xl p-8 text-center text-sm text-slate-400">Add at least 2 cards to play Match.</div>`;
        return;
      }

      const pool = [...deck.cards].sort(() => Math.random() - 0.5).slice(0, 6);
      document.getElementById('matchLeft').textContent = String(pool.length);

      const tiles = [];
      pool.forEach(c => {
        tiles.push({ pairId: c.id, kind: 'term', text: c.term });
        tiles.push({ pairId: c.id, kind: 'def', text: c.definition });
      });
      tiles.sort(() => Math.random() - 0.5);

      grid.innerHTML = tiles.map((t, idx) => `
        <button type="button" data-idx="${idx}" data-pair="${escapeHtml(t.pairId)}" class="match-tile min-h-[92px] p-3.5 rounded-2xl bg-[#1e293b] hover:bg-[#334155] border border-[#334155] text-xs sm:text-sm text-slate-100 font-medium flex items-center justify-center text-center transition">
          ${escapeHtml(t.text)}
        </button>
      `).join('');

      matchTimerInterval = setInterval(() => {
        matchElapsed += 0.1;
        document.getElementById('matchTimer').textContent = `${matchElapsed.toFixed(1)}s`;
      }, 100);

      grid.querySelectorAll('.match-tile').forEach(btn => {
        btn.addEventListener('click', () => {
          const pairId = btn.getAttribute('data-pair');
          if (matchMatchedIds.has(pairId) || btn === matchSelected) return;

          btn.classList.add('border-[#6366f1]', 'bg-indigo-500/20');
          if (!matchSelected) {
            matchSelected = btn;
            return;
          }

          const prev = matchSelected;
          const prevPair = prev.getAttribute('data-pair');
          matchSelected = null;

          if (prevPair === pairId) {
            matchMatchedIds.add(pairId);
            prev.className = 'match-tile min-h-[92px] p-3.5 rounded-2xl bg-emerald-500/15 border border-emerald-500/40 text-emerald-200 text-xs sm:text-sm font-medium flex items-center justify-center text-center opacity-60';
            btn.className = prev.className;
            document.getElementById('matchLeft').textContent = String(pool.length - matchMatchedIds.size);

            if (matchMatchedIds.size === pool.length) {
              stopMatchTimer();
              const finalTime = Number(matchElapsed.toFixed(1));
              if (deck.bestMatchTime == null || finalTime < deck.bestMatchTime) {
                deck.bestMatchTime = finalTime;
                saveState();
                document.getElementById('matchBest').textContent = `${finalTime.toFixed(1)}s`;
                showToast(`New best Match time: ${finalTime.toFixed(1)}s!`, 'success');
              } else {
                showToast(`Completed Match in ${finalTime.toFixed(1)}s!`, 'success');
              }
            }
          } else {
            prev.classList.add('border-rose-500', 'bg-rose-500/20');
            btn.classList.add('border-rose-500', 'bg-rose-500/20');
            setTimeout(() => {
              [prev, btn].forEach(el => {
                el.classList.remove('border-[#6366f1]', 'bg-indigo-500/20', 'border-rose-500', 'bg-rose-500/20');
              });
            }, 420);
          }
        });
      });
    }

    document.getElementById('matchRestartBtn').addEventListener('click', setupMatch);

    // --- TEST MODE ---
    function generateTest() {
      const deck = getActiveDeck();
      const container = document.getElementById('testQuestionsContainer');
      const gradeBtn = document.getElementById('testGradeBtn');
      const resultsPanel = document.getElementById('testResultsPanel');
      resultsPanel.classList.add('hidden');

      if (!deck || !deck.cards.length) {
        container.innerHTML = `<div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-8 text-center text-sm text-slate-400">Add cards to generate a test.</div>`;
        gradeBtn.classList.add('hidden');
        return;
      }

      const desired = Math.min(Number(document.getElementById('testCountSelect').value) || 10, deck.cards.length);
      const pool = [...deck.cards].sort(() => Math.random() - 0.5).slice(0, desired);

      currentTestQuestions = pool.map((card, i) => {
        const types = deck.cards.length >= 2 ? ['mc', 'tf', 'written'] : ['written'];
        const type = types[i % types.length];

        if (type === 'mc') {
          const distractors = deck.cards.filter(c => c.id !== card.id).sort(() => Math.random() - 0.5).slice(0, 3);
          const options = [card.definition, ...distractors.map(d => d.definition)].sort(() => Math.random() - 0.5);
          return { id: i, type, card, prompt: card.term, options, answer: card.definition };
        }
        if (type === 'tf') {
          const isTrue = Math.random() < 0.5;
          const other = deck.cards.filter(c => c.id !== card.id)[0];
          const shownDef = isTrue || !other ? card.definition : other.definition;
          return { id: i, type, card, prompt: `"${card.term}" means "${shownDef}"`, options: ['True', 'False'], answer: isTrue || !other ? 'True' : 'False' };
        }
        return { id: i, type, card, prompt: card.term, answer: card.definition };
      });

      container.innerHTML = currentTestQuestions.map((q, idx) => `
        <div class="bg-[#1e293b] border border-[#334155] rounded-2xl p-5 space-y-3">
          <p class="text-xs uppercase tracking-wider text-indigo-400 font-semibold">Q${idx + 1} · ${q.type === 'mc' ? 'Multiple Choice' : q.type === 'tf' ? 'True / False' : 'Written'}</p>
          <p class="font-semibold text-white">${escapeHtml(q.prompt)}</p>
          ${q.type === 'written'
            ? `<input data-qidx="${idx}" type="text" placeholder="Type answer..." class="test-input w-full px-3.5 py-2.5 rounded-xl bg-[#0f172a] border border-[#334155] text-sm text-white" />`
            : `<div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                ${q.options.map(opt => `
                  <label class="flex items-center gap-2.5 p-3 rounded-xl bg-[#0f172a] border border-[#334155] text-sm cursor-pointer">
                    <input type="radio" name="test_q_${idx}" value="${escapeHtml(opt)}" class="accent-[#6366f1]" />
                    <span>${escapeHtml(opt)}</span>
                  </label>
                `).join('')}
              </div>`
          }
        </div>
      `).join('');

      gradeBtn.classList.remove('hidden');
    }

    document.getElementById('testGenerateBtn').addEventListener('click', generateTest);

    document.getElementById('testGradeBtn').addEventListener('click', () => {
      if (!currentTestQuestions.length) return;
      let correctCount = 0;
      const missed = [];

      currentTestQuestions.forEach((q, idx) => {
        let userVal = '';
        if (q.type === 'written') {
          userVal = (document.querySelector(`.test-input[data-qidx="${idx}"]`)?.value || '').trim();
        } else {
          userVal = (document.querySelector(`input[name="test_q_${idx}"]:checked`)?.value || '').trim();
        }
        if (userVal.toLowerCase() === q.answer.trim().toLowerCase()) {
          correctCount++;
        } else {
          missed.push({ q, userVal });
        }
      });

      const pct = Math.round((correctCount / currentTestQuestions.length) * 100);
      const panel = document.getElementById('testResultsPanel');
      panel.classList.remove('hidden');
      panel.innerHTML = `
        <div class="flex items-center justify-between">
          <h4 class="text-lg font-bold text-white">Score: ${correctCount}/${currentTestQuestions.length} (${pct}%)</h4>
          <span class="text-xs font-semibold px-3 py-1 rounded-full ${pct >= 70 ? 'bg-emerald-500/20 text-emerald-300' : 'bg-amber-500/20 text-amber-300'}">${pct >= 70 ? 'Passed' : 'Keep Reviewing'}</span>
        </div>
        ${missed.length ? `
          <div class="space-y-2">
            <p class="text-xs uppercase tracking-wider text-rose-400 font-semibold">Missed Questions Review</p>
            ${missed.map(m => `
              <div class="p-3 rounded-xl bg-[#0f172a] border border-rose-500/30 text-xs space-y-1">
                <p class="font-semibold text-white">${escapeHtml(m.q.prompt)}</p>
                <p class="text-rose-300">Your answer: ${escapeHtml(m.userVal || '(blank)')}</p>
                <p class="text-emerald-300">Correct: ${escapeHtml(m.q.answer)}</p>
              </div>
            `).join('')}
          </div>
        ` : `<p class="text-sm text-emerald-300">Perfect score! No missed cards.</p>`}
      `;
      panel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    });

    // --- MANAGE CARDS & 300-CARD CAP ---
    function renderManageCards() {
      const deck = getActiveDeck();
      if (!deck) return;
      updateStudioCapBadge(deck);
      document.getElementById('manageCardCount').textContent = String(deck.cards.length);

      const list = document.getElementById('manageCardsList');
      if (!deck.cards.length) {
        list.innerHTML = `<div class="p-6 text-center text-sm text-slate-400">No cards in this deck yet.</div>`;
        return;
      }

      list.innerHTML = deck.cards.map(c => `
        <div class="px-5 py-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="min-w-0 space-y-0.5">
            <p class="font-semibold text-white text-sm">${escapeHtml(c.term)} ${c.mastered ? '<span class="ml-1.5 text-[10px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300">Mastered</span>' : ''}</p>
            <p class="text-xs text-slate-400">${escapeHtml(c.definition)}</p>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <button type="button" data-edit-card="${escapeHtml(c.id)}" class="px-3 py-1.5 rounded-lg bg-[#0f172a] hover:bg-[#334155] border border-[#334155] text-xs text-slate-200">Edit</button>
            <button type="button" data-del-card="${escapeHtml(c.id)}" class="px-3 py-1.5 rounded-lg bg-rose-950/60 hover:bg-rose-900/80 border border-rose-800/60 text-xs text-rose-300">Delete</button>
          </div>
        </div>
      `).join('');

      list.querySelectorAll('[data-edit-card]').forEach(btn => {
        btn.addEventListener('click', () => {
          const card = deck.cards.find(c => c.id === btn.getAttribute('data-edit-card'));
          if (!card) return;
          document.getElementById('editCardId').value = card.id;
          document.getElementById('cardTermInput').value = card.term;
          document.getElementById('cardDefInput').value = card.definition;
          document.getElementById('cardFormTitle').textContent = 'Edit Card';
          document.getElementById('cancelEditCardBtn').classList.remove('hidden');
        });
      });

      list.querySelectorAll('[data-del-card]').forEach(btn => {
        btn.addEventListener('click', () => {
          deck.cards = deck.cards.filter(c => c.id !== btn.getAttribute('data-del-card'));
          saveState();
          renderManageCards();
          resetFlashcards(false);
          showToast('Card deleted.', 'info');
        });
      });
    }

    function resetCardForm() {
      document.getElementById('editCardId').value = '';
      document.getElementById('cardTermInput').value = '';
      document.getElementById('cardDefInput').value = '';
      document.getElementById('cardFormTitle').textContent = 'Add Card';
      document.getElementById('cancelEditCardBtn').classList.add('hidden');
    }

    document.getElementById('cancelEditCardBtn').addEventListener('click', resetCardForm);

    document.getElementById('saveCardBtn').addEventListener('click', () => {
      const deck = getActiveDeck();
      if (!deck) return;
      const term = document.getElementById('cardTermInput').value.trim();
      const definition = document.getElementById('cardDefInput').value.trim();
      if (!term || !definition) {
        showToast('Both term and definition are required.', 'warn');
        return;
      }

      const editId = document.getElementById('editCardId').value;
      if (editId) {
        const existing = deck.cards.find(c => c.id === editId);
        if (existing) {
          existing.term = term;
          existing.definition = definition;
          showToast('Card updated.', 'success');
        }
      } else {
        if (deck.cards.length >= MAX_CARDS_PER_DECK) {
          showToast(`Deck limit reached (${MAX_CARDS_PER_DECK} cards max).`, 'error');
          return;
        }
        deck.cards.push({ id: uid('crd'), term, definition, mastered: false });
        showToast('Card added.', 'success');
      }

      saveState();
      resetCardForm();
      renderManageCards();
      resetFlashcards(false);
    });

    document.getElementById('bulkImportBtn').addEventListener('click', () => {
      const deck = getActiveDeck();
      if (!deck) return;
      const rawText = document.getElementById('bulkImportText').value;
      const parsed = rawText
        .split(/\r?\n/)
        .map(line => line.trim())
        .filter(Boolean)
        .map(line => {
          const sep = line.includes('::') ? '::' : '\t';
          const parts = line.split(sep);
          if (parts.length < 2) return null;
          return {
            id: uid('crd'),
            term: parts[0].trim(),
            definition: parts.slice(1).join(sep).trim(),
            mastered: false,
          };
        })
        .filter(c => c && c.term && c.definition);

      if (!parsed.length) {
        showToast('No valid lines found. Use "Term :: Definition".', 'warn');
        return;
      }

      const available = MAX_CARDS_PER_DECK - deck.cards.length;
      if (available <= 0) {
        showToast(`Deck is already at the ${MAX_CARDS_PER_DECK}-card maximum.`, 'error');
        return;
      }

      const accepted = parsed.slice(0, available);
      const skipped = parsed.length - accepted.length;
      deck.cards.push(...accepted);
      saveState();
      document.getElementById('bulkImportText').value = '';
      renderManageCards();
      resetFlashcards(false);

      if (skipped > 0) {
        showToast(`Imported ${accepted.length} card(s); skipped ${skipped} to respect the 300-card cap.`, 'warn');
      } else {
        showToast(`Imported ${accepted.length} card(s).`, 'success');
      }
    });

    document.getElementById('exportJsonBtn').addEventListener('click', () => {
      const deck = getActiveDeck();
      if (!deck) return;
      const payload = {
        app: 'MemoryRoom',
        version: 2,
        exportedAt: new Date().toISOString(),
        folderName: getFolderName(deck.folderId),
        deck,
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `${deck.title.toLowerCase().replace(/[^a-z0-9]+/g, '-') || 'memoryroom-deck'}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Deck JSON exported.', 'success');
    });

    document.getElementById('importJsonInput').addEventListener('change', async (e) => {
      const file = e.target.files?.[0];
      e.target.value = '';
      if (!file) return;
      try {
        const text = await file.text();
        const data = JSON.parse(text);
        const rawDeck = data.deck || data;
        if (!rawDeck || !Array.isArray(rawDeck.cards)) {
          showToast('Invalid MemoryRoom JSON backup.', 'error');
          return;
        }
        const notices = [];
        const sanitized = sanitizeDeck(rawDeck, state.folders, notices);
        sanitized.id = uid('dck');
        state.decks.unshift(sanitized);
        saveState();
        notices.forEach(n => showToast(n, 'warn'));
        showToast(`Imported deck "${sanitized.title}" (${sanitized.cards.length} cards).`, 'success');
        openDeckStudio(sanitized.id);
      } catch (err) {
        showToast('Could not parse JSON file.', 'error');
      }
    });

    // --- GLOBAL EVENTS ---
    document.getElementById('homeBtn').addEventListener('click', () => {
      stopMatchTimer();
      activeDeckId = null;
      renderLibrary();
    });
    document.getElementById('deckSearchInput').addEventListener('input', (e) => {
      deckSearchQuery = e.target.value;
      renderLibrary();
    });
    document.getElementById('openInstallHelpBtn').addEventListener('click', () => {
      document.getElementById('installHelpModal').classList.remove('hidden');
    });
    document.getElementById('closeInstallHelpBtn').addEventListener('click', () => {
      document.getElementById('installHelpModal').classList.add('hidden');
    });

    // Boot
    renderLibrary();
    startupNotices.forEach(n => showToast(n, 'warn'));
  </script>
</body>
</html>
```# MemoryRoom-
Flashcards, study notes, and memorization decks.
