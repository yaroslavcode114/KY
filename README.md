[Uploading calc.html…]()
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Ярик калькулятор</title>
<style>
  body { margin: 0; height: 100vh; display: flex; justify-content: center; align-items: center; background: radial-gradient(circle at 50% 35%, #ffffff 0%, #e2e8f0 100%); font: 600 18px system-ui, -apple-system, sans-serif; color: #1e293b; user-select: none; }
  .sign { position: fixed; left: 20px; top: 24px; color: #64748b; font-size: 13px; line-height: 1.3; border-left: 3px solid #10b981; padding-left: 10px; z-index: 1; }
  .sign b { color: #0f172a; font-size: 16px; display: block; }
  .w { display: flex; gap: 16px; background: linear-gradient(160deg, #ffffff 0%, #f1f5f9 100%); padding: 20px; border-radius: 26px; box-shadow: 0 30px 60px rgba(15, 23, 42, 0.14), 0 10px 25px rgba(15, 23, 42, 0.08), inset 0 2px 2px #ffffff, inset 0 -4px 8px rgba(148, 163, 184, 0.25); border: 1px solid #e2e8f0; position: relative; z-index: 2; }
  .s { position: relative; background: linear-gradient(180deg, #f1f5f9 0%, #f8fafc 100%); text-align: right; padding: 16px; border-radius: 16px; margin-bottom: 16px; word-break: break-all; cursor: pointer; border: 1px solid #cbd5e1; box-shadow: inset 0 4px 10px rgba(15, 23, 42, 0.08), 0 1px 0 #ffffff; }
  .s:hover { border-color: #94a3b8; }
  .cp { position: absolute; left: 12px; top: 10px; font-size: 11px; color: #059669; opacity: 0; transition: opacity 0.2s; }
  .cp.show { opacity: 1; }
  #h { font-size: 13px; color: #64748b; min-height: 18px; }
  #v { font-size: 34px; min-height: 42px; color: #0f172a; }
  .g { display: grid; grid-template-columns: repeat(5, 62px); gap: 11px; }
  .g button { height: 48px; border: 0; border-top: 1px solid #ffffff; border-radius: 13px; font: inherit; cursor: pointer; background: linear-gradient(180deg, #ffffff 0%, #f1f5f9 100%); color: #1e293b; box-shadow: 0 5px 0 #cbd5e1, 0 8px 14px rgba(15, 23, 42, 0.08), inset 0 -2px 3px rgba(148, 163, 184, 0.15); transition: transform 0.06s, box-shadow 0.06s, filter 0.15s; }
  .g button:hover { filter: brightness(0.98); }
  .g button:active { transform: translateY(4px); box-shadow: 0 1px 0 #cbd5e1, 0 3px 6px rgba(15, 23, 42, 0.1), inset 0 2px 4px rgba(148, 163, 184, 0.2); }
  .g .f { background: linear-gradient(180deg, #f1f5f9 0%, #e2e8f0 100%); color: #475569; font-size: 15px; box-shadow: 0 5px 0 #94a3b8, 0 8px 14px rgba(15, 23, 42, 0.08); }
  .g .f:active { box-shadow: 0 1px 0 #94a3b8, 0 3px 6px rgba(15, 23, 42, 0.1); }
  .g .o { background: linear-gradient(180deg, #ecfdf5 0%, #d1fae5 100%); color: #059669; box-shadow: 0 5px 0 #6ee7b7, 0 8px 14px rgba(16, 185, 129, 0.12); }
  .g .o:active { box-shadow: 0 1px 0 #6ee7b7, 0 3px 6px rgba(16, 185, 129, 0.15); }
  .g .c { background: linear-gradient(180deg, #fff1f2 0%, #ffe4e6 100%); color: #e11d48; box-shadow: 0 5px 0 #fda4af, 0 8px 14px rgba(225, 29, 72, 0.12); }
  .g .c:active { box-shadow: 0 1px 0 #fda4af, 0 3px 6px rgba(225, 29, 72, 0.15); }
  .g .e { background: linear-gradient(180deg, #10b981 0%, #059669 100%); color: #ffffff; font-weight: 800; grid-row: span 2; height: auto; text-shadow: 0 1px 1px rgba(0, 0, 0, 0.15); border-top: 1px solid rgba(255, 255, 255, 0.45); box-shadow: 0 5px 0 #047857, 0 10px 20px rgba(16, 185, 129, 0.3); }
  .g .e:active { box-shadow: 0 1px 0 #047857, 0 4px 10px rgba(16, 185, 129, 0.25); }
  .l { width: 175px; background: linear-gradient(180deg, #f1f5f9 0%, #f8fafc 100%); border-radius: 16px; padding: 12px; overflow-y: auto; max-height: 442px; font-size: 13px; border: 1px solid #cbd5e1; box-shadow: inset 0 4px 10px rgba(15, 23, 42, 0.06), 0 1px 0 #ffffff; }
  .l::-webkit-scrollbar { width: 4px; }
  .l::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
  .lh { display: flex; justify-content: space-between; align-items: center; color: #64748b; margin-bottom: 6px; letter-spacing: 0.5px; }
  .clr { background: linear-gradient(180deg, #fff1f2 0%, #ffe4e6 100%); color: #e11d48; border: 0; border-top: 1px solid #ffffff; border-radius: 6px; padding: 3px 8px; font-size: 11px; font-weight: 600; cursor: pointer; box-shadow: 0 2px 0 #fda4af, 0 3px 5px rgba(225, 29, 72, 0.1); }
  .clr:active { transform: translateY(1px); box-shadow: 0 1px 0 #fda4af; }
  .i { position: relative; padding: 7px 9px; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 9px; margin-top: 7px; cursor: pointer; text-align: right; color: #475569; box-shadow: 0 3px 0 #cbd5e1, 0 4px 8px rgba(15, 23, 42, 0.05); transition: filter 0.15s; }
  .i:hover { filter: brightness(0.98); }
  .i b { color: #059669; display: block; font-size: 15px; }
  .del { position: absolute; left: 6px; top: 6px; color: #94a3b8; font-size: 12px; padding: 0 4px; border-radius: 4px; }
  .del:hover { color: #e11d48; background: #ffe4e6; }
</style>
</head>
<body>
<div class="sign">создано компанией<b>Ярик Программа</b></div>
<div class="w">
  <div>
    <div class="s" onclick="copyRes()" title="Нажми, чтобы скопировать">
      <span class="cp" id="cp">Скопировано!</span>
      <div id="h"></div>
      <div id="v">0</div>
    </div>
    <div class="g" id="g"></div>
  </div>
  <div class="l">
    <div class="lh">
      <span>ИСТОРИЯ</span>
      <button class="clr" onclick="clearHist()">Очистить</button>
    </div>
    <div id="l"></div>
  </div>
</div>
<script>
  const btns = ['sin(','cos(','tan(','log(','ln(','sqrt(','^','(',')','n!','AC','⌫','%','/','π','7','8','9','*','e','4','5','6','-','±','1','2','3','+','=','0','.','00'];
  let exp = '', done = 0;
  l.innerHTML = localStorage.getItem('yarik_calc_hist') || '';
  function saveHist() { localStorage.setItem('yarik_calc_hist', l.innerHTML); }
  function clearHist() { l.innerHTML = ''; saveHist(); }
  function copyRes() {
    navigator.clipboard?.writeText(v.textContent);
    cp.classList.add('show');
    setTimeout(() => cp.classList.remove('show'), 1000);
  }
  btns.forEach(b => {
    let el = document.createElement('button');
    el.textContent = b.length > 1 ? b.replace('(','') : b;
    if ('sin(cos(tan(log(ln(sqrt(^()n!πe±00'.includes(b)) el.className = 'f';
    if ('⌫%/*-+'.includes(b)) el.className = 'o';
    if (b == 'AC') el.className = 'c';
    if (b == '=') el.className = 'e';
    if (b == '0') el.style.gridColumn = 'span 2';
    el.onclick = () => press(b);
    g.appendChild(el);
  });
  function press(b) {
    if (b == 'AC') { exp = ''; h.textContent = ''; v.textContent = '0'; return }
    if (b == '⌫') { exp = done ? '' : exp.slice(0,-1); v.textContent = exp || '0'; return }
    if (b == '±') { if (exp) exp = exp[0] == '-' ? exp.slice(1) : '-' + exp; v.textContent = exp || '0'; return }
    if (b == 'n!') {
      press('=');
      let n = +exp, f = 1;
      if (n >= 0 && n <= 170 && !(n % 1)) {
        for (let i = 2; i <= n; i++) f *= i;
        h.textContent = n + '!=';
        v.textContent = exp = String(f);
      }
      return;
    }
    if (b == '=') {
      if (!exp) return;
      try {
        let raw = exp + ')'.repeat(Math.max(0, (exp.match(/\(/g) || []).length - (exp.match(/\)/g) || []).length));
        let c = raw.replace(/(\d+(?:\.\d+)?)%/g,'($1/100)').replace(/\^/g,'**').replace(/sqrt\(/g,'Math.sqrt(').replace(/sin\(/g,'Math.sin(Math.PI/180*').replace(/cos\(/g,'Math.cos(Math.PI/180*').replace(/tan\(/g,'Math.tan(Math.PI/180*').replace(/log\(/g,'Math.log10(').replace(/ln\(/g,'Math.log(').replace(/π/g,'Math.PI').replace(/\be\b/g,'Math.E').replace(/(\d)(\()/g,'$1*$2').replace(/(\))(\()/g,'$1*$2');
        let a = Function('return ' + c)();
        if (!isFinite(a)) throw 0;
        a = Math.round(a * 1e10) / 1e10;
        h.textContent = raw + '=';
        l.innerHTML = `<div class="i" onclick="v.textContent=exp='${a}'"><span class="del" onclick="event.stopPropagation();this.parentElement.remove();saveHist()">✕</span>${raw}<b>${a}</b></div>` + l.innerHTML;
        saveHist();
        v.textContent = exp = String(a);
        done = 1;
      } catch(e) { v.textContent = 'Error'; exp = '' }
      return;
    }
    if (done && '0123456789.(πe'.includes(b[0])) exp = '';
    done = 0;
    if (exp == '0' && !'.+-*/^%'.includes(b)) exp = '';
    v.textContent = exp += b;
  }
  onkeydown = e => {
    if ('0123456789+-*/.^()%'.includes(e.key)) press(e.key);
    if (e.key == 'Enter' || e.key == '=') press('=');
    if (e.key == 'Backspace') press('⌫');
    if (e.key == 'Escape') press('AC');
  };
</script>
</body>
</html>
