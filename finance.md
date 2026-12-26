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
      <span class="ticker-price ticker-up">6.6845</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 05:59:59（非实时）</div>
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
      <span class="ticker-price ticker-up">¥785.35 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +3.72 (+0.48%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:30:00（非实时）</div>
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
      <span class="news-category-count">15 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/047/982.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 26 日消息，韩国总统李在明 12 月 26 日在 X 平台发帖，就政府全民 AI 服务 ModuAI 表态，称 AI 已是日常生活的必需生存工具，国家命脉不能完全依赖他国民营企业。帖文附有一段 SBS 字幕新闻视频。李在明表示，外国 AI 虽暂时免费，但随时可能被随意封锁、转为付费、使用费无限制地大幅上调；即便最坏情况下仍能无限制使用的主权 AI 是必需的，希望公众理解并配合。帖文称，欠缺的只是便利层面的问题；但若根本没有自主 AI，除依附之外将无法生存。IT之家此前报道，ModuAI（韩语名《모두의 AI》，英文称 AI for All）是韩国政府与民间合作提供的免费 AI 服务，12 月 15 日正式上线，由 SK 电讯、Kakao、KT 三家财团分别提供服务。用户" data-title="韩国总统李在明发文力推全民 AI：不能把命脉交给他国民营企业" data-date="12-26 22:00" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 22:00</span>
          <span class="news-item-title">韩国总统李在明发文力推全民 AI：不能把命脉交给他国民营企业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755411.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="日本政府25日在内阁会议上通过2027财年(2027年4月至2028年3月)预算案，其中防卫费超过13万亿日元(100日元约合4.13元人民币)，连续第15年创新高。日本防卫预算再创新高，日本各界反应如何？" data-title="日本舆论反对防卫预算增加 担忧影响经济民生" data-date="12-26 21:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:51</span>
          <span class="news-item-title">日本舆论反对防卫预算增加 担忧影响经济民生</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755408.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="12月21日，今年第2000亿件快件从杭州一家工厂发出，由顺丰承运，去往内蒙古。就在这几天，交通运输部、国家邮政局、中国物品编码中心接连公布三组数字：2026年全年交通固定资产投资预计3.4万亿元；快递年业务量首次突破2000亿件；消费品品种累计超过2.6亿款。通道、包裹、货架，连起来是一条流动的链子。链子有多长，数字里写着；那头有没有人，数字里没写。" data-title="好评中国丨数瞰新发展：三组数字读懂一个流动的中国" data-date="12-26 21:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:32</span>
          <span class="news-item-title">好评中国丨数瞰新发展：三组数字读懂一个流动的中国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755403.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="英国《经济学人》周刊网站11月18日刊登题为《全球舆论朝对中国有利的方向转变》的文章，作者是弗雷德·陈。主要内容如下：" data-title="英媒：全球舆论朝对中国有利方向转变" data-date="12-26 21:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:13</span>
          <span class="news-item-title">英媒：全球舆论朝对中国有利方向转变</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755381.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网昆明12月26日电 (时文枝)2026年7月11日7时59分，云南省曲靖市富源县老厂镇沈珠公路K14+100M(老厂镇新堡村委会上普鲁村路段)发生一起道路交通事故，造成6人死亡，两车不同程度受损，直接经济损失达662.09万元。日前，云南省曲靖市应急管理局公布《曲靖富源“7·11”较大道路交通事故调查报告》(以下简称报告)。" data-title="云南富源致6人死亡交通事故调查报告公布 两车分别超载与超员" data-date="12-26 21:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:03</span>
          <span class="news-item-title">云南富源致6人死亡交通事故调查报告公布 两车分别超载与超员</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1062338/deep-sea-mining-battery-minerals-tmc-trump-baaja-permit" target="_blank" rel="noopener" data-cat="caijing" data-summary="特朗普政府刚刚批准了一家公司的深海采矿计划，这是围绕此类活动应受哪些规则约束这一争议性议题的最新进展。民主党人士和其他国家的议员批评了特朗普政府。" data-title="One company says Congress just gave it a green light for deep" data-date="12-26 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-26 21:00</span>
          <span class="news-item-title">One company says Congress just gave it a green light for deep</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755366.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当前，新一轮科技革命和产业变革加速演进，前沿技术不断涌现，引领和支撑未来产业快速崛起，不断催生出未来产业发展的新领域新赛道。" data-title="习近平总书记关切事｜让未来产业拔节生长" data-date="12-26 20:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:35</span>
          <span class="news-item-title">习近平总书记关切事｜让未来产业拔节生长</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/898.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 26 日消息，12 月 26 日，在中南大学举办的科技创新与产业创新深度融合大会上，中国工程院院士、中南大学教授周宏灏（IT之家注读音：hào）向中南大学教育基金会捐赠 4469 万元，设立周宏灏教育发展基金项目，用于支持学校人才培养和科学研究事业。中南大学官网显示，周宏灏，男，汉族，1939 年 5 月出生，湖南长沙人。1962 年毕业于武汉医学院医疗系，1983 年赴香港大学医学院进修临床药理学，随后进入美国范德比尔特大学临床药理室担任高级研究员，1991 年回国创建我国第一所遗传药理研究所。1995 年 3 月任湖南医科大学副校长，2002 年 2 月任中南大学临床药理研究所所长。2005 年 12 月当选为中国工程院院士。作为我国遗传药理学、药物基因组学和个体化医" data-title="周宏灏院士向中南大学捐赠 4469 万元，支持学校人才培养和科学研究事业" data-date="12-26 15:38" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:38</span>
          <span class="news-item-title">周宏灏院士向中南大学捐赠 4469 万元，支持学校人才培养和科学研究事业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755220.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网沈阳12月26日电 (记者 赵桂华)让农业科研成果更快走向田间地头，沈阳再添科创转化新载体。12月26日，沈阳市沈河区农科硅谷孵化园开园暨入驻企业签约仪式在农科硅谷举行，校地战略合作、科创企业、服务平台集中签约，标志着农业科创成果转化新平台正式投入运营。" data-title="破解农业科创成果转化堵点 沈阳农科硅谷孵化园正式开园" data-date="12-26 14:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:40</span>
          <span class="news-item-title">破解农业科创成果转化堵点 沈阳农科硅谷孵化园正式开园</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755225.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网昆明12月26日电 (罗如玉)冬日，云南昆明石林台湾农民创业园(以下简称“石林台创园”)特色产业基地连片铺展，杏林大观园内康养旅居游客往来不绝。" data-title="当阿诗玛遇见阿里山 昆明石林台创园农文旅融合焕发新动能" data-date="12-26 14:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:39</span>
          <span class="news-item-title">当阿诗玛遇见阿里山 昆明石林台创园农文旅融合焕发新动能</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755213.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月26日电 综合日媒报道，近期，日本国内市场黄瓜价格飞涨，东京等地超市单根黄瓜售价普遍超过300日元(约合人民币12.4元)，部分超市甚至卖到400多日元(约合人民币16.5元)。" data-title="日本黄瓜价格飞涨创纪录，行业人士：40年来首见" data-date="12-26 14:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:13</span>
          <span class="news-item-title">日本黄瓜价格飞涨创纪录，行业人士：40年来首见</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755183.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="12月25日，日本政府在内阁会议上通过2027财年预算案，其中防卫费达到13.3891万亿日元，约合人民币5530亿元，连续第15年创新高，是去年同期公布的2026财年防卫预算的约1.5倍。" data-title="日本防卫预算连续第15年创新高 暴露“再军事化”野心" data-date="12-26 12:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:44</span>
          <span class="news-item-title">日本防卫预算连续第15年创新高 暴露“再军事化”野心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755176.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="单边主义和保护主义持续蔓延，地缘冲突外溢效应不断显现，主权债务高企和金融脆弱性相互交织……世界经济面临诸多挑战之际，国际社会迫切期待听到中国声音，看到中国方案。" data-title="新华述评｜为世界经济谋增长，中国方案如何作答" data-date="12-26 12:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:30</span>
          <span class="news-item-title">新华述评｜为世界经济谋增长，中国方案如何作答</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755177.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="最近，一些外媒炒作所谓“全球贸易失衡中国责任论”，声称中国出口多挤压了其他国家贸易空间，导致全球贸易失衡。事实究竟是什么？不妨从多个维度来厘清。" data-title="国际锐评丨所谓“贸易失衡”怪不到中国头上" data-date="12-26 12:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:30</span>
          <span class="news-item-title">国际锐评丨所谓“贸易失衡”怪不到中国头上</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/762.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 25 日消息，据路透社 11 月 25 日报道，日本千叶县印西市一座正在建设的数据中心引发周边居民反对。由于项目建筑高度约 52 米，距离附近住宅楼仅约 11 米，居民担心其影响居住环境，并已对项目审批机构 Japan ERI 提起诉讼，要求将其归类为工厂而非办公建筑（工厂不能在住宅区域内建设）。印西市因数据中心高度集中，被称为日本的“数据中心银座”。该市位于东京东北方向，距离东京约 32 公里，拥有数据中心所需的电力和光纤网络基础设施，近年来吸引了多家企业投资建设数据中心。此次引发争议的是英国 Colt Data Centre Services 建设的 Colt Tokyo Inzai 5 Data Centre。这是 Colt 在印西市建设的第五个数据中心，规划功率为" data-title="AI 数据中心扩张引发争议：日本印西市数据中心遭居民起诉，距离公寓楼仅 11 米" data-date="12-25 23:25" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 23:25</span>
          <span class="news-item-title">AI 数据中心扩张引发争议：日本印西市数据中心遭居民起诉，距离公寓楼仅 11 米</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-26 22:22（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
