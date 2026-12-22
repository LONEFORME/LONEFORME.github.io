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
      <span class="ticker-price ticker-down">3,603.06</span>
      <span class="ticker-change down">▼ -0.59%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-22 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,621.37</span>
      <span class="ticker-change down">▼ -1.95%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-22 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,284.84</span>
      <span class="ticker-change down">▼ -3.40%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-22 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,280.35</span>
      <span class="ticker-change down">▼ -3.73%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-22 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,545.74</span>
      <span class="ticker-change down">▼ -2.66%</span>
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
      <span class="ticker-price ticker-down">27,375.31</span>
      <span class="ticker-change down">▼ -1.87%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-23 00:37:54（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.7113</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 00:37:50（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,596.93 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -21.75 (-0.60%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 00:37:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥777.50 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -0.48 (-0.06%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 00:38:00（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,230.68</span>
      <span class="ticker-change up">▲ +0.07%</span>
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
      <span class="ticker-price ticker-up">$91.30 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +2.71 (+3.06%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 00:38:04（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/045/984.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 22 日消息，TCL 于 12 月 17 日宣布将携多款全球首发产品亮相 CES 2027，参展主题为“AI for Real”。其中，最新款 115 英寸 SQD-Mini LED 电视将作为重点产品迎来全球首秀。根据 TCL 官方公告，此次参展产品涵盖电视、显示器、移动设备、家用电器和能源产品等多个品类。TCL 还将在名为“Screen Universe”的展示区域呈现最新款 NXTPAPER 产品，进一步展示其在显示技术及相关产品领域的布局。115 英寸 SQD-Mini LED 电视是此次参展的重点新品。TCL 将通过这款超大尺寸电视展示其在 Mini LED 显示技术和大屏产品领域的最新进展，具体配置、技术参数及上市信息尚未公布。TCL 表示，公司是全球第一的" data-title="TCL 公布 CES 2027 参展阵容，全球首发 115 英寸 SQD" data-date="12-22 23:03" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 23:03</span>
          <span class="news-item-title">TCL 公布 CES 2027 参展阵容，全球首发 115 英寸 SQD</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753147.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网长治12月22日电 (记者 李庭耀)15次化疗、25次放疗……22日冬至，14岁的琪琪(化名)站在台上讲述曾经难熬的日子，山西民营企业振东集团向她伸出援手。当日，该集团第26届“冬助日”资助大会在山西长治上党区举行，本届共资助孤儿552人、残疾人516人、孤寡老人4168人、大病特困家庭837户，资助总额1962.57万元。" data-title="山西一民企“冬助日”资助1962.57万元 惠及孤儿、残疾人等困难群体" data-date="12-22 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:18</span>
          <span class="news-item-title">山西一民企“冬助日”资助1962.57万元 惠及孤儿、残疾人等困难群体</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1060930/the-legend-of-zelda-movie-trailer" target="_blank" rel="noopener" data-cat="caijing" data-summary="Nintendo is capping off The Legend of Zelda&#39;s 40th anniversary in a big way: today the company released the very first trailer for the upcoming live-action film. The trailer included sweeping looks at the realm of Hyrule and plenty of action, as well a number of familiar Zelda elements like the Triforce, Gorons, and the […]" data-title="Hyrule comes to life in the first Legend of Zelda movie trailer" data-date="12-22 22:09" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 22:09</span>
          <span class="news-item-title">Hyrule comes to life in the first Legend of Zelda movie trailer</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060746/arc-browser-shutdown-alternatives-legacy" target="_blank" rel="noopener" data-cat="caijing" data-summary="There are two important things to understand about Arc, the web browser that is officially going out of service this week after more than five years in development. First, it was a beloved browser with a dedicated group of fans who cared deeply about the product and the folks at The Browser Company who made […]" data-title="The Arc browser is dead. It’s also everywhere" data-date="12-22 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 21:00</span>
          <span class="news-item-title">The Arc browser is dead. It’s also everywhere</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/worcester-wreath-company-deaths-maine-federal-investigation.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="Three workers at a company that makes holiday wreaths, a big seasonal industry in Down East Maine, died during a respiratory virus outbreak in November." data-title="Federal Officials Investigate Maine Wreath Company After 3 Workers’ Deaths" data-date="12-22 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 18:02</span>
          <span class="news-item-title">Federal Officials Investigate Maine Wreath Company After 3 Workers’ Deaths</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752928.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月22日电(记者 高萌)近年来，我国跨境电商新业态蓬勃发展，但一些不法分子利用跨境电商监管与税收优惠政策，通过伪造“三单”信息、“刷单”造假、伪报瞒报等手段实施走私违法活动，偷逃国家税款，破坏海关监管秩序和市场公平竞争环境。12月22日，最高人民法院、最高人民检察院、公安部、海关总署联合发布了一批打击跨境电商走私犯罪典型案例。" data-title="虚构订单走私货物超32亿元 一跨境电商平台被判罚金5亿元、12人获刑" data-date="12-22 16:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 16:01</span>
          <span class="news-item-title">虚构订单走私货物超32亿元 一跨境电商平台被判罚金5亿元、12人获刑</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/752.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 22 日消息，乘联分会秘书长崔东树今日发文，称长期来看，中国汽车全球销量将站稳 5000 万辆以上规模，其中国内市场支撑近 3000 万辆基本盘，海外市场贡献超 2000 万辆增量。他表示，支撑这一判断的核心逻辑，既非高端化溢价，也非大型化升级，而是全链条低成本能力。据乘联分会海关口径统计，2026 年前 11 个月中国汽车累计出口达 1092 万辆，同比增长 49%；出口额 1906 亿美元，同比增长 52%；这一数据尚未包含中国车企海外本土化生产的车辆。结合中汽协整车出口 1030.3 万辆的产业统计口径，2026 年全年中国汽车出口毫无悬念突破 1200 万台，叠加海外本地化生产的全口径海外销量将超 1250 万台。崔东树指出，中国汽车出海已越过简单量变的阶段，进入" data-title="乘联分会崔东树：中国汽车全球销量剑指 5000 万辆，海外市场将贡献超 2000 万辆增量" data-date="12-22 15:57" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:57</span>
          <span class="news-item-title">乘联分会崔东树：中国汽车全球销量剑指 5000 万辆，海外市场将贡献超 2000 万辆增量</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752926.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月22日电 据印度总理办公室21日发布的声明，印度总理莫迪当天在议会冬季会议开幕前对媒体发表讲话时表示，在全球面临诸多不确定性的背景下，印度经济仍保持近8%的增速。" data-title="莫迪：印度经济保持近8%的增速" data-date="12-22 15:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:51</span>
          <span class="news-item-title">莫迪：印度经济保持近8%的增速</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752901.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="新华社北京12月21日电 题：丰富形式、见行见效——天津、山西、海南、金融央企组织开展多种形式宣讲活动" data-title="丰富形式、见行见效——天津、山西、海南、金融央企组织开展多种形式宣讲活动" data-date="12-22 15:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:46</span>
          <span class="news-item-title">丰富形式、见行见效——天津、山西、海南、金融央企组织开展多种形式宣讲活动</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/723.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 22 日消息，上海市土地交易事务中心显示，汇智观云（上海）科技有限公司 12 月 21 日以 23.32 亿元的价格，获得上海市徐汇区 WS5 单元 188S-R-1、188S-R-3 地块。抖音集团（香港）有限公司持有北京字跳网络技术有限公司 100% 股权，而汇智观云（上海）科技有限公司为北京字跳网络技术有限公司全资子公司。延伸阅读该地块位于徐汇滨江（西岸）WS5 单元，出让面积 19862.64 平方米，成交楼板价约 22515 元 / 平方米，容积率分别为 4.9 和 5.63，规划建筑面积约 10.36 万平方米，其中办公约 8.8 万平方米、商业约 1.5 万平方米。从位置看，该地块周边互联网与传媒企业总部集聚，往北不远是阿里巴巴徐汇滨江园区，附近还有腾讯华东" data-title="字节跳动 23.32 亿元上海徐汇再拿地，规划建筑面积超 10 万平方米" data-date="12-22 15:45" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:45</span>
          <span class="news-item-title">字节跳动 23.32 亿元上海徐汇再拿地，规划建筑面积超 10 万平方米</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752922.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月22日电 (记者 郭超凯)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="中方谈中俄贸易额预计再创新高：愿同俄方持续深化互利合作" data-date="12-22 15:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:43</span>
          <span class="news-item-title">中方谈中俄贸易额预计再创新高：愿同俄方持续深化互利合作</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/business/elon-musk-spacex-trump-accounts.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="Elon Musk, the world’s richest man, is making his largest charitable donation by contributing shares in his company to Trump accounts for children." data-title="Elon Musk and SpaceX Donate $20 Billion to Trump Accounts for Children" data-date="12-22 05:06" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 05:06</span>
          <span class="news-item-title">Elon Musk and SpaceX Donate $20 Billion to Trump Accounts for Children</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/" target="_blank" rel="noopener" data-cat="caijing" data-summary="The company says the since-deleted Google Cloud post was framed too broadly and didn&#39;t reflect its Search team&#39;s official guidance." data-title="Google blames ‘editorial lapse’ for deleted blog post on AI search and traffic declines" data-date="12-22 04:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 04:14</span>
          <span class="news-item-title">Google blames ‘editorial lapse’ for deleted blog post on AI search and traffic declines</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/414.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 21 日消息，据科技媒体 TechCrunch 今天报道，美国电信运营商 AT&amp;T 将向 43 个州支付 5,900 万美元（IT之家注：现汇率约合 3.96 亿元人民币），就其未能妥善保护客户数据的指控达成和解。纽约州总检察长利蒂希娅 · 詹姆斯表示，纽约州联合美国其他 42 个州与 AT&amp;T 达成和解协议。该事件源于某黑客 2024 年在网上公布大量混淆处理的 AT&amp;T 数据，涉及约 7300 万名现有和曾经的客户，并包含 3900 万个 SSN（社会安全号码）、姓名、家庭住址、出生日期等。AT&amp;T 最初否认这些数据与公司有关联，直至安全研究人员成功还原混淆处理的数据，证实相关信息属于 AT&amp;T 客户。同年 7 月，AT&amp;T 又披露了另一起独立的数据泄露事件。黑客从该" data-title="两起数据泄露事件波及上亿用户，美国电信巨头 AT&amp;T 同意支付 5900 万美元与 43 个州和解" data-date="12-21 23:41" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 23:41</span>
          <span class="news-item-title">两起数据泄露事件波及上亿用户，美国电信巨头 AT&T 同意支付 5900 万美元与 43 个州和解</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/412.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 21 日消息，据美国《商业内幕》（Business Insider）12 月 21 日深度报道，在甲骨文从企业软件转向 AI 数据中心业务的过程中，部分高层目标将员工总数削减至 10 万人以下；联席 CEO Clay Magouyrk 多次向管理层表示，云计算业务 500 人甚至更少即可运营。甲骨文拒绝就报道内容置评。据报道，截至 2026 年 5 月 31 日，甲骨文全职员工约 14.1 万人，上一财年已减少约 2.1 万人（降幅 13%）；按 10 万人以下目标测算，还需减员逾 4.1 万人。2026 年 9 月，甲骨文启动新一轮裁员，以降低薪酬成本、抵消部分基础设施开支。报道援引匿名知情人士回忆称，2024 年转型初期，几名高管曾在会议室交流通宵与每周长达 100" data-title="甲骨文押注 AI 数据中心，消息称部分高层目标员工降至 10 万人以下" data-date="12-21 23:27" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 23:27</span>
          <span class="news-item-title">甲骨文押注 AI 数据中心，消息称部分高层目标员工降至 10 万人以下</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-22 23:13（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
