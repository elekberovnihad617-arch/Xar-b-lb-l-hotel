<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xarıbülbül Hotel Rezervasiya</title>
<style>
body { font-family:'Arial',sans-serif; margin:0; padding:0; background:linear-gradient(135deg,#f8f4f0,#e8e2dd);}
header { background:linear-gradient(90deg,#1a237e,#3f51b5); color:#fff; text-align:center; padding:25px 20px; border-bottom-left-radius:20px; border-bottom-right-radius:20px; box-shadow:0 4px 15px rgba(0,0,0,0.2); display:flex; align-items:center; justify-content:center; flex-direction:column;}
header img { height:80px; margin-bottom:10px;}
header h1 { font-size:36px; font-weight:bold; margin:0;}
header p { font-size:20px; margin-top:6px; color:#ffd700; font-style:italic;}
.container { max-width:950px; margin:40px auto; padding:20px;}
.reserve-box { background:white; margin-top:30px; padding:25px; border-radius:20px; box-shadow:0 8px 25px rgba(0,0,0,0.1); transition:0.3s;}
.reserve-box:hover { box-shadow:0 12px 35px rgba(0,0,0,0.15);}
input, select, textarea { width:100%; padding:14px; margin:10px 0; border:1px solid #ccc; border-radius:12px; font-size:16px; font-family:Arial,sans-serif;}
textarea { resize:none;}
button { padding:14px 20px; font-size:16px; border:none; border-radius:12px; cursor:pointer; transition:0.3s;}
.calc-btn { background:linear-gradient(90deg,#ff9800,#fbc02d); color:white; margin-top:10px; width:100%; font-weight:bold;}
.calc-btn:hover { background:linear-gradient(90deg,#f57c00,#ffa000);}
button[type="submit"] { width:100%; padding:16px; font-size:18px; background:#1a237e; color:white; margin-top:10px; font-weight:bold;}
button[type="submit"]:hover { background:#3f51b5;}
.room-choice { background:white; padding:18px; border-radius:15px; margin:10px 0; box-shadow:0 5px 15px rgba(0,0,0,0.08); cursor:pointer; transition:0.3s; font-weight:600;}
.room-choice:hover { background:#f0f4ff;}
.room-choice.selected { background:#8e2de2; color:#fff;}
.price-box { background:#f0f4ff; padding:18px; border-radius:12px; margin-bottom:20px; font-weight:bold; color:#1a237e;}
.note { font-size:14px; color:#555; margin-top:15px; background:#fefefe; padding:12px; border-left:4px solid #1a237e; display:flex; align-items:center; justify-content:space-between;}
.checkbox-label { display:flex; align-items:center; font-size:14px; cursor:pointer;}
.checkbox-label input { margin-right:6px;}
#thankYouMessage { display:none; margin-top:20px; padding:20px; background:#e8f5e9; border-left:4px solid #43a047; border-radius:12px; font-size:16px; text-align:center;}
</style>
</head>
<body>

<header>
  <!-- Bura sənin loqo linkindir (Direct Link imgbb-dən) -->
  <img src="https://i.ibb.co/n8QHVSZh/logo.png" alt="Hotel Logo">
  <h1>Xarıbülbül Hotel</h1>
  <p>Şuşaya xoş gəlmisiniz 🌸</p>
</header>

<div class="container">

<div class="reserve-box">
<h3>Tarix və Qonaq sayı</h3>
<label>Giriş tarixi</label>
<input type="date" id="checkIn" name="checkIn">
<label>Çıxış tarixi</label>
<input type="date" id="checkOut" name="checkOut">
<label>Böyük (12+ yaş)</label>
<input type="number" id="adults" name="adults" value="1" min="1">
<label>Uşaq (0–6 yaş)</label>
<input type="number" id="childFree" name="childFree" value="0" min="0">
<label>Uşaq (7–12 yaş)</label>
<input type="number" id="childHalf" name="childHalf" value="0" min="0">
<label>Otaq sayı</label>
<select id="roomCount">
<option value="1">1 Otaq</option>
<option value="2">2 Otaq</option>
<option value="3">3 Otaq</option>
<option value="4">4 Otaq</option>
</select>
<button class="calc-btn" onclick="calculatePrices()">💰 Qiyməti hesabla</button>
</div>

<div id="roomsSection" style="display:none; margin-top:20px;">
<h3>Mövcud otaqlar və qiymətlər</h3>
<div class="room-choice" onclick="selectRoom('Standart Otaq', this)">Standart otaq – <span id="stdPrice"></span> AZN</div>
<div class="room-choice" onclick="selectRoom('Suite', this)">Suite – <span id="suitePrice"></span> AZN</div>
<div class="room-choice" onclick="selectRoom('King Suite', this)">King Suite – <span id="kingPrice"></span> AZN</div>
</div>

<div class="reserve-box" id="reserveForm" style="display:none; margin-top:20px;">
<h3>Rezervasiya Formu</h3>
<form id="bookingForm" action="https://formsubmit.co/elekberovnihad617@gmail.com" method="POST" onsubmit="showThankYou(event)">
<label>Ad və Soyad</label>
<input type="text" name="name" placeholder="Ad və Soyad" required>
<label>Telefon</label>
<input type="tel" name="phone" placeholder="Telefon nömrəniz" required>
<label>Email</label>
<input type="email" name="email" placeholder="Email" required>
<label>Mesaj (əlavə istəkləriniz)</label>
<textarea name="message" placeholder="Mesajınız" rows="4"></textarea>
<label>Seçilmiş otaq</label>
<input type="text" id="roomField" name="room" readonly required>
<div class="price-box">Ümumi qiymət: <span id="totalPrice">0</span> AZN</div>

<!-- Hidden fields -->
<input type="hidden" name="calculatedPrice" id="calculatedPrice">
<input type="hidden" name="checkInHidden" id="hiddenCheckIn">
<input type="hidden" name="checkOutHidden" id="hiddenCheckOut">
<input type="hidden" name="adultsHidden" id="hiddenAdults">
<input type="hidden" name="childFreeHidden" id="hiddenChildFree">
<input type="hidden" name="childHalfHidden" id="hiddenChildHalf">
<input type="hidden" name="roomCountHidden" id="hiddenRoomCount">

<div class="note">
<span>Standart otaqların ölçüsü kiçikdir və 2 nəfərdən çox şəxs olduqda əlavə yataq qoyulacaq. Otel otağın kiçik olması səbəbinə görə məsuliyyət daşımır.</span>
<label class="checkbox-label"><input type="checkbox" id="confirm" required> ✔ Təsdiqləyirəm</label>
</div>
<button type="submit">Rezervasiya et ✅</button>
</form>
<div id="thankYouMessage">Təşəkkür edirik! 🎉 Rezervasiyanız qeydə alındı. Sizə ən qısa zamanda əlaqə saxlanılaraq ödəniş üçün link göndəriləcəkdir.</div>
</div>

</div>

<script>
function calculatePrices(){
let checkIn=document.getElementById("checkIn").value;
let checkOut=document.getElementById("checkOut").value;
let adults=parseInt(document.getElementById("adults").value)||0;
let childFree=parseInt(document.getElementById("childFree").value)||0;
let childHalf=parseInt(document.getElementById("childHalf").value)||0;
let roomCount=parseInt(document.getElementById("roomCount").value)||1;
if(!checkIn||!checkOut||adults<=0){alert("Zəhmət olmasa tarixləri və qonaq sayını doldurun!");return;}
let startDate=new Date(checkIn);
let endDate=new Date(checkOut);
startDate.setHours(0,0,0,0);
endDate.setHours(0,0,0,0);
if(endDate<=startDate){alert("Çıxış tarixi giriş tarixindən kiçik və ya eyni ola bilməz! Minimum 1 gecə seçilməlidir.");return;}
let stdTotal=0,suiteTotal=0,kingTotal=0;
for(let d=new Date(startDate);d<endDate;d.setDate(d.getDate()+1)){
let day=d.getDay();
let isWeekend=(day===5||day===6);
let stdBase=(adults===1)?(isWeekend?120:108):(isWeekend?150:138);
let suiteBase=(adults===1)?(isWeekend?200:150):(isWeekend?300:200);
let kingBase=(adults===1)?300:350;
let childPrice=childHalf*15;
let adultExtra=(adults>2)?(adults-2)*30:0;
let totalExtra=childPrice+adultExtra;
stdTotal+=stdBase+totalExtra;
suiteTotal+=suiteBase+totalExtra;
kingTotal+=kingBase+totalExtra;}
stdTotal*=roomCount;suiteTotal*=roomCount;kingTotal*=roomCount;
document.getElementById("stdPrice").innerText=stdTotal;
document.getElementById("suitePrice").innerText=suiteTotal;
document.getElementById("kingPrice").innerText=kingTotal;
document.getElementById("roomsSection").style.display="block";}

function selectRoom(name,element){
document.querySelectorAll('.room-choice').forEach(el=>el.classList.remove('selected'));
element.classList.add('selected');
let price=0;
if(name==="Standart Otaq")price=document.getElementById("stdPrice").innerText;
if(name==="Suite")price=document.getElementById("suitePrice").innerText;
if(name==="King Suite")price=document.getElementById("kingPrice").innerText;
document.getElementById("roomField").value=name;
document.getElementById("totalPrice").innerText=price;
document.getElementById("calculatedPrice").value=price+" AZN";
document.getElementById("hiddenCheckIn").value=document.getElementById("checkIn").value;
document.getElementById("hiddenCheckOut").value=document.getElementById("checkOut").value;
document.getElementById("hiddenAdults").value=document.getElementById("adults").value;
document.getElementById("hiddenChildFree").value=document.getElementById("childFree").value;
document.getElementById("hiddenChildHalf").value=document.getElementById("childHalf").value;
document.getElementById("hiddenRoomCount").value=document.getElementById("roomCount").value;
document.getElementById("reserveForm").style.display="block";}

function showThankYou(event){
setTimeout(function(){
document.getElementById("bookingForm").style.display="none";
document.getElementById("thankYouMessage").style.display="block";
},100);}
</script>

</body>
</html>
