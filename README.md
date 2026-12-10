
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>حسابداری زیرک</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f1f4f3;color:#26332e;font-family:Tahoma,Arial}
header{background:#145c43;color:white;padding:22px;text-align:center}
header h1{margin:0 0 8px;font-size:25px}
nav{display:grid;grid-template-columns:repeat(2,1fr);gap:7px;padding:12px}
button{border:0;border-radius:9px;padding:12px;background:#176b4d;color:white;font-size:14px;cursor:pointer}
nav button{background:white;color:#176b4d;border:1px solid #d4e2da}
main{padding:12px}
section{display:none}
section.active{display:block}
.card{background:white;border-radius:12px;padding:15px;margin-bottom:12px;box-shadow:0 2px 8px #0000000c}
h2{font-size:18px;color:#176b4d;margin-top:5px}
label{display:block;font-size:13px;margin:12px 0 5px}
input,select{width:100%;padding:12px;border:1px solid #ccd8d1;border-radius:8px;font-size:15px;background:white}
.save{width:100%;margin-top:15px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{background:#e8f3ed;padding:15px;border-radius:10px}
.stat small{display:block;color:#53675c;margin-bottom:8px}
.stat strong{font-size:17px}
table{width:100%;border-collapse:collapse;font-size:12px}
td,th{padding:9px;border-bottom:1px solid #ddd;text-align:center}
.danger{background:#b52c36;padding:7px}
.green{color:#147747}
.red{color:#b52c36}
</style>
</head>
<body>
<header>
<h1>حسابداری زیرک</h1>
<div>مدیریت خرید سبد و فروش پرک پلاستیکی</div>
</header>

<nav>
<button onclick="show('home')">داشبورد</button>
<button onclick="show('buy')">ثبت خرید سبد</button>
<button onclick="show('sell')">ثبت فروش پرک</button>
<button onclick="show('work')">دستمزد پرک‌کاری</button>
<button onclick="show('expense')">ثبت هزینه‌ها</button>
<button onclick="show('report')">گزارش مالی</button>
</nav>

<main>
<section id="home" class="active">
<div class="card">
<h2>خلاصه وضعیت مالی</h2>
<div class="stats">
<div class="stat"><small>مجموع خرید</small><strong id="buys">۰</strong></div>
<div class="stat"><small>مجموع فروش</small><strong id="sells">۰</strong></div>
<div class="stat"><small>مجموع هزینه‌ها</small><strong id="costs">۰</strong></div>
<div class="stat"><small>سود یا زیان تقریبی</small><strong id="profit">۰</strong></div>
</div>
</div>
<div class="card">
<h2>به برنامه زیرک خوش آمدید</h2>
<p>تمام اطلاعات ثبت‌شده در این مرورگر ذخیره می‌شود.</p>
</div>
</section>

<section id="buy">
<div class="card">
<h2>ثبت خرید سبد پلاستیکی</h2>
<label>نام فروشنده</label><input id="bname">
<label>وزن خرید (کیلوگرم)</label><input id="bkg" type="number">
<label>قیمت خرید هر کیلو (تومان)</label><input id="bprice" type="number">
<button class="save" onclick="addBuy()">ثبت خرید</button>
</div>
</section>

<section id="sell">
<div class="card">
<h2>ثبت فروش پرک آسیاب‌شده</h2>
<label>نام خریدار</label><input id="sname">
<label>وزن فروش (کیلوگرم)</label><input id="skg" type="number">
<label>قیمت فروش هر کیلو (تومان)</label><input id="sprice" type="number">
<button class="save" onclick="addSell()">ثبت فروش</button>
</div>
</section>

<section id="work">
<div class="card">
<h2>دستمزد کارگران پرک‌کاری</h2>
<label>وزن پرک تولیدشده (کیلوگرم)</label><input id="wkg" type="number">
<label>دستمزد هر کیلو (تومان)</label><input id="wprice" type="number">
<p id="wresult">مبلغ دستمزد: ۰ تومان</p>
<button class="save" onclick="addWork()">ثبت دستمزد</button>
</div>
</section>

<section id="expense">
<div class="card">
<h2>ثبت هزینه‌های مجموعه</h2>
<label>نوع هزینه</label>
<select id="etype">
<option>برق</option>
<option>حقوق کارگران</option>
<option>اجاره</option>
<option>بارگیری</option>
<option>تخلیه</option>
<option>تعمیر دستگاه</option>
<option>سایر هزینه‌ها</option>
</select>
<label>شرح هزینه</label><input id="edesc">
<label>مبلغ (تومان)</label><input id="eamount" type="number">
<button class="save" onclick="addExpense()">ثبت هزینه</button>
</div>
</section>

<section id="report">
<div class="card">
<h2>گزارش مالی زیرک</h2>
<p>جمع خرید: <b id="rbuy">۰</b> تومان</p>
<p>جمع فروش: <b id="rsell">۰</b> تومان</p>
<p>دستمزد پرک‌کاری: <b id="rwork">۰</b> تومان</p>
<p>سایر هزینه‌ها: <b id="rexp">۰</b> تومان</p>
<hr>
<h2>سود یا زیان تقریبی</h2>
<h2 id="rprofit">۰ تومان</h2>
</div>
<div class="card">
<h2>سوابق ثبت‌شده</h2>
<div id="history"></div>
</div>
<div class="card">
<button class="danger" onclick="backup()">دریافت نسخه پشتیبان</button>
</div>
</section>
</main>

<script>
let data=JSON.parse(localStorage.getItem('zirakData')||'{"buys":[],"sells":[],"works":[],"expenses":[]}');

function save(){
localStorage.setItem('zirakData',JSON.stringify(data));
update();
}
function show(id){
document.querySelectorAll('main section').forEach(x=>x.classList.remove('active'));
document.getElementById(id).classList.add('active');
update();
}
function val(id){return Number(document.getElementById(id).value)||0}
function money(n){return Math.round(n).toLocaleString('fa-IR')}
function clear(ids){ids.forEach(id=>document.getElementById(id).value='')}

function addBuy(){
let kg=val('bkg'),price=val('bprice');
if(!kg||!price)return alert('وزن و قیمت را وارد کنید');
data.buys.push({name:document.getElementById('bname').value,kg,amount:kg*price,date:new Date().toLocaleDateString('fa-IR')});
save();clear(['bname','bkg','bprice']);alert('خرید ثبت شد');
}
function addSell(){
let kg=val('skg'),price=val('sprice');
if(!kg||!price)return alert('وزن و قیمت را وارد کنید');
data.sells.push({name:document.getElementById('sname').value,kg,amount:kg*price,date:new Date().toLocaleDateString('fa-IR')});
save();clear(['sname','skg','sprice']);alert('فروش ثبت شد');
}
function addWork(){
let kg=val('wkg'),price=val('wprice');
if(!kg||!price)return alert('وزن و دستمزد را وارد کنید');
data.works.push({kg,amount:kg*price,date:new Date().toLocaleDateString('fa-IR')});
save();clear(['wkg','wprice']);alert('دستمزد ثبت شد');
}
function addExpense(){
let amount=val('eamount');
if(!amount)return alert('مبلغ را وارد کنید');
data.expenses.push({type:document.getElementById('etype').value,desc:document.getElementById('edesc').value,amount,date:new Date().toLocaleDateString('fa-IR')});
save();clear(['edesc','eamount']);alert('هزینه ثبت شد');
}
function update(){
let buy=data.buys.reduce((s,x)=>s+x.amount,0);
let sell=data.sells.reduce((s,x)=>s+x.amount,0);
let work=data.works.reduce((s,x)=>s+x.amount,0);
let exp=data.expenses.reduce((s,x)=>s+x.amount,0);
let cost=buy+work+exp,profit=sell-cost;
document.getElementById('buys').textContent=money(buy);
document.getElementById('sells').textContent=money(sell);
document.getElementById('costs').textContent=money(work+exp);
document.getElementById('profit').textContent=money(profit);
document.getElementById('rbuy').textContent=money(buy);
document.getElementById('rsell').textContent=money(sell);
document.getElementById('rwork').textContent=money(work);
document.getElementById('rexp').textContent=money(exp);
document.getElementById('rprofit').textContent=money(profit)+' تومان';
document.getElementById('rprofit').className=profit>=0?'green':'red';
let all=[
...data.buys.map(x=>({...x,type:'خرید سبد'})),
...data.sells.map(x=>({...x,type:'فروش پرک'})),
...data.works.map(x=>({...x,type:'دستمزد پرک‌کاری'})),
...data.expenses.map(x=>({...x,type:x.type}))
];
document.getElementById('history').innerHTML=all.length?
'<table><tr><th>نوع</th><th>شرح</th><th>مبلغ</th><th>تاریخ</th></tr>'+
all.slice().reverse().map(x=>'<tr><td>'+x.type+'</td><td>'+((x.name||x.desc||x.kg+' کیلو') )+'</td><td>'+money(x.amount)+'</td><td>'+x.date+'</td></tr>').join('')+'</table>':'هنوز اطلاعاتی ثبت نشده است';
}
document.getElementById('wkg').addEventListener('input',workPreview);
document.getElementById('wprice').addEventListener('input',workPreview);
function workPreview(){
document.getElementById('wresult').textContent='مبلغ دستمزد: '+money(val('wkg')*val('wprice'))+' تومان';
}
function backup(){
let blob=new Blob([JSON.stringify(data,null,2)],{type:'application/json'});
let a=document.createElement('a');
a.href=URL.createObjectURL(blob);
a.download='zirak-backup.json';
a.click();
URL.revokeObjectURL(a.href);
}
update();
</script>
</body>
</html>
