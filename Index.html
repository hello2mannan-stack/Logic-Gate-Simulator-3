
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Logic Gate Simulator</title>

<style>

* {
    box-sizing: border-box;
}

body {
    background: #101827;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 25px;
}

.container {
    max-width: 750px;
    margin: auto;
    background: #1d2a3d;
    padding: 30px;
    border-radius: 18px;
}

h1 {
    color: #54d6ff;
}

/* Hide gate selection radio buttons */

input[type="radio"][name="gate"] {
    position: absolute;
    opacity: 0;
    pointer-events: none;
}

/* Gate selection buttons */

.gate-buttons {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin: 25px 0;
}

.gate-btn {
    padding: 14px 28px;
    min-width: 95px;
    background: #263b55;
    color: white;
    border: 2px solid #54d6ff;
    border-radius: 10px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.25s;
}

.gate-btn:hover {
    background: #365575;
    transform: translateY(-3px);
}

/* Highlight selected gate */

#gate-and:checked ~ .gate-buttons .and-btn,
#gate-or:checked ~ .gate-buttons .or-btn,
#gate-not:checked ~ .gate-buttons .not-btn,
#gate-xor:checked ~ .gate-buttons .xor-btn {
    background: #54d6ff;
    color: #101827;
    box-shadow: 0 0 15px #54d6ff;
}

/* Input controls */

.inputs {
    display: flex;
    justify-content: center;
    gap: 50px;
    margin: 30px;
    flex-wrap: wrap;
}

input[type="radio"]:not([name="gate"]) {
    accent-color: #16a34a;
    cursor: pointer;
}

label {
    cursor: pointer;
}

.bulb {
    width: 80px;
    height: 80px;
    background: #344054;
    border: 5px solid #64748b;
    border-radius: 50%;
    margin: 20px auto;
    transition: 0.3s;
}

.status {
    font-size: 22px;
    font-weight: bold;
}

.gate {
    font-size: 24px;
    color: #54d6ff;
    margin: 25px;
}

.explanation {
    margin-top: 30px;
    padding: 20px;
    background: #101827;
    border-radius: 12px;
    line-height: 1.7;
}

/* Gate output containers */

#gate-and,
#gate-or,
#gate-not,
#gate-xor {
    display: none;
}

.and-output,
.or-output,
.not-output,
.xor-output {
    display: none;
}

/* Display selected gate */

#gate-and:checked ~ .simulator .and-output,
#gate-or:checked ~ .simulator .or-output,
#gate-not:checked ~ .simulator .not-output,
#gate-xor:checked ~ .simulator .xor-output {
    display: block;
}

/* AND GATE */

#gate-and:checked ~ .simulator:has(#a1:checked):has(#b1:checked)
.and-output .bulb {
    background: #ffe66d;
    box-shadow: 0 0 25px #ffe66d, 0 0 55px #ffbf00;
}

#gate-and:checked ~ .simulator .and-output .off-text {
    display: block;
}

#gate-and:checked ~ .simulator:has(#a1:checked):has(#b1:checked)
.and-output .on-text {
    display: block;
}

#gate-and:checked ~ .simulator:has(#a1:checked):has(#b1:checked)
.and-output .off-text {
    display: none;
}

/* OR GATE */

#gate-or:checked ~ .simulator:has(#a1:checked) .or-output .bulb,
#gate-or:checked ~ .simulator:has(#b1:checked) .or-output .bulb {
    background: #ffe66d;
    box-shadow: 0 0 25px #ffe66d, 0 0 55px #ffbf00;
}

#gate-or:checked ~ .simulator .or-output .off-text {
    display: block;
}

#gate-or:checked ~ .simulator:has(#a1:checked) .or-output .on-text,
#gate-or:checked ~ .simulator:has(#b1:checked) .or-output .on-text {
    display: block;
}

#gate-or:checked ~ .simulator:has(#a1:checked) .or-output .off-text,
#gate-or:checked ~ .simulator:has(#b1:checked) .or-output .off-text {
    display: none;
}

/* NOT GATE */

#gate-not:checked ~ .simulator:has(#a0:checked)
.not-output .bulb {
    background: #ffe66d;
    box-shadow: 0 0 25px #ffe66d, 0 0 55px #ffbf00;
}

#gate-not:checked ~ .simulator .not-output .off-text {
    display: block;
}

#gate-not:checked ~ .simulator:has(#a0:checked)
.not-output .on-text {
    display: block;
}

#gate-not:checked ~ .simulator:has(#a0:checked)
.not-output .off-text {
    display: none;
}

/* XOR GATE */

#gate-xor:checked ~ .simulator:has(#a1:checked):has(#b0:checked)
.xor-output .bulb,

#gate-xor:checked ~ .simulator:has(#a0:checked):has(#b1:checked)
.xor-output .bulb {
    background: #ffe66d;
    box-shadow: 0 0 25px #ffe66d, 0 0 55px #ffbf00;
}

