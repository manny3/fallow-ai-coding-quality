---
theme: seriph
title: Fallow：AI 產碼後的品質閘門
info: |
  ## Fallow × AI Coding 教學簡報
  從「能跑」到「能維護」——AI 寫完之後的確定性品質閘門。
  15 分鐘繁體中文研究版｜內容以 docs.fallow.tools 官方文件為主。
class: text-center
# highlighter: shiki
# lineNumbers: false
# drawings:
  # persist: false
transition: slide-left
mdc: true
fonts:
  sans: Noto Sans TC
  serif: Noto Serif TC
  mono: Fira Code
---

# Fallow

<div class="pt-8 opacity-80 text-lg">
<!-- AI 產生 <span class="opacity-50">→</span> 快速成形 <span class="mx-2">·</span>
Fallow 檢查 <span class="opacity-50">→</span> 確定性證據 <span class="mx-2">·</span> -->
codebase intelligence for TypeScript and JavaScript
</div>

<div class="abs-bl mx-14 my-12 text-sm opacity-60 text-left">
  2026-06-07
</div>

<!--
開場（約 40 秒）：

各位好，今天這 15 分鐘要談的主題是「AI 寫完程式碼之後，怎麼確認它還能維護」。

過去兩年，AI coding 的重點都放在「能不能寫出來」。但當 AI 真的能一口氣產出一整個功能之後，真正的問題其實是下一句——「AI 寫得快」不是終點，「AI 寫完後仍可維護」才是下一個問題。

Fallow 就是專門站在這個位置的工具：它不是幫你寫程式，而是 AI 產碼之後，幫你做品質把關的那道閘門。等一下我會帶大家看它的原理、它檢查什麼、跟 linter 差在哪，最後怎麼把它接進團隊和 AI agent 的工作流。
-->

---
layout: default
---

# 為什麼現在需要 Fallow？

<div class="opacity-70 mb-6">AI coding agent 讓「產出程式碼」變得太快，品質審查反而成為瓶頸</div>

AI 已經從「補完一行」走向「代理完成一個任務」：

- **OpenAI Codex** — 雲端軟體工程 agent，可並行處理任務、修 bug、提出 PR
- **GitHub Copilot coding agent** — 非同步、自治的背景 agent，能接 issue、自動開 PR
- **問題轉移**：重點不再是「能不能寫出來」，而是「**誰來確認它沒有堆技術債**」

<div class="grid grid-cols-3 gap-4 mt-8 text-center">
  <div class="p-3 rounded bg-gray-400 bg-opacity-10">人手 / IDE 補完<br><span class="text-sm opacity-60">線性速度</span></div>
  <div class="p-3 rounded bg-blue-400 bg-opacity-15">Coding Agent<br><span class="text-sm opacity-60">並行、指數級產出</span></div>
  <div class="p-3 rounded bg-red-400 bg-opacity-15">審查速度<br><span class="text-sm opacity-60">若沒跟上 → 瓶頸</span></div>
</div>



<!--
（約 60 秒）

先說背景，為什麼是「現在」需要這種工具。

關鍵變化是：AI 已經從「幫你補完一行」進化到「代理你完成一整個任務」。OpenAI 的 Codex 是雲端的軟體工程 agent，可以並行跑很多任務、修 bug、直接提 PR；GitHub 的 Copilot coding agent 更是去年九月正式 GA，可以非同步地在背景接 issue、自己開 PR。

這帶來一個微妙的轉移：以前我們煩惱的是「AI 寫不寫得出來」，現在寫得出來了，煩惱變成「誰來確認這些自動產生的程式碼沒有偷偷堆技術債」。

請看下面這張圖——人手寫程式是線性速度，coding agent 是並行、接近指數級的產出。但我們的「審查速度」沒有變快。當產出遠遠超過審查，技術債不是消失，而是被自動化「放大」了。這就是 Fallow 要解決的缺口。
-->

---
layout: default
---

# 核心痛點：能跑 ≠ 能維護

<div class="opacity-70 mb-6">AI 初版常常很快可 demo，但長期維護風險藏在 codebase 結構裡</div>

