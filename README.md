<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Daybook</title>
<meta name="description" content="A personal planner for tasks, habits, focus time and evening notes.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght,SOFT@0,9..144,400..700,0..100;1,9..144,400..700,0..100&family=DM+Sans:wght@400;500;700&display=swap">
<style>
/* Layout: a flowing five-band ribbon on top, a rust side panel (greeting, numbers, timer) and four colour-blocked cards: cream tasks, sage habits, amber notes, orange patterns.
   Palette from the reference, used in equal measure: amber F2A22B, orange D95A00, rust 9E3F17, sage A7AE7C, cream FCE4B8. Mood: warm 70s, flat, calm. */
:root{
  --amber:#F2A22B; --orange:#D95A00; --rust:#9E3F17; --sage:#A7AE7C; --cream:#FCE4B8;
  --ink:#2B1409; --deep:#1A0B03; --paper:#FFF8EA;
  --bg:#FFFAF1; --page-ink:#2B1409;
  --font-display:'Fraunces',Georgia,'Times New Roman',serif;
  --font-body:'DM Sans',system-ui,-apple-system,'Segoe UI',sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){ --bg:#24110A; --page-ink:#FCE4B8; }
}
:root[data-theme="dark"]{ --bg:#24110A; --page-ink:#FCE4B8; }
*{box-sizing:border-box}
body{background-color:var(--bg);color:var(--page-ink);font-family:var(--font-body);font-size:15px;line-height:1.55;
  padding-block:22px 64px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
h1,h2{font-family:var(--font-display);font-weight:500;font-variation-settings:"SOFT" 100;margin:0;text-wrap:balance}
button,input,select{font:inherit;color:inherit}
:focus-visible{outline:2px solid currentColor;outline-offset:3px}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
svg{flex:none}
.eyebrow{font-size:.7rem;letter-spacing:.14em;text-transform:uppercase;font-weight:700;color:var(--c-muted)}

.app{max-width:1200px;margin:0 auto;display:flex;flex-direction:column;gap:24px}
.ribbon{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));height:10px;border-radius:999px;overflow:hidden}
.ribbon i{display:block}
.layout{display:grid;grid-template-columns:minmax(0,380px) minmax(0,1fr);gap:24px;align-items:start}
@media (max-width:980px){.layout{grid-template-columns:minmax(0,1fr)}}

