<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>三下國語第7～12課｜期末闖關複習</title>
<style>
:root {
  --bg1:#fff7d6; --bg2:#d9f3ff; --main:#ff8fab; --deep:#4b4453;
  --ok:#2fbf71; --bad:#ff5d5d; --card:#ffffff; --accent:#6c63ff;
}
* { box-sizing: border-box; }
body {
  margin:0; font-family:"Microsoft JhengHei","Noto Sans TC",Arial,sans-serif;
  background: linear-gradient(135deg, var(--bg1), var(--bg2));
  color:var(--deep); min-height:100vh;
}
.wrap { max-width:1000px; margin:0 auto; padding:22px; }
.hero {
  background:rgba(255,255,255,.82); border:4px solid #fff; border-radius:28px;
  padding:24px; box-shadow:0 14px 30px rgba(0,0,0,.12); position:relative; overflow:hidden;
}
.hero:before { content:"🌸"; position:absolute; right:28px; top:18px; font-size:72px; opacity:.25; }
h1 { margin:0; font-size:clamp(28px,4vw,44px); color:#3f3d56; }
.subtitle { font-size:18px; line-height:1.7; margin:10px 0 0; }
.btn {
  border:0; border-radius:18px; padding:14px 20px; margin:8px; font-size:20px; font-weight:700;
  cursor:pointer; background:var(--main); color:white; box-shadow:0 6px 0 #d86b86;
  transition:.15s transform, .15s box-shadow;
}
.btn:hover { transform:translateY(-2px); }
.btn:active { transform:translateY(4px); box-shadow:0 2px 0 #d86b86; }
.btn.secondary { background:#6c63ff; box-shadow:0 6px 0 #5149c9; }
.btn.ghost { background:#fff; color:#4b4453; border:2px solid #eee; box-shadow:0 6px 0 #ddd; }
.panel {
  margin-top:18px; background:rgba(255,255,255,.9); border-radius:24px; padding:20px;
  box-shadow:0 12px 24px rgba(0,0,0,.1);
}
.stats { display:flex; flex-wrap:wrap; gap:12px; margin:16px 0; }
.badge { background:#fff; border:2px solid #eee; border-radius:999px; padding:10px 16px; font-weight:700; }
.progress { height:18px; background:#eee; border-radius:999px; overflow:hidden; margin:14px 0; }
.bar { height:100%; width:0%; background:linear-gradient(90deg,#ff8fab,#6c63ff); transition:.3s; }
.question {
  font-size:26px; line-height:1.55; font-weight:800; margin:14px 0;
}
.passage {
  background:#fff8e8; border-left:8px solid #ffc857; padding:16px; border-radius:14px;
  font-size:20px; line-height:1.8; margin-bottom:12px;
}
.options { display:grid; gap:12px; margin-top:14px; }
.option {
  width:100%; text-align:left; padding:16px 18px; border-radius:18px; border:3px solid #e9e9f5;
  background:#fff; font-size:22px; cursor:pointer; transition:.15s; color:#3f3d56;
}
.option:hover { border-color:#6c63ff; transform:translateX(4px); }
.option.correct { background:#dff8e9; border-color:var(--ok); }
.option.wrong { background:#ffe1e1; border-color:var(--bad); }
.feedback { min-height:60px; font-size:20px; font-weight:700; padding:12px; }
.feedback.ok { color:var(--ok); }
.feedback.bad { color:var(--bad); }
.map { display:grid; grid-template-columns:repeat(auto-fit,minmax(88px,1fr)); gap:10px; }
.tile {
  background:#fff; border-radius:16px; padding:12px; text-align:center; font-weight:800; border:2px solid #eee;
}
.tile.done { background:#e7f8ef; border-color:#2fbf71; }
.tile.now { background:#fff2bd; border-color:#ffc857; }
.resultBig { font-size:40px; font-weight:900; color:#6c63ff; }
.small { font-size:15px; opacity:.75; }
.hidden { display:none; }
.footer { text-align:center; padding:20px; font-size:14px; opacity:.7; }
@media(max-width:640px){
  .question{font-size:22px} .option{font-size:19px} .passage{font-size:18px}
}
</style>
</head>
<body>
<div class="wrap">
  <section class="hero" id="startScreen">
    <h1>🌸 國語期末闖關複習</h1>
    <p class="subtitle">康軒三下第7～12課｜共50題｜字音字形、成語詞語、修辭複句、閱讀測驗、素養統整</p>
    <div class="stats">
      <span class="badge">🎯 答對加分</span>
      <span class="badge">📚 考前複習</span>
      <span class="badge">🦎 守護山椒魚</span>
      <span class="badge">🏃 跌倒也能再站起來</span>
    </div>
    <button class="btn secondary" onclick="startGame(false)">依序闖關</button>
    <button class="btn" onclick="startGame(true)">隨機挑戰</button>
    <button class="btn ghost" onclick="showMap()">題目地圖</button>
  </section>

  <section class="panel hidden" id="gameScreen">
    <div class="stats">
      <span class="badge" id="levelBadge">第1題</span>
      <span class="badge" id="lessonBadge">字音字形</span>
      <span class="badge">⭐ 分數：<span id="score">0</span></span>
      <span class="badge">✅ 答對：<span id="correct">0</span></span>
    </div>
    <div class="progress"><div class="bar" id="bar"></div></div>
    <div id="passage" class="passage hidden"></div>
    <div class="question" id="question"></div>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
    <button class="btn secondary hidden" id="nextBtn" onclick="nextQuestion()">下一題 ➜</button>
  </section>

  <section class="panel hidden" id="mapScreen">
    <h2>📍 題目地圖</h2>
    <div class="map" id="map"></div>
    <button class="btn ghost" onclick="backHome()">回首頁</button>
  </section>

  <section class="panel hidden" id="endScreen">
    <h2>🎉 闖關完成！</h2>
    <p class="resultBig" id="finalScore"></p>
    <p id="finalText" class="subtitle"></p>
    <button class="btn secondary" onclick="startGame(false)">再玩一次</button>
    <button class="btn" onclick="startGame(true)">隨機再挑戰</button>
    <button class="btn ghost" onclick="backHome()">回首頁</button>
  </section>
  <div class="footer">單機版 HTML｜可直接用瀏覽器開啟，不需要網路。</div>
</div>

<script>
const originalQuestions = [{"id": 1, "lesson": "字音字形", "q": "「棲」的注音是？", "options": ["ㄒㄧ", "ㄑㄧ", "ㄐㄧ", "ㄔㄧ"], "answer": 1, "explain": "「棲」讀作ㄑㄧ，如：棲息地。"}, {"id": 2, "lesson": "字音字形", "q": "下列哪個詞語的注音正確？", "options": ["黏液（ㄋㄧㄢˊ ㄧˋ）", "黏液（ㄋㄧㄢˊ ㄧㄝˋ）", "黏液（ㄋㄧㄢ ㄧˋ）", "黏液（ㄋㄧㄢ ㄧㄝˋ）"], "answer": 1, "explain": "「黏液」讀作ㄋㄧㄢˊ ㄧㄝˋ。"}, {"id": 3, "lesson": "字音字形", "q": "山椒魚會分泌黏（　）。", "options": ["夜", "葉", "液", "頁"], "answer": 2, "explain": "正確詞語是「黏液」。"}, {"id": 4, "lesson": "字音字形", "q": "下列哪個詞語書寫正確？", "options": ["漁夫", "魚夫", "漁伕", "魚伕"], "answer": 0, "explain": "課文用詞為「漁夫」。"}, {"id": 5, "lesson": "字音字形", "q": "「跤」的注音是？", "options": ["ㄐㄧㄠ", "ㄑㄧㄠ", "ㄐㄧㄠˇ", "ㄐㄧㄠˋ"], "answer": 0, "explain": "「跤」讀作ㄐㄧㄠ，如：跌跤。"}, {"id": 6, "lesson": "字音字形", "q": "下列哪個詞語書寫正確？", "options": ["布幕", "布暮", "步幕", "步暮"], "answer": 0, "explain": "正確寫法是「布幕」。"}, {"id": 7, "lesson": "字音字形", "q": "下列哪個詞語書寫正確？", "options": ["伐木", "代木", "閥木", "筏木"], "answer": 0, "explain": "正確寫法是「伐木」，意思是砍伐樹木。"}, {"id": 8, "lesson": "字音字形", "q": "「轟隆」最可能形容什麼聲音？", "options": ["雷聲", "鳥叫聲", "鐘聲", "讀書聲"], "answer": 0, "explain": "「轟隆」常形容雷聲或巨大聲響。"}, {"id": 9, "lesson": "字音字形", "q": "下列哪組讀音相同？", "options": ["漁夫／夫婦", "傳說／自傳", "角色／角落", "假如／放假"], "answer": 0, "explain": "「漁夫」和「夫婦」的「夫」皆讀ㄈㄨ。"}, {"id": 10, "lesson": "字音字形", "q": "「棲息地」最接近什麼意思？", "options": ["動物生活的地方", "動物吃東西的地方", "動物玩耍的地方", "動物洗澡的地方"], "answer": 0, "explain": "棲息地是動物生活、居住的環境。"}, {"id": 11, "lesson": "成語詞語", "q": "第一次代表班級比賽最適合形容為？", "options": ["初出茅廬", "鬼斧神工", "禮尚往來", "一五一十"], "answer": 0, "explain": "「初出茅廬」比喻剛開始做事，經驗還不多。"}, {"id": 12, "lesson": "成語詞語", "q": "只有一個人努力完成工作，可說是？", "options": ["禮尚往來", "孤掌難鳴", "自告奮勇", "栩栩如生"], "answer": 1, "explain": "「孤掌難鳴」表示一個人力量有限，難以成事。"}, {"id": 13, "lesson": "成語詞語", "q": "收到卡片後也回送卡片，稱為？", "options": ["投機取巧", "禮尚往來", "不懷好意", "心驚肉跳"], "answer": 1, "explain": "「禮尚往來」表示以禮相待，也以禮回應。"}, {"id": 14, "lesson": "成語詞語", "q": "野柳奇岩最適合用哪個成語形容？", "options": ["鬼斧神工", "一五一十", "初出茅廬", "慢吞吞"], "answer": 0, "explain": "「鬼斧神工」形容景物或技藝非常奇妙。"}, {"id": 15, "lesson": "成語詞語", "q": "作品十分逼真，可說是？", "options": ["栩栩如生", "不懷好意", "有氣無力", "自告奮勇"], "answer": 0, "explain": "「栩栩如生」形容描寫或作品非常逼真。"}, {"id": 16, "lesson": "成語詞語", "q": "從頭到尾詳細說明事情經過，稱為？", "options": ["一五一十", "投機取巧", "孤掌難鳴", "不懷好意"], "answer": 0, "explain": "「一五一十」表示詳細說明，沒有遺漏。"}, {"id": 17, "lesson": "成語詞語", "q": "想靠抄答案得高分，叫做？", "options": ["自告奮勇", "投機取巧", "禮尚往來", "恍然大悟"], "answer": 1, "explain": "「投機取巧」是不踏實努力，只想用巧法取利。"}, {"id": 18, "lesson": "成語詞語", "q": "假裝友善其實想害人，稱為？", "options": ["不懷好意", "栩栩如生", "自告奮勇", "一五一十"], "answer": 0, "explain": "「不懷好意」表示心裡有不好的念頭。"}, {"id": 19, "lesson": "成語詞語", "q": "累得沒有精神，可說是？", "options": ["鬼斧神工", "有氣無力", "禮尚往來", "心驚肉跳"], "answer": 1, "explain": "「有氣無力」表示精神不振、力量虛弱。"}, {"id": 20, "lesson": "成語詞語", "q": "主動舉手參加比賽，稱為？", "options": ["自告奮勇", "不懷好意", "有氣無力", "孤掌難鳴"], "answer": 0, "explain": "「自告奮勇」表示主動請求承擔任務。"}, {"id": 21, "lesson": "修辭複句", "q": "小安（　）畫圖，（　）和同學討論。", "options": ["一邊……一邊……", "如果……就……", "雖然……但是……", "不是……就是……"], "answer": 0, "explain": "同時進行兩件事，適合用「一邊……一邊……」。"}, {"id": 22, "lesson": "修辭複句", "q": "哪一句是並列複句？", "options": ["一邊欣賞奇岩，一邊取名字。", "如果下雨，就取消活動。", "只有努力，才會成功。", "雖然下雨，不過很開心。"], "answer": 0, "explain": "「一邊……一邊……」屬於並列複句。"}, {"id": 23, "lesson": "修辭複句", "q": "（　）努力練習，（　）能把直笛吹得更好。", "options": ["如果……就……", "一邊……一邊……", "不但……還……", "不是……就是……"], "answer": 0, "explain": "前句是假設條件，後句是可能結果。"}, {"id": 24, "lesson": "修辭複句", "q": "「不但可以保持溼潤，還能幫助呼吸。」是？", "options": ["並列複句", "遞進複句", "轉折複句", "選擇複句"], "answer": 1, "explain": "「不但……還……」表示後面意思更進一層，是遞進複句。"}, {"id": 25, "lesson": "修辭複句", "q": "哪一句是轉折複句？", "options": ["雖然下雨，不過完成活動。", "一邊跑步一邊唱歌。", "如果下雨就帶雨傘。", "不但會畫畫還會唱歌。"], "answer": 0, "explain": "「雖然……不過……」表示語意轉折。"}, {"id": 26, "lesson": "修辭複句", "q": "同學們（　）欣賞奇岩景觀，（　）為岩石取名字。", "options": ["一邊……一邊……", "如果……就……", "只有……才……", "不是……就是……"], "answer": 0, "explain": "兩件事同時進行，用「一邊……一邊……」。"}, {"id": 27, "lesson": "修辭複句", "q": "「只有世界上最強壯的動物，才可以成為您的晚餐。」是？", "options": ["遞進複句", "條件複句", "選擇複句", "並列複句"], "answer": 1, "explain": "「只有……才……」屬於條件複句。"}, {"id": 28, "lesson": "修辭複句", "q": "哪一句是選擇複句？", "options": ["不是心驚肉跳，就是驚慌失措。", "一邊唱歌一邊跳舞。", "不但努力還很認真。", "如果下雨就改期。"], "answer": 0, "explain": "「不是……就是……」表示選擇。"}, {"id": 29, "lesson": "修辭複句", "q": "「滿地油桐花像白色地毯。」運用了？", "options": ["排比", "譬喻", "設問", "引用"], "answer": 1, "explain": "把油桐花比作白色地毯，是譬喻。"}, {"id": 30, "lesson": "修辭複句", "q": "哪一句沒有使用譬喻法？", "options": ["白雲像棉花糖", "月亮像銀盤", "風輕輕吹過樹梢", "彩虹像拱橋"], "answer": 2, "explain": "「風輕輕吹過樹梢」沒有把事物比作另一種事物。"}, {"id": 31, "lesson": "閱讀一", "passage": "星期五，老師帶著三年級學生到山區進行生態觀察。大家沿著步道前進時，發現溪流旁有許多垃圾。有些同學覺得這些垃圾和自己無關，但小恩認為，如果大家都不願意關心環境，動植物的家園就可能受到破壞。於是，她主動撿起垃圾，其他同學看到後，也一起加入清理的行列。回到學校後，大家決定成立「校園環保小隊」，希望能用行動保護自然環境。", "q": "這篇文章主要在說什麼？", "options": ["介紹山區景色", "分享登山技巧", "關心環境與保護生態", "認識垃圾種類"], "answer": 2, "explain": "短文重點是清理垃圾與保護自然環境。"}, {"id": 32, "lesson": "閱讀一", "q": "小恩為什麼主動撿垃圾？", "options": ["想得到獎品", "老師要求她", "擔心動植物的家園受到破壞", "想提早回學校"], "answer": 2, "explain": "小恩擔心垃圾會破壞動植物生活的環境。"}, {"id": 33, "lesson": "閱讀一", "q": "其他同學後來一起撿垃圾的原因是？", "options": ["老師處罰他們", "受到小恩影響", "想比賽速度", "不想上課"], "answer": 1, "explain": "同學看到小恩行動後，也加入清理行列。"}, {"id": 34, "lesson": "閱讀一", "q": "文中的「家園」最接近哪個意思？", "options": ["房屋", "動植物生活的環境", "學校", "公園"], "answer": 1, "explain": "此處的家園指動植物生活的地方。"}, {"id": 35, "lesson": "閱讀一", "q": "這篇文章最符合哪一課的精神？", "options": ["臺灣的山椒魚", "漁夫和金魚", "聰明的鼠鹿", "大自然的美術館"], "answer": 0, "explain": "短文與生態保育、保護棲地有關。"}, {"id": 36, "lesson": "閱讀二", "passage": "運動會當天，小豪代表班級參加八百公尺賽跑。比賽開始後不久，他因為太緊張而跌倒了。看到其他選手逐漸跑遠，小豪很想放棄，但是想到自己平時的努力練習，以及同學們的加油聲，他還是勇敢站起來繼續往前跑。雖然最後沒有得到前三名，但他完成了比賽，也贏得全班的掌聲。", "q": "小豪在比賽中遇到了什麼困難？", "options": ["找不到跑道", "跌倒了", "忘記帶號碼布", "下大雨"], "answer": 1, "explain": "短文提到小豪因太緊張而跌倒。"}, {"id": 37, "lesson": "閱讀二", "q": "小豪最後選擇怎麼做？", "options": ["放棄比賽", "坐在旁邊休息", "繼續完成比賽", "回教室"], "answer": 2, "explain": "小豪勇敢站起來繼續往前跑。"}, {"id": 38, "lesson": "閱讀二", "q": "全班為什麼給小豪掌聲？", "options": ["因為他得第一名", "因為他跑得最快", "因為他勇敢堅持到底", "因為他最早到學校"], "answer": 2, "explain": "即使跌倒，小豪仍完成比賽，展現堅持。"}, {"id": 39, "lesson": "閱讀二", "q": "這篇文章最符合哪一課的主旨？", "options": ["大自然的美術館", "還要跌幾次", "聰明的鼠鹿", "油桐花．五月雪"], "answer": 1, "explain": "短文主題是跌倒後勇敢面對，符合〈還要跌幾次〉。"}, {"id": 40, "lesson": "閱讀二", "q": "從這篇文章可以學到什麼？", "options": ["遇到困難就放棄", "名次最重要", "勇敢面對挫折並繼續努力", "不要參加比賽"], "answer": 2, "explain": "重點是勇敢面對挫折，不因失敗而放棄。"}, {"id": 41, "lesson": "素養統整", "q": "校外教學時，發現有人在山區亂丟垃圾，你最適合怎麼做？", "options": ["跟著丟", "假裝沒看到", "提醒對方並撿起垃圾", "拍照取笑"], "answer": 2, "explain": "保護自然環境需要實際行動。"}, {"id": 42, "lesson": "素養統整", "q": "美術課時，同學利用回收材料製作作品，最符合哪種觀念？", "options": ["生態保育", "浪費資源", "投機取巧", "不懷好意"], "answer": 0, "explain": "使用回收材料能減少浪費，符合保護環境。"}, {"id": 43, "lesson": "素養統整", "q": "如果班級活動只有一個人努力準備，最可能出現什麼情況？", "options": ["禮尚往來", "孤掌難鳴", "栩栩如生", "恍然大悟"], "answer": 1, "explain": "團體任務只靠一人很難完成。"}, {"id": 44, "lesson": "素養統整", "q": "下列哪個做法最像鼠鹿的精神？", "options": ["用暴力解決問題", "冷靜思考後找方法", "等別人幫忙", "直接放棄"], "answer": 1, "explain": "鼠鹿靠智慧與冷靜解決危機。"}, {"id": 45, "lesson": "素養統整", "q": "收到同學的幫助後，最適合的做法是？", "options": ["感謝對方", "當作理所當然", "故意炫耀", "不理會"], "answer": 0, "explain": "接受幫助後應表達感謝。"}, {"id": 46, "lesson": "素養統整", "q": "下列哪個行為最符合保護山椒魚棲地？", "options": ["撿拾垃圾", "捕捉回家飼養", "折斷樹枝", "大聲追趕動物"], "answer": 0, "explain": "撿拾垃圾能維護動物棲息環境。"}, {"id": 47, "lesson": "素養統整", "q": "看到油桐花鋪滿地面時，最適合的態度是？", "options": ["隨意踩踏", "欣賞並愛護自然", "把花全部帶回家", "丟垃圾在花旁"], "answer": 1, "explain": "欣賞自然時，也要愛護自然景觀。"}, {"id": 48, "lesson": "素養統整", "q": "如果第一次參加比賽沒有得獎，你應該？", "options": ["不再參加", "怪同學", "找出原因繼續努力", "生氣離開"], "answer": 2, "explain": "從經驗中學習，下次繼續努力。"}, {"id": 49, "lesson": "素養統整", "q": "下列哪個選項最符合「知足」的觀念？", "options": ["一直要求更多玩具", "珍惜自己擁有的東西", "羨慕別人", "事事比較"], "answer": 1, "explain": "知足就是懂得珍惜已經擁有的。"}, {"id": 50, "lesson": "素養統整", "q": "綜合第7～12課內容，最重要的學習是？", "options": ["尊重自然、善用智慧、勇敢面對挑戰", "只要得第一名", "擁有越多越快樂", "靠別人解決問題"], "answer": 0, "explain": "第7～12課涵蓋自然欣賞、生態保育、智慧解決問題與面對挫折。"}];
let questions = [];
let index = 0;
let score = 0;
let correct = 0;
let locked = false;
let answeredIds = new Set();

function shuffle(arr){
  const a=[...arr];
  for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}
  return a;
}
function show(el){document.getElementById(el).classList.remove('hidden');}
function hide(el){document.getElementById(el).classList.add('hidden');}
function startGame(random){
  questions = random ? shuffle(originalQuestions) : [...originalQuestions];
  index = 0; score = 0; correct = 0; locked=false; answeredIds = new Set();
  hide('startScreen'); hide('mapScreen'); hide('endScreen'); show('gameScreen');
  renderQuestion();
}
function renderQuestion(){
  locked=false;
  const q = questions[index];
  document.getElementById('levelBadge').textContent = `第 ${index+1} / ${questions.length} 題`;
  document.getElementById('lessonBadge').textContent = q.lesson;
  document.getElementById('score').textContent = score;
  document.getElementById('correct').textContent = correct;
  document.getElementById('bar').style.width = `${(index)/questions.length*100}%`;
  const p = document.getElementById('passage');
  if(q.passage){ p.textContent = q.passage; p.classList.remove('hidden'); }
  else { p.classList.add('hidden'); p.textContent=''; }
  document.getElementById('question').textContent = q.id + '. ' + q.q;
  const opts = document.getElementById('options');
  opts.innerHTML = '';
  const labels = ['①','②','③','④'];
  q.options.forEach((op,i)=>{
    const b=document.createElement('button');
    b.className='option';
    b.textContent = labels[i] + ' ' + op;
    b.onclick=()=>choose(i,b);
    opts.appendChild(b);
  });
  document.getElementById('feedback').textContent='';
  document.getElementById('feedback').className='feedback';
  hide('nextBtn');
}
function choose(i,btn){
  if(locked) return;
  locked=true;
  const q=questions[index];
  const buttons=[...document.querySelectorAll('.option')];
  buttons[q.answer].classList.add('correct');
  if(i===q.answer){
    score += 2; correct += 1; answeredIds.add(q.id);
    document.getElementById('feedback').textContent='答對了！✨ ' + q.explain;
    document.getElementById('feedback').className='feedback ok';
  } else {
    btn.classList.add('wrong');
    document.getElementById('feedback').textContent='再想想～正確答案是 ' + ['①','②','③','④'][q.answer] + '。' + q.explain;
    document.getElementById('feedback').className='feedback bad';
  }
  document.getElementById('score').textContent=score;
  document.getElementById('correct').textContent=correct;
  document.getElementById('bar').style.width = `${(index+1)/questions.length*100}%`;
  show('nextBtn');
}
function nextQuestion(){
  index++;
  if(index>=questions.length) endGame();
  else renderQuestion();
}
function endGame(){
  hide('gameScreen'); show('endScreen');
  document.getElementById('finalScore').textContent = `${score} / ${questions.length*2} 分`;
  let text = '';
  if(correct>=45) text='太神啦，期末勇者就是你！';
  else if(correct>=35) text='很穩，錯題再刷一輪就更漂亮。';
  else if(correct>=25) text='基礎有了，建議加強字音字形與成語。';
  else text='沒關係，先從閱讀題和成語題慢慢補，穩住就會進步。';
  document.getElementById('finalText').textContent = `答對 ${correct} 題。` + text;
}
function showMap(){
  hide('startScreen'); hide('gameScreen'); hide('endScreen'); show('mapScreen');
  const map=document.getElementById('map'); map.innerHTML='';
  originalQuestions.forEach((q,idx)=>{
    const d=document.createElement('div');
    d.className='tile';
    d.innerHTML=`<div>第${q.id}題</div><div class="small">${q.lesson}</div>`;
    map.appendChild(d);
  });
}
function backHome(){
  hide('mapScreen'); hide('gameScreen'); hide('endScreen'); show('startScreen');
}
</script>
</body>
</html>