<div class="grid grid-cols-2 gap-5 mt-2">
  <div class="p-4 rounded border border-gray-500 border-opacity-30">
    <div class="text-red-400 font-bold">💀 Dead Code</div>
    <div class="text-sm opacity-80 mt-1">舊函式、未使用檔案、孤兒 export 沒人清</div>
  </div>
  <div class="p-4 rounded border border-gray-500 border-opacity-30">
    <div class="text-orange-400 font-bold">👯 Duplicate Code</div>
    <div class="text-sm opacity-80 mt-1">相似邏輯散在不同元件，改一處漏一處</div>
  </div>
  <div class="p-4 rounded border border-gray-500 border-opacity-30">
    <div class="text-purple-400 font-bold">🔄 Circular Deps</div>
    <div class="text-sm opacity-80 mt-1">A → B → C → A，模組邊界逐漸失控</div>
  </div>
  <div class="p-4 rounded border border-gray-500 border-opacity-30">
    <div class="text-blue-400 font-bold">🧩 Complexity</div>
    <div class="text-sm opacity-80 mt-1">單一函式塞太多判斷，測試與修改都變難</div>
  </div>
</div>


<!--
（約 60 秒）

「能跑」跟「能維護」是兩件事。AI 產的初版常常很快就能 demo，畫面跑得起來、功能看起來對。但長期維護的風險，是藏在 codebase 的「結構」裡，肉眼在單一檔案上看不出來。

最常見的四種「看起來正常」的壞味道：

第一，Dead Code——AI 改版時留下的舊函式、沒人 import 的檔案、孤兒 export，越堆越多。
第二，Duplicate Code——AI 很容易把相似邏輯複製到不同元件，結果改一個地方、漏掉另外三個。
第三，Circular Dependencies——A 依賴 B、B 依賴 C、C 又回頭依賴 A，模組邊界慢慢失控。
第四，Complexity——單一函式塞了太多判斷分支，之後要測、要改都很痛。

這四個是等一下 Fallow 主要檢查的對象。今天的目標不是要你背指令，而是讓你「看懂為什麼」AI 寫完之後要跑這道檢查。
-->

---
layout: two-cols-header
---

# Fallow 是什麼？

<div class="opacity-70 mb-4">一句話：JS/TS 的 codebase intelligence——不是 AI，也不只是 linter</div>

::left::

**Deterministic Codebase Intelligence**

把 JavaScript / TypeScript repo 產一份品質報告：

- health score（健康分數）
- changed-code risk（變更風險）
- hotspots（熱點）
- duplication（重複）
- architecture issues（架構問題）
- dependency hygiene（依賴衛生）
- cleanup opportunities（清理機會）

::right::

<div class="grid grid-cols-2 gap-3 mt-2">
  <div class="p-3 rounded bg-green-400 bg-opacity-10"><b>No AI</b><br><span class="text-sm opacity-70">分析器內部不使用 AI</span></div>
  <div class="p-3 rounded bg-orange-400 bg-opacity-10"><b>Rust</b><br><span class="text-sm opacity-70">Rust-native／零設定／sub-second</span></div>
  <div class="p-3 rounded bg-blue-400 bg-opacity-10"><b>Static</b><br><span class="text-sm opacity-70">免費開源靜態分析層</span></div>
  <div class="p-3 rounded bg-purple-400 bg-opacity-10"><b>Runtime</b><br><span class="text-sm opacity-70">可選的生產執行證據層</span></div>
</div>

<div class="mt-5 text-sm opacity-80">
核心定位：讓 <b>人類、AI agent</b> 都能讀同一份文件做修正。
</div>

::bottom::

<!--
（約 60 秒）

那 Fallow 到底是什麼？一句話：它是 JavaScript / TypeScript 的「codebase intelligence」。它不是 AI，也不只是 linter。

它做的事情是：把你整個 repo 轉成一份可信的品質報告。包含整體的 health score、這次變更帶來的風險、複雜度熱點、重複程式碼、架構問題、依賴衛生、以及可以清理的機會。

右邊四個關鍵字幫大家記住它的特性：
No AI——很重要，它的分析器內部「不用」AI，所以結果是確定性的、可重現的。
Rust——它是 Rust 寫的原生工具，零設定、通常在一秒內跑完。
Static——免費開源的靜態分析層，這是今天的主角。
Runtime——另外有一層可選的「生產執行證據」，付費功能，等一下會解釋差別。

