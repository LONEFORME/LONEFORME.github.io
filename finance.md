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
      <span class="ticker-price ticker-down">3,618.69</span>
      <span class="ticker-change down">▼ -1.24%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-04 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,701.06</span>
      <span class="ticker-change down">▼ -3.03%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-04 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,354.09</span>
      <span class="ticker-change down">▼ -4.48%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-04 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,361.08</span>
      <span class="ticker-change down">▼ -1.60%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-04 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,469.14</span>
      <span class="ticker-change down">▼ -1.38%</span>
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
      <span class="ticker-price ticker-down">26,895.39</span>
      <span class="ticker-change down">▼ -2.59%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-05 06:30:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6650</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 06:00:00（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,794.92 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +61.65 (+1.65%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 05:55:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">¥806.00 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +24.27 (+3.10%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:29:34（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,272.52</span>
      <span class="ticker-change down">▼ -1.17%</span>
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
      <span class="ticker-price ticker-down">$90.78 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -2.16 (-2.33%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 06:58:17（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/037/497.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 5 日消息，据央视新闻从中国汽车战略与政策研究中心获悉，今年以来，我国氢燃料电池汽车在多层面取得实质性进展，产业走向规模化发展的新阶段。专家表示，今年以来，我国氢燃料电池汽车产业在政策上率先发力，从工业和信息化部等三部门联合启动新一轮氢能综合应用试点，遴选京津冀、大湾区等 5 个城市群后，到目前，全国已有 22 个省市将氢能列入 2026 年重点工作，产业推进的合力明显增强。IT之家获悉，截至 2026 年 11 月，我国氢燃料电池汽车累计纯氢运行里程达 8.9 亿公里，同比增长 27%，累计减少二氧化碳排放量超 6.4 万吨，较同期提高 68%。此外，在自主创新突破上，自主研发的燃料电池发动机功率已突破 400 千瓦，寿命可通过新国标 10000 小时耐久验证，质子交换" data-title="我国氢燃料电池汽车累计纯氢运行里程达 8.9 亿公里，同比增长 27%" data-date="12-05 17:31" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:31</span>
          <span class="news-item-title">我国氢燃料电池汽车累计纯氢运行里程达 8.9 亿公里，同比增长 27%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743286.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="央视网消息(新闻联播)：习近平总书记指出：“没有农业农村现代化，社会主义现代化就是不全面的。”" data-title="【勇毅前行开新局——2026年中国经济回望】田野蓄新能 阔步现代化" data-date="12-05 17:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:24</span>
          <span class="news-item-title">【勇毅前行开新局——2026年中国经济回望】田野蓄新能 阔步现代化</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743353.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网马尼拉12月5日电 菲律宾统计局公布的数据显示，受食品、石油及电子产品产量增长带动，菲律宾制造业10月产出增速加快，制造业产量指数(VoPI)同比增长10.3%，高于9月的9%。" data-title="菲律宾10月制造业产出增长加快 同比增长10.3%" data-date="12-05 17:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:13</span>
          <span class="news-item-title">菲律宾10月制造业产出增长加快 同比增长10.3%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743348.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网马尼拉12月5日电 菲律宾统计局4日公布的数据显示，受燃油和食品价格涨幅放缓等因素影响，菲律宾11月通胀率降至7.4%，低于10月的7.8%。不过，住房及水电等生活成本持续上涨，低收入家庭仍面临较大物价压力。" data-title="菲律宾11月通胀率回落至7.4% 燃油及食品价格涨幅放缓" data-date="12-05 17:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:12</span>
          <span class="news-item-title">菲律宾11月通胀率回落至7.4% 燃油及食品价格涨幅放缓</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743326.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网杭州12月5日电(张煜欢 胡莘菻)午后，在杭州一处企业园区的楼下，浙江省血液中心的爱心献血车准时停靠在老位置。体检征询、血液初筛、采血等各个区域很快布置妥当，挂着工牌的年轻人从各个楼宇陆续赶来。献血队伍中，有人刚结束一场会议，耳朵上还挂着耳机；有人拎着保温杯，和同事边走边约着一起献血。" data-title="爱心员工的“热血约定”：以“一臂之力”暖一城" data-date="12-05 16:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:16</span>
          <span class="news-item-title">爱心员工的“热血约定”：以“一臂之力”暖一城</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/eric-trump-perigon.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="特朗普总统的次子加入风险投资行业，与他的哥哥一道，引发了新的利益冲突问题。" data-title="Eric Trump’s New Venture Fund, Perigon, Promises Special Access to Deals" data-date="12-05 02:22" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 02:22</span>
          <span class="news-item-title">Eric Trump’s New Venture Fund, Perigon, Promises Special Access to Deals</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/313.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 4 日消息，美股科技股及半导体板块今日遭遇明显抛售。在英伟达因可能推迟提交季度 10-Q 文件的消息承压而开盘下跌 9% 后，AMD、博通、英特尔等芯片股也同步走低，一度跌超 8% 以上，费城半导体指数下跌 7.03%。IT之家注意到，英伟达股价当日大幅下跌后，博通、AMD、CoreWeave 等 AI 相关企业股价也出现下跌。美联社指出，投资者对人工智能领域巨额投入能否带来足够回报的担忧，进一步影响了相关股票表现。" data-title="美股科技股现抛售潮，英伟达、AMD、博通、英特尔等芯片股集体跌超 8%" data-date="12-04 23:59" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 23:59</span>
          <span class="news-item-title">美股科技股现抛售潮，英伟达、AMD、博通、英特尔等芯片股集体跌超 8%</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/312.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 4 日消息，英伟达美股股价 12 月 4 日大幅下跌，截至IT之家发稿跌幅超过 9%。大部分财经媒体认为，此次市场抛售与英伟达公司可能推迟向美国证券交易委员会（SEC）提交季度财务报告 10-Q 文件的消息有关。Semafor 记者 Rohan Goswami 今日在 X 上发文称，英伟达预计将推迟提交季度 10-Q 文件。路透社称，相关消息传出后，英伟达股价在盘前交易中跌幅超过 6%；公司当时尚未回应路透社的置评请求。英伟达此次需要提交的是截至 10 月 25 日的第三财季 10-Q 报告。公司已于 11 月 17 日公布该季度业绩。按美国证券监管要求，大型加速申报企业通常需要在财季结束后 40 天内提交季度报告，因此 12 月 4 日是此次报告的提交期限。英伟达 CE" data-title="英伟达美股跌超 9%，公司预计将推迟提交季度财报 10" data-date="12-04 23:54" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 23:54</span>
          <span class="news-item-title">英伟达美股跌超 9%，公司预计将推迟提交季度财报 10</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743122.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社伦敦12月4日电 (记者 欧阳开宇)经济合作与发展组织(OECD)4日发布最新经济展望报告，上调英国未来数年经济增长预期，指出英国经济韧性超预期，今明两年增速均将跑赢欧元区整体水平。" data-title="经合组织上调英国经济增长预期" data-date="12-04 23:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:49</span>
          <span class="news-item-title">经合组织上调英国经济增长预期</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743117.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社东京12月4日电 (记者 朱晨曦)日本经济产业大臣赤泽亮正4日表示，由于对外宣传和推广机构“酷日本”亏损严重，日本政府拟提前撤销该机构，时间预计在2028年前后。" data-title="日本外宣机构“酷日本”将被撤销" data-date="12-04 23:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:46</span>
          <span class="news-item-title">日本外宣机构“酷日本”将被撤销</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/amds-rebadged-steam-deck-chip-begins-to-appear-in-budget-chinese-laptops-processor-resurfaces-as-ryzen-5-7525u-cpu-for-the-budget-market" target="_blank" rel="noopener" data-cat="caijing" data-summary="由于持续的供应链问题，Valve在备货Steam Deck方面举步维艰，而AMD则重新推出了面向经济型笔记本电脑的APU——Ryzen 5 7525U。" data-title="AMD’s rebadged Steam Deck chip begins to appear in budget Chinese laptops" data-date="12-04 22:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 22:45</span>
          <span class="news-item-title">AMD’s rebadged Steam Deck chip begins to appear in budget Chinese laptops</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743115.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当地时间12月4日，联合国粮食及农业组织(粮农组织)发布的数据显示，受食糖和谷物价格回落影响，11月全球食品价格指数平均为132.0点，较10月修订值下降1.3%。这一指数仍比去年同期高5.4%，比2022年3月的历史峰值低17.6%。" data-title="联合国粮农组织：11月全球食品价格指数环比下降1.3%" data-date="12-04 22:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:43</span>
          <span class="news-item-title">联合国粮农组织：11月全球食品价格指数环比下降1.3%</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/291.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 4 日消息，当地时间 12 月 3 日，印度钢铁巨头 JSW 集团旗下 JSW Motors 在孟买发布了其首款自主品牌车型 Combat，并计划在 2027 年销售 10 万辆 Combat。JSW Combat 提供 JX5 和 JX7 两个版本，售价分别为 409.9 万卢比（IT之家注：现汇率约合 29.4 万元人民币）和 429.9 万卢比（现汇率约合 30.8 万元人民币）。据路透社报道，这辆插混 SUV 基于奇瑞捷途 T2 打造，显示出 JSW 在进入汽车市场初期仍高度依赖中国汽车产业链。其动力系统由 1.5T 涡轮增压汽油发动机、两台电动机和 18.4kWh 磷酸铁锂电池组成，综合输出功率约为 355 至 359 马力，综合续航里程超 1100 公里，纯电" data-title="印度钢铁巨头 JSW 下场造车，结果首款车型 Combat 从平台到零件全来自中国" data-date="12-04 22:27" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 22:27</span>
          <span class="news-item-title">印度钢铁巨头 JSW 下场造车，结果首款车型 Combat 从平台到零件全来自中国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743105.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网兰州12月4日电 (戴文昌)初冬时节，兰州经开区收费站寒风阵阵，一条崭新高速公路沿黄土塬起伏延展。4日，由中铁城投投资建设的G1816乌玛高速兰州中通道北环路连接线23.4公里路段建成通车仪式举行，项目累计通车里程达到41.7公里，新区南收费站至兰州北环路单程车程缩短约半小时。" data-title="黄土塬上“绣”通途 兰州中通道缘何先行通车" data-date="12-04 22:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:26</span>
          <span class="news-item-title">黄土塬上“绣”通途 兰州中通道缘何先行通车</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/enterprise-ssd-roadmaps-examined-245tb-drives-shipping-now-512tb-dated-for-2027-and-the-race-to-100-million-iops-rests-on-pcie-7-0" target="_blank" rel="noopener" data-cat="caijing" data-summary="从 NAND 制造商到 DapuStor、群联和 FADU，按日期列出大型企业级 SSD 路线图在容量和速度方面的表现。" data-title="Enterprise SSD roadmaps examined: who has dated 512TB drives and 100 million IOPS" data-date="12-04 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">Enterprise SSD roadmaps examined: who has dated 512TB drives and 100 million IOPS</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-05 17:54（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
