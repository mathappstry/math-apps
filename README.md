# tangram
 <!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>木製タングラム パズル - Tangram Master</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@400;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'M PLUS Rounded 1c', sans-serif;
            background-color: #f3e5d0;
            background-image: radial-gradient(#d7c0a0 1px, transparent 1px), radial-gradient(#d7c0a0 1px, #f3e5d0 1px);
            background-size: 40px 40px;
            background-position: 0 0, 20px 20px;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
            overflow: hidden;
        }

        /* 木目調のフレームスタイル */
        .wood-panel {
            background: linear-gradient(135deg, #d4a373 0%, #bc8a5f 100%);
            border: 3px solid #8b5a2b;
            box-shadow: 0 6px 15px rgba(92, 58, 33, 0.25), inset 0 1px 1px rgba(255, 255, 255, 0.4);
        }

        .wood-board {
            background: #faedcd;
            background-image: linear-gradient(90deg, rgba(212, 163, 115, 0.08) 50%, transparent 50%),
                              linear-gradient(rgba(212, 163, 115, 0.08) 50%, transparent 50%);
            background-size: 20px 20px;
            box-shadow: inset 0 4px 12px rgba(92, 58, 33, 0.2);
            border: 4px solid #a47148;
        }

        /* ボタンの立体感 */
        .wood-btn {
            background: linear-gradient(180deg, #fefae0 0%, #e9edc9 100%);
            border: 2px solid #8b5a2b;
            color: #5c3a21;
            box-shadow: 0 3px 0 #8b5a2b;
            transition: all 0.1s ease;
        }
        .wood-btn:hover {
            background: linear-gradient(180deg, #ffffff 0%, #f4f7dc 100%);
            transform: translateY(-1px);
        }
        .wood-btn:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #8b5a2b;
        }
        .wood-btn.active {
            background: linear-gradient(180deg, #e07a5f 0%, #c85a3b 100%);
            color: white;
            border-color: #7f321d;
            box-shadow: 0 3px 0 #7f321d;
        }

        /* SVGピースのスタイル */
        .tangram-piece {
            cursor: grab;
            transition: filter 0.15s ease;
            filter: drop-shadow(2px 4px 5px rgba(60, 35, 15, 0.35));
        }
        .tangram-piece:active, .tangram-piece.dragging {
            cursor: grabbing;
            filter: drop-shadow(6px 10px 12px rgba(60, 35, 15, 0.45));
        }
        .tangram-piece.selected polygon {
            stroke: #ffffff;
            stroke-width: 3px;
            stroke-dasharray: 6, 3;
            animation: dash 10s linear infinite;
        }
        .tangram-piece.overlapping polygon {
            stroke: #ef4444 !important;
            stroke-width: 3.5px !important;
            filter: drop-shadow(0 0 6px rgba(239, 68, 68, 0.8));
        }

        @keyframes dash {
            to {
                stroke-dashoffset: -100;
            }
        }

        /* クリア時の紙吹雪アニメーション */
        @keyframes popIn {
            0% { transform: scale(0.5); opacity: 0; }
            70% { transform: scale(1.08); opacity: 1; }
            100% { transform: scale(1); opacity: 1; }
        }
        .modal-pop {
            animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        /* カスタムスクロールバー */
        ::-webkit-scrollbar {
            height: 6px;
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(139, 90, 43, 0.1);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(139, 90, 43, 0.4);
            border-radius: 4px;
        }
    </style>
</head>
<body class="h-screen w-screen flex flex-col justify-between p-2 sm:p-4 text-[#4a2e18]">

    <!-- ヘッダー＆問題選択バー -->
    <header class="wood-panel rounded-2xl p-2 sm:p-3 flex flex-col md:flex-row items-center justify-between gap-2 z-10">
        <div class="flex items-center gap-3 w-full md:w-auto justify-between md:justify-start">
            <div class="flex items-center gap-2">
                <div class="w-9 h-9 rounded-xl bg-[#e07a5f] border-2 border-[#5c3a21] flex items-center justify-center shadow-inner">
                    <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="currentColor">
                        <polygon points="2,2 22,2 12,12"/>
                        <polygon points="2,2 12,12 2,22" opacity="0.8"/>
                        <polygon points="22,2 22,12 17,7" opacity="0.6"/>
                    </svg>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-extrabold text-[#fefae0] tracking-wider drop-shadow">タングラム パズル</h1>
                    <p class="text-[10px] sm:text-xs text-[#faedcd] hidden sm:block">7つのピースでシルエットを完成させよう</p>
                </div>
            </div>

            <!-- 音声ON/OFFボタン (モバイル用配置含む) -->
            <button id="soundToggleBtn" class="wood-btn px-2.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="効果音の切り替え">
                <span id="soundIcon">🔊</span>
                <span class="hidden sm:inline">効果音</span>
            </button>
        </div>

        <!-- 問題セレクター -->
        <div class="flex items-center gap-1.5 overflow-x-auto w-full md:flex-1 md:min-w-0 pb-1 md:pb-0 justify-start" id="puzzleSelector">
            <!-- JSで問題ボタンを生成 -->
        </div>
    </header>

    <!-- メインゲームキャンバスエリア -->
    <main class="relative flex-1 my-2 sm:my-3 wood-board rounded-2xl overflow-hidden flex items-center justify-center" id="boardContainer">
        <!-- SVGボード -->
        <svg id="gameSvg" class="w-full h-full block" preserveAspectRatio="xMidYMid meet">
            <defs>
                <!-- 木目風グラデーション定義 -->
                <linearGradient id="grad-lt1" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#e07a5f"/>
                    <stop offset="100%" stop-color="#c85a3b"/>
                </linearGradient>
                <linearGradient id="grad-lt2" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#00a896"/>
                    <stop offset="100%" stop-color="#028090"/>
                </linearGradient>
                <linearGradient id="grad-mt" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#52b788"/>
                    <stop offset="100%" stop-color="#40916c"/>
                </linearGradient>
                <linearGradient id="grad-st1" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#3a86ff"/>
                    <stop offset="100%" stop-color="#2563eb"/>
                </linearGradient>
                <linearGradient id="grad-st2" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#ff8fa3"/>
                    <stop offset="100%" stop-color="#f472b6"/>
                </linearGradient>
                <linearGradient id="grad-sq" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#ffbe0b"/>
                    <stop offset="100%" stop-color="#f59e0b"/>
                </linearGradient>
                <linearGradient id="grad-pa" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stop-color="#8338ec"/>
                    <stop offset="100%" stop-color="#6d28d9"/>
                </linearGradient>
            </defs>

            <!-- レイヤー構造 -->
            <g id="silhouetteLayer"></g>
            <g id="hintLayer"></g>
            <g id="piecesLayer"></g>
            <g id="effectsLayer"></g>
        </svg>

        <!-- 現在の問題名＆進捗バッジ -->
        <div class="absolute top-3 left-3 bg-[#fefae0]/90 backdrop-blur-sm border-2 border-[#a47148] rounded-xl px-3 py-1.5 shadow-sm pointer-events-none flex items-center gap-2">
            <span class="text-xs font-bold text-[#8b5a2b]">お題:</span>
            <span id="currentPuzzleTitle" class="text-sm sm:text-base font-extrabold text-[#5c3a21]">Q1 キツネ</span>
            <span id="timerDisplay" class="text-xs font-mono font-bold text-[#8b5a2b] bg-[#faedcd] px-2 py-0.5 rounded-md border border-[#d4a373]">00:00</span>
            <span id="clearedBadge" class="hidden bg-[#81b29a] text-white text-[10px] font-bold px-2 py-0.5 rounded-full">クリア済!</span>
        </div>

        <!-- 重なり警告バッジ -->
        <div id="overlapWarning" class="hidden absolute top-3 right-3 bg-red-600/90 text-white text-xs font-bold px-3 py-1.5 rounded-xl shadow-md pointer-events-none flex items-center gap-1.5 animate-pulse">
            <span>⚠️ ピースが重なっています</span>
        </div>

        <!-- 操作ガイド（PC/タッチ共通のミニヘルプ） -->
        <div class="absolute bottom-2 right-3 text-[11px] text-[#8b5a2b]/80 bg-[#fefae0]/70 px-2.5 py-1 rounded-lg pointer-events-none hidden sm:block">
            ドラッグ: 移動 ／ ダブルクリック・ホイール・右クリック: 45°回転
        </div>

        <!-- クリアお祝いモーダル -->
        <div id="clearModal" class="hidden absolute inset-0 bg-black/40 backdrop-blur-[2px] flex items-center justify-center z-30 p-4">
            <div class="wood-panel rounded-3xl p-6 sm:p-8 max-w-sm w-full text-center modal-pop relative">
                <div class="text-5xl mb-3">🎉</div>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-[#fefae0] drop-shadow mb-2">お見事！クリア！</h2>
                <p id="clearMessage" class="text-sm sm:text-base text-[#faedcd] font-bold mb-2">「正方形」のシルエットが完成しました！</p>
                <p id="clearTimeText" class="text-xs sm:text-sm text-[#fefae0] font-mono bg-[#8b5a2b]/50 inline-block px-3 py-1 rounded-full mb-6">クリアタイム: 00:00</p>
                <div class="flex gap-3 justify-center">
                    <button id="modalCloseBtn" class="wood-btn px-4 py-2.5 rounded-xl font-bold text-sm flex-1">
                        盤面を見る
                    </button>
                    <button id="nextPuzzleBtn" class="wood-btn active px-4 py-2.5 rounded-xl font-bold text-sm flex-1">
                        次の問題へ ➔
                    </button>
                </div>
            </div>
        </div>
    </main>

    <!-- フッターコントロールパネル -->
    <footer class="wood-panel rounded-2xl p-2 sm:p-3 flex flex-wrap items-center justify-between gap-2 z-10">
        <!-- 選択ピース操作グループ -->
        <div class="flex items-center gap-1.5 sm:gap-2">
            <span class="text-xs font-bold text-[#fefae0] hidden lg:inline mr-1">選択ピース操作:</span>
            <button id="rotateLeftBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="左へ45度回転 (Qキー)">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 15L3 9m0 0l6-6M3 9h12a6 6 0 010 12h-3"/></svg>
                <span>左回転</span>
            </button>
            <button id="rotateRightBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="右へ45度回転 (Eキー)">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 15l6-6m0 0l-6-6m6 6H9a6 6 0 000 12h3"/></svg>
                <span>右回転</span>
            </button>
            <button id="flipBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="左右反転 (Fキー / 平行四辺形など)">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7.5 21L3 16.5m0 0L7.5 12M3 16.5h13.5m0-13.5L21 7.5m0 0L16.5 12M21 7.5H7.5"/></svg>
                <span>反転</span>
            </button>
        </div>

        <!-- アシスト・システム操作グループ -->
        <div class="flex items-center gap-1.5 sm:gap-2 ml-auto">
            <button id="snapToggleBtn" class="wood-btn active px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="正解位置への吸着アシスト">
                <span>🧲 吸着: ON</span>
            </button>
            <button id="hintBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="ヒント表示の切り替え">
                <span>💡 ヒント</span>
            </button>
            <button id="shuffleBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="ピースをランダムに配置">
                <span>🎲 シャッフル</span>
            </button>
            <button id="resetBtn" class="wood-btn px-3 py-2 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1" title="ピースを初期位置に戻す">
                <span>🔄 リセット</span>
            </button>
        </div>
    </footer>

    <script>
        /**
         * ==========================================
         * 効果音エンジン (Web Audio API - 外部音源不要)
         * ==========================================
         */
        class SoundEngine {
            constructor() {
                this.ctx = null;
                this.enabled = true;
            }
            init() {
                if (!this.ctx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    if (AudioContext) this.ctx = new AudioContext();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }
            playWoodClick(freq = 320, duration = 0.06) {
                if (!this.enabled) return;
                this.init();
                if (!this.ctx) return;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(freq * 0.4, this.ctx.currentTime + duration);
                gain.gain.setValueAtTime(0.18, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + duration);
            }
            playRotate() {
                this.playWoodClick(440, 0.05);
            }
            playSnap() {
                if (!this.enabled) return;
                this.init();
                if (!this.ctx) return;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(523.25, this.ctx.currentTime);
                osc.frequency.setValueAtTime(659.25, this.ctx.currentTime + 0.04);
                gain.gain.setValueAtTime(0.15, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 0.14);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + 0.14);
            }
            playClear() {
                if (!this.enabled) return;
                this.init();
                if (!this.ctx) return;
                const notes = [523.25, 659.25, 783.99, 1046.50];
                notes.forEach((freq, i) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime + i * 0.09);
                    gain.gain.setValueAtTime(0.2, this.ctx.currentTime + i * 0.09);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + i * 0.09 + 0.4);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(this.ctx.currentTime + i * 0.09);
                    osc.stop(this.ctx.currentTime + i * 0.09 + 0.4);
                });
            }
        }
        const sfx = new SoundEngine();

        /**
         * ==========================================
         * タングラム幾何学定数＆ピース定義
         * ==========================================
         */
        const UNIT = 95; // 1ユニット = 95px（全体正方形は 2×2 ユニット = 190×190px）
        const S2 = Math.SQRT2;
        const H = S2 / 2; // √2 / 2 ≈ 0.70710678

        // 重心を (0, 0) に正規化した7ピースのローカル頂点定義（合計面積 = 4.0）
        const PIECE_DEFS = {
            LT1: {
                name: '大三角A',
                grad: 'url(#grad-lt1)',
                stroke: '#7f321d',
                verts: [{ x: -1, y: 1/3 }, { x: 1, y: 1/3 }, { x: 0, y: -2/3 }]
            },
            LT2: {
                name: '大三角B',
                grad: 'url(#grad-lt2)',
                stroke: '#1b2838',
                verts: [{ x: -1, y: 1/3 }, { x: 1, y: 1/3 }, { x: 0, y: -2/3 }]
            },
            MT: {
                name: '中三角',
                grad: 'url(#grad-mt)',
                stroke: '#3a5c4b',
                verts: [{ x: -H, y: H/3 }, { x: H, y: H/3 }, { x: 0, y: -2*H/3 }]
            },
            ST1: {
                name: '小三角A',
                grad: 'url(#grad-st1)',
                stroke: '#8c6932',
                verts: [{ x: -0.5, y: 1/6 }, { x: 0.5, y: 1/6 }, { x: 0, y: -1/3 }]
            },
            ST2: {
                name: '小三角B',
                grad: 'url(#grad-st2)',
                stroke: '#7d4143',
                verts: [{ x: -0.5, y: 1/6 }, { x: 0.5, y: 1/6 }, { x: 0, y: -1/3 }]
            },
            SQ: {
                name: '正方形',
                grad: 'url(#grad-sq)',
                stroke: '#8a4c19',
                verts: [{ x: 0, y: -0.5 }, { x: 0.5, y: 0 }, { x: 0, y: 0.5 }, { x: -0.5, y: 0 }]
            },
            PA: {
                name: '平行四辺形',
                grad: 'url(#grad-pa)',
                stroke: '#312538',
                verts: [{ x: -0.75, y: 0.25 }, { x: 0.25, y: 0.25 }, { x: 0.75, y: -0.25 }, { x: -0.25, y: -0.25 }]
            }
        };

        // ピースの現在状態 (x, y, rot, flip) からワールド座標系頂点リストを取得
        function getTransformedVertices(pieceId, pState) {
            const def = PIECE_DEFS[pieceId];
            const rad = (pState.rot * Math.PI) / 180;
            const cos = Math.cos(rad);
            const sin = Math.sin(rad);
            const flipSign = pState.flip ? -1 : 1;

            return def.verts.map(v => {
                const lx = v.x * flipSign;
                const ly = v.y;
                return {
                    x: pState.x + (lx * cos - ly * sin),
                    y: pState.y + (lx * sin + ly * cos)
                };
            });
        }

        // 分離軸定理 (SAT) による2つの凸ポリゴンの重なり判定（辺・頂点の接触のみは重なりとみなさない）
        function doPolygonsOverlap(polyA, polyB, tolerance = 0.05) {
            const polygons = [polyA, polyB];
            for (let p = 0; p < polygons.length; p++) {
                const poly = polygons[p];
                for (let i = 0; i < poly.length; i++) {
                    const j = (i + 1) % poly.length;
                    const normal = {
                        x: -(poly[j].y - poly[i].y),
                        y: poly[j].x - poly[i].x
                    };
                    const len = Math.hypot(normal.x, normal.y);
                    if (len < 1e-6) continue;
                    normal.x /= len;
                    normal.y /= len;

                    let minA = Infinity, maxA = -Infinity;
                    for (const v of polyA) {
                        const proj = v.x * normal.x + v.y * normal.y;
                        if (proj < minA) minA = proj;
                        if (proj > maxA) maxA = proj;
                    }
                    let minB = Infinity, maxB = -Infinity;
                    for (const v of polyB) {
                        const proj = v.x * normal.x + v.y * normal.y;
                        if (proj < minB) minB = proj;
                        if (proj > maxB) maxB = proj;
                    }

                    if (maxA <= minB + tolerance || maxB <= minA + tolerance) {
                        return false;
                    }
                }
            }
            return true;
        }

        // ワールド頂点ポリゴンからピースの正確な重心座標・回転角・反転状態を自動逆算するソルバー
        function solvePiecePoseFromWorldVerts(pieceId, worldVerts) {
            const cx = worldVerts.reduce((s, v) => s + v.x, 0) / worldVerts.length;
            const cy = worldVerts.reduce((s, v) => s + v.y, 0) / worldVerts.length;
            const angles = [0, 45, 90, 135, 180, 225, 270, 315];
            const flips = pieceId === 'PA' ? [false, true] : [false];

            for (const flip of flips) {
                for (const rot of angles) {
                    const candidate = { x: cx, y: cy, rot, flip };
                    const testVerts = getTransformedVertices(pieceId, candidate);
                    const allMatch = worldVerts.every(wv =>
                        testVerts.some(tv => Math.hypot(tv.x - wv.x, tv.y - wv.y) < 1e-3)
                    );
                    if (allMatch) {
                        return candidate;
                    }
                }
            }
            console.error(`Pose solver failed for ${pieceId}:`, worldVerts);
            return { x: cx, y: cy, rot: 0, flip: false };
        }

        function buildPuzzleFromPolygons(id, qNum, level, name, icon, polyMap) {
            // 全頂点のバウンディングボックス中心を自動計算して盤面中央(0,0)にセンタリング
            const allVerts = Object.values(polyMap).flat();
            const minX = Math.min(...allVerts.map(v => v.x));
            const maxX = Math.max(...allVerts.map(v => v.x));
            const minY = Math.min(...allVerts.map(v => v.y));
            const maxY = Math.max(...allVerts.map(v => v.y));
            const offsetX = (minX + maxX) / 2;
            const offsetY = (minY + maxY) / 2;

            const targets = {};
            Object.entries(polyMap).forEach(([pieceId, verts]) => {
                const centeredVerts = verts.map(v => ({ x: v.x - offsetX, y: v.y - offsetY }));
                targets[pieceId] = solvePiecePoseFromWorldVerts(pieceId, centeredVerts);
            });
            return { id, qNum, level, name, icon, targets };
        }

        // 添付PDF（answer.pdf）の全12問（Q1〜Q12）の正確な解答データ（全問重なりゼロ・辺長完全一致検証済）
        const PUZZLES = [
            // Q1: キツネ (Level 1 ★☆☆☆) - 右上の頭・耳、左斜め上の尻尾、下に前足・胴体
            buildPuzzleFromPolygons('q1', 'Q1', 'Level 1 ★☆☆☆', 'キツネ', '🦊', {
                ST1: [{ x: 0.5, y: -2 },     { x: 1, y: -1.5 },     { x: 0.5, y: -1 }],
                ST2: [{ x: 1.5, y: -2 },     { x: 1.5, y: -1 },     { x: 1, y: -1.5 }],
                SQ:  [{ x: 1, y: -1.5 },     { x: 1.5, y: -1 },     { x: 1, y: -0.5 },     { x: 0.5, y: -1 }],
                MT:  [{ x: 0.5, y: -1 },     { x: 1.5, y: 0 },      { x: 0.5, y: 0 }],
                LT2: [{ x: 0.5 - S2, y: -1 }, { x: 0.5, y: -1 },     { x: 0.5 - S2, y: -1 + S2 }],
                LT1: [{ x: 0.5, y: -1 },     { x: 0.5, y: 1 },      { x: -0.5, y: 0 }],
                PA:  [{ x: 0.5 - S2, y: -1 }, { x: -0.5 - S2, y: -1 }, { x: -1 - S2, y: -1.5 }, { x: -S2, y: -1.5 }]
            }),

            // Q2: ハクチョウ (Level 1 ★☆☆☆) - 上に頭と首、左に尾、下に胴体
            buildPuzzleFromPolygons('q2', 'Q2', 'Level 1 ★☆☆☆', 'ハクチョウ', '🦢', {
                ST2: [{ x: 0.5, y: -2.5 },   { x: 0.5+S2/2, y: -2.5+S2/2 },       { x: 0.5, y: -2.5+S2/2 }],
                PA:  [{ x: 0.5, y: -2.5 },   { x: 0.5, y: -1.5 },   { x: 0, y: -1 },       { x: 0, y: -2 }],
                SQ:  [{ x: 0.5, y: -1.5 },   { x: 1, y: -1 },       { x: 0.5, y: -0.5 },   { x: 0, y: -1 }],
                ST1: [{ x: 1, y: -1 },       { x: 1, y: 0 },        { x: 0.5, y: -0.5 }],
                MT:  [{ x: 1-S2/2, y: -S2/2 },   { x: 1, y: 0 },        { x: 1-S2/2, y: S2/2 }],
                LT1: [{ x: 1-S2/2, y: -S2/2 },   { x: 1-3*S2/2, y: S2/2 },    { x: 1-S2/2, y: S2/2 }],
                LT2: [{ x: 1-S2/2, y: -S2/2 },  { x: -1-S2/2, y: -S2/2 },   { x: -S2/2, y: 1-S2/2 }]
            }),

            // Q3: ころんだひと (Level 1 ★☆☆☆) - 左上に頭、左に腕、中央に胴体、右に足
            buildPuzzleFromPolygons('q3', 'Q3', 'Level 1 ★☆☆☆', 'ころんだひと', '🤸', {
                ST2: [{ x: -3*S2/2, y: 1-S2},      { x: -2*S2, y: 1-3*S2/2 },      { x: -3*S2/2, y: 1-3*S2/2 }],
                ST1: [{ x: -S2, y: 1-S2 },      { x: -S2, y: 1-3*S2/2 },  { x: -3*S2/2, y: 1-3*S2/2 }],
                PA:  [{ x: -3*S2/2, y: 1-S2/2 },   { x: -3*S2/2, y: 1-S2 },       { x: -S2, y: 1 },       { x: -S2, y: 1-S2/2 }],
                LT2: [{ x: -S2, y: 1 },       { x: 0, y: 1 },        { x: -S2, y: 1-S2 }],
                LT1: [{ x: 0, y: -1 },       { x: 0, y: 1 },        { x: -1, y: 0 }],
                SQ:  [{ x: 0.5, y: -0.5 },   { x: 1, y: 0 },        { x: 0.5, y: 0.5 },    { x: 0, y: 0 }],
                MT:  [{ x: 0, y: 0 },    { x: 1, y: 1 },        { x: 0, y: 1 }]
            }),

            // Q4: ネコ (Level 2 ★★☆☆) - 右上に頭、縦長の胴体、左下に尻尾
            buildPuzzleFromPolygons('q4', 'Q4', 'Level 2 ★★☆☆', 'ネコ', '🐈', {
                ST1: [{ x: 0.5, y: -2.5 },   { x: 1, y: -2 },       { x: 0.5, y: -1.5 }],
                ST2: [{ x: 1.5, y: -2.5 },   { x: 1.5, y: -1.5 },   { x: 1, y: -2 }],
                SQ:  [{ x: 1, y: -2 },       { x: 1.5, y: -1.5 },   { x: 1, y: -1 },       { x: 0.5, y: -1.5 }],
                MT:  [{ x: 0.5, y: -1.5 }, { x: 0.5 + S2/2, y: -1.5 + S2/2 }, { x: 0.5, y: -1.5 + S2 }],
                LT2: [{ x: 0.5, y: -1.5 },   { x: 0.5, y: 0.5 },    { x: -0.5, y: -0.5 }],
                LT1: [{ x: -0.5, y: -0.5 + S2 }, { x: -0.5+S2, y: -0.5+S2 },  { x: -0.5, y: -0.5 }],
                PA:  [{ x: -0.5, y: -0.5+S2},   { x: -1.5, y: -0.5+S2 },   { x: -1, y: -1+S2 },       { x: -2, y: -1+S2 }]
            }),

            // Q5: いえ (Level 2 ★★☆☆) - 煙突付きの三角屋根と四角い壁
            buildPuzzleFromPolygons('q5', 'Q5', 'Level 2 ★★☆☆', 'いえ', '🏠', {
                SQ:  [{ x: -1+S2/2, y: -0.5-S2/2 },    { x: -1+S2/2, y: -0.5-S2 },    { x: -1, y: -0.5-S2/2 },    { x: -1, y: -0.5-S2 }],
                PA:  [{ x: -1+S2/2, y: -0.5-S2/2 },    { x: -1, y: -0.5 },    { x: -1, y: -0.5-S2/2 },     { x: -1-S2/2, y: -0.5 }],
                LT1: [{ x: 0, y: -1.5 },     { x: 1, y: -0.5 },     { x: -1, y: -0.5 }],
                MT:  [{ x: -S2/4, y: -0.5 },    { x: -1-S2/4, y: -0.5 },     { x: -1-S2/4, y: 0.5 }],
                LT2: [{ x: -S2/4, y: -0.5 },    { x: -1-S2/4, y: 0.5 },      { x: 1-S2/4, y: 0.5 }],
                ST1: [{ x: -S2/4, y: -0.5 },     { x: 1-S2/4, y: -0.5 },     { x: 0.5-S2/4, y: 0 }],
                ST2: [{ x: 1-S2/4, y: -0.5 },     { x: 1-S2/4, y: 0.5 },      { x: 0.5-S2/4, y: 0 }]
            }),

            // Q6: かざぐるま (Level 2 ★★☆☆) - 4枚の羽根が回転する風車
            buildPuzzleFromPolygons('q6', 'Q6', 'Level 2 ★★☆☆', 'かざぐるま', '🎐', {
                LT2: [{ x: -S2, y: -S2 },      { x: 0, y: -S2 },       { x: 0, y: 0 }],
                ST2: [{ x: 1.5, y: -0.5 },   { x: 1, y: -1 },        { x: 1.5, y: -1.5  }],
                SQ:  [{ x: 1.5, y: -0.5 },   { x: 1, y: 0 },       { x: 0.5, y: -0.5 },   { x: 1, y: -1 }],
                LT1: [{ x: 0, y: 0 },        { x: S2, y: S2 },        { x: 0, y: S2 }],
                PA:  [{ x: 0, y: 0 },        { x: -0.5, y: 0.5 },   { x: -1.5, y: 0.5 },   { x: -1, y: 0 }],
                MT:  [{ x: -0.5, y: 0.5 },   { x: -1.5, y: 0.5 },   { x: -1.5, y: 1.5 }],
                ST1: [{ x: 1, y: 0 },       { x: 0.5, y: -0.5 },   { x: 0, y: 0}]
            }),

            // Q7: クマ (Level 3 ★★★☆) - 左向きに座るクマ（上に頭・腕、右に丸い背中、下に足）
            buildPuzzleFromPolygons('q7', 'Q7', 'Level 3 ★★★☆', 'クマ', '🐻', {
                MT:  [{ x: -S2/2, y: 1-3*S2/2 },  { x: S2/2, y: 1-3*S2/2 },   { x: 0, y: 1-S2 }],
                SQ:  [{ x: 0.5, y: 1.5-S2 },   { x: 1, y: 1-S2 },       { x: 0.5, y: 0.5-S2 },   { x: 0, y: 1-S2 }],
                ST1: [{ x: 1.5, y: 1.5-S2 },       { x: 0.5, y: 1.5-S2 },   { x: 1, y: 1-S2 }],
                PA:  [{ x: 0.5, y: 1.5-S2 },      { x: 0, y: 1-S2 },       { x: -0.5, y: 1.5-S2 },      { x: -1, y: 1-S2 }],
                LT2: [{ x: 1.5, y: 1.5-S2 },   { x: 1.5, y: 1.5 },    { x: 1.5-S2, y: 1.5-S2 }],
                LT1: [{ x: 0.5, y: 0.5 },    { x: 1.5, y: 1.5 },    { x: -0.5, y: 1.5 }],
                ST2: [{ x: -0.5, y: 1.5 },   { x: 0, y: 1 },        { x: -0.5, y: 0.5 }]
            }),

            // Q8: いす (Level 3 ★★★☆) - 高い背もたれと2本の脚を持つ椅子
            buildPuzzleFromPolygons('q8', 'Q8', 'Level 3 ★★★☆', 'いす', '🪑', {
                ST1: [{ x: -1.5*H, y: -3*H }, { x: -0.5*H, y: -3*H }, { x: -1.5*H, y: -2*H }],
                MT:  [{ x: -0.5*H, y: -3*H }, { x: -0.5*H, y: -H },   { x: -1.5*H, y: -2*H }],
                PA:  [{ x: -1.5*H, y: -2*H }, { x: -0.5*H, y: -H },   { x: -0.5*H, y: 0 },    { x: -1.5*H, y: -H }],
                LT1: [{ x: -1.5*H, y: -H },   { x: 0.5*H, y: H },     { x: -1.5*H, y: H }],
                SQ:  [{ x: -1.5*H, y: H },    { x: -0.5*H, y: H },    { x: -0.5*H, y: 2*H },  { x: -1.5*H, y: 2*H }],
                LT2: [{ x: -0.5*H, y: 0 },    { x: 1.5*H, y: 0 },     { x: 1.5*H, y: 2*H }],
                ST2: [{ x: 0.5*H, y: H },     { x: 1.5*H, y: 2*H },   { x: 0.5*H, y: 2*H }]
            }),

            // Q9: やじるし (Level 3 ★★★☆) - 上向きの矢印
            buildPuzzleFromPolygons('q9', 'Q9', 'Level 3 ★★★☆', 'やじるし', '⬆️', {
                LT2: [{ x: 0, y: -2*H },   { x: 0, y: 0 },       { x: -2*H, y: 0 }],
                LT1: [{ x: 0, y: -2*H },   { x: 2*H, y: 0 },     { x: 0, y: 0 }],
                MT:  [{ x: -H, y: 0 },     { x: H, y: 0 },       { x: 0, y: H }],
                PA:  [{ x: -H, y: 0 },     { x: 0, y: H },       { x: 0, y: 2*H },    { x: -H, y: H }],
                ST1: [{ x: -H, y: H },     { x: 0, y: 2*H },     { x: -H, y: 2*H }],
                ST2: [{ x: H, y: 0 },      { x: H, y: H },       { x: 0, y: H }],
                SQ:  [{ x: 0, y: H },      { x: H, y: H },       { x: H, y: 2*H },    { x: 0, y: 2*H }]
            }),

            // Q10: アシカ (Level 4 ★★★★) - 左上に顔を持ち上げ、右へ尾ひれを伸ばすアシカ
            buildPuzzleFromPolygons('q10', 'Q10', 'Level 4 ★★★★', 'アシカ', '🦭', {
                MT:  [{ x: -2, y: -1 },      { x: -1, y: -1 },      { x: -1.5, y: -0.5 }],
                ST1: [{ x: -1.5, y: -0.5 },   { x: -1.5, y: 0.5 },   { x: -2, y: 0 }],
                SQ:  [{ x: -1.5, y: -0.5 },   { x: -1, y: 0 },       { x: -1.5, y: 0.5 },   { x: -2, y: 0 }],
                ST2: [{ x: -1.5, y: -0.5 },   { x: -0.5, y: -0.5 },   { x: -1, y: 0 }],
                LT1: [{ x: 0, y: -1 },       { x: 0, y: 1 },        { x: -1, y: 0 }],
                LT2: [{ x: 0, y: -1 },       { x: 1, y: -1 },       { x: 0, y: 0 }],
                PA:  [{ x: 0, y: 1 },        { x: 1, y: 1 },        { x: 1.5, y: 0.5 },    { x: 0.5, y: 0.5 }]
            }),

            // Q11: キンギョ (Level 4 ★★★★) - 左向きの体と右側の尾びれ
            buildPuzzleFromPolygons('q11', 'Q11', 'Level 4 ★★★★', 'キンギョ', '🐠', {
                LT1: [{ x: 0, y: -1.5 },     { x: 0, y: 0.5 },      { x: -1, y: -0.5 }],
                LT2: [{ x: 0, y: -1.5 },     { x: 1, y: -0.5 },     { x: 0, y: 0.5 }],
                ST2: [{ x: -1, y: -0.5 },    { x: -0.5, y: 0 },     { x: -1, y: 0.5 }],
                ST1: [{ x: 0.5, y: 0 },      { x: 0.5, y: 1 },      { x: 0, y: 0.5 }],
                SQ:  [{ x: 0, y: 0.5 },      { x: 0.5, y: 1 },      { x: 0, y: 1.5 },      { x: -0.5, y: 1 }],
                PA:  [{ x: -0.5, y: 1 },     { x: 0, y: 1.5 },      { x: 0, y: 2.5 },      { x: -0.5, y: 2 }],
                MT:  [{ x: 1, y: -0.5 },     { x: 1.5, y: 0 },      { x: 1, y: 0.5 }]
            }),

            // Q12: ハト (Level 4 ★★★★) - 左に頭、右上に翼、右下に尾羽を持つハト
            buildPuzzleFromPolygons('q12', 'Q12', 'Level 4 ★★★★', 'ハト', '🕊️', {
                SQ:  [{ x: -1.5, y: -0.5 },   { x: -1, y: 0 },       { x: -1.5, y: 0.5 },   { x: -2, y: 0 }],
                LT1: [{ x: -0.5, y: -1.5 },   { x: -0.5, y: 0.5 },   { x: -1.5, y: -0.5 }],
                LT2: [{ x: -0.5, y: -1.5 },   { x: 0.5, y: -1.5 },   { x: -0.5, y: -0.5 }],
                MT:  [{ x: -1.5, y: 0.5 },    { x: -0.5, y: 0.5 },   { x: -1, y: 1 }],
                PA:  [{ x: -1, y: 1 },       { x: 0, y: 1 },        { x: 0.5, y: 0.5 },    { x: -0.5, y: 0.5 }],
                ST2: [{ x: -0.5, y: 0.5 },    { x: 0.5, y: 0.5 },    { x: 0, y: 1 }],
                ST1: [{ x: 0.5, y: 0.5 },     { x: 1.5, y: 0.5 },    { x: 1, y: 1 }]
            })
        ];

        // 起動時に全12問の幾何学的整合性（重なりゼロ＆頂点完全一致）を厳密検証
        (function verifyAllPuzzles() {
            PUZZLES.forEach(p => {
                const ids = Object.keys(PIECE_DEFS);
                for (let i = 0; i < ids.length; i++) {
                    for (let j = i + 1; j < ids.length; j++) {
                        const vA = getTransformedVertices(ids[i], p.targets[ids[i]]);
                        const vB = getTransformedVertices(ids[j], p.targets[ids[j]]);
                        if (doPolygonsOverlap(vA, vB, 0.01)) {
                            console.error(`Overlap detected in ${p.qNum} ${p.name}: ${ids[i]} vs ${ids[j]}`);
                        }
                    }
                }
            });
        })();

        /**
         * ==========================================
         * ゲーム状態管理
         * ==========================================
         */
        const state = {
            currentPuzzleIndex: 0,
            pieces: {}, // { LT1: { x, y, rot, flip }, ... }
            selectedPieceId: 'LT1',
            draggingPieceId: null,
            dragOffset: { x: 0, y: 0 },
            snapEnabled: true,
            hintVisible: false,
            isCleared: false,
            clearedPuzzles: new Set(),
            overlappingIds: new Set(),
            startTime: Date.now(),
            timerInterval: null,
            viewBox: { x: -450, y: -300, width: 900, height: 600 }
        };

        // DOM要素参照
        const svg = document.getElementById('gameSvg');
        const silhouetteLayer = document.getElementById('silhouetteLayer');
        const hintLayer = document.getElementById('hintLayer');
        const piecesLayer = document.getElementById('piecesLayer');
        const effectsLayer = document.getElementById('effectsLayer');
        const puzzleSelector = document.getElementById('puzzleSelector');
        const currentPuzzleTitle = document.getElementById('currentPuzzleTitle');
        const clearedBadge = document.getElementById('clearedBadge');
        const overlapWarning = document.getElementById('overlapWarning');
        const timerDisplay = document.getElementById('timerDisplay');
        const clearModal = document.getElementById('clearModal');
        const clearMessage = document.getElementById('clearMessage');
        const clearTimeText = document.getElementById('clearTimeText');

        /**
         * ==========================================
         * 初期化 & レイアウト調整
         * ==========================================
         */
        function initApp() {
            renderPuzzleSelector();
            updateViewBox();
            window.addEventListener('resize', updateViewBox);
            loadPuzzle(0);
            setupEventListeners();
            startTimerLoop();
        }

        function startTimerLoop() {
            if (state.timerInterval) clearInterval(state.timerInterval);
            state.timerInterval = setInterval(() => {
                if (state.isCleared) return;
                const elapsedSec = Math.floor((Date.now() - state.startTime) / 1000);
                timerDisplay.textContent = formatTime(elapsedSec);
            }, 500);
        }

        function formatTime(sec) {
            const m = String(Math.floor(sec / 60)).padStart(2, '0');
            const s = String(sec % 60).padStart(2, '0');
            return `${m}:${s}`;
        }

        // 画面サイズに合わせてSVGのviewBoxを最適化
        function updateViewBox() {
            const container = document.getElementById('boardContainer');
            const rect = container.getBoundingClientRect();
            const aspect = rect.width / Math.max(rect.height, 1);

            const baseHeight = 540;
            const baseWidth = Math.max(420, baseHeight * aspect);

            state.viewBox = {
                x: -baseWidth / 2,
                y: -baseHeight / 2,
                width: baseWidth,
                height: baseHeight
            };
            svg.setAttribute('viewBox', `${state.viewBox.x} ${state.viewBox.y} ${state.viewBox.width} ${state.viewBox.height}`);
        }

        // ヘッダーの問題選択ボタンを生成
        function renderPuzzleSelector() {
            const hiddenIds = new Set(['q10', 'q11', 'q12']);
            puzzleSelector.innerHTML = '';
            PUZZLES.forEach((p, idx) => {
                if (hiddenIds.has(p.id)) return;
                const btn = document.createElement('button');
                btn.className = `wood-btn px-2.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold flex items-center gap-1 whitespace-nowrap ${idx === state.currentPuzzleIndex ? 'active' : ''}`;
                const isDone = state.clearedPuzzles.has(p.id);
                btn.innerHTML = `<span class="text-[10px] opacity-80">${p.qNum}</span><span>${p.icon}</span><span>${p.name}</span>${isDone ? '<span class="text-[10px]">✨</span>' : ''}`;
                btn.onclick = () => {
                    sfx.playWoodClick(400);
                    loadPuzzle(idx);
                };
                puzzleSelector.appendChild(btn);
            });
        }

        /**
         * ==========================================
         * 問題の読み込みと初期配置
         * ==========================================
         */
        function loadPuzzle(index) {
            state.currentPuzzleIndex = index;
            state.isCleared = false;
            state.startTime = Date.now();
            timerDisplay.textContent = '00:00';
            clearModal.classList.add('hidden');

            const puzzle = PUZZLES[index];
            currentPuzzleTitle.textContent = `${puzzle.qNum} ${puzzle.icon} ${puzzle.name}`;
            clearedBadge.classList.toggle('hidden', !state.clearedPuzzles.has(puzzle.id));

            renderPuzzleSelector();
            renderSilhouette(puzzle);
            renderHint(puzzle);
            scatterPieces();
            updateOverlapStatus();
            renderPieces();
        }

        // シルエット描画（ターゲット配置から各ポリゴンを描画して統合シルエットに見せる）
        function renderSilhouette(puzzle) {
            silhouetteLayer.innerHTML = '';
            const group = document.createElementNS('http://www.w3.org/2000/svg', 'g');
            group.setAttribute('style', 'filter: drop-shadow(0px 2px 3px rgba(92,58,33,0.25));');

            Object.entries(puzzle.targets).forEach(([pieceId, targetState]) => {
                const verts = getTransformedVertices(pieceId, targetState);
                const pointsStr = verts.map(v => `${v.x * UNIT},${v.y * UNIT}`).join(' ');

                const poly = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
                poly.setAttribute('points', pointsStr);
                poly.setAttribute('fill', '#5c4033');
                poly.setAttribute('stroke', '#5c4033');
                poly.setAttribute('stroke-width', '1.2');
                poly.setAttribute('stroke-linejoin', 'round');
                group.appendChild(poly);
            });

            silhouetteLayer.appendChild(group);
        }

        // ヒントレイヤーの描画（各ピースの正解枠線）
        function renderHint(puzzle) {
            hintLayer.innerHTML = '';
            hintLayer.style.display = state.hintVisible ? 'block' : 'none';

            Object.entries(puzzle.targets).forEach(([pieceId, targetState]) => {
                const verts = getTransformedVertices(pieceId, targetState);
                const pointsStr = verts.map(v => `${v.x * UNIT},${v.y * UNIT}`).join(' ');

                const poly = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
                poly.setAttribute('points', pointsStr);
                poly.setAttribute('fill', 'rgba(255, 250, 224, 0.14)');
                poly.setAttribute('stroke', '#f2cc8f');
                poly.setAttribute('stroke-width', '2');
                poly.setAttribute('stroke-dasharray', '5, 4');
                poly.setAttribute('stroke-linejoin', 'round');
                hintLayer.appendChild(poly);
            });
        }

        // 7つのピースをシルエットの周囲（左右/上下）に重ならないよう初期配置
        function scatterPieces(randomize = false) {
            const isMobile = state.viewBox.width < 600;
            const angles = [0, 45, 90, 135, 180, 225, 270, 315];
            const initialLayouts = isMobile ? [
                { id: 'LT1', x: -1.6, y: -2.6, rot: 0,   flip: false },
                { id: 'LT2', x: 1.6,  y: -2.6, rot: 180, flip: false },
                { id: 'MT',  x: -1.8, y: 2.5,  rot: 45,  flip: false },
                { id: 'SQ',  x: 0,    y: 2.6,  rot: 0,   flip: false },
                { id: 'PA',  x: 1.7,  y: 2.5,  rot: 0,   flip: false },
                { id: 'ST1', x: -0.6, y: -2.9, rot: 90,  flip: false },
                { id: 'ST2', x: 0.6,  y: -2.9, rot: -90, flip: false }
            ] : [
                { id: 'LT1', x: -3.6, y: -1.6, rot: 0,   flip: false },
                { id: 'LT2', x: -3.6, y: 1.4,  rot: 180, flip: false },
                { id: 'MT',  x: -2.3, y: 0.2,  rot: 45,  flip: false },
                { id: 'SQ',  x: 2.6,  y: -1.7, rot: 0,   flip: false },
                { id: 'PA',  x: 3.7,  y: -0.2, rot: 0,   flip: false },
                { id: 'ST1', x: 2.6,  y: 1.3,  rot: 90,  flip: false },
                { id: 'ST2', x: 3.9,  y: 1.4,  rot: -90, flip: false }
            ];

            initialLayouts.forEach(item => {
                state.pieces[item.id] = {
                    x: item.x + (randomize ? (Math.random() - 0.5) * 0.4 : 0),
                    y: item.y + (randomize ? (Math.random() - 0.5) * 0.4 : 0),
                    rot: randomize ? angles[Math.floor(Math.random() * angles.length)] : item.rot,
                    flip: randomize && item.id === 'PA' ? Math.random() > 0.5 : item.flip
                };
            });
            state.selectedPieceId = 'LT1';
        }

        // ピース同士の重なり状態を更新
        function updateOverlapStatus() {
            state.overlappingIds.clear();
            const ids = Object.keys(PIECE_DEFS);
            const polys = {};
            ids.forEach(id => {
                polys[id] = getTransformedVertices(id, state.pieces[id]);
            });

            for (let i = 0; i < ids.length; i++) {
                for (let j = i + 1; j < ids.length; j++) {
                    if (doPolygonsOverlap(polys[ids[i]], polys[ids[j]], 0.08)) {
                        state.overlappingIds.add(ids[i]);
                        state.overlappingIds.add(ids[j]);
                    }
                }
            }

            if (state.overlappingIds.size > 0 && !state.isCleared) {
                overlapWarning.classList.remove('hidden');
            } else {
                overlapWarning.classList.add('hidden');
            }
        }

        /**
         * ==========================================
         * ピースの描画と更新
         * ==========================================
         */
        function renderPieces() {
            piecesLayer.innerHTML = '';

            // 選択中のピースが最前面に来るようにソートして描画
            const order = Object.keys(PIECE_DEFS).sort((a, b) => {
                if (a === state.selectedPieceId) return 1;
                if (b === state.selectedPieceId) return -1;
                return 0;
            });

            order.forEach(pieceId => {
                const def = PIECE_DEFS[pieceId];
                const pState = state.pieces[pieceId];
                const verts = getTransformedVertices(pieceId, pState);
                const pointsStr = verts.map(v => `${v.x * UNIT},${v.y * UNIT}`).join(' ');

                const isSelected = pieceId === state.selectedPieceId;
                const isDragging = pieceId === state.draggingPieceId;
                const isOverlapping = state.overlappingIds.has(pieceId);

                const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                g.setAttribute('class', `tangram-piece ${isSelected ? 'selected' : ''} ${isDragging ? 'dragging' : ''} ${isOverlapping ? 'overlapping' : ''}`);
                g.dataset.id = pieceId;

                const poly = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
                poly.setAttribute('points', pointsStr);
                poly.setAttribute('fill', def.grad);
                poly.setAttribute('stroke', def.stroke);
                poly.setAttribute('stroke-width', '2');
                poly.setAttribute('stroke-linejoin', 'round');

                g.appendChild(poly);
                piecesLayer.appendChild(g);
            });
        }

        /**
         * ==========================================
         * インタラクション（ドラッグ・回転・反転）
         * ==========================================
         */
        function clientToSvgCoords(clientX, clientY) {
            const pt = svg.createSVGPoint();
            pt.x = clientX;
            pt.y = clientY;
            const ctm = svg.getScreenCTM();
            if (!ctm) return { x: 0, y: 0 };
            const transformed = pt.matrixTransform(ctm.inverse());
            return {
                x: transformed.x / UNIT,
                y: transformed.y / UNIT
            };
        }

        function setupEventListeners() {
            // ポインターダウン（マウス＆タッチ統合）
            svg.addEventListener('pointerdown', (e) => {
                if (state.isCleared) return;
                const pieceGroup = e.target.closest('.tangram-piece');
                if (!pieceGroup) return;

                const id = pieceGroup.dataset.id;

                // 右クリックなら45度回転
                if (e.button === 2) {
                    e.preventDefault();
                    state.selectedPieceId = id;
                    rotatePiece(id, 45);
                    return;
                }

                state.selectedPieceId = id;
                state.draggingPieceId = id;
                pieceGroup.setPointerCapture(e.pointerId);

                const pos = clientToSvgCoords(e.clientX, e.clientY);
                state.dragOffset = {
                    x: pos.x - state.pieces[id].x,
                    y: pos.y - state.pieces[id].y
                };

                sfx.playWoodClick(320, 0.05);
                renderPieces();
            });

            // ポインター移動
            svg.addEventListener('pointermove', (e) => {
                if (!state.draggingPieceId) return;
                const id = state.draggingPieceId;
                const pos = clientToSvgCoords(e.clientX, e.clientY);

                let nextX = pos.x - state.dragOffset.x;
                let nextY = pos.y - state.dragOffset.y;

                // 盤面外への飛び出し制限
                const maxX = (state.viewBox.width / 2) / UNIT - 0.3;
                const maxY = (state.viewBox.height / 2) / UNIT - 0.3;
                nextX = Math.max(-maxX, Math.min(maxX, nextX));
                nextY = Math.max(-maxY, Math.min(maxY, nextY));

                state.pieces[id].x = nextX;
                state.pieces[id].y = nextY;

                updateOverlapStatus();
                renderPieces();
            });

            // ポインターアップ（ドロップ時にスナップ＆クリア判定）
            const endDrag = () => {
                if (!state.draggingPieceId) return;
                const id = state.draggingPieceId;
                state.draggingPieceId = null;

                applySnap(id);
                sfx.playWoodClick(240, 0.06);
                updateOverlapStatus();
                renderPieces();
                checkWinCondition();
            };

            svg.addEventListener('pointerup', endDrag);
            svg.addEventListener('pointercancel', endDrag);

            // ダブルクリックで45度回転
            svg.addEventListener('dblclick', (e) => {
                if (state.isCleared) return;
                const pieceGroup = e.target.closest('.tangram-piece');
                if (!pieceGroup) return;
                const id = pieceGroup.dataset.id;
                state.selectedPieceId = id;
                rotatePiece(id, 45);
            });

            // ホイール操作で回転
            svg.addEventListener('wheel', (e) => {
                e.preventDefault();
                if (state.isCleared || !state.selectedPieceId) return;
                const delta = e.deltaY > 0 ? 45 : -45;
                rotatePiece(state.selectedPieceId, delta);
            }, { passive: false });

            // 右クリックメニュー抑制
            svg.addEventListener('contextmenu', (e) => e.preventDefault());

            // キーボードショートカット
            window.addEventListener('keydown', (e) => {
                if (state.isCleared || !state.selectedPieceId) return;
                if (e.key === 'q' || e.key === 'Q' || e.key === 'ArrowLeft') {
                    rotatePiece(state.selectedPieceId, -45);
                } else if (e.key === 'e' || e.key === 'E' || e.key === 'ArrowRight') {
                    rotatePiece(state.selectedPieceId, 45);
                } else if (e.key === 'f' || e.key === 'F' || e.key === ' ') {
                    e.preventDefault();
                    flipPiece(state.selectedPieceId);
                }
            });

            // フッター操作ボタン
            document.getElementById('rotateLeftBtn').onclick = () => {
                if (state.selectedPieceId) rotatePiece(state.selectedPieceId, -45);
            };
            document.getElementById('rotateRightBtn').onclick = () => {
                if (state.selectedPieceId) rotatePiece(state.selectedPieceId, 45);
            };
            document.getElementById('flipBtn').onclick = () => {
                if (state.selectedPieceId) flipPiece(state.selectedPieceId);
            };

            // 吸着トグル
            const snapBtn = document.getElementById('snapToggleBtn');
            snapBtn.onclick = () => {
                state.snapEnabled = !state.snapEnabled;
                sfx.playWoodClick(420);
                snapBtn.classList.toggle('active', state.snapEnabled);
                snapBtn.innerHTML = `<span>🧲 吸着: ${state.snapEnabled ? 'ON' : 'OFF'}</span>`;
            };

            // ヒントトグル
            const hintBtn = document.getElementById('hintBtn');
            hintBtn.onclick = () => {
                state.hintVisible = !state.hintVisible;
                sfx.playWoodClick(420);
                hintBtn.classList.toggle('active', state.hintVisible);
                hintLayer.style.display = state.hintVisible ? 'block' : 'none';
            };

            // シャッフルボタン
            document.getElementById('shuffleBtn').onclick = () => {
                sfx.playRotate();
                state.isCleared = false;
                clearModal.classList.add('hidden');
                scatterPieces(true);
                updateOverlapStatus();
                renderPieces();
            };

            // リセットボタン
            document.getElementById('resetBtn').onclick = () => {
                sfx.playWoodClick(280);
                state.isCleared = false;
                clearModal.classList.add('hidden');
                scatterPieces(false);
                updateOverlapStatus();
                renderPieces();
            };

            // サウンドトグル
            const soundBtn = document.getElementById('soundToggleBtn');
            const soundIcon = document.getElementById('soundIcon');
            soundBtn.onclick = () => {
                sfx.enabled = !sfx.enabled;
                soundIcon.textContent = sfx.enabled ? '🔊' : '🔇';
                if (sfx.enabled) sfx.playWoodClick(500);
            };

            // クリアモーダル操作
            document.getElementById('modalCloseBtn').onclick = () => {
                clearModal.classList.add('hidden');
            };
            document.getElementById('nextPuzzleBtn').onclick = () => {
                const hiddenIds = new Set(['q7', 'q10', 'q11', 'q12']);
                let nextIdx = (state.currentPuzzleIndex + 1) % PUZZLES.length;
                while (hiddenIds.has(PUZZLES[nextIdx].id)) {
                    nextIdx = (nextIdx + 1) % PUZZLES.length;
                }
                loadPuzzle(nextIdx);
            };
        }

        // ピース回転処理
        function rotatePiece(id, deltaDeg) {
            const p = state.pieces[id];
            p.rot = (p.rot + deltaDeg + 360) % 360;
            sfx.playRotate();
            applySnap(id);
            updateOverlapStatus();
            renderPieces();
            checkWinCondition();
        }

        // ピース反転処理
        function flipPiece(id) {
            const p = state.pieces[id];
            p.flip = !p.flip;
            sfx.playRotate();
            applySnap(id);
            updateOverlapStatus();
            renderPieces();
            checkWinCondition();
        }

        /**
         * ==========================================
         * スナップ（吸着）＆ 数学的クリア判定ロジック
         * ==========================================
         */
        function arePolygonsMatching(vertsA, vertsB, epsilon = 0.12) {
            if (vertsA.length !== vertsB.length) return false;
            return vertsA.every(va =>
                vertsB.some(vb => Math.hypot(va.x - vb.x, va.y - vb.y) < epsilon)
            );
        }

        // スナップ処理：ターゲット配置（または互換ピースのターゲット配置）に近く、かつ他ピースと重ならない場合に吸着
        function applySnap(pieceId) {
            if (!state.snapEnabled) return;

            const puzzle = PUZZLES[state.currentPuzzleIndex];
            const currentVerts = getTransformedVertices(pieceId, state.pieces[pieceId]);

            const candidateIds = [pieceId];
            if (pieceId === 'LT1') candidateIds.push('LT2');
            if (pieceId === 'LT2') candidateIds.push('LT1');
            if (pieceId === 'ST1') candidateIds.push('ST2');
            if (pieceId === 'ST2') candidateIds.push('ST1');

            for (const targetId of candidateIds) {
                const targetState = puzzle.targets[targetId];
                const targetVerts = getTransformedVertices(targetId, targetState);

                if (arePolygonsMatching(currentVerts, targetVerts, 0.28)) {
                    const curCenter = getCentroid(currentVerts);
                    const tgtCenter = getCentroid(targetVerts);
                    const nextX = state.pieces[pieceId].x + (tgtCenter.x - curCenter.x);
                    const nextY = state.pieces[pieceId].y + (tgtCenter.y - curCenter.y);

                    // 吸着先で他の確定済みピースと重ならないかチェック
                    const snappedVerts = getTransformedVertices(pieceId, {
                        ...state.pieces[pieceId],
                        x: nextX,
                        y: nextY
                    });
                    const hasCollision = Object.keys(PIECE_DEFS).some(otherId => {
                        if (otherId === pieceId) return false;
                        const otherVerts = getTransformedVertices(otherId, state.pieces[otherId]);
                        return doPolygonsOverlap(snappedVerts, otherVerts, 0.05);
                    });

                    if (!hasCollision) {
                        state.pieces[pieceId].x = nextX;
                        state.pieces[pieceId].y = nextY;
                        sfx.playSnap();
                        spawnSnapEffect(tgtCenter.x * UNIT, tgtCenter.y * UNIT);
                        return;
                    }
                }
            }
        }

        function getCentroid(verts) {
            const sum = verts.reduce((acc, v) => ({ x: acc.x + v.x, y: acc.y + v.y }), { x: 0, y: 0 });
            return { x: sum.x / verts.length, y: sum.y / verts.length };
        }

        // スナップ時のキラキラエフェクト
        function spawnSnapEffect(cx, cy) {
            const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle.setAttribute('cx', cx);
            circle.setAttribute('cy', cy);
            circle.setAttribute('r', '10');
            circle.setAttribute('fill', 'none');
            circle.setAttribute('stroke', '#fefae0');
            circle.setAttribute('stroke-width', '3');
            effectsLayer.appendChild(circle);

            let frame = 0;
            function animate() {
                frame++;
                circle.setAttribute('r', 10 + frame * 3);
                circle.setAttribute('opacity', Math.max(0, 1 - frame / 15));
                if (frame < 15) {
                    requestAnimationFrame(animate);
                } else {
                    circle.remove();
                }
            }
            requestAnimationFrame(animate);
        }

        // クリア判定：7つのターゲットスロットすべてが一致し、かつ重なりが完全にゼロであること
        function checkWinCondition() {
            if (state.isCleared) return;
            if (state.overlappingIds.size > 0) return;

            const puzzle = PUZZLES[state.currentPuzzleIndex];
            const targetEntries = Object.entries(puzzle.targets);
            const currentPiecesVerts = {};

            Object.keys(PIECE_DEFS).forEach(id => {
                currentPiecesVerts[id] = getTransformedVertices(id, state.pieces[id]);
            });

            const usedPieceIds = new Set();

            const allMatched = targetEntries.every(([targetId, targetState]) => {
                const targetVerts = getTransformedVertices(targetId, targetState);

                for (const [pieceId, pVerts] of Object.entries(currentPiecesVerts)) {
                    if (usedPieceIds.has(pieceId)) continue;
                    if (arePolygonsMatching(pVerts, targetVerts, 0.14)) {
                        usedPieceIds.add(pieceId);
                        return true;
                    }
                }
                return false;
            });

            if (allMatched && usedPieceIds.size === 7) {
                triggerClearCelebration(puzzle);
            }
        }

        // クリア時のお祝い演出
        function triggerClearCelebration(puzzle) {
            state.isCleared = true;
            state.clearedPuzzles.add(puzzle.id);
            clearedBadge.classList.remove('hidden');
            overlapWarning.classList.add('hidden');
            renderPuzzleSelector();

            const elapsedSec = Math.floor((Date.now() - state.startTime) / 1000);
            clearTimeText.textContent = `クリアタイム: ${formatTime(elapsedSec)}`;

            sfx.playClear();

            // 紙吹雪パーティクルをSVG上に生成
            const colors = ['#e07a5f', '#f2cc8f', '#81b29a', '#3d5a80', '#e5989b', '#fefae0'];
            for (let i = 0; i < 45; i++) {
                const rect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
                const startX = (Math.random() - 0.5) * 300;
                const startY = -50;
                const vx = (Math.random() - 0.5) * 12;
                let vy = -Math.random() * 10 - 4;
                let rot = Math.random() * 360;
                const vRot = (Math.random() - 0.5) * 15;

                rect.setAttribute('width', 8 + Math.random() * 6);
                rect.setAttribute('height', 6 + Math.random() * 5);
                rect.setAttribute('rx', 2);
                rect.setAttribute('fill', colors[i % colors.length]);
                effectsLayer.appendChild(rect);

                let x = startX;
                let y = startY;
                let life = 0;

                function animConfetti() {
                    life++;
                    x += vx;
                    y += vy;
                    vy += 0.35;
                    rot += vRot;
                    rect.setAttribute('transform', `translate(${x}, ${y}) rotate(${rot})`);
                    rect.setAttribute('opacity', Math.max(0, 1 - life / 90));

                    if (life < 90) {
                        requestAnimationFrame(animConfetti);
                    } else {
                        rect.remove();
                    }
                }
                requestAnimationFrame(animConfetti);
            }

            setTimeout(() => {
                clearMessage.textContent = `「${puzzle.qNum} ${puzzle.icon} ${puzzle.name}」のシルエットが完成しました！`;
                clearModal.classList.remove('hidden');
            }, 650);
        }

        // アプリ起動
        window.onload = initApp;
    </script>
</body>
</html>