它最核心的定位是：產出一份「結構化證據」，讓人類、CI pipeline、還有 AI agent 三方都能讀同一份東西。這點在後面接 AI 重構時特別關鍵。
-->

---
layout: default
---

# 原理：不是「問 AI 覺得哪裡怪」

<div class="opacity-70 mb-6">Fallow 先建立可追蹤的程式結構，再做「圖層級」分析</div>

<div class="grid grid-cols-2 gap-8">

<div>
<div class="text-center text-amber-500 font-bold mb-2">❓ LLM Code Review</div>

```mermaid {scale: 0.62}
flowchart TD
  A[Source Code] --> B[LLM]
  B --> C["『我覺得這裡怪怪的…』"]
```

<div class="text-sm opacity-70 mt-2">適合語意輔助判斷，但語言模型有隨機性，<br/><b>容易受 prompt、上下文、你給它的方向影響</b>。</div>
</div>

<div>
<div class="text-center text-green-500 font-bold mb-2">✓ Fallow Static Analysis</div>

```mermaid {scale: 0.62}
flowchart TD
  A[Source Code] --> B["AST / Oxc parser"]
  B --> C[Module Graph]
  C --> D[Evidence Report]
```

<div class="text-sm opacity-70 mt-2">每個 finding 都可追溯到<br/><b>import 誰、誰 export 什麼、哪個檔案從 entry point 走不到</b>。</div>
</div>

</div>

<div class="mt-6 text-sm opacity-80 text-center">
LLM 適合補充判斷；Fallow 適合產生穩定、可驗證的品質報告。
</div>



<!--
（約 70 秒）

接下來進到原理，這也是今天加深的重點之一。

左邊是大家比較熟悉的 LLM code review：把原始碼丟給語言模型，它讀一讀，告訴你「我覺得這裡怪怪的」。這很有用，適合補充人類判斷、抓一些語意層面的問題。但它有個本質限制——語言模型有隨機性，同一段程式碼問兩次可能給不同答案。這種東西很難當作「穩定的品質閘門」，你沒辦法在 CI 裡用它擋 PR，因為它今天放行、明天可能擋下來。

右邊是 Fallow 的做法。它先用 Oxc 這個 Rust 寫的高速 parser，把原始碼解析成 AST，也就是抽象語法樹。再從 AST 建立出整個專案的「module graph」——誰 import 誰、誰 export 什麼、依賴怎麼連。最後在這張圖上做分析，產出 evidence report。

關鍵差別在最後一句：Fallow 的每一個 finding 都可以追溯到「具體的檔案、具體的 export、具體的依賴路徑，或具體的 clone group」。它不是「我覺得」，而是「這條 import 路徑形成了循環，這裡是證據」。

所以重點不是誰比較聰明，而是——結論能不能被追溯、能不能重現。
-->

---
layout: default
---

# 深入原理：從 AST 到 Module Graph

<div class="opacity-70 mb-10">「圖層級分析」之所以可信，是因為每一步都是機械式的、可重算的

</div>

```mermaid {scale: 0.65}
flowchart LR
  S["📄 *.ts / *.tsx<br>原始碼"] -->|Oxc 解析| AST["🌳 AST<br>抽象語法樹"]
  AST -->|抽出 import / export| G["🕸️ Module Graph<br>誰連到誰"]
  G --> A["圖層級分析<br>reachability · cycles<br>clone groups · complexity"]
  A --> E["📊 Evidence Report<br>(JSON / SARIF)"]
```

<div class="mt-10 text-sm">
  <div>
    <b>為什麼要先建圖？</b><br>
    <span class="opacity-75">單看一個檔案，永遠不知道它有沒有「被別人用到」。只有把整個 repo 連成一張圖、從 entry 點開始走訪，才能判斷哪些節點「走不到」＝ dead code。</span>
  </div>
</div>

<!--
（約 70 秒）

再往下拆一層，讓大家更具體理解「圖層級分析」是怎麼運作的。

