# Ex.06 Design of a Standard Calculator
## Date:7/11/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Calculator</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #1e2a38;
      font-family: Arial, sans-serif;
    }
    .calculator {
      width: 320px;
      padding: 20px;
      background: #2c3e50;
      border-radius: 16px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
    }
    #display {
      width: 100%;
      height: 70px;
      margin-bottom: 16px;
      padding: 0 14px;
      font-size: 2rem;
      text-align: right;
      color: #ffffff;
      background: #1b2631;
      border: none;
      border-radius: 10px;
      outline: none;
    }
    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    button {
      height: 60px;
      font-size: 1.3rem;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      color: #ffffff;
      background: #3b4f63;
      transition: background 0.15s;
    }
    button:hover { background: #4a6178; }
    button:active { transform: scale(0.96); }
    .operator { background: #e67e22; }
    .operator:hover { background: #f39c12; }
    .clear { background: #c0392b; }
    .clear:hover { background: #e74c3c; }
    .equals { background: #27ae60; }
    .equals:hover { background: #2ecc71; }
    .zero { grid-column: span 4; }
  </style>
</head>
<body>
  <div class="calculator">
    <input type="text" id="display" readonly placeholder="0">

    <div class="buttons">
      <button class="clear" onclick="clearDisplay()">C</button>
      <button class="operator" onclick="appendValue('/')">÷</button>
      <button class="operator" onclick="appendValue('*')">x</button>
      <button class="operator" onclick="appendValue('-')">-</button>

      <button onclick="appendValue('7')">7</button>
      <button onclick="appendValue('8')">8</button>
      <button onclick="appendValue('9')">9</button>
      <button class="operator" onclick="appendValue('+')">+</button>

      <button onclick="appendValue('4')">4</button>
      <button onclick="appendValue('5')">5</button>
      <button onclick="appendValue('6')">6</button>
      <button class="equals" onclick="calculateResult()">=</button>

      <button onclick="appendValue('1')">1</button>
      <button onclick="appendValue('2')">2</button>
      <button onclick="appendValue('3')">3</button>
      <button onclick="appendValue('.')">.</button>

      <button class="zero" onclick="appendValue('0')">0</button>
    </div>
  </div>

  <script>
    const display = document.getElementById("display");

    function appendValue(value) {
      display.value += value;
    }

    function clearDisplay() {
      display.value = "";
    }

    function calculateResult() {
      const expression = display.value;
      if (expression === "") return;

      // only digits, operators, dots and spaces are allowed
      if (!/^[0-9+\-*/.\s]+$/.test(expression)) {
        display.value = "Error";
        return;
      }

      try {
        const result = Function('"use strict"; return (' + expression + ')')();
        display.value = Number.isFinite(result) ? result : "Error";
      } catch (e) {
        display.value = "Error";
      }
    }
  </script>
</body>
</html>
```
## OUTPUT:
<img width="500" height="520" alt="image" src="https://github.com/user-attachments/assets/9b9a660c-d2dc-49da-838b-274a59f6f340" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
