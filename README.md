# mtf-bss-2
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>MTF-BSS 2.0</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:18px;background:#101827;color:#fff;font-family:Arial,sans-serif}
main{max-width:650px;margin:auto}
.panel{background:#1d293b;border:1px solid #344256;border-radius:14px;padding:18px;margin:14px 0}
h1{font-size:25px}
.muted{color:#aab7c8}
.score{font-size:40px;font-weight:bold}
button{width:100%;padding:15px;margin:7px 0;border:0;border-radius:10px;font-weight:bold;font-size:15px;cursor:pointer}
.market{background:#2563eb;color:white}
.bias{background:#16a34a;color:white}
button:disabled{opacity:.5}
table{width:100%;border-collapse:collapse}
td,th{padding:12px 5px;text-align:left;border-bottom:1px solid #344256}
.buy{color:#22c55e}
.sell{color:#ef4444}
.neutral{color:#facc15}
</style>
</head>
<body>
<main>
<h1>MTF-BSS 2.0</h1>
<p class="muted">Multi-Timeframe Gold Bias System</p>

<div class="panel">
<p class="muted">OVERALL MARKET BIAS</p>
<div class="score neutral" id="overall">WAITING</div>
<p class="muted">TOTAL SCORE</p>
<div class="score" id="total">0 / 16</div>
</div>

<div class="panel">
<h3>Market Data</h3>
<p>Symbol: <b>GC=F</b></p>
<p>Price: <b id="price">Not loaded</b></p>
<p class="muted" id="marketStatus">Market data not loaded.</p>
<button class="market" id="marketBtn" onclick="refreshMarket()">
REFRESH MARKET
</button>
</div>

<div class="panel">
<h3>Bias Analysis</h3>
<p class="muted">Uses the last downloaded market candles.</p>
<button class="bias" id="biasBtn" onclick="refreshBias()">
REFRESH BIAS
</button>
<p id="biasStatus" class="muted">Waiting for market data.</p>
</div>

<div class="panel">
<h3>Multi-Timeframe Results</h3>
<table>
<thead><tr><th>Timeframe</th><th>Bias</th><th>Score</th></tr></thead>
<tbody id="results">
<tr><td>Daily</td><td>WAITING</td><td>0</td></tr>
<tr><td>4H</td><td>WAITING</td><td>0</td></tr>
<tr><td>1H</td><td>WAITING</td><td>0</td></tr>
<tr><td>15M</td><td>WAITING</td><td>0</td></tr>
<tr><td>5M</td><td>WAITING</td><td>0</td></tr>
<tr><td>1M</td><td>WAITING</td><td>0</td></tr>
</tbody>
</table>
</div>

<div class="panel">
<h3>System Information</h3>
<p class="muted">Data source: Gold Futures proxy (GC=F)</p>
<p class="muted">Refresh mode: MANUAL ONLY</p>
<p class="muted" id="updated">Last update: None</p>
</div>
</main>

<script>
let marketData = null;
let analyzed = false;

async function refreshMarket(){
  const btn=document.getElementById("marketBtn");
  const status=document.getElementById("marketStatus");
  btn.disabled=true;
  status.textContent="Preparing market data connection...";

  try{
    // Market-data backend will be connected in the next setup step.
    throw new Error("Market data backend is not connected yet.");
  }catch(error){
    status.textContent="DATA ERROR: "+error.message;
  }finally{
    btn.disabled=false;
  }
}

function refreshBias(){
  const status=document.getElementById("biasStatus");

  if(!marketData){
    status.textContent="Please refresh market data first. Data connection is not ready.";
    return;
  }

  status.textContent="Analysis engine is ready for downloaded candles.";
}
</script>
</body>
</html>
