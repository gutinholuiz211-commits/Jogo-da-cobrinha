# Jogo-da-cobrinha
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Snake Arena Pro - Jogo da Cobrinha</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }
        body {
            font-family: 'Inter', sans-serif;
            background: radial-gradient(circle at top, #1e293b 0%, #0f172a 100%);
            color: #f8fafc;
            overflow-x: hidden;
            touch-action: manipulation;
        }
        h1, h2, h3, .font-display {
            font-family: 'Fredoka', sans-serif;
        }
        .glass-panel {
            background: rgba(30, 41, 59, 0.85);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.12);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
        }
        .btn-arcade {
            transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.35);
        }
        .btn-arcade:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.35);
        }
        .secret-item {
            transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.2s;
            cursor: pointer;
        }
        .secret-item:hover {
            transform: scale(1.12);
        }
        .secret-item:active {
            transform: scale(0.92);
        }
        .secret-pulse {
            animation: popGlow 0.35s ease-out;
        }
        @keyframes popGlow {
            0% { transform: scale(1); filter: brightness(1); }
            50% { transform: scale(1.28); filter: brightness(1.5); }
            100% { transform: scale(1); filter: brightness(1); }
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-5px); }
        }
        .animate-float {
            animation: floatSlow 2.6s ease-in-out infinite;
        }
        canvas {
            display: block;
            border-radius: 16px;
            background: #0b1120;
            box-shadow: inset 0 0 30px rgba(0,0,0,0.7), 0 10px 25px rgba(0,0,0,0.5);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.5); }
        ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.35); border-radius: 999px; }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-between p-2 sm:p-4">

    <!-- Notificação Flutuante (Toast) -->
    <div id="toast-container" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 flex flex-col items-center gap-2 pointer-events-none w-full max-w-md px-4"></div>

    <!-- Barra Superior Global -->
    <header class="w-full max-w-4xl flex items-center justify-between glass-panel rounded-2xl px-4 py-2.5 mb-2">
        <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-400 to-teal-600 flex items-center justify-center shadow-lg text-xl">
                🐍
            </div>
            <div>
                <span class="font-display font-bold text-lg sm:text-xl tracking-wide bg-gradient-to-r from-emerald-300 via-teal-200 to-amber-300 bg-clip-text text-transparent">
                    SNAKE ARENA
                </span>
            </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-3">
            <!-- Contador de Moedas -->
            <div class="flex items-center gap-2 bg-slate-900/90 border border-amber-500/40 px-3.5 py-1.5 rounded-xl shadow-inner">
                <span class="text-lg">🪙</span>
                <span id="coin-balance" class="font-display font-bold text-amber-400 text-base sm:text-lg">0</span>
            </div>

            <!-- Botão de Som -->
            <button id="btn-mute" onclick="toggleMute()" title="Alternar Som" class="btn-arcade bg-slate-800 hover:bg-slate-700 border border-slate-600/50 w-10 h-10 rounded-xl flex items-center justify-center text-lg">
                🔊
            </button>
        </div>
    </header>

    <!-- ÁREA PRINCIPAL -->
    <main class="w-full max-w-4xl flex-1 flex flex-col items-center justify-center my-auto">

        <!-- ==================== TELA INICIAL ==================== -->
        <section id="screen-home" class="w-full max-w-lg glass-panel rounded-3xl p-5 sm:p-7 flex flex-col items-center text-center">
            <h1 class="font-display text-3xl sm:text-4xl font-bold text-white mb-1">Jogo da Cobrinha</h1>
            <p class="text-slate-400 text-xs sm:text-sm mb-5">Coma maçãs (+10 🪙), desbloqueie skins e desafie amigos!</p>

            <!-- COBRINHA INTERATIVA DO CÓDIGO SECRETO (3 BOLINHAS + 1 MAÇÃ) -->
            <div class="w-full bg-slate-900/80 border border-slate-700/80 rounded-2xl p-4 mb-6 relative overflow-hidden">
                <div class="flex items-center justify-center gap-3 sm:gap-5 py-2 animate-float">
                    <!-- Bolinha 1 (Cabeça) -->
                    <div id="secret-ball-1" onclick="handleSecretClick('ball1', this)" title="1ª Bolinha (Cabeça)"
                         class="secret-item relative w-14 h-14 sm:w-16 sm:h-16 rounded-full bg-gradient-to-br from-emerald-400 to-emerald-600 border-2 border-emerald-200 shadow-lg flex items-center justify-center">
                        <!-- Olhinhos fofos -->
                        <div class="flex gap-1.5 -mt-1">
                            <div class="w-2.5 h-2.5 bg-white rounded-full flex items-center justify-center">
                                <div class="w-1.5 h-1.5 bg-slate-900 rounded-full"></div>
                            </div>
                            <div class="w-2.5 h-2.5 bg-white rounded-full flex items-center justify-center">
                                <div class="w-1.5 h-1.5 bg-slate-900 rounded-full"></div>
                            </div>
                        </div>
                        <span class="absolute -bottom-5 text-[10px] font-bold text-emerald-400/80">1ª</span>
                    </div>

                    <!-- Bolinha 2 (Meio) -->
                    <div id="secret-ball-2" onclick="handleSecretClick('ball2', this)" title="Bolinha do Meio"
                         class="secret-item relative w-12 h-12 sm:w-14 sm:h-14 rounded-full bg-gradient-to-br from-emerald-500 to-teal-600 border-2 border-emerald-300/80 shadow-md flex items-center justify-center">
                        <div class="w-3 h-3 rounded-full bg-emerald-300/30"></div>
                        <span class="absolute -bottom-5 text-[10px] font-bold text-slate-400">Meio</span>
                    </div>

                    <!-- Bolinha 3 (Rabo) -->
                    <div id="secret-ball-3" onclick="handleSecretClick('ball3', this)" title="3ª Bolinha (Rabo)"
                         class="secret-item relative w-10 h-10 sm:w-12 sm:h-12 rounded-full bg-gradient-to-br from-teal-500 to-teal-700 border-2 border-teal-300/70 shadow-md flex items-center justify-center">
                        <div class="w-2 h-2 rounded-full bg-teal-200/40"></div>
                        <span class="absolute -bottom-5 text-[10px] font-bold text-slate-400">3ª</span>
                    </div>

                    <!-- Separador visual sutil -->
                    <div class="w-2 h-2 rounded-full bg-slate-700 mx-0.5"></div>

                    <!-- Maçã -->
                    <div id="secret-apple" onclick="handleSecretClick('apple', this)" title="Maçã"
                         class="secret-item relative w-14 h-14 sm:w-16 sm:h-16 rounded-2xl bg-rose-500/15 border-2 border-rose-400/50 shadow-lg flex items-center justify-center text-3xl sm:text-4xl">
                        🍎
                        <span class="absolute -bottom-5 text-[10px] font-bold text-rose-400">Maçã</span>
                    </div>
                </div>
                <div class="mt-4 text-[11px] text-slate-500 flex items-center justify-center gap-1.5">
                    <span>✨ Toque nas bolinhas e na maçã na ordem secreta...</span>
                    <span id="secret-status-badge" class="hidden text-amber-400 font-bold">(Resgatado ✓)</span>
                </div>
            </div>

            <!-- Botões Principais -->
            <div class="w-full flex flex-col gap-3">
                <button onclick="startSinglePlayer()" class="btn-arcade w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-white font-display font-bold text-lg sm:text-xl flex items-center justify-center gap-3">
                    <span>🎮</span>
                    <span>1 Jogador (Solo)</span>
                </button>

                <button onclick="openMultiplayerMenu()" class="btn-arcade w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-400 hover:to-purple-500 text-white font-display font-bold text-lg sm:text-xl flex items-center justify-center gap-3">
                    <span>📡</span>
                    <span>Multiplayer (Até 3 Jogadores)</span>
                </button>

                <button onclick="openShop()" class="btn-arcade w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-amber-500 to-orange-600 hover:from-amber-400 hover:to-orange-500 text-white font-display font-bold text-lg sm:text-xl flex items-center justify-center gap-3">
                    <span>🎨</span>
                    <span>Loja de Skins</span>
                </button>
            </div>
        </section>

        <!-- ==================== LOJA DE SKINS ==================== -->
        <section id="screen-shop" class="hidden w-full max-w-3xl glass-panel rounded-3xl p-5 sm:p-6 flex flex-col">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-amber-300">🎨 Loja de Skins</h2>
                    <p class="text-xs sm:text-sm text-slate-400">Personalize sua cobrinha! Cada maçã vale +10 moedas.</p>
                </div>
                <button onclick="showScreen('screen-home')" class="btn-arcade px-4 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-sm font-bold">
                    ← Voltar
                </button>
            </div>

            <div id="shop-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 max-h-[62vh] overflow-y-auto pr-1">
                <!-- Cards gerados via JS -->
            </div>
        </section>

        <!-- ==================== MENU MULTIPLAYER ==================== -->
        <section id="screen-multiplayer" class="hidden w-full max-w-xl glass-panel rounded-3xl p-5 sm:p-7 flex flex-col">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-indigo-300">📡 Arena Multiplayer</h2>
                    <p class="text-xs sm:text-sm text-slate-400">Até 3 jogadores no mesmo Wi-Fi / Sala ou Mesmo Aparelho</p>
                </div>
                <button onclick="leaveMultiplayerAndGoHome()" class="btn-arcade px-4 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-sm font-bold">
                    ← Voltar
                </button>
            </div>

            <!-- Escolha do Modo de Regras -->
            <div class="mb-5">
                <label class="block text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">1. Escolha o Modo de Jogo:</label>
                <div class="grid grid-cols-2 gap-3">
                    <button id="mp-mode-normal" onclick="selectMpSubmode('normal')" class="p-3.5 rounded-2xl border-2 border-emerald-400 bg-emerald-500/20 text-left transition">
                        <div class="font-display font-bold text-base sm:text-lg text-emerald-300">🍎 Modo Normal</div>
                        <p class="text-[11px] text-slate-300 mt-1 leading-snug">Coma maçãs (+10 🪙) e sobreviva! Não bata nas paredes ou em outras cobras.</p>
                    </button>

                    <button id="mp-mode-pvp" onclick="selectMpSubmode('pvp')" class="p-3.5 rounded-2xl border-2 border-slate-700 bg-slate-800/60 text-left transition">
                        <div class="font-display font-bold text-base sm:text-lg text-rose-400">⚔️ Modo PVP</div>
                        <p class="text-[11px] text-slate-300 mt-1 leading-snug"><b>Regra especial:</b> Quem encostar o <b>RABO</b> na <b>CABEÇA</b> do outro vence!</p>
                    </button>
                </div>
            </div>

            <!-- Abas: Mesma Tela vs Mesmo Wi-Fi (Sala Online P2P) -->
            <div class="mb-4">
                <label class="block text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">2. Como vocês vão jogar?</label>
                <div class="grid grid-cols-2 gap-2 bg-slate-900/90 p-1.5 rounded-2xl border border-slate-700">
                    <button id="tab-wifi" onclick="switchMpTab('wifi')" class="py-2 px-3 rounded-xl font-bold text-xs sm:text-sm bg-indigo-600 text-white shadow">
                        📶 Mesmo Wi-Fi / Sala P2P
                    </button>
                    <button id="tab-local" onclick="switchMpTab('local')" class="py-2 px-3 rounded-xl font-bold text-xs sm:text-sm text-slate-400 hover:text-white">
                        📱 Mesmo Aparelho (Offline)
                    </button>
                </div>
            </div>

            <!-- Painel Wi-Fi / P2P (PeerJS) -->
            <div id="panel-mp-wifi" class="bg-slate-900/70 border border-slate-700/80 rounded-2xl p-4 flex flex-col gap-4">
                <div id="wifi-setup-controls" class="flex flex-col gap-3">
                    <button onclick="createWifiRoom()" class="btn-arcade w-full py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 font-display font-bold text-base text-white">
                        ➕ Criar Sala (Host)
                    </button>

                    <div class="flex items-center gap-2">
                        <div class="h-px bg-slate-700 flex-1"></div>
                        <span class="text-xs text-slate-500 font-bold">OU ENTRAR EM SALA</span>
                        <div class="h-px bg-slate-700 flex-1"></div>
                    </div>

                    <div class="flex gap-2">
                        <input id="join-room-code" type="text" maxlength="5" placeholder="CÓDIGO (EX: A4B9)"
                               class="flex-1 bg-slate-800 border border-slate-600 rounded-xl px-4 py-2.5 text-center font-display font-bold text-lg uppercase tracking-widest text-white focus:outline-none focus:border-indigo-400">
                        <button onclick="joinWifiRoom()" class="btn-arcade px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 font-display font-bold text-white">
                            Entrar
                        </button>
                    </div>
                    <p class="text-[11px] text-slate-400 text-center">
                        Conecte até 3 dispositivos no mesmo Wi-Fi ou internet usando o código da sala!
                    </p>
                </div>

                <!-- Lobby da Sala Criada / Conectada -->
                <div id="wifi-lobby-box" class="hidden flex flex-col gap-3">
                    <div class="flex items-center justify-between bg-slate-800 px-4 py-3 rounded-xl border border-indigo-500/40">
                        <div>
                            <span class="text-[11px] text-slate-400 block">CÓDIGO DA SALA:</span>
                            <span id="display-room-code" class="font-display font-bold text-2xl tracking-widest text-amber-300">----</span>
                        </div>
                        <button onclick="copyRoomCode()" class="btn-arcade px-3 py-1.5 rounded-lg bg-slate-700 hover:bg-slate-600 text-xs font-bold">
                            📋 Copiar
                        </button>
                    </div>

                    <div class="bg-slate-800/60 rounded-xl p-3">
                        <div class="text-xs font-bold text-slate-400 mb-2">Jogadores na Sala (<span id="lobby-player-count">1</span>/3):</div>
                        <ul id="lobby-players-list" class="flex flex-col gap-1.5 text-sm">
                            <!-- Lista dinâmica -->
                        </ul>
                    </div>

                    <div id="host-start-area">
                        <button onclick="hostStartWifiGame()" class="btn-arcade w-full py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 font-display font-bold text-lg text-white">
                            🚀 Iniciar Partida Agora!
                        </button>
                    </div>
                    <div id="client-wait-msg" class="hidden text-center text-xs text-indigo-300 font-semibold py-2 animate-pulse">
                        Aguardando o líder da sala iniciar a partida...
                    </div>
                </div>
            </div>

            <!-- Painel Mesmo Aparelho (Local Offline 2 ou 3 Jogadores) -->
            <div id="panel-mp-local" class="hidden bg-slate-900/70 border border-slate-700/80 rounded-2xl p-4 flex flex-col gap-4">
                <div>
                    <label class="block text-xs font-bold text-slate-300 mb-2">Quantidade de Jogadores no Aparelho:</label>
                    <div class="grid grid-cols-2 gap-3">
                        <button id="local-count-2" onclick="selectLocalCount(2)" class="py-2.5 rounded-xl border-2 border-indigo-400 bg-indigo-500/20 font-display font-bold text-base">
                            👥 2 Jogadores
                        </button>
                        <button id="local-count-3" onclick="selectLocalCount(3)" class="py-2.5 rounded-xl border-2 border-slate-700 bg-slate-800 font-display font-bold text-base">
                            👥 3 Jogadores
                        </button>
                    </div>
                </div>

                <div class="bg-slate-800/80 rounded-xl p-3 text-xs text-slate-300 space-y-1">
                    <div class="font-bold text-amber-300 mb-1">Controles no Teclado (ou Botões na Tela):</div>
                    <div>🟢 <b>Jogador 1:</b> Setas (⬆️⬇️⬅️➡️)</div>
                    <div>🔵 <b>Jogador 2:</b> Teclas W, A, S, D</div>
                    <div id="p3-controls-hint" class="hidden">🟣 <b>Jogador 3:</b> Teclas I, J, K, L</div>
                </div>

                <button onclick="startLocalMultiplayer()" class="btn-arcade w-full py-3.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 font-display font-bold text-lg text-white">
                    ▶️ Jogar Agora (Offline)
                </button>
            </div>
        </section>

        <!-- ==================== TELA DO JOGO (ARENA) ==================== -->
        <section id="screen-game" class="hidden w-full flex flex-col items-center">
            <!-- Placar / Status da Partida -->
            <div class="w-full max-w-2xl flex flex-wrap items-center justify-between gap-2 glass-panel rounded-2xl px-4 py-2 mb-2">
                <div class="flex items-center gap-3">
                    <span id="game-mode-badge" class="px-2.5 py-1 rounded-lg bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 font-bold text-xs">
                        1 JOGADOR
                    </span>
                    <div id="scoreboard-container" class="flex items-center gap-3 text-xs sm:text-sm font-bold">
 
