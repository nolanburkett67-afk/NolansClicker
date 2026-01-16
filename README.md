
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Clicker With Consequences</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<style>
  body {
    margin: 0;
    padding: 20px;
    font-family: system-ui, sans-serif;
    background: #f5f5f5;
  }

  #game {
    max-width: 500px;
    margin: auto;
    text-align: center;
  }

  button {
    padding: 16px 32px;
    font-size: 20px;
    cursor: pointer;
  }

  #points {
    font-size: 32px;
    margin: 20px 0;
  }

  #narrator {
    margin-top: 30px;
    font-style: italic;
    color: #666;
  }

  /* ---------- EVIL CRASH ---------- */
  #fake-crash {
    position: fixed;
    inset: 0;
    background: #1a73e8;
    color: white;
    font-family: system-ui, sans-serif;
    z-index: 2147483647;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: none;
  }

  #fake-crash-content {
    max-width: 640px;
  }

  #fake-crash h1 {
    font-size: 72px;
    margin-bottom: 24px;
  }

  #fake-crash p {
    font-size: 18px;
    line-height: 1.6;
    opacity: 0.95;
  }
</style>
</head>

<body>
<div id="game">
  <h1>Clicker With Consequences</h1>
  <div id="points">0</div>
  <button id="clickBtn">CLICK</button>
  <br><br>
  <button id="upgradeBtn">Buy Optimization (+1/click)</button>
  <div id="narrator">Everything is fine.</div>
</div>

<script>
/* ---------------- CORE GAME ---------------- */
let points = 0;
let perClick = 1;
let upgrades = 0;

const pointsEl = document.getElementById("points");
const clickBtn = document.getElementById("clickBtn");
const upgradeBtn = document.getElementById("upgradeBtn");
const narratorEl = document.getElementById("narrator");

function updateUI() {
  pointsEl.textContent = points;
}

clickBtn.onclick = (e) => {
  points += perClick;
  updateUI();

  if (Math.random() < 0.02 && points > 20) {
    fakeTabCrashThenBlue();
  }
};

upgradeBtn.onclick = () => {
  if (points < 10) return;
  points -= 10;
  perClick++;
  upgrades++;
  updateUI();

  narratorSay("Optimization applied.");

  if (upgrades === 3 || Math.random() < 0.25) {
    fakeTabCrashThenBlue();
  }
};

/* ---------------- NARRATOR ---------------- */
const narratorLines = [
  "Everything is fine.",
  "System stability nominal.",
  "Productivity increased.",
  "Please continue.",
  "Minor instability detected."
];

function narratorSay(text) {
  narratorEl.textContent = text;
}

setInterval(() => {
  narratorSay(narratorLines[Math.floor(Math.random() * narratorLines.length)]);
}, 6000);

/* ---------------- FAKE TAB CRASH ---------------- */
function fakeTabCrashThenBlue() {
  if (document.getElementById("fake-crash")) return;

  const overlay = document.createElement("div");
  overlay.style.position = "fixed";
  overlay.style.inset = 0;
  overlay.style.background = "#fff";
  overlay.style.zIndex = 2147483646;
  overlay.style.fontFamily = "Arial, sans-serif";
  overlay.innerHTML = `
    <div style="margin:40px;">
      <h2>Aw, Snap!</h2>
      <p>Something went wrong while displaying this webpage.</p>
      <p style="color:#777;">Error code: RESULT_CODE_KILLED</p>
    </div>
  `;
  document.body.appendChild(overlay);

  document.body.style.cursor = "wait";

  setTimeout(() => {
    overlay.remove();
    document.body.style.cursor = "";
    evilChromeCrash();
  }, 1200);
}

/* ---------------- EVIL CHROMEBOOK CRASH ---------------- */
function evilChromeCrash() {
  if (document.getElementById("fake-crash")) return;

  const crash = document.createElement("div");
  crash.id = "fake-crash";

  crash.innerHTML = `
    <div id="fake-crash-content">
      <h1>:(</h1>
      <p>Your Chromebook ran into a problem and needs to restart.</p>
      <p id="status">Collecting error info...</p>
      <br>
      <p><strong>Stop code:</strong> SYSTEM_OPTIMIZATION_FAILURE</p>
      <p id="progress">0% complete</p>
    </div>
  `;

  document.body.appendChild(crash);

  if (document.documentElement.requestFullscreen) {
    document.documentElement.requestFullscreen().catch(() => {});
  }

  document.body.style.overflow = "hidden";

  let progress = 0;
  const progressEl = crash.querySelector("#progress");
  const statusEl = crash.querySelector("#status");

  const lies = [
    "Checking disk integrity...",
    "Recovering user session...",
    "Applying system rollback...",
    "This may take a while..."
  ];

  const progressInterval = setInterval(() => {
    progress += Math.floor(Math.random() * 6);
    if (progress > 99) progress = 99;
    progressEl.textContent = progress + "% complete";
  }, 600);

  let lieIndex = 0;
  const lieInterval = setInterval(() => {
    statusEl.textContent = lies[lieIndex % lies.length];
    lieIndex++;
  }, 1500);

  function endCrash() {
    clearInterval(progressInterval);
    clearInterval(lieInterval);

    crash.remove();
    document.body.style.overflow = "";

    if (document.fullscreenElement) {
      document.exitFullscreen().catch(() => {});
    }

    fakeFreeze();

    setTimeout(() => {
      alert("Achievement unlocked: System Integrity Compromised");
      narratorSay("Incident classified as non-critical.");
    }, 1200);
  }

  document.addEventListener("keydown", function esc(e) {
    if (e.key === "Escape") {
      document.removeEventListener("keydown", esc);
      endCrash();
    }
  });

  setTimeout(endCrash, 3000 + Math.random() * 5000);
}

/* ---------------- FAKE FREEZE ---------------- */
function fakeFreeze() {
  const blocker = document.createElement("div");
  blocker.style.position = "fixed";
  blocker.style.inset = 0;
  blocker.style.zIndex = 2147483645;
  blocker.style.cursor = "none";
  blocker.style.background = "transparent";
  document.body.appendChild(blocker);

  setTimeout(() => blocker.remove(), 1800);
}
</script>
</body>
</html>

