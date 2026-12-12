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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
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
      <span class="ticker-price ticker-up">—</span>
      <span class="ticker-change up"> 暂无行情</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 · 源时间未提供</div>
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
      <span class="news-category-count">13 条精选资讯</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/" target="_blank" rel="noopener" data-cat="caijing" data-summary="Hyprlabs, the company co-founded by Tim Kentley-Klay, says it&#39;s committed to a business model that eliminates delivery fees for customers." data-title="Zoox co-founder’s newest project is a shape-shifting delivery robot" data-date="12-12 08:11" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-12 08:11</span>
          <span class="news-item-title">Zoox co-founder’s newest project is a shape-shifting delivery robot</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/804.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 12 日消息，米其林标杆级夏季轮胎迎来换代。当地时间 12 月 10 日，米其林正式发布全新 Pilot Sport S 6，接替多年来广泛使用的 Pilot Sport 4 S。Pilot Sport S 6 将于 2027 年 3 月上市，首发提供 51 种规格，适配范围覆盖众多高性能车型，米其林希望通过这款轮胎，兼顾日常公路驾驶与赛道驾驶需求。随着 Pilot Sport S 6 到来，米其林也将结束 Pilot Sport 4 S 的生产。作为多年来跑车和运动型轿车的常见配套轮胎，Pilot Sport 4 S 将由 S 6 直接接替，不会继续与新款并行销售。米其林北美公司消费者业务营销副总裁奥默 · 韦斯曼认为，新产品回应了现代跑车对轮胎性能不断提高的要求。“随" data-title="米其林标杆级夏季胎 Pilot Sport 4 S 迎来继任者，全新 S 6 将主打公路与赛道兼顾" data-date="12-12 08:05" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:05</span>
          <span class="news-item-title">米其林标杆级夏季胎 Pilot Sport 4 S 迎来继任者，全新 S 6 将主打公路与赛道兼顾</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1055093/matic-droid-robot-tidier-teaser" target="_blank" rel="noopener" data-cat="caijing" data-summary="The company behind my favorite robot vacuum is making a robot housekeeper. A video posted to Matic&#39;s website and social media teases a small white robot with a flat head, a camera, and two large eyes, along with the tagline &quot;A helping hand.&quot; An accompanying image reveals the robot is about the size of a […]" data-title="Matic is making a robot with arms" data-date="12-12 04:46" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 04:46</span>
          <span class="news-item-title">Matic is making a robot with arms</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/transportation/1055143/harley-davidson-livewire-bankruptcy" target="_blank" rel="noopener" data-cat="caijing" data-summary="Electric motorcycle company LiveWire announced it has filed for Chapter 11 bankruptcy, after saying in October there was &quot;substantial doubt&quot; it could continue. At the time, the Harley-Davidson spin-off raised concerns about &quot;recurring operating losses&quot; and &quot;negative cash flows,&quot; and said it had formed a restructuring committee to look into solution" data-title="Harley-Davidson’s electric motorcycle spin-off LiveWire filed for bankruptcy" data-date="12-12 03:55" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 03:55</span>
          <span class="news-item-title">Harley-Davidson’s electric motorcycle spin-off LiveWire filed for bankruptcy</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/business/trump-tariffs-democrats.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="The move comes as the Trump administration tries to encourage Congress to cement in place some duties to protect vital industries." data-title="Democrats Eye Ways to Repeal Trump’s Tariffs and Restrict Trade War" data-date="12-12 02:29" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 02:29</span>
          <span class="news-item-title">Democrats Eye Ways to Repeal Trump’s Tariffs and Restrict Trade War</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/business/energy-environment/energy-demand-permits-data-centers.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="特朗普总统签署的一项法律简化了能源公司长期寻求的基础设施项目的联邦审批流程。" data-title="New Permitting Law Will Lead to More Power Lines and Pipelines" data-date="12-11 23:27" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 23:27</span>
          <span class="news-item-title">New Permitting Law Will Lead to More Power Lines and Pipelines</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747240.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网绥芬河12月11日电 (王琳 田晓慧)11日，7匹优质俄罗斯马匹经绥芬河公路口岸，运抵由黑龙江绥兴国际贸易集团有限公司建设运营的进境马属动物隔离检疫场，接受为期30天的标准化隔离检疫。" data-title="黑龙江首批俄罗斯进境马匹抵达绥芬河" data-date="12-11 23:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:22</span>
          <span class="news-item-title">黑龙江首批俄罗斯进境马匹抵达绥芬河</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/780.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 11 日消息，福特汽车确认其全新中型皮卡命名为“前线”（Frontline），计划于 2027 年上市。这款皮卡定位低于 Ranger，主要面向全球商用及工作用车市场。它主打实用、耐用和低成本，福特希望借此应对中国车企在全球皮卡市场带来的竞争。福特汽车表示，部分消费者需要比现有产品更实用的皮卡，目标客户包括政府及企业车队、农场经营者、林业从业者、个体经营者和建筑行业人员等。这些用户更看重车辆的可靠性、耐用性和维护成本，而非偏向生活方式的配置与设计。福特全球皮卡业务总经理 Sondra Sutton-Phung 表示，公司通过与零售客户、企业经营者及车队管理人员交流，发现市场存在一类需求：用户只需要一辆能够满足日常工作需求、不会带来额外复杂度的皮卡。Frontline 正是" data-title="福特公布全新中型皮卡 Frontline：计划 2027 年亮相，材料成本比 Ranger 低两成" data-date="12-11 23:22" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 23:22</span>
          <span class="news-item-title">福特公布全新中型皮卡 Frontline：计划 2027 年亮相，材料成本比 Ranger 低两成</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/779.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 11 日消息，据特斯拉 Robotaxi 官方 X 账号，Cybercab 无人驾驶出租车于当地时间 12 月 10 日 11 时在美国佛罗里达州迈阿密上线，为该车型第三座运营城市，也是首个得州以外城市。据官方账号及早期乘客应用报价，目前迈阿密 Cybercab 行程为 5 美元（IT之家注：现汇率约合 33.4 元人民币）。官方未说明该价格持续时间，也未公布迈阿密车队规模。Cybercab 为两座车型，无方向盘、无踏板，专为无人驾驶载客设计。IT之家注意到，Model Y 版 Robotaxi 自 7 月 3 日起在迈阿密运营；12 月 7 日，特斯拉将当地服务区域扩大逾一倍至约 125 平方英里，首次覆盖迈阿密海滩。值得一提的是，此前 Cybercab 仅在奥斯汀、达" data-title="特斯拉 Cybercab 无人驾驶出租车登陆迈阿密，5 美元即可乘坐" data-date="12-11 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 23:19</span>
          <span class="news-item-title">特斯拉 Cybercab 无人驾驶出租车登陆迈阿密，5 美元即可乘坐</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747230.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网马尼拉12月11日电 菲律宾比索11日对美元汇率持续走弱，盘中一度跌至1美元兑64.25比索，刷新历史盘中低点。菲律宾比索对美元汇率当日收于1美元兑64.075比索，较前一交易日的64.065略有走弱。" data-title="菲律宾比索对美元汇率盘中再创新低" data-date="12-11 23:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:14</span>
          <span class="news-item-title">菲律宾比索对美元汇率盘中再创新低</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747212.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网吉林12月11日电 (记者 苍雁 石洪宇)由奥地利企业代表及政界人士组成的奥地利冬季运动代表团，11日来到吉林省吉林市，参加奥地利冬季运动日活动，与中方业界对接交流，挖掘冰雪产业合作机遇。" data-title="奥地利政企代表团走进吉林 深化冰雪产业务实合作" data-date="12-11 23:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:00</span>
          <span class="news-item-title">奥地利政企代表团走进吉林 深化冰雪产业务实合作</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/768.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 11 日消息，据IT之家小伙伴反馈，汇丰香港 App 鸿蒙版上架华为应用市场，名称为“香港汇丰流动理财应用程序尝鲜版”。应用介绍称，香港汇丰流动理财应用程序尝鲜版（汇丰香港 App）为汇丰客户而设，让您便捷、安全地随时随地处理日常理财需要。主要功能：新客户可以通过应用程序开立账户，无需亲身前往分行（只限香港客户）；以应用程序内置的流动保安编码及生物认证功能，安全地登录及确认交易；轻松付款及转账到亲友和自己的账户；账户余额、信用卡结欠、保单详情及强积金，一目了然；一站式查阅投资表现及快速处理交易。该应用采用鸿蒙版全新首页，为在香港使用而设计，由香港上海汇丰银行有限公司（“汇丰香港”）提供。" data-title="汇丰香港 App 鸿蒙版上架华为应用市场" data-date="12-11 22:59" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 22:59</span>
          <span class="news-item-title">汇丰香港 App 鸿蒙版上架华为应用市场</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckdd1lq9953ro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="亚洲协会在发给BBC中文的分析中预计，2027年中国增长目标将定在4.5%左右；北京将维持大体支持性的财政和货币立场，但财政赤字不会大幅扩张。" data-title="中央经济工作会议定调2027：就业跃升为最大关切" data-date="12-11 19:19" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 19:19</span>
          <span class="news-item-title">中央经济工作会议定调2027：就业跃升为最大关切</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-12 08:43（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
