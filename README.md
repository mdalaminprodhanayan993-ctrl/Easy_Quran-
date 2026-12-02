
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Easy Quran</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Arial,sans-serif;
 background:#fff0f7;color:#54143c
}
header{
 background:linear-gradient(135deg,#ff8fc7,#d82c83);
 color:white;text-align:center;padding:25px 12px;
 border-radius:0 0 28px 28px
}
header h1{margin:8px}
main{max-width:750px;margin:auto;padding:15px}
button{
 border:0;border-radius:10px;padding:12px;
 background:#d82c83;color:white;font-size:16px;
 cursor:pointer
}
.card{
 background:white;padding:16px;margin:12px 0;
 border-radius:15px;box-shadow:0 3px 12px #d82c8318
}
.books{
 display:grid;grid-template-columns:repeat(2,1fr);gap:12px
}
.book{
 background:white;border:1px solid #ffc0df;
 border-radius:14px;padding:15px;text-align:center
}
.book .icon{font-size:36px}
.book h3{color:#b51d6a}
.book button{width:100%}
.hidden{display:none}
.back{background:#ffe0ef;color:#a61965;margin-bottom:12px}
.surah{
 display:flex;align-items:center;justify-content:space-between;
 gap:10px;padding:12px;background:white;
 border:1px solid #ffd1e6;border-radius:10px;margin:8px 0
}
.surah button{padding:9px}
.arabic{
 direction:rtl;text-align:right;font-size:29px;
 line-height:2.1
}
.translation{line-height:1.8;margin-top:8px}
audio{width:100%;margin-top:10px}
footer{text-align:center;padding:20px;color:#9c4b77}
@media(max-width:390px){
 .books{grid-template-columns:1fr}
 .arabic{font-size:25px}
}
</style>
</head>

<body>

<header>
 <div style="font-size:45px">📖</div>
 <h1>Easy Quran</h1>
 <p>সহজভাবে কুরআন ও ইসলামিক শিক্ষা</p>
</header>

<main>

<section id="home">
 <h2>📚 ইসলামিক লাইব্রেরি</h2>
 <div class="books">

  <div class="book">
   <div class="icon">📘</div>
   <h3>নূরানি কায়দা</h3>
   <p>আলিফ থেকে আরবি হরফ শিক্ষা</p>
   <button onclick="openBook('qaida')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">📗</div>
   <h3>আমপারা</h3>
   <p>কুরআনের শেষ পারা</p>
   <button onclick="openBook('ampara')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">📖</div>
   <h3>সম্পূর্ণ কুরআন</h3>
   <p>১১৪টি সূরা</p>
   <button onclick="openBook('quran')">কুরআন খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">⚖️</div>
   <h3>মাসআলা-মাসায়েল</h3>
   <button onclick="openBook('masala')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">🕌</div>
   <h3>নবীজির জীবনী</h3>
   <button onclick="openBook('seerah')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">🌸</div>
   <h3>মুসলিম নারীদের শিক্ষা</h3>
   <button onclick="openBook('women')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">📚</div>
   <h3>হাদিস শিক্ষা</h3>
   <button onclick="openBook('hadith')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">🤲</div>
   <h3>দৈনন্দিন দোয়া</h3>
   <button onclick="openBook('dua')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">💧</div>
   <h3>অজু ও গোসল</h3>
   <button onclick="openBook('purity')">বই খুলুন</button>
  </div>

  <div class="book">
   <div class="icon">🕋</div>
   <h3>নামাজ শিক্ষা</h3>
   <button onclick="openBook('prayer')">বই খুলুন</button>
  </div>

 </div>
</section>

<section id="bookPage" class="hidden">
 <button class="back" onclick="goHome()">← হোমে ফিরুন</button>
 <div class="card">
  <h2 id="bookTitle"></h2>
  <div id="bookContent"></div>
 </div>
</section>

<section id="quranPage" class="hidden">
 <button class="back" onclick="goHome()">← হোমে ফিরুন</button>
 <h2>কুরআন শরিফ</h2>
 <p id="status">সূরার তালিকা লোড হচ্ছে...</p>
 <div id="surahList"></div>
</section>

<section id="readerPage" class="hidden">
 <button class="back" onclick="openBook('quran')">← সূরার তালিকায় ফিরুন</button>
 <div class="card">
  <h2 id="surahTitle"></h2>
  <div id="verses"></div>
  <button onclick="changeSurah(-1)">আগের সূরা</button>
  <button onclick="changeSurah(1)">পরের সূরা</button>
 </div>
</section>

</main>

<footer>Easy Quran শিক্ষা © 2026</footer>

<script>
const API = "https://api.alquran.cloud/v1";
const AUDIO = "https://cdn.islamic.network/quran/audio/128/ar.alafasy/";

let chapters = [];
let currentSurah = 1;

function hidePages(){
 ["home","bookPage","quranPage","readerPage"].forEach(id=>{
  document.getElementById(id).classList.add("hidden");
 });
}

function goHome(){
 hidePages();
 document.getElementById("home").classList.remove("hidden");
}

async function openBook(book){
 hidePages();

 if(book==="quran" || book==="ampara"){
  document.getElementById("quranPage").classList.remove("hidden");
  loadSurahs();
  return;
 }

 document.getElementById("bookPage").classList.remove("hidden");

 const titles={
  qaida:"নূরানি কায়দা",
  masala:"মাসআলা-মাসায়েল",
  seerah:"নবীজির জীবনী",
  women:"মুসলিম নারীদের শিক্ষা",
  hadith:"হাদিস শিক্ষা",
  dua:"দৈনন্দিন দোয়া ও আমল",
  purity:"অজু ও গোসল",
  prayer:"নামাজ শিক্ষা"
 };

 document.getElementById("bookTitle").innerText=titles[book];

 document.getElementById("bookContent").innerHTML=
 "<p>এই বিভাগের পাঠ এখানে ধাপে ধাপে যুক্ত করা হবে।</p>";
}

async function loadSurahs(){
 const status=document.getElementById("status");
 const list=document.getElementById("surahList");

 status.innerText="সূরার তালিকা লোড হচ্ছে...";
 list.innerHTML="";

 try{
  const response=await fetch(API+"/surah");
  const result=await response.json();

  if(result.code!==200) throw new Error("তথ্য পাওয়া যায়নি");

  chapters=result.data;

  chapters.forEach(surah=>{
   const row=document.createElement("div");
   row.className="surah";

   const name=document.createElement("span");
   name.innerText=surah.number+". "+surah.name+
    " — "+surah.englishName;

   const button=document.createElement("button");
   button.innerText="পড়ুন";
   button.onclick=()=>loadSurah(surah.number);

   row.appendChild(name);
   row.appendChild(button);
   list.appendChild(row);
  });

  status.innerText="মোট "+chapters.length+"টি সূরা";

 }catch(error){
  status.innerText="সূরার তালিকা লোড হয়নি। ইন্টারনেট সংযোগ পরীক্ষা করুন।";
 }
}

async function loadSurah(number){
 currentSurah=number;
 hidePages();
 document.getElementById("readerPage").classList.remove("hidden");

 document.getElementById("surahTitle").innerText="সূরা লোড হচ্ছে...";
 document.getElementById("verses").innerHTML="";

 try{
  const response=await fetch(
   API+"/surah/"+number+"/editions/quran-uthmani,bn.bengali,en.sahih,en.transliteration"
  );

  const result=await response.json();

  if(result.code!==200) throw new Error("সূরা পাওয়া যায়নি");

  const arabic=result.data[0].ayahs;
  const bengali=result.data[1].ayahs;
  const english=result.data[2].ayahs;
  const transliteration=result.data[3].ayahs;

  document.getElementById("surahTitle").innerText=
   "সূরা "+result.data[0].englishName+
   " ("+result.data[0].name+")";

  const container=document.getElementById("verses");

  arabic.forEach((ayah,index)=>{
   const box=document.createElement("div");
   box.className="card";

   const ar=document.createElement("div");
   ar.className="arabic";
   ar.innerText=ayah.text+" ۞ "+ayah.numberInSurah;

   const bn=document.createElement("p");
   bn.className="translation";
   bn.innerHTML="<b>বাংলা উচ্চারণ:</b><br>";
   bn.append(document.createTextNode(transliteration[index].text));

   const meaning=document.createElement("p");
   meaning.className="translation";
   meaning.innerHTML="<b>বাংলা অর্থ:</b><br>";
   meaning.append(document.createTextNode(bengali[index].text));

   const en=document.createElement("p");
   en.className="translation";
   en.innerHTML="<b>English:</b><br>";
   en.append(document.createTextNode(english[index].text));

   const audio=document.createElement("audio");
   audio.controls=true;
   audio.preload="none";
   audio.src=AUDIO+ayah.number+".mp3";

   box.append(ar,bn,meaning,en,audio);
   container.appendChild(box);
  });

 }catch(error){
  document.getElementById("surahTitle").innerText="সমস্যা হয়েছে";
  document.getElementById("verses").innerText=
   "সূরার তথ্য লোড হয়নি। ইন্টারনেট সংযোগ পরীক্ষা করে আবার চেষ্টা করুন।";
 }
}

function changeSurah(direction){
 const next=currentSurah+direction;
 if(next>=1 && next<=114) loadSurah(next);
}
</script>

</body>
</html>
