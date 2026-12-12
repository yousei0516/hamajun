<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="robots" content="noindex, nofollow" />
  <title>BayOrder - 横浜純正リーグ最強オーダー最適化</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bay: {
              dark: '#0b192c',
              blue: '#003b73',
              accent: '#0055a5',
              light: '#e8f1fa',
            }
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans JP', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', 'Noto Sans JP', sans-serif;
      background-color: #f4f6f9;
      color: #0b192c;
    }
    .rank-S { background-color: #d97706; color: #ffffff; }
    .rank-A { background-color: #dc2626; color: #ffffff; }
    .rank-B { background-color: #ea580c; color: #ffffff; }
    .rank-C { background-color: #ca8a04; color: #ffffff; }
    .rank-D { background-color: #16a34a; color: #ffffff; }
    .rank-E { background-color: #0284c7; color: #ffffff; }
    .rank-F { background-color: #4f46e5; color: #ffffff; }
    .rank-G { background-color: #64748b; color: #ffffff; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-bay-dark text-white sticky top-0 z-30 shadow-md">
    <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-lg bg-bay-blue border border-blue-400/40 flex items-center justify-center font-extrabold text-sm tracking-tight">
          B
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold leading-tight tracking-tight">BayOrder</h1>
          <p class="text-[11px] text-blue-200 leading-none">横浜純正リーグ最適化</p>
        </div>
      </div>

      <!-- Main Tabs -->
      <nav class="flex bg-white/10 p-1 rounded-xl">
        <button id="tabBtnBox" onclick="switchMainTab('box')"
          class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-bay-dark shadow-sm">
          選手BOX
        </button>
        <button id="tabBtnOrder" onclick="switchMainTab('order')"
          class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-blue-100 hover:text-white">
          最強オーダー
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-3 sm:px-4 py-4 sm:py-6">

    <!-- ==================== TAB 1: 選手BOX ==================== -->
    <section id="sectionBox" class="space-y-4">
      <!-- Top Bar: Sub-tabs + Actions -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3 sm:p-4 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2">
          <div class="inline-flex bg-slate-100 p-1 rounded-xl">
            <button id="subTabFielder" onclick="switchBoxType('fielder')"
              class="px-4 py-1.5 rounded-lg text-sm font-semibold transition-all bg-bay-blue text-white shadow-sm">
              野手 <span id="countFielder" class="ml-1 text-xs opacity-80">0</span>
            </button>
            <button id="subTabPitcher" onclick="switchBoxType('pitcher')"
              class="px-4 py-1.5 rounded-lg text-sm font-semibold transition-all text-slate-600 hover:text-bay-dark">
              投手 <span id="countPitcher" class="ml-1 text-xs opacity-80">0</span>
            </button>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="openPlayerModal()"
            class="px-3.5 py-2 rounded-xl bg-bay-blue hover:bg-bay-accent text-white text-xs sm:text-sm font-semibold shadow-sm transition flex items-center gap-1.5">
            <span>＋ 選手登録</span>
          </button>
          <button onclick="exportJSON()"
            class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition">
            JSON出力
          </button>
          <label class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition cursor-pointer">
            JSON読込
            <input type="file" id="jsonImportInput" accept=".json,application/json" class="hidden" onchange="importJSON(event)" />
          </label>
        </div>
      </div>

      <!-- Player List -->
      <div id="playerListContainer" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
        <!-- Rendered by JS -->
      </div>
    </section>

    <!-- ==================== TAB 2: 最強オーダー ==================== -->
    <section id="sectionOrder" class="hidden space-y-5">
      <!-- Action Bar -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="text-xs sm:text-sm text-slate-600">
          登録済み：<span id="orderTotalReg" class="font-bold text-bay-dark">0</span>名
          （野手 <span id="orderRegF" class="font-semibold">0</span> / 投手 <span id="orderRegP" class="font-semibold">0</span>）
          <span class="ml-2 inline-block px-2 py-0.5 rounded-md bg-bay-light text-bay-blue font-semibold text-xs">コンボ係数 ×0.75</span>
        </div>
        <button id="btnCalcOrder" onclick="runOptimization()"
          class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-bay-blue hover:bg-bay-accent text-white font-bold text-sm shadow-sm transition active:scale-[0.99]">
          最強オーダーを計算
        </button>
      </div>

      <!-- Result Container -->
      <div id="orderResultContainer" class="hidden space-y-5">
        <!-- Summary Cards -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
          <div class="bg-bay-dark text-white rounded-2xl p-4 shadow-sm">
            <div class="text-xs text-blue-200 font-medium">期待値スピリッツ（評価値）</div>
            <div id="resExpectedSpirits" class="text-2xl sm:text-3xl font-extrabold mt-1 tracking-tight">0</div>
            <div class="text-[11px] text-blue-200/80 mt-1">基礎スピ ＋ 最大コンボ × 0.75</div>
          </div>
          <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
            <div class="text-xs text-slate-500 font-medium">基礎スピリッツ合計</div>
            <div id="resBaseSpirits" class="text-2xl sm:text-3xl font-extrabold text-bay-dark mt-1 tracking-tight">0</div>
            <div id="resPlayerCountNote" class="text-[11px] text-slate-500 mt-1">24名構成</div>
          </div>
          <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
            <div class="text-xs text-slate-500 font-medium">最大コンボ上昇量</div>
            <div class="flex items-baseline gap-2 mt-1">
              <span id="resMaxCombo" class="text-2xl sm:text-3xl font-extrabold text-bay-blue tracking-tight">+0</span>
            </div>
            <div class="text-[11px] text-slate-600 mt-1 font-medium">
              実効値 (×0.75)：<span id="resEffectiveCombo" class="font-bold text-bay-blue">+0</span>
            </div>
          </div>
          <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
            <div class="text-xs text-slate-500 font-medium">スタメン＆登板枠 平均能力</div>
            <div id="resAvgAbility" class="text-2xl sm:text-3xl font-extrabold text-emerald-700 mt-1 tracking-tight">0.0</div>
            <div id="resAbilityNote" class="text-[11px] text-slate-500 mt-1">3値合計平均（能力値優先配置）</div>
          </div>
        </div>

        <!-- Lineup Tables -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <!-- Fielders -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="bg-bay-blue text-white px-4 py-2.5 flex items-center justify-between">
              <h2 class="text-sm font-bold">野手オーダー（スタメン9 ＋ ベンチ4）</h2>
              <span id="resFielderCount" class="text-xs text-blue-100">0/13</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs sm:text-sm text-left">
                <thead class="bg-slate-50 text-slate-500 border-b border-slate-200 text-[11px]">
                  <tr>
                    <th class="px-2.5 py-2 w-14">守備</th>
                    <th class="px-2.5 py-2">選手名</th>
                    <th class="px-2 py-2 text-right">スピ</th>
                    <th class="px-2 py-2 text-center">ミ/パ/走</th>
                    <th class="px-2 py-2 text-right">合計</th>
                    <th class="px-2 py-2 text-center">型</th>
                  </tr>
                </thead>
                <tbody id="resFielderTbody" class="divide-y divide-slate-100"></tbody>
              </table>
            </div>
          </div>

          <!-- Pitchers -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="bg-bay-blue text-white px-4 py-2.5 flex items-center justify-between">
              <h2 class="text-sm font-bold">投手オーダー（先5・中4・抑1・控1）</h2>
              <span id="resPitcherCount" class="text-xs text-blue-100">0/11</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs sm:text-sm text-left">
                <thead class="bg-slate-50 text-slate-500 border-b border-slate-200 text-[11px]">
                  <tr>
                    <th class="px-2.5 py-2 w-14">役割</th>
                    <th class="px-2.5 py-2">選手名</th>
                    <th class="px-2 py-2 text-right">スピ</th>
                    <th class="px-2 py-2 text-center">球/制/ス</th>
                    <th class="px-2 py-2 text-right">合計</th>
                    <th class="px-2 py-2 text-center">型</th>
                  </tr>
                </thead>
                <tbody id="resPitcherTbody" class="divide-y divide-slate-100"></tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- Combos & Near-Miss Combos -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <!-- Activated Combos -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between bg-slate-50">
              <h3 class="text-sm font-bold text-bay-dark">発動コンボ一覧</h3>
              <span id="resComboCount" class="text-xs font-semibold text-bay-blue bg-bay-light px-2 py-0.5 rounded-md">0件</span>
            </div>
            <div id="resActivatedCombos" class="divide-y divide-slate-100 max-h-96 overflow-y-auto"></div>
          </div>

          <!-- Near-Miss Combos -->
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between bg-slate-50">
              <h3 class="text-sm font-bold text-bay-dark">惜しいコンボ（あと少しで発動）</h3>
              <span id="resNearComboCount" class="text-xs font-semibold text-amber-700 bg-amber-50 px-2 py-0.5 rounded-md">0件</span>
            </div>
            <div id="resNearCombos" class="divide-y divide-slate-100 max-h-96 overflow-y-auto"></div>
          </div>
        </div>
      </div>

      <!-- Empty State before calculation -->
      <div id="orderEmptyState" class="bg-white rounded-2xl border border-slate-200 p-8 text-center text-slate-400 text-sm">
        「最強オーダーを計算」を押すと結果が表示されます
      </div>
    </section>
  </main>

  <!-- ==================== MODAL: 選手登録・編集 ==================== -->
  <div id="playerModal" class="fixed inset-0 z-50 hidden bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-2 sm:p-4">
    <div class="bg-white rounded-2xl shadow-xl w-full max-w-2xl max-h-[92vh] flex flex-col overflow-hidden">
      <!-- Modal Header -->
      <div class="bg-bay-dark text-white px-4 py-3 flex items-center justify-between">
        <h2 id="modalTitle" class="text-sm sm:text-base font-bold">選手登録</h2>
        <button onclick="closePlayerModal()" class="w-8 h-8 rounded-lg hover:bg-white/10 flex items-center justify-center text-lg leading-none">&times;</button>
      </div>

      <!-- Modal Form Body -->
      <form id="playerForm" onsubmit="savePlayer(event)" class="flex-1 overflow-y-auto p-4 space-y-4 text-sm">
        <input type="hidden" id="fId" />

        <!-- Player Type Switch -->
        <div class="grid grid-cols-2 gap-2 bg-slate-100 p-1 rounded-xl">
          <button type="button" id="formTypeFielder" onclick="setFormType('fielder')"
            class="py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition bg-bay-blue text-white shadow-sm">野手</button>
          <button type="button" id="formTypePitcher" onclick="setFormType('pitcher')"
            class="py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition text-slate-600">投手</button>
        </div>

        <!-- Common Fields -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">選手名 <span class="text-red-500">*</span></label>
            <input type="text" id="fName" required placeholder="例: 牧 秀悟"
              class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-bay-blue" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">スピリッツ <span class="text-red-500">*</span></label>
            <input type="number" id="fSpirits" required min="1000" max="9999" value="4600"
              class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-bay-blue" />
          </div>
        </div>

        <div class="grid grid-cols-3 gap-2.5">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">凸数</label>
            <select id="fLimitBreak" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-bay-blue">
              <option value="5">極(超5)</option>
              <option value="4">超4</option>
              <option value="3">超3</option>
              <option value="2">超2</option>
              <option value="1">超1</option>
              <option value="0">超0</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">特能合計Lv</label>
            <input type="number" id="fSpecialAbility" min="0" max="15" value="15"
              class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-bay-blue" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">枠</label>
            <select id="fSeries" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-bay-blue">
              <option value="通常">通常</option>
              <option value="アニバ">アニバ</option>
              <option value="EX">EX</option>
              <option value="セレクション">セレクション</option>
              <option value="OB">OB</option>
              <option value="TS">TS</option>
              <option value="その他">その他</option>
            </select>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-4 pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input type="checkbox" id="fIsLatest" checked class="w-4 h-4 rounded text-bay-blue focus:ring-bay-blue" />
            <span class="text-xs font-semibold text-slate-700">最新年度（勝利への極結束対象）</span>
          </label>
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input type="checkbox" id="fLocked" class="w-4 h-4 rounded text-bay-blue focus:ring-bay-blue" />
            <span class="text-xs font-semibold text-slate-700">オーダー固定ロック</span>
          </label>
        </div>

        <!-- ==================== FIELDER SPECIFIC ==================== -->
        <div id="fielderFields" class="space-y-4 pt-2 border-t border-slate-200">
          <!-- Basic Stats -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <span class="text-xs font-bold text-bay-dark">野手ステータス（称号込み）</span>
              <span id="liveFielderTypeBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-bay-light text-bay-blue">ミート型</span>
            </div>
            <div class="grid grid-cols-3 gap-2.5">
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">ミート</label>
                <input type="number" id="fMeet" min="1" max="99" value="75" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">パワー</label>
                <input type="number" id="fPower" min="1" max="99" value="75" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">走力</label>
                <input type="number" id="fSpeed" min="1" max="99" value="70" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
            </div>
          </div>

          <!-- Bats & Main Position -->
          <div class="grid grid-cols-3 gap-2.5">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">打席</label>
              <select id="fBats" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white">
                <option value="右">右</option>
                <option value="左">左</option>
                <option value="両">両</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">メイン守備</label>
              <select id="fMainPos" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white">
                <option value="C">C</option>
                <option value="1B">1B</option>
                <option value="2B">2B</option>
                <option value="3B">3B</option>
                <option value="SS">SS</option>
                <option value="LF">LF</option>
                <option value="CF">CF</option>
                <option value="RF">RF</option>
                <option value="DH">DH</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">メイン適性</label>
              <select id="fMainPosRank" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white">
                <option value="S">S</option>
                <option value="A">A</option>
                <option value="B" selected>B</option>
                <option value="C">C</option>
                <option value="D">D</option>
                <option value="E">E</option>
                <option value="F">F</option>
                <option value="G">G</option>
              </select>
            </div>
          </div>

          <!-- Sub Positions -->
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5">サブ守備適性（配置可能な守備位置のランクを選択）</label>
            <div class="grid grid-cols-4 sm:grid-cols-8 gap-1.5" id="subPosGrid">
              <!-- Generated by JS -->
            </div>
          </div>

          <!-- Back Stats -->
          <div>
            <span class="block text-xs font-bold text-bay-dark mb-1.5">裏ステータス</span>
            <div class="grid grid-cols-3 gap-2.5">
              <div>
                <div class="flex items-center justify-between mb-0.5">
                  <label class="text-[11px] text-slate-500">捕球</label>
                  <span id="badgeCatch" class="text-[10px] font-bold px-1.5 rounded rank-C">C</span>
                </div>
                <input type="number" id="fCatch" min="1" max="99" value="65" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <div class="flex items-center justify-between mb-0.5">
                  <label class="text-[11px] text-slate-500">スローイング</label>
                  <span id="badgeThrow" class="text-[10px] font-bold px-1.5 rounded rank-C">C</span>
                </div>
                <input type="number" id="fThrow" min="1" max="99" value="65" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <div class="flex items-center justify-between mb-0.5">
                  <label class="text-[11px] text-slate-500">肩力</label>
                  <span id="badgeArm" class="text-[10px] font-bold px-1.5 rounded rank-C">C</span>
                </div>
                <input type="number" id="fArm" min="1" max="99" value="65" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
            </div>
          </div>
        </div>

        <!-- ==================== PITCHER SPECIFIC ==================== -->
        <div id="pitcherFields" class="hidden space-y-4 pt-2 border-t border-slate-200">
          <!-- Basic Stats -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <span class="text-xs font-bold text-bay-dark">投手ステータス（称号込み）</span>
              <span id="livePitcherTypeBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-md bg-bay-light text-bay-blue">球威型</span>
            </div>
            <div class="grid grid-cols-3 gap-2.5">
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">球威</label>
                <input type="number" id="pVelocity" min="1" max="99" value="78" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">制球</label>
                <input type="number" id="pControl" min="1" max="99" value="75" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
              <div>
                <label class="block text-[11px] text-slate-500 mb-0.5">スタミナ</label>
                <input type="number" id="pStamina" min="1" max="99" value="75" oninput="updateLiveBadges()"
                  class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
              </div>
            </div>
          </div>

          <!-- Roles -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">メイン適性</label>
              <select id="pMainRole" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white">
                <option value="先発">先発</option>
                <option value="中継ぎ">中継ぎ</option>
                <option value="抑え">抑え</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">サブ適性（配置可能な枠）</label>
              <div class="flex items-center gap-3 pt-1.5">
                <label class="inline-flex items-center gap-1.5 cursor-pointer">
                  <input type="checkbox" id="pSubSP" value="先発" class="w-4 h-4 rounded text-bay-blue" />
                  <span class="text-xs font-medium">先発</span>
                </label>
                <label class="inline-flex items-center gap-1.5 cursor-pointer">
                  <input type="checkbox" id="pSubRP" value="中継ぎ" class="w-4 h-4 rounded text-bay-blue" />
                  <span class="text-xs font-medium">中継ぎ</span>
                </label>
                <label class="inline-flex items-center gap-1.5 cursor-pointer">
                  <input type="checkbox" id="pSubCP" value="抑え" class="w-4 h-4 rounded text-bay-blue" />
                  <span class="text-xs font-medium">抑え</span>
                </label>
              </div>
            </div>
          </div>

          <!-- Pitches -->
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">球種数</label>
              <input type="number" id="pPitchCount" min="1" max="12" value="5"
                class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">B以上球種数</label>
              <input type="number" id="pPitchCountB" min="0" max="12" value="2"
                class="w-full px-2.5 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-bay-blue focus:outline-none" />
            </div>
          </div>
        </div>
      </form>

      <!-- Modal Footer -->
      <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex items-center justify-end gap-2">
        <button type="button" onclick="closePlayerModal()"
          class="px-4 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-700 text-xs sm:text-sm font-semibold transition">
          キャンセル
        </button>
        <button type="submit" form="playerForm"
          class="px-5 py-2 rounded-xl bg-bay-blue hover:bg-bay-accent text-white text-xs sm:text-sm font-semibold shadow-sm transition">
          保存する
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-4 right-4 z-50 hidden px-4 py-2.5 rounded-xl bg-bay-dark text-white text-xs sm:text-sm font-semibold shadow-lg transition-all"></div>

  <script>
    // =========================================================================
    // Constants & State
    // =========================================================================
    const STORAGE_KEY = 'bayorder_players_v1';
    const COMBO_FACTOR = 0.75;
    const DEF_POSITIONS = ['C', '1B', '2B', '3B', 'SS', 'LF', 'CF', 'RF'];
    const ALL_RANKS = ['S', 'A', 'B', 'C', 'D', 'E', 'F', 'G'];
    const RANK_VALUE = { S: 8, A: 7, B: 6, C: 5, D: 4, E: 3, F: 2, G: 1 };
    const LB_LABELS = { 5: '極', 4: '超4', 3: '超3', 2: '超2', 1: '超1', 0: '超0' };

    let players = [];
    let currentMainTab = 'box';
    let currentBoxType = 'fielder';
    let currentFormType = 'fielder';

    // =========================================================================
    // Initialization
    // =========================================================================
    function init() {
      buildSubPosGrid();
      loadPlayers();
      renderBox();
      updateOrderRegCounts();
    }

    function buildSubPosGrid() {
      const grid = document.getElementById('subPosGrid');
      grid.innerHTML = DEF_POSITIONS.map(pos => `
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-1.5 text-center">
          <div class="text-[11px] font-bold text-slate-600 mb-1">${pos}</div>
          <select id="subPos_${pos}" class="w-full text-xs py-1 px-1 rounded-lg border border-slate-300 bg-white">
            <option value="">-</option>
            ${ALL_RANKS.map(r => `<option value="${r}">${r}</option>`).join('')}
          </select>
        </div>
      `).join('');
    }

    function loadPlayers() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed)) players = parsed.map(normalizePlayer);
        }
      } catch (e) {
        console.error('Failed to load players:', e);
        players = [];
      }
    }

    /**
     * 欠損フィールドをデフォルト値で補完して安全に読み込む
     */
    function normalizePlayer(p) {
      const isFielder = p.type !== 'pitcher';
      const base = {
        id: p.id || ('p_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6)),
        type: isFielder ? 'fielder' : 'pitcher',
        name: String(p.name || '名称未設定').trim(),
        spirits: Number(p.spirits) || 4000,
        limitBreak: p.limitBreak !== undefined ? Number(p.limitBreak) : 5,
        specialAbility: p.specialAbility !== undefined ? Math.min(15, Math.max(0, Number(p.specialAbility))) : 15,
        series: p.series || '通常',
        isLatest: p.isLatest !== undefined ? !!p.isLatest : true,
        locked: !!p.locked,
      };
      if (isFielder) {
        return {
          ...base,
          meet: Number(p.meet) || 70,
          power: Number(p.power) || 70,
          speed: Number(p.speed) || 70,
          bats: p.bats || '右',
          mainPos: p.mainPos || 'CF',
          mainPosRank: p.mainPosRank || 'B',
          subPos: (p.subPos && typeof p.subPos === 'object') ? p.subPos : {},
          catch: Number(p.catch) || 60,
          throw: Number(p.throw) || 60,
          arm: Number(p.arm) || 60,
        };
      } else {
        return {
          ...base,
          velocity: Number(p.velocity) || 75,
          control: Number(p.control) || 70,
          stamina: Number(p.stamina) || 70,
          mainRole: p.mainRole || '先発',
          subRoles: Array.isArray(p.subRoles) ? p.subRoles : [],
          pitchCount: Number(p.pitchCount) || 5,
          pitchCountB: Number(p.pitchCountB) || 2,
        };
      }
    }

    function savePlayersToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(players));
      } catch (e) {
        showToast('保存に失敗しました');
      }
    }

    // =========================================================================
    // UI Helpers
    // =========================================================================
    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(el._timer);
      el._timer = setTimeout(() => el.classList.add('hidden'), 2400);
    }

    function statToRank(val) {
      const v = Number(val) || 0;
      if (v >= 90) return 'S';
      if (v >= 80) return 'A';
      if (v >= 70) return 'B';
      if (v >= 60) return 'C';
      if (v >= 50) return 'D';
      if (v >= 40) return 'E';
      if (v >= 30) return 'F';
      return 'G';
    }

    function getFielderTypes(p) {
      const maxVal = Math.max(p.meet, p.power, p.speed);
      const types = [];
      if (p.meet === maxVal) types.push('ミ');
      if (p.power === maxVal) types.push('パ');
      if (p.speed === maxVal) types.push('走');
      return types;
    }

    function getPitcherTypes(p) {
      const maxVal = Math.max(p.velocity, p.control, p.stamina);
      const types = [];
      if (p.velocity === maxVal) types.push('球');
      if (p.control === maxVal) types.push('制');
      if (p.stamina === maxVal) types.push('ス');
      return types;
    }

    function formatTypeLabel(types) {
      if (types.length === 3) return '全同値';
      if (types.length === 2) return `${types.join('')}同値`;
      return `${types[0]}型`;
    }

    function switchMainTab(tab) {
      currentMainTab = tab;
      document.getElementById('sectionBox').classList.toggle('hidden', tab !== 'box');
      document.getElementById('sectionOrder').classList.toggle('hidden', tab !== 'order');

      const btnBox = document.getElementById('tabBtnBox');
      const btnOrder = document.getElementById('tabBtnOrder');
      if (tab === 'box') {
        btnBox.className = 'px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-bay-dark shadow-sm';
        btnOrder.className = 'px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-blue-100 hover:text-white';
      } else {
        btnOrder.className = 'px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-white text-bay-dark shadow-sm';
        btnBox.className = 'px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all text-blue-100 hover:text-white';
        updateOrderRegCounts();
      }
    }

    function switchBoxType(type) {
      currentBoxType = type;
      const btnF = document.getElementById('subTabFielder');
      const btnP = document.getElementById('subTabPitcher');
      if (type === 'fielder') {
        btnF.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold transition-all bg-bay-blue text-white shadow-sm';
        btnP.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold transition-all text-slate-600 hover:text-bay-dark';
      } else {
        btnP.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold transition-all bg-bay-blue text-white shadow-sm';
        btnF.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold transition-all text-slate-600 hover:text-bay-dark';
      }
      renderBox();
    }

    function updateOrderRegCounts() {
      const fCount = players.filter(p => p.type === 'fielder').length;
      const pCount = players.filter(p => p.type === 'pitcher').length;
      document.getElementById('orderTotalReg').textContent = players.length;
      document.getElementById('orderRegF').textContent = fCount;
      document.getElementById('orderRegP').textContent = pCount;
    }

    // =========================================================================
    // Render Player BOX
    // =========================================================================
    function renderBox() {
      const fielders = players.filter(p => p.type === 'fielder').sort((a, b) => b.spirits - a.spirits);
      const pitchers = players.filter(p => p.type === 'pitcher').sort((a, b) => b.spirits - a.spirits);
      document.getElementById('countFielder').textContent = fielders.length;
      document.getElementById('countPitcher').textContent = pitchers.length;

      const list = currentBoxType === 'fielder' ? fielders : pitchers;
      const container = document.getElementById('playerListContainer');

      if (list.length === 0) {
        container.innerHTML = `
          <div class="col-span-full bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400 text-sm">
            登録されている${currentBoxType === 'fielder' ? '野手' : '投手'}はいません
          </div>
        `;
        return;
      }

      container.innerHTML = list.map(p => {
        const isF = p.type === 'fielder';
        const types = isF ? getFielderTypes(p) : getPitcherTypes(p);
        const typeLabel = formatTypeLabel(types);
        const lbLabel = LB_LABELS[p.limitBreak] ?? '極';

        const subInfo = isF
          ? `<div class="flex items-center gap-1.5 text-xs text-slate-600">
               <span class="font-bold text-bay-dark">${p.mainPos}</span>
               <span class="px-1.5 py-0.2 rounded text-[10px] font-bold rank-${p.mainPosRank}">${p.mainPosRank}</span>
               <span class="text-slate-400">|</span>
               <span>${p.bats}打</span>
               <span class="text-slate-400">|</span>
               <span>裏 ${statToRank(p.catch)}/${statToRank(p.throw)}/${statToRank(p.arm)}</span>
             </div>`
          : `<div class="flex items-center gap-1.5 text-xs text-slate-600">
               <span class="font-bold text-bay-dark">${p.mainRole}</span>
               ${p.subRoles && p.subRoles.length ? `<span class="text-[11px] text-slate-500">(${p.subRoles.join('・')})</span>` : ''}
               <span class="text-slate-400">|</span>
               <span>${p.pitchCount}球種(B以上${p.pitchCountB})</span>
             </div>`;

        const statsRow = isF
          ? `ミ <b class="text-bay-dark">${p.meet}</b> / パ <b class="text-bay-dark">${p.power}</b> / 走 <b class="text-bay-dark">${p.speed}</b>`
          : `球 <b class="text-bay-dark">${p.velocity}</b> / 制 <b class="text-bay-dark">${p.control}</b> / ス <b class="text-bay-dark">${p.stamina}</b>`;

        return `
          <div class="bg-white rounded-2xl border ${p.locked ? 'border-bay-blue ring-1 ring-bay-blue/30' : 'border-slate-200'} p-3.5 shadow-xs flex flex-col justify-between gap-2.5">
            <div>
              <div class="flex items-start justify-between gap-2">
                <div class="min-w-0">
                  <div class="flex items-center gap-1.5 flex-wrap">
                    <span class="font-bold text-sm text-bay-dark truncate">${escapeHtml(p.name)}</span>
                    <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-100 text-slate-700">${lbLabel}</span>
                    <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-bay-light text-bay-blue">${p.series}</span>
                    ${p.isLatest ? '<span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-emerald-50 text-emerald-700">最新</span>' : ''}
                  </div>
                </div>
                <div class="text-right shrink-0">
                  <div class="text-sm font-extrabold text-bay-blue">${p.spirits}</div>
                  <div class="text-[10px] text-slate-400">特能${p.specialAbility}</div>
                </div>
              </div>

              <div class="mt-2 flex items-center justify-between text-xs text-slate-600">
                <div>${statsRow}</div>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-md ${types.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-slate-100 text-slate-700'}">${typeLabel}</span>
              </div>

              <div class="mt-1.5">${subInfo}</div>
            </div>

            <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
              <button onclick="toggleLock('${p.id}')"
                class="px-2.5 py-1 rounded-lg text-xs font-semibold transition ${p.locked ? 'bg-bay-blue text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
                ${p.locked ? '固定中' : '固定'}
              </button>
              <div class="flex items-center gap-1.5">
                <button onclick="openPlayerModal('${p.id}')"
                  class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition">
                  編集
                </button>
                <button onclick="deletePlayer('${p.id}')"
                  class="px-2.5 py-1 rounded-lg bg-red-50 hover:bg-red-100 text-red-600 text-xs font-semibold transition">
                  削除
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, s => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[s]));
    }

    // =========================================================================
    // Modal: Add / Edit Player
    // =========================================================================
    function openPlayerModal(editId = null) {
      const modal = document.getElementById('playerModal');
      const form = document.getElementById('playerForm');
      form.reset();
      document.getElementById('fId').value = '';

      if (editId) {
        const p = players.find(x => x.id === editId);
        if (!p) return;
        document.getElementById('modalTitle').textContent = '選手編集';
        document.getElementById('fId').value = p.id;
        setFormType(p.type);

        document.getElementById('fName').value = p.name;
        document.getElementById('fSpirits').value = p.spirits;
        document.getElementById('fLimitBreak').value = p.limitBreak;
        document.getElementById('fSpecialAbility').value = p.specialAbility;
        document.getElementById('fSeries').value = p.series;
        document.getElementById('fIsLatest').checked = !!p.isLatest;
        document.getElementById('fLocked').checked = !!p.locked;

        if (p.type === 'fielder') {
          document.getElementById('fMeet').value = p.meet;
          document.getElementById('fPower').value = p.power;
          document.getElementById('fSpeed').value = p.speed;
          document.getElementById('fBats').value = p.bats;
          document.getElementById('fMainPos').value = p.mainPos;
          document.getElementById('fMainPosRank').value = p.mainPosRank;
          DEF_POSITIONS.forEach(pos => {
            document.getElementById(`subPos_${pos}`).value = (p.subPos && p.subPos[pos]) || '';
          });
          document.getElementById('fCatch').value = p.catch;
          document.getElementById('fThrow').value = p.throw;
          document.getElementById('fArm').value = p.arm;
        } else {
          document.getElementById('pVelocity').value = p.velocity;
          document.getElementById('pControl').value = p.control;
          document.getElementById('pStamina').value = p.stamina;
          document.getElementById('pMainRole').value = p.mainRole;
          const subs = p.subRoles || [];
          document.getElementById('pSubSP').checked = subs.includes('先発');
          document.getElementById('pSubRP').checked = subs.includes('中継ぎ');
          document.getElementById('pSubCP').checked = subs.includes('抑え');
          document.getElementById('pPitchCount').value = p.pitchCount;
          document.getElementById('pPitchCountB').value = p.pitchCountB;
        }
      } else {
        document.getElementById('modalTitle').textContent = '選手登録';
        setFormType(currentBoxType);
        document.getElementById('fLimitBreak').value = '5';
        document.getElementById('fSpecialAbility').value = '15';
        document.getElementById('fIsLatest').checked = true;
        DEF_POSITIONS.forEach(pos => {
          document.getElementById(`subPos_${pos}`).value = '';
        });
      }

      updateLiveBadges();
      modal.classList.remove('hidden');
    }

    function closePlayerModal() {
      document.getElementById('playerModal').classList.add('hidden');
    }

    function setFormType(type) {
      currentFormType = type;
      document.getElementById('fielderFields').classList.toggle('hidden', type !== 'fielder');
      document.getElementById('pitcherFields').classList.toggle('hidden', type !== 'pitcher');

      const btnF = document.getElementById('formTypeFielder');
      const btnP = document.getElementById('formTypePitcher');
      if (type === 'fielder') {
        btnF.className = 'py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition bg-bay-blue text-white shadow-sm';
        btnP.className = 'py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition text-slate-600';
      } else {
        btnP.className = 'py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition bg-bay-blue text-white shadow-sm';
        btnF.className = 'py-1.5 rounded-lg font-semibold text-xs sm:text-sm transition text-slate-600';
      }
      updateLiveBadges();
    }

    function updateLiveBadges() {
      // Fielder type
      const m = Number(document.getElementById('fMeet').value) || 0;
      const pw = Number(document.getElementById('fPower').value) || 0;
      const sp = Number(document.getElementById('fSpeed').value) || 0;
      const fTypes = getFielderTypes({ meet: m, power: pw, speed: sp });
      const fBadge = document.getElementById('liveFielderTypeBadge');
      fBadge.textContent = formatTypeLabel(fTypes);
      fBadge.className = `text-[11px] font-bold px-2 py-0.5 rounded-md ${fTypes.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-bay-light text-bay-blue'}`;

      // Back stats ranks
      [['fCatch', 'badgeCatch'], ['fThrow', 'badgeThrow'], ['fArm', 'badgeArm']].forEach(([inId, bId]) => {
        const r = statToRank(document.getElementById(inId).value);
        const el = document.getElementById(bId);
        el.textContent = r;
        el.className = `text-[10px] font-bold px-1.5 rounded rank-${r}`;
      });

      // Pitcher type
      const vel = Number(document.getElementById('pVelocity').value) || 0;
      const con = Number(document.getElementById('pControl').value) || 0;
      const sta = Number(document.getElementById('pStamina').value) || 0;
      const pTypes = getPitcherTypes({ velocity: vel, control: con, stamina: sta });
      const pBadge = document.getElementById('livePitcherTypeBadge');
      pBadge.textContent = formatTypeLabel(pTypes);
      pBadge.className = `text-[11px] font-bold px-2 py-0.5 rounded-md ${pTypes.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-bay-light text-bay-blue'}`;
    }

    function savePlayer(e) {
      e.preventDefault();
      const id = document.getElementById('fId').value || ('p_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6));
      const base = {
        id,
        type: currentFormType,
        name: document.getElementById('fName').value.trim(),
        spirits: Number(document.getElementById('fSpirits').value) || 0,
        limitBreak: Number(document.getElementById('fLimitBreak').value),
        specialAbility: Math.min(15, Math.max(0, Number(document.getElementById('fSpecialAbility').value) || 0)),
        series: document.getElementById('fSeries').value,
        isLatest: document.getElementById('fIsLatest').checked,
        locked: document.getElementById('fLocked').checked,
      };

      let playerObj;
      if (currentFormType === 'fielder') {
        const subPos = {};
        DEF_POSITIONS.forEach(pos => {
          const val = document.getElementById(`subPos_${pos}`).value;
          if (val) subPos[pos] = val;
        });
        playerObj = {
          ...base,
          meet: Number(document.getElementById('fMeet').value) || 1,
          power: Number(document.getElementById('fPower').value) || 1,
          speed: Number(document.getElementById('fSpeed').value) || 1,
          bats: document.getElementById('fBats').value,
          mainPos: document.getElementById('fMainPos').value,
          mainPosRank: document.getElementById('fMainPosRank').value,
          subPos,
          catch: Number(document.getElementById('fCatch').value) || 1,
          throw: Number(document.getElementById('fThrow').value) || 1,
          arm: Number(document.getElementById('fArm').value) || 1,
        };
      } else {
        const subRoles = [];
        if (document.getElementById('pSubSP').checked) subRoles.push('先発');
        if (document.getElementById('pSubRP').checked) subRoles.push('中継ぎ');
        if (document.getElementById('pSubCP').checked) subRoles.push('抑え');
        playerObj = {
          ...base,
          velocity: Number(document.getElementById('pVelocity').value) || 1,
          control: Number(document.getElementById('pControl').value) || 1,
          stamina: Number(document.getElementById('pStamina').value) || 1,
          mainRole: document.getElementById('pMainRole').value,
          subRoles,
          pitchCount: Number(document.getElementById('pPitchCount').value) || 1,
          pitchCountB: Number(document.getElementById('pPitchCountB').value) || 0,
        };
      }

      const idx = players.findIndex(x => x.id === id);
      if (idx >= 0) {
        players[idx] = playerObj;
        showToast('選手を更新しました');
      } else {
        players.push(playerObj);
        showToast('選手を登録しました');
      }

      savePlayersToStorage();
      currentBoxType = currentFormType;
      switchBoxType(currentBoxType);
      updateOrderRegCounts();
      closePlayerModal();
    }

    function deletePlayer(id) {
      players = players.filter(p => p.id !== id);
      savePlayersToStorage();
      renderBox();
      updateOrderRegCounts();
      showToast('選手を削除しました');
    }

    function toggleLock(id) {
      const p = players.find(x => x.id === id);
      if (!p) return;
      p.locked = !p.locked;
      savePlayersToStorage();
      renderBox();
    }

    // =========================================================================
    // JSON Export / Import
    // =========================================================================
    function exportJSON() {
      const blob = new Blob([JSON.stringify(players, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `bayorder_box_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('JSONを出力しました');
    }

    function importJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const data = JSON.parse(ev.target.result);
          if (!Array.isArray(data)) throw new Error('Invalid format');
          players = data.map(normalizePlayer);
          savePlayersToStorage();
          renderBox();
          updateOrderRegCounts();
          showToast(`${players.length}名のデータを読み込みました`);
        } catch (err) {
          showToast('JSONの読み込みに失敗しました');
        }
        e.target.value = '';
      };
      reader.readAsText(file);
    }

    // =========================================================================
    // Ability & Position Eligibility Engine
    // =========================================================================
    function getFielderMainAbility(p) {
      return (p.meet || 0) + (p.power || 0) + (p.speed || 0);
    }

    function getFielderAbilityScore(p) {
      const mainSum = getFielderMainAbility(p);
      const backBonus = ((p.catch || 0) + (p.throw || 0) + (p.arm || 0)) * 0.15;
      return mainSum + backBonus;
    }

    function getPitcherMainAbility(p) {
      return (p.velocity || 0) + (p.control || 0) + (p.stamina || 0);
    }

    function getFielderPosRank(p, pos) {
      if (p.mainPos === pos) return p.mainPosRank || 'B';
      if (p.subPos && p.subPos[pos]) return p.subPos[pos];
      return null;
    }

    function canPitcherPlayRole(p, role) {
      if (p.mainRole === role) return true;
      if (p.subRoles && p.subRoles.includes(role)) return true;
      return false;
    }

    /**
     * 選出された野手（最大13名）からスタメン9名・ベンチ4名を割り当てる。
     * ポジション適性と守備系コンボを優先しつつ、能力値合計が高い選手をスタメン9名に優先配置する。
     */
    function assignFielders(selectedFielders) {
      const n = selectedFielders.length;
      if (n === 0) return { starters: {}, bench: [], unfilledDef: 8, unfitCount: 0 };

      const posOrder = [...DEF_POSITIONS].sort((a, b) => {
        const ca = selectedFielders.filter(p => getFielderPosRank(p, a) !== null).length;
        const cb = selectedFielders.filter(p => getFielderPosRank(p, b) !== null).length;
        return ca - cb;
      });

      let bestAssignment = null;
      let bestScore = -1e9;
      const used = new Array(n).fill(false);
      const current = {};

      let nodes = 0;
      const MAX_NODES = 800;

      function dfs(idx, filledCount, defScore) {
        if (++nodes > MAX_NODES) return;
        if (idx === posOrder.length) {
          const score = filledCount * 50000 + defScore;
          if (score > bestScore) {
            bestScore = score;
            bestAssignment = { ...current };
          }
          return;
        }
        const rem = posOrder.length - idx;
        if ((filledCount + rem) * 50000 + defScore + rem * 1200 <= bestScore) return;

        const pos = posOrder[idx];
        const isCenter = (pos === 'C' || pos === '2B' || pos === 'SS' || pos === 'CF');
        const cands = [];
        for (let i = 0; i < n; i++) {
          if (used[i]) continue;
          const p = selectedFielders[i];
          const rank = getFielderPosRank(p, pos);
          if (rank) {
            // 能力値優先 + 守備コンボ重視
            let s = getFielderAbilityScore(p) * 3 + RANK_VALUE[rank] * 12;
            if (isCenter && RANK_VALUE[rank] >= RANK_VALUE['B']) s += 140;
            if (p.catch >= 70) s += 25;
            if (p.arm >= 70) s += 25;
            if (p.throw >= 70) s += 15;
            cands.push({ i, s });
          }
        }
        cands.sort((a, b) => b.s - a.s);

        for (const c of cands) {
          used[c.i] = true;
          current[pos] = selectedFielders[c.i];
          dfs(idx + 1, filledCount + 1, defScore + c.s);
          delete current[pos];
          used[c.i] = false;
        }
        if (cands.length === 0) {
          dfs(idx + 1, filledCount, defScore);
        }
      }

      dfs(0, 0, 0);
      const starters = bestAssignment || {};
      const assignedIds = new Set(Object.values(starters).map(p => p.id));
      const remaining = selectedFielders.filter(p => !assignedIds.has(p.id));

      // 能力値が高い順に並べ、未配置の守備位置があればやむを得ず不適性配置（ペナルティ対象）
      remaining.sort((a, b) => getFielderAbilityScore(b) - getFielderAbilityScore(a));
      let unfitCount = 0;
      DEF_POSITIONS.forEach(pos => {
        if (!starters[pos] && remaining.length > 0) {
          starters[pos] = remaining.shift();
          unfitCount++;
        }
      });

      // DHは残りのうち能力値合計が最も高い選手を優先（打席コンボが僅差なら加点）
      if (remaining.length > 0) {
        const curStarters = Object.values(starters);
        const rightCount = curStarters.filter(p => p.bats === '右').length;
        const leftCount = curStarters.filter(p => p.bats === '左').length;
        remaining.sort((a, b) => {
          const scoreP = p => {
            let sc = getFielderAbilityScore(p) * 4;
            if (p.catch >= 70) sc += 20;
            if (p.arm >= 70) sc += 20;
            if (rightCount < 4 && p.bats === '右') sc += 30;
            if (leftCount < 4 && p.bats === '左') sc += 30;
            return sc;
          };
          return scoreP(b) - scoreP(a);
        });
        starters['DH'] = remaining.shift();
      }

      const unfilledDef = DEF_POSITIONS.filter(pos => !starters[pos]).length;
      return { starters, bench: remaining, unfilledDef, unfitCount };
    }

    /**
     * 選出された投手（最大11名）から先発5・中継ぎ4・抑え1・ベンチ1を割り当てる。
     * 適性を満たしつつ、能力値合計（球威＋制球＋スタミナ）が高い10名を登板枠へ優先配置する。
     */
    function assignPitchers(selectedPitchers) {
      const slots = ['抑え', '中継ぎ', '中継ぎ', '中継ぎ', '中継ぎ', '先発', '先発', '先発', '先発', '先発'];
      const n = selectedPitchers.length;
      if (n === 0) return { sp: [], rp: [], cp: [], bench: [], unfilledRoles: 10, unfitCount: 0 };

      const used = new Array(n).fill(false);
      let bestRes = null;
      let bestScore = -1e9;
      let nodes = 0;
      const MAX_NODES = 700;
      const assigned = new Array(slots.length).fill(null);

      function dfs(slotIdx, filled, abilScore) {
        if (++nodes > MAX_NODES) return;
        if (slotIdx === slots.length) {
          const score = filled * 50000 + abilScore;
          if (score > bestScore) {
            bestScore = score;
            bestRes = [...assigned];
          }
          return;
        }
        const rem = slots.length - slotIdx;
        if ((filled + rem) * 50000 + abilScore + rem * 400 <= bestScore) return;

        const role = slots[slotIdx];
        const cands = [];
        for (let i = 0; i < n; i++) {
          if (!used[i] && canPitcherPlayRole(selectedPitchers[i], role)) {
            const p = selectedPitchers[i];
            const s = getPitcherMainAbility(p) + (p.mainRole === role ? 15 : 0);
            cands.push({ i, s });
          }
        }
        cands.sort((a, b) => b.s - a.s);

        let foundAny = false;
        for (const c of cands) {
          foundAny = true;
          used[c.i] = true;
          assigned[slotIdx] = selectedPitchers[c.i];
          dfs(slotIdx + 1, filled + 1, abilScore + c.s);
          assigned[slotIdx] = null;
          used[c.i] = false;
        }
        if (!foundAny) {
          dfs(slotIdx + 1, filled, abilScore);
        }
      }

      dfs(0, 0, 0);
      const res = bestRes || new Array(slots.length).fill(null);
      const sp = [], rp = [], cp = [];
      const usedIds = new Set();
      res.forEach((p, idx) => {
        if (!p) return;
        usedIds.add(p.id);
        if (slots[idx] === '先発') sp.push(p);
        else if (slots[idx] === '中継ぎ') rp.push(p);
        else if (slots[idx] === '抑え') cp.push(p);
      });

      const remaining = selectedPitchers
        .filter(p => !usedIds.has(p.id))
        .sort((a, b) => getPitcherMainAbility(b) - getPitcherMainAbility(a));

      // 適性枠が埋まらなかった場合、残りから能力値上位を不適性配置（ペナルティ対象）
      let unfitCount = 0;
      while (sp.length < 5 && remaining.length > 0) { sp.push(remaining.shift()); unfitCount++; }
      while (rp.length < 4 && remaining.length > 0) { rp.push(remaining.shift()); unfitCount++; }
      while (cp.length < 1 && remaining.length > 0) { cp.push(remaining.shift()); unfitCount++; }

      // 各枠内も能力値順に整列
      sp.sort((a, b) => getPitcherMainAbility(b) - getPitcherMainAbility(a));
      rp.sort((a, b) => getPitcherMainAbility(b) - getPitcherMainAbility(a));

      const unfilledRoles = 10 - (sp.length + rp.length + cp.length);
      return { sp, rp, cp, bench: remaining, unfilledRoles, unfitCount };
    }

    // =========================================================================
    // Combo Evaluation Engine
    // =========================================================================
    function comboValueByStar(star, avgSpirits) {
      const rates = { 5: 0.25, 4: 0.20, 3: 0.15, 2: 0.10, 1: 0.05 };
      return Math.round((avgSpirits || 4000) * (rates[star] || 0.1));
    }

    function evaluateOrder(fielders, pitchers) {
      const fAssign = assignFielders(fielders);
      const pAssign = assignPitchers(pitchers);
      const all = [...fielders, ...pitchers];
      const totalPlayers = all.length;

      // ポジション不適性配置によるスピリッツ低下ペナルティ（1箇所あたり概算 -400）
      const unfitPenaltySpirits = (fAssign.unfitCount + pAssign.unfitCount) * 400;
      const rawBaseSpirits = all.reduce((s, p) => s + p.spirits, 0);
      const baseSpirits = Math.max(0, rawBaseSpirits - unfitPenaltySpirits);
      const avgSpirits = totalPlayers > 0 ? baseSpirits / totalPlayers : 4000;

      const activated = [];
      const nearMiss = [];

      const addCombo = (name, star, desc) => {
        const val = comboValueByStar(star, avgSpirits);
        activated.push({ name, star, val, desc });
        return val;
      };

      const addNear = (name, star, gapText, replacedStar = 0) => {
        const gainMax = comboValueByStar(star, avgSpirits) - (replacedStar ? comboValueByStar(replacedStar, avgSpirits) : 0);
        const gainExp = Math.round(gainMax * COMBO_FACTOR);
        nearMiss.push({ name, star, gapText, gainExp });
      };

      // 1. チーム・育成系
      if (totalPlayers === 24) {
        addCombo('極DeNA魂', 5, 'DeNA選手24名');
        addCombo('極セ・リーグ魂', 4, 'セ・リーグ選手24名');
      } else if (totalPlayers >= 22) {
        addNear('極DeNA魂', 5, `あと${24 - totalPlayers}名`);
        addNear('極セ・リーグ魂', 4, `あと${24 - totalPlayers}名`);
      }

      if (totalPlayers > 0) {
        addCombo('修練の証明', 3, '特訓Lv10固定');
      }

      // 特能合計
      const totalSA = all.reduce((s, p) => s + (p.specialAbility || 0), 0);
      if (totalSA >= 360) {
        addCombo('類まれなる才能の団結', 4, `特能合計 ${totalSA}`);
      } else if (totalSA >= 240) {
        addCombo('才能の開花', 3, `特能合計 ${totalSA}`);
        if (totalSA >= 330) addNear('類まれなる才能の団結', 4, `特能あと${360 - totalSA}`, 3);
      } else if (totalSA >= 210) {
        addNear('才能の開花', 3, `特能あと${240 - totalSA}`);
      }

      // 最新年度
      const latestCount = all.filter(p => p.isLatest).length;
      if (latestCount >= 20) {
        addCombo('勝利への極結束', 4, `最新年度 ${latestCount}名`);
      } else if (latestCount >= 12) {
        addCombo('勝利への結束', 3, `最新年度 ${latestCount}名`);
        if (latestCount >= 18) addNear('勝利への極結束', 4, `あと${20 - latestCount}名`, 3);
      } else if (latestCount >= 10) {
        addNear('勝利への結束', 3, `あと${12 - latestCount}名`);
      }

      // 2. 野手型 (同値は該当型すべてカウント)
      const fMeetT = fielders.filter(p => getFielderTypes(p).includes('ミ')).length;
      const fPowerT = fielders.filter(p => getFielderTypes(p).includes('パ')).length;
      const fSpeedT = fielders.filter(p => getFielderTypes(p).includes('走')).length;

      const evalTypeCombo = (count, highName, lowName, label) => {
        if (count >= 8) {
          addCombo(highName, 4, `${label} ${count}名`);
        } else if (count >= 6) {
          addCombo(lowName, 3, `${label} ${count}名`);
          addNear(highName, 4, `あと${8 - count}名`, 3);
        } else if (count >= 4) {
          addNear(lowName, 3, `あと${6 - count}名`);
        }
      };

      evalTypeCombo(fMeetT, '超周到精密', '周到精密', 'ミート型');
      evalTypeCombo(fPowerT, '超大胆不敵', '大胆不敵', 'パワー型');
      evalTypeCombo(fSpeedT, '超疾風迅雷', '疾風迅雷', '走力型');

      // 3. 投手型
      const pVelT = pitchers.filter(p => getPitcherTypes(p).includes('球')).length;
      const pConT = pitchers.filter(p => getPitcherTypes(p).includes('制')).length;
      const pStaT = pitchers.filter(p => getPitcherTypes(p).includes('ス')).length;

      evalTypeCombo(pVelT, '超力戦奮投', '力戦奮投', '球威型');
      evalTypeCombo(pConT, '超正確無比', '正確無比', '制球型');
      evalTypeCombo(pStaT, '超堅忍不抜', '堅忍不抜', 'スタミナ型');

      // 4. 能力A (80以上が8名)
      const evalStatA = (count, name, label) => {
        if (count >= 8) addCombo(name, 4, `${label}A ${count}名`);
        else if (count >= 6) addNear(name, 4, `あと${8 - count}名`);
      };
      evalStatA(fielders.filter(p => p.meet >= 80).length, '超安打製造機', 'ミート');
      evalStatA(fielders.filter(p => p.power >= 80).length, '超重量打線', 'パワー');
      evalStatA(fielders.filter(p => p.speed >= 80).length, '超スピードスター', '走力');
      evalStatA(pitchers.filter(p => p.velocity >= 80).length, '超豪腕投手陣', '球威');
      evalStatA(pitchers.filter(p => p.control >= 80).length, '超精密スナイパーズ', '制球');
      evalStatA(pitchers.filter(p => p.stamina >= 80).length, '超鉄腕投手陣', 'スタミナ');

      // 5. 投手球種 (超変幻自在: 平均6球種以上かつB以上合計15以上)
      if (pitchers.length > 0) {
        const sumPitch = pitchers.reduce((s, p) => s + (p.pitchCount || 0), 0);
        const avgPitch = sumPitch / pitchers.length;
        const sumPitchB = pitchers.reduce((s, p) => s + (p.pitchCountB || 0), 0);
        if (avgPitch >= 6 && sumPitchB >= 15) {
          addCombo('超変幻自在', 4, `平均${avgPitch.toFixed(1)}球種・B以上${sumPitchB}`);
        } else if (avgPitch >= 5.5 && sumPitchB >= 12) {
          const gaps = [];
          if (avgPitch < 6) gaps.push(`総球種あと${Math.ceil(6 * pitchers.length - sumPitch)}`);
          if (sumPitchB < 15) gaps.push(`B以上あと${15 - sumPitchB}`);
          addNear('超変幻自在', 4, gaps.join(' / '));
        }
      // 7. 打席構成・枠系 (スタメン9人の打席構成で成立可否を判定)
      const rightBat = starterList.filter(p => p.bats === '右').length;
      const leftBat = starterList.filter(p => p.bats === '左').length;
      const switchBat = starterList.filter(p => p.bats === '両').length;

      if (starterList.length === 9) {
        // ジグザグ打線：右と左の差が両打ち込みで1以内
        if (Math.abs(rightBat - leftBat) <= switchBat + 1) {
          addCombo('ジグザグ打線', 2, `右${rightBat}・左${leftBat}・両${switchBat}`);
        } else if (Math.abs(rightBat - leftBat) <= switchBat + 3) {
          addNear('ジグザグ打線', 2, `左右バランスあと1名調整`);
        }
        // オール右打線 / オール左打線
        if (leftBat === 0) {
          addCombo('オール右打線', 2, `右${rightBat}・両${switchBat}`);
        } else if (leftBat === 1) {
          addNear('オール右打線', 2, '左打者あと1名変更');
        }
        if (rightBat === 0) {
          addCombo('オール左打線', 2, `左${leftBat}・両${switchBat}`);
        } else if (rightBat === 1) {
          addNear('オール左打線', 2, '右打者あと1名変更');
        }
      }

      const evalSeries = (seriesList, comboName, label) => {
        const cnt = all.filter(p => seriesList.includes(p.series)).length;
        if (cnt >= 6) addCombo(comboName, 3, `${label} ${cnt}名`);
        else if (cnt >= 4) addNear(comboName, 3, `あと${6 - cnt}名`);
      };
      evalSeries(['アニバ'], 'オートグラフ', 'アニバ');
      evalSeries(['EX'], '熱狂の渦', 'EX');
      evalSeries(['セレクション'], '選ばれし者の輝き', 'セレクション');
      evalSeries(['OB', 'TS'], 'レジェンドの集い', 'OB/TS');

      const maxCombo = activated.reduce((s, c) => s + c.val, 0);
      const effectiveCombo = Math.round(maxCombo * COMBO_FACTOR);
      const expectedSpirits = baseSpirits + effectiveCombo;

      // 能力値集計（第2優先：同スピ時のタイブレーク＆スタメン/登板枠の能力値評価）
      const totalAbility = fielders.reduce((s, p) => s + getFielderMainAbility(p), 0)
        + pitchers.reduce((s, p) => s + getPitcherMainAbility(p), 0);
      const activePitchers = [...pAssign.sp, ...pAssign.rp, ...pAssign.cp];
      const activeAbilitySum = starterList.reduce((s, p) => s + getFielderMainAbility(p), 0)
        + activePitchers.reduce((s, p) => s + getPitcherMainAbility(p), 0);
      const activeCount = starterList.length + activePitchers.length;
      const avgActiveAbility = activeCount > 0 ? (activeAbilitySum / activeCount) : 0;

      // 未充足枠ペナルティ（枠自体が空の場合のみ）
      const unfilledPenalty = (fAssign.unfilledDef + pAssign.unfilledRoles) * 1500;
      // 期待値スピリッツを絶対第1優先、同点時は能力値合計（特にスタメン・登板枠）を第2優先
      const objectiveScore = (expectedSpirits - unfilledPenalty) * 100000 + activeAbilitySum * 10 + totalAbility;

      return {
        expectedSpirits,
        objectiveScore,
        baseSpirits,
        unfitPenaltySpirits,
        maxCombo,
        effectiveCombo,
        totalAbility,
        avgActiveAbility,
        activated: activated.sort((a, b) => b.val - a.val),
        nearMiss: nearMiss.sort((a, b) => b.gainExp - a.gainExp),
        fAssign,
        pAssign,
        fielders,
        pitchers
      };
    }

    // =========================================================================
    // Multi-Start + Local Search Optimizer
    // =========================================================================
    function buildInitialRoster(allF, allP, scoreF, scoreP) {
      const usedNames = new Set();
      const selF = [];
      const selP = [];

      // 1. Add locked players first
      allF.filter(p => p.locked).sort((a, b) => scoreF(b) - scoreF(a)).forEach(p => {
        if (selF.length < 13 && !usedNames.has(p.name)) {
          selF.push(p);
          usedNames.add(p.name);
        }
      });
      allP.filter(p => p.locked).sort((a, b) => scoreP(b) - scoreP(a)).forEach(p => {
        if (selP.length < 11 && !usedNames.has(p.name)) {
          selP.push(p);
          usedNames.add(p.name);
        }
      });

      // 2. Fill remaining fielders
      const remF = allF.filter(p => !p.locked).sort((a, b) => scoreF(b) - scoreF(a));
      for (const p of remF) {
        if (selF.length >= 13) break;
        if (usedNames.has(p.name)) continue;
        selF.push(p);
        usedNames.add(p.name);
      }

      // 3. Fill remaining pitchers
      const remP = allP.filter(p => !p.locked).sort((a, b) => scoreP(b) - scoreP(a));
      for (const p of remP) {
        if (selP.length >= 11) break;
        if (usedNames.has(p.name)) continue;
        selP.push(p);
        usedNames.add(p.name);
      }

      return { selF, selP };
    }

    function localSearch(initF, initP, allF, allP) {
      let curF = [...initF];
      let curP = [...initP];
      let curEval = evaluateOrder(curF, curP);

      let improved = true;
      let iter = 0;
      const MAX_ITER = 12;

      while (improved && iter < MAX_ITER) {
        improved = false;
        iter++;

        const inRosterIds = new Set([...curF, ...curP].map(p => p.id));
        const inRosterNames = new Set([...curF, ...curP].map(p => p.name));

        // Try swapping fielders
        const unusedF = allF.filter(p => !inRosterIds.has(p.id));
        for (let i = 0; i < curF.length; i++) {
          if (curF[i].locked) continue;
          const outP = curF[i];
          for (const inP of unusedF) {
            if (inP.name !== outP.name && inRosterNames.has(inP.name)) continue;
            curF[i] = inP;
            const nextEval = evaluateOrder(curF, curP);
            if (nextEval.objectiveScore > curEval.objectiveScore) {
              curEval = nextEval;
              improved = true;
              break;
            } else {
              curF[i] = outP;
            }
          }
          if (improved) break;
        }
        if (improved) continue;

        // Try swapping pitchers
        const unusedP = allP.filter(p => !inRosterIds.has(p.id));
        for (let i = 0; i < curP.length; i++) {
          if (curP[i].locked) continue;
          const outP = curP[i];
          for (const inP of unusedP) {
            if (inP.name !== outP.name && inRosterNames.has(inP.name)) continue;
            curP[i] = inP;
            const nextEval = evaluateOrder(curF, curP);
            if (nextEval.objectiveScore > curEval.objectiveScore) {
              curEval = nextEval;
              improved = true;
              break;
            } else {
              curP[i] = outP;
            }
          }
          if (improved) break;
        }
      }

      return curEval;
    }

    function runOptimization() {
      if (players.length === 0) {
        showToast('先に選手BOXへ選手を登録してください');
        return;
      }

      const allF = players.filter(p => p.type === 'fielder');
      const allP = players.filter(p => p.type === 'pitcher');

      const strategies = [
        {
          name: 'スピリッツ順',
          f: p => p.spirits,
          p: p => p.spirits
        },
        {
          name: 'ミート型優先',
          f: p => p.spirits + (getFielderTypes(p).includes('ミ') ? 450 : 0) + (p.meet >= 80 ? 200 : 0),
          p: p => p.spirits
        },
        {
          name: 'パワー型優先',
          f: p => p.spirits + (getFielderTypes(p).includes('パ') ? 450 : 0) + (p.power >= 80 ? 200 : 0),
          p: p => p.spirits
        },
        {
          name: '走力型優先',
          f: p => p.spirits + (getFielderTypes(p).includes('走') ? 450 : 0) + (p.speed >= 80 ? 200 : 0),
          p: p => p.spirits
        },
        {
          name: '球威型優先',
          f: p => p.spirits,
          p: p => p.spirits + (getPitcherTypes(p).includes('球') ? 450 : 0) + (p.velocity >= 80 ? 200 : 0)
        },
        {
          name: '制球型優先',
          f: p => p.spirits,
          p: p => p.spirits + (getPitcherTypes(p).includes('制') ? 450 : 0) + (p.control >= 80 ? 200 : 0)
        },
        {
          name: 'スタミナ型優先',
          f: p => p.spirits,
          p: p => p.spirits + (getPitcherTypes(p).includes('ス') ? 450 : 0) + (p.stamina >= 80 ? 200 : 0)
        },
        {
          name: '能力値重視',
          f: p => p.spirits + getFielderMainAbility(p) * 3,
          p: p => p.spirits + getPitcherMainAbility(p) * 3
        }
      ];

      let bestResult = null;
      for (const st of strategies) {
        const { selF, selP } = buildInitialRoster(allF, allP, st.f, st.p);
        const res = localSearch(selF, selP, allF, allP);
        if (!bestResult || res.objectiveScore > bestResult.objectiveScore) {
          bestResult = res;
        }
      }

      renderOrderResult(bestResult);
      showToast('最強オーダーを算出しました');
    }

    // =========================================================================
    // Render Optimization Result
    // =========================================================================
    function renderOrderResult(res) {
      document.getElementById('orderEmptyState').classList.add('hidden');
      document.getElementById('orderResultContainer').classList.remove('hidden');

      document.getElementById('resExpectedSpirits').textContent = res.expectedSpirits.toLocaleString();
      document.getElementById('resBaseSpirits').textContent = res.baseSpirits.toLocaleString();
      document.getElementById('resMaxCombo').textContent = `+${res.maxCombo.toLocaleString()}`;
      document.getElementById('resEffectiveCombo').textContent = `+${res.effectiveCombo.toLocaleString()}`;
      document.getElementById('resAvgAbility').textContent = res.avgActiveAbility.toFixed(1);
      const unfitNote = res.unfitPenaltySpirits > 0 ? ` / 不適性-${res.unfitPenaltySpirits}` : '';
      document.getElementById('resPlayerCountNote').textContent = `${res.fielders.length + res.pitchers.length}名構成（野手${res.fielders.length}・投手${res.pitchers.length}${unfitNote}）`;

      // Fielder Table
      document.getElementById('resFielderCount').textContent = `${res.fielders.length}/13`;
      const fRows = [];
      [...DEF_POSITIONS, 'DH'].forEach(pos => {
        const p = res.fAssign.starters[pos];
        if (p) {
          const rank = pos === 'DH' ? '-' : (getFielderPosRank(p, pos) || '無');
          fRows.push(renderFielderRow(pos, p, rank, false));
        } else {
          fRows.push(`<tr class="text-slate-300"><td class="px-2.5 py-2 font-bold">${pos}</td><td colspan="5" class="px-2.5 py-2 text-xs">未配置</td></tr>`);
        }
      });
      res.fAssign.bench.forEach((p, idx) => {
        fRows.push(renderFielderRow(`控${idx + 1}`, p, '-', true));
      });
      document.getElementById('resFielderTbody').innerHTML = fRows.join('');

      // Pitcher Table
      document.getElementById('resPitcherCount').textContent = `${res.pitchers.length}/11`;
      const pRows = [];
      for (let i = 0; i < 5; i++) {
        pRows.push(res.pAssign.sp[i] ? renderPitcherRow(`先${i + 1}`, res.pAssign.sp[i], false) : emptyPitcherRow(`先${i + 1}`));
      }
      for (let i = 0; i < 4; i++) {
        pRows.push(res.pAssign.rp[i] ? renderPitcherRow(`中${i + 1}`, res.pAssign.rp[i], false) : emptyPitcherRow(`中${i + 1}`));
      }
      pRows.push(res.pAssign.cp[0] ? renderPitcherRow('抑え', res.pAssign.cp[0], false) : emptyPitcherRow('抑え'));
      res.pAssign.bench.forEach((p, idx) => {
        pRows.push(renderPitcherRow(`控${idx + 1}`, p, true));
      });
      document.getElementById('resPitcherTbody').innerHTML = pRows.join('');

      // Activated Combos
      document.getElementById('resComboCount').textContent = `${res.activated.length}件`;
      document.getElementById('resActivatedCombos').innerHTML = res.activated.length === 0
        ? '<div class="p-4 text-xs text-slate-400 text-center">発動コンボはありません</div>'
        : res.activated.map(c => `
            <div class="px-4 py-2.5 flex items-center justify-between gap-2 text-xs sm:text-sm">
              <div>
                <div class="font-bold text-bay-dark flex items-center gap-1.5">
                  <span class="text-amber-500 text-xs">${'★'.repeat(c.star)}</span>
                  <span>${c.name}</span>
                </div>
                <div class="text-[11px] text-slate-500">${c.desc}</div>
              </div>
              <div class="text-right shrink-0">
                <div class="font-bold text-bay-blue">+${c.val.toLocaleString()}</div>
                <div class="text-[10px] text-slate-400">実効 +${Math.round(c.val * COMBO_FACTOR).toLocaleString()}</div>
              </div>
            </div>
          `).join('');

      // Near-Miss Combos
      document.getElementById('resNearComboCount').textContent = `${res.nearMiss.length}件`;
      document.getElementById('resNearCombos').innerHTML = res.nearMiss.length === 0
        ? '<div class="p-4 text-xs text-slate-400 text-center">該当する惜しいコンボはありません</div>'
        : res.nearMiss.map(c => `
            <div class="px-4 py-2.5 flex items-center justify-between gap-2 text-xs sm:text-sm">
              <div>
                <div class="font-bold text-slate-700 flex items-center gap-1.5">
                  <span class="text-amber-400 text-xs">${'★'.repeat(c.star)}</span>
                  <span>${c.name}</span>
                </div>
                <div class="text-[11px] text-amber-700 font-medium">${c.gapText}で発動</div>
              </div>
              <div class="text-right shrink-0">
                <div class="font-bold text-emerald-700">期待値 +${c.gainExp.toLocaleString()}</div>
                <div class="text-[10px] text-slate-400">見込み</div>
              </div>
            </div>
          `).join('');
    }

    function renderFielderRow(slot, p, rank, isBench) {
      const types = getFielderTypes(p);
      const abilSum = getFielderMainAbility(p);
      const lbLabel = LB_LABELS[p.limitBreak] ?? '極';
      const rankBadge = rank === '-' ? '' : (rank === '無'
        ? `<span class="ml-1 px-1 rounded text-[10px] bg-red-100 text-red-700 font-bold">無</span>`
        : `<span class="ml-1 px-1 rounded text-[10px] rank-${rank}">${rank}</span>`);
      return `
        <tr class="${isBench ? 'bg-slate-50/70 text-slate-500' : ''}">
          <td class="px-2.5 py-2 font-bold text-bay-blue whitespace-nowrap">
            ${slot}${rankBadge}
          </td>
          <td class="px-2.5 py-2 font-semibold text-bay-dark">
            <div class="flex items-center gap-1 flex-wrap">
              <span>${escapeHtml(p.name)}</span>
              <span class="text-[10px] font-bold px-1 rounded bg-slate-100 text-slate-600">${lbLabel}</span>
              ${p.locked ? '<span class="text-[10px] text-bay-blue">●</span>' : ''}
            </div>
          </td>
          <td class="px-2 py-2 text-right font-bold text-slate-700">${p.spirits}</td>
          <td class="px-2 py-2 text-center text-xs text-slate-600 whitespace-nowrap">${p.meet}/${p.power}/${p.speed}</td>
          <td class="px-2 py-2 text-right font-bold text-emerald-700">${abilSum}</td>
          <td class="px-2 py-2 text-center">
            <span class="text-[10px] font-bold px-1.5 py-0.5 rounded whitespace-nowrap ${types.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-slate-100 text-slate-700'}">
              ${formatTypeLabel(types)}
            </span>
          </td>
        </tr>
      `;
    }

    function renderPitcherRow(slot, p, isBench) {
      const types = getPitcherTypes(p);
      const abilSum = getPitcherMainAbility(p);
      const lbLabel = LB_LABELS[p.limitBreak] ?? '極';
      return `
        <tr class="${isBench ? 'bg-slate-50/70 text-slate-500' : ''}">
          <td class="px-2.5 py-2 font-bold text-bay-blue whitespace-nowrap">${slot}</td>
          <td class="px-2.5 py-2 font-semibold text-bay-dark">
            <div class="flex items-center gap-1 flex-wrap">
              <span>${escapeHtml(p.name)}</span>
              <span class="text-[10px] font-bold px-1 rounded bg-slate-100 text-slate-600">${lbLabel}</span>
              ${p.locked ? '<span class="text-[10px] text-bay-blue">●</span>' : ''}
            </div>
          </td>
          <td class="px-2 py-2 text-right font-bold text-slate-700">${p.spirits}</td>
          <td class="px-2 py-2 text-center text-xs text-slate-600 whitespace-nowrap">${p.velocity}/${p.control}/${p.stamina}</td>
          <td class="px-2 py-2 text-right font-bold text-emerald-700">${abilSum}</td>
          <td class="px-2 py-2 text-center">
            <span class="text-[10px] font-bold px-1.5 py-0.5 rounded whitespace-nowrap ${types.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-slate-100 text-slate-700'}">
              ${formatTypeLabel(types)}
            </span>
          </td>
        </tr>
      `;
    }

    function emptyPitcherRow(slot) {
      return `<tr class="text-slate-300"><td class="px-2.5 py-2 font-bold">${slot}</td><td colspan="5" class="px-2.5 py-2 text-xs">未配置</td></tr>`;
    }

    function renderPitcherRow(slot, p, isBench) {
      const types = getPitcherTypes(p);
      return `
        <tr class="${isBench ? 'bg-slate-50/70' : ''}">
          <td class="px-3 py-2 font-bold text-bay-blue">${slot}</td>
          <td class="px-3 py-2 font-semibold text-bay-dark">
            ${escapeHtml(p.name)}
            ${p.locked ? '<span class="ml-1 text-[10px] text-bay-blue">●</span>' : ''}
          </td>
          <td class="px-2 py-2 text-right font-bold text-slate-700">${p.spirits}</td>
          <td class="px-2 py-2 text-center text-xs text-slate-600">${p.velocity}/${p.control}/${p.stamina}</td>
          <td class="px-2 py-2 text-center">
            <span class="text-[10px] font-bold px-1.5 py-0.5 rounded ${types.length > 1 ? 'bg-amber-100 text-amber-800' : 'bg-slate-100 text-slate-700'}">
              ${formatTypeLabel(types)}
            </span>
          </td>
        </tr>
      `;
    }

    function emptyPitcherRow(slot) {
      return `<tr class="text-slate-300"><td class="px-3 py-2 font-bold">${slot}</td><td colspan="4" class="px-3 py-2 text-xs">未配置</td></tr>`;
    }

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
