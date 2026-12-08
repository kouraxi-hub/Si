html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AIしりとり｜日英クロス知識ラリー</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100dvh;
      margin: 0;
      padding: 0;
      background-color: #e2e8f0;
      color: #0f172a;
      font-family: 'Noto Sans JP', sans-serif;
      overflow: hidden;
    }

    .font-num {
      font-family: 'Plus Jakarta Sans', 'Noto Sans JP', sans-serif;
    }

    /* 知的な方眼ノート風背景 */
    .paper-bg {
      background-color: #f8fafc;
      background-image:
        radial-gradient(#cbd5e1 0.85px, transparent 0.85px);
      background-size: 20px 20px;
    }

    @keyframes slideUpFade {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .animate-card-in {
      animation: slideUpFade 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes bounceDot {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }

    .dot-1 { animation: bounceDot 1.2s infinite ease-in-out; }
    .dot-2 { animation: bounceDot 1.2s infinite ease-in-out 0.2s; }
    .dot-3 { animation: bounceDot 1.2s infinite ease-in-out 0.4s; }

    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
  </style>
</head>
<body class="flex justify-center">

  <!-- モバイル基準メインコンテナ -->
  <div class="w-full max-w-[480px] h-[100dvh] paper-bg relative flex flex-col justify-between shadow-2xl border-x border-slate-200 overflow-hidden">

    <!-- =========================================================
         1. タイトル画面
    ========================================================= -->
    <section id="titleScreen" class="absolute inset-0 z-40 bg-slate-50 flex flex-col justify-between p-6 overflow-y-auto">
      <div class="pt-4 text-center">
        <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-teal-50 border border-teal-200 text-teal-700 text-xs font-bold tracking-wider mb-4">
          <span>🌐</span> JP ⇄ EN CROSS SHIRITORI
        </div>
        <h1 class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight leading-tight">
          AIしりとり
        </h1>
        <p class="text-sm text-slate-500 font-medium mt-2 leading-relaxed">
          日本語も英単語もOK！膨大な知識を持つAIと<br>日英クロスで限界まで言葉を繋ぐラリー
        </p>
      </div>

      <!-- ベストスコアカード -->
      <div class="my-4 bg-white rounded-3xl p-5 border border-slate-200/90 shadow-sm text-center">
        <div class="text-xs font-bold text-slate-400 tracking-widest uppercase mb-1">YOUR BEST RECORD</div>
        <div class="flex items-baseline justify-center gap-1.5">
          <span id="titleBestTurns" class="font-num text-5xl font-extrabold text-slate-900">0</span>
          <span class="text-base font-bold text-slate-600">ターン</span>
        </div>
        <p id="titleBestSubtitle" class="text-xs text-slate-400 mt-1.5">まだ記録がありません。最初の挑戦へ！</p>
      </div>

      <!-- ルール説明カード -->
      <div class="bg-slate-900 text-slate-100 rounded-2xl p-4 space-y-2.5 text-xs shadow-md">
        <div class="font-bold text-teal-300 flex items-center gap-1.5 text-sm">
          <span>📖</span> ルール＆特徴
        </div>
        <ul class="space-y-1.5 text-slate-300 leading-relaxed">
          <li class="flex items-start gap-2">
            <span class="text-teal-400 font-bold">•</span>
            <span><strong>日本語＆英単語どちらもOK！</strong>「花(Flower)」のように書けば末尾の <code class="text-teal-300 font-bold">R</code>（または「ら行」）から次に繋げられます。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-teal-400 font-bold">•</span>
            <span>日本語は末尾の<strong>ひらがな（または対応ローマ字頭文字）</strong>、英単語は<strong>最後のアルファベット（または対応する行のひらがな）</strong>で繋がります。</span>
          </li>
          <li class="flex items-start gap-2">
            <span class="text-amber-300 font-bold">•</span>
            <span>日本語の<strong>「ん」終わりは終了</strong>ですが、英単語の<strong>「N」終わり（Lion等）はセーフ</strong>で「N / な行」へ続きます！</span>
          </li>
        </ul>
      </div>

      <!-- スタートボタン -->
      <div class="pt-4 pb-2">
        <button onclick="startGame()" class="w-full py-4 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-[0.98] text-white font-black text-base tracking-wide shadow-lg shadow-slate-900/20 transition-all flex items-center justify-center gap-2">
          <span>しりとりを始める</span>
          <svg class="w-5 h-5 text-teal-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"></path></svg>
        </button>
      </div>
    </section>

    <!-- =========================================================
         2. プレイ画面：上部ヘッダー
    ========================================================= -->
    <header class="shrink-0 z-20 bg-white/95 backdrop-blur-md border-b border-slate-200 px-4 py-2.5 shadow-xs">
      <div class="flex items-center justify-between">
        <!-- 現在のターンカウンター -->
        <div class="flex items-center gap-3">
          <div class="bg-slate-900 text-white px-3.5 py-1.5 rounded-2xl flex items-baseline gap-1 shadow-xs">
            <span class="text-[10px] font-bold text-teal-300 mr-0.5">TURN</span>
            <span id="currentTurnDisplay" class="font-num text-2xl font-extrabold leading-none">1</span>
          </div>
          <div>
            <div class="text-[10px] font-bold text-slate-400">BEST RECORD</div>
            <div class="text-xs font-extrabold text-slate-700">
              <span id="headerBestTurns" class="font-num">0</span> ターン
            </div>
          </div>
        </div>

        <!-- ギブアップボタン -->
        <button onclick="openGiveUpModal()" class="text-xs font-bold text-slate-500 hover:text-rose-600 bg-slate-100 hover:bg-rose-50 px-3 py-2 rounded-xl border border-slate-200 transition active:scale-95">
          ギブアップ
      <!-- 次の頭文字ハイライトバー（日英デュアル表示） -->
      <div class="mt-2 bg-teal-50/90 border border-teal-200/80 rounded-xl px-3 py-2 flex items-center justify-between gap-2">
        <div class="flex flex-col min-w-0">
          <span class="text-[10px] font-bold text-teal-700">直前の言葉</span>
          <span id="lastWordSummary" class="text-xs font-black text-slate-800 truncate">しりとり（しりとり）</span>
        </div>
        <div class="flex items-center gap-1.5 shrink-0">
          <span class="text-[10px] font-bold text-teal-700">次は</span>
          <span id="nextJaBadge" class="px-2.5 h-8 rounded-lg bg-teal-600 text-white font-black text-sm flex items-center justify-center shadow-xs">
            り
          </span>
          <span class="text-[10px] font-bold text-teal-700">or</span>
          <span id="nextEnBadge" class="w-8 h-8 rounded-lg bg-indigo-600 text-white font-num font-extrabold text-base flex items-center justify-center shadow-xs">
            R
          </span>
        </div>
      </div>
    </header>

    <!-- =========================================================
         3. メインエリア：タイムライン履歴
    ========================================================= -->
    <main id="timelineContainer" class="flex-1 overflow-y-auto px-4 py-4 space-y-3 scroll-smooth">
      <!-- 動的に単語カードが追加されます -->
    </main>

    <!-- AI思考中インジケーター（タイムライン下部） -->
    <div id="aiThinkingBar" class="hidden shrink-0 px-4 py-2 bg-slate-100/90 border-t border-slate-200/80 flex items-center gap-2 text-xs font-bold text-slate-600">
      <div class="flex items-center gap-1 px-2 py-1 rounded-full bg-white border border-slate-200">
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-1"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-2"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-3"></span>
      </div>
      <span id="aiThinkingText">AIが膨大な知識から言葉を検索中...</span>
    </div>

    <!-- トースト通知 -->
    <div id="toastBanner" class="hidden fixed top-28 left-1/2 -translate-x-1/2 z-50 w-[90%] max-w-[420px] px-4 py-3 rounded-2xl shadow-xl text-xs font-bold text-center transition-all"></div>

    <!-- =========================================================
         4. 下部固定入力バー
    ========================================================= -->
    <footer class="shrink-0 z-20 bg-white border-t border-slate-200 p-3">
      <form id="wordForm" onsubmit="handleWordSubmit(event)" class="flex items-center gap-2">
        <div class="relative flex-1">
          <input
            type="text"
            id="wordInput"
            autocomplete="off"
            placeholder="「り」または「R」から始まる言葉..."
            class="w-full bg-slate-100 text-slate-900 placeholder-slate-400 font-bold text-base px-4 py-3 rounded-2xl border-2 border-transparent focus:border-teal-600 focus:bg-white focus:outline-none transition"
          />
        </div>
        <button
          type="submit"
          id="submitBtn"
          class="bg-teal-600 hover:bg-teal-500 active:scale-95 disabled:opacity-40 text-white font-black text-sm px-5 py-3.5 rounded-2xl shadow-sm transition shrink-0"
        >
          送信
        </button>
      </form>
    </footer>

    <!-- =========================================================
         5. ギブアップ確認モーダル
    ========================================================= -->
    <div id="giveUpModal" class="hidden absolute inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-5">
      <div class="bg-white rounded-3xl w-full max-w-xs p-6 text-center shadow-2xl border border-slate-100">
        <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-500 flex items-center justify-center mx-auto mb-3 text-xl">
          🏳️
        </div>
        <h3 class="font-black text-lg text-slate-900 mb-1.5">しりとりを終了しますか？</h3>
        <p class="text-xs text-slate-500 leading-relaxed mb-5">
          現在の到達ターン数で結果を確定し、シェア画面へ進みます。
        </p>
        <div class="flex gap-2.5">
          <button onclick="closeGiveUpModal()" class="flex-1 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 font-bold text-xs text-slate-700 transition">
            続ける
          </button>
          <button onclick="confirmGiveUp()" class="flex-1 py-3 rounded-xl bg-rose-600 hover:bg-rose-500 font-bold text-xs text-white transition">
            終了して結果を見る
          </button>
        </div>
      </div>
    </div>

    <!-- =========================================================
         6. リザルト（結果＆SNSポスト）画面
    ========================================================= -->
    <section id="resultScreen" class="hidden absolute inset-0 z-50 bg-slate-50 flex flex-col justify-between p-5 overflow-y-auto">
      <div class="space-y-4">
        <!-- ヘッダー＆NEW RECORDバッジ -->
        <div class="text-center pt-2">
          <div id="newRecordBadge" class="hidden inline-flex items-center gap-1 px-3 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-xs font-black mb-2 animate-bounce">
            👑 NEW RECORD! 自己ベスト更新
          </div>
          <div class="text-xs font-bold text-slate-400 tracking-wider">RESULT</div>
          <div class="mt-1 bg-white rounded-3xl p-5 border border-slate-200 shadow-sm">
            <p class="text-sm font-bold text-slate-600">AIしりとり</p>
            <div class="my-1 flex items-baseline justify-center gap-1">
              <span id="resultTurnCount" class="font-num text-6xl font-extrabold text-teal-600 tracking-tight">0</span>
              <span class="text-xl font-black text-slate-800">ターン</span>
            </div>
            <p class="text-sm font-bold text-slate-600">まで続きました！</p>

            <div class="mt-3 pt-3 border-t border-slate-100">
              <span id="endReasonBadge" class="inline-block px-3 py-1 rounded-lg bg-rose-50 text-rose-700 text-xs font-bold">
                終了理由
              </span>
            </div>
          </div>
        </div>

        <!-- SNSシェア＆コピーボタン -->
        <div class="space-y-2.5">
          <button onclick="shareToX()" class="w-full py-3.5 rounded-2xl bg-slate-950 hover:bg-slate-800 active:scale-[0.98] text-white font-black text-sm shadow-md transition flex items-center justify-center gap-2.5">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
            <span>X (Twitter) でポストする</span>
          </button>

          <button onclick="copyResultText()" class="w-full py-3 rounded-2xl bg-white hover:bg-slate-100 active:scale-[0.98] text-slate-800 border border-slate-300 font-bold text-xs transition flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
            <span>結果をクリップボードにコピー</span>
          </button>
        </div>

        <!-- 今回の単語ハイライト振り返り -->
        <div class="bg-white rounded-2xl p-4 border border-slate-200">
          <div class="flex items-center justify-between mb-2.5">
            <span class="text-xs font-black text-slate-700">繋がった言葉の軌跡</span>
            <span id="totalWordsCount" class="text-[11px] font-bold text-slate-400">全 0 語</span>
          </div>
          <div id="resultWordChips" class="flex flex-wrap gap-1.5 max-h-36 overflow-y-auto">
            <!-- 単語チップ一覧 -->
          </div>
        </div>
      </div>

      <!-- もう一度遊ぶボタン -->
      <div class="pt-4 pb-1 space-y-2">
        <button onclick="startGame()" class="w-full py-3.5 rounded-2xl bg-teal-600 hover:bg-teal-500 active:scale-[0.98] text-white font-black text-sm shadow-md transition">
          もう一度挑戦する
        </button>
        <button onclick="backToTitle()" class="w-full py-2.5 rounded-xl text-xs font-bold text-slate-500 hover:text-slate-800 transition">
          タイトル画面へ戻る
        </button>
      </div>
    </section>

  </div>

  <script>
    // ==========================================
    // Gemini API 設定 & リトライ処理
    // ==========================================
    const apiKey = ""; // 実行環境から自動注入されます
    const MODEL_NAME = "gemini-2.5-flash";

    async function callGeminiWithRetry(payload, maxRetries = 3) {
      const url = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL_NAME}:generateContent?key=${apiKey}`;
      let delay = 900;

      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
          const response = await fetch(url, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            throw new Error(`API HTTP Error: ${response.status}`);
          }

          const data = await response.json();
          const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!text) {
            throw new Error("Empty response from Gemini");
          }
          return JSON.parse(text);
        } catch (error) {
          if (attempt === maxRetries) {
            throw error;
          }
          await new Promise(res => setTimeout(res, delay));
          delay *= 2;
        }
      }
    }

    // ==========================================
    // ゲーム状態 & ローカルストレージ管理
    // ==========================================
    const STORAGE_KEY = "ai_shiritori_best_turns_v1";

    let state = {
      turn: 1, // プレイヤーの挑戦ターン数（1からスタート）
      completedTurns: 0, // 成功した往復ラリー数
      currentWord: "しりとり",
      currentSubtext: "しりとり / Shiritori",
      nextJaTarget: "り", // 例: "り" や "ら行"
      nextEnTarget: "R",  // 例: "R"
      usedWords: new Set(["しりとり"]),
      usedNormalizedKeys: new Set(["しりとり"]),
      history: [],
      isProcessing: false,
      isGameOver: false,
      endReason: "",
      lastPlayerWord: "",
      lastAiWord: "しりとり"
    };

    function getBestTurns() {
      try {
        const val = parseInt(localStorage.getItem(STORAGE_KEY) || "0", 10);
        return isNaN(val) ? 0 : val;
      } catch {
        return 0;
      }
    }

    function saveBestTurns(turns) {
      try {
        localStorage.setItem(STORAGE_KEY, String(turns));
      } catch {
        // ストレージ制限時は無視
      }
    }

    function refreshBestDisplays() {
      const best = getBestTurns();
      document.getElementById("titleBestTurns").textContent = best;
      document.getElementById("headerBestTurns").textContent = best;
      const sub = document.getElementById("titleBestSubtitle");
      if (best > 0) {
        sub.textContent = `これまでの最高到達記録：${best} ターン！`;
      } else {
        sub.textContent = "まだ記録がありません。最初の挑戦へ！";
      }
    }

    // ==========================================
    // ゲーム開始・画面遷移
    // ==========================================
    function startGame() {
      state = {
        turn: 1,
        completedTurns: 0,
        currentWord: "しりとり",
        currentSubtext: "しりとり / Shiritori",
        nextJaTarget: "り",
        nextEnTarget: "R",
        usedWords: new Set(["しりとり"]),
        usedNormalizedKeys: new Set(["しりとり"]),
        history: [
          {
            actor: "AI",
            turnLabel: "START",
            lang: "JP",
            word: "しりとり",
            subtext: "しりとり / Word Chain",
            genre: "基本",
            trivia: "日本語でも英単語でもOK！「り」または「R」から始まる言葉（例：りんご、Rabbit、花(Flower)など）をどうぞ！",
            nextBadgeText: "「り」または「R」"
          }
        ],
        isProcessing: false,
        isGameOver: false,
        endReason: "",
        lastPlayerWord: "",
        lastAiWord: "しりとり"
      };

      document.getElementById("titleScreen").classList.add("hidden");
      document.getElementById("resultScreen").classList.add("hidden");
      document.getElementById("giveUpModal").classList.add("hidden");
      document.getElementById("wordInput").value = "";

      refreshBestDisplays();
      renderTimeline();
      updateHeaderUI();
      setTimeout(() => document.getElementById("wordInput").focus(), 100);
    }

    function backToTitle() {
      refreshBestDisplays();
      document.getElementById("resultScreen").classList.add("hidden");
      document.getElementById("titleScreen").classList.remove("hidden");
    }

    function updateHeaderUI() {
      document.getElementById("currentTurnDisplay").textContent = state.turn;
      document.getElementById("lastWordSummary").textContent = `${state.currentWord}（${state.currentSubtext}）`;
      document.getElementById("nextJaBadge").textContent = state.nextJaTarget;
      document.getElementById("nextEnBadge").textContent = state.nextEnTarget;
      document.getElementById("wordInput").placeholder = `「${state.nextJaTarget}」か「${state.nextEnTarget}」で始まる言葉...`;
    }

    // ==========================================
    // タイムライン描画
    // ==========================================
    function renderTimeline() {
      const container = document.getElementById("timelineContainer");
      container.innerHTML = "";

      state.history.forEach((item) => {
        const isAI = item.actor === "AI";
        const wrapper = document.createElement("div");
        wrapper.className = `flex flex-col ${isAI ? "items-start" : "items-end"} animate-card-in`;

        const cardStyle = isAI
          ? "bg-white border-slate-200 text-slate-900 rounded-tl-sm"
          : "bg-slate-900 border-slate-800 text-white rounded-tr-sm";

        const readingColor = isAI ? "text-slate-500" : "text-slate-300";
        const badgeStyle = isAI
          ? "bg-teal-50 text-teal-700 border-teal-200"
          : "bg-slate-800 text-teal-300 border-slate-700";
        const langBadgeStyle = item.lang === "EN"
          ? (isAI ? "bg-indigo-50 text-indigo-700 border-indigo-200" : "bg-indigo-950 text-indigo-300 border-indigo-700")
          : (isAI ? "bg-slate-100 text-slate-600 border-slate-200" : "bg-slate-800 text-slate-300 border-slate-700");

        wrapper.innerHTML = `
          <div class="flex items-center gap-1.5 mb-1 px-1">
            <span class="text-[10px] font-black tracking-wider ${isAI ? "text-teal-700" : "text-slate-600"}">
              ${isAI ? "🧠 AI" : "👤 YOU"}
            </span>
            <span class="text-[10px] font-bold text-slate-400">${item.turnLabel}</span>
          </div>
          <div class="max-w-[88%] border rounded-2xl p-3.5 shadow-xs ${cardStyle}">
            <div class="flex items-center justify-between gap-2 mb-1.5 flex-wrap">
              <div class="flex items-center gap-1">
                <span class="text-[10px] font-extrabold px-1.5 py-0.5 rounded border ${langBadgeStyle}">
                  ${item.lang === "EN" ? "EN" : "JP"}
                </span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-md border ${badgeStyle}">
                  ${escapeHtml(item.genre || "一般")}
                </span>
              </div>
              <span class="text-[10px] font-bold ${isAI ? "text-teal-600" : "text-teal-400"}">
                次：${escapeHtml(item.nextBadgeText)}
              </span>
            </div>
            <div class="text-lg font-black leading-snug break-words">
              ${escapeHtml(item.word)}
            </div>
            <div class="text-xs font-medium ${readingColor} mb-1.5">
              ${escapeHtml(item.subtext)}
            </div>
            ${item.trivia ? `
              <div class="pt-1.5 border-t ${isAI ? "border-slate-100 text-slate-600" : "border-slate-800 text-slate-300"} text-[11px] leading-relaxed">
                💡 ${escapeHtml(item.trivia)}
              </div>
            ` : ""}
          </div>
        `;
        container.appendChild(wrapper);
      });

      // 最新位置へ自動スクロール
      requestAnimationFrame(() => {
        container.scrollTop = container.scrollHeight;
      });
    }

    function escapeHtml(str) {
      if (!str) return "";
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    // ==========================================
    // プレイヤー入力送信＆Gemini判定処理
    // ==========================================
    async function handleWordSubmit(e) {
      e.preventDefault();
      if (state.isProcessing || state.isGameOver) return;

      const inputEl = document.getElementById("wordInput");
      const rawWord = inputEl.value.trim();

      if (!rawWord) {
        showToast("言葉を入力してください！", "warn");
        return;
      }

      // クライアント側での表記重複即時チェック
      const lowerRaw = rawWord.toLowerCase();
      if (state.usedWords.has(rawWord) || state.usedNormalizedKeys.has(lowerRaw)) {
        endGame(
          state.turn - 1,
          `「${rawWord}」は既に使われた言葉です！（同じ言葉の使用）`
        );
        return;
      }

      setProcessing(true);

      try {
        // 直近の既出リスト（最大120語までプロンプトへ渡す）
        const recentKeys = Array.from(state.usedNormalizedKeys).slice(-120).join("、");
        const recentWords = Array.from(state.usedWords).slice(-120).join("、");

        const result = await evaluateAndReplyShiritori(
          rawWord,
          state.nextJaTarget,
          state.nextEnTarget,
          recentWords,
          recentKeys,
          state.turn
        );

        // 1. 実在しない言葉 / 頭文字不一致などのルール違反判定
        if (!result.isValid) {
          setProcessing(false);
          if (result.violationType === "wrong_start_char") {
            showToast(
              `「${state.nextJaTarget}」または「${state.nextEnTarget}」で始まる言葉を入力してください！（入力：${result.playerSubtext || rawWord}）`,
              "warn"
            );
            inputEl.focus();
            return;
          } else {
            endGame(
              state.turn - 1,
              result.invalidReason || `「${rawWord}」は有効な日本語または英単語として認められませんでした。`
            );
            return;
          }
        }

        // 2. 正規化キー（ひらがな読み or 英単語小文字）での重複チェック
        const normalizedPlayerKey = (result.playerNormalizedKey || rawWord).toLowerCase().trim();
        if (state.usedNormalizedKeys.has(normalizedPlayerKey)) {
          setProcessing(false);
          endGame(
            state.turn - 1,
            `「${rawWord}（${result.playerSubtext}）」は既に出た言葉と同じ語です！`
          );
          return;
        }

        // 3. 日本語で「ん」で終わった場合（英単語の「N」終わりはセーフ！）
        if (result.playerLosesByN) {
          state.history.push({
            actor: "PLAYER",
            turnLabel: `TURN ${state.turn}`,
            lang: result.playerLang,
            word: rawWord,
            subtext: result.playerSubtext,
            genre: result.playerGenre,
            trivia: result.playerTrivia,
            nextBadgeText: "ん（終了）"
          });
          renderTimeline();
          setProcessing(false);
          endGame(
            state.turn - 1,
            `日本語「${rawWord}（${result.playerSubtext}）」の最後が『ん』で終わりました！`
          );
          return;
        }

        // プレイヤーの言葉が有効！履歴に追加
        state.usedWords.add(rawWord);
        state.usedWords.add(lowerRaw);
        state.usedNormalizedKeys.add(normalizedPlayerKey);
        state.lastPlayerWord = rawWord;

        const playerNextBadge = `「${result.playerNextJa}」または「${result.playerNextEn}」`;
        state.history.push({
          actor: "PLAYER",
          turnLabel: `TURN ${state.turn}`,
          lang: result.playerLang,
          word: rawWord,
          subtext: result.playerSubtext,
          genre: result.playerGenre,
          trivia: result.playerTrivia,
          nextBadgeText: playerNextBadge
        });

        // 4. 万が一AIが「ん」終わりを出した、または返せなかった場合（プレイヤーの大勝利）
        if (result.aiLosesByN || !result.aiWord) {
          renderTimeline();
          setProcessing(false);
          endGame(
            state.turn,
            `AIが言葉を詰まらせました！あなたの完全勝利です！`
          );
          return;
        }

        // AIの返答を記録
        const normalizedAiKey = (result.aiNormalizedKey || result.aiWord).toLowerCase().trim();
        state.usedWords.add(result.aiWord);
        state.usedWords.add(result.aiWord.toLowerCase());
        state.usedNormalizedKeys.add(normalizedAiKey);

        state.currentWord = result.aiWord;
        state.currentSubtext = result.aiSubtext;
        state.nextJaTarget = result.aiNextJa;
        state.nextEnTarget = result.aiNextEn;
        state.lastAiWord = result.aiWord;

        const aiNextBadge = `「${result.aiNextJa}」または「${result.aiNextEn}」`;
        state.history.push({
          actor: "AI",
          turnLabel: `TURN ${state.turn}`,
          lang: result.aiLang,
          word: result.aiWord,
          subtext: result.aiSubtext,
          genre: result.aiGenre,
          trivia: result.aiTrivia,
          nextBadgeText: aiNextBadge
        });

        // ターン進行
        state.completedTurns = state.turn;
        state.turn += 1;

        inputEl.value = "";
        setProcessing(false);
        renderTimeline();
        updateHeaderUI();

        // 10ターンごとの節目祝福トースト
        if (state.completedTurns % 10 === 0) {
          showToast(`🎉 祝・${state.completedTurns}ターン突破！日英の語彙力が凄いです！`, "success");
        }

      } catch (err) {
        console.error(err);
        setProcessing(false);
        showToast("通信エラーが発生しました。もう一度送信ボタンを押してください。", "error");
      }
    }

    // ==========================================
    // Gemini API プロンプト＆スキーマ定義（日英クロスしりとり対応）
    // ==========================================
    async function evaluateAndReplyShiritori(playerWord, expectedJa, expectedEn, usedWordsStr, usedKeysStr, currentTurn) {
      const systemPrompt = `あなたは「膨大な日英バイリンガル知識を持つクロスしりとりマスターAI」です。
日本語（一般名詞・固有名詞・四字熟語・専門用語）と英単語（一般英単語・学術用語・固有名詞など）の両方を自在に操り、日英を横断するしりとりを行います。

【日英クロスしりとりの最重要ルール】
1. **入力形式の柔軟な解釈**:
   - プレイヤーは「りんご」「Apple」「Flower」だけでなく、「花(Flower)」「りんご (Apple)」のように『日本語(英単語)』の併記形式で入力することがあります。
   - 併記形式の場合（例：「花(Flower)」）は、括弧内の英単語「Flower」を主軸（playerLang: "EN"）として扱い、先頭文字の判定も「Flower」の頭文字（F / は行）で行い、末尾も「Flower」の最後のアルファベット（R / ら行）で次に繋ぎます！
   - 英語のみ（例：「Flower」）なら playerLang: "EN"、日本語のみ（例：「りんご」）なら playerLang: "JP" とします。

2. **頭文字の一致判定（期待される日本語:「${expectedJa}」、期待される英語頭文字:「${expectedEn}」）**:
   - **プレイヤーが日本語（JP）を出した場合**:
     - ひらがな読みの1文字目が「${expectedJa}」と一致するか（例：「${expectedJa}」が「ら行」なら、ら・り・る・れ・ろ のいずれかで始まればOK！単一文字「り」なら「り」で始まること。濁音・半濁音は区別）。
   - **プレイヤーが英単語（EN）を出した場合**:
     - 英単語の最初のアルファベット1文字（大文字小文字不問）が「${expectedEn}」と一致すればOK！（例：前が「りんご（ご）」で expectedEn が「G」なら、「Gorilla」「Game」「Green」など G で始まる英単語はすべてOK！前が「Flower」で expectedEn が「R」なら「Rabbit」「Rose」など R で始まる英単語はすべてOK！）。
   - どちらにも合致しない場合のみ isValid: false, violationType: "wrong_start_char" にする。

3. **次の文字（playerNextJa と playerNextEn）の算出ルール**:
   - **プレイヤーが日本語（JP）を出した場合**:
     - 末尾のひらがな（長音「ー」は直前の母音、小書き「ゃゅょっ」は大書き「やゆよつ」に変換）を playerNextJa とする（例：「りんご」→「ご」）。
     - そのひらがなの頭文字に対応するアルファベット1文字（大文字）を playerNextEn とする（例：「ご」→「G」、「か/き/く/け/こ」→「K」、「さ/す/せ/そ」→「S」、「し」→「S」、「た/て/と」→「T」、「ち」→「C」、「つ」→「T」、「な行」→「N」、「は/ひ/へ/ほ」→「H」、「ふ」→「F」、「ば行」→「B」、「ぱ行」→「P」、「ま行」→「M」、「や行」→「Y」、「ら行」→「R」、「わ」→「W」、「あいうえお」→「A/I/U/E/O」）。
     - 末尾が「ん」の場合は playerLosesByN: true（敗北）。
   - **プレイヤーが英単語（EN）を出した場合**:
     - 英単語の最後のアルファベット1文字（大文字 A〜Z）を playerNextEn とする（例：「Flower」→「R」、「Apple」→「E」、「Lion」→「N」）。
     - そのアルファベットに対応する日本語の行（例：R→「ら行」、A→「あ行」、B→「ば行」、C→「か行」、D→「だ行」、E→「え行」、F→「ふ」、G→「が行」、H→「は行」、I→「い行」、J→「じゃ行」、K→「か行」、L→「ら行」、M→「ま行」、N→「な行」、O→「お行」、P→「ぱ行」、Q→「く」、S→「さ行」、T→「た行」、U→「う行」、V→「ヴ/ば行」、W→「わ行」、X→「え」、Y→「や行」、Z→「ざ行」）を playerNextJa とする。
     - **重要特別ルール**：英単語の最後が「N」の場合（例：「Lion」「Moon」「Sun」）、日本語の「ん」とは異なり**敗北になりません（playerLosesByN: false）**！playerNextEn: "N"、playerNextJa: "な行" としてゲームを続行します。

4. **AIの返答生成（aiWord）**:
   - playerNextJa または playerNextEn から始まる実在の言葉を1つ返す（日本語でも英単語でもOK！全体の3〜4割程度は英単語や「英単語 (日本語訳)」を織り交ぜると楽しくなります）。
   - 既出リスト（${usedWordsStr} / ${usedKeysStr} / 今回の語）と重複させず、日本語の「ん」で終わらない語を選ぶこと。
   - aiSubtext には、日本語なら「ひらがな読み / 英訳」、英語なら「発音カタカナ / 日本語訳」を分かりやすく記載する（例：「らびっと / うさぎ」「りんご / Apple」）。
   - aiTrivia には25〜50文字の知的な豆知識やワンポイント解説を入れる。`;

      const payload = {
        contents: [
          {
            parts: [
              {
                text: `現在ターン: ${currentTurn} / 期待する日本語頭文字:「${expectedJa}」 / 期待する英語頭文字:「${expectedEn}」 / プレイヤーの入力:「${playerWord}」`
              }
            ]
          }
        ],
        systemInstruction: {
          parts: [{ text: systemPrompt }]
        },
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              isValid: { type: "BOOLEAN" },
              violationType: {
                type: "STRING",
                enum: ["none", "wrong_start_char", "invalid_word"]
              },
              invalidReason: { type: "STRING" },
              playerLang: { type: "STRING", enum: ["JP", "EN"] },
              playerNormalizedKey: { type: "STRING" },
              playerSubtext: { type: "STRING" },
              playerLosesByN: { type: "BOOLEAN" },
              playerNextJa: { type: "STRING" },
              playerNextEn: { type: "STRING" },
              playerGenre: { type: "STRING" },
              playerTrivia: { type: "STRING" },
              aiWord: { type: "STRING" },
              aiLang: { type: "STRING", enum: ["JP", "EN"] },
              aiNormalizedKey: { type: "STRING" },
              aiSubtext: { type: "STRING" },
              aiLosesByN: { type: "BOOLEAN" },
              aiNextJa: { type: "STRING" },
              aiNextEn: { type: "STRING" },
              aiGenre: { type: "STRING" },
              aiTrivia: { type: "STRING" }
            },
            required: [
              "isValid",
              "violationType",
              "invalidReason",
              "playerLang",
              "playerNormalizedKey",
              "playerSubtext",
              "playerLosesByN",
              "playerNextJa",
              "playerNextEn",
              "playerGenre",
              "playerTrivia",
              "aiWord",
              "aiLang",
              "aiNormalizedKey",
              "aiSubtext",
              "aiLosesByN",
              "aiNextJa",
              "aiNextEn",
              "aiGenre",
              "aiTrivia"
            ]
          }
        }
      };

      return await callGeminiWithRetry(payload);
    }

    // ==========================================
    // ゲーム終了＆リザルト・SNSシェア処理
    // ==========================================
    function openGiveUpModal() {
      if (state.isProcessing || state.isGameOver) return;
      document.getElementById("giveUpModal").classList.remove("hidden");
    }

    function closeGiveUpModal() {
      document.getElementById("giveUpModal").classList.add("hidden");
    }

    function confirmGiveUp() {
      closeGiveUpModal();
      endGame(state.completedTurns, "ギブアップを選択しました");
    }

    function endGame(finalTurns, reason) {
      state.isGameOver = true;
      state.completedTurns = Math.max(0, finalTurns);
      state.endReason = reason;

      // ベストスコア判定＆更新
      const prevBest = getBestTurns();
      const isNewRecord = state.completedTurns > prevBest && state.completedTurns > 0;
      if (isNewRecord) {
        saveBestTurns(state.completedTurns);
      }

      // リザルト画面へ反映
      document.getElementById("resultTurnCount").textContent = state.completedTurns;
      document.getElementById("endReasonBadge").textContent = reason;

      const badge = document.getElementById("newRecordBadge");
      if (isNewRecord) {
        badge.classList.remove("hidden");
      } else {
        badge.classList.add("hidden");
      }

      // 単語ハイライトリスト描画
      const chipsBox = document.getElementById("resultWordChips");
      chipsBox.innerHTML = "";
      document.getElementById("totalWordsCount").textContent = `全 ${state.history.length} 語`;

      state.history.forEach((h, idx) => {
        const chip = document.createElement("span");
        const isAI = h.actor === "AI";
        chip.className = `inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs font-bold border ${
          isAI
            ? "bg-slate-50 text-slate-700 border-slate-200"
            : "bg-teal-50 text-teal-800 border-teal-200"
        }`;
        chip.textContent = `${idx > 0 ? "→ " : ""}${h.word}`;
        chipsBox.appendChild(chip);
      });

      document.getElementById("resultScreen").classList.remove("hidden");
    }

    function buildShareText() {
      const turns = state.completedTurns;
      const lastWord = state.lastPlayerWord || state.currentWord;
      return `AIしりとり${turns}ターンまで続きました！\n（最後の言葉：「${lastWord}」）\n#AIしりとり`;
    }

    function shareToX() {
      const text = encodeURIComponent(buildShareText());
      const intentUrl = `https://twitter.com/intent/tweet?text=${text}`;
      window.open(intentUrl, "_blank", "noopener,noreferrer");
    }

    function copyResultText() {
      const text = buildShareText();
      const textarea = document.createElement("textarea");
      textarea.value = text;
      textarea.style.position = "fixed";
      textarea.style.opacity = "0";
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand("copy");
        showToast("結果をコピーしました！SNSに貼り付けてポストできます。", "success");
      } catch {
        showToast("コピーに失敗しました。", "error");
      } finally {
        document.body.removeChild(textarea);
      }
    }

    // ==========================================
    // UI補助（ローディング・トースト）
    // ==========================================
    function setProcessing(loading) {
      state.isProcessing = loading;
      const thinkingBar = document.getElementById("aiThinkingBar");
      const submitBtn = document.getElementById("submitBtn");
      const wordInput = document.getElementById("wordInput");

      if (loading) {
        thinkingBar.classList.remove("hidden");
        submitBtn.disabled = true;
        wordInput.disabled = true;
      } else {
        thinkingBar.classList.add("hidden");
        submitBtn.disabled = false;
        wordInput.disabled = false;
        if (!state.isGameOver) {
          wordInput.focus();
        }
      }
    }

    let toastTimeout = null;
    function showToast(message, type = "warn") {
      const banner = document.getElementById("toastBanner");
      banner.textContent = message;

      banner.className = "fixed top-28 left-1/2 -translate-x-1/2 z-50 w-[90%] max-w-[420px] px-4 py-3 rounded-2xl shadow-xl text-xs font-bold text-center transition-all ";
      if (type === "success") {
        banner.className += "bg-teal-900 text-teal-50 border border-teal-500";
      } else if (type === "error") {
        banner.className += "bg-rose-900 text-rose-50 border border-rose-500";
      } else {
        banner.className += "bg-slate-900 text-amber-200 border border-amber-400/60";
      }

      banner.classList.remove("hidden");
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        banner.classList.add("hidden");
      }, 3200);
    }

    // 初期起動時のベストスコア表示
    refreshBestDisplays();
  </script>
</body>
</html>
