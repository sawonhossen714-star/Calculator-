<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Advanced Casio Scientific Calculator</title>
<style>
body {
  background: #111;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  color: white;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; /* আধুনিক ফন্ট */
  margin: 0;
}
.calculator {
  background: #2b2b2b;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 0 25px #000;
  width: 340px; /* সামান্য বড় করা হয়েছে */
}
.display-container {
  background: #a4c9a8;
  border-radius: 8px;
  padding: 10px;
  margin-bottom: 12px;
}
#mode-indicator {
  text-align: left;
  font-size: 10px;
  color: #444;
  height: 12px;
}
#display {
  color: black;
  text-align: right;
  font-size: 28px; /* ফন্ট সাইজ বাড়ানো হয়েছে */
  height: 40px;
  overflow-x: auto;
  white-space: nowrap;
}
.row { 
  display: flex; 
  flex-wrap: nowrap; 
  justify-content: space-between; 
}
button {
  width: 78px; /* বাটন সাইজ পরিবর্তন */
  height: 45px;
  margin: 4px 2px; /* মার্জিন ঠিক করা হয়েছে */
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: 0.2s;
  flex-grow: 1;
}
button:hover { 
  opacity: 0.9; 
  transform: translateY(-1px);
}
.orange { background: #f77f00; color: #fff; }
.gray { background: #444; color: #fff; }
.light { background: #666; color: #fff; }
.green { background: #2a9d8f; color: #fff; }
.red { background: #e63946; color: #fff; }

/* বাটনগুলি একই প্রস্থের জন্য */
.row button:nth-child(4) {
    margin-right: 0;
}
.row button:nth-child(1) {
    margin-left: 0;
}
</style>
</head>
<body>
<div class="calculator">
  <div class="display-container">
    <div id="mode-indicator">RAD</div>
    <div id="display">0</div>
  </div>
  
  <div class="row">
    <button class="light" onclick="toggleMode()">D/R</button>
    <button class="gray" onclick="memoryClear()">MC</button>
    <button class="gray" onclick="memoryRecall()">MR</button>
    <button class="gray" onclick="memoryAdd()">M+</button>
  </div>

  <div class="row">
    <button class="gray" onclick="clearDisplay()">AC</button>
    <button class="gray" onclick="delChar()">DEL</button>
    <button class="gray" onclick="append('(')">(</button>
    <button class="gray" onclick="append(')')">)</button>
  </div>
  
  <div class="row">
    <button class="light" onclick="append('sin(')">sin</button>
    <button class="light" onclick="append('cos(')">cos</button>
    <button class="light" onclick="append('tan(')">tan</button>
    <button class="light" onclick="append('**')">xʸ</button>
  </div>
  
  <div class="row">
    <button class="light" onclick="append('Math.sqrt(')">√</button>
    <button class="light" onclick="append('Math.log(')">ln</button>
    <button class="light" onclick="append('log10(')">log</button>
    <button class="light" onclick="append('**2')">x²</button>
  </div>
  
  <div class="row">
    <button onclick="append('7')">7</button>
    <button onclick="append('8')">8</button>
    <button onclick="append('9')">9</button>
    <button class="orange" onclick="append('/')">÷</button>
  </div>
  <div class="row">
    <button onclick="append('4')">4</button>
    <button onclick="append('5')">5</button>
    <button onclick="append('6')">6</button>
    <button class="orange" onclick="append('*')">×</button>
  </div>
  <div class="row">
    <button onclick="append('1')">1</button>
    <button onclick="append('2')">2</button>
    <button onclick="append('3')">3</button>
    <button class="orange" onclick="append('-')">−</button>
  </div>
  <div class="row">
    <button class="light" onclick="append('Math.PI')">π</button>
    <button onclick="append('0')">0</button>
    <button onclick="append('.')">.</button>
    <button class="orange" onclick="append('+')">+</button>
  </div>
  
  <div class="row">
    <button class="light" onclick="append('1/')">1/x</button>
    <button class="light" onclick="append('Math.E')">e</button>
    <button class="red" onclick="clearDisplay()">C</button>
    <button class="green" onclick="calculate()">=</button>
  </div>

</div>

<script>
let display = document.getElementById('display');
let modeIndicator = document.getElementById('mode-indicator');
let isDegreeMode = false;
let memory = 0; // মেমরি ভেরিয়েবল

// --- কোর ক্যালকুলেটর ফাংশন ---

function append(value) {
  if (display.innerText === "0" && !isNaN(value) && value !== '.') {
      display.innerText = value;
  } else if (display.innerText === "0" && value.includes('Math.')) {
      display.innerText = value;
  } else if (display.innerText === "0" && value === '(') {
      display.innerText = value;
  } else if (display.innerText === "0" && isNaN(value)) {
      display.innerText += value; // 0 + sin(
  } else if (display.innerText === "0" && value === '.') {
      display.innerText += value;
  } else {
      display.innerText += value;
  }
}

function clearDisplay() {
  display.innerText = "0";
}

function delChar() {
  display.innerText = display.innerText.slice(0, -1) || "0";
}

function calculate() {
  let expression = display.innerText;
  
  // 1/x হ্যান্ডলিং (ব্যতিক্রম: 1/x কোনো ফাংশন নয়, তাই এটির বিশেষ হ্যান্ডলিং প্রয়োজন)
  expression = expression.replace(/1\//g, "1 / ");
  
  // ত্রিকোণমিতি এবং লগ ফাংশনগুলিকে জাভাস্ক্রিপ্ট ফাংশনে রূপান্তর
  expression = expression
    .replace(/log10\(/g, "Math.log10(")
    .replace(/ln\(/g, "Math.log(")
    .replace(/sin\(/g, "TRIG_SIN(")
    .replace(/cos\(/g, "TRIG_COS(")
    .replace(/tan\(/g, "TRIG_TAN(");

  // x^2 ফাংশনগুলি হ্যান্ডেল করা
  expression = expression.replace(/(\d+)\*\*2/g, "Math.pow($1, 2)");


  // --- ডিগ্রি/রেডিয়ান মোড হ্যান্ডলিং ফাংশন ---
  // গ্লোবাল ফাংশন যা `eval` এর মধ্যে ব্যবহার করা হবে
  window.TRIG_SIN = function(angle) {
      if (isDegreeMode) {
          return Math.sin(angle * Math.PI / 180);
      }
      return Math.sin(angle);
  };
  window.TRIG_COS = function(angle) {
      if (isDegreeMode) {
          return Math.cos(angle * Math.PI / 180);
      }
      return Math.cos(angle);
  };
  window.TRIG_TAN = function(angle) {
      if (isDegreeMode) {
          return Math.tan(angle * Math.PI / 180);
      }
      return Math.tan(angle);
  };
  // --- ডিগ্রি/রেডিয়ান মোড হ্যান্ডলিং ফাংশন শেষ ---


  try {
    let result = eval(expression);
    
    if (Number.isFinite(result)) {
      // ফলাফলকে সর্বোচ্চ 10 দশমিক স্থান পর্যন্ত সীমাবদ্ধ রাখা
      result = parseFloat(result.toFixed(10)); 
      display.innerText = result;
    } else {
      display.innerText = "Error";
    }
  } catch (e) {
    display.innerText = "Syntax Error";
  }
}

// --- নতুন ফিচার ফাংশন ---

function toggleMode() {
    isDegreeMode = !isDegreeMode;
    modeIndicator.innerText = isDegreeMode ? "DEG" : "RAD";
}

function memoryAdd() {
    try {
        let value = eval(display.innerText);
        if (Number.isFinite(value)) {
            memory += value;
            display.innerText = "M+ Done";
        }
    } catch {
        display.innerText = "Error";
    }
}

function memoryRecall() {
    display.innerText = memory.toString();
}

function memoryClear() {
    memory = 0;
    display.innerText = "M Cleared";
}
</script>
</body>
</html>
