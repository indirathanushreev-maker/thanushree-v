<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>Currency Converter</title>
    <link rel="stylesheet" href="src/css/styles.css" />
</head>
<body>
    <main class="app">
        <h1>Currency Converter</h1>

        <section class="converter">
            <div class="row">
                <input id="amount" type="number" step="any" placeholder="Amount" />
                <select id="from-currency"></select>
                <select id="to-currency"></select>
                <button id="convert-btn">Convert</button>
            </div>
            <div id="result" class="result">Result: —</div>
        </section>

        <section class="rates">
            <h2>Custom Rates (add / edit / delete)</h2>
            <form id="rate-form" class="rate-form" autocomplete="off">
                <select id="rate-from"></select>
                <select id="rate-to"></select>
                <input id="rate-value" type="number" step="any" placeholder="Rate (to/from)" />
                <button type="submit">Add Rate</button>
            </form>

            <ul id="rate-list" class="rate-list"></ul>
        </section>
    </main>

    <script src="src/js/storage.js"></script>
    <script src="src/js/app.js"></script>
</body>
</html>
