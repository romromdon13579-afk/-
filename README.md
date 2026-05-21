```html
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>מאסטר תחום הגדרה | פונקציות מעריכיות</title>
    
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;600;800&family=Rubik:wght@400;500;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Heebo', 'sans-serif'], rubik: ['Rubik', 'sans-serif'] },
                    colors: { 
                        navy: 'var(--bg-navy)', 
                        card: 'var(--bg-card)', 
                        primary: 'var(--primary)', 
                        safe: 'var(--safe)', 
                        danger: 'var(--danger)', 
                        warn: 'var(--warn)' 
                    }
                }
            }
        }
    </script>

    <!-- KaTeX -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
    <script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>

    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        :root {
            --bg-navy: #0f172a;
            --bg-card: #1e293b;
            --primary: #3b82f6;
            --safe: #10b981;
            --danger: #ef4444;
            --warn: #fbbf24;
        }

        body { background-color: var(--bg-navy); color: #f8fafc; overflow-x: hidden; -webkit-tap-highlight-color: transparent; }
        .math-container { direction: ltr; display: inline-block; }
        .section-content { display: none; }
        .section-content.active { display: block; animation: fadeIn 0.4s ease-out; }
        
        /* Animations */
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }
        .shake-anim { animation: shake 0.4s ease-in-out; }
        
        @keyframes bouncePop {
            0% { transform: scale(0.8); opacity: 0; }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); opacity: 1; }
        }
        .pop-anim { animation: bouncePop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }

        @keyframes flameFlicker {
            0%, 100% { transform: scale(1) rotate(-2deg); opacity: 1; filter: hue-rotate(0deg); }
            50% { transform: scale(1.1) rotate(2deg); opacity: 0.9; filter: hue-rotate(15deg); }
        }
        .flame-anim { animation: flameFlicker 0.6s infinite; display: inline-block; }

        /* Custom Scrollbar for tabs */
        .hide-scroll::-webkit-scrollbar { display: none; }
        .hide-scroll { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Input Range Styling */
        input[type=range] { -webkit-appearance: none; width: 100%; background: transparent; min-height: 44px; }
        input[type=range]::-webkit-slider-thumb { -webkit-appearance: none; height: 28px; width: 28px; border-radius: 50%; background: var(--primary); cursor: pointer; margin-top: -10px; box-shadow: 0 0 15px rgba(59, 130, 246, 0.6); transition: transform 0.1s; }
        input[type=range]::-webkit-slider-thumb:active { transform: scale(1.2); }
        input[type=range]::-webkit-slider-runnable-track { width: 100%; height: 8px; cursor: pointer; background: #334155; border-radius: 4px; }
        
        input[type=range].slider-warn::-webkit-slider-thumb { background: var(--warn); box-shadow: 0 0 15px rgba(251, 191, 36, 0.6); }

        /* Number Line UI */
        .number-line-container { position: relative; width: 100%; height: 40px; margin-top: 15px; border-bottom: 2px solid #64748b; }
        .nl-safe { position: absolute; height: 6px; background: rgba(16, 185, 129, 0.8); bottom: -4px; box-shadow: 0 0 8px rgba(16, 185, 129, 0.5); }
        .nl-danger { position: absolute; height: 6px; background: rgba(239, 68, 68, 0.8); bottom: -4px; }
        .nl-hole { position: absolute; width: 14px; height: 14px; border: 3px solid var(--danger); background: var(--bg-card); border-radius: 50%; bottom: -8px; transform: translateX(50%); z-index: 10; box-shadow: 0 0 10px rgba(239, 68, 68, 0.5);}
        .nl-solid { position: absolute; width: 14px; height: 14px; background: var(--safe); border-radius: 50%; bottom: -8px; transform: translateX(50%); z-index: 10; box-shadow: 0 0 10px rgba(16, 185, 129, 0.5);}
        .nl-arrow-left { position: absolute; left: 0; bottom: -10px; color: var(--safe); font-size: 22px; line-height: 1; text-shadow: 0 0 8px rgba(16, 185, 129, 0.5);}
        .nl-arrow-right { position: absolute; right: -5px; bottom: -10px; color: var(--safe); font-size: 22px; line-height: 1; text-shadow: 0 0 8px rgba(16, 185, 129, 0.5);}
        .nl-label { position: absolute; bottom: 15px; transform: translateX(50%); font-size: 0.9rem; color: #cbd5e1; background: #334155; padding: 2px 6px; border-radius: 4px; border: 1px solid #475569; }

        .tooltip .tooltiptext { visibility: hidden; width: 220px; background-color: #334155; color: #fff; text-align: center; border-radius: 8px; padding: 12px; position: absolute; z-index: 50; bottom: 125%; left: 50%; margin-left: -110px; opacity: 0; transition: opacity 0.3s; font-size: 0.875rem; border: 1px solid #475569; box-shadow: 0 10px 25px rgba(0,0,0,0.5);}
        .tooltip:hover .tooltiptext { visibility: visible; opacity: 1; }
        
        /* Fancy Numbering for Steps */
        .step-circle { display: inline-flex; align-items: center; justify-content: center; width: 28px; height: 28px; border-radius: 50%; background: rgba(59, 130, 246, 0.2); color: var(--primary); font-weight: bold; margin-left: 12px; border: 1px solid rgba(59, 130, 246, 0.4); flex-shrink: 0; }
    </style>
</head>
<body class="bg-navy min-h-screen flex flex-col">

    <!-- Header & Navigation -->
    <header class="bg-card/90 backdrop-blur-md shadow-lg sticky top-0 z-40 border-b border-slate-700">
        <div class="max-w-6xl mx-auto px-4 py-3 flex justify-between items-center">
            <h1 class="text-xl md:text-2xl font-rubik font-bold flex items-center gap-2">
                <span class="text-primary text-3xl">∞</span> 
                <span class="bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-indigo-300">מאסטר תחום הגדרה</span>
            </h1>
            <button onclick="openModal('helpModal')" class="bg-slate-700 hover:bg-slate-600 w-11 h-11 rounded-full flex items-center justify-center text-xl font-bold transition shadow-md border border-slate-600">?</button>
        </div>
        
        <!-- Navigation Tabs -->
        <nav class="max-w-6xl mx-auto px-2 overflow-x-auto hide-scroll pb-2 mt-1">
            <div class="flex space-x-reverse space-x-2 md:space-x-4 min-w-max">
                <button onclick="switchTab('s1')" id="tab-s1" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-primary text-white shadow-[0_0_10px_rgba(59,130,246,0.4)]">כלל הזהב</button>
                <button onclick="switchTab('s2')" id="tab-s2" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-slate-800 text-slate-300 hover:bg-slate-700">ספריית המקרים</button>
                <button onclick="switchTab('s3')" id="tab-s3" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-slate-800 text-slate-300 hover:bg-slate-700">מאמן דפוסים</button>
                <button onclick="switchTab('s4')" id="tab-s4" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-slate-800 text-slate-300 hover:bg-slate-700">מצב מבחן</button>
                <button onclick="switchTab('s5')" id="tab-s5" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-slate-800 text-slate-300 hover:bg-slate-700">דף נוסחאות</button>
                <button onclick="switchTab('s6')" id="tab-s6" class="tab-btn px-4 py-2 min-h-[44px] rounded-lg font-medium transition bg-slate-800 text-slate-300 hover:bg-slate-700">פינת המוקשים</button>
            </div>
        </nav>
    </header>

    <!-- Main Content -->
    <main class="flex-grow max-w-6xl mx-auto w-full p-4 md:p-6 mb-10">

        <!-- Section 1: Golden Rule -->
        <section id="s1" class="section-content active">
            <div class="bg-card rounded-2xl p-6 shadow-xl border border-slate-700">
                <h2 class="text-2xl font-bold mb-2 flex items-center gap-2"><span class="text-warn text-3xl">⭐</span> כלל הזהב</h2>
                <p class="text-slate-300 mb-6 text-lg">
                    הפונקציה המעריכית <span class="math-container" data-math="a^x"></span> <strong class="text-safe drop-shadow-md">תמיד חיובית ממש</strong> 
                    (<span class="math-container" data-math="a>0, a \neq 1"></span>).
                    זהו "מגן ההגנה" שמשחרר אותך מרוב מגבלות תחום ההגדרה, אלא אם משהו מקלקל את החיוביות הזו (כמו חיסור מספר).
                </p>

                <div class="grid md:grid-cols-3 gap-8 items-center">
                    <div class="md:col-span-2 relative h-[300px] w-full bg-slate-900 rounded-xl p-2 border border-slate-700">
                        <canvas id="goldenChart"></canvas>
                        <div class="absolute bottom-[40%] left-0 right-0 text-center pointer-events-none opacity-60">
                            <span class="bg-danger text-white px-4 py-2 rounded-lg text-sm font-bold shadow-lg border border-red-400">
                                <span class="math-container" data-math="a^x"></span> לעולם לא חוצה את הקו הזה!
                            </span>
                        </div>
                    </div>
                    
                    <div class="bg-slate-800 p-6 rounded-xl border border-slate-600 shadow-inner">
                        <h3 class="font-bold text-lg mb-4 text-center">שלוט בבסיס <span class="math-container" data-math="(a)"></span></h3>
                        <div class="text-center text-4xl font-rubik text-primary mb-4 drop-shadow-lg" id="s1-formula" dir="ltr">
                            <span class="math-container" data-math="f(x) = 2^x"></span>
                        </div>
                        <input type="range" id="a-slider" min="0.5" max="5" step="0.5" value="2" class="w-full mb-2" oninput="if(this.value==='1')this.value='1.5';">
                        <div class="flex justify-between text-sm text-slate-400 mb-6 px-1">
                            <span>0.5</span><span>1.5</span><span>3</span><span>5</span>
                        </div>
                        
                        <div class="bg-safe/20 border border-safe rounded-lg p-4 text-center shadow-[0_0_15px_rgba(16,185,129,0.15)]">
                            <div class="text-safe font-bold mb-2">תחום הגדרה טבעי:</div>
                            <div class="math-container text-2xl font-bold" data-math="x \in \mathbb{R}"></div>
                            <div class="text-sm mt-2 text-slate-300">כל <span class="math-container" data-math="x"></span> מותר!</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: Case Library -->
        <section id="s2" class="section-content">
            <h2 class="text-2xl font-bold mb-4">ספריית המקרים - איך מפרקים כל תבנית?</h2>
            
            <!-- Library Tabs -->
            <div class="flex bg-slate-800 rounded-xl p-1 mb-6 max-w-2xl mx-auto border border-slate-700 shadow-md">
                <button onclick="filterLibrary('A')" id="lib-tab-A" class="flex-1 py-3 min-h-[44px] rounded-lg text-center font-bold transition bg-slate-600 text-white shadow-sm">📕 שורשים (A)</button>
                <button onclick="filterLibrary('B')" id="lib-tab-B" class="flex-1 py-3 min-h-[44px] rounded-lg text-center font-bold transition text-slate-400 hover:text-white">📘 מכנים (B)</button>
                <button onclick="filterLibrary('C')" id="lib-tab-C" class="flex-1 py-3 min-h-[44px] rounded-lg text-center font-bold transition text-slate-400 hover:text-white">📗 לוגריתמים (C)</button>
            </div>

            <div id="library-grid" class="grid md:grid-cols-2 gap-6">
                <!-- Cards injected via JS -->
            </div>
        </section>

        <!-- Section 3: Pattern Trainer -->
        <section id="s3" class="section-content">
            <div class="max-w-3xl mx-auto">
                <div class="flex justify-between items-center mb-4 flex-wrap gap-4">
                    <h2 class="text-2xl font-bold">🧠 מאמן זיהוי דפוסים מהיר</h2>
                    <div class="flex items-center gap-3">
                        <button onclick="resetTrainerScore()" class="bg-slate-700 hover:bg-slate-600 w-10 h-10 rounded-full flex items-center justify-center text-lg transition shadow border border-slate-500" title="איפוס ציון">↻</button>
                        <div class="bg-card px-5 py-2 rounded-full border border-slate-600 shadow-inner flex items-center gap-3">
                            <span class="text-slate-300">ציון:</span>
                            <span id="trainer-score" class="font-bold text-primary text-xl">0/0</span>
                            <div class="w-px h-5 bg-slate-600 mx-1"></div>
                            <span id="streak-counter" class="font-bold text-warn text-lg opacity-50 transition-opacity">🔥 0</span>
                        </div>
                    </div>
                </div>
                
                <p class="text-slate-300 mb-6">במבחן, חצי מהעבודה היא לזהות את סוג ההגבלה בשנייה אחת. מה סוג ההגבלה עבור הפונקציה הבאה?</p>

                <div class="bg-card rounded-2xl p-8 shadow-2xl border border-slate-700 text-center relative overflow-hidden">
                    <div id="trainer-feedback-bg" class="absolute inset-0 opacity-0 transition-opacity duration-300 pointer-events-none"></div>
                    
                    <div class="text-slate-400 mb-2 font-medium">מצא את סוג ההגבלה של:</div>
                    <!-- dir="ltr" is crucial here to prevent equation flipping -->
                    <div id="trainer-math" class="text-5xl font-rubik my-8 drop-shadow-xl z-10 relative h-20 flex items-center justify-center" dir="ltr"></div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-8 z-10 relative" id="trainer-buttons">
                        <button onclick="checkTrainer(1)" class="bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white p-4 rounded-xl font-bold text-lg transition transform hover:scale-[1.02] hover:border-safe/70 hover:shadow-[0_0_15px_rgba(16,185,129,0.2)] min-h-[60px]">אין הגבלה (כל X)</button>
                        <button onclick="checkTrainer(2)" class="bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white p-4 rounded-xl font-bold text-lg transition transform hover:scale-[1.02] hover:border-primary/70 hover:shadow-[0_0_15px_rgba(59,130,246,0.2)] min-h-[60px]">אי-שוויון רך (≥)</button>
                        <button onclick="checkTrainer(3)" class="bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white p-4 rounded-xl font-bold text-lg transition transform hover:scale-[1.02] hover:border-warn/70 hover:shadow-[0_0_15px_rgba(251,191,36,0.2)] min-h-[60px]">אי-שוויון חזק (>)</button>
                        <button onclick="checkTrainer(4)" class="bg-slate-800 hover:bg-slate-700 border border-slate-600 text-white p-4 rounded-xl font-bold text-lg transition transform hover:scale-[1.02] hover:border-danger/70 hover:shadow-[0_0_15px_rgba(239,68,68,0.2)] min-h-[60px]">נקודה אסורה (≠)</button>
                    </div>

                    <div id="trainer-feedback-text" class="mt-6 text-xl font-bold min-h-[60px] flex items-center justify-center z-10 relative"></div>
                    
                    <button id="trainer-next-btn" onclick="nextTrainerQuestion()" class="hidden mx-auto mt-2 bg-primary hover:bg-blue-500 text-white px-10 py-3 rounded-xl font-bold transition shadow-[0_0_15px_rgba(59,130,246,0.5)] z-10 relative text-lg">שאלה הבאה</button>
                </div>
            </div>
        </section>

        <!-- Section 4: Test Mode -->
        <section id="s4" class="section-content">
            <div class="max-w-4xl mx-auto">
                <div class="flex justify-between items-center flex-wrap gap-4 mb-4">
                    <h2 class="text-2xl font-bold">📝 מצב מבחן - תרגול מלא (שאלון אמריקאי)</h2>
                    <div class="flex gap-2">
                        <button onclick="loadBankQuestion()" class="bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2 min-h-[44px] rounded-lg font-bold transition flex items-center gap-2 shadow-md">
                            <span>📚</span> שאלה מהמאגר
                        </button>
                        <button onclick="generateTestQuestion()" class="bg-primary hover:bg-blue-600 text-white px-4 py-2 min-h-[44px] rounded-lg font-bold transition flex items-center gap-2 shadow-md">
                            <span>🔄</span> מחולל אקראי
                        </button>
                    </div>
                </div>

                <!-- Bank Progress -->
                <div id="bank-progress-container" class="mb-4 text-center">
                    <div class="text-xs text-slate-400 mb-2">התקדמות במאגר שאלות החובה:</div>
                    <div id="bank-progress" class="flex gap-3 justify-center items-center h-6">
                        <!-- Dots populated via JS -->
                    </div>
                </div>

                <div class="bg-card rounded-2xl p-6 md:p-8 shadow-2xl border border-slate-700 mb-6 relative">
                    <h3 class="text-lg text-slate-300 mb-4 font-medium text-center">מצא את תחום ההגדרה של הפונקציה הבאה:</h3>
                    
                    <!-- dir="ltr" guarantees the equation is structured correctly -->
                    <div id="test-math-container" class="my-6 bg-slate-900/80 p-8 rounded-xl border border-slate-700 shadow-inner drop-shadow-md min-h-[120px] flex items-center justify-center overflow-x-auto" dir="ltr">
                        <div id="test-math" class="text-4xl font-rubik text-center math-container" dir="ltr"></div>
                    </div>

                    <div class="bg-slate-800 p-6 rounded-xl border border-slate-600 mt-6 shadow-md">
                        <h4 class="font-bold mb-4 text-slate-200 text-center">בחר את התשובה הנכונה:</h4>
                        
                        <!-- MC Options Container -->
                        <div id="test-mc-options" class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-4" dir="ltr">
                            <!-- Buttons populated via JS -->
                        </div>
                        
                        <div class="flex justify-center gap-4 mt-8 flex-wrap">
                            <button onclick="showTestHint()" class="bg-warn hover:bg-yellow-500 text-slate-900 px-6 py-3 min-h-[44px] rounded-xl font-bold transition shadow-md">💡 רמז</button>
                            <button onclick="showTestSolution()" class="bg-slate-600 hover:bg-slate-500 text-white px-6 py-3 min-h-[44px] rounded-xl font-bold transition shadow-md">הצג פתרון מלא</button>
                        </div>
                        
                        <div id="test-hint-box" class="hidden mt-4 p-4 bg-yellow-900/30 border border-warn/50 rounded-lg text-warn font-medium text-center text-sm pop-anim"></div>
                        <div id="test-feedback" class="text-center mt-6 font-bold text-lg min-h-[32px] flex items-center justify-center"></div>
                    </div>
                </div>

                <!-- Solution Steps -->
                <div id="test-solution" class="hidden bg-slate-800 rounded-2xl p-6 border-2 border-primary/40 shadow-[0_0_20px_rgba(59,130,246,0.15)] pop-anim">
                    <h3 class="text-xl font-bold text-primary mb-6 border-b border-slate-700 pb-3 flex items-center gap-2">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                        שלבי פתרון מודרכים:
                    </h3>
                    <div id="solution-steps" class="space-y-5 text-slate-200 text-lg">
                        <!-- Populated via JS -->
                    </div>
                    <div id="solution-number-line" class="mt-10 bg-slate-900 p-5 rounded-xl flex flex-col items-center border border-slate-700 shadow-inner">
                        <div class="text-sm text-slate-400 mb-6">הצגה על ציר המספרים:</div>
                        <div class="w-full max-w-md relative h-12">
                            <div class="absolute w-full h-[2px] bg-slate-500 top-1/2"></div>
                            <!-- Markers injected via JS -->
                            <div id="sol-nl-marker" class="hidden absolute top-1/2 -mt-2"></div>
                            <div id="sol-nl-area" class="hidden absolute h-[4px] bg-primary top-1/2 -mt-[2px]"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 5: Formula Sheet -->
        <section id="s5" class="section-content">
            <div class="bg-card rounded-2xl p-6 shadow-xl border border-slate-700 overflow-x-auto">
                <div class="flex justify-between items-center mb-6 min-w-[600px]">
                    <h2 class="text-2xl font-bold">📋 דף נוסחאות מרוכז (11 המקרים)</h2>
                    <span class="text-sm bg-slate-800 px-3 py-1 rounded text-slate-400 border border-slate-600">ניתן לצלם מסך לשימוש כתקציר</span>
                </div>
                
                <table class="w-full text-right border-collapse min-w-[700px]">
                    <thead>
                        <tr class="bg-slate-800 text-slate-300 border-b-2 border-slate-600">
                            <th class="p-4 rounded-tr-lg">מזהה ושם</th>
                            <th class="p-4">תבנית</th>
                            <th class="p-4">תנאי להגדרה</th>
                            <th class="p-4">מסקנה סופית (בהנחה ש- <span class="math-container text-sm" data-math="c>0"></span>)</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-700 text-sm md:text-base" id="formula-table-body">
                        <!-- Filled by JS -->
                    </tbody>
                </table>
            </div>
        </section>

        <!-- Section 6: Minefield -->
        <section id="s6" class="section-content">
            <h2 class="text-2xl font-bold mb-6 flex items-center gap-2"><span class="text-danger text-3xl drop-shadow">🪤</span> פינת המוקשים: טעויות נפוצות במבחן</h2>
            
            <div class="grid md:grid-cols-3 gap-6">
                <!-- Mine 1 -->
                <div class="bg-card rounded-xl p-6 border-t-4 border-danger shadow-xl flex flex-col hover:border-t-8 transition-all duration-300">
                    <div class="bg-danger/20 w-12 h-12 rounded-full flex items-center justify-center text-danger text-2xl font-bold mb-4 shadow-inner">1</div>
                    <h3 class="text-lg font-bold mb-2">בלבול בין <span class="math-container" data-math="\ge"></span> לבין <span class="math-container" data-math=">"></span></h3>
                    <p class="text-slate-400 text-sm mb-4 flex-grow">שורש רגיל דורש אי-שוויון רך, אבל ברגע שהוא יורד למכנה, אסור לו להתאפס!</p>
                    <div class="bg-slate-900 p-4 rounded-lg text-center border border-slate-700 shadow-inner">
                        <div class="mb-3 border-b border-slate-700 pb-3">
                            <span class="math-container block mb-2 text-xl" data-math="\sqrt{2^x - 8}"></span>
                            <span class="text-safe text-sm font-bold bg-safe/10 px-2 py-1 rounded"><span class="math-container" data-math="x \ge 3"></span> (מותר שווה)</span>
                        </div>
                        <div class="pt-2">
                            <span class="math-container block mb-2 text-xl" data-math="\frac{1}{\sqrt{2^x - 8}}"></span>
                            <span class="text-danger text-sm font-bold bg-danger/10 px-2 py-1 rounded"><span class="math-container" data-math="x > 3"></span> (חזק! אסור שווה)</span>
                        </div>
                    </div>
                </div>

                <!-- Mine 2 -->
                <div class="bg-card rounded-xl p-6 border-t-4 border-danger shadow-xl flex flex-col hover:border-t-8 transition-all duration-300">
                    <div class="bg-danger/20 w-12 h-12 rounded-full flex items-center justify-center text-danger text-2xl font-bold mb-4 shadow-inner">2</div>
                    <h3 class="text-lg font-bold mb-2">סימן מטעה בחיבור</h3>
                    <p class="text-slate-400 text-sm mb-4 flex-grow">תלמידים רואים תבנית <span class="math-container" data-math="\sqrt{a^x + c}"></span> ומיד מסיקים "אין הגבלה". אבל אם <span class="math-container" data-math="c"></span> שלילי, זהו חיסור ולכן יש הגבלה!</p>
                    <div class="bg-slate-900 p-4 rounded-lg text-center border border-slate-700 shadow-inner">
                        <div class="mb-3 border-b border-slate-700 pb-3">
                            <span class="math-container block text-xl" data-math="\sqrt{2^x + (-8)} \implies \sqrt{2^x - 8}"></span>
                        </div>
                        <div class="pt-2">
                            <span class="text-danger text-sm font-bold bg-danger/10 px-2 py-1 rounded block leading-relaxed">יש הגבלה! נדרש <span class="math-container" data-math="x \ge 3"></span>.</span>
                        </div>
                    </div>
                </div>

                <!-- Mine 3 -->
                <div class="bg-card rounded-xl p-6 border-t-4 border-danger shadow-xl flex flex-col hover:border-t-8 transition-all duration-300">
                    <div class="bg-danger/20 w-12 h-12 rounded-full flex items-center justify-center text-danger text-2xl font-bold mb-4 shadow-inner">3</div>
                    <h3 class="text-lg font-bold mb-2">אפס במעריך מול אפס בבסיס</h3>
                    <p class="text-slate-400 text-sm mb-4 flex-grow">הפונקציה <span class="math-container" data-math="a^x"></span> אף פעם לא שווה לאפס, ולכן מותרת תמיד במכנה (ללא תוספות).</p>
                    <div class="bg-slate-900 p-4 rounded-lg text-center border border-slate-700 shadow-inner">
                        <div class="mb-3 border-b border-slate-700 pb-3">
                            <span class="math-container block mb-2 text-xl" data-math="\frac{5}{2^x}"></span>
                            <span class="text-safe text-sm font-bold bg-safe/10 px-2 py-1 rounded">מוגדר לכל x</span>
                        </div>
                        <div class="pt-2 text-right text-sm text-slate-300 leading-relaxed">
                            כי <span class="math-container" data-math="2^x \neq 0"></span> תמיד! מוקש נפוץ הוא להגיד <span class="math-container" data-math="x \neq 0"></span>.<br>(אבל מותר <span class="math-container" data-math="x=0"></span>, כי <span class="math-container" data-math="2^0 = 1"></span>).
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-6 left-1/2 transform -translate-x-1/2 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Global Help Modal -->
    <div id="helpModal" class="fixed inset-0 bg-black/80 hidden z-50 flex items-center justify-center p-4 backdrop-blur-sm opacity-0 transition-opacity duration-300">
        <div class="bg-card max-w-md w-full rounded-2xl border border-slate-600 shadow-2xl transform scale-95 transition-transform duration-300" id="helpModalContent">
            <div class="flex justify-between items-center p-5 border-b border-slate-700 bg-slate-800/50 rounded-t-2xl">
                <h3 class="text-xl font-bold flex items-center gap-2"><span class="text-primary text-2xl drop-shadow">💡</span> חוקי ברזל</h3>
                <button onclick="closeModal('helpModal')" class="text-slate-400 hover:text-white text-3xl leading-none w-10 h-10 flex items-center justify-center rounded-full hover:bg-slate-700 transition">&times;</button>
            </div>
            <div class="p-6 space-y-5">
                <div class="bg-slate-800 p-4 rounded-xl border-r-4 border-safe shadow-md">
                    <h4 class="font-bold text-safe text-lg mb-1">כלל 1: חיוביות תמידית</h4>
                    <p class="text-sm text-slate-300 leading-relaxed"><span class="math-container" data-math="a^x > 0"></span> לכל x. מכאן נובע ש-<span class="math-container" data-math="a^x + c"></span> (כאשר <span class="math-container" data-math="c \ge 0"></span>) לעולם לא יצור בעיה בשורש או במכנה.</p>
                </div>
                <div class="bg-slate-800 p-4 rounded-xl border-r-4 border-primary shadow-md">
                    <h4 class="font-bold text-primary text-lg mb-1">כלל 2: לוגריתם <span class="math-container" data-math="\log_a()"></span></h4>
                    <p class="text-sm text-slate-300 leading-relaxed">פעולת הלוגריתם דורשת שהתוכן שלה יהיה <strong class="text-white">גדול ממש</strong> מאפס (אי-שוויון חזק).</p>
                </div>
                <div class="bg-slate-800 p-4 rounded-xl border-r-4 border-warn shadow-md">
                    <h4 class="font-bold text-warn text-lg mb-1">כלל 3: ביטוי משולב <span class="math-container" data-math="\frac{1}{\sqrt{...}}"></span></h4>
                    <p class="text-sm text-slate-300 leading-relaxed">שורש במכנה משלב שתי דרישות: גם חיובי או אפס (בגלל השורש), וגם לא אפס (בגלל המכנה). התוצאה: דרישה <strong class="text-white">גדול ממש</strong> מאפס.</p>
                </div>
                <button onclick="closeModal('helpModal')" class="w-full bg-slate-700 hover:bg-slate-600 text-white font-bold py-4 rounded-xl mt-6 transition shadow-lg text-lg min-h-[44px]">הבנתי, חזור לאפליקציה</button>
            </div>
        </div>
    </div>

    <!-- Scripts -->
    <script>
        // --- 1. Core Setup, Math Utilities & UI Helpers ---
        let chartInstance = null;

        // Safe wrapper for KaTeX rendering to string
        function generateKaTeX(str, displayMode = false) {
            try {
                return katex.renderToString(str, { throwOnError: false, displayMode: displayMode });
            } catch (e) {
                console.error("KaTeX Error generating string:", e, str);
                return str;
            }
        }

        // Parse custom inline math $...$ within text
        function renderMathInString(text) {
            if (!text) return "";
            return text.replace(/\$([^\$]+)\$/g, (match, mathContent) => {
                return `<span class="math-container inline-block" dir="ltr">${generateKaTeX(mathContent)}</span>`;
            });
        }

        // Render all DOM elements with math-container
        function renderAllMath() {
            document.querySelectorAll('.math-container').forEach(el => {
                if (el.dataset.math && !el.dataset.rendered) {
                    try {
                        katex.render(el.dataset.math, el, {
                            throwOnError: false,
                            displayMode: el.classList.contains('display-math')
                        });
                        el.dataset.rendered = 'true';
                    } catch(e) { 
                        console.error("KaTeX render error on DOM element:", e); 
                    }
                }
            });
        }

        function renderMathToElement(id, mathString, displayMode = false) {
            const el = document.getElementById(id);
            if(el) {
                try {
                    katex.render(mathString, el, { throwOnError: false, displayMode });
                    el.dataset.rendered = 'true'; // Mark as rendered manually
                } catch(e) {
                    console.error("KaTeX render error:", e);
                }
            }
        }

        function showToast(message, type = 'safe') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bg = type === 'safe' ? 'bg-safe' : type === 'warn' ? 'bg-warn text-slate-900' : 'bg-primary';
            toast.className = `${bg} text-white px-6 py-3 rounded-xl font-bold shadow-2xl transform transition-all duration-500 translate-y-10 opacity-0 text-sm md:text-base`;
            toast.innerText = message;
            container.appendChild(toast);
            
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-10', 'opacity-0');
            });
            
            setTimeout(() => {
                toast.classList.add('translate-y-10', 'opacity-0');
                setTimeout(() => toast.remove(), 500);
            }, 3000);
        }

        function switchTab(tabId) {
            document.querySelectorAll('.section-content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(el => {
                el.classList.remove('bg-primary', 'text-white', 'shadow-[0_0_10px_rgba(59,130,246,0.4)]');
                el.classList.add('bg-slate-800', 'text-slate-300');
            });
            
            document.getElementById(tabId).classList.add('active');
            const activeTab = document.getElementById(`tab-${tabId}`);
            activeTab.classList.remove('bg-slate-800', 'text-slate-300');
            activeTab.classList.add('bg-primary', 'text-white', 'shadow-[0_0_10px_rgba(59,130,246,0.4)]');

            if(tabId === 's1' && chartInstance) chartInstance.update();
            if(tabId === 's3' && trainerTotal === 0) startTrainerRound();
            if(tabId === 's4' && !document.getElementById('test-math').innerHTML) loadBankQuestion(); 
        }

        function openModal(id) {
            const modal = document.getElementById(id);
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                document.getElementById(id + 'Content').classList.remove('scale-95');
            }, 10);
        }
        
        function closeModal(id) {
            const modal = document.getElementById(id);
            modal.classList.add('opacity-0');
            document.getElementById(id + 'Content').classList.add('scale-95');
            setTimeout(() => modal.classList.add('hidden'), 300);
        }

        function roundTo(num, decimals = 3) {
            const factor = Math.pow(10, decimals);
            return Math.round(num * factor) / factor;
        }

        // --- 2. Section 1: Golden Rule Graph ---
        function initGoldenChart() {
            if(typeof Chart === 'undefined') return;
            const ctx = document.getElementById('goldenChart').getContext('2d');
            const labels = [];
            const data = [];
            for(let x = -4; x <= 4; x += 0.2) {
                labels.push(roundTo(x, 1));
                data.push(Math.pow(2, x));
            }

            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: labels,
                    datasets: [{
                        label: 'y = aˣ',
                        data: data,
                        borderColor: '#3b82f6',
                        backgroundColor: 'rgba(16, 185, 129, 0.2)',
                        borderWidth: 4,
                        pointRadius: 0,
                        fill: { target: { value: 0 }, above: 'rgba(16, 185, 129, 0.1)', below: 'rgba(239, 68, 68, 0.2)' },
                        tension: 0.4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { grid: { color: '#334155' }, ticks: { color: '#94a3b8' }, title: {display: true, text: 'x (תחום הגדרה)', color: '#fff'} },
                        y: { 
                            grid: { color: '#334155', zeroLineColor: '#ef4444', zeroLineWidth: 3 }, 
                            ticks: { color: '#94a3b8' }, 
                            min: -5, max: 20,
                            title: {display: true, text: 'y', color: '#fff'}
                        }
                    },
                    animation: { duration: 400 }
                }
            });

            document.getElementById('a-slider').addEventListener('input', (e) => {
                let a = parseFloat(e.target.value);
                if (a === 1) { a = 1.5; e.target.value = 1.5; }
                const newData = [];
                for(let x = -4; x <= 4; x += 0.2) {
                    newData.push(Math.pow(a, x));
                }
                chartInstance.data.datasets[0].data = newData;
                chartInstance.update();
                renderMathToElement('s1-formula', `f(x) = ${a}^x`);
            });
        }

        // --- 3. Section 2: Case Library ---
        const caseDefinitions = [
            // Group A
            { id: 'A1', group: 'A', title: 'שורש זוגי בסיסי', template: '\\sqrt{a^x}', hasSlider: false, evaluate: (a,c) => ({ type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: '$a^x$ חיובי תמיד, לכן תוכן השורש חיובי.' }) },
            { id: 'A2', group: 'A', title: 'שורש עם חיבור', template: '\\sqrt{a^x + c}', hasSlider: true, evaluate: (a,c) => {
                if(c >= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'חיבור מספר חיובי ל-$a^x$ משאיר את הביטוי חיובי ממש תמיד.' };
                const root = roundTo(Math.log(-c)/Math.log(a));
                return { type: 'danger', msg: 'יש הגבלה (אי-שוויון רך)', math: `x \\ge ${root}`, expl: `נדרש ש: $a^x - ${Math.abs(c)} \\ge 0 \\implies a^x \\ge ${Math.abs(c)}$` };
            }},
            { id: 'A3', group: 'A', title: 'שורש עם חיסור', template: '\\sqrt{a^x - c}', hasSlider: true, evaluate: (a,c) => {
                if(c <= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'חיסור מספר שלילי שקול לחיבור. התוצאה תמיד חיובית ממש.' };
                const root = roundTo(Math.log(c)/Math.log(a));
                return { type: 'danger', msg: 'יש הגבלה (אי-שוויון רך)', math: `x \\ge ${root}`, expl: `נדרש ש: $a^x - ${c} \\ge 0 \\implies a^x \\ge ${c}$` };
            }},
            { id: 'A4', group: 'A', title: 'שורש אי-זוגי', template: '\\sqrt[3]{a^x - c}', hasSlider: true, evaluate: (a,c) => ({ type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'שורש אי-זוגי (כמו סדר 3) מוגדר גם למספרים שליליים! לכן אין כל דרישה מוקדמת.' }) },
            
            // Group B
            { id: 'B1', group: 'B', title: 'מכנה בסיסי', template: '\\frac{1}{a^x}', hasSlider: false, evaluate: (a,c) => ({ type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'המכנה $a^x$ אינו יכול להתאפס לעולם ($a^x>0$).' }) },
            { id: 'B2', group: 'B', title: 'מכנה עם חיסור', template: '\\frac{1}{a^x - c}', hasSlider: true, evaluate: (a,c) => {
                if(c <= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'פונקציה חיובית פחות מספר שלילי תמיד גדולה מאפס. לא יתאפס לעולם.' };
                const root = roundTo(Math.log(c)/Math.log(a));
                return { type: 'danger', msg: 'נקודה אסורה', math: `x \\neq ${root}`, expl: `נדרש שהמכנה לא יתאפס: $a^x - ${c} \\neq 0 \\implies a^x \\neq ${c}$` };
            }},
            { id: 'B3', group: 'B', title: 'מכנה עם חיבור', template: '\\frac{1}{a^x + c}', hasSlider: true, evaluate: (a,c) => {
                if(c >= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: '$a^x$ חיובי. חיבור של $c$ אי-שלילי מבטיח שהביטוי לעולם אינו אפס.' };
                const root = roundTo(Math.log(-c)/Math.log(a));
                return { type: 'danger', msg: 'נקודה אסורה', math: `x \\neq ${root}`, expl: `נדרש שהמכנה לא יתאפס: $a^x - ${Math.abs(c)} \\neq 0 \\implies a^x \\neq ${Math.abs(c)}$` };
            }},
            { id: 'B4', group: 'B', title: 'מכנה ושורש (משולב)', template: '\\frac{1}{\\sqrt{a^x - c}}', hasSlider: true, evaluate: (a,c) => {
                if(c <= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'התוכן תמיד חיובי ממש, לכן מוגדר וגם אינו מאפס את המכנה.' };
                const root = roundTo(Math.log(c)/Math.log(a));
                return { type: 'danger', msg: 'יש הגבלה (אי-שוויון חזק)', math: `x > ${root}`, expl: `שילוב: התוכן חייב להיות חיובי ממש ולא אפס. דרישה: $a^x - ${c} > 0 \\implies a^x > ${c}$` };
            }},

            // Group C
            { id: 'C1', group: 'C', title: 'לוגריתם בסיסי', template: '\\log_a(a^x)', hasSlider: false, evaluate: (a,c) => ({ type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'התוכן $a^x$ תמיד חיובי ממש, בדיוק כפי שהלוגריתם דורש (לא צריך לפתור כלום).' }) },
            { id: 'C2', group: 'C', title: 'לוגריתם עם חיסור', template: '\\log_a(a^x - c)', hasSlider: true, evaluate: (a,c) => {
                if(c <= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'התוכן נשאר חיובי ממש גם לאחר החיסור של מספר שלילי.' };
                const root = roundTo(Math.log(c)/Math.log(a));
                return { type: 'danger', msg: 'יש הגבלה (אי-שוויון חזק)', math: `x > ${root}`, expl: `לוגריתם דורש תוכן חיובי ממש: $a^x - ${c} > 0 \\implies a^x > ${c}$` };
            }},
            { id: 'C3', group: 'C', title: 'לוגריתם עם חיבור', template: '\\log_a(a^x + c)', hasSlider: true, evaluate: (a,c) => {
                if(c >= 0) return { type: 'safe', msg: 'תמיד מוגדר', math: 'x \\in \\mathbb{R}', expl: 'חיבור מספר חיובי משאיר את תוכן הלוגריתם חיובי ממש, כנדרש.' };
                const root = roundTo(Math.log(-c)/Math.log(a));
                return { type: 'danger', msg: 'יש הגבלה (אי-שוויון חזק)', math: `x > ${root}`, expl: `לוגריתם דורש תוכן חיובי ממש: $a^x - ${Math.abs(c)} > 0 \\implies a^x > ${Math.abs(c)}$` };
            }}
        ];

        function renderMiniGraph(type, operator, value) {
            if(type === 'safe') {
                return `<div class="number-line-container"><div class="nl-safe w-full"></div><div class="nl-arrow-left">◄</div><div class="nl-arrow-right">►</div></div>`;
            }
            let lineHtml = `<div class="number-line-container">`;
            const mathValHtml = `<span class="math-container" data-math="${value}"></span>`;
            
            if(operator === '!=') {
                lineHtml += `<div class="nl-safe w-full"></div><div class="nl-hole left-1/2"></div><div class="nl-label">${mathValHtml}</div>`;
            } else if (operator === '>=') {
                lineHtml += `<div class="nl-safe w-1/2 left-1/2"></div><div class="nl-solid left-1/2"></div><div class="nl-label">${mathValHtml}</div><div class="nl-arrow-right">►</div>`;
            } else if (operator === '>') {
                lineHtml += `<div class="nl-safe w-1/2 left-1/2"></div><div class="nl-hole left-1/2"></div><div class="nl-label">${mathValHtml}</div><div class="nl-arrow-right">►</div>`;
            }
            lineHtml += `</div>`;
            return lineHtml;
        }

        // Called by A slider to enforce a!=1 safely
        function onBaseSliderInput(el, id) {
            if(el.value === '1') el.value = '1.5';
            document.getElementById(`aval-${id}`).innerText = el.value;
            updateCard(id);
        }

        // Called by C slider
        function onParamSliderInput(el, id) {
            document.getElementById(`cval-${id}`).innerText = el.value;
            updateCard(id);
        }

        function updateCard(id) {
            const def = caseDefinitions.find(d => d.id === id);
            
            const aSlider = document.getElementById(`aslider-${id}`);
            const cSlider = document.getElementById(`cslider-${id}`);
            
            const aVal = aSlider ? parseFloat(aSlider.value) : 2;
            const cVal = cSlider ? parseInt(cSlider.value) : 0;
            
            const result = def.evaluate(aVal, cVal);
            
            let displayMath = def.template;
            
            if(def.hasSlider) {
                if(displayMath.includes('+ c')) {
                    displayMath = displayMath.replace('+ c', cVal >= 0 ? `+ ${cVal}` : `- ${Math.abs(cVal)}`);
                } else if (displayMath.includes('- c')) {
                    displayMath = displayMath.replace('- c', cVal >= 0 ? `- ${cVal}` : `+ ${Math.abs(cVal)}`);
                }
            }

            // Wrap fractional bases in parenthesis, e.g. (0.5)^x
            const aStr = (aVal % 1 !== 0) ? `(${aVal})` : aVal;
            
            displayMath = displayMath.replace(/a\^x/g, `${aStr}^x`);
            displayMath = displayMath.replace(/\\log_a/g, `\\log_{${aStr}}`);

            document.getElementById(`math-${id}`).innerHTML = generateKaTeX(`f(x) = ${displayMath}`);
            
            const statusEl = document.getElementById(`status-${id}`);
            const resultEl = document.getElementById(`res-${id}`);
            const graphEl = document.getElementById(`graph-${id}`);
            
            const glowShadow = result.type === 'safe' ? 'shadow-[0_0_12px_#10b981]' : 'shadow-[0_0_12px_#ef4444]';
            statusEl.className = `absolute top-4 right-4 w-4 h-4 rounded-full ${glowShadow} ${result.type === 'safe' ? 'bg-safe' : 'bg-danger'}`;
            
            let op = 'none';
            if(result.math.includes('\\neq')) op = '!=';
            else if(result.math.includes('\\ge')) op = '>=';
            else if(result.math.includes('>')) op = '>';

            let valStr = '';
            if(op !== 'none') valStr = result.math.split(op === '!=' ? '\\neq' : op === '>=' ? '\\ge' : '>')[1].trim();

            let formattedExpl = result.expl.replace(/a\^x/g, `${aStr}^x`);

            resultEl.innerHTML = `
                <div class="${result.type === 'safe' ? 'text-safe' : 'text-danger'} font-bold mb-2 text-lg">${result.msg}</div>
                <div class="text-2xl font-bold bg-slate-800/50 py-2 rounded border border-slate-700/50" dir="ltr">${generateKaTeX(result.math)}</div>
                <div class="text-sm text-slate-300 mt-3 leading-relaxed">${renderMathInString(formattedExpl)}</div>
            `;
            graphEl.innerHTML = renderMiniGraph(result.type, op, valStr);
            
            setTimeout(renderAllMath, 10);
        }

        function filterLibrary(group) {
            ['A', 'B', 'C'].forEach(g => {
                const btn = document.getElementById(`lib-tab-${g}`);
                if(g === group) {
                    btn.classList.add('bg-slate-600', 'text-white', 'shadow-sm');
                    btn.classList.remove('text-slate-400', 'bg-transparent');
                } else {
                    btn.classList.remove('bg-slate-600', 'text-white', 'shadow-sm');
                    btn.classList.add('text-slate-400');
                }
            });

            const container = document.getElementById('library-grid');
            container.innerHTML = '';

            caseDefinitions.filter(d => d.group === group).forEach(def => {
                const card = document.createElement('div');
                card.className = 'bg-card rounded-xl p-5 border border-slate-700 relative flex flex-col tooltip hover:border-slate-500 transition-colors shadow-lg';
                
                let sliderHtml = `
                    <div class="mt-4 mb-2 bg-slate-800 p-4 rounded-xl border border-slate-700 flex flex-col gap-4 shadow-inner">
                        <div>
                            <label class="text-xs text-slate-300 flex justify-between mb-2">
                                <span>בסיס a (חזקה)</span> 
                                <span id="aval-${def.id}" class="font-bold text-warn bg-slate-900 px-2 rounded font-mono">2</span>
                            </label>
                            <input type="range" id="aslider-${def.id}" min="0.5" max="5" step="0.5" value="2" class="w-full h-2 slider-warn" oninput="onBaseSliderInput(this, '${def.id}')">
                        </div>
                `;

                if(def.hasSlider) {
                    sliderHtml += `
                        <div class="border-t border-slate-700 pt-3">
                            <label class="text-xs text-slate-300 flex justify-between mb-2">
                                <span>ערך c (פרמטר)</span> 
                                <span id="cval-${def.id}" class="font-bold text-primary bg-slate-900 px-2 rounded font-mono">5</span>
                            </label>
                            <input type="range" id="cslider-${def.id}" min="-10" max="10" value="5" class="w-full h-2" oninput="onParamSliderInput(this, '${def.id}')">
                        </div>
                    `;
                }

                sliderHtml += `</div>`;

                card.innerHTML = `
                    <div id="status-${def.id}"></div>
                    <h3 class="font-bold text-slate-200 mb-4 text-lg border-b border-slate-700 pb-2">${def.title}</h3>
                    <div id="math-${def.id}" class="text-3xl text-center font-rubik h-20 flex items-center justify-center bg-slate-900/50 rounded-lg drop-shadow" dir="ltr"></div>
                    ${sliderHtml}
                    <div class="flex-grow mt-4 bg-slate-900 rounded-xl p-4 border border-slate-700 text-center flex flex-col justify-between shadow-inner">
                        <div id="res-${def.id}"></div>
                        <div id="graph-${def.id}" class="mt-6 pb-2"></div>
                    </div>
                `;
                container.appendChild(card);
                updateCard(def.id);
            });
        }

        // --- 4. Section 3: Pattern Trainer ---
        let trainerScore = 0;
        let trainerTotal = 0;
        let currentTrainerCorrectAnswer = 0;
        let streak = 0;

        try {
            if(localStorage.getItem('domainTrainerScore')) {
                trainerScore = parseInt(localStorage.getItem('domainTrainerScore'));
                trainerTotal = parseInt(localStorage.getItem('domainTrainerTotal'));
            }
        } catch(e) { console.warn("LocalStorage not available"); }

        function updateTrainerScoreUI() {
            document.getElementById('trainer-score').innerText = `${trainerScore}/${trainerTotal}`;
            
            const streakEl = document.getElementById('streak-counter');
            if(streak > 0) {
                streakEl.innerText = `🔥 ${streak}`;
                streakEl.classList.remove('opacity-50');
                if(streak % 5 === 0) {
                    streakEl.classList.add('flame-anim', 'text-2xl');
                    setTimeout(() => streakEl.classList.remove('flame-anim', 'text-2xl'), 2000);
                    showToast(`רצף אש! ${streak} תשובות נכונות ברציפות! 🔥`, 'warn');
                }
            } else {
                streakEl.innerText = `🔥 0`;
                streakEl.classList.add('opacity-50');
            }

            try {
                localStorage.setItem('domainTrainerScore', trainerScore);
                localStorage.setItem('domainTrainerTotal', trainerTotal);
            } catch(e) {}
        }
        
        function resetTrainerScore() {
            trainerScore = 0;
            trainerTotal = 0;
            streak = 0;
            updateTrainerScoreUI();
            showToast('הציון אופס בהצלחה ↻', 'primary');
        }

        const trainerTemplates = [
            { t: '\\sqrt{3^x}', ans: 1, c: false },
            { t: '\\sqrt{2^x + {c}}', ans: 1, c: 'pos' },
            { t: '\\sqrt{5^x - {c}}', ans: 2, c: 'pos' },
            { t: '\\sqrt[3]{4^x - {c}}', ans: 1, c: 'pos' },
            { t: '\\frac{1}{2^x}', ans: 1, c: false },
            { t: '\\frac{1}{3^x + {c}}', ans: 1, c: 'pos' },
            { t: '\\frac{1}{4^x - {c}}', ans: 4, c: 'pos' },
            { t: '\\frac{1}{\\sqrt{2^x - {c}}}', ans: 3, c: 'pos' },
            { t: '\\log_3(5^x)', ans: 1, c: false },
            { t: '\\ln(2^x + {c})', ans: 1, c: 'pos' },
            { t: '\\log_{10}(3^x - {c})', ans: 3, c: 'pos' },
            { t: '\\frac{5}{e^x}', ans: 1, c: false }, 
            { t: '\\sqrt[3]{2^x + {c}}', ans: 1, c: 'pos' } 
        ];

        function startTrainerRound() {
            document.getElementById('trainer-feedback-bg').className = 'absolute inset-0 opacity-0 transition-opacity duration-300 pointer-events-none';
            const feedbackTxt = document.getElementById('trainer-feedback-text');
            feedbackTxt.innerHTML = '';
            feedbackTxt.classList.remove('pop-anim');
            document.getElementById('trainer-next-btn').classList.add('hidden');
            
            const btns = document.getElementById('trainer-buttons').children;
            for(let b of btns) { 
                b.disabled = false; 
                b.classList.remove('opacity-50', 'scale-95'); 
            }

            const q = trainerTemplates[Math.floor(Math.random() * trainerTemplates.length)];
            currentTrainerCorrectAnswer = q.ans;
            
            let mathStr = q.t;
            if(q.c) {
                const cVal = Math.floor(Math.random() * 15) + 1;
                mathStr = mathStr.replace('{c}', cVal);
            }
            
            renderMathToElement('trainer-math', mathStr, true);
        }

        function checkTrainer(ansIndex) {
            const btns = document.getElementById('trainer-buttons').children;
            for(let i=0; i<btns.length; i++) { 
                btns[i].disabled = true; 
                if(i !== ansIndex-1) btns[i].classList.add('opacity-50', 'scale-95'); 
            }
            
            trainerTotal++;
            const bg = document.getElementById('trainer-feedback-bg');
            const txt = document.getElementById('trainer-feedback-text');
            txt.classList.remove('pop-anim');
            void txt.offsetWidth; 
            
            if(ansIndex === currentTrainerCorrectAnswer) {
                trainerScore++;
                streak++;
                bg.className = 'absolute inset-0 opacity-20 bg-safe transition-opacity duration-300 pointer-events-none';
                txt.innerHTML = '<span class="text-safe text-2xl drop-shadow">✅ מעולה! זיהוי מדויק.</span>';
                txt.classList.add('pop-anim');
            } else {
                streak = 0;
                bg.className = 'absolute inset-0 opacity-20 bg-danger transition-opacity duration-300 pointer-events-none';
                let correctStr = ["", "אין הגבלה", "אי-שוויון רך (≥)", "אי-שוויון חזק (>)", "נקודה אסורה (≠)"][currentTrainerCorrectAnswer];
                txt.innerHTML = `<span class="text-danger text-xl drop-shadow">❌ טעות. התשובה הנכונה: <br/><span class="font-black">${correctStr}</span></span>`;
                document.getElementById('trainer-math').classList.add('shake-anim');
                setTimeout(() => document.getElementById('trainer-math').classList.remove('shake-anim'), 400);
            }
            
            updateTrainerScoreUI();
            document.getElementById('trainer-next-btn').classList.remove('hidden');
            document.getElementById('trainer-next-btn').classList.add('pop-anim');
        }

        function nextTrainerQuestion() {
            startTrainerRound();
        }

        // --- 5. Section 4: Test Mode ---
        let currentTestAns = null;
        let currentBankIndex = 0;
        let bankCompleted = false;

        const testQuestionsBank = [
            { expr: '\\sqrt{2^x + 5}', ans: { op: 'none', valStr: '', hint: 'שים לב ל"מגן ההגנה": האם התוכן יכול להיות שלילי?', steps: ['זיהוי: שורש זוגי. תנאי: תוכן $\\ge 0$', 'רושמים: $2^x + 5 \\ge 0$', 'מאחר ש-$2^x > 0$ תמיד, החיבור עם מספר חיובי מבטיח שהביטוי חיובי תמיד.', 'לכן, אין הגבלה. מוגדר לכל x.'] } },
            { expr: '\\sqrt{3^x - 9}', ans: { op: '>=', valStr: '2', hint: 'דורש שתוכן השורש יהיה גדול או שווה לאפס.', steps: ['זיהוי: שורש זוגי $\\implies$ התוכן חייב להיות $\\ge 0$.', 'רושמים תנאי: $3^x - 9 \\ge 0$', 'נעביר אגף: $3^x \\ge 9$', 'פתרון סופי: $x \\ge 2$'] } },
            { expr: '\\frac{x+2}{5^x - 25}', ans: { op: '!=', valStr: '2', hint: 'המונה לא משנה. אסור שהמכנה יתאפס.', steps: ['זיהוי: ביטוי עם משתנה במכנה $\\implies$ דורש שהמכנה שונה מ-0.', 'תנאי: $5^x - 25 \\neq 0$', 'נעביר אגף: $5^x \\neq 25$', 'פתרון סופי: $x \\neq 2$'] } },
            { expr: '\\frac{1}{\\sqrt{2^x - 16}}', ans: { op: '>', valStr: '4', hint: 'שורש במכנה = גם חיובי (בגלל השורש) וגם לא אפס (בגלל המכנה).', steps: ['זיהוי: שורש במכנה דורש תנאי משולב חזק - גדול ממש מאפס ($>0$).', 'תנאי: $2^x - 16 > 0$', 'נעביר אגף: $2^x > 16$', 'פתרון סופי: $x > 4$'] } },
            { expr: '\\log_2(10^x - 100)', ans: { op: '>', valStr: '2', hint: 'לוגריתם דורש שתוכנו יהיה גדול ממש מאפס.', steps: ['זיהוי: פונקציית לוגריתם $\\implies$ תוכן $> 0$.', 'תנאי: $10^x - 100 > 0$', 'נעביר אגף: $10^x > 100$', 'פתרון סופי: $x > 2$'] } },
            { expr: '\\ln(e^x + 1)', ans: { op: 'none', valStr: '', hint: 'האם התוכן יכול אי פעם להיות אפס או שלילי?', steps: ['זיהוי: לוגריתם. תנאי: תוכן $> 0$.', 'רושמים: $e^x + 1 > 0$', 'מתקיים תמיד שכן $e^x$ חיובי ממש. חיבור של 1 משאיר אותו חיובי. אין הגבלה.'] } },
            { expr: '\\frac{1}{2^x + (-8)}', ans: { op: '!=', valStr: '3', hint: 'פלוס ומינוס הופכים למינוס. מה מאפס את המכנה?', steps: ['זיהוי: מכנה $\\implies$ שונה מ-0. שים לב: $2^x + (-8)$ זה בעצם $2^x - 8$.', 'תנאי: $2^x - 8 \\neq 0$', 'נעביר אגף: $2^x \\neq 8$', 'פתרון סופי: $x \\neq 3$'] } },
            { expr: '\\sqrt[3]{4^x - 64}', ans: { op: 'none', valStr: '', hint: 'זהו שורש מסדר *אי-זוגי* (סדר 3).', steps: ['זיהוי: שורש אי-זוגי.', 'תנאי: אין הגבלה! שורש אי-זוגי (שלישי, חמישי וכו׳) מוגדר גם למספרים שליליים.', 'מסקנה: כל x (אין הגבלה).'] } }
        ];

        function resetTestUI() {
            document.getElementById('test-solution').classList.add('hidden');
            document.getElementById('test-hint-box').classList.add('hidden');
            document.getElementById('test-feedback').innerHTML = '';
            
            document.getElementById('test-math').classList.remove('pop-anim');
            void document.getElementById('test-math').offsetWidth; 
            document.getElementById('test-math').classList.add('pop-anim');
        }

        function updateBankProgress() {
            const container = document.getElementById('bank-progress');
            container.innerHTML = '';
            
            if(bankCompleted) {
                container.innerHTML = '<span class="text-safe font-bold text-sm bg-safe/20 px-3 py-1 rounded-full">סיימת את שאלות המאגר! 🎉 עברת למחולל אקראי.</span>';
                return;
            }

            for(let i=0; i<testQuestionsBank.length; i++) {
                const dot = document.createElement('div');
                dot.className = `w-3 h-3 md:w-4 md:h-4 rounded-full transition-all duration-300 ${i < currentBankIndex ? 'bg-safe shadow-[0_0_8px_#10b981]' : i === currentBankIndex ? 'bg-primary scale-125 shadow-[0_0_8px_#3b82f6]' : 'bg-slate-600'}`;
                container.appendChild(dot);
            }
        }

        // Logic for generating the Multiple Choice options intelligently
        function renderMCOptions(op, valStr) {
            const container = document.getElementById('test-mc-options');
            container.innerHTML = '';
            
            const format = (o, v) => `x ${o === '>=' ? '\\ge' : o === '!=' ? '\\neq' : '>'} ${v}`;
            
            let pool = [];
            if (op === 'none') {
                pool = [
                    { t: 'כל x', c: true },
                    { t: 'x > 0', c: false },
                    { t: 'x \\ge 0', c: false },
                    { t: 'x \\neq 0', c: false }
                ];
            } else {
                pool = [
                    { t: format(op, valStr), c: true },
                    { t: format(op === '>=' ? '>' : op === '>' ? '>=' : '>', valStr), c: false },
                    { t: format(op === '!=' ? '>=' : '!=', valStr), c: false },
                    { t: 'כל x', c: false }
                ];
            }
            
            // Random Shuffle
            pool.sort(() => Math.random() - 0.5);
            
            pool.forEach((opt) => {
                const btn = document.createElement('button');
                btn.className = "mc-option-btn bg-slate-700 hover:bg-slate-600 border border-slate-500 text-white p-4 rounded-xl font-bold text-2xl transition-all shadow-md flex items-center justify-center min-h-[64px] w-full";
                btn._isCorrectOpt = opt.c;
                
                btn.onclick = () => checkMCAnswer(btn, opt.c);
                
                if (opt.t === 'כל x') {
                    btn.innerHTML = `<span class="text-xl">כל <span class="math-container inline-block mx-1 font-rubik" dir="ltr">x</span> (אין הגבלה)</span>`;
                } else {
                    btn.innerHTML = `<span class="math-container font-rubik tracking-wider" dir="ltr">${generateKaTeX(opt.t)}</span>`;
                }
                container.appendChild(btn);
            });
        }

        function checkMCAnswer(clickedBtn, isCorrect) {
            // Disable all options
            const buttons = document.querySelectorAll('.mc-option-btn');
            buttons.forEach(b => {
                b.disabled = true;
                b.classList.add('opacity-60', 'scale-95');
                b.classList.remove('hover:bg-slate-600', 'shadow-md');
            });
            
            const fb = document.getElementById('test-feedback');
            fb.classList.remove('pop-anim', 'shake-anim');
            void fb.offsetWidth;
            
            if (isCorrect) {
                clickedBtn.classList.remove('bg-slate-700', 'border-slate-500', 'opacity-60', 'scale-95');
                clickedBtn.classList.add('bg-safe', 'border-emerald-400', 'scale-100', 'shadow-[0_0_20px_rgba(16,185,129,0.5)]');
                
                fb.innerHTML = '<span class="text-safe">✅ תשובה נכונה! כל הכבוד.</span>';
                fb.classList.add('pop-anim');
                showToast('יפה מאוד!', 'safe');
            } else {
                clickedBtn.classList.remove('bg-slate-700', 'border-slate-500');
                clickedBtn.classList.add('bg-danger', 'border-red-500');
                
                // Highlight the correct answer
                buttons.forEach(b => {
                    if (b._isCorrectOpt) {
                         b.classList.remove('bg-slate-700', 'border-slate-500', 'opacity-60', 'scale-95');
                         b.classList.add('bg-safe', 'border-emerald-400', 'scale-100');
                    }
                });
                
                fb.innerHTML = '<span class="text-danger">❌ טעות. צפה בפתרון המלא להסבר.</span>';
                fb.classList.add('shake-anim');
            }
        }

        function loadBankQuestion() {
            if(currentBankIndex >= testQuestionsBank.length) {
                bankCompleted = true;
                updateBankProgress();
                showToast('🎉 סיימת את כל שאלות המאגר! עובר למחולל אקראי.', 'primary');
                generateTestQuestion();
                return;
            }
            
            resetTestUI();
            updateBankProgress();
            
            const q = testQuestionsBank[currentBankIndex];
            currentTestAns = q.ans;
            renderMathToElement('test-math', `f(x) = ${q.expr}`, true);
            renderMCOptions(q.ans.op, q.ans.valStr);
            
            currentBankIndex++;
        }

        function generateTestQuestion() {
            document.getElementById('bank-progress-container').style.display = 'none'; 
            resetTestUI();
            
            const types = ['sqrt', 'denom', 'log', 'combo_sqrt_denom'];
            const type = types[Math.floor(Math.random() * types.length)];
            const base = [2, 3, 5, 'e'][Math.floor(Math.random() * 4)];
            let c = Math.floor(Math.random() * 20) + 1;
            const sign = Math.random() > 0.3 ? '-' : '+';
            
            let expr = '';
            let valStr = sign === '-' ? `\\log_{${base}}(${c})` : '';
            if(base === 'e' && sign === '-') valStr = `\\ln(${c})`;
            
            if(sign === '-' && base !== 'e') {
                const logVal = Math.log(c) / Math.log(base);
                if(Number.isInteger(logVal)) valStr = logVal.toString();
            }

            currentTestAns = { op: 'none', valStr: '', steps: [], hint: '' };
            const bx = base === 'e' ? 'e^x' : `${base}^x`;

            if(type === 'sqrt') {
                expr = `\\sqrt{${bx} ${sign} ${c}}`;
                currentTestAns.hint = sign === '+' ? 'חיובי ועוד חיובי...' : 'שורש זוגי דורש גדול או שווה לאפס.';
                if(sign === '+') {
                    currentTestAns.steps = [`זיהוי: זהו ביטוי עם שורש זוגי. התנאי הוא שתוכן השורש גדול או שווה לאפס.`, `רושמים: $${bx} + ${c} \\ge 0$`, `שמים לב ש-$${bx}$ תמיד חיובי. חיבור של $${c}$ משאיר את הביטוי חיובי תמיד ממש.`, `לכן, הפסוק אמת לכל x. אין הגבלה.`];
                } else {
                    currentTestAns.op = '>='; currentTestAns.valStr = valStr;
                    currentTestAns.steps = [`זיהוי: שורש זוגי $\\implies$ התוכן חייב להיות $\\ge 0$.`, `תנאי: $${bx} - ${c} \\ge 0$`, `נעביר אגף: $${bx} \\ge ${c}$`, `נפעיל לוגריתם: $x \\ge ${valStr}$`];
                }
            } else if (type === 'denom') {
                expr = `\\frac{x+1}{${bx} ${sign} ${c}}`;
                currentTestAns.hint = sign === '+' ? 'האם פונקציה חיובית פלוס מספר יכולה להתאפס?' : 'אסור למכנה להיות 0.';
                if(sign === '+') {
                    currentTestAns.steps = [`זיהוי: משתנה במכנה. התנאי הוא שהמכנה שונה מאפס.`, `רושמים: $${bx} + ${c} \\neq 0$`, `שמים לב ש-$${bx} > 0$ ולכן התוצאה לא תתאפס לעולם.`, `אין הגבלה. מוגדר לכל x.`];
                } else {
                    currentTestAns.op = '!='; currentTestAns.valStr = valStr;
                    currentTestAns.steps = [`זיהוי: מכנה $\\implies \\neq 0$.`, `תנאי: $${bx} - ${c} \\neq 0$`, `נעביר אגף: $${bx} \\neq ${c}$`, `פתרון סופי: $x \\neq ${valStr}$`];
                }
            } else if (type === 'combo_sqrt_denom') {
                expr = `\\frac{1}{\\sqrt{${bx} ${sign} ${c}}}`;
                currentTestAns.hint = sign === '+' ? 'שורש פלוס שבר = אין בעיה.' : 'גם חיובי (בגלל השורש) וגם שונה מאפס (בגלל המכנה). שילוב!';
                if(sign === '+') {
                    currentTestAns.steps = [`זיהוי: שורש במכנה. נדרש שילוב - חיובי או אפס (שורש) ושונה מאפס (מכנה). יחד: גדול ממש מאפס.`, `תנאי: $${bx} + ${c} > 0$`, `$${bx}$ חיובי תמיד, הפסוק מתקיים לכל x.`];
                } else {
                    currentTestAns.op = '>'; currentTestAns.valStr = valStr;
                    currentTestAns.steps = [`זיהוי: שורש במכנה $\\implies > 0$.`, `תנאי: $${bx} - ${c} > 0$`, `נעביר אגף: $${bx} > ${c}$`, `פתרון סופי: $x > ${valStr}$`];
                }
            } else if (type === 'log') {
                expr = `\\log_2(${bx} ${sign} ${c})`;
                currentTestAns.hint = sign === '+' ? 'האם סכום זה יכול להיות שלילי?' : 'לוגריתם דורש תוכן חיובי ממש.';
                if(sign === '+') {
                    currentTestAns.steps = [`זיהוי: פונקציית לוגריתם. התוכן חייב להיות גדול ממש מאפס.`, `תנאי: $${bx} + ${c} > 0$`, `מתקיים תמיד.`];
                } else {
                    currentTestAns.op = '>'; currentTestAns.valStr = valStr;
                    currentTestAns.steps = [`זיהוי: לוגריתם $\\implies$ תוכן $> 0$.`, `תנאי: $${bx} - ${c} > 0$`, `נעביר אגף: $${bx} > ${c}$`, `פתרון סופי: $x > ${valStr}$`];
                }
            }

            renderMathToElement('test-math', `f(x) = ${expr}`, true);
            renderMCOptions(currentTestAns.op, currentTestAns.valStr);
        }

        function showTestHint() {
            const hintBox = document.getElementById('test-hint-box');
            hintBox.innerHTML = '💡 ' + currentTestAns.hint;
            hintBox.classList.remove('hidden');
        }

        function showTestSolution() {
            const solDiv = document.getElementById('test-solution');
            solDiv.classList.remove('hidden');
            
            const list = document.getElementById('solution-steps');
            list.innerHTML = '';
            
            currentTestAns.steps.forEach((step, idx) => {
                const div = document.createElement('div');
                div.className = "flex items-start bg-slate-900/50 p-3 rounded-lg border border-slate-700/50 shadow-sm";
                
                const numberCircle = `<div class="step-circle">${idx + 1}</div>`;
                const contentStr = renderMathInString(step);
                
                div.innerHTML = `${numberCircle} <div class="mt-1">${contentStr}</div>`;
                list.appendChild(div);
            });

            const marker = document.getElementById('sol-nl-marker');
            const area = document.getElementById('sol-nl-area');
            
            if(currentTestAns.op === 'none') {
                marker.className = 'hidden';
                area.className = 'absolute h-[6px] bg-safe top-1/2 -mt-[3px] w-full left-0 shadow-[0_0_8px_#10b981]';
            } else {
                let mClass = 'absolute top-1/2 -mt-2 w-4 h-4 rounded-full left-1/2 transform -translate-x-1/2 shadow-[0_0_10px_#ef4444] ';
                if(currentTestAns.op === '!=') {
                    mClass += 'border-4 border-danger bg-slate-900 z-10';
                    area.className = 'absolute h-[6px] bg-safe top-1/2 -mt-[3px] w-full left-0 opacity-50';
                } else if(currentTestAns.op === '>=') {
                    mClass += 'bg-safe z-10 shadow-[0_0_10px_#10b981]';
                    area.className = 'absolute h-[6px] bg-safe top-1/2 -mt-[3px] w-1/2 right-0 shadow-[0_0_8px_#10b981]';
                } else if(currentTestAns.op === '>') {
                    mClass += 'border-4 border-danger bg-slate-900 z-10';
                    area.className = 'absolute h-[6px] bg-safe top-1/2 -mt-[3px] w-1/2 right-0 shadow-[0_0_8px_#10b981]';
                }
                marker.className = mClass;
                
                marker.innerHTML = `<div class="absolute -bottom-10 left-1/2 transform -translate-x-1/2 text-sm text-slate-200 bg-slate-800 px-3 py-1 rounded-lg shadow-lg border border-slate-600 font-bold whitespace-nowrap z-20">
                    <span class="math-container" data-math="${currentTestAns.valStr}"></span>
                </div>`;
            }

            setTimeout(renderAllMath, 50);
            solDiv.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }

        // --- 6. Formula Table Generator ---
        function generateFormulaTable() {
            const tbody = document.getElementById('formula-table-body');
            
            const summaries = [
                { g: 'A1: שורש זוגי בסיסי', m: '\\sqrt{a^x}', c: 'a^x \\ge 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'A2: שורש עם חיבור', m: '\\sqrt{a^x + c}', c: 'a^x + c \\ge 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'A3: שורש עם חיסור', m: '\\sqrt{a^x - c}', c: 'a^x - c \\ge 0', r: 'x \\ge \\log_a(c)' },
                { g: 'A4: שורש אי-זוגי', m: '\\sqrt[3]{a^x - c}', c: '\\text{אין דרישה}', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'B1: מכנה בסיסי', m: '\\frac{1}{a^x}', c: 'a^x \\neq 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'B2: מכנה עם חיסור', m: '\\frac{1}{a^x - c}', c: 'a^x - c \\neq 0', r: 'x \\neq \\log_a(c)' },
                { g: 'B3: מכנה עם חיבור', m: '\\frac{1}{a^x + c}', c: 'a^x + c \\neq 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'B4: מכנה ושורש (משולב)', m: '\\frac{1}{\\sqrt{a^x - c}}', c: 'a^x - c > 0', r: 'x > \\log_a(c)' },
                { g: 'C1: לוגריתם בסיסי', m: '\\log_a(a^x)', c: 'a^x > 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' },
                { g: 'C2: לוגריתם עם חיסור', m: '\\log_a(a^x - c)', c: 'a^x - c > 0', r: 'x > \\log_a(c)' },
                { g: 'C3: לוגריתם עם חיבור', m: '\\log_a(a^x + c)', c: 'a^x + c > 0', r: 'x \\in \\mathbb{R} \\text{ (תמיד)}' }
            ];

            summaries.forEach((s, idx) => {
                const tr = document.createElement('tr');
                tr.className = idx % 2 === 0 ? 'bg-slate-800/50 hover:bg-slate-700/80 transition-colors' : 'bg-slate-800 hover:bg-slate-700/80 transition-colors';
                tr.innerHTML = `
                    <td class="p-4 font-bold text-slate-300 border-l border-slate-700">${s.g}</td>
                    <td class="p-4 math-container border-l border-slate-700" data-math="f(x) = ${s.m}"></td>
                    <td class="p-4 math-container border-l border-slate-700 text-slate-400" data-math="${s.c}"></td>
                    <td class="p-4 math-container ${s.r.includes('תמיד') ? 'text-safe' : 'text-danger'} font-bold" data-math="${s.r}"></td>
                `;
                tbody.appendChild(tr);
            });
        }

        // --- Initialization ---
        window.onload = () => {
            initGoldenChart();
            filterLibrary('A');
            generateFormulaTable();
            renderAllMath();
            updateTrainerScoreUI(); 
        };

    </script>
</body>
</html>


```
# -