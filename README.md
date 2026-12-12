# CARTA-SSMM-REYES
Carta de Víctor Guerrero a sus majestades de Oriente
<!DOCTYPE html>
<html lang="es" data-version="v2026_clean_1">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carta a los Reyes Magos de Víctor</title>
    <style>
        /* ==================== VARIABLES Y TEMA NOCHE DE REYES ==================== */
        :root {
            --night-950: #040714;
            --night-900: #0a1128;
            --night-800: #131e42;
            --night-700: #1e2e61;
            --gold-100: #fbf3d5;
            --gold-200: #f4e1a1;
            --gold-300: #e8c766;
            --gold-400: #d9ae3b;
            --gold-500: #b88b1e;
            --gold-600: #8f6710;
            --parchment-top: #fdfaf2;
            --parchment-bot: #f4ebd2;
            --ink-dark: #182038;
            --ink-body: #2c3752;
            --ink-muted: #5b6782;
            --font-serif: Georgia, "Palatino Linotype", "Book Antiqua", Palatino, serif;
            --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            --radius-xl: 24px;
            --radius-lg: 18px;
            --radius-md: 12px;
            --radius-sm: 8px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            min-height: 100%;
            overflow-x: hidden;
        }

        body {
            font-family: var(--font-sans);
            color: var(--ink-dark);
            background: radial-gradient(ellipse at top, #172554 0%, #091026 58%, #040714 100%);
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }

        .hidden {
            display: none !important;
        }

        /* ==================== LIENZOS DE FONDO Y CELEBRACIÓN ==================== */
        #starsCanvas,
        #celebrationCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        #starsCanvas { z-index: 0; }
        #celebrationCanvas { z-index: 90; }

        /* ==================== ESTRUCTURA PRINCIPAL ==================== */
        .app-shell {
            position: relative;
            z-index: 10;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            padding-bottom: 48px;
        }

        /* ==================== CABECERA Y NAVEGACIÓN ==================== */
        .top-bar {
            width: 100%;
            max-width: 1040px;
            margin: 0 auto;
            padding: 16px 18px 8px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            flex-wrap: wrap;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--gold-100);
        }

        .brand-star {
            font-size: 1.5rem;
            line-height: 1;
        }

        .brand-title {
            font-family: var(--font-serif);
            font-size: 1.1rem;
            font-weight: 700;
            letter-spacing: 0.3px;
        }

        .brand-sub {
            font-size: 0.75rem;
            color: rgba(244, 225, 161, 0.78);
        }

        .tabs-nav {
            width: 100%;
            max-width: 920px;
            margin: 10px auto 22px;
            padding: 0 18px;
        }

        .tabs-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            background: rgba(10, 17, 40, 0.75);
            border: 1px solid rgba(217, 174, 59, 0.32);
            border-radius: var(--radius-lg);
            padding: 8px;
            backdrop-filter: blur(8px);
        }

        .tab-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 10px;
            border-radius: var(--radius-md);
            background: transparent;
            color: #cbd5e1;
            border: 1px solid transparent;
            font-size: 0.92rem;
            font-weight: 700;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .tab-btn:hover {
            color: var(--gold-100);
            background: rgba(217, 174, 59, 0.12);
        }

        .tab-btn.active {
            background: linear-gradient(135deg, var(--gold-300), var(--gold-400));
            color: var(--night-950);
            border-color: var(--gold-100);
            box-shadow: 0 6px 18px -4px rgba(217, 174, 59, 0.55);
        }

        @media (max-width: 600px) {
            .tabs-grid {
                grid-template-columns: 1fr;
                gap: 6px;
            }
            .tab-btn {
                padding: 10px 12px;
                font-size: 0.9rem;
            }
        }

        /* ==================== BOTONES REUTILIZABLES ==================== */
        button {
            font-family: inherit;
            border: none;
            cursor: pointer;
            transition: transform 0.16s ease, background-color 0.2s ease, box-shadow 0.2s ease, opacity 0.2s ease;
        }

        button:active {
            transform: scale(0.97);
        }

        .btn-outline-gold {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 10px 16px;
            border-radius: 999px;
            background: rgba(19, 30, 66, 0.9);
            border: 1px solid rgba(232, 199, 102, 0.5);
            color: var(--gold-100);
            font-size: 0.88rem;
            font-weight: 700;
        }

        .btn-outline-gold:hover {
            background: rgba(217, 174, 59, 0.22);
            border-color: var(--gold-200);
        }

        .btn-gold {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 13px 24px;
            border-radius: 14px;
            background: linear-gradient(135deg, var(--gold-200), var(--gold-400));
            color: var(--night-950);
            font-size: 0.95rem;
            font-weight: 800;
            box-shadow: 0 8px 22px -4px rgba(217, 174, 59, 0.5);
        }

        .btn-gold:hover {
            filter: brightness(1.06);
            transform: translateY(-1px);
        }

        .btn-night {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 20px;
            border-radius: 12px;
            background: rgba(19, 30, 66, 0.92);
            color: var(--gold-100);
            border: 1px solid rgba(232, 199, 102, 0.38);
            font-size: 0.9rem;
            font-weight: 600;
        }

        .btn-night:hover:not(:disabled) {
            background: var(--night-700);
        }

        .btn-night:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }

        .btn-danger {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            padding: 9px 14px;
            border-radius: 10px;
            background: rgba(225, 29, 72, 0.14);
            color: #fda4af;
            border: 1px solid rgba(244, 63, 94, 0.45);
            font-size: 0.84rem;
            font-weight: 700;
        }

        .btn-danger:hover {
            background: rgba(225, 29, 72, 0.28);
        }

        /* ==================== CONTENEDOR Y PERGAMINO ==================== */
        .main-container {
            width: 100%;
            max-width: 920px;
            margin: 0 auto;
            padding: 0 18px;
            flex: 1;
        }

        .parchment {
            background: linear-gradient(155deg, var(--parchment-top) 0%, var(--parchment-bot) 100%);
            border-radius: var(--radius-xl);
            border: 2px solid rgba(217, 174, 59, 0.55);
            box-shadow:
                0 24px 55px -14px rgba(0, 0, 0, 0.68),
                inset 0 0 40px rgba(217, 174, 59, 0.12);
            overflow: hidden;
        }

        .parchment-body {
            padding: 34px 24px;
        }

        @media (min-width: 640px) {
            .parchment-body {
                padding: 46px 50px;
            }
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .fade-in {
            animation: fadeUp 0.35s ease forwards;
        }

        /* ==================== SECCIÓN 1 Y 3: CARTAS ==================== */
        .letter-top {
            text-align: center;
            margin-bottom: 26px;
        }

        .crowns {
            font-size: 1.35rem;
            color: var(--gold-600);
            letter-spacing: 6px;
            margin-bottom: 10px;
        }

        .letter-heading {
            font-family: var(--font-serif);
            font-size: clamp(1.85rem, 4vw, 2.7rem);
            color: var(--night-900);
            line-height: 1.18;
        }

        .gold-line {
            width: 96px;
            height: 3px;
            margin: 16px auto 0;
            border-radius: 99px;
            background: linear-gradient(90deg, transparent, var(--gold-500), transparent);
        }

        .letter-text {
            font-family: var(--font-serif);
            font-size: clamp(1.05rem, 2.1vw, 1.2rem);
            color: var(--ink-body);
            line-height: 1.8;
            white-space: pre-line;
            max-width: 680px;
            margin: 0 auto;
        }

        .letter-footer {
            max-width: 680px;
            margin: 32px auto 0;
            padding-top: 22px;
            border-top: 1px solid rgba(184, 139, 30, 0.32);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 18px;
        }

        .sig-label {
            font-size: 0.74rem;
            text-transform: uppercase;
            letter-spacing: 1.4px;
            color: var(--ink-muted);
            font-weight: 700;
        }

        .sig-name {
            font-family: var(--font-serif);
            font-size: 1.8rem;
            font-style: italic;
            font-weight: 700;
            color: var(--night-900);
        }

        /* ==================== SECCIÓN 2: MIS DESEOS ==================== */
        .wishes-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            margin-bottom: 18px;
        }

        .wishes-title {
            font-family: var(--font-serif);
            font-size: clamp(1.5rem, 3vw, 2rem);
            color: var(--gold-100);
        }

        .wishes-counter {
            font-size: 0.9rem;
            color: rgba(244, 225, 161, 0.85);
            font-weight: 600;
        }

        .view-switcher {
            display: inline-flex;
            background: rgba(10, 17, 40, 0.85);
            border: 1px solid rgba(232, 199, 102, 0.35);
            border-radius: 12px;
            padding: 4px;
            gap: 4px;
        }

        .view-opt {
            padding: 8px 14px;
            border-radius: 9px;
            background: transparent;
            color: #cbd5e1;
            font-size: 0.84rem;
            font-weight: 700;
        }

        .view-opt.active {
            background: var(--gold-400);
            color: var(--night-950);
        }

        .gift-card {
            display: grid;
            grid-template-columns: 1fr;
        }

        @media (min-width: 760px) {
            .gift-card {
                grid-template-columns: 5fr 7fr;
            }
        }

        .gift-card-star {
            border: 2px solid var(--gold-300);
            box-shadow:
                0 24px 55px -14px rgba(0, 0, 0, 0.7),
                0 0 32px rgba(232, 199, 102, 0.35);
        }

        .gift-visual {
            position: relative;
            background: var(--night-900);
            min-height: 230px;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .gift-visual svg {
            width: 100%;
            height: 100%;
            display: block;
        }

        .gift-badge {
            position: absolute;
            top: 14px;
            left: 14px;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 6px 12px;
            border-radius: 999px;
            font-size: 0.76rem;
            font-weight: 800;
        }

        .badge-normal {
            background: rgba(255, 255, 255, 0.92);
            color: var(--night-900);
            border: 1px solid rgba(217, 174, 59, 0.5);
        }

        .badge-star {
            background: linear-gradient(90deg, #fde047, #fef08a, #f59e0b);
            color: var(--night-950);
            border: 1px solid #b45309;
            box-shadow: 0 0 18px rgba(245, 197, 66, 0.75);
        }

        .gift-num {
            position: absolute;
            bottom: 12px;
            right: 12px;
            background: rgba(4, 7, 20, 0.82);
            color: var(--gold-200);
            font-size: 0.78rem;
            font-weight: 700;
            padding: 5px 11px;
            border-radius: 8px;
            border: 1px solid rgba(232, 199, 102, 0.3);
        }

        .gift-details {
            padding: 26px 24px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 18px;
        }

        @media (min-width: 640px) {
            .gift-details {
                padding: 32px;
            }
        }

        .star-kicker {
            display: inline-block;
            font-size: 0.74rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1.3px;
            color: var(--gold-600);
            margin-bottom: 4px;
        }

        .gift-name {
            font-family: var(--font-serif);
            font-size: clamp(1.38rem, 2.5vw, 1.8rem);
            color: var(--night-900);
            line-height: 1.25;
        }

        .gift-sublabel {
            font-size: 0.72rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1.2px;
            color: var(--gold-600);
            margin: 16px 0 6px;
        }

        .gift-desc {
            font-size: 0.98rem;
            color: var(--ink-body);
            white-space: pre-line;
            line-height: 1.68;
        }

        .gift-links-area {
            padding-top: 16px;
            border-top: 1px solid rgba(184, 139, 30, 0.3);
        }

        .links-list {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 8px;
        }

        .link-chip {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 10px 15px;
            border-radius: 12px;
            background: var(--night-900);
            color: var(--gold-100);
            border: 1px solid rgba(217, 174, 59, 0.5);
            font-size: 0.86rem;
            font-weight: 600;
            text-decoration: none;
            transition: transform 0.15s ease, background-color 0.2s ease;
        }

        .link-chip:hover {
            background: var(--night-800);
            transform: translateY(-2px);
        }

        .pending-note {
            font-size: 0.86rem;
            color: #92400e;
            background: rgba(254, 243, 199, 0.9);
            border: 1px solid rgba(245, 158, 11, 0.45);
            border-radius: 12px;
            padding: 10px 14px;
            font-style: italic;
        }

        .step-controls {
            margin-top: 20px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
        }

        .dots-wrap {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .dot-btn {
            width: 11px;
            height: 11px;
            border-radius: 999px;
            background: var(--night-700);
            border: 1px solid rgba(232, 199, 102, 0.3);
        }

        .dot-btn.active {
            width: 28px;
            background: var(--gold-300);
            border-color: var(--gold-100);
        }

        .all-gifts-grid {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .section-footer-nav {
            margin-top: 28px;
            padding-top: 20px;
            border-top: 1px solid rgba(232, 199, 102, 0.25);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        /* ==================== SECCIÓN 3: SELLO DORADO ==================== */
        .thanks-wrap {
            text-align: center;
        }

        .thanks-badge-icon {
            width: 58px;
            height: 58px;
            margin: 0 auto 14px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.7rem;
            background: rgba(217, 174, 59, 0.16);
            border: 1px solid rgba(217, 174, 59, 0.45);
        }

        .seal-area {
            margin-top: 28px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 16px;
        }

        @keyframes pulseGold {
            0%, 100% { box-shadow: 0 0 0 0 rgba(232, 199, 102, 0.55), 0 12px 28px -6px rgba(143, 103, 16, 0.55); }
            50% { box-shadow: 0 0 0 14px rgba(232, 199, 102, 0), 0 14px 34px -6px rgba(143, 103, 16, 0.8); }
        }

        .golden-seal-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 16px 32px;
            border-radius: 999px;
            background: radial-gradient(circle at 30% 30%, #fbf3d5 0%, #d9ae3b 52%, #966c12 100%);
            color: var(--night-950);
            border: 2px solid var(--gold-100);
            font-family: var(--font-serif);
            font-size: 1.12rem;
            font-weight: 700;
            animation: pulseGold 2.5s infinite;
        }

        .golden-seal-btn:hover {
            transform: scale(1.04);
        }

        .magic-sent-box {
            max-width: 520px;
            padding: 15px 20px;
            border-radius: 14px;
            background: #ecfdf5;
            border: 1px solid #6ee7b7;
            color: #065f46;
            font-size: 0.94rem;
            font-weight: 600;
        }

        /* ==================== MODAL PERSONALIZAR Y CONFIRMACIÓN ==================== */
        .modal-overlay {
            position: fixed;
            inset: 0;
            z-index: 70;
            background: rgba(4, 7, 20, 0.84);
            backdrop-filter: blur(5px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            overflow-y: auto;
        }

        .modal-panel {
            background: #0b132e;
            border: 1px solid rgba(232, 199, 102, 0.45);
            border-radius: var(--radius-xl);
            width: 100%;
            max-width: 820px;
            max-height: 90vh;
            overflow-y: auto;
            padding: 26px 20px;
            color: #f1f5f9;
            box-shadow: 0 28px 65px rgba(0, 0, 0, 0.8);
        }

        @media (min-width: 640px) {
            .modal-panel {
                padding: 32px 34px;
            }
        }

        .modal-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            padding-bottom: 18px;
            border-bottom: 1px solid rgba(232, 199, 102, 0.25);
        }

        .modal-title {
            font-family: var(--font-serif);
            font-size: 1.55rem;
            color: var(--gold-100);
        }

        .export-card {
            margin-top: 20px;
            padding: 18px;
            border-radius: var(--radius-lg);
            background: rgba(217, 174, 59, 0.13);
            border: 1px solid rgba(232, 199, 102, 0.45);
        }

        .export-card p {
            font-size: 0.88rem;
            color: #e2e8f0;
            margin-bottom: 14px;
        }

        .btn-export-full {
            width: 100%;
            padding: 15px 20px;
            border-radius: 14px;
            background: linear-gradient(135deg, #fde047, #e8c766, #c99a28);
            color: var(--night-950);
            font-size: 1rem;
            font-weight: 800;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 10px 24px -4px rgba(217, 174, 59, 0.55);
        }

        .btn-export-full:hover {
            filter: brightness(1.06);
        }

        .field-block {
            margin-top: 18px;
        }

        .field-label {
            display: block;
            font-size: 0.75rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--gold-200);
            margin-bottom: 6px;
        }

        .field-input,
        .field-textarea {
            width: 100%;
            padding: 11px 14px;
            border-radius: 10px;
            background: rgba(4, 7, 20, 0.88);
            border: 1px solid rgba(232, 199, 102, 0.35);
            color: #ffffff;
            font-family: inherit;
            font-size: 0.92rem;
            outline: none;
        }

        .field-input:focus,
        .field-textarea:focus {
            border-color: var(--gold-200);
        }

        .field-textarea {
            resize: vertical;
            line-height: 1.55;
        }

        .edit-gift-item {
            margin-top: 14px;
            padding: 16px;
            border-radius: 14px;
            background: rgba(4, 7, 20, 0.65);
            border: 1px solid rgba(232, 199, 102, 0.25);
        }

        .edit-gift-item.is-star {
            border-color: rgba(250, 204, 21, 0.7);
        }

        .edit-gift-bar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding-bottom: 10px;
            margin-bottom: 12px;
            border-bottom: 1px solid rgba(232, 199, 102, 0.16);
        }

        .star-check {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 5px 12px;
            border-radius: 999px;
            background: rgba(217, 174, 59, 0.18);
            border: 1px solid rgba(232, 199, 102, 0.45);
            color: var(--gold-100);
            font-size: 0.78rem;
            font-weight: 700;
            cursor: pointer;
        }

        .link-edit-row {
            display: grid;
            grid-template-columns: 1fr;
            gap: 8px;
            margin-top: 8px;
        }

        @media (min-width: 640px) {
            .link-edit-row {
                grid-template-columns: 1fr 1.3fr auto;
                align-items: center;
            }
        }

        .confirm-box {
            background: #0b132e;
            border: 1px solid rgba(232, 199, 102, 0.5);
            border-radius: 20px;
            max-width: 420px;
            width: 100%;
            padding: 24px;
            color: #f8fafc;
        }

        .toast-msg {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 95;
            max-width: 340px;
            padding: 13px 18px;
            border-radius: 14px;
            background: rgba(10, 17, 40, 0.96);
            border: 1px solid rgba(232, 199, 102, 0.65);
            color: var(--gold-100);
            font-size: 0.88rem;
            font-weight: 600;
            box-shadow: 0 16px 36px rgba(0, 0, 0, 0.7);
        }
    </style>
</head>
<body>

    <!-- DATOS INICIALES EMBEBIDOS EN JSON VÁLIDO -->
    <script id="carta-data" type="application/json">
    {
        "userName": "Víctor",
        "letter": "Queridos Melchor, Gaspar y Baltasar:\n\nEste año quería hacer mi carta de una forma un poco más especial. Antes de pediros nada, quiero daros las gracias por este año tan bueno que hemos pasado en familia, por todo lo que compartimos en casa y por lo bien que nos cuidamos siempre.\n\nComo sé que tenéis muchísimo trabajo preparando los regalos de todo el mundo, he creado esta página web para enseñarles a mis padres paso a paso, con explicaciones y enlaces, las cositas que más ilusión me hacen este año.\n\n¡Espero que os guste mucho cómo ha quedado!",
        "thanks": "Queridos Reyes Magos,\n\nMuchísimas gracias de corazón por leer mi carta y por hacer que la noche de Reyes siga siendo tan especial cada año. Lo mejor de estas fiestas no son solo los regalos, sino poder disfrutarlas juntos en familia y sentir todo el cariño que hay en casa.\n\nUn abrazo enorme también para mis padres, que sé que os ayudan muchísimo para que todo salga perfecto.\n\n¡Os dejaré algo rico para reponer fuerzas y agua para los camellos!",
        "gifts": [
            {
                "id": 1,
                "title": "Ropa Oversize, Zapatillas Nike y Gorras",
                "icon": "ropa",
                "isStar": false,
                "explanation": "Me gustaría renovar un poco el armario con ropa oversize (camisetas y sudaderas anchas de estilo urbano), unas zapatillas Nike que peguen con todo y alguna gorra chula.",
                "links": [
                    { "label": "Zapatillas Nike", "url": "https://www.nike.com/es/" },
                    { "label": "Ropa Oversize Pull&Bear", "url": "https://www.pullandbear.com/es/" },
                    { "label": "Gorras en JD Sports", "url": "https://www.jdsports.es/" }
                ]
            },
            {
                "id": 2,
                "title": "Cascos Xiaomi",
                "icon": "cascos",
                "isStar": false,
                "explanation": "Unos cascos Xiaomi para poder escuchar música y hablar con mis amigos tranquilamente sin tener que armar un jaleo en casa.",
                "links": [
                    { "label": "Tienda oficial Xiaomi", "url": "https://www.mi.com/es/" },
                    { "label": "Cascos Xiaomi en Amazon", "url": "https://www.amazon.es/s?k=cascos+xiaomi" }
                ]
            },
            {
                "id": 3,
                "title": "Sábanas de cama verdes",
                "icon": "cama",
                "isStar": false,
                "explanation": "Una buena paleta de colores es súper importante para que una habitación quede bonita y acogedora. Me gustaría unas sábanas de color verde para que combinen genial con el estilo que quiero darle a mi cuarto.",
                "links": [
                    { "label": "Ejemplo de sábanas verdes (IKEA)", "url": "https://www.ikea.com/es/es/search/?q=sabanas+verdes" },
                    { "label": "Sábanas verdes en Amazon", "url": "https://www.amazon.es/s?k=sabanas+cama+verde" }
                ]
            },
            {
                "id": 4,
                "title": "Organizador de cables bajo la mesa",
                "icon": "cables",
                "isStar": false,
                "explanation": "Un compartimento o bandeja para esconder y organizar todos los cables debajo del escritorio. Que sea bastante bajo y amplio para que quepan bastantes cables y regletas y así la mesa quede súper limpia y ordenada.",
                "links": [
                    { "label": "Organizadores bajo escritorio (Amazon)", "url": "https://www.amazon.es/s?k=organizador+cables+bajo+escritorio" },
                    { "label": "Organizadores de cables (IKEA)", "url": "https://www.ikea.com/es/es/search/?q=organizador+cables+escritorio" }
                ]
            },
            {
                "id": 5,
                "title": "Tiras LED para la habitación",
                "icon": "led",
                "isStar": false,
                "explanation": "Las tiras LED marcan totalmente la diferencia en una habitación: le dan una vibra muy chula y acogedora tanto para jugar como para estar tranquilo por la noche.",
                "links": [
                    { "label": "Ver cómo quedan en habitaciones (Pinterest)", "url": "https://www.pinterest.es/search/pins/?q=habitacion+con+tiras+led" },
                    { "label": "Tiras LED RGB en Amazon", "url": "https://www.amazon.es/s?k=tiras+led+habitacion" }
                ]
            },
            {
                "id": 6,
                "title": "Base elevadora de escritorio para monitor",
                "icon": "base",
                "isStar": false,
                "explanation": "La típica base de escritorio de altura media donde arriba se coloca el monitor y abajo queda hueco para guardar libros, cuadernos o cosas del escritorio. Ayuda a tener todo mucho más organizado y a mejor altura.",
                "links": [
                    { "label": "Bases elevadoras en Amazon", "url": "https://www.amazon.es/s?k=soporte+elevador+monitor+escritorio" },
                    { "label": "Soportes de monitor en IKEA", "url": "https://www.ikea.com/es/es/search/?q=soporte+monitor" }
                ]
            },
            {
                "id": 7,
                "title": "Decoración para la habitación (Estantería, Figuras, Pósteres y LED)",
                "icon": "deco",
                "isStar": false,
                "explanation": "Voy a tener una estantería flotante debajo de mi sofá y me encantaría llenarla con unas figuras chulas para decorar, unas tiras LED y unos pósteres enmarcados que le den mucha personalidad al cuarto.",
                "links": [
                    { "label": "Ejemplo de habitación decorada (Pinterest)", "url": "https://www.pinterest.es/search/pins/?q=habitacion+estanteria+flotante+figuras+posters+led" },
                    { "label": "Pósteres enmarcados (Amazon)", "url": "https://www.amazon.es/s?k=posters+enmarcados+habitacion" }
                ]
            },
            {
                "id": 8,
                "title": "Monitor Gaming",
                "icon": "monitor",
                "isStar": true,
                "pendingNote": "Enlace pendiente de añadir en Personalizar",
                "explanation": "Este es uno de mis caprichos estrella. Para una buena experiencia gaming es súper importante un buen monitor. He comparado uno con la mejor relación calidad-precio (os dejo el enlace abajo), pero si no pudiera ser, no pasa nada: puedo heredar el monitor de papá y él se queda con mi televisión, aunque estaría genial tener este.",
                "links": []
            },
            {
                "id": 9,
                "title": "Teclado, Ratón para Xbox y Mousepad verde",
                "icon": "gaming",
                "isStar": true,
                "pendingNote": "Enlaces compatibles con Xbox pendientes de añadir en Personalizar",
                "explanation": "Mi otro caprichito estrella: un teclado y un ratón buenos para gaming que también me sirven para otras cosas en la Xbox, además de un mousepad verde para seguir con la paleta de colores de la habitación. IMPORTANTE: por favor, elegid exactamente los que yo ponga en los enlaces porque tienen que ser compatibles con Xbox y otros no valen.",
                "links": []
            }
        ]
    }
    </script>

    <!-- Lienzos de estrellas -->
    <canvas id="starsCanvas"></canvas>
    <canvas id="celebrationCanvas"></canvas>

    <!-- Aviso flotante -->
    <div id="toastMsg" class="toast-msg hidden" role="status" aria-live="polite"></div>

    <div class="app-shell">
        <!-- Cabecera superior -->
        <header class="top-bar">
            <div class="brand">
                <span class="brand-star" aria-hidden="true">✨</span>
                <div>
                    <div class="brand-title">Carta a los Reyes Magos</div>
                    <div class="brand-sub">Noche de Reyes • Edición especial</div>
                </div>
            </div>
            <button id="openEditBtn" class="btn-outline-gold" type="button">
                <span>⚙️</span>
                <span>Personalizar</span>
            </button>
        </header>

        <!-- Barra de navegación con 3 pestañas -->
        <nav class="tabs-nav" aria-label="Secciones de la carta">
            <div class="tabs-grid">
                <button id="tabBtn0" class="tab-btn active" type="button">1. La Carta</button>
                <button id="tabBtn1" class="tab-btn" type="button">2. Mis Deseos (9)</button>
                <button id="tabBtn2" class="tab-btn" type="button">3. Agradecimiento</button>
            </div>
        </nav>

        <!-- Contenido principal -->
        <main class="main-container">

            <!-- SECCIÓN 1: LA CARTA -->
            <section id="section0" class="fade-in">
                <div class="parchment">
                    <div class="parchment-body">
                        <div class="letter-top">
                            <div class="crowns" aria-hidden="true">👑 ✦ 👑 ✦ 👑</div>
                            <h1 class="letter-heading">Queridos Reyes Magos</h1>
                            <div class="gold-line"></div>
                        </div>

                        <div id="displayLetter" class="letter-text"></div>

                        <div class="letter-footer">
                            <div>
                                <div class="sig-label">Con mucho cariño,</div>
                                <div id="displayName1" class="sig-name">Víctor</div>
                            </div>
                            <button id="goToWishesBtn" class="btn-gold" type="button">
                                Ver mi lista de deseos →
                            </button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECCIÓN 2: MIS DESEOS -->
            <section id="section1" class="hidden fade-in">
                <div class="wishes-header">
                    <div>
                        <h2 class="wishes-title">Mi Lista de Deseos</h2>
                        <div id="wishesCounter" class="wishes-counter">Regalo 1 de 9</div>
                    </div>
                    <div class="view-switcher" role="group" aria-label="Modo de vista">
                        <button id="viewStepBtn" class="view-opt active" type="button">Vista paso a paso</button>
                        <button id="viewAllBtn" class="view-opt" type="button">Ver lista completa</button>
                    </div>
                </div>

                <!-- Vista Paso a Paso -->
                <div id="singleGiftBox"></div>

                <div id="stepControls" class="step-controls">
                    <button id="prevGiftBtn" class="btn-night" type="button">← Anterior</button>
                    <div id="giftDots" class="dots-wrap"></div>
                    <button id="nextGiftBtn" class="btn-gold" type="button">Siguiente →</button>
                </div>

                <!-- Vista Lista Completa -->
                <div id="allGiftsBox" class="all-gifts-grid hidden"></div>

                <div class="section-footer-nav">
                    <button id="backToLetterBtn" class="btn-night" type="button">← Volver a la carta</button>
                    <button id="goToThanksBtn" class="btn-gold" type="button">Ir al agradecimiento →</button>
                </div>
            </section>

            <!-- SECCIÓN 3: AGRADECIMIENTO -->
            <section id="section2" class="hidden fade-in">
                <div class="parchment">
                    <div class="parchment-body thanks-wrap">
                        <div class="thanks-badge-icon" aria-hidden="true">🌟</div>
                        <h2 class="letter-heading">¡Muchas gracias de corazón!</h2>
                        <div class="gold-line" style="margin-bottom: 26px;"></div>

                        <div id="displayThanks" class="letter-text" style="text-align: left;"></div>

                        <div style="margin-top: 30px;">
                            <div class="sig-label">Un abrazo enorme de</div>
                            <div id="displayName2" class="sig-name" style="font-size: 2rem;">Víctor</div>
                        </div>

                        <div class="seal-area">
                            <button id="goldenSealBtn" class="golden-seal-btn" type="button">
                                ✨ Enviar carta a Oriente ✨
                            </button>
                            <div id="magicSentBox" class="magic-sent-box hidden fade-in">
                                ✨ ¡Carta sellada y enviada con polvo de estrellas! Ya va camino de Oriente (y en casa seguro que han tomado muy buena nota).
                            </div>
                        </div>

                        <div style="margin-top: 30px; padding-top: 18px; border-top: 1px solid rgba(184, 139, 30, 0.3); text-align: left;">
                            <button id="backToWishesBtn" class="btn-night" type="button">← Revisar mis deseos</button>
                        </div>
                    </div>
                </div>
            </section>

        </main>
    </div>

    <!-- MODAL PERSONALIZAR -->
    <div id="editModal" class="modal-overlay hidden" role="dialog" aria-modal="true" aria-labelledby="editModalTitle">
        <div class="modal-panel fade-in">
            <div class="modal-header">
                <h2 id="editModalTitle" class="modal-title">⚙️ Personalizar mi Carta</h2>
                <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                    <button id="openResetConfirmBtn" class="btn-danger" type="button">↺ Restaurar carta original</button>
                    <button id="closeEditBtn" class="btn-gold" type="button">✓ Listo</button>
                </div>
            </div>

            <div class="export-card">
                <p>Cuando termines de editar tus textos o añadir tus enlaces en los regalos 8 y 9, descarga tu archivo <strong>index.html</strong> listo para subir a GitHub Pages o Tiiny.host:</p>
                <button id="exportHtmlBtn" class="btn-export-full" type="button">
                    ⬇️ Descargar index.html listo para publicar
                </button>
            </div>

            <div class="field-block">
                <label class="field-label" for="inputUserName">Tu nombre</label>
                <input id="inputUserName" class="field-input" type="text">
            </div>

            <div class="field-block">
                <label class="field-label" for="inputLetter">1. La Carta</label>
                <textarea id="inputLetter" class="field-textarea" rows="5"></textarea>
            </div>

            <div class="field-block">
                <div style="display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap;">
                    <label class="field-label" style="margin: 0;">2. Mis Deseos</label>
                    <button id="addGiftBtn" class="btn-night" type="button">+ Añadir regalo</button>
                </div>
                <div id="editGiftsContainer"></div>
            </div>

            <div class="field-block">
                <label class="field-label" for="inputThanks">3. Agradecimiento</label>
                <textarea id="inputThanks" class="field-textarea" rows="5"></textarea>
            </div>

            <div style="margin-top: 24px; display: flex; justify-content: flex-end;">
                <button id="closeEditBottomBtn" class="btn-gold" type="button">Guardar y cerrar ✨</button>
            </div>
        </div>
    </div>

    <!-- MODAL CONFIRMAR RESTAURACIÓN -->
    <div id="resetConfirmModal" class="modal-overlay hidden" role="dialog" aria-modal="true">
        <div class="confirm-box fade-in">
            <h3 style="font-family: var(--font-serif); color: var(--gold-100); font-size: 1.25rem; margin-bottom: 10px;">¿Restaurar la carta original?</h3>
            <p style="font-size: 0.9rem; color: #cbd5e1; margin-bottom: 20px;">Se volverá a los textos y los 9 regalos originales guardados dentro de este archivo.</p>
            <div style="display: flex; justify-content: flex-end; gap: 10px;">
                <button id="cancelResetBtn" class="btn-night" type="button">Cancelar</button>
                <button id="confirmResetBtn" class="btn-danger" style="background: #e11d48; color: #fff; border-color: #e11d48;" type="button">Sí, restaurar</button>
            </div>
        </div>
    </div>

    <script>
        (function () {
            "use strict";

            /* ==================== GESTIÓN SEGURA DE DATOS ==================== */
            function getStorageKey() {
                var ver = document.documentElement.getAttribute("data-version") || "v2026_clean_1";
                return "carta_reyes_victor_" + ver;
            }

            function isValidData(obj) {
                return Boolean(
                    obj &&
                    typeof obj === "object" &&
                    typeof obj.letter === "string" &&
                    typeof obj.thanks === "string" &&
                    Array.isArray(obj.gifts)
                );
            }

            function getEmbeddedData() {
                try {
                    var el = document.getElementById("carta-data");
                    if (el && el.textContent) {
                        var parsed = JSON.parse(el.textContent);
                        if (isValidData(parsed)) {
                            return parsed;
                        }
                    }
                } catch (err) {
                    console.error("Error leyendo datos embebidos:", err);
                }
                return {
                    userName: "Víctor",
                    letter: "Queridos Reyes Magos, aquí tienes mi carta de este año.",
                    thanks: "¡Muchas gracias de corazón!",
                    gifts: []
                };
            }

            function loadData() {
                try {
                    var saved = window.localStorage.getItem(getStorageKey());
                    if (saved) {
                        var parsed = JSON.parse(saved);
                        if (isValidData(parsed)) {
                            return parsed;
                        }
                    }
                } catch (err) {
                    // Entorno restringido o sin localStorage: usar datos embebidos
                }
                return getEmbeddedData();
            }

            function saveData() {
                try {
                    window.localStorage.setItem(getStorageKey(), JSON.stringify(state.data));
                } catch (err) {
                    // Ignorar si localStorage no está disponible
                }
            }

            var state = {
                data: loadData(),
                activeTab: 0,
                currentGiftIndex: 0,
                viewMode: "step" // "step" | "all"
            };

            /* ==================== UTILIDADES ==================== */
            function escapeHTML(str) {
                if (str === null || str === undefined) return "";
                return String(str)
                    .replace(/&/g, "&amp;")
                    .replace(/</g, "&lt;")
                    .replace(/>/g, "&gt;")
                    .replace(/"/g, "&quot;")
                    .replace(/'/g, "&#039;");
            }

            var toastTimer = null;
            function showToast(message) {
                var toast = document.getElementById("toastMsg");
                if (!toast) return;
                toast.textContent = message;
                toast.classList.remove("hidden");
                clearTimeout(toastTimer);
                toastTimer = setTimeout(function () {
                    toast.classList.add("hidden");
                }, 3500);
            }

            /* ==================== ILUSTRACIONES SVG TEMÁTICAS ==================== */
            function getGiftSVG(iconType) {
                var type = String(iconType || "default").toLowerCase();
                if (type === "ropa") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Ropa oversize, zapatillas y gorras">' +
                        '<defs><linearGradient id="bgRopa" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#111b3d"/><stop offset="100%" stop-color="#223469"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgRopa)"/>' +
                        '<circle cx="200" cy="145" r="95" fill="#e8c766" fill-opacity="0.12"/>' +
                        '<path d="M126 84 L168 68 Q200 86 232 68 L274 84 L302 150 L266 164 L250 124 L250 220 L150 220 L150 124 L134 164 L98 150 Z" fill="#fbf3d5" stroke="#d9ae3b" stroke-width="4" stroke-linejoin="round"/>' +
                        '<rect x="174" y="166" width="52" height="28" rx="8" fill="#f4e1a1" stroke="#b88b1e" stroke-width="2.5"/>' +
                        '<path d="M236 238 L328 238 Q338 238 334 224 Q326 212 300 208 L278 192 L252 204 Q240 208 236 220 Z" fill="#ffffff" stroke="#d9ae3b" stroke-width="3.5" stroke-linejoin="round"/>' +
                        '<path d="M256 222 Q284 226 308 215" fill="none" stroke="#111b3d" stroke-width="3.5" stroke-linecap="round"/>' +
                        '</svg>';
                }
                if (type === "cascos") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Cascos Xiaomi">' +
                        '<defs><linearGradient id="bgCascos" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0d1633"/><stop offset="100%" stop-color="#1e2f63"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgCascos)"/>' +
                        '<circle cx="200" cy="150" r="94" fill="#e8c766" fill-opacity="0.12"/>' +
                        '<path d="M122 162 A78 78 0 0 1 278 162" fill="none" stroke="#fbf3d5" stroke-width="14" stroke-linecap="round"/>' +
                        '<rect x="104" y="150" width="32" height="68" rx="14" fill="#d9ae3b" stroke="#fbf3d5" stroke-width="3"/>' +
                        '<rect x="264" y="150" width="32" height="68" rx="14" fill="#d9ae3b" stroke="#fbf3d5" stroke-width="3"/>' +
                        '<rect x="132" y="158" width="12" height="52" rx="6" fill="#0a1128"/>' +
                        '<rect x="256" y="158" width="12" height="52" rx="6" fill="#0a1128"/>' +
                        '<path d="M176 158 Q200 132 224 158" fill="none" stroke="#f4e1a1" stroke-width="3.5" stroke-linecap="round"/>' +
                        '<path d="M188 176 Q200 162 212 176" fill="none" stroke="#f4e1a1" stroke-width="3.5" stroke-linecap="round"/>' +
                        '</svg>';
                }
                if (type === "cama") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Sábanas de cama verdes">' +
                        '<defs><linearGradient id="bgCama" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0f2620"/><stop offset="100%" stop-color="#1b4332"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgCama)"/>' +
                        '<circle cx="200" cy="145" r="96" fill="#74c69d" fill-opacity="0.16"/>' +
                        '<rect x="86" y="88" width="228" height="72" rx="14" fill="#233d33" stroke="#d9ae3b" stroke-width="3"/>' +
                        '<rect x="108" y="110" width="84" height="38" rx="12" fill="#e9f5ee" stroke="#74c69d" stroke-width="2.5"/>' +
                        '<rect x="208" y="110" width="84" height="38" rx="12" fill="#e9f5ee" stroke="#74c69d" stroke-width="2.5"/>' +
                        '<rect x="74" y="146" width="252" height="82" rx="14" fill="#528a6b" stroke="#a6d1b8" stroke-width="3"/>' +
                        '<path d="M74 170 Q200 186 326 170 L326 214 Q326 228 312 228 L88 228 Q74 228 74 214 Z" fill="#2d6a4f"/>' +
                        '<rect x="90" y="228" width="14" height="22" rx="4" fill="#d9ae3b"/>' +
                        '<rect x="296" y="228" width="14" height="22" rx="4" fill="#d9ae3b"/>' +
                        '</svg>';
                }
                if (type === "cables") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Organizador de cables bajo la mesa">' +
                        '<defs><linearGradient id="bgCables" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#101833"/><stop offset="100%" stop-color="#1e2b54"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgCables)"/>' +
                        '<rect x="58" y="88" width="284" height="18" rx="6" fill="#d9ae3b"/>' +
                        '<rect x="104" y="106" width="12" height="44" fill="#94a3b8"/>' +
                        '<rect x="284" y="106" width="12" height="44" fill="#94a3b8"/>' +
                        '<path d="M94 142 L306 142 L296 204 Q294 214 282 214 L118 214 Q106 214 104 204 Z" fill="#091024" stroke="#f4e1a1" stroke-width="3.5"/>' +
                        '<rect x="130" y="164" width="140" height="28" rx="6" fill="#f8fafc" stroke="#94a3b8" stroke-width="2"/>' +
                        '<circle cx="156" cy="178" r="5" fill="#1e293b"/><circle cx="182" cy="178" r="5" fill="#1e293b"/><circle cx="208" cy="178" r="5" fill="#1e293b"/>' +
                        '<rect x="236" y="172" width="18" height="12" rx="3" fill="#ef4444"/>' +
                        '<path d="M156 164 C156 130 130 130 130 106" fill="none" stroke="#38bdf8" stroke-width="3.5" stroke-linecap="round"/>' +
                        '<path d="M208 164 C208 130 242 130 242 106" fill="none" stroke="#a78bfa" stroke-width="3.5" stroke-linecap="round"/>' +
                        '</svg>';
                }
                if (type === "led") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Tiras LED para la habitación">' +
                        '<defs>' +
                        '<linearGradient id="bgLed" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#140c2e"/><stop offset="50%" stop-color="#1e1147"/><stop offset="100%" stop-color="#0b1838"/></linearGradient>' +
                        '<linearGradient id="barLed" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#f43f5e"/><stop offset="50%" stop-color="#a855f7"/><stop offset="100%" stop-color="#06b6d4"/></linearGradient>' +
                        '</defs>' +
                        '<rect width="400" height="300" fill="url(#bgLed)"/>' +
                        '<rect x="52" y="58" width="296" height="18" rx="9" fill="url(#barLed)" opacity="0.35"/>' +
                        '<rect x="62" y="63" width="276" height="8" rx="4" fill="url(#barLed)"/>' +
                        '<rect x="74" y="176" width="122" height="58" rx="8" fill="#1e1b4b" stroke="#a855f7" stroke-width="2.5"/>' +
                        '<rect x="218" y="156" width="108" height="78" rx="8" fill="#1e1b4b" stroke="#06b6d4" stroke-width="2.5"/>' +
                        '<rect x="242" y="114" width="60" height="36" rx="5" fill="#0f172a" stroke="#38bdf8" stroke-width="2.5"/>' +
                        '<circle cx="110" cy="115" r="3" fill="#fbf3d5"/><circle cx="165" cy="98" r="2.5" fill="#fbf3d5"/><circle cx="312" cy="105" r="3" fill="#fbf3d5"/>' +
                        '</svg>';
                }
                if (type === "base") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Base elevadora de escritorio para monitor">' +
                        '<defs><linearGradient id="bgBase" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#101935"/><stop offset="100%" stop-color="#1d2c54"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgBase)"/>' +
                        '<rect x="118" y="52" width="164" height="96" rx="10" fill="#0a1024" stroke="#fbf3d5" stroke-width="3.5"/>' +
                        '<rect x="128" y="62" width="144" height="76" rx="4" fill="#1e3a5f"/>' +
                        '<rect x="188" y="148" width="24" height="18" fill="#cbd5e1"/>' +
                        '<rect x="166" y="164" width="68" height="7" rx="3" fill="#e2e8f0"/>' +
                        '<rect x="74" y="172" width="252" height="14" rx="5" fill="#d9ae3b"/>' +
                        '<rect x="84" y="186" width="14" height="54" rx="3" fill="#8f6710"/>' +
                        '<rect x="302" y="186" width="14" height="54" rx="3" fill="#8f6710"/>' +
                        '<rect x="114" y="218" width="84" height="18" rx="3" fill="#38bdf8" stroke="#0f172a" stroke-width="2"/>' +
                        '<rect x="120" y="200" width="74" height="18" rx="3" fill="#f59e0b" stroke="#0f172a" stroke-width="2"/>' +
                        '<rect x="214" y="214" width="74" height="22" rx="4" fill="#e2e8f0" stroke="#0f172a" stroke-width="2"/>' +
                        '</svg>';
                }
                if (type === "deco") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Decoración con estantería, figuras, pósteres y LED">' +
                        '<defs>' +
                        '<linearGradient id="bgDeco" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0d172a"/><stop offset="100%" stop-color="#162b30"/></linearGradient>' +
                        '<linearGradient id="ledDeco" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#34d399"/><stop offset="50%" stop-color="#a7f3d0"/><stop offset="100%" stop-color="#fde047"/></linearGradient>' +
                        '</defs>' +
                        '<rect width="400" height="300" fill="url(#bgDeco)"/>' +
                        '<rect x="40" y="22" width="320" height="10" rx="5" fill="url(#ledDeco)" opacity="0.35"/>' +
                        '<rect x="46" y="25" width="308" height="4" rx="2" fill="url(#ledDeco)"/>' +
                        '<rect x="74" y="50" width="64" height="82" rx="4" fill="#0f172a" stroke="#e8c766" stroke-width="3"/>' +
                        '<rect x="82" y="58" width="48" height="66" rx="2" fill="#1e3a5f"/><circle cx="106" cy="82" r="12" fill="#34d399"/>' +
                        '<rect x="168" y="44" width="64" height="88" rx="4" fill="#0f172a" stroke="#e8c766" stroke-width="3"/>' +
                        '<rect x="176" y="52" width="48" height="72" rx="2" fill="#2b1e4a"/><polygon points="200,64 214,94 186,94" fill="#fbf3d5"/>' +
                        '<rect x="262" y="50" width="64" height="82" rx="4" fill="#0f172a" stroke="#e8c766" stroke-width="3"/>' +
                        '<rect x="270" y="58" width="48" height="66" rx="2" fill="#19382e"/><circle cx="294" cy="91" r="15" fill="none" stroke="#fde047" stroke-width="3"/>' +
                        '<rect x="86" y="154" width="228" height="44" rx="12" fill="#2d4a43" stroke="#528a6b" stroke-width="2.5"/>' +
                        '<rect x="72" y="168" width="26" height="36" rx="8" fill="#233b35" stroke="#528a6b" stroke-width="2"/>' +
                        '<rect x="302" y="168" width="26" height="36" rx="8" fill="#233b35" stroke="#528a6b" stroke-width="2"/>' +
                        '<rect x="92" y="248" width="216" height="10" rx="4" fill="#d9ae3b"/>' +
                        '<rect x="96" y="258" width="208" height="4" rx="2" fill="url(#ledDeco)"/>' +
                        '<rect x="118" y="224" width="18" height="24" rx="5" fill="#38bdf8"/><circle cx="127" cy="217" r="8" fill="#fbf3d5"/>' +
                        '<rect x="174" y="220" width="20" height="28" rx="5" fill="#a855f7"/><circle cx="184" cy="213" r="9" fill="#fde047"/>' +
                        '<rect x="230" y="226" width="18" height="22" rx="4" fill="#34d399"/><circle cx="239" cy="219" r="8" fill="#e2e8f0"/>' +
                        '</svg>';
                }
                if (type === "monitor") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Monitor Gaming">' +
                        '<defs>' +
                        '<linearGradient id="bgMon" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#090e21"/><stop offset="100%" stop-color="#172347"/></linearGradient>' +
                        '<linearGradient id="glowMon" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#10b981"/><stop offset="50%" stop-color="#0ea5e9"/><stop offset="100%" stop-color="#8b5cf6"/></linearGradient>' +
                        '</defs>' +
                        '<rect width="400" height="300" fill="url(#bgMon)"/>' +
                        '<ellipse cx="200" cy="135" rx="138" ry="82" fill="url(#glowMon)" opacity="0.22"/>' +
                        '<rect x="74" y="54" width="252" height="148" rx="12" fill="#050814" stroke="#e8c766" stroke-width="3.5"/>' +
                        '<rect x="84" y="64" width="232" height="124" rx="6" fill="url(#glowMon)" opacity="0.25"/>' +
                        '<path d="M96 162 L145 110 L188 140 L242 86 L304 148" fill="none" stroke="#34d399" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>' +
                        '<circle cx="242" cy="86" r="6" fill="#fde047"/>' +
                        '<text x="200" y="178" text-anchor="middle" fill="#fbf3d5" font-family="sans-serif" font-size="11" font-weight="bold" letter-spacing="2">MONITOR GAMING</text>' +
                        '<path d="M188 202 L212 202 L218 232 L182 232 Z" fill="#334155"/>' +
                        '<path d="M142 246 L200 228 L258 246" fill="none" stroke="#e8c766" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/>' +
                        '</svg>';
                }
                if (type === "gaming") {
                    return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Teclado, Ratón para Xbox y Mousepad verde">' +
                        '<defs><linearGradient id="bgGam" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0b151a"/><stop offset="100%" stop-color="#132924"/></linearGradient></defs>' +
                        '<rect width="400" height="300" fill="url(#bgGam)"/>' +
                        '<rect x="38" y="88" width="324" height="148" rx="18" fill="#2d6a4f" stroke="#74c69d" stroke-width="3.5"/>' +
                        '<rect x="46" y="96" width="308" height="132" rx="12" fill="#1b4332"/>' +
                        '<rect x="64" y="118" width="194" height="84" rx="10" fill="#0f172a" stroke="#52b788" stroke-width="2.5"/>' +
                        '<g fill="#1e293b" stroke="#34d399" stroke-width="1">' +
                        '<rect x="76" y="130" width="18" height="12" rx="2"/><rect x="100" y="130" width="18" height="12" rx="2"/><rect x="124" y="130" width="18" height="12" rx="2"/><rect x="148" y="130" width="18" height="12" rx="2"/><rect x="172" y="130" width="18" height="12" rx="2"/><rect x="196" y="130" width="50" height="12" rx="2"/>' +
                        '<rect x="76" y="150" width="24" height="12" rx="2"/><rect x="106" y="150" width="18" height="12" rx="2" fill="#10b981"/><rect x="130" y="150" width="18" height="12" rx="2"/><rect x="154" y="150" width="18" height="12" rx="2"/><rect x="178" y="150" width="68" height="12" rx="2"/>' +
                        '<rect x="104" y="176" width="106" height="12" rx="3" fill="#34d399"/>' +
                        '</g>' +
                        '<rect x="284" y="124" width="46" height="74" rx="23" fill="#0f172a" stroke="#74c69d" stroke-width="2.5"/>' +
                        '<line x1="307" y1="124" x2="307" y2="154" stroke="#34d399" stroke-width="2"/>' +
                        '<rect x="304" y="136" width="6" height="12" rx="3" fill="#34d399"/>' +
                        '<rect x="135" y="48" width="130" height="24" rx="12" fill="#107c10" stroke="#a7f3d0" stroke-width="1.5"/>' +
                        '<text x="200" y="64" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="11" font-weight="bold">COMPATIBLE XBOX</text>' +
                        '</svg>';
                }
                return '<svg viewBox="0 0 400 300" xmlns="http://www.w3.org/2000/svg" aria-label="Regalo">' +
                    '<rect width="400" height="300" fill="#131e42"/>' +
                    '<rect x="135" y="110" width="130" height="110" rx="14" fill="#d9ae3b"/>' +
                    '<rect x="190" y="110" width="20" height="110" fill="#0a1128"/>' +
                    '<rect x="135" y="152" width="130" height="18" fill="#0a1128"/>' +
                    '<circle cx="182" cy="94" r="18" fill="none" stroke="#fbf3d5" stroke-width="6"/>' +
                    '<circle cx="218" cy="94" r="18" fill="none" stroke="#fbf3d5" stroke-width="6"/>' +
                    '</svg>';
            }

            /* ==================== RENDERIZADO DE LA INTERFAZ ==================== */
            function renderAll() {
                var giftsCount = state.data.gifts.length;
                document.getElementById("tabBtn1").textContent = "2. Mis Deseos (" + giftsCount + ")";
                document.getElementById("displayLetter").textContent = state.data.letter || "";
                document.getElementById("displayThanks").textContent = state.data.thanks || "";
                document.getElementById("displayName1").textContent = state.data.userName || "Víctor";
                document.getElementById("displayName2").textContent = state.data.userName || "Víctor";

                renderGifts();
                updateTabsUI();
            }

            function updateTabsUI() {
                for (var i = 0; i < 3; i++) {
                    var sec = document.getElementById("section" + i);
                    var btn = document.getElementById("tabBtn" + i);
                    if (i === state.activeTab) {
                        sec.classList.remove("hidden");
                        btn.classList.add("active");
                    } else {
                        sec.classList.add("hidden");
                        btn.classList.remove("active");
                    }
                }
            }

            function setTab(index) {
                state.activeTab = index;
                updateTabsUI();
                window.scrollTo({ top: 0, behavior: "smooth" });
            }

            function buildGiftCardHTML(gift, index, total) {
                var isStar = Boolean(gift.isStar);
                var badge = isStar
                    ? '<span class="gift-badge badge-star">⭐ Regalo Estrella</span>'
                    : '<span class="gift-badge badge-normal">✨ Deseo #' + (index + 1) + '</span>';

                var linksHTML = "";
                if (gift.links && gift.links.length > 0) {
                    linksHTML = gift.links.map(function (link) {
                        return '<a class="link-chip" href="' + escapeHTML(link.url || "#") + '" target="_blank" rel="noopener noreferrer">' +
                            '<span>🔗</span><span>' + escapeHTML(link.label || "Ver enlace") + '</span><span style="opacity:0.7;">↗</span></a>';
                    }).join("");
                } else {
                    var noteText = gift.pendingNote || "Enlace pendiente de añadir en Personalizar";
                    linksHTML = '<div class="pending-note">' + escapeHTML(noteText) + '</div>';
                }

                return '<article class="parchment ' + (isStar ? 'gift-card-star' : '') + ' fade-in">' +
                    '<div class="gift-card">' +
                        '<div class="gift-visual">' +
                            getGiftSVG(gift.icon) +
                            badge +
                            '<span class="gift-num">#' + (index + 1) + ' de ' + total + '</span>' +
                        '</div>' +
                        '<div class="gift-details">' +
                            '<div>' +
                                (isStar ? '<span class="star-kicker">⭐ Capricho Estrella</span>' : '') +
                                '<h3 class="gift-name">' + escapeHTML(gift.title || "Regalo") + '</h3>' +
                                '<div class="gift-sublabel">Por qué lo pido</div>' +
                                '<p class="gift-desc">' + escapeHTML(gift.explanation || "") + '</p>' +
                            '</div>' +
                            '<div class="gift-links-area">' +
                                '<div class="gift-sublabel" style="margin-top:0;">Ejemplos y enlaces</div>' +
                                '<div class="links-list">' + linksHTML + '</div>' +
                            '</div>' +
                        '</div>' +
                    '</div>' +
                '</article>';
            }

            function renderGifts() {
                var gifts = state.data.gifts || [];
                var singleBox = document.getElementById("singleGiftBox");
                var allBox = document.getElementById("allGiftsBox");
                var controls = document.getElementById("stepControls");
                var counter = document.getElementById("wishesCounter");
                var viewStepBtn = document.getElementById("viewStepBtn");
                var viewAllBtn = document.getElementById("viewAllBtn");

                if (gifts.length === 0) {
                    counter.textContent = "Sin regalos todavía";
                    singleBox.innerHTML = '<div class="parchment"><div class="parchment-body" style="text-align:center;">Añade regalos desde el botón <strong>⚙️ Personalizar</strong>.</div></div>';
                    allBox.innerHTML = singleBox.innerHTML;
                    controls.classList.add("hidden");
                    return;
                }

                if (state.currentGiftIndex >= gifts.length) state.currentGiftIndex = gifts.length - 1;
                if (state.currentGiftIndex < 0) state.currentGiftIndex = 0;

                if (state.viewMode === "step") {
                    viewStepBtn.classList.add("active");
                    viewAllBtn.classList.remove("active");
                    singleBox.classList.remove("hidden");
                    controls.classList.remove("hidden");
                    allBox.classList.add("hidden");

                    counter.textContent = "Regalo " + (state.currentGiftIndex + 1) + " de " + gifts.length;
                    singleBox.innerHTML = buildGiftCardHTML(gifts[state.currentGiftIndex], state.currentGiftIndex, gifts.length);

                    document.getElementById("prevGiftBtn").disabled = state.currentGiftIndex === 0;
                    document.getElementById("nextGiftBtn").textContent =
                        state.currentGiftIndex === gifts.length - 1 ? "Ir al agradecimiento →" : "Siguiente →";

                    var dotsEl = document.getElementById("giftDots");
                    dotsEl.innerHTML = "";
                    gifts.forEach(function (_, idx) {
                        var dot = document.createElement("button");
                        dot.type = "button";
                        dot.className = "dot-btn" + (idx === state.currentGiftIndex ? " active" : "");
                        dot.setAttribute("aria-label", "Ir al regalo " + (idx + 1));
                        dot.addEventListener("click", function () {
                            state.currentGiftIndex = idx;
                            renderGifts();
                        });
                        dotsEl.appendChild(dot);
                    });
                } else {
                    viewStepBtn.classList.remove("active");
                    viewAllBtn.classList.add("active");
                    singleBox.classList.add("hidden");
                    controls.classList.add("hidden");
                    allBox.classList.remove("hidden");

                    counter.textContent = "Mostrando los " + gifts.length + " regalos";
                    allBox.innerHTML = gifts.map(function (g, i) {
                        return buildGiftCardHTML(g, i, gifts.length);
                    }).join("");
                }
            }

            /* ==================== MODAL PERSONALIZAR ==================== */
            function openEditModal() {
                document.getElementById("inputUserName").value = state.data.userName || "";
                document.getElementById("inputLetter").value = state.data.letter || "";
                document.getElementById("inputThanks").value = state.data.thanks || "";
                renderEditGifts();
                document.getElementById("editModal").classList.remove("hidden");
            }

            function closeEditModal() {
                document.getElementById("editModal").classList.add("hidden");
                renderAll();
            }

            function renderEditGifts() {
                var container = document.getElementById("editGiftsContainer");
                container.innerHTML = "";

                state.data.gifts.forEach(function (gift, gIdx) {
                    var card = document.createElement("div");
                    card.className = "edit-gift-item" + (gift.isStar ? " is-star" : "");

                    // Barra superior del regalo
                    var bar = document.createElement("div");
                    bar.className = "edit-gift-bar";

                    var leftGroup = document.createElement("div");
                    leftGroup.style.display = "flex";
                    leftGroup.style.alignItems = "center";
                    leftGroup.style.gap = "10px";
                    leftGroup.style.flexWrap = "wrap";

                    var numLabel = document.createElement("strong");
                    numLabel.style.color = "var(--gold-200)";
                    numLabel.style.fontSize = "0.86rem";
                    numLabel.textContent = "Regalo #" + (gIdx + 1);

                    var starLabel = document.createElement("label");
                    starLabel.className = "star-check";
                    var starInput = document.createElement("input");
                    starInput.type = "checkbox";
                    starInput.checked = Boolean(gift.isStar);
                    starInput.addEventListener("change", function () {
                        gift.isStar = starInput.checked;
                        saveData();
                        renderEditGifts();
                    });
                    starLabel.appendChild(starInput);
                    starLabel.appendChild(document.createTextNode(" ⭐ Regalo Estrella"));

                    leftGroup.appendChild(numLabel);
                    leftGroup.appendChild(starLabel);

                    var delBtn = document.createElement("button");
                    delBtn.type = "button";
                    delBtn.className = "btn-danger";
                    delBtn.textContent = "🗑️ Eliminar";
                    delBtn.addEventListener("click", function () {
                        state.data.gifts.splice(gIdx, 1);
                        saveData();
                        renderEditGifts();
                    });

                    bar.appendChild(leftGroup);
                    bar.appendChild(delBtn);
                    card.appendChild(bar);

                    // Título
                    var titleBlock = document.createElement("div");
                    titleBlock.className = "field-block";
                    titleBlock.style.marginTop = "0";
                    titleBlock.innerHTML = '<label class="field-label">Título del regalo</label>';
                    var titleInput = document.createElement("input");
                    titleInput.type = "text";
                    titleInput.className = "field-input";
                    titleInput.value = gift.title || "";
                    titleInput.addEventListener("input", function () {
                        gift.title = titleInput.value;
                        saveData();
                    });
                    titleBlock.appendChild(titleInput);
                    card.appendChild(titleBlock);

                    // Explicación
                    var expBlock = document.createElement("div");
                    expBlock.className = "field-block";
                    expBlock.innerHTML = '<label class="field-label">Explicación</label>';
                    var expArea = document.createElement("textarea");
                    expArea.className = "field-textarea";
                    expArea.rows = 3;
                    expArea.value = gift.explanation || "";
                    expArea.addEventListener("input", function () {
                        gift.explanation = expArea.value;
                        saveData();
                    });
                    expBlock.appendChild(expArea);
                    card.appendChild(expBlock);

                    // Enlaces
                    var linksBlock = document.createElement("div");
                    linksBlock.className = "field-block";
                    var linksTop = document.createElement("div");
                    linksTop.style.display = "flex";
                    linksTop.style.alignItems = "center";
                    linksTop.style.justifyContent = "space-between";
                    linksTop.style.gap = "8px";
                    linksTop.innerHTML = '<label class="field-label" style="margin:0;">Enlaces</label>';

                    var addLinkBtn = document.createElement("button");
                    addLinkBtn.type = "button";
                    addLinkBtn.className = "btn-night";
                    addLinkBtn.style.padding = "6px 12px";
                    addLinkBtn.style.fontSize = "0.78rem";
                    addLinkBtn.textContent = "+ Añadir enlace";
                    addLinkBtn.addEventListener("click", function () {
                        if (!Array.isArray(gift.links)) gift.links = [];
                        gift.links.push({ label: "Ver enlace", url: "https://" });
                        saveData();
                        renderEditGifts();
                    });
                    linksTop.appendChild(addLinkBtn);
                    linksBlock.appendChild(linksTop);

                    if (gift.links && gift.links.length > 0) {
                        gift.links.forEach(function (link, lIdx) {
                            var row = document.createElement("div");
                            row.className = "link-edit-row";

                            var lblIn = document.createElement("input");
                            lblIn.type = "text";
                            lblIn.className = "field-input";
                            lblIn.placeholder = "Nombre del enlace";
                            lblIn.value = link.label || "";
                            lblIn.addEventListener("input", function () {
                                link.label = lblIn.value;
                                saveData();
                            });

                            var urlIn = document.createElement("input");
                            urlIn.type = "url";
                            urlIn.className = "field-input";
                            urlIn.placeholder = "https://...";
                            urlIn.value = link.url || "";
                            urlIn.addEventListener("input", function () {
                                link.url = urlIn.value;
                                saveData();
                            });

                            var rmLinkBtn = document.createElement("button");
                            rmLinkBtn.type = "button";
                            rmLinkBtn.className = "btn-danger";
                            rmLinkBtn.textContent = "✕";
                            rmLinkBtn.addEventListener("click", function () {
                                gift.links.splice(lIdx, 1);
                                saveData();
                                renderEditGifts();
                            });

                            row.appendChild(lblIn);
                            row.appendChild(urlIn);
                            row.appendChild(rmLinkBtn);
                            linksBlock.appendChild(row);
                        });
                    } else {
                        var emptyP = document.createElement("p");
                        emptyP.style.fontSize = "0.82rem";
                        emptyP.style.color = "#94a3b8";
                        emptyP.style.marginTop = "6px";
                        emptyP.style.fontStyle = "italic";
                        emptyP.textContent = "Sin enlaces todavía. Pulsa '+ Añadir enlace' para pegar uno.";
                        linksBlock.appendChild(emptyP);
                    }

                    card.appendChild(linksBlock);
                    container.appendChild(card);
                });
            }

            /* ==================== EXPORTACIÓN SEGURA A INDEX.HTML ==================== */
            function exportStandaloneHTML() {
                try {
                    var clone = document.documentElement.cloneNode(true);
                    clone.setAttribute("data-version", "v_" + Date.now());

                    var dataScript = clone.querySelector("#carta-data");
                    if (dataScript) {
                        var closingTagPattern = new RegExp("<" + "/script", "gi");
                        var safeClosing = "<" + "\\/script";
                        var safeJson = JSON.stringify(state.data, null, 4).replace(closingTagPattern, safeClosing);
                        dataScript.textContent = "\n" + safeJson + "\n";
                    }

                    // Dejar el clon limpio: cerrar modales, toast y volver a la pestaña 1
                    ["#editModal", "#resetConfirmModal", "#toastMsg", "#magicSentBox"].forEach(function (sel) {
                        var node = clone.querySelector(sel);
                        if (node) node.classList.add("hidden");
                    });

                    ["#singleGiftBox", "#allGiftsBox", "#editGiftsContainer", "#giftDots"].forEach(function (sel) {
                        var node = clone.querySelector(sel);
                        if (node) node.innerHTML = "";
                    });

                    var finalHtml = "<!DOCTYPE html>\n" + clone.outerHTML;
                    var blob = new Blob([finalHtml], { type: "text/html;charset=utf-8" });
                    var url = URL.createObjectURL(blob);
                    var a = document.createElement("a");
                    a.href = url;
                    a.download = "index.html";
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(url);

                    showToast("⬇️ ¡index.html descargado y listo para publicar!");
                } catch (err) {
                    console.error(err);
                    showToast("⚠️ No se pudo descargar el archivo index.html.");
                }
            }

            /* ==================== ANIMACIÓN DE ESTRELLAS DE FONDO ==================== */
            function initStars() {
                var canvas = document.getElementById("starsCanvas");
                if (!canvas) return;
                var ctx = canvas.getContext("2d");
                var stars = [];

                function resize() {
                    canvas.width = window.innerWidth;
                    canvas.height = window.innerHeight;
                    var count = Math.min(95, Math.floor((canvas.width * canvas.height) / 15000));
                    stars = [];
                    for (var i = 0; i < count; i++) {
                        stars.push({
                            x: Math.random() * canvas.width,
                            y: Math.random() * canvas.height,
                            r: Math.random() * 1.4 + 0.4,
                            a: Math.random(),
                            s: Math.random() * 0.012 + 0.004,
                            d: Math.random() > 0.5 ? 1 : -1
                        });
                    }
                }

                function draw() {
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                    for (var i = 0; i < stars.length; i++) {
                        var st = stars[i];
                        st.a += st.s * st.d;
                        if (st.a >= 0.95) { st.a = 0.95; st.d = -1; }
                        if (st.a <= 0.15) { st.a = 0.15; st.d = 1; }
                        ctx.beginPath();
                        ctx.arc(st.x, st.y, st.r, 0, Math.PI * 2);
                        ctx.fillStyle = "rgba(251, 243, 213, " + st.a + ")";
                        ctx.fill();
                    }
                    window.requestAnimationFrame(draw);
                }

                window.addEventListener("resize", resize);
                resize();
                draw();
            }

            /* ==================== LLUVIA DE ESTRELLAS DORADAS ==================== */
            var particles = [];
            var celebrating = false;

            function drawStar(ctx, outerR, innerR) {
                var rot = (Math.PI / 2) * 3;
                var step = Math.PI / 5;
                ctx.beginPath();
                ctx.moveTo(0, -outerR);
                for (var i = 0; i < 5; i++) {
                    ctx.lineTo(Math.cos(rot) * outerR, Math.sin(rot) * outerR);
                    rot += step;
                    ctx.lineTo(Math.cos(rot) * innerR, Math.sin(rot) * innerR);
                    rot += step;
                }
                ctx.closePath();
                ctx.fill();
            }

            function animateCelebration() {
                var canvas = document.getElementById("celebrationCanvas");
                var ctx = canvas.getContext("2d");
                ctx.clearRect(0, 0, canvas.width, canvas.height);

                particles = particles.filter(function (p) { return p.alpha > 0.02; });
                for (var i = 0; i < particles.length; i++) {
                    var p = particles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.14;
                    p.alpha -= 0.011;
                    p.rot += p.vRot;

                    ctx.save();
                    ctx.globalAlpha = Math.max(0, p.alpha);
                    ctx.translate(p.x, p.y);
                    ctx.rotate(p.rot);
                    ctx.fillStyle = p.color;
                    drawStar(ctx, p.size, p.size * 0.45);
                    ctx.restore();
                }

                if (particles.length > 0) {
                    window.requestAnimationFrame(animateCelebration);
                } else {
                    celebrating = false;
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                }
            }

            function launchStarShower() {
                document.getElementById("magicSentBox").classList.remove("hidden");
                var canvas = document.getElementById("celebrationCanvas");
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;

                var colors = ["#fbf3d5", "#e8c766", "#d9ae3b", "#ffffff", "#fde047"];
                var ox = window.innerWidth / 2;
                var oy = window.innerHeight * 0.62;

                for (var i = 0; i < 90; i++) {
                    var angle = Math.random() * Math.PI * 2;
                    var speed = Math.random() * 7 + 2.5;
                    particles.push({
                        x: ox,
                        y: oy,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed - 3.8,
                        size: Math.random() * 6 + 3,
                        color: colors[Math.floor(Math.random() * colors.length)],
                        alpha: 1,
                        rot: Math.random() * Math.PI * 2,
                        vRot: (Math.random() - 0.5) * 0.2
                    });
                }

                if (!celebrating) {
                    celebrating = true;
                    animateCelebration();
                }
            }

            /* ==================== EVENT LISTENERS EN DOMCONTENTLOADED ==================== */
            function bindEvents() {
                // Pestañas principales
                document.getElementById("tabBtn0").addEventListener("click", function () { setTab(0); });
                document.getElementById("tabBtn1").addEventListener("click", function () { setTab(1); });
                document.getElementById("tabBtn2").addEventListener("click", function () { setTab(2); });

                // Botones de navegación entre secciones
                document.getElementById("goToWishesBtn").addEventListener("click", function () { setTab(1); });
                document.getElementById("backToLetterBtn").addEventListener("click", function () { setTab(0); });
                document.getElementById("goToThanksBtn").addEventListener("click", function () { setTab(2); });
                document.getElementById("backToWishesBtn").addEventListener("click", function () { setTab(1); });

                // Selector de vista de regalos
                document.getElementById("viewStepBtn").addEventListener("click", function () {
                    state.viewMode = "step";
                    renderGifts();
                });
                document.getElementById("viewAllBtn").addEventListener("click", function () {
                    state.viewMode = "all";
                    renderGifts();
                });

                // Botones Anterior / Siguiente
                document.getElementById("prevGiftBtn").addEventListener("click", function () {
                    if (state.currentGiftIndex > 0) {
                        state.currentGiftIndex -= 1;
                        renderGifts();
                    }
                });
                document.getElementById("nextGiftBtn").addEventListener("click", function () {
                    if (state.currentGiftIndex < state.data.gifts.length - 1) {
                        state.currentGiftIndex += 1;
                        renderGifts();
                    } else {
                        setTab(2);
                    }
                });

                // Sello dorado
                document.getElementById("goldenSealBtn").addEventListener("click", launchStarShower);

                // Modal Personalizar
                document.getElementById("openEditBtn").addEventListener("click", openEditModal);
                document.getElementById("closeEditBtn").addEventListener("click", closeEditModal);
                document.getElementById("closeEditBottomBtn").addEventListener("click", closeEditModal);
                document.getElementById("exportHtmlBtn").addEventListener("click", exportStandaloneHTML);

                // Campos de texto en Personalizar
                document.getElementById("inputUserName").addEventListener("input", function (e) {
                    state.data.userName = e.target.value;
                    saveData();
                });
                document.getElementById("inputLetter").addEventListener("input", function (e) {
                    state.data.letter = e.target.value;
                    saveData();
                });
                document.getElementById("inputThanks").addEventListener("input", function (e) {
                    state.data.thanks = e.target.value;
                    saveData();
                });

                // Añadir nuevo regalo
                document.getElementById("addGiftBtn").addEventListener("click", function () {
                    state.data.gifts.push({
                        id: Date.now(),
                        title: "Nuevo regalo",
                        icon: "default",
                        isStar: false,
                        explanation: "Escribe aquí por qué te hace ilusión este regalo...",
                        links: []
                    });
                    saveData();
                    renderEditGifts();
                });

                // Confirmación de restaurar carta original
                document.getElementById("openResetConfirmBtn").addEventListener("click", function () {
                    document.getElementById("resetConfirmModal").classList.remove("hidden");
                });
                document.getElementById("cancelResetBtn").addEventListener("click", function () {
                    document.getElementById("resetConfirmModal").classList.add("hidden");
                });
                document.getElementById("confirmResetBtn").addEventListener("click", function () {
                    state.data = getEmbeddedData();
                    state.currentGiftIndex = 0;
                    saveData();
                    document.getElementById("resetConfirmModal").classList.add("hidden");
                    openEditModal();
                    renderAll();
                    showToast("↺ Carta restaurada a la versión original.");
                });
            }

            function initApp() {
                initStars();
                bindEvents();
                renderAll();
            }

            if (document.readyState === "loading") {
                document.addEventListener("DOMContentLoaded", initApp);
            } else {
                initApp();
            }
        })();
    </script>
</body>
</html>
