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
      background-image: radial-gradient(#cbd5e1 0.85px, transparent 0.85px);
      background-size: 20px 20px;
    }

    @keyframes slideUpFade {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .animate-card-in {
      animation: slideUpFade 0.24s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes bounceDot {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }

    .dot-1 { animation: bounceDot 1.1s infinite ease-in-out; }
    .dot-2 { animation: bounceDot 1.1s infinite ease-in-out 0.18s; }
    .dot-3 { animation: bounceDot 1.1s infinite ease-in-out 0.36s; }

    /* iOS Safari 自動ズーム防止 */
    input[type="text"] {
      font-size: 16px;
    }

    .safe-bottom {
      padding-bottom: max(0.75rem, env(safe-area-inset-bottom));
    }

    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
  </style>
</head>
<body class="flex justify-center">

  <!-- モバイル基準メインコンテナ -->
  <div class="w-full max-w-[480px] h-[100dvh] paper-bg relative flex flex-col justify-between shadow-2xl border-x border-slate-200 overflow-hidden">

    <!-- =========================================================
         1. タイトル画面（スマホ縦画面で見切れないコンパクト設計）
    ========================================================= -->
    <section id="titleScreen" class="absolute inset-0 z-40 bg-slate-50 flex flex-col justify-between p-4 sm:p-6 overflow-y-auto safe-bottom">
      <div class="pt-1 text-center">
        <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-teal-50 border border-teal-200 text-teal-700 text-[11px] font-bold tracking-wider mb-2">
          <span>🌐</span> OFFLINE READY・JP ⇄ EN CROSS
        </div>
        <h1 class="text-2xl sm:text-3xl font-black text-slate-900 tracking-tight leading-tight">
          AIしりとり
        </h1>
        <p class="text-xs text-slate-500 font-medium mt-1 leading-relaxed">
          日本語も英単語もOK！内蔵の膨大な知識辞書を持つAIと<br>日英クロスで限界まで言葉を繋ぐラリー
        </p>
      </div>

      <!-- ベストスコアカード -->
      <div class="my-2.5 bg-white rounded-2xl p-3.5 border border-slate-200/90 shadow-xs text-center">
        <div class="text-[10px] font-bold text-slate-400 tracking-widest uppercase">YOUR BEST RECORD</div>
        <div class="flex items-baseline justify-center gap-1 my-0.5">
          <span id="titleBestTurns" class="font-num text-4xl font-extrabold text-slate-900">0</span>
          <span class="text-sm font-bold text-slate-600">ターン</span>
        </div>
        <p id="titleBestSubtitle" class="text-[11px] text-slate-400">まだ記録がありません。最初の挑戦へ！</p>
      </div>

      <!-- ルール説明カード -->
      <div class="bg-slate-900 text-slate-100 rounded-2xl p-3.5 space-y-2 text-[11px] shadow-md">
        <div class="font-bold text-teal-300 flex items-center gap-1.5 text-xs">
          <span>📖</span> ルール＆特徴（ブラウザ完結・通信不要）
        </div>
        <ul class="space-y-1.5 text-slate-300 leading-snug">
          <li class="flex items-start gap-1.5">
            <span class="text-teal-400 font-bold">•</span>
            <span><strong>日本語＆英単語どちらもOK！</strong>ひらがな・カタカナ・英単語・<code class="text-teal-300 font-bold">花(Flower)</code>形式に対応。</span>
          </li>
          <li class="flex items-start gap-1.5">
            <span class="text-teal-400 font-bold">•</span>
            <span>日本語の末尾（例：<code class="text-teal-300 font-bold">り</code>）からは「り」または <code class="text-indigo-300 font-bold">R</code> で始まる英単語へクロス接続できます。</span>
          </li>
          <li class="flex items-start gap-1.5">
            <span class="text-amber-300 font-bold">•</span>
            <span>日本語の<strong>「ん」終わりは終了</strong>ですが、英単語の<strong>「N」終わり（Lion等）はセーフ</strong>で「N / な行」へ続きます！</span>
          </li>
        </ul>
      </div>

      <!-- スタートボタン -->
      <div class="pt-3">
        <button onclick="startGame()" class="w-full py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-[0.98] text-white font-black text-base tracking-wide shadow-lg shadow-slate-900/20 transition-all flex items-center justify-center gap-2">
          <span>しりとりを始める</span>
          <svg class="w-5 h-5 text-teal-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 7l5 5m0 0l-5 5m5-5H6"></path></svg>
        </button>
      </div>
    </section>

    <!-- =========================================================
         2. プレイ画面：上部ヘッダー
    ========================================================= -->
    <header class="shrink-0 z-20 bg-white/95 backdrop-blur-md border-b border-slate-200 px-3.5 py-2 shadow-xs">
      <div class="flex items-center justify-between">
        <!-- 現在のターンカウンター -->
        <div class="flex items-center gap-2.5">
          <div class="bg-slate-900 text-white px-3 py-1.5 rounded-xl flex items-baseline gap-1 shadow-xs">
            <span class="text-[10px] font-bold text-teal-300 mr-0.5">TURN</span>
            <span id="currentTurnDisplay" class="font-num text-xl font-extrabold leading-none">1</span>
          </div>
          <div>
            <div class="text-[9px] font-bold text-slate-400">BEST RECORD</div>
            <div class="text-xs font-extrabold text-slate-700">
              <span id="headerBestTurns" class="font-num">0</span> ターン
            </div>
          </div>
        </div>

        <!-- ギブアップボタン -->
        <button onclick="openGiveUpModal()" class="text-xs font-bold text-slate-500 hover:text-rose-600 bg-slate-100 hover:bg-rose-50 px-3 py-1.5 rounded-xl border border-slate-200 transition active:scale-95">
          ギブアップ
        </button>
      </div>

      <!-- 次の頭文字ハイライトバー（日英デュアル表示） -->
      <div class="mt-2 bg-teal-50/90 border border-teal-200/80 rounded-xl px-3 py-1.5 flex items-center justify-between gap-2">
        <div class="flex flex-col min-w-0">
          <span class="text-[9px] font-bold text-teal-700">直前の言葉</span>
          <span id="lastWordSummary" class="text-xs font-black text-slate-800 truncate">しりとり（しりとり）</span>
        </div>
        <div class="flex items-center gap-1.5 shrink-0">
          <span class="text-[10px] font-bold text-teal-700">次は</span>
          <span id="nextJaBadge" class="px-2 h-7 rounded-lg bg-teal-600 text-white font-black text-xs flex items-center justify-center shadow-xs">
            り
          </span>
          <span class="text-[10px] font-bold text-teal-700">or</span>
          <span id="nextEnBadge" class="px-2 h-7 rounded-lg bg-indigo-600 text-white font-num font-extrabold text-sm flex items-center justify-center shadow-xs">
            R
          </span>
        </div>
      </div>
    </header>

    <!-- =========================================================
         3. メインエリア：タイムライン履歴
    ========================================================= -->
    <main id="timelineContainer" class="flex-1 overflow-y-auto px-3.5 py-3 space-y-2.5 scroll-smooth">
      <!-- 動的に単語カードが追加されます -->
    </main>

    <!-- AI思考中インジケーター（タイムライン下部） -->
    <div id="aiThinkingBar" class="hidden shrink-0 px-4 py-1.5 bg-slate-100/95 border-t border-slate-200/80 flex items-center gap-2 text-xs font-bold text-slate-600">
      <div class="flex items-center gap-1 px-2 py-1 rounded-full bg-white border border-slate-200">
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-1"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-2"></span>
        <span class="w-1.5 h-1.5 rounded-full bg-teal-600 dot-3"></span>
      </div>
      <span>AIが知識データベースを検索中...</span>
    </div>

    <!-- トースト通知 -->
    <div id="toastBanner" class="hidden fixed top-24 left-1/2 -translate-x-1/2 z-50 w-[90%] max-w-[420px] px-4 py-2.5 rounded-2xl shadow-xl text-xs font-bold text-center transition-all"></div>

    <!-- =========================================================
         4. 下部固定入力バー
    ========================================================= -->
    <footer class="shrink-0 z-20 bg-white border-t border-slate-200 px-3 pt-2.5 safe-bottom">
      <form id="wordForm" onsubmit="handleWordSubmit(event)" class="flex items-center gap-2">
        <div class="relative flex-1">
          <input
            type="text"
            id="wordInput"
            autocomplete="off"
            autocapitalize="off"
            spellcheck="false"
            placeholder="「り」または「R」から始まる言葉..."
            class="w-full bg-slate-100 text-slate-900 placeholder-slate-400 font-bold px-3.5 py-2.5 rounded-2xl border-2 border-transparent focus:border-teal-600 focus:bg-white focus:outline-none transition"
          />
        </div>
        <button
          type="submit"
          id="submitBtn"
          class="bg-teal-600 hover:bg-teal-500 active:scale-95 disabled:opacity-40 text-white font-black text-sm px-4 py-3 rounded-2xl shadow-sm transition shrink-0"
        >
          送信
        </button>
      </form>
    </footer>

    <!-- =========================================================
         5. ギブアップ確認モーダル
    ========================================================= -->
    <div id="giveUpModal" class="hidden absolute inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-5">
      <div class="bg-white rounded-3xl w-full max-w-xs p-5 text-center shadow-2xl border border-slate-100">
        <div class="w-11 h-11 rounded-2xl bg-rose-50 text-rose-500 flex items-center justify-center mx-auto mb-2.5 text-xl">
          🏳️
        </div>
        <h3 class="font-black text-base text-slate-900 mb-1">しりとりを終了しますか？</h3>
        <p class="text-xs text-slate-500 leading-relaxed mb-4">
          現在の到達ターン数で結果を確定し、シェア画面へ進みます。
        </p>
        <div class="flex gap-2">
          <button onclick="closeGiveUpModal()" class="flex-1 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 font-bold text-xs text-slate-700 transition">
            続ける
          </button>
          <button onclick="confirmGiveUp()" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 font-bold text-xs text-white transition">
            結果を見る
          </button>
        </div>
      </div>
    </div>

    <!-- =========================================================
         6. リザルト（結果＆SNSポスト）画面
    ========================================================= -->
    <section id="resultScreen" class="hidden absolute inset-0 z-50 bg-slate-50 flex flex-col justify-between p-4 sm:p-5 overflow-y-auto safe-bottom">
      <div class="space-y-3">
        <div class="text-center pt-1">
          <div id="newRecordBadge" class="hidden inline-flex items-center gap-1 px-3 py-1 rounded-full bg-amber-100 border border-amber-300 text-amber-800 text-xs font-black mb-1.5 animate-bounce">
            👑 NEW RECORD! 自己ベスト更新
          </div>
          <div class="text-[11px] font-bold text-slate-400 tracking-wider">RESULT</div>
          <div class="mt-1 bg-white rounded-2xl p-4 border border-slate-200 shadow-xs">
            <p class="text-xs font-bold text-slate-600">AIしりとり</p>
            <div class="my-1 flex items-baseline justify-center gap-1">
              <span id="resultTurnCount" class="font-num text-5xl font-extrabold text-teal-600 tracking-tight">0</span>
              <span class="text-lg font-black text-slate-800">ターン</span>
            </div>
            <p class="text-xs font-bold text-slate-600">まで続きました！</p>

            <div class="mt-2.5 pt-2.5 border-t border-slate-100">
              <span id="endReasonBadge" class="inline-block px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 text-[11px] font-bold">
                終了理由
              </span>
            </div>
          </div>
        </div>

        <!-- SNSシェア＆コピーボタン -->
        <div class="space-y-2">
          <button onclick="shareToX()" class="w-full py-3 rounded-2xl bg-slate-950 hover:bg-slate-800 active:scale-[0.98] text-white font-black text-sm shadow-md transition flex items-center justify-center gap-2">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
            <span>X (Twitter) でポストする</span>
          </button>

          <button onclick="copyResultText()" class="w-full py-2.5 rounded-2xl bg-white hover:bg-slate-100 active:scale-[0.98] text-slate-800 border border-slate-300 font-bold text-xs transition flex items-center justify-center gap-2">
            <svg class="w-4 h-4 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
            <span>結果をクリップボードにコピー</span>
          </button>
        </div>

        <!-- 今回の単語ハイライト振り返り -->
        <div class="bg-white rounded-2xl p-3.5 border border-slate-200">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-black text-slate-700">繋がった言葉の軌跡</span>
            <span id="totalWordsCount" class="text-[11px] font-bold text-slate-400">全 0 語</span>
          </div>
          <div id="resultWordChips" class="flex flex-wrap gap-1.5 max-h-28 overflow-y-auto">
            <!-- 単語チップ一覧 -->
          </div>
        </div>
      </div>

      <!-- もう一度遊ぶボタン -->
      <div class="pt-3 space-y-1.5">
        <button onclick="startGame()" class="w-full py-3 rounded-2xl bg-teal-600 hover:bg-teal-500 active:scale-[0.98] text-white font-black text-sm shadow-md transition">
          もう一度挑戦する
        </button>
        <button onclick="backToTitle()" class="w-full py-2 rounded-xl text-xs font-bold text-slate-500 hover:text-slate-800 transition">
          タイトル画面へ戻る
        </button>
      </div>
    </section>

  </div>

  <script>
    // =========================================================================
    // 1. 内蔵・膨大知識データベース（日本語五十音全行＋A〜Z英単語・豆知識付き）
    //    形式: [表示語, ひらがな読み(または英単語), サブ表記(意味/読み), ジャンル, 豆知識]
    // =========================================================================
    const RAW_KNOWLEDGE_DATA = [
      // --- あ行 ---
      ["アンドロメダ銀河", "あんどろめだぎんが", "Andromeda Galaxy", "宇宙・天文学", "地球から約250万光年彼方にある、肉眼で見える最も遠い天体の一つです。"],
      ["アルキメデス", "あるきめです", "Archimedes", "歴史・科学", "古代ギリシャの数学者。浮力の原理を発見し『ヘウレーカ！』と叫んだ逸話が有名です。"],
      ["アインシュタイン", "あいんしゅたいん", "Albert Einstein", "物理学", "相対性理論を提唱した20世紀最大の物理学者。光電効果でノーベル賞を受賞しました。"],
      ["アボカド", "あぼかど", "Avocado", "植物・食文化", "『森のバター』と呼ばれ、ギネスブックで最も栄養価の高い果実として認定されています。"],
      ["オーロラ", "おーろら", "Aurora", "自然現象", "太陽風と地球の磁場が衝突して生まれる光のカーテン。南極でも観測されます。"],
      ["イグアナ", "いぐあな", "Iguana", "生物・爬虫類", "中南米に生息する大型のトカゲ。ウミイグアナは海に潜って海藻を食べます。"],
      ["イルカ", "いるか", "Dolphin", "海洋生物", "脳の右半球と左半球を交互に眠らせることで、泳ぎ続けながら睡眠をとれます。"],
      ["ウユニ塩湖", "うゆにえんこ", "Salar de Uyuni", "地理・絶景", "ボリビアにある世界最大の塩原。雨季には水面が鏡のように空を映し出します。"],
      ["宇宙ステーション", "うちゅうすてーしょん", "Space Station", "宇宙開発", "高度約400kmの軌道を秒速約7.7kmで周回し、約90分で地球を1周しています。"],
      ["エベレスト", "えべれすと", "Mount Everest", "地理・山岳", "標高8,848.86mの世界最高峰。現在もプレート運動により年間数ミリずつ高くなっています。"],
      ["エメラルド", "えめらるど", "Emerald", "鉱物・宝石", "クレオパトラも愛した緑色の宝石。ベリル（緑柱石）という鉱物の一種です。"],
      ["オウムガイ", "おうむがい", "Nautilus", "古生物", "約5億年前から姿を変えずに生き続ける『生きた化石』と呼ばれる頭足類です。"],
      ["オリオン座", "おりおんざ", "Orion", "天文学", "冬の夜空を代表する星座。1等星のベテルギウスとリゲルが対角線に輝きます。"],

      // --- か行・が行 ---
      ["カモノハシ", "かものはし", "Platypus", "珍獣・生物", "哺乳類でありながら卵を産み、クチバシで獲物の微弱な電気を感知します。"],
      ["ガリレオ", "がりれお", "Galileo Galilei", "科学史", "自作の望遠鏡で木星の4大衛星を発見し、地動説を裏付けた天文学の父です。"],
      ["ガラス", "がらす", "Glass", "科学・素材", "実は固体ではなく、極めて粘度の高い『過冷却液体（アモルファス）』に分類されます。"],
      ["キリマンジャロ", "きりまんじゃろ", "Kilimanjaro", "地理・アフリカ", "タンザニアにあるアフリカ大陸最高峰。赤道直下でありながら山頂に氷河があります。"],
      ["銀河系", "ぎんがけい", "Milky Way", "宇宙", "太陽系が属する棒渦巻銀河。約2000億〜4000億個の恒星が集まっています。"],
      ["クジラ", "くじら", "Whale", "海洋生物", "シロナガスクジラは体長30mを超え、地球史上最大の動物とされています。"],
      ["クロワッサン", "くろわっさん", "Croissant", "食文化", "フランス語で『三日月』を意味するパン。発祥はオーストリアのウィーンとされます。"],
      ["ケプラー", "けぷらー", "Johannes Kepler", "天文学", "惑星が楕円軌道を描くことを示した『ケプラーの法則』を発見した天文学者です。"],
      ["ゲノム", "げのむ", "Genome", "生命科学", "生物が持つすべての遺伝情報の総称。ヒトゲノムは約30億塩基対から成ります。"],
      ["コペルニクス", "こぺるにくす", "Copernicus", "科学史", "それまで常識だった天動説を覆し、太陽中心の『地動説』を体系化しました。"],
      ["ゴリラ", "ごりら", "Gorilla", "動物", "実はとても繊細で優しい性格の持ち主。学名は『ゴリラ・ゴリラ』です。"],

      // --- さ行・ざ行 ---
      ["サハラ砂漠", "さはらさばく", "Sahara Desert", "地理", "アフリカ大陸北部に広がる世界最大の砂漠。約6000年前は緑豊かな草原でした。"],
      ["サイクロン", "さいくろん", "Cyclone", "気象学", "インド洋や南太平洋で発生する熱帯低気圧の呼称。北半球の台風と同じ現象です。"],
      ["ザトウクジラ", "ざとうくじら", "Humpback Whale", "海洋生物", "オスのクジラは繁殖期に数十分にも及ぶ複雑で美しい『歌』を歌います。"],
      ["ダイヤモンド", "だいやもんど", "Diamond", "鉱物", "炭素原子が正四面体構造で結びついた地球上で最も硬い天然鉱物です。"],
      ["シーラカンス", "しーらかんす", "Coelacanth", "深海魚", "約3億5000万年前からほとんど姿が変わっていない深海の古代魚です。"],
      ["シンギュラリティ", "しんぎゅらりてぃ", "Singularity", "AI・未来学", "人工知能が人類の知能を超える『技術的特異点』を指す言葉です。"],
      ["ジェラート", "じぇらーと", "Gelato", "イタリア食文化", "一般的なアイスクリームより空気含有量が少なく、素材の味が濃厚な氷菓です。"],
      ["スイカ", "すいか", "Watermelon", "植物学", "実は果物ではなくウリ科の『野菜（果実的野菜）』に分類されます。"],
      ["スフィンクス", "すふぃんくす", "Sphinx", "世界遺産・歴史", "エジプト・ギザにあるライオンの体と人間の顔を持つ巨大な一枚岩の彫刻です。"],
      ["セコイア", "せこいあ", "Sequoia", "植物", "アメリカに自生する世界最大級の巨木。樹齢3000年を超える個体も存在します。"],
      ["ゼロ", "ぜろ", "Zero", "数学史", "『0』という数字の概念と計算法は、6〜7世紀頃の古代インドで確立されました。"],
      ["ソクラテス", "そくらてす", "Socrates", "哲学", "『無知の知』を説いた古代ギリシャの哲学者。弟子にプラトンがいます。"],

      // --- た行・だ行 ---
      ["太陽系", "たいようけい", "Solar System", "宇宙", "太陽を中心に水星・金星・地球・火星・木星・土星・天王星・海王星が公転しています。"],
      ["タコ", "たこ", "Octopus", "海洋生物", "心臓が3つ、脳が9つ（中央に1つ＋8本の足に各1つ）あり、血液は青色です。"],
      ["ダビンチ", "だびんち", "Leonardo da Vinci", "芸術・科学", "『モナ・リザ』を描いたルネサンスの万能人。ヘリコプターの構想図も残しました。"],
      ["地球", "ちきゅう", "Earth", "惑星", "太陽系で唯一、表面に液体の水を大量にたたえる奇跡の惑星です。"],
      ["チーター", "ちーたー", "Cheetah", "動物", "陸上動物最速の時速100km以上で走れますが、全力疾走できるのは約300mだけです。"],
      ["ツタンカーメン", "つたんかーめん", "Tutankhamun", "古代エジプト", "わずか9歳で即位し19歳で没した古代エジプト第18王朝のファラオです。"],
      ["ティラノサウルス", "てぃらのさうるす", "Tyrannosaurus", "恐竜・古生物", "白亜紀末期に生息した最大級の肉食恐竜。噛む力は自動車を砕くほどでした。"],
      ["テニス", "てにす", "Tennis", "スポーツ", "スコアの『ラブ（0点）』は、フランス語で卵（0の形）を意味する『ルフ』が語源です。"],
      ["デネブ", "でねぶ", "Deneb", "天文学", "はくちょう座の1等星で『夏の大三角』の一つ。太陽の約200倍の直径があります。"],
      ["トマト", "とまと", "Tomato", "植物・食文化", "中南米アンデス原産。ヨーロッパに伝わった当初は観賞用として育てられていました。"],
      ["ドードー", "どーどー", "Dodo", "絶滅動物", "モーリシャス島に生息していた飛べない鳥。『不思議の国のアリス』にも登場します。"],

      // --- な行 ---
      ["ナイル川", "ないるがわ", "Nile River", "地理", "全長約6,650kmの世界最長級の河川。古代エジプト文明を育みました。"],
      ["ナノテクノロジー", "なのてくのろじー", "Nanotechnology", "先端科学", "10億分の1メートル（ナノメートル）単位で原子や分子を操る技術です。"],
      ["ニュートン", "にゅーとん", "Isaac Newton", "物理学", "万有引力の法則や微積分法を発見した近代科学の巨星です。"],
      ["ニホンザル", "にほんざる", "Japanese Macaque", "動物", "世界で最も北に生息する霊長類で、温泉に入る姿が海外でも有名です。"],
      ["ヌビア", "ぬびあ", "Nubia", "歴史・地理", "エジプト南部からスーダン北部にかけて栄えた古代文明の地です。"],
      ["ネプチューン", "ねぷちゅーん", "Neptune", "天文学", "太陽系第8惑星・海王星。計算によって存在が予測されてから発見されました。"],
      ["ノーベル賞", "のーべるしょう", "Nobel Prize", "歴史・科学", "ダイナマイトの発明者アルフレッド・ノーベルの遺言により1901年に創設されました。"],
      ["ノアの方舟", "のあのはこぶね", "Noah's Ark", "神話・伝承", "旧約聖書の『創世記』に登場する大洪水を生き延びた巨大な船の物語です。"],

      // --- は行・ば行・ぱ行 ---
      ["ハッブル望遠鏡", "はっぶるぼうえんきょう", "Hubble Telescope", "宇宙開発", "1990年に打ち上げられた宇宙望遠鏡。数々の鮮明な深宇宙の姿を撮影しました。"],
      ["バオバブ", "ばおばぶ", "Baobab", "植物", "アフリカに自生する巨木。幹の中に大量の水分を蓄えることができます。"],
      ["パンダ", "ぱんだ", "Giant Panda", "動物", "竹を主食としますが、実は肉食動物と同じ消化器官を持ち、手の指は7本あります。"],
      ["ピラミッド", "ぴらみっど", "Pyramid", "世界遺産", "ギザの大ピラミッドは約230万個もの巨大な石ブロックが積み上げられています。"],
      ["ヒマワリ", "ひまわり", "Sunflower", "植物", "太陽を追って動くのは成長期の若い花だけで、開花すると東を向いて固定されます。"],
      ["ビーナス", "びーなす", "Venus", "惑星", "金星のこと。地球と大きさが似ていますが、厚い二酸化炭素の大気で表面は約460℃です。"],
      ["富士山", "ふじさん", "Mount Fuji", "地理・日本", "標高3,776mの日本最高峰。美しい円錐形の成層火山で世界文化遺産です。"],
      ["ブラックホール", "ぶらっくほーる", "Black Hole", "宇宙物理学", "光さえも脱出できないほど強い重力を持つ天体。2019年に人類初の撮影に成功しました。"],
      ["プラネタリウム", "ぷらねたりうむ", "Planetarium", "科学施設", "1923年にドイツの光学機器メーカー、カール・ツァイス社が近代的な投影機を発明しました。"],
      ["ヘリウム", "へりうむ", "Helium", "化学元素", "太陽のスペクトル観測から地球上よりも先に宇宙で発見された元素です。"],
      ["ベテルギウス", "べてるぎうす", "Betelgeuse", "天文学", "オリオン座の赤色超巨星。もし太陽の位置に置くと木星の軌道まで飲み込む大きさです。"],
      ["ペンギン", "ぺんぎん", "Penguin", "鳥類", "南半球にのみ生息する飛べない鳥。水中では時速30km以上で泳ぐことができます。"],
      ["ホタル", "ほたる", "Firefly", "昆虫", "ルシフェリンという物質が酵素と反応して発光します。熱をほとんど出さない『冷光』です。"],
      ["ボイジャー", "ぼいじゃー", "Voyager", "宇宙探査機", "1977年に打ち上げられたNASAの探査機。現在も太陽圏を抜け星間空間を飛行中です。"],
      ["ポセイドン", "ぽせいどん", "Poseidon", "ギリシャ神話", "三叉の鉾（トライデント）を持ち、海と地震を司るオリュンポス十二神の一柱です。"],

      // --- ま行 ---
      ["マチュピチュ", "まちゅぴちゅ", "Machu Picchu", "世界遺産", "ペルーのアンデス山脈、標高2,430mの尾根にある『空中都市』と呼ばれるインカ遺跡です。"],
      ["マグマ", "まぐま", "Magma", "地学", "地下深部で岩石が溶けた高温の液体。地表に噴き出すと『溶岩』と呼ばれます。"],
      ["ミトコンドリア", "みとこんどりあ", "Mitochondria", "生物学", "細胞内でエネルギー（ATP）を作り出す小器官。独自のDNAを持っています。"],
      ["ムササビ", "むささび", "Flying Squirrel", "動物", "手足の間の飛膜を広げて滑空する哺乳類。最大で100m以上も飛ぶことがあります。"],
      ["メラトニン", "めらとにん", "Melatonin", "生理学", "暗くなると脳の松果体から分泌され、自然な眠気を誘う『睡眠ホルモン』です。"],
      ["モアイ", "もあい", "Moai", "世界遺産", "チリ領イースター島にある巨大な人面石像。島内に約900体も存在します。"],

      // --- や行 ---
      ["ヤマネコ", "やまねこ", "Wildcat", "動物", "日本ではイリオモテヤマネコとツシマヤマネコの2種が国の特別天然記念物です。"],
      ["ユークリッド", "ゆーくりっど", "Euclid", "数学史", "幾何学の集大成『原論』を著した古代ギリシャの数学者です。"],
      ["ヨセミテ", "よせみて", "Yosemite", "世界自然遺産", "アメリカ・カリフォルニア州にある氷河が削り出した巨大な花崗岩の渓谷です。"],

      // --- ら行 ---
      ["りんご", "りんご", "Apple", "植物・果物", "バラ科の落葉高木。水に浮くのは果実の約25%が空気でできているためです。"],
      ["ラッコ", "らっこ", "Sea Otter", "海洋生物", "寝ている間に海流で流されないよう、海藻を体に巻きつけたり仲間と手を繋ぎます。"],
      ["リチウム", "りちうむ", "Lithium", "化学", "すべての金属元素の中で最も軽く、水にも浮くほど低密度のレアメタルです。"],
      ["ルネサンス", "るねさんす", "Renaissance", "世界史", "14〜16世紀にイタリアを中心に起きた『人間性の復興』を目指す文化運動です。"],
      ["レオナルド", "れおなるど", "Leonardo", "歴史・人名", "イタリア語で『ライオンのように強い』という意味を持つ伝統的な名前です。"],
      ["ロゼッタストーン", "ろぜったすとーん", "Rosetta Stone", "考古学", "同じ内容が3種類の文字で刻まれており、古代エジプトのヒエログリフ解読の鍵となりました。"],

      // --- わ ---
      ["ワオキツネザル", "わおきつねざる", "Ring-tailed Lemur", "動物", "マダガスカル島に生息する原猿類。白黒の縞模様の長い尻尾が特徴です。"],
      ["ワサビ", "わさび", "Wasabi", "日本の食文化", "日本原産の香辛料。すりおろすことで細胞が壊れ、独特の辛味成分が生まれます。"],
      ["惑星", "わくせい", "Planet", "天文学", "恒星の周りを回り、自身の重力で球形を保ち、軌道周辺の天体を一掃した天体です。"],

      // --- 英単語データベース（A〜Z 全26文字カバー） ---
      ["Apple", "Apple", "りんご / リンゴ", "英単語・果物", "英語のことわざ『An apple a day keeps the doctor away（1日1個のりんごで医者いらず）』で有名です。"],
      ["Aurora", "Aurora", "オーロラ / 極光", "英単語・自然", "ローマ神話の暁の女神アウロラに由来する言葉で、英語圏では美しい女性名にも使われます。"],
      ["Bridge", "Bridge", "橋 / 懸け橋", "英単語・建築", "サンフランシスコのゴールデンゲートブリッジは、霧の中でも目立つ『インターナショナルオレンジ』色です。"],
      ["Butterfly", "Butterfly", "蝶 / バタフライ", "英単語・昆虫", "蝶は足の裏にある味覚センサーで葉っぱの味を確かめて卵を産む場所を決めます。"],
      ["Cosmos", "Cosmos", "宇宙 / 秩序", "英単語・宇宙", "ギリシャ語の『秩序・調和（Kosmos）』が語源で、カオス（混沌）の対義語です。"],
      ["Compass", "Compass", "羅針盤 / コンパス", "英単語・航海", "地球の磁場に反応して南北を指す道具。大航海時代を支えた四大発明の一つです。"],
      ["Dolphin", "Dolphin", "イルカ", "英単語・海洋", "仲間同士を『シグネチャーホイッスル』と呼ばれる固有の鳴き声（名前）で呼び合います。"],
      ["Dragon", "Dragon", "竜 / ドラゴン", "英単語・神話", "ギリシャ語の『鋭く見るもの（Drakon）』が語源とされる伝説上の生き物です。"],
      ["Eclipse", "Eclipse", "日食・月食 / 食", "英単語・天文", "太陽・月・地球が一直線に並ぶ天文現象。皆既日食では太陽のコロナが肉眼で見えます。"],
      ["Emerald", "Emerald", "エメラルド / 翠玉", "英単語・宝石", "5月の誕生石。石言葉は『幸運・幸福・新たな始まり』です。"],
      ["Flower", "Flower", "花", "英単語・自然", "植物が種子を作るための生殖器官。虫や鳥を惹きつけるために色や香りを進化させました。"],
      ["Forest", "Forest", "森林 / 森", "英単語・環境", "陸地の約30%を覆い、地球上の陸上生物の約80%のすみかとなっています。"],
      ["Galaxy", "Galaxy", "銀河", "英単語・宇宙", "ギリシャ語で『乳の輪（Galaxias）』を意味し、天の川（Milky Way）の語源にもなっています。"],
      ["Gravity", "Gravity", "重力 / 引力", "英単語・物理", "月の重力は地球の約6分の1なので、地球で60kgの人は月では約10kgになります。"],
      ["Horizon", "Horizon", "地平線 / 水平線", "英単語・地理", "身長170cmの人が海辺に立つと、水平線までの距離は約4.6km先になります。"],
      ["Harmony", "Harmony", "調和 / 和音", "英単語・音楽", "異なる音や要素が美しく溶け合う状態を指し、ギリシャ神話の調和の女神ハルモニアに由来します。"],
      ["Island", "Island", "島", "英単語・地理", "世界最大の島はグリーンランドで、日本の国土面積の約5.7倍もの広さがあります。"],
      ["Iceberg", "Iceberg", "氷山", "英単語・自然", "海面に顔を出しているのは全体の約10%だけで、残り約90%は海面下に隠れています。"],
      ["Journey", "Journey", "旅 / 旅程", "英単語・文化", "古フランス語の『1日の行程（Journée）』が語源となっています。"],
      ["Jungle", "Jungle", "密林 / ジャングル", "英単語・自然", "サンスクリット語の『荒れ地（Jangala）』が語源で、熱帯雨林の密生した森を指します。"],
      ["Kingdom", "Kingdom", "王国 / 界（生物学）", "英単語・歴史", "生物学の分類では『動物界（Animalia）』『植物界（Plantae）』のように使われます。"],
      ["Kaleidoscope", "Kaleidoscope", "万華鏡", "英単語・光学", "1816年にスコットランドの物理学者ブリュースターが光の偏光実験中に発明しました。"],
      ["Lion", "Lion", "ライオン（N終わりセーフ！）", "英単語・動物", "百獣の王。オスの立派なたてがみは首元を攻撃から守り、強さを誇示する役割があります。"],
      ["Library", "Library", "図書館", "英単語・知識", "ラテン語で『木の皮・書物（Liber）』が語源。古代には樹皮やパピルスに文字を書いていました。"],
      ["Meteor", "Meteor", "流星 / 流れ星", "英単語・天文", "宇宙の塵が地球の大気に突入して燃え尽きる現象。地上まで落ちると『隕石（Meteorite）』になります。"],
      ["Mountain", "Mountain", "山 / 山岳", "英単語・地理", "海抜ではなく海底の麓から測ると、ハワイのマウナ・ケア山は10,200mを超え世界一高い山です。"],
      ["Nebula", "Nebula", "星雲", "英単語・宇宙", "ラテン語で『霧・雲』を意味し、新しい星が誕生する『星のゆりかご』とも呼ばれます。"],
      ["Nature", "Nature", "自然 / 本質", "英単語・環境", "ラテン語の『生まれる（Nasci）』が語源で、万物の生まれながらの姿を意味します。"],
      ["Ocean", "Ocean", "大洋 / 海洋", "英単語・地理", "地球表面の約71%を覆う広大な海。深海の95%以上はまだ人類が直接探査できていません。"],
      ["Orbit", "Orbit", "軌道 / 眼窩", "英単語・宇宙", "天体が重力によって別の天体の周りを回る道筋のことです。"],
      ["Phoenix", "Phoenix", "不死鳥 / フェニックス", "英単語・神話", "500年ごとに自ら炎に飛び込み、灰の中から再び若返って蘇るとされる伝説の鳥です。"],
      ["Prism", "Prism", "プリズム / 三角柱", "英単語・光学", "白い太陽光を屈折させ、虹の7色（スペクトル）に分解する透明な多面体です。"],
      ["Quantum", "Quantum", "量子 / 最小単位", "英単語・量子力学", "エネルギーや物質がとびとびの最小単位を持つという量子力学の基本概念です。"],
      ["Quartz", "Quartz", "石英 / 水晶", "英単語・鉱物", "電圧をかけると正確な振動を生み出す性質があり、クォーツ時計の心臓部に使われています。"],
      ["Rainbow", "Rainbow", "虹", "英単語・気象", "実は虹は半円ではなく完全な『円形』をしており、飛行機の上から見ると丸い虹が見えます。"],
      ["River", "River", "川 / 河川", "英単語・地理", "世界中の大都市の多くは、交易や飲料水の確保のために大きな川のほとりに発展しました。"],
      ["Sun", "Sun", "太陽（N終わりセーフ！）", "英単語・宇宙", "太陽系全体の質量の99.86%を占める巨大な恒星。地球まで光が届くのに約8分19秒かかります。"],
      ["Spectrum", "Spectrum", "スペクトル / 分光", "英単語・光学", "ニュートンがプリズムで光を分けた際、ラテン語で『幻影・見え方』を意味する言葉から名付けました。"],
      ["Telescope", "Telescope", "望遠鏡", "英単語・天文", "1608年にオランダの眼鏡職人リッペルスハイが特許を申請したのが始まりとされます。"],
      ["Tiger", "Tiger", "トラ / 虎", "英単語・動物", "トラの縞模様は人間の指紋と同じように1頭ずつすべて異なり、皮膚そのものにも模様があります。"],
      ["Universe", "Universe", "全宇宙 / 森羅万象", "英単語・宇宙", "約138億年前のビッグバンによって誕生し、現在も加速しながら膨張を続けています。"],
      ["Umbrella", "Umbrella", "傘", "英単語・生活", "ラテン語の『小さな影（Umbra）』が語源で、もともとは日傘として使われていました。"],
      ["Volcano", "Volcano", "火山", "英単語・地学", "ローマ神話の火と鍛冶の神『ウルカヌス（Vulcanus）』が語源となっています。"],
      ["Voyage", "Voyage", "航海 / 宇宙飛行", "英単語・冒険", "長い船旅や宇宙への旅路を指す言葉で、NASAの探査機ボイジャーと同じ語源です。"],
      ["Waterfall", "Waterfall", "滝", "英単語・自然", "落差世界一の滝はベネズエラの『エンジェルフォール』で、落差は979mもあります。"],
      ["Wisdom", "Wisdom", "知恵 / 英知", "英単語・哲学", "単なる知識（Knowledge）を超えて、それを人生や判断に活かす深い洞察力を指します。"],
      ["Xenon", "Xenon", "キセノン（希ガス元素）", "英単語・化学", "ギリシャ語で『見知らぬもの（Xenos）』を意味する元素。車のヘッドライトや宇宙探査機のイオンエンジンに使われます。"],
      ["Yellow", "Yellow", "黄色", "英単語・色彩", "人間の目が昼間に最も明るく感じやすい色で、警戒標識やスクールバスに採用されています。"],
      ["Zephyr", "Zephyr", "そよ風 / 西風", "英単語・気象", "ギリシャ神話の西風の神ゼピュロスに由来する、穏やかで心地よい春風を表す美しい単語です。"]
    ];

    // =========================================================================
    // 2. 日英文字マッピング・音韻変換ユーティリティ
    // =========================================================================
    const KANA_TO_EN_MAP = {
      "あ": ["A"], "い": ["I", "E"], "う": ["U", "W"], "え": ["E"], "お": ["O"],
      "か": ["K", "C"], "き": ["K"], "く": ["K", "Q", "C"], "け": ["K"], "こ": ["K", "C"],
      "が": ["G"], "ぎ": ["G"], "ぐ": ["G"], "げ": ["G"], "ご": ["G"],
      "さ": ["S"], "し": ["S", "C"], "す": ["S"], "せ": ["S", "C"], "そ": ["S"],
      "ざ": ["Z"], "じ": ["J", "Z"], "ず": ["Z"], "ぜ": ["Z"], "ぞ": ["Z"],
      "た": ["T"], "ち": ["C", "T"], "つ": ["T"], "て": ["T"], "と": ["T"],
      "だ": ["D"], "ぢ": ["D", "J"], "づ": ["D", "Z"], "で": ["D"], "ど": ["D"],
      "な": ["N"], "に": ["N"], "ぬ": ["N"], "ね": ["N"], "の": ["N"],
      "は": ["H"], "ひ": ["H"], "ふ": ["F", "H"], "へ": ["H"], "ほ": ["H"],
      "ば": ["B", "V"], "び": ["B", "V"], "ぶ": ["B", "V"], "べ": ["B", "V"], "ぼ": ["B", "V"],
      "ぱ": ["P"], "ぴ": ["P"], "ぷ": ["P"], "ぺ": ["P"], "ぽ": ["P"],
      "ま": ["M"], "み": ["M"], "む": ["M"], "め": ["M"], "も": ["M"],
      "や": ["Y"], "ゆ": ["Y"], "よ": ["Y"],
      "ら": ["R", "L"], "り": ["R", "L"], "る": ["R", "L"], "れ": ["R", "L"], "ろ": ["R", "L"],
      "わ": ["W"], "を": ["W", "O"], "ん": ["N"]
    };

    const EN_TO_KANA_ROW_MAP = {
      "A": { label: "あ行", chars: ["あ", "い", "う", "え", "お"] },
      "B": { label: "ば行", chars: ["ば", "び", "ぶ", "べ", "ぼ"] },
      "C": { label: "か・さ行", chars: ["か", "き", "く", "け", "こ", "さ", "し", "す", "せ", "そ", "ち"] },
      "D": { label: "だ行", chars: ["だ", "ぢ", "づ", "で", "ど"] },
      "E": { label: "え・い行", chars: ["え", "い"] },
      "F": { label: "ふ・は行", chars: ["ふ", "は", "ひ", "へ", "ほ"] },
      "G": { label: "が行", chars: ["が", "ぎ", "ぐ", "げ", "ご"] },
      "H": { label: "は行", chars: ["は", "ひ", "ふ", "へ", "ほ"] },
      "I": { label: "い行", chars: ["い", "あ"] },
      "J": { label: "じ・じゃ行", chars: ["じ", "じゃ", "じゅ", "じょ"] },
      "K": { label: "か行", chars: ["か", "き", "く", "け", "こ"] },
      "L": { label: "ら行", chars: ["ら", "り", "る", "れ", "ろ"] },
      "M": { label: "ま行", chars: ["ま", "み", "む", "め", "も"] },
      "N": { label: "な行", chars: ["な", "に", "ぬ", "ね", "の"] },
      "O": { label: "お行", chars: ["お", "を"] },
      "P": { label: "ぱ行", chars: ["ぱ", "ぴ", "ぷ", "ぺ", "ぽ"] },
      "Q": { label: "く・か行", chars: ["く", "か", "き", "け", "こ"] },
      "R": { label: "ら行", chars: ["ら", "り", "る", "れ", "ろ"] },
      "S": { label: "さ行", chars: ["さ", "し", "す", "せ", "そ"] },
      "T": { label: "た行", chars: ["た", "ち", "つ", "て", "と"] },
      "U": { label: "う行", chars: ["う"] },
      "V": { label: "ば行", chars: ["ば", "び", "ぶ", "べ", "ぼ"] },
      "W": { label: "わ行", chars: ["わ", "う", "を"] },
      "X": { label: "え・ざ行", chars: ["え", "ざ", "じ", "ず", "ぜ", "ぞ"] },
      "Y": { label: "や行", chars: ["や", "ゆ", "よ"] },
      "Z": { label: "ざ行", chars: ["ざ", "じ", "ず", "ぜ", "ぞ"] }
    };

    const SMALL_TO_NORMAL_KANA = {
      "ぁ": "あ", "ぃ": "い", "ぅ": "う", "ぇ": "え", "ぉ": "お",
      "ゃ": "や", "ゅ": "ゆ", "ょ": "よ", "っ": "つ", "ゎ": "わ"
    };

    const VOWEL_MAP = {
      "あ": "あ", "か": "あ", "が": "あ", "さ": "あ", "ざ": "あ", "た": "あ", "だ": "あ", "な": "あ", "は": "あ", "ば": "あ", "ぱ": "あ", "ま": "あ", "や": "あ", "ら": "あ", "わ": "あ",
      "い": "い", "き": "い", "ぎ": "い", "し": "い", "じ": "い", "ち": "い", "ぢ": "い", "に": "い", "ひ": "い", "び": "い", "ぴ": "い", "み": "い", "り": "い",
      "う": "う", "く": "う", "ぐ": "う", "す": "う", "ず": "う", "つ": "う", "づ": "う", "ぬ": "う", "ふ": "う", "ぶ": "う", "ぷ": "う", "む": "う", "ゆ": "う", "る": "う",
      "え": "え", "け": "え", "げ": "え", "せ": "え", "ぜ": "え", "て": "え", "で": "え", "ね": "え", "へ": "え", "べ": "え", "ぺ": "え", "め": "え", "れ": "え",
      "お": "お", "こ": "お", "ご": "お", "そ": "お", "ぞ": "お", "と": "お", "ど": "お", "の": "お", "ほ": "お", "ぼ": "お", "ぽ": "お", "も": "お", "よ": "お", "ろ": "お", "を": "お"
    };

    // カタカナをひらがなへ変換
    function katakanaToHiragana(str) {
      return str.replace(/[\u30a1-\u30f6]/g, (match) =>
        String.fromCharCode(match.charCodeAt(0) - 0x60)
      );
    }

    // 漢字→ひらがな逆引き辞書を内蔵データから自動構築 + 一般的な単語も補完
    const KANJI_READING_LOOKUP = new Map();
    RAW_KNOWLEDGE_DATA.forEach(([display, reading]) => {
      if (!/^[A-Za-z\s-]+$/.test(display)) {
        KANJI_READING_LOOKUP.set(display, reading);
      }
    });

    // 追加のよく使われる日本語漢字ワード辞書（プレイヤー入力補助用）
    const EXTRA_PLAYER_KANJI = {
      "花": "はな", "桜": "さくら", "山": "やま", "川": "かわ", "海": "うみ", "空": "そら",
      "太陽": "たいよう", "月": "つき", "星": "ほし", "雨": "あめ", "雪": "ゆき", "風": "かぜ",
      "雲": "くも", "雷": "かみなり", "虹": "にじ", "森": "もり", "林": "はやし", "木": "き",
      "水": "みず", "火": "ひ", "土": "つち", "金": "きん", "石": "いし", "砂": "すな",
      "犬": "いぬ", "猫": "ねこ", "鳥": "とり", "魚": "さかな", "馬": "うま", "牛": "うし",
      "虎": "とら", "竜": "りゅう", "龍": "りゅう", "狐": "きつね", "狸": "たぬき", "熊": "くま",
      "兎": "うさぎ", "狼": "おおかみ", "象": "ぞう", "獅子": "しし", "鷹": "たか", "鷲": "わし",
      "東京": "とうきょう", "日本": "にほん", "世界": "せかい", "宇宙": "うちゅう", "未来": "みらい",
      "歴史": "れきし", "科学": "かがく", "音楽": "おんがく", "映画": "えいが", "読書": "どくしょ",
      "時計": "とけい", "電車": "でんしゃ", "新幹線": "しんかんせん", "飛行機": "ひこうき",
      "学校": "がっこう", "先生": "せんせい", "友達": "ともだち", "家族": "かぞく", "言葉": "ことば",
      "愛": "あい", "夢": "ゆめ", "希望": "きぼう", "勇気": "ゆうき", "平和": "へいわ"
    };
    Object.entries(EXTRA_PLAYER_KANJI).forEach(([k, v]) => KANJI_READING_LOOKUP.set(k, v));

    // 日本語ひらがな文字列から末尾の有効文字（1文字）を取得
    function getLastEffectiveKana(hira) {
      let cleaned = hira.replace(/[・\s！？!?.。、]/g, "");
      if (!cleaned) return "";

      let lastChar = cleaned[cleaned.length - 1];
      if (lastChar === "ー" && cleaned.length >= 2) {
        let prev = cleaned[cleaned.length - 2];
        prev = SMALL_TO_NORMAL_KANA[prev] || prev;
        return VOWEL_MAP[prev] || prev;
      }
      return SMALL_TO_NORMAL_KANA[lastChar] || lastChar;
    }

    // ひらがな1文字から次の制約オブジェクトを生成
    function createConstraintFromKana(kana) {
      const enLetters = KANA_TO_EN_MAP[kana] || ["A"];
      return {
        jaLabel: kana,
        jaAllowedChars: [kana],
        enLabel: enLetters[0],
        enAllowedChars: enLetters
      };
    }

    // 英単語末尾アルファベット（大文字1文字）から次の制約オブジェクトを生成
    function createConstraintFromEn(enChar) {
      const upper = enChar.toUpperCase();
      const rowInfo = EN_TO_KANA_ROW_MAP[upper] || { label: "あ行", chars: ["あ", "い", "う", "え", "お"] };
      return {
        jaLabel: rowInfo.label,
        jaAllowedChars: rowInfo.chars,
        enLabel: upper,
        enAllowedChars: [upper]
      };
    }

    // 整理済みAI辞書オブジェクトの生成
    const AI_DICTIONARY = RAW_KNOWLEDGE_DATA.map(([word, reading, subtext, genre, trivia]) => {
      const isEnglish = /^[A-Za-z\s-]+$/.test(word);
      if (isEnglish) {
        const cleanEn = word.replace(/[^A-Za-z]/g, "");
        const firstEn = cleanEn[0].toUpperCase();
        const lastEn = cleanEn[cleanEn.length - 1].toUpperCase();
        return {
          word,
          lang: "EN",
          normalizedKey: cleanEn.toLowerCase(),
          startEn: firstEn,
          startJaChars: [],
          nextConstraint: createConstraintFromEn(lastEn),
          subtext,
          genre,
          trivia
        };
      } else {
        const hira = katakanaToHiragana(reading);
        const firstKana = SMALL_TO_NORMAL_KANA[hira[0]] || hira[0];
        const lastKana = getLastEffectiveKana(hira);
        return {
          word,
          lang: "JP",
          normalizedKey: hira,
          startEn: null,
          startJaChars: [firstKana],
          nextConstraint: createConstraintFromKana(lastKana),
          subtext: `${hira} / ${subtext}`,
          genre,
          trivia
        };
      }
    });

    // =========================================================================
    // 3. ゲーム状態 & ローカルストレージ管理
    // =========================================================================
    const STORAGE_KEY = "ai_shiritori_offline_best_v1";

    let state = {
      turn: 1,
      completedTurns: 0,
      currentWord: "しりとり",
      currentSubtext: "しりとり / Word Chain",
      constraint: createConstraintFromKana("り"),
      usedKeys: new Set(["しりとり"]),
      history: [],
      isProcessing: false,
      isGameOver: false,
      lastPlayerWord: ""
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
      } catch {}
    }

    function refreshBestDisplays() {
      const best = getBestTurns();
      document.getElementById("titleBestTurns").textContent = best;
      document.getElementById("headerBestTurns").textContent = best;
      const sub = document.getElementById("titleBestSubtitle");
      sub.textContent = best > 0
        ? `これまでの最高到達記録：${best} ターン！`
        : "まだ記録がありません。最初の挑戦へ！";
    }

    // =========================================================================
    // 4. 画面遷移・UI更新
    // =========================================================================
    function startGame() {
      state = {
        turn: 1,
        completedTurns: 0,
        currentWord: "しりとり",
        currentSubtext: "しりとり / Word Chain",
        constraint: createConstraintFromKana("り"),
        usedKeys: new Set(["しりとり", "shiritori"]),
        history: [
          {
            actor: "AI",
            turnLabel: "START",
            lang: "JP",
            word: "しりとり",
            subtext: "しりとり / Word Chain",
            genre: "基本ルール",
            trivia: "日本語でも英単語でもOK！「り」または「R」から始まる言葉（例：りんご、Rabbit、河(River)など）を入力してください！",
            nextBadgeText: "「り」または「R」"
          }
        ],
        isProcessing: false,
        isGameOver: false,
        lastPlayerWord: ""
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
      const c = state.constraint;
      document.getElementById("currentTurnDisplay").textContent = state.turn;
      document.getElementById("lastWordSummary").textContent = `${state.currentWord}（${state.currentSubtext}）`;
      document.getElementById("nextJaBadge").textContent = c.jaLabel;
      document.getElementById("nextEnBadge").textContent = c.enLabel;
      document.getElementById("wordInput").placeholder = `「${c.jaLabel}」か「${c.enLabel}」で始まる言葉...`;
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
          <div class="max-w-[90%] border rounded-2xl p-3 shadow-xs ${cardStyle}">
            <div class="flex items-center justify-between gap-2 mb-1 flex-wrap">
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
            <div class="text-base sm:text-lg font-black leading-snug break-words">
              ${escapeHtml(item.word)}
            </div>
            <div class="text-[11px] font-medium ${readingColor} mb-1">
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

      requestAnimationFrame(() => {
        container.scrollTop = container.scrollHeight;
      });
    }

    // =========================================================================
    // 5. プレイヤー入力解析＆オフラインAI思考エンジン
    // =========================================================================
    function parsePlayerInput(rawInput) {
      const trimmed = rawInput.trim();

      // 「花(Flower)」や「りんご（Apple）」形式の解析
      const parenMatch = trimmed.match(/^(.+?)\s*[\(（]\s*([A-Za-z][A-Za-z\s-]*)\s*[\)）]$/);
      if (parenMatch) {
        const enPart = parenMatch[2].trim();
        const cleanEn = enPart.replace(/[^A-Za-z]/g, "");
        return {
          ok: true,
          lang: "EN",
          displayWord: trimmed,
          normalizedKey: cleanEn.toLowerCase(),
          firstChar: cleanEn[0].toUpperCase(),
          lastChar: cleanEn[cleanEn.length - 1].toUpperCase(),
          subtext: `${parenMatch[1].trim()} / English`
        };
      }

      // 純粋な英単語の解析 (例: Flower, Apple, Sun)
      if (/^[A-Za-z][A-Za-z\s-]*$/.test(trimmed)) {
        const cleanEn = trimmed.replace(/[^A-Za-z]/g, "");
        if (cleanEn.length < 2) {
          return { ok: false, errorType: "too_short", message: "2文字以上の英単語を入力してください！" };
        }
        // 内蔵辞書に意味があれば取得
        const dictHit = AI_DICTIONARY.find(d => d.lang === "EN" && d.normalizedKey === cleanEn.toLowerCase());
        return {
          ok: true,
          lang: "EN",
          displayWord: trimmed,
          normalizedKey: cleanEn.toLowerCase(),
          firstChar: cleanEn[0].toUpperCase(),
          lastChar: cleanEn[cleanEn.length - 1].toUpperCase(),
          subtext: dictHit ? dictHit.subtext : "English Word",
          trivia: dictHit ? dictHit.trivia : null
        };
      }

      // 辞書登録済みの漢字ワードかチェック
      if (KANJI_READING_LOOKUP.has(trimmed)) {
        const hira = katakanaToHiragana(KANJI_READING_LOOKUP.get(trimmed));
        const firstKana = SMALL_TO_NORMAL_KANA[hira[0]] || hira[0];
        const lastKana = getLastEffectiveKana(hira);
        const dictHit = AI_DICTIONARY.find(d => d.word === trimmed);
        return {
          ok: true,
          lang: "JP",
          displayWord: trimmed,
          normalizedKey: hira,
          firstChar: firstKana,
          lastChar: lastKana,
          subtext: dictHit ? dictHit.subtext : `${hira} / 日本語`,
          trivia: dictHit ? dictHit.trivia : null
        };
      }

      // ひらがな・カタカナのみの日本語入力チェック
      if (/^[\u3041-\u3096\u30a1-\u30f6ー・\s]+$/.test(trimmed)) {
        const hira = katakanaToHiragana(trimmed).replace(/[・\s]/g, "");
        if (hira.length < 2) {
          return { ok: false, errorType: "too_short", message: "2文字以上の言葉を入力してください！" };
        }
        const firstKana = SMALL_TO_NORMAL_KANA[hira[0]] || hira[0];
        const lastKana = getLastEffectiveKana(hira);
        const dictHit = AI_DICTIONARY.find(d => d.lang === "JP" && d.normalizedKey === hira);
        return {
          ok: true,
          lang: "JP",
          displayWord: trimmed,
          normalizedKey: hira,
          firstChar: firstKana,
          lastChar: lastKana,
          subtext: dictHit ? dictHit.subtext : `${hira} / 日本語`,
          trivia: dictHit ? dictHit.trivia : null
        };
      }

      // 未登録の漢字が含まれている場合の優しい案内
      return {
        ok: false,
        errorType: "kanji_reading_needed",
        message: "漢字は「ひらがな」「カタカナ」または「漢字(英単語)」の形で入力してください！"
      };
    }

    // AIの次の言葉を選出（内蔵知識データベース＋フォールバック生成）
    function selectAiReplyWord(nextConstraint) {
      // 1. 未使用かつ頭文字条件（日本語または英語）を満たす候補を抽出
      const candidates = AI_DICTIONARY.filter((entry) => {
        if (state.usedKeys.has(entry.normalizedKey)) return false;
        if (entry.lang === "JP") {
          return entry.startJaChars.some(ch => nextConstraint.jaAllowedChars.includes(ch));
        } else {
          return nextConstraint.enAllowedChars.includes(entry.startEn);
        }
      });

      if (candidates.length > 0) {
        // シャッフルしてランダム性を出しつつ知的な語を選出
        const picked = candidates[Math.floor(Math.random() * candidates.length)];
        return picked;
      }

      // 2. 万が一その文字の辞書ストックが尽きた場合のスマート・フォールバック英単語/語彙
      const fallbackEnBank = {
        A: ["Astronaut", "Atmosphere", "Algorithm", "Adventure"],
        B: ["Biosphere", "Botany", "Balance", "Beacon"],
        C: ["Catalyst", "Chronicle", "Constellation", "Curiosity"],
        D: ["Dimension", "Discovery", "Dynamo", "Daybreak"],
        E: ["Evolution", "Equinox", "Ecosystem", "Energy"],
        F: ["Frequency", "Frontier", "Formula", "Fossil"],
        G: ["Geosphere", "Geometry", "Glacier", "Genesis"],
        H: ["Hemisphere", "Hypothesis", "Heritage", "Habitat"],
        I: ["Infinity", "Innovation", "Isotope", "Illumination"],
        J: ["Jubilee", "Junction", "Journal", "Jewel"],
        K: ["Kinetic", "Knowledge", "Keystone", "Kelvin"],
        L: ["Longitude", "Latitude", "Labyrinth", "Luminance"],
        M: ["Molecule", "Momentum", "Magnitude", "Mirage"],
        N: ["Neutron", "Navigation", "Nectar", "Nocturne"],
        O: ["Observatory", "Odyssey", "Organism", "Oasis"],
        P: ["Pendulum", "Phenomenon", "Particle", "Pioneer"],
        Q: ["Quasar", "Quest", "Quadrant", "Quill"],
        R: ["Relativity", "Resonance", "Radiance", "Reflection"],
        S: ["Symmetry", "Satellite", "Synthesis", "Solstice"],
        T: ["Trajectory", "Tectonics", "Twilight", "Theorem"],
        U: ["Umbra", "Utopia", "Unison", "Unity"],
        V: ["Velocity", "Vortex", "Venture", "Verdant"],
        W: ["Wavelength", "Wilderness", "Whirlwind", "Wonder"],
        X: ["Xylophone", "Xylem", "Xenolith"],
        Y: ["Yearbook", "Yonder", "Yield"],
        Z: ["Zenith", "Zodiac", "Zone"]
      };

      const targetEn = nextConstraint.enLabel || "A";
      const pool = fallbackEnBank[targetEn] || fallbackEnBank["A"];
      for (const word of pool) {
        const key = word.toLowerCase();
        if (!state.usedKeys.has(key)) {
          const lastEn = word[word.length - 1].toUpperCase();
          return {
            word,
            lang: "EN",
            normalizedKey: key,
            nextConstraint: createConstraintFromEn(lastEn),
            subtext: `${word} / 専門・学術英単語`,
            genre: "英単語・学術",
            trivia: `「${targetEn}」から始まる高度な英単語です。次の文字へ繋ぎましょう！`
          };
        }
      }

      return null;
    }

    async function handleWordSubmit(e) {
      e.preventDefault();
      if (state.isProcessing || state.isGameOver) return;

      const inputEl = document.getElementById("wordInput");
      const rawWord = inputEl.value.trim();

      if (!rawWord) {
        showToast("言葉を入力してください！", "warn");
        return;
      }

      const parsed = parsePlayerInput(rawWord);
      if (!parsed.ok) {
        showToast(parsed.message, "warn");
        inputEl.focus();
        return;
      }

      // 頭文字の一致チェック
      const c = state.constraint;
      const isStartValid = parsed.lang === "JP"
        ? c.jaAllowedChars.includes(parsed.firstChar)
        : c.enAllowedChars.includes(parsed.firstChar);

      if (!isStartValid) {
        showToast(
          `「${c.jaLabel}」または「${c.enLabel}」で始まる言葉を入力してください！`,
          "warn"
        );
        inputEl.focus();
        return;
      }

      // 重複チェック
      if (state.usedKeys.has(parsed.normalizedKey)) {
        endGame(
          state.turn - 1,
          `「${parsed.displayWord}」は既に使われた言葉です！（同じ言葉の使用）`
        );
        return;
      }

      // 日本語「ん」終わりチェック（英単語の「N」終わりはセーフ！）
      if (parsed.lang === "JP" && parsed.lastChar === "ん") {
        state.history.push({
          actor: "PLAYER",
          turnLabel: `TURN ${state.turn}`,
          lang: "JP",
          word: parsed.displayWord,
          subtext: parsed.subtext,
          genre: "プレイヤー",
          trivia: parsed.trivia || "",
          nextBadgeText: "ん（終了）"
        });
        renderTimeline();
        endGame(
          state.turn - 1,
          `日本語「${parsed.displayWord}」の最後が『ん』で終わりました！`
        );
        return;
      }

      // プレイヤーの言葉が成立！
      setProcessing(true);

      const playerNextConstraint = parsed.lang === "JP"
        ? createConstraintFromKana(parsed.lastChar)
        : createConstraintFromEn(parsed.lastChar);

      state.usedKeys.add(parsed.normalizedKey);
      state.lastPlayerWord = parsed.displayWord;

      const playerTriviaNote = parsed.trivia
        ? parsed.trivia
        : (parsed.lang === "EN" && parsed.lastChar === "N"
          ? "英単語の『N』終わりはセーフ！次は『N』または『な行』へ繋がります。"
          : "");

      state.history.push({
        actor: "PLAYER",
        turnLabel: `TURN ${state.turn}`,
        lang: parsed.lang,
        word: parsed.displayWord,
        subtext: parsed.subtext,
        genre: parsed.lang === "EN" ? "英単語" : "日本語",
        trivia: playerTriviaNote,
        nextBadgeText: `「${playerNextConstraint.jaLabel}」または「${playerNextConstraint.enLabel}」`
      });

      renderTimeline();

      // リアルな思考間合い（350ms）のあとAIが返答
      await new Promise(res => setTimeout(res, 350));

      const aiReply = selectAiReplyWord(playerNextConstraint);
      if (!aiReply) {
        setProcessing(false);
        endGame(
          state.turn,
          "AIの膨大な辞書を出し尽くしました！あなたの完全勝利です！"
        );
        return;
      }

      state.usedKeys.add(aiReply.normalizedKey);
      state.currentWord = aiReply.word;
      state.currentSubtext = aiReply.subtext;
      state.constraint = aiReply.nextConstraint;

      state.history.push({
        actor: "AI",
        turnLabel: `TURN ${state.turn}`,
        lang: aiReply.lang,
        word: aiReply.word,
        subtext: aiReply.subtext,
        genre: aiReply.genre,
        trivia: aiReply.trivia,
        nextBadgeText: `「${aiReply.nextConstraint.jaLabel}」または「${aiReply.nextConstraint.enLabel}」`
      });

      state.completedTurns = state.turn;
      state.turn += 1;

      inputEl.value = "";
      setProcessing(false);
      renderTimeline();
      updateHeaderUI();

      if (state.completedTurns % 10 === 0) {
        showToast(`🎉 祝・${state.completedTurns}ターン突破！日英の語彙力が凄いです！`, "success");
      }
    }

    // =========================================================================
    // 6. ゲーム終了・SNSシェア・UI補助
    // =========================================================================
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

      const prevBest = getBestTurns();
      const isNewRecord = state.completedTurns > prevBest && state.completedTurns > 0;
      if (isNewRecord) {
        saveBestTurns(state.completedTurns);
      }

      document.getElementById("resultTurnCount").textContent = state.completedTurns;
      document.getElementById("endReasonBadge").textContent = reason;

      const badge = document.getElementById("newRecordBadge");
      if (isNewRecord) {
        badge.classList.remove("hidden");
      } else {
        badge.classList.add("hidden");
      }

      const chipsBox = document.getElementById("resultWordChips");
      chipsBox.innerHTML = "";
      document.getElementById("totalWordsCount").textContent = `全 ${state.history.length} 語`;

      state.history.forEach((h, idx) => {
        const chip = document.createElement("span");
        const isAI = h.actor === "AI";
        chip.className = `inline-flex items-center gap-1 px-2 py-0.5 rounded-lg text-[11px] font-bold border ${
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

      banner.className = "fixed top-24 left-1/2 -translate-x-1/2 z-50 w-[90%] max-w-[420px] px-4 py-2.5 rounded-2xl shadow-xl text-xs font-bold text-center transition-all ";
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
      }, 3000);
    }

    refreshBestDisplays();
  </script>
</body>
</html>
