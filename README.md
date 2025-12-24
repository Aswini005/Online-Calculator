
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Online Calculator📱</title>

<style>
body {
  font-family: 'Segoe UI', sans-serif;
  background: radial-gradient(circle at top, #0f172a, #020617);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  color: white;
}

.calculator {
  background: #020617;
  padding: 24px;
  border-radius: 18px;
  width: 340px;
  box-shadow: 0 0 25px rgba(56,189,248,0.6);
  position: relative;
}

.display {
  width: 94%;
  height: 60px;
  font-size: 24px;
  text-align: right;
  padding: 12px;
  margin-bottom: 8px;
  border-radius: 10px;
  border: none;
  background: #020617;
  color: #38bdf8;
  box-shadow: inset 0 0 10px rgba(56,189,248,0.5);
}

/* HISTORY TOGGLE BUTTON */
.history-btn {
  width: 100%;
  height: 32px;
  margin-bottom: 10px;
  border-radius: 10px;
  background: #020617;
  color: #a5b4fc;
  border: none;
  cursor: pointer;
  box-shadow: 0 0 8px rgba(99,102,241,0.5);
}

/* HISTORY BOX */
.history {
  display: none;
  max-height: 120px;
  overflow-y: auto;
  padding: 8px;
  font-size: 14px;
  border-radius: 10px;
  background: #020617;
  box-shadow: inset 0 0 8px rgba(56,189,248,0.4);
  margin-bottom: 10px;
}

.history.show {
  display: block;
}

.history div {
  padding: 4px;
  cursor: pointer;
  color: #a5b4fc;
}

.history div:hover {
  color: #38bdf8;
}

/* Scrollbar */
.history::-webkit-scrollbar {
  width: 6px;
}
.history::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, #22d3ee, #6366f1);
  border-radius: 10px;
}

/* BUTTON GRID */
.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

button {
  height: 50px;
  font-size: 17px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  background: #020617;
  color: white;
  box-shadow: inset 0 0 8px rgba(255,255,255,0.08),
              0 0 8px rgba(255,255,255,0.15);
}

button:hover {
  box-shadow: 0 0 16px rgba(56,189,248,0.9);
  color: #38bdf8;
}

.operator { color: #a5b4fc; }
.clear { color: #f87171; }
.back { color: #facc15; }

.equal {
  grid-column: span 2;
  background: linear-gradient(135deg, #22d3ee, #6366f1);
  color: black;
  font-weight: bold;
}

.zero { grid-column: span 2; }
</style>
</head>

<body>

<div class="calculator" id="calculator">
  <input type="text" id="display" class="display" disabled>

  <button class="history-btn" onclick="toggleHistory()">History</button>

  <div class="history" id="history"></div>

  <div class="buttons">
    <button class="clear" onclick="clearDisplay()">C</button>
    <button class="back" onclick="backspace()">⌫</button>
    <button onclick="appendValue('00')">00</button>
    <button class="operator" onclick="appendValue('/')">÷</button>

    <button onclick="appendValue('7')">7</button>
    <button onclick="appendValue('8')">8</button>
    <button onclick="appendValue('9')">9</button>
    <button class="operator" onclick="appendValue('*')">×</button>

    <button onclick="appendValue('4')">4</button>
    <button onclick="appendValue('5')">5</button>
    <button onclick="appendValue('6')">6</button>
    <button class="operator" onclick="appendValue('-')">−</button>

    <button onclick="appendValue('1')">1</button>
    <button onclick="appendValue('2')">2</button>
    <button onclick="appendValue('3')">3</button>
    <button class="operator" onclick="appendValue('+')">+</button>

    <button onclick="appendValue('0')">0</button>
    <button onclick="appendValue('.')">.</button>
    <button class="equal" onclick="calculate()">=</button>
  </div>
</div>

<script>
const display = document.getElementById('display');
const historyBox = document.getElementById('history');
const calculator = document.getElementById('calculator');

function appendValue(v) { display.value += v; }
function clearDisplay() { display.value = ''; }
function backspace() { display.value = display.value.slice(0, -1); }

function calculate() {
  try {
    const exp = display.value;
    const res = eval(exp);
    addToHistory(exp + ' = ' + res);
    display.value = res;
  } catch {
    display.value = 'Error';
  }
}

function addToHistory(text) {
  const div = document.createElement('div');
  div.textContent = text;
  div.onclick = () => display.value = text.split('=')[1].trim();
  historyBox.prepend(div);
}

function toggleHistory() {
  historyBox.classList.toggle('show');
}

/* Close history when clicking outside */
document.addEventListener('click', (e) => {
  if (!calculator.contains(e.target)) {
    historyBox.classList.remove('show');
  }
});

/* Keyboard support */
document.addEventListener('keydown', (e) => {
  if (!isNaN(e.key) || ['+','-','*','/','.'].includes(e.key))
    appendValue(e.key);
  else if (e.key === 'Enter') calculate();
  else if (e.key === 'Backspace') backspace();
  else if (e.key === 'Escape') clearDisplay();
});
</script>

</body>
</html>
