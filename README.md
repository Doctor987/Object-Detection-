<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>Object Detection — Seeing and Locating</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600;700&family=IBM+Plex+Sans+Thai:wght@300;400;500;600;700&family=IBM+Plex+Sans:wght@400;500;600&display=swap');

:root{
  --blue-deep: #0B1B2B;
  --blue-panel: #0F2540;
  --blue-line: #2E5C87;
  --blue-bright: #5FA8E8;
  --amber: #E7A94C;
  --paper: #E9EEF2;
  --paper-dim: #A9BBCB;
  --grid: rgba(95,168,232,0.08);
}

*{box-sizing:border-box; margin:0; padding:0;}

body{
  background:
    linear-gradient(var(--grid) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid) 1px, transparent 1px),
    var(--blue-deep);
  background-size: 28px 28px, 28px 28px, cover;
  color: var(--paper);
  font-family: 'IBM Plex Sans Thai', 'IBM Plex Sans', sans-serif;
  line-height: 1.75;
  padding: 0 0 80px 0;
}

.wrap{ max-width: 880px; margin: 0 auto; padding: 0 32px; }

/* HERO */
.hero{
  padding: 90px 32px 70px 32px;
  max-width: 880px;
  margin: 0 auto;
  position: relative;
}
.eyebrow{
  font-family:'IBM Plex Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.28em;
  color: var(--amber);
  text-transform: uppercase;
  display:flex;
  align-items:center;
  gap:10px;
  margin-bottom: 22px;
}
.eyebrow::before{
  content:"";
  width:22px; height:1px;
  background: var(--amber);
  display:inline-block;
}
h1{
  font-family:'IBM Plex Mono', monospace;
  font-weight:700;
  font-size: clamp(36px, 6.4vw, 64px);
  line-height: 1.05;
  letter-spacing: -0.01em;
  color: var(--paper);
}
h1 .accent{ color: var(--blue-bright); }
.tagline{
  margin-top: 22px;
  font-size: 18px;
  color: var(--paper-dim);
  max-width: 560px;
  font-weight: 300;
}

/* SIGNATURE DIAGRAM: scanning frame with bounding boxes */
.diagram{
  margin: 56px auto 0 auto;
  max-width: 880px;
  padding: 0 32px;
}
.diagram svg{ width:100%; height:auto; display:block; }
.node-label{
  font-family:'IBM Plex Mono', monospace;
  font-size: 12.5px;
  fill: var(--paper-dim);
}

/* SECTIONS */
section{ padding-top: 64px; }
.section-head{
  display:flex;
  align-items:baseline;
  gap: 14px;
  margin-bottom: 26px;
  border-bottom: 1px solid var(--blue-line);
  padding-bottom: 14px;
}
.tag{
  font-family:'IBM Plex Mono', monospace;
  font-size: 12px;
  color: var(--blue-deep);
  background: var(--amber);
  padding: 3px 9px;
  border-radius: 3px;
  letter-spacing: 0.05em;
  white-space:nowrap;
}
.section-head h2{
  font-family:'IBM Plex Mono', monospace;
  font-size: 22px;
  font-weight: 600;
  color: var(--paper);
  letter-spacing: -0.01em;
}

.card{
  background: var(--blue-panel);
  border: 1px solid var(--blue-line);
  border-left: 3px solid var(--blue-bright);
  border-radius: 6px;
  padding: 22px 26px;
  margin-bottom: 16px;
}
.card .src{
  font-family:'IBM Plex Mono', monospace;
  font-size: 11.5px;
  color: var(--amber);
  letter-spacing:0.06em;
  text-transform:uppercase;
  margin-bottom: 10px;
  display:block;
}
.card blockquote{
  font-size: 16.5px;
  color: var(--paper);
  font-style: italic;
  line-height:1.7;
}
.thai-def{
  background: var(--blue-panel);
  border: 1px solid var(--blue-line);
  border-radius: 6px;
  padding: 24px 26px;
  font-size: 16px;
  color: var(--paper);
}

.ai-grid{
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}
@media (max-width: 640px){ .ai-grid{ grid-template-columns: 1fr; } }
.ai-card{
  background: var(--blue-panel);
  border: 1px solid var(--blue-line);
  border-radius: 6px;
  padding: 22px 24px;
}
.ai-card .who{
  font-family:'IBM Plex Mono', monospace;
  font-size: 12px;
  color: var(--blue-bright);
  letter-spacing: 0.08em;
  text-transform: uppercase;
  margin-bottom: 12px;
  display:flex;
  align-items:center;
  gap:8px;
}
.ai-card .who::before{
  content:"";
  width:7px; height:7px;
  border-radius:50%;
  background: var(--blue-bright);
  display:inline-block;
}
.ai-card p{ font-size: 15px; color: var(--paper-dim); margin-bottom: 10px;}
.ai-card p:last-child{ margin-bottom:0; }

