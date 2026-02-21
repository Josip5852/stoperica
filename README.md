<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Stoperica</title>
<style>
body{margin:0;background:#0b0f14;color:white;
display:flex;justify-content:center;align-items:center;height:100vh;font-family:-apple-system}
.time{font-size:60px;font-weight:bold;margin-bottom:20px;text-align:center}
button{font-size:18px;padding:12px 20px;margin:5px;border-radius:10px;border:none;background:#1c2a44;color:white}
</style>
</head>
<body>
<div>
<div id="display" class="time">00:00.00</div>
<div style="text-align:center">
<button onclick="start()">Start</button>
<button onclick="stop()">Stop</button>
<button onclick="reset()">Reset</button>
</div>
</div>

<script>
let startTime=0,elapsed=0,timer,running=false;
function format(ms){
let cs=Math.floor(ms/10)%100;
let s=Math.floor(ms/1000)%60;
let m=Math.floor(ms/60000);
return String(m).padStart(2,'0')+":"+String(s).padStart(2,'0')+"."+String(cs).padStart(2,'0');
}
function start(){
if(running)return;
running=true;
startTime=Date.now()-elapsed;
timer=setInterval(()=>{
elapsed=Date.now()-startTime;
document.getElementById("display").innerText=format(elapsed);
},10);
}
function stop(){running=false;clearInterval(timer);}
function reset(){running=false;clearInterval(timer);elapsed=0;
document.getElementById("display").innerText="00:00.00";}
</script>
</body>
</html>
