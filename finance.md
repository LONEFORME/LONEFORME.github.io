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
      <span class="ticker-price ticker-up">3,562.50</span>
      <span class="ticker-change up">▲ +0.25%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-29 15:35:58（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,317.81</span>
      <span class="ticker-change up">▲ +0.42%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-29 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,199.48</span>
      <span class="ticker-change up">▲ +0.23%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-29 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,216.62</span>
      <span class="ticker-change up">▲ +0.38%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-29 15:35:40（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,512.56</span>
      <span class="ticker-change up">▲ +0.48%</span>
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
      <span class="ticker-price ticker-down">27,837.17</span>
      <span class="ticker-change down">▼ -0.31%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-30 01:06:08（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6699</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 01:06:06（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,556.31 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -38.14 (-1.06%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 01:06:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥765.72 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -13.28 (-1.70%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 01:06:04（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,496.09</span>
      <span class="ticker-change up">▲ +0.50%</span>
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
      <span class="ticker-price ticker-down">$87.64 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -0.35 (-0.40%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 01:06:16（非实时）</div>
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
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756942.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网南昌12月29日电 题：江西企业家畅谈社会责任：以实干护民生 以责任促发展" data-title="江西企业家畅谈社会责任：以实干护民生 以责任促发展" data-date="12-29 23:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:35</span>
          <span class="news-item-title">江西企业家畅谈社会责任：以实干护民生 以责任促发展</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/434.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 29 日消息，本月早些时候，比亚迪腾势汽车宣布，旗下腾势 Z 以 6 分 50 秒 964 的成绩，拿下量产电车纽北圈速第一，在世界最严苛的赛道上刷新了全球超跑的新纪录。腾势汽车官方今日还宣布，除德国纽北外，腾势 Z 还以量产规格在国内五大赛道全部登顶，号称电动超跑时代的“赛道新王”。据IT之家今日早些时候报道，比亚迪腾势 Z 今日正式上市。该车配备 500kW + 340kW + 340kW 三电机四驱系统（前轴一台、后轴两台），综合最大马力达到 1605 Ps。其中赛道版性能最强，零百加速 1.96 秒，设计最高时速 350 公里。硬顶版和敞篷版因调校及重量差异，零百分别为 2.25 秒和 2.3 秒。Coupe 硬顶版：53.99 万元Spider 敞篷版：60.9" data-title="比亚迪腾势 Z 官宣以量产规格登顶国内五大赛道，号称电动超跑时代“赛道新王”" data-date="12-29 23:31" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 23:31</span>
          <span class="news-item-title">比亚迪腾势 Z 官宣以量产规格登顶国内五大赛道，号称电动超跑时代“赛道新王”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756936.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网吉隆坡12月29日电 马来西亚警方29日说，警方日前在该国北部兰卡威附近海域破获一起涉嫌毒品走私案件，查获306.7公斤疑似冰毒，估值约1534万林吉特(约合2461万元人民币)，并逮捕一名嫌疑人。" data-title="马来西亚警方查获逾300公斤疑似冰毒" data-date="12-29 23:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:22</span>
          <span class="news-item-title">马来西亚警方查获逾300公斤疑似冰毒</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756911.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="联合国开发计划署人类发展报告办公室主任佩德罗·孔塞桑、联合国开发计划署驻华代表李司帆(Stefan Liller)12月24日在《中国日报》撰文称，创新政策和国际合作可以推动人类发展与生态可持续性相结合，以此应对全球差距，实现人与自然的共同繁荣。以下为文章全文：" data-title="联合国官员：这些新指数可见证中国绿色发展新进阶" data-date="12-29 22:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 22:04</span>
          <span class="news-item-title">联合国官员：这些新指数可见证中国绿色发展新进阶</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756874.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="开局之年，步履不停。从千年古都到未来之城，从塞北草原到南海之滨，习近平总书记看产业、谋创新，到田间、问农事，进社区、察民情，在繁忙日程中擘画高质量发展“大棋局”，引领中国式现代化谱写新篇章。" data-title="近镜头·总书记的2026｜步履所至 牵挂绵长" data-date="12-29 21:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:33</span>
          <span class="news-item-title">近镜头·总书记的2026｜步履所至 牵挂绵长</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756861.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网阿斯塔纳12月29日电(记者 单璐)由中哈两国企业合作建设的萨乌兰300兆瓦光储项目29日在哈萨克斯坦南部图尔克斯坦州举行并网仪式。该项目是哈萨克斯坦首个大型“光伏+储能”一体化项目，也是该国目前单体最大装机容量的光储项目。" data-title="中哈合建哈萨克斯坦最大光储项目举行并网仪式" data-date="12-29 20:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 20:50</span>
          <span class="news-item-title">中哈合建哈萨克斯坦最大光储项目举行并网仪式</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmlyyv9ekldno/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="2026年，中国政坛掀起高层反腐风暴，中美关系在缓和与科技竞争之间拉锯，经济转型面临考验。回顾中国这一年的重大事件，梳理政治、经济与社会的关键变化。" data-title="2026中国年终回顾：高层反腐、习特会晤、经济与就业" data-date="12-29 19:13" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 19:13</span>
          <span class="news-item-title">2026中国年终回顾：高层反腐、习特会晤、经济与就业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756672.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="央视网消息(焦点访谈)：今年是“十五五”开局的第一年。从12月28日起，《焦点访谈》将推出年终系列节目《势起 2026》。开局谋新，科技争先。大幕拉开，中国科技创新踏上新的攻坚征程。从基础研究厚积成势，到前沿技术迭代突破；从智能装备、先进材料落地投产，到各类创新场景持续扩容，越来越多科技成果走出展台、扎根产业，加快打通科技成果转化链条，成为驱动中国式现代化的核心力量。今天我们就来看一看开局之年，科技创新如何既点亮未来，也惠及民生。" data-title="焦点访谈｜从实验室到生产线 中国科技创新跑出加速度" data-date="12-29 16:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:47</span>
          <span class="news-item-title">焦点访谈｜从实验室到生产线 中国科技创新跑出加速度</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756674.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网西宁12月29日电 (记者 孙睿)青海省十四届人大常委会办公厅29日举行新闻发布会，介绍《青海省民营经济促进条例》《青海省无线电管理条例》。两部法规均自2027年1月1日起施行。" data-title="青海两部地方性法规明年起施行" data-date="12-29 16:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:34</span>
          <span class="news-item-title">青海两部地方性法规明年起施行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756647.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网沈阳12月29日电 (记者 韩宏 王景巍)记者29日从辽宁省政府新闻办召开的发布会上获悉，辽宁聚焦守护社会大局平安稳定，全力提升企业和群众安全感。2026年以来，辽宁公安深入推进“平安护航”专项行动，坚持以打促治、打防结合，依法严厉打击群众反映强烈、危害公共安全、影响社会稳定等突出违法犯罪，辽宁省刑事、治安警情同比分别下降18.08%和17.34%。" data-title="辽宁公安深入推进“平安护航”专项行动" data-date="12-29 16:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:17</span>
          <span class="news-item-title">辽宁公安深入推进“平安护航”专项行动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756639.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="近日，网络黑客借助AI攻击全球金融系统，多家支付机构的银企直联业务端口遭到入侵，已有企业账户资金被盗。" data-title="银企直联遭AI攻击，请企事业单位立即排查安全风险" data-date="12-29 16:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:12</span>
          <span class="news-item-title">银企直联遭AI攻击，请企事业单位立即排查安全风险</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/195.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 29 日消息，据韩联社于韩国标准时间 12 月 29 日报道，韩国食品企业不倒翁（Ottogi）于 12 月 29 日宣布，由于呼叫中心解决方案运营商 Matrix Cloud 的服务器遭到外部入侵，共有 1621 条客户个人信息泄露。这起安全事故发生于韩国标准时间 12 月 25 日 11 时 36 分（北京时间 12 月 25 日 10 时 36 分）。截至目前掌握的情况，泄露规模包括不倒翁 1023 条、不倒翁拉面（Ottogi Ramyun）598 条。泄露的信息涵盖电话号码、通话识别码及通话日期共 3 项，不倒翁表示客户姓名、住址、咨询内容及通话录音并未泄露。事件发生后，Matrix Cloud 已切断入侵路径、修补相关安全漏洞，并更改了内部数据库访问密码。不倒" data-title="客服系统遭黑客入侵，韩国食品巨头不倒翁 1621 条客户信息泄露" data-date="12-29 16:08" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:08</span>
          <span class="news-item-title">客服系统遭黑客入侵，韩国食品巨头不倒翁 1621 条客户信息泄露</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756607.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网晋中12月29日电 (高雨晴)山西榆社云竹湖的“赛事流量”正在被转化为“度假留量”。榆社县委副书记、县长谭国栋29日表示，“十五五”时期，榆社将坚持依水而兴、文旅赋能，按照“一核引领、环湖联动、全域渗透”空间布局，让“一湖出彩”变“全域增效”。" data-title="“赛事流量”变“度假留量” 山西榆社“一湖带全域”激活文旅产业" data-date="12-29 15:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:48</span>
          <span class="news-item-title">“赛事流量”变“度假留量” 山西榆社“一湖带全域”激活文旅产业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756565.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="新华社莫斯科12月29日电 俄罗斯《独立报》日前刊发题为《俄罗斯应借鉴中国的发展思维》的文章认为，中国在科研投入、技术创新和融入国际产业链等方面的经验值得俄罗斯借鉴，俄方应结合自身实际推动产业转型升级。文章摘要如下：" data-title="全球瞭望｜俄媒：中国创新发展经验值得借鉴" data-date="12-29 15:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:31</span>
          <span class="news-item-title">全球瞭望｜俄媒：中国创新发展经验值得借鉴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756466.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社北京12月29日电 哈瓦那消息：据古巴媒体当地时间12月28日报道，古巴国家主席迪亚斯-卡内尔当天表示，美国对古巴发动军事打击，其真正目的是控制古巴，攫取其资源，控制其经济。他强调，古巴人民不会被军事突袭吓倒，反而会因此更加团结。" data-title="古巴国家主席：美国真正目的是控制古巴，古巴人民不会被吓倒" data-date="12-29 12:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 12:08</span>
          <span class="news-item-title">古巴国家主席：美国真正目的是控制古巴，古巴人民不会被吓倒</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-29 23:54（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
