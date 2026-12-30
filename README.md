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
main{max-width:700px;margin:auto}
.panel{background:#1d293b;border:1px solid #344256;border-radius:14px;padding:18px;margin:14px 0}
.muted{color:#aab7c8}
.score{font-size:38px;font-weight:bold}
button{width:100%;padding:15px;margin:7px 0;border:0;border-radius:10px;font-size:15px;font-weight:bold}
.market{background:#2563eb;color:white}
.bias{background:#16a34a;color:white}
button:disabled{opacity:.5}
table{width:100%;border-collapse:collapse}
td,th{padding:11px 5px;text-align:left;border-bottom:1px solid #344256}
.buy{color:#22c55e}.sell{color:#ef4444}.neutral{color:#facc15}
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
<p>Latest price: <b id="price">Not loaded</b></p>
<p class="muted" id="marketStatus">Market data not loaded.</p>
<button class="market" id="marketBtn" onclick="refreshMarket()">REFRESH MARKET</button>
</div>

<div class="panel">
<h3>Bias Analysis</h3>
<p class="muted">Analyze only after downloading market data.</p>
<button class="bias" id="biasBtn" onclick="refreshBias()">REFRESH BIAS</button>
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
<p class="muted">Source: Yahoo Finance Gold Futures (GC=F)</p>
<p class="muted">Mode: MANUAL REFRESH ONLY</p>
<p class="muted" id="updated">Last market update: None</p>
</div>
</main>

<script>
const API = "https://mtf-bss-api2.mejosf25.workers.dev";

const settings = {
  Daily: ["1d","6mo"],
  "1H": ["1h","3mo"],
  "15M": ["15m","7d"],
  "5M": ["5m","7d"],
  "1M": ["1m","7d"]
};

const weights = {
  Daily:5, "4H":4, "1H":3,
  "15M":2, "5M":1, "1M":1
};

let marketData = null;
let analysisResults = null;

function showStatus(id,message){
  document.getElementById(id).textContent=message;
}

async function downloadCandles(interval,range){
  const url = API + "/?interval=" +
    encodeURIComponent(interval) +
    "&range=" + encodeURIComponent(range);

  const response = await fetch(url);
  if(!response.ok) throw new Error("HTTP "+response.status);

  const json = await response.json();
  if(!json.success || !json.candles?.length){
    throw new Error(json.error || "No candles returned");
  }
  return json.candles;
}

async function refreshMarket(){
  const btn=document.getElementById("marketBtn");
  btn.disabled=true;
  showStatus("marketStatus","Downloading market candles...");

  try{
    const downloaded={};
    const names=Object.keys(settings);

    const responses=await Promise.all(
      names.map(async name=>{
        const [interval,range]=settings[name];
        return [name,await downloadCandles(interval,range)];
      })
    );

    responses.forEach(([name,candles])=>{
      downloaded[name]=candles;
    });

    downloaded["4H"]=makeFourHourCandles(downloaded["1H"]);

    for(const tf of Object.keys(weights)){
      if(!downloaded[tf] || downloaded[tf].length<60){
        throw new Error("Insufficient candles for "+tf);
      }
    }

    marketData=downloaded;
    analysisResults=null;

    const oneMinute=downloaded["1M"];
    document.getElementById("price").textContent=
      Number(oneMinute[oneMinute.length-1].close).toFixed(2);

    showStatus("marketStatus","Market data downloaded successfully. Press REFRESH BIAS.");
    showStatus("biasStatus","New data ready. Bias not calculated yet.");
    document.getElementById("updated").textContent=
      "Last market update: "+new Date().toLocaleString();

    document.getElementById("overall").textContent="WAITING";
    document.getElementById("overall").className="score neutral";
    document.getElementById("total").textContent="0 / 16";
    resetRows();

  }catch(error){
    showStatus("marketStatus","DATA ERROR: "+error.message);
  }finally{
    btn.disabled=false;
  }
}

function makeFourHourCandles(hourly){
  const groups={};

  hourly.forEach(c=>{
    const bucket=Math.floor(c.time/14400)*14400;
    if(!groups[bucket]){
      groups[bucket]={
        time:bucket,open:c.open,high:c.high,
        low:c.low,close:c.close,volume:c.volume||0
      };
    }else{
      groups[bucket].high=Math.max(groups[bucket].high,c.high);
      groups[bucket].low=Math.min(groups[bucket].low,c.low);
      groups[bucket].close=c.close;
      groups[bucket].volume+=(c.volume||0);
    }
  });

  return Object.values(groups).sort((a,b)=>a.time-b.time);
}

function ema(values,period){
  const k=2/(period+1);
  let result=values[0];
  const output=[result];
  for(let i=1;i<values.length;i++){
    result=values[i]*k+result*(1-k);
    output.push(result);
  }
  return output;
}

function calculateRSI(values,period=14){
  let gains=0,losses=0;
  for(let i=1;i<=period;i++){
    const change=values[i]-values[i-1];
    if(change>0) gains+=change;
    else losses-=change;
  }
  let avgGain=gains/period;
  let avgLoss=losses/period;
  let value=avgLoss===0?100:100-100/(1+avgGain/avgLoss);

  for(let i=period+1;i<values.length;i++){
    const change=values[i]-values[i-1];
    avgGain=(avgGain*(period-1)+Math.max(change,0))/period;
    avgLoss=(avgLoss*(period-1)+Math.max(-change,0))/period;
    value=avgLoss===0?100:100-100/(1+avgGain/avgLoss);
  }
  return value;
}

function analyze(candles){
  const closed=candles.slice(0,-1);
  if(closed.length<50) throw new Error("Not enough completed candles");

  const closes=closed.map(c=>Number(c.close));
  const highs=closed.map(c=>Number(c.high));
  const lows=closed.map(c=>Number(c.low));

  const e20=ema(closes,20);
  const e50=ema(closes,50);
  const rsi=calculateRSI(closes);

  const last=closed.length-1;
  const emaBias=e20[last]>e50[last]?"BUY":
    e20[last]<e50[last]?"SELL":"NEUTRAL";

  const rsiBias=rsi>55?"BUY":rsi<45?"SELL":"NEUTRAL";

  const previousHigh=Math.max(...highs.slice(-22,-12));
  const previousLow=Math.min(...lows.slice(-22,-12));
  const recentHigh=Math.max(...highs.slice(-12));
  const recentLow=Math.min(...lows.slice(-12));

  const structureBias=
    recentHigh>previousHigh && recentLow>previousLow?"BUY":
    recentHigh<previousHigh && recentLow<previousLow?"SELL":
    "NEUTRAL";

  const votes=[emaBias,rsiBias,structureBias];
  const bias=votes.filter(v=>v==="BUY").length>=2?"BUY":
    votes.filter(v=>v==="SELL").length>=2?"SELL":"NEUTRAL";

  return {
    bias,ema:emaBias,rsiBias,
    rsi:rsi.toFixed(2),
    structure:structureBias,
    price:closes[last].toFixed(2),
    candleTime:new Date(closed[last].time*1000).toLocaleString()
  };
}

function overallName(score){
  if(score>=12)return "STRONG BUY";
  if(score>=7)return "BUY";
  if(score>=3)return "WEAK BUY";
  if(score<=-12)return "STRONG SELL";
  if(score<=-7)return "SELL";
  if(score<=-3)return "WEAK SELL";
  return "NEUTRAL";
}

function resetRows(){
  document.getElementById("results").innerHTML=
    Object.keys(weights).map(tf=>
      `<tr><td>${tf}</td><td>WAITING</td><td>0</td></tr>`
    ).join("");
}

function refreshBias(){
  if(!marketData){
    showStatus("biasStatus","Please press REFRESH MARKET first.");
    return;
  }

  const btn=document.getElementById("biasBtn");
  btn.disabled=true;

  try{
    const results={};
    let total=0;

    for(const tf of Object.keys(weights)){
      results[tf]=analyze(marketData[tf]);
      const bias=results[tf].bias;
      total+=bias==="BUY"?weights[tf]:
        bias==="SELL"?-weights[tf]:0;
    }

    analysisResults=results;

    document.getElementById("results").innerHTML=
      Object.keys(weights).map(tf=>{
        const r=results[tf];
        const score=r.bias==="BUY"?weights[tf]:
          r.bias==="SELL"?-weights[tf]:0;
        return `<tr>
          <td>${tf}</td>
          <td class="${r.bias.toLowerCase()}">${r.bias}</td>
          <td>${score>0?"+":""}${score}</td>
        </tr>`;
      }).join("");

    const overall=overallName(total);
    document.getElementById("overall").textContent=overall;
    document.getElementById("overall").className=
      "score "+(total>0?"buy":total<0?"sell":"neutral");
    document.getElementById("total").textContent=total+" / 16";

    showStatus("biasStatus","Analysis completed. Last closed candles used.");
  }catch(error){
    showStatus("biasStatus","ANALYSIS ERROR: "+error.message);
  }finally{
    btn.disabled=false;
  }
}
</script>
</body>
</html>
