---
title: 第十二周作業筆記撰寫-2.md

---

:::spoiler sketch.js

```tex=
import * as THREE from "three";

// 01. 基本設定

const SAVE_KEY = "cat_time_island_book_v1";
const DAY_SECONDS = 300;
const SPEED = 6;
const PRICE = 2;
const TAU = Math.PI * 2;

const $ = id => document.getElementById(id);
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const lerp = (a, b, t) => a + (b - a) * t;
const rad = v => v * Math.PI / 180;
const random = (a, b) => a + Math.random() * (b - a);

const smooth = t => {
  t = clamp(t, 0, 1);
  return t * t * (3 - 2 * t);
};

const COLORS = {
  grass: 0xa9d77b,
  grass2: 0x8ec76b,
  grass3: 0xc3e59a,
  rock: 0x798f9e,
  soil: 0xb89872,
  wood: 0xa67c52,
  cream: 0xffedcf,
  roof: 0xd28b72,
  water: 0x82cddd,
  skin: 0xffd8b4,
  hair: 0x745342,
  white: 0xfffcf1,
  pink: 0xf1b7c2,
  blue: 0x8cc9e7
};

// 02. 歷史資料與題庫
// answer 從 0 開始計算

const eras = [
  {
    name: "史前與原住民族",
    year: "1624年以前",
    shop: "部落家屋",
    npc: "部落工藝師",
    grass: 0xa9d77b,
    hint: "在沒有文字紀錄的年代，人們留下石器、陶器與生活遺跡，這些都是理解早期生活的重要線索。",
    question: "研究臺灣史前文化時，哪一種資料特別重要？",
    options: ["現代報紙", "考古遺物", "電視新聞", "火車時刻表"],
    answer: 1,
    explanation: "考古遺物能幫助我們了解沒有文字紀錄的史前生活。原住民族的歷史也持續至今。",
    sights: [
      ["傳統家屋", "臺灣原住民族各族群依環境與文化發展不同的家屋形式。"],
      ["石器工坊", "史前居民使用石器進行狩獵、農耕與日常工作。"],
      ["陶器", "陶器是研究史前生活及文化交流的重要考古資料。"],
      ["小米田", "小米在部分原住民族的飲食、祭儀與文化中具有重要地位。"],
      ["木舟", "舟船是沿海居民交通、漁撈與交流的工具。"],
      ["部落廣場", "公共空間是族人聚會及文化活動的重要場所。"],
      ["森林", "自然環境與原住民族的生活、知識及文化密切相關。"]
    ]
  },
  {
    name: "荷西時期",
    year: "1624－1662",
    shop: "港口貿易商館",
    npc: "港口商人",
    grass: 0xb6d88d,
    hint: "十七世紀，歐洲勢力來到臺灣。荷蘭人在南部建立據點，西班牙人曾在北部建立據點。",
    question: "熱蘭遮城主要由哪個歐洲勢力建立？",
    options: ["英國", "葡萄牙", "荷蘭", "法國"],
    answer: 2,
    explanation: "荷蘭東印度公司在大員建立熱蘭遮城，作為統治及貿易據點。",
    sights: [
      ["熱蘭遮城", "荷蘭人在大員建立的重要城堡。"],
      ["港口", "臺灣在十七世紀的東亞海上貿易中具有重要地位。"],
      ["貿易貨箱", "當時貿易商品包含鹿皮、糖等物產。"],
      ["商船", "海上航運連結臺灣、日本、中國及東南亞。"],
      ["紅磚城牆", "城堡具有防禦、行政與貿易管理等功能。"],
      ["瞭望塔", "城堡的防禦設施可用來觀察周圍環境。"],
      ["甘蔗田", "糖是荷治時期重要的貿易商品之一。"]
    ]
  },
  {
    name: "明鄭時期",
    year: "1662－1683",
    shop: "府城書院",
    npc: "府城書生",
    grass: 0xb4d78a,
    hint: "十七世紀中葉，一支由鄭氏領導的軍隊渡海來臺，建立政權，並發展屯田與文教。",
    question: "1662年結束荷蘭在臺主要統治的是誰？",
    options: ["鄭成功", "施琅", "劉銘傳", "沈葆楨"],
    answer: 0,
    explanation: "鄭成功於1661年率軍來臺，1662年荷蘭方面投降。",
    sights: [
      ["孔廟", "臺南孔廟始建於明鄭時期，是文教發展的重要象徵。"],
      ["書院", "明鄭政權重視儒學教育。"],
      ["屯田", "軍隊屯田有助於糧食供應及土地開墾。"],
      ["古井", "水源對早期聚落的發展十分重要。"],
      ["軍營", "明鄭政權具有鮮明的軍事背景。"],
      ["市集", "聚落發展帶動物資交換與商業活動。"],
      ["府城城門", "此處為象徵府城發展的遊戲化場景，非當年城門的精確復原。"]
    ]
  },
  {
    name: "清領時期",
    year: "1683－1895",
    shop: "大稻埕茶行",
    npc: "茶行掌櫃",
    grass: 0xaed58d,
    hint: "十九世紀開港通商後，臺灣北部的茶葉透過港口出口海外，帶動商業發展。",
    question: "清領後期大稻埕重要的出口商品之一是什麼？",
    options: ["電腦", "汽車", "石油", "茶葉"],
    answer: 3,
    explanation: "開港通商後，茶葉出口帶動大稻埕的商業繁榮。",
    sights: [
      ["茶行", "大稻埕因茶葉貿易而繁榮。"],
      ["茶園", "臺灣北部茶業在十九世紀逐漸發展。"],
      ["傳統街屋", "街屋結合居住、商業及倉儲功能。"],
      ["廟宇", "廟宇是地方信仰與社會活動的重要中心。"],
      ["碼頭", "開港通商促進臺灣與海外的貿易。"],
      ["茶葉木箱", "茶葉經加工、包裝後運往海外。"],
      ["農田", "農業是清領時期臺灣的重要經濟活動。"]
    ]
  },
  {
    name: "日治時期",
    year: "1895－1945",
    shop: "木造火車站",
    npc: "車站站務員",
    grass: 0xb8dca0,
    hint: "日治時期發展鐵路、公路及公共設施，縱貫鐵路的全線通車是交通史的重要事件。",
    question: "臺灣縱貫鐵路於哪一年全線通車？",
    options: ["1895年", "1908年", "1945年", "1987年"],
    answer: 1,
    explanation: "臺灣縱貫鐵路於1908年全線通車，促進南北交通與物資運輸。",
    sights: [
      ["木造車站", "鐵路是日治時期重要的交通建設。"],
      ["鐵軌", "1908年縱貫鐵路全線通車。"],
      ["小火車", "鐵路促進人員及物資運輸。"],
      ["學校", "日治時期建立近代學校制度，但教育存在差別待遇。"],
      ["糖廠", "製糖業是當時重要的產業。"],
      ["郵局", "近代郵政制度促進資訊交流。"],
      ["日式宿舍", "木造宿舍反映當時部分建築與生活特色。"]
    ]
  },
  {
    name: "戰後臺灣",
    year: "1945－1987",
    shop: "復古柑仔店",
    npc: "地方居民",
    grass: 0xb1d792,
    hint: "戰後初期，社會與政治矛盾逐漸累積，1947年發生重大事件，之後臺灣也經歷長期戒嚴。",
    question: "二二八事件發生於哪一年？",
    options: ["1945年", "1946年", "1947年", "1987年"],
    answer: 2,
    explanation: "二二八事件發生於1947年，對臺灣社會及政治發展造成深遠影響。",
    sights: [
      ["柑仔店", "傳統雜貨店是許多地方居民日常購物的場所。"],
      ["老電視", "電視逐漸進入家庭，改變娛樂與資訊傳播方式。"],
      ["眷村", "戰後部分來臺軍人及家屬居住於眷村。"],
      ["紀念廣場", "透過歷史記憶理解二二八事件及人權的重要性。"],
      ["工廠", "戰後臺灣逐步發展出口導向工業。"],
      ["老公車", "公共交通隨城市及人口發展而改變。"],
      ["報社", "戒嚴時期言論及出版自由受到限制。"]
    ]
  },
  {
    name: "民主化與現代臺灣",
    year: "1987年至今",
    shop: "城市生活館",
    npc: "城市導覽員",
    grass: 0xa8d78e,
    hint: "1987年解除戒嚴後，臺灣民主制度持續發展，人民逐漸取得直接選舉總統的權利。",
    question: "臺灣首次總統直接民選是哪一年？",
    options: ["1987年", "1990年", "1992年", "1996年"],
    answer: 3,
    explanation: "1996年臺灣首次舉行總統直接民選。",
    sights: [
      ["城市高樓", "現代都市呈現經濟與建築技術的發展。"],
      ["捷運站", "大眾運輸改變城市生活及通勤方式。"],
      ["投票所", "選舉是民主制度中重要的公民參與方式。"],
      ["科技園區", "半導體及資訊科技是現代臺灣的重要產業。"],
      ["城市公園", "都市綠地提供休憩與公共活動空間。"],
      ["便利商店", "便利商店是現代臺灣常見的生活設施。"],
      ["公共圖書館", "公共圖書館提供閱讀、資訊與終身學習資源。"]
    ]
  }
];

// 03. 商店商品

const products = [
  [0, "hair", "自然束髮", "tied"],
  [0, "clothes", "奶茶色上衣", 0xd5b38b],
  [0, "bag", "編織背包", 0xc49b68],

  [1, "hair", "栗色短髮", "chestnut"],
  [1, "clothes", "海鹽藍上衣", 0x91c9e4],
  [1, "pet", "薰衣草星星貓", 0xbba4e8],

  [2, "hair", "俏皮馬尾", "ponytail"],
  [2, "clothes", "抹茶色上衣", 0xa6c78d],
  [2, "bag", "竹編背包", 0xc8b37b],

  [3, "hair", "雙辮子", "braids"],
  [3, "clothes", "杏仁色上衣", 0xe5d3ae],
  [3, "bag", "森林背包", 0x83b49a],

  [4, "hair", "柔順中長髮", "medium"],
  [4, "clothes", "霧藍色上衣", 0x9eafca],
  [4, "bag", "復古書包", 0xb77c59],

  [5, "hair", "丸子頭", "bun"],
  [5, "clothes", "草莓牛奶上衣", 0xefb5c3],
  [5, "pet", "薄荷星星貓", 0x9edcc5],

  [6, "clothes", "蜂蜜奶油上衣", 0xffdf91],
  [6, "bag", "雲朵背包", 0xf8f5e7],
  [6, "pet", "櫻花星星貓", 0xf3b6d1]
].map((a, id) => ({
  id,
  island: a[0],
  type: a[1],
  name: a[2],
  value: a[3]
}));

// 04. 遊戲狀態

let profile = {
  name: "",
  hair: "short",
  bottom: "shorts",
  clothes: COLORS.white,
  bag: null,
  pet: null
};

let currentIsland = 0;
let points = 0;
let owned = new Set();
let captured = new Set();
let rewarded = new Set();
let visited = new Set();
let discovered = new Set();
let savedQuestions = new Set();
let wrongQuestions = new Set();
let quizStatus = Array(7).fill("未作答");

let started = false;
let activeModal = null;
let gameTime = 480;
let automaticTime = true;
let overview = false;

let viewSize = 35;
let cameraYaw = 45;
let cameraAngle = 45;

let target = null;
let transition = null;
let portalCooldown = 0;
let quizInside = false;
let confetti = [];
let toastTimer;
let quizToken = 0;

let player, pet;
let nearAction = null;
let selectedCategory = "hair";
let selectedItem = null;
let wardrobeMode = "bag";

const keys = new Set();

const islandPositions = [
  [-60, 0, 30],
  [0, 0, 48],
  [61, 0, 15],
  [-46, 0, -38],
  [19, 0, -16],
  [78, 0, -54],
  [-8, 0, -88]
];

const islands = [];
// 05. 遊戲介面

document.body.innerHTML = `
<div id="world"></div>
<div id="hud"></div>
<div id="info" class="floating">
  <h3>🐾 貓咪時光島</h3>
  <div id="playerInfo"></div>
  <hr>
  <div id="progressInfo"></div>
  <button id="bagBtn">🎒 背包</button>
  <button id="timelineBtn">歷史時間軸</button>
  <button id="overviewBtn">群島視野</button>
  <button id="resetCamera">重置視角</button>
  <button id="saveBtn">儲存進度</button>
  <button id="helpBtn">操作說明</button>
</div>

<div id="clock" class="floating">
  <div id="clockTime">08:00 ▾</div>
  <small id="clockPhase"></small>
  <div id="clockDetail">
    <input id="timeSlider" type="range" min="0" max="1439">
    <button data-time="330">黎明</button>
    <button data-time="720">白天</button>
    <button data-time="1080">黃昏</button>
    <button data-time="1320">夜晚</button>
    <button id="autoTime">自動循環</button>
  </div>
</div>

<div id="controls" class="floating">
  WASD／方向鍵：移動　E：互動<br>
  左鍵拖曳：旋轉　滑鼠上下：俯角　滾輪：縮放
</div>

<div id="nearby"></div>
<div id="toast"></div>
<div id="flash"></div>

<div id="opening">
  <div id="book" class="book">
    <div class="pages">
      <div class="page leftPage">
        <h2>旅行者的紀錄</h2>
        <p>在書上留下你的名字，開啟穿越時間的旅程。</p>
        <label>旅行者姓名</label>
        <p><input id="nameInput" maxlength="20"
        placeholder="請寫下你的名字"></p>
        <label>髮型</label>
        <p>
          <select id="hairInput">
            <option value="short">短髮</option>
            <option value="long">長髮</option>
          </select>
        </p>
        <label>下半身服裝</label>
        <p>
          <select id="bottomInput">
            <option value="shorts">白色短褲</option>
            <option value="skirt">白色裙子</option>
          </select>
        </p>
        <button id="startBtn">確認，開啟旅程</button>
        <button id="continueBtn" style="display:none">
          繼續上次旅程
        </button>
      </div>
      <div class="page rightPage">
        <h3>旅行者的模樣</h3>
        <div id="startPreview" class="preview"></div>
        <p><small>拖曳角色即可旋轉觀看</small></p>
      </div>
    </div>
    <div id="cover" class="cover">
      <div class="bookDecoration">🐾</div>
      <h1>貓咪時光島</h1>
      <p>穿越七個時代，尋找散落的歷史記憶</p>
      <button id="openBook">翻開歷史之書</button>
    </div>
    <div class="bookLight"></div>
  </div>
</div>

<div id="helpModal" class="modal">
  <div class="panel">
    <button class="close" data-close="helpModal">×</button>
    <h2>歡迎來到貓咪時光島</h2>
    <div class="note">
      使用 WASD 或方向鍵移動，也可以點擊地面。
      靠近景物、貓咪及 NPC 時按 E 互動。
    </div>
    <div class="note">
      紅色傳送門通往過去，藍色傳送門通往未來。
      必須按照歷史順序旅行。
    </div>
    <div class="note">
      每座島有3隻貓咪及1道題目。
      捕捉貓咪獲得1點，首次答對獲得3點。
      每2點可以兌換一種造型。
    </div>
    <div class="note">
      探索特色景物可以收集歷史圖鑑。
      背包內可以查看集點卡、收藏題目及錯題本。
    </div>
    <button data-close="helpModal">開始探索</button>
    <button data-close="helpModal">略過教學</button>
  </div>
</div>

<div id="quizModal" class="modal">
  <div class="panel">
    <button class="close" data-close="quizModal">×</button>
    <h2>歷史小考驗</h2>
    <div id="quizContent"></div>
  </div>
</div>