流程是這樣：先把每個 .ts、.tsx 檔案用 Oxc 解析成 AST。從 AST 裡，Fallow 把所有的 import 和 export 抽出來，建成一張 module graph——也就是「誰連到誰」的圖。有了這張圖，它就能同時做四件事：算可達性（從進入點走得到哪些檔案）、偵測循環依賴、找出重複的程式碼群組、計算複雜度。這些結果最後匯整成一份 evidence report，格式是 JSON 或 SARIF。

下面兩個問題幫大家建立直覺。

第一，為什麼一定要先「建圖」？因為你單看一個檔案，永遠不知道它有沒有被別人用到。一個 export 在自己檔案裡看起來完全正常，但它可能全專案都沒人 import。只有把整個 repo 連成一張圖，從進入點開始走訪，那些「走不到」的節點，就是 dead code。這是單檔 linter 做不到的。

第二，為什麼說它是確定性的？因為解析、走訪、比對全都是固定演算法，沒有取樣、沒有溫度參數、沒有隨機性。同一份 commit 跑十次，結果一模一樣。正因為這樣，它才有資格當 CI 的品質閘門。
-->

---
layout: default
---

# Module Graph：看整個 Repo 的連結關係

<div class="opacity-70 mb-4">靜態分析回答「什麼連到什麼」；runtime 才回答「實際跑了什麼」</div>

```mermaid {scale: 0.8}
flowchart TD
  ENTRY(["🚪 entry/main.ts"]) --> APP["ui/App.tsx"]
  APP --> TASK["features/task.ts"]
  APP --> API["api/client.ts"]
  TASK --> DATE["utils/date.ts"]
  LEGACY["legacy.ts"]:::dead
  UNUSED["unused.ts"]:::dead
  classDef dead fill:#ef444433,stroke:#ef4444,stroke-dasharray:5 5;
```


<!--
（約 60 秒）

這張圖是 Fallow 的「心智模型」，請大家記住它。

中間這張圖就是剛剛說的 module graph。從進入點 entry/main.ts 出發，連到 App、連到 features、連到 utils、連到 api。這些都是「走得到」的節點。而右下角紅色虛線的 legacy.ts 和 unused.ts，從進入點怎麼走都走不到——這些就是 Fallow 標記出來的可疑 dead code。

這裡帶出一個很重要的分層概念：

藍色的 static intelligence，是免費的那層，回答的是「結構上什麼連到什麼」——可達性、import、export、循環、重複、複雜度。

紫色的 runtime evidence，是可選的付費層，回答的是「上線之後實際跑了什麼」——哪些是熱路徑、哪些是冷路徑。

為什麼需要 runtime？因為靜態分析說「走得到」，不代表「真的會跑」。有些程式碼是動態載入、是 feature flag 控制的。當你要做高風險的刪除時，runtime evidence 給你的是「production 真的沒人跑這段」的刪除信心。今天我們主要聚焦在免費的 static 層。
-->

---
layout: default
---

# 它實際檢查什麼？

<div class="opacity-70 mb-4">四種最適合接在 AI 產碼後面的檢查面向</div>

<div class="grid grid-cols-2 gap-4 text-sm">
  <div class="p-3 rounded border border-red-400 border-opacity-40">
    <div class="font-bold text-red-400">💀 Dead Code</div>
    <code class="text-xs">npx fallow dead-code</code>
    <ul class="mt-1 opacity-80"><li>unused files / exports / types</li><li>unused dependencies</li><li>circular deps / boundary violations</li></ul>
  </div>
  <div class="p-3 rounded border border-orange-400 border-opacity-40">
    <div class="font-bold text-orange-400">👯 Duplication</div>
    <code class="text-xs">npx fallow dupes --mode semantic</code>
    <ul class="mt-1 opacity-80"><li>strict / mild / weak / semantic</li><li>跨檔案 clone group</li><li>抓「複製後微調」的邏輯</li></ul>
  </div>
  <div class="p-3 rounded border border-blue-400 border-opacity-40">
    <div class="font-bold text-blue-400">🧩 Health</div>
    <code class="text-xs">npx fallow health</code>
    <ul class="mt-1 opacity-80"><li>cyclomatic / cognitive complexity</li><li>maintainability index</li><li>hotspots / refactor targets</li></ul>
  </div>
  <div class="p-3 rounded border border-purple-400 border-opacity-40">
    <div class="font-bold text-purple-400">🏛️ Architecture</div>
    <code class="text-xs">fallow init → 設定 boundaries</code>
    <ul class="mt-1 opacity-80"><li>layer import rules</li><li>feature-sliced / hexagonal zones</li><li>再檢查 import 有沒有違規，防止互相亂連</li></ul>
  </div>
