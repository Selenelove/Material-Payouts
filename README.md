# Material-Payouts
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Material Price Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>Material Pricing Calculator</h1>

    <label>Material Name</label>
    <input type="text" id="material" placeholder="Steel">

    <label>Cost Per Unit ($)</label>
    <input type="number" id="cost" placeholder="100">

    <label>Quantity</label>
    <input type="number" id="qty" placeholder="5">

    <label>Tax (%)</label>
    <input type="number" id="tax" value="0">

    <label>Profit Margin (%)</label>
    <input type="number" id="margin" value="20">

    <button onclick="calculate()">Calculate</button>

    <div class="results">
        <p><strong>Total Material Cost:</strong> $<span id="materialCost">0.00</span></p>
        <p><strong>Tax:</strong> $<span id="taxCost">0.00</span></p>
        <p><strong>Total Cost:</strong> $<span id="totalCost">0.00</span></p>
        <p><strong>Suggested Selling Price:</strong> $<span id="sellPrice">0.00</span></p>
        <p><strong>Profit:</strong> $<span id="profit">0.00</span></p>
    </div>
</div>

<script src="script.js"></script>

</body>
</html>
