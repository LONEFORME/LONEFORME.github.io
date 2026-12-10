---
layout: default
title: 股票财经
---

<h1>📈 股票与宏观财经看板</h1>
<p class="page-subtitle">全球市场快照 · A 股与港股 K 线 · 宏观财经资讯</p>

{% include market-chart.html %}

<!-- ================= 1. 全球核心指数行情看板 ================= -->
<div class="section-header" style="margin-top: 24px;">
  <h2 style="font-size: 18px; margin: 0; display: flex; align-items: center; gap: 8px;">
    <span>🌍 全球核心股指 & 宏观资产快照</span>
  </h2>
  <span style="font-size: 12px; color: var(--color-muted);">覆盖 15 项市场指标 · 行情按源时间展示，可能存在延迟</span>
</div>

<!-- QUOTES:BEGIN -->
<div class="finance-ticker-grid">
  <div class="ticker-card" data-tcode="sh000001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 上证指数</span>
      <span class="ticker-code">000001.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,673.96</span>
      <span class="ticker-change up">▲ +1.07%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 11:27:17（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,914.67</span>
      <span class="ticker-change up">▲ +2.32%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 11:27:18（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,379.14</span>
      <span class="ticker-change up">▲ +3.25%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 11:27:18（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,439.46</span>
      <span class="ticker-change up">▲ +4.23%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 11:27:18（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,581.45</span>
      <span class="ticker-change up">▲ +1.66%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="hkHSTECH" aria-label="查看恒生科技 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>香港科技股指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="usNDX" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇺🇸 纳斯达克100</span>
      <span class="ticker-code">NDX</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">26,852.44</span>
      <span class="ticker-change up">▲ +0.60%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 09:16:51（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6705</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 11:27:13（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,786.65 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -45.93 (-1.20%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 11:27:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">¥812.20 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +4.96 (+0.61%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 11:27:08（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,465.94</span>
      <span class="ticker-change up">▲ +0.10%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="hkHSI" aria-label="查看恒生指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>港股基准大盘</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="usDJI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇺🇸 道琼斯工业指数</span>
      <span class="ticker-code">DJIA</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">46,247.29</span>
      <span class="ticker-change up">▲ +0.65%</span>
    </div>
    <div class="ticker-footer">
      <span>美股蓝筹风向标</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="ukUKX" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇬🇧 富时100</span>
      <span class="ticker-code">FTSE</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">9,284.83</span>
      <span class="ticker-change up">▲ +0.77%</span>
    </div>
    <div class="ticker-footer">
      <span>欧洲市场开盘参照</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🇯🇵 日经225</span>
      <span class="ticker-code">N225</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">44,946.64</span>
      <span class="ticker-change down">▼ -0.90%</span>
    </div>
    <div class="ticker-footer">
      <span>亚太早盘情绪指标</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="usINX" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇺🇸 标普500</span>
      <span class="ticker-code">SPX</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6,643.70</span>
      <span class="ticker-change up">▲ +0.59%</span>
    </div>
    <div class="ticker-footer">
      <span>美股大盘核心基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="hf_OIL" data-fmt="usd" data-unit="/桶">
    <div class="ticker-header">
      <span class="ticker-name">🛢️ 布伦特原油</span>
      <span class="ticker-code">OIL/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$89.60 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -0.10 (-0.12%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 11:26:59（非实时）</div>
  </div>
</div>



<style>
.ticker-card[data-live="1"] .ticker-quote-time { color: #00b86b; }
</style>
<script>
(function () {
  var cards = Array.prototype.slice.call(document.querySelectorAll('.ticker-card[data-tcode]'));
  if (!cards.length) return;
  var REFRESH_MS = 60000;
  var API = 'https://qt.gtimg.cn/q=';

  function pad(n) { return n < 10 ? '0' + n : '' + n; }
  function comma(v, d) {
    var s = v.toFixed(d), p = s.split('.');
    p[0] = p[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',');
    return p.join('.');
  }
  function unitSpan(unit) {
    return unit ? ' <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">' + unit + '</span>' : '';
  }

  // 指数格式：1~名称~代码~现价~昨收~今开~...~YYYYMMDDHHMMSS~
  function parseIdx(raw) {
    var f = raw.split('~');
    if (f.length < 6) return null;
    var price = parseFloat(f[3]), prev = parseFloat(f[4]);
    if (!isFinite(price)) return null;
    // Field 30 is the timestamp. Other numeric fields can resemble a date.
    var t = f[30] || '';
    if (!/^20\d{12}$/.test(t) && !/^20\d{2}[-/]\d{2}[-/]\d{2} \d{2}:\d{2}:\d{2}$/.test(t)) t = '';
    if (price <= 0 || !isFinite(prev) || prev <= 0) return null;
    return { price: price, pct: (price - prev) / prev * 100, chg: price - prev, time: t };
  }

  // 外盘现货/期货格式：现价,涨跌幅%,买,卖,最高,最低,HH:MM:SS,昨收,今开,...
  function parseHf(raw) {
    var f = raw.split(',');
    if (f.length < 8) return null;
    var price = parseFloat(f[0]), pct = parseFloat(f[1]), prev = parseFloat(f[7]);
    if (!isFinite(price) || price <= 0) return null;
    return { price: price, pct: isFinite(pct) ? pct : 0, chg: isFinite(prev) ? price - prev : 0, time: f[6] || '' };
  }

  function paint(card, q) {
    var up = q.pct >= 0;
    var fmt = card.getAttribute('data-fmt') || 'idx';
    var unit = card.getAttribute('data-unit') || '';
    var priceHTML, chgText;

    if (fmt === 'fx') {
      priceHTML = q.price.toFixed(4);
      chgText = (q.chg >= 0 ? '+' : '') + Math.round(q.chg * 10000) + ' bp';
    } else if (fmt === 'usd' || fmt === 'cny') {
      priceHTML = (fmt === 'usd' ? '$' : '¥') + comma(q.price, 2) + unitSpan(unit);
      chgText = (q.chg >= 0 ? '+' : '') + q.chg.toFixed(2) + ' (' + (up ? '+' : '') + q.pct.toFixed(2) + '%)';
    } else {
      priceHTML = comma(q.price, 2);
      chgText = (up ? '+' : '') + q.pct.toFixed(2) + '%';
    }

    var pEl = card.querySelector('.ticker-price');
    var cEl = card.querySelector('.ticker-change');
    var tEl = card.querySelector('.ticker-quote-time');
    if (pEl) { pEl.innerHTML = priceHTML; pEl.className = 'ticker-price ' + (up ? 'ticker-up' : 'ticker-down'); }
    if (cEl) { cEl.innerHTML = (up ? '\u25b2 ' : '\u25bc ') + chgText; cEl.className = 'ticker-change ' + (up ? 'up' : 'down'); }
    if (tEl) {
      var hhmmss = '';
      if (/^20\d{12}$/.test(q.time)) {
        hhmmss = q.time.slice(0, 4) + '-' + q.time.slice(4, 6) + '-' + q.time.slice(6, 8) + ' '
               + q.time.slice(8, 10) + ':' + q.time.slice(10, 12) + ':' + q.time.slice(12, 14);
      } else if (q.time) {
        hhmmss = q.time;
      }
      if (hhmmss) {
        // 数据源时间按北京时间换算，超过 3 分钟就说明已收盘或延迟
        var stale = true;
        if (/^20\d{12}$/.test(q.time)) {
          var t = Date.UTC(+q.time.slice(0, 4), +q.time.slice(4, 6) - 1, +q.time.slice(6, 8),
                           +q.time.slice(8, 10) - 8, +q.time.slice(10, 12), +q.time.slice(12, 14)) / 1000;
          stale = (Date.now() / 1000 - t) > 180;
        } else if (/^\d{2}:\d{2}:\d{2}$/.test(q.time)) {
          // 外盘只给 HH:MM:SS，按北京时间拼今天再比较
          var n = new Date(Date.now() + (new Date().getTimezoneOffset() + 480) * 60000);
          var hh = +q.time.slice(0, 2), mi = +q.time.slice(3, 5), se = +q.time.slice(6, 8);
          var t2 = Date.UTC(n.getUTCFullYear(), n.getUTCMonth(), n.getUTCDate(), hh - 8, mi, se) / 1000;
          stale = Math.abs(Date.now() / 1000 - t2) > 600;
        }
        tEl.textContent = '\ud83d\udd52 行情时间 ' + hhmmss
          + (/^20\d{12}$/.test(q.time) ? (stale ? '（延迟/已收盘）' : '') : '（源时区）');
      } else {
        tEl.textContent = '\ud83d\udd52 已获取行情，源时间未知';
      }
    }
    card.setAttribute('data-live', q.time && !stale ? '1' : '0');
  }

  function apply() {
    cards.forEach(function (c) {
      var code = c.getAttribute('data-tcode');
      var raw = window['v_' + code];
      if (!raw) return;
      var q = code.indexOf('hf_') === 0 ? parseHf(raw) : parseIdx(raw);
      if (q) paint(c, q);
    });
  }

  function refresh() {
    if (document.visibilityState === 'hidden') return;
    var el = document.createElement('script');
    el.charset = 'gbk';
    el.src = API + cards.map(function (c) { return c.getAttribute('data-tcode'); }).join(',')
           + '&_=' + Date.now();
    el.onload = function () { apply(); el.remove(); };
    el.onerror = function () { el.remove(); };
    document.head.appendChild(el);
  }

  refresh();
  setInterval(refresh, REFRESH_MS);
  document.addEventListener('visibilitychange', function () {
    if (document.visibilityState === 'visible') refresh();
  });
})();
</script>

<!-- QUOTES:END -->

<!-- ================= 2. 热门核心赛道与主力资金流向 ================= -->
<div class="section-header" style="margin-top: 32px;">
  <h2 style="font-size: 18px; margin: 0; display: flex; align-items: center; gap: 8px;">
    <span>产业主题观察</span>
  </h2>
  <span style="font-size: 12px; color: var(--color-muted);">关注领域</span>
</div>

<div class="finance-sector-grid">
  <div class="sector-card">
    <div class="sector-title-row">
      <span class="sector-title">🤖 人工智能 & 先进算力链</span>
    </div>
    <p class="sector-desc">产业主题观察</p>
    <div class="sector-tags">
      <span class="sector-tag-chip">CPO 光模块</span>
      <span class="sector-tag-chip">GPU 服务器</span>
      <span class="sector-tag-chip">先进制程封装</span>
      <span class="sector-tag-chip">PCB 算力板</span>
    </div>
  </div>
  <div class="sector-card">
    <div class="sector-title-row">
      <span class="sector-title">⚡ 新能源出海 & 特高压电网</span>
    </div>
    <p class="sector-desc">产业主题观察</p>
    <div class="sector-tags">
      <span class="sector-tag-chip">特高压直流</span>
      <span class="sector-tag-chip">固态锂电</span>
      <span class="sector-tag-chip">工商业储能</span>
      <span class="sector-tag-chip">核电核岛</span>
    </div>
  </div>
  <div class="sector-card">
    <div class="sector-title-row">
      <span class="sector-title">🚗 具身智能 & 智能网联车</span>
    </div>
    <p class="sector-desc">产业主题观察</p>
    <div class="sector-tags">
      <span class="sector-tag-chip">端到端智驾</span>
      <span class="sector-tag-chip">激光雷达</span>
      <span class="sector-tag-chip">行星滚柱丝杠</span>
      <span class="sector-tag-chip">六维力传感器</span>
    </div>
  </div>
  <div class="sector-card">
    <div class="sector-title-row">
      <span class="sector-title">🛡️ 高股息红利与底仓资产</span>
    </div>
    <p class="sector-desc">产业主题观察</p>
    <div class="sector-tags">
      <span class="sector-tag-chip">国有大行</span>
      <span class="sector-tag-chip">水电公用</span>
      <span class="sector-tag-chip">高股息煤炭</span>
      <span class="sector-tag-chip">中字头基建</span>
    </div>
  </div>
</div>


<!-- ================= 3. 每日财经资讯 ================= -->
<div class="section-header" style="margin-top: 36px;">
  <h2 style="font-size: 18px; margin: 0; display: flex; align-items: center; gap: 8px;">
    <span>📰 每日宏观财经 & 资本市场资讯聚合</span>
  </h2>
  <span style="font-size: 12px; color: var(--color-muted);">宏观经济与资本市场</span>
</div>

<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">💰</span>
      <span class="news-category-title">宏观经济 · 汇率 · 证券 · 产业深度</span>
      <span class="news-category-count">15 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745991.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="#8203;开局定势，关涉全局。“十五五”开局之年的中国经济，汇聚万千目光，同时也呈现出多元观察视角。" data-title="一见·读懂开局之年的“稳”与“进”" data-date="12-10 11:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:20</span>
          <span class="news-item-title">一见·读懂开局之年的“稳”与“进”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745945.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社圣保罗12月9日电 巴西中央银行货币政策委员会9日一致决定，将基准利率维持在13.75%不变。" data-title="巴西央行维持基准利率13.75%不变" data-date="12-10 11:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:13</span>
          <span class="news-item-title">巴西央行维持基准利率13.75%不变</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745938.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网华盛顿12月9日电 12月8日，中国驻美国大使馆应邀参加华盛顿特区罗纳德·里根大厦和国际贸易中心举行的第13届“冬日国际”(Winternational)大使馆展会。70余国驻美使馆及相关机构现场设展，集中展示各国特色文化、传统工艺和旅游资源，吸引超万名当地民众参观互动。" data-title="中国驻美国使馆参加2026年“冬日国际”大使馆展会活动" data-date="12-10 11:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:12</span>
          <span class="news-item-title">中国驻美国使馆参加2026年“冬日国际”大使馆展会活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746013.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="2026中国经济特别报道 努力为人民群众多办实事" data-title="努力为人民群众多办实事" data-date="12-10 10:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:43</span>
          <span class="news-item-title">努力为人民群众多办实事</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/business/economy/heres-the-latest.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="尽管特朗普总统呼吁降息，但美联储周三明确表示，要遏制高企的通胀，还有更多工作要做。" data-title="Fed Raises Rates as Officials Signal More Increases Ahead" data-date="12-10 06:23" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 06:23</span>
          <span class="news-item-title">Fed Raises Rates as Officials Signal More Increases Ahead</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745877.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当地时间12月9日，美联储主席凯文·沃什在货币政策会议后的新闻发布会上表示，尽管美国经济依然强劲且具有韧性，劳动力市场保持稳定，但通胀水平持续高于目标，价格上涨已波及52%的商品和服务，通胀呈现出更为普遍的特征。" data-title="美联储主席：通胀水平依然过高 给美民众带来沉重负担" data-date="12-10 06:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 06:17</span>
          <span class="news-item-title">美联储主席：通胀水平依然过高 给美民众带来沉重负担</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745873.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="12月9日，俄罗斯外交部发言人扎哈罗娃在例行记者会上表示，根据俄总统普京委托，俄外长拉夫罗夫将率俄代表团出席12月14日至15日在美国迈阿密举行的二十国集团领导人峰会。代表团成员包括总统办公厅领导层及相关专家、俄外交部及经济部门官员。" data-title="俄外交部：俄外长将率团出席二十国集团峰会" data-date="12-10 05:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 05:59</span>
          <span class="news-item-title">俄外交部：俄外长将率团出席二十国集团峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745872.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当地时间12月9日，美国联邦储备委员会以12票赞成、0票反对的结果，宣布将联邦基金利率目标区间上调25个基点，到4.00%至4.25%。这是美联储9月中旬启动加息以来第二次加息，符合市场预期。" data-title="美联储宣布加息25个基点" data-date="12-10 05:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 05:56</span>
          <span class="news-item-title">美联储宣布加息25个基点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745871.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社雅加达12月9日电 (记者 李志全)由中印尼企业合建的电动汽车电池工厂9日在印度尼西亚西爪哇省卡拉旺产业园区举行投产仪式。印尼总统普拉博沃表示，该项目的顺利投产再次证明，印尼与中国的合作对实现互利共赢非常重要。" data-title="中印尼合建电动汽车电池工厂投产" data-date="12-10 05:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 05:54</span>
          <span class="news-item-title">中印尼合建电动汽车电池工厂投产</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/575.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 10 日消息，Adobe今日发布 2026 财年（2025年11月29日～2026年11月27日）全年及第四财季（2026年8月29日～2026年11月27日）报告： 2026 财年全年 营业总收入：266.42 亿美元（IT之家注：现汇率约合 1781 亿元人民币），同比增长 12% 毛利润：236.87 亿美元（现汇率约合 1583.46 亿元人民币），同比增长 11.64% 毛利率：88.91%，同比下降 0.36 个百分点 归母净利润：72.93 亿美元（现汇率约合 487.53 亿元人民币），同比增长 2.29% 经营现金流：104.5 亿美元（现汇率约合 698.58 亿元人民币） 基本每股收益：18.29 美元（现汇率约合 122.27 元人民币） 稀释每股" data-title="Adobe 2026 财年全年归母净利润 72.93 亿美元，同比增长 2.29%" data-date="12-10 05:11" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 05:11</span>
          <span class="news-item-title">Adobe 2026 财年全年归母净利润 72.93 亿美元，同比增长 2.29%</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/business/economy/home-sales-interest-rates.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="由于高企的通胀和较高的抵押贷款利率侵蚀了购买力，购房者只能袖手旁观。" data-title="November Home Sales Plunge to Lowest Point Since 2010 Amid Inflation and High Mortgage Rates" data-date="12-10 04:37" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 04:37</span>
          <span class="news-item-title">November Home Sales Plunge to Lowest Point Since 2010 Amid Inflation and High Mortgage Rates</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/business/economy/trump-interest-rates.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="很少有经济学家赞同特朗普总统的观点，即高利率正在抑制经济增长并威胁引发财政“灾难”。" data-title="Trump Wants Lower Interest Rates. Here’s What’s Driving Them Higher." data-date="12-10 03:05" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 03:05</span>
          <span class="news-item-title">Trump Wants Lower Interest Rates. Here’s What’s Driving Them Higher.</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/pc-cases/formula-v-line-air-power-g10-case-review" target="_blank" rel="noopener" data-cat="caijing" data-summary="Air Power G10是Formula V Line在北美推出的首款机箱，是一款经济型中塔机箱，配备可旋转的前置风扇和可3D打印的格栅。它有足够空间容纳大多数组件，并配备四个ARGB风扇，售价为90-100美元。" data-title="Formula V Line Air Power G10 case review: Adjustable front fans and a modular bottom on a budget" data-date="12-10 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 00:00</span>
          <span class="news-item-title">Formula V Line Air Power G10 case review: Adjustable front fans and a modular bottom on a budget</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/548.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，华为智选车产品总监（享界系列）彭磊今日发文宣布，享界 G9 成为 50 万以上不分能源形式 SUV 的 TOP3。彭磊分享的销量数据显示，在该销量榜中，问界 M9 以 8548 台位列第一、蔚来 ES9 则以 6406 台位居第二。鸿蒙智行享界 G9 位列第三，销量为 6084 台。IT之家注意到，彭磊还预告享界 G9 将推出“开门红”版本（根据过往推送经验来看，预计会在新年前后发布）。另外，他透露该车 12 月第一周交付了 1255 辆。作为参考，12 月 8 日上午，享界汽车宣布：鸿蒙智行首款科技豪华硬派 SUV—— 享界 G9 的累计交付量突破 10000 台。该车已于今年 8 月上市发布，首发搭载鸿蒙智行智能全地形系统、800V 全主动可断开稳定杆、自" data-title="华为智选车产品总监彭磊宣布享界 G9 冲进 50 万级 SUV 销量前三，将推“开门红”版本升级" data-date="12-09 23:52" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 23:52</span>
          <span class="news-item-title">华为智选车产品总监彭磊宣布享界 G9 冲进 50 万级 SUV 销量前三，将推“开门红”版本升级</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745805.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社厦门12月9日电 (记者 朱贺 刘子衿)2026两岸企业家峰会年会9日在厦门闭幕。峰会大陆方面副理事长张平表示，要立足产业合作载体，多做打基础、利长远的事，让台胞台企从合作中真切受益、拉近心理距离。" data-title="2026两岸企业家峰会年会在厦门闭幕" data-date="12-09 21:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:27</span>
          <span class="news-item-title">2026两岸企业家峰会年会在厦门闭幕</span>
        </a>
  </div>
</div>


<div style="text-align: center; margin: 36px 0 20px;">
  <a href="{{ "/news" | relative_url }}" class="card-link" style="display: inline-flex; align-items: center; gap: 6px; padding: 10px 24px; font-size: 14px;">
    <span>📰 返回综合热点新闻专区</span>
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"></polyline></svg>
  </a>
</div>

---

<p class="news-updated">🕐 页面生成于 2026-12-10 11:24（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
