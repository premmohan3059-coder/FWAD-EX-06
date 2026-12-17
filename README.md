EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :


<!DOCTYPE html>
<html>
<head>
<title>Calculator</title>

<style>
body {
    background: #1f8b8d;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: Arial;
}

.calculator {
    width: 320px;
    background: #2043c0;
    padding: 12px;
    border-radius: 15px;
}

#display {
    width: 100%;
    height: 110px;
    background: #222;
    color: white;
    font-size: 45px;
    text-align: right;
    border: none;
    box-sizing: border-box;
    padding: 15px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
}

button {
    height: 85px;
    font-size: 25px;
    border: none;
    border-radius: 8px;
    background: #ddd;
    cursor: pointer;
}

.operator {
    background: #888;
    color: white;
}

.equal {
    background: #333;
    color: white;
    grid-column: 4;
    grid-row: 2 / 5;
    height: auto;
}

.clear {
    background: #cd0fd0;
    color: white;
}

.back {
    background: #07f6b2;
}

</style>
</head>

<body>

<div class="calculator">

<input type="text" id="display" value="0" readonly>

<div class="buttons">

<button class="operator" onclick="choose('/')">÷</button>
<button class="operator" onclick="choose('-')">-</button>
<button class="operator" onclick="choose('*')">×</button>
<button class="operator" onclick="choose('/')">÷</button>

<button onclick="press('7')">7</button>
<button onclick="press('8')">8</button>
<button onclick="press('9')">9</button>

<button class="equal" onclick="calculate()">=</button>

<button onclick="press('4')">4</button>
<button onclick="press('5')">5</button>
<button onclick="press('6')">6</button>

<button onclick="press('1')">1</button>
<button onclick="press('2')">2</button>
<button onclick="press('3')">3</button>

<button onclick="press('.')">.</button>
<button onclick="press('0')">0</button>
<button class="back" onclick="backspace()">⌫</button>
<button class="clear" onclick="clearDisplay()">C</button>

</div>
</div>

<script>

let display = document.getElementById("display");
let firstNumber = "";
let operator = "";
let newNumber = false;

function press(num) {
    if (newNumber) {
        display.value = "0";
        newNumber = false;
    }

    if (num === "." && display.value.includes(".")) return;

    if (display.value === "0" && num !== ".") {
        display.value = num;
    } else {
        display.value += num;
    }
}

function choose(op) {
    firstNumber = display.value;
    operator = op;
    newNumber = true;
}

function calculate() {
    let secondNumber = display.value;
    let result;

    let a = Number(firstNumber);
    let b = Number(secondNumber);

    if (!operator) return;

    if (operator === "+") {
        result = a + b;
    }
    else if (operator === "-") {
        result = a - b;
    }
    else if (operator === "*") {
        result = a * b;
    }
    else if (operator === "/") {
        result = b !== 0 ? a / b : "Error";
    }

    display.value = result;
    operator = "";
    newNumber = true;
}

function clearDisplay() {
    display.value = "0";
    firstNumber = "";
    operator = "";
    newNumber = false;
}

function backspace() {
    if (newNumber) return;

    display.value = display.value.slice(0, -1);

    if (display.value === "" || display.value === "-") {
        display.value = "0";
    }
}

</script>

</body>
</html>
OUTPUT:

<img width="1197" height="857" alt="Screenshot 2026-12-17 185813" src="https://github.com/user-attachments/assets/386181ec-f382-4b75-ae8b-a697775761b9" />

RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