.type-list{
  display:flex;
  flex-direction:column;
  gap: 14px;
}
.type-item{
  display:grid;
  grid-template-columns: 34px 1fr;
  gap: 16px;
  align-items:start;
  padding: 16px 0;
  border-bottom: 1px dashed var(--blue-line);
}
.type-item:last-child{ border-bottom:none; }
.type-num{
  font-family:'IBM Plex Mono', monospace;
  color: var(--amber);
  font-size: 13px;
  padding-top: 2px;
}
.type-item h3{
  font-family:'IBM Plex Mono', monospace;
  font-size: 16px;
  color: var(--paper);
  margin-bottom: 6px;
  font-weight:600;
}
.type-item p{ color: var(--paper-dim); font-size:15px; }

.pill-row{
  display:flex;
  flex-wrap:wrap;
  gap: 10px;
}
.pill{
  font-family:'IBM Plex Mono', monospace;
  font-size: 13px;
  color: var(--blue-bright);
  border: 1px solid var(--blue-line);
  background: var(--blue-panel);
  padding: 7px 14px;
  border-radius: 20px;
}

.benefits{
  list-style:none;
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px 20px;
}
@media (max-width:640px){ .benefits{ grid-template-columns:1fr; } }
.benefits li{
  font-size: 15px;
  color: var(--paper);
  padding-left: 24px;
  position:relative;
}
.benefits li::before{
  content:"›";
  position:absolute; left:0; top:0;
  color: var(--amber);
  font-weight:700;
}

.refs{ display:flex; flex-direction:column; gap:10px; }
.refs a{
  color: var(--blue-bright);
  font-size: 14.5px;
  text-decoration:none;
  font-family:'IBM Plex Mono', monospace;
  border-bottom: 1px dotted var(--blue-line);
  padding-bottom:2px;
  width:fit-content;
}
.refs a:hover{ color: var(--amber); border-color: var(--amber); }

footer{
  margin-top: 70px;
  padding-top: 24px;
  border-top: 1px solid var(--blue-line);
  text-align:center;
  font-family:'IBM Plex Mono', monospace;
  font-size:12px;
  color: var(--paper-dim);
  letter-spacing:0.05em;
}
</style>
</head>
<body>

<div class="hero">
  <div class="eyebrow">IT Innovation — Keyword Reference</div>
  <h1>Object <span class="accent">Detection</span></h1>
  <p class="tagline">เทคนิคที่ทำให้คอมพิวเตอร์มองเห็น หาตำแหน่ง และจำแนกวัตถุในภาพได้อย่างแม่นยำ</p>
</div>

<div class="diagram">
  <svg viewBox="0 0 820 260" xmlns="http://www.w3.org/2000/svg">
    <!-- scene frame -->
    <rect x="40" y="20" width="740" height="220" rx="4" fill="#0F2540" stroke="#2E5C87" stroke-width="1.5"/>

    <!-- scan lines -->
    <line x1="40" y1="70" x2="780" y2="70" stroke="#1B3B5C" stroke-width="1"/>
    <line x1="40" y1="130" x2="780" y2="130" stroke="#1B3B5C" stroke-width="1"/>
    <line x1="40" y1="190" x2="780" y2="190" stroke="#1B3B5C" stroke-width="1"/>

    <!-- bounding boxes with corner-crop style -->
    <g>
      <rect x="100" y="55" width="150" height="110" fill="none" stroke="#E7A94C" stroke-width="2"/>
      <line x1="100" y1="55" x2="118" y2="55" stroke="#E7A94C" stroke-width="4"/>
      <line x1="100" y1="55" x2="100" y2="73" stroke="#E7A94C" stroke-width="4"/>
      <line x1="250" y1="165" x2="232" y2="165" stroke="#E7A94C" stroke-width="4"/>
      <line x1="250" y1="165" x2="250" y2="147" stroke="#E7A94C" stroke-width="4"/>
      <rect x="100" y="38" width="80" height="17" fill="#E7A94C"/>
      <text x="140" y="50" text-anchor="middle" class="node-label" style="fill:#0B1B2B; font-weight:700; font-size:10.5px;">box 0.94</text>
    </g>

    <g>
      <rect x="340" y="95" width="130" height="95" fill="none" stroke="#5FA8E8" stroke-width="2"/>
      <line x1="340" y1="95" x2="358" y2="95" stroke="#5FA8E8" stroke-width="4"/>
      <line x1="340" y1="95" x2="340" y2="113" stroke="#5FA8E8" stroke-width="4"/>
      <line x1="470" y1="190" x2="452" y2="190" stroke="#5FA8E8" stroke-width="4"/>
      <line x1="470" y1="190" x2="470" y2="172" stroke="#5FA8E8" stroke-width="4"/>
      <rect x="340" y="78" width="80" height="17" fill="#5FA8E8"/>
      <text x="380" y="90" text-anchor="middle" class="node-label" style="fill:#0B1B2B; font-weight:700; font-size:10.5px;">box 0.88</text>
    </g>

    <g>
      <rect x="560" y="45" width="160" height="150" fill="none" stroke="#E9EEF2" stroke-width="2"/>
      <line x1="560" y1="45" x2="578" y2="45" stroke="#E9EEF2" stroke-width="4"/>
      <line x1="560" y1="45" x2="560" y2="63" stroke="#E9EEF2" stroke-width="4"/>
      <line x1="720" y1="195" x2="702" y2="195" stroke="#E9EEF2" stroke-width="4"/>
      <line x1="720" y1="195" x2="720" y2="177" stroke="#E9EEF2" stroke-width="4"/>
      <rect x="560" y="28" width="80" height="17" fill="#E9EEF2"/>
      <text x="600" y="40" text-anchor="middle" class="node-label" style="fill:#0B1B2B; font-weight:700; font-size:10.5px;">box 0.97</text>
    </g>

    <text x="410" y="240" text-anchor="middle" class="node-label" style="fill:#A9BBCB; font-size:11px;">input frame — localize + classify</text>
  </svg>
