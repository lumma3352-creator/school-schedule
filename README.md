# school-schedule
 Моё школьное расписание
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#252431">
<title>Расписание</title>
<style>
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(circle at 20% 10%,#5c5863,#242431 65%);font-family:Arial,sans-serif;color:#fff;display:grid;place-items:center;padding:14px}
.widget{width:min(100%,470px);display:grid;grid-template-columns:1.15fr .9fr;gap:14px;padding:20px;border:1.5px solid #ffffffa8;border-radius:28px;background:linear-gradient(140deg,#4b5261f2,#252833f5);box-shadow:0 18px 50px #0007}
.k{color:#f3dc9b;font-size:12px;font-weight:bold;letter-spacing:1.5px}
.date{font-size:13px;color:#ddd;margin-top:6px}
h1{font-size:24px;margin:14px 0 20px}
.label{font-size:11px;color:#f3dc9b;font-weight:bold;letter-spacing:1.3px;margin-bottom:7px}
.subject{font-size:21px;font-weight:bold;line-height:1.15;overflow-wrap:anywhere}
.time{font-size:13px;color:#c9c7cf;margin-top:6px}
.side{border:1px solid #ffffff45;border-radius:22px;padding:16px 13px;display:flex;flex-direction:column;justify-content:center}
.next{border-top:1px solid #ffffff35;margin-top:18px;padding-top:15px}
.footer,#details{grid-column:1/-1}
.footer{display:flex;justify-content:space-between;align-items:center;color:#c9c7cf;font-size:12px}
button{border:0;border-radius:18px;background:#f3dc9b;color:#302c2a;font-weight:bold;padding:10px 14px}
.dayrow{display:flex;gap:6px;flex-wrap:wrap;margin:12px 0}
.dayrow button{background:#ffffff20;color:white;border:1px solid #ffffff40;padding:8px 10px}
.dayrow button.active{background:#f3dc9b;color:#302c2a}
.lesson{display:flex;justify-content:space-between;gap:8px;padding:9px 2px;border-bottom:1px solid #ffffff20;font-size:14px}
.lesson small{color:#c9c7cf;white-space:nowrap}
@media(max-width:360px){.widget{padding:14px;gap:9px}.subject{font-size:18px}h1{font-size:21px}}
</style>
</head>
<body>
<main class="widget">
<section>
<div class="k">РАСПИСАНИЕ</div>
<div class="date" id="date"></div>
<h1 id="day"></h1>
<div class="label">СЕЙЧАС</div>
<div class="subject" id="current"></div>
<div class="time" id="currentTime"></div>
</section>
<section class="side">
<div class="label">● ДАЛЬШЕ</div>
<div class="subject" id="next"></div>
<div class="time" id="nextTime"></div>
<div class="next">
<div class="label">ПОСЛЕ УРОКОВ</div>
<div class="subject" id="after">Свободное время</div>
</div>
</section>
<div class="footer"><span>Твоё школьное расписание</span><button id="toggle">Все уроки</button></div>
<section id="details" hidden><div class="dayrow" id="days"></div><div id="lessons"></div></section>
</main>
<script>
const T=[["13:10","13:50"],["14:05","14:45"],["15:00","15:40"],["15:50","16:30"],["16:40","17:20"],["17:25","18:05"],["18:10","18:50"]];
const S={
1:["История","Алгебра","ОБЗР","География","Биология","Русский язык","Разговор о важном"],
2:["Физика","Алгебра","Русский язык","Литература","Химия","Финансовая грамотность","Английский язык"],
3:["География","Физкультура","Биология","Алгебра","Физика","Геометрия","Музыка"],
4:["Физкультура","История","Химия","Английский язык","Геометрия","Литература","Профориентация"],
5:["Английский / Информатика","Русский язык","Физика","Труд","Информатика / Английский","ВиС","Читательская грамотность"]
};
const N=["","Понедельник","Вторник","Среда","Четверг","Пятница","Суббота","Воскресенье"];
const mins=x=>{let [h,m]=x.split(":").map(Number);return h*60+m};
function update(){
let d=new Date(),w=d.getDay()||7,m=d.getHours()*60+d.getMinutes(),a=S[w]||[];
let i=a.findIndex((_,j)=>m>=mins(T[j][0])&&m<=mins(T[j][1]));
let n=a.findIndex((_,j)=>mins(T[j][0])>m);
document.getElementById("date").textContent=d.toLocaleDateString("ru-RU",{weekday:"short",day:"numeric",month:"short"})+" · "+d.toLocaleTimeString("ru-RU",{hour:"2-digit",minute:"2-digit"});
document.getElementById("day").textContent=N[w];
let c="Уроки закончились",ct="",nx="Свободное время",nt="",af="Отдыхай";
if(!a.length)c="Выходной";
else if(i>=0){c=a[i];ct=T[i].join("–");nx=a[i+1]||"Уроки закончились";nt=a[i+1]?T[i+1].join("–"):"";af=a[i+1]?"Ещё есть уроки":"Отдыхай"}
else if(n>=0){c=m<mins(T[0][0])?"Уроки ещё не начались":"Перемена";nx=a[n];nt=T[n].join("–");af="Скоро следующий урок"}
document.getElementById("current").textContent=c;
document.getElementById("currentTime").textContent=ct;
document.getElementById("next").textContent=nx;
document.getElementById("nextTime").textContent=nt;
document.getElementById("after").textContent=af;
}
function day(d){
document.querySelectorAll(".dayrow button").forEach(b=>b.classList.toggle("active",+b.dataset.d===d));
let a=S[d]||[];
document.getElementById("lessons").innerHTML=a.length?a.map((x,i)=>`<div class="lesson"><span>${i+1}. ${x}</span><small>${T[i].join("–")}</small></div>`).join(""):"Выходной";
}
[1,2,3,4,5,6,7].forEach(d=>{
let b=document.createElement("button");
b.textContent=N[d].slice(0,2);
b.dataset.d=d;
b.onclick=()=>day(d);
document.getElementById("days").appendChild(b);
});
day(new Date().getDay()||7);
update();
setInterval(update,30000);
document.getElementById("toggle").onclick=()=>{
let e=document.getElementById("details");
e.hidden=!e.hidden;
document.getElementById("toggle").textContent=e.hidden?"Все уроки":"Свернуть";
};
</script>
</body>
</html>
