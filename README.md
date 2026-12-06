# Ex.06 Design of a Standard Calculator
## Date:
6/12/2026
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
<html>
<head>
<title>Calculator</title>
<style>
  body { font-family: Arial; background: #e8f0ef; text-align: center; }
  h2 { color: #0f766e; }
  .calc { width: 280px; margin: 30px auto; padding: 15px; background: white; border-radius: 12px; box-shadow: 0 4px 12px gray; }
  #display { width: 100%; height: 50px; font-size: 24px; text-align: right; margin-bottom: 10px; box-sizing: border-box; padding: 5px; }
  .buttons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
  button { padding: 15px; font-size: 18px; border: none; border-radius: 6px; background: #dfe9e7; cursor: pointer; }
  button:hover { background: #c4d6d3; }
  .op { background: #0f766e; color: white; }
  .red { background: #c0392b; color: white; }
  .eq { background: #f39c12; color: white; }
</style>
</head>
<body>
  <div class="calc">
    <h2>Calculator</h2>
    <input type="text" id="display" readonly>

    <div class="buttons">
      <button class="red" onclick="clearScreen()">C</button>
      <button class="op" onclick="del()">DEL</button>
      <button class="op" onclick="add('/')">÷</button>
      <button class="op" onclick="add('*')">×</button>

      <button onclick="add('7')">7</button>
      <button onclick="add('8')">8</button>
      <button onclick="add('9')">9</button>
      <button class="op" onclick="add('-')">−</button>

      <button onclick="add('4')">4</button>
      <button onclick="add('5')">5</button>
      <button onclick="add('6')">6</button>
      <button class="op" onclick="add('+')">+</button>

      <button onclick="add('1')">1</button>
      <button onclick="add('2')">2</button>
      <button onclick="add('3')">3</button>
      <button class="eq" onclick="calculate()" style="grid-row: span 2;">=</button>

      <button onclick="add('0')" style="grid-column: span 2;">0</button>
      <button onclick="add('.')">.</button>
    </div>
  </div>

<script>
  const display = document.getElementById("display");

  function add(value) {
    if (display.value === "Error") display.value = "";
    display.value += value;
  }

  function clearScreen() {
    display.value = "";
  }

  function del() {
    display.value = display.value.slice(0, -1);
  }

  function calculate() {
    try {
      let result = eval(display.value);
      if (result === Infinity || result === -Infinity || isNaN(result)) {
        display.value = "Error";
      } else {
        display.value = result;
      }
    } catch (e) {
      display.value = "Error";
    }
  }
</script>
</body>
</html>
```
## OUTPUT:

![alt text](<Screenshot 2026-12-06 180731-1.png>)
![alt text](image.png)
![alt text](<Screenshot 2026-12-06 180750.png>)
![alt text](image-1.png)
![alt text](image-2.png)


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
