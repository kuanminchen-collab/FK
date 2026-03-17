<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>真愛e甸園・台灣真愛家庭協會</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;600&family=Noto+Sans+TC:wght@300;400;500&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'Noto Sans TC', sans-serif;
  background: #ede4da;
  color: #2d1a0e;
  display: flex;
  justify-content: center;
  padding: 32px 16px 48px;
}

.page {
  max-width: 640px;
  width: 100%;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 12px 48px rgba(61, 28, 8, 0.18);
}

/* HERO */
.hero {
  background: linear-gradient(158deg, #2e1508 0%, #7B3E1A 52%, #bf5e28 100%);
  padding: 56px 44px 48px;
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute;
  top: -60px; right: -60px;
  width: 280px; height: 280px;
  border-radius: 50%;
  background: rgba(255,255,255,0.04);
}
.hero::after {
  content: '';
  position: absolute;
  bottom: -80px; left: -40px;
  width: 220px; height: 220px;
  border-radius: 50%;
  background: rgba(245,200,138,0.06);
}
.eyebrow {
  font-size: 10px;
  letter-spacing: 4px;
  color: #f5c88a;
  text-transform: uppercase;
  margin-bottom: 16px;
  font-weight: 400;
  position: relative;
}
.hero-title {
  font-family: 'Noto Serif TC', serif;
  font-size: 44px;
  font-weight: 600;
  color: #fff;
  line-height: 1.2;
  margin-bottom: 6px;
  position: relative;
}
.hero-subtitle {
  font-family: 'Noto Serif TC', serif;
  font-size: 16px;
  color: #f5c88a;
  margin-bottom: 26px;
  letter-spacing: 1.5px;
  position: relative;
}
.hero-desc {
  font-size: 13.5px;
  color: rgba(255,255,255,0.8);
  line-height: 2.0;
  max-width: 500px;
  position: relative;
}
.hero-badge {
  display: inline-block;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.2);
  color: #fff;
  font-size: 11px;
  padding: 6px 18px;
  border-radius: 20px;
  margin-top: 24px;
  letter-spacing: 0.5px;
  position: relative;
}

