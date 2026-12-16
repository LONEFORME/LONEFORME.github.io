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
      <span class="ticker-price ticker-down">3,622.14</span>
      <span class="ticker-change down">▼ -0.15%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-16 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,806.19</span>
      <span class="ticker-change up">▲ +0.32%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-16 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,359.21</span>
      <span class="ticker-change up">▲ +1.29%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-16 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,343.79</span>
      <span class="ticker-change down">▼ -0.00%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-16 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,556.93</span>
      <span class="ticker-change down">▼ -1.10%</span>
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
      <span class="ticker-price ticker-down">25,728.48</span>
      <span class="ticker-change down">▼ -0.86%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-16 09:18:43（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.7131</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 20:57:12（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,659.54 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -43.78 (-1.18%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 20:57:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥790.79 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -4.68 (-0.59%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 20:56:52（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">21,956.81</span>
      <span class="ticker-change down">▼ -0.77%</span>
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
      <span class="ticker-price ticker-up">$84.94 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +1.77 (+2.13%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 20:57:15（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/043/135.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，当地时间 12 月 16 日，奥迪宣布，大众汽车集团监事会已一致批准在美国佐治亚州建设一座奥迪制造工厂。据介绍，奥迪的主要竞争对手在美国销售的车辆中，约有 50% 是在当地生产的；而奥迪目前在美国市场销售的所有车辆均依赖进口。这使得奥迪每年面临约 10 亿欧元（IT之家注：现汇率约合 72.1 亿元人民币）的关税负担。通过本土化生产，奥迪旨在降低贸易壁垒和汇率波动带来的风险。奥迪计划向佐治亚州的新工厂投资约 40 亿美元（现汇率约合 268.29 亿元人民币），并创造约 4500 个就业岗位。该工厂预计年产能约为 20 万辆汽车。筹备工作预计将于近期启动，计划在 2030 年代初投入生产。官方表示，在美国建立制造业务是奥迪转型战略的重要一环。公司目前正在调整" data-title="大众批准奥迪投资 40 亿美元在美国建厂，年产能预计约 20 万辆" data-date="12-16 20:31" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:31</span>
          <span class="news-item-title">大众批准奥迪投资 40 亿美元在美国建厂，年产能预计约 20 万辆</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/134.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，工信部今日公布了第三十八批减免车辆购置税的新能源汽车车型目录，涵盖纯电动汽车和插电式混合动力汽车，涉及乘用车及商用车等车型。根据目录附件，涉及小米、比亚迪、奇瑞、吉利、零跑、长城、东风、上汽、广汽埃安等车企，涵盖小米 SU7 Ultra、智界 RX、智界 R7、MG 07T、长城 V8X、比亚迪秦 MAX、比亚迪大汉、广汽丰田 bZ3X、宝马 iX5 等车型。其中，比亚迪大汉纯电车型最高标注续航为 850/1001 公里（CLTC）；宝马 iX5 为 921 公里；MG 07T 标注续航为 825 公里；小米 SU7 Ultra 为 630/555/616/530/506/475km。" data-title="工信部第三十八批车购税减免目录公布：小米 SU7 Ultra 等车型在列" data-date="12-16 20:30" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:30</span>
          <span class="news-item-title">工信部第三十八批车购税减免目录公布：小米 SU7 Ultra 等车型在列</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/129.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，据每日经济新闻消息，吉利控股集团及旗下吉利汽车正在与沃尔沃汽车谈判，双方计划就沃尔沃汽车比利时根特工厂、中国成都工厂的生产业务展开协同。针对比利时根特工厂，双方有望成立合资公司进行产能协同，该工厂继续生产沃尔沃品牌汽车的同时，将导入吉利控股旗下全新高端车型，以此推进吉利在欧洲市场的本地化生产。IT之家注意到，当地时间 12 月 15 日，沃尔沃汽车发布公告确认，正就涉及其根特和成都业务的潜在交易进行商讨。沃尔沃汽车称相关商讨仍在进行中，但尚未达成或批准任何最终协议。后续信息将根据相关法律法规予以披露。公开信息显示，沃尔沃汽车成都工厂总占地 50 万平方米，2013 年正式投产，一期规划年产能 12 万辆，可柔性生产 SPA 平台车型，主力生产 XC60，产品" data-title="消息称吉利与沃尔沃洽谈工厂产能协同，根特工厂拟导入吉利高端车型" data-date="12-16 20:20" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:20</span>
          <span class="news-item-title">消息称吉利与沃尔沃洽谈工厂产能协同，根特工厂拟导入吉利高端车型</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/128.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，惠科股份今日发布公告，宣布其计划投资约 30 亿元人民币的氧化物 (Oxide) 显示技术研发及产业化项目由原定的长沙迁至绵阳，该项目内部投资结构也进行了调整。IT之家注意到，该项目实施方式从自建厂房调整为租赁厂房，建筑工程费从约 6 亿元下调至约 1.5 亿元，设备购置及安装费从约 20.7 亿元增长至约 23.7 亿元，新增约 1.5 亿元开发升级费。惠科表示，本次募投项目变更及调整将依托公司在绵阳的现有产业基础、供应链及人才资源，降低项目建设成本、提高项目实施效率。投资结构的调整是为了适应氧化物显示技术向更高迁移率、更高分辨率方向演进的趋势。参考https://www.cninfo.com.cn/new/disclosure/detail?plate=" data-title="惠科 30 亿元氧化物显示技术研发及产业化项目由长沙迁至绵阳" data-date="12-16 20:19" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:19</span>
          <span class="news-item-title">惠科 30 亿元氧化物显示技术研发及产业化项目由长沙迁至绵阳</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749960.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="新华社澳门12月16日电(记者宋晨、齐菲、何宇喆)12月15日至16日，学习贯彻党的二十届五中全会精神中央宣讲团在澳门特区为中央驻澳机构和中资企业代表、澳门特区管治团队和社会各界代表进行两场宣讲，并赴政府综合服务中心调研交流。" data-title="学习贯彻党的二十届五中全会精神中央宣讲团在澳门宣讲" data-date="12-16 20:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:06</span>
          <span class="news-item-title">学习贯彻党的二十届五中全会精神中央宣讲团在澳门宣讲</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/world/americas/cuba-economy-us-takeover.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="The Trump administration has scared off other countries from trade with Cuba, making the U.S. the island’s main supplier of fuel and food for the first time since the revolution." data-title="The U.S. Takeover of Cuba’s Economy Has Already Begun" data-date="12-16 18:07" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 18:07</span>
          <span class="news-item-title">The U.S. Takeover of Cuba’s Economy Has Already Begun</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749817.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="全球洞察｜全面零关税带来新机遇 中国经验助力非洲现代化" data-title="全面零关税带来新机遇 中国经验助力非洲现代化" data-date="12-16 17:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 17:13</span>
          <span class="news-item-title">全面零关税带来新机遇 中国经验助力非洲现代化</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749795.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社北京12月16日电 二十国集团(G20)领导人第二十一次峰会12月14日至15日在美国迈阿密举行。多国媒体关注中国为应对全球性挑战提出的主张和方案，并聚焦G20在推动全球经济增长、完善全球治理、促进国际合作方面的作用。" data-title="外媒关注G20峰会：中国主张完善全球治理  多边合作承载各方期待" data-date="12-16 16:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 16:50</span>
          <span class="news-item-title">外媒关注G20峰会：中国主张完善全球治理  多边合作承载各方期待</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/683.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，据极目新闻报道，12 月 14 日，位于湖北大冶的劲牌公司有员工在社交平台称，公司刚开会让大家善用 AI，在不减员不降薪原则下，缩短员工工作时长，鼓励大家用多余的时间去享受生活。该员工介绍，这是在 14 日公司全员早会上传达的内容。会上，劲牌公司表态：不会因为 AI 的应用而减员，要通过 AI 的应用，进一步降低员工工作时长，让包括车间工人在内的所有员工都有获得感，鼓励员工用空出来的时间去消费、去旅游、去看世界，接下来将出台具体的落实措施。报道称，劲牌公司首席数字官兼总裁助理范勇在早会上与员工共读《AI 未来已来》，向全员介绍了企业如何深化 AI 转型、与员工共创美好未来。范勇介绍，公司也希望此举能带动更多的上下游合作商，践行员工友好的初衷以及对社会的责任。" data-title="曝劲酒公司拟用 AI 降低员工工作时长：鼓励大家少工作多旅游，不降薪不减员" data-date="12-16 13:46" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:46</span>
          <span class="news-item-title">曝劲酒公司拟用 AI 降低员工工作时长：鼓励大家少工作多旅游，不降薪不减员</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749477.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="国际人士高度评价习近平主席在二十国集团领导人第二十一次峰会第一阶段会议上发表的重要讲话。他们表示，习主席的重要讲话既提出理念指引，又指明务实路径，为促进世界经济增长指引方向，注入信心。" data-title="视频丨推动互利合作 促进全球增长——国际人士高度评价习近平主席在二十国集团领导人第二十一次峰会上的重要讲话" data-date="12-16 11:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:28</span>
          <span class="news-item-title">视频丨推动互利合作 促进全球增长——国际人士高度评价习近平主席在二十国集团领导人第二十一次峰会上的重要讲话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749534.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="“二十国集团是国际经济合作主要平台，对全球经济发展具有重要影响。各成员需秉持初心，超越政治制度和经济模式差异，推动二十国集团加强协商对话、寻求共同解决方案。”日前，法国丝路商学院院长埃尔韦·阿祖莱在接受本报记者专访时表示，当前地缘政治形势紧张复杂、经济不确定性上升，二十国集团成员增强凝聚力比以往任何时候都更加重要。" data-title="“未来建立在信任、互补与共同利益之上”" data-date="12-16 10:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 10:54</span>
          <span class="news-item-title">“未来建立在信任、互补与共同利益之上”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749468.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="新华社北京12月15日电#8195;题：高举开放合作旗帜，扩大高水平自主开放——论学习贯彻中央经济工作会议精神" data-title="新华社评论员：高举开放合作旗帜，扩大高水平自主开放" data-date="12-16 10:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 10:47</span>
          <span class="news-item-title">新华社评论员：高举开放合作旗帜，扩大高水平自主开放</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749524.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会。有记者问，近日，台防务部门称，将后备军人教育召集制度由过去的“2年1召”改为“1年1召”，每次14天，每人最多可被召4次，累计天数从28天翻倍至56天。岛内民众纷纷质疑，中小企业本就缺工，同时多人被召做后备军人将直接冲击产业发展，民众也无法承受高昂的时间和生活成本。请问对此有何评论？" data-title="台湾民众质疑教召加码冲击产业发展 国台办回应" data-date="12-16 10:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 10:47</span>
          <span class="news-item-title">台湾民众质疑教召加码冲击产业发展 国台办回应</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/602.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，盖世小鸡 (GameSir) 昨日确认，该企业将在 CES 2027 展出风行者 (Cyclone) 3 手柄控制器。这意味着风行者产品线将迎来久违的更新。可以看到，风行者 3 延续了前代的 XBOX 式非对称布局，本体肋部和五点支撑底座中心装饰以 RGB 灯带。而从特写可以发现，风行者 3 的摇杆配套阻力调节环。相关阅读：《盖世小鸡官宣参展 CES 2027，新一代 ULTRA 手柄即将亮相》" data-title="盖世小鸡预告风行者 3 手柄控制器：配备阻力可调摇杆，集成 RGB 灯带" data-date="12-16 10:22" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:22</span>
          <span class="news-item-title">盖世小鸡预告风行者 3 手柄控制器：配备阻力可调摇杆，集成 RGB 灯带</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/576.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 16 日消息，据 GameQuest 昨日报道，深圳某知名网赚游戏业务公司向全体员工发布内部公开信，宣布国内业务全面转型 AI，原有产品、研发体系及团队组织方式都将迎来重大调整。根据内部信，公司计划将现有全部产品，包括历史产品、开发中产品及正在运营的产品，统一纳入新的业务体系。与此同时，原有开发计划和排期将暂缓，所有业务将由重新组建的 AI 团队接手。人员调整方面，此次重组面向全体员工。公司拟依法与现有全体员工协商解除劳动关系，随后根据 AI 团队的岗位需求重新面试、择优聘用。原有岗位和职级不自动对应新团队岗位，公司也明确表示，无法承诺所有员工都能重新入选。同时，公司表示将依法落实员工工资、社保及经济补偿等责任。对于新团队，公司要求成员能够借助 AI 独立完成产品设计、开" data-title="曝深圳某网赚游戏业务公司宣布全面转型 AI：全员协商解除劳动关系，重新面试、择优聘用" data-date="12-16 10:12" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:12</span>
          <span class="news-item-title">曝深圳某网赚游戏业务公司宣布全面转型 AI：全员协商解除劳动关系，重新面试、择优聘用</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-16 20:56（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
