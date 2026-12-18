<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>運転日報</title>
  <style>
    body{margin:0;padding:12px;background:#0d0d0f;color:#f3f4f6;font-family:-apple-system,sans-serif;}
    .wrap{max-width:640px;margin:0 auto;}
    .nav{display:flex;gap:6px;margin-bottom:12px;overflow-x:auto;}
    .nav a{color:#fff;background:#1f1f25;border:1px solid #2d2d36;padding:8px 12px;border-radius:10px;text-decoration:none;font-size:13px;white-space:nowrap;}
    .nav a.active{background:#f97316;border-color:#f97316;font-weight:700;}
    .card{background:#16161a;border:1px solid #2d2d36;border-radius:12px;padding:12px;margin-bottom:12px;}
    input,select,button{width:100%;padding:10px;margin-top:6px;border-radius:10px;border:1px solid #2d2d36;background:#1f1f25;color:#fff;font-size:15px;box-sizing:border-box;}
    .grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px;}
    button.main{background:#f97316;border-color:#f97316;font-weight:700;}
    .kpi{display:flex;justify-content:space-between;gap:8px;margin-top:10px;}
    .kpi div{flex:1;background:#1f1f25;border:1px solid #2d2d36;border-radius:8px;padding:8px;text-align:center;}
    .kpi span{display:block;font-size:11px;color:#9ca3af;}
    .kpi b{font-size:14px;}
    .row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid #2d2d36;}
    .row:last-child{border-bottom:none;}
    .sub{color:#9ca3af;font-size:12px;margin-top:2px;}
    .del{width:auto;padding:6px 10px;margin:0;background:#2a1215;color:#fca5a5;font-size:12px;}
  </style>
</head>
<body>
  <div class="wrap">
    <nav class="nav">
      <a class="active" href="index.html">日報</a>
      <a href="calendar.html">カレンダー</a>
      <a href="analysis.html">分析</a>
      <a href="map.html">マップ</a>
    </nav>

    <div class="card">
      <input type="date" id="d" value="2026-12-18" />
      <div class="kpi">
        <div><span>本日売上</span><b id="sum">0円</b></div>
        <div><span>回数</span><b id="cnt">0回</b></div>
        <div><span>平均単価</span><b id="avg">0円</b></div>
      </div>
    </div>

    <div class="card">
      <select id="type">
        <option>流し</option>
        <option>駅だし</option>
        <option>付け待ち</option>
        <option>無線</option>
        <option>Uber一般</option>
        <option>Uber予約</option>
        <option>Sライド</option>
        <option>予約</option>
      </select>
      <div class="grid2">
        <input type="text" id="pickup" placeholder="乗車地（例：横須賀中央）" />
        <input type="text" id="dropoff" placeholder="降車地（例：横浜駅）" />
      </div>
      <input type="number" id="fare" placeholder="運賃（円）" inputmode="numeric" />
      <input type="text" id="memo" placeholder="メモ（任意）" />
      <button type="button" class="main" id="add">追加する</button>
    </div>

    <div class="card" id="list"></div>
    <button type="button" id="csv">CSV書き出し</button>
  </div>

  <script>
    const KEY = 'taxi_sales_app_v2';
    const dEl = document.getElementById('d');
    const load = () => {
      try { return Object.assign({ trips: [] }, JSON.parse(localStorage.getItem(KEY) || '{}')); }
      catch { return { trips: [] }; }
    };
    const save = (s) => localStorage.setItem(KEY, JSON.stringify(s));
    const fmt = (n) => Number(n || 0).toLocaleString('ja-JP') + '円';

    function render() {
      const s = load();
      const day = dEl.value;
      const items = s.trips.filter(t => t.date === day);
      const total = items.reduce((a, b) => a + Number(b.fare || 0), 0);
      const avg = items.length ? Math.round(total / items.length) : 0;

      document.getElementById('sum').textContent = fmt(total);
      document.getElementById('cnt').textContent = items.length + '回';
      document.getElementById('avg').textContent = fmt(avg);

      document.getElementById('list').innerHTML = items.length ? items.map(t => {
        const route = (t.pickup || t.dropoff) ? `${t.pickup || '?'} → ${t.dropoff || '?'}` : '';
        const info = [route, t.memo].filter(Boolean).join(' / ');
        return `<div class="row"><div><b>${t.type}</b>${info ? `<div class="sub">${info}</div>` : ''}</div><div style="white-space:nowrap;"><b>${fmt(t.fare)}</b> <button class="del" data-id="${t.id}">削除</button></div></div>`;
      }).join('') : '<div class="sub">明細なし</div>';

      document.querySelectorAll('.del').forEach(b => b.onclick = () => {
        const next = load();
        next.trips = next.trips.filter(x => String(x.id) !== b.dataset.id);
        save(next); render();
      });
    }

    document.getElementById('add').onclick = () => {
      const fare = Number(document.getElementById('fare').value);
      if (!fare) return;
      const next = load();
      next.trips.push({
        id: Date.now(),
        date: dEl.value,
        type: document.getElementById('type').value,
        pickup: document.getElementById('pickup').value.trim(),
        dropoff: document.getElementById('dropoff').value.trim(),
        fare,
        memo: document.getElementById('memo').value.trim()
      });
      save(next);
      document.getElementById('pickup').value = '';
      document.getElementById('dropoff').value = '';
      document.getElementById('fare').value = '';
      document.getElementById('memo').value = '';
      render();
    };

    document.getElementById('csv').onclick = () => {
      const s = load();
      const esc = (v) => `"${String(v || '').replace(/"/g, '""')}"`;
      const csv = '\uFEFFdate,type,pickup,dropoff,fare,memo\n' + s.trips.map(t => [
        t.date, t.type, esc(t.pickup), esc(t.dropoff), t.fare, esc(t.memo)
      ].join(',')).join('\n');
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }));
      a.download = `taxi_${dEl.value}.csv`;
      a.click();
    };

    dEl.onchange = render;
    render();
  </script>
</body>
</html>
