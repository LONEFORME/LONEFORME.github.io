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
      <span class="ticker-price ticker-up">3,619.74</span>
      <span class="ticker-change up">▲ +0.10%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,722.55</span>
      <span class="ticker-change down">▼ -0.84%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,338.39</span>
      <span class="ticker-change down">▼ -1.19%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,343.90</span>
      <span class="ticker-change up">▲ +0.28%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,552.74</span>
      <span class="ticker-change down">▼ -0.04%</span>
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
      <span class="ticker-price ticker-up">27,406.29</span>
      <span class="ticker-change up">▲ +0.00%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 09:17:42（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.7108</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:17:28（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,641.97 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -52.68 (-1.43%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:17:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥787.03 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -5.65 (-0.71%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:17:25（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,006.64</span>
      <span class="ticker-change up">▲ +0.61%</span>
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
      <span class="ticker-price ticker-up">$88.13 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +0.42 (+0.48%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:17:35（非实时）</div>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751311.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="世界经济面临诸多挑战之际，如何促进全球增长？如何推进全球治理？如何共谋发展合作？当地时间14日至15日在美国迈阿密举行的二十国集团(G20)领导人第二十一次峰会上，中国国家主席习近平发表一系列重要讲话，为这些问题提供了清晰答案。" data-title="国际锐评丨引领全球增长与治理的中国担当" data-date="12-18 21:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:45</span>
          <span class="news-item-title">国际锐评丨引领全球增长与治理的中国担当</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/319.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，OPPO 闪充生态大会今日在东莞滨海湾举行。IT之家获悉，截至 2026 年 12 月，国内搭载 OPPO 闪充专利技术的汽车已超 4000 万辆。官方称该数据呈阶梯式快速增长态势，并有望在中国车企出海、海外头部车企标配的带动下，迎来更强劲的发展势头。OPPO 闪充生态项目负责人郑毅成表示：“自 2018 年以来，OPPO 累计向 60 余家优秀企业开放闪充授权，覆盖家居、车载、办公等场景，其中车载场景是闪充生态规模化落地的重要支点之一。”延伸阅读VOOC 闪充技术自 2014 年商用；2020 年 OPPO 将 SUPERVOOC 超级闪充与 AIRVOOC 无线闪充技术开放至车载快充领域，并先后上车比亚迪、小鹏、理想、大众、本田、小米汽车等车型。该技术采" data-title="OPPO：国内搭载 OPPO 闪充专利技术的汽车已超 4000 万辆，呈阶梯式快速增长态势" data-date="12-18 21:14" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:14</span>
          <span class="news-item-title">OPPO：国内搭载 OPPO 闪充专利技术的汽车已超 4000 万辆，呈阶梯式快速增长态势</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/316.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，北京产权交易所官网显示，北京现代汽车有限公司沧州分公司名下土地使用权、地上建（构）筑物及相关设备等资产再度挂牌转让，转让底价 7.78 亿元，信息披露期自 2026 年 12 月 18 日至 12 月 24 日。这已是该资产自 2026 年 10 月以来连续第七轮挂牌。此次挂牌的底价较首次已大幅下调。2026 年 10 月 15 日该资产首次挂牌时底价为 15.85 亿元，此后历经六轮降价，本次降至 7.78 亿元，累计下调约 8.07 亿元，降幅超过 50%。截至目前，北京产权交易所官网尚无公开成交记录，资产仍处于征集意向受让方阶段。IT之家注意到，挂牌标的包括土地面积约 182.28 万平方米、房屋建筑面积约 29.52 万平方米、机械设备 1529 项" data-title="价格腰斩仍无人接盘：北京现代沧州工厂第七次挂牌，底价降至 7.78 亿元" data-date="12-18 21:05" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:05</span>
          <span class="news-item-title">价格腰斩仍无人接盘：北京现代沧州工厂第七次挂牌，底价降至 7.78 亿元</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1059006/tp-link-arqorem-name-change-chinese-router-ban" target="_blank" rel="noopener" data-cat="caijing" data-summary="TP-Link Systems has changed its corporate name to Arqorem in an attempt to distance itself from its Chinese origins amid the US ban on foreign routers. The company says its name change reflects its &quot;long-term commitment to the United States,&quot; alongside reaffirming existing commitments to invest $1 billion into US research and development and establ" data-title="TP-Link changed its name to Arqorem in the US" data-date="12-18 19:55" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 19:55</span>
          <span class="news-item-title">TP-Link changed its name to Arqorem in the US</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c862pp11g1dwo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="英国首相公布十年计划：废上议院改民选参议院、限制儿童手机、大举兴建社会住宅、免费巴士与能源公有化，誓言让英国重拾方向。" data-title="取缔上议院、权力下放与火车票价：英国十年计划都有哪些内容" data-date="12-18 15:45" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 15:45</span>
          <span class="news-item-title">取缔上议院、权力下放与火车票价：英国十年计划都有哪些内容</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750932.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="国际人士表示，习近平主席出席二十国集团领导人第二十一次峰会，把脉世界经济，共谋发展合作，为推动全球增长凝聚共识，传递信心，展现大国担当。" data-title="视频丨凝聚共识谋大势 传递信心展担当——国际人士高度评价习近平主席出席二十国集团领导人第二十一次峰会" data-date="12-18 15:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:16</span>
          <span class="news-item-title">视频丨凝聚共识谋大势 传递信心展担当——国际人士高度评价习近平主席出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/024.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，凤凰网财经今天（12 月 18 日）报道，针对安卓版微信漏洞，微信安全团队回应称在 10 月初收到报告，并快速完成全量修复，用户无需进行任何操作，请大家放心使用。多伦多大学公民实验室（The Citizen Lab）于 12 月 17 日发布深度安全研究报告，披露称商业间谍软件供应商 Candiru 借助 AI，针对安卓版微信（Wechat）客户端，开发了一套零点击远程代码执行（RCE）漏洞利用链，代号为“BADFRIEND”。攻击链共六步，涉及微信服务器端的两个漏洞和安卓客户端的四个漏洞。攻击者先在头像链接中植入非法引号，再通过好友请求触发 XML 属性注入，进而引发 SQL 注入。随后，攻击者借助路径遍历漏洞和哈希校验逻辑漏洞，向微信植入恶意版本的 XW" data-title="官方安全团队回应“AI 攻破安卓版微信”：已全量修复，请大家放心使用" data-date="12-18 15:09" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:09</span>
          <span class="news-item-title">官方安全团队回应“AI 攻破安卓版微信”：已全量修复，请大家放心使用</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/022.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，在今天（18 日）的中国游戏产业年会上，音数协游戏工委发布《2026 中国游戏产业未成年人保护进展报告》。数据显示，71.6% 未成年人每周游戏时长控制在 3 小时内，防沉迷新规持续见效。超时用户中，近 7 成未成年人用家长身份或账号绕开防沉迷，其中与家长共用账号未成年人占比由 2022 年的 12% 增长至 22.1%。在孩子触发人脸识别后，70.3% 家长会配合通过验证，家庭监管成防沉迷主要突破口。IT之家从数据中获悉，未成年人网络娱乐用时中，刷视频占 26.5% 位居首位；玩游戏的比重为 17.6% 位居第二，较去年下降 2.1%；听音乐占 12.2%，排第三；第四位是看短剧占 8.5%，是当前未成年人网络娱乐的新选择。消费方面，游戏消费占未成年人网络" data-title="游戏工委：未成年超时用户中，近 7 成用家长身份或账号绕开防沉迷" data-date="12-18 15:07" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:07</span>
          <span class="news-item-title">游戏工委：未成年超时用户中，近 7 成用家长身份或账号绕开防沉迷</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750956.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网临汾12月18日电 (记者 李庭耀)记者18日从山西省临汾市公安局尧都分局获悉，警方跨区域收网，打掉一个披着“企业外衣”的网贷诈骗团伙，抓获犯罪嫌疑人23名，涉诈资金268万余元。" data-title="山西临汾警方跨区域打掉“企业外衣”网贷诈骗团伙 23人落网" data-date="12-18 14:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:46</span>
          <span class="news-item-title">山西临汾警方跨区域打掉“企业外衣”网贷诈骗团伙 23人落网</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5wy44x4lep0o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="中国的《三角洲行动》玩家付费聘请非洲年轻玩家，代替他们完成游戏中枯燥乏味的部分。" data-title="中国企业为何聘请非洲年轻人打电子游戏“代跑刀”？" data-date="12-18 09:21" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 09:21</span>
          <span class="news-item-title">中国企业为何聘请非洲年轻人打电子游戏“代跑刀”？</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/indias-deep-tech-ambitions-collide-with-its-vcs-risk-appetite/" target="_blank" rel="noopener" data-cat="caijing" data-summary="Copperhead在筹资方面举步维艰，与此同时，2026年获得首笔投资的印度深度科技初创企业数量下降了53%。" data-title="India’s deep tech ambitions collide with its VCs’ risk appetite" data-date="12-18 09:02" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 09:02</span>
          <span class="news-item-title">India’s deep tech ambitions collide with its VCs’ risk appetite</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1058720/dreame-cancels-ces-2027-booth-reported-financial-trouble" target="_blank" rel="noopener" data-cat="caijing" data-summary="在今年的CES上，一位追觅的公关代表告诉我，该公司刚刚签署了2027年CES的参展协议，届时将拥有CES历史上最大的展位。11 个月后，这家抱有远大抱负的扫地机器人公司……" data-title="Dreame drops out of CES 2027 amid signs of financial trouble" data-date="12-18 07:05" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 07:05</span>
          <span class="news-item-title">Dreame drops out of CES 2027 amid signs of financial trouble</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/small-pipes-could-be-a-big-business-if-autofac-can-automate-it/" target="_blank" rel="noopener" data-cat="caijing" data-summary="风险资本对工业硬件的推动往往采取自上而下的方式：火箭和核反应堆等高知名度产品激发了人们的想象力，然后随着企业家深入研究制造这些产品所需的具体细节，" data-title="Small pipes could be a big business—if Autofac can automate it" data-date="12-18 03:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 03:30</span>
          <span class="news-item-title">Small pipes could be a big business—if Autofac can automate it</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/middleeast/iran-gold-economy-trade-war-us-sanctions.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="黄金是德黑兰的金融命脉。伊朗央行、军方金融机构以及与最高领袖有联系的公司大量进口这种贵金属。" data-title="How Iran Uses Billions in Gold to Evade U.S. Sanctions" data-date="12-18 01:17" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:17</span>
          <span class="news-item-title">How Iran Uses Billions in Gold to Evade U.S. Sanctions</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750730.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社布鲁塞尔12月17日电 (记者 德永健)欧盟17日对俄罗斯发起第22轮制裁，涉及能源、金融、贸易、体育、签证等多个领域，同时将针对俄罗斯的经济制裁延长至2029年12月末。" data-title="欧盟对俄罗斯发起第22轮制裁" data-date="12-18 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 00:03</span>
          <span class="news-item-title">欧盟对俄罗斯发起第22轮制裁</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-18 22:13（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
