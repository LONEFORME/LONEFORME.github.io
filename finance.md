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
      <span class="ticker-price ticker-down">3,629.10</span>
      <span class="ticker-change down">▼ -0.65%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 15:43:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,684.36</span>
      <span class="ticker-change down">▼ -1.03%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,316.96</span>
      <span class="ticker-change down">▼ -0.96%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,347.97</span>
      <span class="ticker-change down">▼ -2.82%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-11 15:43:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,560.25</span>
      <span class="ticker-change up">▲ +0.31%</span>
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
      <span class="ticker-price ticker-up">26,312.85</span>
      <span class="ticker-change up">▲ +1.28%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-12 06:30:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6838</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 05:17:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,729.70 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +47.00 (+1.28%)</span>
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
      <span class="ticker-price ticker-up">¥799.60 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +10.10 (+1.28%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:28:48（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,227.41</span>
      <span class="ticker-change down">▼ -0.88%</span>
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
      <span class="ticker-price ticker-down">$84.43 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -5.75 (-6.37%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 06:59:49（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/041/252.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，据央视新闻 12 月 12 日报道，记者从中国石油获悉，由我国牵头制定的全球首个煤层气行业评价国际标准《煤层气可采性评价方法》正式发布，填补了煤层气可采性评价标准的空白。报道称，此次发布的标准按“富集 — 高产 — 效益”三个层级，从煤储层禀赋、开发工程条件两大维度设置 9 项量化指标，明确各参数的取值界限与算法，实现储层、潜力、效益一体化评价。据介绍，煤层气俗称煤矿瓦斯，主要成分为甲烷。过去，它是煤矿井下的安全隐患；如今，提前抽采出来，就是优质的清洁能源。中国石油华北油田勘探开发研究院高级专家刘忠表示，标准依托国家重大专项与煤层气先导试验基地，通过华北油田技术攻关，形成了覆盖多种煤阶的煤层气评价技术，并建成国内最大中浅层煤层气田，为煤层气标准制定提供了实践" data-title="我国牵头制定煤层气可采性评价国际标准发布，填补全球空白" data-date="12-13 22:28" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 22:28</span>
          <span class="news-item-title">我国牵头制定煤层气可采性评价国际标准发布，填补全球空白</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/248.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，12 月 9 日，成都九霄云行航空科技有限公司（以下简称“九霄云行”）在第十六届中国航展期间对外公布了其超音速及动力系统研制规划，明确“动力先行、先货后客”的发展路线，首架技术验证机计划 2027 年开展首飞。据介绍，今年 7 月，企业自主研制的九霄系列发动机完成 120 秒地面长时间点火试验，试验过程中发动机工作稳定，主要参数达到预期。地面长时点火是检验动力系统持续工作能力的基础环节，企业已经留存完整试验记录，相关性能指标仍有待后续飞行试验进一步验证。▲ 宣传视频截图，下同IT之家从官方介绍获悉，超音速动力研发技术壁垒较高，相比亚音速航空发动机，超音速动力需要覆盖起飞、加速、超音速巡航的宽速域工况，对运行稳定性提出更高要求。九霄云行公布的研制路线显示，企业" data-title="九霄云行公布超音速研制规划，首架技术验证机计划 2027 年首飞" data-date="12-13 21:39" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 21:39</span>
          <span class="news-item-title">九霄云行公布超音速研制规划，首架技术验证机计划 2027 年首飞</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748008.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月13日电 (记者 周昕)由中国外交部主办的第三期经济、社会及文化权利人才研修班学员13日参访北京市双智城市创新示范区运营中心。受访外方学员表示，中国通过科技创新保障民众安全便捷出行，相关经验可为其他国家提供有益借鉴。" data-title="科技赋能出行权利 外方学员体验北京无人驾驶" data-date="12-13 21:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:15</span>
          <span class="news-item-title">科技赋能出行权利 外方学员体验北京无人驾驶</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747997.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="【理响中国】推动经济持续向新向优向好发展" data-title="推动经济持续向新向优向好发展" data-date="12-13 21:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:14</span>
          <span class="news-item-title">推动经济持续向新向优向好发展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748009.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="近日，美国经济学家、马萨诸塞大学阿默斯特分校荣休教授理查德·沃尔夫在接受美国知名社交媒体博主、地缘政治分析师赛勒斯·詹森采访时表示，中国取得的成就前所未有。对于全球南方国家而言，中国的发展道路具有借鉴意义。" data-title="美国经济学家：中国取得的成就前所未有" data-date="12-13 21:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:10</span>
          <span class="news-item-title">美国经济学家：中国取得的成就前所未有</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747948.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网兰州12月13日电 (记者 冯志军 高莹)黄河湿地成为候鸟栖息地，大天鹅、黑鹳等珍稀鸟类的监测频次逐年提升；发展软儿梨、白凤桃、核桃等特色林果和林下经济，带动生态旅游；推进林业碳票、国际核证碳汇项目，生态价值转化取得突破……地处黄土高原、黄河之滨的兰州，近年立足半干旱气候禀赋，深耕黄河上游生态保护修复。" data-title="干旱城市如何变绿？兰州探索从“增量”向“提质”转型" data-date="12-13 20:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:14</span>
          <span class="news-item-title">干旱城市如何变绿？兰州探索从“增量”向“提质”转型</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmz6q44729exo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="随着中国经济增长放缓，对大学毕业生来说，学历能带来更好生活的信念正逐渐瓦解。" data-title="投了500份求职申请仍没回音：中国顶尖大学优异生的求职之战" data-date="12-13 18:23" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 18:23</span>
          <span class="news-item-title">投了500份求职申请仍没回音：中国顶尖大学优异生的求职之战</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/118.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，据 《EVE Online》官网于 12 月 11 日发布的安全公告，12 月 5 日有第三方从开发商的一个网站取得了登录服务的内部凭据，并用它批量拉取账号信息，开发商 12 月 9 日才发现，当天封堵漏洞并更换凭据。用户的密码和付款信息未涉及其中，官方也称没有发现账号被登录，也没看到角色、资产或 ISK （EVE Online 里的游戏货币，全称 InterStellar Kredits）被人动过，但大多数账户的电子邮件地址、账户用户名与角色名，以及 2019 年 6 月前创建的某些账户的全名与出生日期都被抓取。第三方拿到数据后，可以建立角色、角色所属的账户、电子邮件地址甚至是用户的真实姓名之间的关联，这些信息可能会被利用来进行网络钓鱼，以尝试进入用户的账" data-title="《EVE Online》游戏承认凭据外泄：账号没被盗，但玩家个人信息可能会被用于钓鱼" data-date="12-13 11:41" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:41</span>
          <span class="news-item-title">《EVE Online》游戏承认凭据外泄：账号没被盗，但玩家个人信息可能会被用于钓鱼</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/117.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，嵌入式与边缘计算企业凌华科技 (ADLINK) 近日在其官网上线了工业级 Q970 商用主板 AmITX-NVL-WV 的早期页面。这一产品支持 &quot;Nova Lake S&quot; 处理器。▲ 原图即模糊AmITX-NVL-WV 采用标准 Mini-ITX 板型，提供 2 个 DDR5-8000 CSO-DIMM 内存插槽，具备 1 条 PCIe Gen5 ×16、1 个 M.2 2280 (PCIe Gen5 ×4)，另可通过 50-Pin FPC 排线扩展 2 个凌华弹性扩充模块 (AFM)。其配备 M.2 无线网卡和蜂窝模块位；设有 2 个 SATA III 接口；提供 1 个 USB-C 10Gbps（支持 DisplayPort 2.1 Alt）、HDMI" data-title="凌华上线 Q970 主板 AmITX-NVL-WV，支持 &quot;Nova Lake S&quot; 处理器" data-date="12-13 11:38" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:38</span>
          <span class="news-item-title">凌华上线 Q970 主板 AmITX-NVL-WV，支持 "Nova Lake S" 处理器</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/115.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，根据经济合作与发展组织（OECD）当地时间周五发布的迄今为止地域覆盖最广泛的同类调查报告，目前全球仅有极少数人口每天在工作时使用生成式 AI，且主要集中在发达经济体。据IT之家了解，OECD 联合谷歌和民意调查公司 Ipsos，对 62 个国家的逾 7 万名受访者进行了调查。这些国家占全球总人口的四分之三，贡献了全球 90% 以上的经济产出。调查发现，仅有 6% 的成年人每天在工作中使用 AI，而在所有使用 AI 的人中，只有五分之一的人用它来完成自己认为最重要的工作任务。这些结果表明，尽管投入开发新 AI 模型的巨额资金已经改变了全球贸易和金融市场，但尚未对人们的工作方式产生同等程度的影响。OECD 估计，目前的普及率可能会使年度生产率增长提高 0.2 到" data-title="OECD 报告：全球仅 6% 成年人每天在工作中使用生成式 AI" data-date="12-13 11:33" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:33</span>
          <span class="news-item-title">OECD 报告：全球仅 6% 成年人每天在工作中使用生成式 AI</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqevrm89mlyro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="中国国家主席习近平周日（12月13日）上午乘专机离开北京，赴美国迈阿密出席二十国集团（G20）领导人第二十一次峰会。这是习近平今年第二次访美，也是中美元首今年的第四次会晤。" data-title="习近平赴美出席G20峰会：接机规格、贸易、AI、能源等四大看点" data-date="12-13 11:08" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 11:08</span>
          <span class="news-item-title">习近平赴美出席G20峰会：接机规格、贸易、AI、能源等四大看点</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/062.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，Rockstar Games 于 11 月 19 日正式推出《GTA 6》，游戏登陆 PS5 和 XBOX Series X｜S 平台，发售后迅速吸引数百万玩家，创下相当亮眼的首发成绩。考虑到该作的超高人气，以及其作为年度重磅游戏的市场地位，外界原本预计短期内很难看到相关折扣。不过，游戏发售仅数周后，便已开始降价促销。综合外媒 NotebookCheck 报道，美国电商平台 Woot 目前针对 PS5 版《GTA 6》标准版推出 13% 折扣活动，优惠后售价为 69.99 美元（IT之家注：现汇率约合 468.4 元人民币），作为参考，游戏原价为 79.99 美元（现汇率约合 535.3 元人民币），折后约省 10 美元（现汇率约合 66.9 元人民币）。需" data-title="部分经销商开始打折销售《GTA6》兑换码，游戏标准版价格从 79.99 美元降至 69.99 美元" data-date="12-13 07:05" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:05</span>
          <span class="news-item-title">部分经销商开始打折销售《GTA6》兑换码，游戏标准版价格从 79.99 美元降至 69.99 美元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/057.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 13 日消息，宝马 M4 CSL 已经不再保持纽博格林北环赛道（Nordschleife）的中型车圈速纪录了。梅赛德斯-AMG CLE 646 跑出了 7:14.616 的成绩，比 M4 CSL 此前保持了三年多的 7:18.137 基准成绩快了 3.521 秒。奔驰其实在 7 月 28 日就跑出了这个成绩，但直到本周才对外公布。虽然 M4 CSL 依然是纽北最快的量产宝马，但现在的级别纪录已经属于这款仅限量生产 30 台的车型。IT之家注意到，这两款车都是后驱轿跑，但除此之外，它们在工程思路上截然不同。CLE 646 搭载一台 4.0 升双涡轮增压 V8 发动机，额定功率 646 匹马力（PS），换算下来是 637 匹马力（hp，475 kW）。而 M4 CSL 的 3" data-title="超越宝马 M4 CSL，梅赛德斯‑AMG CLE 646 刷新纽北中型车圈速纪录" data-date="12-13 06:47" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 06:47</span>
          <span class="news-item-title">超越宝马 M4 CSL，梅赛德斯‑AMG CLE 646 刷新纽北中型车圈速纪录</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747651.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当地时间12月12日，中国驻塞尔维亚大使馆发布安全提醒。当天凌晨，贝尔格莱德郊区奥布雷诺瓦茨区一家军工厂发生爆炸，附近两家中资企业受到波及，20余名中方员工不同程度受伤，均无生命危险。塞消防、警察、医务人员赴现场救援，火势已得到控制，善后工作正平稳有序进行。塞内务部发布紧急安全警报，封锁附近道路交通，提醒居民采取相应防范措施。" data-title="我驻塞尔维亚大使馆：20余名受伤中方人员均无生命危险" data-date="12-13 06:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 06:08</span>
          <span class="news-item-title">我驻塞尔维亚大使馆：20余名受伤中方人员均无生命危险</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747645.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="11日，日本首相高市早苗针对“安保三文件”修订等事宜召开记者会。高市早苗表示，拟将2027财年起5年的防卫费总额定为约66.3万亿日元(约合2.75万亿元人民币)，这一数字较现行计划的43万亿日元大幅增加。" data-title="总台记者观察丨日本拟大幅增加防卫费遭舆论批评" data-date="12-12 23:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 23:44</span>
          <span class="news-item-title">总台记者观察丨日本拟大幅增加防卫费遭舆论批评</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-13 23:08（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
