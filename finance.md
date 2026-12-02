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
      <span class="ticker-price ticker-up">3,662.45</span>
      <span class="ticker-change up">▲ +0.25%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-02 11:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">11,046.94</span>
      <span class="ticker-change up">▲ +0.41%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-02 11:35:33（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,483.49</span>
      <span class="ticker-change up">▲ +0.58%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-02 11:35:48（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,389.50</span>
      <span class="ticker-change up">▲ +1.30%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-02 11:36:00（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,518.06</span>
      <span class="ticker-change down">▼ -1.92%</span>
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
      <span class="ticker-price ticker-up">27,523.77</span>
      <span class="ticker-change up">▲ +1.69%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-02 06:27:30（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6642</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 12:54:04（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,604.08 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -2.33 (-0.06%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 12:53:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥773.12 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -6.04 (-0.78%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 12:54:12（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,550.64</span>
      <span class="ticker-change down">▼ -1.10%</span>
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
      <span class="ticker-price ticker-up">$95.03 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +0.24 (+0.25%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 12:54:01（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/035/626.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 2 日消息，今天（2 日）午间，蔚来宣布，12 月 1 日，蔚来能源与浙江交通集团下属浙江高速能源发展有限公司在杭州签署产业合作框架协议，并交付首座高速公路枢纽产业合作换电站。IT之家从新闻稿获悉，根据合作框架协议，双方将在浙江省范围内，围绕充换电场站、电力资源、虚拟电厂及品牌合作等多方面进行深化合作，并逐步扩大辐射整个华东地区，助力提升区域新能源车辆补能服务能力，助力绿色出行和低碳城市建设。据悉，蔚来能源与浙江交通集团合作，截至目前在浙江省高速服务区累计建成换电站 114 座，平均每 100 公里高速公路就有一座，实现了浙江全省高速公路换电网络全覆盖。本次产业合作换电站位于国家 G25 长深高速与杭州市绕城高速枢纽，是杭州北向进出城和跨省交通的核心转换节点，覆盖巨大的车" data-title="蔚来能源与浙江高速签署产业合作框架协议，首座高速枢纽换电站完成交付" data-date="12-02 12:26" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 12:26</span>
          <span class="news-item-title">蔚来能源与浙江高速签署产业合作框架协议，首座高速枢纽换电站完成交付</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741251.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月2日电 美国伯克希尔-哈撒韦公司12月1日发布公告，宣布其荣誉主席、美国知名投资人沃伦·巴菲特当日逝世，享年96岁。" data-title="5美元到万亿商业帝国：“股神”的传奇一生" data-date="12-02 12:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:10</span>
          <span class="news-item-title">5美元到万亿商业帝国：“股神”的传奇一生</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/621.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 2 日消息，比亚迪股份有限公司今日发文，悼念美国伯克希尔 · 哈撒韦公司名誉董事长沃伦 · 巴菲特。沃伦 · 巴菲特先生逝世，我们深表哀悼。巴菲特先生是享誉全球的传奇投资家，也是价值投资理念的重要代表人物。他以卓越的投资智慧、长远的战略眼光和坚定的长期主义精神，深刻影响了全球资本市场与一代代企业经营者，其思想与智慧也将持续启迪后来者。2008 年，在查理 · 芒格先生的推荐下，巴菲特先生领导的伯克希尔 · 哈撒韦公司选择投资比亚迪。在新能源汽车产业尚处于发展早期的阶段，这份来自国际顶级投资者的信任，成为比亚迪发展历程中值得铭记的重要时刻，也给予了我们坚守技术创新、深耕产业发展的信心与动力。长久以来，这份信任与同行，我们始终珍视。巴菲特先生的投资智慧、远见卓识与长期主义精神" data-title="比亚迪发文悼念巴菲特：2008 年选择投资比亚迪，给予了坚守技术创新、深耕产业发展的信心与动力" data-date="12-02 12:05" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 12:05</span>
          <span class="news-item-title">比亚迪发文悼念巴菲特：2008 年选择投资比亚迪，给予了坚守技术创新、深耕产业发展的信心与动力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741248.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月2日电 美国知名投资人沃伦·巴菲特逝世后，《华尔街日报》报道了巴菲特当地时间 2025年11月10日发布的感恩节致股东信，这是他作为伯克希尔-哈撒韦公司首席执行官的最后一封致股东信。" data-title="巴菲特最后一封致股东信：活出配得上讣告的人生" data-date="12-02 12:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:03</span>
          <span class="news-item-title">巴菲特最后一封致股东信：活出配得上讣告的人生</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/584.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 2 日消息，当地时间 1 日，据美国 CNBC 报道，微软 11 月发生的一次持续近一天的 Outlook 服务中断，可能造成近 5 亿美元（IT之家注：现汇率约合 33.39 亿元人民币）的营收损失。当天的瑞银全球科技大会上，微软商业业务 CEO 贾德森 · 阿尔托夫向瑞银分析师卡尔 · 基尔斯特德透露，此次故障预计会拖累 Microsoft 365 商业云业务的营收同比增速 1 至 2 个百分点。即便按照这一范围的最低值计算，营收影响也超过 2 亿美元（现汇率约合 13.35 亿元人民币），尚未计入汇率因素。微软股价当天下跌 2%，在道琼斯工业平均指数成分股中表现最差。今年 10 月，微软曾预计，Microsoft 365 商业云业务当季营收按固定汇率计算将增长 19" data-title="微软上月 Outlook 服务持续中断近一天，或造成近 5 亿美元营收损失" data-date="12-02 11:53" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 11:53</span>
          <span class="news-item-title">微软上月 Outlook 服务持续中断近一天，或造成近 5 亿美元营收损失</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/559.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 2 日消息，张雪机车创始人张雪上周末在社交媒体官宣，位于重庆两江新区的新工厂将于 12 月 5 日正式开工。该项目占地 186 亩，总投资 9 亿元，规划年产能 50 万台，预计 2028 年初建成投产。有网友留言：“张总，我可以来扫地吗？扫得贼干净啦！只要 2800 一月就行。”面对网友的求职调侃，张雪亲自下场回复：“保洁应该也有 4-5 千吧。”据重庆市发展改革委今年 10 月披露消息，重庆张雪机车年产 50 万辆摩托车建设项目已取得建设用地规划许可，前期工作加快推进，预计年内开工。该生产项目总用地 186.5 亩，规划建设涵盖整车制造及自研发动机在内的摩托车全链条生产体系，实现从核心零部件自主研发生产到整车总装测试的全流程覆盖。项目全面投产后，有望实现百亿级年产值，" data-title="张雪机车投资 9 亿元新工厂将开工：网友评论想去做保洁，张雪回应月薪应该有四五千" data-date="12-02 11:48" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 11:48</span>
          <span class="news-item-title">张雪机车投资 9 亿元新工厂将开工：网友评论想去做保洁，张雪回应月薪应该有四五千</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6ewvjy28d4ro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="这位被誉为“奥马哈圣贤”的美国慈善家敦促其他亿万富翁捐出他们的大部分财富。" data-title="股神巴菲特逝世：“世界上最伟大的投资者”承诺捐出自己的财富" data-date="12-02 11:34" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 11:34</span>
          <span class="news-item-title">股神巴菲特逝世：“世界上最伟大的投资者”承诺捐出自己的财富</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741203.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网吉林12月2日电 题：山乡仰星河：吉林乡村做热“星空经济”" data-title="（乡村行·看振兴）山乡仰星河：吉林乡村做热“星空经济”" data-date="12-02 11:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:21</span>
          <span class="news-item-title">（乡村行·看振兴）山乡仰星河：吉林乡村做热“星空经济”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741174.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月2日电 综合报道，美国知名投资人沃伦·巴菲特于当地时间12月1日去世，美国前总统比尔·克林顿和其妻子、前国务卿希拉里·克林顿发表声明表示悼念。" data-title="克林顿夫妇发文悼念巴菲特：会怀念他的智慧和幽默" data-date="12-02 10:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:59</span>
          <span class="news-item-title">克林顿夫妇发文悼念巴菲特：会怀念他的智慧和幽默</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741141.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月2日电 综合报道，美国知名投资人沃伦·巴菲特当地时间12月1日去世，美国微软公司创始人比尔·盖茨、美国苹果公司执行董事长蒂姆·库克和微软首席执行官萨蒂亚·纳德拉等商界领袖纷纷发文悼念。" data-title="比尔·盖茨、库克、纳德拉、所罗门等商界领袖悼念巴菲特" data-date="12-02 10:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:26</span>
          <span class="news-item-title">比尔·盖茨、库克、纳德拉、所罗门等商界领袖悼念巴菲特</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514369.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="李斌：蔚来在国内还有翻倍空间" data-title="蔚来盈利不再是新闻，但这季度投资长鑫多赚了8.4亿" data-date="12-02 10:10" data-source="量子位">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 10:10</span>
          <span class="news-item-title">蔚来盈利不再是新闻，但这季度投资长鑫多赚了8.4亿</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/business/warren-buffett-dead.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="One of the richest men in the world, Mr. Buffett was admired by Main Street and Wall Street alike for his financial acumen and practical investment philosophies." data-title="Warren Buffett, Billionaire Investor of Berkshire Hathaway, Dies at 96" data-date="12-02 09:04" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 09:04</span>
          <span class="news-item-title">Warren Buffett, Billionaire Investor of Berkshire Hathaway, Dies at 96</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/your-money/warren-buffett-investing-index-funds.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="Warren Buffett had a knack for buying stocks that outperformed market indexes. That doesn’t mean he wanted you to try to do the same thing." data-title="Warren Buffett Wanted Most People Investing in Index Funds" data-date="12-02 08:31" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 08:31</span>
          <span class="news-item-title">Warren Buffett Wanted Most People Investing in Index Funds</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1048405/bipartisan-infrastructure-bill-baaja-passes-energy-data-centers" target="_blank" rel="noopener" data-cat="caijing" data-summary="一项全面改革美国能源基础设施建设方式的法案刚刚获得众议院通过，预计唐纳德·特朗普总统将签署该法案，使其成为法律。《两党美国可负担性和就业法案》（BAAJA）旨在加快电力项目的推进。" data-title="Congress passed a giant infrastructure bill" data-date="12-02 06:59" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 06:59</span>
          <span class="news-item-title">Congress passed a giant infrastructure bill</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741047.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="近年来，随着提振消费、扩大内需等各项政策落地，餐饮、茶饮、住宿等终端消费行业持续回暖。与此同时，税务部门对终端消费领域的税收监管力度也在持续加大，多地接连曝光隐匿营业收入、虚列成本费用的典型涉税违法案件。" data-title="“不开票不用报税”“白条能抵成本”？别让这些“习惯性操作”变成偷税！" data-date="12-02 01:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:18</span>
          <span class="news-item-title">“不开票不用报税”“白条能抵成本”？别让这些“习惯性操作”变成偷税！</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-02 12:50（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
