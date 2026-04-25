<!DOCTYPE html>  
<html lang="zh-TW">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Elden Ring 攻略站</title>  
  
<style>  
body{  
margin:0;  
font-family:sans-serif;  
background:#0b0b0b;  
color:#eee;  
}  
  
header{  
padding:15px;  
text-align:center;  
background:#111;  
font-size:20px;  
}  
  
input,select{  
padding:10px;  
margin:10px 5px;  
border-radius:8px;  
border:none;  
width:80%;  
max-width:400px;  
}  
  
.container{  
padding:10px;  
}  
  
.card{  
background:#1a1a1a;  
margin:10px 0;  
padding:15px;  
border-radius:10px;  
cursor:pointer;  
}  
  
.title{font-size:18px;font-weight:bold;}  
.type{font-size:12px;color:#aaa;}  
.detail{display:none;margin-top:8px;color:#ddd;}  
</style>  
</head>  
  
<body>  
  
<header>⚔️ 艾爾登法環 攻略站</header>  
  
<div style="text-align:center;">  
<input id="search" placeholder="搜尋 BOSS / 武器 / 任務 / 道具">  
</div>  
  
<div class="container" id="list"></div>  
  
<script>  
const data = [  
{  
name:"惡兆妖鬼 瑪爾基特",  
type:"BOSS",  
detail:"史東薇爾城入口。建議翻滾+召喚骨灰"  
},  
{  
name:"碎星 拉塔恩",  
type:"BOSS",  
detail:"紅獅子城。可召喚NPC群毆"  
},  
{  
name:"女武神 瑪蓮妮亞",  
type:"BOSS",  
detail:"超難Boss，吸血+水鳥亂舞"  
},  
{  
name:"月隱",  
type:"武器",  
detail:"蓋爾坑道取得。遠距離劍氣戰技"  
},  
{  
name:"獵犬步伐",  
type:"戰灰",  
detail:"夜騎兵掉落。神級閃避技能"  
},  
{  
name:"菈妮支線",  
type:"任務",  
detail:"長支線，可拿暗月大劍"  
}  
];  
  
function render(list){  
const box=document.getElementById("list");  
box.innerHTML="";  
  
list.forEach(i=>{  
const div=document.createElement("div");  
div.className="card";  
  
div.innerHTML=`  
<div class="title">${i.name}</div>  
<div class="type">${i.type}</div>  
<div class="detail">${i.detail}</div>  
`;  
  
div.onclick=()=>{  
const d=div.querySelector(".detail");  
d.style.display=d.style.display==="block"?"none":"block";  
};  
  
box.appendChild(div);  
});  
}  
  
document.getElementById("search").oninput=(e)=>{  
const key=e.target.value.toLowerCase();  
  
render(data.filter(i=>  
i.name.toLowerCase().includes(key)||  
i.detail.toLowerCase().includes(key)||  
i.type.toLowerCase().includes(key)  
));  
};  
  
render(data);  
</script>  
  
</body>  
</html>  