/* side panel: rust */
.side{position:sticky;top:20px;background:var(--rust);color:var(--cream);border-radius:30px;padding:30px 28px;display:flex;flex-direction:column;gap:26px;
  --s-muted:#FAD9A6; --s-line:rgba(252,228,184,.3)}
@media (max-width:980px){.side{position:static}}
.side-top{display:flex;justify-content:space-between;align-items:center;gap:10px}
.mark{display:flex;align-items:center;gap:9px;font-weight:700;letter-spacing:.2em;text-transform:uppercase;font-size:.7rem}
.mark i{width:10px;height:10px;border-radius:50%;background:var(--amber)}
.status{font-size:.72rem;color:var(--s-muted)}
.hello{font-size:clamp(2.3rem,5vw,2.9rem);line-height:1.06}
.name-btn{font:inherit;font-style:italic;color:var(--amber);background:none;border:0;padding:0;cursor:text;border-bottom:1px dotted currentColor}
.name-in{font:inherit;font-style:italic;width:min(10ch,70vw);background:transparent;border:0;border-bottom:1px solid var(--amber);color:var(--amber);padding:0;border-radius:0}
.name-in:focus{outline:none}
.subline{color:var(--s-muted);margin:10px 0 0;font-size:.9rem}
.intent label{display:block;font-size:.66rem;letter-spacing:.16em;text-transform:uppercase;color:var(--s-muted);font-weight:700}
.intent input{width:100%;background:transparent;border:0;border-bottom:1px solid var(--s-line);color:var(--cream);font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-size:1.3rem;padding:6px 0;border-radius:0;margin-top:2px}
.intent input::placeholder{color:var(--s-muted);opacity:.9}
.intent input:focus{outline:none;border-bottom-color:var(--amber)}
.stats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;padding-top:22px;border-top:1px solid var(--s-line)}
.stat .l{font-size:.62rem;letter-spacing:.14em;text-transform:uppercase;color:var(--s-muted);font-weight:700}
.stat .n{font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-size:1.9rem;line-height:1.1;margin-top:2px;font-variant-numeric:tabular-nums;overflow-wrap:anywhere}
.meter{height:4px;background:var(--s-line);border-radius:4px;overflow:hidden;margin:6px 0 5px}
.meter i{display:block;height:100%;background:var(--amber)}
.stat .s{font-size:.74rem;color:var(--s-muted);line-height:1.35}
.focus{border-top:1px solid var(--s-line);padding-top:22px;display:flex;flex-direction:column;align-items:center;gap:16px}
.focus-head{display:flex;justify-content:space-between;align-items:baseline;width:100%}
.focus-head h2{font-size:1.6rem}
.sess{font-size:.76rem;color:var(--s-muted)}
.modes{display:flex;gap:14px;flex-wrap:wrap;justify-content:center}
.side .tab{background:none;border:0;border-bottom:2px solid transparent;color:var(--s-muted);padding:3px 0;cursor:pointer;font-weight:700;font-size:.84rem}
.side .tab[aria-pressed=true]{color:var(--cream);border-bottom-color:var(--amber)}
.ring{position:relative;width:212px;height:212px}
.ring svg{display:block;transform:rotate(-90deg)}
.ring .time{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-size:4rem;line-height:1;font-variant-numeric:tabular-nums}
.ring .time small{font-family:var(--font-body);font-size:.66rem;font-weight:700;letter-spacing:.18em;text-transform:uppercase;color:var(--s-muted);margin-top:8px}
.row{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;align-items:center;width:100%}
.side select{flex:1 1 200px;max-width:100%;background:transparent;border:0;border-bottom:1px solid var(--s-line);color:var(--cream);padding:7px 2px;border-radius:0}
.side select:focus{outline:none;border-bottom-color:var(--amber)}
.side select option{color:#2B1409;background:#FFF8EA}
.btn-go{background:var(--amber);color:var(--deep);border:0;border-radius:999px;padding:10px 30px;font-weight:700;cursor:pointer}
.btn-go:hover{filter:brightness(1.06)}
.btn-ghost{background:transparent;border:1px solid var(--s-line);color:var(--cream);border-radius:999px;padding:9px 20px;font-weight:700;cursor:pointer}
.btn-ghost:hover{border-color:var(--cream)}
.len{display:flex;align-items:center;gap:8px;font-size:.8rem;color:var(--s-muted)}
.len input{width:62px;background:transparent;border:1px solid var(--s-line);color:var(--cream);border-radius:10px;padding:6px 8px;min-width:0}
.note{min-height:1.4em;font-size:.86rem;color:var(--amber);text-align:center;font-weight:700}

/* colour-blocked cards */
.content{display:flex;flex-direction:column;gap:24px;min-width:0}
.card{background:var(--c-bg);color:var(--c-ink);border-radius:30px;padding:30px 28px;min-width:0}
.c-cream{--c-bg:var(--cream);--c-ink:#2B1409;--c-muted:#6B4A2E;--c-line:rgba(43,20,9,.22);--c-acc:var(--rust);--c-acc-ink:var(--cream)}
.c-sage{--c-bg:var(--sage);--c-ink:#22200E;--c-muted:#3E4220;--c-line:rgba(34,32,14,.3);--c-acc:var(--rust);--c-acc-ink:var(--cream)}
.c-amber{--c-bg:var(--amber);--c-ink:#2B1409;--c-muted:#5A3410;--c-line:rgba(43,20,9,.3);--c-acc:var(--rust);--c-acc-ink:var(--cream)}
.c-orange{--c-bg:var(--orange);--c-ink:#1A0B03;--c-muted:#1A0B03;--c-line:rgba(26,11,3,.38);--c-acc:#1A0B03;--c-acc-ink:var(--cream)}
.card-head{display:flex;align-items:baseline;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-bottom:20px}
.card-head h2{font-size:2.3rem;line-height:1.05}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;border:1.5px solid var(--c-ink);background:transparent;color:var(--c-ink);border-radius:999px;padding:8px 20px;cursor:pointer;font-weight:700}
.btn:hover{background:rgba(255,248,234,.45)}
.btn.primary{background:var(--c-acc);border-color:var(--c-acc);color:var(--c-acc-ink)}
.btn.primary:hover{filter:brightness(1.1);background:var(--c-acc)}
.link{background:none;border:0;padding:0;color:inherit;font-weight:700;cursor:pointer;text-decoration:underline;text-underline-offset:3px}
.ibtn{display:inline-grid;place-items:center;width:30px;height:30px;border:0;background:transparent;color:var(--c-muted);border-radius:50%;cursor:pointer}
.ibtn:hover{background:var(--paper);color:var(--rust)}
.card input[type=text],.card input[type=date],.card input[type=number],.card select{background:var(--paper);color:#2B1409;border:1px solid var(--c-line);border-radius:14px;padding:10px 14px;min-width:0}
.card input::placeholder{color:#7A5A3E;opacity:1}
.card input:focus,.card select:focus{outline:2px solid var(--c-ink);outline-offset:1px}
.add{display:flex;flex-wrap:wrap;gap:10px}
.add input[type=text]{flex:1 1 240px;font-size:1.02rem;padding:12px 16px}
.preview{margin:10px 2px 0;min-height:26px;font-size:.82rem;color:var(--c-muted);display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.chip{display:inline-block;border-radius:999px;padding:0 11px;font-size:.74rem;font-weight:700;background:var(--paper);color:#2B1409;white-space:nowrap;line-height:1.7}
.chip.when{background:var(--amber);color:var(--ink)}
.chip.high{background:var(--rust);color:var(--cream)}
.chip.med{background:var(--orange);color:var(--deep)}
.chip.low{background:var(--sage);color:#22200E}
.chip.over{background:var(--deep);color:var(--cream)}
.chip.tag{background:transparent;color:var(--ink);box-shadow:inset 0 0 0 1px var(--c-line)}
.chip.focus{background:var(--paper);color:var(--ink)}
.pick{display:flex;gap:16px;align-items:center;justify-content:space-between;flex-wrap:wrap;background:var(--orange);color:var(--deep);border-radius:22px;padding:18px 22px;margin:24px 0 8px}
.pick .eyebrow{color:var(--deep)}
.pick .grow{flex:1 1 220px;min-width:0}
.pick .what{font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-size:1.55rem;line-height:1.2;margin-top:2px;overflow-wrap:anywhere}
.pick .why{font-size:.84rem;font-weight:500}
.pick .btn.primary{background:var(--deep);border-color:var(--deep);color:var(--cream)}
.notice{display:flex;flex-wrap:wrap;gap:4px 14px;align-items:center;font-size:.86rem;color:var(--c-muted);margin-top:14px;font-weight:500}
.notice.warn{color:var(--rust);font-weight:700}
.week{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:8px;margin:24px 0 18px}
.wd{position:relative;border:0;background:var(--paper);border-radius:16px;padding:10px 0 8px;cursor:pointer;text-align:center;font-size:.64rem;letter-spacing:.12em;text-transform:uppercase;font-weight:700;color:var(--c-muted);line-height:1.25}
.wd b{display:block;font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-weight:500;font-size:1.5rem;letter-spacing:0;text-transform:none;color:var(--c-ink);line-height:1.15;font-variant-numeric:tabular-nums}
.wd i{display:block;font-style:normal;letter-spacing:0;text-transform:none;font-weight:700;font-size:.66rem;min-height:1.1em}
.wd.today::after{content:"";position:absolute;left:50%;top:6px;width:6px;height:6px;margin-left:-3px;border-radius:50%;background:var(--orange)}
.wd[aria-pressed=true]{background:var(--rust);color:var(--cream)}
.wd[aria-pressed=true] b{color:var(--cream)}
.tabs{display:flex;gap:4px 22px;flex-wrap:wrap;border-bottom:1.5px solid var(--c-line);margin-bottom:6px}
.card .tab{background:none;border:0;border-bottom:3px solid transparent;margin-bottom:-1.5px;color:var(--c-muted);padding:8px 0;cursor:pointer;font-weight:700}
.card .tab[aria-pressed=true]{color:var(--c-ink);border-bottom-color:var(--orange)}
.tags{display:flex;gap:6px 8px;flex-wrap:wrap;margin:12px 0 4px}
.tags:empty{display:none}
.tags .chip{cursor:pointer;border:0}
.tags .chip[aria-pressed=true]{background:var(--rust);color:var(--cream);box-shadow:none}
ul{list-style:none;margin:0;padding:0}
.tasks>li{border-bottom:1.5px solid var(--c-line)}
.task{display:flex;gap:14px;align-items:flex-start;padding:15px 0}
.task input[type=checkbox]{appearance:none;-webkit-appearance:none;flex:none;width:24px;height:24px;margin:1px 0 0;border:2px solid var(--c-ink);border-radius:50%;background:transparent;cursor:pointer;display:grid;place-items:center}
.task input[type=checkbox]:hover{background:var(--paper)}
.task input[type=checkbox]:checked{background:var(--rust);border-color:var(--rust)}
.task input[type=checkbox]:checked::after{content:"\2713";font-weight:800;font-size:.76rem;color:var(--cream);line-height:1}
.task .body{flex:1;min-width:0}
.task .txt{font-weight:700;font-size:1.03rem;overflow-wrap:anywhere;cursor:text}
.task.done .txt{color:var(--c-muted);text-decoration:line-through}
.task .meta{display:flex;flex-wrap:wrap;gap:5px;margin-top:6px}
.task .acts{display:flex;opacity:.7}
.task:hover .acts,.task:focus-within .acts{opacity:1}
.edit-in{width:100%}
.empty{color:var(--c-muted);padding:24px 0}
.empty b{display:block;font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-weight:500;font-size:1.6rem;color:var(--c-ink)}
.keys{font-size:.76rem;color:var(--c-muted);margin-top:18px;display:flex;gap:6px 18px;flex-wrap:wrap}
kbd{font:inherit;font-weight:700;border:1px solid var(--c-line);background:var(--paper);border-radius:6px;padding:0 6px;color:var(--ink)}

/* habits: sage */
.habits{display:flex;flex-direction:column;gap:12px;margin-top:6px}
.habits>li.habit{background:var(--paper);color:#22200E;border-radius:22px;padding:16px 18px}
.habit-top{display:flex;align-items:center;gap:10px}
.habit-name{font-weight:700;flex:1;min-width:0;overflow-wrap:anywhere}
.streak{font-size:.74rem;font-weight:700;color:var(--cream);background:var(--rust);border-radius:999px;padding:0 11px;white-space:nowrap;line-height:1.7}
.days{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:8px;margin-top:12px;max-width:440px}
.day{border:1.5px solid rgba(34,32,14,.35);background:transparent;border-radius:999px;padding:5px 0 4px;cursor:pointer;font-size:.62rem;letter-spacing:.1em;text-transform:uppercase;font-weight:700;color:#4A4A22;text-align:center;line-height:1.2}
.day b{display:block;font-family:var(--font-display);font-variation-settings:"SOFT" 100;font-weight:500;font-size:1.15rem;letter-spacing:0;font-variant-numeric:tabular-nums}
.day[aria-pressed=true]{background:var(--hc);border-color:var(--hc);color:var(--hci)}
.day.today{box-shadow:0 0 0 2px var(--paper),0 0 0 3.5px #22200E}
.dots{display:flex;flex-wrap:wrap;gap:3px;margin-top:12px;align-items:center}
.dots i{width:7px;height:7px;border-radius:50%;background:rgba(34,32,14,.18)}
.dots i.on{background:var(--hc)}
.dots span{font-size:.72rem;color:#4A4A22;margin-left:8px;font-weight:500}
.habits .ibtn{color:#4A4A22}

/* notes: amber */
.moods{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:10px;max-width:480px}
.mood{display:flex;flex-direction:column;align-items:center;gap:4px;border:0;background:var(--paper);border-radius:18px;padding:12px 2px 9px;cursor:pointer;font-size:.72rem;font-weight:700;color:#5A3410}
.mood[aria-pressed=true]{background:var(--rust);color:var(--cream)}
.win{width:100%;margin-top:16px;max-width:480px;display:block}
.trail{display:flex;gap:12px;margin-top:20px;align-items:flex-end;flex-wrap:wrap;background:var(--paper);color:#5A3410;border-radius:18px;padding:12px 18px;max-width:480px}
.tcol{display:flex;flex-direction:column;align-items:center;gap:5px;font-size:.66rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase}
.td{width:16px;height:16px;border-radius:50%;background:transparent;box-shadow:inset 0 0 0 1.5px rgba(43,20,9,.3)}
.td.m1{background:var(--sage);box-shadow:none}.td.m2{background:var(--cream);box-shadow:inset 0 0 0 1px rgba(43,20,9,.25)}.td.m3{background:var(--amber);box-shadow:none}.td.m4{background:var(--orange);box-shadow:none}.td.m5{background:var(--rust);box-shadow:none}
.trail .lbl{margin-right:6px;align-self:center;color:#5A3410}

/* patterns: orange */
.pat{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:20px}
@media (max-width:860px){.pat{grid-template-columns:minmax(0,1fr)}}
.panel{background:var(--paper);color:#2B1409;border-radius:22px;padding:20px 18px}
.plot{position:relative}
.chart{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:10px;height:190px;align-items:end;position:relative;padding-top:14px}
.bar-col{display:flex;flex-direction:column;justify-content:flex-end;height:100%;align-items:center;gap:6px;min-width:0}
.bar-wrap{flex:1;width:100%;display:flex;align-items:flex-end;justify-content:center}
.bar{width:min(34px,70%);border-radius:10px 10px 4px 4px;min-height:4px;background:var(--rust)}
.bar.b1{background:var(--orange)}.bar.b2{background:var(--amber)}.bar.b3{background:var(--sage)}
.bar-val{font-size:.72rem;color:#6B4A2E;font-weight:700;min-height:1.2em;font-variant-numeric:tabular-nums}
.bar-lbl{font-size:.62rem;letter-spacing:.12em;text-transform:uppercase;font-weight:700;color:#6B4A2E;padding:0 7px;border-radius:999px}
.bar-lbl.today{background:#2B1409;color:var(--cream)}
.goal{position:absolute;left:0;right:0;border-top:2px dashed #2B1409;pointer-events:none}
.goal span{position:absolute;right:0;top:-1.7em;font-size:.64rem;letter-spacing:.14em;text-transform:uppercase;font-weight:700;color:#2B1409;background:var(--paper);padding-left:6px}
.goal-in{display:flex;align-items:center;gap:10px;font-size:.82rem;font-weight:700}
.goal-in input{width:78px;padding:6px 10px}
.insights{display:flex;flex-direction:column;gap:16px}
.insights li{display:flex;gap:12px;align-items:flex-start;line-height:1.5}
.insights li::before{content:"";flex:none;width:9px;height:9px;margin-top:7px;border-radius:50%;background:var(--rust)}
.insights li:nth-child(4n+2)::before{background:var(--orange)}
.insights li:nth-child(4n+3)::before{background:var(--amber)}
.insights li:nth-child(4n+4)::before{background:var(--sage)}
@media (prefers-reduced-motion:no-preference){.bar{transition:height .4s ease}.btn,.tab,.day,.mood,.wd,.ibtn,.btn-go,.btn-ghost{transition:background .15s,color .15s,filter .15s}}

/* toast */
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translate(-50%,14px);opacity:0;pointer-events:none;z-index:50;
  background:var(--deep);color:var(--cream);border-radius:999px;padding:8px 8px 8px 20px;display:flex;gap:12px;align-items:center;max-width:calc(100% - 32px);font-weight:700;font-size:.9rem;box-shadow:0 0 0 2px var(--cream)}
.toast.show{opacity:1;transform:translate(-50%,0);pointer-events:auto}
.toast button{border:0;border-radius:999px;background:var(--amber);color:var(--deep);font-weight:700;padding:4px 16px;cursor:pointer}
@media (prefers-reduced-motion:no-preference){.toast{transition:opacity .25s,transform .25s}}
</style>
</head>
<body>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<div class="app">
  <div class="ribbon" aria-hidden="true">
    <i style="background:#F2A22B"></i><i style="background:#D95A00"></i><i style="background:#9E3F17"></i><i style="background:#A7AE7C"></i><i style="background:#FCE4B8"></i>
  </div>

  <div class="layout">
    <aside class="side">
      <div class="side-top"><span class="mark"><i></i>Daybook</span><span class="status" id="status" role="status">Loading…</span></div>
      <div>
        <h1 class="hello" id="hello"></h1>
        <p class="subline" id="subline"></p>
      </div>
      <div class="intent">
        <label for="intention">Today's intention</label>
        <input type="text" id="intention" maxlength="120" placeholder="One thing worth doing well">
      </div>
      <div class="stats" id="glance"></div>

      <section class="focus" aria-labelledby="f-h">
        <div class="focus-head"><h2 id="f-h">Focus</h2><span class="sess" id="sess"></span></div>
        <div class="modes" role="group" aria-label="Timer mode">
          <button class="tab" type="button" data-m="focus" aria-pressed="true">Focus</button>
          <button class="tab" type="button" data-m="short" aria-pressed="false">Short break</button>
          <button class="tab" type="button" data-m="long" aria-pressed="false">Long break</button>
        </div>
        <div class="ring">
          <svg width="212" height="212" viewBox="0 0 212 212" aria-hidden="true">
            <circle cx="106" cy="106" r="100" fill="none" stroke="rgba(252,228,184,.28)" stroke-width="6"/>
            <circle id="ring-p" cx="106" cy="106" r="100" fill="none" stroke="#F2A22B" stroke-width="6" stroke-linecap="round" stroke-dasharray="628.32" stroke-dashoffset="0"/>
          </svg>
          <div class="time"><span id="clock">25:00</span><small id="mode-lbl">Focus</small></div>
        </div>
        <div class="row"><select id="timer-task" aria-label="Task for this session"><option value="">No task selected</option></select></div>
        <div class="row">
          <button class="btn-go" id="t-start" type="button">Start</button>
          <button class="btn-ghost" id="t-reset" type="button">Reset</button>
          <label class="len" for="t-len">Minutes <input type="number" id="t-len" min="1" max="180" value="25"></label>
        </div>
        <div class="note" id="timer-note" role="status"></div>
      </section>
    </aside>

    <main class="content">
      <section class="card c-cream" aria-labelledby="t-h">
        <div class="card-head"><h2 id="t-h">Tasks</h2><span class="eyebrow" id="task-sub"></span></div>
        <form class="add" id="task-form" autocomplete="off">
          <label class="sr" for="task-text">New task</label>
          <input type="text" id="task-text" maxlength="200" placeholder="Try: Call mum tomorrow 6pm !high #family">
          <label class="sr" for="task-pri">Priority</label>
          <select id="task-pri"><option value="med">Medium</option><option value="high">High</option><option value="low">Low</option></select>
          <label class="sr" for="task-due">Due date</label>
          <input type="date" id="task-due">
          <button class="btn primary" type="submit">Add</button>
        </form>
        <div class="preview" id="preview" aria-live="polite"></div>
        <div class="pick" id="pick" hidden></div>
        <div id="overdue-note"></div>
        <div class="week" id="week" role="group" aria-label="Filter tasks by day"></div>
        <div class="tabs" id="tabs" role="group" aria-label="Task view"></div>
        <div class="tags" id="tags" role="group" aria-label="Filter by tag"></div>
        <ul class="tasks" id="task-list"></ul>
        <div class="keys"><span><kbd>N</kbd> new task</span><span><kbd>Space</kbd> start or pause timer</span><span>Click a task to edit it</span></div>
      </section>

      <section class="card c-sage" aria-labelledby="h-h">
        <div class="card-head"><h2 id="h-h">Habits</h2><span class="eyebrow">Tap a day to mark it</span></div>
        <form class="add" id="habit-form" autocomplete="off">
          <label class="sr" for="habit-text">New habit</label>
          <input type="text" id="habit-text" maxlength="60" placeholder="A habit worth keeping">
          <button class="btn primary" type="submit">Add habit</button>
        </form>
        <ul class="habits" id="habit-list"></ul>
      </section>

      <section class="card c-amber" aria-labelledby="m-h">
        <div class="card-head"><h2 id="m-h">Evening notes</h2><span class="eyebrow" id="mood-sub"></span></div>
        <div class="moods" id="moods" role="group" aria-label="How did today feel?"></div>
        <label class="sr" for="win">One good thing from today</label>
        <input type="text" class="win" id="win" maxlength="160" placeholder="One good thing from today">
        <div class="trail" id="trail"></div>
      </section>

      <section class="card c-orange" aria-labelledby="w-h">
        <div class="card-head">
          <h2 id="w-h">Patterns</h2>
          <label class="goal-in" for="goal">Daily focus goal (min) <input type="number" id="goal" min="10" max="720" step="10" value="120"></label>
        </div>
        <div class="pat">
          <div class="panel plot"><div class="chart" id="chart"></div></div>
          <ul class="panel insights" id="insights"></ul>
        </div>
      </section>
    </main>
  </div>
</div>

<script>
(function(){
  'use strict';
  var LS = 'daybook-v1';
  var S = null, saveTimer = null;
  var F = {view:'open', tag:null, day:null};
  var editing = null, editingName = false, undoSnap = null, toastT = 0;
  var $ = function(s){ return document.querySelector(s); };
  var pad = function(n){ return String(n).padStart(2,'0'); };
  var key = function(d){ return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate()); };
  var todayKey = function(){ return key(new Date()); };
  function parseKey(k){ var p=k.split('-').map(Number); return new Date(p[0],p[1]-1,p[2]); }
  function addDays(k,n){ var p=k.split('-').map(Number); return key(new Date(p[0],p[1]-1,p[2]+n)); }
  var uid = function(){ return Math.random().toString(36).slice(2,9); };
  var reduce = window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches;
  var DAYS = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];

  function h(tag, props){
    var e = document.createElement(tag);
    for (var k in (props||{})) {
      var v = props[k];
      if (k==='class') e.className = v;
      else if (k.indexOf('on')===0) e.addEventListener(k.slice(2), v);
      else if (v===true) e.setAttribute(k,'');
      else if (v!==false && v!=null) e.setAttribute(k,v);
    }
    for (var i=2;i<arguments.length;i++){
      [].concat(arguments[i]).forEach(function(c){ if (c!=null && c!==false) e.append(c.nodeType ? c : document.createTextNode(String(c))); });
    }
    return e;
  }
  var IC = {
    pencil:'<path d="M4 20l1-4L16 5l3 3L8 19z"/><path d="M14 7l3 3"/>',
    trash:'<path d="M5 7h14M10 7V4.500h4V7M7 7l1 13h8l1-13"/>'
  };
  function icon(n, size){
    var s = document.createElement('span');
    s.innerHTML = '<svg viewBox="0 0 24 24" width="'+(size||18)+'" height="'+(size||18)+'" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">'+IC[n]+'</svg>';
    return s.firstChild;
  }

  /* ---------- natural-language quick add ---------- */
  var WD = {sunday:0,sun:0,monday:1,mon:1,tuesday:2,tues:2,tue:2,wednesday:3,weds:3,wed:3,thursday:4,thurs:4,thur:4,thu:4,friday:5,fri:5,saturday:6,sat:6};
  var MO = {jan:0,feb:1,mar:2,apr:3,may:4,jun:5,jul:6,aug:7,sept:8,sep:8,oct:9,nov:10,dec:11};
  var WD_RE = new RegExp('(?:^|\\s)(?:on\\s+)?(next\\s+)?('+Object.keys(WD).sort(function(a,b){return b.length-a.length;}).join('|')+')(?=\\s|$|[,.])','i');
  var MO_NAMES = Object.keys(MO).sort(function(a,b){return b.length-a.length;}).join('|');
  var MD_RE = new RegExp('(?:^|\\s)(?:on\\s+)?('+MO_NAMES+')[a-z]*\\.?\\s+(\\d{1,2})(?:st|nd|rd|th)?(?=\\s|$|[,.])','i');
  var DM_RE = new RegExp('(?:^|\\s)(?:on\\s+)?(\\d{1,2})(?:st|nd|rd|th)?\\s+('+MO_NAMES+')[a-z]*\\.?(?=\\s|$|[,.])','i');
  function parseQuick(input){
    var rest = ' '+input+' ', out = {text:'',pri:null,due:'',time:'',tags:[]}, t = todayKey(), m;
    function cut(re, fn){ var done=false; rest = rest.replace(re, function(){ if(done) return arguments[0]; done=true; return fn.apply(null, arguments) || ' '; }); return done; }
    if (!cut(/\s(?:!{3}|!high|!h|p1)(?=\s)/i, function(){ out.pri='high'; }))
      if (!cut(/\s(?:!{2}|!med|!m|p2)(?=\s)/i, function(){ out.pri='med'; }))
        cut(/\s(?:!low|!l|!|p3)(?=\s)/i, function(){ out.pri='low'; });
    rest = rest.replace(/\s#([\w-]+)(?=\s)/g, function(a,g){ var tg=g.toLowerCase(); if(out.tags.indexOf(tg)<0) out.tags.push(tg); return ' '; });
    if (!cut(/\s(?:at\s+)?(\d{1,2})(?::(\d{2}))?\s*(am|pm)(?=\s|$|[,.])/i, function(a,hh,mm,ap){
      var H = Number(hh)%12 + (/pm/i.test(ap) ? 12 : 0); out.time = pad(H)+':'+pad(mm||'00'); }))
      cut(/\sat\s+([01]?\d|2[0-3]):([0-5]\d)(?=\s|$)/i, function(a,hh,mm){ out.time = pad(hh)+':'+mm; });
    if (cut(/\s(?:today|tonight)(?=\s|$|[,.])/i, function(){ out.due = t; })) {}
    else if (cut(/\s(?:tomorrow|tmrw|tmr)(?=\s|$|[,.])/i, function(){ out.due = addDays(t,1); })) {}
    else if (cut(/\sin\s+(\d+)\s+(day|days|week|weeks)(?=\s|$|[,.])/i, function(a,n,u){ out.due = addDays(t, Number(n)*(/week/i.test(u)?7:1)); })) {}
    else if (cut(/\snext\s+week(?=\s|$|[,.])/i, function(){ out.due = addDays(t,7); })) {}
    else if ((m = rest.match(WD_RE))) {
      var idx = WD[m[2].toLowerCase()], diff = (idx - parseKey(t).getDay() + 7) % 7; if (!diff) diff = 7;
      out.due = addDays(t, diff + (m[1] ? 7 : 0)); rest = rest.replace(WD_RE, ' ');
    } else if ((m = rest.match(MD_RE))) { out.due = monthDay(MO[m[1].toLowerCase()], Number(m[2])); rest = rest.replace(MD_RE, ' '); }
    else if ((m = rest.match(DM_RE))) { out.due = monthDay(MO[m[2].toLowerCase()], Number(m[1])); rest = rest.replace(DM_RE, ' '); }
    out.text = rest.replace(/\s+/g,' ').trim();
    return out;
  }
  function monthDay(mo, d){
    if (d<1 || d>31) return '';
    var now = new Date(), y = now.getFullYear(), c = new Date(y,mo,d);
    if (c.getMonth()!==mo) return '';
    if (key(c) < todayKey()) c = new Date(y+1,mo,d);
    return key(c);
  }
  function fmtTime(s){ if(!s) return ''; var p=s.split(':').map(Number); return ((p[0]%12)||12)+':'+pad(p[1])+' '+(p[0]>=12?'PM':'AM'); }
  function dueLabel(k){
    var t = todayKey();
    if (k===t) return 'Today';
    if (k===addDays(t,1)) return 'Tomorrow';
    if (k===addDays(t,-1)) return 'Yesterday';
    return parseKey(k).toLocaleDateString(undefined,{weekday:'short',day:'numeric',month:'short'});
  }
  function renderPreview(){
    var v = $('#task-text').value, box = $('#preview'); box.replaceChildren();
    if (!v.trim()) { box.append('Dates, times, !priority and #tags are picked up as you type.'); return; }
    var p = parseQuick(v), any = false;
    box.append(h('span',{style:'margin-right:2px'},'Adding'));
    function add(c, t){ box.append(h('span',{class:'chip '+c}, t)); any = true; }
    if (p.due) add('when', dueLabel(p.due));
    if (p.time) add('when', fmtTime(p.time));
    if (p.pri) add(p.pri, {high:'High',med:'Medium',low:'Low'}[p.pri]+' priority');
    p.tags.forEach(function(tg){ add('tag','#'+tg); });
    if (!any) { box.replaceChildren('Tip: add "tomorrow", "fri 3pm", "!high" or "#work" and I will sort it out.'); }
  }

  /* ---------- state ---------- */
  function sample(){
    var t = todayKey(), ex = [], focus = {};
    [[-6,50],[-5,75],[-4,100],[-3,0],[-2,125],[-1,60]].forEach(function(p){ var d=addDays(t,p[0]); if(p[1]) focus[d]=p[1]; ex.push(d); });
    var log = function(offs){ var o={}; offs.forEach(function(n){ o[addDays(t,n)]=true; }); return o; };
    return {
      goal:120, name:'', intention:{}, journal:{}, sessions:{}, exFocus:ex, focus:focus,
      tasks:[
        {id:uid(),text:'Plan the week ahead',pri:'high',due:t,time:'',tags:['planning'],done:false,focus:0,ex:true},
        {id:uid(),text:'Reply to pending emails',pri:'med',due:t,time:'17:00',tags:['work'],done:false,focus:0,ex:true},
        {id:uid(),text:'Call mum',pri:'med',due:addDays(t,1),time:'18:30',tags:['family'],done:false,focus:0,ex:true},
        {id:uid(),text:'Read a chapter',pri:'low',due:addDays(t,3),time:'',tags:['me-time'],done:false,focus:0,ex:true},
        {id:uid(),text:'Book the dentist',pri:'high',due:addDays(t,-1),time:'',tags:['health'],done:false,focus:0,ex:true},
        {id:uid(),text:'Water the plants',pri:'low',due:'',time:'',tags:[],done:true,doneAt:t,focus:0,ex:true}
      ],
      habits:[
        {id:uid(),name:'Walk for 20 minutes',log:log([-9,-8,-6,-5,-3,-2,-1]),ex:true},
        {id:uid(),name:'Read before bed',log:log([-12,-5,-4,-2]),ex:true}
      ]
    };
  }
  function obj(v){ return v && typeof v==='object' && !Array.isArray(v) ? v : {}; }
  function normalize(s){
    s = obj(s);
    return {
      goal: Number(s.goal)>0 ? Number(s.goal) : 120,
      name: typeof s.name==='string' ? s.name : '',
      tasks: Array.isArray(s.tasks) ? s.tasks : [],
      habits: Array.isArray(s.habits) ? s.habits : [],
      focus: obj(s.focus), exFocus: Array.isArray(s.exFocus) ? s.exFocus : [],
      intention: obj(s.intention), journal: obj(s.journal), sessions: obj(s.sessions)
    };
  }
  function setStatus(t){ $('#status').textContent = t; }
  function persist(){
    try { localStorage.setItem(LS, JSON.stringify(S)); } catch(e){}
    setStatus('Saving…');
    clearTimeout(saveTimer); saveTimer = setTimeout(flush, 600);
  }
  function flush(){ setStatus('Saved on this device'); }

  /* ---------- toast + undo ---------- */
  function snap(){ undoSnap = JSON.stringify(S); }
  function toast(msg, withUndo){
    var t = $('#toast'); t.replaceChildren(h('span',null,msg));
    if (withUndo) t.append(h('button',{type:'button',onclick:doUndo},'Undo'));
    t.classList.add('show'); clearTimeout(toastT);
    toastT = setTimeout(function(){ t.classList.remove('show'); }, withUndo ? 6000 : 2600);
  }
  function doUndo(){
    if (!undoSnap) return;
    S = normalize(JSON.parse(undoSnap)); undoSnap = null;
    persist(); renderAll(); toast('Undone');
  }

  /* ---------- helpers ---------- */
  function minutesLabel(m){ if(!m) return '0 min'; var hh=Math.floor(m/60), mm=m%60; return hh ? hh+' h'+(mm?' '+mm+' min':'') : mm+' min'; }
  function shortMinutes(m){ if(!m) return '0m'; var hh=Math.floor(m/60), mm=m%60; return hh ? hh+'h'+(mm?' '+mm+'m':'') : mm+'m'; }
  function streak(hb){
    var t = todayKey(), k = hb.log[t] ? t : addDays(t,-1), n = 0;
    while (hb.log[k]) { n++; k = addDays(k,-1); }
    return n;
  }
  function openTasks(){ return S.tasks.filter(function(x){ return !x.done; }); }
  var PRI = {high:0,med:1,low:2}, PRI_L = {high:'High',med:'Medium',low:'Low'};

  function suggest(){
    var t = todayKey(), best = null;
    openTasks().forEach(function(x){
      var sc = {high:30,med:15,low:5}[x.pri]||10, why = [];
      if (x.due) {
        var dd = Math.round((parseKey(x.due)-parseKey(t))/86400000);
        if (dd<0) { sc += 50 + Math.min(10,-dd)*2; why.push('Overdue by '+(-dd)+(dd===-1?' day':' days')); }
        else if (dd===0) { sc += 40; why.push('Due today'); }
        else if (dd===1) { sc += 20; why.push('Due tomorrow'); }
        else if (dd<=3) { sc += 8; why.push('Due '+dueLabel(x.due)); }
      }
      if (x.pri==='high') why.push('High priority');
      if (x.focus) { sc += 3; why.push('Already started'); }
      if (!best || sc>best.sc) best = {task:x, sc:sc, why:why};
    });
    return best;
  }

  /* ---------- render ---------- */
  function renderGreeting(){
    var now = new Date(), hr = now.getHours(), t = todayKey();
    var g = hr<5 ? 'Still up' : hr<12 ? 'Good morning' : hr<17 ? 'Good afternoon' : 'Good evening';
    var hello = $('#hello'); hello.replaceChildren(g+', ');
    if (editingName) {
      var inp = h('input',{type:'text',class:'name-in',maxlength:'24','aria-label':'Your name',value:S.name||''});
      var save = function(){ S.name = inp.value.trim(); editingName = false; persist(); renderGreeting(); };
      inp.addEventListener('keydown', function(e){ if(e.key==='Enter') save(); if(e.key==='Escape'){ editingName=false; renderGreeting(); } });
      inp.addEventListener('blur', function(){ if(editingName) save(); });
      hello.append(inp); setTimeout(function(){ inp.focus(); inp.select(); },0);
    } else {
      hello.append(h('button',{class:'name-btn',type:'button',title:'Click to change your name',onclick:function(){ editingName=true; renderGreeting(); }}, S.name || 'friend'));
    }
    var dueN = openTasks().filter(function(x){ return x.due && x.due<=t; }).length;
    var mins = S.focus[t]||0;
    var bits = [now.toLocaleDateString(undefined,{weekday:'long',day:'numeric',month:'long'})+'.'];
    bits.push(dueN ? dueN+(dueN===1?' task is':' tasks are')+' waiting for today.' : 'Nothing is overdue or due today.');
    if (mins) bits.push(minutesLabel(mins)+' of focus so far.');
    $('#subline').textContent = bits.join(' ');
    var inEl = $('#intention'); if (document.activeElement!==inEl) inEl.value = S.intention[t]||'';
  }
  function renderGlance(){
    var t = todayKey();
    var doneT = S.tasks.filter(function(x){ return x.done && x.doneAt===t; }).length;
    var dueN = openTasks().filter(function(x){ return x.due && x.due<=t; }).length;
    var tp = (doneT+dueN) ? doneT/(doneT+dueN) : 0;
    var mins = S.focus[t]||0, hd = S.habits.filter(function(x){ return x.log[t]; }).length;
    var el = $('#glance'); el.replaceChildren();
    function stat(l, n, s, pct){ return h('div',{class:'stat'}, h('div',{class:'l'},l), h('div',{class:'n'},n),
      h('div',{class:'meter'}, h('i',{style:'width:'+Math.round(Math.min(1,pct)*100)+'%'})), h('div',{class:'s'},s)); }
    el.append(
      stat('Tasks', doneT+' done', dueN ? dueN+' to go today' : 'All clear', tp),
      stat('Focus', shortMinutes(mins), 'Goal '+shortMinutes(S.goal), mins/S.goal),
      stat('Habits', hd+' of '+S.habits.length, hd && hd===S.habits.length ? 'A full day' : 'Checked today', S.habits.length ? hd/S.habits.length : 0)
    );
  }
  function renderPick(){
    var box = $('#pick'), s = suggest();
    box.replaceChildren();
    if (!s) { box.hidden = true; return; }
    box.hidden = false;
    box.append(
      h('div',{class:'grow'},
        h('div',{class:'eyebrow'}, 'Start here'),
        h('div',{class:'what'}, s.task.text),
        h('div',{class:'why'}, s.why.length ? s.why.join(' · ') : 'A calm next step')),
      h('button',{class:'btn primary',type:'button',onclick:function(){ focusOn(s.task.id); }}, 'Focus on this')
    );
  }
  function focusOn(id){
    var sel = $('#timer-task'); sel.value = id;
    if (T.mode!=='focus') setMode('focus');
    $('#timer-note').textContent = 'Ready when you are. Press Start.';
    $('.focus').scrollIntoView({behavior: reduce ? 'auto' : 'smooth', block:'center'});
    $('#t-start').focus({preventScroll:true});
  }
  function renderOverdue(){
    var t = todayKey(), box = $('#overdue-note'); box.replaceChildren();
    var od = openTasks().filter(function(x){ return x.due && x.due<t; });
    var ex = S.tasks.some(function(x){return x.ex;}) || S.habits.some(function(x){return x.ex;}) || S.exFocus.length;
    if (od.length) box.append(h('div',{class:'notice warn'},
      h('span',null, od.length+(od.length===1?' task has':' tasks have')+' slipped past their date.'),
      h('button',{class:'link',type:'button',onclick:function(){ snap(); od.forEach(function(x){ x.due = todayKey(); }); persist(); renderAll(); toast('Moved to today', true); }},'Move to today')));
    if (ex) box.append(h('div',{class:'notice'},
      h('span',null,'The tasks, habits and focus history shown are examples so you can look around.'),
      h('button',{class:'link',type:'button',onclick:function(){
        snap(); S.tasks = S.tasks.filter(function(x){return !x.ex;}); S.habits = S.habits.filter(function(x){return !x.ex;});
        S.exFocus.forEach(function(k){ delete S.focus[k]; }); S.exFocus = []; persist(); renderAll(); toast('Fresh start', true);
      }},'Clear examples')));
  }
  function renderWeek(){
    var t = todayKey(), box = $('#week'); box.replaceChildren();
    var open = openTasks();
    for (var i=0;i<7;i++){
      (function(k){
        var d = parseKey(k), n = open.filter(function(x){ return x.due===k; }).length;
        box.append(h('button',{type:'button',class:'wd'+(k===t?' today':''),'aria-pressed':F.day===k?'true':'false',
          'aria-label':d.toLocaleDateString(undefined,{weekday:'long',day:'numeric',month:'long'})+', '+n+(n===1?' task':' tasks'),
          onclick:function(){ F.day = F.day===k ? null : k; if (F.day) F.view='open'; renderTasks(); renderWeek(); renderTabs(); }},
          d.toLocaleDateString(undefined,{weekday:'short'}), h('b',null,d.getDate()), h('i',null, n ? n+(n===1?' task':' tasks') : '')));
      })(addDays(t,i));
    }
  }
  function renderTabs(){
    var t = todayKey(), open = openTasks();
    var counts = {open:open.length, today:open.filter(function(x){return x.due && x.due<=t;}).length,
      upcoming:open.filter(function(x){return x.due && x.due>t;}).length, done:S.tasks.filter(function(x){return x.done;}).length};
    var box = $('#tabs'); box.replaceChildren();
    [['open','All open'],['today','Today'],['upcoming','Upcoming'],['done','Done']].forEach(function(p){
      box.append(h('button',{type:'button',class:'tab','aria-pressed':(!F.day && F.view===p[0])?'true':'false',
        onclick:function(){ F.view = p[0]; F.day = null; renderTasks(); renderWeek(); renderTabs(); }}, p[1]+' ('+counts[p[0]]+')'));
    });
    var tg = {}; S.tasks.forEach(function(x){ if(!x.done) (x.tags||[]).forEach(function(g){ tg[g]=(tg[g]||0)+1; }); });
    var tb = $('#tags'); tb.replaceChildren();
    if (F.tag && !tg[F.tag]) F.tag = null;
    Object.keys(tg).sort().forEach(function(g){
      tb.append(h('button',{type:'button',class:'chip tag','aria-pressed':F.tag===g?'true':'false',
        onclick:function(){ F.tag = F.tag===g ? null : g; renderTasks(); renderTabs(); }}, '#'+g+' '+tg[g]));
    });
  }
  function visibleTasks(){
    var t = todayKey();
    return S.tasks.filter(function(x){
      if (F.view==='done' && !F.day) { if (!x.done) return false; }
      else {
        if (x.done) return false;
        if (F.day) { if (x.due!==F.day) return false; }
        else if (F.view==='today') { if (!(x.due && x.due<=t)) return false; }
        else if (F.view==='upcoming') { if (!(x.due && x.due>t)) return false; }
      }
      if (F.tag && (x.tags||[]).indexOf(F.tag)<0) return false;
      return true;
    }).sort(function(a,b){
      if (F.view==='done' && !F.day) return (b.doneAt||'').localeCompare(a.doneAt||'');
      return (PRI[a.pri]-PRI[b.pri]) || (a.due||'9999').localeCompare(b.due||'9999') || (a.time||'').localeCompare(b.time||'');
    });
  }
  function renderTasks(){
    var t = todayKey(), list = visibleTasks(), ul = $('#task-list'); ul.replaceChildren();
    $('#task-sub').textContent = openTasks().length+' open';
    if (!list.length) {
      var msg = F.view==='done' && !F.day ? ['Nothing finished yet','Completed tasks will collect here.'] :
        (F.day||F.tag||F.view==='today'||F.view==='upcoming') ? ['Nothing here','Try another day or view, or add something above.'] :
        ['A clear slate','Add your first task above. Plain words work fine.'];
      ul.append(h('li',{class:'empty'}, h('b',null,msg[0]), msg[1]));
    }
    list.forEach(function(x){
      var li = h('li',{class:'task'+(x.done?' done':'')});
      var cb = h('input',{type:'checkbox','aria-label':'Mark done: '+x.text,onchange:function(){ toggleTask(x.id); }});
      cb.checked = !!x.done;
      var txt;
      if (editing===x.id) {
        txt = h('input',{type:'text',class:'edit-in',maxlength:'200','aria-label':'Edit task',value:x.text});
        var commit = function(){ var v = txt.value.trim(); editing = null; if (v && v!==x.text) { x.text = v; persist(); } renderAll(); };
        txt.addEventListener('keydown', function(e){ if(e.key==='Enter') commit(); if(e.key==='Escape'){ editing=null; renderTasks(); } });
        txt.addEventListener('blur', function(){ if(editing===x.id) commit(); });
        setTimeout(function(){ txt.focus(); },0);
      } else {
        txt = h('div',{class:'txt',title:'Click to edit',onclick:function(){ editing = x.id; renderTasks(); }}, x.text);
      }
      var over = !x.done && x.due && x.due<t;
      var meta = h('div',{class:'meta'},
        x.due ? h('span',{class:'chip '+(over?'over':'when')}, (over?'Overdue · ':'')+dueLabel(x.due)+(x.time?' · '+fmtTime(x.time):'')) : (x.time ? h('span',{class:'chip when'},fmtTime(x.time)) : null),
        h('span',{class:'chip '+x.pri}, PRI_L[x.pri]||'Medium'),
        (x.tags||[]).map(function(g){ return h('span',{class:'chip tag'},'#'+g); }),
        x.focus ? h('span',{class:'chip focus'},'Focused '+minutesLabel(x.focus)) : null);
      li.append(cb, h('div',{class:'body'}, txt, meta),
        h('div',{class:'acts'},
          h('button',{class:'ibtn',type:'button','aria-label':'Edit task: '+x.text,onclick:function(){ editing = x.id; renderTasks(); }}, icon('pencil',16)),
          h('button',{class:'ibtn',type:'button','aria-label':'Delete task: '+x.text,onclick:function(){ delTask(x.id); }}, icon('trash',16))));
      ul.append(li);
    });
    renderTimerTasks();
  }
  function renderTimerTasks(){
    var sel = $('#timer-task'), cur = sel.value;
    sel.replaceChildren(h('option',{value:''},'No task selected'));
    openTasks().forEach(function(x){ sel.append(h('option',{value:x.id}, x.text.length>46 ? x.text.slice(0,45)+'…' : x.text)); });
    if ([].some.call(sel.options,function(o){return o.value===cur;})) sel.value = cur;
  }
  var HCOL = [['var(--rust)','var(--cream)'],['var(--orange)','var(--deep)'],['var(--amber)','var(--deep)']];
  function renderHabits(){
    var ul = $('#habit-list'); ul.replaceChildren();
    if (!S.habits.length) ul.append(h('li',{class:'habit'}, h('b',null,'No habits yet. '), 'Choose one small thing you would like to keep doing.'));
    var t = todayKey();
    S.habits.forEach(function(hb, idx){
      var col = HCOL[idx%HCOL.length];
      var days = h('div',{class:'days'});
      for (var i=6;i>=0;i--){
        (function(k){
          var d = parseKey(k);
          days.append(h('button',{class:'day'+(k===t?' today':''),type:'button','aria-pressed':hb.log[k]?'true':'false',
            'aria-label':hb.name+', '+d.toLocaleDateString(undefined,{weekday:'long',day:'numeric',month:'short'}),
            onclick:function(){ toggleHabit(hb.id,k); }}, d.toLocaleDateString(undefined,{weekday:'short'}).slice(0,3), h('b',null,d.getDate())));
        })(addDays(t,-i));
      }
      var dots = h('div',{class:'dots','aria-hidden':'true'}), n28 = 0;
      for (var j=27;j>=0;j--){ var on = !!hb.log[addDays(t,-j)]; if(on) n28++; dots.append(h('i',{class:on?'on':''})); }
      dots.append(h('span',null, n28+' of the last 28 days'));
      var s = streak(hb);
      ul.append(h('li',{class:'habit',style:'--hc:'+col[0]+';--hci:'+col[1]},
        h('div',{class:'habit-top'},
          h('span',{class:'habit-name'}, hb.name),
          s ? h('span',{class:'streak'}, s+' day streak') : null,
          h('button',{class:'ibtn',type:'button','aria-label':'Delete habit: '+hb.name,onclick:function(){ delHabit(hb.id); }}, icon('trash',16))),
        days, dots));
    });
  }
  var MOODS = [null,'Low','Meh','Okay','Good','Glowing'];
  var MOUTH = [null,'M9 21q5-5 10 0','M9 20q5-2.500 10 0','M9 19.500h10','M9 18q5 4 10 0','M8.500 17q5.500 7 11 0'];
  function face(l, size){
    var s = document.createElement('span');
    s.innerHTML = '<svg viewBox="0 0 28 28" width="'+size+'" height="'+size+'" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="14" cy="14" r="12.500"/>'
      +'<circle cx="10.500" cy="12" r=".9" fill="currentColor"/><circle cx="17.500" cy="12" r=".9" fill="currentColor"/><path d="'+MOUTH[l]+'"/></svg>';
    return s.firstChild;
  }
  function renderMood(){
    var t = todayKey(), j = S.journal[t] || {}, box = $('#moods'); box.replaceChildren();
    for (var l=1;l<=5;l++){
      (function(l){
        box.append(h('button',{type:'button',class:'mood','aria-pressed':j.mood===l?'true':'false','aria-label':'Feeling '+MOODS[l].toLowerCase(),
          onclick:function(){ var cur = S.journal[t] || {}; cur.mood = cur.mood===l ? 0 : l; S.journal[t] = cur; persist(); renderMood(); renderInsights(); }},
          face(l,28), MOODS[l]));
      })(l);
    }
    $('#mood-sub').textContent = j.mood ? 'Feeling '+MOODS[j.mood].toLowerCase() : 'How did today feel?';
    var w = $('#win'); if (document.activeElement!==w) w.value = j.win||'';
    var tr = $('#trail'); tr.replaceChildren(h('span',{class:'eyebrow lbl'},'Last 7 days'));
    for (var i=6;i>=0;i--){
      var k = addDays(t,-i), m = (S.journal[k]||{}).mood, d = parseKey(k);
      tr.append(h('div',{class:'tcol',title:d.toLocaleDateString(undefined,{weekday:'long'})+(m?': '+MOODS[m]:': no entry')},
        h('i',{class:'td m'+(m||0)}), d.toLocaleDateString(undefined,{weekday:'short'}).slice(0,1)));
    }
  }
  function sumFocus(from, n){ var s=0; for (var i=from;i<from+n;i++) s += S.focus[addDays(todayKey(),-i)]||0; return s; }
  function insights(){
    var out = [], t = todayKey(), cur = sumFocus(0,7), prev = sumFocus(7,7), i;
    if (cur || prev) {
      if (prev>0) {
        var d = Math.round((cur-prev)/prev*100);
        out.push(cur>=prev ? 'You focused for '+minutesLabel(cur)+' this week, up '+d+'% on last week.' : 'You focused for '+minutesLabel(cur)+' this week, '+Math.abs(d)+'% less than last week. A gentle restart is enough.');
      } else out.push('You have focused for '+minutesLabel(cur)+' over the last 7 days.');
    }
    var wd = [0,0,0,0,0,0,0], seen = 0;
    for (i=0;i<28;i++){ var m = S.focus[addDays(t,-i)]||0; if (m) { wd[parseKey(addDays(t,-i)).getDay()] += m; seen++; } }
    if (seen>=3) { var bi = wd.indexOf(Math.max.apply(null,wd)); out.push('Your strongest focus day tends to be '+DAYS[bi]+'.'); }
    var done7 = S.tasks.filter(function(x){ return x.done && x.doneAt && x.doneAt>=addDays(t,-6); }).length;
    if (done7) out.push('You finished '+done7+(done7===1?' task':' tasks')+' in the last 7 days.');
    if (S.habits.length) {
      var bestH = null, hw = [0,0,0,0,0,0,0], total = 0;
      S.habits.forEach(function(hb){
        var c = 0; for (i=0;i<7;i++) if (hb.log[addDays(t,-i)]) c++;
        if (!bestH || c>bestH.c) bestH = {n:hb.name,c:c};
        for (i=0;i<28;i++) if (hb.log[addDays(t,-i)]) { hw[parseKey(addDays(t,-i)).getDay()]++; total++; }
      });
      if (bestH && bestH.c) out.push(bestH.n+' is your steadiest habit: '+bestH.c+' of the last 7 days.');
      if (total>=6) out.push('You keep your habits best on '+DAYS[hw.indexOf(Math.max.apply(null,hw))]+'s.');
    }
    var hi = [], lo = [];
    Object.keys(S.journal).forEach(function(k){ var m = (S.journal[k]||{}).mood; if (m) ((S.focus[k]||0) >= S.goal/2 ? hi : lo).push(m); });
    if (hi.length>=2 && lo.length>=2) {
      var avg = function(a){ return a.reduce(function(x,y){return x+y;},0)/a.length; };
      if (avg(hi) >= avg(lo)+.5) out.push('Your mood runs higher on days with a solid stretch of focus.');
      else if (avg(lo) >= avg(hi)+.5) out.push('Long focus days seem to tire you. Protect your breaks.');
    }
    if (!out.length) out.push('Log a few focus sessions, habits and moods and your patterns will start to show here.');
    return out.slice(0,5);
  }
  function renderInsights(){
    var ul = $('#insights'); ul.replaceChildren();
    insights().forEach(function(s){ ul.append(h('li',null, h('span',null,s))); });
  }
  function renderChart(){
    var t = todayKey(), vals = [], i;
    for (i=6;i>=0;i--){ var k=addDays(t,-i); vals.push({k:k,m:S.focus[k]||0}); }
    var max = Math.max(S.goal, Math.max.apply(null, vals.map(function(v){return v.m;})), 30);
    var c = $('#chart'); c.replaceChildren();
    vals.forEach(function(v, idx){
      var isT = v.k===t;
      c.append(h('div',{class:'bar-col'},
        h('div',{class:'bar-val'}, v.m ? v.m : ''),
        h('div',{class:'bar-wrap'}, h('div',{class:'bar b'+(idx%4),style:'height:'+(v.m/max*100)+'%',title:minutesLabel(v.m)})),
        h('div',{class:'bar-lbl'+(isT?' today':'')}, isT ? 'Today' : parseKey(v.k).toLocaleDateString(undefined,{weekday:'short'}))));
    });
    var goal = h('div',{class:'goal'}, h('span',null,'Goal'));
    requestAnimationFrame(function(){
      var wrap = c.querySelector('.bar-wrap'); if (!wrap) return;
      var cr = c.getBoundingClientRect(), wr = wrap.getBoundingClientRect();
      goal.style.bottom = ((cr.bottom - wr.bottom) + wr.height*(S.goal/max)) + 'px'; goal.style.top = 'auto';
      c.querySelectorAll('.goal').forEach(function(g){ g.remove(); }); c.append(goal);
    });
    $('#goal').value = S.goal;
  }
  function renderAll(){
    renderGreeting(); renderGlance(); renderPick(); renderOverdue(); renderWeek(); renderTabs(); renderTasks();
    renderHabits(); renderMood(); renderChart(); renderInsights(); drawTimer();
  }
  function refreshTasksArea(){ renderGreeting(); renderGlance(); renderPick(); renderOverdue(); renderWeek(); renderTabs(); renderTasks(); renderInsights(); }

  /* ---------- actions ---------- */
  function toggleTask(id){
    var x = S.tasks.find(function(t){return t.id===id;}); if (!x) return;
    snap(); x.done = !x.done; x.doneAt = x.done ? todayKey() : null; persist(); refreshTasksArea();
    if (x.done) {
      var t = todayKey(), left = openTasks().filter(function(y){ return y.due && y.due<=t; }).length;
      toast(left===0 && x.due && x.due<=t ? 'Everything due today is done. Take a breath.' : 'Marked done', true);
    }
  }
  function delTask(id){ snap(); S.tasks = S.tasks.filter(function(t){return t.id!==id;}); persist(); refreshTasksArea(); toast('Task deleted', true); }
  function toggleHabit(id,k){
    var x = S.habits.find(function(t){return t.id===id;}); if (!x) return;
    if (x.log[k]) delete x.log[k]; else x.log[k] = true;
    persist(); renderGlance(); renderHabits(); renderInsights();
  }
  function delHabit(id){ snap(); S.habits = S.habits.filter(function(t){return t.id!==id;}); persist(); renderGlance(); renderHabits(); renderInsights(); toast('Habit deleted', true); }

  $('#task-text').addEventListener('input', renderPreview);
  $('#task-form').addEventListener('submit', function(e){
    e.preventDefault();
    var raw = $('#task-text').value.trim(); if (!raw) return;
    var p = parseQuick(raw);
    S.tasks.push({id:uid(), text:p.text||raw, pri:p.pri||$('#task-pri').value, due:p.due||$('#task-due').value||'', time:p.time||'', tags:p.tags, done:false, focus:0});
    $('#task-text').value=''; $('#task-due').value=''; $('#task-pri').value='med';
    persist(); renderPreview(); refreshTasksArea(); toast('Task added');
  });
  $('#habit-form').addEventListener('submit', function(e){
    e.preventDefault();
    var v = $('#habit-text').value.trim(); if (!v) return;
    S.habits.push({id:uid(),name:v,log:{}}); $('#habit-text').value='';
    persist(); renderGlance(); renderHabits();
  });
  $('#intention').addEventListener('input', function(){ S.intention[todayKey()] = this.value; persist(); });
  $('#win').addEventListener('input', function(){ var t=todayKey(), cur=S.journal[t]||{}; cur.win=this.value; S.journal[t]=cur; persist(); });
  $('#goal').addEventListener('change', function(){
    var v = Math.round(Number(this.value));
    if (v>=10 && v<=720) { S.goal = v; persist(); renderGlance(); renderChart(); renderInsights(); } else this.value = S.goal;
  });

  /* ---------- timer ---------- */
  var MODES = {focus:{len:25,label:'Focus'}, short:{len:5,label:'Short break'}, long:{len:15,label:'Long break'}};
  var T = {mode:'focus', len:25, left:25*60000, end:0, running:false, iv:null};
  var CIRC = 2*Math.PI*100;
  function fmt(ms){ var s=Math.max(0,Math.ceil(ms/1000)); return pad(Math.floor(s/60))+':'+pad(s%60); }
  function drawTimer(){
    $('#clock').textContent = fmt(T.left);
    $('#mode-lbl').textContent = MODES[T.mode].label;
    var frac = 1 - T.left/(T.len*60000), p = $('#ring-p');
    p.setAttribute('stroke-dashoffset', String(CIRC*(1-Math.min(1,Math.max(0,frac)))));
    $('#t-start').textContent = T.running ? 'Pause' : (T.left < T.len*60000 ? 'Resume' : 'Start');
    $('#t-len').disabled = T.running;
    var n = S ? (S.sessions[todayKey()]||0) : 0;
    $('#sess').textContent = T.mode==='focus' ? 'Session '+(n%4+1)+' of 4' : (n ? n+(n===1?' session':' sessions')+' today' : '');
    document.querySelectorAll('[data-m]').forEach(function(o){ o.setAttribute('aria-pressed', o.dataset.m===T.mode ? 'true':'false'); });
  }
  function setMode(m){
    stopTick(); T.mode = m; T.len = MODES[m].len; T.left = T.len*60000; T.running = false;
    $('#t-len').value = T.len; $('#timer-note').textContent = ''; drawTimer();
  }
  function stopTick(){ clearInterval(T.iv); T.iv = null; }
  function chime(){
    try {
      var A = window.AudioContext || window.webkitAudioContext; if (!A) return;
      var ctx = new A(), o = ctx.createOscillator(), g = ctx.createGain();
      o.type = 'sine'; o.frequency.value = 523; g.gain.setValueAtTime(.001,ctx.currentTime); g.gain.exponentialRampToValueAtTime(.09,ctx.currentTime+.05); g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+1.1);
      o.connect(g); g.connect(ctx.destination); o.start(); o.frequency.setValueAtTime(659,ctx.currentTime+.25); o.stop(ctx.currentTime+1.2);
    } catch(e){}
  }
  function finish(){
    stopTick(); T.running = false;
    var note;
    if (T.mode==='focus') {
      var t = todayKey(), len = T.len;
      S.focus[t] = (S.focus[t]||0) + len;
      var n = S.sessions[t] = (S.sessions[t]||0) + 1;
      var task = S.tasks.find(function(x){return x.id===$('#timer-task').value;});
      if (task) task.focus = (task.focus||0) + len;
      persist();
      var next = n%4===0 ? 'long' : 'short';
      setMode(next);
      note = len+' minutes'+(task ? ' on "'+task.text+'"' : '')+' logged. Take a '+MODES[next].len+'-minute break.';
      renderGlance(); renderChart(); renderInsights(); renderTasks(); renderGreeting();
    } else {
      setMode('focus'); note = 'Break over. Ready when you are.';
    }
    $('#timer-note').textContent = note; chime();
  }
  function tick(){
    T.left = T.end - Date.now();
    if (T.left <= 0) { T.left = 0; drawTimer(); finish(); return; }
    drawTimer();
  }
  function toggleTimer(){
    if (T.running) { T.left = T.end - Date.now(); T.running = false; stopTick(); drawTimer(); return; }
    T.running = true; T.end = Date.now() + T.left; $('#timer-note').textContent = '';
    T.iv = setInterval(tick, 250); drawTimer();
  }
  $('#t-start').addEventListener('click', toggleTimer);
  $('#t-reset').addEventListener('click', function(){ stopTick(); T.running=false; T.left=T.len*60000; $('#timer-note').textContent=''; drawTimer(); });
  $('#t-len').addEventListener('change', function(){
    var v = Math.round(Number(this.value));
    if (v>=1 && v<=180) { T.len = v; T.left = v*60000; drawTimer(); } else this.value = T.len;
  });
  document.querySelectorAll('[data-m]').forEach(function(b){ b.addEventListener('click', function(){ setMode(b.dataset.m); }); });
  document.addEventListener('keydown', function(e){
    var el = e.target, tag = el && el.tagName;
    if (tag==='INPUT' || tag==='TEXTAREA' || tag==='SELECT' || tag==='BUTTON' || e.metaKey || e.ctrlKey || e.altKey) return;
    if (e.key==='n' || e.key==='N') { e.preventDefault(); $('#task-text').focus(); }
    else if (e.key===' ') { e.preventDefault(); toggleTimer(); }
  });
  document.addEventListener('visibilitychange', function(){ if (!document.hidden) { renderAll(); if (T.running) tick(); } });
  window.addEventListener('resize', function(){ if (S) renderChart(); });

  /* ---------- start ---------- */
  var local = null;
  try { local = JSON.parse(localStorage.getItem(LS)); } catch(e){}
  S = local ? normalize(local) : sample();
  renderPreview(); renderAll();
  setStatus('Saved on this device');
})();
</script>
</body>
</html>