.accent-bar {
  height: 4px;
  background: linear-gradient(90deg, #bf5e28, #f5c88a 50%, #bf5e28);
}

/* SECTIONS */
.section {
  padding: 36px 44px;
  background: #fff;
  border-bottom: 1px solid #e8d5c4;
}
.section.alt { background: #fff9f5; }
.sec-label {
  font-size: 9.5px;
  letter-spacing: 3.5px;
  color: #bf5e28;
  text-transform: uppercase;
  font-weight: 500;
  margin-bottom: 20px;
}

/* STEPS */
.steps { list-style: none; }
.step {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  padding: 15px 0;
  border-bottom: 1px solid #edddd0;
}
.step:last-child { border-bottom: none; }
.step-num {
  width: 30px; height: 30px;
  border-radius: 50%;
  background: #7B3E1A;
  color: #fff;
  font-size: 13px;
  font-weight: 500;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 1px;
}
.step-title { font-size: 14px; font-weight: 500; color: #2d1a0e; margin-bottom: 5px; }
.step-desc { font-size: 13px; color: #6b5243; line-height: 1.85; }

.line-box {
  background: #fff3e8;
  border: 1px solid #e8c9aa;
  border-radius: 8px;
  padding: 12px 16px;
  margin-top: 10px;
  font-size: 13px;
  color: #5a3a20;
  line-height: 1.85;
}
.line-box strong { color: #bf5e28; font-weight: 500; }
.line-box a { color: #bf5e28; font-weight: 500; text-decoration: none; }
.line-box a:hover { text-decoration: underline; }

/* FLOW */
.flow-list { list-style: none; }
.flow-item {
  display: flex;
  gap: 14px;
  align-items: flex-start;
  padding: 15px 0;
  border-bottom: 1px solid #edddd0;
}
.flow-item:last-child { border-bottom: none; }
.flow-dot {
  width: 10px; height: 10px;
  border-radius: 50%;
  background: #bf5e28;
  flex-shrink: 0;
  margin-top: 5px;
}
.flow-title { font-size: 14px; font-weight: 500; color: #2d1a0e; margin-bottom: 5px; }
.flow-desc { font-size: 13px; color: #6b5243; line-height: 1.85; }

.course-card {
  background: #fff3e8;
  border-left: 3px solid #bf5e28;
  border-radius: 0 8px 8px 0;
  padding: 13px 16px;
  margin-top: 10px;
}
.course-card p { font-size: 12px; color: #8a6a55; line-height: 1.7; margin-bottom: 5px; }
.course-card a { font-size: 12px; color: #bf5e28; word-break: break-all; text-decoration: none; }
.course-card a:hover { text-decoration: underline; }

/* PRICING */
.fee-free {
  background: #fff3e8;
  border: 1px solid #e8c9aa;
  border-radius: 8px;
  padding: 12px 18px;
  font-size: 13.5px;
  color: #7B3E1A;
  font-weight: 500;
  margin-bottom: 16px;
}
.fee-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 10px;
}
.fee-card {
  background: #fff9f5;
  border: 1.5px solid #e8d5c4;
  border-radius: 10px;
  padding: 18px 12px;
  text-align: center;
}
.fee-card.top { background: #7B3E1A; border-color: #7B3E1A; }
.fee-nth { font-size: 10.5px; letter-spacing: 1px; color: #bf5e28; font-weight: 500; margin-bottom: 9px; }
.fee-card.top .fee-nth { color: #f5c88a; }
.fee-amt { font-family: 'Noto Serif TC', serif; font-size: 26px; font-weight: 600; color: #2d1a0e; line-height: 1; }
.fee-unit { font-size: 13px; font-weight: 400; }
.fee-card.top .fee-amt { color: #fff; }
.fee-note { font-size: 10.5px; color: #8a6a55; margin-top: 6px; }
.fee-card.top .fee-note { color: rgba(255,255,255,0.55); }

/* NOTICE */
.notice-section { padding: 32px 44px; background: #3B1F0A; }
.notice-label {
  font-size: 9.5px;
  letter-spacing: 3.5px;
  color: #f5c88a;
  text-transform: uppercase;
  font-weight: 500;
  margin-bottom: 18px;
}
.notice-list { list-style: none; }
.notice-item {
  display: flex;
  gap: 10px;
  font-size: 13px;
  color: rgba(255,255,255,0.73);
  line-height: 1.85;
  padding: 9px 0;
  border-bottom: 1px solid rgba(255,255,255,0.07);
}
.notice-item:last-child { border-bottom: none; }
.notice-arrow { color: #f5c88a; flex-shrink: 0; margin-top: 1px; }

/* FOOTER */
.footer {
  padding: 22px 44px;
  background: #2d1a0e;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
}
.footer-name { font-family: 'Noto Serif TC', serif; font-size: 13.5px; color: #f5c88a; }
.footer-tel { font-size: 12.5px; color: rgba(255,255,255,0.6); letter-spacing: 0.5px; }
</style>
</head>
<body>
<div class="page">

  <!-- HERO -->
  <div class="hero">
    <div class="eyebrow">Taiwan Family Keepers Association</div>
    <div class="hero-title">真愛 e 甸園</div>
    <div class="hero-subtitle">單身聯誼・專業配對服務</div>
    <div class="hero-desc">台灣真愛家庭協會為年滿 28–49 歲的單身男女，提供量身訂製的媒合系統與專業協談服務。有別於一般聯誼配對，協會以專業角度針對雙方的經濟條件、興趣、原生家庭排行、個性、家庭期待等面向進行深度分析，以提高配對後的契合度。</div>
    <div class="hero-badge">配對服務完全免費 · 年齡 28–49 歲</div>
  </div>

  <div class="accent-bar"></div>

  <!-- 報名流程 -->
  <div class="section">
    <div class="sec-label">報名流程</div>
    <ul class="steps">
      <li class="step">
        <div class="step-num">1</div>
        <div>
          <div class="step-title">填寫真愛 e 甸園表單</div>
          <div class="step-desc">包含個人自我介紹、戀愛履歷、婚姻藍圖三大部分，讓協會全面了解您的狀況與期待。</div>
        </div>
      </li>
      <li class="step">
        <div class="step-num">2</div>
        <div>
          <div class="step-title">加入官方 Line 並回覆確認</div>
          <div class="step-desc">加入後請回覆「真愛e甸園」，完成後協會即開始為您進行配對。</div>
          <div class="line-box">
            Line ID：<strong>@fk1234</strong><br>
            或直接點擊連結加入：<a href="https://bit.ly/3gizZtX" target="_blank">https://bit.ly/3gizZtX</a>
          </div>
        </div>
      </li>
    </ul>
  </div>

  <!-- 配對與協談 -->
  <div class="section alt">
    <div class="sec-label">配對與協談</div>
    <ul class="flow-list">
      <li class="flow-item">
        <div class="flow-dot"></div>
        <div>
          <div class="flow-title">配對完成通知</div>
          <div class="flow-desc">協會將提供對方的年齡、工作等基本資料，待雙方確認意願後再進行下一步。</div>
        </div>
      </li>
      <li class="flow-item">
        <div class="flow-dot"></div>
        <div>
          <div class="flow-title">60 分鐘實體協談</div>
          <div class="flow-desc">雙方確認意願並完成繳費後，將安排老師陪同進行 60 分鐘實體協談及個人量表分析，幫助雙方更深入地認識彼此。</div>
        </div>
      </li>
      <li class="flow-item">
        <div class="flow-dot"></div>
        <div>
          <div class="flow-title">協談結束，自行安排後續</div>
          <div class="flow-desc">協談結束後，雙方可自行安排後續聯繫與互動。</div>
        </div>
      </li>
      <li class="flow-item">
        <div class="flow-dot"></div>
        <div>
          <div class="flow-title">延伸課程【交友戀愛方程式】</div>
          <div class="flow-desc">根據協會過往經驗，另提供此課程協助以婚姻為前提的認真交往，有興趣者歡迎進一步了解。</div>
          <div class="course-card">
            <p>點閱以下連結或直接與協會聯繫洽詢：</p>
            <a href="https://www.familykeepers.org.tw/edcontent.php?lang=tw&tb=2&id=3577&cid=367" target="_blank">familykeepers.org.tw → 交友戀愛方程式課程詳情</a>
          </div>
        </div>
      </li>
    </ul>
  </div>

  <!-- 服務費用 -->
  <div class="section">
    <div class="sec-label">服務費用</div>
    <div class="fee-free">✦ 配對服務免費，成功進入協談後依次數收費</div>
    <div class="fee-grid">
      <div class="fee-card top">
        <div class="fee-nth">第 1 次協談</div>
        <div class="fee-amt">800<span class="fee-unit"> 元</span></div>
        <div class="fee-note">協談費用</div>
      </div>
      <div class="fee-card">
        <div class="fee-nth">第 2 次協談</div>
        <div class="fee-amt">700<span class="fee-unit"> 元</span></div>
        <div class="fee-note">協談費用</div>
      </div>
      <div class="fee-card">
        <div class="fee-nth">第 3 次以後</div>
        <div class="fee-amt">600<span class="fee-unit"> 元</span></div>
        <div class="fee-note">每次協談費用</div>
      </div>
    </div>
  </div>

  <!-- 注意事項 -->
  <div class="notice-section">
    <div class="notice-label">注意事項</div>
    <ul class="notice-list">
      <li class="notice-item">
        <span class="notice-arrow">▸</span>
        <span>填寫本表單即表示您同意本協會依配對服務目的使用您的個人資料，協會將嚴格保護您的隱私。</span>
      </li>
      <li class="notice-item">
        <span class="notice-arrow">▸</span>
        <span>表單內容請務必謹慎誠實填寫，若因填寫資料不實而衍生之相關問題，由填寫者自行負責。</span>
      </li>
      <li class="notice-item">
        <span class="notice-arrow">▸</span>
        <span>配對作業時間因人而異，一旦有合適對象，協會將立即透過 Line 通知您。</span>
      </li>
      <li class="notice-item">
        <span class="notice-arrow">▸</span>
        <span>繳費後若自行取消預約，恕無法退費，敬請確認時間後再完成報名，謝謝您的配合。</span>
      </li>
    </ul>
  </div>

  <!-- Footer -->
  <div class="footer">
    <div class="footer-name">台灣真愛家庭協會</div>
    <div class="footer-tel">電話：(02) 8732-8019</div>
  </div>

</div>
</body>
</html>