</div>

<div class="wrap">

  <section id="definition">
    <div class="section-head">
      <span class="tag">01</span>
      <h2>Definition</h2>
    </div>

    <div class="card">
      <span class="src">Source — IBM</span>
      <blockquote>“Object detection is a technique that uses neural networks to localize and classify objects in images.”</blockquote>
    </div>

    <div class="card">
      <span class="src">Source — Microsoft Azure</span>
      <blockquote>“Object detection is a form of computer vision in which a machine learning model is trained to classify individual instances of objects in an image, and indicate a bounding box that marks its location.”</blockquote>
    </div>

    <div class="thai-def">
      <span class="src">คำแปลภาษาไทย</span>
      Object Detection หรือ การตรวจจับวัตถุ คือ เทคนิคหนึ่งในสาขา Computer Vision ที่ใช้โครงข่ายประสาทเทียม (Neural Network) ในการค้นหา ระบุตำแหน่ง และจำแนกประเภทของวัตถุที่ปรากฏอยู่ในภาพหรือวิดีโอ โดยระบบจะแสดงผลลัพธ์เป็นกรอบสี่เหลี่ยม (Bounding Box) ล้อมรอบวัตถุแต่ละชิ้น พร้อมระบุชนิดและความเชื่อมั่น (Confidence Score) ของการตรวจจับ
    </div>
  </section>

  <section id="ai-explain">
    <div class="section-head">
      <span class="tag">02</span>
      <h2>AI Explanation</h2>
    </div>
    <div class="ai-grid">
      <div class="ai-card">
        <div class="who">ChatGPT · OpenAI</div>
        <p>Object Detection เป็นเทคโนโลยีที่ช่วยให้คอมพิวเตอร์ "มองเห็น" และเข้าใจภาพได้ลึกกว่าการจำแนกภาพทั่วไป เพราะระบุตำแหน่งของวัตถุแต่ละชิ้นในภาพได้ด้วย โดยอาศัยโมเดล Deep Learning เช่น YOLO หรือ Faster R-CNN</p>
        <p>ถูกนำไปใช้อย่างกว้างขวาง เช่น ระบบรักษาความปลอดภัย รถยนต์ไร้คนขับ และการตรวจนับสินค้าในคลัง ช่วยเพิ่มความแม่นยำและลดเวลาที่ต้องใช้แรงงานคน</p>
      </div>
      <div class="ai-card">
        <div class="who">Claude · Anthropic</div>
        <p>Object Detection คือกระบวนการที่ระบบเรียนรู้ที่จะหาตำแหน่งและระบุชนิดของวัตถุในภาพ ผลลัพธ์ออกมาเป็นกรอบสี่เหลี่ยมล้อมรอบวัตถุ พร้อมป้ายกำกับบอกว่าวัตถุนั้นคืออะไร</p>
        <p>ต่างจากการจำแนกภาพที่ตอบเพียงว่า "ภาพนี้คืออะไร" Object Detection ตอบว่า "มีอะไรอยู่ในภาพบ้าง และอยู่ตรงไหน" เหมาะกับงานตรวจนับสินค้าเข้าคลังแบบอัตโนมัติ</p>
      </div>
    </div>
  </section>

  <section id="explanation">
    <div class="section-head">
      <span class="tag">03</span>
      <h2>Explanation</h2>
    </div>
    <p style="color:var(--paper-dim); font-size:15.5px; margin-bottom:28px;">
      Object Detection เป็นสาขาหนึ่งของ Computer Vision ที่มุ่งเน้นการค้นหาตำแหน่ง (Localization) และจำแนกประเภท (Classification) ของวัตถุหลายชิ้นภายในภาพเดียวกันพร้อมกัน โดยอาศัยการเรียนรู้จากชุดข้อมูลภาพจำนวนมากผ่านโครงข่ายประสาทเทียม
    </p>

    <div class="type-list">
      <div class="type-item">
        <div class="type-num">01</div>
        <div>
          <h3>Localization</h3>
          <p>กระบวนการระบุตำแหน่งของวัตถุในภาพ โดยแสดงผลเป็นกรอบสี่เหลี่ยม (Bounding Box) พร้อมพิกัด x, y, ความกว้าง และความสูง</p>
        </div>
      </div>
      <div class="type-item">
        <div class="type-num">02</div>
        <div>
          <h3>Classification</h3>
          <p>กระบวนการจำแนกว่าวัตถุที่ตรวจพบเป็นวัตถุประเภทใด พร้อมค่าความเชื่อมั่น (Confidence Score)</p>
        </div>
      </div>
      <div class="type-item">
        <div class="type-num">03</div>
        <div>
          <h3>Two-Stage Detectors (R-CNN, Faster R-CNN)</h3>
          <p>ทำงานสองขั้นตอน คือ เสนอบริเวณที่น่าจะมีวัตถุก่อน แล้วจึงจำแนกประเภทในขั้นถัดไป ให้ความแม่นยำสูงแต่ประมวลผลช้ากว่า</p>
        </div>
      </div>
      <div class="type-item">
        <div class="type-num">04</div>
        <div>
          <h3>One-Stage Detectors (YOLO, SSD)</h3>
          <p>ตรวจจับตำแหน่งและจำแนกประเภทวัตถุในขั้นตอนเดียว ทำให้ประมวลผลรวดเร็ว เหมาะกับงานแบบเรียลไทม์</p>
        </div>
      </div>
    </div>
  </section>

  <section id="examples">
    <div class="section-head">
      <span class="tag">04</span>
      <h2>ตัวอย่างการใช้งาน</h2>
    </div>
    <div class="pill-row">
      <span class="pill">YOLO</span>
      <span class="pill">Faster R-CNN</span>
      <span class="pill">SSD</span>
      <span class="pill">OpenCV</span>
      <span class="pill">Azure Computer Vision</span>
      <span class="pill">Google Cloud Vision API</span>
      <span class="pill">ระบบตรวจนับสินค้าเข้าคลัง</span>
      <span class="pill">รถยนต์ไร้คนขับ</span>
    </div>
  </section>

  <section id="benefits">
    <div class="section-head">
      <span class="tag">05</span>
      <h2>Benefits</h2>
    </div>
    <ul class="benefits">
      <li>เพิ่มความแม่นยำในการระบุและนับจำนวนวัตถุในภาพ</li>
      <li>ลดการทำงานซ้ำซ้อนที่ต้องใช้แรงงานคนตรวจสอบ</li>
      <li>ประมวลผลได้แบบเรียลไทม์ เหมาะกับงานที่ต้องการความรวดเร็ว</li>
      <li>รองรับการตรวจจับวัตถุหลายชิ้นพร้อมกันในภาพเดียว</li>
      <li>นำไปประยุกต์ใช้ได้หลากหลายอุตสาหกรรม</li>
      <li>ทำงานร่วมกับไลบรารีโอเพนซอร์ส เช่น OpenCV ได้อย่างมีประสิทธิภาพ</li>
    </ul>
  </section>

  <section id="references">
    <div class="section-head">
      <span class="tag">06</span>
      <h2>References</h2>
    </div>
    <div class="refs">
      <a href="https://www.ibm.com/think/topics/object-detection" target="_blank">→ IBM — What is Object Detection?</a>
      <a href="https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-object-detection" target="_blank">→ Microsoft Learn — Object Detection (Azure AI Vision)</a>
    </div>
  </section>

  <footer>PREPARATION FOR IT INNOVATION PROJECT · KEYWORD DOSSIER — OBJECT DETECTION</footer>
</div>

</body>
</html>
