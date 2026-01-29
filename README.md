<!-- Kit Hill: Bronze Age Barrow Builder (Level-Based Mini Game) -->
<!-- Webador: Add element → Advanced → HTML code → paste EVERYTHING below → Save → Publish -->

<div id="kh-barrow-game" style="max-width:980px;margin:0 auto;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;line-height:1.35;">
  <div style="border:1px solid #ddd;border-radius:16px;padding:16px;">
    <div style="display:flex;gap:12px;flex-wrap:wrap;align-items:baseline;justify-content:space-between;">
      <div>
        <h2 style="margin:0;">Kit Hill: Bronze Age Barrow Builder</h2>
        <div style="opacity:.8;font-size:13px;">A fictional, educational mini-game inspired by prehistoric barrows (burial mounds).</div>
      </div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <button id="khHelpBtn" type="button" style="padding:10px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:800;cursor:pointer;">How to play</button>
        <button id="khResetBtn" type="button" style="padding:10px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:800;cursor:pointer;">Reset</button>
      </div>
    </div>

    <div style="margin-top:14px;display:grid;grid-template-columns:1.35fr .65fr;gap:12px;">
      <!-- Left: Game board -->
      <div style="border:1px solid #eee;border-radius:14px;padding:12px;">
        <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center;justify-content:space-between;">
          <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center;">
            <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;min-width:140px;">
              <div style="font-size:12px;opacity:.75;">Level</div>
              <div id="khLevel" style="font-size:20px;font-weight:900;">1</div>
            </div>
            <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;min-width:170px;">
              <div style="font-size:12px;opacity:.75;">Season (Moves left)</div>
              <div id="khMoves" style="font-size:20px;font-weight:900;">20</div>
            </div>
            <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;min-width:170px;">
              <div style="font-size:12px;opacity:.75;">Progress</div>
              <div id="khProgress" style="font-size:20px;font-weight:900;">0%</div>
            </div>
          </div>

          <div style="display:flex;gap:10px;flex-wrap:wrap;">
            <button id="khNextBtn" type="button" style="padding:12px 14px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;display:none;">Next level →</button>
          </div>
        </div>

        <div style="margin-top:10px;border:1px solid #f0f0f0;border-radius:14px;padding:12px;background:#fafafa;">
          <div id="khObjectiveTitle" style="font-weight:900;margin-bottom:6px;">Objective</div>
          <div id="khObjective" style="opacity:.9;">Build a small turf barrow: gather material, set kerb stones, then mound turf.</div>
        </div>

        <div style="margin-top:12px;display:grid;grid-template-columns:1fr 1fr;gap:12px;">
          <!-- Actions -->
          <div style="border:1px solid #eee;border-radius:14px;padding:12px;">
            <h3 style="margin:0 0 8px 0;font-size:15px;">Actions</h3>
            <div style="display:grid;gap:10px;">
              <button class="khAction" data-action="gather" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                🌿 Gather turf
              </button>
              <button class="khAction" data-action="stone" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                🪨 Collect stones
              </button>
              <button class="khAction" data-action="plan" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                📏 Mark out circle
              </button>
              <button class="khAction" data-action="kerb" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                🧱 Set kerbstones
              </button>
              <button class="khAction" data-action="mound" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                🟫 Raise mound
              </button>
              <button class="khAction" data-action="finish" type="button" style="padding:12px 12px;border-radius:12px;border:1px solid #bbb;background:#fff;font-weight:900;cursor:pointer;">
                ✅ Finish & record
              </button>
            </div>
          </div>

          <!-- Resources + Barrow display -->
          <div style="border:1px solid #eee;border-radius:14px;padding:12px;">
            <h3 style="margin:0 0 8px 0;font-size:15px;">Resources & Barrow</h3>

            <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
              <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;">
                <div style="font-size:12px;opacity:.75;">Turf</div>
                <div id="khTurf" style="font-size:18px;font-weight:900;">0</div>
              </div>
              <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;">
                <div style="font-size:12px;opacity:.75;">Stones</div>
                <div id="khStone" style="font-size:18px;font-weight:900;">0</div>
              </div>
              <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;">
                <div style="font-size:12px;opacity:.75;">Circle marked</div>
                <div id="khCircle" style="font-size:18px;font-weight:900;">No</div>
              </div>
              <div style="border:1px solid #f0f0f0;border-radius:12px;padding:10px;">
                <div style="font-size:12px;opacity:.75;">Kerbstones set</div>
                <div id="khKerb" style="font-size:18px;font-weight:900;">0</div>
              </div>
            </div>

            <div style="margin-top:10px;border:1px solid #f0f0f0;border-radius:14px;padding:12px;background:#fff;">
              <div style="font-size:12px;opacity:.75;margin-bottom:6px;">Barrow cross-section (visual)</div>
              <div id="khBarrowViz" style="font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:12px;white-space:pre;overflow:auto;"></div>
            </div>

            <div id="khStatus" style="margin-top:10px;padding:10px;border-radius:12px;background:#f7f7f7;border:1px solid #eee;font-size:13px;">
              Tip: Gather turf and stones first, then mark a circle.
            </div>
          </div>
        </div>
      </div>

      <!-- Right: Facts + log -->
      <div style="border:1px solid #eee;border-radius:14px;padding:12px;">
        <h3 style="margin:0 0 8px 0;font-size:15px;">Unlocked facts</h3>
        <div id="khFact" style="border:1px solid #f0f0f0;border-radius:14px;padding:12px;background:#fff;min-height:100px;">
          <div style="opacity:.8;">Complete actions to unlock short Bronze Age facts.</div>
        </div>

        <h3 style="margin:14px 0 8px 0;font-size:15px;">Activity log</h3>
        <div id="khLog" style="border:1px solid #f0f0f0;border-radius:14px;padding:12px;background:#fff;max-height:260px;overflow:auto;font-size:13px;"></div>

        <div style="margin-top:12px;font-size:12px;opacity:.75;">
          Safeguarding note: This game does not encourage ground disturbance. It’s fictional and educational.
        </div>
      </div>
    </div>
  </div>
