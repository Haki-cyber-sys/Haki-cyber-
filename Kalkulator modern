# Haki-cyber-
Kalkulator modern 
<!DOCTYPE html>
<html>
<head>
<style>
body { display: flex; justify-content: center; align-items: center; height: 100vh; background: #222; }
.calc { background: #333; padding: 20px; border-radius: 20px; }
#display { width: 100%; height: 60px; font-size: 24px; text-align: right; margin-bottom: 10px; border: none; background: #444; color: white; }
.btn { width: 60px; height: 60px; margin: 5px; font-size: 20px; border: none; border-radius: 10px; cursor: pointer; background: #555; color: white; }
.btn:hover { background: #667eea; }
</style>
</head>
<body>
<div class="calc">
  <input id="display" disabled>
  <br>
  <button class="btn" onclick="clearDisplay()">C</button>
  <button class="btn" onclick="append('/')">/</button>
  <button class="btn" onclick="append('*')">*</button>
  <button class="btn" onclick="append('-')">-</button>
  <br>
  <button class="btn" onclick="append('7')">7</button>
  <button class="btn" onclick="append('8')">8</button>
  <button class="btn" onclick="append('9')">9</button>
  <button class="btn" onclick="append('+')">+</button>
  <br>
  <button class="btn" onclick="append('4')">4</button>
  <button class="btn" onclick="append('5')">5</button>
  <button class="btn" onclick="append('6')">6</button>
  <button class="btn" onclick="calculate()">=</button>
  <br>
  <button class="btn" onclick="append('1')">1</button>
  <button class="btn" onclick="append('2')">2</button>
  <button class="btn" onclick="append('3')">3</button>
  <button class="btn" onclick="append('0')">0</button>
</div>

<script>
function append(val) { document.getElementById("display").value += val; }
function clearDisplay() { document.getElementById("display").value = ""; }
function calculate() { 
  try { document.getElementById("display").value = eval(document.getElementById("display").value); }
  catch { alert("Error"); }
}
</script>
</body>
</html>
