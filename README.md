<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>⚡ Simulador de Circuitos Elétricos 2D</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            background: #0a0e17;
            color: #e8edf5;
            height: 100vh;
            overflow: hidden;
            user-select: none;
        }
        #app {
            display: flex;
            height: 100vh;
            width: 100vw;
        }

        /* Sidebar */
        #sidebar {
            width: 290px;
            min-width: 290px;
            background: #111827;
            border-right: 1px solid #1f2937;
            display: flex;
            flex-direction: column;
            z-index: 10;
        }
        #sidebar-header {
            padding: 12px 16px;
            background: #0f172a;
            border-bottom: 1px solid #1f2937;
            display: flex;
            align-items: center;
            gap: 10px;
            flex-shrink: 0;
        }
        #sidebar-header h1 {
            font-size: 17px;
            font-weight: 700;
            background: linear-gradient(135deg, #60a5fa, #a78bfa);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        #sidebar-header .badge {
            font-size: 9px;
            background: #1e293b;
            color: #94a3b8;
            padding: 2px 10px;
            border-radius: 12px;
            border: 1px solid #2d3748;
        }

        .tabs {
            display: flex;
            border-bottom: 1px solid #1f2937;
            background: #0f172a;
            flex-shrink: 0;
        }
        .tab-btn {
            flex: 1;
            padding: 8px 0;
            background: transparent;
            border: none;
            color: #94a3b8;
            font-weight: 600;
            cursor: pointer;
            border-bottom: 2px solid transparent;
            transition: 0.2s;
            font-size: 12px;
        }
        .tab-btn.active {
            color: #60a5fa;
            border-bottom-color: #3b82f6;
            background: #111827;
        }
        .tab-content {
            flex: 1;
            overflow-y: auto;
            padding: 10px 14px 16px;
            display: none;
        }
        .tab-content.active {
            display: block;
        }

        .comp-category {
            margin-bottom: 14px;
        }
        .comp-category-title {
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.6px;
            color: #64748b;
            margin-bottom: 6px;
            font-weight: 600;
        }
        .comp-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(76px, 1fr));
            gap: 5px;
        }
        .comp-item {
            background: #1a2332;
            border: 1px solid #263040;
            border-radius: 8px;
            padding: 4px 2px 3px;
            text-align: center;
            cursor: grab;
            transition: 0.15s;
            position: relative;
        }
        .comp-item:hover {
            background: #1f2a3d;
            border-color: #3b82f6;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(59, 130, 246, 0.2);
        }
        .comp-item:active {
            cursor: grabbing;
        }
        .comp-item .comp-svg {
            width: 48px;
            height: 36px;
            display: block;
            margin: 0 auto;
            pointer-events: none;
        }
        .comp-item .label {
            font-size: 8px;
            color: #c8d0dc;
            display: block;
            margin-top: 1px;
            line-height: 1.2;
        }

        /* Stats */
        .circuit-stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 5px;
            margin-bottom: 10px;
        }
        .stat-card {
            background: #1a2332;
            border: 1px solid #263040;
            border-radius: 6px;
            padding: 6px 4px;
            text-align: center;
        }
        .stat-card .value {
            font-size: 15px;
            font-weight: 700;
        }
        .stat-card .value.green {
            color: #4ade80;
        }
        .stat-card .value.blue {
            color: #60a5fa;
        }
        .stat-card .value.amber {
            color: #fbbf24;
        }
        .stat-card .value.pink {
            color: #f472b6;
        }
        .stat-card .label {
            font-size: 8px;
            color: #94a3b8;
            text-transform: uppercase;
        }

        .btn-run {
            background: #3b82f6;
            border: none;
            border-radius: 6px;
            padding: 7px;
            color: #fff;
            font-weight: 700;
            font-size: 13px;
            cursor: pointer;
            width: 100%;
            transition: 0.2s;
        }
        .btn-run:hover {
            background: #2563eb;
        }
        .btn-danger {
            background: #1e293b;
            border: 1px solid #2d3748;
            border-radius: 6px;
            padding: 7px;
            color: #94a3b8;
            font-weight: 600;
            font-size: 13px;
            cursor: pointer;
            width: 100%;
            transition: 0.2s;
        }
        .btn-danger:hover {
            background: #2d3748;
            color: #ef4444;
            border-color: #ef4444;
        }
        .btn-row {
            display: flex;
            gap: 6px;
            margin-top: 6px;
        }
        .btn-row .btn-run {
            flex: 2;
        }
        .btn-row .btn-danger {
            flex: 1;
        }

        #sim-log {
            margin-top: 8px;
            font-size: 11px;
            color: #64748b;
            background: #0f172a;
            border-radius: 6px;
            padding: 8px 12px;
            border: 1px solid #1f2937;
            line-height: 1.5;
            min-height: 40px;
        }

        /* Q&A */
        .qa-search {
            display: flex;
            gap: 5px;
            margin-bottom: 8px;
        }
        .qa-search input {
            flex: 1;
            background: #1a2332;
            border: 1px solid #263040;
            border-radius: 6px;
            padding: 6px 10px;
            color: #e8edf5;
            font-size: 12px;
            outline: none;
        }
        .qa-search input:focus {
            border-color: #3b82f6;
        }
        .qa-search button {
            background: #3b82f6;
            border: none;
            border-radius: 6px;
            padding: 0 14px;
            color: #fff;
            font-weight: 600;
            cursor: pointer;
            font-size: 12px;
        }
        .qa-questions {
            display: flex;
            flex-direction: column;
            gap: 4px;
            margin-bottom: 8px;
            max-height: 180px;
            overflow-y: auto;
        }
        .qa-q {
            background: #1a2332;
            border: 1px solid #263040;
            border-radius: 5px;
            padding: 6px 10px;
            cursor: pointer;
            font-size: 11px;
            color: #d1d9e6;
        }
        .qa-q .a {
            display: none;
            margin-top: 4px;
            color: #94a3b8;
            border-top: 1px solid #263040;
            padding-top: 4px;
            font-size: 11px;
        }
        .qa-q.open .a {
            display: block;
        }
        .qa-custom textarea {
            width: 100%;
            background: #1a2332;
            border: 1px solid #263040;
            border-radius: 5px;
            padding: 6px 10px;
            color: #e8edf5;
            font-size: 11px;
            resize: vertical;
            min-height: 44px;
            font-family: inherit;
            outline: none;
        }
        .qa-custom textarea:focus {
            border-color: #3b82f6;
        }
        .qa-custom .btn-row {
            display: flex;
            gap: 5px;
            margin-top: 4px;
        }
        .qa-custom .btn-row button {
            flex: 1;
            padding: 5px;
            border: none;
            border-radius: 5px;
            font-weight: 600;
            font-size: 11px;
            cursor: pointer;
        }
        .btn-ask {
            background: #3b82f6;
            color: #fff;
        }
        .btn-clear {
            background: #1e293b;
            color: #94a3b8;
        }
        .qa-answer-box {
            background: #0f172a;
            border: 1px solid #1f2937;
            border-radius: 5px;
            padding: 8px 12px;
            margin-top: 6px;
            font-size: 12px;
            line-height: 1.5;
            color: #d1d9e6;
            min-height: 36px;
        }

        /* Work area */
        #workarea {
            flex: 1;
            position: relative;
            background: #0a0e17;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        #canvas-container {
            flex: 1;
            position: relative;
            background: #0a0e17;
        }
        #canvas-container canvas {
            display: block;
            width: 100%;
            height: 100%;
            background: #0f1520;
            cursor: default;
        }

        /* Oscilloscope */
        #oscilloscope {
            height: 120px;
            min-height: 120px;
            background: #0a0e17;
            border-top: 1px solid #1f2937;
            display: flex;
            align-items: center;
            padding: 0 12px;
            gap: 12px;
            flex-shrink: 0;
        }
        #oscilloscope canvas {
            flex: 1;
            height: 100%;
            background: #0a0e17;
            border-radius: 4px;
        }
        .osc-info {
            display: flex;
            flex-direction: column;
            gap: 2px;
            font-size: 10px;
            color: #94a3b8;
            min-width: 100px;
        }
        .osc-info .val {
            color: #60a5fa;
            font-weight: 600;
            font-size: 12px;
        }
        .osc-info .val.green {
            color: #4ade80;
        }
        .osc-info .val.amber {
            color: #fbbf24;
        }

        /* Controls overlay */
        .work-controls {
            position: absolute;
            bottom: 130px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 6px;
            background: rgba(15, 23, 42, 0.8);
            backdrop-filter: blur(8px);
            padding: 5px 12px;
            border-radius: 10px;
            border: 1px solid #1f2937;
            pointer-events: none;
            z-index: 5;
        }
        .work-controls button {
            pointer-events: auto;
            background: transparent;
            border: 1px solid #2d3748;
            color: #c8d0dc;
            padding: 4px 12px;
            border-radius: 5px;
            font-size: 10px;
            cursor: pointer;
            transition: 0.15s;
            font-weight: 500;
        }
        .work-controls button:hover {
            background: #1f2a3d;
            border-color: #3b82f6;
            color: #fff;
        }
        .work-controls .sep {
            width: 1px;
            background: #1f2937;
        }
        .work-controls button.active {
            border-color: #3b82f6;
            background: #1f2a3d;
            color: #60a5fa;
        }

        .toast {
            position: fixed;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: #1a2332;
            border: 1px solid #2d3748;
            padding: 8px 20px;
            border-radius: 8px;
            color: #e8edf5;
            font-size: 12px;
            opacity: 0;
            transition: 0.3s;
            pointer-events: none;
            z-index: 999;
            backdrop-filter: blur(4px);
        }
        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 3px;
        }
        ::-webkit-scrollbar-track {
            background: #141a26;
        }
        ::-webkit-scrollbar-thumb {
            background: #2a6df4;
            border-radius: 3px;
        }

        @media (max-width: 700px) {
            #sidebar {
                width: 210px;
                min-width: 210px;
            }
            .comp-grid {
                grid-template-columns: repeat(auto-fill, minmax(60px, 1fr));
            }
            .comp-item .comp-svg {
                width: 36px;
                height: 28px;
            }
            #oscilloscope {
                height: 90px;
                min-height: 90px;
                flex-wrap: wrap;
                padding: 4px 8px;
            }
            .osc-info {
                min-width: 70px;
                font-size: 9px;
            }
            .osc-info .val {
                font-size: 10px;
            }
            .work-controls {
                bottom: 100px;
                padding: 4px 8px;
                gap: 4px;
                flex-wrap: wrap;
                justify-content: center;
            }
        }
        @media (max-width: 500px) {
            #app {
                flex-direction: column;
            }
            #sidebar {
                width: 100%;
                min-width: 0;
                height: 38vh;
                border-right: none;
                border-bottom: 1px solid #1f2937;
            }
            #workarea {
                height: 62vh;
            }
            #oscilloscope {
                height: 80px;
                min-height: 80px;
            }
            .work-controls {
                bottom: 90px;
                padding: 3px 6px;
            }
        }
    </style>