</div>

<script>
(function(){
  const STORAGE_KEY = "kh_barrow_builder_v1";

  // --- Educational facts (short, general, non-speculative) ---
  const factsByLevel = [
    [
      "Many Bronze Age barrows are earthen mounds built over burials, sometimes with kerb stones forming an edge.",
      "Archaeologists record barrows carefully: location, form, dimensions, and visible construction features."
    ],
    [
      "Some barrows have stone elements (kerbs or cists). Construction varies by region and available materials.",
      "Barrows can form cemeteries, reflecting long-term use of prominent landscapes over generations."
    ],
    [
      "Not all barrows are obvious: ploughing and erosion can reduce a mound to a slight rise or cropmark.",
      "Non-invasive methods (walkover survey, LiDAR, geophysics) help identify features without excavation."
    ],
    [
      "Building projects leave traces: turf cutting, stone sourcing, and repeated visits can shape a landscape.",
      "Interpretation should be evidence-led; avoid assuming details without records or survey data."
    ]
  ];

  // --- Levels: objectives & requirements ---
  // Kerb stones are set using collected stones. Mound uses turf. Moves limit forces prioritisation.
  const levels = [
    {
      title: "Level 1: Small turf barrow",
      objective: "Gather 12 turf and 6 stones. Mark a circle. Set 6 kerbstones. Raise mound to 8. Finish & record.",
      moves: 20,
      req: { turf: 12, stone: 6, circle: true, kerb: 6, mound: 8, finish: true }
    },
    {
      title: "Level 2: Kerbed barrow",
      objective: "Gather 18 turf and 10 stones. Mark a circle. Set 10 kerbstones. Raise mound to 12. Finish & record.",
      moves: 22,
      req: { turf: 18, stone: 10, circle: true, kerb: 10, mound: 12, finish: true }
    },
    {
      title: "Level 3: Barrow with cist planning",
      objective: "Gather 22 turf and 12 stones. Mark a circle. Set 12 kerbstones. Raise mound to 14. Finish & record.",
      moves: 24,
      req: { turf: 22, stone: 12, circle: true, kerb: 12, mound: 14, finish: true }
    },
    {
      title: "Level 4: Barrow group (leader’s task)",
      objective: "Gather 28 turf and 16 stones. Mark a circle. Set 16 kerbstones. Raise mound to 18. Finish & record.",
      moves: 26,
      req: { turf: 28, stone: 16, circle: true, kerb: 16, mound: 18, finish: true }
    }
  ];

  // --- State ---
  const defaultState = {
    levelIndex: 0,
    movesLeft: levels[0].moves,
    turf: 0,
    stone: 0,
    circleMarked: false,
    kerbSet: 0,
    moundHeight: 0,
    finished: false,
    unlockedFacts: [],
    log: []
  };

  let state = load() || structuredClone(defaultState);

  // --- DOM ---
  const elLevel = document.getElementById("khLevel");
  const elMoves = document.getElementById("khMoves");
  const elProgress = document.getElementById("khProgress");
  const elObjectiveTitle = document.getElementById("khObjectiveTitle");
  const elObjective = document.getElementById("khObjective");
  const elTurf = document.getElementById("khTurf");
  const elStone = document.getElementById("khStone");
  const elCircle = document.getElementById("khCircle");
  const elKerb = document.getElementById("khKerb");
  const elStatus = document.getElementById("khStatus");
  const elViz = document.getElementById("khBarrowViz");
  const elFact = document.getElementById("khFact");
  const elLog = document.getElementById("khLog");
  const elNext = document.getElementById("khNextBtn");

  document.querySelectorAll(".khAction").forEach(btn => btn.addEventListener("click", () => takeAction(btn.dataset.action)));
  document.getElementById("khResetBtn").addEventListener("click", resetGame);
  document.getElementById("khHelpBtn").addEventListener("click", showHelp);
  elNext.addEventListener("click", nextLevel);

  // --- Core mechanics ---
  function takeAction(action){
    if (isLevelComplete()){
      toast("Level complete — click “Next level →”.");
      return;
    }
    if (state.movesLeft <= 0){
      toast("Out of moves for this season. Reset or try again with a better plan.");
      return;
    }

    // Each action costs 1 move
    state.movesLeft -= 1;

    // Small randomness (keeps it game-like but not frustrating)
    const r = Math.random();

    if (action === "gather"){
      const gained = 2 + (r < 0.25 ? 2 : 0); // 25% bonus
      state.turf += gained;
      log(`Gathered turf (+${gained}).`);
      maybeUnlockFact();
    }

    if (action === "stone"){
      const gained = 1 + (r < 0.20 ? 2 : 0); // 20% bonus
      state.stone += gained;
      log(`Collected stones (+${gained}).`);
      maybeUnlockFact();
    }

    if (action === "plan"){
      if (state.circleMarked){
        toast("Circle already marked.");
        save(); render(); return;
      }
      // Needs some turf to represent clearing/marking; light constraint
      if (state.turf < 4){
        toast("You need at least 4 turf gathered before marking out the circle (materials + preparation).");
        state.movesLeft += 1; // refund move
        return;
      }
      state.circleMarked = true;
      log("Marked out a circular barrow footprint.");
      unlockFactDirect();
    }

    if (action === "kerb"){
      if (!state.circleMarked){
        toast("Mark the circle first (layout).");
        state.movesLeft += 1; // refund
        return;
      }
      if (state.stone <= 0){
        toast("No stones available. Collect stones first.");
        state.movesLeft += 1; // refund
        return;
      }
      // Set 1–2 kerbs depending on chance; consume stones
      const set = (r < 0.25 && state.stone >= 2) ? 2 : 1;
      state.stone -= set;
      state.kerbSet += set;
      log(`Set kerbstones (+${set}).`);
      maybeUnlockFact();
    }

    if (action === "mound"){
      if (!state.circleMarked){
        toast("Mark the circle first.");
        state.movesLeft += 1; // refund
        return;
      }
      if (state.kerbSet < Math.max(2, Math.floor(required().kerb * 0.4))){
        toast("Set more kerbstones first to stabilise the edge.");
        state.movesLeft += 1; // refund
        return;
      }
      if (state.turf < 2){
        toast("Not enough turf. Gather more turf first.");
        state.movesLeft += 1; // refund
        return;
      }
      // Raising mound consumes turf
      const raise = (r < 0.20 && state.turf >= 4) ? 2 : 1;
      const cost = raise * 2;
      state.turf -= cost;
      state.moundHeight += raise;
      log(`Raised mound (+${raise} height, -${cost} turf).`);
      maybeUnlockFact();
    }

    if (action === "finish"){
      // To finish: meet all requirements (except finish flag itself)
      if (!meetsBuildRequirements()){
        toast("Not ready to finish. Meet the objective targets first.");
        state.movesLeft += 1; // refund
        return;
      }
      state.finished = true;
      log("Finished & recorded the barrow build (fictional).");
      unlockFactDirect(true);
    }

    save();
    render();

    // After render, check completion
    if (isLevelComplete()){
      toast("Level complete! Click “Next level →”.");
      elNext.style.display = (state.levelIndex < levels.length - 1) ? "inline-block" : "none";
    } else if (state.movesLeft <= 0){
      toast("Season over: no moves left. Reset to replay this level.");
    }
  }

  function required(){ return levels[state.levelIndex].req; }

  function meetsBuildRequirements(){
    const req = required();
    return (
      state.turf >= req.turf &&
      state.stone >= req.stone &&
      state.circleMarked === req.circle &&
      state.kerbSet >= req.kerb &&
      state.moundHeight >= req.mound
    );
  }

  function isLevelComplete(){
    const req = required();
    return (
      meetsBuildRequirements() &&
      (state.finished === req.finish)
    );
  }

  function nextLevel(){
    if (!isLevelComplete()) return;
    if (state.levelIndex >= levels.length - 1){
      toast("You’ve completed all levels. Reset to replay!");
      return;
    }
    state.levelIndex += 1;
    // Reset build state, keep unlocked facts and log
    state.movesLeft = levels[state.levelIndex].moves;
    state.turf = 0;
    state.stone = 0;
    state.circleMarked = false;
    state.kerbSet = 0;
    state.moundHeight = 0;
    state.finished = false;
    log(`— Started ${levels[state.levelIndex].title} —`);
    elNext.style.display = "none";
    save();
    render();
  }

  // --- Facts ---
  function maybeUnlockFact(){
    // Chance scales slightly with progress to keep players rewarded
    const base = 0.12;
    const p = currentProgressRatio();
    const chance = base + (p * 0.08);
    if (Math.random() < chance) unlockFactDirect();
  }

  function unlockFactDirect(isFinish=false){
    const pool = factsByLevel[Math.min(state.levelIndex, factsByLevel.length-1)];
    const available = pool.filter(f => !state.unlockedFacts.includes(f));
    if (available.length === 0) return;
    const fact = available[Math.floor(Math.random() * available.length)];
    state.unlockedFacts.push(fact);
    setFact(fact, isFinish);
    log(isFinish ? "Unlocked a completion fact." : "Unlocked a fact.");
  }

  function setFact(text, isFinish){
    elFact.innerHTML = `
      <div style="font-weight:900;margin-bottom:6px;">${isFinish ? "Completion note" : "Fact unlocked"}</div>
      <div style="opacity:.92;">${escapeHtml(text)}</div>
    `;
  }

  // --- Progress & rendering ---
  function currentProgressRatio(){
    const req = required();
    const parts = [
      clamp(state.turf / req.turf),
      clamp(state.stone / req.stone),
      state.circleMarked ? 1 : 0,
      clamp(state.kerbSet / req.kerb),
      clamp(state.moundHeight / req.mound),
      state.finished ? 1 : 0
    ];
    const sum = parts.reduce((a,b)=>a+b,0);
    return sum / parts.length;
  }

  function render(){
    const lvl = levels[state.levelIndex];
    elLevel.textContent = String(state.levelIndex + 1);
    elMoves.textContent = String(state.movesLeft);
    elObjectiveTitle.textContent = lvl.title;
    elObjective.textContent = lvl.objective;

    elTurf.textContent = String(state.turf);
    elStone.textContent = String(state.stone);
    elCircle.textContent = state.circleMarked ? "Yes" : "No";
    elKerb.textContent = String(state.kerbSet);

    const pct = Math.round(currentProgressRatio() * 100);
    elProgress.textContent = `${pct}%`;

    drawBarrowViz();
    renderLog();

    if (state.unlockedFacts.length > 0){
      // show latest fact if none currently shown
      const last = state.unlockedFacts[state.unlockedFacts.length - 1];
      if (!elFact.textContent || elFact.textContent.includes("Complete actions")){
        setFact(last, false);
      }
    }

    // Next button visibility
    elNext.style.display = (isLevelComplete() && state.levelIndex < levels.length - 1) ? "inline-block" : "none";
  }

  function drawBarrowViz(){
    // simple ASCII cross-section: kerb count + mound height
    const req = required();
    const kerbTarget = req.kerb;
    const kerbShown = Math.min(kerbTarget, state.kerbSet);
    const height = Math.min(req.mound + 6, state.moundHeight); // cap visual
    const width = 26;

    const kerbLeft = "◼".repeat(Math.min(10, Math.ceil(kerbShown / Math.max(1, Math.ceil(kerbTarget/10)))));
    const kerbRight = kerbLeft;

    let lines = [];
    lines.push(`Kerb: ${state.kerbSet}/${kerbTarget}    Mound height: ${state.moundHeight}/${req.mound}`);
    lines.push("");

    // ground line
    const ground = "─".repeat(width);
    lines.push(` ${kerbLeft.padEnd(10," ")}${ground}${kerbRight.padStart(10," ")}`);

    // mound as pyramid-ish
    const maxRows = Math.min(10, height);
    for (let i=1;i<=maxRows;i++){
      const moundWidth = Math.max(2, Math.round((i/maxRows) * (width-2)));
      const pad = Math.floor((width - moundWidth) / 2);
      const mound = "█".repeat(moundWidth);
      lines.push(` ${" ".repeat(10)}${" ".repeat(pad)}${mound}${" ".repeat(width - pad - moundWidth)}${" ".repeat(10)}`);
    }

    if (!state.circleMarked){
      lines.push("");
      lines.push("Tip: Mark out circle to begin construction.");
    } else if (state.finished){
      lines.push("");
      lines.push("Recorded: fictional build completed (educational).");
    }

    elViz.textContent = lines.join("\n");
  }

  function renderLog(){
    elLog.innerHTML = "";
    const entries = state.log.slice(-40); // last 40
    if (entries.length === 0){
      elLog.innerHTML = `<div style="opacity:.75;">No actions yet.</div>`;
      return;
    }
    entries.forEach(item => {
      const div = document.createElement("div");
      div.style.padding = "6px 0";
      div.style.borderBottom = "1px solid #f4f4f4";
      div.textContent = item;
      elLog.appendChild(div);
    });
  }

  // --- UX helpers ---
  let toastTimer=null;
  function toast(msg){
    elStatus.textContent = msg;
    clearTimeout(toastTimer);
    toastTimer=setTimeout(()=> {
      elStatus.textContent = "Plan your season: materials → layout → kerb → mound → finish.";
    }, 4200);
  }

  function showHelp(){
    alert(
      "How to play:\n\n" +
      "1) Gather turf and collect stones.\n" +
      "2) Mark out the circle.\n" +
      "3) Set kerbstones to stabilise the edge.\n" +
      "4) Raise the mound using turf.\n" +
      "5) Finish & record once you meet the objective.\n\n" +
      "Moves are limited each level. This is a fictional, educational game."
    );
  }

  function log(text){
    const stamp = new Date().toLocaleTimeString([], {hour:"2-digit", minute:"2-digit"});
    state.log.push(`[${stamp}] ${text}`);
  }

  // --- Persistence ---
  function save(){
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch(e){}
  }
  function load(){
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) return null;
      const parsed = JSON.parse(raw);
      if (!parsed || typeof parsed !== "object") return null;
      return parsed;
    } catch(e){ return null; }
  }

  function resetGame(){
    const ok = confirm("Reset the game? This clears progress on this device/browser.");
    if (!ok) return;
    state = structuredClone(defaultState);
    state.movesLeft = levels[0].moves;
    save();
    render();
    toast("Reset complete. Start with gathering turf.");
  }

  // --- Utils ---
  function clamp(x){ return Math.max(0, Math.min(1, x)); }
  function escapeHtml(str){
    return String(str)
      .replaceAll("&","&amp;")
      .replaceAll("<","&lt;")
      .replaceAll(">","&gt;")
      .replaceAll('"',"&quot;")
      .replaceAll("'","&#039;");
  }

  // init
  // Ensure moves align with current level after load
  if (typeof state.levelIndex !== "number" || state.levelIndex < 0 || state.levelIndex >= levels.length){
    state = structuredClone(defaultState);
  }
  if (typeof state.movesLeft !== "number") state.movesLeft = levels[state.levelIndex].moves;
  save();
  render();
})();
</script>