<div id="npcModal" class="modal">
  <div class="panel">
    <button class="close" data-close="npcModal">×</button>
    <h2 id="npcTitle"></h2>
    <p id="npcText" class="note"></p>
    <button data-close="npcModal">謝謝你的提示</button>
  </div>
</div>

<div id="sightModal" class="modal">
  <div class="panel">
    <button class="close" data-close="sightModal">×</button>
    <h2 id="sightTitle"></h2>
    <p id="sightText" class="note"></p>
    <button data-close="sightModal">收進歷史圖鑑</button>
  </div>
</div>

<div id="wardrobeModal" class="modal">
  <div class="panel">
    <button class="close" data-close="wardrobeModal">×</button>
    <h2 id="wardrobeTitle">旅行者背包</h2>
    <div class="tabs">
      <button data-tab="hair">髮型</button>
      <button data-tab="clothes">衣服</button>
      <button data-tab="bag">背包</button>
      <button data-tab="pet">寵物</button>
    </div>
    <div class="split">
      <div>
        <p id="wardrobePoints"></p>
        <div id="itemList"></div>
      </div>
      <div>
        <div id="wardrobePreview" class="preview"></div>
        <p id="selectedName"></p>
        <button id="equipBtn">穿戴</button>
      </div>
    </div>
    <hr>
    <div class="tabs">
      <button id="stampBtn">集點卡</button>
      <button id="notesBtn">歷史圖鑑</button>
      <button id="questionsBtn">收藏題目</button>
      <button id="wrongBtn">錯題本</button>
    </div>
  </div>
</div>

<div id="recordModal" class="modal">
  <div class="panel">
    <button class="close" data-close="recordModal">×</button>
    <h2 id="recordTitle"></h2>
    <div id="recordContent"></div>
  </div>
</div>

<div id="timelineModal" class="modal">
  <div class="panel">
    <button class="close" data-close="timelineModal">×</button>
    <h2>歷史之書・目錄</h2>
    <div id="timelineContent"></div>
  </div>
