<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>AuctionBid Risk &amp; Split Calculator</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/react-dom@18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htm@3.1.1/dist/htm.umd.js"></script>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{background:#020617;color:#e2e8f0;color-scheme:dark}
input[type=range]{accent-color:#10b981}
input[type=number]{-moz-appearance:textfield}
</style>
</head>
<body class="min-h-screen font-sans">
<div id="root"></div>
<script>
const { useState, useMemo } = React;
const html = htm.bind(React.createElement);

const ICONS = {
  car:'<path d="M19 17h2c.6 0 1-.4 1-1v-3c0-.9-.7-1.7-1.5-1.9C18.7 10.6 16 10 16 10s-1.3-1.4-2.2-2.3c-.5-.4-1.1-.7-1.8-.7H5c-.6 0-1.1.4-1.4.9l-1.4 2.9A3.7 3.7 0 0 0 2 12v4c0 .6.4 1 1 1h2"/><circle cx="7" cy="17" r="2"/><path d="M9 17h6"/><circle cx="17" cy="17" r="2"/>',
  copy:'<rect width="14" height="14" x="8" y="8" rx="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/>',
  trash:'<path d="M3 6h18M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/>',
  plus:'<path d="M5 12h14M12 5v14"/>',
  save:'<path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><path d="M17 21v-8H7v8M7 3v5h8"/>',
  users:'<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.9M16 3.1a4 4 0 0 1 0 7.8"/>',
  check:'<path d="M20 6 9 17l-5-5"/>',
  alert:'<path d="m21.7 18-8-14a2 2 0 0 0-3.5 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.7-3zM12 9v4M12 17h.01"/>',
  wrench:'<path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.8-3.8a6 6 0 0 1-7.9 7.9l-6.9 6.9a2.1 2.1 0 0 1-3-3l6.9-6.9a6 6 0 0 1 7.9-7.9z"/>'
};
const Icon = ({ n, s = 18, c = '' }) => html`<svg class=${c} width=${s} height=${s} viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" dangerouslySetInnerHTML=${{ __html: ICONS[n] }}></svg>`;

const num = v => { const x = parseFloat(v); return isNaN(x) ? 0 : x; };
const money = n => (n < 0 ? '-' : '') + '$' + Math.abs(Math.round(n)).toLocaleString('en-AU');
const pct = (n, d = 1) => (isFinite(n) ? n : 0).toFixed(d) + '%';
const stamp = v => v <= 0 ? 0 : v <= 45000 ? Math.ceil(v / 100) * 3 : 1350 + Math.ceil((v - 45000) / 100) * 5;

const ITEMS = ['Tyres / Brakes', 'Paint / Panel', 'Mechanical / Service', 'Detailing / RWC', 'Towing / Transport'];
const PRESETS = {
  'Clean / Turnkey': { buf: 5, items: [0, 0, 0, 300, 0] },
  'Minor Cosmetic': { buf: 8, items: [0, 600, 0, 300, 0] },
  'Mechanical / Unverified': { buf: 15, items: [400, 0, 800, 300, 0] },
  'Non-Runner / Salvage': { buf: 25, items: [600, 1200, 2000, 300, 300] }
};

const card = 'bg-slate-900 border border-slate-800 rounded-2xl p-4 sm:p-5';
const inp = 'w-full bg-slate-950 border border-slate-700 rounded-lg px-3 py-2 text-slate-100 focus:outline-none focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500';

const Field = ({ label, value, onChange, pre, suf, step = 'any', hint }) => html`
  <label class="block">
    <span class="text-xs uppercase tracking-wide text-slate-400">${label}</span>
    <div class="relative mt-1">
      ${pre && html`<span class="absolute left-3 top-2 text-slate-500">${pre}</span>`}
      <input type="number" inputmode="decimal" step=${step} class=${inp + (pre ? ' pl-7' : '') + (suf ? ' pr-8' : '')} value=${value} onInput=${e => onChange(e.target.value)} />
      ${suf && html`<span class="absolute right-3 top-2 text-slate-500">${suf}</span>`}
    </div>
    ${hint && html`<span class="text-[11px] text-slate-500">${hint}</span>`}
  </label>`;

const Row = ({ k, v, bold, tone }) => html`
  <div class=${'flex justify-between py-1.5 border-b border-slate-800/70 last:border-0 ' + (bold ? 'font-semibold' : '')}>
    <span class="text-slate-400">${k}</span><span class=${tone || 'text-slate-100'}>${v}</span>
  </div>`;

function App() {
  const [lotName, setLotName] = useState('Lot 1');
  const [mv, setMv] = useState('20000');
  const [pmMode, setPmMode] = useState('$');
  const [pm, setPm] = useState('2000');
  const [bp, setBp] = useState('12.75');
  const [fee, setFee] = useState('0');
  const [reg, setReg] = useState(true);
  const [preset, setPreset] = useState('Mechanical / Unverified');
  const [buf, setBuf] = useState('15');
  const [items, setItems] = useState(PRESETS['Mechanical / Unverified'].items.map(String));
  const [bid, setBid] = useState(null);
  const [mode, setMode] = useState('equal');
  const [buyers, setBuyers] = useState([{ id: 1, name: 'Me', val: '50' }, { id: 2, name: 'Friend 1', val: '50' }]);
  const [lots, setLots] = useState([]);
  const [copied, setCopied] = useState(false);

  const applyPreset = k => { setPreset(k); setBuf(String(PRESETS[k].buf)); setItems(PRESETS[k].items.map(String)); };

  const c = useMemo(() => {
    const M = num(mv), rate = num(bp) / 100, F = num(fee);
    const profit = pmMode === '%' ? M * num(pm) / 100 : num(pm);
    const recon = items.reduce((a, x) => a + num(x), 0);
    const cont = M * num(buf) / 100;
    const dutyCeil = reg ? stamp(M) : 0;
    const ceiling = M - profit - recon - cont - dutyCeil;
    const maxBid = Math.max(0, (ceiling - F) / (1 + rate));
    const b = bid === null ? Math.floor(maxBid) : num(bid);
    const prem = b * rate, invoice = b + prem + F;
    const dutyBase = Math.max(b + prem, M);
    const duty = reg ? stamp(dutyBase) : 0;
    const capital = invoice + duty + recon;
    const net = M - capital - cont;
    const roi = capital > 0 ? net / capital * 100 : 0;
    const tgt = Math.max(profit, 1), scale = Math.max(profit, M * 0.05, 1);
    let pos;
    if (net < 0) pos = 33 * (1 + Math.max(net / scale, -1));
    else if (net < tgt) pos = 33 + 33 * net / tgt;
    else pos = 66 + 34 * Math.min((net - tgt) / scale, 1);
    const risk = net >= profit && net >= 0 ? 'safe' : net >= 0 ? 'thin' : 'loss';
    return { M, rate, F, profit, recon, cont, dutyCeil, ceiling, maxBid, b, prem, invoice, duty, capital, net, roi, pos, risk };
  }, [mv, pmMode, pm, bp, fee, reg, items, buf, bid]);

  const riskUI = {
    safe: ['Safe margin', 'text-emerald-400', 'bg-emerald-500'],
    thin: ['Thin margin / high risk', 'text-yellow-400', 'bg-yellow-500'],
    loss: ['Overpaying / loss zone', 'text-red-400', 'bg-red-500']
  }[c.risk];

  const shares = useMemo(() => {
    const n = buyers.length;
    const raw = buyers.map(x => mode === 'equal' ? 1 : num(x.val));
    const sum = raw.reduce((a, x) => a + x, 0);
    return { list: raw.map(r => sum > 0 ? r / sum : 0), sum };
  }, [buyers, mode]);

  const setBuyer = (id, k, v) => setBuyers(buyers.map(x => x.id === id ? { ...x, [k]: v } : x));
  const addBuyer = () => setBuyers([...buyers, { id: Date.now(), name: 'Friend ' + buyers.length, val: '0' }]);
  const splitWarn = mode === 'pct' && Math.abs(shares.sum - 100) > 0.01
    ? `Percentages total ${shares.sum.toFixed(1)}% (shares are normalised to 100%).`
    : mode === 'usd' && Math.abs(shares.sum - c.capital) > 1
      ? `Contributions total ${money(shares.sum)} vs ${money(c.capital)} needed. Ownership is based on the proportion contributed.` : '';

  const summary = () => {
    const L = [`🚗 ${lotName}: Auction Summary`,
      `Market value: ${money(c.M)} | Max safe hammer: ${money(c.maxBid)}`,
      `Bid: ${money(c.b)} + ${bp}% premium ${money(c.prem)}${c.F ? ' + fees ' + money(c.F) : ''} = ${money(c.invoice)}`,
      `Stamp duty: ${reg ? money(c.duty) : 'excluded (trade/dealer)'} | Recon: ${money(c.recon)} | Contingency: ${money(c.cont)}`,
      `Total capital: ${money(c.capital)} | Net profit: ${money(c.net)} (${pct(c.roi)} ROI) | ${riskUI[0]}`,
      '', 'Split:'];
    buyers.forEach((x, i) => { const s = shares.list[i];
      L.push(`• ${x.name}: ${pct(s * 100)} share, put in ${money(c.capital * s)}, payout ${money(c.capital * s + c.net * s)}, profit ${money(c.net * s)}`); });
    return L.join('\n');
  };
  const copy = () => {
    const t = summary();
    const done = () => { setCopied(true); setTimeout(() => setCopied(false), 1800); };
    const fb = () => { const a = document.createElement('textarea'); a.value = t; document.body.appendChild(a); a.select(); try { document.execCommand('copy'); } catch (e) {} a.remove(); done(); };
    try { navigator.clipboard.writeText(t).then(done, fb); } catch (e) { fb(); }
  };
  const saveLot = () => setLots([...lots, { id: Date.now(), name: lotName, mv: c.M, max: c.maxBid, bid: c.b, capital: c.capital, net: c.net, roi: c.roi, risk: c.risk }]);

  return html`
  <div class="max-w-6xl mx-auto px-3 sm:px-6 py-5 space-y-5">
    <header class="flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="p-2.5 rounded-xl bg-emerald-500/15 text-emerald-400"><${Icon} n="car" s=${26} /></div>
        <div><h1 class="text-xl sm:text-2xl font-bold text-white">AuctionBid Risk & Split Calculator</h1>
        <p class="text-xs text-slate-400">Max safe bid, NSW stamp duty and co-buyer splits</p></div>
      </div>
      <input class=${inp + ' !w-40'} value=${lotName} onInput=${e => setLotName(e.target.value)} aria-label="Lot name" />
    </header>

    <section class="rounded-2xl border border-emerald-600/40 bg-gradient-to-br from-emerald-950 to-slate-900 p-5 text-center">
      <div class="text-xs uppercase tracking-widest text-emerald-300/80">Maximum safe hammer bid</div>
      <div class="text-5xl sm:text-6xl font-extrabold text-emerald-400 my-1">${money(c.maxBid)}</div>
      <div class="text-xs text-slate-400">All-in ceiling ${money(c.ceiling)} (after profit, recon, contingency${reg ? ', duty' : ''}), less fees, ÷ (1 + ${bp}%)</div>
    </section>

    <div class="grid lg:grid-cols-2 gap-5">
      <section class=${card + ' space-y-4'}>
        <h2 class="font-semibold text-white">1. Inputs</h2>
        <div class="grid grid-cols-2 gap-3">
          <${Field} label="Target resale / market value" pre="$" value=${mv} onChange=${setMv} />
          <div>
            <div class="flex justify-between items-center"><span class="text-xs uppercase tracking-wide text-slate-400">Target profit</span>
              <div class="flex rounded-md overflow-hidden border border-slate-700 text-xs">
                ${['$', '%'].map(m => html`<button onClick=${() => setPmMode(m)} class=${'px-2 py-0.5 ' + (pmMode === m ? 'bg-emerald-600 text-white' : 'text-slate-400')}>${m}</button>`)}
              </div></div>
            <div class="relative mt-1">
              <input type="number" inputmode="decimal" class=${inp} value=${pm} onInput=${e => setPm(e.target.value)} />
            </div>
            <span class="text-[11px] text-slate-500">= ${money(c.profit)}</span>
          </div>
          <${Field} label="Buyer's premium" suf="%" value=${bp} onChange=${setBp} />
          <${Field} label="Fixed admin / gate fee" pre="$" value=${fee} onChange=${setFee} />
        </div>
        <label class="flex items-start gap-3 bg-slate-950 border border-slate-800 rounded-lg p-3 cursor-pointer">
          <input type="checkbox" class="mt-1 accent-emerald-500" checked=${reg} onChange=${e => setReg(e.target.checked)} />
          <span class="text-sm"><b>Include NSW stamp duty</b> (registering privately)<br/>
          <span class="text-xs text-slate-400">Untick if flipping via dealer/trade. Duty applies to the higher of purchase price or market value: $3 per $100 up to $45,000, then $1,350 + $5 per $100 above.</span></span>
        </label>

        <div>
          <div class="flex items-center gap-2 mb-2 text-slate-300 text-sm font-medium"><${Icon} n="wrench" s=${16} /> Condition & reconditioning</div>
          <div class="grid grid-cols-2 gap-2 mb-3">
            ${Object.keys(PRESETS).map(k => html`<button onClick=${() => applyPreset(k)} class=${'text-xs sm:text-sm rounded-lg border px-2 py-2 ' + (preset === k ? 'border-emerald-500 bg-emerald-500/15 text-emerald-300' : 'border-slate-700 text-slate-300 hover:border-slate-500')}>${k}</button>`)}
          </div>
          <div class="grid grid-cols-2 gap-3">
            ${ITEMS.map((n, i) => html`<${Field} label=${n} pre="$" value=${items[i]} onChange=${v => setItems(items.map((x, j) => j === i ? v : x))} />`)}
            <${Field} label="Risk contingency buffer" suf="%" value=${buf} onChange=${setBuf} hint=${'% of market value = ' + money(c.cont)} />
          </div>
          <div class="text-xs text-slate-400 mt-2">Recon total: <b class="text-slate-200">${money(c.recon)}</b></div>
        </div>
      </section>

      <section class=${card + ' space-y-4'}>
        <h2 class="font-semibold text-white">2. Live bid simulator</h2>
        <div>
          <${Field} label="Hypothetical hammer bid" pre="$" value=${bid === null ? Math.floor(c.maxBid) : bid} onChange=${setBid} />
          <input type="range" class="w-full mt-3" min="0" max=${Math.max(c.M, 1)} step="50" value=${c.b} onInput=${e => setBid(e.target.value)} />
          <div class="flex justify-between text-[11px] text-slate-500"><span>$0</span>
            <button class="text-emerald-400 underline" onClick=${() => setBid(null)}>snap to max safe bid</button><span>${money(c.M)}</span></div>
        </div>

        <div class="text-sm">
          <${Row} k="Hammer price" v=${money(c.b)} />
          <${Row} k=${"Buyer's premium (" + bp + "%)"} v=${money(c.prem)} />
          ${c.F > 0 && html`<${Row} k="Admin / gate fee" v=${money(c.F)} />`}
          <${Row} k="Auction invoice subtotal" v=${money(c.invoice)} bold />
          <${Row} k=${reg ? 'NSW stamp duty (on ' + money(Math.max(c.b + c.prem, c.M)) + ')' : 'Stamp duty (excluded)'} v=${money(c.duty)} />
          <${Row} k="Recon budget" v=${money(c.recon)} />
          <${Row} k="Total out-of-pocket capital" v=${money(c.capital)} bold />
          <${Row} k=${'Contingency reserve (' + buf + '%)'} v=${money(c.cont)} />
          <${Row} k="Projected net profit" v=${money(c.net)} bold tone=${riskUI[1]} />
          <${Row} k="ROI on capital" v=${pct(c.roi)} bold tone=${riskUI[1]} />
        </div>

        <div>
          <div class="flex justify-between text-sm mb-1.5"><span class="text-slate-400">Risk gauge</span>
            <span class=${'font-semibold flex items-center gap-1 ' + riskUI[1]}><${Icon} n=${c.risk === 'safe' ? 'check' : 'alert'} s=${15} />${riskUI[0]}</span></div>
          <div class="relative h-4 rounded-full overflow-hidden flex">
            <div class="bg-red-600/80" style=${{ width: '33%' }}></div><div class="bg-yellow-500/80" style=${{ width: '33%' }}></div><div class="bg-emerald-500/80" style=${{ width: '34%' }}></div>
          </div>
          <div class="relative h-3"><div class="absolute -top-1 w-1 h-5 bg-white rounded shadow" style=${{ left: 'calc(' + c.pos + '% - 2px)' }}></div></div>
          <div class="flex justify-between text-[10px] text-slate-500"><span>Loss</span><span>Thin (profit below target)</span><span>Target met</span></div>
        </div>

        <div class="flex flex-wrap gap-2 pt-1">
          <button onClick=${saveLot} class="flex items-center gap-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg px-4 py-2 text-sm font-medium"><${Icon} n="save" s=${16} /> Save / compare lot</button>
          <button onClick=${copy} class="flex items-center gap-2 bg-slate-800 hover:bg-slate-700 rounded-lg px-4 py-2 text-sm font-medium"><${Icon} n=${copied ? 'check' : 'copy'} s=${16} /> ${copied ? 'Copied!' : 'Copy summary'}</button>
        </div>
      </section>
    </div>

    <section class=${card}>
      <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
        <h2 class="font-semibold text-white flex items-center gap-2"><${Icon} n="users" s=${18} /> 3. Group split</h2>
        <div class="flex rounded-lg overflow-hidden border border-slate-700 text-sm">
          ${[['equal', 'Equal'], ['pct', 'Custom %'], ['usd', 'Custom $']].map(([k, l]) => html`<button onClick=${() => setMode(k)} class=${'px-3 py-1.5 ' + (mode === k ? 'bg-emerald-600 text-white' : 'text-slate-300')}>${l}</button>`)}
        </div>
      </div>
      ${splitWarn && html`<div class="mb-3 text-xs text-yellow-300 bg-yellow-500/10 border border-yellow-600/40 rounded-lg px-3 py-2">${splitWarn}</div>`}
      <div class="grid md:grid-cols-2 xl:grid-cols-3 gap-4">
        ${buyers.map((x, i) => {
          const s = shares.list[i], cash = c.capital * s;
          return html`<div class="bg-slate-950 border border-slate-800 rounded-xl p-4 space-y-3" key=${x.id}>
            <div class="flex gap-2">
              <input class=${inp} value=${x.name} onInput=${e => setBuyer(x.id, 'name', e.target.value)} />
              ${buyers.length > 1 && html`<button class="px-2 text-slate-500 hover:text-red-400" aria-label="Remove" onClick=${() => setBuyers(buyers.filter(b => b.id !== x.id))}><${Icon} n="trash" s=${17} /></button>`}
            </div>
            ${mode !== 'equal' && html`<${Field} label=${mode === 'pct' ? 'Contribution %' : 'Contribution $'} pre=${mode === 'usd' ? '$' : ''} suf=${mode === 'pct' ? '%' : ''} value=${x.val} onChange=${v => setBuyer(x.id, 'val', v)} />`}
            <div class="text-sm">
              <${Row} k="Ownership share" v=${pct(s * 100)} bold tone="text-emerald-400" />
              <${Row} k="Hammer price" v=${money(c.b * s)} />
              <${Row} k=${"Buyer's premium" + (c.F ? ' + fees' : '')} v=${money((c.prem + c.F) * s)} />
              <${Row} k="Stamp duty" v=${money(c.duty * s)} />
              <${Row} k="Recon budget" v=${money(c.recon * s)} />
              <${Row} k="Upfront cash required" v=${money(cash)} bold />
              <${Row} k="Projected payout" v=${money(cash + c.net * s)} />
              <${Row} k="Net profit" v=${money(c.net * s)} bold tone=${c.net >= 0 ? 'text-emerald-400' : 'text-red-400'} />
            </div></div>`;
        })}
      </div>
      <button onClick=${addBuyer} class="mt-4 flex items-center gap-2 text-sm text-emerald-400 hover:text-emerald-300"><${Icon} n="plus" s=${16} /> Add buyer</button>
    </section>

    <section class=${card}>
      <h2 class="font-semibold text-white mb-3">Saved lots comparison</h2>
      ${lots.length === 0 ? html`<p class="text-sm text-slate-500">No lots saved yet. Name a lot, set a bid, then hit “Save / compare lot”.</p>` : html`
      <div class="overflow-x-auto"><table class="w-full text-sm min-w-[640px]">
        <thead><tr class="text-left text-xs uppercase text-slate-400 border-b border-slate-800">
          <th class="py-2 pr-3">Lot</th><th class="pr-3">Market</th><th class="pr-3">Max bid</th><th class="pr-3">Test bid</th><th class="pr-3">Capital</th><th class="pr-3">Net profit</th><th class="pr-3">ROI</th><th class="pr-3">Risk</th><th></th></tr></thead>
        <tbody>${lots.map(l => html`<tr class="border-b border-slate-800/60" key=${l.id}>
          <td class="py-2 pr-3 font-medium">${l.name}</td><td class="pr-3">${money(l.mv)}</td><td class="pr-3 text-emerald-400">${money(l.max)}</td>
          <td class="pr-3">${money(l.bid)}</td><td class="pr-3">${money(l.capital)}</td>
          <td class=${'pr-3 ' + (l.net >= 0 ? 'text-emerald-400' : 'text-red-400')}>${money(l.net)}</td><td class="pr-3">${pct(l.roi)}</td>
          <td class=${'pr-3 ' + (l.risk === 'safe' ? 'text-emerald-400' : l.risk === 'thin' ? 'text-yellow-400' : 'text-red-400')}>${l.risk === 'safe' ? 'Safe' : l.risk === 'thin' ? 'Thin' : 'Loss'}</td>
          <td><button class="text-slate-500 hover:text-red-400" aria-label="Delete lot" onClick=${() => setLots(lots.filter(x => x.id !== l.id))}><${Icon} n="trash" s=${16} /></button></td></tr>`)}
        </tbody></table></div>`}
    </section>
    <p class="text-[11px] text-slate-500 text-center pb-4">Estimates only. Verify duty, fees and vehicle condition (PPSR, inspection) before bidding. Not financial advice.</p>
  </div>`;
}
ReactDOM.createRoot(document.getElementById('root')).render(React.createElement(App));
</script>
</body>
</html>
