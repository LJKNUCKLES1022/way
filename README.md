<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Tube Player</title>
<meta name="claude:search" content="A simple YouTube player. Paste a YouTube link to watch it in an embedded player, or type a search to get a list of matching videos to click and play. Dark and light themes, works on phones. Similar to a minimal YouTube viewer.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f6f4;--surface:#fff;--text:#1a1a1a;--muted:#6b6b6b;--line:#dcdcd6;--accent:#e02a2a;--accent-text:#fff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121212;--surface:#1e1e1e;--text:#f0f0f0;--muted:#9a9a9a;--line:#333;--accent:#ff4444;--accent-text:#111;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121212;--surface:#1e1e1e;--text:#f0f0f0;--muted:#9a9a9a;--line:#333;--accent:#ff4444;--accent-text:#111;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.4}
main{max-width:960px;margin:0 auto;padding:20px 16px 40px}
h1{font-size:1.4rem;margin:0 0 16px;display:flex;align-items:center;gap:8px}
h1 span{background:var(--accent);color:var(--accent-text);border-radius:6px;padding:0 8px;font-size:1rem;line-height:1.7}
.row{display:flex;gap:8px;margin-bottom:10px}
input{flex:1;min-width:0;padding:11px 13px;border:1px solid var(--line);border-radius:10px;background:var(--surface);color:var(--text);font-size:1rem}
input:focus{outline:2px solid var(--accent);outline-offset:1px}
button,.btn{padding:11px 16px;border:0;border-radius:10px;background:var(--accent);color:var(--accent-text);font-size:.95rem;font-weight:600;cursor:pointer;text-decoration:none;white-space:nowrap;display:inline-block}
button.alt,.btn.alt{background:var(--surface);color:var(--text);border:1px solid var(--line)}
button:disabled{opacity:.6;cursor:wait}
.label{font-size:.8rem;color:var(--muted);margin:14px 0 6px;font-weight:600;text-transform:uppercase;letter-spacing:.04em}
.player{aspect-ratio:16/9;width:100%;background:#000;border-radius:12px;overflow:hidden;margin-top:18px;display:none}
.player iframe{width:100%;height:100%;border:0}
.bar{display:none;margin-top:8px;gap:8px;flex-wrap:wrap;align-items:center}
.msg{color:var(--muted);font-size:.9rem;margin:8px 0}
.msg.err{color:var(--accent)}
.results{list-style:none;padding:0;margin:8px 0 0;display:grid;gap:8px}
.results li button{width:100%;text-align:left;background:var(--surface);color:var(--text);border:1px solid var(--line);font-weight:500;display:block;white-space:normal}
.results li button:hover{border-color:var(--accent)}
.results small{display:block;color:var(--muted);font-weight:400;margin-top:2px}
</style>
</head>
<body>
<main>
  <h1><span>▶</span> Tube Player</h1>

  <div class="label">Paste a link</div>
  <div class="row">
    <input id="link" type="text" placeholder="https://www.youtube.com/watch?v=…" autocomplete="off">
    <button id="watch">Watch</button>
  </div>

  <div class="label">Search</div>
  <div class="row">
    <input id="q" type="text" placeholder="Search for videos…" autocomplete="off">
    <button id="search">Search</button>
  </div>
  <div id="msg" class="msg"></div>
  <ul id="results" class="results"></ul>

  <div id="player" class="player"></div>
  <div id="bar" class="bar">
    <a id="ext" class="btn alt" target="_blank" rel="noopener">Open on YouTube</a>
    <a id="more" class="btn alt" target="_blank" rel="noopener">Search on YouTube</a>
  </div>
</main>

<script>
const $ = id => document.getElementById(id);
const msg = (t, err) => { $('msg').textContent = t || ''; $('msg').className = 'msg' + (err ? ' err' : ''); };

function parseId(s) {
  s = (s || '').trim();
  if (/^[\w-]{11}$/.test(s)) return s;
  const m = s.match(/(?:youtu\.be\/|[?&]v=|\/embed\/|\/shorts\/|\/live\/|\/v\/)([\w-]{11})/);
  return m ? m[1] : null;
}

function play(id) {
  const p = $('player');
  p.innerHTML = '';
  const f = document.createElement('iframe');
  f.src = 'https://www.youtube-nocookie.com/embed/' + id + '?autoplay=1&rel=0';
  f.allow = 'accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture; fullscreen';
  f.allowFullscreen = true;
  f.title = 'YouTube video player';
  p.appendChild(f);
  p.style.display = 'block';
  $('bar').style.display = 'flex';
  $('ext').href = 'https://www.youtube.com/watch?v=' + id;
  p.scrollIntoView({behavior: 'smooth', block: 'start'});
}

$('more').href = 'https://www.youtube.com/';
function updateMore() {
  const q = $('q').value.trim();
  $('more').href = q ? 'https://www.youtube.com/results?search_query=' + encodeURIComponent(q) : 'https://www.youtube.com/';
}
$('q').addEventListener('input', updateMore);

function watchLink() {
  const id = parseId($('link').value);
  if (!id) { msg('That doesn’t look like a YouTube link.', true); return; }
  msg(''); play(id);
}
$('watch').onclick = watchLink;
$('link').addEventListener('keydown', e => { if (e.key === 'Enter') watchLink(); });

async function doSearch() {
  const q = $('q').value.trim();
  if (!q) return;
  updateMore();
  $('results').innerHTML = '';
  let sample = null;
  try { sample = await claude.use('sample'); } catch (e) {}
  if (!sample) { msg('In-page search isn’t available here. Use “Search on YouTube”, then paste the link above.', true); $('bar').style.display = 'flex'; return; }
  const btn = $('search'); btn.disabled = true; msg('Searching…');
  try {
    const out = await sample.json(
      'Use web search to find 8 real YouTube videos for this search: "' + q + '". ' +
      'Return ONLY a JSON array of objects {"title": string, "channel": string, "url": string}. ' +
      'Each url must be a real youtube.com/watch?v= or youtu.be link you actually found. No other text.',
      {webSearch: true}
    );
    const items = (Array.isArray(out) ? out : []).map(o => ({t: String(o.title || 'Untitled'), c: String(o.channel || ''), id: parseId(String(o.url || ''))})).filter(o => o.id);
    if (!items.length) { msg('No videos found. Try different words, or use “Search on YouTube”.', true); $('bar').style.display = 'flex'; return; }
    msg('');
    const ul = $('results');
    items.forEach(o => {
      const li = document.createElement('li');
      const b = document.createElement('button');
      b.textContent = o.t;
      if (o.c) { const s = document.createElement('small'); s.textContent = o.c; b.appendChild(s); }
      b.onclick = () => play(o.id);
      li.appendChild(b); ul.appendChild(li);
    });
  } catch (e) {
    msg(e && e.code === 'not_granted' ? 'Search permission was declined.' : 'Search failed. Try again, or use “Search on YouTube”.', true);
    $('bar').style.display = 'flex';
  } finally { btn.disabled = false; }
}
$('search').onclick = doSearch;
$('q').addEventListener('keydown', e => { if (e.key === 'Enter') doSearch(); });
</script>
</body>
</html>