</div>



<!--
（約 70 秒）

接下來看它實際的指令。Fallow 有四個最適合接在 AI 產碼後面的檢查面向，全部都是 npx fallow 加一個子指令，零設定就能跑。

第一個，dead-code。跑 npx fallow dead-code，它會找出沒用到的檔案、export、type，沒用到的相依套件，以及循環依賴和邊界違規。這是 AI 改版後最容易堆積的東西。

第二個，dupes，重複偵測。它有四個嚴格度等級：strict、mild、weak，最強的是 semantic。semantic 模式很重要，它能抓到「複製過去之後改了變數名稱」的那種邏輯複製——這正是 AI 最愛做的事。

第三個，health，健康度。它算兩種複雜度：cyclomatic 跟 cognitive，加上 maintainability index，然後排出熱點和最該重構的目標檔案。下一頁我會專門拆解這個分數怎麼算。

第四個，architecture，架構邊界。這個要先用 fallow init 設定規則，例如規定哪些 layer 可以 import 哪些 layer，支援 feature-sliced 或 hexagonal 這類架構，用來防止「架構漂移」。

另外兩個實用提示：如果你已經在用 knip 或 jscpd，可以用 fallow migrate 直接搬遷設定；而加上 --format json，就能輸出機器可讀的報告，這在接 AI 的時候會用到。
-->

---
layout: default
---

# 深入：Health Score 怎麼算？

<div class="opacity-70 mb-3">公式很簡單：<code>score = 100 − Σ(各項扣分)</code>，每項都有「上限」避免單一因素獨大</div>

<div class="grid grid-cols-2 gap-x-8 gap-y-1 text-sm mt-2">
  <div>🔴 Unused dependencies <span class="opacity-50">(max 25)</span></div>
  <div>🔄 Circular dependencies <span class="opacity-50">(max 25)</span></div>
  <div>🧩 Complexity 超標比例 <span class="opacity-50">(max 20)</span></div>
  <div>💀 Dead files <span class="opacity-50">(max 15)</span></div>
  <div>📦 Dead exports <span class="opacity-50">(max 15)</span></div>
  <div>🔧 Maintainability index <span class="opacity-50">(max 15)</span></div>
  <div>🔥 Hotspots（常改又複雜）<span class="opacity-50">(max 10)</span></div>
  <div>📏 Unit size（函式 >60 行）<span class="opacity-50">(max 10)</span></div>
  <div>👯 Duplication（>5% 起算）<span class="opacity-50">(max 10)</span></div>
  <div>🔗 Coupling（高 fan-in）<span class="opacity-50">(max 5)</span></div>
</div>

<div class="grid grid-cols-5 gap-2 mt-5 text-center text-sm">
  <div class="p-2 rounded bg-green-500 bg-opacity-20"><b>A</b><br>85–100<br>優秀</div>
  <div class="p-2 rounded bg-lime-500 bg-opacity-20"><b>B</b><br>70–84<br>良好</div>
  <div class="p-2 rounded bg-yellow-500 bg-opacity-20"><b>C</b><br>55–69<br>尚可</div>
  <div class="p-2 rounded bg-orange-500 bg-opacity-20"><b>D</b><br>40–54<br>差</div>
  <div class="p-2 rounded bg-red-500 bg-opacity-20"><b>F</b><br>&lt;40<br>危急</div>
</div>



<!--
（約 75 秒）

這頁是今天加深的第二個重點：health score 到底怎麼算出來的。很多人看到一個 92 分會問「這分數哪來的、可信嗎」，所以我們把它拆開。

公式本身非常直白：從 100 分開始，把各項扣分加總減掉。重點是每一項都有「上限」，避免某一個問題就把分數扣到見底、失去鑑別力。

