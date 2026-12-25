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
      <span class="ticker-price ticker-down">3,557.74</span>
      <span class="ticker-change down">▼ -0.73%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-25 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,310.05</span>
      <span class="ticker-change down">▼ -1.60%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-25 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,189.33</span>
      <span class="ticker-change down">▼ -2.18%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-25 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,234.62</span>
      <span class="ticker-change down">▼ -2.25%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-25 15:35:39（非实时）</div>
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
    <div class="ticker-quote-time">🕒 快照 2026-12-25 06:00:30（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6842</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 23:01:01（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,636.76 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +12.55 (+0.35%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:45:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥781.24 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -0.39 (-0.05%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 23:01:00（非实时）</div>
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
      <span class="ticker-price ticker-down">$87.91 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -0.54 (-0.61%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 03:00:00（非实时）</div>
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
      <span class="news-category-count">14 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/teamgroup-t-force-delta-rgb-ddr5-6400-c32-2x16gb-review" target="_blank" rel="noopener" data-cat="caijing" data-summary="The T-Force Delta RGB DDR5-6400 C32 is a new memory kit that hit the market. Can it outperform the existing competition?" data-title="TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB review: The RGB diffuser is not the only bright spot" data-date="12-25 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 23:00</span>
          <span class="news-item-title">TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB review: The RGB diffuser is not the only bright spot</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755094.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="国际在线专稿：2026年，中国经济稳健前行，动能向新、结构向优的态势更趋明显，实现“十五五”良好开局。岁末，翻阅海外媒体的报道不难发现，从新一年的旅行计划到跨国企业未来数年的发展布局，国际舆论场上关于民生、经济、文旅的篇章，章章都有中国的身影。透过“外媒关键词”展望2027，中国经济增长的新动能从何而来？又将为世界带来哪些崭新机遇？" data-title="从旅行计划到合作清单 外媒关键词里的2027：中国经济向新向优 世界共享发展机遇" data-date="12-25 22:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:48</span>
          <span class="news-item-title">从旅行计划到合作清单 外媒关键词里的2027：中国经济向新向优 世界共享发展机遇</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/746.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 25 日消息，据共同社今日获悉，日产汽车为制定将于明年 2 月公布的经营计划，已向本田和丰田汽车寻求注资。报道称日产正处于重组过程中，财务余力有限，缺乏用于增长型投资的资金。据悉，本田正在考虑购入日产数个百分点的股份。不过，对于重启去年宣告破裂的经营合并谈判，双方均持否定态度。丰田则对资本合作本身持谨慎态度。日产将截至 2026 年度排除关税影响后的汽车业务实现营业盈利列为目标，并推进了工厂关闭及人员削减等结构改革。但是，在中国市场表现低迷的背景下，销量增长乏力，能否达成计划仍存悬念。本田已提出向日产注资的方案。目前的构想是：日产对本田与杰士汤浅（GS Yuasa）合资建设的电动汽车电池工厂进行投资，并以此换取电池供应；作为交换，本田将购入日产的股份。至于与丰田的谈判，则" data-title="日产汽车被曝寻求注资：本田考虑持股数个百分点，丰田态度谨慎" data-date="12-25 22:04" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:04</span>
          <span class="news-item-title">日产汽车被曝寻求注资：本田考虑持股数个百分点，丰田态度谨慎</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755030.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社阿斯塔纳12月25日电 塔什干消息：乌兹别克斯坦总统米尔济约耶夫25日在塔什干发表2026年度国情咨文。他在咨文中提出，该国将推行新工业政策，推动进口替代和出口结构调整，加快产业转型。" data-title="乌兹别克斯坦将推行新工业政策 加快产业转型" data-date="12-25 21:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:23</span>
          <span class="news-item-title">乌兹别克斯坦将推行新工业政策 加快产业转型</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755052.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月25日电 当地时间12月24日，美国企业家马斯克在社交媒体平台转发一名网友关于日本人口变化的贴文，并评论称日本“正在走向衰亡”。" data-title="马斯克警告日本“正在走向衰亡”！出生人数十年锐减三成，日本社会承压加剧" data-date="12-25 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:18</span>
          <span class="news-item-title">马斯克警告日本“正在走向衰亡”！出生人数十年锐减三成，日本社会承压加剧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755006.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月25日电 12月25日，美国企业家马斯克在社交媒体平台转发一则网友帖文并评论称，“到2027年，数字超级智能将在几乎所有领域超越人类(甚至可能超越所有人类)。”" data-title="马斯克预测：2027年AI将几乎全方面超越人类" data-date="12-25 20:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 20:21</span>
          <span class="news-item-title">马斯克预测：2027年AI将几乎全方面超越人类</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/551.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 25 日消息，美国证券交易委员会（SEC）文件显示，小鹏汽车副董事长兼联席总裁顾宏地于 12 月 21 日在港股市场出售了 200 万股小鹏汽车 A 类普通股，套现约 7,930 万港元（IT之家注：现汇率约合 6,767.3 万元人民币）。小鹏集团副总裁于涛（微博昵称 @托马斯电火车）今日在微博上就此事进行回应，他表示，此次高管减持 200 万股港股，所得资金用于其个人参与小鹏机器人业务相关股份认购。正常的财务安排，相关认购事项此前已经公开披露过，很容易查询。据IT之家此前报道，小鹏目前正推进机器人的岗位能力建设与量产准备。按照规划，预计 2027 年 1 月小鹏高阶通用人形机器人将进入硬件量产阶段，第一季度将率先以导购身份进入部分小鹏门店实习，目标于第二季度正式对外发" data-title="小鹏集团副总裁于涛回应“高管减持 200 万股港股”：所得资金用于其个人参与小鹏机器人业务相关股份认购" data-date="12-25 15:59" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:59</span>
          <span class="news-item-title">小鹏集团副总裁于涛回应“高管减持 200 万股港股”：所得资金用于其个人参与小鹏机器人业务相关股份认购</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754758.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网贵阳12月25日电 (记者 张伟)贵州省高级人民法院25日举行新闻发布会，对外发布7个涉民生执行案例涉及追索劳动报酬、赡养费、工伤赔偿、民间借贷等类型；发布了6个涉中小企业执行案例，涵盖工程分包、劳务纠纷、货物买卖、农村产业等领域。发布案例集中展现了贵州法院充分发挥执行职能，依法平等保护各类市场主体，努力打造公平透明、可预期的法治化营商环境的生动实践。" data-title="2026年度“贵在执行”系列专项行动：已执结5万元以下小标的涉民生案件16.97万件" data-date="12-25 15:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:56</span>
          <span class="news-item-title">2026年度“贵在执行”系列专项行动：已执结5万元以下小标的涉民生案件16.97万件</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/518.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 25 日消息，美国能源部橡树岭国家实验室（ORNL）与汽车零部件供应商博格华纳合作，研发出一套无稀土永磁体、无电刷的电动机无线励磁系统。该技术通过非接触式方式向旋转中的转子传输电能，无需传统电刷和滑环，旨在降低电动机对稀土材料的依赖，同时减少机械部件磨损带来的维护需求。据 ORNL 介绍，当前大量电动机采用稀土永磁体，其中钕、镝等材料面临价格波动、供应受限和供应链风险。研究团队希望开发一种不依赖稀土永磁体，同时能够满足高性能应用需求的电动机方案。传统绕线转子同步电机（WRSM）不需要永磁体，而是通过转子绕组通电产生磁场。不过，这类电机通常依靠电刷和滑环向旋转转子传输励磁电流。随着转速提高，电刷和滑环容易出现磨损，需要定期维护。ORNL 与博格华纳研发的新方案采用旋转变压器" data-title="美国 ORNL 研发无磁体无电刷电机：采用无线励磁技术，旨在减少对稀土材料的依赖" data-date="12-25 15:47" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:47</span>
          <span class="news-item-title">美国 ORNL 研发无磁体无电刷电机：采用无线励磁技术，旨在减少对稀土材料的依赖</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519467.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="脏数据清洗、网页开发一句话搞定" data-title="谁也没想到，最懂中国企业安全的数字员工，竟被中国联通搞出来了" data-date="12-25 15:24" data-source="量子位">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 15:24</span>
          <span class="news-item-title">谁也没想到，最懂中国企业安全的数字员工，竟被中国联通搞出来了</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq7774vzdzj7o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="中国加强追查富豪离岸信托税款，背后动因及资产外流影响引关注。" data-title="中国追查富豪离岸信托：钱转到海外，还安全吗？" data-date="12-25 15:16" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-25 15:16</span>
          <span class="news-item-title">中国追查富豪离岸信托：钱转到海外，还安全吗？</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/120-year-old-xeroxs-shares-rocket-110-percent-as-printed-documents-expected-to-protect-against-ai-powered-cyberattacks-investors-turn-to-offline-paper-and-kodaks-500-year-microfilm-as-digital-security-hedges" target="_blank" rel="noopener" data-cat="caijing" data-summary="投资者押注纸质文件可以保护公司免受网络攻击导致的数据丢失。" data-title="120-year-old Xerox&#39;s shares rocket 110% as printed documents expected to protect against AI-powered cyberattacks" data-date="12-24 23:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 23:50</span>
          <span class="news-item-title">120-year-old Xerox's shares rocket 110% as printed documents expected to protect against AI-powered cyberattacks</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1062381/aqara-thermostat-hub-w200-lego-plum-blossom-deal-sale" target="_blank" rel="noopener" data-cat="caijing" data-summary="如果您的取暖费用今冬已经开始攀升，智能恒温器是一种在不牺牲舒适度的前提下，可能控制能源成本的方法。Aqara 的恒温器集线器 W200 是一款功能特别丰富的选择，现在起至……结束" data-title="Aqara’s feature-rich smart thermostat is 25 percent off for today only" data-date="12-24 23:30" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 23:30</span>
          <span class="news-item-title">Aqara’s feature-rich smart thermostat is 25 percent off for today only</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754463.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="编者按：南渡江、万泉河、昌化江三大母亲河从热带雨林源头奔涌而出，构筑起海南岛发展的天然骨架。时值“十五五”开局之年，海南自由贸易港全岛封关运作满一年，央广网大型融媒体行进式纪实专题《顺着大河流向海》如约启程。专题秉持“同饮一江水，共赴一片海”的理念，紧扣海南“三极一带一区”开放发展格局，走访沿线12个市县，深入山林村寨、河畔城乡与开放前沿，记录雨林保护、流域治水实践，解码生态价值转化、乡村振兴、产业转型样本，循着江河脉络讲述人与自然和谐共生的故事。" data-title="顺着大河流向海｜江河尽处是潮头" data-date="12-24 23:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:20</span>
          <span class="news-item-title">顺着大河流向海｜江河尽处是潮头</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-25 23:00（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
