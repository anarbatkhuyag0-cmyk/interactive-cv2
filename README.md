<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Anar Batkhuyag — CV</title>
  <meta name="description" content="Interactive CV — Anar Batkhuyag" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#f6f8fb; --card:#ffffff; --muted:#6b7280; --accent:#0f62fe;
      --glass: rgba(255,255,255,0.6);
    }
    [data-theme="dark"]{
      --bg:#0b1020; --card:#0f1724; --muted:#9aa4b2; --accent:#4f7cff; --glass: rgba(255,255,255,0.03);
    }

    html,body{height:100%; margin:0; font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial; background:var(--bg); color:var(--muted); -webkit-font-smoothing:antialiased;}
    .container{max-width:1000px; margin:36px auto; padding:28px;}
    header{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:18px;}
    .brand{display:flex;align-items:center;gap:12px}
    .avatar{width:64px;height:64px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#8ab3ff);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:20px}
    h1{margin:0;font-size:20px;color:var(--card);font-weight:700}
    .role{font-size:13px;color:var(--muted);margin-top:2px}
    nav{display:flex;gap:8px;align-items:center}
    .btn{background:var(--card);border-radius:8px;padding:8px 12px;border:1px solid rgba(0,0,0,0.06);cursor:pointer;font-weight:600;color:var(--muted)}
    .btn.secondary{background:transparent;border:1px solid rgba(255,255,255,0.04)}
    .grid{display:grid;grid-template-columns:320px 1fr;gap:20px;margin-top:12px}
    aside{background:var(--card);padding:18px;border-radius:14px;box-shadow:0 6px 20px rgba(2,6,23,0.06)}
    main{background:var(--card);padding:22px;border-radius:14px;box-shadow:0 6px 20px rgba(2,6,23,0.04)}
    .section{margin-bottom:18px}
    .muted{color:var(--muted);font-size:14px}
    .profile-text{color:var(--muted);font-size:14px;line-height:1.5}
    .contact-item{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px dashed rgba(0,0,0,0.04)}
    .skill{margin:10px 0}
    .skill .label{display:flex;justify-content:space-between;font-weight:600;color:var(--muted);font-size:13px}
    .bar{height:10px;border-radius:999px;background:linear-gradient(90deg,rgba(0,0,0,0.06),rgba(0,0,0,0.02));margin-top:6px;overflow:hidden}
    .bar > i{height:100%;display:block;border-radius:999px;background:linear-gradient(90deg,var(--accent), #8ab3ff);width:50%}
    .timeline{border-left:2px solid rgba(0,0,0,0.06);padding-left:18px}
    .event{margin-bottom:18px;position:relative;padding-left:12px}
    .event:before{content:"";position:absolute;left:-18px;top:6px;width:12px;height:12px;border-radius:999px;background:var(--accent)}
    .title{font-weight:700;color:var(--muted)}
    .small{font-size:13px;color:var(--muted)}
    .tag{display:inline-block;padding:6px 8px;border-radius:999px;background:rgba(15,98,254,0.08);font-weight:600;color:var(--accent);font-size:12px}
    footer{margin-top:22px;text-align:center;color:var(--muted);font-size:13px}

    /* responsive */
    @media (max-width:880px){ .grid{grid-template-columns:1fr;}.avatar{width:56px;height:56px} header{gap:8px}}
    a.link{color:var(--accent);text-decoration:none;font-weight:600}
    /* small UI */
    .top-row{display:flex;gap:10px;align-items:center;justify-content:space-between}
    .download{display:inline-flex;gap:8px;align-items:center}
    .hidden-mobile{display:inline}
    @media (max-width:520px){ .hidden-mobile{display:none} }
  </style>
</head>
<body>
  <div class="container" id="page">
    <header>
      <div class="brand">
        <div class="avatar">AB</div>
        <div>
          <h1>Anar Batkhuyag</h1>
          <div class="role muted">Multilingual professional — Translation, Field engineering, Tours & hospitality</div>
        </div>
      </div>

      <nav>
        <button class="btn" id="themeToggle" aria-label="Toggle theme">Toggle theme</button>
        <a class="btn" href="#contact">Contact</a>
        <a class="btn" id="downloadBtn" href="ANAR_BATkhuyag_CV.pdf" download>Download CV</a>
      </nav>
    </header>

    <div class="grid">
      <!-- left sidebar -->
      <aside>
        <div class="section">
          <div class="muted" style="font-weight:700">Profile</div>
          <p class="profile-text">
            Gained diverse experience across various fields, committing fully to my work and continuously learning new skills. Quickly adapt to new environments and embrace challenges, viewing mistakes as valuable learning opportunities. Strong team-player, builds positive relationships. (source: uploaded CV). :contentReference[oaicite:1]{index=1}
          </p>
        </div>

        <div class="section">
          <div class="muted" style="font-weight:700">Contact</div>
          <div class="contact-item"><span class="small">Email</span><span id="email">email@example.com</span></div>
          <div class="contact-item"><span class="small">Phone</span><span id="phone">+421 00 000 000</span></div>
          <div class="contact-item"><span class="small">Address</span><span id="address">Bratislava, Slovakia</span></div>
        </div>

        <div class="section">
          <div class="muted" style="font-weight:700">Skills</div>
          <div class="skill">
            <div class="label"><span>Microsoft PowerPoint</span><span class="small">80%</span></div>
            <div class="bar"><i style="width:80%"></i></div>
          </div>
          <div class="skill">
            <div class="label"><span>Microsoft Word</span><span class="small">85%</span></div>
            <div class="bar"><i style="width:85%"></i></div>
          </div>
          <div class="skill">
            <div class="label"><span>Translation (CH↔MN)</span><span class="small">90%</span></div>
            <div class="bar"><i style="width:90%"></i></div>
          </div>
        </div>

        <div class="section">
          <div class="muted" style="font-weight:700">Languages</div>
          <div class="small" style="margin-top:8px">
            Mongolian — Native<br>
            Chinese — HSK 6<br>
            English — IELTS 6.5
          </div>
        </div>
      </aside>

      <!-- main content -->
      <main>
        <div class="top-row" style="margin-bottom:14px">
          <div>
            <span class="tag">Available: 2023–present</span>
          </div>
          <div class="download">
            <a class="link" href="#contact">Hire / Contact</a>
            <span style="width:12px"></span>
          </div>
        </div>

        <section class="section" id="experience">
          <h3 class="muted" style="margin-top:0">Work Experience</h3>
          <div class="timeline">
            <div class="event">
              <div class="title">Field Engineer — Tavtaanai Coal LLC</div>
              <div class="small">2021 — 2022</div>
              <p class="profile-text small">Managed and coordinated daily operations in the mining field, overseeing the deployment and utilization of heavy machinery such as dump trucks, excavators, and loaders. :contentReference[oaicite:2]{index=2}</p>
            </div>

            <div class="event">
              <div class="title">Tour Guide — New Juulchin tour agency</div>
              <div class="small">2020 — 2021</div>
              <p class="profile-text small">Led guided tours, provided engaging presentations, and researched sites, cultures and histories. :contentReference[oaicite:3]{index=3}</p>
            </div>

            <div class="event">
              <div class="title">Translator — Sharyn Gol JSC (summer job)</div>
              <div class="small">2020</div>
              <p class="profile-text small">Translated engineering documents and technical reports between Chinese and Mongolian for mining/industrial contexts. :contentReference[oaicite:4]{index=4}</p>
            </div>

            <div class="event">
              <div class="title">Reception — Toyoko INN Hotel</div>
              <div class="small">2019 — 2020</div>
              <p class="profile-text small">Front desk, guest check-in/check-out, guest assistance. :contentReference[oaicite:5]{index=5}</p>
            </div>
          </div>
        </section>

        <section class="section" id="education">
          <h3 class="muted">Education</h3>
          <div class="event">
            <div class="title">EUBA — Economic University of Bratislava</div>
            <div class="small">International Trade, 2017 — 2019</div>
            <p class="profile-text small">Studied business/communication topics. :contentReference[oaicite:6]{index=6}</p>
          </div>

          <div class="event">
            <div class="title">SISU — Shanghai International Studies University</div>
            <div class="small">Language studies</div>
            <p class="profile-text small">Chinese study and language immersion. :contentReference[oaicite:7]{index=7}</p>
          </div>
        </section>

        <section class="section" id="interest">
          <h3 class="muted">Interests</h3>
          <p class="profile-text small">Chess, billiards, geography — and continuous learning. :contentReference[oaicite:8]{index=8}</p>
        </section>

        <section class="section" id="contact">
          <h3 class="muted">Contact & Quick CV actions</h3>
          <p class="profile-text small">Update the contact details in the left column. Use the Download CV button to provide the PDF from your website or repo.</p>

          <div style="margin-top:12px">
            <a class="btn" id="mailtoBtn" href="mailto:email@example.com?subject=Job%20Opportunity%20—%20Anar%20Batkhuyag">Email me</a>
            <button class="btn secondary" id="printBtn" onclick="window.print()">Print CV</button>
          </div>
        </section>

        <footer>
          Built from your uploaded CV. :contentReference[oaicite:9]{index=9} — Editable HTML — deploy with GitHub Pages (instructions below).
        </footer>
      </main>
    </div>
  </div>

  <script>
    // theme toggle & remember
    (function(){
      const root = document.documentElement;
      const btn = document.getElementById('themeToggle');
      const stored = localStorage.getItem('theme');
      if(stored) document.documentElement.setAttribute('data-theme', stored);
      btn.addEventListener('click', () => {
        const current = document.documentElement.getAttribute('data-theme');
        const next = current === 'dark' ? '' : 'dark';
        if(next) document.documentElement.setAttribute('data-theme', 'dark'); else document.documentElement.removeAttribute('data-theme');
        localStorage.setItem('theme', next || '');
      });
    })();

    // Smooth scrolling for internal links
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', function(e){
        e.preventDefault();
        const t = document.querySelector(this.getAttribute('href'));
        if(t) t.scrollIntoView({behavior:'smooth', block:'start'});
      });
    });

    // Small enhancement: fill contact placeholders if provided as query params
    (function(){
      const params = new URLSearchParams(location.search);
      const p = (k) => params.get(k);
      if(p('email')) document.getElementById('email').textContent = p('email');
      if(p('phone')) document.getElementById('phone').textContent = p('phone');
      if(p('address')) document.getElementById('address').textContent = p('address');
      // update mailto link
      const mailLink = document.getElementById('mailtoBtn');
      if(p('email')) mailLink.href = 'mailto:'+p('email')+'?subject=Job%20Opportunity%20—%20Anar%20Batkhuyag';
    })();
  </script>
</body>
</html>