你會發現扣最重的兩項，各 25 分，是 unused dependencies 跟 circular dependencies——這透露了 Fallow 的價值觀：它最在意的是「依賴衛生」和「模組邊界」，因為這兩個是最難事後補救、最會拖垮長期維護的東西。接下來 complexity 上限 20，dead files、dead exports、maintainability 各 15，再來是 hotspots、函式行數、重複、耦合，分量遞減。總共 11 項，這裡列了主要的十項。

下面是字母等級：85 分以上是 A、優秀；70 到 84 是 B、良好；55 到 69 是 C、尚可；40 到 54 是 D；低於 40 就是 F、危急。

最後一個提醒很重要：hotspot 這項是「專案相對」的。也就是說 80 分代表的是「你這個專案裡最糟的那一群檔案」，不是跨專案的絕對標準。所以拿不同專案的分數硬比，意義不大；它真正的用途是「同一個專案、重構前後的對照」。
-->

---
layout: default
---

# Fallow vs Linter：互補，不是取代

<div class="opacity-70 mb-4">四種工具解決的是<b>不同層級</b>的問題</div>

<div class="grid grid-cols-4 gap-3 text-sm">
  <div class="p-3 rounded bg-gray-400 bg-opacity-10">
    <div class="font-bold">Formatter</div>
    <div class="text-xs opacity-60">Prettier / Biome</div>
    <div class="my-2 italic opacity-80">這檔案長得一致嗎？</div>
    <ul class="text-xs opacity-75"><li>縮排</li><li>空格 / 分號</li><li>格式一致</li></ul>
  </div>
  <div class="p-3 rounded bg-gray-400 bg-opacity-10">
    <div class="font-bold">Linter</div>
    <div class="text-xs opacity-60">ESLint / oxlint</div>
    <div class="my-2 italic opacity-80">這檔案符合規則嗎？</div>
    <ul class="text-xs opacity-75"><li>local code smell</li><li>規則違反</li></ul>
  </div>
  <div class="p-3 rounded bg-gray-400 bg-opacity-10">
    <div class="font-bold">TypeScript</div>
    <div class="text-xs opacity-60">tsc</div>
    <div class="my-2 italic opacity-80">型別正確嗎？</div>
    <ul class="text-xs opacity-75"><li>types / interface</li><li>generic</li><li>compile errors</li></ul>
  </div>
  <div class="p-3 rounded bg-emerald-400 bg-opacity-15 border border-emerald-400 border-opacity-40">
    <div class="font-bold text-emerald-400">Fallow</div>
    <div class="text-xs opacity-60">Codebase graph</div>
    <div class="my-2 italic opacity-90">整個 repo 結構健康嗎？</div>
    <ul class="text-xs opacity-80"><li>unused exports</li><li>unreachable files</li><li>circular imports</li><li>architecture drift</li></ul>
  </div>
</div>

<div class="mt-6 text-center text-lg">
  Linters 看 <b>檔案</b>。TypeScript 看 <b>型別</b>。Fallow 看 <b>整個 codebase</b>。
</div>
<div class="mt-1 text-center text-sm opacity-70">
  換個說法：linter 管「風格」，formatter 管「一致性」，Fallow 管「<b>相關性 / relevance</b>」。
</div>

<!--
（約 70 秒）

很多人第一個反應是：「這跟我已經在用的 ESLint 有什麼不一樣？」這頁就是要把界線講清楚——它們是互補，不是取代。

從左到右是四個不同層級的工具，每個都在問不同的問題。

Formatter，像 Prettier、Biome，問的是「這個檔案長得一致嗎」——縮排、空格、分號。
Linter，像 ESLint、oxlint，問的是「這個檔案符合規則嗎」——本地的 code smell、規則違反、useEffect 的依賴漏了沒。
TypeScript，tsc，問的是「型別對不對」。
這三個有一個共通點：它們的視野都是「單一檔案」或「型別宣告」。

Fallow 不一樣，它問的是「整個 repo 的結構健康嗎」——有沒有沒用到的 export、走不到的檔案、循環 import、架構漂移。它的視野是「整張圖」，不是單一檔案。

