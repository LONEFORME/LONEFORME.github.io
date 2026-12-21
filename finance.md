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
      <span class="ticker-price ticker-up">3,624.26</span>
      <span class="ticker-change up">▲ +0.12%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-21 15:43:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,833.03</span>
      <span class="ticker-change up">▲ +1.03%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-21 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,365.32</span>
      <span class="ticker-change up">▲ +1.15%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-21 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,329.98</span>
      <span class="ticker-change down">▼ -1.04%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-21 15:43:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,642.78</span>
      <span class="ticker-change up">▲ +2.53%</span>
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
      <span class="ticker-price ticker-down">27,774.21</span>
      <span class="ticker-change down">▼ -0.19%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-21 22:54:58（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.7083</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:54:52（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,626.13 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -31.89 (-0.87%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:54:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥783.80 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -5.36 (-0.68%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:54:49（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,214.80</span>
      <span class="ticker-change up">▲ +0.95%</span>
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
      <span class="ticker-price ticker-up">$88.56 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +0.76 (+0.87%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:55:04（非实时）</div>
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
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752376.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月21日电 据应急管理部微信公众号消息，为进一步推动各地区、有关部门、企业单位和社会公众深刻认识化工非法生产的严重危害性和“打非”工作的严峻复杂性，举一反三提升社会安全意识，保持严查严治高压态势，认真做好岁末年初安全生产工作，切实保护人民群众生命安全，应急管理部近日公布3起化工非法生产典型案例。" data-title="应急管理部公布2026年第四批化工非法生产典型案例" data-date="12-21 15:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:49</span>
          <span class="news-item-title">应急管理部公布2026年第四批化工非法生产典型案例</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752365.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="央视网消息(新闻联播)：习近平总书记指出，要把海南自由贸易港打造成为引领我国新时代对外开放的重要门户。锚定这个目标，海南自由贸易港科学有序推进全岛封关运作，让政策红利持续释放，高水平对外开放迈出坚实步伐。" data-title="【新思想引领新征程】高标准建设海南自由贸易港 加快推进高水平开放" data-date="12-21 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:47</span>
          <span class="news-item-title">【新思想引领新征程】高标准建设海南自由贸易港 加快推进高水平开放</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752360.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="10年前，杭州G20峰会，习近平主席期待二十国集团勇做世界经济的弄潮儿。10年后，迈阿密G20峰会，习近平主席把脉世界经济，促进大国互动，共商全球治理，共谋发展合作，提出了一系列新的中国倡议、中国主张，充分彰显了以人类前途为怀、以人民福祉为念的世界级领袖担当。一个勇立时代潮头的中国，将同各方一道，扬帆驶向世界经济共同繁荣发展的壮阔航程。" data-title="微视频｜勇立潮头共扬帆" data-date="12-21 15:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:46</span>
          <span class="news-item-title">微视频｜勇立潮头共扬帆</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/075.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 21 日消息，据外媒 Not a Tesla App 当地时间 12 月 20 日报道，特斯拉正在推送 4.64.0 版手机应用，新增对 Cybercab 的支持，包括车辆 3D 模型以及一整套面向私人车主的控制功能。这意味着，首批 Cybercab 正式交付后，私人车主可以直接通过特斯拉主应用管理车辆，无需使用专门的 Robotaxi 应用。今年 11 月，特斯拉以邀请制的方式向个人消费者开放 Cybercab 订购，售价为 29,990 美元（IT之家注：现汇率约合 20.1 万元人民币），预计于今年 12 月开始交付。按照这一时间表，留给特斯拉交付首辆私人 Cybercab 的时间已不足两周。“反向召唤”功能终于来了尽管特斯拉并未将这项功能命名为“Banish”（反" data-title="特斯拉 App 新增 Cybercab 支持，车主下车后可让车辆自行找车位、充电后开回家" data-date="12-21 15:19" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:19</span>
          <span class="news-item-title">特斯拉 App 新增 Cybercab 支持，车主下车后可让车辆自行找车位、充电后开回家</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/063.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 21 日消息，Khadas 今日启动 Mind Pro 迷你主机高配预售。其包含英特尔酷睿 Ultra X9 处理器 388H、96GB LPDDR5X-9600 内存、2TB M.2 PCIe Gen4 SSD 存储，预售价 28,499 元。作为参考，该配置在本月初的海外预售价为 3,799 美元（IT之家注：现汇率约合 25,485 元人民币）；Mind Pro 的英特尔酷睿 Ultra X7 处理器 358H + 64GB LPDDR5X-8533 + 2TB 配置国行当前标价 19,999 元。Khadas Mind Pro 迷你主机三维 146×105×28 (mm)，质量 562g，内置 7.98Wh 电池，支持 65W 性能释放。其配备 PCIe Gen5" data-title="Khadas Mind Pro 迷你主机 388H + 96GB 版国行预售，到手价 28499 元" data-date="12-21 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:16</span>
          <span class="news-item-title">Khadas Mind Pro 迷你主机 388H + 96GB 版国行预售，到手价 28499 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752335.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网台州12月21日电(周健)冬日东海，寒风凛冽。浙江台州近海之上，“垦荒一号”养殖平台人影忙碌。曾经，这片海域野生大黄鱼近乎绝迹；而今，管护人员耕海牧渔，一尾尾金黄的大黄鱼，游出一条蓬勃的金色产业链。" data-title="东海之滨七十载，垦荒精神如何滋养一座城？" data-date="12-21 14:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 14:30</span>
          <span class="news-item-title">东海之滨七十载，垦荒精神如何滋养一座城？</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/838.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 20 日消息，工信部 12 月 16 日公布减免车辆购置税的新能源汽车车型目录（第三十八批），其中出现了新款小米 SU7 Ultra 的身影。目录显示该车型搭载了 93.7kWh 电池包，纯电续航申报了 475km、506km、530km、555km、616km、630km 多个版本，整车整备质量 2380kg 或 2375kg。在此之前，该车已经出现在工信部发布第 414 批《道路机动车辆生产企业及产品公告》新产品公示。车长区间为 5086mm - 5315mm，车宽为 1970mm 或 2014mm，车高为 1465mm 或 1509mm，轴距固定为 3000mm。IT之家注意到，该车采用三电机四驱布局，前电机峰值功率 288kW，左右后电机峰值功率均为 425kW，" data-title="新款小米 SU7 Ultra 动力信息曝光：最大续航 630km，综合功率 1138kW" data-date="12-20 23:02" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 23:02</span>
          <span class="news-item-title">新款小米 SU7 Ultra 动力信息曝光：最大续航 630km，综合功率 1138kW</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/837.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 20 日消息，Firesprite 工作室本周（12 月 17 日）宣布，惊悚游戏《直到黎明 2》已经开发完成，进入压盘阶段。IT之家了解到，《直到黎明 2》将于 2027 年 1 月 28 日发售，独占 PS5 平台，港服 PS Store 商店预售价 278 港元（IT之家注：现汇率约合 238.2 元人民币）起。本作是 2015 年经典游戏《直到黎明》的续作，主打独立故事线，带来全新角色阵容，呈现充满悬疑、情感的现代恐怖体验。剧情方面，本作将以名为 Dead True 的灵异探险团队展开。他们前往神秘的昭岛探索超自然事件。岛屿表面看似风景优美，却隐藏着延续数百年的黑暗秘密和危险存在。此外，本作采用多角色叙事手法，玩家将在游戏中扮演 Dead True 团队的不同成员" data-title="PS5 独占惊悚游戏《直到黎明 2》开发完成进厂压盘，2027 年 1 月 28 日发售" data-date="12-20 22:57" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 22:57</span>
          <span class="news-item-title">PS5 独占惊悚游戏《直到黎明 2》开发完成进厂压盘，2027 年 1 月 28 日发售</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752106.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="总台《财经调查》栏目接到群众反映，在个别地区的二手农机市场，一些不法商家通过借户申领、虚购报补、违规倒卖等行为，套取国家的惠农补贴资金。" data-title="30万元拖拉机只卖19.8万元 跨省倒卖套取惠农补贴被曝光" data-date="12-20 20:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:45</span>
          <span class="news-item-title">30万元拖拉机只卖19.8万元 跨省倒卖套取惠农补贴被曝光</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752099.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="【本期导读】" data-title="【讲习所·中国与世界】习近平：推动经济持续向新向优向好发展" data-date="12-20 20:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:34</span>
          <span class="news-item-title">【讲习所·中国与世界】习近平：推动经济持续向新向优向好发展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752094.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="丨热解读丨“二十国集团成员都是国际和地区重要力量，应该展现应有担当，为世界经济谋增长，为全球治理谋动力，为各国人民谋福祉。”" data-title="热解读 | G20谋发展：中国方案回应全球南方共同关切" data-date="12-20 20:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:32</span>
          <span class="news-item-title">热解读 | G20谋发展：中国方案回应全球南方共同关切</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752092.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="12月13日至16日，习近平主席应邀赴美国迈阿密出席二十国集团领导人第二十一次峰会。其间，习近平主席密集出席一系列重要多双边活动，把脉世界经济，促进大国互动，共商全球治理，共谋发展合作，充分彰显以人类前途为怀、以人民福祉为念的世界级领袖担当。" data-title="近镜头｜共商全球治理 共谋发展合作" data-date="12-20 20:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:29</span>
          <span class="news-item-title">近镜头｜共商全球治理 共谋发展合作</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752057.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="近日，按照工业和信息化部6G创新发展部省协同试点工作要求，电信运营商、电信设备商联合生产制造企业在湖北武汉启动6G工业场景技术试验，探索新一代通信网在工业领域的应用方向。" data-title="6G工业场景技术试验在湖北武汉启动" data-date="12-20 18:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 18:56</span>
          <span class="news-item-title">6G工业场景技术试验在湖北武汉启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752009.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社金边12月20日电 (张安琪 杨强)“我们想把更多产品推向世界，单靠大米做不到这一点，所以才有了米饼、三角脆等健康零食。”柬埔寨IBIS大米公司首席运营官布赖恩·莫里森在第19届柬埔寨贸易博览会上对记者说。" data-title="“柬埔寨制造”出海谋求新身价" data-date="12-20 17:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 17:27</span>
          <span class="news-item-title">“柬埔寨制造”出海谋求新身价</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6pw4wwpz2e1o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="美国商务部周五（12月18日）宣布，在其出口管制清单上新增47个企业及个人，多个台湾实体罕见入列。" data-title="美国扩大出口管制清单  台湾实体罕见入列" data-date="12-20 16:14" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 16:14</span>
          <span class="news-item-title">美国扩大出口管制清单  台湾实体罕见入列</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-21 15:59（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
