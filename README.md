# libya-league
تطبيق مباريات وأخبار الدوري الليبي الممتاز

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>الدوري الليبي الممتاز</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101416;color:white;
 font-family:Arial,Tahoma,sans-serif
}
header{
 background:#191f22;padding:18px;text-align:center;
 border-bottom:2px solid #d7b65c
}
header h2{color:#e4c56d;margin:0}
header p{color:#aaa;margin-bottom:0}
nav{
 display:flex;overflow-x:auto;gap:8px;padding:12px;
 background:#191f22;position:sticky;top:0;z-index:5
}
nav button{
 background:#293034;color:white;border:0;
 border-radius:9px;padding:12px;white-space:nowrap;
 font-weight:bold
}
nav button.active{background:#d7b65c;color:#111}
main{padding:14px;max-width:800px;margin:auto}
.page{display:none}
.page.active{display:block}
.card{
 background:#1d2529;padding:15px;margin-bottom:12px;
 border-radius:12px;border:1px solid #303a3e
}
h3{color:#e4c56d}
.club{
 display:flex;align-items:center;gap:10px
}
.logo{
 width:38px;height:38px;object-fit:contain;
 background:#fff;border-radius:50%;padding:3px
}
.match{
 display:flex;align-items:center;justify-content:space-between;
 gap:8px
}
.score{color:#e4c56d;font-weight:bold;direction:ltr}
table{width:100%;border-collapse:collapse;font-size:13px}
th,td{padding:11px 5px;text-align:center;
 border-bottom:1px solid #394246}
th{color:#d7b65c}
.group button{
 padding:10px;background:#293034;color:white;
 border:0;border-radius:8px;margin:4px
}
.group button.active{background:#d7b65c;color:#111}
small{color:#aaa}
footer{text-align:center;color:#999;padding:25px}
</style>
</head>
<body>

<header>
<h2>🏆 الدوري الليبي الممتاز</h2>
<p>موسم 2026 / 2027</p>
</header>

<nav>
<button class="active" onclick="openPage('home',this)">الرئيسية</button>
<button onclick="openPage('matches',this)">المباريات</button>
<button onclick="openPage('live',this)">مباشر</button>
<button onclick="openPage('table',this)">الترتيب</button>
<button onclick="openPage('clubs',this)">الأندية</button>
<button onclick="openPage('scorers',this)">الهدافون</button>
<button onclick="openPage('news',this)">الأخبار</button>
</nav>

<main>

<section id="home" class="page active">
<h3>الرئيسية</h3>
<div class="card">
<h3>أهلاً بك في الدوري الليبي ⚽</h3>
<p>تابع مباريات ونتائج وأخبار الدوري الليبي الممتاز.</p>
</div>
<div class="card">
<h3>آخر النتائج</h3>
<div id="homeResults"></div>
</div>
<div class="card">
<h3>المباريات القادمة</h3>
<div id="homeNext"></div>
</div>
</section>

<section id="matches" class="page">
<h3>جميع المباريات والنتائج</h3>
<div id="allMatches"></div>
</section>

<section id="live" class="page">
<h3>المباريات المباشرة 🔴</h3>
<div class="card" id="liveMatches">
لا توجد مباريات مباشرة مؤكدة حاليًا.
</div>
</section>

<section id="table" class="page">
<h3>ترتيب الدوري</h3>
<div class="group">
<button class="active" onclick="showGroup('a',this)">المجموعة الأولى</button>
<button onclick="showGroup('b',this)">المجموعة الثانية</button>
</div>
<div class="card">
<table>
<thead><tr>
<th>#</th><th>النادي</th><th>P</th><th>PTS</th>
</tr></thead>
<tbody id="standingRows"></tbody>
</table>
</div>
<small>P المباريات · PTS النقاط</small>
</section>

<section id="clubs" class="page">
<h3>الأندية المشاركة</h3>
<div id="clubsList"></div>
</section>

<section id="scorers" class="page">
<h3>قائمة الهدافين</h3>
<div id="scorersList"></div>
</section>

<section id="news" class="page">
<h3>أخبار الدوري الليبي</h3>
<div class="card">
لا توجد أخبار جديدة مرتبطة بمصدر إخباري مباشر حاليًا.
</div>
</section>

</main>
<footer>الدوري الليبي الممتاز © 2026/2027</footer>

<script>
function openPage(id,btn){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 btn.classList.add('active');
}

const clubs = [
['السويحلي',8267],['الأهلي طرابلس',8259],
['الاتحاد',8258],['المدينة',8260],
['الأولمبي',8261],['الاتحاد المصراتي',49764],
['البشائر',78097],['الصباح',93004],
['الملعب الليبي',78095],['المجد',85562],
['الوطن',85565],['الشموع',93008],['الخمس',49765],
['الاتحاد العسكري',93009],['الأهلي بنغازي',8320],
['الهلال',8263],['التحدي',8268],['النصر',8264],
['الأخضر',8319],['البطنان',98021],['التعاون',30276],
['الأفريقي',93007],['بنغازي الجديدة',98022],
['دارنس',8317],['الشرارة',30722],
['الصداقة',55471],['خليج سرت',8318]
];

function logo(id){
 return 'https://imagecache.365scores.com/image/upload/f_png,w_68,h_68,c_limit,q_auto:eco,d_Competitors:default1.png/v5/Competitors/'+id;
}
function clubHTML(name,id){
 return `<div class="club"><img class="logo" src="${logo(id)}" alt=""><b>${name}</b></div>`;
}

const groups={
a:[
['السويحلي',8,20],['الأهلي طرابلس',6,18],
['الاتحاد',7,17],['المدينة',6,16],
['الأولمبي',7,14],['الاتحاد المصراتي',7,11],
['البشائر',8,8],['الصباح',8,7],
['الملعب الليبي',7,6],['المجد',7,5],
['الوطن',8,5],['الشموع',7,4],['الخمس',8,0]
],
b:[
['الاتحاد العسكري',8,22],['الأهلي بنغازي',8,20],
['الهلال',8,15],['التحدي',8,15],
['النصر',8,13],['الأخضر',8,12],
['البطنان',8,10],['التعاون',8,9],
['الأفريقي',8,8],['بنغازي الجديدة',8,7],
['دارنس',8,7],['الشرارة',8,5],
['الصداقة',8,5],['خليج سرت',8,3]
]
};

function showGroup(key,btn){
 document.querySelectorAll('.group button').forEach(b=>b.classList.remove('active'));
 btn.classList.add('active');
 let rows=groups[key];
 document.getElementById('standingRows').innerHTML=rows.map((r,i)=>{
 let c=clubs.find(x=>x[0]===r[0]);
 return `<tr><td>${i+1}</td><td>${c?clubHTML(c[0],c[1]):r[0]}</td><td>${r[1]}</td><td>${r[2]}</td></tr>`;
 }).join('');
}
showGroup('a',document.querySelector('.group button'));

document.getElementById('clubsList').innerHTML=clubs.map(c=>
 `<div class="card">${clubHTML(c[0],c[1])}</div>`
).join('');

const results=[
['الصداقة','الأفريقي','2 - 1'],
['البطنان','بنغازي الجديدة','2 - 1'],
['التعاون','دارنس','4 - 0'],
['الاتحاد','البشائر','1 - 0'],
['الاتحاد المصراتي','الوطن','1 - 0'],
['الاتحاد العسكري','الهلال','1 - 0'],
['الأخضر','الشرارة','0 - 0'],
['خليج سرت','الأهلي بنغازي','1 - 3'],
['المجد','الصباح','0 - 0'],
['النصر','التحدي','1 - 1'],
['الملعب الليبي','السويحلي','0 - 2'],
['الشموع','الخمس','3 - 0']
];

function matchHTML(m){
 return `<div class="card match"><b>${m[0]} - ${m[1]}</b><span class="score">${m[2]}</span></div>`;
}
document.getElementById('allMatches').innerHTML=results.map(matchHTML).join('');
document.getElementById('homeResults').innerHTML=results.slice(-4).map(matchHTML).join('');

const scorers=[
['أنس المصراتي','الاتحاد العسكري',8],
['حمدو الهوني','النادي غير محدد بالمصدر',6],
['ستيفن موكوالا','النصر',6],
['مامادو سيلا','الاتحاد',5],
['الجزولي نوح','الهلال',5],
['بابي نداي','البطنان',4],
['فيستون مايلي','الأهلي طرابلس',4]
];
document.getElementById('scorersList').innerHTML=scorers.map((s,i)=>
 `<div class="card">${i+1}. ${s[0]}<br><small>${s[1]}</small><b class="score"> ${s[2]} أهداف</b></div>`
).join('');

const next=[
['دارنس','الأخضر','24 ديسمبر'],
['التعاون','الاتحاد العسكري','24 ديسمبر'],
['الأهلي طرابلس','المدينة','24 ديسمبر'],
['التحدي','البطنان','24 ديسمبر'],
['الشرارة','النصر','25 ديسمبر'],
['الوطن','المجد','25 ديسمبر'],
['الصباح','الاتحاد','25 ديسمبر'],
['الأهلي بنغازي','الصداقة','25 ديسمبر']
];
document.getElementById('homeNext').innerHTML=next.map(m=>
 `<div class="card"><b>${m[0]} - ${m[1]}</b><br><small>${m[2]} 2026</small></div>`
).join('');
</script>
</body>
</html>