官方文件有一句很精煉的話：「Linters 看檔案，TypeScript 看型別，Fallow 看整個 codebase。」

再換一個更精準的講法：linter 管的是「風格」，formatter 管的是「一致性」，而 Fallow 管的是「相關性」——relevance。也就是「這段程式碼在整個專案裡，到底還有沒有意義、還連不連得上」。這是其他三個工具天生看不到的維度。所以正確的做法是四個一起用，不是二選一。
-->

---
layout: default
---

# Fallow 報告

<div class="opacity-70 mb-3">用「風險 → 行動」翻譯工具輸出，而不是只秀一長串 log</div>

<div class="grid grid-cols-2 gap-6">
<div>

```text
✗ Dead Code
  unused exports: 6
  unused files: 2
  circular dependencies: 1
✗ Duplication
  clone groups: 3
  semantic duplicate blocks: 2
! Health
  complexity hotspots: 2
  refactor targets:
    src/recommendation.ts
    src/render.ts
```

</div>
<div class="flex flex-col justify-center">

<div class="flex items-center gap-3 text-2xl mb-4">
  <span class="px-4 py-2 rounded bg-red-500 bg-opacity-20">Before<br><b class="text-3xl">58</b></span>
  <span>➜</span>
  <span class="px-4 py-2 rounded bg-green-500 bg-opacity-20">After<br><b class="text-3xl">92</b></span>
</div>
<div class="text-sm opacity-50 mb-3">Health score (D ➜ A)</div>

把每一條 finding 翻成一個重構動作：
<div class="text-sm mt-2 opacity-85">
🗑️ unused → <b>刪除</b><br>
👯 clone group → <b>合併</b>抽 helper<br>
🧩 hotspot → <b>拆分</b>函式<br>
🔄 cycle → <b>斷開</b>循環、改單向
</div>

</div>
</div>

<!--
（約 60 秒）

工具會吐出一長串 log，但簡報或 PR review 的時候，直接貼 log 沒人想看。重點是把「報告」翻譯成「風險和行動」。

左邊是一份教學用的範例輸出。Fallow 用記號分級：打叉的是該處理的問題，驚嘆號是提醒。這份報告告訴我們：有 6 個沒用到的 export、2 個 dead 檔案、1 個循環依賴；重複的部分有 3 個 clone group、2 個語意重複區塊；健康度有 2 個複雜度熱點，最該重構的是 recommendation.ts 跟 render.ts。

右邊是溝通的關鍵手法：把抽象的 finding 變成「分數的變化」加「具體的動作」。這個範例從 58 分、D 級，重構後拉到 92 分、A 級。

而每一種 finding 都對應一個明確動作——沒用到的就「刪除」；clone group 就「合併」、抽出共用 helper；複雜度熱點就「拆分」函式；循環依賴就「斷開」、改成單向。

這就是給觀眾或團隊講 Fallow 報告的正確方式：不是秀 log，而是「這裡有什麼風險、我們要做什麼動作、分數會怎麼變」。
-->

---
layout: default
---

# 把 Fallow 報告交給 AI：重構 Prompt

<div class="opacity-70 mb-3">最關鍵的是「限制」：保留功能、分批修改、可驗證</div>

<div class="grid grid-cols-5 gap-4">
<div class="col-span-3 text-sm">

````md
請根據 fallow-report.json 重構這個專案。

目標：
1. 移除 dead code，但不要刪公開 API
   或 demo 需要的入口。
2. 合併重複邏輯，抽出 shared helpers。
3. 把資料處理、狀態更新、DOM render 分離。
4. 降低 complexity hotspots；複雜函式拆小。
5. 解開 circular dependency；保持單向依賴。
6. 不改變使用者看得到的功能、文字與互動。

流程：
- 先列出你會改哪些檔案與原因。
- 每次只改一小組問題。
- 改完執行 npm run build 與 npx fallow。
- 回報 Before / After findings。
````

</div>
<div class="col-span-2 text-sm">

**🛡️ Prompt Guardrails**

- 不要讓 AI 憑感覺重構：**必須引用 Fallow findings**
- 要求**小步**修改，避免一次大爆改
- 要求 build / test / fallow **重新跑**
- 自動修復前用 **`--dry-run`** 預覽
- 保留使用者可見行為，避免「修乾淨但壞功能」

