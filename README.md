# mtf-bss-2

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>MTF-BSS 2.2</title>

<style>

.brand-header{
  display:flex;
  align-items:center;
  gap:14px;
  margin:10px 0 20px;
}

.brand-logo{
  width:100px;
  height:100px;
  object-fit:contain;
  border-radius:12px;
}

.brand-header h1{
  margin:0 0 5px;
}

.brand-header p{
  margin:4px 0;
}


*{box-sizing:border-box}

body{
  margin:0;padding:12px;background:#101827;color:#fff;
  font-family:Arial,sans-serif;overflow-x:hidden
}
main{width:100%;max-width:850px;margin:auto}
h1{font-size:26px;margin-bottom:5px}
h2{font-size:20px}
h3{font-size:18px;margin-top:0}
.muted{color:#aab7c8}
.panel{
  background:#1d293b;border:1px solid #344256;
  border-radius:14px;padding:16px;margin:12px 0
}
.score{
  font-size:clamp(30px,8vw,42px);
  font-weight:bold;overflow-wrap:anywhere
}
button{
  width:100%;padding:16px;margin:7px 0;border:0;
  border-radius:10px;font-size:16px;font-weight:bold;
  cursor:pointer
}
.market{background:#2563eb;color:white}
.bias{background:#16a34a;color:white}
button:disabled{opacity:.5}
.buy{color:#22c55e}
.sell{color:#ef4444}
.neutral{color:#facc15}
.results-grid{
  display:grid;grid-template-columns:1fr;gap:12px
}
.tf-card{
  background:#111c2c;border:1px solid #344256;
  border-radius:12px;padding:15px;min-width:0
}
.tf-header{
  display:flex;align-items:center;justify-content:space-between;
  gap:8px;border-bottom:1px solid #344256;
  padding-bottom:10px;margin-bottom:10px
}
.tf-name{font-size:21px;font-weight:bold}
.tf-bias{font-size:19px;font-weight:bold}
.detail-row{
  display:flex;justify-content:space-between;gap:10px;
  padding:7px 0;border-bottom:1px solid #263449;
  font-size:14px
}
.detail-row span:first-child{color:#aab7c8}
.detail-row span:last-child{
  text-align:right;font-weight:bold;overflow-wrap:anywhere
}
.tf-time{
  margin-top:12px;font-size:12px;color:#aab7c8;line-height:1.5
}
.score-pill{
  background:#263449;border-radius:8px;
  padding:7px 10px;font-weight:bold;white-space:nowrap
}
.status{font-size:13px;line-height:1.5;overflow-wrap:anywhere}
@media(min-width:600px){
  body{padding:20px}
  .results-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
}
@media(min-width:850px){
  .results-grid{grid-template-columns:repeat(3,minmax(0,1fr))}
}
</style>
</head>

<body>
<main>

<div class="brand-header">
  <img
    src="Golden Bull Bear Trading Emblem.png"
    alt="MTF-BSS Golden Bull Bear Trading Emblem"
    class="brand-logo"
  >
  <div>
    <h1>MTF-BSS</h1>
    <p class="muted">Multi-Timeframe Gold Bias System</p>
    <p class="muted">EST. 2027</p>
  </div>
</div>

<div class="panel">
<p class="muted">OVERALL MARKET BIAS</p>
<div class="score neutral" id="overall">WAITING</div>
<p class="muted">TOTAL SCORE</p>
<div class="score" id="total">0 / 16</div>
<p class="muted" id="agreement">Timeframe agreement: Waiting</p>
</div>

<div class="panel">
<h3>Market Data</h3>
<p>Symbol: <b>GC=F</b></p>
<p>Latest price: <b id="price">Not loaded</b></p>
<p class="muted status" id="marketStatus">
Market data not loaded.
</p>
<button class="market" id="marketBtn"
onclick="refreshMarket()">REFRESH MARKET</button>
</div>

<div class="panel">
<h3>Bias Analysis</h3>
<p class="muted">Analyze after downloading market data.</p>
<button class="bias" id="biasBtn"
onclick="refreshBias()">REFRESH BIAS</button>
<p id="biasStatus" class="muted status">
Waiting for market data.
</p>
</div>

<div class="panel">
<h2>Multi-Timeframe Results</h2>
<p class="muted">Individual timeframe analysis</p>
<div id="results" class="results-grid">
<div class="tf-card">Daily: WAITING</div>
<div class="tf-card">4H: WAITING</div>
<div class="tf-card">1H: WAITING</div>
<div class="tf-card">15M: WAITING</div>
<div class="tf-card">5M: WAITING</div>
<div class="tf-card">1M: WAITING</div>
</div>
</div>

<div class="panel">
<h3>System Information</h3>
<p class="muted">Source: Yahoo Finance Gold Futures (GC=F)</p>
<p class="muted">Mode: MANUAL REFRESH ONLY</p>
<p class="muted" id="updated">Last market update: None</p>
<p class="muted">
Note: GC=F is a Gold Futures proxy, not the XM XAUUSD feed.
</p>
<p class="muted">
Agreement is indicator alignment, not a probability of winning.
</p>
</div>

</main>

<script>
"use strict";

const API="https://mtf-bss-api2.mejosf25.workers.dev";

const settings={
  Daily:["1d","6mo"],
  "1H":["1h","3mo"],
  "15M":["15m","7d"],
  "5M":["5m","7d"],
  "1M":["1m","7d"]
};

const weights={
  Daily:5,
  "4H":4,
  "1H":3,
  "15M":2,
  "5M":1,
  "1M":1
};

let marketData=null;
let analysisResults=null;

function showStatus(id,message){
  document.getElementById(id).textContent=message;
}

async function downloadCandles(interval,range){
  const url=API+"/?interval="+
    encodeURIComponent(interval)+
    "&range="+encodeURIComponent(range);

  const response=await fetch(url);

  if(!response.ok){
    throw new Error("HTTP "+response.status);
  }

  const json=await response.json();

  if(!json.success || !Array.isArray(json.candles) ||
     json.candles.length===0){
    throw new Error(json.error||"No candles returned");
  }

  return json.candles;
}

async function refreshMarket(){
  const btn=document.getElementById("marketBtn");
  btn.disabled=true;

  showStatus("marketStatus","Downloading market candles...");
  showStatus("biasStatus","Waiting for market data...");

  try{
    const names=Object.keys(settings);

    const responses=await Promise.all(
      names.map(async name=>{
        const [interval,range]=settings[name];
        const candles=await downloadCandles(interval,range);
        return [name,candles];
      })
    );

    const downloaded={};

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
    const latest=oneMinute[oneMinute.length-1];

    document.getElementById("price").textContent=
      Number(latest.close).toFixed(2);

    showStatus(
      "marketStatus",
      "Market data downloaded successfully. Press REFRESH BIAS."
    );

    showStatus(
      "biasStatus",
      "New data ready. Bias not calculated yet."
    );

    document.getElementById("updated").textContent=
      "Last market update: "+new Date().toLocaleString();

    document.getElementById("overall").textContent="WAITING";
    document.getElementById("overall").className="score neutral";
    document.getElementById("total").textContent="0 / 16";
    document.getElementById("agreement").textContent=
      "Timeframe agreement: Waiting";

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
    const bucket=Math.floor(Number(c.time)/14400)*14400;

    if(!groups[bucket]){
      groups[bucket]={
        time:bucket,
        open:Number(c.open),
        high:Number(c.high),
        low:Number(c.low),
        close:Number(c.close),
        volume:Number(c.volume)||0
      };
    }else{
      groups[bucket].high=Math.max(groups[bucket].high,Number(c.high));
      groups[bucket].low=Math.min(groups[bucket].low,Number(c.low));
      groups[bucket].close=Number(c.close);
      groups[bucket].volume+=(Number(c.volume)||0);
    }
  });

  return Object.values(groups).sort((a,b)=>a.time-b.time);
}

function ema(values,period){
  if(values.length===0) throw new Error("No price values");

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
  if(values.length<=period){
    throw new Error("Not enough candles for RSI");
  }

  let gains=0;
  let losses=0;

  for(let i=1;i<=period;i++){
    const change=values[i]-values[i-1];
    if(change>0) gains+=change;
    else losses-=change;
  }

  let avgGain=gains/period;
  let avgLoss=losses/period;

  let value=avgLoss===0?100:
    100-100/(1+avgGain/avgLoss);

  for(let i=period+1;i<values.length;i++){
    const change=values[i]-values[i-1];

    avgGain=(avgGain*(period-1)+Math.max(change,0))/period;
    avgLoss=(avgLoss*(period-1)+Math.max(-change,0))/period;

    value=avgLoss===0?100:
      100-100/(1+avgGain/avgLoss);
  }

  return value;
}

function findMarketStructure(highs,lows){
  const left=3;
  const right=3;
  const swingHighs=[];
  const swingLows=[];

  for(let i=left;i<highs.length-right;i++){
    let isHigh=true;
    let isLow=true;

    for(let j=1;j<=left;j++){
      if(highs[i]<=highs[i-j]) isHigh=false;
      if(lows[i]>=lows[i-j]) isLow=false;
    }

    for(let j=1;j<=right;j++){
      if(highs[i]<=highs[i+j]) isHigh=false;
      if(lows[i]>=lows[i+j]) isLow=false;
    }

    if(isHigh) swingHighs.push(highs[i]);
    if(isLow) swingLows.push(lows[i]);
  }

  if(swingHighs.length<2 || swingLows.length<2){
    return {label:"INSUFFICIENT SWINGS",bias:"NEUTRAL"};
  }

  const previousHigh=swingHighs[swingHighs.length-2];
  const latestHigh=swingHighs[swingHighs.length-1];
  const previousLow=swingLows[swingLows.length-2];
  const latestLow=swingLows[swingLows.length-1];

  const highHigher=latestHigh>previousHigh;
  const lowHigher=latestLow>previousLow;
  const highLower=latestHigh<previousHigh;
  const lowLower=latestLow<previousLow;

  if(highHigher && lowHigher){
    return {label:"HH + HL",bias:"BUY"};
  }

  if(highLower && lowLower){
    return {label:"LH + LL",bias:"SELL"};
  }

  return {label:"MIXED / RANGE",bias:"NEUTRAL"};
}

function analyze(candles){
  const closed=candles.slice(0,-1);

  if(closed.length<50){
    throw new Error("Not enough completed candles");
  }

  const closes=closed.map(c=>Number(c.close));
  const highs=closed.map(c=>Number(c.high));
  const lows=closed.map(c=>Number(c.low));

  if([...closes,...highs,...lows].some(v=>!Number.isFinite(v))){
    throw new Error("Invalid candle values");
  }

  const e20=ema(closes,20);
  const e50=ema(closes,50);
  const rsi=calculateRSI(closes);
  const last=closed.length-1;

  const emaBias=e20[last]>e50[last]?"BUY":
    e20[last]<e50[last]?"SELL":"NEUTRAL";

  const rsiBias=rsi>55?"BUY":
    rsi<45?"SELL":"NEUTRAL";

  let rsiStrength="NEUTRAL";

  if(rsi>=70) rsiStrength="STRONG BULLISH";
  else if(rsi>=60) rsiStrength="BULLISH";
  else if(rsi>=55) rsiStrength="MILD BULLISH";
  else if(rsi<=30) rsiStrength="STRONG BEARISH";
  else if(rsi<=40) rsiStrength="BEARISH";
  else if(rsi<=45) rsiStrength="MILD BEARISH";

  const structure=findMarketStructure(highs,lows);

  const votes=[emaBias,rsiBias,structure.bias];
  const buyVotes=votes.filter(v=>v==="BUY").length;
  const sellVotes=votes.filter(v=>v==="SELL").length;

  const bias=buyVotes>=2?"BUY":
    sellVotes>=2?"SELL":"NEUTRAL";

  return {
    bias,
    ema:emaBias,
    ema20:e20[last].toFixed(2),
    ema50:e50[last].toFixed(2),
    rsiBias,
    rsi:rsi.toFixed(2),
    rsiStrength,
    structure:structure.bias,
    structureLabel:structure.label,
    buyVotes,
    sellVotes,
    price:closes[last].toFixed(2),
    candleTime:new Date(
      Number(closed[last].time)*1000
    ).toLocaleString()
  };
}

function overallName(score){
  if(score>=12) return "STRONG BUY";
  if(score>=7) return "BUY";
  if(score>=3) return "WEAK BUY";
  if(score<=-12) return "STRONG SELL";
  if(score<=-7) return "SELL";
  if(score<=-3) return "WEAK SELL";
  return "NEUTRAL";
}

function resetRows(){
  document.getElementById("results").innerHTML=
    Object.keys(weights).map(tf=>`
      <div class="tf-card">
        <div class="tf-header">
          <span class="tf-name">${tf}</span>
          <span class="neutral tf-bias">WAITING</span>
        </div>
        <p class="muted">Waiting for bias analysis.</p>
      </div>
    `).join("");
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

    const names=Object.keys(weights);
    const buyCount=names.filter(tf=>results[tf].bias==="BUY").length;
    const sellCount=names.filter(tf=>results[tf].bias==="SELL").length;

    let agreementText="Mixed timeframe agreement";

    if(buyCount>sellCount){
      agreementText="BUY agreement: "+buyCount+"/6 timeframes";
    }else if(sellCount>buyCount){
      agreementText="SELL agreement: "+sellCount+"/6 timeframes";
    }else{
      agreementText="No clear timeframe agreement";
    }

    document.getElementById("agreement").textContent=agreementText;

    document.getElementById("results").innerHTML=
      names.map(tf=>{
        const r=results[tf];

        const score=r.bias==="BUY"?weights[tf]:
          r.bias==="SELL"?-weights[tf]:0;

        const scoreText=(score>0?"+":"")+score;

        return `
          <div class="tf-card">
            <div class="tf-header">
              <span class="tf-name">${tf}</span>
              <span class="tf-bias ${r.bias.toLowerCase()}">
                ${r.bias}
              </span>
            </div>

            <div class="detail-row">
              <span>Timeframe Score</span>
              <span class="score-pill">${scoreText}</span>
            </div>

            <div class="detail-row">
              <span>EMA 20</span><span>${r.ema20}</span>
            </div>

            <div class="detail-row">
              <span>EMA 50</span><span>${r.ema50}</span>
            </div>

            <div class="detail-row">
              <span>EMA Bias</span>
              <span class="${r.ema.toLowerCase()}">${r.ema}</span>
            </div>

            <div class="detail-row">
              <span>RSI 14</span><span>${r.rsi}</span>
            </div>

            <div class="detail-row">
              <span>RSI Bias</span>
              <span class="${r.rsiBias.toLowerCase()}">${r.rsiBias}</span>
            </div>

            <div class="detail-row">
              <span>RSI Strength</span><span>${r.rsiStrength}</span>
            </div>

            <div class="detail-row">
              <span>Structure</span>
              <span class="${r.structure.toLowerCase()}">
                ${r.structureLabel}
              </span>
            </div>

            <div class="detail-row">
              <span>Buy Votes</span><span>${r.buyVotes}/3</span>
            </div>

            <div class="detail-row">
              <span>Sell Votes</span><span>${r.sellVotes}/3</span>
            </div>

            <div class="detail-row">
              <span>Closed Price</span><span>${r.price}</span>
            </div>

            <div class="tf-time">
              Last completed candle:<br>${r.candleTime}
            </div>
          </div>
        `;
      }).join("");

    const overall=overallName(total);

    document.getElementById("overall").textContent=overall;
    document.getElementById("overall").className=
      "score "+(total>0?"buy":total<0?"sell":"neutral");

    document.getElementById("total").textContent=total+" / 16";

    showStatus(
      "biasStatus",
      "Analysis completed. Last completed candles used."
    );

  }catch(error){
    showStatus("biasStatus","ANALYSIS ERROR: "+error.message);
  }finally{
    btn.disabled=false;
  }
}
</script>
</body>
</html>
