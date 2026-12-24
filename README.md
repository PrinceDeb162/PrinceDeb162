<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PrinceDeb162 — GitHub Profile README Demo</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
        },
      },
    };
  </script>
  <style>
    /* Subtle GitHub Primer-inspired surface styling */
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    }
    .readme-table th,
    .readme-table td {
      border: 1px solid var(--border-color);
      padding: 0.55rem 0.85rem;
      text-align: left;
    }
    :root {
      --border-color: #d0d7de;
      --table-alt: #f6f8fa;
    }
    html.dark {
      --border-color: #30363d;
      --table-alt: #161b22;
    }
    .readme-table tr:nth-child(even) {
      background-color: var(--table-alt);
    }
    @keyframes toastPop {
      0% { opacity: 0; transform: translateY(8px) scale(0.98); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }
    .toast-anim {
      animation: toastPop 0.18s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen bg-[#f6f8fa] text-[#1f2328] dark:bg-[#0d1117] dark:text-[#e6edf3] transition-colors duration-200">

  <!-- Top GitHub-style Chrome / Control Bar -->
  <header class="sticky top-0 z-30 border-b border-[#d0d7de] bg-white/95 backdrop-blur dark:border-[#30363d] dark:bg-[#161b22]/95">
    <div class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-3 px-4 py-3 sm:px-6">
      <div class="flex items-center gap-3">
        <!-- Octocat-inspired SVG Mark -->
        <svg class="h-7 w-7 fill-current text-[#1f2328] dark:text-[#e6edf3]" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
        </svg>
        <div class="flex items-center gap-2 text-sm">
          <span class="font-semibold">PrinceDeb162</span>
          <span class="text-[#636c76] dark:text-[#8b949e]">/</span>
          <span class="rounded-md border border-[#d0d7de] bg-[#f6f8fa] px-2 py-0.5 font-mono text-xs text-[#636c76] dark:border-[#30363d] dark:bg-[#0d1117] dark:text-[#8b949e]">README.md</span>
        </div>
      </div>

      <!-- Controls -->
      <div class="flex flex-wrap items-center gap-2">
        <!-- Draft vs Original Segmented Toggle -->
        <div class="inline-flex rounded-lg border border-[#d0d7de] bg-[#f6f8fa] p-0.5 dark:border-[#30363d] dark:bg-[#0d1117]" role="group" aria-label="README version">
          <button
            id="btn-refreshed"
            type="button"
            onclick="setMode('refreshed')"
            class="rounded-md px-3 py-1.5 text-xs font-medium transition bg-white text-[#1f2328] shadow-sm dark:bg-[#21262d] dark:text-[#e6edf3]"
          >
            Refreshed Draft
          </button>
          <button
            id="btn-original"
            type="button"
            onclick="setMode('original')"
            class="rounded-md px-3 py-1.5 text-xs font-medium transition text-[#636c76] hover:text-[#1f2328] dark:text-[#8b949e] dark:hover:text-[#e6edf3]"
          >
            Original README
          </button>
        </div>

        <!-- Editor Drawer Toggle -->
        <button
          id="btn-editor"
          type="button"
          onclick="toggleEditor()"
          class="inline-flex items-center gap-1.5 rounded-lg border border-[#d0d7de] bg-white px-3 py-1.5 text-xs font-medium text-[#1f2328] hover:bg-[#f3f4f6] dark:border-[#30363d] dark:bg-[#21262d] dark:text-[#e6edf3] dark:hover:bg-[#30363d] transition"
        >
          <svg class="h-3.5 w-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/>
          </svg>
          <span>Edit Details</span>
        </button>

        <!-- Copy Markdown Button -->
        <button
          id="btn-copy"
          type="button"
          onclick="copyMarkdown()"
          class="inline-flex items-center gap-1.5 rounded-lg bg-[#1f883d] px-3 py-1.5 text-xs font-medium text-white hover:bg-[#1a7f37] dark:bg-[#238636] dark:hover:bg-[#2ea043] transition"
        >
          <svg class="h-3.5 w-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
          </svg>
          <span>Copy Markdown</span>
        </button>

        <!-- Dark / Light Mode Toggle -->
        <button
          id="btn-theme"
          type="button"
          onclick="toggleTheme()"
          aria-label="Toggle theme"
          class="inline-flex items-center justify-center rounded-lg border border-[#d0d7de] bg-white p-1.5 text-[#636c76] hover:bg-[#f3f4f6] hover:text-[#1f2328] dark:border-[#30363d] dark:bg-[#21262d] dark:text-[#8b949e] dark:hover:bg-[#30363d] dark:hover:text-[#e6edf3] transition"
        >
          <!-- Sun icon (shown in dark mode) -->
          <svg id="icon-sun" class="h-4 w-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/>
          </svg>
          <!-- Moon icon (shown in light mode) -->
          <svg id="icon-moon" class="h-4 w-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/>
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Inline Editor Drawer -->
  <section id="editor-drawer" class="hidden border-b border-[#d0d7de] bg-white dark:border-[#30363d] dark:bg-[#161b22]">
    <div class="mx-auto max-w-7xl px-4 py-5 sm:px-6">
      <div class="mb-4 flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-sm font-semibold">Live README Customizer</h2>
          <p class="text-xs text-[#636c76] dark:text-[#8b949e]">Swap in your flagship project, current focus, and featured repos before copying the Markdown.</p>
        </div>
        <div class="flex items-center gap-2">
          <button
            type="button"
            onclick="resetDefaults()"
            class="rounded-md border border-[#d0d7de] px-2.5 py-1 text-xs font-medium text-[#636c76] hover:bg-[#f3f4f6] hover:text-[#1f2328] dark:border-[#30363d] dark:text-[#8b949e] dark:hover:bg-[#21262d] dark:hover:text-[#e6edf3] transition"
          >
            Reset Defaults
          </button>
          <button
            type="button"
            onclick="toggleEditor()"
            class="rounded-md px-2.5 py-1 text-xs font-medium text-[#636c76] hover:text-[#1f2328] dark:text-[#8b949e] dark:hover:text-[#e6edf3]"
          >
            Done
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
        <div>
          <label for="input-flagship" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Flagship Project Name</label>
          <input id="input-flagship" type="text" oninput="syncState()" class="w-full rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 text-sm focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
        </div>
        <div>
          <label for="input-flagship-note" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Flagship Outcome / Architecture Note</label>
          <input id="input-flagship-note" type="text" oninput="syncState()" class="w-full rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 text-sm focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
        </div>
        <div>
          <label for="input-focus" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Current Focus (e.g., Flutter, Node.js, ML)</label>
          <input id="input-focus" type="text" oninput="syncState()" class="w-full rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 text-sm focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
        </div>
        <div>
          <label for="input-repo1" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Featured Repo 1 (Name — Summary)</label>
          <input id="input-repo1" type="text" oninput="syncState()" class="w-full rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 text-sm focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
        </div>
        <div>
          <label for="input-repo2" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Featured Repo 2 (Name — Summary)</label>
          <input id="input-repo2" type="text" oninput="syncState()" class="w-full rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 text-sm focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
        </div>
        <div>
          <label for="input-repo1-slug" class="mb-1 block text-xs font-medium text-[#636c76] dark:text-[#8b949e]">Repo Slugs (repo-1, repo-2)</label>
          <div class="flex gap-2">
            <input id="input-repo1-slug" type="text" oninput="syncState()" placeholder="repo-1" class="w-1/2 rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 font-mono text-xs focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
            <input id="input-repo2-slug" type="text" oninput="syncState()" placeholder="repo-2" class="w-1/2 rounded-lg border border-[#d0d7de] bg-[#f6f8fa] px-3 py-2 font-mono text-xs focus:border-[#0969da] focus:outline-none dark:border-[#30363d] dark:bg-[#0d1117] dark:focus:border-[#58a6ff]" />
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Main GitHub Profile Layout -->
  <main class="mx-auto max-w-7xl px-4 py-8 sm:px-6">
    <!-- Subtle Diff / Audit Banner -->
    <div id="audit-banner" class="mb-6 flex flex-wrap items-center justify-between gap-3 rounded-xl border border-[#d0d7de] bg-white px-4 py-3 text-xs dark:border-[#30363d] dark:bg-[#161b22]">
      <div class="flex items-center gap-2.5">
        <span id="audit-dot" class="h-2.5 w-2.5 rounded-full bg-[#1f883d] dark:bg-[#3fb950]"></span>
        <span id="audit-text" class="font-medium">Previewing Refreshed Draft — fixed broken social URLs, scannable stack table, and customizable highlights.</span>
      </div>
      <button type="button" onclick="toggleEditor()" class="font-medium text-[#0969da] hover:underline dark:text-[#58a6ff]">
        Customize placeholders →
      </button>
    </div>

    <div class="grid grid-cols-1 gap-8 lg:grid-cols-12">
      <!-- Left Sidebar -->
      <aside class="lg:col-span-4 xl:col-span-3">
        <div class="sticky top-20 space-y-4">
          <!-- Avatar & Identity -->
          <div class="flex items-center gap-4 lg:flex-col lg:items-start lg:gap-3">
            <div class="flex h-20 w-20 shrink-0 items-center justify-center rounded-full border-2 border-[#d0d7de] bg-gradient-to-br from-[#0969da] to-[#1f883d] text-2xl font-bold text-white shadow-sm dark:border-[#30363d] lg:h-56 lg:w-56 lg:text-6xl">
              PD
            </div>
            <div>
              <h1 class="text-2xl font-bold leading-tight tracking-tight">Prince Deb</h1>
              <p class="text-lg font-light text-[#636c76] dark:text-[#8b949e]">PrinceDeb162</p>
            </div>
          </div>

          <!-- Bio -->
          <p class="text-sm leading-relaxed text-[#1f2328] dark:text-[#e6edf3]">
            Computer Science graduate / developer focused on building practical software, backend systems, and cross-platform apps.
          </p>

          <!-- Meta Details -->
          <ul class="space-y-2 border-t border-[#d0d7de] pt-4 text-sm text-[#636c76] dark:border-[#30363d] dark:text-[#8b949e]">
            <li class="flex items-center gap-2">
              <svg class="h-4 w-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
              </svg>
              <span>Bangladesh</span>
            </li>
            <li class="flex items-center gap-2 truncate">
              <svg class="h-4 w-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
              </svg>
              <a href="mailto:debprince21@gmail.com" class="truncate text-[#0969da] hover:underline dark:text-[#58a6ff]">debprince21@gmail.com</a>
            </li>
            <li class="flex items-center gap-2 truncate">
              <svg class="h-4 w-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"/>
              </svg>
              <a href="https://princedeb162.github.io/Portfolio/" target="_blank" rel="noreferrer" class="truncate text-[#0969da] hover:underline dark:text-[#58a6ff]">princedeb162.github.io/Portfolio/</a>
            </li>
            <li class="flex items-center gap-2">
              <svg class="h-4 w-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/>
              </svg>
              <a href="https://www.linkedin.com/in/princedeb" target="_blank" rel="noreferrer" class="text-[#0969da] hover:underline dark:text-[#58a6ff]">linkedin.com/in/princedeb</a>
            </li>
            <li class="flex items-center gap-2">
              <svg class="h-4 w-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
              </svg>
              <a href="https://twitter.com/reprince_" target="_blank" rel="noreferrer" class="text-[#0969da] hover:underline dark:text-[#58a6ff]">@reprince_</a>
            </li>
          </ul>
        </div>
      </aside>

      <!-- Main README.md Frame -->
      <section class="lg:col-span-8 xl:col-span-9">
        <div class="overflow-hidden rounded-xl border border-[#d0d7de] bg-white dark:border-[#30363d] dark:bg-[#0d1117]">
          <!-- File Header Bar -->
          <div class="flex items-center justify-between border-b border-[#d0d7de] bg-[#f6f8fa] px-4 py-2.5 text-xs dark:border-[#30363d] dark:bg-[#161b22]">
            <div class="flex items-center gap-2 font-medium">
              <svg class="h-4 w-4 text-[#636c76] dark:text-[#8b949e]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
              </svg>
              <span>README.md</span>
            </div>
            <span id="frame-badge" class="rounded-full bg-[#dafbe1] px-2.5 py-0.5 text-[11px] font-medium text-[#1a7f37] dark:bg-[#238636]/20 dark:text-[#3fb950]">
              Refreshed Draft
            </span>
          </div>

          <!-- Rendered README Body -->
          <div id="readme-preview" class="p-6 sm:p-10">
            <!-- Populated dynamically via renderPreview() -->
          </div>
        </div>
      </section>
    </div>
  </main>

  <!-- Toast Feedback -->
  <div id="toast" class="pointer-events-none fixed bottom-5 right-5 z-50 hidden">
    <div class="toast-anim flex items-center gap-2 rounded-lg border border-[#1f883d]/40 bg-[#1f2328] px-4 py-2.5 text-sm font-medium text-white shadow-lg dark:border-[#3fb950]/40 dark:bg-[#161b22]">
      <svg class="h-4 w-4 text-[#3fb950]" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
      </svg>
      <span id="toast-msg">Markdown copied to clipboard</span>
    </div>
  </div>

  <script>
    const DEFAULTS = {
      flagship: 'Flagship Project Name',
      flagshipNote: 'one-line outcome or architecture note',
      focus: 'Flutter, Node.js, or Applied ML',
      repo1: 'Repo 1 Name — Short problem + stack summary.',
      repo2: 'Repo 2 Name — Short problem + stack summary.',
      repo1Slug: 'repo-1',
      repo2Slug: 'repo-2',
    };

    let state = { ...DEFAULTS, mode: 'refreshed' };
    let toastTimer = null;

    function hydrateInputs() {
      document.getElementById('input-flagship').value = state.flagship;
      document.getElementById('input-flagship-note').value = state.flagshipNote;
      document.getElementById('input-focus').value = state.focus;
      document.getElementById('input-repo1').value = state.repo1;
      document.getElementById('input-repo2').value = state.repo2;
      document.getElementById('input-repo1-slug').value = state.repo1Slug;
      document.getElementById('input-repo2-slug').value = state.repo2Slug;
    }

    function syncState() {
      state.flagship = document.getElementById('input-flagship').value.trim() || DEFAULTS.flagship;
      state.flagshipNote = document.getElementById('input-flagship-note').value.trim() || DEFAULTS.flagshipNote;
      state.focus = document.getElementById('input-focus').value.trim() || DEFAULTS.focus;
      state.repo1 = document.getElementById('input-repo1').value.trim() || DEFAULTS.repo1;
      state.repo2 = document.getElementById('input-repo2').value.trim() || DEFAULTS.repo2;
      state.repo1Slug = (document.getElementById('input-repo1-slug').value.trim() || DEFAULTS.repo1Slug).replace(/^\/+|\/+$/g, '');
      state.repo2Slug = (document.getElementById('input-repo2-slug').value.trim() || DEFAULTS.repo2Slug).replace(/^\/+|\/+$/g, '');
      renderPreview();
    }

    function resetDefaults() {
      state = { ...DEFAULTS, mode: state.mode };
      hydrateInputs();
      renderPreview();
      showToast('Reset placeholders to defaults');
    }

    function setMode(mode) {
      state.mode = mode;
      const btnRefreshed = document.getElementById('btn-refreshed');
      const btnOriginal = document.getElementById('btn-original');
      const badge = document.getElementById('frame-badge');
      const dot = document.getElementById('audit-dot');
      const text = document.getElementById('audit-text');

      if (mode === 'refreshed') {
        btnRefreshed.className = 'rounded-md px-3 py-1.5 text-xs font-medium transition bg-white text-[#1f2328] shadow-sm dark:bg-[#21262d] dark:text-[#e6edf3]';
        btnOriginal.className = 'rounded-md px-3 py-1.5 text-xs font-medium transition text-[#636c76] hover:text-[#1f2328] dark:text-[#8b949e] dark:hover:text-[#e6edf3]';
        badge.className = 'rounded-full bg-[#dafbe1] px-2.5 py-0.5 text-[11px] font-medium text-[#1a7f37] dark:bg-[#238636]/20 dark:text-[#3fb950]';
        badge.textContent = 'Refreshed Draft';
        dot.className = 'h-2.5 w-2.5 rounded-full bg-[#1f883d] dark:bg-[#3fb950]';
        text.textContent = 'Previewing Refreshed Draft — fixed broken social URLs, scannable stack table, and customizable highlights.';
      } else {
        btnOriginal.className = 'rounded-md px-3 py-1.5 text-xs font-medium transition bg-white text-[#1f2328] shadow-sm dark:bg-[#21262d] dark:text-[#e6edf3]';
        btnRefreshed.className = 'rounded-md px-3 py-1.5 text-xs font-medium transition text-[#636c76] hover:text-[#1f2328] dark:text-[#8b949e] dark:hover:text-[#e6edf3]';
        badge.className = 'rounded-full bg-[#fff8c5] px-2.5 py-0.5 text-[11px] font-medium text-[#9a6700] dark:bg-[#bb8009]/20 dark:text-[#d29922]';
        badge.textContent = 'Original README (Legacy)';
        dot.className = 'h-2.5 w-2.5 rounded-full bg-[#9a6700] dark:bg-[#d29922]';
        text.textContent = 'Previewing Original README — includes doubled social URLs, external hotlink icons, and dated Node.js hook.';
      }
      renderPreview();
    }

    function toggleEditor() {
      document.getElementById('editor-drawer').classList.toggle('hidden');
    }

    function toggleTheme() {
      document.documentElement.classList.toggle('dark');
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function splitRepoLabel(raw) {
      const parts = raw.split(/\s+—\s+|\s+-\s+/);
      if (parts.length >= 2) {
        return { name: parts[0].trim(), desc: parts.slice(1).join(' — ').trim() };
      }
      return { name: raw.trim(), desc: '' };
    }

    function renderPreview() {
      const container = document.getElementById('readme-preview');

      if (state.mode === 'original') {
        const legacyTools = [
          ['Bootstrap', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain-wordmark.svg'],
          ['C', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg'],
          ['C++', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg'],
          ['CSS3', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg'],
          ['Git', 'https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg'],
          ['HTML5', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg'],
          ['Java', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg'],
          ['Laravel', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/laravel/laravel-plain-wordmark.svg'],
          ['MATLAB', 'https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png'],
          ['MySQL', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg'],
          ['OpenCV', 'https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg'],
          ['PHP', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg'],
          ['Python', 'https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg'],
          ['PyTorch', 'https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg'],
          ['TensorFlow', 'https://www.vectorlogo.zone/logos/tensorflow/tensorflow-icon.svg'],
          ['Adobe XD', 'https://cdn.worldvectorlogo.com/logos/adobe-xd.svg'],
        ];

        container.innerHTML = `
          <div class="space-y-6">
            <div class="text-center space-y-1">
              <h1 class="text-3xl font-semibold">Hi 👋, It's Prince Deb</h1>
              <h3 class="text-lg text-[#636c76] dark:text-[#8b949e]">A Computer Science enthusiast from Bangladesh</h3>
            </div>
            <ul class="list-disc space-y-2 pl-6 text-sm">
              <li>🌱 I’m currently learning <strong>Node.js</strong>;</li>
              <li>👨‍💻 All of my projects are available at <a href="https://princedeb162.github.io/Portfolio/" target="_blank" rel="noreferrer" class="text-[#0969da] underline dark:text-[#58a6ff]">https://princedeb162.github.io/Portfolio/</a></li>
              <li>📫 Contact me: <strong>debprince21@gmail.com</strong></li>
            </ul>
            <div>
              <h3 class="mb-3 text-base font-semibold">Connect with me:</h3>
              <div class="flex flex-wrap items-center gap-3 text-xs">
                <span class="rounded border border-[#d29922]/50 bg-[#fff8c5] px-2.5 py-1 text-[#9a6700] dark:bg-[#bb8009]/20 dark:text-[#d29922]">Twitter (OK)</span>
                <span class="rounded border border-[#cf222e]/40 bg-[#ffebe9] px-2.5 py-1 font-mono text-[#cf222e] dark:bg-[#f85149]/15 dark:text-[#ff7b72]">Broken URL: linkedin.com/in/https://...</span>
                <span class="rounded border border-[#cf222e]/40 bg-[#ffebe9] px-2.5 py-1 font-mono text-[#cf222e] dark:bg-[#f85149]/15 dark:text-[#ff7b72]">Broken URL: fb.com/https://...</span>
                <span class="rounded border border-[#cf222e]/40 bg-[#ffebe9] px-2.5 py-1 font-mono text-[#cf222e] dark:bg-[#f85149]/15 dark:text-[#ff7b72]">Broken URL: instagram.com/https://...</span>
              </div>
            </div>
            <div>
              <h3 class="mb-3 text-base font-semibold">Languages and Tools:</h3>
              <div class="flex flex-wrap gap-3">
                ${legacyTools.map(([name, src]) => `
                  <div class="flex h-12 w-12 items-center justify-center rounded-lg border border-[#d0d7de] bg-white p-1.5 dark:border-[#30363d] dark:bg-[#161b22]" title="${escapeHtml(name)}">
                    <img src="${src}" alt="${escapeHtml(name)}" class="max-h-full max-w-full object-contain" onerror="this.replaceWith(Object.assign(document.createElement('span'),{className:'text-[10px] font-mono text-[#636c76]',textContent:'${escapeHtml(name)}'}))" />
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
        return;
      }

      const repo1Parsed = splitRepoLabel(state.repo1);
      const repo2Parsed = splitRepoLabel(state.repo2);

      container.innerHTML = `
        <div class="mx-auto max-w-3xl space-y-6">
          <div class="text-center space-y-2">
            <h1 class="text-3xl font-bold tracking-tight sm:text-4xl">Hi, I'm Prince Deb</h1>
            <p class="mx-auto max-w-2xl text-base text-[#636c76] dark:text-[#8b949e]">
              Computer Science graduate / developer focused on building practical software, backend systems, and cross-platform apps.
            </p>
            <p class="pt-1 text-sm font-medium text-[#0969da] dark:text-[#58a6ff]">
              <a href="https://princedeb162.github.io/Portfolio/" target="_blank" rel="noreferrer" class="hover:underline">Portfolio</a>
              <span class="mx-2 text-[#636c76] dark:text-[#8b949e]">·</span>
              <a href="mailto:debprince21@gmail.com" class="hover:underline">Email</a>
              <span class="mx-2 text-[#636c76] dark:text-[#8b949e]">·</span>
              <a href="https://www.linkedin.com/in/princedeb" target="_blank" rel="noreferrer" class="hover:underline">LinkedIn</a>
              <span class="mx-2 text-[#636c76] dark:text-[#8b949e]">·</span>
              <a href="https://twitter.com/reprince_" target="_blank" rel="noreferrer" class="hover:underline">X / Twitter</a>
            </p>
          </div>

          <hr class="border-[#d0d7de] dark:border-[#30363d]" />

          <div class="space-y-2.5">
            <h3 class="border-b border-[#d0d7de] pb-1.5 text-lg font-semibold dark:border-[#30363d]">What I'm Working On</h3>
            <ul class="list-disc space-y-1.5 pl-6 text-sm leading-relaxed">
              <li>Building and refining <strong>${escapeHtml(state.flagship)}</strong> — <em>${escapeHtml(state.flagshipNote)}</em>.</li>
              <li>Exploring <strong>${escapeHtml(state.focus)}</strong> through hands-on projects.</li>
            </ul>
          </div>

          <div class="space-y-2.5">
            <h3 class="border-b border-[#d0d7de] pb-1.5 text-lg font-semibold dark:border-[#30363d]">Core Stack</h3>
            <div class="overflow-x-auto">
              <table class="readme-table w-full border-collapse text-sm">
                <thead>
                  <tr>
                    <th class="font-semibold">Area</th>
                    <th class="font-semibold">Tools</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td class="font-semibold whitespace-nowrap">Languages</td>
                    <td>Python, C / C++, Java, PHP, SQL</td>
                  </tr>
                  <tr>
                    <td class="font-semibold whitespace-nowrap">Web &amp; Backend</td>
                    <td>Node.js, Laravel, HTML/CSS, Bootstrap, Git</td>
                  </tr>
                  <tr>
                    <td class="font-semibold whitespace-nowrap">Data &amp; ML</td>
                    <td>PyTorch, TensorFlow, OpenCV, MATLAB</td>
                  </tr>
                  <tr>
                    <td class="font-semibold whitespace-nowrap">Design</td>
                    <td>Adobe XD</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="space-y-2.5">
            <h3 class="border-b border-[#d0d7de] pb-1.5 text-lg font-semibold dark:border-[#30363d]">Featured Work</h3>
            <ul class="list-disc space-y-1.5 pl-6 text-sm leading-relaxed">
              <li><a href="https://princedeb162.github.io/Portfolio/" target="_blank" rel="noreferrer" class="font-semibold text-[#0969da] hover:underline dark:text-[#58a6ff]">Portfolio</a> — Selected projects and case studies.</li>
              <li>
                <a href="https://github.com/PrinceDeb162/${escapeHtml(state.repo1Slug)}" target="_blank" rel="noreferrer" class="font-semibold text-[#0969da] hover:underline dark:text-[#58a6ff]">${escapeHtml(repo1Parsed.name)}</a>${repo1Parsed.desc ? ` — ${escapeHtml(repo1Parsed.desc)}` : ''}
              </li>
              <li>
                <a href="https://github.com/PrinceDeb162/${escapeHtml(state.repo2Slug)}" target="_blank" rel="noreferrer" class="font-semibold text-[#0969da] hover:underline dark:text-[#58a6ff]">${escapeHtml(repo2Parsed.name)}</a>${repo2Parsed.desc ? ` — ${escapeHtml(repo2Parsed.desc)}` : ''}
              </li>
            </ul>
          </div>
        </div>
      `;
    }

    function buildMarkdown() {
      if (state.mode === 'original') {
        return `<h1 align="center">Hi 👋, It's Prince Deb</h1>
<h3 align="center">A Computer Science enthusiast from Bangladesh</h3>

- 🌱 I’m currently learning **Node.js**;
- 👨‍💻 All of my projects are available at [https://princedeb162.github.io/Portfolio/](https://princedeb162.github.io/Portfolio/)
- 📫 Contact me: **debprince21@gmail.com**`;
      }

      const repo1Parsed = splitRepoLabel(state.repo1);
      const repo2Parsed = splitRepoLabel(state.repo2);

      return `<h1 align="center">Hi, I'm Prince Deb</h1>
<p align="center">
  Computer Science graduate / developer focused on building practical software, backend systems, and cross-platform apps.
</p>

<p align="center">
  <a href="https://princedeb162.github.io/Portfolio/">Portfolio</a> ·
  <a href="mailto:debprince21@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/princedeb">LinkedIn</a> ·
  <a href="https://twitter.com/reprince_">X / Twitter</a>
</p>

---

### What I'm Working On
- Building and refining **${state.flagship}** — *${state.flagshipNote}*.
- Exploring **${state.focus}** through hands-on projects.

### Core Stack
| Area | Tools |
| :--- | :--- |
| **Languages** | Python, C / C++, Java, PHP, SQL |
| **Web & Backend** | Node.js, Laravel, HTML/CSS, Bootstrap, Git |
| **Data & ML** | PyTorch, TensorFlow, OpenCV, MATLAB |
| **Design** | Adobe XD |

### Featured Work
- **[Portfolio](https://princedeb162.github.io/Portfolio/)** — Selected projects and case studies.
- **[${repo1Parsed.name}](https://github.com/PrinceDeb162/${state.repo1Slug})**${repo1Parsed.desc ? ` — ${repo1Parsed.desc}` : ''}
- **[${repo2Parsed.name}](https://github.com/PrinceDeb162/${state.repo2Slug})**${repo2Parsed.desc ? ` — ${repo2Parsed.desc}` : ''}`;
    }

    function copyMarkdown() {
      const md = buildMarkdown();
      const textarea = document.createElement('textarea');
      textarea.value = md;
      textarea.setAttribute('readonly', '');
      textarea.style.position = 'absolute';
      textarea.style.left = '-9999px';
      document.body.appendChild(textarea);
      textarea.select();

      let copied = false;
      try {
        copied = document.execCommand('copy');
      } catch (err) {
        copied = false;
      }
      document.body.removeChild(textarea);

      if (copied) {
        showToast('Markdown copied to clipboard');
      } else if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(md)
          .then(() => showToast('Markdown copied to clipboard'))
          .catch(() => showToast('Copy failed — select and copy manually'));
      } else {
        showToast('Copy failed — select and copy manually');
      }
    }

    function showToast(message) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-msg').textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2400);
    }

    // Initialize demo
    hydrateInputs();
    renderPreview();
  </script>
</body>
</html>