</div>
</div>


<!--
（約 75 秒）

好，這頁是把前面所有東西串起來的關鍵——怎麼把 Fallow 的報告交給 AI 去重構。

很多人會直接說「幫我重構這個專案」，那是災難的開始，AI 會憑感覺亂改。正確做法是先用 npx fallow --format json 產出 fallow-report.json，然後給 AI 一個「有限制」的 prompt。

左邊是範例。目標講得很具體：移除 dead code，但要明確交代「不要刪公開 API 或 demo 需要的入口」；合併重複邏輯抽 helper；把資料處理、狀態、render 三種職責分離；降低複雜度熱點；解開循環依賴改單向。最後一條最重要——「不改變使用者看得到的功能」。

但真正讓這個 prompt 安全的，是「流程」那段，對應右邊的 guardrails：

第一，必須引用 Fallow findings，不准 AI 憑感覺。
第二，小步修改，一次只改一小組問題，不要一次大爆改，否則出事根本不知道是哪一改壞的。
第三，每改完都要重新跑 build、test、fallow，用數據證明有變好、沒弄壞。
第四，要刪東西之前先用 --dry-run 預覽 diff。
第五，守住使用者可見行為，避免「程式碼修乾淨了、功能卻壞了」這種最糟的結果。

這就是 Fallow Agent Skills 的核心精神：把確定性的證據，加上嚴格的護欄，餵給 AI。
-->

---
layout: default
---

# 導入到團隊工作流

<div class="opacity-70 mb-10">從本機工具，逐步升級到 editor、CI、agent loop</div>

```mermaid {scale: 0.8}
flowchart LR
  L["🖥️ Local CLI<br>npx fallow<br>dead-code / dupes / health"] --> V["🧩 VS Code<br>即時 diagnostics<br>Code Lens / quick-fix"]
  V -->A["🤖 Agent Loop<br>MCP / Agent Skills<br>AI 讀 JSON 後重構"]
```



<!--
（約 60 秒）

知道怎麼用之後，怎麼導入團隊？建議是「漸進式」，從左到右四個階段。

第一階段，Local CLI。最低門檻，工程師自己在本機跑 npx fallow，先建立感覺。

第二階段，VS Code 擴充套件。裝上去之後，編輯器裡就有即時的 diagnostics、Code Lens 和 quick-fix，問題在寫的當下就看得到，不用特地跑指令。

第三階段，CI Gate。用 GitHub Action，輸出 SARIF 格式，直接整合進 GitHub 的 code scanning。這是擋住技術債回流的關鍵防線。

第四階段，Agent Loop。透過 MCP 或 Agent Skills，讓 AI 自動讀 JSON 報告、自己重構，形成一個閉環。

最下面這個策略建議非常重要，是很多團隊踩過的坑：一開始導入，千萬不要設定成「所有現存問題全部報錯」。因為老專案一跑下去整片紅，大家第一個反應就是把它關掉。正確做法是先建立 baseline，CI 只擋「這次 PR 新增」的風險，用 npx fallow --ci。等團隊習慣了、存量問題也清得差不多了，再慢慢調高嚴格度。
-->

---
layout: center
class: text-center
---

# 總結：「AI 寫得快」不是終點；<br><br>「AI 寫完後仍可維護」才是下一個問題。


<!--
（約 40 秒）

最後做個總結，回到我們開場那句話。

整個流程其實就是這三步的循環：AI 產生程式碼，快速成形，但容易堆結構債；Fallow 進來做檢查，提供確定性、可追溯、可重現的證據；然後 AI 根據這份證據去重構，但要引用證據、小步修改、保留功能。三步形成一個閉環，每一圈都讓 codebase 更健康。

所以今天的核心訊息就是這句話——「AI 寫得快」不是終點，「AI 寫完後仍可維護」才是我們真正要面對的下一個問題。而 Fallow，就是站在「能跑」跟「能維護」中間的那道閘門。

謝謝大家，接下來是 Q&A。
-->

---
layout: center
class: text-center
---

# The End
<div class="mt-6">
https://github.com/fallow-rs/fallow
</div>