#gate-xor:checked ~ .simulator .xor-output .off-text {
    display: block;
}

#gate-xor:checked ~ .simulator:has(#a1:checked):has(#b0:checked)
.xor-output .on-text,

#gate-xor:checked ~ .simulator:has(#a0:checked):has(#b1:checked)
.xor-output .on-text {
    display: block;
}

#gate-xor:checked ~ .simulator:has(#a1:checked):has(#b0:checked)
.xor-output .off-text,

#gate-xor:checked ~ .simulator:has(#a0:checked):has(#b1:checked)
.xor-output .off-text {
    display: none;
}

/* Status text */

.on-text,
.off-text {
    display: none;
}

/* Truth table */

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

td, th {
    padding: 12px;
    border: 1px solid #52627a;
}

th {
    color: #54d6ff;
    background: #263b55;
}

tr:nth-child(even) {
    background: #26364c;
}

/* Mobile layout */

@media(max-width: 550px) {
    .container {
        padding: 18px;
    }

    .gate-btn {
        min-width: 75px;
        padding: 12px 18px;
    }

    .inputs {
        gap: 25px;
    }
}

</style>
</head>

<body>

<div class="container">

<h1>LOGIC GATE SIMULATOR</h1>

<p>Explore Boolean Algebra Interactively</p>

<br>

<h3>CHOOSE YOUR LOGIC GATE</h3>

<!-- Gate selection -->

<input type="radio" name="gate" id="gate-and" checked>
<input type="radio" name="gate" id="gate-or">
<input type="radio" name="gate" id="gate-not">
<input type="radio" name="gate" id="gate-xor">

<div class="gate-buttons">

<label for="gate-and" class="gate-btn and-btn">AND</label>

<label for="gate-or" class="gate-btn or-btn">OR</label>

<label for="gate-not" class="gate-btn not-btn">NOT</label>

<label for="gate-xor" class="gate-btn xor-btn">XOR</label>

</div>


<!-- Input controls -->

<div class="simulator">

<h3>INPUT CONTROLS</h3>

<div class="inputs">

<div>
<h3>INPUT A</h3>

<input type="radio" name="A" id="a0" checked>
<label for="a0">OFF</label>

<input type="radio" name="A" id="a1">
<label for="a1">ON</label>

</div>

<div>

<h3>INPUT B</h3>

<input type="radio" name="B" id="b0" checked>
<label for="b0">OFF</label>

<input type="radio" name="B" id="b1">
<label for="b1">ON</label>

</div>

</div>


<h2 class="gate">VIRTUAL BULB</h2>


<!-- AND OUTPUT -->

<div class="and-output">

<div class="bulb"></div>

<p class="status on-text">ON (1)</p>
<p class="status off-text">OFF (0)</p>

</div>


<!-- OR OUTPUT -->

<div class="or-output">

<div class="bulb"></div>

<p class="status on-text">ON (1)</p>
<p class="status off-text">OFF (0)</p>

</div>


<!-- NOT OUTPUT -->

<div class="not-output">

<div class="bulb"></div>

<p class="status on-text">ON (1)</p>
<p class="status off-text">OFF (0)</p>

</div>


<!-- XOR OUTPUT -->

<div class="xor-output">

<div class="bulb"></div>

<p class="status on-text">ON (1)</p>
<p class="status off-text">OFF (0)</p>

</div>

</div>


<!-- Explanation -->

<div class="explanation">

<h3>BOOLEAN LOGIC</h3>

<p>AND: Output is ON only when both inputs are ON.</p>

<p>OR: Output is ON when at least one input is ON.</p>

<p>NOT: Output is the opposite of Input A.</p>

<p>XOR: Output is ON when inputs are different.</p>

</div>


<!-- Truth table -->

<h3>TRUTH TABLE</h3>

<table>

<tr>
<th>Gate</th>
<th>A</th>
<th>B</th>
<th>Output</th>
</tr>

<tr><td>AND</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>AND</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>AND</td><td>1</td><td>0</td><td>0</td></tr>
<tr><td>AND</td><td>1</td><td>1</td><td>1</td></tr>

<tr><td>OR</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>OR</td><td>0</td><td>1</td><td>1</td></tr>
<tr><td>OR</td><td>1</td><td>0</td><td>1</td></tr>
<tr><td>OR</td><td>1</td><td>1</td><td>1</td></tr>

<tr><td>NOT</td><td>0</td><td>—</td><td>1</td></tr>
<tr><td>NOT</td><td>1</td><td>—</td><td>0</td></tr>

<tr><td>XOR</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>XOR</td><td>0</td><td>1</td><td>1</td></tr>
<tr><td>XOR</td><td>1</td><td>0</td><td>1</td></tr>
<tr><td>XOR</td><td>1</td><td>1</td><td>0</td></tr>

</table>

</div>

</body>
</html>