</div>
`;

// 06. Three.js 場景與光影

const scene = new THREE.Scene();

scene.background = new THREE.Color(0xa9ddeb);
scene.fog = new THREE.FogExp2(0xa9ddeb, 0.0018);

const renderer = new THREE.WebGLRenderer({
  antialias: true
});

renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 1.6));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;

$("world").appendChild(renderer.domElement);

const camera = new THREE.PerspectiveCamera(
  42,
  innerWidth / innerHeight,
  0.1,
  800
);

const cameraFocus = new THREE.Vector3();

const hemi = new THREE.HemisphereLight(
  0xfff5de,
  0x8ba5bb,
  1.5
);

scene.add(hemi);

const sun = new THREE.DirectionalLight(0xffe2b0, 2.3);

sun.position.set(35, 65, 30);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);

sun.shadow.camera.left = -35;
sun.shadow.camera.right = 35;
sun.shadow.camera.top = 35;
sun.shadow.camera.bottom = -35;
sun.shadow.camera.far = 180;
sun.shadow.bias = -0.0003;

scene.add(sun);
scene.add(sun.target);

const waterMaterial = new THREE.MeshStandardMaterial({
  color: 0x48b9d0,
  roughness: 0.28,
  metalness: 0.15
});

const water = new THREE.Mesh(
  new THREE.PlaneGeometry(1500, 1500),
  waterMaterial
);

water.rotation.x = -Math.PI / 2;
water.position.y = -12;
water.receiveShadow = true;

scene.add(water);

// 07. 基本3D造型工具

function mesh(parent, geometry, color, x, y, z, extra = {}) {
  const material = new THREE.MeshStandardMaterial({
    color,
    roughness: 0.85,
    ...extra
  });

  const m = new THREE.Mesh(geometry, material);

  m.position.set(x, y, z);
  m.castShadow = true;
  m.receiveShadow = true;

  parent.add(m);

  return m;
}

function box(g, w, h, d, c, x, y, z) {
  return mesh(
    g,
    new THREE.BoxGeometry(w, h, d),
    c, x, y, z
  );
}

function ball(g, r, c, x, y, z, sx = 1, sy = 1, sz = 1) {
  const m = mesh(
    g,
    new THREE.SphereGeometry(r, 16, 12),
    c, x, y, z
  );

  m.scale.set(sx, sy, sz);

  return m;
}

function capsule(g, r, length, c, x, y, z) {
  return mesh(
    g,
    new THREE.CapsuleGeometry(r, length, 5, 12),
    c, x, y, z
  );
}

function cone(g, r, h, c, x, y, z, sides = 8) {
  return mesh(
    g,
    new THREE.ConeGeometry(r, h, sides),
    c, x, y, z
  );
}

function cylinder(g, r1, r2, h, c, x, y, z, sides = 12) {
  return mesh(
    g,
    new THREE.CylinderGeometry(r1, r2, h, sides),
    c, x, y, z
  );
}

function group(parent, x = 0, y = 0, z = 0) {
  const g = new THREE.Group();

  g.position.set(x, y, z);

  if (parent) parent.add(g);

  return g;
}

function dispose(g) {
  if (!g) return;

  g.traverse(o => {
    if (o.geometry) o.geometry.dispose();

    if (o.material) {
      if (Array.isArray(o.material)) {
        o.material.forEach(m => m.dispose());
      } else {
        o.material.dispose();
      }
    }
  });

  g.removeFromParent();
}

// 08. 角色模型

function makeChibi(data) {
  const g = new THREE.Group();

  const skin = COLORS.skin;
  const hairColor = data.hair === "chestnut"
    ? 0xa47753
    : COLORS.hair;

  ball(g, 0.43, skin, 0, 1.35, 0, 1, 1.02, 0.94);

  const cap = mesh(
    g,
    new THREE.SphereGeometry(
      0.447, 20, 14, 0, TAU, 0, Math.PI * 0.48
    ),
    hairColor,
    0, 1.39, -0.025
  );

  cap.scale.set(1.04, 1, 1.03);

  ball(
    g, 0.35, hairColor,
    0, 1.34, -0.19,
    1.08, 1.12, 0.75
  );

  // 瀏海避免遮住眼睛

  for (let i = 0; i < 5; i++) {
    const x = (i - 2) * 0.13;

    const strand = ball(
      g, 0.13, hairColor,
      x, 1.65 - Math.abs(i - 2) * 0.025,
      0.29,
      0.85, 1.05, 0.6
    );

    strand.rotation.z = -0.25 + i * 0.1;
  }

  // 長髮與中長髮

  if (data.hair === "long" || data.hair === "medium") {
    const length = data.hair === "long" ? 0.68 : 0.32;

    ball(
      g, 0.39, hairColor,
      0, 1.16 - length * 0.25, -0.25,
      1.05, 0.95 + length, 0.48
    );

    for (const side of [-1, 1]) {
      const strand = capsule(
        g, 0.105, length,
        hairColor,
        side * 0.33,
        1.21 - length * 0.27,
        -0.12
      );

      strand.rotation.z = side * 0.1;
    }
  }

  if (data.hair === "ponytail" || data.hair === "tied") {
    ball(g, 0.14, COLORS.pink, 0, 1.47, -0.38);

    const tail = capsule(
      g, 0.15,
      data.hair === "ponytail" ? 0.48 : 0.22,
      hairColor,
      0, 1.2, -0.47
    );

    tail.rotation.x = -0.25;
  }

  if (data.hair === "bun") {
    ball(g, 0.22, hairColor, 0, 1.82, -0.1);
  }

  if (data.hair === "braids") {
    for (const side of [-1, 1]) {
      for (let i = 0; i < 5; i++) {
        ball(
          g, 0.105, hairColor,
          side * (0.34 + i * 0.008),
          1.25 - i * 0.1,
          -0.08
        );
      }

      ball(g, 0.09, COLORS.pink,
        side * 0.38, 0.78, -0.08);
    }
  }

  for (const side of [-1, 1]) {
    ball(g, 0.095, skin, side * 0.42, 1.32, 0);

    ball(
      g, 0.038, 0x493c35,
      side * 0.145, 1.35, 0.382,
      0.85, 1.2, 0.6
    );

    ball(
      g, 0.048, 0xf1b29d,
      side * 0.23, 1.24, 0.34,
      1, 0.55, 0.3
    );
  }

  ball(g, 0.023, 0xd69d87, 0, 1.22, 0.407);

  capsule(
    g, 0.235, 0.26,
    data.clothes,
    0, 0.81, 0
  );

  if (data.bottom === "skirt") {
    cylinder(
      g, 0.22, 0.34, 0.28,
      COLORS.white,
      0, 0.48, 0, 16
    );
  } else {
    for (const side of [-1, 1]) {
      ball(
        g, 0.18, COLORS.white,
        side * 0.12, 0.48, 0,
        0.9, 1, 1
      );
    }
  }

  const arms = [];
  const legs = [];

  for (const side of [-1, 1]) {
    const arm = group(g, side * 0.25, 0.95, 0);

    capsule(
      arm, 0.095, 0.16,
      data.clothes,
      0, -0.1, 0
    );

    ball(arm, 0.09, skin, 0, -0.25, 0);
    arms.push(arm);

    const leg = group(g, side * 0.12, 0.43, 0);

    capsule(leg, 0.09, 0.15, skin, 0, -0.12, 0);

    ball(
      leg, 0.115, 0xb69b7d,
      0, -0.31, 0.035,
      0.9, 0.7, 1.3
    );

    legs.push(leg);
  }

  if (data.bag !== null) {
    ball(
      g, 0.26, data.bag,
      0, 0.83, -0.25,
      1, 1.2, 0.65
    );

    box(
      g, 0.28, 0.16, 0.09,
      0xffe4af,
      0, 0.75, -0.42
    );
  }

  g.userData.arms = arms;
  g.userData.legs = legs;

  return g;
}

function walkAnimation(g, t, moving) {
  if (!g) return;

  const a = moving ? Math.sin(t * 10) * 0.55 : 0;

  g.userData.arms?.forEach((m, i) => {
    m.rotation.x = lerp(
      m.rotation.x,
      a * (i ? 1 : -1),
      0.25
    );
  });

  g.userData.legs?.forEach((m, i) => {
    m.rotation.x = lerp(
      m.rotation.x,
      a * (i ? -1 : 1),
      0.25
    );
  });
}

// 09. 貓咪模型

function makeCat(color, special = false) {
  const g = new THREE.Group();

  ball(
    g, 0.23, color,
    0, 0.32, 0,
    0.85, 0.9, 1.4
  );

  ball(
    g, 0.22, color,
    0, 0.48, 0.27,
    1, 0.92, 0.9
  );

  for (const side of [-1, 1]) {
    const ear = cone(
      g, 0.115, 0.23,
      color,
      side * 0.14, 0.68, 0.25,
      4
    );

    ear.rotation.y = Math.PI / 4;

    ball(g, 0.026, 0x443e37,
      side * 0.08, 0.48, 0.46);

    ball(
      g, 0.05, 0xf1c4b5,
      side * 0.14, 0.42, 0.43,
      0.8, 0.5, 0.4
    );
  }

  ball(g, 0.026, 0xe49a9d, 0, 0.43, 0.48);

  const legs = [];

  for (const x of [-0.12, 0.12]) {
    for (const z of [-0.19, 0.19]) {
      const leg = group(g, x, 0.23, z);

      capsule(leg, 0.065, 0.12,
        color, 0, -0.1, 0);

      legs.push(leg);
    }
  }

  const tail = capsule(
    g, 0.065, 0.34,
    color,
    0, 0.44, -0.34
  );

  tail.rotation.x = -0.6;

  if (special) {
    const star = mesh(
      g,
      new THREE.OctahedronGeometry(0.105),
      0xffe08c,
      0, 0.87, 0,
      {
        emissive: 0xffce65,
        emissiveIntensity: 0.6
      }
    );

    g.userData.star = star;
  }

  g.userData.legs = legs;
  g.userData.tail = tail;

  return g;
}

function animateCat(cat, t, moving) {
  cat.userData.legs.forEach((leg, i) => {
    leg.rotation.x = moving
      ? Math.sin(t * 11 + i * Math.PI) * 0.5
      : 0;
  });

  cat.userData.tail.rotation.z =
    Math.sin(t * 2) * 0.3;

  if (cat.userData.star) {
    cat.userData.star.rotation.y = t;
  }
}

// 10. 七座島嶼的獨立色彩

const islandPalettes = [
  {
    grass: 0x79b85b,
    light: 0x9bd46c,
    dark: 0x3e8a58,
    soil: 0xb38d61,
    path: 0xd9c298,
    rock: 0x778e85
  },
  {
    grass: 0x9cc879,
    light: 0xc6d995,
    dark: 0x689c67,
    soil: 0xc4a47a,
    path: 0xf0d6a1,
    rock: 0x9b8d83
  },
  {
    grass: 0x86b96d,
    light: 0xb4d38a,
    dark: 0x467f52,
    soil: 0xb98d69,
    path: 0xe2c8a4,
    rock: 0x8a8c79
  },
  {
    grass: 0x8eb76c,
    light: 0xb7ce82,
    dark: 0x56884c,
    soil: 0xb88d6c,
    path: 0xd4b58f,
    rock: 0x948477
  },
  {
    grass: 0xa0c88b,
    light: 0xc6dfa5,
    dark: 0x638e78,
    soil: 0xb5a08b,
    path: 0xe7d9c5,
    rock: 0x8998a0
  },
  {
    grass: 0x94b879,
    light: 0xc4d09a,
    dark: 0x6b9262,
    soil: 0xb29b79,
    path: 0xd2c5a9,
    rock: 0x9b9486
  },
  {
    grass: 0x79c58e,
    light: 0xb2dfa8,
    dark: 0x469c76,
    soil: 0xb5a18c,
    path: 0xc8d8d8,
    rock: 0x8d9faa
  }
];

// 11. 島嶼地形

function terrainHeight(x, z) {
  // 主要行走區域維持平坦
  return 0;
}

function islandRadius(angle, seed) {
  return 21.5
    + Math.sin(angle * 3 + seed) * 1.8
    + Math.cos(angle * 5 - seed) * 0.8;
}

function insideIsland(x, z, seed, margin = 0.7) {
  const angle = Math.atan2(z, x);

  return Math.hypot(x, z) <
    islandRadius(angle, seed) - margin;
}

function makeTerrain(island) {
  const g = island.group;
  const seed = island.index;
  const palette = islandPalettes[seed];

  const shape = new THREE.Shape();

  for (let i = 0; i <= 80; i++) {
    const a = i / 80 * TAU;
    const r = islandRadius(a, seed);

    const x = Math.cos(a) * r;
    const z = -Math.sin(a) * r;

    if (i === 0) shape.moveTo(x, z);
    else shape.lineTo(x, z);
  }

  const geometry = new THREE.ExtrudeGeometry(shape, {
    depth: 1.4,
    bevelEnabled: true,
    bevelSegments: 1,
    steps: 1,
    bevelSize: 0.25,
    bevelThickness: 0.25
  });

  const ground = new THREE.Mesh(geometry, [
    new THREE.MeshStandardMaterial({
      color: palette.grass,
      roughness: 1
    }),
    new THREE.MeshStandardMaterial({
      color: palette.soil,
      roughness: 1
    })
  ]);

  ground.rotation.x = -Math.PI / 2;
  ground.position.y = -1.65;
  ground.receiveShadow = true;

  g.add(ground);

  // 低多邊形岩壁

  const vertices = [];
  const indices = [];

  const rings = 4;
  const count = 40;

  for (let j = 0; j < rings; j++) {
    for (let i = 0; i < count; i++) {
      const a = i / count * TAU;

      const r = islandRadius(a, seed) *
        [0.98, 0.89, 0.65, 0.12][j];

      vertices.push(
        Math.cos(a) * r,
        [-1.4, -3.8, -7, -11.7][j]
          + Math.sin(i * 2.3 + j) * 0.6,
        Math.sin(a) * r
      );
    }
  }

  for (let j = 0; j < rings - 1; j++) {
    for (let i = 0; i < count; i++) {
      const a = j * count + i;
      const b = j * count + (i + 1) % count;
      const c = a + count;
      const d = b + count;

      indices.push(a, c, b, b, c, d);
    }
  }

  const rockGeo = new THREE.BufferGeometry();

  rockGeo.setAttribute(
    "position",
    new THREE.Float32BufferAttribute(vertices, 3)
  );

  rockGeo.setIndex(indices);
  rockGeo.computeVertexNormals();

  mesh(
    g, rockGeo, palette.rock,
    0, 0, 0,
    {
      flatShading: true,
      side: THREE.DoubleSide
    }
  );

  // 外圍草坡，避免阻擋中央道路

  for (let i = 0; i < 9; i++) {
    const a = i / 9 * TAU + seed;

    const hill = mesh(
      g,
      new THREE.IcosahedronGeometry(
        random(1.5, 2.8), 1
      ),
      i % 2 ? palette.light : palette.grass,
      Math.cos(a) * 18,
      -0.65,
      Math.sin(a) * 18,
      { flatShading: true }
    );

    hill.scale.set(1.4, 0.65, 1.2);
  }

  // 邊緣岩石

  for (let i = 0; i < 16; i++) {
    const a = i / 16 * TAU + seed * 0.2;

    const r = islandRadius(a, seed) - 1.8;

    const rock = mesh(
      g,
      new THREE.DodecahedronGeometry(
        random(0.35, 0.9), 0
      ),
      palette.rock,
      Math.cos(a) * r,
      0.12,
      Math.sin(a) * r,
      { flatShading: true }
    );

    rock.scale.set(1.3, 0.65, 0.9);
    rock.rotation.y = random(0, TAU);
  }

  makeWaterfall(island);
}

function makeWaterfall(island) {
  const a = 0.7 + island.index * 0.6;
  const r = islandRadius(a, island.index) - 0.2;

  const x = Math.cos(a) * r;
  const z = Math.sin(a) * r;

  const g = group(island.group, x, 0, z);

  g.rotation.y = Math.PI / 2 - a;

  const stream = box(
    g, 1.5, 11.5, 0.35,
    0x9ce6f5,
    0, -5.6, 0.15
  );

  stream.material.transparent = true;
  stream.material.opacity = 0.8;
  stream.material.emissive.set(0x247b9c);
  stream.material.emissiveIntensity = 0.2;

  stream.castShadow = false;

  for (let i = 0; i < 15; i++) {
    const d = ball(
      g, random(0.07, 0.14),
      0xe6fbff,
      random(-0.6, 0.6),
      random(-11, 0),
      0.38,
      0.7, 2.5, 0.6
    );

    d.castShadow = false;

    island.waterfalls.push(d);
  }

  ball(
    island.group, 2.1, 0x65cce5,
    x * 0.92, 0.06, z * 0.92,
    1, 0.06, 0.8
  );
}

// 12. 植物、草叢與自然景觀

function makeTree(parent, x, z, type = 0) {
  const g = group(parent, x, 0, z);

  const scale = random(0.85, 1.35);

  cylinder(
    g, 0.14, 0.25, 1.7,
    0x96704c,
    0, 0.85, 0,
    7
  );

  if (type === 1) {
    for (let i = 0; i < 3; i++) {
      cone(
        g, 1.1 - i * 0.22, 1.5,
        [0x428f64, 0x60aa69, 0x83c477][i],
        0, 1.5 + i * 0.65, 0,
        7
      );
    }
  } else {
    const colors = type === 2
      ? [0xe9a1b6, 0xf7c4ce, 0xe5a8c3]
      : [0x55a65a, 0x86c96b, 0x70b65d];

    const parts = [
      [1.05, 0, 2.1, 0],
      [0.72, -0.65, 1.9, 0.1],
      [0.68, 0.65, 2, -0.15]
    ];

    parts.forEach((p, i) => {
      mesh(
        g,
        new THREE.IcosahedronGeometry(p[0], 1),
        colors[i],
        p[1], p[2], p[3],
        { flatShading: true }
      );
    });
  }

  g.scale.setScalar(scale);

  return g;
}

function grassClump(parent, x, z, color = 0x65aa4d) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 4; i++) {
    const leaf = cone(
      g,
      0.07,
      random(0.22, 0.48),
      color,
      random(-0.15, 0.15),
      0.15,
      random(-0.15, 0.15),
      3
    );

    leaf.rotation.z = random(-0.4, 0.4);
  }

  return g;
}

function flower(parent, x, z, color) {
  const g = group(parent, x, 0, z);

  cylinder(
    g, 0.025, 0.035, 0.3,
    0x77ad5d,
    0, 0.15, 0,
    5
  );

  for (let i = 0; i < 5; i++) {
    const a = i / 5 * TAU;

    ball(
      g, 0.075, color,
      Math.cos(a) * 0.08,
      0.32,
      Math.sin(a) * 0.08
    );
  }

  ball(g, 0.055, 0xffd56f, 0, 0.35, 0);

  return g;
}

function bench(parent, x, z, rotation = 0) {
  const g = group(parent, x, 0, z);

  g.rotation.y = rotation;

  box(g, 1.5, 0.14, 0.5,
    COLORS.wood, 0, 0.55, 0);

  box(g, 1.5, 0.45, 0.1,
    COLORS.wood, 0, 0.9, -0.23);

  for (const side of [-1, 1]) {
    box(
      g, 0.13, 0.55, 0.4,
      0x897866,
      side * 0.55, 0.27, 0
    );
  }

  return g;
}

function lamp(parent, x, z) {
  const g = group(parent, x, 0, z);

  cylinder(
    g, 0.06, 0.1, 2,
    0x736b60,
    0, 1, 0,
    8
  );

  const light = box(
    g, 0.32, 0.42, 0.32,
    0xffe9a9,
    0, 2.1, 0
  );

  light.material.emissive.set(0xffb74e);
  light.material.emissiveIntensity = 0.3;

  cone(g, 0.29, 0.2,
    0x736b60, 0, 2.43, 0, 4);

  return light;
}

function steppingPath(parent, points, color = 0xe4d5b7) {
  for (let i = 0; i < points.length - 1; i++) {
    const a = points[i];
    const b = points[i + 1];

    const length = Math.hypot(
      b[0] - a[0],
      b[1] - a[1]
    );

    const count = Math.ceil(length / 0.9);

    for (let j = 0; j < count; j++) {
      const t = j / count;

      const x = lerp(a[0], b[0], t);
      const z = lerp(a[1], b[1], t);

      const stone = cylinder(
        parent,
        0.48, 0.53, 0.08,
        color,
        x, 0.04, z,
        6
      );

      stone.rotation.y = random(0, TAU);
    }
  }
}

// 寬敞的主要道路

function widePath(parent, x1, z1, x2, z2, width, color) {
  const length = Math.hypot(x2 - x1, z2 - z1);

  const path = box(
    parent,
    width,
    0.045,
    length,
    color,
    (x1 + x2) / 2,
    0.025,
    (z1 + z2) / 2
  );

  path.rotation.y = Math.atan2(x2 - x1, z2 - z1);

  path.castShadow = false;

  return path;
}

// 景觀水池

function pond(parent, x, z, size = 2.5) {
  const g = group(parent, x, 0, z);

  cylinder(
    g, size + 0.35, size + 0.35, 0.08,
    0xdcc9a2,
    0, 0.025, 0,
    18
  );

  const surface = cylinder(
    g, size, size, 0.09,
    0x68cce2,
    0, 0.065, 0,
    18
  );

  surface.material.roughness = 0.2;
  surface.material.metalness = 0.15;

  for (let i = 0; i < 8; i++) {
    const a = i / 8 * TAU;

    const rock = mesh(
      g,
      new THREE.DodecahedronGeometry(0.3, 0),
      0x87988e,
      Math.cos(a) * size,
      0.12,
      Math.sin(a) * size
    );

    rock.scale.y = 0.6;
  }

  return g;
}

// 同一座島內的小木橋

function woodenBridge(parent, x, z, length = 4, rotation = 0) {
  const g = group(parent, x, 0, z);

  g.rotation.y = rotation;

  for (let i = 0; i < 12; i++) {
    const p = -length / 2 + i * length / 11;

    box(
      g, 1.8, 0.12, length / 12 + 0.02,
      i % 2 ? 0xbc9062 : 0xd0a575,
      0, 0.15, p
    );
  }

  for (const side of [-1, 1]) {
    for (let i = 0; i < 4; i++) {
      box(
        g, 0.12, 0.7, 0.12,
        0x9b6748,
        side * 0.95,
        0.45,
        -length / 2 + i * length / 3
      );
    }

    box(
      g, 0.12, 0.12, length,
      0xa56e4b,
      side * 0.95,
      0.8, 0
    );
  }

  return g;
}

// 高空雲朵：不與島嶼或建築重疊

const clouds = [];

function createClouds() {
  for (let i = 0; i < 18; i++) {
    const g = group(
      scene,
      random(-160, 160),
      random(30, 48),
      random(-170, 170)
    );

    for (let j = 0; j < 5; j++) {
      const cloud = ball(
        g,
        random(2.5, 4.5),
        0xfffdf5,
        j * 2.4 - 5,
        random(-0.4, 0.7),
        random(-1, 1),
        1.5, 0.45, 0.85
      );

      cloud.castShadow = false;
      cloud.receiveShadow = false;
    }

    clouds.push(g);
  }
}

createClouds();
// 13. 建築模型

function windowModel(g, x, y, z, w = 0.65, h = 0.8) {
  box(g, w + 0.14, h + 0.14, 0.13,
    0x8e6d50, x, y, z);

  const glass = box(g, w, h, 0.15,
    0x91b8ca, x, y, z + 0.03);

  glass.material.emissive.set(0xffc36e);
  glass.material.emissiveIntensity = 0.05;
  glass.userData.window = true;

  box(g, 0.055, h, 0.18,
    0xe5c6a2, x, y, z + 0.05);

  box(g, w, 0.055, 0.18,
    0xe5c6a2, x, y, z + 0.05);

  return glass;
}

function gableRoof(g, w, d, y, color) {
  for (const side of [-1, 1]) {
    const roof = box(
      g, w * 0.59, 0.22, d + 0.6,
      color, side * w * 0.25, y, 0
    );

    roof.rotation.z = side * -0.48;

    for (let i = 0; i < 9; i++) {
      const tile = box(
        g, w * 0.59, 0.08, 0.09,
        color, side * w * 0.25,
        y + 0.13, -d / 2 + i * d / 8
      );

      tile.rotation.z = roof.rotation.z;
    }
  }
}

function house(parent, x, z, style = {}) {
  const g = group(parent, x, 0, z);

  const w = style.w || 3.8;
  const h = style.h || 2.7;
  const d = style.d || 3.2;
  const wall = style.wall || COLORS.cream;
  const roof = style.roof || COLORS.roof;

  box(g, w + 0.35, 0.24, d + 0.35,
    0xc6ae8b, 0, 0.12, 0);

  box(g, w, h, d,
    wall, 0, h / 2 + 0.2, 0);

  gableRoof(g, w, d, h + 0.6, roof);

  box(g, 0.85, 1.6, 0.16,
    0x805a3d, 0, 1, d / 2 + 0.1);

  ball(g, 0.055, 0xf0d58e,
    0.28, 0.95, d / 2 + 0.21);

  windowModel(g, -w * 0.3, 1.65, d / 2 + 0.06);
  windowModel(g, w * 0.3, 1.65, d / 2 + 0.06);

  for (const side of [-1, 1]) {
    box(g, 0.13, h, 0.16,
      COLORS.wood, side * w / 2,
      h / 2 + 0.2, d / 2 + 0.06);
  }

  box(g, w, 0.12, 0.16,
    COLORS.wood, 0, h + 0.05, d / 2 + 0.08);

  box(g, 1.4, 0.15, 0.7,
    0xe1c7a3, 0, 0.08, d / 2 + 0.4);

  return g;
}

// 史前：木造與茅草家屋

function hut(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 4.5, 0.25, 3.8,
    0x9f8053, 0, 0.15, 0);

  box(g, 3.8, 1.9, 3.2,
    0xb99a62, 0, 1.15, 0);

  gableRoof(g, 5.1, 4.2, 2.6, 0xa58b46);

  for (let i = 0; i < 13; i++) {
    box(g, 0.1, 1.8, 0.12,
      0x8c6b43,
      -1.8 + i * 0.3, 1.15, 1.66);
  }

  box(g, 0.95, 1.5, 0.16,
    0x66513a, 0, 0.95, 1.76);

  for (const side of [-1, 1]) {
    cylinder(g, 0.1, 0.13, 2.1,
      0x735337, side * 2, 1.05, 2.1, 6);
  }

  return g;
}

// 荷西：紅磚城堡

function castle(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 7.2, 0.4, 5.8,
    0xd3c0a1, 0, 0.2, 0);

  box(g, 6.5, 2.8, 4.8,
    0xb45f45, 0, 1.8, 0);

  for (let row = 0; row < 7; row++) {
    for (let col = 0; col < 11; col++) {
      box(g, 0.53, 0.32, 0.06,
        row % 2 ? 0xb96b50 : 0xc47758,
        -2.9 + col * 0.58,
        0.6 + row * 0.39, 2.43);
    }
  }

  box(g, 6.7, 0.25, 5,
    0xe6c9a4, 0, 3.3, 0);

  for (const sx of [-1, 1]) {
    for (const sz of [-1, 1]) {
      box(g, 1.5, 4, 1.5,
        0xb9674d,
        sx * 2.9, 2.2, sz * 2.1);

      box(g, 1.75, 0.25, 1.75,
        0xe9c8a2,
        sx * 2.9, 4.25, sz * 2.1);

      for (const dx of [-0.55, 0.55]) {
        box(g, 0.45, 0.55, 0.45,
          0xb9674d,
          sx * 2.9 + dx, 4.6, sz * 2.1);
      }
    }
  }

  box(g, 1.5, 1.9, 0.18,
    0x654936, 0, 1.2, 2.5);

  for (const side of [-1, 1]) {
    windowModel(g, side * 1.6, 2.1, 2.51);
  }

  return g;
}

// 明鄭：傳統文教建築

function temple(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 6.4, 0.3, 4.8,
    0xc7b9a0, 0, 0.15, 0);

  box(g, 5, 2.5, 3.4,
    0xf0d3a2, 0, 1.55, -0.3);

  for (let i = -2; i <= 2; i++) {
    cylinder(g, 0.16, 0.19, 2.8,
      0xa94532,
      i * 1.15, 1.65, 1.9, 10);
  }

  gableRoof(g, 6.7, 4.9, 3.4, 0x486c58);

  box(g, 6.8, 0.17, 0.3,
    0x9f3f30, 0, 3.1, 2.4);

  box(g, 2.2, 0.5, 0.2,
    0x513f31, 0, 2.7, 2.25);

  for (const side of [-1, 1]) {
    ball(g, 0.25, 0xd76543,
      side * 2.3, 2.3, 2.15, 1, 1.3, 1);
  }

  box(g, 2.6, 0.2, 0.7,
    0xbca98d, 0, 0.1, 2.6);

  return g;
}

// 清領：大稻埕街屋

function teaHouse(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 5.6, 4.1, 3.8,
    0xb76c50, 0, 2.05, 0);

  box(g, 5.8, 0.25, 4,
    0xdcc29d, 0, 2.4, 0);

  box(g, 5.8, 0.4, 4,
    0xe6ccaa, 0, 4.2, 0);

  for (const side of [-1, 1]) {
    box(g, 0.3, 4.2, 0.3,
      0xe0c29b, side * 2.6, 2.1, 2);
  }

  for (let i = -1; i <= 1; i++) {
    windowModel(g, i * 1.5, 3.25, 1.98, 0.9, 1.1);
  }

  box(g, 1.7, 1.9, 0.15,
    0x684c36, 0, 0.95, 2);

  for (let i = 0; i < 12; i++) {
    box(g, 0.47, 0.12, 1.1,
      i % 2 ? 0xf1dbb3 : 0x9f513e,
      -2.6 + i * 0.47, 2.1, 2.45);
  }

  for (const side of [-1, 1]) {
    ball(g, 0.27, 0xc44c38,
      side * 2.1, 1.8, 2.7, 1, 1.25, 1);
  }

  return g;
}

// 日治：日式木造車站

function station(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 6.2, 2.8, 3.6,
    0xf1e1bc, 0, 1.6, 0);

  for (let i = 0; i < 13; i++) {
    box(g, 0.09, 2.8, 0.1,
      0xb7a486, -3 + i * 0.5, 1.6, 1.85);
  }

  gableRoof(g, 6.8, 4.3, 3.3, 0x586a69);

  box(g, 1.4, 1.8, 0.15,
    0x78583e, 0, 1.1, 1.9);

  for (const side of [-1, 1]) {
    windowModel(g, side * 1.9, 1.8, 1.92, 1.2, 1);
  }

  box(g, 7.5, 0.25, 2,
    0xcbbda1, 0, 0.12, 2.5);

  box(g, 7.5, 0.15, 1.8,
    0x586a69, 0, 2.45, 2.5);

  for (const x of [-3.2, 3.2]) {
    box(g, 0.15, 2.3, 0.15,
      0x806247, x, 1.2, 3.2);
  }

  return g;
}

// 戰後：復古柑仔店

function grocery(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 5.8, 2.8, 3.8,
    0xe1d4ad, 0, 1.4, 0);

  box(g, 6.1, 0.25, 4.1,
    0x788d83, 0, 2.9, 0);

  box(g, 4.7, 0.65, 0.2,
    0xb34d39, 0, 2.4, 2);

  box(g, 2.2, 1.7, 0.18,
    0x75604b, 0, 0.85, 2);

  for (let i = 0; i < 10; i++) {
    box(g, 0.58, 0.12, 1.5,
      i % 2 ? 0xe6d6ae : 0x7b9b85,
      -2.6 + i * 0.58, 2, 2.5);
  }

  for (const side of [-1, 1]) {
    box(g, 1.2, 1, 0.6,
      0x9b754c, side * 2, 0.5, 2.3);

    for (let i = 0; i < 4; i++) {
      cylinder(g, 0.12, 0.12, 0.32,
        [0xb75b45, 0xd9ad55, 0x77a58c, 0x9b8ac4][i],
        side * 2 - 0.42 + i * 0.28,
        1.15, 2.3);
    }
  }

  return g;
}

// 現代：低樓層城市生活館

function modernHall(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 6.4, 3.5, 4.2,
    0xe3e8df, 0, 1.75, 0);

  box(g, 6.7, 0.3, 4.5,
    0x83a9ae, 0, 3.6, 0);

  for (let i = 0; i < 5; i++) {
    const glass = box(g, 1.02, 2.3, 0.12,
      0x7fb9c7, -2.4 + i * 1.2, 1.5, 2.16);

    glass.userData.window = true;
    glass.material.emissive.set(0xffd89c);
    glass.material.emissiveIntensity = 0.03;
  }

  box(g, 1.4, 2.2, 0.2,
    0x547f8d, 0, 1.1, 2.3);

  box(g, 4.5, 0.2, 1.3,
    0x9ac6bc, 0, 2.6, 2.6);

  return g;
}

function tower(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 3.8, 0.8, 3.8,
    0xd4dfd8, 0, 0.4, 0);

  for (let i = 0; i < 7; i++) {
    const w = 2.9 - i * 0.14;

    box(g, w, 0.9, w,
      0x609fa9, 0, 1.25 + i, 0);

    box(g, w + 0.25, 0.14, w + 0.25,
      0xbad7d4, 0, 1.72 + i, 0);

    for (let j = -1; j <= 1; j++) {
      box(g, 0.4, 0.6, 0.08,
        0xb7dce3,
        j * 0.65, 1.25 + i, w / 2 + 0.05);
    }
  }

  cylinder(g, 0.06, 0.13, 1.3,
    0xd5e3df, 0, 8.2, 0, 8);

  return g;
}

function shopBuilding(island, x, z) {
  const builders = [
    hut, castle, temple, teaHouse,
    station, grocery, modernHall
  ];

  return builders[island.index](island.group, x, z);
}

// 14. 各時代的特色物品

function crate(parent, x, z, size = 0.8) {
  const g = group(parent, x, 0, z);

  box(g, size, size, size,
    0xb78a56, 0, size / 2, 0);

  for (const side of [-1, 1]) {
    box(g, size * 0.12, size, 0.05,
      0x87623d,
      side * size * 0.38, size / 2, size / 2);
  }

  return g;
}

function pottery(parent, x, z) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 3; i++) {
    const px = (i - 1) * 0.75;
    const r = 0.3 + i * 0.07;

    ball(g, r, 0xb77a4f,
      px, r, 0, 1, 1.2, 1);

    cylinder(g, r * 0.6, r * 0.7, 0.15,
      0xa76a43, px, r * 2, 0);

    cylinder(g, r * 0.4, r * 0.4, 0.02,
      0x5d4634, px, r * 2 + 0.08, 0);
  }

  return g;
}

function farm(parent, x, z, type = "rice") {
  const g = group(parent, x, 0, z);

  box(g, 4.8, 0.12, 3.7,
    0x94794f, 0, 0.06, 0);

  for (let i = 0; i < 6; i++) {
    box(g, 0.52, 0.12, 3.4,
      type === "rice" ? 0x7c9f50 : 0x9b8156,
      -1.95 + i * 0.78, 0.14, 0);

    for (let j = 0; j < 7; j++) {
      const px = -1.95 + i * 0.78;
      const pz = -1.4 + j * 0.46;

      if (type === "tea") {
        ball(g, 0.25, 0x4d9654,
          px, 0.33, pz, 1.2, 0.8, 1);
      } else {
        const h = type === "cane" ? 1.05 : 0.55;

        cylinder(g, 0.035, 0.05, h,
          0x8aab4e, px, h / 2, pz, 5);

        for (const side of [-1, 1]) {
          const leaf = cone(g, 0.1, h * 0.7,
            0x68a54d, px + side * 0.1,
            h * 0.65, pz, 3);

          leaf.rotation.z = side * 0.6;
        }

        if (type === "millet") {
          ball(g, 0.09, 0xe5c16c,
            px, h + 0.08, pz, 0.7, 1.6, 0.7);
        }
      }
    }
  }

  return g;
}

function boat(parent, x, z, sailing = false) {
  const g = group(parent, x, 0, z);

  ball(g, 1.1, 0x8b5f3c,
    0, 0.25, 0, 0.65, 0.35, 1.8);

  box(g, 0.9, 0.1, 2.5,
    0xd2ac78, 0, 0.5, 0);

  if (sailing) {
    cylinder(g, 0.055, 0.08, 2.8,
      0x8e6844, 0, 1.7, 0, 6);

    box(g, 1.65, 1.8, 0.08,
      0xffecd0, 0, 2.1, 0);

    box(g, 1.9, 0.08, 0.08,
      0x8e6844, 0, 3.05, 0);
  } else {
    const paddle = box(g, 0.12, 0.08, 2.2,
      0xb28b58, 0.4, 0.65, 0);

    paddle.rotation.y = 0.6;
  }

  return g;
}

function dock(parent, x, z) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 10; i++) {
    box(g, 3, 0.18, 0.42,
      i % 2 ? 0xc59a68 : 0xb68a59,
      0, 0.12, -1.8 + i * 0.42);
  }

  for (const side of [-1, 1]) {
    for (const pz of [-1.5, 1.5]) {
      cylinder(g, 0.13, 0.16, 0.9,
        0x806044, side * 1.35, 0.4, pz, 8);
    }
  }

  return g;
}

function well(parent, x, z) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 12; i++) {
    const a = i / 12 * TAU;

    const stone = box(g, 0.5, 0.65, 0.4,
      0xa8a397,
      Math.cos(a) * 0.85,
      0.33,
      Math.sin(a) * 0.85);

    stone.rotation.y = -a;
  }

  cylinder(g, 0.7, 0.7, 0.03,
    0x629eb5, 0, 0.15, 0);

  for (const side of [-1, 1]) {
    box(g, 0.13, 1.9, 0.13,
      0x89613f, side, 0.95, 0);
  }

  gableRoof(g, 2.5, 1.8, 2.05, 0x9c6547);

  return g;
}

function market(parent, x, z, color = 0xc9684f) {
  const g = group(parent, x, 0, z);

  box(g, 2.8, 0.2, 1.3,
    0xb98d60, 0, 0.9, 0);

  for (const sx of [-1, 1]) {
    for (const sz of [-1, 1]) {
      box(g, 0.12, 2.3, 0.12,
        0x96704b, sx * 1.25, 1.15, sz * 0.6);
    }
  }

  for (let i = 0; i < 8; i++) {
    box(g, 0.38, 0.12, 1.9,
      i % 2 ? 0xffe4b8 : color,
      -1.33 + i * 0.38, 2.4, 0);
  }

  for (let i = 0; i < 6; i++) {
    ball(g, 0.16,
      [0xd67d48, 0x9cbd62, 0xe8bc55][i % 3],
      -1 + i * 0.4, 1.15, 0);
  }

  return g;
}

function railway(parent, x, z) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 15; i++) {
    box(g, 0.25, 0.12, 1.8,
      0x8c6a4c, -3.5 + i * 0.5, 0.06, 0);
  }

  for (const side of [-1, 1]) {
    box(g, 7.5, 0.09, 0.09,
      0x69777d, 0, 0.18, side * 0.55);
  }

  return g;
}

function train(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 3.4, 0.4, 1.4,
    0x454c4b, 0, 0.5, 0);

  const boiler = cylinder(g, 0.55, 0.55, 2,
    0x53615a, 0.4, 1.15, 0, 12);

  boiler.rotation.z = Math.PI / 2;

  box(g, 1.15, 1.6, 1.4,
    0x3f544b, -1.1, 1.3, 0);

  box(g, 1.4, 0.15, 1.65,
    0x3e4844, -1.1, 2.15, 0);

  cylinder(g, 0.17, 0.23, 0.7,
    0x444c49, 1, 1.9, 0, 10);

  for (const side of [-1, 1]) {
    for (let i = 0; i < 3; i++) {
      const wheel = cylinder(g, 0.37, 0.37, 0.16,
        0x434743,
        -1.1 + i * 1.05, 0.4, side * 0.73);

      wheel.rotation.x = Math.PI / 2;
    }
  }

  ball(g, 0.18, 0xffd477, 1.48, 1.2, 0);

  return g;
}

function factory(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 4.5, 2.3, 3.4,
    0xb6b4a6, 0, 1.15, 0);

  for (let i = 0; i < 3; i++) {
    const roof = box(g, 1.7, 0.2, 3.8,
      0x879a9c, -1.5 + i * 1.5, 2.65, 0);

    roof.rotation.z = 0.3;
  }

  cylinder(g, 0.35, 0.5, 4.2,
    0xb77960, 1.6, 2.1, -1, 10);

  for (let i = 0; i < 4; i++) {
    windowModel(g, -1.5 + i, 1.5, 1.75, 0.65, 0.65);
  }

  return g;
}

function bus(parent, x, z, modern = false) {
  const g = group(parent, x, 0, z);

  box(g, 4.3, 1.65, 1.6,
    modern ? 0x8eb8b4 : 0xe5d5a6,
    0, 1.1, 0);

  box(g, 4.35, 0.35, 1.65,
    modern ? 0x568c92 : 0x769c85,
    0, 0.7, 0);

  for (const side of [-1, 1]) {
    for (let i = 0; i < 4; i++) {
      box(g, 0.72, 0.65, 0.06,
        0x8cbbc9,
        -1.45 + i * 0.95, 1.55, side * 0.82);
    }

    for (const px of [-1.35, 1.35]) {
      const wheel = cylinder(g, 0.36, 0.36, 0.22,
        0x464d4b, px, 0.4, side * 0.8);

      wheel.rotation.x = Math.PI / 2;
    }
  }

  box(g, 0.08, 0.8, 1.35,
    0x9bc8d3, 2.18, 1.5, 0);

  return g;
}

function television(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 1.5, 0.12, 0.9,
    0xa17a53, 0, 0.8, 0);

  for (const side of [-1, 1]) {
    box(g, 0.12, 0.8, 0.12,
      0x8c6745, side * 0.55, 0.4, 0);
  }

  box(g, 1.35, 1, 0.7,
    0x815b3c, 0, 1.4, 0);

  box(g, 0.92, 0.7, 0.08,
    0x849d96, -0.12, 1.4, 0.39);

  for (const side of [-1, 1]) {
    const antenna = cylinder(g, 0.025, 0.025, 0.65,
      0x999e99, side * 0.15, 2.2, 0);

    antenna.rotation.z = side * 0.5;
  }

  return g;
}

function monument(parent, x, z) {
  const g = group(parent, x, 0, z);

  box(g, 3.4, 0.2, 3.4,
    0xd5d1c2, 0, 0.1, 0);

  box(g, 1.8, 0.35, 1.8,
    0xb7b9ae, 0, 0.35, 0);

  box(g, 0.85, 2.2, 0.85,
    0xc4c7bc, 0, 1.6, 0);

  box(g, 0.62, 0.8, 0.05,
    0x827e70, 0, 1.6, 0.46);

  return g;
}

function solarPanels(parent, x, z) {
  const g = group(parent, x, 0, z);

  for (let i = 0; i < 3; i++) {
    box(g, 0.12, 0.9, 0.12,
      0x939f9f, (i - 1) * 1.2, 0.45, 0);

    const panel = box(g, 1.1, 0.09, 1.6,
      0x416b8f, (i - 1) * 1.2, 1, 0);

    panel.rotation.x = 0.35;
  }

  return g;
}

// 15. 七座島嶼共49個特色景物

function createSight(island, id, x, z) {
  const g = group(island.group, x, 0, z);
  const era = island.index;

  const builders = [
    [
      p => hut(p, 0, 0),
      p => {
        box(p, 2, 0.5, 1.3, 0xa58d6b, 0, 0.25, 0);

        for (let i = 0; i < 5; i++) {
          mesh(p, new THREE.DodecahedronGeometry(0.22),
            0x7b8a84, -0.7 + i * 0.35, 0.65, 0);
        }
      },
      p => pottery(p, 0, 0),
      p => farm(p, 0, 0, "millet"),
      p => boat(p, 0, 0),
      p => {
        cylinder(p, 1.5, 1.5, 0.1,
          0xd6bd8c, 0, 0.05, 0);

        for (let i = 0; i < 6; i++) {
          const a = i / 6 * TAU;

          box(p, 0.7, 0.3, 0.35,
            0x92704b,
            Math.cos(a) * 1.3, 0.15,
            Math.sin(a) * 1.3);
        }
      },
      p => {
        makeTree(p, -1, 0, 1);
        makeTree(p, 1, 0, 0);
        makeTree(p, 0, -1.4, 1);
      }
    ],

    [
      p => castle(p, 0, 0),
      p => dock(p, 0, 0),
      p => {
        crate(p, -0.6, 0);
        crate(p, 0.6, 0);
        crate(p, 0, -0.9);
      },
      p => boat(p, 0, 0, true),
      p => {
        box(p, 4, 1.8, 0.8,
          0xb8684e, 0, 0.9, 0);

        for (let i = 0; i < 5; i++) {
          box(p, 0.45, 0.4, 0.8,
            0xc77959, -1.6 + i * 0.8, 2, 0);
        }
      },
      p => {
        box(p, 1.5, 3.5, 1.5,
          0xb66c50, 0, 1.75, 0);

        box(p, 1.9, 0.25, 1.9,
          0xe0c5a0, 0, 3.6, 0);
      },
      p => farm(p, 0, 0, "cane")
    ],

    [
      p => temple(p, 0, 0),
      p => house(p, 0, 0, {
        wall: 0xe5d3a5, roof: 0x657b5b
      }),
      p => farm(p, 0, 0),
      p => well(p, 0, 0),
      p => {
        const tent = cone(p, 2, 2.5,
          0xc8b17e, 0, 1.25, 0, 4);

        tent.scale.z = 1.3;
      },
      p => market(p, 0, 0),
      p => {
        for (const side of [-1, 1]) {
          box(p, 1.3, 2.7, 1.2,
            0xb37b5a, side * 1.6, 1.35, 0);
        }

        gableRoof(p, 5.2, 2, 3.1, 0x657c5a);
      }
    ],

    [
      p => teaHouse(p, 0, 0),
      p => farm(p, 0, 0, "tea"),
      p => house(p, 0, 0, {
        w: 3.3, h: 3.6,
        wall: 0xc58768, roof: 0x79665c
      }),
      p => temple(p, 0, 0),
      p => dock(p, 0, 0),
      p => {
        crate(p, -0.6, 0);
        crate(p, 0.6, 0);
        crate(p, 0, -0.8);
      },
      p => farm(p, 0, 0)
    ],

    [
      p => station(p, 0, 0),
      p => railway(p, 0, 0),
      p => train(p, 0, 0),
      p => house(p, 0, 0, {
        w: 5, wall: 0xf0dfbd, roof: 0x758582
      }),
      p => factory(p, 0, 0),
      p => {
        house(p, 0, 0, {
          w: 2.8, wall: 0xe5d8bd, roof: 0x6c7d79
        });

        box(p, 0.55, 0.8, 0.45,
          0xbb4e40, 1.8, 0.4, 1.5);
      },
      p => house(p, 0, 0, {
        wall: 0xc4b496, roof: 0x586d69
      })
    ],

    [
      p => grocery(p, 0, 0),
      p => television(p, 0, 0),
      p => {
        house(p, -1.8, 0, {
          w: 3, h: 2,
          wall: 0xd5cba9, roof: 0x879c8d
        });

        house(p, 1.8, 0, {
          w: 3, h: 2,
          wall: 0xe1d4b2, roof: 0x9d7561
        });
      },
      p => monument(p, 0, 0),
      p => factory(p, 0, 0),
      p => bus(p, 0, 0),
      p => house(p, 0, 0, {
        wall: 0xe0d7bc, roof: 0x87949a
      })
    ],

    [
      p => tower(p, 0, 0),
      p => {
        box(p, 3.5, 0.3, 3,
          0xc4d1cc, 0, 0.15, 0);

        box(p, 2.8, 2.2, 0.15,
          0x6b9daa, 0, 1.3, -1.1);

        box(p, 3.8, 0.2, 3.2,
          0xa1c6c9, 0, 2.6, 0);

        for (const side of [-1, 1]) {
          box(p, 0.15, 2.5, 0.15,
            0x849fa4, side * 1.5, 1.25, 1.2);
        }
      },
      p => {
        box(p, 2.2, 1.2, 1.2,
          0xe5e1d3, 0, 0.6, 0);

        box(p, 0.8, 0.06, 0.1,
          0x555f60, 0, 1.23, 0);
      },
      p => solarPanels(p, 0, 0),
      p => {
        pond(p, 0, 0, 1.3);
        bench(p, 0, 2);
        makeTree(p, -2, 0);
        makeTree(p, 2, 0);
      },
      p => modernHall(p, 0, 0),
      p => {
        box(p, 4.5, 2.5, 3,
          0xdedfd0, 0, 1.25, 0);

        for (let i = 0; i < 4; i++) {
          windowModel(p, -1.5 + i, 1.5, 1.55);
        }

        box(p, 4.8, 0.25, 3.3,
          0x9cb7b2, 0, 2.65, 0);
      }
    ]
  ];

  builders[era][id](g);

  const marker = mesh(
    g, new THREE.OctahedronGeometry(0.2),
    0xffdb73, 0, 0.65, 2.5,
    {
      emissive: 0xffbb42,
      emissiveIntensity: 0.7
    }
  );

  const sight = {
    id: era * 7 + id,
    index: id,
    name: eras[era].sights[id][0],
    text: eras[era].sights[id][1],
    model: g,
    marker,
    x,
    z
  };

  island.sights.push(sight);

  island.blocks.push({
    x,
    z,
    w: id === 0 ? 3.4 : 2,
    d: id === 0 ? 2.7 : 1.7
  });

  return sight;
}

// 16. 不同時代的 NPC

function makeHistoricalNPC(index) {
  const colors = [
    0xb68b5c,
    0x8b6050,
    0x678c78,
    0x526f84,
    0x435e72,
    0xb4a27d,
    0x85b5b0
  ];

  const g = makeChibi({
    hair: index === 2 ? "tied" : "short",
    clothes: colors[index],
    bottom: "shorts",
    bag: null
  });

  if (index === 0) {
    box(g, 0.75, 0.08, 0.16,
      0xb38a53, 0, 1.62, 0.35);

    capsule(g, 0.08, 0.55,
      0x92704c, 0.35, 0.75, 0.3);
  }

  if (index === 1) {
    cylinder(g, 0.55, 0.55, 0.08,
      0x694c3b, 0, 1.78, 0);

    cylinder(g, 0.3, 0.38, 0.24,
      0x694c3b, 0, 1.92, 0);
  }

  if (index === 2) {
    box(g, 0.65, 0.3, 0.5,
      0x3f4d47, 0, 1.9, 0);

    box(g, 0.32, 0.42, 0.09,
      0xa37d4c, 0.3, 0.85, 0.35);
  }

  if (index === 3) {
    cylinder(g, 0.34, 0.4, 0.16,
      0x434a49, 0, 1.82, 0);

    box(g, 0.25, 0.3, 0.15,
      0xc6a471, 0.3, 0.8, 0.3);
  }

  if (index === 4) {
    cylinder(g, 0.36, 0.4, 0.18,
      0x344c63, 0, 1.8, 0);

    box(g, 0.65, 0.07, 0.28,
      0x293f51, 0, 1.75, 0.3);

    ball(g, 0.055, 0xf1c46d,
      0, 1.82, 0.39);
  }

  if (index === 5) {
    box(g, 0.36, 0.48, 0.08,
      0xe1d3b2, 0.3, 0.8, 0.35);
  }

  if (index === 6) {
    box(g, 0.28, 0.42, 0.07,
      0x526c7d, 0.3, 0.85, 0.35);

    box(g, 0.12, 0.16, 0.04,
      0xfff4db, 0, 0.95, 0.25);
  }

  return g;
}

// 17. 強化傳送門

function makePortal(island, x, z, direction) {
  const enabled =
    island.index + direction >= 0 &&
    island.index + direction < eras.length;

  if (!enabled) return null;

  const color = direction < 0
    ? 0xff554e
    : 0x37b9ff;

  const g = group(island.group, x, 0, z);

  const base = cylinder(
    g, 1.5, 1.6, 0.12,
    color, 0, 0.06, 0, 32
  );

  base.material.emissive.set(color);
  base.material.emissiveIntensity = 1.1;

  const rings = [];

  for (let i = 0; i < 3; i++) {
    const ring = mesh(
      g,
      new THREE.TorusGeometry(
        1.35 - i * 0.22, 0.045, 8, 48
      ),
      color,
      0, 0.15 + i * 0.12, 0,
      {
        emissive: color,
        emissiveIntensity: 1.8
      }
    );

    ring.rotation.x = Math.PI / 2;
    rings.push(ring);
  }

  const beam = mesh(
    g,
    new THREE.CylinderGeometry(1.05, 1.45, 4.5, 32),
    color,
    0, 2.25, 0,
    {
      transparent: true,
      opacity: 0.13,
      emissive: color,
      emissiveIntensity: 0.7,
      depthWrite: false
    }
  );

  beam.castShadow = false;
  beam.receiveShadow = false;

  const particles = [];

  for (let i = 0; i < 16; i++) {
    const a = random(0, TAU);

    const particle = mesh(
      g, new THREE.OctahedronGeometry(0.07),
      color,
      Math.cos(a) * 1.2,
      random(0.3, 4),
      Math.sin(a) * 1.2,
      {
        emissive: color,
        emissiveIntensity: 1.5
      }
    );

    particle.castShadow = false;
    particles.push(particle);
  }

  const portal = {
    model: g,
    x,
    z,
    direction,
    rings,
    particles,
    color
  };

  island.portals.push(portal);

  return portal;
}

// 18. 題目地點

function makeQuizPoint(island, x, z) {
  const g = group(island.group, x, 0, z);

  const color = rewarded.has(island.index)
    ? 0x82cf7a
    : 0xffd36b;

  const base = cylinder(
    g, 1.1, 1.2, 0.1,
    color, 0, 0.05, 0, 24
  );

  base.material.emissive.set(color);
  base.material.emissiveIntensity = 0.5;

  const crystal = mesh(
    g, new THREE.OctahedronGeometry(0.38),
    color, 0, 1.1, 0,
    {
      emissive: color,
      emissiveIntensity: 0.65
    }
  );

  island.quiz = { x, z, model: g, crystal };

  return g;
}

// 19. 蝴蝶與螢火蟲

function makeButterfly(parent, x, z) {
  const g = group(parent, x, random(0.6, 1.8), z);

  const wings = [];

  const color = [
    0xf4c475, 0xe7a8c6,
    0xb9b5ef, 0x8cd7d1
  ][Math.floor(random(0, 4))];

  for (const side of [-1, 1]) {
    const pivot = group(g);

    ball(pivot, 0.15, color,
      side * 0.13, 0, 0, 1.2, 0.12, 0.85);

    wings.push(pivot);
  }

  g.userData.wings = wings;
  g.userData.origin = g.position.clone();
  g.userData.phase = random(0, TAU);

  return g;
}

function makeFirefly(parent, x, z) {
  const g = group(parent, x, random(0.5, 2.1), z);

  const light = mesh(
    g, new THREE.SphereGeometry(0.065, 8, 6),
    0xffe58a, 0, 0, 0,
    {
      emissive: 0xffd76c,
      emissiveIntensity: 2
    }
  );

  light.castShadow = false;

  g.userData.light = light;
  g.userData.origin = g.position.clone();
  g.userData.phase = random(0, TAU);

  return g;
}

// 20. 碰撞與可行走區域

function canWalk(island, x, z) {
  if (!insideIsland(x, z, island.index, 1.2)) {
    return false;
  }

  for (const b of island.blocks) {
    if (
      Math.abs(x - b.x) < b.w + 0.35 &&
      Math.abs(z - b.z) < b.d + 0.35
    ) {
      return false;
    }
  }

  return true;
}

function randomWalkPoint(island) {
  for (let i = 0; i < 150; i++) {
    const x = random(-17, 17);
    const z = random(-17, 17);

    if (
      canWalk(island, x, z) &&
      Math.hypot(x, z) > 3
    ) {
      return new THREE.Vector3(x, 0, z);
    }
  }

  return new THREE.Vector3(0, 0, 5);
}

function tryMove(island, model, dx, dz) {
  let moved = false;

  if (
    Math.abs(dx) > 0.0001 &&
    canWalk(
      island,
      model.position.x + dx,
      model.position.z
    )
  ) {
    model.position.x += dx;
    moved = true;
  }

  if (
    Math.abs(dz) > 0.0001 &&
    canWalk(
      island,
      model.position.x,
      model.position.z + dz
    )
  ) {
    model.position.z += dz;
    moved = true;
  }

  model.position.y = terrainHeight(
    model.position.x,
    model.position.z
  );

  return moved;
}

// 21. 野生貓咪

const wildColors = [
  0xe1b47b,
  0xf4eee0,
  0x8c9293,
  0xc88f56,
  0x575b60,
  0xd4c5b0
];

function createCats(island) {
  for (let i = 0; i < 3; i++) {
    const id = island.index * 3 + i;

    if (captured.has(id)) continue;

    const model = makeCat(
      wildColors[(island.index + i) % wildColors.length]
    );

    model.position.copy(randomWalkPoint(island));

    island.group.add(model);

    island.cats.push({
      id,
      model,
      target: randomWalkPoint(island),
      wait: random(0, 3)
    });
  }
}

function captureCat(cat) {
  if (captured.has(cat.id)) return;

  captured.add(cat.id);
  points++;

  const island = islands[currentIsland];

  island.cats = island.cats.filter(c => c !== cat);

  dispose(cat.model);

  toast("找到一隻貓咪！＋1點");

  updateHUD();
  saveGame();
}

// 22. 建立七座島嶼

function createIsland(index) {
  const pos = islandPositions[index];

  const g = group(scene, pos[0], pos[1], pos[2]);

  const island = {
    index,
    group: g,
    blocks: [],
    cats: [],
    sights: [],
    portals: [],
    butterflies: [],
    fireflies: [],
    waterfalls: [],
    lamps: [],
    shop: null,
    npc: null,
    quiz: null
  };

  makeTerrain(island);

  const palette = islandPalettes[index];

  // 商店位於後方，中央為寬敞廣場

  island.shop = shopBuilding(island, 0, -9);

  island.blocks.push({
    x: 0, z: -9, w: 3.7, d: 3.3
  });

  widePath(g, 0, -5.4, 0, 13,
    3.5, palette.path);

  widePath(g, -13, 0, 13, 0,
    3.2, palette.path);

  cylinder(g, 4.4, 4.4, 0.06,
    palette.path, 0, 0.03, 0, 32);

  // 不同歷史景物分散在道路外側

  const sightPositions = [
    [-9, -9],
    [9, -9],
    [-9, 6],
    [9, 6],
    [-12, 11],
    [12, 11],
    [0, 15]
  ];

  sightPositions.forEach((p, i) => {
    createSight(island, i, p[0], p[1]);
  });

  // 景觀區域

  if (index === 0 || index === 1 || index === 4) {
    pond(g, -13, -4, 2);

    woodenBridge(g, -13, -4, 4.5);

    island.blocks.push({
      x: -13, z: -4, w: 2.1, d: 2.1
    });
  }

  // 樹木集中在外圍

  const treeCount = [22, 10, 15, 12, 18, 10, 14][index];

  for (let i = 0; i < treeCount; i++) {
    const a = i / treeCount * TAU + index * 0.35;
    const r = random(17, 18.5);

    const x = Math.cos(a) * r;
    const z = Math.sin(a) * r;

    if (!canWalk(island, x, z)) continue;

    if (Math.abs(z) < 2.5) continue;

    makeTree(
      g, x, z,
      index === 4 && i % 3 === 0
        ? 2
        : index === 0 && i % 2 === 0
          ? 1 : 0
    );

    island.blocks.push({
      x, z, w: 0.5, d: 0.5
    });
  }

  for (let i = 0; i < 55; i++) {
    const x = random(-18, 18);
    const z = random(-18, 18);

    if (!canWalk(island, x, z)) continue;

    if (Math.abs(x) < 2 || Math.abs(z) < 2) {
      continue;
    }

    grassClump(g, x, z, palette.dark);

    if (i % 4 === 0) {
      flower(
        g, x + 0.3, z,
        [0xffe4a0, 0xf5b6c5, 0xfaf4dc][i % 3]
      );
    }
  }

  // 不同時代使用不同照明設施

  for (const x of [-3.3, 3.3]) {
    for (const z of [-4, 4, 10]) {
      if (index >= 4) {
        island.lamps.push(lamp(g, x, z));
      } else {
        const post = group(g, x, 0, z);

        cylinder(post, 0.08, 0.12, 1.4,
          0x99714b, 0, 0.7, 0, 6);

        const light = ball(post, 0.2,
          0xffd68c, 0, 1.5, 0);

        light.material.emissive.set(0xffb95e);
        island.lamps.push(light);
      }
    }
  }

  makePortal(island, -14, 0, -1);
  makePortal(island, 14, 0, 1);

  makeQuizPoint(island, 0, 8);

  island.npc = makeHistoricalNPC(index);
  island.npc.position.set(4, 0, 6);
  g.add(island.npc);

  island.npc.userData.origin =
    island.npc.position.clone();

  createCats(island);

  for (let i = 0; i < 8; i++) {
    const p = randomWalkPoint(island);

    island.butterflies.push(
      makeButterfly(g, p.x, p.z)
    );

    island.fireflies.push(
      makeFirefly(g, p.x, p.z)
    );
  }

  return island;
}
// 23. 玩家建立與遊戲操作

function rebuildPlayer() {
  const island = islands[currentIsland];

  const position = player
    ? player.position.clone()
    : new THREE.Vector3(0, 0, -4.5);

  const rotation = player ? player.rotation.y : 0;

  if (player) dispose(player);
  if (pet) dispose(pet);

  player = makeChibi(profile);
  player.position.copy(position);
  player.rotation.y = rotation;

  island.group.add(player);

  pet = null;

  if (profile.pet !== null) {
    pet = makeCat(profile.pet, true);
    pet.position.copy(position);
    pet.position.x += 1.2;
    island.group.add(pet);
  }
}

function enterIsland(index, cinematic = true) {
  if (index < 0 || index >= eras.length) return;

  currentIsland = index;
  visited.add(index);

  const island = islands[index];

  if (player) island.group.add(player);
  if (pet) island.group.add(pet);

  rebuildPlayer();

  player.position.set(0, 0, -4.5);
  player.rotation.y = 0;

  if (pet) pet.position.set(1.2, 0, -4);

  target = null;
  overview = false;
  portalCooldown = 2;
  quizInside = false;

  cameraFocus.copy(
    player.getWorldPosition(new THREE.Vector3())
  );

  if (cinematic) {
    transition = {
      elapsed: 0,
      duration: 4.5
    };
  }

  updateHUD();
  saveGame();
}

function movePlayer(dt, t) {
  if (!started || activeModal || transition || overview) {
    walkAnimation(player, t, false);
    return;
  }

  const island = islands[currentIsland];

  let x = 0;
  let z = 0;

  if (keys.has("w") || keys.has("arrowup")) z--;
  if (keys.has("s") || keys.has("arrowdown")) z++;
  if (keys.has("a") || keys.has("arrowleft")) x--;
  if (keys.has("d") || keys.has("arrowright")) x++;

  let moving = false;

  if (x || z) {
    target = null;

    const length = Math.hypot(x, z);

    x /= length;
    z /= length;

    const angle = rad(cameraYaw);

    const dx = x * Math.cos(angle)
      + z * Math.sin(angle);

    const dz = -x * Math.sin(angle)
      + z * Math.cos(angle);

    moving = tryMove(
      island, player,
      dx * SPEED * dt,
      dz * SPEED * dt
    );

    player.rotation.y = Math.atan2(dx, dz);
  } else if (target) {
    const dx = target.x - player.position.x;
    const dz = target.z - player.position.z;
    const distance = Math.hypot(dx, dz);

    if (distance < 0.15) {
      target = null;
    } else {
      const step = Math.min(SPEED * dt, distance);

      moving = tryMove(
        island, player,
        dx / distance * step,
        dz / distance * step
      );

      player.rotation.y = Math.atan2(dx, dz);

      if (!moving) target = null;
    }
  }

  walkAnimation(player, t, moving);

  if (pet) {
    const dx = player.position.x - pet.position.x;
    const dz = player.position.z - pet.position.z;
    const distance = Math.hypot(dx, dz);

    let petMoving = false;

    if (distance > 1.5) {
      const step = Math.min(distance - 1.2, dt * 5.5);

      petMoving = tryMove(
        island, pet,
        dx / distance * step,
        dz / distance * step
      );

      pet.rotation.y = Math.atan2(dx, dz);
    }

    animateCat(pet, t, petMoving);
  }
}

// 24. 鍵盤與滑鼠

const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();

let dragging = false;
let pointerStart = null;
let lastPointerX = 0;
let pointerMoved = false;

window.addEventListener("keydown", e => {
  if (
    ["INPUT", "SELECT", "TEXTAREA"].includes(
      document.activeElement?.tagName
    )
  ) return;

  const key = e.key.toLowerCase();

  keys.add(key);

  if (
    ["arrowup", "arrowdown", "arrowleft", "arrowright"]
      .includes(key)
  ) {
    e.preventDefault();
  }

  if (key === "e" && !e.repeat) {
    interact();
  }

  if (key === "escape" && activeModal) {
    closeModal(activeModal);
  }
});

window.addEventListener("keyup", e => {
  keys.delete(e.key.toLowerCase());
});

window.addEventListener("blur", () => {
  keys.clear();
});

renderer.domElement.addEventListener("pointerdown", e => {
  if (e.button !== 0) return;

  dragging = true;
  pointerMoved = false;

  pointerStart = {
    x: e.clientX,
    y: e.clientY
  };

  lastPointerX = e.clientX;
});

window.addEventListener("pointermove", e => {
  if (!started || activeModal || transition) return;

  if (dragging) {
    const dx = e.clientX - lastPointerX;

    if (
      pointerStart &&
      Math.hypot(
        e.clientX - pointerStart.x,
        e.clientY - pointerStart.y
      ) > 5
    ) {
      pointerMoved = true;
    }

    cameraYaw -= dx * 0.35;
    lastPointerX = e.clientX;
  } else {
    cameraAngle = lerp(
      50, 20,
      clamp(e.clientY / innerHeight, 0, 1)
    );
  }
});

window.addEventListener("pointerup", e => {
  if (!dragging) return;

  dragging = false;

  if (
    pointerMoved || !started ||
    activeModal || transition || overview
  ) return;

  const rect = renderer.domElement.getBoundingClientRect();

  mouse.x =
    (e.clientX - rect.left) / rect.width * 2 - 1;

  mouse.y =
    -(e.clientY - rect.top) / rect.height * 2 + 1;

  raycaster.setFromCamera(mouse, camera);

  const island = islands[currentIsland];

  const interactive = [];

  island.cats.forEach(cat => {
    interactive.push({
      model: cat.model,
      action: () => {
        if (distanceTo(cat.model.position) < 3) {
          captureCat(cat);
        } else {
          target = cat.model.position.clone();
        }
      }
    });
  });

  interactive.push({
    model: island.npc,
    action: () => {
      if (distanceTo(island.npc.position) < 4) {
        showNPC();
      } else {
        target = island.npc.position.clone();
      }
    }
  });

  for (const item of interactive) {
    if (
      raycaster.intersectObject(item.model, true).length
    ) {
      item.action();
      return;
    }
  }

  const plane = new THREE.Plane(
    new THREE.Vector3(0, 1, 0), 0
  );

  const hit = new THREE.Vector3();

  if (raycaster.ray.intersectPlane(plane, hit)) {
    island.group.worldToLocal(hit);

    if (canWalk(island, hit.x, hit.z)) {
      target = hit;
    }
  }
});

renderer.domElement.addEventListener("wheel", e => {
  e.preventDefault();

  viewSize = clamp(
    viewSize + e.deltaY * 0.025,
    10, 75
  );
}, { passive: false });

window.addEventListener("resize", () => {
  renderer.setSize(innerWidth, innerHeight);

  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();

  resizePreviews();
});

// 25. 攝影機與進場動畫

function updateCamera(dt) {
  if (!player) return;

  const position = player.getWorldPosition(
    new THREE.Vector3()
  );

  if (overview) {
    camera.position.lerp(
      new THREE.Vector3(80, 160, 130),
      1 - Math.exp(-dt * 3)
    );

    cameraFocus.lerp(
      new THREE.Vector3(0, 0, -20),
      1 - Math.exp(-dt * 3)
    );

    camera.lookAt(cameraFocus);
    return;
  }

  if (transition) {
    transition.elapsed += dt;

    const time = transition.elapsed;

    const blend = smooth(
      clamp((time - 2.6) / 1.9, 0, 1)
    );

    const near = new THREE.Vector3(
      position.x,
      position.y + 2.9,
      position.z + 9
    );

    const yaw = rad(cameraYaw);
    const angle = rad(cameraAngle);

    const far = new THREE.Vector3(
      position.x +
        Math.sin(yaw) * Math.cos(angle) * viewSize,
      position.y + Math.sin(angle) * viewSize,
      position.z +
        Math.cos(yaw) * Math.cos(angle) * viewSize
    );

    camera.position.copy(near.lerp(far, blend));

    cameraFocus.set(
      position.x,
      position.y + lerp(1.5, 0.6, blend),
      position.z - lerp(1.6, 0, blend)
    );

    camera.lookAt(cameraFocus);

    if (time >= transition.duration) {
      transition = null;
    }

    return;
  }

  const yaw = rad(cameraYaw);
  const angle = rad(cameraAngle);

  const desired = new THREE.Vector3(
    position.x +
      Math.sin(yaw) * Math.cos(angle) * viewSize,
    position.y + Math.sin(angle) * viewSize,
    position.z +
      Math.cos(yaw) * Math.cos(angle) * viewSize
  );

  const speed = 1 - Math.exp(-dt * 6);

  camera.position.lerp(desired, speed);

  position.y += 0.6;

  cameraFocus.lerp(position, speed);
  camera.lookAt(cameraFocus);
}

// 26. 日夜循環

const skyColors = [
  new THREE.Color(0x172a4b),
  new THREE.Color(0xf2b5a0),
  new THREE.Color(0xa6dceb),
  new THREE.Color(0xe9b395),
  new THREE.Color(0x172a4b)
];

let isNight = false;

function updateTime(dt) {
  if (started && automaticTime) {
    gameTime =
      (gameTime + dt * 1440 / DAY_SECONDS) % 1440;
  }

  const hour = gameTime / 60;

  isNight = hour < 5 || hour >= 19;

  let sky;
  let phase;
  let light;

  if (hour < 5) {
    sky = skyColors[0].clone();
    phase = "夜晚";
    light = 0.08;
  } else if (hour < 7) {
    const t = (hour - 5) / 2;

    sky = skyColors[1].clone().lerp(
      skyColors[2], t
    );

    phase = "黎明";
    light = lerp(0.5, 2.1, t);
  } else if (hour < 17) {
    sky = skyColors[2].clone();
    phase = "白天";
    light = 2.1;
  } else if (hour < 19) {
    const t = (hour - 17) / 2;

    sky = skyColors[3].clone().lerp(
      skyColors[4], t
    );

    phase = "黃昏";
    light = lerp(1.5, 0.08, t);
  } else {
    sky = skyColors[4].clone();
    phase = "夜晚";
    light = 0.08;
  }

  scene.background.lerp(sky, 0.035);
  scene.fog.color.copy(scene.background);

  sun.intensity = lerp(sun.intensity, light, 0.04);

  hemi.intensity = lerp(
    hemi.intensity,
    isNight ? 0.65 : 1.5,
    0.035
  );

  sun.color.set(isNight ? 0xa5c5ff : 0xffe4b8);

  waterMaterial.color.lerp(
    new THREE.Color(
      isNight ? 0x254e73 : 0x48b9d0
    ),
    0.035
  );

  for (const island of islands) {
    for (const b of island.butterflies) {
      b.visible = !isNight;
    }

    for (const f of island.fireflies) {
      f.visible = isNight;
    }

    for (const l of island.lamps) {
      l.material.emissiveIntensity =
        isNight ? 2.2 : 0.15;
    }
  }

  const h = String(Math.floor(hour)).padStart(2, "0");

  const m = String(
    Math.floor(gameTime % 60)
  ).padStart(2, "0");

  $("clockTime").textContent = `${h}:${m} ▾`;
  $("clockPhase").textContent = phase;
  $("timeSlider").value = Math.floor(gameTime);
}

// 27. 島嶼動態效果

function animateIsland(island, dt, t) {
  for (const p of island.portals) {
    p.rings.forEach((ring, i) => {
      const s = 1 + Math.sin(t * 2 + i) * 0.08;

      ring.scale.setScalar(s);
      ring.rotation.z += dt * 0.3;
    });

    p.particles.forEach((particle, i) => {
      particle.position.y += dt * 0.8;

      if (particle.position.y > 4.5) {
        particle.position.y = 0.2;
      }

      const a = t * 0.7 + i * TAU / 16;

      particle.position.x = Math.cos(a) * 1.2;
      particle.position.z = Math.sin(a) * 1.2;

      particle.rotation.y += dt;
    });
  }

  island.quiz.crystal.position.y =
    1.15 + Math.sin(t * 2) * 0.15;

  island.quiz.crystal.rotation.y += dt;

  island.sights.forEach(s => {
    s.marker.position.y =
      0.65 + Math.sin(t * 2 + s.id) * 0.1;

    s.marker.rotation.y += dt;

    s.marker.visible = !discovered.has(s.id);
  });

  for (const drop of island.waterfalls) {
    drop.position.y -= dt * 4;

    if (drop.position.y < -11.5) {
      drop.position.y = 0;
    }
  }

  for (const b of island.butterflies) {
    if (!b.visible) continue;

    const o = b.userData.origin;
    const p = b.userData.phase;

    b.position.set(
      o.x + Math.sin(t * 0.7 + p) * 1.3,
      o.y + Math.sin(t * 1.8 + p) * 0.3,
      o.z + Math.cos(t * 0.6 + p) * 1.3
    );

    b.userData.wings.forEach((w, i) => {
      w.rotation.z =
        Math.sin(t * 15) * 0.9 * (i ? 1 : -1);
    });
  }

  for (const f of island.fireflies) {
    if (!f.visible) continue;

    const o = f.userData.origin;
    const p = f.userData.phase;

    f.position.set(
      o.x + Math.sin(t * 0.8 + p) * 1.4,
      o.y + Math.sin(t * 1.1 + p) * 0.4,
      o.z + Math.cos(t * 0.7 + p) * 1.4
    );

    f.userData.light.material.emissiveIntensity =
      1 + Math.sin(t * 2 + p) * 0.8;
  }

  if (island.index !== currentIsland) return;

  // NPC 在原本位置附近散步

  const npc = island.npc;
  const origin = npc.userData.origin;

  const nx = origin.x + Math.sin(t * 0.35) * 1.2;
  const nz = origin.z + Math.cos(t * 0.35) * 1.2;

  if (canWalk(island, nx, nz)) {
    const dx = nx - npc.position.x;
    const dz = nz - npc.position.z;

    npc.position.x = nx;
    npc.position.z = nz;

    npc.rotation.y = Math.atan2(dx, dz);

    walkAnimation(npc, t, true);
  }

  // 野生貓咪隨機散步

  for (const cat of island.cats) {
    cat.wait -= dt;

    let moving = false;

    if (cat.wait <= 0) {
      const dx = cat.target.x - cat.model.position.x;
      const dz = cat.target.z - cat.model.position.z;

      const distance = Math.hypot(dx, dz);

      if (distance < 0.3) {
        cat.target = randomWalkPoint(island);
        cat.wait = random(1, 4);
      } else {
        moving = tryMove(
          island, cat.model,
          dx / distance * dt * 1.25,
          dz / distance * dt * 1.25
        );

        cat.model.rotation.y = Math.atan2(dx, dz);

        if (!moving) {
          cat.target = randomWalkPoint(island);
        }
      }
    }

    animateCat(cat.model, t, moving);
  }
}

// 28. 地點與互動判斷

function distanceTo(position) {
  if (!player) return Infinity;

  return Math.hypot(
    player.position.x - position.x,
    player.position.z - position.z
  );
}

function updateInteractions(dt) {
  if (!started || activeModal || transition || overview) {
    $("nearby").style.display = "none";
    return;
  }

  const island = islands[currentIsland];

  portalCooldown = Math.max(0, portalCooldown - dt);

  nearAction = null;

  let bestDistance = Infinity;

  function offer(distance, limit, label, action) {
    if (distance < limit && distance < bestDistance) {
      bestDistance = distance;
      nearAction = { label, action };
    }
  }

  for (const cat of island.cats) {
    offer(
      distanceTo(cat.model.position),
      2.3,
      "捕捉貓咪",
      () => captureCat(cat)
    );
  }

  offer(
    distanceTo(island.npc.position),
    3.2,
    `與${eras[currentIsland].npc}交談`,
    showNPC
  );

  offer(
    distanceTo({ x: 0, z: -4.5 }),
    2.4,
    `進入${eras[currentIsland].shop}`,
    () => openWardrobe("shop")
  );

  for (const sight of island.sights) {
    offer(
      distanceTo({
        x: sight.x,
        z: sight.z + 2.7
      }),
      3.5,
      `認識${sight.name}`,
      () => showSight(sight)
    );
  }

  const quizDistance = distanceTo(island.quiz);

  if (quizDistance < 1.1 && !quizInside) {
    quizInside = true;
    showQuiz();
    return;
  }

  if (quizDistance > 1.8) {
    quizInside = false;
  }

  offer(
    quizDistance, 2.5,
    "歷史小考驗",
    showQuiz
  );

  for (const portal of island.portals) {
    const distance = distanceTo(portal);

    offer(
      distance, 2.8,
      portal.direction < 0
        ? "Past・前往過去"
        : "Future・前往未來",
      () => travel(portal.direction)
    );

    if (distance < 0.9 && portalCooldown <= 0) {
      travel(portal.direction);
      return;
    }
  }

  $("nearby").style.display = nearAction
    ? "block"
    : "none";

  if (nearAction) {
    $("nearby").textContent =
      `按 E・${nearAction.label}`;
  }
}

function interact() {
  if (
    !started || activeModal ||
    transition || !nearAction
  ) return;

  nearAction.action();
}

function travel(direction) {
  if (transition || portalCooldown > 0) return;

  const next = currentIsland + direction;

  if (next < 0 || next >= eras.length) return;

  flashScreen();

  enterIsland(next, true);
}

function flashScreen() {
  const el = $("flash");

  el.style.pointerEvents = "none";
  el.style.transition = "none";
  el.style.opacity = "1";

  requestAnimationFrame(() => {
    requestAnimationFrame(() => {
      el.style.transition = "opacity 0.8s";
      el.style.opacity = "0";
    });
  });
}

// 29. 視窗管理

function openModal(id) {
  if (activeModal) {
    $(activeModal).style.display = "none";
  }

  activeModal = id;

  $(id).style.display = "flex";

  keys.clear();
  target = null;

  $("nearby").style.display = "none";
}

function closeModal(id) {
  $(id).style.display = "none";

  if (activeModal === id) {
    activeModal = null;
  }

  quizToken++;
}

document.querySelectorAll("[data-close]").forEach(btn => {
  btn.onclick = () => closeModal(btn.dataset.close);
});

function toast(message) {
  clearTimeout(toastTimer);

  $("toast").textContent = message;
  $("toast").style.opacity = "1";

  toastTimer = setTimeout(() => {
    $("toast").style.opacity = "0";
  }, 2200);
}

// 30. 歷史 NPC 與圖鑑

function showNPC() {
  const era = eras[currentIsland];

  $("npcTitle").textContent = era.npc;
  $("npcText").textContent = era.hint;

  openModal("npcModal");
}

function showSight(sight) {
  const fresh = !discovered.has(sight.id);

  discovered.add(sight.id);

  $("sightTitle").textContent = sight.name;
  $("sightText").textContent = sight.text;

  openModal("sightModal");

  if (fresh) toast("已收集新的歷史圖鑑！");

  updateHUD();
  saveGame();
}

// 31. 歷史題目與答題回饋

function showQuiz() {
  const index = currentIsland;
  const era = eras[index];

  const token = ++quizToken;

  $("quizContent").innerHTML = `
    <p>${era.name}・${era.year}</p>
    <h3>${era.question}</h3>
    <div id="quizAnswers">
      ${era.options.map((option, i) => `
        <button class="answer" data-answer="${i}">
          ${String.fromCharCode(65 + i)}.
          ${option}
        </button>
      `).join("")}
    </div>
    <div id="quizResult"></div>
    <p>作答紀錄：${quizStatus[index]}</p>
    <button id="saveQuestion">
      ${savedQuestions.has(index)
        ? "取消收藏"
        : "收藏這道題目"}
    </button>
  `;

  openModal("quizModal");

  $("saveQuestion").onclick = () => {
    if (savedQuestions.has(index)) {
      savedQuestions.delete(index);
    } else {
      savedQuestions.add(index);
    }

    $("saveQuestion").textContent =
      savedQuestions.has(index)
        ? "取消收藏"
        : "收藏這道題目";

    saveGame();
  };

  let answered = false;

  document.querySelectorAll("[data-answer]")
    .forEach(btn => {
      btn.onclick = () => {
        if (answered) return;

        answered = true;

        const selected = Number(btn.dataset.answer);
        const correct = selected === era.answer;

        document.querySelectorAll("[data-answer]")
          .forEach(b => {
            b.disabled = true;

            if (Number(b.dataset.answer) === era.answer) {
              b.classList.add("correct");
              b.style.background = "#bce6b3";
            }
          });

        if (correct) {
          quizStatus[index] = "答對";
          wrongQuestions.delete(index);

          const fresh = !rewarded.has(index);

          if (fresh) {
            rewarded.add(index);
            points += 3;
          }

          createConfetti();

          $("quizResult").innerHTML = `
            <div class="note correct">
              答對了！${fresh ? "獲得3點貓咪點數" : "已領取過獎勵"}
            </div>
          `;

          setTimeout(() => {
            if (
              token !== quizToken ||
              activeModal !== "quizModal"
            ) return;

            $("quizResult").innerHTML += `
              <div class="note">
                <strong>解析</strong>
                <p>${era.explanation}</p>
              </div>
            `;
          }, 3000);

          const crystal = islands[index].quiz.crystal;

          crystal.material.color.set(0x82cf7a);
          crystal.material.emissive.set(0x82cf7a);
        } else {
          quizStatus[index] = "答錯";
          wrongQuestions.add(index);

          btn.classList.add("wrong");
          btn.style.background = "#efb6b6";

          $("quizModal").animate([
            { transform: "translateX(0)" },
            { transform: "translateX(-12px)" },
            { transform: "translateX(12px)" },
            { transform: "translateX(-8px)" },
            { transform: "translateX(8px)" },
            { transform: "translateX(0)" }
          ], {
            duration: 420
          });

          $("quizResult").innerHTML = `
            <div class="note wrong">
              正確答案：${era.options[era.answer]}
            </div>
            <div class="note">
              ${era.explanation}
            </div>
          `;
        }

        updateHUD();
        saveGame();
      };
    });
}

function createConfetti() {
  const colors = [
    "#f2a5b7",
    "#83c8e5",
    "#f6d377",
    "#9bd58d",
    "#b8a8e9"
  ];

  for (let i = 0; i < 130; i++) {
    confetti.push({
      x: random(innerWidth * 0.2, innerWidth * 0.8),
      y: random(-200, -10),
      vx: random(-3, 3),
      vy: random(2, 7),
      angle: random(0, TAU),
      spin: random(-0.15, 0.15),
      color: colors[i % colors.length],
      life: 3
    });
  }
}

// 32. 角色預覽視窗

const previews = {};

function makePreview(id) {
  const element = $(id);

  const previewScene = new THREE.Scene();

  previewScene.background =
    new THREE.Color(0xf1e9d8);

  const previewCamera = new THREE.PerspectiveCamera(
    35, 1, 0.1, 100
  );

  previewCamera.position.set(0, 1.5, 5);
  previewCamera.lookAt(0, 0.9, 0);

  const previewRenderer = new THREE.WebGLRenderer({
    antialias: true,
    alpha: false
  });

  previewRenderer.setPixelRatio(
    Math.min(devicePixelRatio, 1.5)
  );

  element.appendChild(previewRenderer.domElement);

  previewScene.add(
    new THREE.HemisphereLight(
      0xfff7e5, 0x8fa6b8, 2
    )
  );

  const light = new THREE.DirectionalLight(
    0xffebcb, 2
  );

  light.position.set(3, 5, 4);

  previewScene.add(light);

  cylinder(
    previewScene,
    1.1, 1.2, 0.15,
    0xc3d4af, 0, -0.08, 0, 32
  );

  const data = {
    scene: previewScene,
    camera: previewCamera,
    renderer: previewRenderer,
    model: null,
    pet: null,
    rotation: 0
  };

  let held = false;
  let previousX = 0;

  previewRenderer.domElement.addEventListener(
    "pointerdown", e => {
      held = true;
      previousX = e.clientX;

      previewRenderer.domElement.setPointerCapture(
        e.pointerId
      );
    }
  );

  previewRenderer.domElement.addEventListener(
    "pointermove", e => {
      if (!held) return;

      data.rotation += (e.clientX - previousX) * 0.015;

      previousX = e.clientX;
    }
  );

  previewRenderer.domElement.addEventListener(
    "pointerup", () => held = false
  );

  previewRenderer.domElement.addEventListener(
    "pointercancel", () => held = false
  );

  previews[id] = data;

  resizePreviews();

  return data;
}

function resizePreviews() {
  for (const [id, p] of Object.entries(previews)) {
    const el = $(id);

    const w = Math.max(160, el.clientWidth);
    const h = Math.max(180, el.clientHeight);

    p.renderer.setSize(w, h);

    p.camera.aspect = w / h;
    p.camera.updateProjectionMatrix();
  }
}

function updatePreview(id, data) {
  const p = previews[id] || makePreview(id);

  if (p.model) dispose(p.model);
  if (p.pet) dispose(p.pet);

  p.model = makeChibi(data);
  p.scene.add(p.model);

  p.pet = null;

  if (data.pet !== null) {
    p.pet = makeCat(data.pet, true);
    p.pet.position.set(0.85, 0, 0.2);
    p.scene.add(p.pet);
  }

  resizePreviews();
}

function renderPreviews() {
  for (const [id, p] of Object.entries(previews)) {
    if (!$(id).getClientRects().length) continue;

    if (p.model) {
      p.model.rotation.y = p.rotation;
    }

    if (p.pet) {
      p.pet.rotation.y = p.rotation;
    }

    p.renderer.render(p.scene, p.camera);
  }
}

// 33. 商店與背包

const categoryNames = {
  hair: "髮型",
  clothes: "衣服",
  bag: "背包",
  pet: "寵物"
};

const defaultItems = [
  {
    id: "short",
    type: "hair",
    name: "初始短髮",
    value: "short",
    free: true
  },
  {
    id: "long",
    type: "hair",
    name: "初始長髮",
    value: "long",
    free: true
  },
  {
    id: "white",
    type: "clothes",
    name: "白色上衣",
    value: COLORS.white,
    free: true
  },
  {
    id: "noBag",
    type: "bag",
    name: "不使用背包",
    value: null,
    free: true
  },
  {
    id: "noPet",
    type: "pet",
    name: "不攜帶寵物",
    value: null,
    free: true
  }
];

function openWardrobe(mode) {
  wardrobeMode = mode;
  selectedCategory = "hair";
  selectedItem = null;

  $("wardrobeTitle").textContent =
    mode === "shop"
      ? eras[currentIsland].shop
      : "旅行者背包";

  openModal("wardrobeModal");

  renderWardrobe();
  updatePreview("wardrobePreview", profile);
}

function renderWardrobe() {
  $("wardrobePoints").textContent =
    `🐾 貓咪點數：${points}`;

  document.querySelectorAll("[data-tab]").forEach(b => {
    b.style.opacity =
      b.dataset.tab === selectedCategory ? "1" : "0.6";
  });

  let items;

  if (wardrobeMode === "shop") {
    items = products.filter(p =>
      p.island === currentIsland &&
      p.type === selectedCategory
    );
  } else {
    items = [
      ...defaultItems,
      ...products.filter(p => owned.has(p.id))
    ].filter(p => p.type === selectedCategory);
  }

  $("itemList").innerHTML = "";

  if (!items.length) {
    $("itemList").textContent =
      "這個分類目前沒有商品。";
  }

  for (const item of items) {
    const btn = document.createElement("button");

    btn.style.display = "block";
    btn.style.width = "100%";
    btn.style.marginBottom = "8px";

    const purchased = item.free || owned.has(item.id);

    btn.textContent = item.name +
      (purchased ? "・已擁有" : `・${PRICE}點`);

    btn.onclick = () => {
      selectedItem = item;

      $("selectedName").textContent = item.name;

      const preview = {
        ...profile,
        [item.type]: item.value
      };

      updatePreview("wardrobePreview", preview);

      $("equipBtn").disabled = false;

      $("equipBtn").textContent =
        purchased ? "穿戴" : `兌換・${PRICE}點`;
    };

    $("itemList").appendChild(btn);
  }

  $("selectedName").textContent =
    "請選擇想試穿的造型";

  $("equipBtn").disabled = true;
}

document.querySelectorAll("[data-tab]").forEach(btn => {
  btn.onclick = () => {
    selectedCategory = btn.dataset.tab;
    selectedItem = null;

    renderWardrobe();
    updatePreview("wardrobePreview", profile);
  };
});

$("equipBtn").onclick = () => {
  if (!selectedItem) return;

  const item = selectedItem;

  if (!item.free && !owned.has(item.id)) {
    if (points < PRICE) {
      toast("貓咪點數不足！");
      return;
    }

    points -= PRICE;
    owned.add(item.id);

    toast(`成功兌換${item.name}`);
  }

  profile[item.type] = item.value;

  rebuildPlayer();
  updatePreview("wardrobePreview", profile);
  updateHUD();
  saveGame();
  renderWardrobe();
};

// 34. 集點卡、收藏與錯題本

function openRecord(title, html) {
  $("recordTitle").textContent = title;
  $("recordContent").innerHTML = html;

  openModal("recordModal");
}

$("stampBtn").onclick = () => {
  let html = `
    <div class="note">
      已找到 ${captured.size}／21 隻貓咪<br>
      已完成 ${rewarded.size}／7 道題目<br>
      累計獲得 ${captured.size + rewarded.size * 3}／42 點
    </div>
  `;

  eras.forEach((era, index) => {
    html += `
      <h3>${era.name}</h3>
      <div class="stampRow">
        ${[0, 1, 2].map(i => `
          <span class="stamp">
            ${captured.has(index * 3 + i) ? "🐱" : "○"}
          </span>
        `).join("")}
        <span class="stamp">
          ${rewarded.has(index) ? "⭐" : "☆"}
        </span>
      </div>
    `;
  });

  openRecord("貓咪集點卡", html);
};

$("notesBtn").onclick = () => {
  let html = `
    <p>已收集 ${discovered.size}／49 個歷史景物</p>
  `;

  eras.forEach((era, index) => {
    html += `<h3>${era.name}</h3>`;

    era.sights.forEach((s, i) => {
      html += discovered.has(index * 7 + i)
        ? `<div class="note">
            <strong>${s[0]}</strong>
            <p>${s[1]}</p>
          </div>`
        : `<div class="note">尚未探索的景物</div>`;
    });
  });

  openRecord("歷史圖鑑", html);
};

function questionRecord(set, title) {
  let html = "";

  if (!set.size) {
    html = "<p>目前沒有題目。</p>";
  }

  for (const index of set) {
    const era = eras[index];

    html += `
      <div class="note">
        <strong>${era.name}</strong>
        <p>${era.question}</p>
        ${era.options.map((o, i) =>
          `<p>${String.fromCharCode(65 + i)}. ${o}</p>`
        ).join("")}
        <details>
          <summary>查看答案與解析</summary>
          <p>${era.options[era.answer]}</p>
          <p>${era.explanation}</p>
        </details>
      </div>
    `;
  }

  openRecord(title, html);
}

$("questionsBtn").onclick = () => {
  questionRecord(savedQuestions, "收藏題目");
};

$("wrongBtn").onclick = () => {
  questionRecord(wrongQuestions, "歷史錯題本");
};

// 35. 歷史時間軸

function showTimeline() {
  $("timelineContent").innerHTML = eras.map(
    (era, index) => `
      <div class="timelineEntry note"
        style="border-left:4px solid ${
          index === currentIsland
            ? "#62b4db"
            : "#b8c7a4"
        }">
        <strong>${index + 1}. ${era.name}</strong>
        <p>${era.year}</p>
        <small>
          ${index === currentIsland
            ? "目前所在時代"
            : visited.has(index)
              ? "已探索"
              : "尚未抵達"}
          ・${quizStatus[index]}
        </small>
      </div>
    `
  ).join("");

  openModal("timelineModal");
}

// 36. 儲存與讀取

function saveGame() {
  if (!started) return;

  try {
    localStorage.setItem(SAVE_KEY, JSON.stringify({
      profile,
      currentIsland,
      points,
      owned: [...owned],
      captured: [...captured],
      rewarded: [...rewarded],
      visited: [...visited],
      discovered: [...discovered],
      savedQuestions: [...savedQuestions],
      wrongQuestions: [...wrongQuestions],
      quizStatus,
      gameTime,
      automaticTime
    }));
  } catch (error) {
    console.warn("無法儲存遊戲", error);
  }
}

function loadGame() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);

    if (!raw) return false;

    const data = JSON.parse(raw);

    profile = {
      ...profile,
      ...data.profile
    };

    currentIsland = clamp(
      Number(data.currentIsland) || 0, 0, 6
    );

    points = Number(data.points) || 0;

    owned = new Set(data.owned || []);
    captured = new Set(data.captured || []);
    rewarded = new Set(data.rewarded || []);
    visited = new Set(data.visited || []);
    discovered = new Set(data.discovered || []);
    savedQuestions = new Set(data.savedQuestions || []);
    wrongQuestions = new Set(data.wrongQuestions || []);

    quizStatus =
      data.quizStatus || Array(7).fill("未作答");

    gameTime = data.gameTime ?? 480;
    automaticTime = data.automaticTime ?? true;

    return true;
  } catch (error) {
    console.warn("讀取存檔失敗", error);
    return false;
  }
}

function updateHUD() {
  $("playerInfo").textContent =
    `${profile.name || "旅行者"}・${eras[currentIsland].name}`;

  $("progressInfo").innerHTML = `
    <p>🐾 貓咪點數：${points}</p>
    <p>貓咪：${captured.size}／21</p>
    <p>歷史考驗：${rewarded.size}／7</p>
    <p>歷史圖鑑：${discovered.size}／49</p>
    <small>${eras[currentIsland].year}</small>
  `;
}

// 37. 開頭魔法書

function previewInitialCharacter() {
  updatePreview("startPreview", {
    ...profile,
    hair: $("hairInput").value,
    bottom: $("bottomInput").value
  });
}

$("openBook").onclick = () => {
  $("book").classList.add("opened", "open");

  $("cover").style.transform =
    "rotateY(-160deg)";

  $("cover").style.pointerEvents = "none";

  previewInitialCharacter();

  setTimeout(resizePreviews, 700);
};

$("hairInput").onchange = previewInitialCharacter;
$("bottomInput").onchange = previewInitialCharacter;

function buildWorld() {
  while (islands.length) {
    dispose(islands.pop().group);
  }

  player = null;
  pet = null;

  for (let i = 0; i < eras.length; i++) {
    islands.push(createIsland(i));
  }
}

function beginGame(resume = false) {
  if (started) return;

  if (resume) {
    if (!loadGame()) {
      toast("找不到可使用的存檔");
      return;
    }
  } else {
    const name = $("nameInput").value.trim();

    if (!name) {
      toast("請先寫下你的名字");
      $("nameInput").focus();
      return;
    }

    profile = {
      name,
      hair: $("hairInput").value,
      bottom: $("bottomInput").value,
      clothes: COLORS.white,
      bag: null,
      pet: null
    };

    currentIsland = 0;
    points = 0;

    owned.clear();
    captured.clear();
    rewarded.clear();
    visited.clear();
    discovered.clear();
    savedQuestions.clear();
    wrongQuestions.clear();

    quizStatus = Array(7).fill("未作答");

    gameTime = 480;
    automaticTime = true;
  }

  $("startBtn").disabled = true;
  $("continueBtn").disabled = true;

  $("book").classList.add("magic");

  const light = document.querySelector(".bookLight");

  if (light) {
    light.style.opacity = "1";
    light.style.transition = "opacity 0.7s";
  }

  setTimeout(() => {
    flashScreen();

    $("opening").style.display = "none";

    buildWorld();

    started = true;

    enterIsland(currentIsland, true);

    if (!resume) {
      setTimeout(() => {
        if (!activeModal) openModal("helpModal");
      }, 4700);
    }
  }, 850);
}

$("startBtn").onclick = () => beginGame(false);
$("continueBtn").onclick = () => beginGame(true);

try {
  if (localStorage.getItem(SAVE_KEY)) {
    $("continueBtn").style.display = "inline-block";
  }
} catch (error) {
  console.warn(error);
}

// 38. 介面按鈕

$("bagBtn").onclick = () => {
  if (started) openWardrobe("bag");
};

$("timelineBtn").onclick = () => {
  if (started) showTimeline();
};

$("overviewBtn").onclick = () => {
  if (!started || transition) return;

  overview = !overview;

  $("overviewBtn").textContent =
    overview ? "返回角色視野" : "群島視野";
};

$("resetCamera").onclick = () => {
  cameraYaw = 45;
  cameraAngle = 45;
  viewSize = 35;
  overview = false;

  $("overviewBtn").textContent = "群島視野";
};

$("saveBtn").onclick = () => {
  if (!started) return;

  try {
    saveGame();
    toast("已嘗試儲存旅程進度");
  } catch (error) {
    toast("儲存失敗");
  }
};

$("helpBtn").onclick = () => {
  if (started) openModal("helpModal");
};

$("clockDetail").style.display = "none";

$("clockTime").onclick = () => {
  const detail = $("clockDetail");

  detail.style.display =
    detail.style.display === "none"
      ? "block"
      : "none";
};

$("timeSlider").oninput = e => {
  gameTime = Number(e.target.value);
  automaticTime = false;

  $("autoTime").textContent = "恢復自動循環";
};

document.querySelectorAll("[data-time]").forEach(btn => {
  btn.onclick = () => {
    gameTime = Number(btn.dataset.time);
    automaticTime = false;

    $("autoTime").textContent = "恢復自動循環";
  };
});

$("autoTime").onclick = () => {
  automaticTime = !automaticTime;

  $("autoTime").textContent =
    automaticTime ? "自動循環" : "恢復自動循環";
};

// 39. p5.js 介面與3D座標投影

function projectPosition(position) {
  const p = position.clone().project(camera);

  return {
    x: (p.x + 1) * innerWidth / 2,
    y: (1 - p.y) * innerHeight / 2,
    visible:
      p.z > -1 && p.z < 1 &&
      Math.abs(p.x) < 1.2 &&
      Math.abs(p.y) < 1.2
  };
}

const p5Sketch = p => {
  p.setup = () => {
    const canvas = p.createCanvas(
      innerWidth, innerHeight
    );

    canvas.parent("hud");

    canvas.elt.style.pointerEvents = "none";

    p.pixelDensity(1);
    p.textFont("sans-serif");
  };

  function label(position, text, color, size = 13) {
    const s = projectPosition(position);

    if (!s.visible) return;

    p.push();

    p.textSize(size);
    p.textAlign(p.CENTER, p.CENTER);

    const w = p.textWidth(text) + 24;

    p.noStroke();
    p.fill(255, 250, 238, 225);

    p.rect(
      s.x - w / 2,
      s.y - 13,
      w, 26, 10
    );

    p.fill(color);

    p.text(text, s.x, s.y);

    p.pop();
  }

  function drawWorldLabels() {
    if (!started || transition || activeModal) return;

    if (overview) {
      for (const island of islands) {
        const position = island.group.position.clone();

        position.y += 7;

        label(
          position,
          `${island.index + 1}. ${eras[island.index].name}`,
          "#42594b",
          14
        );
      }

      return;
    }

    const island = islands[currentIsland];

    for (const portal of island.portals) {
      const position = portal.model.getWorldPosition(
        new THREE.Vector3()
      );

      position.y += 4.7;

      label(
        position,
        portal.direction < 0
          ? "◀ PAST・過去"
          : "FUTURE・未來 ▶",
        portal.direction < 0
          ? "#bc413e"
          : "#227ab7",
        15
      );
    }

    const shopPosition = island.shop.getWorldPosition(
      new THREE.Vector3()
    );

    shopPosition.y +=
      currentIsland === 1 ? 5.5 : 4.8;

    label(
      shopPosition,
      `商店・${eras[currentIsland].shop}`,
      "#785c42"
    );

    const npcPosition = island.npc.getWorldPosition(
      new THREE.Vector3()
    );

    npcPosition.y += 2.3;

    label(
      npcPosition,
      eras[currentIsland].npc,
      "#5c7860"
    );

    const quizPosition = island.quiz.model
      .getWorldPosition(new THREE.Vector3());

    quizPosition.y += 2.1;

    label(
      quizPosition,
      rewarded.has(currentIsland)
        ? "✓ 已完成考驗"
        : "✦ 歷史小考驗",
      "#927136"
    );

    for (const sight of island.sights) {
      if (
        distanceTo({
          x: sight.x,
          z: sight.z
        }) > 9
      ) continue;

      const position = sight.model.getWorldPosition(
        new THREE.Vector3()
      );

      position.z += 2.5;
      position.y += 1.2;

      label(
        position,
        `${discovered.has(sight.id) ? "✓" : "✦"} ${sight.name}`,
        "#65755d",
        12
      );
    }

    for (const cat of island.cats) {
      if (distanceTo(cat.model.position) > 6) continue;

      const position = cat.model.getWorldPosition(
        new THREE.Vector3()
      );

      position.y += 1;

      label(position, "🐾", "#876b4c", 12);
    }
  }

  // 章節進場：人物與建築正面

  function drawChapter() {
    if (!transition) return;

    const t = transition.elapsed;

    const alpha =
      smooth(clamp(t / 0.5, 0, 1)) *
      (1 - smooth(clamp((t - 2.6) / 1.4, 0, 1)));

    const era = eras[currentIsland];

    p.push();

    p.noStroke();
    p.fill(25, 38, 35, 35 * alpha);

    p.rect(0, 0, p.width, p.height);

    const y = p.height * 0.17;

    const titleSize = Math.min(42, p.width * 0.075);

    p.textAlign(p.CENTER, p.CENTER);

    p.fill(255, 247, 225, 255 * alpha);

    p.textSize(15);
    p.text(
      `C H A P T E R   0${currentIsland + 1}`,
      p.width / 2, y - 40
    );

    p.stroke(255, 244, 215, 200 * alpha);

    p.line(
      p.width / 2 - 120,
      y - 20,
      p.width / 2 + 120,
      y - 20
    );

    p.noStroke();

    p.textStyle(p.BOLD);
    p.textSize(titleSize);

    p.fill(45, 56, 43, 140 * alpha);
    p.text(era.name, p.width / 2 + 2, y + 17);

    p.fill(255, 250, 233, 255 * alpha);
    p.text(era.name, p.width / 2, y + 15);

    p.textStyle(p.NORMAL);
    p.textSize(18);

    p.text(era.year, p.width / 2, y + 55);

    p.stroke(255, 244, 215, 200 * alpha);

    p.line(
      p.width / 2 - 120,
      y + 76,
      p.width / 2 + 120,
      y + 76
    );

    p.pop();
  }

  function drawConfetti(dt) {
    for (const c of confetti) {
      c.life -= dt;

      c.x += c.vx;
      c.y += c.vy;
      c.angle += c.spin;

      p.push();

      p.translate(c.x, c.y);
      p.rotate(c.angle);
      p.noStroke();
      p.fill(c.color);

      p.rect(-4, -2, 8, 5, 1);

      p.pop();
    }

    confetti = confetti.filter(c =>
      c.life > 0 && c.y < p.height + 50
    );
  }

  p.draw = () => {
    p.clear();

    drawWorldLabels();
    drawChapter();

    drawConfetti(
      Math.min(p.deltaTime / 1000, 0.05)
    );
  };

  p.windowResized = () => {
    p.resizeCanvas(innerWidth, innerHeight);
  };
};

new p5(p5Sketch);

// 40. 主迴圈

const clock = new THREE.Clock();

let elapsed = 0;
let saveElapsed = 0;

camera.position.set(55, 65, 75);
camera.lookAt(0, 0, 0);

function animate() {
  requestAnimationFrame(animate);

  const dt = Math.min(clock.getDelta(), 0.05);

  elapsed += dt;

  updateTime(dt);

  if (started) {
    movePlayer(dt, elapsed);

    for (const island of islands) {
      animateIsland(island, dt, elapsed);
    }

    updateInteractions(dt);
    updateCamera(dt);

    const worldPosition = player.getWorldPosition(
      new THREE.Vector3()
    );

    sun.position.set(
      worldPosition.x + 30,
      55,
      worldPosition.z + 25
    );

    sun.target.position.copy(worldPosition);

    saveElapsed += dt;

    if (saveElapsed >= 15) {
      saveGame();
      saveElapsed = 0;
    }
  }

  for (let i = 0; i < clouds.length; i++) {
    clouds[i].position.x += dt * 0.3;

    if (clouds[i].position.x > 180) {
      clouds[i].position.x = -180;
    }
  }

  renderer.render(scene, camera);
  renderPreviews();
}

window.addEventListener("beforeunload", saveGame);

// 初始化所有視窗

document.querySelectorAll(".modal").forEach(el => {
  el.style.display = "none";
});

$("nearby").style.display = "none";
$("flash").style.opacity = "0";
$("flash").style.pointerEvents = "none";

$("hud").style.pointerEvents = "none";
$("hud").style.zIndex = "5";

previewInitialCharacter();
updateHUD();

animate();

// ===============================
// 貓咪時光島・程式結束
// ===============================
```
:::