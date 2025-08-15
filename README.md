Sachin-Tendulkar
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sachin Tendulkar — Cricket History (Demo)</title>
  <style>
    :root{--accent:#0b5ed7;--muted:#666}
    body{font-family:Inter,Segoe UI,Roboto,Helvetica,Arial,sans-serif;margin:0;background:#f6f8fb;color:#111}
    header{background:linear-gradient(90deg,#0b5ed7 0%,#2aa7ff 100%);color:#fff;padding:28px 20px}
    .container{max-width:1100px;margin:18px auto;padding:0 18px}
    .hero{display:flex;gap:20px;align-items:center}
    .hero img{width:220px;height:220px;object-fit:cover;border-radius:12px;box-shadow:0 6px 20px rgba(11,94,215,.18)}
    h1{margin:0 0 6px;font-size:28px}
    p.lead{margin:0;color:#eef6ff}
    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-top:18px}
    .card{background:#fff;padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(19,24,36,.06)}
    table{width:100%;border-collapse:collapse}
    th,td{padding:8px;text-align:left;border-bottom:1px solid #eee}
    .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    button{background:var(--accent);color:#fff;border:0;padding:8px 12px;border-radius:8px;cursor:pointer}
    input[type=file]{display:none}
    .small{font-size:13px;color:var(--muted)}
    footer{padding:18px;text-align:center;color:#666}
    @media(max-width:720px){.hero{flex-direction:column;align-items:flex-start}.hero img{width:180px;height:180px}}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>
          <h1>Sachin Tendulkar — ক্রিকেট ইতিহাস (Demo)</h1>
          <p class="lead">এক পেজে—বায়োগ্রাফি, ক্যারিয়ার স্ট্যাটস, সেভ/লোকালস্টোরেজ, CSV এক্সপোর্ট এবং ছবি আপলোড ফিচার।</p>
        </div>
        <div style="text-align:right" class="small">Made for demo • Replace images with your own for production</div>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <img id="playerImage" src="https://picsum.photos/seed/sachin/600/600" alt="Sachin Tendulkar" />
      <div style="flex:1">
        <h2 id="playerName">Sachin Ramesh Tendulkar</h2>
        <p class="small" id="playerBio">Indian cricketer, widely regarded as one of the greatest batsmen in cricket history.</p>
        <div class="controls">
          <label style="background:#fff;color:#111;padding:8px 12px;border-radius:8px;cursor:pointer">
            <input id="imgUpload" type="file" accept="image/*"> Upload image
          </label>
          <button id="saveLocal">Save to localStorage</button>
          <button id="loadLocal">Load from localStorage</button>
          <button id="resetLocal">Reset data</button>
        </div>
      </div>
    </section>

    <section style="margin-top:18px">
      <div class="cards">
        <div class="card">
          <h3>Career Stats</h3>
          <table>
            <tbody id="statsTable">
              <!-- dynamically filled -->
            </tbody>
          </table>
        </div>

        <div class="card">
          <h3>International Milestones</h3>
          <ul id="milestones">
            <!-- filled by JS -->
          </ul>
        </div>

        <div class="card">
          <h3>Data Actions</h3>
          <div style="display:flex;flex-direction:column;gap:8px">
            <button id="exportCsv">Export centuries CSV</button>
            <button id="downloadJson">Download JSON</button>
            <label style="display:inline-block;background:#fff;color:#111;padding:8px 12px;border-radius:8px;cursor:pointer">
              <input id="csvImport" type="file" accept="text/csv"/> Import CSV
            </label>
            <button id="clearStorage" style="background:#c0392b">Clear localStorage</button>
          </div>
        </div>
      </div>
    </section>

    <section style="margin-top:18px" class="card">
      <h3>International Centuries (sample)</h3>
      <p class="small">এই তালিকাটি নমুনা – আপনি CSV ইম্পোর্ট করে পুরো তালিকা যোগ করতে পারবেন।</p>
      <div style="overflow:auto;max-height:320px">
        <table id="centuriesTable">
          <thead><tr><th>#</th><th>Year</th><th>Format</th><th>Score</th><th>Opposition</th></tr></thead>
          <tbody></tbody>
        </table>
      </div>
    </section>

  </main>

  <footer>
    <div class="container small">This demo includes public stats. Replace or extend data as needed. Images: upload your own or use Wikimedia Commons/other CC images with attribution.</div>
  </footer>

  <script>
    // ——— Static data (sourced from public records like ESPNcricinfo & Wikipedia) ———
    const player = {
      name: "Sachin Ramesh Tendulkar",
      bio: "Indian cricketer (1989–2013). Widely considered one of the game's greatest batsmen.",
      stats: {
        testMatches: 200,
        testRuns: 15921,
        testCenturies: 51,
        odiMatches: 463,
        odiRuns: 18426,
        odiCenturies: 49,
        internationalCenturies: 100,
        topTestScore: "248*",
        topOdiScore: "200*"
      },
      // sample of centuries (short list) — you can import a full CSV to replace
      centuries: [
        {year:1990,format:'Test',score:'119*',opposition:'England'},
        {year:1994,format:'Test',score:'201*',opposition:'Sri Lanka'},
        {year:1998,format:'ODI',score:'143',opposition:'Australia'},
        {year:1999,format:'Test',score:'136',opposition:'New Zealand'},
        {year:2002,format:'Test',score:'193',opposition:'England'},
        {year:2003,format:'ODI',score:'98',opposition:'Kenya'},
        {year:2008,format:'ODI',score:'117',opposition:'Australia'},
        {year:2010,format:'Test',score:'203',opposition:'Sri Lanka'},
        {year:2011,format:'ODI',score:'120',opposition:'England'},
        {year:2012,format:'ODI',score:'114',opposition:'Bangladesh'}
      ]
    }

    // DOM references
    const statsTable = document.getElementById('statsTable');
    const centuriesBody = document.querySelector('#centuriesTable tbody');
    const milestonesList = document.getElementById('milestones');
    const playerImage = document.getElementById('playerImage');

    function renderStats(){
      statsTable.innerHTML = `
        <tr><th>Tests</th><td>${player.stats.testMatches} matches</td></tr>
        <tr><th>Test runs</th><td>${player.stats.testRuns}</td></tr>
        <tr><th>Test 100s</th><td>${player.stats.testCenturies}</td></tr>
        <tr><th>ODIs</th><td>${player.stats.odiMatches} matches</td></tr>
        <tr><th>ODI runs</th><td>${player.stats.odiRuns}</td></tr>
        <tr><th>ODI 100s</th><td>${player.stats.odiCenturies}</td></tr>
        <tr><th>Total international 100s</th><td>${player.stats.internationalCenturies}</td></tr>
        <tr><th>Top Test</th><td>${player.stats.topTestScore}</td></tr>
        <tr><th>Top ODI</th><td>${player.stats.topOdiScore}</td></tr>
      `
    }

    function renderCenturies(){
      centuriesBody.innerHTML = '';
      player.centuries.forEach((c,i)=>{
        const tr = document.createElement('tr');
        tr.innerHTML = `<td>${i+1}</td><td>${c.year}</td><td>${c.format}</td><td>${c.score}</td><td>${c.opposition}</td>`;
        centuriesBody.appendChild(tr);
      })
    }

    function renderMilestones(){
      milestonesList.innerHTML = '';
      const items = [
        `International career: 1989–2013`,
        `First Test century: 119* at Old Trafford (1990)`,
        `${player.stats.internationalCenturies} international centuries (combined Tests & ODIs)`,
        `First South Asian to reach 30,000 international runs (combined) — widely reported in public records.`
      ];
      items.forEach(it=>{
        const li = document.createElement('li'); li.textContent = it; milestonesList.appendChild(li);
      })
    }

    // LocalStorage features
    const saveBtn = document.getElementById('saveLocal');
    const loadBtn = document.getElementById('loadLocal');
    const resetBtn = document.getElementById('resetLocal');
    const clearStorageBtn = document.getElementById('clearStorage');

    saveBtn.addEventListener('click', ()=>{
      const snapshot = {
        player, imageSrc: playerImage.src
      };
      localStorage.setItem('sachin_demo', JSON.stringify(snapshot));
      alert('Saved to localStorage ✅');
    });

    loadBtn.addEventListener('click', ()=>{
      const raw = localStorage.getItem('sachin_demo');
      if(!raw){ alert('No saved data in localStorage'); return }
      try{
        const obj = JSON.parse(raw);
        if(obj.imageSrc) playerImage.src = obj.imageSrc;
        if(obj.player){ Object.assign(player, obj.player); renderCenturies(); renderStats(); renderMilestones(); }
        alert('Loaded from localStorage ✅');
      }catch(e){ alert('Failed to parse saved data') }
    });

    resetBtn.addEventListener('click', ()=>{
      if(confirm('Reset demo data to original sample?')){
        // reload page to restore sample
        location.reload();
      }
    });

    clearStorageBtn.addEventListener('click', ()=>{
      if(confirm('Clear all saved demo data from localStorage?')){ localStorage.removeItem('sachin_demo'); alert('Cleared ✅') }
    });

    // Image upload preview and store as data URL
    const imgUpload = document.getElementById('imgUpload');
    imgUpload.addEventListener('change', (e)=>{
      const f = e.target.files[0]; if(!f) return;
      const reader = new FileReader();
      reader.onload = ()=>{ playerImage.src = reader.result }
      reader.readAsDataURL(f);
    });

    // CSV export for centuries
    function arrayToCsv(rows){
      return rows.map(r=>r.map(c=>('"'+String(c).replace(/"/g,'""')+'"')).join(',')).join('\n');
    }

    document.getElementById('exportCsv').addEventListener('click', ()=>{
      const headers = ['#','Year','Format','Score','Opposition'];
      const rows = [headers];
      player.centuries.forEach((c,i)=> rows.push([i+1,c.year,c.format,c.score,c.opposition]));
      const csv = arrayToCsv(rows);
      const blob = new Blob([csv], {type:'text/csv'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'sachin_centuries_sample.csv'; a.click(); URL.revokeObjectURL(url);
    });

    // CSV import (simple CSV parser)
    document.getElementById('csvImport').addEventListener('change', (e)=>{
      const f = e.target.files[0]; if(!f) return;
      const reader = new FileReader();
      reader.onload = ()=>{
        const text = reader.result;
        const lines = text.split(/\r?\n/).map(l=>l.trim()).filter(Boolean);
        // Expect header row then: #,Year,Format,Score,Opposition
        const parsed = lines.slice(1).map(l=>{
          const cols = l.split(',').map(s=>s.replace(/^"|"$/g,'').trim());
          return {year:cols[1]||'', format:cols[2]||'', score:cols[3]||'', opposition:cols[4]||''};
        });
        if(parsed.length){ player.centuries = parsed; renderCenturies(); alert('Imported CSV and updated table ✅') } else alert('No rows found in CSV');
      }
      reader.readAsText(f);
    });

    // Download JSON snapshot
    document.getElementById('downloadJson').addEventListener('click', ()=>{
      const data = {player};
      const blob = new Blob([JSON.stringify(data, null, 2)], {type:'application/json'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'sachin_data.json'; a.click(); URL.revokeObjectURL(url);
    });

    // Initial render
    renderStats(); renderCenturies(); renderMilestones();

    // Accessibility: keyboard shortcuts (optional)
    document.addEventListener('keydown', (e)=>{
      if(e.ctrlKey && e.key==='s'){ e.preventDefault(); document.getElementById('exportCsv').click(); }
    });

    // Make entire page downloadable as single HTML file (for easy sharing)
    // NOTE: If you open this page from a browser, use Save As -> Webpage, Complete OR copy this file.
  </script>
</body>

