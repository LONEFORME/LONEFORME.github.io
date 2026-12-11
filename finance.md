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
      <span class="ticker-price ticker-down">3,621.10</span>
      <span class="ticker-change down">▼ -0.87%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 13:45:20（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,642.90</span>
      <span class="ticker-change down">▼ -1.41%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 13:45:21（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,301.93</span>
      <span class="ticker-change down">▼ -1.60%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 13:45:21（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,340.64</span>
      <span class="ticker-change down">▼ -3.35%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 13:45:24（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,551.37</span>
      <span class="ticker-change up">▲ +0.06%</span>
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
      <span class="ticker-price ticker-down">25,980.12</span>
      <span class="ticker-change down">▼ -3.25%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 09:19:33（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6835</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 13:45:17（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,648.12 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -34.58 (-0.94%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 13:45:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥784.18 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -27.19 (-3.35%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 13:45:20（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,251.24</span>
      <span class="ticker-change down">▼ -0.77%</span>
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
      <span class="ticker-price ticker-down">$87.56 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -2.62 (-2.91%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 13:45:29（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/040/227.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 11 日消息，据路透社报道，面对发展速度更快的中国竞争对手，当地时间 10 日，本田宣布 49 岁的工程师四灶真人（四灶真人）出任新任社长。四灶真人将成为本田半个多世纪以来最年轻的社长。他希望让本田重新焕发“年轻活力”，找回“自由、开放的精神”。四灶真人（左）拥有自动驾驶技术研发背景，将于 2027 年 4 月接替三部敏宏（右）出任社长，三部敏宏则转任会长。“我认为，自己的职责是让管理层能够迅速应对变化，并具备高度的灵活性。”此次换帅正值本田努力走出上市以来首次年度亏损之际。此前，电动汽车业务的大额减值以及中国市场销量疲软，使本田遭遇经营困境。电动汽车业务重组给本田造成的损失超过 120 亿美元（IT之家注：现汇率约合 802.58 亿元人民币），在传统车企承担的同类成本" data-title="本田“半世纪来最年轻”新任社长四灶真人：希望为公司重振青春活力" data-date="12-11 08:19" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 08:19</span>
          <span class="news-item-title">本田“半世纪来最年轻”新任社长四灶真人：希望为公司重振青春活力</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm8682p0xw7vo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="所罗门群岛与澳洲签署历史性条约，排除外国军事基地并将澳洲定为首选安全伙伴，专家认为此举限制北京安全存在，但中国经济影响力仍在。" data-title="从所罗门群岛条约到针对港人间谍案 当前中澳关系的六大看点" data-date="12-11 08:11" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 08:11</span>
          <span class="news-item-title">从所罗门群岛条约到针对港人间谍案 当前中澳关系的六大看点</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/business/us-stocks-drop-inflation.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="The S&amp;P 500 fell nearly 3 percent on Thursday, its worst one-day drop in almost three weeks, as investors braced for more interest rate increases." data-title="Stocks Sink on Inflation Fears and Sign of A.I. Slowdown" data-date="12-11 06:11" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 06:11</span>
          <span class="news-item-title">Stocks Sink on Inflation Fears and Sign of A.I. Slowdown</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1053926/sony-playstation-5-digital-edition-pro-restock-holiday-2026" target="_blank" rel="noopener" data-cat="caijing" data-summary="Editor’s note, December 10th: Both Sony and Amazon appear to have sold out of the PlayStation 5 Digital Edition, at least for the time being. Sony’s PlayStation 5 has been very difficult to find in stock this season. You can blame RAMageddon, which was a factor in the consoles’ March price increases, or the continued […]" data-title="The PlayStation 5 is back in stock, likely for a very limited time (update: sold out)" data-date="12-11 05:57" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 05:57</span>
          <span class="news-item-title">The PlayStation 5 is back in stock, likely for a very limited time (update: sold out)</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1053232/xtra-tech-camera-fcc-muse-2-pro-on-sale-in-us-despite-ban" target="_blank" rel="noopener" data-cat="caijing" data-summary="This summer, it seemed like Xtra - the company that barely disguises DJI cameras - was about to get smacked down by the US government. In July, it abruptly canceled all preorders for its modified DJI Pocket 4P after the FCC launched an investigation, partly based on our reporting that the Xtra doesn&#39;t just clone […]" data-title="The FCC has failed to whack DJI’s latest mole" data-date="12-11 04:00" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 04:00</span>
          <span class="news-item-title">The FCC has failed to whack DJI’s latest mole</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/business/economy/cpi-inflation-report-november.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="The Consumer Price Index ticked down with sinking oil prices, even as energy costs weighed on other areas and consumers kept spending." data-title="Inflation Eased in November, but Price Increases Remain Widespread" data-date="12-11 01:36" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 01:36</span>
          <span class="news-item-title">Inflation Eased in November, but Price Increases Remain Widespread</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746604.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社华盛顿12月10日电 美国劳工部10日发布数据称，美国11月消费者价格指数(CPI)环比下降0.1%，同比上涨3.7%。" data-title="美国11月CPI环比下降0.1%" data-date="12-10 23:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:56</span>
          <span class="news-item-title">美国11月CPI环比下降0.1%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746578.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网兰州12月10日电 (记者 冯志军)在黄土高原区抓旱作高效，在河西走廊抓戈壁节水，在黄河上游抓特色种养，在陇东南抓山地农业……作为中国现代寒旱特色农业先行基地，甘肃更具辨识度的“牛羊菜果薯药粮种”八大产业集群全产业链产值今年预计突破6500亿元。" data-title="甘肃现代寒旱特色农业更具辨识促“甘味”出海" data-date="12-10 23:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:43</span>
          <span class="news-item-title">甘肃现代寒旱特色农业更具辨识促“甘味”出海</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746575.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网银川12月10日电(记者 于晶)12月10日，记者从宁夏回族自治区人力资源和社会保障厅获悉，自2024年8月宁夏启动城乡居民养老保险集体经济补助试点工作以来，该项试点现已实现县级全覆盖，累计为103个村社3.2万名参保群众发放补助86万元。" data-title="宁夏城乡居民养老保险集体经济补助实现县级试点全覆盖" data-date="12-10 23:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:40</span>
          <span class="news-item-title">宁夏城乡居民养老保险集体经济补助实现县级试点全覆盖</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/191.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 10 日消息，Epic 游戏商城 2026 年圣诞假日特惠免费游戏活动正式开启，首款神秘游戏现已揭晓，为育碧《碧海黑帆》（Skull and Bones）豪华版，但中国区可能有所不同。本次免费领取活动于北京时间 12 月 11 日 0:00 开始，持续至 12 月 18 日 0:00。玩家可在活动期间免费领取，入库后永久保留。本次赠送的是《碧海黑帆》豪华版，该版本在美国市场的常规售价为 39.99 美元（IT之家注：现汇率约合 267.4 元人民币），Steam 国区售价 137 元。豪华版包含游戏本体，以及 Libertine 船长服装套装、Born With It 和 Stay Alive 两款表情动作，还有 Pissed 和 Sea of Tears 两款船只烟花。" data-title="Epic 游戏商城 2026 圣诞 15 连送第一弹：《碧海黑帆》豪华版免费领" data-date="12-10 23:36" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:36</span>
          <span class="news-item-title">Epic 游戏商城 2026 圣诞 15 连送第一弹：《碧海黑帆》豪华版免费领</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746557.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网儋州12月10日电(记者 符宇群)企业诉求“企呼即应”、政务服务实现“儋洋通办”、审批改革做“减法”、城市配套持续加码……在海南自贸港建设进程中，儋州以全生命周期安商惠企服务为抓手，不断破除跨区域壁垒、释放制度创新红利，让市场主体安心经营、产业集聚成势。" data-title="“企呼即应、接诉即办” 海南儋州以改革活水护航企业发展" data-date="12-10 23:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:09</span>
          <span class="news-item-title">“企呼即应、接诉即办” 海南儋州以改革活水护航企业发展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746550.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网漳州12月10日电 (记者 张金川)“法治是最好的营商环境。”福建省漳州市中级人民法院审判委员会专职委员林银木10日表示，近年来漳州两级法院直面被执行企业“生存难”、财产“变现难”、信用“修复难”等痛点，构建全周期涉企执行工作体系，努力让胜诉企业权益及时兑现、让困境企业获得重生机会、让失信主体受到应有惩戒。" data-title="护航企业发展 福建漳州持续深化构建全周期涉企执行工作体系建设" data-date="12-10 22:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 22:57</span>
          <span class="news-item-title">护航企业发展 福建漳州持续深化构建全周期涉企执行工作体系建设</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/business/fed-higher-rates-warsh-trump.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="周三，美联储官员发出一个明确的信号，即他们对遏制通胀的态度非常严肃，即使他们坚持认为可以在不损害劳动力市场的情况下做到这一点。" data-title="Despite Trump’s Best Efforts, the Fed Pushes Ahead With Higher Rates" data-date="12-10 22:49" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 22:49</span>
          <span class="news-item-title">Despite Trump’s Best Efforts, the Fed Pushes Ahead With Higher Rates</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/japanese-rail-company-reveals-3d-printed-earthquake-resistant-railway-platform-modular-design-can-be-built-overnight-made-up-of-just-two-parts" target="_blank" rel="noopener" data-cat="caijing" data-summary="一群日本公司开发出了他们声称是世界上首个3D打印的铁路站台。" data-title="Japanese rail company reveals 3D-printed earthquake-resistant railway platform" data-date="12-10 21:53" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 21:53</span>
          <span class="news-item-title">Japanese rail company reveals 3D-printed earthquake-resistant railway platform</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/" target="_blank" rel="noopener" data-cat="caijing" data-summary="在不到六个月的时间里，Conduct的估值飙升了4.5倍，原因是投资者加大了对企业AI驱动的软件现代化的投入。" data-title="Palantir alums hit $1.35B valuation betting on what AI coding tools miss" data-date="12-10 21:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 21:00</span>
          <span class="news-item-title">Palantir alums hit $1.35B valuation betting on what AI coding tools miss</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-11 08:30（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
