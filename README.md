body {
  font-family: 'Tajawal', 'Fredoka', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
  background: linear-gradient(180deg, #67D5FF 0%, #B8EEFF 52%, #7CE063 52%, #47B840 100%);
  position: relative;
  color: #2b2b2b;
}

/* خلفية المشهد (الطفل يلعب في الحديقة) */
.scene-bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  overflow: hidden;
}

.scene-bg svg {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* الشريط العلوي */
.top-bar {
  position: relative;
  z-index: 10;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 20px;
}

.brand-badge {
  background: rgba(255, 255, 255, 0.92);
  border: 4px solid #FFB703;
  border-radius: 50px;
  padding: 8px 22px;
  font-size: 1.5rem;
  font-weight: 900;
  color: #FF595E;
  box-shadow: 0 6px 0 #E09F00;
  display: flex;
  align-items: center;
  gap: 8px;
}

.controls {
  display: flex;
  gap: 10px;
}

.ctrl-btn {
  background: rgba(255, 255, 255, 0.95);
  border: 3px solid #1982C4;
  border-radius: 50px;
  padding: 8px 16px;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 700;
  color: #1982C4;
  cursor: pointer;
  box-shadow: 0 4px 0 #125E8E;
  transition: transform 0.1s;
}

.ctrl-btn:active {
  transform: translateY(3px);
  box-shadow: 0 1px 0 #125E8E;
}

/* شاشة اختيار اللغة عند أول تشغيل */
.lang-overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgba(25, 130, 196, 0.85);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.lang-card {
  background: #fff;
  border: 6px solid #FFCA3A;
  border-radius: 36px;
  padding: 36px 28px;
  max-width: 480px;
  width: 100%;
  text-align: center;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.25);
  animation: popIn 0.4s ease;
}

.lang-card h1 {
  font-size: 2.3rem;
  color: #FF595E;
  margin-bottom: 10px;
}

.lang-card p {
  font-size: 1.2rem;
  color: #555;
  margin-bottom: 24px;
  font-weight: 700;
}

.lang-options {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.lang-btn {
  border: none;
  border-radius: 22px;
  padding: 16px;
  font-family: inherit;
  font-size: 1.35rem;
  font-weight: 900;
  color: #fff;
  cursor: pointer;
  transition: transform 0.15s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.lang-btn:active { transform: scale(0.96); }
.lang-ar { background: #2EC4B6; box-shadow: 0 6px 0 #1F9489; }
.lang-en { background: #FF595E; box-shadow: 0 6px 0 #C83E42; }
.lang-fr { background: #6A4C93; box-shadow: 0 6px 0 #4B336B; }

/* المحتوى الرئيسي */
.main-container {
  position: relative;
  z-index: 5;
  max-width: 1000px;
  margin: 0 auto;
  padding: 10px 20px 50px;
  text-align: center;
}

.hero-title {
  background: rgba(255, 255, 255, 0.88);
  display: inline-block;
  padding: 12px 30px;
  border-radius: 30px;
  font-size: 2rem;
  font-weight: 900;
  color: #1982C4;
  margin-bottom: 28px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
  border: 4px solid #fff;
}

/* شبكة الأيقونات الخمس الرئيسية */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 20px;
  max-width: 900px;
  margin: 0 auto;
}

.menu-card {
  background: #fff;
  border-radius: 30px;
  padding: 24px 16px;
  cursor: pointer;
  border: 5px solid #fff;
  box-shadow: 0 10px 0 rgba(0, 0, 0, 0.14);
  transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.menu-card:hover { transform: translateY(-8px) scale(1.03); }
.menu-card:active { transform: translateY(4px) scale(0.97); }

.menu-icon {
  font-size: 4rem;
  line-height: 1;
  filter: drop-shadow(0 6px 6px rgba(0,0,0,0.12));
}

.menu-label {
  font-size: 1.5rem;
  font-weight: 900;
  color: #fff;
  padding: 6px 18px;
  border-radius: 20px;
  width: 100%;
}

.cat-letters { background: #FFF0F0; border-color: #FF595E; }
.cat-letters .menu-label { background: #FF595E; }

.cat-numbers { background: #EEF8FF; border-color: #1982C4; }
.cat-numbers .menu-label { background: #1982C4; }

.cat-colors { background: #FFF9E6; border-color: #FFB703; }
.cat-colors .menu-label { background: #FFB703; }

.cat-animals { background: #EEFFF4; border-color: #2EC4B6; }
.cat-animals .menu-label { background: #2EC4B6; }

.cat-plants { background: #F4FBE9; border-color: #67B93E; }
.cat-plants .menu-label { background: #67B93E; }

/* شاشة عرض عناصر القسم */
.section-view {
  display: none;
  animation: popIn 0.35s ease;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.back-btn {
  background: #FF595E;
  color: #fff;
  border: 4px solid #fff;
  border-radius: 50px;
  padding: 10px 24px;
  font-family: inherit;
  font-size: 1.2rem;
  font-weight: 900;
  cursor: pointer;
  box-shadow: 0 5px 0 #C83E42;
}

.back-btn:active {
  transform: translateY(3px);
  box-shadow: 0 2px 0 #C83E42;
}

.section-title {
  background: rgba(255, 255, 255, 0.92);
  padding: 10px 28px;
  border-radius: 50px;
  font-size: 1.8rem;
  font-weight: 900;
  color: #333;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.1);
}

.items-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(115px, 1fr));
  gap: 16px;
}

.item-tile {
  background: #fff;
  border-radius: 26px;
  padding: 18px 10px;
  cursor: pointer;
  border: 5px solid #FFCA3A;
  box-shadow: 0 7px 0 rgba(0, 0, 0, 0.12);
  transition: transform 0.15s;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 120px;
}

.item-tile:hover { transform: scale(1.06); }
.item-tile:active { transform: scale(0.92); }

.item-symbol {
  font-size: 3rem;
  font-weight: 900;
  line-height: 1.1;
}

.color-circle {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 4px solid #fff;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

.item-name {
  font-size: 1.15rem;
  font-weight: 700;
  color: #333;
}

/* النطق المكبّر عند الضغط */
.speak-toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%) scale(0);
  z-index: 50;
  background: #fff;
  border: 5px solid #FF595E;
  border-radius: 40px;
  padding: 12px 32px;
  font-size: 2rem;
  font-weight: 900;
  color: #FF595E;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
  transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
  pointer-events: none;
}

.speak-toast.show {
  transform: translateX(-50%) scale(1);
}

/* نجوم الاحتفال */
.star-burst {
  position: fixed;
  font-size: 1.8rem;
  pointer-events: none;
  z-index: 90;
  animation: flyStar 0.7s ease-out forwards;
}

@keyframes flyStar {
  0% { transform: translate(0, 0) scale(1); opacity: 1; }
  100% { transform: translate(var(--tx), var(--ty)) scale(0.4); opacity: 0; }
}

@keyframes popIn {
  from { opacity: 0; transform: scale(0.9); }
  to { opacity: 1; transform: scale(1); }
}