</head>
<body>

    <div id="app">
        <!-- Sidebar -->
        <aside id="sidebar">
            <div id="sidebar-header">
                <h1>⚡ CircuitLab</h1>
                <span class="badge">v4.0</span>
            </div>
            <div class="tabs">
                <button class="tab-btn active" data-tab="library">📦 Componentes</button>
                <button class="tab-btn" data-tab="simulation">📊 Medidas</button>
                <button class="tab-btn" data-tab="qa">❓ Dúvidas</button>
            </div>

            <!-- Tab Library -->
            <div class="tab-content active" id="tab-library">
                <div style="font-size:10px;color:#64748b;margin-bottom:8px;">
                    🖱️ Arraste para a área de trabalho.
                </div>
                <!-- Fontes -->
                <div class="comp-category">
                    <div class="comp-category-title">🔋 Fontes</div>
                    <div class="comp-grid">
                        <div class="comp-item" data-comp="battery"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="5" width="50" height="30" rx="3" fill="#4ade80" opacity="0.3" stroke="#4ade80" stroke-width="1.5"/><rect x="15" y="0" width="30" height="5" fill="#4ade80" opacity="0.5"/><text x="30" y="24" text-anchor="middle" font-size="12" fill="#4ade80">9V</text><line x1="20" y1="35" x2="20" y2="40" stroke="#4ade80" stroke-width="2"/><line x1="40" y1="35" x2="40" y2="40" stroke="#4ade80" stroke-width="2"/><circle cx="20" cy="38" r="2" fill="#4ade80"/><circle cx="40" cy="38" r="2" fill="#4ade80"/></svg><span class="label">Bateria</span></div>
                        <div class="comp-item" data-comp="dcsource"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="8" width="50" height="24" rx="2" fill="#60a5fa" opacity="0.3" stroke="#60a5fa" stroke-width="1.5"/><text x="30" y="24" text-anchor="middle" font-size="11" fill="#60a5fa">12V DC</text><line x1="20" y1="32" x2="20" y2="38" stroke="#60a5fa" stroke-width="2"/><line x1="40" y1="32" x2="40" y2="38" stroke="#60a5fa" stroke-width="2"/></svg><span class="label">Fonte DC</span></div>
                        <div class="comp-item" data-comp="acsource"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="8" width="50" height="24" rx="2" fill="#fbbf24" opacity="0.3" stroke="#fbbf24" stroke-width="1.5"/><text x="30" y="24" text-anchor="middle" font-size="11" fill="#fbbf24">~ AC</text><line x1="20" y1="32" x2="20" y2="38" stroke="#fbbf24" stroke-width="2"/><line x1="40" y1="32" x2="40" y2="38" stroke="#fbbf24" stroke-width="2"/></svg><span class="label">Fonte AC</span></div>
                        <div class="comp-item" data-comp="ground"><svg class="comp-svg" viewBox="0 0 60 40"><line x1="30" y1="5" x2="30" y2="20" stroke="#64748b" stroke-width="2"/><line x1="10" y1="20" x2="50" y2="20" stroke="#64748b" stroke-width="2"/><line x1="15" y1="26" x2="45" y2="26" stroke="#64748b" stroke-width="1.5"/><line x1="20" y1="32" x2="40" y2="32" stroke="#64748b" stroke-width="1.5"/></svg><span class="label">Terra</span></div>
                    </div>
                </div>
                <!-- Passivos -->
                <div class="comp-category">
                    <div class="comp-category-title">🔧 Passivos</div>
                    <div class="comp-grid">
                        <div class="comp-item" data-comp="resistor"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="0" y="15" width="60" height="10" rx="1" fill="#f59e0b" opacity="0.3" stroke="#f59e0b" stroke-width="1.5"/><path d="M10,20 L15,12 L20,28 L25,12 L30,28 L35,12 L40,28 L45,12 L50,20" stroke="#f59e0b" stroke-width="2" fill="none"/><line x1="0" y1="20" x2="10" y2="20" stroke="#f59e0b" stroke-width="1.5"/><line x1="50" y1="20" x2="60" y2="20" stroke="#f59e0b" stroke-width="1.5"/></svg><span class="label">Resistor</span></div>
                        <div class="comp-item" data-comp="capacitor"><svg class="comp-svg" viewBox="0 0 60 40"><line x1="10" y1="10" x2="10" y2="30" stroke="#8b5cf6" stroke-width="2"/><line x1="50" y1="10" x2="50" y2="30" stroke="#8b5cf6" stroke-width="2"/><rect x="6" y="8" width="8" height="24" rx="1" fill="#8b5cf6" opacity="0.5"/><rect x="46" y="8" width="8" height="24" rx="1" fill="#8b5cf6" opacity="0.5"/><line x1="0" y1="20" x2="6" y2="20" stroke="#8b5cf6" stroke-width="1.5"/><line x1="54" y1="20" x2="60" y2="20" stroke="#8b5cf6" stroke-width="1.5"/><text x="30" y="37" text-anchor="middle" font-size="7" fill="#8b5cf6">10µF</text></svg><span class="label">Capacitor</span></div>
                        <div class="comp-item" data-comp="inductor"><svg class="comp-svg" viewBox="0 0 60 40"><path d="M5,20 Q12,8 19,20 Q26,32 33,20 Q40,8 47,20 Q54,32 55,20" stroke="#ec4899" stroke-width="2.5" fill="none"/><line x1="0" y1="20" x2="5" y2="20" stroke="#ec4899" stroke-width="1.5"/><line x1="55" y1="20" x2="60" y2="20" stroke="#ec4899" stroke-width="1.5"/><text x="30" y="37" text-anchor="middle" font-size="7" fill="#ec4899">10mH</text></svg><span class="label">Indutor</span></div>
                        <div class="comp-item" data-comp="potentiometer"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="12" width="50" height="16" rx="2" fill="#f97316" opacity="0.3" stroke="#f97316" stroke-width="1.5"/><line x1="10" y1="20" x2="30" y2="6" stroke="#f97316" stroke-width="2"/><circle cx="30" cy="6" r="4" fill="#f97316"/><line x1="5" y1="28" x2="5" y2="35" stroke="#f97316" stroke-width="1.5"/><line x1="55" y1="28" x2="55" y2="35" stroke="#f97316" stroke-width="1.5"/><line x1="30" y1="28" x2="30" y2="35" stroke="#f97316" stroke-width="1.5"/></svg><span class="label">Potenciômetro</span></div>
                        <div class="comp-item" data-comp="transformer"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="2" width="20" height="16" rx="1" fill="#a78bfa" opacity="0.3" stroke="#a78bfa" stroke-width="1.5"/><rect x="35" y="22" width="20" height="16" rx="1" fill="#a78bfa" opacity="0.3" stroke="#a78bfa" stroke-width="1.5"/><line x1="15" y1="2" x2="15" y2="18" stroke="#a78bfa" stroke-width="1"/><line x1="45" y1="22" x2="45" y2="38" stroke="#a78bfa" stroke-width="1"/></svg><span class="label">Transformador</span></div>
                    </div>
                </div>
                <!-- Semicondutores -->
                <div class="comp-category">
                    <div class="comp-category-title">💡 Semicondutores</div>
                    <div class="comp-grid">
                        <div class="comp-item" data-comp="diode"><svg class="comp-svg" viewBox="0 0 60 40"><polygon points="25,8 25,32 45,20" fill="#14b8a6" opacity="0.5" stroke="#14b8a6" stroke-width="1.5"/><line x1="45" y1="8" x2="45" y2="32" stroke="#14b8a6" stroke-width="1.5"/><line x1="0" y1="20" x2="25" y2="20" stroke="#14b8a6" stroke-width="1.5"/><line x1="45" y1="20" x2="60" y2="20" stroke="#14b8a6" stroke-width="1.5"/></svg><span class="label">Diodo</span></div>
                        <div class="comp-item" data-comp="led"><svg class="comp-svg" viewBox="0 0 60 40"><polygon points="25,10 25,30 45,20" fill="#ef4444" opacity="0.5" stroke="#ef4444" stroke-width="1.5"/><line x1="45" y1="10" x2="45" y2="30" stroke="#ef4444" stroke-width="1.5"/><circle cx="50" cy="20" r="6" fill="#ef4444" opacity="0.3" stroke="#ef4444" stroke-width="1"/><line x1="0" y1="20" x2="25" y2="20" stroke="#ef4444" stroke-width="1.5"/><line x1="45" y1="20" x2="44" y2="20" stroke="#ef4444" stroke-width="1"/></svg><span class="label">LED</span></div>
                        <div class="comp-item" data-comp="transistor_npn"><svg class="comp-svg" viewBox="0 0 60 40"><circle cx="30" cy="20" r="12" fill="#22d3ee" opacity="0.3" stroke="#22d3ee" stroke-width="1.5"/><line x1="18" y1="20" x2="12" y2="20" stroke="#22d3ee" stroke-width="1.5"/><line x1="30" y1="32" x2="30" y2="38" stroke="#22d3ee" stroke-width="1.5"/><line x1="42" y1="20" x2="48" y2="20" stroke="#22d3ee" stroke-width="1.5"/><text x="30" y="15" text-anchor="middle" font-size="7" fill="#22d3ee">NPN</text></svg><span class="label">NPN</span></div>
                        <div class="comp-item" data-comp="transistor_pnp"><svg class="comp-svg" viewBox="0 0 60 40"><circle cx="30" cy="20" r="12" fill="#f472b6" opacity="0.3" stroke="#f472b6" stroke-width="1.5"/><line x1="18" y1="20" x2="12" y2="20" stroke="#f472b6" stroke-width="1.5"/><line x1="30" y1="32" x2="30" y2="38" stroke="#f472b6" stroke-width="1.5"/><line x1="42" y1="20" x2="48" y2="20" stroke="#f472b6" stroke-width="1.5"/><text x="30" y="15" text-anchor="middle" font-size="7" fill="#f472b6">PNP</text></svg><span class="label">PNP</span></div>
                        <div class="comp-item" data-comp="scr"><svg class="comp-svg" viewBox="0 0 60 40"><polygon points="25,8 25,32 45,20" fill="#f59e0b" opacity="0.4" stroke="#f59e0b" stroke-width="1.5"/><line x1="45" y1="8" x2="45" y2="32" stroke="#f59e0b" stroke-width="1.5"/><line x1="30" y1="20" x2="38" y2="12" stroke="#f59e0b" stroke-width="1"/><line x1="0" y1="20" x2="25" y2="20" stroke="#f59e0b" stroke-width="1.5"/><line x1="45" y1="20" x2="60" y2="20" stroke="#f59e0b" stroke-width="1.5"/><text x="30" y="37" text-anchor="middle" font-size="7" fill="#f59e0b">SCR</text></svg><span class="label">SCR</span></div>
                    </div>
                </div>
                <!-- Dispositivos -->
                <div class="comp-category">
                    <div class="comp-category-title">🔌 Dispositivos</div>
                    <div class="comp-grid">
                        <div class="comp-item" data-comp="switch"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="14" width="50" height="12" rx="2" fill="#94a3b8" opacity="0.3" stroke="#94a3b8" stroke-width="1.5"/><line x1="15" y1="14" x2="15" y2="8" stroke="#94a3b8" stroke-width="2"/><circle cx="15" cy="6" r="3" fill="#fbbf24"/><line x1="30" y1="26" x2="30" y2="35" stroke="#94a3b8" stroke-width="1.5"/><line x1="45" y1="26" x2="45" y2="35" stroke="#94a3b8" stroke-width="1.5"/></svg><span class="label">Interruptor</span></div>
                        <div class="comp-item" data-comp="bulb"><svg class="comp-svg" viewBox="0 0 60 40"><circle cx="30" cy="16" r="12" fill="#fbbf24" opacity="0.3" stroke="#fbbf24" stroke-width="1.5"/><line x1="25" y1="28" x2="22" y2="35" stroke="#fbbf24" stroke-width="1.5"/><line x1="35" y1="28" x2="38" y2="35" stroke="#fbbf24" stroke-width="1.5"/><line x1="30" y1="28" x2="30" y2="35" stroke="#fbbf24" stroke-width="1.5"/></svg><span class="label">Lâmpada</span></div>
                        <div class="comp-item" data-comp="motor"><svg class="comp-svg" viewBox="0 0 60 40"><circle cx="30" cy="20" r="12" fill="#f472b6" opacity="0.3" stroke="#f472b6" stroke-width="1.5"/><circle cx="30" cy="20" r="6" fill="none" stroke="#f472b6" stroke-width="1.5"/><line x1="18" y1="20" x2="12" y2="20" stroke="#f472b6" stroke-width="1.5"/><line x1="42" y1="20" x2="48" y2="20" stroke="#f472b6" stroke-width="1.5"/><text x="30" y="37" text-anchor="middle" font-size="7" fill="#f472b6">M</text></svg><span class="label">Motor</span></div>
                        <div class="comp-item" data-comp="speaker"><svg class="comp-svg" viewBox="0 0 60 40"><circle cx="20" cy="20" r="10" fill="#a78bfa" opacity="0.3" stroke="#a78bfa" stroke-width="1.5"/><rect x="10" y="8" width="10" height="24" rx="1" fill="#a78bfa" opacity="0.3" stroke="#a78bfa" stroke-width="1"/><path d="M30,12 Q40,12 40,20 Q40,28 30,28" stroke="#a78bfa" stroke-width="1.5" fill="none"/><path d="M34,8 Q48,8 48,20 Q48,32 34,32" stroke="#a78bfa" stroke-width="1.5" fill="none"/><line x1="0" y1="20" x2="10" y2="20" stroke="#a78bfa" stroke-width="1.5"/><line x1="48" y1="20" x2="60" y2="20" stroke="#a78bfa" stroke-width="1.5"/></svg><span class="label">Alto-falante</span></div>
                        <div class="comp-item" data-comp="fuse"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="15" y="12" width="30" height="16" rx="4" fill="#f97316" opacity="0.4" stroke="#f97316" stroke-width="1.5"/><line x1="0" y1="20" x2="15" y2="20" stroke="#f97316" stroke-width="1.5"/><line x1="45" y1="20" x2="60" y2="20" stroke="#f97316" stroke-width="1.5"/><text x="30" y="24" text-anchor="middle" font-size="8" fill="#f97316">2A</text></svg><span class="label">Fusível</span></div>
                        <div class="comp-item" data-comp="relay"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="8" width="22" height="16" rx="2" fill="#8b5cf6" opacity="0.3" stroke="#8b5cf6" stroke-width="1.5"/><rect x="33" y="8" width="22" height="16" rx="2" fill="#8b5cf6" opacity="0.3" stroke="#8b5cf6" stroke-width="1.5"/><line x1="16" y1="24" x2="16" y2="35" stroke="#8b5cf6" stroke-width="1.5"/><line x1="44" y1="24" x2="44" y2="35" stroke="#8b5cf6" stroke-width="1.5"/></svg><span class="label">Relé</span></div>
                        <div class="comp-item" data-comp="ammeter"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="8" width="50" height="24" rx="2" fill="#ef4444" opacity="0.3" stroke="#ef4444" stroke-width="1.5"/><text x="30" y="24" text-anchor="middle" font-size="12" fill="#ef4444">A</text><line x1="0" y1="20" x2="5" y2="20" stroke="#ef4444" stroke-width="1.5"/><line x1="55" y1="20" x2="60" y2="20" stroke="#ef4444" stroke-width="1.5"/></svg><span class="label">Amperímetro</span></div>
                        <div class="comp-item" data-comp="voltmeter"><svg class="comp-svg" viewBox="0 0 60 40"><rect x="5" y="8" width="50" height="24" rx="2" fill="#3b82f6" opacity="0.3" stroke="#3b82f6" stroke-width="1.5"/><text x="30" y="24" text-anchor="middle" font-size="12" fill="#3b82f6">V</text><line x1="0" y1="20" x2="5" y2="20" stroke="#3b82f6" stroke-width="1.5"/><line x1="55" y1="20" x2="60" y2="20" stroke="#3b82f6" stroke-width="1.5"/></svg><span class="label">Voltímetro</span></div>
                    </div>
                </div>
                <div style="font-size:9px;color:#64748b;margin-top:8px;padding:5px;background:#0f172a;border-radius:5px;border:1px solid #1f2937;text-align:center;">
                    Arraste para adicionar · Clique nos terminais para conectar
                </div>
            </div>

            <!-- Tab Simulation -->
            <div class="tab-content" id="tab-simulation">
                <div class="circuit-stats">
                    <div class="stat-card"><div class="value green" id="stat-voltage">0.00</div><div class="label">Tensão (V)</div></div>
                    <div class="stat-card"><div class="value blue" id="stat-current">0.00</div><div class="label">Corrente (mA)</div></div>
                    <div class="stat-card"><div class="value amber" id="stat-power">0.00</div><div class="label">Potência (mW)</div></div>
                    <div class="stat-card"><div class="value pink" id="stat-resistance">0.00</div><div class="label">Resistência (Ω)</div></div>
                </div>
                <div style="background:#1a2332;border:1px solid #263040;border-radius:5px;padding:8px 12px;margin-bottom:8px;">
                    <div style="display:flex;justify-content:space-between;font-size:11px;color:#94a3b8;">
                        <span>Componentes: <span id="comp-count">0</span></span>
                        <span>Conexões: <span id="conn-count">0</span></span>
                    </div>
                    <div id="component-list" style="font-size:10px;color:#94a3b8;margin-top:3px;display:flex;flex-wrap:wrap;gap:3px;">
                        <span style="color:#64748b;">Nenhum</span>
                    </div>
                </div>
                <div class="btn-row">
                    <button class="btn-run" id="btn-run-sim">▶ Executar Simulação</button>
                    <button class="btn-danger" id="btn-clear-circuit">🗑️ Limpar</button>
                </div>
                <div id="sim-log">💡 Pronto. Arraste componentes e conecte os terminais.</div>
            </div>

            <!-- Tab Q&A -->
            <div class="tab-content" id="tab-qa">
                <div class="qa-search">
                    <input type="text" id="qa-input" placeholder="Pergunte..." />
                    <button id="qa-search-btn">Buscar</button>
                </div>
                <div class="qa-questions" id="qa-questions-list">
                    <div class="qa-q" data-answer="A Lei de Ohm afirma que V = R × I. A corrente é diretamente proporcional à tensão e inversamente proporcional à resistência."><div class="q">O que é a Lei de Ohm?</div><div class="a"></div></div>
                    <div class="qa-q" data-answer="Série: mesma corrente, tensão se divide. Paralelo: mesma tensão, corrente se divide."><div class="q">Série vs Paralelo?</div><div class="a"></div></div>
                    <div class="qa-q" data-answer="Kirchhoff: LKT (soma das tensões em malha = 0) e LKC (soma das correntes em nó = 0)."><div class="q">Leis de Kirchhoff?</div><div class="a"></div></div>
                    <div class="qa-q" data-answer="Potência P = V × I = I² × R = V² / R. Unidade: Watt (W)."><div class="q">Como calcular potência?</div><div class="a"></div></div>
                    <div class="qa-q" data-answer="Diodo permite corrente em apenas uma direção. LED emite luz quando polarizado."><div class="q">Diodo e LED?</div><div class="a"></div></div>
                    <div class="qa-q" data-answer="Capacitor armazena carga, indutor armazena campo magnético."><div class="q">Capacitor e Indutor?</div><div class="a"></div></div>
                </div>
                <div class="qa-custom">
                    <textarea id="qa-custom-question" placeholder="Digite sua dúvida..."></textarea>
                    <div class="btn-row">
                        <button class="btn-ask" id="qa-ask-btn">Perguntar</button>
                        <button class="btn-clear" id="qa-clear-btn">Limpar</button>
                    </div>
                </div>
                <div class="qa-answer-box" id="qa-answer-box">💡 Selecione uma pergunta ou digite sua dúvida.</div>
            </div>
        </aside>

        <!-- Work Area -->
        <div id="workarea">
            <div id="canvas-container">
                <canvas id="canvas2d"></canvas>
            </div>
            <!-- Oscilloscope -->
            <div id="oscilloscope">
                <canvas id="oscCanvas"></canvas>
                <div class="osc-info">
                    <span>V: <span class="val" id="osc-v">0.00 V</span></span>
                    <span>I: <span class="val green" id="osc-i">0.00 mA</span></span>
                    <span>P: <span class="val amber" id="osc-p">0.00 mW</span></span>
                    <span style="font-size:9px;color:#64748b;">Ch1: Tensão · Ch2: Corrente</span>
                </div>
            </div>
            <!-- Controls -->
            <div class="work-controls">
                <button id="btn-connect-mode">🔗 Conectar</button>
                <span class="sep"></span>
                <button id="btn-delete-selected">🗑️ Remover</button>
                <button id="btn-clear-all">🧹 Limpar</button>
                <span class="sep"></span>
                <button id="btn-animate-toggle">⏸️ Pausar</button>
            </div>
        </div>
    </div>

    <!-- Toast -->
    <div class="toast" id="toast"></div>

    <script>
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 1. STATE
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        const state = {
            components: [],
            connections: [],
            selected: null,
            connectMode: false,
            connectStart: null,
            nextId: 1,
            ghost: null,
            isDragging: false,
            dragCompId: null,
            dragOffX: 0,
            dragOffY: 0,
            simRunning: false,
            animate: true,
            particles: [],
            oscData: { v: [], i: [], time: 0 },
        };

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 2. COMPONENT DEFINITIONS
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        const COMP_DEFS = {
            battery: { label: 'Bateria', color: '#4ade80', terminals: 2, defaultProps: { voltage: 9, resistance: 0.1 },
                isSource: true },
            dcsource: { label: 'Fonte DC', color: '#60a5fa', terminals: 2, defaultProps: { voltage: 12, resistance: 0.05 },
                isSource: true },
            acsource: { label: 'Fonte AC', color: '#fbbf24', terminals: 2, defaultProps: { voltage: 12, frequency: 60,
                    resistance: 0.05 }, isSource: true, isAC: true },
            ground: { label: 'Terra', color: '#64748b', terminals: 1, defaultProps: { voltage: 0 } },
            resistor: { label: 'Resistor', color: '#f59e0b', terminals: 2, defaultProps: { resistance: 100 } },
            capacitor: { label: 'Capacitor', color: '#8b5cf6', terminals: 2, defaultProps: { capacitance: 10e-6,
                    resistance: 1e6 } },
            inductor: { label: 'Indutor', color: '#ec4899', terminals: 2, defaultProps: { inductance: 10e-3,
                    resistance: 0.5 } },
            potentiometer: { label: 'Potenciômetro', color: '#f97316', terminals: 3, defaultProps: { resistance: 10000,
                    position: 0.5 } },
            transformer: { label: 'Transformador', color: '#a78bfa', terminals: 4, defaultProps: { ratio: 2,
                    resistance: 0.1 } },
            diode: { label: 'Diodo', color: '#14b8a6', terminals: 2, defaultProps: { forwardVoltage: 0.7 } },
            led: { label: 'LED', color: '#ef4444', terminals: 2, defaultProps: { forwardVoltage: 2, maxCurrent: 0.02 } },
            transistor_npn: { label: 'NPN', color: '#22d3ee', terminals: 3, defaultProps: { beta: 100, vbe: 0.7 } },
            transistor_pnp: { label: 'PNP', color: '#f472b6', terminals: 3, defaultProps: { beta: 100, vbe: -0.7 } },
            scr: { label: 'SCR', color: '#f59e0b', terminals: 3, defaultProps: { gateTrigger: 0.7 } },
            switch: { label: 'Interruptor', color: '#94a3b8', terminals: 2, defaultProps: { closed: true } },
            bulb: { label: 'Lâmpada', color: '#fbbf24', terminals: 2, defaultProps: { resistance: 48, nominalVoltage: 12 } },
            motor: { label: 'Motor', color: '#f472b6', terminals: 2, defaultProps: { resistance: 20, backEMF: 0 } },
            speaker: { label: 'Alto-falante', color: '#a78bfa', terminals: 2, defaultProps: { resistance: 8 } },
            fuse: { label: 'Fusível', color: '#f97316', terminals: 2, defaultProps: { currentRating: 2, resistance: 0.05 } },
            relay: { label: 'Relé', color: '#8b5cf6', terminals: 4, defaultProps: { coilResistance: 120,
                    contactResistance: 0.1 } },
            ammeter: { label: 'Amperímetro', color: '#ef4444', terminals: 2, defaultProps: { resistance: 0.01 } },
            voltmeter: { label: 'Voltímetro', color: '#3b82f6', terminals: 2, defaultProps: { resistance: 1e6 } },
        };

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 3. CANVAS SETUP
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        const canvas = document.getElementById('canvas2d');
        const ctx = canvas.getContext('2d');
        const oscCanvas = document.getElementById('oscCanvas');
        const oscCtx = oscCanvas.getContext('2d');
        let W, H, oscW, oscH;

        function resizeCanvas() {
            const container = document.getElementById('canvas-container');
            W = container.clientWidth;
            H = container.clientHeight;
            canvas.width = W;
            canvas.height = H;

            const oscContainer = document.getElementById('oscilloscope');
            oscW = oscCanvas.parentElement.clientWidth - 130;
            oscH = oscCanvas.parentElement.clientHeight - 10;
            oscCanvas.width = oscW;
            oscCanvas.height = oscH;
            draw();
            drawOsc();
        }

        window.addEventListener('resize', resizeCanvas);
        const ro = new ResizeObserver(resizeCanvas);
        ro.observe(document.getElementById('canvas-container'));
        ro.observe(document.getElementById('oscilloscope'));

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 4. DRAWING
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function draw() {
            ctx.clearRect(0, 0, W, H);

            // Grid
            ctx.strokeStyle = '#1a2332';
            ctx.lineWidth = 0.5;
            const step = 30;
            for (let x = 0; x <= W; x += step) { ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, H);
                ctx.stroke(); }
            for (let y = 0; y <= H; y += step) { ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(W, y);
                ctx.stroke(); }

            // Draw connections (wires) and particles
            state.connections.forEach(conn => {
                const fromComp = state.components.find(c => c.id === conn.fromComp);
                const toComp = state.components.find(c => c.id === conn.toComp);
                if (!fromComp || !toComp) return;
                const fromTerm = fromComp.terminals[conn.fromTerm];
                const toTerm = toComp.terminals[conn.toTerm];
                if (!fromTerm || !toTerm) return;

                const x1 = fromComp.x + fromTerm.x;
                const y1 = fromComp.y + fromTerm.y;
                const x2 = toComp.x + toTerm.x;
                const y2 = toComp.y + toTerm.y;

                // Wire
                ctx.beginPath();
                ctx.moveTo(x1, y1);
                const midX = (x1 + x2) / 2;
                const midY = (y1 + y2) / 2 - 25;
                ctx.quadraticCurveTo(midX, midY, x2, y2);
                ctx.strokeStyle = '#fbbf24';
                ctx.lineWidth = 2.5;
                ctx.shadowColor = '#fbbf24';
                ctx.shadowBlur = 6;
                ctx.stroke();
                ctx.shadowBlur = 0;

                // Particles (current flow animation)
                if (state.simRunning && state.animate) {
                    const particles = state.particles.filter(p => p.connId === conn.id);
                    particles.forEach(p => {
                        const t = p.progress;
                        // Bezier point
                        const px = (1 - t) * (1 - t) * x1 + 2 * (1 - t) * t * midX + t * t * x2;
                        const py = (1 - t) * (1 - t) * y1 + 2 * (1 - t) * t * midY + t * t * y2;
                        ctx.beginPath();
                        ctx.arc(px, py, 3, 0, Math.PI * 2);
                        ctx.fillStyle = `rgba(255, 215, 0, ${p.alpha})`;
                        ctx.shadowColor = '#fbbf24';
                        ctx.shadowBlur = 12;
                        ctx.fill();
                        ctx.shadowBlur = 0;
                    });
                }
            });

            // Draw components
            state.components.forEach(comp => {
                const def = COMP_DEFS[comp.type];
                if (!def) return;
                const x = comp.x;
                const y = comp.y;
                const w = 70;
                const h = 48;

                // Shadow
                ctx.shadowColor = 'rgba(0,0,0,0.6)';
                ctx.shadowBlur = 15;

                // Background
                const grad = ctx.createLinearGradient(x, y, x + w, y + h);
                grad.addColorStop(0, def.color + '30');
                grad.addColorStop(0.5, def.color + '10');
                grad.addColorStop(1, def.color + '30');
                ctx.fillStyle = grad;
                ctx.strokeStyle = state.selected === comp.id ? '#3b82f6' : '#2d3748';
                ctx.lineWidth = state.selected === comp.id ? 3 : 1.5;
                roundRect(ctx, x, y, w, h, 6);
                ctx.fill();
                ctx.stroke();
                ctx.shadowBlur = 0;

                // Component specific drawing (using SVG-like rendering)
                // We'll use the pre-defined SVG icons drawn as images
                // For simplicity, we draw the icon from the SVG string stored in data
                // But we already have them as SVG in the library, we'll just draw text/icon
                ctx.font = '18px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = '#e8edf5';
                // Draw a simplified icon based on type
                const icons = {
                    battery: '🔋',
                    dcsource: '⚡',
                    acsource: '~',
                    ground: '⏚',
                    resistor: '⎓',
                    capacitor: '⏚',
                    inductor: '🌀',
                    potentiometer: '↕',
                    transformer: '⧗',
                    diode: '▶',
                    led: '💡',
                    transistor_npn: '▲',
                    transistor_pnp: '▼',
                    scr: '◆',
                    switch: '🔘',
                    bulb: '💡',
                    motor: 'M',
                    speaker: '♫',
                    fuse: '🔥',
                    relay: '⚙',
                    ammeter: 'A',
                    voltmeter: 'V',
                };
                ctx.fillText(icons[comp.type] || '?', x + w / 2, y + 18);

                ctx.font = '9px sans-serif';
                ctx.fillStyle = '#c8d0dc';
                ctx.fillText(comp.label, x + w / 2, y + 38);

                // Terminals
                const termRadius = 5;
                comp.terminals.forEach((term, idx) => {
                    const tx = x + term.x;
                    const ty = y + term.y;
                    ctx.beginPath();
                    ctx.arc(tx, ty, termRadius, 0, Math.PI * 2);
                    ctx.fillStyle = '#94a3b8';
                    ctx.fill();
                    ctx.strokeStyle = '#1e293b';
                    ctx.lineWidth = 1;
                    ctx.stroke();
                    ctx.font = '6px sans-serif';
                    ctx.fillStyle = '#0b0e17';
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'middle';
                    ctx.fillText(idx + 1, tx, ty);
                });

                // Highlight if LED and on
                if (comp.type === 'led' && state.simRunning) {
                    const current = state._simCurrent || 0;
                    if (current > 0.001) {
                        ctx.beginPath();
                        ctx.arc(x + w / 2, y + 18, 12, 0, Math.PI * 2);
                        const glow = ctx.createRadialGradient(x + w / 2, y + 18, 2, x + w / 2, y + 18, 20);
                        glow.addColorStop(0, 'rgba(239, 68, 68, 0.8)');
                        glow.addColorStop(1, 'rgba(239, 68, 68, 0)');
                        ctx.fillStyle = glow;
                        ctx.fill();
                    }
                }
            });

            // Ghost for dragging from library
            if (state.ghost) {
                const g = state.ghost;
                const w = 70,
                    h = 48;
                ctx.globalAlpha = 0.7;
                ctx.fillStyle = g.color + '40';
                ctx.strokeStyle = '#3b82f6';
                ctx.lineWidth = 2;
                roundRect(ctx, g.x - w / 2, g.y - h / 2, w, h, 6);
                ctx.fill();
                ctx.stroke();
                ctx.globalAlpha = 1;
                ctx.font = '18px sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = '#e8edf5';
                ctx.fillText(g.icon || '?', g.x, g.y - 2);
                ctx.font = '9px sans-serif';
                ctx.fillStyle = '#c8d0dc';
                ctx.fillText(g.label, g.x, g.y + 18);
                ctx.globalAlpha = 1;
            }

            // Connect mode hint
            if (state.connectMode) {
                ctx.font = '11px sans-serif';
                ctx.fillStyle = '#3b82f6';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'bottom';
                ctx.fillText('🔗 Modo Conectar: clique em um terminal e depois em outro', W / 2, H - 10);
            }
        }

        function roundRect(ctx, x, y, w, h, r) {
            ctx.beginPath();
            ctx.moveTo(x + r, y);
            ctx.lineTo(x + w - r, y);
            ctx.quadraticCurveTo(x + w, y, x + w, y + r);
            ctx.lineTo(x + w, y + h - r);
            ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
            ctx.lineTo(x + r, y + h);
            ctx.quadraticCurveTo(x, y + h, x, y + h - r);
            ctx.lineTo(x, y + r);
            ctx.quadraticCurveTo(x, y, x + r, y);
            ctx.closePath();
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 5. OSCILLOSCOPE
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function drawOsc() {
            const w = oscW;
            const h = oscH;
            oscCtx.clearRect(0, 0, w, h);
            oscCtx.fillStyle = '#0a0e17';
            oscCtx.fillRect(0, 0, w, h);

            // Grid
            oscCtx.strokeStyle = '#1a2332';
            oscCtx.lineWidth = 0.5;
            for (let x = 0; x < w; x += 20) { oscCtx.beginPath();
                oscCtx.moveTo(x, 0);
                oscCtx.lineTo(x, h);
                oscCtx.stroke(); }
            for (let y = 0; y < h; y += 20) { oscCtx.beginPath();
                oscCtx.moveTo(0, y);
                oscCtx.lineTo(w, y);
                oscCtx.stroke(); }

            // Center line
            oscCtx.strokeStyle = '#1f2937';
            oscCtx.lineWidth = 1;
            oscCtx.beginPath();
            oscCtx.moveTo(0, h / 2);
            oscCtx.lineTo(w, h / 2);
            oscCtx.stroke();

            const dataV = state.oscData.v || [];
            const dataI = state.oscData.i || [];
            if (dataV.length < 2) {
                oscCtx.fillStyle = '#64748b';
                oscCtx.font = '12px sans-serif';
                oscCtx.textAlign = 'center';
                oscCtx.textBaseline = 'middle';
                oscCtx.fillText('Aguardando dados...', w / 2, h / 2);
                return;
            }

            const maxVal = Math.max(1, ...dataV.map(Math.abs), ...dataI.map(Math.abs));
            const scaleV = maxVal > 0 ? (h / 2 - 10) / maxVal : 1;
            const scaleI = maxVal > 0 ? (h / 2 - 10) / maxVal : 1;

            // Draw voltage (Ch1 - blue)
            oscCtx.strokeStyle = '#60a5fa';
            oscCtx.lineWidth = 1.5;
            oscCtx.beginPath();
            dataV.forEach((v, i) => {
                const x = (i / dataV.length) * w;
                const y = h / 2 - v * scaleV;
                if (i === 0) oscCtx.moveTo(x, y);
                else oscCtx.lineTo(x, y);
            });
            oscCtx.stroke();

            // Draw current (Ch2 - green)
            oscCtx.strokeStyle = '#4ade80';
            oscCtx.lineWidth = 1.5;
            oscCtx.beginPath();
            dataI.forEach((v, i) => {
                const x = (i / dataI.length) * w;
                const y = h / 2 - v * scaleI;
                if (i === 0) oscCtx.moveTo(x, y);
                else oscCtx.lineTo(x, y);
            });
            oscCtx.stroke();

            // Labels
            oscCtx.fillStyle = '#60a5fa';
            oscCtx.font = '8px sans-serif';
            oscCtx.textAlign = 'left';
            oscCtx.textBaseline = 'top';
            oscCtx.fillText('Ch1: V', 4, 4);
            oscCtx.fillStyle = '#4ade80';
            oscCtx.fillText('Ch2: I', 4, 16);

            // Update text values
            const lastV = dataV.length > 0 ? dataV[dataV.length - 1] : 0;
            const lastI = dataI.length > 0 ? dataI[dataI.length - 1] : 0;
            document.getElementById('osc-v').textContent = lastV.toFixed(2) + ' V';
            document.getElementById('osc-i').textContent = (lastI * 1000).toFixed(2) + ' mA';
            const power = lastV * lastI;
            document.getElementById('osc-p').textContent = (power * 1000).toFixed(2) + ' mW';
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 6. COMPONENT FACTORY
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function createComponent(type, x, y) {
            const def = COMP_DEFS[type];
            if (!def) return null;
            const id = state.nextId++;
            const terminals = [];
            const spacing = 28;
            const startX = -spacing * (def.terminals - 1) / 2 + 35;
            for (let i = 0; i < def.terminals; i++) {
                terminals.push({ x: startX + i * spacing, y: 0, index: i });
            }
            const comp = {
                id,
                type,
                x,
                y,
                terminals,
                label: def.label,
                props: { ...def.defaultProps },
                connectedTo: [],
                color: def.color,
                isSource: def.isSource || false,
                isAC: def.isAC || false,
            };
            state.components.push(comp);
            updateUI();
            return comp;
        }

        function removeComponent(id) {
            const toRemove = [];
            state.connections.forEach((c, idx) => {
                if (c.fromComp === id || c.toComp === id) toRemove.push(idx);
            });
            toRemove.sort((a, b) => b - a).forEach(idx => state.connections.splice(idx, 1));
            const idx = state.components.findIndex(c => c.id === id);
            if (idx !== -1) state.components.splice(idx, 1);
            if (state.selected === id) state.selected = null;
            if (state.connectStart && state.connectStart.compId === id) state.connectStart = null;
            state.particles = state.particles.filter(p => p.compId !== id);
            updateUI();
            draw();
            runSimulation();
        }

        function clearAll() {
            if (state.components.length === 0) return;
            if (!confirm('Remover todos os componentes e conexões?')) return;
            state.components = [];
            state.connections = [];
            state.selected = null;
            state.connectStart = null;
            state.connectMode = false;
            state.particles = [];
            state.oscData = { v: [], i: [], time: 0 };
            document.getElementById('btn-connect-mode').textContent = '🔗 Conectar';
            document.getElementById('btn-connect-mode').classList.remove('active');
            updateUI();
            draw();
            drawOsc();
            resetStats();
            showToast('🧹 Circuito limpo');
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 7. CONNECTIONS
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function createConnection(fromId, fromTermIdx, toId, toTermIdx) {
            if (fromId === toId) { showToast('⚠️ Não é possível conectar o mesmo componente.'); return false; }
            const exists = state.connections.some(c =>
                (c.fromComp === fromId && c.fromTerm === fromTermIdx && c.toComp === toId && c.toTerm === toTermIdx) ||
                (c.fromComp === toId && c.fromTerm === toTermIdx && c.toComp === fromId && c.toTerm === fromTermIdx)
            );
            if (exists) { showToast('⚠️ Conexão já existe.'); return false; }
            const conn = { id: state.nextId++, fromComp: fromId, fromTerm: fromTermIdx, toComp: toId, toTerm: toTermIdx };
            state.connections.push(conn);
            const fromComp = state.components.find(c => c.id === fromId);
            const toComp = state.components.find(c => c.id === toId);
            if (fromComp) fromComp.connectedTo.push(conn.id);
            if (toComp) toComp.connectedTo.push(conn.id);
            updateUI();
            draw();
            runSimulation();
            return true;
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 8. SIMULATION
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        let simTime = 0;

        function runSimulation() {
            const comps = state.components;
            if (comps.length < 2) {
                document.getElementById('sim-log').textContent = '⚠️ Adicione pelo menos 2 componentes.';
                resetStats();
                state.simRunning = false;
                return;
            }

            let totalVoltage = 0;
            let totalResistance = 0;
            let hasSource = false;
            let isAC = false;
            let freq = 60;

            const sources = comps.filter(c => c.isSource);
            const resistors = comps.filter(c => c.type === 'resistor');
            const bulbs = comps.filter(c => c.type === 'bulb');
            const leds = comps.filter(c => c.type === 'led');
            const motors = comps.filter(c => c.type === 'motor');

            sources.forEach(s => {
                hasSource = true;
                if (s.isAC) {
                    isAC = true;
                    freq = s.props.frequency || 60;
                    // AC voltage varies with time
                    const v = s.props.voltage || 12;
                    totalVoltage += v * Math.sin(2 * Math.PI * freq * simTime);
                } else {
                    totalVoltage += s.props.voltage || 0;
                }
            });

            resistors.forEach(r => { totalResistance += r.props.resistance || 0; });
            bulbs.forEach(b => { totalResistance += b.props.resistance || 0; });
            motors.forEach(m => { totalResistance += m.props.resistance || 0; });
            leds.forEach(led => {
                totalVoltage -= (led.props.forwardVoltage || 0);
            });

            const connCount = state.connections.length;
            let totalCurrent = 0;
            let totalPower = 0;
            const logEl = document.getElementById('sim-log');

            if (connCount > 0 && hasSource) {
                const isClosed = connCount >= comps.length - 1;
                if (isClosed) {
                    if (totalResistance > 0) {
                        totalCurrent = totalVoltage / totalResistance;
                    } else {
                        totalCurrent = 0.01;
                    }
                    totalPower = totalVoltage * totalCurrent;
                    logEl.innerHTML =
                        `✅ <span style="color:#4ade80;">Circuito fechado</span> · V = ${totalVoltage.toFixed(2)}V · I = ${(totalCurrent*1000).toFixed(2)}mA · P = ${(totalPower*1000).toFixed(2)}mW · R = ${totalResistance.toFixed(2)}Ω`;
                } else {
                    logEl.textContent = '🔌 Circuito aberto. Conecte todos os componentes.';
                    totalCurrent = 0;
                    totalPower = 0;
                }
            } else {
                if (hasSource && totalResistance > 0) {
                    totalCurrent = totalVoltage / totalResistance;
                    totalPower = totalVoltage * totalCurrent;
                    logEl.textContent = `📌 Componentes sem conexões. Valores calculados como série simples.`;
                } else {
                    logEl.textContent = '⏳ Aguardando fonte e conexões.';
                }
            }

            // Store for oscilloscope
            state._simVoltage = totalVoltage;
            state._simCurrent = totalCurrent;
            state._simPower = totalPower;
            state.simRunning = true;

            // Update stats
            document.getElementById('stat-voltage').textContent = totalVoltage.toFixed(2);
            document.getElementById('stat-current').textContent = (totalCurrent * 1000).toFixed(2);
            document.getElementById('stat-power').textContent = (totalPower * 1000).toFixed(2);
            document.getElementById('stat-resistance').textContent = totalResistance.toFixed(2);

            // Update oscilloscope data
            if (isAC || state.oscData.v.length > 0) {
                state.oscData.v.push(totalVoltage);
                state.oscData.i.push(totalCurrent);
                if (state.oscData.v.length > 200) {
                    state.oscData.v.shift();
                    state.oscData.i.shift();
                }
                drawOsc();
            }

            // Spawn particles for animation
            spawnParticles(totalCurrent);

            draw();
            updateUI();
        }

        function spawnParticles(current) {
            const absCurrent = Math.abs(current);
            const count = Math.min(Math.floor(absCurrent * 2000), 30);
            // Remove old particles
            state.particles = state.particles.filter(p => p.life > 0);

            // Add new particles along connections
            state.connections.forEach(conn => {
                const fromComp = state.components.find(c => c.id === conn.fromComp);
                if (!fromComp) return;
                // Direction based on current sign
                const dir = current >= 0 ? 1 : -1;
                for (let i = 0; i < Math.max(1, Math.floor(count / state.connections.length)); i++) {
                    state.particles.push({
                        connId: conn.id,
                        progress: Math.random(),
                        speed: 0.005 + Math.random() * 0.01,
                        alpha: 0.5 + Math.random() * 0.5,
                        life: 1,
                        dir: dir,
                    });
                }
            });
        }

        function resetStats() {
            document.getElementById('stat-voltage').textContent = '0.00';
            document.getElementById('stat-current').textContent = '0.00';
            document.getElementById('stat-power').textContent = '0.00';
            document.getElementById('stat-resistance').textContent = '0.00';
            document.getElementById('sim-log').textContent = '💡 Adicione componentes e conecte-os.';
            state.simRunning = false;
            state.oscData = { v: [], i: [], time: 0 };
            drawOsc();
            draw();
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 9. UI UPDATES
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function updateUI() {
            const list = document.getElementById('component-list');
            const count = document.getElementById('comp-count');
            const connCount = document.getElementById('conn-count');
            count.textContent = state.components.length;
            connCount.textContent = state.connections.length;
            if (state.components.length === 0) {
                list.innerHTML = '<span style="color:#64748b;">Nenhum</span>';
            } else {
                list.innerHTML = state.components.map(c =>
                    `<span style="background:#1a2332;padding:2px 8px;border-radius:10px;border:1px solid #263040;font-size:9px;">${c.label}</span>`
                ).join(' ');
            }
        }

        function showToast(msg, duration = 2000) {
            const el = document.getElementById('toast');
            el.textContent = msg;
            el.classList.add('show');
            clearTimeout(el._timeout);
            el._timeout = setTimeout(() => el.classList.remove('show'), duration);
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 10. INTERACTIONS
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        let mouseX = 0,
            mouseY = 0;
        let isDraggingComp = false;
        let dragComp = null;
        let dragOffX = 0,
            dragOffY = 0;

        function getMousePos(e) {
            const rect = canvas.getBoundingClientRect();
            return {
                x: (e.clientX - rect.left) * (W / rect.width),
                y: (e.clientY - rect.top) * (H / rect.height)
            };
        }

        function getComponentAt(x, y) {
            for (let i = state.components.length - 1; i >= 0; i--) {
                const comp = state.components[i];
                const w = 70,
                    h = 48;
                if (x >= comp.x && x <= comp.x + w && y >= comp.y && y <= comp.y + h) return comp;
            }
            return null;
        }

        function getTerminalAt(comp, x, y) {
            const threshold = 10;
            for (let i = 0; i < comp.terminals.length; i++) {
                const t = comp.terminals[i];
                const tx = comp.x + t.x;
                const ty = comp.y + t.y;
                const dx = x - tx,
                    dy = y - ty;
                if (dx * dx + dy * dy < threshold * threshold) return i;
            }
            return -1;
        }

        canvas.addEventListener('mousedown', (e) => {
            const pos = getMousePos(e);
            mouseX = pos.x;
            mouseY = pos.y;

            if (state.connectMode) {
                for (const comp of state.components) {
                    const termIdx = getTerminalAt(comp, mouseX, mouseY);
                    if (termIdx !== -1) {
                        if (state.connectStart === null) {
                            state.connectStart = { compId: comp.id, termIndex: termIdx };
                            showToast(`🔗 Terminal ${termIdx+1} selecionado. Clique em outro terminal.`);
                            draw();
                            return;
                        } else {
                            const from = state.connectStart;
                            if (from.compId !== comp.id) {
                                const ok = createConnection(from.compId, from.termIndex, comp.id, termIdx);
                                if (ok) showToast('✅ Conexão criada!');
                            } else {
                                showToast('⚠️ Conecte terminais de componentes diferentes.');
                            }
                            state.connectStart = null;
                            state.connectMode = false;
                            document.getElementById('btn-connect-mode').textContent = '🔗 Conectar';
                            document.getElementById('btn-connect-mode').classList.remove('active');
                            draw();
                            return;
                        }
                    }
                }
                state.connectStart = null;
                state.connectMode = false;
                document.getElementById('btn-connect-mode').textContent = '🔗 Conectar';
                document.getElementById('btn-connect-mode').classList.remove('active');
                draw();
                return;
            }

            const comp = getComponentAt(mouseX, mouseY);
            if (comp) {
                state.selected = comp.id;
                isDraggingComp = true;
                dragComp = comp;
                dragOffX = mouseX - comp.x;
                dragOffY = mouseY - comp.y;
                draw();
                return;
            }
            state.selected = null;
            draw();
        });

        canvas.addEventListener('mousemove', (e) => {
            const pos = getMousePos(e);
            mouseX = pos.x;
            mouseY = pos.y;

            if (isDraggingComp && dragComp) {
                dragComp.x = Math.max(0, Math.min(W - 70, mouseX - dragOffX));
                dragComp.y = Math.max(0, Math.min(H - 48, mouseY - dragOffY));
                draw();
            }

            if (state.ghost) {
                state.ghost.x = mouseX;
                state.ghost.y = mouseY;
                draw();
            }
        });

        canvas.addEventListener('mouseup', (e) => {
            if (isDraggingComp) {
                isDraggingComp = false;
                dragComp = null;
                draw();
                runSimulation();
            }
            if (state.ghost) {
                const pos = getMousePos(e);
                const newComp = createComponent(state.ghost.type, pos.x - 35, pos.y - 24);
                if (newComp) {
                    showToast(`✅ ${newComp.label} adicionado!`);
                    updateUI();
                    runSimulation();
                }
                state.ghost = null;
                draw();
            }
        });

        // Drag from library
        document.querySelectorAll('.comp-item').forEach(item => {
            item.addEventListener('mousedown', (e) => {
                const type = item.dataset.comp;
                if (!type || !COMP_DEFS[type]) return;
                const def = COMP_DEFS[type];
                const icons = {
                    battery: '🔋',
                    dcsource: '⚡',
                    acsource: '~',
                    ground: '⏚',
                    resistor: '⎓',
                    capacitor: '⏚',
                    inductor: '🌀',
                    potentiometer: '↕',
                    transformer: '⧗',
                    diode: '▶',
                    led: '💡',
                    transistor_npn: '▲',
                    transistor_pnp: '▼',
                    scr: '◆',
                    switch: '🔘',
                    bulb: '💡',
                    motor: 'M',
                    speaker: '♫',
                    fuse: '🔥',
                    relay: '⚙',
                    ammeter: 'A',
                    voltmeter: 'V',
                };
                state.ghost = {
                    type: type,
                    x: mouseX || W / 2,
                    y: mouseY || H / 2,
                    color: def.color,
                    icon: icons[type] || '?',
                    label: def.label,
                };
                showToast(`🖱️ Arraste ${def.label} para a área de trabalho.`);
                draw();
            });
        });

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 11. CONTROLS
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        document.getElementById('btn-connect-mode').addEventListener('click', () => {
            state.connectMode = !state.connectMode;
            if (state.connectMode) {
                state.connectStart = null;
                document.getElementById('btn-connect-mode').textContent = '🔗 Conectando...';
                document.getElementById('btn-connect-mode').classList.add('active');
                showToast('🔗 Clique em um terminal e depois em outro para conectar.');
            } else {
                state.connectStart = null;
                document.getElementById('btn-connect-mode').textContent = '🔗 Conectar';
                document.getElementById('btn-connect-mode').classList.remove('active');
            }
            draw();
        });

        document.getElementById('btn-delete-selected').addEventListener('click', () => {
            if (state.selected !== null) { removeComponent(state.selected);
                showToast('🗑️ Componente removido'); } else showToast('⚠️ Selecione um componente primeiro.');
        });

        document.getElementById('btn-clear-all').addEventListener('click', clearAll);
        document.getElementById('btn-clear-circuit').addEventListener('click', clearAll);
        document.getElementById('btn-run-sim').addEventListener('click', runSimulation);

        document.getElementById('btn-animate-toggle').addEventListener('click', () => {
            state.animate = !state.animate;
            document.getElementById('btn-animate-toggle').textContent = state.animate ? '⏸️ Pausar' : '▶️ Play';
            if (state.animate) runSimulation();
        });

        // ─── Keyboard ───
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Delete' || e.key === 'Backspace') document.getElementById('btn-delete-selected').click();
            if (e.key === 'c' || e.key === 'C') document.getElementById('btn-connect-mode').click();
            if (e.key === 'r' || e.key === 'R') runSimulation();
            if (e.key === ' ') { e.preventDefault();
                document.getElementById('btn-animate-toggle').click(); }
            if (e.key === 'Escape') {
                state.connectMode = false;
                state.connectStart = null;
                document.getElementById('btn-connect-mode').textContent = '🔗 Conectar';
                document.getElementById('btn-connect-mode').classList.remove('active');
                state.selected = null;
                draw();
                showToast('⏹️ Operação cancelada');
            }
        });

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 12. Q&A
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        const qaKnowledge = {
            'lei de ohm': 'A Lei de Ohm afirma que V = R × I. A corrente é diretamente proporcional à tensão e inversamente proporcional à resistência.',
            'circuito serie': 'Em série, a corrente é a mesma em todos os componentes. A tensão total é a soma das tensões. Resistência total = R1 + R2 + ...',
            'circuito paralelo': 'Em paralelo, a tensão é a mesma em todos os ramos. A corrente total é a soma das correntes. 1/R_total = 1/R1 + 1/R2 + ...',
            'kirchhoff': 'LKT: soma das tensões em uma malha fechada é zero. LKC: soma das correntes que entram em um nó é igual à soma das correntes que saem.',
            'potencia': 'Potência P = V × I = I² × R = V² / R. Unidade: Watt (W).',
            'diodo': 'Diodo permite corrente em apenas uma direção (polarização direta). LED é um diodo que emite luz.',
            'led': 'LED (Light Emitting Diode) emite luz quando polarizado diretamente. Tensão típica: 1,8V a 3,3V.',
            'capacitor': 'Capacitor armazena energia em campo elétrico. Capacitância em Farads (F). I = C × dV/dt.',
            'indutor': 'Indutor armazena energia em campo magnético. Indutância em Henrys (H). V = L × dI/dt.',
            'transistor': 'Transistor amplifica ou comuta sinais. NPN: conduz quando Vbe > 0.7V. PNP: conduz quando Vbe < -0.7V.',
            'fusivel': 'Fusível protege o circuito contra sobrecorrente. O filamento derrete e abre o circuito.',
            'rele': 'Relé é um interruptor controlado por bobina. Permite controlar circuitos de alta potência com sinais de baixa potência.',
            'interruptor': 'Interruptor permite abrir ou fechar um circuito manualmente. SPST é o tipo mais simples.',
            'terra': 'Terra (ground) é o ponto de referência de tensão zero.',
            'amperimetro': 'Amperímetro mede corrente em série. Possui baixa resistência interna.',
            'voltimetro': 'Voltímetro mede tensão em paralelo. Possui alta resistência interna.',
            'potenciometro': 'Potenciômetro é um resistor variável com três terminais. Usado como divisor de tensão.',
        };

        function searchQA(query) {
            const q = query.toLowerCase().trim();
            if (!q) return null;
            for (const [key, answer] of Object.entries(qaKnowledge)) {
                if (q.includes(key) || key.includes(q)) return answer;
            }
            const words = q.split(/\s+/);
            for (const [key, answer] of Object.entries(qaKnowledge)) {
                for (const w of words) { if (w.length > 2 && key.includes(w)) return answer; }
            }
            return null;
        }

        const qaInput = document.getElementById('qa-input');
        const qaSearchBtn = document.getElementById('qa-search-btn');
        const qaAnswerBox = document.getElementById('qa-answer-box');
        const qaQuestionsList = document.getElementById('qa-questions-list');
        const qaCustomQuestion = document.getElementById('qa-custom-question');
        const qaAskBtn = document.getElementById('qa-ask-btn');
        const qaClearBtn = document.getElementById('qa-clear-btn');

        function handleQAQuery(query) {
            const answer = searchQA(query);
            if (answer) {
                qaAnswerBox.innerHTML = `✅ <span style="color:#60a5fa;">Resposta:</span> ${answer}`;
            } else {
                qaAnswerBox.innerHTML =
                    `🤔 <span style="color:#fbbf24;">Não encontrei uma resposta exata.</span><br><span style="font-size:11px;color:#94a3b8;">Tente: Lei de Ohm, série, paralelo, Kirchhoff, potência, diodo, LED, capacitor, indutor, transistor, fusível, relé, interruptor, terra, amperímetro, voltímetro, potenciômetro.</span>`;
            }
        }

        qaSearchBtn.addEventListener('click', () => { const q = qaInput.value.trim(); if (q) { handleQAQuery(q);
                qaInput.value = ''; } });
        qaInput.addEventListener('keydown', (e) => { if (e.key === 'Enter') qaSearchBtn.click(); });

        qaQuestionsList.addEventListener('click', (e) => {
            const qaItem = e.target.closest('.qa-q');
            if (qaItem) {
                const isOpen = qaItem.classList.toggle('open');
                const answer = qaItem.dataset.answer;
                if (answer && isOpen) {
                    qaItem.querySelector('.a').textContent = answer;
                    qaAnswerBox.innerHTML = `✅ <span style="color:#60a5fa;">Resposta:</span> ${answer}`;
                } else if (!isOpen) { qaItem.querySelector('.a').textContent = ''; }
                qaQuestionsList.querySelectorAll('.qa-q').forEach(el => {
                    if (el !== qaItem) { el.classList.remove('open');
                        el.querySelector('.a').textContent = ''; }
                });
            }
        });

        qaAskBtn.addEventListener('click', () => {
            const q = qaCustomQuestion.value.trim();
            if (q) { handleQAQuery(q);
                qaCustomQuestion.value = ''; } else showToast('📝 Digite uma pergunta.');
        });
        qaClearBtn.addEventListener('click', () => {
            qaCustomQuestion.value = '';
            qaAnswerBox.innerHTML = '💡 Selecione uma pergunta ou digite sua dúvida.';
        });

        // ─── Tabs ───
        document.querySelectorAll('.tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
                document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
                btn.classList.add('active');
                document.getElementById(`tab-${btn.dataset.tab}`).classList.add('active');
            });
        });

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 13. ANIMATION LOOP
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        function animateParticles() {
            if (!state.animate) return;

            // Update particles
            state.particles.forEach(p => {
                p.progress += p.speed * p.dir;
                p.life -= 0.01;
                if (p.progress > 1 || p.progress < 0) p.progress = Math.random();
                if (p.life < 0.1) p.life = 0.5 + Math.random() * 0.5;
                p.alpha = 0.3 + Math.random() * 0.5;
            });

            // Sim time for AC
            simTime += 0.005;
            if (state.simRunning) {
                runSimulation();
            }

            draw();
            requestAnimationFrame(animateParticles);
        }

        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        // 14. INIT
        // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        resizeCanvas();

        // Demo circuit
        setTimeout(() => {
            const b1 = createComponent('battery', 120, 180);
            const r1 = createComponent('resistor', 320, 180);
            const led1 = createComponent('led', 520, 180);
            if (b1 && r1) {
                createConnection(b1.id, 0, r1.id, 0);
                createConnection(b1.id, 1, r1.id, 1);
                showToast('🎓 Circuito de demonstração carregado!', 2500);
                setTimeout(runSimulation, 400);
            }
            updateUI();
            draw();
        }, 400);

        // Start animation loop
        animateParticles();

        console.log('⚡ CircuitLab 4.0 iniciado com sucesso!');
        console.log('📦 Arraste componentes da biblioteca para a área de trabalho.');
        console.log('🔗 Ative o modo "Conectar" e clique em terminais para conectar.');
        console.log('📊 O osciloscópio mostra tensão (azul) e corrente (verde).');
        console.log('❓ Use a aba "Dúvidas" para aprender.');
    </script>
</body>
</html>
