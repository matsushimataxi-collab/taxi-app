<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>カレンダー・月間集計</title>
  <style>
    body{margin:0;padding:12px;background:#0d0d0f;color:#f3f4f6;font-family:-apple-system,sans-serif;}
    .wrap{max-width:640px;margin:0 auto;}
    .nav{display:flex;gap:6px;margin-bottom:12px;overflow-x:auto;}
    .nav a{color:#fff;background:#1f1f25;border:1px solid #2d2d36;padding:8px 12px;border-radius:10px;text-decoration:none;font-size:13px;white-space:nowrap;}
    .nav a.active{background:#f97316;border-color:#f97316;font-weight:700;}
    .card{background:#16161a;border:1px solid #2d2d36;border-radius:12px;padding:12px;margin-bottom:12px;}
    input,button{padding:8px 10px;border-radius:10px;border:1px solid #2d2d36;background:#1f1f25;color:#fff;font-size:14px;box-sizing:border-box;}
    .mbar{display:flex;justify-content:space-between;align-items:center;gap:8px;}
    .mbar button{width:auto;min-width:44px;font-weight:700;}
    .mbar b{font-size:16px;}
    .kpi{display:flex;justify-content:space-between;gap:8px;margin-top:10px;}
    .kpi div{flex:1;background:#1f1f25;border:1px solid #2d2d36;border-radius:8px;padding:8px;text-align:center;}
    .kpi span{display:block;font-size:11px;color:#9ca3af;}
    .kpi b{font-size:14px;}
    .goal-row{display:flex;align-items:center;gap:8px;margin-top:10px;font-size:12px;color:#9ca3af;}
    .goal-row input{flex:1;margin:0;}
    .bar-bg{background:#1f1f25;border-radius:999px;height:8px;margin-top:8px;overflow:hidden;border:1px solid #2d2d36;}
    .bar-fill{background:#f97316;height:100%;width:0%;transition:width .2s;}
    .dow{display:grid;grid-template-columns:repeat(7,1fr);text-align:center;font-size:11px;color:#9ca3af;margin-bottom:4px;}
    .cal{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;}
    .day{background:#1f1f25;border:1px solid #2d2d36;border-radius:8px;min-height:52px;padding:4px;font-size:11px;display:flex;flex-direction:column;justify-content:space-between;cursor:pointer;}
    .day.empty{background:transparent;border-color:transparent;cursor:default;}
    .day.sel{border-color:#f97316;background:#261a14;}
    .day .num{font-weight:700;color:#d1d5db;}
    .day .amt{font-size:10px;color:#fdba74;text-align:right;word-break:break-all;}
    .row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid #2d2d36;}
    .row:last-child{border-bottom:none;}
    .sub{color:#9ca3af;font-size:12px;margin-top:2px;}
  </style>
</head>
<body>
  <div class="wrap">
    <nav class="nav">
      <a href="index.html">日報</a>
      <a class="active" href="calendar.html">カレンダー</a>
      <a href="analysis.html">分析</a>
      <a href="map.html">マップ</a>
    </nav>

    <div class="card">
      <div class="mbar">
        <button type="button" id="prev">◀</button>
        <b id="mlabel">2026年12月</b>
        <button type="button" id="next">▶</button>
      </div>
      <div class="kpi">
        <div><span>月間売上</span><b id="msum">0円</b></div>
        <div><span>稼働日数</span><b id="mdays">0日</b></div>
        <div><span>回数</span><b id="mcnt">0回</b></div>
      </div>
      <div class="goal-row">
        <span>月間目標</span>
        <input type="number" id="goal" placeholder="例：600000" inputmode="numeric" />
        <b id="gpct" style="color:#f97316;">0%</b>
      </div>
      <div class="bar-bg"><div class="bar-fill" id="gbar"></div></div>
    </div>

    <div class="card">
      <div class="dow">
        <span style="color:#f87171;">日</span><span>月</span><span>火</span><span>水</span><span>木</span><span>金</span><span style="color:#60a5fa;">土</span>
      </div>
      <div class="cal" id="cal"></div>
    </div>

    <div class="card">
      <b id="dtitle" style="font-size:14px;">日付をタップして明細表示</b>
      <div id="dlist" style="margin-top:6px;"></div>
    </div>
  </div>

  <script>
    const KEY = 'taxi_sales_app_v2';
    let curY = 2026, curM = 12, selDate = '2026-12-18';

    const load = () => {
      try { return Object.assign({ trips: [], goal: 600000 }, JSON.parse(localStorage.getItem(KEY) || '{}')); }
      catch { return { trips: [], goal: 600000 }; }
    };
    const save = (s) => localStorage.setItem(KEY, JSON.stringify(s));
    const fmt = (n) => Number(n || 0).toLocaleString('ja-JP') + '円';
    const pad = (n) => String(n).padStart(2, '0');

    function renderDay(trips) {
      const items = trips.filter(t => t.date === selDate);
      const sum = items.reduce((a, b) => a + Number(b.fare || 0), 0);
      document.getElementById('dtitle').textContent = `${selDate}（${items.length}回 / ${fmt(sum)}）`;
      document.getElementById('dlist').innerHTML = items.length ? items.map(t => {
        const route = (t.pickup || t.dropoff) ? `${t.pickup || '?'} → ${t.dropoff || '?'}` : '';
        const info = [route, t.memo].filter(Boolean).join(' / ');
        return `<div class="row"><div><b>${t.type}</b>${info ? `<div class="sub">${info}</div>` : ''}</div><b style="white-space:nowrap;">${fmt(t.fare)}</b></div>`;
      }).join('') : '<div class="sub">明細なし</div>';
    }

    function render() {
      const s = load();
      const ym = `${curY}-${pad(curM)}`;
      document.getElementById('mlabel').textContent = `${curY}年${curM}月`;

      const mTrips = s.trips.filter(t => String(t.date || '').startsWith(ym));
      const mTotal = mTrips.reduce((a, b) => a + Number(b.fare || 0), 0);
      const dayMap = {};
      mTrips.forEach(t => { dayMap[t.date] = (dayMap[t.date] || 0) + Number(t.fare || 0); });

      document.getElementById('msum').textContent = fmt(mTotal);
      document.getElementById('mdays').textContent = Object.keys(dayMap).length + '日';
      document.getElementById('mcnt').textContent = mTrips.length + '回';

      const gEl = document.getElementById('goal');
      if (document.activeElement !== gEl) gEl.value = s.goal || '';
      const pct = s.goal > 0 ? Math.min(100, Math.round((mTotal / s.goal) * 100)) : 0;
      document.getElementById('gpct').textContent = pct + '%';
      document.getElementById('gbar').style.width = pct + '%';

      const firstDow = new Date(curY, curM - 1, 1).getDay();
      const lastDay = new Date(curY, curM, 0).getDate();
      let html = '';
      for (let i = 0; i < firstDow; i++) html += '<div class="day empty"></div>';
      for (let d = 1; d <= lastDay; d++) {
        const ds = `${ym}-${pad(d)}`;
        const amt = dayMap[ds] || 0;
        const shortAmt = amt ? (amt >= 10000 ? (amt / 10000).toFixed(1) + '万' : amt.toLocaleString()) : '';
        html += `<div class="day ${ds === selDate ? 'sel' : ''}" data-d="${ds}"><span class="num">${d}</span><span class="amt">${shortAmt}</span></div>`;
      }
      document.getElementById('cal').innerHTML = html;
      document.querySelectorAll('.day[data-d]').forEach(el => {
        el.onclick = () => { selDate = el.dataset.d; render(); };
      });
      renderDay(s.trips);
    }

    document.getElementById('prev').onclick = () => { curM--; if (curM < 1) { curM = 12; curY--; } render(); };
    document.getElementById('next').onclick = () => { curM++; if (curM > 12) { curM = 1; curY++; } render(); };
    document.getElementById('goal').onchange = (e) => {
      const s = load(); s.goal = Number(e.target.value) || 0; save(s); render();
    };
    render();
  </script>
</body>
</html>
