<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quadro de Missões | Cronograma de Matemática - GCM Amargosa</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Space Grotesk e Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Chart.js para o gráfico de Estatísticas de Simulado -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        :root {
            --bg-main: #0a0c10;
            --grid-line: rgba(255, 255, 255, 0.035);
            --glass-bg: rgba(15, 23, 42, 0.62);
            --glass-bg-strong: rgba(10, 14, 24, 0.80);
            --surface-field: rgba(15, 23, 42, 0.72);
            --surface-field-hover: rgba(30, 41, 59, 0.82);
            --surface-subcard: rgba(15, 23, 42, 0.55);
            --text-primary: #f8fafc;
            --text-secondary: #cbd5e1;
            --text-muted: #94a3b8;

            /* Cor da Borda das Janelas (meio transparente / opaca suave) */
            --border-color: rgba(255, 255, 255, 0.18);
            --border-color-strong: rgba(255, 255, 255, 0.34);
            --border-glow: rgba(255, 255, 255, 0.14);
        }

        /* TEMAS (Escuro, Claro Branco, Cinza) */
        html.theme-light {
            --bg-main: #f4f7fb;
            --grid-line: rgba(15, 23, 42, 0.045);
            --glass-bg: rgba(255, 255, 255, 0.82);
            --glass-bg-strong: rgba(255, 255, 255, 0.94);
            --surface-field: rgba(255, 255, 255, 0.92);
            --surface-field-hover: rgba(248, 250, 252, 1);
            --surface-subcard: rgba(255, 255, 255, 0.86);
            --text-primary: #0f172a;
            --text-secondary: #334155;
            --text-muted: #64748b;
        }

        html.theme-gray {
            --bg-main: #27272a;
            --grid-line: rgba(255, 255, 255, 0.04);
            --glass-bg: rgba(39, 39, 42, 0.72);
            --glass-bg-strong: rgba(24, 24, 27, 0.86);
            --surface-field: rgba(48, 48, 52, 0.80);
            --surface-field-hover: rgba(63, 63, 70, 0.88);
            --surface-subcard: rgba(39, 39, 42, 0.68);
            --text-primary: #fafafa;
            --text-secondary: #e4e4e7;
            --text-muted: #a1a1aa;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-main);
            background-image:
                radial-gradient(circle at 50% 0%, var(--border-glow), transparent 48%),
                linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
                linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px);
            background-size: 100% 100%, 32px 32px, 32px 32px;
            color: var(--text-primary);
            min-height: 100vh;
            overflow-x: hidden;
            transition: background-color 0.3s ease, color 0.3s ease;
        }

        /* Papel de parede global cobrindo todas as abas */
        #global-wallpaper-layer {
            position: fixed;
            inset: 0;
            z-index: -2;
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            transition: opacity 0.35s ease;
        }

        #global-wallpaper-overlay {
            position: fixed;
            inset: 0;
            z-index: -1;
            pointer-events: none;
            transition: background-color 0.3s ease;
        }

        /* Janelas Flutuantes Transparentes (Bordas 9px semi-transparentes) */
        .glass-panel {
            background-color: var(--glass-bg) !important;
            backdrop-filter: blur(18px) saturate(140%);
            -webkit-backdrop-filter: blur(18px) saturate(140%);
            border: 9px solid var(--border-color) !important;
            box-shadow: 0 14px 34px -10px rgba(0, 0, 0, 0.38), 0 0 18px -6px var(--border-glow) !important;
            transition: transform 0.22s ease, box-shadow 0.25s ease, border-color 0.25s ease, background-color 0.3s ease;
        }

        html.theme-light .glass-panel {
            box-shadow: 0 12px 30px -10px rgba(15, 23, 42, 0.12), 0 0 16px -4px var(--border-glow) !important;
        }

        .glass-panel:hover {
            border-color: var(--border-color-strong) !important;
            box-shadow: 0 18px 40px -10px rgba(0, 0, 0, 0.45), 0 0 24px -5px var(--border-glow) !important;
        }

        html.theme-light .glass-panel:hover {
            box-shadow: 0 16px 36px -10px rgba(15, 23, 42, 0.16), 0 0 22px -4px var(--border-glow) !important;
        }

        .glass-panel-strong {
            background-color: var(--glass-bg-strong) !important;
            backdrop-filter: blur(22px) saturate(150%);
            -webkit-backdrop-filter: blur(22px) saturate(150%);
            border: 9px solid var(--border-color-strong) !important;
            box-shadow: 0 24px 54px -12px rgba(0, 0, 0, 0.52), 0 0 28px -6px var(--border-glow) !important;
        }

        html.theme-light .glass-panel-strong {
            box-shadow: 0 20px 44px -12px rgba(15, 23, 42, 0.18), 0 0 24px -4px var(--border-glow) !important;
        }

        /* Bordas de estrelas no bloco de conhecimento do Cronograma & Edital */
        .knowledge-star-1 {
            border-color: #fb923c !important;
            box-shadow: 0 0 14px -4px rgba(251, 146, 60, 0.45);
        }
        .knowledge-star-2 {
            border-color: #f43f5e !important;
            box-shadow: 0 0 14px -4px rgba(244, 63, 94, 0.48);
        }
        .knowledge-star-3 {
            border-color: #facc15 !important;
            box-shadow: 0 0 16px -3px rgba(250, 204, 21, 0.55);
        }

        /* UNIFORMIZAÇÃO TOTAL DOS CAMPOS INTERNOS EM TODOS OS TEMAS */
        input:not([type="checkbox"]):not([type="radio"]):not([type="color"]):not([type="range"]),
        textarea,
        select {
            background-color: var(--surface-field) !important;
            color: var(--text-primary) !important;
            border-color: var(--border-color) !important;
        }

        input::placeholder,
        textarea::placeholder {
            color: var(--text-muted) !important;
        }

        html.theme-light .text-white { color: #0f172a !important; }
        html.theme-light .text-slate-100 { color: #0f172a !important; }
        html.theme-light .text-slate-200 { color: #1e293b !important; }
        html.theme-light .text-slate-300 { color: #334155 !important; }
        html.theme-light .text-slate-400 { color: #475569 !important; }
        html.theme-light .text-slate-500 { color: #64748b !important; }
        html.theme-light .text-cyan-300,
        html.theme-light .text-cyan-400 { color: #0284c7 !important; }
        html.theme-light .text-amber-300 { color: #b45309 !important; }
        html.theme-light .text-emerald-300 { color: #047857 !important; }
        html.theme-light .text-rose-300 { color: #be123c !important; }

        html.theme-light .bg-slate-950,
        html.theme-light .bg-slate-950\/95,
        html.theme-light .bg-slate-950\/90,
        html.theme-light .bg-slate-950\/85,
        html.theme-light .bg-slate-950\/80,
        html.theme-light .bg-slate-950\/75,
        html.theme-light .bg-slate-950\/70,
        html.theme-light .bg-slate-950\/65,
        html.theme-light .bg-slate-950\/60,
        html.theme-light .bg-slate-950\/55,
        html.theme-light .bg-slate-950\/50,
        html.theme-light .bg-slate-950\/45,
        html.theme-light .bg-slate-950\/40,
        html.theme-light .bg-slate-950\/35,
        html.theme-light .bg-slate-900,
        html.theme-light .bg-slate-900\/95,
        html.theme-light .bg-slate-900\/90,
        html.theme-light .bg-slate-900\/85,
        html.theme-light .bg-slate-900\/80,
        html.theme-light .bg-slate-900\/75,
        html.theme-light .bg-slate-900\/70,
        html.theme-light .bg-slate-900\/65,
        html.theme-light .bg-slate-900\/60,
        html.theme-light .bg-slate-900\/55,
        html.theme-light .bg-slate-900\/50,
        html.theme-light .bg-\[\#090d14\]\/80 {
            background-color: var(--surface-subcard) !important;
        }

        html.theme-light .bg-slate-800,
        html.theme-light .bg-slate-800\/90,
        html.theme-light .bg-slate-800\/80,
        html.theme-light .bg-slate-800\/70,
        html.theme-light .bg-slate-800\/40 {
            background-color: rgba(255, 255, 255, 0.95) !important;
        }

        html.theme-light .border-slate-800,
        html.theme-light .border-slate-800\/90,
        html.theme-light .border-slate-800\/80,
        html.theme-light .border-slate-800\/75,
        html.theme-light .border-slate-800\/70,
        html.theme-light .border-slate-800\/60,
        html.theme-light .border-slate-700,
        html.theme-light .border-slate-700\/80,
        html.theme-light .border-slate-700\/70,
        html.theme-light .border-slate-700\/60,
        html.theme-light .border-slate-700\/50,
        html.theme-light .border-slate-700\/40 {
            border-color: var(--border-color) !important;
        }

        html.theme-light #tab-btn-home,
        html.theme-light #tab-btn-calendar,
        html.theme-light #tab-btn-edital {
            color: #1e293b;
        }
        html.theme-light .tab-active-btn {
            color: #020617 !important;
        }
        html.theme-light .post-it .text-white {
            color: #ffffff !important;
        }
        html.theme-light .post-it .text-slate-950,
        html.theme-light .post-it .text-slate-900 {
            color: #0f172a !important;
        }

        html.theme-gray .bg-slate-950,
        html.theme-gray .bg-slate-950\/95,
        html.theme-gray .bg-slate-950\/90,
        html.theme-gray .bg-slate-950\/85,
        html.theme-gray .bg-slate-950\/80,
        html.theme-gray .bg-slate-950\/75,
        html.theme-gray .bg-slate-950\/70,
        html.theme-gray .bg-slate-950\/65,
        html.theme-gray .bg-slate-950\/60,
        html.theme-gray .bg-slate-950\/55,
        html.theme-gray .bg-slate-950\/50,
        html.theme-gray .bg-slate-950\/45,
        html.theme-gray .bg-slate-950\/40,
        html.theme-gray .bg-slate-950\/35,
        html.theme-gray .bg-slate-900,
        html.theme-gray .bg-slate-900\/95,
        html.theme-gray .bg-slate-900\/90,
        html.theme-gray .bg-slate-900\/85,
        html.theme-gray .bg-slate-900\/80,
        html.theme-gray .bg-slate-900\/75,
        html.theme-gray .bg-slate-900\/70,
        html.theme-gray .bg-slate-900\/65,
        html.theme-gray .bg-slate-900\/60,
        html.theme-gray .bg-slate-900\/55,
        html.theme-gray .bg-slate-900\/50 {
            background-color: var(--surface-subcard) !important;
        }
        html.theme-gray .bg-slate-800,
        html.theme-gray .bg-slate-800\/90,
        html.theme-gray .bg-slate-800\/80,
        html.theme-gray .bg-slate-800\/70 {
            background-color: var(--surface-field-hover) !important;
        }

        .border-color-slider {
            -webkit-appearance: none;
            appearance: none;
            width: 100%;
            height: 12px;
            border-radius: 9999px;
            background: linear-gradient(90deg, #ffffff 0%, #67e8f9 22%, #3b82f6 44%, #a855f7 66%, #f472b6 84%, #ff007f 100%);
            outline: none;
            border: 1px solid rgba(148, 163, 184, 0.35);
            cursor: pointer;
        }
        .border-color-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 9999px;
            background: #ffffff;
            border: 3px solid #0f172a;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
            cursor: pointer;
        }

        h1, h2, h3, .font-display {
            font-family: 'Space Grotesk', sans-serif;
        }

        .day-cell {
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
        }
        .day-cell:hover {
            transform: translateY(-2px);
            z-index: 10;
        }

        .post-it {
            position: relative;
            transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.22s ease, opacity 0.2s ease;
            border-bottom-right-radius: 18px;
        }

        .post-it::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 0;
            width: 18px;
            height: 18px;
            background: linear-gradient(135deg, rgba(0, 0, 0, 0.18) 50%, rgba(10, 12, 16, 0.85) 50%);
            border-top-left-radius: 6px;
            pointer-events: none;
        }

        .post-it.is-pinned {
            transform: rotate(0deg) !important;
            box-shadow: 0 0 0 2px #f59e0b, 0 12px 24px -6px rgba(245, 158, 11, 0.32);
        }
        .post-it.is-pinned:hover {
            transform: translateY(-4px) scale(1.015) !important;
        }

        .post-it:nth-child(odd) {
            transform: rotate(-0.6deg);
        }
        .post-it:nth-child(even) {
            transform: rotate(0.7deg);
        }

        .post-it:hover {
            transform: translateY(-4px) rotate(0deg) scale(1.015);
            z-index: 20;
        }

        .link-tile {
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.2s ease, background-color 0.2s ease, box-shadow 0.2s ease;
        }
        .link-tile:hover {
            transform: translateY(-3px) scale(1.03);
            box-shadow: 0 10px 20px -6px rgba(6, 182, 212, 0.25);
        }
        .link-tile.dragging-link {
            opacity: 0.4;
            transform: scale(0.92);
        }
        .link-tile.drag-over-link {
            border-color: #22d3ee !important;
            background-color: rgba(34, 211, 238, 0.14) !important;
            transform: scale(1.06);
        }

        @keyframes pulseRedAlert {
            0%, 100% {
                box-shadow: 0 0 0 0 rgba(244, 63, 94, 0.78);
                transform: scale(1);
            }
            50% {
                box-shadow: 0 0 0 6px rgba(244, 63, 94, 0);
                transform: scale(1.07);
            }
        }
        .review-due-red {
            animation: pulseRedAlert 1.6s infinite;
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.12);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.35);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(148, 163, 184, 0.55);
        }

        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.95) translateY(8px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }
        .animate-pop {
            animation: popIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="flex flex-col selection:bg-cyan-500 selection:text-slate-950">

    <!-- Camadas de Papel de Parede Global -->
    <div id="global-wallpaper-layer" class="opacity-0"></div>
    <div id="global-wallpaper-overlay"></div>

    <!-- Notificação Toast Flutuante -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[80] flex flex-col gap-2 pointer-events-none"></div>

    <!-- ===================================================================== -->
    <!-- 1. CABEÇALHO SUPERIOR FIXO                                            -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-30 glass-panel-strong border-b px-4 sm:px-6 py-3 transition-all">
        <div class="max-w-[1880px] mx-auto flex flex-wrap items-center justify-between gap-3">
            
            <!-- Marca & Navegação entre as 3 Abas -->
            <div class="flex flex-wrap items-center gap-3 sm:gap-4">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 via-orange-500 to-rose-500 flex items-center justify-center shadow-lg shadow-orange-500/20 text-slate-950">
                        <i data-lucide="layout-dashboard" class="w-5 h-5 stroke-[2.2]"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h1 class="text-lg sm:text-xl font-bold tracking-tight text-white">Quadro de Missões</h1>
                            <span id="total-counter" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-slate-800 text-cyan-400 border border-slate-700/80">
                                0 ativas
                            </span>
                        </div>
                        <p class="text-[11px] text-slate-400 hidden xl:block">Painel Inicial • Calendário & Post-its • Cronograma & Edital</p>
                    </div>
                </div>

                <!-- Barra de Navegação das 3 Abas -->
                <!-- Barra de Navegação -->
                <nav aria-label="Alternar visualização" class="flex items-center glass-panel border p-1 rounded-2xl shadow-inner">
                    <button type="button" id="tab-btn-edital" onclick="switchTab('edital')"
                        class="tab-active-btn flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition-all bg-gradient-to-r from-emerald-400 to-cyan-500 text-slate-950 shadow-md">
                        <i data-lucide="calendar-check-2" class="w-4 h-4 stroke-[2.3]"></i>
                        <span>Cronograma & Edital</span>
                        <span id="edital-due-badge" class="hidden px-1.5 py-0.5 rounded-full text-[10px] font-extrabold bg-rose-600 text-white animate-pulse">
                            0
                        </span>
                    </button>
                </nav>
            </div>

            <!-- Relógio Digital Tático em Tempo Real -->
            <div class="hidden md:flex items-center gap-3 glass-panel border rounded-2xl px-3.5 py-1.5 shadow-inner">
                <div class="flex items-center gap-2">
                    <span class="relative flex h-2 w-2">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-cyan-400 opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-2 w-2 bg-cyan-500"></span>
                    </span>
                    <span id="live-clock-time" class="font-display text-base sm:text-lg font-bold tracking-wider text-cyan-400 tabular-nums">
                        00:00:00
                    </span>
                </div>
                <div class="h-4 w-[1px] bg-slate-700/60"></div>
                <p id="live-clock-date" class="text-[11px] font-medium text-slate-300 capitalize leading-tight">
                    Carregando data...
                </p>
            </div>

            <!-- Botões: Gerador de Simulado, Configurações & Modo Apresentação -->
            <div class="flex items-center gap-2">
                <button type="button" onclick="openSimuladoGeneratorDialog('exact')"
                    class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-slate-950 shadow-lg shadow-amber-500/20 transition-all active:scale-95"
                    title="Abrir Gerador de Simulado">
                    <i data-lucide="sparkles" class="w-4 h-4 stroke-[2.3]"></i>
                    <span class="hidden sm:inline">Gerador de Simulado</span>
                </button>

                <button type="button" onclick="openSettingsModal()"
                    class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold glass-panel hover:border-cyan-400/60 text-slate-200 border transition-all active:scale-95"
                    title="Configurar Tema, Cor das Bordas e Papel de Parede">
                    <i data-lucide="settings" class="w-4 h-4 text-cyan-400"></i>
                    <span class="hidden sm:inline">Configurações</span>
                </button>

                <button id="presentation-btn" onclick="togglePresentationMode()"
                    class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 shadow-lg shadow-cyan-500/20 transition-all active:scale-95"
                    title="Ocultar barra de pesquisa e abas do navegador (Tela Cheia)">
                    <i data-lucide="maximize-2" id="fullscreen-icon" class="w-4 h-4 stroke-[2.5]"></i>
                    <span id="fullscreen-text" class="hidden sm:inline">Apresentação</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- 4. TERCEIRA ABA: CRONOGRAMA & EDITAL                                  -->
    <!-- ===================================================================== -->
    <div id="tab-content-edital" class="flex flex-1 flex-col max-w-[1880px] w-full mx-auto px-4 sm:px-6 py-5 space-y-5">

        <section class="glass-panel rounded-2xl p-4 sm:p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div class="flex items-start sm:items-center gap-3.5">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-500/20 to-cyan-500/20 border border-cyan-500/35 flex items-center justify-center text-cyan-300 shrink-0">
                    <i data-lucide="calendar-check-2" class="w-6 h-6"></i>
                </div>
                <div>
                    <div class="flex flex-wrap items-center gap-2.5">
                        <h2 class="text-lg sm:text-xl font-bold text-white tracking-tight">Cronograma & Edital Verticalizado</h2>
                        <span id="edital-summary-badge" class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-slate-800 text-cyan-300 border border-slate-700">
                            0 fases/seções • 0 disciplinas
                        </span>
                    </div>
                    <p class="text-xs text-slate-400 mt-1">
                        Estrelas ao lado do título: <span class="text-orange-400 font-bold">1★ Laranja</span> (já estudado/sem muita importância) • <span class="text-rose-400 font-bold">2★ Vermelho</span> (exige cuidado/erro questões) • <span class="text-amber-300 font-bold">3★ Dourado</span> (muita dúvida/aulas extras). Ciclos de revisão: <span class="text-slate-200 font-semibold">3d → 7d → 14d</span>.
                    </p>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-2.5">
                <button type="button" id="edital-due-filter-btn" onclick="toggleEditalDueFilter()"
                    class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs font-semibold bg-slate-950/80 hover:bg-slate-800 text-slate-300 border border-slate-800 transition-all">
                    <span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span>
                    <span id="edital-due-filter-label">Revisões Hoje: Todas</span>
                </button>

                <button type="button" onclick="openEditalSectionModal()"
                    class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-gradient-to-r from-emerald-400 to-cyan-500 hover:from-emerald-300 hover:to-cyan-400 text-slate-950 shadow-lg shadow-emerald-500/20 transition-all active:scale-95">
                    <i data-lucide="folder-plus" class="w-4 h-4 stroke-[2.5]"></i>
                    <span>+ Criar Seção Extra</span>
                </button>
            </div>
        </section>

        <div id="edital-sections-list" class="space-y-6 pb-12"></div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAIS FLUTUANTES                                                     -->
    <!-- ===================================================================== -->

    <!-- MODAL: Dados do Simulado + Botões de Gerador de Simulado -->
    <div id="simulado-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-2xl w-full p-6 animate-pop max-h-[92vh] flex flex-col">
            <div class="flex items-center justify-between mb-3 shrink-0">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="clipboard-list" class="w-5 h-5 text-pink-400"></i>
                    <span>Dados do Simulado</span>
                </h3>
                <button type="button" onclick="closeSimuladoModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Barra de Ações: Adicionar Novo Espaço para Outras Matérias + 2 Geradores de Simulado -->
            <div class="mb-3 shrink-0 flex flex-wrap items-center gap-2">
                <button type="button" onclick="addSimuladoSubjectRow()"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 border border-cyan-500/40 transition-all active:scale-95">
                    <i data-lucide="plus-circle" class="w-4 h-4"></i>
                    <span>+ Nova Matéria / Área</span>
                </button>

                <button type="button" onclick="openSimuladoGeneratorDialog('exact')"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-slate-950 shadow-md transition-all active:scale-95">
                    <i data-lucide="sparkles" class="w-4 h-4"></i>
                    <span>Gerador de Simulado (Por Estrelas)</span>
                </button>

                <button type="button" onclick="openSimuladoGeneratorDialog('weighted')"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-400 hover:to-pink-400 text-white shadow-md transition-all active:scale-95">
                    <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
                    <span>Gerador de Simulado (40/30/20/10%)</span>
                </button>
            </div>

            <div id="simulado-editor-area" class="flex-1 overflow-y-auto pr-1 space-y-3">
                <div class="hidden sm:grid grid-cols-12 gap-2 px-2 text-[11px] font-bold uppercase tracking-wider text-slate-400">
                    <div class="col-span-5">Nome da Matéria</div>
                    <div class="col-span-3 text-center">Acertos (Total)</div>
                    <div class="col-span-3 text-center">Erros (Total)</div>
                    <div class="col-span-1 text-right">Remover</div>
                </div>
                <div id="simulado-subjects-list" class="space-y-3"></div>
            </div>

            <div class="mt-4 pt-3 border-t border-slate-700/40 flex flex-wrap items-center justify-between gap-2 shrink-0">
                <span class="text-[11px] text-slate-400">Cadastre áreas da avaliação ou gere seu prompt por estrelas</span>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="closeSimuladoModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-300 hover:bg-slate-800/60">
                        Fechar
                    </button>
                    <button type="button" onclick="saveAndApplySimulado()"
                        class="px-5 py-2 rounded-xl text-xs font-bold bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 shadow-lg">
                        Salvar & Atualizar Gráfico
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- CAIXA DE DIÁLOGO: GERADOR DE SIMULADO (PROMPT POR ESTRELAS & 40/30/20/10%) -->
    <div id="simulado-generator-modal" class="fixed inset-0 z-[60] hidden items-center justify-center bg-black/80 backdrop-blur-md p-4">
        <div class="glass-panel-strong rounded-2xl max-w-2xl w-full p-6 animate-pop max-h-[92vh] flex flex-col">
            <div class="flex items-center justify-between mb-3 shrink-0">
                <h3 id="generator-modal-title" class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="sparkles" class="w-5 h-5 text-amber-400"></i>
                    <span>Gerador de Simulado</span>
                </h3>
                <button type="button" onclick="closeSimuladoGeneratorDialog()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="space-y-4 overflow-y-auto pr-1 flex-1">
                <!-- Quantidade de questões -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider text-slate-400 mb-1.5">
                            Quantas questões você quer no simulado?
                        </label>
                        <input type="number" id="gen-question-count" min="1" max="200" value="20"
                            class="w-full border rounded-xl px-3.5 py-2 text-sm font-bold text-cyan-300 focus:outline-none">
                    </div>

                    <div id="gen-mode-info-box" class="rounded-xl p-3 bg-slate-950/55 border border-slate-700/60 text-xs text-slate-300 flex items-center">
                        <span id="gen-mode-description">Apenas conteúdos marcados como finalizados (estudados no checklist) serão analisados ao clicar em Gerar.</span>
                    </div>
                </div>

                <!-- Seletor de Estrelas -->
                <div class="rounded-xl p-3.5 bg-slate-950/50 border border-slate-700/60 space-y-2.5">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <label class="block text-xs font-bold uppercase tracking-wider text-slate-300">
                            Escolha quais estrelas devem entrar na seleção:
                        </label>
                        <span class="text-[11px] font-semibold text-emerald-400 flex items-center gap-1">
                            <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i>
                            Somente marcados no checklist
                        </span>
                    </div>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                        <label class="flex items-center gap-2 p-2 rounded-xl bg-slate-900/70 border border-amber-400/40 cursor-pointer text-xs font-bold text-amber-300">
                            <input type="checkbox" id="gen-star-3" checked class="accent-amber-400 w-4 h-4">
                            <span>★★★ (3 ★)</span>
                        </label>
                        <label class="flex items-center gap-2 p-2 rounded-xl bg-slate-900/70 border border-rose-500/40 cursor-pointer text-xs font-bold text-rose-300">
                            <input type="checkbox" id="gen-star-2" class="accent-rose-500 w-4 h-4">
                            <span>★★☆ (2 ★)</span>
                        </label>
                        <label class="flex items-center gap-2 p-2 rounded-xl bg-slate-900/70 border border-orange-400/40 cursor-pointer text-xs font-bold text-orange-300">
                            <input type="checkbox" id="gen-star-1" class="accent-orange-400 w-4 h-4">
                            <span>★☆☆ (1 ★)</span>
                        </label>
                        <label id="gen-star-0-wrapper" class="flex items-center gap-2 p-2 rounded-xl bg-slate-900/70 border border-slate-600/50 cursor-pointer text-xs font-bold text-slate-300">
                            <input type="checkbox" id="gen-star-0" class="accent-cyan-400 w-4 h-4">
                            <span>☆☆☆ (Sem ★)</span>
                        </label>
                    </div>
                    <p class="text-[11px] text-slate-400">
                        Proporção padrão no modo 40/30/20/10%: <strong class="text-amber-300">40%</strong> (3★) • <strong class="text-rose-300">30%</strong> (2★) • <strong class="text-orange-300">20%</strong> (1★) • <strong class="text-cyan-300">10%</strong> (sem estrela, se houver).
                    </p>
                </div>

                <!-- Prompt Gerado -->
                <div>
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <div class="flex items-center gap-2">
                            <label class="block text-xs font-bold uppercase tracking-wider text-cyan-300">
                                Prompt Gerado (Copie e cole na IA)
                            </label>
                            <span id="gen-matched-count" class="text-[11px] font-semibold text-slate-400">0 conteúdos finalizados</span>
                        </div>
                        <button type="button" onclick="triggerGenerateSimuladoPrompt()"
                            class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-xl text-xs font-extrabold bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-slate-950 shadow-md transition-all active:scale-95">
                            <i data-lucide="wand-2" class="w-3.5 h-3.5"></i>
                            <span>Gerar</span>
                        </button>
                    </div>
                    <textarea id="gen-prompt-output" rows="9" readonly placeholder="Selecione a quantidade de questões e as estrelas desejadas, depois clique em 'Gerar' para analisar os conteúdos marcados como finalizados no checklist."
                        class="w-full border rounded-xl p-3.5 text-xs sm:text-sm leading-relaxed focus:outline-none resize-none font-mono"></textarea>
                </div>
            </div>

            <div class="mt-4 pt-3 border-t border-slate-700/40 flex items-center justify-end gap-2 shrink-0">
                <button type="button" onclick="closeSimuladoGeneratorDialog()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-300 hover:bg-slate-800/60">
                    Fechar
                </button>
                <button type="button" onclick="copyGeneratedSimuladoPrompt()"
                    class="inline-flex items-center gap-1.5 px-5 py-2 rounded-xl text-xs font-bold bg-gradient-to-r from-emerald-400 to-cyan-500 hover:from-emerald-300 hover:to-cyan-400 text-slate-950 shadow-lg transition-all active:scale-95">
                    <i data-lucide="copy" class="w-4 h-4"></i>
                    <span>Copiar Prompt</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Modal 1: Configurar Contagem Regressiva da Prova -->
    <div id="countdown-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="hourglass" class="w-5 h-5 text-amber-400"></i>
                    <span>Contagem Regressiva da Prova</span>
                </h3>
                <button type="button" onclick="closeCountdownModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form onsubmit="saveCountdownConfig(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Nome do Concurso / Prova</label>
                    <input type="text" id="cd-input-title" maxlength="40" placeholder="Ex: Prova IBGE / Concurso"
                        class="w-full border rounded-xl px-3.5 py-2.5 text-sm focus:outline-none">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Definir por Data e Hora Exata</label>
                    <input type="datetime-local" id="cd-input-datetime"
                        class="w-full border rounded-xl px-3.5 py-2.5 text-sm focus:outline-none">
                </div>

                <div class="pt-2 border-t border-slate-700/40">
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Ou ajustar tempo restante direto (Meses, Dias, Horas)</label>
                    <div class="grid grid-cols-3 gap-2.5">
                        <div>
                            <span class="text-[10px] text-slate-400 block mb-1">Meses</span>
                            <input type="number" id="cd-input-months" min="0" max="60" value="0"
                                class="w-full border rounded-xl px-3 py-2 text-sm text-center font-bold">
                        </div>
                        <div>
                            <span class="text-[10px] text-slate-400 block mb-1">Dias</span>
                            <input type="number" id="cd-input-days" min="0" max="365" value="0"
                                class="w-full border rounded-xl px-3 py-2 text-sm text-center font-bold">
                        </div>
                        <div>
                            <span class="text-[10px] text-slate-400 block mb-1">Horas</span>
                            <input type="number" id="cd-input-hours" min="0" max="23" value="0"
                                class="w-full border rounded-xl px-3 py-2 text-sm text-center font-bold">
                        </div>
                    </div>
                    <button type="button" onclick="applyManualCountdownDuration()"
                        class="mt-2.5 w-full py-2 rounded-xl text-xs font-bold bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 border border-cyan-500/40 transition-colors">
                        Aplicar Meses, Dias e Horas acima
                    </button>
                </div>

                <div class="pt-2 flex items-center justify-end gap-2">
                    <button type="button" onclick="closeCountdownModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-300 hover:bg-slate-800/60">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-amber-400 hover:bg-amber-300 text-slate-950 shadow-lg">
                        Salvar Data
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal 2: Opções de Tempo do Cronômetro de Simulados -->
    <div id="focus-presets-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="timer" class="w-5 h-5 text-cyan-400"></i>
                    <span>Tempo do Simulado</span>
                </h3>
                <button type="button" onclick="closeFocusPresetsModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Opções Rápidas</label>
                    <div class="grid grid-cols-3 gap-2">
                        <button type="button" onclick="selectFocusMinutes(25)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">25 min</button>
                        <button type="button" onclick="selectFocusMinutes(40)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">40 min</button>
                        <button type="button" onclick="selectFocusMinutes(50)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">50 min</button>
                        <button type="button" onclick="selectFocusMinutes(60)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">1 hora</button>
                        <button type="button" onclick="selectFocusMinutes(90)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">1h 30m</button>
                        <button type="button" onclick="selectFocusMinutes(120)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">2 horas</button>
                        <button type="button" onclick="selectFocusMinutes(180)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">3 horas</button>
                        <button type="button" onclick="selectFocusMinutes(240)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">4 horas</button>
                        <button type="button" onclick="selectFocusMinutes(300)" class="py-2.5 rounded-xl text-xs font-bold bg-slate-950/60 hover:bg-cyan-500 hover:text-slate-950 border border-slate-700/70 transition-all">5 horas</button>
                    </div>
                </div>

                <form onsubmit="applyCustomFocusTime(event)" class="pt-3 border-t border-slate-700/40">
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Tempo Personalizado</label>
                    <div class="flex items-center gap-2">
                        <div class="flex-1">
                            <span class="text-[10px] text-slate-400 block mb-1">Horas</span>
                            <input type="number" id="custom-focus-hours" min="0" max="12" value="0"
                                class="w-full border rounded-xl px-3 py-2 text-sm text-center font-bold">
                        </div>
                        <div class="flex-1">
                            <span class="text-[10px] text-slate-400 block mb-1">Minutos</span>
                            <input type="number" id="custom-focus-mins" min="1" max="59" value="40"
                                class="w-full border rounded-xl px-3 py-2 text-sm text-center font-bold">
                        </div>
                        <button type="submit" class="self-end px-4 py-2 rounded-xl text-xs font-bold bg-cyan-500 hover:bg-cyan-400 text-slate-950 h-[38px]">
                            Definir
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- Modal 3: Editar Tópicos do Rastreador de Hábitos -->
    <div id="habits-editor-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="activity" class="w-5 h-5 text-emerald-400"></i>
                    <span>Editar Hábitos</span>
                </h3>
                <button type="button" onclick="closeHabitsEditorModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div id="habits-editor-list" class="space-y-2.5 max-h-[55vh] overflow-y-auto pr-1"></div>

            <div class="mt-4 pt-3 border-t border-slate-700/40 flex items-center justify-between gap-2">
                <button type="button" onclick="addNewHabitTopic()"
                    class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-bold bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-300 border border-emerald-500/40">
                    <i data-lucide="plus" class="w-3.5 h-3.5"></i>
                    <span>Novo Hábito</span>
                </button>
                <button type="button" onclick="closeHabitsEditorModal()"
                    class="px-5 py-2 rounded-xl text-xs font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950">
                    Concluir
                </button>
            </div>
        </div>
    </div>

    <!-- Modal 5: Configurações de Tema, Cor das Bordas & Papel de Parede -->
    <div id="settings-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="settings" class="w-5 h-5 text-cyan-400"></i>
                    <span>Aparência, Bordas & Papel de Parede</span>
                </h3>
                <button type="button" onclick="closeSettingsModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800/60">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="space-y-5">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Tema das Janelas Flutuantes</label>
                    <div class="grid grid-cols-3 gap-2.5">
                        <button type="button" id="theme-btn-dark" onclick="setAppTheme('dark')"
                            class="flex flex-col items-center gap-1.5 p-3 rounded-xl border border-slate-700 bg-slate-950 text-slate-200 hover:border-cyan-400 transition-all">
                            <span class="w-6 h-6 rounded-full bg-[#0a0c10] border border-slate-600"></span>
                            <span class="text-xs font-bold text-slate-100">Escuro</span>
                        </button>
                        <button type="button" id="theme-btn-light" onclick="setAppTheme('light')"
                            class="flex flex-col items-center gap-1.5 p-3 rounded-xl border border-slate-300 bg-white text-slate-900 hover:border-cyan-400 transition-all">
                            <span class="w-6 h-6 rounded-full bg-white border border-slate-300"></span>
                            <span class="text-xs font-bold text-slate-900">Claro Branco</span>
                        </button>
                        <button type="button" id="theme-btn-gray" onclick="setAppTheme('gray')"
                            class="flex flex-col items-center gap-1.5 p-3 rounded-xl border border-zinc-500 bg-zinc-700 text-zinc-100 hover:border-cyan-400 transition-all">
                            <span class="w-6 h-6 rounded-full bg-zinc-500 border border-zinc-300"></span>
                            <span class="text-xs font-bold text-zinc-100">Cinza</span>
                        </button>
                    </div>
                </div>

                <div class="pt-3 border-t border-slate-700/40 space-y-3">
                    <div class="flex items-center justify-between">
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Cor da Borda das Janelas</label>
                        <span id="border-color-hex-label" class="text-[11px] font-mono font-bold text-cyan-400">#ff007f</span>
                    </div>

                    <input type="range" id="border-color-slider" min="0" max="100" value="100"
                        oninput="handleBorderSliderChange(this.value)"
                        class="border-color-slider" title="Arraste para escolher do Branco ao Rosa Neon">

                    <div class="grid grid-cols-6 gap-2">
                        <button type="button" onclick="applyBorderColor('#ffffff', true)" title="Branco"
                            class="h-7 rounded-lg bg-white border border-slate-400/60 hover:scale-105 transition-transform shadow-sm"></button>
                        <button type="button" onclick="applyBorderColor('#22d3ee', true)" title="Ciano"
                            class="h-7 rounded-lg bg-[#22d3ee] border border-cyan-200/60 hover:scale-105 transition-transform shadow-sm"></button>
                        <button type="button" onclick="applyBorderColor('#3b82f6', true)" title="Azul"
                            class="h-7 rounded-lg bg-[#3b82f6] border border-blue-200/60 hover:scale-105 transition-transform shadow-sm"></button>
                        <button type="button" onclick="applyBorderColor('#a855f7', true)" title="Roxo"
                            class="h-7 rounded-lg bg-[#a855f7] border border-purple-200/60 hover:scale-105 transition-transform shadow-sm"></button>
                        <button type="button" onclick="applyBorderColor('#f472b6', true)" title="Rosa Pastel"
                            class="h-7 rounded-lg bg-[#f472b6] border border-pink-200/60 hover:scale-105 transition-transform shadow-sm"></button>
                        <button type="button" onclick="applyBorderColor('#ff007f', true)" title="Rosa Neon"
                            class="h-7 rounded-lg bg-[#ff007f] border border-pink-300 hover:scale-105 transition-transform shadow-sm shadow-pink-500/40"></button>
                    </div>

                    <div class="flex items-center justify-between gap-2">
                        <span class="text-xs text-slate-400">Ou escolha uma cor exata:</span>
                        <input type="color" id="border-color-picker" value="#ff007f"
                            oninput="applyBorderColor(this.value, false)"
                            class="w-10 h-8 rounded-lg cursor-pointer bg-transparent border-0 p-0">
                    </div>
                </div>

                <div class="pt-3 border-t border-slate-700/40 space-y-3">
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Papel de Parede (Todas as Abas)</label>

                    <div>
                        <label class="flex items-center justify-center gap-2 w-full py-2.5 px-4 rounded-xl text-xs font-bold bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 border border-dashed border-cyan-400/60 cursor-pointer transition-all">
                            <i data-lucide="image-plus" class="w-4 h-4"></i>
                            <span>Escolher Imagem do Computador</span>
                            <input type="file" accept="image/*" onchange="handleWallpaperUpload(event)" class="hidden">
                        </label>
                    </div>

                    <div class="flex items-center gap-2">
                        <input type="text" id="wallpaper-url-input" placeholder="Ou cole o link (URL) da imagem..."
                            class="flex-1 border rounded-xl px-3 py-2 text-xs focus:outline-none">
                        <button type="button" onclick="applyWallpaperUrl()"
                            class="px-3.5 py-2 rounded-xl text-xs font-bold bg-cyan-500 hover:bg-cyan-400 text-slate-950">
                            Aplicar
                        </button>
                    </div>

                    <button type="button" onclick="removeWallpaper()"
                        class="w-full py-2 rounded-xl text-xs font-semibold bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 transition-colors">
                        Remover Papel de Parede
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal Amplo para Anotações do Edital Verticalizado (Texto Rápido) -->
    <div id="edital-notes-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/85 backdrop-blur-md p-2 sm:p-4">
        <div class="glass-panel-strong rounded-2xl sm:rounded-3xl w-full max-w-5xl h-[86vh] flex flex-col animate-pop overflow-hidden">
            <div class="px-4 sm:px-6 py-3 border-b border-slate-800 bg-slate-950/90 flex flex-wrap items-center justify-between gap-3 shrink-0">
                <div class="flex items-center gap-3 min-w-0">
                    <div class="w-9 h-9 rounded-xl bg-amber-500/20 border border-amber-500/40 flex items-center justify-center text-amber-300 shrink-0">
                        <i data-lucide="notebook-pen" class="w-5 h-5"></i>
                    </div>
                    <div class="min-w-0">
                        <span id="edital-notes-section-name" class="text-[10px] sm:text-[11px] font-bold uppercase tracking-wider text-cyan-400 block truncate">
                            Disciplina / Seção
                        </span>
                        <h3 id="edital-notes-row-title" class="text-sm sm:text-lg font-bold text-white truncate max-w-[260px] sm:max-w-[520px]">
                            Anotação do Conteúdo
                        </h3>
                    </div>
                </div>

                <div class="flex items-center gap-2 shrink-0">
                    <span id="edital-notes-counter" class="hidden sm:inline-block text-xs text-slate-400 bg-slate-900 border border-slate-800 px-3 py-1.5 rounded-xl">
                        0 caracteres
                    </span>
                    <button type="button" onclick="closeEditalNotesModal(true)"
                        class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950 shadow-lg shadow-emerald-500/20 transition-all active:scale-95">
                        <i data-lucide="check" class="w-4 h-4 stroke-[2.5]"></i>
                        <span>Salvar e Fechar</span>
                    </button>
                    <button type="button" onclick="closeEditalNotesModal(false)" title="Fechar janela (ESC)"
                        class="p-2 rounded-xl text-slate-400 hover:text-white hover:bg-slate-800 transition-colors">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <!-- Anotação em Texto Rápido -->
            <div id="edital-notes-text-panel" class="flex flex-1 p-4 sm:p-7 bg-[#090d14]/80 flex-col min-h-0">
                <textarea id="edital-notes-textarea"
                    oninput="handleEditalNotesChange(this.value)"
                    placeholder="Digite aqui suas anotações completas, resumos teóricos, esquemas, artigos de lei e pontos-chave para revisão..."
                    class="w-full flex-1 border rounded-2xl p-5 sm:p-7 text-base sm:text-lg focus:outline-none resize-none leading-relaxed shadow-inner"></textarea>
            </div>

            <div class="px-4 sm:px-6 py-2 border-t border-slate-800/90 bg-slate-950/90 flex items-center justify-between text-[11px] text-slate-400 shrink-0">
                <span class="flex items-center gap-1.5">
                    <i data-lucide="database" class="w-3.5 h-3.5 text-emerald-400"></i>
                    Anotações salvas automaticamente no navegador.
                </span>
                <span class="hidden sm:inline">ESC para fechar</span>
            </div>
        </div>
    </div>

    <!-- Modal para Criar ou Editar Seção Extra do Edital Verticalizado -->
    <div id="edital-section-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 id="edital-section-modal-title" class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="folder-plus" class="w-5 h-5 text-emerald-400"></i>
                    <span>Nova Seção Extra</span>
                </h3>
                <button type="button" onclick="closeEditalSectionModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form onsubmit="handleEditalSectionSubmit(event)" class="space-y-4">
                <input type="hidden" id="edital-section-edit-id">

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Nome da Seção / Fase</label>
                    <input type="text" id="edital-section-name-input" required maxlength="80"
                        placeholder="Ex: Fase 4: Simulados Finais, Português Extra..."
                        class="w-full border rounded-xl px-3.5 py-2.5 text-sm focus:outline-none">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Cor da Seção</label>
                    <div id="edital-section-color-picker" class="grid grid-cols-6 gap-2.5"></div>
                </div>

                <div class="pt-2 flex items-center justify-end gap-2.5">
                    <button type="button" onclick="closeEditalSectionModal()" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 transition-colors">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-emerald-500 hover:bg-emerald-400 text-slate-950 shadow-lg shadow-emerald-500/20 transition-all">
                        Salvar Seção
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal para Criar ou Editar Link de Acesso Rápido -->
    <div id="link-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 id="link-modal-title" class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="globe" class="w-5 h-5 text-cyan-400"></i>
                    <span>Novo Atalho Web</span>
                </h3>
                <button onclick="closeLinkModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="link-modal-form" onsubmit="handleLinkModalSave(event)" class="space-y-4">
                <input type="hidden" id="link-edit-id">

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Endereço da Página (URL)</label>
                    <input type="text" id="link-url-input" required placeholder="Ex: youtube.com ou https://www.qconcursos.com"
                        class="w-full border rounded-xl px-3.5 py-2.5 text-sm focus:outline-none">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Nome Curto (Opcional)</label>
                    <input type="text" id="link-title-input" maxlength="24" placeholder="Ex: YouTube, Questões, E-mail..."
                        class="w-full border rounded-xl px-3.5 py-2.5 text-sm focus:outline-none">
                    <p class="text-[11px] text-slate-500 mt-1">Se deixar em branco, usaremos o nome do site automaticamente.</p>
                </div>

                <div class="pt-2 flex items-center justify-end gap-2.5">
                    <button type="button" onclick="closeLinkModal()" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 transition-colors">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-cyan-500 hover:bg-cyan-400 text-slate-950 shadow-lg shadow-cyan-500/20 transition-all">
                        Salvar Atalho
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal para Criar ou Editar Post-it no Calendário -->
    <div id="postit-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
        <div class="glass-panel-strong rounded-2xl max-w-md w-full p-6 animate-pop">
            <div class="flex items-center justify-between mb-4">
                <h3 id="modal-title" class="text-lg font-bold text-white flex items-center gap-2">
                    <i data-lucide="sticky-note" class="w-5 h-5 text-amber-400"></i>
                    <span>Novo Post-it</span>
                </h3>
                <button onclick="closePostitModal()" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="modal-form" onsubmit="handlePostitSave(event)" class="space-y-4">
                <input type="hidden" id="edit-id">

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Descrição da Missão</label>
                    <textarea id="modal-text" rows="3" required maxlength="220" placeholder="Ex: Revisar Direito Administrativo ou resolver 30 questões..."
                        class="w-full border rounded-xl p-3 text-sm focus:outline-none resize-none"></textarea>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Categoria / Recorrência</label>
                        <select id="modal-category" class="w-full border rounded-xl px-3 py-2.5 text-sm focus:outline-none">
                            <option value="today">🔥 Apenas Hoje</option>
                            <option value="daily">⚡ Diárias (Todos os dias)</option>
                            <option value="weekly">📅 Semanais (A cada 7 dias)</option>
                            <option value="monthly">🎯 Mensais (A cada 30 dias)</option>
                            <option value="study">📚 Estudos</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Data Base</label>
                        <input type="date" id="modal-date" required 
                            class="w-full border rounded-xl px-3 py-2 text-sm focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-2">Cor do Post-it</label>
                    <div id="modal-color-picker" class="grid grid-cols-6 gap-2.5"></div>
                </div>

                <div class="pt-1">
                    <label class="flex items-center gap-3 p-3 rounded-xl bg-slate-950/70 border border-slate-800 cursor-pointer hover:border-amber-400/50 transition-colors">
                        <input type="checkbox" id="modal-pinned" class="w-4 h-4 accent-amber-400 rounded cursor-pointer">
                        <div>
                            <span class="text-xs sm:text-sm font-semibold text-amber-300 flex items-center gap-1.5">
                                <i data-lucide="pin" class="w-3.5 h-3.5 fill-amber-400 text-amber-400"></i>
                                Fixar no topo (Muito Importante)
                            </span>
                        </div>
                    </label>
                </div>

                <div class="pt-2 flex items-center justify-end gap-2.5">
                    <button type="button" onclick="closePostitModal()" class="px-4 py-2.5 rounded-xl text-sm font-medium text-slate-300 hover:bg-slate-800 transition-colors">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-amber-400 hover:bg-amber-300 text-slate-950 shadow-lg shadow-amber-400/20 transition-all">
                        Salvar Post-it
                    </button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // ==========================================
        // CHAVES DE ARMAZENAMENTO
        // ==========================================
        const STORAGE_KEY = 'quadro_missoes_cal_postits_v2';
        const LINKS_STORAGE_KEY = 'quadro_missoes_links_v1';
        const EDITAL_STORAGE_KEY = 'quadro_missoes_cronograma_gcm_mat_v1';
        const ACTIVE_TAB_KEY = 'quadro_missoes_active_tab_v3';

        const HOME_HABITS_KEY = 'quadro_missoes_home_habits_v1';
        const HOME_NOTES_KEY = 'quadro_missoes_home_quick_notes_v1';
        const SIMULADO_STORAGE_KEY = 'quadro_missoes_simulados_v1';
        const HOME_COUNTDOWN_KEY = 'quadro_missoes_home_countdown_v1';
        const HOME_FOCUS_KEY = 'quadro_missoes_home_focus_v1';
        const APP_THEME_KEY = 'quadro_missoes_theme_v1';
        const APP_BORDER_COLOR_KEY = 'quadro_missoes_border_color_v1';
        const APP_WALLPAPER_KEY = 'quadro_missoes_wallpaper_v1';
        const STUDY_LOG_DATES_KEY = 'quadro_missoes_study_dates_v1';

        const POSTIT_COLORS = [
            { id: 'yellow', name: 'Amarelo', bg: 'bg-[#fef08a]', border: 'border-[#facc15]', text: 'text-slate-900', swatch: '#fef08a', shadow: 'shadow-yellow-500/15' },
            { id: 'pink', name: 'Rosa', bg: 'bg-[#fda4af]', border: 'border-[#fb7185]', text: 'text-slate-950', swatch: '#fda4af', shadow: 'shadow-rose-500/15' },
            { id: 'cyan', name: 'Ciano', bg: 'bg-[#7dd3fc]', border: 'border-[#38bdf8]', text: 'text-slate-950', swatch: '#7dd3fc', shadow: 'shadow-sky-500/15' },
            { id: 'mint', name: 'Menta', bg: 'bg-[#6ee7b7]', border: 'border-[#34d399]', text: 'text-slate-950', swatch: '#6ee7b7', shadow: 'shadow-emerald-500/15' },
            { id: 'purple', name: 'Lilás', bg: 'bg-[#d8b4fe]', border: 'border-[#c084fc]', text: 'text-slate-950', swatch: '#d8b4fe', shadow: 'shadow-purple-500/15' },
            { id: 'orange', name: 'Laranja', bg: 'bg-[#fdba74]', border: 'border-[#fb923c]', text: 'text-slate-950', swatch: '#fdba74', shadow: 'shadow-orange-500/15' }
        ];

        const TASK_CATEGORIES = {
            today: { id: 'today', label: 'Apenas Hoje', dot: 'bg-rose-500', icon: 'flame', defaultColor: 'pink' },
            daily: { id: 'daily', label: 'Diárias', dot: 'bg-amber-400', icon: 'zap', defaultColor: 'yellow' },
            weekly: { id: 'weekly', label: 'Semanais', dot: 'bg-cyan-400', icon: 'calendar-days', defaultColor: 'cyan' },
            monthly: { id: 'monthly', label: 'Mensais', dot: 'bg-purple-400', icon: 'target', defaultColor: 'purple' },
            study: { id: 'study', label: 'Estudos', dot: 'bg-emerald-400', icon: 'book-open', defaultColor: 'mint' }
        };
        const CATEGORY_KEYS = ['today', 'daily', 'weekly', 'monthly', 'study'];

        const SUBJECT_COLORS = [
            { id: 'emerald', name: 'Esmeralda', dot: 'bg-emerald-400', border: 'border-emerald-500/40', badge: 'bg-emerald-500/15 text-emerald-300' },
            { id: 'cyan', name: 'Ciano', dot: 'bg-cyan-400', border: 'border-cyan-500/40', badge: 'bg-cyan-500/15 text-cyan-300' },
            { id: 'amber', name: 'Âmbar', dot: 'bg-amber-400', border: 'border-amber-500/40', badge: 'bg-amber-500/15 text-amber-300' },
            { id: 'rose', name: 'Rosa', dot: 'bg-rose-400', border: 'border-rose-500/40', badge: 'bg-rose-500/15 text-rose-300' },
            { id: 'purple', name: 'Lilás', dot: 'bg-purple-400', border: 'border-purple-500/40', badge: 'bg-purple-500/15 text-purple-300' },
            { id: 'orange', name: 'Laranja', dot: 'bg-orange-400', border: 'border-orange-500/40', badge: 'bg-orange-500/15 text-orange-300' }
        ];

        // ==========================================
        // ESTADO GLOBAL
        // ==========================================
        let tasks = [];
        let quickLinks = [];
        let editalSections = [];
        let simuladoData = [];
        let simuladoChartInstance = null;
        let currentGeneratorMode = 'exact'; // 'exact' | 'weighted'

        let viewYear = new Date().getFullYear();
        let viewMonth = new Date().getMonth();
        let homeViewYear = new Date().getFullYear();
        let homeViewMonth = new Date().getMonth();
        let selectedDateStr = '';
        let activeCategoryFilter = 'all';
        let modalSelectedColor = 'yellow';
        let editalSectionSelectedColor = 'emerald';
        let showCompleted = true;
        let onlyDueEditalRows = false;
        let draggedLinkId = null;
        let activeEditalNotesRef = null;

        let habitsData = [];
        let countdownConfig = { title: 'Dia da Prova', targetISO: '' };
        let focusTotalSeconds = 40 * 60;
        let focusRemainingSeconds = 40 * 60;
        let focusInterval = null;
        let isFocusRunning = false;

        // ==========================================
        // UTILITÁRIOS DE DATA LOCAL
        // ==========================================
        function formatYMD(dateObj) {
            const year = dateObj.getFullYear();
            const month = String(dateObj.getMonth() + 1).padStart(2, '0');
            const day = String(dateObj.getDate()).padStart(2, '0');
            return `${year}-${month}-${day}`;
        }

        function getLocalDateStr(offsetDays = 0) {
            const d = new Date();
            d.setDate(d.getDate() + offsetDays);
            return formatYMD(d);
        }

        function parseYMD(ymd) {
            const [y, m, d] = ymd.split('-').map(Number);
            return new Date(y, m - 1, d);
        }

        function diffInDays(baseYmd, targetYmd) {
            const base = parseYMD(baseYmd);
            const target = parseYMD(targetYmd);
            return Math.round((target.getTime() - base.getTime()) / (1000 * 60 * 60 * 24));
        }

        function getDiffDaysFromLocalDate(startDateStr) {
            if (!startDateStr) return 0;
            const [sy, sm, sd] = startDateStr.split('-').map(Number);
            const startMidnight = new Date(sy, sm - 1, sd).getTime();
            const now = new Date();
            const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();
            const diff = Math.floor((todayMidnight - startMidnight) / (1000 * 60 * 60 * 24));
            return Math.max(0, diff);
        }

        function isTaskVisibleOnDate(task, targetYmd) {
            if (task.category === 'daily') return true;
            if (task.category === 'weekly') {
                const diff = diffInDays(task.date, targetYmd);
                return diff >= 0 && diff % 7 === 0;
            }
            if (task.category === 'monthly') {
                const diff = diffInDays(task.date, targetYmd);
                return diff >= 0 && diff % 30 === 0;
            }
            return task.date === targetYmd;
        }

        // ==========================================
        // INICIALIZAÇÃO
        // ==========================================
        document.addEventListener('DOMContentLoaded', () => {
            const now = new Date();
            viewYear = now.getFullYear();
            viewMonth = now.getMonth();
            homeViewYear = now.getFullYear();
            homeViewMonth = now.getMonth();
            selectedDateStr = formatYMD(now);

            applySavedAppearance();
            updateLiveClock();
            setInterval(updateLiveClock, 1000);

            renderModalColorPicker();
            renderEditalSectionColorPicker();
            loadQuickLinks();
            loadTasks();
            loadEditalSections();

            initHomeDashboard();
            renderQuickLinks();
            renderCalendar();
            renderEditalSections();

            const savedTab = localStorage.getItem(ACTIVE_TAB_KEY);
            if (savedTab === 'calendar' || savedTab === 'edital') {
                switchTab(savedTab);
            } else {
                switchTab('edital');
            }

            lucide.createIcons();
        });

        // ==========================================
        // TEMAS, COR DAS BORDAS & PAPEL DE PAREDE
        // ==========================================
        function hexToRgb(hex) {
            const clean = hex.replace('#', '');
            if (clean.length !== 6) return { r: 255, g: 255, b: 255 };
            return {
                r: parseInt(clean.substring(0, 2), 16),
                g: parseInt(clean.substring(2, 4), 16),
                b: parseInt(clean.substring(4, 6), 16)
            };
        }

        function interpolateHexColor(hex1, hex2, factor) {
            const c1 = hexToRgb(hex1);
            const c2 = hexToRgb(hex2);
            const r = Math.round(c1.r + factor * (c2.r - c1.r));
            const g = Math.round(c1.g + factor * (c2.g - c1.g));
            const b = Math.round(c1.b + factor * (c2.b - c1.b));
            return '#' + [r, g, b].map(x => x.toString(16).padStart(2, '0')).join('');
        }

        function handleBorderSliderChange(val) {
            const stops = [
                { p: 0, c: '#ffffff' },
                { p: 22, c: '#67e8f9' },
                { p: 44, c: '#3b82f6' },
                { p: 66, c: '#a855f7' },
                { p: 84, c: '#f472b6' },
                { p: 100, c: '#ff007f' }
            ];
            const num = Number(val);
            let start = stops[0];
            let end = stops[stops.length - 1];
            for (let i = 0; i < stops.length - 1; i++) {
                if (num >= stops[i].p && num <= stops[i + 1].p) {
                    start = stops[i];
                    end = stops[i + 1];
                    break;
                }
            }
            const factor = end.p === start.p ? 0 : (num - start.p) / (end.p - start.p);
            const hex = interpolateHexColor(start.c, end.c, factor);
            applyBorderColor(hex, false);
        }

        function applyBorderColor(hex, syncSlider = false) {
            const root = document.documentElement;
            const { r, g, b } = hexToRgb(hex);
            const isLight = root.classList.contains('theme-light');

            root.style.setProperty('--border-color', `rgba(${r}, ${g}, ${b}, ${isLight ? 0.32 : 0.18})`);
            root.style.setProperty('--border-color-strong', `rgba(${r}, ${g}, ${b}, ${isLight ? 0.50 : 0.34})`);
            root.style.setProperty('--border-glow', `rgba(${r}, ${g}, ${b}, ${isLight ? 0.18 : 0.14})`);

            const label = document.getElementById('border-color-hex-label');
            const picker = document.getElementById('border-color-picker');
            if (label) label.textContent = hex.toLowerCase();
            if (picker) picker.value = hex;

            if (syncSlider) {
                const slider = document.getElementById('border-color-slider');
                if (slider) {
                    const presetMap = { '#ffffff': 0, '#22d3ee': 22, '#3b82f6': 44, '#a855f7': 66, '#f472b6': 84, '#ff007f': 100 };
                    if (presetMap[hex.toLowerCase()] !== undefined) {
                        slider.value = presetMap[hex.toLowerCase()];
                    }
                }
            }

            localStorage.setItem(APP_BORDER_COLOR_KEY, hex);
        }

        function applySavedAppearance() {
            const theme = localStorage.getItem(APP_THEME_KEY) || 'dark';
            setAppTheme(theme, false);

            const savedBorder = localStorage.getItem(APP_BORDER_COLOR_KEY) || '#ff007f';
            applyBorderColor(savedBorder, true);

            const savedWallpaper = localStorage.getItem(APP_WALLPAPER_KEY);
            if (savedWallpaper) {
                setWallpaperImage(savedWallpaper, false);
            }
        }

        function setAppTheme(theme, notify = true) {
            const htmlEl = document.documentElement;
            htmlEl.classList.remove('dark', 'theme-light', 'theme-gray');

            if (theme === 'light') {
                htmlEl.classList.add('theme-light');
            } else if (theme === 'gray') {
                htmlEl.classList.add('theme-gray');
            } else {
                htmlEl.classList.add('dark');
                theme = 'dark';
            }

            localStorage.setItem(APP_THEME_KEY, theme);
            updateWallpaperOverlay(theme);

            const savedBorder = localStorage.getItem(APP_BORDER_COLOR_KEY) || '#ff007f';
            applyBorderColor(savedBorder, false);

            ['dark', 'light', 'gray'].forEach(t => {
                const btn = document.getElementById(`theme-btn-${t}`);
                if (btn) {
                    if (t === theme) {
                        btn.classList.add('ring-2', 'ring-cyan-400', 'scale-105');
                    } else {
                        btn.classList.remove('ring-2', 'ring-cyan-400', 'scale-105');
                    }
                }
            });

            if (simuladoChartInstance) {
                renderSimuladoChart();
            }

            if (notify) {
                const names = { dark: 'Escuro', light: 'Claro Branco', gray: 'Cinza' };
                showToast(`Tema alterado para ${names[theme]}!`);
            }
        }

        function updateWallpaperOverlay(theme) {
            const overlay = document.getElementById('global-wallpaper-overlay');
            const hasWp = Boolean(localStorage.getItem(APP_WALLPAPER_KEY));
            if (!overlay) return;

            if (!hasWp) {
                overlay.style.backgroundColor = 'transparent';
                return;
            }
            if (theme === 'light') {
                overlay.style.backgroundColor = 'rgba(244, 247, 251, 0.38)';
            } else if (theme === 'gray') {
                overlay.style.backgroundColor = 'rgba(24, 24, 27, 0.42)';
            } else {
                overlay.style.backgroundColor = 'rgba(10, 12, 16, 0.45)';
            }
        }

        function setWallpaperImage(src, notify = true) {
            const layer = document.getElementById('global-wallpaper-layer');
            if (!layer) return;
            layer.style.backgroundImage = `url("${src}")`;
            layer.classList.remove('opacity-0');
            layer.classList.add('opacity-100');
            document.body.style.backgroundImage = 'none';
            localStorage.setItem(APP_WALLPAPER_KEY, src);
            updateWallpaperOverlay(localStorage.getItem(APP_THEME_KEY) || 'dark');
            if (notify) showToast('Papel de parede aplicado em todas as abas!');
        }

        function handleWallpaperUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    setWallpaperImage(e.target.result, true);
                } catch (err) {
                    showToast('Imagem muito grande. Tente uma menor ou use um link.');
                }
            };
            reader.readAsDataURL(file);
        }

        function applyWallpaperUrl() {
            const url = document.getElementById('wallpaper-url-input').value.trim();
            if (!url) return;
            setWallpaperImage(normalizeUrl(url), true);
        }

        function removeWallpaper() {
            const layer = document.getElementById('global-wallpaper-layer');
            if (layer) {
                layer.style.backgroundImage = 'none';
                layer.classList.add('opacity-0');
            }
            localStorage.removeItem(APP_WALLPAPER_KEY);
            document.body.style.backgroundImage = '';
            updateWallpaperOverlay(localStorage.getItem(APP_THEME_KEY) || 'dark');
            showToast('Papel de parede removido.');
        }

        function openSettingsModal() {
            const modal = document.getElementById('settings-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();
        }

        function closeSettingsModal() {
            const modal = document.getElementById('settings-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // ==========================================
        // RELÓGIO DIGITAL & SAUDAÇÃO DINÂMICA
        // ==========================================
        function updateLiveClock() {
            const now = new Date();
            const timeEl = document.getElementById('live-clock-time');
            const dateEl = document.getElementById('live-clock-date');
            const homeClockEl = document.getElementById('home-widget-clock');
            const homeTopDateEl = document.getElementById('home-top-date');
            const homeGreetingEl = document.getElementById('home-greeting');

            const timeStr = now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            const dateStr = now.toLocaleDateString('pt-BR', { weekday: 'long', day: '2-digit', month: 'long', year: 'numeric' });

            if (timeEl) timeEl.textContent = timeStr;
            if (dateEl) dateEl.textContent = dateStr;
            if (homeClockEl) homeClockEl.textContent = now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
            if (homeTopDateEl) homeTopDateEl.textContent = dateStr;

            if (homeGreetingEl) {
                const h = now.getHours();
                const greet = h < 12 ? 'Bom dia' : (h < 18 ? 'Boa tarde' : 'Boa noite');
                homeGreetingEl.innerHTML = `<span>${greet}, Faça Acontecer</span> <span class="text-amber-400">✨</span>`;
            }

            updateCountdownDisplay();
        }

        // ==========================================
        // ALTERNÂNCIA ENTRE AS 3 ABAS
        // ==========================================
        function switchTab(tab) {
            const editalView = document.getElementById('tab-content-edital');
            const btnEdital = document.getElementById('tab-btn-edital');
            if (editalView) {
                editalView.classList.remove('hidden');
                editalView.classList.add('flex');
            }
            if (btnEdital) {
                btnEdital.className = 'tab-active-btn flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition-all bg-gradient-to-r from-emerald-400 to-cyan-500 text-slate-950 shadow-md';
            }
            renderEditalSections();
            try {
                localStorage.setItem(ACTIVE_TAB_KEY, 'edital');
            } catch (e) {}
            lucide.createIcons();
        }

        // ==========================================
        // MÓDULO COMPLETO DA ABA INICIAL
        // ==========================================
        function initHomeDashboard() {
            loadCountdownConfig();
            loadHabits();
            loadQuickNotes();
            loadSimuladoData();
            initFocusTimerPresets();
            fetchWeatherData();
            refreshHomeDashboard();
        }

        function refreshHomeDashboard() {
            renderHomeMiniCalendar();
            renderHomeScheduleFromEdital();
            renderHomeTodaysTasks();
            renderHabitsTable();
            renderProductivityStats();
            renderSimuladoChart();
        }

        // 1. Mini Calendário
        function changeHomeMonth(delta) {
            homeViewMonth += delta;
            if (homeViewMonth > 11) {
                homeViewMonth = 0;
                homeViewYear++;
            } else if (homeViewMonth < 0) {
                homeViewMonth = 11;
                homeViewYear--;
            }
            renderHomeMiniCalendar();
        }

        function openDayFromHomeCalendar(ymd) {
            switchTab('calendar');
            openDayBoard(ymd);
        }

        function renderHomeMiniCalendar() {
            const grid = document.getElementById('home-calendar-grid');
            const titleEl = document.getElementById('home-cal-month');
            if (!grid || !titleEl) return;

            const monthDate = new Date(homeViewYear, homeViewMonth, 1);
            titleEl.textContent = monthDate.toLocaleDateString('pt-BR', { month: 'long', year: 'numeric' });

            const todayYmd = getLocalDateStr(0);
            const firstWeekday = new Date(homeViewYear, homeViewMonth, 1).getDay();
            const daysInMonth = new Date(homeViewYear, homeViewMonth + 1, 0).getDate();
            const daysInPrevMonth = new Date(homeViewYear, homeViewMonth, 0).getDate();
            const totalCells = Math.ceil((firstWeekday + daysInMonth) / 7) * 7;

            let html = '';
            for (let i = 0; i < totalCells; i++) {
                let cellDate;
                let isCurrentMonth = true;

                if (i < firstWeekday) {
                    cellDate = new Date(homeViewYear, homeViewMonth - 1, daysInPrevMonth - (firstWeekday - 1 - i));
                    isCurrentMonth = false;
                } else if (i >= firstWeekday + daysInMonth) {
                    cellDate = new Date(homeViewYear, homeViewMonth + 1, i - (firstWeekday + daysInMonth) + 1);
                    isCurrentMonth = false;
                } else {
                    cellDate = new Date(homeViewYear, homeViewMonth, i - firstWeekday + 1);
                }

                const cellYmd = formatYMD(cellDate);
                const dayNum = cellDate.getDate();
                const isToday = cellYmd === todayYmd;
                const dayTasks = tasks.filter(t => isTaskVisibleOnDate(t, cellYmd) && !t.completed);
                const hasPostit = dayTasks.length > 0;

                let btnClass = 'relative h-8 rounded-lg text-xs font-bold flex flex-col items-center justify-center transition-all hover:scale-105 ';
                if (isToday) {
                    btnClass += 'bg-cyan-500 text-slate-950 shadow-md shadow-cyan-500/30';
                } else if (!isCurrentMonth) {
                    btnClass += 'text-slate-500 opacity-40 hover:opacity-80';
                } else {
                    btnClass += 'text-slate-200 hover:bg-slate-800/70';
                }

                html += `
                    <button type="button" onclick="openDayFromHomeCalendar('${cellYmd}')"
                        title="${hasPostit ? dayTasks.length + ' post-it(s) neste dia' : 'Abrir dia no calendário'}"
                        class="${btnClass}">
                        <span>${dayNum}</span>
                        ${hasPostit ? `<span class="w-1.5 h-1.5 rounded-full ${isToday ? 'bg-slate-950' : 'bg-amber-400'} -mt-0.5"></span>` : ''}
                    </button>
                `;
            }

            grid.innerHTML = html;
        }

        // 2. Estudo & Revisões do Dia
        function navigateToEditalItem(sectionId, rowId) {
            const sec = editalSections.find(s => s.id === sectionId);
            if (sec) {
                sec.expanded = true;
                saveEditalSections();
            }
            switchTab('edital');
            setTimeout(() => {
                const el = document.getElementById(`edital-row-${rowId}`);
                if (el) {
                    el.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    el.classList.add('ring-2', 'ring-cyan-400', 'bg-cyan-500/10');
                    setTimeout(() => el.classList.remove('ring-2', 'ring-cyan-400', 'bg-cyan-500/10'), 2200);
                }
            }, 120);
        }

        function renderHomeScheduleFromEdital() {
            const container = document.getElementById('home-schedule-list');
            if (!container) return;

            const now = new Date();
            const todayDDMM = `${String(now.getDate()).padStart(2, '0')}/${String(now.getMonth() + 1).padStart(2, '0')}`;
            const items = [];

            editalSections.forEach(sec => {
                (sec.rows || []).forEach(row => {
                    ['disc1', 'disc2'].forEach(slotKey => {
                        const slot = row[slotKey];
                        if (!slot || !slot.title || !slot.title.trim()) return;
                        const revState = evaluateSlotReviewState(slot);
                        if (revState.isDueToday) {
                            items.push({
                                type: 'review',
                                badge: 'Revisão Hoje',
                                badgeClass: 'bg-rose-500/20 text-rose-300 border-rose-500/40',
                                dotClass: 'bg-rose-500 animate-ping',
                                title: slot.title,
                                subtitle: `${sec.name} • Ciclo ${revState.diffDays} dias`,
                                sectionId: sec.id,
                                rowId: row.id
                            });
                        }
                    });
                });
            });

            editalSections.forEach(sec => {
                (sec.rows || []).forEach(row => {
                    if ((row.dateLabel || '').trim() === todayDDMM) {
                        ['disc1', 'disc2'].forEach(slotKey => {
                            const slot = row[slotKey];
                            if (!slot || !slot.title || !slot.title.trim()) return;
                            items.push({
                                type: 'today',
                                badge: slot.studied ? 'Estudado' : `Hoje (${todayDDMM})`,
                                badgeClass: slot.studied
                                    ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40'
                                    : 'bg-cyan-500/20 text-cyan-300 border-cyan-500/40',
                                dotClass: slot.studied ? 'bg-emerald-400' : 'bg-cyan-400',
                                title: slot.title,
                                subtitle: sec.name,
                                sectionId: sec.id,
                                rowId: row.id
                            });
                        });
                    }
                });
            });

            if (items.length === 0) {
                for (const sec of editalSections) {
                    for (const row of (sec.rows || [])) {
                        for (const slotKey of ['disc1', 'disc2']) {
                            const slot = row[slotKey];
                            if (slot && slot.title && slot.title.trim() && !slot.studied) {
                                items.push({
                                    type: 'next',
                                    badge: row.dateLabel ? `Data ${row.dateLabel}` : 'Próximo Tópico',
                                    badgeClass: 'bg-amber-500/20 text-amber-300 border-amber-500/40',
                                    dotClass: 'bg-amber-400',
                                    title: slot.title,
                                    subtitle: sec.name,
                                    sectionId: sec.id,
                                    rowId: row.id
                                });
                            }
                            if (items.length >= 10) break;
                        }
                        if (items.length >= 10) break;
                    }
                    if (items.length >= 10) break;
                }
            }

            if (items.length === 0) {
                container.innerHTML = `<div class="text-center py-8 text-xs text-slate-400">Nenhum tópico pendente encontrado no Cronograma & Edital.</div>`;
                return;
            }

            container.innerHTML = items.map(item => `
                <button type="button" onclick="navigateToEditalItem('${item.sectionId}', '${item.rowId}')"
                    class="w-full text-left p-2.5 rounded-xl bg-slate-950/45 hover:bg-slate-900/80 border border-slate-800/70 hover:border-cyan-400/50 transition-all flex items-start justify-between gap-2.5 group">
                    <div class="flex items-start gap-2.5 min-w-0">
                        <span class="w-2 h-2 rounded-full ${item.dotClass} mt-1.5 shrink-0"></span>
                        <div class="min-w-0">
                            <p class="text-xs font-bold text-slate-100 group-hover:text-cyan-300 truncate">${escapeHTML(item.title)}</p>
                            <p class="text-[11px] text-slate-400 truncate mt-0.5">${escapeHTML(item.subtitle)}</p>
                        </div>
                    </div>
                    <span class="text-[10px] font-bold px-2 py-0.5 rounded-full border shrink-0 ${item.badgeClass}">
                        ${escapeHTML(item.badge)}
                    </span>
                </button>
            `).join('');
        }

        // 3. Clima & Contagem Regressiva
        async function fetchWeatherData() {
            const tempEl = document.getElementById('weather-temp');
            const descEl = document.getElementById('weather-desc');
            const locEl = document.getElementById('weather-location');
            const humEl = document.getElementById('weather-humidity');
            const windEl = document.getElementById('weather-wind');
            const feelsEl = document.getElementById('weather-feels');

            const applyWeatherUI = (lat, lon, cityLabel) => {
                fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m`)
                    .then(r => r.json())
                    .then(data => {
                        const c = data.current;
                        if (!c) return;
                        if (tempEl) tempEl.textContent = `${Math.round(c.temperature_2m)}°C`;
                        if (humEl) humEl.textContent = `${c.relative_humidity_2m}%`;
                        if (windEl) windEl.textContent = `${Math.round(c.wind_speed_10m)} km/h`;
                        if (feelsEl) feelsEl.textContent = `${Math.round(c.apparent_temperature)}°C`;

                        const codeMap = {
                            0: 'Céu Limpo',
                            1: 'Predom. Limpo',
                            2: 'Parcialmente Nublado',
                            3: 'Nublado',
                            45: 'Neblina',
                            51: 'Chuvisco',
                            61: 'Chuva Leve',
                            63: 'Chuva Moderada',
                            80: 'Pancadas de Chuva',
                            95: 'Trovoada'
                        };
                        if (descEl) descEl.textContent = codeMap[c.weather_code] || 'Clima Local';
                        if (locEl) locEl.innerHTML = `<i data-lucide="map-pin" class="w-3.5 h-3.5 text-cyan-400"></i><span>${escapeHTML(cityLabel)}</span>`;
                        lucide.createIcons();
                    })
                    .catch(() => {
                        if (tempEl) tempEl.textContent = '26°C';
                        if (descEl) descEl.textContent = 'Parcialmente Nublado';
                    });
            };

            if ('geolocation' in navigator) {
                navigator.geolocation.getCurrentPosition(
                    (pos) => applyWeatherUI(pos.coords.latitude, pos.coords.longitude, 'Sua Localização'),
                    () => applyWeatherUI(-13.0303, -39.6047, 'Amargosa, BA')
                );
            } else {
                applyWeatherUI(-13.0303, -39.6047, 'Amargosa, BA');
            }
        }

        function loadCountdownConfig() {
            try {
                const saved = localStorage.getItem(HOME_COUNTDOWN_KEY);
                if (saved) {
                    countdownConfig = JSON.parse(saved);
                } else {
                    const defaultDate = new Date();
                    defaultDate.setMonth(defaultDate.getMonth() + 2);
                    defaultDate.setHours(8, 0, 0, 0);
                    countdownConfig = {
                        title: 'Dia da Prova',
                        targetISO: defaultDate.toISOString().slice(0, 16)
                    };
                    localStorage.setItem(HOME_COUNTDOWN_KEY, JSON.stringify(countdownConfig));
                }
            } catch (e) {}
            updateCountdownDisplay();
        }

        function updateCountdownDisplay() {
            const titleEl = document.getElementById('countdown-title-label');
            const badgeEl = document.getElementById('countdown-target-date-badge');
            const mEl = document.getElementById('cd-months');
            const dEl = document.getElementById('cd-days');
            const hEl = document.getElementById('cd-hours');
            if (!mEl || !dEl || !hEl) return;

            if (titleEl) {
                titleEl.innerHTML = `<i data-lucide="hourglass" class="w-3.5 h-3.5 text-amber-400"></i><span>${escapeHTML(countdownConfig.title || 'Dia da Prova')}</span>`;
            }

            if (!countdownConfig.targetISO) return;
            const target = new Date(countdownConfig.targetISO);
            const now = new Date();

            if (badgeEl) {
                badgeEl.textContent = target.toLocaleDateString('pt-BR', { day: '2-digit', month: '2-digit', year: 'numeric' });
            }

            let diffMs = Math.max(0, target.getTime() - now.getTime());
            const totalHours = Math.floor(diffMs / (1000 * 60 * 60));
            const totalDays = Math.floor(totalHours / 24);
            const months = Math.floor(totalDays / 30);
            const days = totalDays % 30;
            const hours = totalHours % 24;

            mEl.textContent = String(months).padStart(2, '0');
            dEl.textContent = String(days).padStart(2, '0');
            hEl.textContent = String(hours).padStart(2, '0');
        }

        function openCountdownModal() {
            document.getElementById('cd-input-title').value = countdownConfig.title || 'Dia da Prova';
            document.getElementById('cd-input-datetime').value = countdownConfig.targetISO || '';

            if (countdownConfig.targetISO) {
                const diffMs = Math.max(0, new Date(countdownConfig.targetISO).getTime() - Date.now());
                const totalHours = Math.floor(diffMs / (1000 * 60 * 60));
                const totalDays = Math.floor(totalHours / 24);
                document.getElementById('cd-input-months').value = Math.floor(totalDays / 30);
                document.getElementById('cd-input-days').value = totalDays % 30;
                document.getElementById('cd-input-hours').value = totalHours % 24;
            }

            const modal = document.getElementById('countdown-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();
        }

        function closeCountdownModal() {
            const modal = document.getElementById('countdown-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function applyManualCountdownDuration() {
            const months = parseInt(document.getElementById('cd-input-months').value, 10) || 0;
            const days = parseInt(document.getElementById('cd-input-days').value, 10) || 0;
            const hours = parseInt(document.getElementById('cd-input-hours').value, 10) || 0;

            const future = new Date();
            future.setDate(future.getDate() + (months * 30) + days);
            future.setHours(future.getHours() + hours);

            const tzOffset = future.getTimezoneOffset() * 60000;
            const localISOTime = new Date(future.getTime() - tzOffset).toISOString().slice(0, 16);
            document.getElementById('cd-input-datetime').value = localISOTime;
            showToast('Tempo calculado! Clique em "Salvar Data" para confirmar.');
        }

        function saveCountdownConfig(e) {
            e.preventDefault();
            const title = document.getElementById('cd-input-title').value.trim() || 'Dia da Prova';
            const dt = document.getElementById('cd-input-datetime').value;
            if (!dt) return;

            countdownConfig = { title, targetISO: dt };
            localStorage.setItem(HOME_COUNTDOWN_KEY, JSON.stringify(countdownConfig));
            updateCountdownDisplay();
            closeCountdownModal();
            showToast('Contagem regressiva atualizada!');
        }

        // 4. Tempo de Foco
        function initFocusTimerPresets() {
            const savedMins = parseInt(localStorage.getItem(HOME_FOCUS_KEY), 10) || 40;
            focusTotalSeconds = savedMins * 60;
            focusRemainingSeconds = focusTotalSeconds;
            renderFocusQuickPresets(savedMins);
            updateFocusTimerUI();
        }

        function renderFocusQuickPresets(activeMins) {
            const container = document.getElementById('focus-quick-presets');
            if (!container) return;
            const presets = [
                { label: '40 min', mins: 40 },
                { label: '50 min', mins: 50 },
                { label: '2 horas', mins: 120 }
            ];
            container.innerHTML = presets.map(p => `
                <button type="button" onclick="selectFocusMinutes(${p.mins})"
                    class="py-1.5 rounded-lg text-[11px] font-bold border transition-all ${activeMins === p.mins
                        ? 'bg-cyan-500/25 border-cyan-400 text-cyan-300'
                        : 'bg-slate-950/50 border-slate-800/80 text-slate-400 hover:text-white'}">
                    ${p.label}
                </button>
            `).join('');
        }

        function selectFocusMinutes(mins) {
            if (isFocusRunning) {
                clearInterval(focusInterval);
                isFocusRunning = false;
            }
            focusTotalSeconds = mins * 60;
            focusRemainingSeconds = focusTotalSeconds;
            localStorage.setItem(HOME_FOCUS_KEY, String(mins));
            renderFocusQuickPresets(mins);
            updateFocusTimerUI();
            closeFocusPresetsModal();
            showToast(`Tempo ajustado para ${mins >= 60 ? (mins / 60) + 'h' : mins + ' min'}.`);
        }

        function applyCustomFocusTime(e) {
            e.preventDefault();
            const h = parseInt(document.getElementById('custom-focus-hours').value, 10) || 0;
            const m = parseInt(document.getElementById('custom-focus-mins').value, 10) || 0;
            const totalMins = (h * 60) + m;
            if (totalMins <= 0) return;
            selectFocusMinutes(totalMins);
        }

        function toggleFocusTimer() {
            if (isFocusRunning) {
                clearInterval(focusInterval);
                isFocusRunning = false;
                updateFocusTimerUI();
            } else {
                if (focusRemainingSeconds <= 0) {
                    focusRemainingSeconds = focusTotalSeconds;
                }
                isFocusRunning = true;
                updateFocusTimerUI();
                focusInterval = setInterval(() => {
                    if (focusRemainingSeconds > 0) {
                        focusRemainingSeconds--;
                        updateFocusTimerUI();
                    } else {
                        clearInterval(focusInterval);
                        isFocusRunning = false;
                        updateFocusTimerUI();
                        showToast('Tempo do simulado finalizado!');
                    }
                }, 1000);
            }
        }

        function resetFocusTimer() {
            clearInterval(focusInterval);
            isFocusRunning = false;
            focusRemainingSeconds = focusTotalSeconds;
            updateFocusTimerUI();
            showToast('Cronômetro zerado.');
        }

        function updateFocusTimerUI() {
            const displayEl = document.getElementById('focus-timer-display');
            const statusEl = document.getElementById('focus-timer-status');
            const ringEl = document.getElementById('focus-progress-ring');
            const btnText = document.getElementById('focus-play-text');
            const btnIcon = document.getElementById('focus-play-icon');
            const btnEl = document.getElementById('focus-start-stop-btn');

            if (displayEl) {
                const hrs = Math.floor(focusRemainingSeconds / 3600);
                const mins = Math.floor((focusRemainingSeconds % 3600) / 60);
                const secs = focusRemainingSeconds % 60;
                displayEl.textContent = hrs > 0
                    ? `${String(hrs).padStart(2, '0')}:${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`
                    : `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
            }

            if (ringEl && focusTotalSeconds > 0) {
                const circumference = 326.72;
                const progress = focusRemainingSeconds / focusTotalSeconds;
                ringEl.style.strokeDashoffset = circumference * (1 - progress);
            }

            if (btnText && btnIcon && btnEl) {
                if (isFocusRunning) {
                    btnText.textContent = 'Parar';
                    btnIcon.setAttribute('data-lucide', 'pause');
                    btnEl.classList.remove('from-cyan-500', 'to-blue-600');
                    btnEl.classList.add('from-amber-400', 'to-orange-500');
                    if (statusEl) statusEl.textContent = 'Simulado em andamento...';
                } else {
                    btnText.textContent = 'Iniciar';
                    btnIcon.setAttribute('data-lucide', 'play');
                    btnEl.classList.remove('from-amber-400', 'to-orange-500');
                    btnEl.classList.add('from-cyan-500', 'to-blue-600');
                    if (statusEl) statusEl.textContent = 'Tempo de Simulado';
                }
                lucide.createIcons();
            }
        }

        function openFocusPresetsModal() {
            const modal = document.getElementById('focus-presets-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();
        }

        function closeFocusPresetsModal() {
            const modal = document.getElementById('focus-presets-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // 5. Tarefas de Hoje
        function renderHomeTodaysTasks() {
            const container = document.getElementById('home-todays-tasks-list');
            if (!container) return;

            const todayYmd = getLocalDateStr(0);
            const todaysSpecificPostits = tasks.filter(t => t.date === todayYmd);

            if (todaysSpecificPostits.length === 0) {
                container.innerHTML = `<div class="text-center py-8 text-xs text-slate-400">Nenhum post-it específico criado para hoje.</div>`;
                return;
            }

            container.innerHTML = todaysSpecificPostits.map(t => {
                const colorObj = POSTIT_COLORS.find(c => c.id === t.color) || POSTIT_COLORS[0];
                return `
                    <div class="flex items-center justify-between gap-2.5 p-2.5 rounded-xl bg-slate-950/45 border border-slate-800/70 transition-all">
                        <button type="button" onclick="toggleTaskFromHome('${t.id}')"
                            class="flex items-center gap-2.5 min-w-0 flex-1 text-left">
                            <span class="w-5 h-5 rounded-md flex items-center justify-center shrink-0 transition-colors ${t.completed
                                ? 'bg-cyan-500 text-slate-950'
                                : 'border border-slate-600 hover:border-cyan-400'}">
                                ${t.completed ? '<i data-lucide="check" class="w-3.5 h-3.5 stroke-[3]"></i>' : ''}
                            </span>
                            <span class="text-xs font-medium truncate ${t.completed ? 'line-through text-slate-500' : 'text-slate-100'}">
                                ${escapeHTML(t.title)}
                            </span>
                        </button>
                        <span class="w-2.5 h-2.5 rounded-full shrink-0" style="background-color: ${colorObj.swatch};"></span>
                    </div>
                `;
            }).join('');
            lucide.createIcons();
        }

        function toggleTaskFromHome(id) {
            const task = tasks.find(t => t.id === id);
            if (!task) return;
            task.completed = !task.completed;
            saveTasks();
            renderHomeTodaysTasks();
            renderHomeMiniCalendar();
            showToast(task.completed ? 'Tarefa concluída!' : 'Tarefa reaberta.');
        }

        // 6. Rastreador de Hábitos
        function loadHabits() {
            try {
                const saved = localStorage.getItem(HOME_HABITS_KEY);
                if (saved) {
                    habitsData = JSON.parse(saved);
                } else {
                    habitsData = [
                        { id: 'hab-1', name: 'Meditação', days: [false, false, false, false, false, false, false] },
                        { id: 'hab-2', name: 'Drill Jiu-Jitsu', days: [false, false, false, false, false, false, false] },
                        { id: 'hab-3', name: 'Reflexão', days: [false, false, false, false, false, false, false] },
                        { id: 'hab-4', name: 'Atividades domésticas', days: [false, false, false, false, false, false, false] },
                        { id: 'hab-5', name: 'Assistir anime', days: [false, false, false, false, false, false, false] }
                    ];
                    saveHabits();
                }
            } catch (e) {
                habitsData = [];
            }
        }

        function saveHabits() {
            localStorage.setItem(HOME_HABITS_KEY, JSON.stringify(habitsData));
        }

        function toggleHabitDay(habitId, dayIndex) {
            const hab = habitsData.find(h => h.id === habitId);
            if (!hab) return;
            hab.days[dayIndex] = !hab.days[dayIndex];
            saveHabits();
            renderHabitsTable();
        }

        function renderHabitsTable() {
            const tbody = document.getElementById('habit-tracker-body');
            if (!tbody) return;

            tbody.innerHTML = habitsData.map(h => `
                <tr>
                    <td class="py-2 pr-2 font-semibold text-slate-200 truncate max-w-[130px]" title="${escapeHTML(h.name)}">
                        ${escapeHTML(h.name)}
                    </td>
                    ${h.days.map((done, idx) => `
                        <td class="py-2 text-center">
                            <button type="button" onclick="toggleHabitDay('${h.id}', ${idx})"
                                class="w-5 h-5 rounded-full mx-auto flex items-center justify-center transition-all ${done
                                    ? 'bg-cyan-400 text-slate-950 shadow-sm shadow-cyan-400/40 scale-110'
                                    : 'bg-slate-800/80 hover:bg-slate-700 border border-slate-700/70'}">
                                ${done ? '<i data-lucide="check" class="w-3 h-3 stroke-[3]"></i>' : ''}
                            </button>
                        </td>
                    `).join('')}
                </tr>
            `).join('');
            lucide.createIcons();
        }

        function openHabitsEditorModal() {
            renderHabitsEditorList();
            const modal = document.getElementById('habits-editor-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();
        }

        function closeHabitsEditorModal() {
            const modal = document.getElementById('habits-editor-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            renderHabitsTable();
        }

        function renderHabitsEditorList() {
            const container = document.getElementById('habits-editor-list');
            if (!container) return;
            container.innerHTML = habitsData.map(h => `
                <div class="flex items-center gap-2">
                    <input type="text" value="${escapeHTML(h.name)}"
                        oninput="updateHabitName('${h.id}', this.value)"
                        class="flex-1 border rounded-xl px-3 py-2 text-xs sm:text-sm focus:outline-none">
                    <button type="button" onclick="deleteHabitTopic('${h.id}')" title="Remover hábito"
                        class="p-2 rounded-xl text-slate-400 hover:text-rose-400 hover:bg-slate-800/60">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function updateHabitName(id, value) {
            const hab = habitsData.find(h => h.id === id);
            if (!hab) return;
            hab.name = value;
            saveHabits();
        }

        function addNewHabitTopic() {
            habitsData.push({
                id: 'hab-' + Date.now(),
                name: 'Novo Hábito',
                days: [false, false, false, false, false, false, false]
            });
            saveHabits();
            renderHabitsEditorList();
        }

        function deleteHabitTopic(id) {
            habitsData = habitsData.filter(h => h.id !== id);
            saveHabits();
            renderHabitsEditorList();
        }

        // 7. Produtividade & Ofensiva
        function recordStudyActivityToday() {
            try {
                const today = getLocalDateStr(0);
                const saved = JSON.parse(localStorage.getItem(STUDY_LOG_DATES_KEY) || '[]');
                if (!saved.includes(today)) {
                    saved.push(today);
                    localStorage.setItem(STUDY_LOG_DATES_KEY, JSON.stringify(saved));
                }
            } catch (e) {}
        }

        function renderProductivityStats() {
            let totalTopics = 0;
            let studiedTopics = 0;
            let reviewedTopics = 0;
            const activeDatesSet = new Set();

            try {
                const logged = JSON.parse(localStorage.getItem(STUDY_LOG_DATES_KEY) || '[]');
                logged.forEach(d => activeDatesSet.add(d));
            } catch (e) {}

            editalSections.forEach(sec => {
                (sec.rows || []).forEach(row => {
                    ['disc1', 'disc2'].forEach(slotKey => {
                        const slot = row[slotKey];
                        if (!slot || !slot.title || !slot.title.trim()) return;
                        totalTopics++;
                        if (slot.studied) {
                            studiedTopics++;
                            if (slot.studiedDate) activeDatesSet.add(slot.studiedDate);
                        }
                        if ((slot.completedBoxes || 0) > 0 || (slot.cyclesCount || 0) > 0) {
                            reviewedTopics++;
                        }
                    });
                });
            });

            const pendingTopics = Math.max(0, totalTopics - studiedTopics);
            const pctStudied = totalTopics > 0 ? Math.round((studiedTopics / totalTopics) * 100) : 0;
            const pctReviewed = totalTopics > 0 ? Math.round((reviewedTopics / totalTopics) * 100) : 0;
            const pctPending = totalTopics > 0 ? Math.round((pendingTopics / totalTopics) * 100) : 0;

            const sLabel = document.getElementById('stat-studied-label');
            const rLabel = document.getElementById('stat-reviewed-label');
            const pLabel = document.getElementById('stat-pending-label');
            if (sLabel) sLabel.textContent = `${studiedTopics} (${pctStudied}%)`;
            if (rLabel) rLabel.textContent = `${reviewedTopics} (${pctReviewed}%)`;
            if (pLabel) pLabel.textContent = `${pendingTopics} (${pctPending}%)`;

            const bStudied = document.getElementById('bar-studied');
            const bReviewed = document.getElementById('bar-reviewed');
            const bPending = document.getElementById('bar-pending');
            if (bStudied) bStudied.style.width = `${pctStudied}%`;
            if (bReviewed) bReviewed.style.width = `${pctReviewed}%`;
            if (bPending) bPending.style.width = `${pctPending}%`;

            let streak = 0;
            let checkOffset = activeDatesSet.has(getLocalDateStr(0)) ? 0 : -1;
            while (activeDatesSet.has(getLocalDateStr(checkOffset))) {
                streak++;
                checkOffset--;
            }

            const sortedDates = Array.from(activeDatesSet).sort();
            const activeDaysCount = sortedDates.length;
            let totalSpanDays = activeDaysCount;
            if (sortedDates.length > 0) {
                totalSpanDays = Math.max(activeDaysCount, diffInDays(sortedDates[0], getLocalDateStr(0)) + 1);
            }
            const idleDaysCount = Math.max(0, totalSpanDays - activeDaysCount);

            const streakBadge = document.getElementById('streak-badge');
            const streakEl = document.getElementById('stat-streak-days');
            const activeEl = document.getElementById('stat-active-days');
            const idleEl = document.getElementById('stat-idle-days');

            if (streakBadge) streakBadge.textContent = `🔥 ${streak} ${streak === 1 ? 'dia seguido' : 'dias seguidos'}`;
            if (streakEl) streakEl.textContent = `${streak}d`;
            if (activeEl) activeEl.textContent = `${activeDaysCount}d`;
            if (idleEl) idleEl.textContent = `${idleDaysCount}d`;
        }

        // 8. Anotações Rápidas
        function loadQuickNotes() {
            const el = document.getElementById('home-quick-notes');
            if (!el) return;
            el.value = localStorage.getItem(HOME_NOTES_KEY) || '';
        }

        function saveQuickNotes(val) {
            localStorage.setItem(HOME_NOTES_KEY, val);
        }

        // ==========================================
        // 9. ESTATÍSTICAS DE SIMULADO + GERADORES DE PROMPT
        // ==========================================
        function loadSimuladoData() {
            try {
                const saved = localStorage.getItem(SIMULADO_STORAGE_KEY);
                if (saved) {
                    simuladoData = JSON.parse(saved);
                } else {
                    simuladoData = [
                        { id: 'sim-1', name: 'Português', hits: 14, misses: 6 },
                        { id: 'sim-2', name: 'Matemática', hits: 11, misses: 4 },
                        { id: 'sim-3', name: 'Conhec. Específicos', hits: 18, misses: 2 },
                        { id: 'sim-4', name: 'Informática', hits: 8, misses: 2 }
                    ];
                    saveSimuladoData();
                }
            } catch (e) {
                simuladoData = [];
            }
        }

        function saveSimuladoData() {
            try {
                localStorage.setItem(SIMULADO_STORAGE_KEY, JSON.stringify(simuladoData));
            } catch (e) {
                showToast('Não foi possível salvar os dados do simulado.');
            }
        }

        function renderSimuladoChart() {
            const canvas = document.getElementById('simuladoChart');
            if (!canvas) return;

            const totalHits = simuladoData.reduce((acc, s) => acc + (Number(s.hits) || 0), 0);
            const totalMisses = simuladoData.reduce((acc, s) => acc + (Number(s.misses) || 0), 0);
            const totalQ = totalHits + totalMisses;
            const accuracy = totalQ > 0 ? Math.round((totalHits / totalQ) * 100) : 0;

            const hitsEl = document.getElementById('simulado-total-hits');
            const missesEl = document.getElementById('simulado-total-misses');
            const accEl = document.getElementById('simulado-accuracy');
            if (hitsEl) hitsEl.textContent = totalHits;
            if (missesEl) missesEl.textContent = totalMisses;
            if (accEl) accEl.textContent = `${accuracy}%`;

            const isLight = document.documentElement.classList.contains('theme-light');
            const labelColor = isLight ? '#334155' : '#cbd5e1';
            const gridColor = isLight ? 'rgba(15, 23, 42, 0.08)' : 'rgba(148, 163, 184, 0.14)';

            const labels = simuladoData.map(s => (s.name || 'Matéria').length > 14 ? (s.name || '').slice(0, 13) + '…' : (s.name || 'Matéria'));
            const hitsData = simuladoData.map(s => Number(s.hits) || 0);
            const missesData = simuladoData.map(s => Number(s.misses) || 0);

            if (simuladoChartInstance) {
                simuladoChartInstance.destroy();
            }

            simuladoChartInstance = new Chart(canvas, {
                type: 'bar',
                data: {
                    labels: labels.length ? labels : ['Sem dados'],
                    datasets: [
                        {
                            label: 'Acertos',
                            data: hitsData.length ? hitsData : [0],
                            backgroundColor: 'rgba(16, 185, 129, 0.85)',
                            borderColor: '#10b981',
                            borderWidth: 1,
                            borderRadius: 6
                        },
                        {
                            label: 'Erros',
                            data: missesData.length ? missesData : [0],
                            backgroundColor: 'rgba(244, 63, 94, 0.82)',
                            borderColor: '#f43f5e',
                            borderWidth: 1,
                            borderRadius: 6
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'top',
                            labels: {
                                color: labelColor,
                                boxWidth: 10,
                                font: { size: 11, weight: 'bold' }
                            }
                        }
                    },
                    scales: {
                        x: {
                            ticks: { color: labelColor, font: { size: 10 } },
                            grid: { display: false }
                        },
                        y: {
                            beginAtZero: true,
                            ticks: { color: labelColor, stepSize: 1, font: { size: 10 } },
                            grid: { color: gridColor }
                        }
                    }
                }
            });
        }

        function openSimuladoModal(autoAddNew = false) {
            renderSimuladoEditorRows();
            const area = document.getElementById('simulado-editor-area');
            if (area) area.classList.remove('hidden');

            const modal = document.getElementById('simulado-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();

            if (autoAddNew) {
                addSimuladoSubjectRow();
            }
        }

        function closeSimuladoModal() {
            const modal = document.getElementById('simulado-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function renderSimuladoEditorRows() {
            const container = document.getElementById('simulado-subjects-list');
            if (!container) return;

            if (simuladoData.length === 0) {
                container.innerHTML = `<div class="text-center py-6 text-xs text-slate-400 border border-dashed border-slate-700/60 rounded-xl">Nenhuma matéria cadastrada. Clique em "+ Nova Matéria / Área" acima.</div>`;
                return;
            }

            container.innerHTML = simuladoData.map(item => `
                <div class="p-3 rounded-xl bg-slate-950/45 border border-slate-800/70 space-y-2.5">
                    <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center">
                        <div class="sm:col-span-5">
                            <span class="sm:hidden text-[10px] text-slate-400 block mb-0.5">Nome da Matéria</span>
                            <input type="text" value="${escapeHTML(item.name || '')}"
                                oninput="updateSimuladoField('${item.id}', 'name', this.value)"
                                placeholder="Ex: Matemática, Português, Informática..."
                                class="w-full border rounded-lg px-3 py-1.5 text-xs sm:text-sm font-semibold focus:outline-none">
                        </div>
                        <div class="grid grid-cols-2 sm:col-span-6 gap-2">
                            <div>
                                <span class="sm:hidden text-[10px] text-emerald-400 block mb-0.5">Acertos (Total)</span>
                                <input type="number" min="0" value="${Number(item.hits) || 0}"
                                    oninput="updateSimuladoField('${item.id}', 'hits', this.value)"
                                    title="Total acumulado de acertos"
                                    class="w-full border rounded-lg px-2 py-1.5 text-xs sm:text-sm text-center font-bold text-emerald-400 focus:outline-none">
                            </div>
                            <div>
                                <span class="sm:hidden text-[10px] text-rose-400 block mb-0.5">Erros (Total)</span>
                                <input type="number" min="0" value="${Number(item.misses) || 0}"
                                    oninput="updateSimuladoField('${item.id}', 'misses', this.value)"
                                    title="Total acumulado de erros"
                                    class="w-full border rounded-lg px-2 py-1.5 text-xs sm:text-sm text-center font-bold text-rose-400 focus:outline-none">
                            </div>
                        </div>
                        <div class="sm:col-span-1 flex justify-end">
                            <button type="button" onclick="deleteSimuladoSubject('${item.id}')" title="Remover matéria"
                                class="p-2 rounded-lg text-slate-400 hover:text-rose-400 hover:bg-slate-800/60 transition-colors">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <div class="pt-2 border-t border-slate-700/40 flex flex-wrap sm:flex-nowrap items-center gap-2">
                        <span class="text-[10px] font-bold uppercase tracking-wider text-cyan-400 shrink-0 w-full sm:w-auto">
                            Somar novo simulado:
                        </span>
                        <div class="flex-1 min-w-[110px]">
                            <input type="number" min="0" id="new-hits-${item.id}" placeholder="+ Novos Acertos"
                                class="w-full border rounded-lg px-2.5 py-1.5 text-xs text-center font-semibold text-emerald-300 focus:outline-none">
                        </div>
                        <div class="flex-1 min-w-[110px]">
                            <input type="number" min="0" id="new-misses-${item.id}" placeholder="+ Novos Erros"
                                class="w-full border rounded-lg px-2.5 py-1.5 text-xs text-center font-semibold text-rose-300 focus:outline-none">
                        </div>
                        <button type="button" onclick="addNewSimuladoScores('${item.id}')"
                            class="inline-flex items-center justify-center gap-1 px-3.5 py-1.5 rounded-lg text-xs font-bold bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 shadow-sm transition-all active:scale-95 shrink-0 w-full sm:w-auto">
                            <i data-lucide="plus" class="w-3.5 h-3.5 stroke-[2.8]"></i>
                            <span>Adicionar</span>
                        </button>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function addNewSimuladoScores(id) {
            const item = simuladoData.find(s => s.id === id);
            if (!item) return;

            const hitsInput = document.getElementById(`new-hits-${id}`);
            const missesInput = document.getElementById(`new-misses-${id}`);

            const addHits = Math.max(0, parseInt(hitsInput?.value, 10) || 0);
            const addMisses = Math.max(0, parseInt(missesInput?.value, 10) || 0);

            if (addHits === 0 && addMisses === 0) {
                showToast('Informe ao menos 1 acerto ou erro novo para somar.');
                return;
            }

            item.hits = (Number(item.hits) || 0) + addHits;
            item.misses = (Number(item.misses) || 0) + addMisses;

            if (hitsInput) hitsInput.value = '';
            if (missesInput) missesInput.value = '';

            saveSimuladoData();
            renderSimuladoEditorRows();
            renderSimuladoChart();
            showToast(`${item.name || 'Matéria'}: +${addHits} acertos e +${addMisses} erros somados!`);
        }

        function updateSimuladoField(id, field, value) {
            const item = simuladoData.find(s => s.id === id);
            if (!item) return;
            if (field === 'hits' || field === 'misses') {
                item[field] = Math.max(0, parseInt(value, 10) || 0);
            } else {
                item[field] = value;
            }
        }

        function addSimuladoSubjectRow() {
            simuladoData.push({
                id: 'sim-' + Date.now(),
                name: '',
                hits: 0,
                misses: 0
            });
            renderSimuladoEditorRows();
        }

        function deleteSimuladoSubject(id) {
            simuladoData = simuladoData.filter(s => s.id !== id);
            renderSimuladoEditorRows();
        }

        function saveAndApplySimulado() {
            simuladoData = simuladoData.map(s => ({
                ...s,
                name: (s.name || '').trim() || 'Matéria',
                hits: Math.max(0, parseInt(s.hits, 10) || 0),
                misses: Math.max(0, parseInt(s.misses, 10) || 0)
            }));
            saveSimuladoData();
            renderSimuladoChart();
            closeSimuladoModal();
            showToast('Gráfico de Simulado atualizado!');
        }

        // ==========================================
        // GERADORES DE SIMULADO BASEADOS NAS ESTRELAS DO CRONOGRAMA & EDITAL
        // (ANALISA APENAS CONTEÚDOS MARCADOS COMO FINALIZADOS / ESTUDADOS)
        // ==========================================
        function collectAllEditalContentsByStars() {
            const grouped = { 3: [], 2: [], 1: [], 0: [] };
            editalSections.forEach(sec => {
                (sec.rows || []).forEach(row => {
                    ['disc1', 'disc2'].forEach(slotKey => {
                        const slot = row[slotKey];
                        if (!slot || !slot.title || !slot.title.trim()) return;
                        if (!slot.studied) return; // Apenas marcados como finalizados no checklist
                        const starVal = [1, 2, 3].includes(Number(slot.stars)) ? Number(slot.stars) : 0;
                        grouped[starVal].push({
                            title: slot.title.trim(),
                            section: sec.name,
                            stars: starVal
                        });
                    });
                });
            });
            return grouped;
        }

        function openSimuladoGeneratorDialog(mode) {
            currentGeneratorMode = mode;
            const modal = document.getElementById('simulado-generator-modal');
            const titleEl = document.getElementById('generator-modal-title');
            const descEl = document.getElementById('gen-mode-description');
            const outEl = document.getElementById('gen-prompt-output');
            const countBadge = document.getElementById('gen-matched-count');

            if (mode === 'weighted') {
                titleEl.innerHTML = `<i data-lucide="sliders-horizontal" class="w-5 h-5 text-pink-400"></i><span>Gerador de Simulado (Divisão 40% / 30% / 20% / 10%)</span>`;
                descEl.textContent = 'Aplica 40% (3★), 30% (2★), 20% (1★) e 10% (sem ★) APENAS nos conteúdos marcados como finalizados/estudados no checklist. Clique em "Gerar".';
                document.getElementById('gen-star-3').checked = true;
                document.getElementById('gen-star-2').checked = true;
                document.getElementById('gen-star-1').checked = true;
                document.getElementById('gen-star-0').checked = true;
            } else {
                titleEl.innerHTML = `<i data-lucide="sparkles" class="w-5 h-5 text-amber-400"></i><span>Gerador de Simulado (Seleção por Estrelas)</span>`;
                descEl.textContent = 'Lista APENAS os conteúdos marcados como finalizados/estudados no checklist com as estrelas selecionadas. Clique em "Gerar" para analisar.';
                document.getElementById('gen-star-3').checked = true;
                document.getElementById('gen-star-2').checked = false;
                document.getElementById('gen-star-1').checked = false;
                document.getElementById('gen-star-0').checked = false;
            }

            if (outEl) outEl.value = '';
            if (countBadge) countBadge.textContent = 'Aguardando clique em Gerar';

            modal.classList.remove('hidden');
            modal.classList.add('flex');
            lucide.createIcons();
        }

        function closeSimuladoGeneratorDialog() {
            const modal = document.getElementById('simulado-generator-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function triggerGenerateSimuladoPrompt() {
            const totalMatched = buildSimuladoPromptText();
            showToast(`Análise concluída: ${totalMatched} ${totalMatched === 1 ? 'conteúdo finalizado analisado' : 'conteúdos finalizados analisados'}!`);
        }

        function buildSimuladoPromptText() {
            const qCount = Math.max(1, parseInt(document.getElementById('gen-question-count')?.value, 10) || 20);
            const sel3 = Boolean(document.getElementById('gen-star-3')?.checked);
            const sel2 = Boolean(document.getElementById('gen-star-2')?.checked);
            const sel1 = Boolean(document.getElementById('gen-star-1')?.checked);
            const sel0 = Boolean(document.getElementById('gen-star-0')?.checked);

            const grouped = collectAllEditalContentsByStars();
            const selectedStars = [];
            if (sel3) selectedStars.push(3);
            if (sel2) selectedStars.push(2);
            if (sel1) selectedStars.push(1);
            if (sel0) selectedStars.push(0);

            const matchedItems = [];
            selectedStars.forEach(st => {
                (grouped[st] || []).forEach(item => matchedItems.push(item));
            });

            const countBadge = document.getElementById('gen-matched-count');
            if (countBadge) {
                countBadge.textContent = `${matchedItems.length} ${matchedItems.length === 1 ? 'conteúdo finalizado encontrado' : 'conteúdos finalizados encontrados'}`;
            }

            const starLabel = (st) => {
                if (st === 3) return '3 estrelas (Dourado - Alta dificuldade/dúvida)';
                if (st === 2) return '2 estrelas (Vermelho - Exige cuidado/erro questões)';
                if (st === 1) return '1 estrela (Laranja - Conhecido/menor prioridade)';
                return 'Nenhuma estrela (Sem estrela)';
            };

            let prompt = '';

            if (currentGeneratorMode === 'weighted') {
                const weights = { 3: 40, 2: 30, 1: 20, 0: 10 };
                const activeWeights = {};
                let weightSum = 0;

                selectedStars.forEach(st => {
                    if ((grouped[st] || []).length > 0) {
                        activeWeights[st] = weights[st];
                        weightSum += weights[st];
                    }
                });

                const distLines = selectedStars.map(st => {
                    const items = grouped[st] || [];
                    const basePct = weights[st];
                    const normPct = weightSum > 0 ? Math.round((basePct / weightSum) * 100) : basePct;
                    const approxQ = weightSum > 0 ? Math.max(items.length > 0 ? 1 : 0, Math.round((qCount * basePct) / weightSum)) : 0;
                    const listText = items.length > 0
                        ? items.map(i => `  - ${i.title}`).join('\n')
                        : '  - (Nenhum conteúdo finalizado cadastrado nesta faixa)';
                    return `• ${starLabel(st)} -> Meta base: ${basePct}%${weightSum > 0 && weightSum !== 100 ? ` (ajustado a ~${normPct}% entre as faixas presentes)` : ''} (~${approxQ} questões):\n${listText}`;
                });

                prompt = `Crie um simulado completo com exatamente ${qCount} questões de múltipla escolha (com gabarito comentado ao final), baseado EXCLUSIVAMENTE nos conteúdos finalizados (marcados como estudados no checklist) listados abaixo do meu edital.

Regra de divisão por nível de estrelas:
- 40% para conteúdos com 3 estrelas
- 30% para conteúdos com 2 estrelas
- 20% para conteúdos com 1 estrela
- 10% para conteúdos sem nenhuma estrela (se houver)

Conteúdos finalizados selecionados por nível de estrela:
${distLines.join('\n\n')}

Total de questões desejadas: ${qCount} questões.`;
            } else {
                const starLines = selectedStars.map(st => {
                    const items = grouped[st] || [];
                    if (items.length === 0) return `• ${starLabel(st)}: (Nenhum conteúdo finalizado marcado com este número de estrelas)`;
                    return `• ${starLabel(st)}:\n${items.map(i => `  - ${i.title}`).join('\n')}`;
                });

                const flatNames = matchedItems.map(i => `- ${i.title}`).join('\n');

                prompt = `Crie um simulado com exatamente ${qCount} questões de múltipla escolha (com gabarito comentado ao final), abordando APENAS os conteúdos finalizados (marcados como estudados no checklist) listados abaixo:

${flatNames || '(Nenhum conteúdo finalizado encontrado para as estrelas selecionadas)'}

Detalhamento por estrelas selecionadas:
${starLines.join('\n\n')}

Total de questões desejadas: ${qCount} questões.`;
            }

            const outEl = document.getElementById('gen-prompt-output');
            if (outEl) outEl.value = prompt;
            return matchedItems.length;
        }

        function copyGeneratedSimuladoPrompt() {
            const outEl = document.getElementById('gen-prompt-output');
            if (!outEl || !outEl.value.trim()) {
                showToast('Clique em "Gerar" primeiro para criar o prompt.');
                return;
            }
            navigator.clipboard?.writeText(outEl.value).then(() => {
                showToast('Prompt copiado para a área de transferência!');
            }).catch(() => {
                outEl.select();
                document.execCommand('copy');
                showToast('Prompt copiado!');
            });
        }

        // ==========================================
        // ABA 2: CALENDÁRIO NUMÉRICO & POST-ITS DO DIA
        // ==========================================
        function loadTasks() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    tasks = JSON.parse(saved).map(t => ({
                        ...t,
                        pinned: Boolean(t.pinned),
                        pinnedAt: t.pinnedAt || null
                    }));
                } else {
                    const today = getLocalDateStr(0);
                    tasks = [
                        { id: 'demo-1', title: 'Revisar prioridades urgentes e responder mensagens críticas antes das 11h', category: 'today', date: today, color: 'pink', completed: false, pinned: true, pinnedAt: Date.now() - 10000 },
                        { id: 'demo-2', title: 'Treino físico 45 min + Beber 2,5L de água', category: 'daily', date: today, color: 'yellow', completed: false, pinned: false, pinnedAt: null },
                        { id: 'demo-3', title: 'Resolver 30 questões comentadas e revisar caderno de erros', category: 'study', date: today, color: 'mint', completed: false, pinned: false, pinnedAt: null },
                        { id: 'demo-4', title: 'Alinhamento de metas e planejamento semanal (a cada 7 dias)', category: 'weekly', date: today, color: 'cyan', completed: false, pinned: false, pinnedAt: null },
                        { id: 'demo-5', title: 'Balanço financeiro pessoal e revisão mensal (a cada 30 dias)', category: 'monthly', date: today, color: 'purple', completed: false, pinned: false, pinnedAt: null }
                    ];
                    saveTasks();
                }
            } catch (e) {
                tasks = [];
            }
            updateActiveTasksCounter();
        }

        function saveTasks() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
            } catch (e) {
                showToast('Não foi possível salvar no navegador.');
            }
            updateActiveTasksCounter();
            renderHomeMiniCalendar();
            renderHomeTodaysTasks();
        }

        function updateActiveTasksCounter() {
            const totalActive = tasks.filter(t => !t.completed).length;
            const counterEl = document.getElementById('total-counter');
            if (counterEl) {
                counterEl.textContent = `${totalActive} ${totalActive === 1 ? 'ativa' : 'ativas'}`;
            }
        }

        function changeMonth(delta) {
            viewMonth += delta;
            if (viewMonth > 11) {
                viewMonth = 0;
                viewYear++;
            } else if (viewMonth < 0) {
                viewMonth = 11;
                viewYear--;
            }
            renderCalendar();
        }

        function goToToday() {
            const now = new Date();
            viewYear = now.getFullYear();
            viewMonth = now.getMonth();
            selectedDateStr = formatYMD(now);
            renderCalendar();
            showToast('Calendário centralizado no mês atual.');
        }

        function renderCalendar() {
            const grid = document.getElementById('calendar-grid');
            const titleEl = document.getElementById('cal-month-year');
            if (!grid || !titleEl) return;

            updateActiveTasksCounter();

            const monthDate = new Date(viewYear, viewMonth, 1);
            titleEl.textContent = monthDate.toLocaleDateString('pt-BR', { month: 'long', year: 'numeric' });

            const todayYmd = getLocalDateStr(0);
            const firstWeekday = new Date(viewYear, viewMonth, 1).getDay();
            const daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();
            const daysInPrevMonth = new Date(viewYear, viewMonth, 0).getDate();
            const totalCells = Math.ceil((firstWeekday + daysInMonth) / 7) * 7;

            let html = '';

            for (let i = 0; i < totalCells; i++) {
                let cellDate;
                let isCurrentMonth = true;

                if (i < firstWeekday) {
                    cellDate = new Date(viewYear, viewMonth - 1, daysInPrevMonth - (firstWeekday - 1 - i));
                    isCurrentMonth = false;
                } else if (i >= firstWeekday + daysInMonth) {
                    cellDate = new Date(viewYear, viewMonth + 1, i - (firstWeekday + daysInMonth) + 1);
                    isCurrentMonth = false;
                } else {
                    cellDate = new Date(viewYear, viewMonth, i - firstWeekday + 1);
                }

                const cellYmd = formatYMD(cellDate);
                const dayNum = cellDate.getDate();
                const isToday = cellYmd === todayYmd;

                const dayTasks = tasks.filter(t => isTaskVisibleOnDate(t, cellYmd));
                const pendingTasks = dayTasks.filter(t => !t.completed);
                const completedCount = dayTasks.length - pendingTasks.length;

                const presentCategories = CATEGORY_KEYS.filter(catId =>
                    pendingTasks.some(t => t.category === catId)
                );

                let cellClass = 'day-cell relative min-h-[96px] sm:min-h-[120px] p-2.5 sm:p-3.5 flex flex-col justify-between cursor-pointer select-none ';
                if (isToday) {
                    cellClass += 'bg-gradient-to-br from-amber-500/20 via-cyan-500/10 to-slate-900 ring-2 ring-inset ring-amber-400 shadow-lg shadow-amber-500/10 ';
                } else if (!isCurrentMonth) {
                    cellClass += 'bg-slate-950/75 opacity-40 hover:opacity-75 ';
                } else {
                    cellClass += 'bg-slate-950/45 hover:bg-slate-900/80 ';
                }

                html += `
                    <div onclick="openDayBoard('${cellYmd}')" class="${cellClass}">
                        <div class="flex items-center justify-between gap-1">
                            <span class="font-display text-base sm:text-xl font-bold w-8 h-8 sm:w-9 sm:h-9 rounded-xl flex items-center justify-center ${isToday
                                ? 'bg-amber-400 text-slate-950 shadow-md shadow-amber-400/30'
                                : (isCurrentMonth ? 'text-slate-100' : 'text-slate-500')}">
                                ${dayNum}
                            </span>

                            ${isToday ? `
                                <span class="text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/40">
                                    Hoje
                                </span>
                            ` : (pendingTasks.length > 0 ? `
                                <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-800/90 text-cyan-300 border border-slate-700/80">
                                    ${pendingTasks.length}
                                </span>
                            ` : '')}
                        </div>

                        <div class="mt-2 space-y-1.5">
                            ${presentCategories.length > 0 ? `
                                <div class="flex flex-wrap items-center gap-1.5">
                                    ${presentCategories.map(catId => `
                                        <span title="${TASK_CATEGORIES[catId].label}" class="w-2.5 h-2.5 rounded-full ${TASK_CATEGORIES[catId].dot} shadow-sm"></span>
                                    `).join('')}
                                </div>
                            ` : ''}

                            ${pendingTasks.length > 0 ? `
                                <p class="hidden sm:block text-[11px] font-medium text-slate-300 truncate">
                                    ${escapeHTML(pendingTasks[0].title)}
                                </p>
                            ` : (completedCount > 0 ? `
                                <span class="inline-flex items-center gap-1 text-[10px] font-semibold text-emerald-400/90">
                                    <i data-lucide="check-circle-2" class="w-3 h-3"></i>
                                    <span class="hidden sm:inline">Tudo concluído</span>
                                </span>
                            ` : '')}
                        </div>
                    </div>
                `;
            }

            grid.innerHTML = html;
            lucide.createIcons();
        }

        function openDayBoard(ymd) {
            selectedDateStr = ymd;
            activeCategoryFilter = 'all';

            document.getElementById('view-calendar').classList.add('hidden');
            const boardView = document.getElementById('view-day-board');
            boardView.classList.remove('hidden');
            boardView.classList.add('flex');

            window.scrollTo({ top: 0, behavior: 'smooth' });
            renderDayBoard();
        }

        function backToCalendar() {
            const boardView = document.getElementById('view-day-board');
            boardView.classList.add('hidden');
            boardView.classList.remove('flex');
            document.getElementById('view-calendar').classList.remove('hidden');

            const d = parseYMD(selectedDateStr);
            viewYear = d.getFullYear();
            viewMonth = d.getMonth();
            renderCalendar();
        }

        function stepSelectedDay(delta) {
            const d = parseYMD(selectedDateStr);
            d.setDate(d.getDate() + delta);
            selectedDateStr = formatYMD(d);
            renderDayBoard();
        }

        function renderDayBoard() {
            const todayYmd = getLocalDateStr(0);
            const dateObj = parseYMD(selectedDateStr);
            const isToday = selectedDateStr === todayYmd;

            document.getElementById('day-header-num').textContent = String(dateObj.getDate()).padStart(2, '0');
            document.getElementById('day-header-title').textContent = dateObj.toLocaleDateString('pt-BR', {
                weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'
            });

            const todayBadge = document.getElementById('day-header-today-badge');
            if (isToday) todayBadge.classList.remove('hidden');
            else todayBadge.classList.add('hidden');

            const allDayTasks = tasks.filter(t => isTaskVisibleOnDate(t, selectedDateStr));
            const pendingCount = allDayTasks.filter(t => !t.completed).length;
            document.getElementById('day-header-subtitle').textContent =
                `${pendingCount} ${pendingCount === 1 ? 'missão pendente' : 'missões pendentes'} • ${allDayTasks.length} no total nesta data`;

            renderCategoryFilterBar(allDayTasks);

            let filteredTasks = [...allDayTasks];
            if (activeCategoryFilter !== 'all') filteredTasks = filteredTasks.filter(t => t.category === activeCategoryFilter);
            if (!showCompleted) filteredTasks = filteredTasks.filter(t => !t.completed);

            filteredTasks.sort((a, b) => {
                if (Boolean(a.pinned) !== Boolean(b.pinned)) return a.pinned ? -1 : 1;
                if (a.pinned && b.pinned && (a.pinnedAt || 0) !== (b.pinnedAt || 0)) return (a.pinnedAt || 0) - (b.pinnedAt || 0);
                if (Boolean(a.completed) !== Boolean(b.completed)) return a.completed ? 1 : -1;
                return CATEGORY_KEYS.indexOf(a.category) - CATEGORY_KEYS.indexOf(b.category);
            });

            const grid = document.getElementById('day-postits-grid');

            if (filteredTasks.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full glass-panel border-2 border-dashed rounded-3xl p-12 text-center flex flex-col items-center justify-center">
                        <div class="w-14 h-14 rounded-2xl bg-amber-400/15 border border-amber-400/30 flex items-center justify-center text-amber-400 mb-3">
                            <i data-lucide="sticky-note" class="w-7 h-7"></i>
                        </div>
                        <h3 class="text-lg font-bold text-white">Nenhum post-it encontrado nesta visão</h3>
                        <p class="text-sm text-slate-400 max-w-md mt-1 mb-5">Crie um novo post-it colorido para organizar suas tarefas, revisões ou metas deste dia.</p>
                        <button type="button" onclick="openPostitModal()"
                            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-bold bg-amber-400 hover:bg-amber-300 text-slate-950 shadow-lg shadow-amber-400/20 transition-all">
                            <i data-lucide="plus" class="w-4 h-4 stroke-[2.5]"></i>
                            <span>Criar Post-it Neste Dia</span>
                        </button>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            grid.innerHTML = filteredTasks.map(task => {
                const colorObj = POSTIT_COLORS.find(c => c.id === task.color) || POSTIT_COLORS[0];
                const catObj = TASK_CATEGORIES[task.category] || TASK_CATEGORIES.today;
                const isPinned = Boolean(task.pinned);

                return `
                    <article class="post-it animate-pop p-4 rounded-tl-xl rounded-tr-xl rounded-bl-xl border-t-4 ${colorObj.bg} ${colorObj.border} ${colorObj.text} shadow-lg ${colorObj.shadow} ${isPinned ? 'is-pinned' : ''} ${task.completed ? 'opacity-55 saturate-50' : ''}">
                        ${isPinned ? `
                            <div class="flex items-center justify-between mb-2 pb-1.5 border-b border-black/15">
                                <span class="inline-flex items-center gap-1 text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded bg-slate-950 text-amber-400 shadow-sm">
                                    <i data-lucide="pin" class="w-3 h-3 fill-amber-400 text-amber-400"></i>
                                    Muito Importante • Fixado
                                </span>
                            </div>
                        ` : ''}

                        <div class="flex items-center justify-between gap-2 mb-2.5">
                            <span class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-md bg-black/15 text-slate-950">
                                <i data-lucide="${catObj.icon}" class="w-3 h-3"></i>
                                ${catObj.label}
                            </span>

                            <div class="flex items-center gap-1">
                                <button onclick="togglePin('${task.id}')" title="${isPinned ? 'Desafixar do topo' : 'Fixar no topo (Muito Importante)'}"
                                    class="p-1 rounded-md transition-all ${isPinned ? 'bg-slate-950 text-amber-400 shadow-sm scale-105' : 'hover:bg-black/15 text-slate-800'}">
                                    <i data-lucide="pin" class="w-3.5 h-3.5 ${isPinned ? 'fill-amber-400' : ''}"></i>
                                </button>
                                <button onclick="openEditPostitModal('${task.id}')" title="Editar missão"
                                    class="p-1 rounded-md hover:bg-black/15 transition-colors text-slate-800">
                                    <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                                </button>
                                <button onclick="deleteTask('${task.id}')" title="Excluir post-it"
                                    class="p-1 rounded-md hover:bg-rose-600 hover:text-white transition-colors text-slate-800">
                                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                                </button>
                            </div>
                        </div>

                        <p class="text-sm font-semibold leading-snug break-words mb-3.5 ${task.completed ? 'line-through opacity-75' : ''}">
                            ${escapeHTML(task.title)}
                        </p>

                        <div class="flex items-center justify-between pt-2 border-t border-black/10">
                            <button onclick="toggleComplete('${task.id}')"
                                class="inline-flex items-center gap-1.5 text-xs font-bold px-2.5 py-1 rounded-lg transition-all ${task.completed ? 'bg-emerald-700 text-white' : 'bg-black/10 hover:bg-black/20 text-slate-900'}">
                                <i data-lucide="${task.completed ? 'check-square' : 'square'}" class="w-3.5 h-3.5"></i>
                                <span>${task.completed ? 'Concluída' : 'Marcar feita'}</span>
                            </button>

                            <button onclick="cycleTaskColor('${task.id}')" title="Mudar cor do post-it"
                                class="w-6 h-6 rounded-full border border-black/25 bg-white/45 hover:scale-110 transition-transform flex items-center justify-center">
                                <i data-lucide="palette" class="w-3.5 h-3.5 text-slate-900"></i>
                            </button>
                        </div>
                    </article>
                `;
            }).join('');

            lucide.createIcons();
        }

        function renderCategoryFilterBar(allDayTasks) {
            const bar = document.getElementById('category-filter-bar');
            if (!bar) return;

            let html = `
                <button type="button" onclick="setCategoryFilter('all')"
                    class="px-3 py-1.5 rounded-xl text-xs font-bold border transition-all ${activeCategoryFilter === 'all'
                        ? 'bg-white text-slate-950 border-white shadow-sm'
                        : 'bg-slate-950/70 text-slate-300 border-slate-800 hover:border-slate-700'}">
                    Todas (${allDayTasks.length})
                </button>
            `;

            CATEGORY_KEYS.forEach(catId => {
                const cat = TASK_CATEGORIES[catId];
                const count = allDayTasks.filter(t => t.category === catId).length;
                const isActive = activeCategoryFilter === catId;
                html += `
                    <button type="button" onclick="setCategoryFilter('${catId}')"
                        class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold border transition-all ${isActive
                            ? 'bg-cyan-400 text-slate-950 border-cyan-300 shadow-sm'
                            : 'bg-slate-950/70 text-slate-300 border-slate-800 hover:border-slate-700'}">
                        <span class="w-2 h-2 rounded-full ${isActive ? 'bg-slate-950' : cat.dot}"></span>
                        <span>${cat.label}</span>
                        <span class="opacity-75">(${count})</span>
                    </button>
                `;
            });
            bar.innerHTML = html;
        }

        function setCategoryFilter(catId) { activeCategoryFilter = catId; renderDayBoard(); }
        function toggleShowCompleted() {
            showCompleted = !showCompleted;
            const btnText = document.getElementById('toggle-completed-text');
            const eyeIcon = document.getElementById('eye-icon');
            if (btnText) btnText.textContent = showCompleted ? 'Concluídas: Visíveis' : 'Concluídas: Ocultas';
            if (eyeIcon) eyeIcon.setAttribute('data-lucide', showCompleted ? 'eye' : 'eye-off');
            renderDayBoard();
        }

        function renderModalColorPicker() {
            const modalContainer = document.getElementById('modal-color-picker');
            if (!modalContainer) return;
            modalContainer.innerHTML = POSTIT_COLORS.map(c => `
                <button type="button" onclick="selectModalColor('${c.id}')"
                    class="flex flex-col items-center gap-1 p-2 rounded-xl border transition-all ${modalSelectedColor === c.id ? 'bg-slate-800 border-white scale-105' : 'bg-slate-950/70 border-slate-800 opacity-75 hover:opacity-100'}">
                    <span class="w-6 h-6 rounded-full shadow-inner" style="background-color: ${c.swatch};"></span>
                    <span class="text-[10px] text-slate-300 truncate w-full text-center">${c.name}</span>
                </button>
            `).join('');
        }
        function selectModalColor(colorId) { modalSelectedColor = colorId; renderModalColorPicker(); }

        function openPostitModal() {
            document.getElementById('edit-id').value = '';
            document.getElementById('modal-title').innerHTML = `<i data-lucide="sticky-note" class="w-5 h-5 text-amber-400"></i><span>Novo Post-it</span>`;
            document.getElementById('modal-text').value = '';
            const defaultCat = activeCategoryFilter !== 'all' ? activeCategoryFilter : 'today';
            document.getElementById('modal-category').value = defaultCat;
            document.getElementById('modal-date').value = selectedDateStr || getLocalDateStr(0);
            document.getElementById('modal-pinned').checked = false;
            selectModalColor(TASK_CATEGORIES[defaultCat]?.defaultColor || 'yellow');
            const modal = document.getElementById('postit-modal');
            modal.classList.remove('hidden'); modal.classList.add('flex');
            lucide.createIcons();
            setTimeout(() => document.getElementById('modal-text').focus(), 50);
        }

        function openEditPostitModal(id) {
            const task = tasks.find(t => t.id === id);
            if (!task) return;
            document.getElementById('edit-id').value = task.id;
            document.getElementById('modal-title').innerHTML = `<i data-lucide="pencil" class="w-5 h-5 text-cyan-400"></i><span>Editar Post-it</span>`;
            document.getElementById('modal-text').value = task.title;
            document.getElementById('modal-category').value = task.category;
            document.getElementById('modal-date').value = task.date;
            document.getElementById('modal-pinned').checked = Boolean(task.pinned);
            selectModalColor(task.color || 'yellow');
            const modal = document.getElementById('postit-modal');
            modal.classList.remove('hidden'); modal.classList.add('flex');
            lucide.createIcons();
        }

        function closePostitModal() {
            const modal = document.getElementById('postit-modal');
            modal.classList.add('hidden'); modal.classList.remove('flex');
        }

        function handlePostitSave(e) {
            e.preventDefault();
            const editId = document.getElementById('edit-id').value;
            const title = document.getElementById('modal-text').value.trim();
            const category = document.getElementById('modal-category').value;
            const date = document.getElementById('modal-date').value || selectedDateStr;
            const pinned = document.getElementById('modal-pinned').checked;
            if (!title) return;

            if (editId) {
                const index = tasks.findIndex(t => t.id === editId);
                if (index !== -1) {
                    tasks[index] = { ...tasks[index], title, category, date, color: modalSelectedColor, pinned, pinnedAt: pinned ? (tasks[index].pinnedAt || Date.now()) : null };
                    showToast('Post-it atualizado!');
                }
            } else {
                tasks.push({ id: 'task-' + Date.now(), title, category, date, color: modalSelectedColor, completed: false, pinned, pinnedAt: pinned ? Date.now() : null });
                showToast('Novo post-it colado no dia!');
            }
            selectedDateStr = date;
            saveTasks(); renderDayBoard(); closePostitModal();
        }

        function togglePin(id) {
            const task = tasks.find(t => t.id === id);
            if (!task) return;
            task.pinned = !task.pinned;
            task.pinnedAt = task.pinned ? Date.now() : null;
            saveTasks(); renderDayBoard();
            showToast(task.pinned ? 'Post-it fixado no topo!' : 'Post-it desafixado.');
        }

        function toggleComplete(id) {
            const task = tasks.find(t => t.id === id);
            if (!task) return;
            task.completed = !task.completed;
            saveTasks(); renderDayBoard();
            if (task.completed) showToast('Missão concluída!');
        }

        function cycleTaskColor(id) {
            const task = tasks.find(t => t.id === id);
            if (!task) return;
            const currentIdx = POSTIT_COLORS.findIndex(c => c.id === task.color);
            task.color = POSTIT_COLORS[(currentIdx + 1) % POSTIT_COLORS.length].id;
            saveTasks(); renderDayBoard();
        }

        function deleteTask(id) {
            tasks = tasks.filter(t => t.id !== id);
            saveTasks(); renderDayBoard();
            showToast('Post-it removido.');
        }

        // ==========================================
        // ACESSO RÁPIDO (SPEED DIAL)
        // ==========================================
        function normalizeUrl(rawUrl) {
            let trimmed = rawUrl.trim();
            if (!trimmed) return '';
            if (!/^https?:\/\//i.test(trimmed)) trimmed = 'https://' + trimmed;
            return trimmed;
        }
        function extractDomain(url) {
            try { return new URL(normalizeUrl(url)).hostname; }
            catch (e) { return url.replace(/^https?:\/\//i, '').split('/')[0]; }
        }
        function generateDefaultTitleFromDomain(domain) {
            const clean = domain.replace(/^www\./i, '').split('.')[0] || 'Site';
            return clean.charAt(0).toUpperCase() + clean.slice(1);
        }
        function loadQuickLinks() {
            try {
                const saved = localStorage.getItem(LINKS_STORAGE_KEY);
                if (saved) quickLinks = JSON.parse(saved);
                else {
                    quickLinks = [
                        { id: 'link-1', title: 'Google', url: 'https://www.google.com' },
                        { id: 'link-2', title: 'YouTube', url: 'https://www.youtube.com' },
                        { id: 'link-3', title: 'Qconcursos', url: 'https://www.qconcursos.com' },
                        { id: 'link-4', title: 'ChatGPT', url: 'https://chatgpt.com' }
                    ];
                    saveQuickLinks();
                }
            } catch (e) { quickLinks = []; }
        }
        function saveQuickLinks() { try { localStorage.setItem(LINKS_STORAGE_KEY, JSON.stringify(quickLinks)); } catch (e) {} }
        function handleFaviconError(imgEl, initialLetter) {
            if (imgEl.parentElement) imgEl.parentElement.innerHTML = `<span class="font-display font-bold text-base text-cyan-300 select-none">${escapeHTML(initialLetter)}</span>`;
        }
        function renderQuickLinks() {
            const grid = document.getElementById('quick-links-grid');
            const counter = document.getElementById('links-counter');
            if (!grid || !counter) return;
            counter.textContent = quickLinks.length;
            const tilesHtml = quickLinks.map(link => {
                const domain = extractDomain(link.url);
                const faviconUrl = `https://www.google.com/s2/favicons?domain=${encodeURIComponent(domain)}&sz=64`;
                const initialLetter = (link.title || domain || 'W').charAt(0).toUpperCase();
                return `
                    <div draggable="true" data-link-id="${link.id}"
                        class="link-tile group relative w-[78px] h-[78px] sm:w-[84px] sm:h-[84px] bg-slate-950/75 hover:bg-slate-900 border border-slate-800 hover:border-cyan-400/60 rounded-2xl flex flex-col items-center justify-center p-2 select-none shrink-0 animate-pop">
                        <div class="absolute top-1 right-1 z-10 flex items-center gap-0.5 opacity-0 group-hover:opacity-100 focus-within:opacity-100 transition-opacity bg-slate-900/95 border border-slate-700/80 rounded-lg p-0.5 shadow-md">
                            <button type="button" onclick="event.preventDefault(); event.stopPropagation(); openEditLinkModal('${link.id}')" title="Editar atalho" class="p-1 rounded text-slate-300 hover:text-cyan-400 hover:bg-slate-800"><i data-lucide="pencil" class="w-2.5 h-2.5"></i></button>
                            <button type="button" onclick="event.preventDefault(); event.stopPropagation(); deleteQuickLink('${link.id}')" title="Remover atalho" class="p-1 rounded text-slate-300 hover:text-rose-400 hover:bg-slate-800"><i data-lucide="x" class="w-2.5 h-2.5"></i></button>
                        </div>
                        <a href="${escapeHTML(link.url)}" target="_blank" rel="noopener noreferrer" title="${escapeHTML(link.title)}" class="w-full h-full flex flex-col items-center justify-center gap-1.5 text-center">
                            <div class="w-9 h-9 rounded-xl bg-slate-900 border border-slate-800/90 flex items-center justify-center overflow-hidden shadow-inner">
                                <img src="${faviconUrl}" alt="${escapeHTML(link.title)}" onerror="handleFaviconError(this, '${escapeHTML(initialLetter)}')" class="w-6 h-6 object-contain">
                            </div>
                            <span class="text-[11px] font-medium text-slate-300 group-hover:text-white truncate w-full px-0.5 leading-tight">${escapeHTML(link.title)}</span>
                        </a>
                    </div>
                `;
            }).join('');
            grid.innerHTML = tilesHtml + `
                <button type="button" onclick="openLinkModal()" title="Adicionar nova página favorita"
                    class="w-[78px] h-[78px] sm:w-[84px] sm:h-[84px] border-2 border-dashed border-slate-800 hover:border-cyan-400/60 bg-slate-950/40 hover:bg-cyan-500/10 rounded-2xl flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-cyan-300 transition-all shrink-0 active:scale-95">
                    <i data-lucide="plus" class="w-5 h-5"></i>
                    <span class="text-[10px] font-semibold">Novo Link</span>
                </button>
            `;
            attachLinkDragEvents();
            lucide.createIcons();
        }
        function openLinkModal() {
            document.getElementById('link-edit-id').value = '';
            document.getElementById('link-modal-title').innerHTML = `<i data-lucide="globe" class="w-5 h-5 text-cyan-400"></i><span>Novo Atalho Web</span>`;
            document.getElementById('link-url-input').value = '';
            document.getElementById('link-title-input').value = '';
            const m = document.getElementById('link-modal'); m.classList.remove('hidden'); m.classList.add('flex');
            lucide.createIcons(); setTimeout(() => document.getElementById('link-url-input').focus(), 50);
        }
        function openEditLinkModal(id) {
            const item = quickLinks.find(l => l.id === id); if (!item) return;
            document.getElementById('link-edit-id').value = item.id;
            document.getElementById('link-modal-title').innerHTML = `<i data-lucide="pencil" class="w-5 h-5 text-cyan-400"></i><span>Editar Atalho Web</span>`;
            document.getElementById('link-url-input').value = item.url;
            document.getElementById('link-title-input').value = item.title;
            const m = document.getElementById('link-modal'); m.classList.remove('hidden'); m.classList.add('flex');
            lucide.createIcons();
        }
        function closeLinkModal() { const m = document.getElementById('link-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }
        function handleLinkModalSave(e) {
            e.preventDefault();
            const editId = document.getElementById('link-edit-id').value;
            const rawUrl = document.getElementById('link-url-input').value.trim();
            const rawTitle = document.getElementById('link-title-input').value.trim();
            if (!rawUrl) return;
            const normalizedUrl = normalizeUrl(rawUrl);
            const finalTitle = rawTitle || generateDefaultTitleFromDomain(extractDomain(normalizedUrl));
            if (editId) {
                const idx = quickLinks.findIndex(l => l.id === editId);
                if (idx !== -1) quickLinks[idx] = { ...quickLinks[idx], title: finalTitle, url: normalizedUrl };
            } else {
                quickLinks.push({ id: 'link-' + Date.now(), title: finalTitle, url: normalizedUrl });
            }
            saveQuickLinks(); renderQuickLinks(); closeLinkModal();
        }
        function deleteQuickLink(id) { quickLinks = quickLinks.filter(l => l.id !== id); saveQuickLinks(); renderQuickLinks(); }
        function attachLinkDragEvents() {
            const tiles = document.querySelectorAll('.link-tile[data-link-id]');
            tiles.forEach(tile => {
                tile.addEventListener('dragstart', () => { draggedLinkId = tile.dataset.linkId; tile.classList.add('dragging-link'); });
                tile.addEventListener('dragend', () => { tile.classList.remove('dragging-link'); draggedLinkId = null; tiles.forEach(t => t.classList.remove('drag-over-link')); });
                tile.addEventListener('dragover', (e) => { if (!draggedLinkId || draggedLinkId === tile.dataset.linkId) return; e.preventDefault(); tile.classList.add('drag-over-link'); });
                tile.addEventListener('dragleave', () => tile.classList.remove('drag-over-link'));
                tile.addEventListener('drop', (e) => {
                    e.preventDefault(); tile.classList.remove('drag-over-link');
                    const targetId = tile.dataset.linkId;
                    if (!draggedLinkId || !targetId || draggedLinkId === targetId) return;
                    const from = quickLinks.findIndex(l => l.id === draggedLinkId);
                    const to = quickLinks.findIndex(l => l.id === targetId);
                    if (from !== -1 && to !== -1) {
                        const [moved] = quickLinks.splice(from, 1);
                        quickLinks.splice(to, 0, moved);
                        saveQuickLinks(); renderQuickLinks();
                    }
                });
            });
        }

        // ==========================================
        // ABA 3: CRONOGRAMA & EDITAL VERTICALIZADO + 3 ESTRELAS
        // ==========================================
        const REVIEW_MILESTONES = [3, 7, 14];
        function createDisciplineSlot(title = '', materialType = 'video', stars = 0) {
            return { title, materialType, link: '', notes: '', stars, studied: false, studiedDate: null, completedBoxes: 0, cyclesCount: 0 };
        }
        function createDefaultCronogramaEdital() {
            const buildRows = (prefix, list) => list.map((item, idx) => ({
                id: `${prefix}-row-${idx + 1}`,
                dateLabel: '',
                weekdayLabel: item[0],
                disc1: createDisciplineSlot(item[1], item[1].includes('Descanso') ? 'anotacao' : (item[1].includes('Exercícios') || item[1].includes('Simulado') ? 'anotacao' : 'video'), 0),
                disc2: createDisciplineSlot(item[2], item[2].includes('Descanso') ? 'anotacao' : (item[2].includes('Exercícios') || item[2].includes('Simulado') || item[2].includes('Revisão') || item[2].includes('Correção') ? 'anotacao' : 'video'), 0)
            }));

            const s1 = [
                ['Seg', 'Adição e subtração com números naturais e decimais', 'Multiplicação e divisão (regras e tabuadas)'],
                ['Ter', 'Expressões numéricas (ordem de operações e sinais)', 'Descanso'],
                ['Qua', 'Conjuntos numéricos: Naturais e Inteiros', 'Conjuntos numéricos: Racionais, Irracionais e Reais'],
                ['Qui', 'Interpretação e resolução de situações-problema (nível básico)', 'Descanso'],
                ['Sex', 'Exercícios: Operações fundamentais e expressões', 'Exercícios: Conjuntos numéricos e problemas simples'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s2 = [
                ['Seg', 'Conceito de fração, simplificação e frações equivalentes', 'Adição e subtração de frações (com e sem MMC)'],
                ['Ter', 'Multiplicação e divisão de frações', 'Descanso'],
                ['Qua', 'Critérios de divisibilidade e números primos', 'Múltiplos e divisores: cálculo de MMC e MDC'],
                ['Qui', 'Problemas envolvendo frações do cotidiano', 'Problemas clássicos de MMC e MDC'],
                ['Sex', 'Exercícios: Operações com números fracionários', 'Exercícios: Múltiplos, divisores, MMC e MDC'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s3 = [
                ['Seg', 'Sistema monetário brasileiro (leitura, troco e arredondamento)', 'Operações financeiras simples (descontos e acréscimos básicos)'],
                ['Ter', 'Medidas de comprimento (km, m, cm, mm e conversões)', 'Descanso'],
                ['Qua', 'Medidas de superfície/área (m², cm², km² e conversões)', 'Medidas de volume (m³, dm³, cm³ e conversões)'],
                ['Qui', 'Situações-problema com dinheiro e áreas/volumes', 'Descanso'],
                ['Sex', 'Exercícios: Sistema monetário brasileiro', 'Exercícios: Comprimento, superfície e volume'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s4 = [
                ['Seg', 'Medidas de capacidade (litro, mL e relação com volume)', 'Medidas de massa (kg, g, mg, tonelada e conversões)'],
                ['Ter', 'Medidas de tempo (horas, minutos, segundos e conversões)', 'Descanso'],
                ['Qua', 'Situações-problema envolvendo tempo e velocidade média', 'Revisão rápida de fórmulas e tabelas de conversão'],
                ['Qui', 'Revisão geral do Mês 1 (operações, frações e MMC/MDC)', 'Descanso'],
                ['Sex', 'Exercícios: Capacidade, massa e tempo', 'Simulado Parcial: Revisão do Mês 1'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s5 = [
                ['Seg', 'Conceito de razão (escala, densidade e razão entre grandezas)', 'Proporção (propriedade fundamental e grandezas proporcionais)'],
                ['Ter', 'Divisão diretamente e inversamente proporcional', 'Descanso'],
                ['Qua', 'Regra de três simples (direta e inversa)', 'Regra de três composta (passo a passo)'],
                ['Qui', 'Interpretação de problemas de proporção e regra de três', 'Descanso'],
                ['Sex', 'Exercícios: Razão e proporção', 'Exercícios: Regra de três simples e composta'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s6 = [
                ['Seg', 'Porcentagem: conversão entre fração, decimal e %', 'Cálculo mental rápido de porcentagens (1%, 5%, 10%, 50%)'],
                ['Ter', 'Aumentos e descontos percentuais sucessivos', 'Descanso'],
                ['Qua', 'Média aritmética simples', 'Média aritmética ponderada'],
                ['Qui', 'Problemas integrados de porcentagem e média', 'Descanso'],
                ['Sex', 'Exercícios: Porcentagem (aumentos e descontos)', 'Exercícios: Média simples e ponderada'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s7 = [
                ['Seg', 'Sequências numéricas e padrões lógicos de formação', 'Sequências de letras, figuras e ciclos repetitivos'],
                ['Ter', 'Progressão Aritmética (PA): razão e termo geral', 'Progressão Aritmética (PA): soma dos termos'],
                ['Qua', 'Progressão Geométrica (PG): razão e termo geral', 'Progressão Geométrica (PG): soma dos termos finita'],
                ['Qui', 'Situações-problema envolvendo PA e PG', 'Descanso'],
                ['Sex', 'Exercícios: Sequências numéricas e lógicas', 'Exercícios: PA e PG'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            const s8 = [
                ['Seg', 'Proposições lógicas e conectivos (e, ou, se... então)', 'Problemas de verdades e mentiras'],
                ['Ter', 'Associação lógica (tabelas de correlação)', 'Princípio da Casa dos Pombos e lógica do cotidiano'],
                ['Qua', 'Revisão de fórmulas e tópicos com maior erro', 'Descanso'],
                ['Qui', 'Resolução de situações-problema mistas (todos os temas)', 'Descanso'],
                ['Sex', 'Simulado Final: Bateria completa de Matemática', 'Correção: Análise dos erros e descanso'],
                ['Sáb', 'Descanso', 'Descanso'],
                ['Dom', 'Descanso', 'Descanso']
            ];

            return [
                { id: 'gcm-m1-s1', name: 'Mês 1 • Semana 1: Operações Fundamentais e Conjuntos Numéricos', subtitle: 'Mês 1', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'emerald', expanded: true, rows: buildRows('m1s1', s1) },
                { id: 'gcm-m1-s2', name: 'Mês 1 • Semana 2: Frações e Múltiplos e Divisores', subtitle: 'Mês 1', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'emerald', expanded: true, rows: buildRows('m1s2', s2) },
                { id: 'gcm-m1-s3', name: 'Mês 1 • Semana 3: Sistema Monetário e Sistema Métrico (Parte 1)', subtitle: 'Mês 1', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'cyan', expanded: true, rows: buildRows('m1s3', s3) },
                { id: 'gcm-m1-s4', name: 'Mês 1 • Semana 4: Sistema Métrico (Parte 2) e Revisão do Mês 1', subtitle: 'Mês 1', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'cyan', expanded: true, rows: buildRows('m1s4', s4) },
                { id: 'gcm-m2-s5', name: 'Mês 2 • Semana 5: Razão, Proporção e Regra de Três', subtitle: 'Mês 2', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'purple', expanded: true, rows: buildRows('m2s5', s5) },
                { id: 'gcm-m2-s6', name: 'Mês 2 • Semana 6: Porcentagem e Média', subtitle: 'Mês 2', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'purple', expanded: true, rows: buildRows('m2s6', s6) },
                { id: 'gcm-m2-s7', name: 'Mês 2 • Semana 7: Sequências Numéricas, PA e PG', subtitle: 'Mês 2', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'amber', expanded: true, rows: buildRows('m2s7', s7) },
                { id: 'gcm-m2-s8', name: 'Mês 2 • Semana 8: Raciocínio Lógico e Revisão Final', subtitle: 'Mês 2', col1Label: 'Bloco 1 (Estudo / Prática)', col2Label: 'Bloco 2 (Complemento / Descanso)', color: 'amber', expanded: true, rows: buildRows('m2s8', s8) }
            ];
        }
        function evaluateSlotReviewState(slot) {
            if (!slot || !slot.studied || !slot.studiedDate) {
                return { isStudied: false, completedBoxes: 0, diffDays: 0, isDueToday: false, boxes: REVIEW_MILESTONES.map((target, idx) => ({ index: idx, target, state: 'inactive' })) };
            }
            const completedBoxes = Math.min(2, Math.max(0, Number(slot.completedBoxes) || 0));
            const diffDays = getDiffDaysFromLocalDate(slot.studiedDate);
            const dueIndex = REVIEW_MILESTONES.findIndex((target, idx) => idx >= completedBoxes && diffDays === target);
            const boxes = REVIEW_MILESTONES.map((target, idx) => {
                if (idx < completedBoxes) return { index: idx, target, state: 'done' };
                if (idx === dueIndex) return { index: idx, target, state: 'due-red' };
                if (idx === completedBoxes) return { index: idx, target, state: 'ready' };
                return { index: idx, target, state: 'waiting' };
            });
            return { isStudied: true, completedBoxes, diffDays, isDueToday: dueIndex !== -1, boxes };
        }
        function loadEditalSections() {
            try {
                const saved = localStorage.getItem(EDITAL_STORAGE_KEY);
                if (saved) editalSections = JSON.parse(saved);
                else { editalSections = createDefaultCronogramaEdital(); saveEditalSections(); }
            } catch (e) { editalSections = createDefaultCronogramaEdital(); }
            updateEditalDueBadge();
        }
        function saveEditalSections() {
            try { localStorage.setItem(EDITAL_STORAGE_KEY, JSON.stringify(editalSections)); } catch (e) {}
            updateEditalDueBadge(); renderHomeScheduleFromEdital(); renderProductivityStats();
        }
        function updateEditalDueBadge() {
            let count = 0;
            editalSections.forEach(sec => (sec.rows || []).forEach(r => { if (evaluateSlotReviewState(r.disc1).isDueToday) count++; if (evaluateSlotReviewState(r.disc2).isDueToday) count++; }));
            const badge = document.getElementById('edital-due-badge');
            if (!badge) return;
            if (count > 0) { badge.textContent = count; badge.classList.remove('hidden'); } else { badge.classList.add('hidden'); }
        }
        function renderEditalSectionColorPicker() {
            const container = document.getElementById('edital-section-color-picker'); if (!container) return;
            container.innerHTML = SUBJECT_COLORS.map(c => `
                <button type="button" onclick="selectEditalSectionColor('${c.id}')" class="flex flex-col items-center gap-1 p-2 rounded-xl border transition-all ${editalSectionSelectedColor === c.id ? 'bg-slate-800 border-white scale-105' : 'bg-slate-950/70 border-slate-800 opacity-75 hover:opacity-100'}">
                    <span class="w-5 h-5 rounded-full ${c.dot}"></span>
                    <span class="text-[10px] text-slate-300 truncate w-full text-center">${c.name}</span>
                </button>
            `).join('');
        }
        function selectEditalSectionColor(colorId) { editalSectionSelectedColor = colorId; renderEditalSectionColorPicker(); }
        function openEditalSectionModal() {
            document.getElementById('edital-section-edit-id').value = '';
            document.getElementById('edital-section-name-input').value = '';
            selectEditalSectionColor('emerald');
            const m = document.getElementById('edital-section-modal'); m.classList.remove('hidden'); m.classList.add('flex');
            lucide.createIcons();
        }
        function openEditEditalSectionModal(sectionId) {
            const sec = editalSections.find(s => s.id === sectionId); if (!sec) return;
            document.getElementById('edital-section-edit-id').value = sec.id;
            document.getElementById('edital-section-name-input').value = sec.name;
            selectEditalSectionColor(sec.color || 'emerald');
            const m = document.getElementById('edital-section-modal'); m.classList.remove('hidden'); m.classList.add('flex');
            lucide.createIcons();
        }
        function closeEditalSectionModal() { const m = document.getElementById('edital-section-modal'); m.classList.add('hidden'); m.classList.remove('flex'); }
        function handleEditalSectionSubmit(e) {
            e.preventDefault();
            const editId = document.getElementById('edital-section-edit-id').value;
            const name = document.getElementById('edital-section-name-input').value.trim(); if (!name) return;
            if (editId) { const sec = editalSections.find(s => s.id === editId); if (sec) { sec.name = name; sec.color = editalSectionSelectedColor; } }
            else editalSections.push({ id: 'edsec-' + Date.now(), name, subtitle: 'Extra', col1Label: 'Disciplina 1', col2Label: 'Disciplina 2', color: editalSectionSelectedColor, expanded: true, rows: [{ id: 'edrow-' + (Date.now() + 1), dateLabel: '', weekdayLabel: '', disc1: createDisciplineSlot('', 'video', 0), disc2: createDisciplineSlot('', 'video', 0) }] });
            saveEditalSections(); renderEditalSections(); closeEditalSectionModal();
        }
        function toggleEditalSectionExpand(id) { const s = editalSections.find(x => x.id === id); if (s) { s.expanded = !s.expanded; saveEditalSections(); renderEditalSections(); } }
        function deleteEditalSection(id) { editalSections = editalSections.filter(x => x.id !== id); saveEditalSections(); renderEditalSections(); }
        function addEditalRow(sectionId) {
            const sec = editalSections.find(s => s.id === sectionId); if (!sec) return;
            sec.expanded = true;
            sec.rows.push({ id: 'edrow-' + Date.now(), dateLabel: '', weekdayLabel: '', disc1: createDisciplineSlot('', 'video', 0), disc2: createDisciplineSlot('', 'video', 0) });
            saveEditalSections(); renderEditalSections();
        }
        function updateEditalRowDate(sId, rId, field, val) { const r = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId); if (r) { r[field] = val; saveEditalSections(); } }
        function updateEditalSlotTitle(sId, rId, k, val) { const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (sl) { sl.title = val; saveEditalSections(); } }
        function updateEditalSlotMaterial(sId, rId, k, val) { const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (sl) { sl.materialType = val; saveEditalSections(); renderEditalSections(); } }
        function updateEditalSlotLink(sId, rId, k, val) { const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (sl) { sl.link = val; saveEditalSections(); } }
        function openEditalSlotExternalLink(sId, rId, k) { const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (sl && sl.link) window.open(normalizeUrl(sl.link), '_blank', 'noopener,noreferrer'); }
        function deleteEditalRow(sId, rId) { const sec = editalSections.find(s => s.id === sId); if (sec) { sec.rows = sec.rows.filter(r => r.id !== rId); saveEditalSections(); renderEditalSections(); } }

        function setEditalSlotStars(sId, rId, k, clickedStar) {
            const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k];
            if (!sl) return;
            const current = Number(sl.stars) || 0;
            sl.stars = current === clickedStar ? 0 : clickedStar;
            saveEditalSections();
            renderEditalSections();
        }

        function lockEditalSlotChecklist(sId, rId, k) {
            const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (!sl || sl.studied) return;
            sl.studied = true; sl.studiedDate = getLocalDateStr(0); sl.completedBoxes = 0;
            recordStudyActivityToday(); saveEditalSections(); renderEditalSections();
            showToast('Checklist marcado! Contagem de revisão iniciada (3, 7 e 14 dias).');
        }
        function toggleEditalSlotReviewBox(sId, rId, k, idx) {
            const sl = editalSections.find(s => s.id === sId)?.rows.find(x => x.id === rId)?.[k]; if (!sl || !sl.studied) return;
            const cur = Math.min(2, Math.max(0, Number(sl.completedBoxes) || 0));
            if (idx > cur) return;
            if (idx < cur) sl.completedBoxes = idx;
            else if (idx === 0) sl.completedBoxes = 1;
            else if (idx === 1) sl.completedBoxes = 2;
            else { sl.completedBoxes = 0; sl.studiedDate = getLocalDateStr(0); sl.cyclesCount = (sl.cyclesCount || 0) + 1; }
            recordStudyActivityToday(); saveEditalSections(); renderEditalSections();
        }
        function toggleEditalDueFilter() {
            onlyDueEditalRows = !onlyDueEditalRows;
            document.getElementById('edital-due-filter-label').textContent = onlyDueEditalRows ? 'Revisões Hoje: Apenas Vermelhas' : 'Revisões Hoje: Todas';
            renderEditalSections();
        }
        function openEditalNotesModal(sId, rId, k) {
            const sec = editalSections.find(s => s.id === sId);
            const row = sec?.rows.find(r => r.id === rId);
            const sl = row?.[k];
            if (!sl) return;
            activeEditalNotesRef = { sectionId: sId, rowId: rId, slotKey: k };
            document.getElementById('edital-notes-section-name').textContent = sec.name;
            document.getElementById('edital-notes-row-title').textContent = sl.title || 'Anotação';
            const ta = document.getElementById('edital-notes-textarea');
            ta.value = sl.notes || '';
            updateEditalNotesCharCounter(ta.value);

            const m = document.getElementById('edital-notes-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
            lucide.createIcons();
            setTimeout(() => ta.focus(), 50);
        }

        function handleEditalNotesChange(v) {
            updateEditalNotesCharCounter(v);
            if (!activeEditalNotesRef) return;
            const sl = editalSections.find(s => s.id === activeEditalNotesRef.sectionId)?.rows.find(r => r.id === activeEditalNotesRef.rowId)?.[activeEditalNotesRef.slotKey];
            if (sl) { sl.notes = v; saveEditalSections(); }
        }

        function updateEditalNotesCharCounter(s) {
            const el = document.getElementById('edital-notes-counter');
            if (el) el.textContent = `${s.length} caracteres`;
        }

        function closeEditalNotesModal(notify) {
            const m = document.getElementById('edital-notes-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
            activeEditalNotesRef = null;
            renderEditalSections();
            if (notify) showToast('Anotações salvas!');
        }

        function renderDisciplineSlotCard(sectionId, rowId, slotKey, slot, colorObj) {
            const rev = evaluateSlotReviewState(slot);
            const mat = slot.materialType || 'video';
            const hasLink = Boolean(slot.link && slot.link.trim());
            const hasNotes = Boolean(slot.notes && slot.notes.trim());
            const currentStars = [1, 2, 3].includes(Number(slot.stars)) ? Number(slot.stars) : 0;

            const starBorderClass = currentStars === 3
                ? 'knowledge-star-3'
                : (currentStars === 2 ? 'knowledge-star-2' : (currentStars === 1 ? 'knowledge-star-1' : colorObj.border));

            const starTooltip = (n) => {
                if (n === 1) return '1 Estrela (Laranja): Conteúdo conhecido / já estudado sem muita importância';
                if (n === 2) return '2 Estrelas (Vermelho): Conheço, mas exige cuidado / erro questões';
                return '3 Estrelas (Dourado): Muita dificuldade / erro tudo / precisa de aulas extras';
            };

            const starActiveColor = (n) => {
                if (currentStars < n) return 'text-slate-600 hover:text-slate-300';
                if (currentStars === 3) return 'text-amber-300 drop-shadow-[0_0_6px_rgba(250,204,21,0.7)]';
                if (currentStars === 2) return 'text-rose-400 drop-shadow-[0_0_6px_rgba(244,63,94,0.65)]';
                return 'text-orange-400 drop-shadow-[0_0_6px_rgba(251,146,60,0.65)]';
            };

            const boxesHtml = rev.boxes.map((b) => {
                let cls = 'w-6 h-6 rounded-md text-[10px] font-extrabold flex items-center justify-center border transition-all ';
                let title = `Revisão ${b.target}d`;
                if (!rev.isStudied || b.state === 'inactive' || b.state === 'waiting') { cls += 'bg-slate-900/80 border-slate-700/70 text-slate-500 cursor-not-allowed opacity-55'; title = `Ciclo ${b.target}d (aguardando checklist ou etapa anterior)`; }
                else if (b.state === 'done') { cls += 'bg-emerald-500 border-emerald-400 text-slate-950 shadow-sm cursor-pointer'; title = `Ciclo ${b.target}d concluído (clique para desfazer)`; }
                else if (b.state === 'due-red') { cls += 'bg-rose-600 border-rose-300 text-white review-due-red cursor-pointer font-black'; title = `REVISÃO HOJE (${b.target}d)! Clique para concluir`; }
                else { cls += 'bg-slate-900 border-cyan-400/60 text-cyan-300 hover:bg-cyan-500/20 cursor-pointer'; title = `Pronto para marcar ${b.target}d`; }
                return `<button type="button" onclick="toggleEditalSlotReviewBox('${sectionId}', '${rowId}', '${slotKey}', ${b.index})" title="${title}" class="${cls}">${b.target}d</button>`;
            }).join('');

            return `
                <div class="rounded-xl bg-slate-950/65 border-2 ${starBorderClass} p-3 flex flex-col justify-between gap-2.5 transition-all">
                    <div class="flex items-start gap-2">
                        <button type="button" onclick="lockEditalSlotChecklist('${sectionId}', '${rowId}', '${slotKey}')" title="${slot.studied ? 'Estudado e travado' : 'Marcar como estudado'}" class="mt-0.5 w-5 h-5 rounded-md flex items-center justify-center shrink-0 transition-all ${slot.studied ? 'bg-emerald-500 text-slate-950 cursor-default' : 'bg-slate-900 hover:bg-emerald-500/20 border border-slate-600 hover:border-emerald-400 text-transparent hover:text-emerald-300'}"><i data-lucide="check" class="w-3.5 h-3.5 stroke-[3]"></i></button>
                        <textarea rows="2" oninput="updateEditalSlotTitle('${sectionId}', '${rowId}', '${slotKey}', this.value)" placeholder="Nome da disciplina e conteúdo..." class="flex-1 min-w-0 bg-transparent text-xs sm:text-sm font-medium focus:outline-none focus:text-cyan-300 resize-none leading-snug ${slot.studied ? 'text-emerald-200/90' : 'text-slate-100'}">${escapeHTML(slot.title || '')}</textarea>
                        
                        <!-- Seletor de 3 Estrelas de Conhecimento -->
                        <div class="flex flex-col items-center gap-0.5 shrink-0 bg-slate-900/75 border border-slate-700/60 rounded-lg px-1 py-1" title="Classifique seu nível de dificuldade (1★ Laranja, 2★ Vermelho, 3★ Dourado)">
                            ${[3, 2, 1].map(n => `
                                <button type="button" onclick="setEditalSlotStars('${sectionId}', '${rowId}', '${slotKey}', ${n})" title="${starTooltip(n)}" class="text-xs leading-none transition-transform hover:scale-125 ${starActiveColor(n)}">
                                    ★
                                </button>
                            `).join('')}
                        </div>
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-800/80">
                        <div class="flex items-center gap-1.5 flex-wrap">
                            <select onchange="updateEditalSlotMaterial('${sectionId}', '${rowId}', '${slotKey}', this.value)" class="border rounded-lg px-2 py-1 text-[11px] font-semibold focus:outline-none cursor-pointer">
                                <option value="video" ${mat === 'video' ? 'selected' : ''}>🎥 Vídeo</option>
                                <option value="pdf" ${mat === 'pdf' ? 'selected' : ''}>📄 PDF</option>
                                <option value="anotacao" ${mat === 'anotacao' ? 'selected' : ''}>📝 Nota</option>
                            </select>
                            ${mat !== 'anotacao' ? `<div class="flex items-center gap-1"><input type="text" value="${escapeHTML(slot.link || '')}" oninput="updateEditalSlotLink('${sectionId}', '${rowId}', '${slotKey}', this.value)" placeholder="Link..." class="w-[105px] border rounded-lg px-2 py-1 text-[11px] focus:outline-none"><button type="button" onclick="openEditalSlotExternalLink('${sectionId}', '${rowId}', '${slotKey}')" class="p-1 rounded-lg ${hasLink ? 'bg-cyan-500/20 text-cyan-300 border border-cyan-500/40' : 'bg-slate-900 text-slate-600 border border-slate-800'}"><i data-lucide="external-link" class="w-3 h-3"></i></button></div>` : ''}
                            <button type="button" onclick="openEditalNotesModal('${sectionId}', '${rowId}', '${slotKey}')" class="inline-flex items-center gap-1 px-2 py-1 rounded-lg text-[11px] font-semibold border transition-all ${hasNotes ? 'bg-amber-500/15 border-amber-500/40 text-amber-300' : 'bg-slate-900 border-slate-700/80 text-slate-400 hover:text-amber-300'}"><i data-lucide="notebook-pen" class="w-3 h-3"></i><span>${hasNotes ? 'Ver Nota' : 'Nota'}</span></button>
                        </div>
                        <div class="flex items-center gap-1">${boxesHtml}</div>
                    </div>
                </div>
            `;
        }

        function renderEditalSections() {
            const container = document.getElementById('edital-sections-list');
            const summaryBadge = document.getElementById('edital-summary-badge');
            if (!container) return;

            let totalRows = 0; let totalSlots = 0;
            editalSections.forEach(sec => { totalRows += (sec.rows || []).length; (sec.rows || []).forEach(r => { if (r.disc1?.title?.trim()) totalSlots++; if (r.disc2?.title?.trim()) totalSlots++; }); });
            if (summaryBadge) summaryBadge.textContent = `${editalSections.length} seções • ${totalRows} dias • ${totalSlots} tópicos`;

            container.innerHTML = editalSections.map(sec => {
                const colorObj = SUBJECT_COLORS.find(c => c.id === sec.color) || SUBJECT_COLORS[0];
                const isExpanded = sec.expanded !== false;
                let studiedCount = 0; let secTotalSlots = 0; let dueSecCount = 0;
                (sec.rows || []).forEach(r => { ['disc1', 'disc2'].forEach(k => { if (r[k]?.title?.trim()) { secTotalSlots++; if (r[k].studied) studiedCount++; } if (evaluateSlotReviewState(r[k]).isDueToday) dueSecCount++; }); });
                const pct = secTotalSlots > 0 ? Math.round((studiedCount / secTotalSlots) * 100) : 0;
                let rowsToRender = sec.rows || [];
                if (onlyDueEditalRows) rowsToRender = rowsToRender.filter(r => evaluateSlotReviewState(r.disc1).isDueToday || evaluateSlotReviewState(r.disc2).isDueToday);

                return `
                    <section class="glass-panel rounded-2xl overflow-hidden shadow-xl animate-pop">
                        <div class="px-4 sm:px-5 py-3.5 bg-slate-950/70 border-b border-slate-800/90 flex flex-wrap items-center justify-between gap-3">
                            <button type="button" onclick="toggleEditalSectionExpand('${sec.id}')" class="flex items-center gap-3 text-left flex-1 min-w-[240px] group">
                                <span class="w-8 h-8 rounded-xl bg-slate-900 border ${colorObj.border} flex items-center justify-center text-slate-300 group-hover:text-white"><i data-lucide="${isExpanded ? 'chevron-down' : 'chevron-right'}" class="w-4 h-4"></i></span>
                                <span class="w-3 h-3 rounded-full ${colorObj.dot} shrink-0"></span>
                                <div class="min-w-0">
                                    <div class="flex flex-wrap items-center gap-2">
                                        <h3 class="text-sm sm:text-base font-bold text-white truncate">${escapeHTML(sec.name)}</h3>
                                        ${dueSecCount > 0 ? `<span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold bg-rose-600 text-white animate-pulse">${dueSecCount} revisão hoje</span>` : ''}
                                    </div>
                                    <p class="text-[11px] text-slate-400">${studiedCount}/${secTotalSlots} estudados (${pct}%)</p>
                                </div>
                            </button>
                            <div class="flex items-center gap-2">
                                <div class="hidden sm:block w-24 h-2 rounded-full bg-slate-900 border border-slate-800 overflow-hidden"><div class="h-full ${colorObj.dot} transition-all duration-300" style="width: ${pct}%"></div></div>
                                <button type="button" onclick="openEditEditalSectionModal('${sec.id}')" class="p-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-400 hover:text-cyan-400 border border-slate-800"><i data-lucide="pencil" class="w-3.5 h-3.5"></i></button>
                                <button type="button" onclick="deleteEditalSection('${sec.id}')" class="p-2 rounded-xl bg-slate-900 hover:bg-rose-500/20 text-slate-400 hover:text-rose-400 border border-slate-800"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                            </div>
                        </div>

                        ${isExpanded ? `
                            <div class="divide-y divide-slate-800/70">
                                ${rowsToRender.map(row => `
                                    <div id="edital-row-${row.id}" class="p-3 sm:p-4 hover:bg-slate-900/40 transition-colors grid grid-cols-1 xl:grid-cols-[110px_1fr_1fr] gap-3 items-stretch">
                                        <div class="flex flex-col items-center justify-center text-center gap-2 bg-slate-950/60 border border-slate-800/80 rounded-xl p-2.5">
                                            <div class="flex flex-col items-center justify-center gap-1.5 w-full">
                                                <input type="text" value="${escapeHTML(row.dateLabel || '')}" oninput="updateEditalRowDate('${sec.id}', '${row.id}', 'dateLabel', this.value)" placeholder="DD/MM" class="w-20 border rounded-lg px-2 py-1 text-xs font-bold text-cyan-300 text-center focus:outline-none">
                                                <input type="text" value="${escapeHTML(row.weekdayLabel || '')}" oninput="updateEditalRowDate('${sec.id}', '${row.id}', 'weekdayLabel', this.value)" placeholder="Dia" class="w-16 border rounded-lg px-1.5 py-1 text-[11px] font-semibold text-slate-300 text-center focus:outline-none">
                                            </div>
                                            <button type="button" onclick="deleteEditalRow('${sec.id}', '${row.id}')" title="Excluir linha" class="self-center p-1.5 rounded-lg text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 transition-colors"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                                        </div>
                                        <div>${renderDisciplineSlotCard(sec.id, row.id, 'disc1', row.disc1 || createDisciplineSlot(), colorObj)}</div>
                                        <div>${renderDisciplineSlotCard(sec.id, row.id, 'disc2', row.disc2 || createDisciplineSlot(), colorObj)}</div>
                                    </div>
                                `).join('')}
                            </div>
                            <div class="px-4 py-3 bg-slate-950/50 border-t border-slate-800/70">
                                <button type="button" onclick="addEditalRow('${sec.id}')" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-900 hover:bg-emerald-500/15 text-emerald-300 border border-slate-700 hover:border-emerald-500/40 transition-all"><i data-lucide="plus" class="w-3.5 h-3.5 stroke-[2.5]"></i><span>Adicionar Novo Dia / Conteúdo</span></button>
                            </div>
                        ` : ''}
                    </section>
                `;
            }).join('');

            lucide.createIcons();
        }

        // ==========================================
        // TELA CHEIA, TOAST & ESCAPE HTML
        // ==========================================
        function togglePresentationMode() {
            const docEl = document.documentElement;
            if (!document.fullscreenElement) {
                if (docEl.requestFullscreen) docEl.requestFullscreen().catch(() => {});
            } else {
                if (document.exitFullscreen) document.exitFullscreen();
            }
        }

        document.addEventListener('fullscreenchange', () => {
            const icon = document.getElementById('fullscreen-icon');
            const text = document.getElementById('fullscreen-text');
            if (!icon || !text) return;
            if (document.fullscreenElement) { icon.setAttribute('data-lucide', 'minimize-2'); text.textContent = 'Sair'; }
            else { icon.setAttribute('data-lucide', 'maximize-2'); text.textContent = 'Apresentação'; }
            lucide.createIcons();
        });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                if (!document.getElementById('simulado-generator-modal').classList.contains('hidden')) closeSimuladoGeneratorDialog();
                else if (!document.getElementById('edital-notes-modal').classList.contains('hidden')) closeEditalNotesModal(false);
                else if (!document.getElementById('edital-section-modal').classList.contains('hidden')) closeEditalSectionModal();
                else if (!document.getElementById('simulado-modal').classList.contains('hidden')) closeSimuladoModal();
                else if (!document.getElementById('countdown-modal').classList.contains('hidden')) closeCountdownModal();
                else if (!document.getElementById('focus-presets-modal').classList.contains('hidden')) closeFocusPresetsModal();
                else if (!document.getElementById('habits-editor-modal').classList.contains('hidden')) closeHabitsEditorModal();
                else if (!document.getElementById('settings-modal').classList.contains('hidden')) closeSettingsModal();
                else if (!document.getElementById('postit-modal').classList.contains('hidden')) closePostitModal();
                else if (!document.getElementById('link-modal').classList.contains('hidden')) closeLinkModal();
            }
        });

        function showToast(msg) {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const toast = document.createElement('div');
            toast.className = 'glass-panel-strong text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-2xl flex items-center gap-2 animate-pop pointer-events-auto';
            toast.innerHTML = `<i data-lucide="info" class="w-4 h-4 text-cyan-400"></i><span>${escapeHTML(msg)}</span>`;
            container.appendChild(toast);
            lucide.createIcons();
            setTimeout(() => { toast.style.opacity = '0'; toast.style.transition = 'opacity 0.3s ease'; setTimeout(() => toast.remove(), 300); }, 2800);
        }

        function escapeHTML(str) {
            return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
        }
    </script>
</body>
</html>
