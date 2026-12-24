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
      <span class="ticker-price ticker-up">3,583.72</span>
      <span class="ticker-change up">▲ +0.14%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-24 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,478.06</span>
      <span class="ticker-change up">▲ +0.39%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-24 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,238.04</span>
      <span class="ticker-change up">▲ +0.48%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-24 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,263.06</span>
      <span class="ticker-change up">▲ +1.35%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-24 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,621.78</span>
      <span class="ticker-change up">▲ +0.81%</span>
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
      <span class="ticker-price ticker-up">28,003.51</span>
      <span class="ticker-change up">▲ +0.50%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-25 02:38:13（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6818</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:38:05（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,638.62 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +14.41 (+0.40%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:38:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥783.00 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -2.30 (-0.29%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:29:42（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,697.41</span>
      <span class="ticker-change up">▲ +0.46%</span>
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
      <span class="ticker-price ticker-down">$87.92 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -0.53 (-0.60%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:38:15（非实时）</div>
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
      <span class="news-category-count">12 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/047/219.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 24 日消息，据科技媒体 Engadget 今天报道，美国联邦通信委员会（FCC）正式实施新禁令，禁止在美国进口和销售“换标”的大疆无人机、相机产品。据报道，该禁令于今年 7 月提出，涉及 Xtra、Anzu、Cogito、Fikaxo、Lyno、Skyhigh Tech、Spatial Hover、SZ Knowact 和 WaveGo 等多个品牌，并包含广州极飞科技（XAG）生产的无人机零部件。上述企业的关联公司或子公司生产的零部件和产品，也在禁令之内。相关企业和零售商有两个月时间下架产品，此前获得 FCC 批准的设备和零部件也得下架。已经购买产品的消费者仍可继续使用，但未来可能面临消耗品无法采购的问题。FCC 称其通过设备认证记录等公开信息，发现多家企业与大疆存在关" data-title="FCC 实施新禁令，“换标”大疆无人机、相机无法在美国销售" data-date="12-24 22:27" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:27</span>
          <span class="news-item-title">FCC 实施新禁令，“换标”大疆无人机、相机无法在美国销售</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754424.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月24日电 (记者 余湛奕)为大力弘扬劳模精神、劳动精神、工匠精神，“中国梦·劳动美”全国职工宣讲团24日走进自然资源部，来自能源、地质、林业等战线的7名劳模工匠和一线职工分享奋斗心声。" data-title="“中国梦·劳动美”全国职工宣讲团走进自然资源部" data-date="12-24 22:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:17</span>
          <span class="news-item-title">“中国梦·劳动美”全国职工宣讲团走进自然资源部</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754402.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网阿斯塔纳12月24日电 (记者 单璐)据哈萨克斯坦总理府网站24日消息，今年以来，哈警方共拦截1.185亿通诈骗电话。为防范电信网络诈骗，该国进一步强化金融机构赔偿责任，明确银行及支付机构在特定情形下须赔偿客户的资金损失。" data-title="哈萨克斯坦今年拦截逾1.18亿通诈骗电话 强化金融机构赔偿责任" data-date="12-24 21:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:30</span>
          <span class="news-item-title">哈萨克斯坦今年拦截逾1.18亿通诈骗电话 强化金融机构赔偿责任</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands" target="_blank" rel="noopener" data-cat="caijing" data-summary="A Dutch court today ordered Meta to halt sales of its smart glasses across the country. The judge found that Meta failed to implement safeguards that would protect the privacy of other people, and that it violates Europe&#39;s GDPR regulations while processing footage from the cameras. In addition to immediately stopping sales of the glasses […]" data-title="Meta ordered to stop selling smart glasses in the Netherlands" data-date="12-24 20:34" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 20:34</span>
          <span class="news-item-title">Meta ordered to stop selling smart glasses in the Netherlands</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/916.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 24 日消息，商务部新闻发言人黄玲今日在例行新闻发布会上表示，2026 年消费品以旧换新政策扎实有序推进，持续发挥扩大消费、促进转型、改善民生等作用。截至 12 月 22 日，全国消费品以旧换新累计带动相关商品销售额超过 2.4 万亿元，惠及超过 3 亿人次。黄玲还表示，商务部 2027 年将会同相关部门进一步优化消费品以旧换新实施机制，更好发挥政策效能。商务部表示，2026 年消费品以旧换新政策更加突出智能化导向，顺应居民消费升级需求，推动智能穿戴、智能机器人等智能产品加速普及。同时，政策持续促进消费绿色转型，支持资源高效循环利用和绿色低碳发展。据央视财经报道，2026 年全年安排超长期特别国债 2500 亿元用于消费品以旧换新补贴，财政资金的消费撬动比从 2025 年" data-title="今年我国以旧换新带动相关商品销售超 2.4 万亿元、惠及超 3 亿人次，明年将优化消费品以旧换新实施机制" data-date="12-24 15:15" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:15</span>
          <span class="news-item-title">今年我国以旧换新带动相关商品销售超 2.4 万亿元、惠及超 3 亿人次，明年将优化消费品以旧换新实施机制</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754066.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网南宁12月24日电(黄令妍 卢麒平 李晓珊)广西壮族自治区自然资源厅24日介绍，全区第五批自然资源领域生态产品价值实现7个典型案例近日发布，覆盖生态产业化、林业碳汇、水权改革、要素组合供应、林旅融合、土地整治等多元模式，进一步拓宽“绿水青山”向“金山银山”转化的实践路径。" data-title="广西已发布五批生态产品价值实现典型案例 拓宽“两山”转化路径" data-date="12-24 14:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:24</span>
          <span class="news-item-title">广西已发布五批生态产品价值实现典型案例 拓宽“两山”转化路径</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/business/us-manufacturers-rare-earths-china.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="矿业公司和制造商正在竞相开发国内的关键矿产资源，以避免卷入中美贸易争端。" data-title="U.S. Firms Seek New Sources for Rare Earths Amid Trade Sparring With China" data-date="12-24 09:57" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 09:57</span>
          <span class="news-item-title">U.S. Firms Seek New Sources for Rare Earths Amid Trade Sparring With China</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/business/tahnoon-uae-world-liberty-financial.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="阿联酋统治家族成员谢赫·塔赫农（Sheikh Tahnoon）已退出World Liberty Financial，因为阿联酋正为明年美国国会加强审查做好准备。" data-title="Emirati-Backed Firm Pulls Trump Crypto Investment Amid Prospect of Probes" data-date="12-24 02:26" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 02:26</span>
          <span class="news-item-title">Emirati-Backed Firm Pulls Trump Crypto Investment Amid Prospect of Probes</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10753847.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社金边12月23日电 (张堰林 杨强)柬埔寨当地时间23日发布的《2025—2026年柬埔寨社会经济调查报告》显示，该国人口目前约为1780万。" data-title="最新调查显示：柬埔寨全国人口约1780万" data-date="12-24 01:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 01:04</span>
          <span class="news-item-title">最新调查显示：柬埔寨全国人口约1780万</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10753844.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="12月23日22时10分左右山西运城新绛经济技术开发区新绛德鑫化工有限公司发生爆炸，目前至少造成2人死亡。" data-title="山西运城新绛县一厂区发生爆炸 已致2人死亡" data-date="12-24 00:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 00:40</span>
          <span class="news-item-title">山西运城新绛县一厂区发生爆炸 已致2人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10753843.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网运城12月24日电 (陆祁国)12月23日22时10分左右，山西新绛县经济技术开发区德鑫化工有限公司发生爆炸。" data-title="山西新绛一化工企业发生爆炸  处置正在进行" data-date="12-24 00:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 00:27</span>
          <span class="news-item-title">山西新绛一化工企业发生爆炸  处置正在进行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/606.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 24 日消息，博主 @鹏鹏君驾到 分享了一个华为鸿蒙 HarmonyOS 系统的小彩蛋 ——“遥遥领先”Emoji 表情。他表示：“听说上面的表情，只有鸿蒙手机才能看到。”IT之家注意到，从网页端查看博主的微博确实无法看见这一表情，不过搭载鸿蒙系统的手机上却可以正常显示（安卓 / iOS 端也无法正常显示，安卓显示为空白，iOS 显示“？”）。IT之家注：Emoji 表情符号系统最初由栗田穰崇创作，采用 12×12 像素设计。2010 年 10 月，Emoji 被纳入 Unicode 标准；2011 年 iOS 5 加入 Emoji 输入法后，该符号开始在国际市场普及。2023 年，央视财经报道，研究数据显示我国表情包日发送量达到了 6 亿次左右。目前，华为鸿蒙 Harm" data-title="华为鸿蒙 HarmonyOS 系统小彩蛋曝光，能看“遥遥领先”Emoji 表情" data-date="12-24 00:13" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 00:13</span>
          <span class="news-item-title">华为鸿蒙 HarmonyOS 系统小彩蛋曝光，能看“遥遥领先”Emoji 表情</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-24 22:59（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
