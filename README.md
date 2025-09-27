<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Tiger GPT — ستوديو تطبيقات</title>
  <meta name="description" content="Tiger GPT — ستوديو لتطوير تطبيقات ومواقع باستخدام HTML, CSS, JavaScript." />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#ff7a18;--muted:#9aa4b2;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box;font-family: Inter, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#061021 0%, var(--bg) 100%);color:#e6eef6}
    .container{max-width:1100px;margin:0 auto;padding:28px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:10px 0}
    .brand{display:flex;align-items:center;gap:12px}
    .logo img{width:48px;height:48px;border-radius:10px;object-fit:cover}
    nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-size:15px}
    .hero{display:flex;gap:28px;align-items:center;padding:36px 0}
    .hero-left{flex:1}
    h1{font-size:36px;margin:0 0 8px 0}
    p.lead{margin:0 0 18px 0;color:var(--muted);line-height:1.6}
    .cta{display:inline-block;padding:12px 18px;border-radius:10px;background:var(--accent);color:#061021;text-decoration:none;font-weight:700}
    .secondary{display:inline-block;padding:10px 16px;border-radius:10px;background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);text-decoration:none;margin-left:12px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:14px;padding:18px;box-shadow:0 6px 20px rgba(2,6,23,0.6)}
    .hero-right{width:420px}
    .mockup{background:linear-gradient(180deg,#081427,#0f2434);border-radius:12px;padding:14px}
    .device{width:100%;height:260px;border-radius:8px;background:#000;display:flex;align-items:center;justify-content:center}
    .device img{max-width:100%;max-height:100%;object-fit:contain;border-radius:8px}
    .services{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:28px}
    .service{padding:16px;border-radius:10px;background:var(--glass);border:1px solid rgba(255,255,255,0.02)}
    .service h3{margin:0 0 8px 0}
    .features{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:28px}
    footer{margin-top:40px;padding:26px 0;color:var(--muted);display:flex;justify-content:space-between;align-items:center}
    form{display:flex;flex-direction:column;gap:10px}
    input,textarea{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px;border-radius:8px;color:inherit}
    textarea{min-height:110px}
    @media (max-width:900px){.hero{flex-direction:column}.hero-right{width:100%}.services{grid-template-columns:1fr}.features{grid-template-columns:1fr}}
  </style>
</head>
<body dir="rtl">
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo"><img src="https://i.imgur.com/66c7a5h.png" alt="logo"></div>
        <div>
          <div style="font-weight:700">Tiger GPT</div>
          <div style="font-size:12px;color:var(--muted)">ستوديو لتطوير تطبيقات ومواقع</div>
        </div>
      </div>
      <nav>
        <a href="#services">الخدمات</a>
        <a href="#work">أعمالنا</a>
        <a href="#contact">تواصل</a>
      </nav>
    </header>

    <section class="hero">
      <div class="hero-left">
        <h1>نحن الأفضل في صناعة التطبيقات</h1>
        <p class="lead">اسم قناتنا Aura Didouha. صنعنا بوت تفاعلي يدعى المورس — إذا تريد أن نرسله لك، اكتب لنا في التعليقات وأترك إيميلك، وسوف نرسله لك بإذن الله. شكرا لكم. — داهو الوغو</p>
        <a class="cta" href="#contact">احجز استشارة</a>
        <a class="secondary" href="#services">اطلع على خدماتنا</a>

        <div class="card" style="margin-top:18px">
          <strong>سريع للـ MVP</strong>
          <p style="margin:8px 0 0;color:var(--muted);font-size:14px">نقترح نموذج أولي يعمل خلال 2-4 أسابيع، ثم نطوّره خطوة بخطوة حسب ملاحظات المستخدمين.</p>
        </div>

        <div class="services" id="services">
          <div class="service card">
            <h3>تطبيقات موبايل</h3>
            <p style="color:var(--muted)">Flutter / React Native أو تطبيقات سكريبتية بـ JavaScript.</p>
          </div>
          <div class="service card">
            <h3>واجهات ويب</h3>
            <p style="color:var(--muted)">تطبيقات ويب تفاعلية باستخدام React, Next.js أو Vanilla JS حسب الحاجة.</p>
          </div>
          <div class="service card">
            <h3>تصميم UI/UX</h3>
            <p style="color:var(--muted)">تصاميم سهلة الاستخدام تركز على تحويل الزوار إلى مستخدمين.</p>
          </div>
        </div>
      </div>

      <div class="hero-right">
        <div class="mockup card">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
            <div style="font-weight:700">Tiger GPT</div>
            <div style="font-size:12px;color:var(--muted)">نسخة معاينة</div>
          </div>
          <div class="device">
            <img src="https://i.imgur.com/gQYujL8.png" alt="Tiger GPT Mockup">
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <strong>لماذا تختارنا؟</strong>
          <ul style="margin:8px 0 0 14px;color:var(--muted)">
            <li>تسليم سريع ومؤسسي.</li>
            <li>كود نظيف يمكن صيانته.</li>
            <li>دعم بعد الإطلاق.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="features" id="work">
      <div class="card">
        <h3>أمثلة أعمال</h3>
        <p style="color:var(--muted)">ونصنع أيضا لوغوهات وبوتات تُحضِّر لك الأخبار التي تحدث حول العالم — كل شيء يوجد مع Tiger GPT.</p>
      </div>
      <div class="card" id="contact">
        <h3>تواصل معنا</h3>
        <form onsubmit="return handleContact(event)">
          <input id="name" placeholder="الاسم" required />
          <input id="email" placeholder="البريد الإلكتروني" type="email" required />
          <textarea id="message" placeholder="أخبرنا باختصار عن مشروعك" required></textarea>
          <button type="submit" class="cta">أرسل رسالة</button>
        </form>
        <p style="color:var(--muted);font-size:13px;margin-top:10px">صنعنا بوت تفاعلي يُدعى المورس — إذا تريد أن نرسله لك، اكتب تعليقًا واترك إيميلك أو راسلنا على <strong>didoudidouha0@gmail.com</strong>. شكرا لكم. — داهو الوغو</p>
      </div>
    </section>

    <footer>
      <div>© <strong>Tiger GPT</strong> — ستوديو تطبيقات</div>
      <div style="text-align:left;color:var(--muted);font-size:13px">HTML • CSS • JavaScript</div>
    </footer>
  </div>

  <script>
    function handleContact(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();
      const subject = encodeURIComponent('طلب تواصل من ' + name);
      const body = encodeURIComponent(`الاسم: ${name}\nالبريد: ${email}\n\n${message}`);
      window.location.href = `mailto:didoudidouha0@gmail.com?subject=${subject}&body=${body}`;
      return false;
    }
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click',function(ev){
        ev.preventDefault();
        const id = this.getAttribute('href').slice(1);
        const el = document.getElementById(id);
        if(el) el.scrollIntoView({behavior:'smooth',block:'start'});
      });
    });
  </script>
</body>
</html>
