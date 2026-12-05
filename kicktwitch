// ==UserScript==
// @name         Kick + Twitch Boost
// @namespace    kt-boost
// @version      1.0
// @description  Auto-claim drops, accent color picker, max stream quality, lighter UI, static emotes
// @match        https://*.kick.com/*
// @match        https://*.twitch.tv/*
// @run-at       document-start
// @noframes
// @grant        GM_registerMenuCommand
// @grant        unsafeWindow
// ==/UserScript==

(() => {
  'use strict';

  const W = typeof unsafeWindow !== 'undefined' ? unsafeWindow : window;
  const KICK = /(^|\.)kick\.com$/.test(location.hostname);
  const KEY = 'kt-boost';

  const cfg = Object.assign(
    { color: null, quality: true, emotes: true, lite: true, claim: true },
    (() => { try { return JSON.parse(localStorage.getItem(KEY)) || {}; } catch { return {}; } })()
  );
  const save = () => { try { localStorage.setItem(KEY, JSON.stringify(cfg)); } catch {} };

  const hx = c => '#' + c.map(n => n.toString(16).padStart(2, '0')).join('');
  const DEF = KICK ? [[83, 252, 24]] : [[145, 71, 255], [119, 44, 232], [169, 112, 255]];
  const DEFHEX = hx(DEF[0]);
  const EMOTE = KICK ? /files\.kick\.com\/emotes\// : /cdn\.betterttv\.net\/emote\//;

  const css = (id, t) => {
    let s = document.getElementById(id);
    if (!s) {
      s = document.createElement('style');
      s.id = id;
      (document.head || document.documentElement).appendChild(s);
    }
    if (s.textContent !== t) s.textContent = t;
  };
  const deb = (f, ms) => { let t; return () => { clearTimeout(t); t = setTimeout(f, ms); }; };

  const LITE = '*,*::before,*::after{animation-duration:.001ms!important;animation-delay:0s!important;animation-iteration-count:1!important;transition-duration:.001ms!important;transition-delay:0s!important;scroll-behavior:auto!important;backdrop-filter:none!important;-webkit-backdrop-filter:none!important}';

  const quality = () => {
    if (!KICK) {
      try { localStorage.setItem('video-quality', '{"default":"chunked"}'); } catch {}
      return;
    }
    const best = t => {
      if (!t.includes('#EXT-X-STREAM-INF')) return t;
      const L = t.split(/\r?\n/), head = [], v = [];
      for (let i = 0; i < L.length; i++) {
        if (L[i].startsWith('#EXT-X-STREAM-INF')) {
          v.push({ b: +((/[,:]BANDWIDTH=(\d+)/.exec(L[i]) || [])[1] || 0), l: [L[i], L[i + 1]] });
          i++;
        } else if (L[i]) head.push(L[i]);
      }
      if (!v.length) return t;
      v.sort((a, b) => b.b - a.b);
      return head.concat(v[0].l).join('\n') + '\n';
    };
    const xp = W.XMLHttpRequest.prototype, op = xp.open;
    xp.open = function (m, u) { this.__ktu = String(u); return op.apply(this, arguments); };
    ['response', 'responseText'].forEach(k => {
      const d = Object.getOwnPropertyDescriptor(xp, k);
      Object.defineProperty(xp, k, {
        configurable: true,
        get() {
          const v = d.get.call(this);
          return typeof v === 'string' && /\.m3u8/.test(this.__ktu || '') ? best(v) : v;
        }
      });
    });
    const of = W.fetch;
    W.fetch = function (r) {
      const u = String((r && r.url) || r);
      const p = of.apply(this, arguments);
      if (!/\.m3u8/.test(u)) return p;
      return p.then(res => res.clone().text().then(t =>
        new Response(best(t), { status: res.status, statusText: res.statusText, headers: res.headers })));
    };
  };

  const emotes = () => {
    const cache = new Map(), seen = new WeakSet();
    const stat = u => u
      .replace(/(static-cdn\.jtvnw\.net\/emoticons\/v2\/[^/]+\/)(?:default|animated)\//g, '$1static/')
      .replace(/(cdn\.7tv\.app\/emote\/[^/]+\/\d)x\.(webp|avif|gif)/g, '$1x_static.$2')
      .replace(/(cdn\.frankerfacez\.com\/emote\/\d+)\/animated\//g, '$1/');
    const freeze = (img, s) => {
      const put = d => { img.removeAttribute('srcset'); img.src = d; };
      if (cache.has(s)) return put(cache.get(s));
      const c = new Image();
      c.crossOrigin = 'anonymous';
      c.onload = () => {
        try {
          const v = document.createElement('canvas');
          v.width = c.naturalWidth;
          v.height = c.naturalHeight;
          v.getContext('2d').drawImage(c, 0, 0);
          const d = v.toDataURL('image/png');
          cache.set(s, d);
          put(d);
        } catch {}
      };
      c.src = s;
    };
    const emote = img => {
      const s = img.currentSrc || img.src;
      if (!s || s.startsWith('data:')) return;
      const n = stat(s);
      if (n !== s) {
        if (img.srcset) img.srcset = stat(img.srcset);
        img.src = n;
        return;
      }
      if (EMOTE.test(s) && !seen.has(img)) { seen.add(img); freeze(img, s); }
    };
    const scan = n => {
      if (n.nodeType !== 1) return;
      if (n.tagName === 'IMG') emote(n);
      else if (n.querySelectorAll) n.querySelectorAll('img').forEach(emote);
    };
    new MutationObserver(ms => {
      for (const m of ms) {
        if (m.type === 'attributes') emote(m.target);
        else m.addedNodes.forEach(scan);
      }
    }).observe(document, { childList: true, subtree: true, attributes: true, attributeFilter: ['src', 'srcset'] });
  };

  const NUM = '(?:\\d*\\.?\\d+%?|var\\([^)]*\\))';
  const alt = c => `rgba?\\(\\s*${c[0]}[\\s,]+${c[1]}[\\s,]+${c[2]}\\s*(?:[,/]\\s*(${NUM}))?\\s*\\)`;
  const SRC = DEF.map(c => `${hx(c)}\\b|${alt(c)}`).join('|');
  const RX = new RegExp(SRC, 'gi');
  const RT = new RegExp(SRC, 'i');
  const sub = (m, ...g) => {
    const a = g.slice(0, -2).find(x => x !== undefined);
    if (a === undefined) return 'var(--kt-accent)';
    const p = a.startsWith('var(') ? `calc(${a} * 100%)` : a.endsWith('%') ? a : `${+a * 100}%`;
    return `color-mix(in srgb, var(--kt-accent) ${p}, transparent)`;
  };

  let rules = [];
  try { rules = JSON.parse(localStorage.getItem(KEY + '-r')) || []; } catch {}
  const done = new WeakSet();

  const walk = (list, out) => {
    for (const r of list) {
      if (r.style && r.selectorText) {
        const d = [];
        for (let i = 0; i < r.style.length; i++) {
          const p = r.style[i], v = r.style.getPropertyValue(p);
          if (RT.test(v)) d.push(`${p}:${v.replace(RX, sub)}!important`);
        }
        if (d.length) out.push(`${r.selectorText}{${d.join(';')}}`);
      } else if (r.cssRules) {
        const o = [];
        walk(r.cssRules, o);
        if (!o.length) continue;
        if (r.media) out.push(`@media ${r.media.mediaText}{${o.join('')}}`);
        else if (r.constructor.name === 'CSSSupportsRule') out.push(`@supports ${r.conditionText}{${o.join('')}}`);
        else out.push(...o);
      }
    }
  };

  const apply = () => {
    const c = cfg.color;
    if (!c || c.toLowerCase() === DEFHEX) { css('kt-vars', ''); css('kt-accent', ''); return; }
    css('kt-vars', `:root{--kt-accent:${c}!important}`);
    css('kt-accent', rules.join('\n') +
      `\n[fill="${DEFHEX}" i]{fill:var(--kt-accent)!important}[stroke="${DEFHEX}" i]{stroke:var(--kt-accent)!important}`);
  };

  const scanSheets = () => {
    if (!cfg.color) return;
    let add = false;
    for (const s of document.styleSheets) {
      if (done.has(s) || /^kt-/.test((s.ownerNode && s.ownerNode.id) || '')) continue;
      done.add(s);
      let l;
      try { l = s.cssRules; } catch { continue; }
      walk(l, rules);
      add = true;
    }
    if (add) {
      rules = [...new Set(rules)];
      try { localStorage.setItem(KEY + '-r', JSON.stringify(rules)); } catch {}
      apply();
    }
  };

  const setColor = c => { cfg.color = c; save(); if (c) scanSheets(); apply(); };

  let forced = false, dismissed = false, lastPath = location.pathname;
  const ui = () => {
    if (location.pathname !== lastPath) { lastPath = location.pathname; dismissed = false; }
    let p = document.getElementById('kt-panel');
    const show = !dismissed && (forced || /settings/i.test(location.pathname));
    if (!show) { if (p) p.remove(); return; }
    if (p || !document.body) return;
    p = document.createElement('div');
    p.id = 'kt-panel';
    p.style.cssText = 'position:fixed;right:16px;bottom:16px;z-index:2147483647;padding:10px 12px;border-radius:8px;background:#18181b;color:#efeff1;font:13px sans-serif;display:flex;gap:8px;align-items:center;box-shadow:0 4px 16px #0008';
    const i = document.createElement('input');
    i.type = 'color';
    i.value = cfg.color || DEFHEX;
    i.oninput = () => setColor(i.value);
    const r = document.createElement('button');
    r.textContent = 'Reset';
    r.onclick = () => { setColor(null); i.value = DEFHEX; };
    const x = document.createElement('button');
    x.textContent = '×';
    x.onclick = () => { dismissed = true; forced = false; p.remove(); };
    p.append('Accent', i, r, x);
    document.body.appendChild(p);
  };

  const clicked = new WeakSet();
  const claimRe = /^\s*claim(\s+(now|reward|drop))?\s*$/i;
  const visible = e => !!(e.offsetWidth || e.offsetHeight || e.getClientRects().length);
  const claim = () => {
    if (!KICK) {
      const p = document.querySelector('.claimable-bonus__icon');
      const b = p && p.closest('button');
      if (b && !clicked.has(b)) { clicked.add(b); b.click(); }
    }
    if (!/drops|inventory|rewards/i.test(location.pathname)) return;
    document.querySelectorAll('button,[role="button"]').forEach(b => {
      if (!clicked.has(b) && !b.disabled && claimRe.test(b.textContent) && visible(b)) {
        clicked.add(b);
        b.click();
      }
    });
  };

  if (cfg.lite) css('kt-lite', LITE);
  if (cfg.quality) quality();
  if (cfg.emotes) emotes();
  apply();

  const boot = () => {
    scanSheets();
    if (document.head) new MutationObserver(deb(scanSheets, 600)).observe(document.head, { childList: true });
    setInterval(() => { if (cfg.claim) claim(); ui(); }, 1500);
  };
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
  else boot();
  window.addEventListener('load', () => setTimeout(scanSheets, 1500));

  if (typeof GM_registerMenuCommand === 'function') {
    GM_registerMenuCommand('Accent color', () => { forced = true; dismissed = false; ui(); });
  }
})();
