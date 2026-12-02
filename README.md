<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>[Your Full Name] — B.Eng. CSE CV</title>
  
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
              900: '#312e81',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Custom subtle background grid pattern */
    .bg-grid {
      background-size: 32px 32px;
      background-image: 
        linear-gradient(to right, rgba(99, 102, 241, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(99, 102, 241, 0.06) 1px, transparent 1px);
    }
    .dark .bg-grid {
      background-image: 
        linear-gradient(to right, rgba(99, 102, 241, 0.08) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(99, 102, 241, 0.08) 1px, transparent 1px);
    }

    /* Executive Print Stylesheet for clean single-page PDF export */
    @media print {
      @page {
        margin: 0.5in;
        size: auto;
      }
      body {
        background: #ffffff !important;
        color: #111827 !important;
        font-size: 11pt !important;
        line-height: 1.4 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-reset {
        background: transparent !important;
        box-shadow: none !important;
        border: 1px solid #e5e7eb !important;
        color: #111827 !important;
        padding: 12px !important;
        margin-bottom: 12px !important;
        break-inside: avoid;
      }
      .print-container {
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .print-grid {
        display: block !important;
      }
      .print-text-dark {
        color: #111827 !important;
      }
      .print-text-muted {
        color: #4b5563 !important;
      }
      .print-badge {
        border: 1px solid #cbd5e1 !important;
        background: #f8fafc !important;
        color: #1e293b !important;
      }
      a {
        text-decoration: none !important;
        color: #1d4ed8 !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 bg-grid min-h-screen antialiased selection:bg-indigo-500 selection:text-white transition-colors duration-300">

  <!-- Top Utility Bar (Hidden on Print) -->
  <header class="no-print sticky top-0 z-40 backdrop-blur-md bg-white/80 dark:bg-slate-950/80 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- Status Pill -->
      <div class="flex items-center gap-2.5">
        <span class="relative flex h-2.5 w-2.5">
          <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
          <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
        </span>
        <span class="font-mono text-xs sm:text-sm font-medium text-slate-600 dark:text-slate-300">
          AUB Mediterraneo · B.Eng. CSE
        </span>
      </div>

      <!-- Action Controls -->
      <div class="flex items-center gap-2 sm:gap-3">
        <!-- Customize Placeholders Button -->
        <button 
          id="openCustomizerBtn"
          type="button"
          class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-medium bg-indigo-50 text-indigo-700 hover:bg-indigo-100 dark:bg-indigo-500/15 dark:text-indigo-300 dark:hover:bg-indigo-500/25 border border-indigo-200/70 dark:border-indigo-500/30 transition-all cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
          </svg>
          <span>Customize Info</span>
        </button>

        <!-- Print / Save PDF Button -->
        <button 
          onclick="window.print()"
          type="button"
          class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-medium bg-slate-900 text-white hover:bg-slate-800 dark:bg-white dark:text-slate-900 dark:hover:bg-slate-200 shadow-sm transition-all cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
          </svg>
          <span class="hidden sm:inline">Print / PDF</span>
        </button>

        <!-- Dark / Light Theme Toggle -->
        <button 
          id="themeToggleBtn"
          type="button"
          aria-label="Toggle color theme"
          class="p-2 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors cursor-pointer">
          <!-- Sun Icon (shown in dark mode) -->
          <svg id="sunIcon" class="w-4 h-4 hidden dark:block text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <!-- Moon Icon (shown in light mode) -->
          <svg id="moonIcon" class="w-4 h-4 block dark:hidden text-slate-700" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Main CV Container -->
  <main class="print-container max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-12 space-y-6">

    <!-- HERO CARD -->
    <section class="print-reset relative overflow-hidden rounded-3xl bg-white dark:bg-slate-900/90 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-10 shadow-sm">
      <!-- Subtle Ambient Glow -->
      <div class="no-print pointer-events-none absolute -top-24 -right-24 w-72 h-72 rounded-full bg-indigo-500/10 dark:bg-indigo-500/15 blur-3xl"></div>
      <div class="no-print pointer-events-none absolute -bottom-24 -left-24 w-72 h-72 rounded-full bg-cyan-500/10 dark:bg-cyan-500/10 blur-3xl"></div>

      <div class="relative flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div class="space-y-3">
          <div class="no-print inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-mono font-medium bg-indigo-50 text-indigo-700 dark:bg-indigo-500/10 dark:text-indigo-300 border border-indigo-200/60 dark:border-indigo-500/20">
            <span>&gt;_</span>
            <span>CURRICULUM VITAE</span>
          </div>

          <h1 id="displayFullName" class="print-text-dark text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white">
            [Your Full Name]
          </h1>

          <p class="print-text-muted text-base sm:text-lg font-medium text-slate-600 dark:text-slate-300">
            B.Eng. Computer Science and Engineering Student <span class="text-indigo-500 mx-1">·</span> Software &amp; Systems Enthusiast
          </p>
        </div>

        <!-- Contact Metadata Pills -->
        <div class="flex flex-col gap-2.5 text-sm">
          <!-- Email -->
          <div class="flex items-center gap-2">
            <a id="displayEmailLink" href="mailto:[your.email@example.com]" class="group inline-flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800/70 hover:bg-indigo-50 dark:hover:bg-indigo-500/15 border border-slate-200/80 dark:border-slate-700/80 text-slate-700 dark:text-slate-200 transition-colors">
              <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
              <span id="displayEmail" class="font-mono text-xs sm:text-sm">[your.email@example.com]</span>
            </a>
            <button id="copyEmailBtn" type="button" title="Copy Email" class="no-print p-2 rounded-xl bg-slate-50 dark:bg-slate-800/70 hover:bg-slate-100 dark:hover:bg-slate-700 border border-slate-200/80 dark:border-slate-700/80 text-slate-500 dark:text-slate-400 transition-colors cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
            </button>
          </div>

          <!-- GitHub -->
          <a id="displayGithubLink" href="https://github.com/[your-username]" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800/70 hover:bg-indigo-50 dark:hover:bg-indigo-500/15 border border-slate-200/80 dark:border-slate-700/80 text-slate-700 dark:text-slate-200 transition-colors">
            <svg class="w-4 h-4 text-indigo-500 shrink-0" fill="currentColor" viewBox="0 0 24 24">
              <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
            </svg>
            <span id="displayGithubText" class="font-mono text-xs sm:text-sm">github.com/[your-username]</span>
          </a>

          <!-- Location -->
          <div class="inline-flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700/80 text-slate-700 dark:text-slate-200">
            <svg class="w-4 h-4 text-cyan-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span class="font-mono text-xs sm:text-sm">Paphos, Cyprus</span>
          </div>
        </div>
      </div>
    </section>

    <!-- BENTO GRID: MAIN CONTENT -->
    <div class="print-grid grid grid-cols-1 lg:grid-cols-12 gap-6">

      <!-- LEFT / MAIN COLUMN (7 cols on lg) -->
      <div class="lg:col-span-7 space-y-6">

        <!-- EDUCATION SECTION -->
        <section class="print-reset rounded-3xl bg-white dark:bg-slate-900/90 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
          <div class="flex items-center gap-3 mb-6">
            <div class="no-print p-2.5 rounded-xl bg-indigo-50 dark:bg-indigo-500/15 text-indigo-600 dark:text-indigo-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path d="M12 14l9-5-9-5-9 5 9 5z" />
                <path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222" />
              </svg>
            </div>
            <h2 class="print-text-dark text-sm font-mono font-semibold uppercase tracking-widest text-indigo-600 dark:text-indigo-400">
              Education
            </h2>
          </div>

          <div class="relative pl-6 border-l-2 border-slate-200 dark:border-slate-800 space-y-6">
            <!-- Entry 1: AUB Mediterraneo -->
            <div class="relative">
              <span class="no-print absolute -left-[31px] top-1.5 h-3.5 w-3.5 rounded-full border-2 border-indigo-600 bg-white dark:bg-slate-900"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 class="print-text-dark font-bold text-base sm:text-lg text-slate-900 dark:text-white">
                  AUB Mediterraneo — B.Eng. Computer Science and Engineering
                </h3>
                <span class="font-mono text-xs font-medium px-2.5 py-0.5 rounded-md bg-emerald-50 text-emerald-700 dark:bg-emerald-500/10 dark:text-emerald-300 border border-emerald-200/60 dark:border-emerald-500/20">
                  2024 – present
                </span>
              </div>
              <p class="print-text-muted text-sm text-slate-500 dark:text-slate-400 mt-1">
                Paphos, Cyprus
              </p>
            </div>

            <!-- Entry 2: High School -->
            <div class="relative">
              <span class="no-print absolute -left-[31px] top-1.5 h-3.5 w-3.5 rounded-full border-2 border-slate-400 dark:border-slate-600 bg-white dark:bg-slate-900"></span>
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <h3 id="displayHighSchool" class="print-text-dark font-bold text-base sm:text-lg text-slate-900 dark:text-white">
                  [Your High School Name]
                </h3>
                <span id="displayHighSchoolYears" class="font-mono text-xs font-medium px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-600 dark:bg-slate-800 dark:text-slate-300">
                  [Years]
                </span>
              </div>
              <p id="displayHighSchoolLocation" class="print-text-muted text-sm text-slate-500 dark:text-slate-400 mt-1">
                [City, Country]
              </p>
            </div>
          </div>
        </section>

        <!-- PROJECTS SECTION -->
        <section class="print-reset rounded-3xl bg-white dark:bg-slate-900/90 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
          <div class="flex items-center gap-3 mb-6">
            <div class="no-print p-2.5 rounded-xl bg-cyan-50 dark:bg-cyan-500/15 text-cyan-600 dark:text-cyan-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
              </svg>
            </div>
            <h2 class="print-text-dark text-sm font-mono font-semibold uppercase tracking-widest text-cyan-600 dark:text-cyan-400">
              Projects
            </h2>
          </div>

          <div class="space-y-4">
            <!-- Project 1: Personal CV Website -->
            <article class="group rounded-2xl p-5 bg-slate-50/80 dark:bg-slate-800/40 hover:bg-white dark:hover:bg-slate-800/80 border border-slate-200/80 dark:border-slate-700/70 hover:border-indigo-300 dark:hover:border-indigo-500/50 transition-all duration-200">
              <div class="flex items-start justify-between gap-3">
                <h3 class="print-text-dark font-bold text-base sm:text-lg text-slate-900 dark:text-white group-hover:text-indigo-600 dark:group-hover:text-indigo-400 transition-colors">
                  Personal CV Website
                </h3>
                <a id="displayProject1Link" href="https://[your-username].github.io/cv" target="_blank" rel="noopener noreferrer" class="no-print p-1.5 rounded-lg text-slate-400 hover:text-indigo-600 dark:hover:text-indigo-400 hover:bg-indigo-50 dark:hover:bg-indigo-500/10 transition-colors" aria-label="Open Personal CV Website">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                  </svg>
                </a>
              </div>

              <p class="print-text-muted text-sm text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                Built and published a CV as a static website using HTML and GitHub Pages.
              </p>

              <div class="mt-3 flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap gap-1.5">
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-indigo-50 text-indigo-700 dark:bg-indigo-500/15 dark:text-indigo-300">HTML5</span>
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-indigo-50 text-indigo-700 dark:bg-indigo-500/15 dark:text-indigo-300">CSS3</span>
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-indigo-50 text-indigo-700 dark:bg-indigo-500/15 dark:text-indigo-300">GitHub Pages</span>
                </div>
                <a id="displayProject1UrlText" href="https://[your-username].github.io/cv" target="_blank" rel="noopener noreferrer" class="font-mono text-xs text-indigo-600 dark:text-indigo-400 hover:underline">
                  [your-username].github.io/cv
                </a>
              </div>
            </article>

            <!-- Project 2: CSEN 100 Lab Work -->
            <article class="group rounded-2xl p-5 bg-slate-50/80 dark:bg-slate-800/40 hover:bg-white dark:hover:bg-slate-800/80 border border-slate-200/80 dark:border-slate-700/70 hover:border-cyan-300 dark:hover:border-cyan-500/50 transition-all duration-200">
              <div class="flex items-start justify-between gap-3">
                <h3 class="print-text-dark font-bold text-base sm:text-lg text-slate-900 dark:text-white group-hover:text-cyan-600 dark:group-hover:text-cyan-400 transition-colors">
                  CSEN 100 Lab Work — AUB Mediterraneo
                </h3>
                <a id="displayProject2Link" href="https://github.com/[your-username]/csen100-lab" target="_blank" rel="noopener noreferrer" class="no-print p-1.5 rounded-lg text-slate-400 hover:text-cyan-600 dark:hover:text-cyan-400 hover:bg-cyan-50 dark:hover:bg-cyan-500/10 transition-colors" aria-label="Open CSEN 100 Lab Repository">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                  </svg>
                </a>
              </div>

              <p class="print-text-muted text-sm text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                Completed 12 lab sessions covering computer hardware, networking, cloud VMs, Linux, Python, and software engineering.
              </p>

              <div class="mt-3 flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap gap-1.5">
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-cyan-50 text-cyan-700 dark:bg-cyan-500/15 dark:text-cyan-300">Python</span>
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-cyan-50 text-cyan-700 dark:bg-cyan-500/15 dark:text-cyan-300">Linux</span>
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-cyan-50 text-cyan-700 dark:bg-cyan-500/15 dark:text-cyan-300">Cloud VMs</span>
                  <span class="print-badge font-mono text-[11px] px-2 py-0.5 rounded-md bg-cyan-50 text-cyan-700 dark:bg-cyan-500/15 dark:text-cyan-300">Networking</span>
                </div>
                <a id="displayProject2UrlText" href="https://github.com/[your-username]/csen100-lab" target="_blank" rel="noopener noreferrer" class="font-mono text-xs text-cyan-600 dark:text-cyan-400 hover:underline">
                  github.com/[your-username]/csen100-lab
                </a>
              </div>
            </article>
          </div>
        </section>

      </div>

      <!-- RIGHT / SIDEBAR COLUMN (5 cols on lg) -->
      <div class="lg:col-span-5 space-y-6">

        <!-- TECHNICAL SKILLS SECTION -->
        <section class="print-reset rounded-3xl bg-white dark:bg-slate-900/90 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
          <div class="flex items-center gap-3 mb-6">
            <div class="no-print p-2.5 rounded-xl bg-violet-50 dark:bg-violet-500/15 text-violet-600 dark:text-violet-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
            </div>
            <h2 class="print-text-dark text-sm font-mono font-semibold uppercase tracking-widest text-violet-600 dark:text-violet-400">
              Technical Skills
            </h2>
          </div>

          <div class="space-y-5">
            <!-- Category 1: Programming -->
            <div>
              <h3 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2.5">
                Programming
              </h3>
              <div class="flex flex-wrap gap-2">
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-indigo-400 dark:hover:border-indigo-500 hover:-translate-y-0.5 transition-all">
                  Python
                </span>
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-indigo-400 dark:hover:border-indigo-500 hover:-translate-y-0.5 transition-all">
                  HTML/CSS
                </span>
              </div>
            </div>

            <!-- Category 2: Tools -->
            <div>
              <h3 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2.5">
                Tools
              </h3>
              <div class="flex flex-wrap gap-2">
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-cyan-400 dark:hover:border-cyan-500 hover:-translate-y-0.5 transition-all">
                  Git
                </span>
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-cyan-400 dark:hover:border-cyan-500 hover:-translate-y-0.5 transition-all">
                  GitHub
                </span>
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-cyan-400 dark:hover:border-cyan-500 hover:-translate-y-0.5 transition-all">
                  Linux command line
                </span>
              </div>
            </div>

            <!-- Category 3: Concepts -->
            <div>
              <h3 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2.5">
                Concepts
              </h3>
              <div class="flex flex-wrap gap-2">
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-violet-400 dark:hover:border-violet-500 hover:-translate-y-0.5 transition-all">
                  Computer networks
                </span>
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-violet-400 dark:hover:border-violet-500 hover:-translate-y-0.5 transition-all">
                  Cloud computing
                </span>
                <span class="print-badge px-3 py-1.5 rounded-xl text-xs sm:text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 hover:border-violet-400 dark:hover:border-violet-500 hover:-translate-y-0.5 transition-all">
                  Version control
                </span>
              </div>
            </div>
          </div>
        </section>

        <!-- LANGUAGES SECTION -->
        <section class="print-reset rounded-3xl bg-white dark:bg-slate-900/90 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
          <div class="flex items-center gap-3 mb-6">
            <div class="no-print p-2.5 rounded-xl bg-emerald-50 dark:bg-emerald-500/15 text-emerald-600 dark:text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129" />
              </svg>
            </div>
            <h2 class="print-text-dark text-sm font-mono font-semibold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">
              Languages
            </h2>
          </div>

          <div class="space-y-4">
            <!-- Language 1 -->
            <div class="p-4 rounded-2xl bg-slate-50/80 dark:bg-slate-800/40 border border-slate-200/70 dark:border-slate-700/60">
              <div class="flex items-center justify-between mb-2">
                <span id="displayLang1" class="print-text-dark font-semibold text-sm sm:text-base text-slate-900 dark:text-white">
                  [Language 1]
                </span>
                <span id="displayLang1Level" class="font-mono text-xs px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 dark:bg-emerald-500/20 dark:text-emerald-300">
                  [level, e.g. Native]
                </span>
              </div>
              <div class="no-print w-full h-1.5 rounded-full bg-slate-200 dark:bg-slate-700 overflow-hidden">
                <div id="displayLang1Bar" class="h-full rounded-full bg-gradient-to-r from-indigo-500 to-emerald-500 transition-all duration-500" style="width: 100%"></div>
              </div>
            </div>

            <!-- Language 2 -->
            <div class="p-4 rounded-2xl bg-slate-50/80 dark:bg-slate-800/40 border border-slate-200/70 dark:border-slate-700/60">
              <div class="flex items-center justify-between mb-2">
                <span id="displayLang2" class="print-text-dark font-semibold text-sm sm:text-base text-slate-900 dark:text-white">
                  [Language 2]
                </span>
                <span id="displayLang2Level" class="font-mono text-xs px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 dark:bg-indigo-500/20 dark:text-indigo-300">
                  [level, e.g. Fluent]
                </span>
              </div>
              <div class="no-print w-full h-1.5 rounded-full bg-slate-200 dark:bg-slate-700 overflow-hidden">
                <div id="displayLang2Bar" class="h-full rounded-full bg-gradient-to-r from-indigo-500 to-cyan-500 transition-all duration-500" style="width: 90%"></div>
              </div>
            </div>
          </div>
        </section>

      </div>
    </div>

    <!-- Footer (Hidden on Print) -->
    <footer class="no-print pt-4 pb-8 text-center text-xs font-mono text-slate-500 dark:text-slate-400">
      <p>Built with HTML, Tailwind CSS &amp; Vanilla JS · Hosted on GitHub Pages</p>
    </footer>

  </main>

  <!-- CUSTOMIZER DRAWER / MODAL (Hidden on Print) -->
  <div id="customizerModal" class="no-print fixed inset-0 z-50 hidden">
    <!-- Backdrop -->
    <div id="customizerBackdrop" class="fixed inset-0 bg-slate-950/60 backdrop-blur-sm transition-opacity"></div>

    <!-- Drawer Panel -->
    <div class="fixed inset-y-0 right-0 max-w-md w-full bg-white dark:bg-slate-900 border-l border-slate-200 dark:border-slate-800 shadow-2xl flex flex-col z-10">
      <!-- Header -->
      <div class="px-6 py-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base text-slate-900 dark:text-white">Customize CV Placeholders</h3>
          <p class="text-xs text-slate-500 dark:text-slate-400">Update your details live &amp; export ready-to-publish HTML.</p>
        </div>
        <button id="closeCustomizerBtn" type="button" class="p-2 rounded-xl text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Form Inputs -->
      <div class="flex-1 overflow-y-auto p-6 space-y-4 text-sm">
        <div>
          <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Full Name</label>
          <input id="inputFullName" type="text" placeholder="e.g. Alex Papadopoulos" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Email Address</label>
            <input id="inputEmail" type="email" placeholder="alex@example.com" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">GitHub Username</label>
            <input id="inputGithub" type="text" placeholder="alexpapa" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div class="pt-2 border-t border-slate-200 dark:border-slate-800">
          <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">High School Name</label>
          <input id="inputHighSchool" type="text" placeholder="e.g. Paphos International School" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">High School Years</label>
            <input id="inputHighSchoolYears" type="text" placeholder="2020 – 2024" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">High School City, Country</label>
            <input id="inputHighSchoolLocation" type="text" placeholder="Paphos, Cyprus" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div class="pt-2 border-t border-slate-200 dark:border-slate-800 grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Language 1</label>
            <input id="inputLang1" type="text" placeholder="e.g. Greek" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Proficiency 1</label>
            <input id="inputLang1Level" type="text" placeholder="Native" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Language 2</label>
            <input id="inputLang2" type="text" placeholder="e.g. English" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
          <div>
            <label class="block font-medium text-slate-700 dark:text-slate-300 mb-1">Proficiency 2</label>
            <input id="inputLang2Level" type="text" placeholder="Fluent" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>
      </div>

      <!-- Footer Actions -->
      <div class="p-5 border-t border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-900/90 space-y-2.5">
        <button id="copyUpdatedHtmlBtn" type="button" class="w-full py-2.5 px-4 rounded-xl font-medium text-sm bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm transition-colors flex items-center justify-center gap-2 cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3" />
          </svg>
          <span>Copy Updated index.html</span>
        </button>
        <button id="resetPlaceholdersBtn" type="button" class="w-full py-2 px-4 rounded-xl font-medium text-xs text-slate-600 dark:text-slate-400 hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors cursor-pointer">
          Reset to Default Placeholders
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toastMessage" class="no-print fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="px-4 py-3 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-xs sm:text-sm font-medium shadow-xl flex items-center gap-2.5">
      <svg class="w-4 h-4 text-emerald-400 dark:text-emerald-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
      </svg>
      <span id="toastText">Copied to clipboard!</span>
    </div>
  </div>

  <script>
    /**
     * Theme Management (Dark / Light mode)
     */
    const htmlEl = document.documentElement;
    const themeToggleBtn = document.getElementById('themeToggleBtn');

    // Initialize theme based on saved preference or system preference
    function initTheme() {
      try {
        const savedTheme = localStorage.getItem('cv-theme');
        if (savedTheme === 'dark' || (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
          htmlEl.classList.add('dark');
        } else {
          htmlEl.classList.remove('dark');
        }
      } catch (e) {
        // Fallback if localStorage is blocked
        if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
          htmlEl.classList.add('dark');
        }
      }
    }

    themeToggleBtn.addEventListener('click', () => {
      htmlEl.classList.toggle('dark');
      try {
        localStorage.setItem('cv-theme', htmlEl.classList.contains('dark') ? 'dark' : 'light');
      } catch (e) {}
    });

    initTheme();

    /**
     * Toast Notification Helper (Replaces alert)
     */
    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('toastMessage');
      const toastText = document.getElementById('toastText');
      toastText.textContent = message;
      toast.classList.remove('translate-y-20', 'opacity-0');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('translate-y-20', 'opacity-0');
      }, 2800);
    }

    /**
     * Copy Text Helper (Uses textarea + execCommand for iFrame compatibility)
     */
    function copyTextToClipboard(text, successMessage) {
      const textArea = document.createElement('textarea');
      textArea.value = text;
      textArea.style.position = 'fixed';
      textArea.style.left = '-9999px';
      document.body.appendChild(textArea);
      textArea.select();
      try {
        document.execCommand('copy');
        showToast(successMessage);
      } catch (err) {
        showToast('Could not copy automatically.');
      }
      document.body.removeChild(textArea);
    }

    /**
     * Live Customizer State & DOM Sync
     */
    const defaults = {
      fullName: '[Your Full Name]',
      email: '[your.email@example.com]',
      github: '[your-username]',
      highSchool: '[Your High School Name]',
      highSchoolYears: '[Years]',
      highSchoolLocation: '[City, Country]',
      lang1: '[Language 1]',
      lang1Level: '[level, e.g. Native]',
      lang2: '[Language 2]',
      lang2Level: '[level, e.g. Fluent]'
    };

    const inputs = {
      fullName: document.getElementById('inputFullName'),
      email: document.getElementById('inputEmail'),
      github: document.getElementById('inputGithub'),
      highSchool: document.getElementById('inputHighSchool'),
      highSchoolYears: document.getElementById('inputHighSchoolYears'),
      highSchoolLocation: document.getElementById('inputHighSchoolLocation'),
      lang1: document.getElementById('inputLang1'),
      lang1Level: document.getElementById('inputLang1Level'),
      lang2: document.getElementById('inputLang2'),
      lang2Level: document.getElementById('inputLang2Level')
    };

    function getBarWidthFromLevel(levelStr) {
      const lower = levelStr.toLowerCase();
      if (lower.includes('native') || lower.includes('bilingual') || lower.includes('c2')) return '100%';
      if (lower.includes('fluent') || lower.includes('c1') || lower.includes('proficient')) return '90%';
      if (lower.includes('upper') || lower.includes('b2')) return '75%';
      if (lower.includes('intermediate') || lower.includes('b1')) return '60%';
      if (lower.includes('basic') || lower.includes('elementary') || lower.includes('a2') || lower.includes('a1')) return '35%';
      return '85%';
    }

    function updateCVDisplay() {
      const name = inputs.fullName.value.trim() || defaults.fullName;
      const email = inputs.email.value.trim() || defaults.email;
      const github = inputs.github.value.trim() || defaults.github;
      const hs = inputs.highSchool.value.trim() || defaults.highSchool;
      const hsYears = inputs.highSchoolYears.value.trim() || defaults.highSchoolYears;
      const hsLoc = inputs.highSchoolLocation.value.trim() || defaults.highSchoolLocation;
      const l1 = inputs.lang1.value.trim() || defaults.lang1;
      const l1Lvl = inputs.lang1Level.value.trim() || defaults.lang1Level;
      const l2 = inputs.lang2.value.trim() || defaults.lang2;
      const l2Lvl = inputs.lang2Level.value.trim() || defaults.lang2Level;

      // Update Document Title
      document.title = `${name} — CV`;

      // Update Hero
      document.getElementById('displayFullName').textContent = name;
      document.getElementById('displayEmail').textContent = email;
      document.getElementById('displayEmailLink').href = `mailto:${email}`;
      document.getElementById('displayGithubText').textContent = `github.com/${github}`;
      document.getElementById('displayGithubLink').href = `https://github.com/${github}`;

      // Update Education
      document.getElementById('displayHighSchool').textContent = hs;
      document.getElementById('displayHighSchoolYears').textContent = hsYears;
      document.getElementById('displayHighSchoolLocation').textContent = hsLoc;

      // Update Project Links
      const proj1Url = `https://${github}.github.io/cv`;
      document.getElementById('displayProject1Link').href = proj1Url;
      document.getElementById('displayProject1UrlText').href = proj1Url;
      document.getElementById('displayProject1UrlText').textContent = `${github}.github.io/cv`;

      const proj2Url = `https://github.com/${github}/csen100-lab`;
      document.getElementById('displayProject2Link').href = proj2Url;
      document.getElementById('displayProject2UrlText').href = proj2Url;
      document.getElementById('displayProject2UrlText').textContent = `github.com/${github}/csen100-lab`;

      // Update Languages
      document.getElementById('displayLang1').textContent = l1;
      document.getElementById('displayLang1Level').textContent = l1Lvl;
      document.getElementById('displayLang1Bar').style.width = getBarWidthFromLevel(l1Lvl);

      document.getElementById('displayLang2').textContent = l2;
      document.getElementById('displayLang2Level').textContent = l2Lvl;
      document.getElementById('displayLang2Bar').style.width = getBarWidthFromLevel(l2Lvl);
    }

    // Attach input listeners
    Object.values(inputs).forEach(input => {
      input.addEventListener('input', updateCVDisplay);
    });

    // Copy Email Button
    document.getElementById('copyEmailBtn').addEventListener('click', () => {
      const currentEmail = document.getElementById('displayEmail').textContent;
      copyTextToClipboard(currentEmail, `Copied ${currentEmail}`);
    });

    // Modal Open/Close Handlers
    const modal = document.getElementById('customizerModal');
    document.getElementById('openCustomizerBtn').addEventListener('click', () => {
      modal.classList.remove('hidden');
    });
    document.getElementById('closeCustomizerBtn').addEventListener('click', () => {
      modal.classList.add('hidden');
    });
    document.getElementById('customizerBackdrop').addEventListener('click', () => {
      modal.classList.add('hidden');
    });

    // Reset Placeholders
    document.getElementById('resetPlaceholdersBtn').addEventListener('click', () => {
      Object.values(inputs).forEach(input => { input.value = ''; });
      updateCVDisplay();
      showToast('Reset to default placeholders.');
    });

    // Copy Complete Updated HTML for GitHub Pages
    document.getElementById('copyUpdatedHtmlBtn').addEventListener('click', () => {
      // Clone document to clean up transient modal visibility before serializing
      const clone = document.documentElement.cloneNode(true);
      const clonedModal = clone.querySelector('#customizerModal');
      if (clonedModal) clonedModal.classList.add('hidden');
      const clonedToast = clone.querySelector('#toastMessage');
      if (clonedToast) clonedToast.classList.add('translate-y-20', 'opacity-0');

      const fullHtml = '<!DOCTYPE html>\n' + clone.outerHTML;
      copyTextToClipboard(fullHtml, 'Full index.html copied! Ready for GitHub Pages.');
    });
  </script>
</body>
</html>
