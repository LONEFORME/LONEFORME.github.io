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
      <span class="ticker-price ticker-down">3,616.04</span>
      <span class="ticker-change down">▼ -0.17%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-17 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,813.23</span>
      <span class="ticker-change up">▲ +0.07%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-17 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,366.47</span>
      <span class="ticker-change up">▲ +0.31%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-17 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,340.12</span>
      <span class="ticker-change down">▼ -0.27%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-17 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,553.97</span>
      <span class="ticker-change down">▼ -0.08%</span>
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
      <span class="ticker-price ticker-up">26,818.45</span>
      <span class="ticker-change up">▲ +2.16%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-17 22:33:31（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.7130</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:33:22（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,670.67 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +12.67 (+0.35%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:33:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥792.72 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -3.65 (-0.46%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:33:25（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">21,872.67</span>
      <span class="ticker-change down">▼ -0.38%</span>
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
      <span class="ticker-price ticker-up">$88.87 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +2.69 (+3.13%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 22:33:24（非实时）</div>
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
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750714.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月17日电 (记者 杜燕)北京市朝阳区将围绕时尚、潮流、活力、国际化的区域资源禀赋，持续以特色文旅场景吸引年轻客群，以客群结构优化助推消费升级，以消费升级引领商业更新、企业聚集和产业升级，不断推动活力青年友好城区和国际消费中心城市建设。据悉，未来五年，朝阳区将进一步推动“五大片区”规划建设，坚持空间运营、内容运营、产品运营协调联动，更好推动文商旅体展融合发展和区域经济社会高质量发展。" data-title="北京朝阳以特色文旅场景吸引年轻客群 奥塔等将焕新亮相" data-date="12-17 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:02</span>
          <span class="news-item-title">北京朝阳以特色文旅场景吸引年轻客群 奥塔等将焕新亮相</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750700.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="德国联邦经济发展和对外贸易协会主席米夏埃尔·舒曼日前接受新华社记者采访时表示，中国积极倡导以发展为导向的国际经济合作，推动发展中国家的诉求和利益得到更多关注，为改革全球经济治理体系、构建更加包容的国际秩序提供了重要理念。" data-title="德国专家：中国倡议为全球经济治理改革注入新动力" data-date="12-17 22:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">德国专家：中国倡议为全球经济治理改革注入新动力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750704.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网西安12月17日电 (记者 党田野)西安市公安局经济技术开发区分局17日发布警情通报称，近日，有网民在社交平台发布“向甘肃灾区捐款100万元”截图，经核对，同名捐款人实际仅捐0.1元，引发关注。目前，该网民已被依法予以行政拘留。" data-title="伪造百万元灾区捐款截图 一男子被西安警方行政拘留" data-date="12-17 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:56</span>
          <span class="news-item-title">伪造百万元灾区捐款截图 一男子被西安警方行政拘留</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750706.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月17日电 (记者 杜燕)2027年，北京市丰台区将加快推进重点功能区发展，坚持重点引领、错位发展，提速南中轴、“两园一河”两大城市活力片区建设，持续提升金融科创双核驱动效能，推动重点片区由空间载体向价值高地加速跃升。" data-title="北京丰台重点功能区向价值高地跃升 南中轴“文博矩阵”加速成型" data-date="12-17 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:55</span>
          <span class="news-item-title">北京丰台重点功能区向价值高地跃升 南中轴“文博矩阵”加速成型</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750705.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月17日电 (记者 杜燕)北京市朝阳区文化产业持续增长，截至目前，北京市朝阳区规模以上文化企业数量达2090家，居全市首位。2027年，将加快泡泡玛特城市乐园二期、全球IP首发中心建设，聚力建设“国际潮玩之都”；建强文化出海公共服务平台，推动企业从项目单点出海向产业集群出海转变，用好“两区”建设政策机遇，培育一批具备国际竞争力的文化市场主体。" data-title="北京朝阳聚力建设“国际潮玩之都” 持续完善文化出海服务体系" data-date="12-17 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:55</span>
          <span class="news-item-title">北京朝阳聚力建设“国际潮玩之都” 持续完善文化出海服务体系</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750708.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="新华社新加坡12月17日电(记者舒畅#8195;姬杨)新加坡国立大学高级副校长(创新与企业)陈善威近日接受新华社记者专访时表示，中国拥有庞大的市场、完善的产业链和充满活力的创新生态，为初创企业提供了广阔的发展空间。他看好新中两国在科技和产业领域的合作潜力，期待双方发挥各自优势，共同开拓区域市场。" data-title="新加坡国立大学高级副校长：中国创新生态带来机遇" data-date="12-17 21:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:53</span>
          <span class="news-item-title">新加坡国立大学高级副校长：中国创新生态带来机遇</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750695.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="【好评中国】农业“稳”字当头，经济“进”有底气" data-title="农业“稳”字当头，经济“进”有底气" data-date="12-17 21:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:45</span>
          <span class="news-item-title">农业“稳”字当头，经济“进”有底气</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/743.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 17 日消息，12 月 16 日，工信部公布了第三十八批《减免车辆购置税的新能源汽车车型目录》，国产全新宝马 iX5（G78）的电池容量及续航也被曝光。新车的动力电池总能量达到 145.8kWh，CLTC 续航里程为 921 公里。序号汽车生产企业名称车辆型号通用名称产品名称纯电动续驶里程 (km)整车整备质量 (kg)动力电池组总质量 (kg)动力电池组总能量 (kWh)34华晨宝马汽车有限公司BMW6517AM BEV宝马 iX5纯电动多用途乘用车9212917725.9145.8IT之家查询获悉，工信部 11 月 26 日晚发布第 414 批《道路机动车辆生产企业及产品公告》新产品公示，华晨宝马 iX5 60L 便完成申报。本次申报的华晨宝马 iX5 60L 属于纯" data-title="国产宝马 iX5 电池曝光：145.8 度大容量，CLTC 续航达 921 公里" data-date="12-17 21:43" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:43</span>
          <span class="news-item-title">国产宝马 iX5 电池曝光：145.8 度大容量，CLTC 续航达 921 公里</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/738.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 17 日消息，12 月 15 日，中国汽车动力电池产业创新联盟公布 2026 年 11 月动力电池月度信息，IT之家附主要内容如下：产量方面：11 月，我国动力和储能电池合计产量为 263.7GWh，环比增长 7.6%，同比增长 49.6%。1-11 月，我国动力和储能电池累计产量为 2341.8GWh，累计同比增长 59.4%。销量方面：11 月，我国动力和储能电池销量为 261.5GWh，环比增长 13.5%，同比增长 45.8%。其中，动力电池销量为 177.1GWh，占总销量 67.7%，环比增长 11.2%，同比增长 32.2%；储能电池销量为 84.4GWh，占总销量 32.3%，环比增长 18.8%，同比增长 86.0%。1-11 月，我国动力和储能电池累计" data-title="11 月国内动力电池装车量 123.3GWh 同比增长 31.8%，近九成磷酸铁锂" data-date="12-17 21:20" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:20</span>
          <span class="news-item-title">11 月国内动力电池装车量 123.3GWh 同比增长 31.8%，近九成磷酸铁锂</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750638.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网吉隆坡12月17日电(记者 刘育英)据马新社报道，马来西亚内政部16日在国会书面答复中披露，今年境外执法机构共查获61起涉及马来西亚出境路线的毒品走私案件，缴获毒品1927.5公斤，价值约8755万林吉特(约合1.4亿元人民币)。" data-title="马来西亚内政部：今年境外查获61起涉马来西亚毒品走私案" data-date="12-17 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:17</span>
          <span class="news-item-title">马来西亚内政部：今年境外查获61起涉马来西亚毒品走私案</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750628.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网布鲁塞尔12月17日电(记者 德永健)欧盟17日对俄罗斯发起第22轮制裁，涉及能源、金融、贸易、体育、签证等多个领域，同时将针对俄罗斯的经济制裁延长至2029年12月末。" data-title="欧盟对俄罗斯发起第22轮制裁" data-date="12-17 21:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:15</span>
          <span class="news-item-title">欧盟对俄罗斯发起第22轮制裁</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/middleeast/iran-gold-economy-trade-war-us-sanctions.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="黄金是德黑兰的金融命脉。伊朗央行、军方金融机构以及与最高领袖有联系的公司大量进口这种贵金属。" data-title="How Iran Uses Billions in Gold to Evade U.S. Sanctions" data-date="12-17 20:09" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 20:09</span>
          <span class="news-item-title">How Iran Uses Billions in Gold to Evade U.S. Sanctions</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/middleeast/gold-us-sanctions-how-finance-terror.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="9·11事件后制定的安全工具旨在侦查与恐怖分子和被列入黑名单的政府的交易。但该计划并非旨在追踪黄金。" data-title="The Financial Surveillance System Has a Gaping Hole the Shape of a Gold Bar" data-date="12-17 18:08" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 18:08</span>
          <span class="news-item-title">The Financial Surveillance System Has a Gaping Hole the Shape of a Gold Bar</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750358.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月17日电 (记者 张素 李京泽)中国外交部发言人郭嘉昆17日主持例行记者会。" data-title="中方：望欧盟机构重视在欧中国企业的合理关切和意见建议" data-date="12-17 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:37</span>
          <span class="news-item-title">中方：望欧盟机构重视在欧中国企业的合理关切和意见建议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750356.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会。会上，有记者就日本与台湾地区签署所谓经济框架协议一事提问。" data-title="日本与台湾地区签署所谓经济框架协议 中方已向日方提出严正交涉" data-date="12-17 15:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:34</span>
          <span class="news-item-title">日本与台湾地区签署所谓经济框架协议 中方已向日方提出严正交涉</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-17 22:31（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
