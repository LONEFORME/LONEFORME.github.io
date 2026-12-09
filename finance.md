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
      <span class="ticker-price ticker-down">3,635.07</span>
      <span class="ticker-change down">▼ -0.12%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-09 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,667.45</span>
      <span class="ticker-change down">▼ -0.94%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-09 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,304.29</span>
      <span class="ticker-change down">▼ -1.35%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-09 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,381.00</span>
      <span class="ticker-change up">▲ +1.09%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-09 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,523.02</span>
      <span class="ticker-change down">▼ -0.72%</span>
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
      <span class="ticker-price ticker-down">26,464.30</span>
      <span class="ticker-change down">▼ -0.85%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-10 04:36:11（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6766</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 04:36:09（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,782.22 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +23.56 (+0.63%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 04:36:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">¥810.52 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +3.28 (+0.41%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:28:43（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,443.29</span>
      <span class="ticker-change down">▼ -0.48%</span>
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
      <span class="ticker-price ticker-down">$89.49 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -1.26 (-1.39%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 04:36:11（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/039/521.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，法拉第未来刚刚发布公告，回应纳斯达克退市通知，并披露了申请听证会、恢复上市合规及业务战略调整等最新进展。FF 表示，恢复纳斯达克持续上市标准合规是当前首要任务，正在推进相关计划，并认为能够按照计划执行。据介绍，公司已在 12 月 7 日截止日期前向纳斯达克听证委员会提交听证申请。在听证委员会作出决定之前，公司的普通股将继续在纳斯达克交易。收到退市通知本身并不意味着股票交易立即停止。此前，法拉第未来于 11 月 30 日收到纳斯达克上市资格部门通知。由于公司普通股收盘买入价连续 30 个交易日低于每股 1 美元，不符合纳斯达克上市规则 5550 (a)(2) 的最低股价要求。考虑到公司已于 2026 年 7 月 24 日完成 1 拆 150 的反向拆股，纳斯达克" data-title="法拉第未来申请纳斯达克听证会：12 月 15 日审议最高 80 合 1 反向拆股，贾跃亭工资按加州最低标准执行" data-date="12-09 21:37" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:37</span>
          <span class="news-item-title">法拉第未来申请纳斯达克听证会：12 月 15 日审议最高 80 合 1 反向拆股，贾跃亭工资按加州最低标准执行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/520.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，张雪机车创始人张雪 12 月 8 日现身广东佛山顺德美的空调总部大楼，出席张雪机车和美的合作签约仪式。据第一财经日报报道，张雪在接受采访时表示，张雪机车的摩托车从累计产量达 10 万台到未来四年后要年产 100 万台，最大瓶颈在自己的系统管理能力，他最想向美的集团董事长兼总裁方洪波请教的是公司治理的方法。张雪说：“可能是老板本身的能力。因为在十万台体量的时候，我完全可以驾驭，但是当百万台的时候（就难说）。刚才我问美的有多少人，说有二十万人，把我吓死了。我管两千人都累死了。”张雪认为，自己需要突破的天花板是系统管理能力。“我计划去挖一个牛逼（厉害）的人，来帮助我，一起突破，因为我们不是每个人都一定擅长（管理）。我逮住我擅长的使劲干，我不擅长的可以找人来补充。这个" data-title="张雪考虑两三年内聘请 CEO 或 COO：自己专注产品，目标年产百万台摩托车" data-date="12-09 21:34" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:34</span>
          <span class="news-item-title">张雪考虑两三年内聘请 CEO 或 COO：自己专注产品，目标年产百万台摩托车</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745805.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社厦门12月9日电 (记者 朱贺 刘子衿)2026两岸企业家峰会年会9日在厦门闭幕。峰会大陆方面副理事长张平表示，要立足产业合作载体，多做打基础、利长远的事，让台胞台企从合作中真切受益、拉近心理距离。" data-title="2026两岸企业家峰会年会在厦门闭幕" data-date="12-09 21:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:27</span>
          <span class="news-item-title">2026两岸企业家峰会年会在厦门闭幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745704.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社马尼拉12月9日电 (记者 周璟)亚洲开发银行9日发布《2026年亚洲发展展望》更新报告，维持9月对亚太发展中经济体2026年经济增长5%的预测，同时将2027年增长预期下调0.1个百分点至5%。" data-title="亚行预测亚太发展中经济体今明两年经济增长5%" data-date="12-09 20:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:27</span>
          <span class="news-item-title">亚行预测亚太发展中经济体今明两年经济增长5%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745729.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网海口12月9日电 (王晓斌 陈英清)一吨生活垃圾，焚烧可发三百多度电，炉渣里还能提取出金属，最后的飞灰则被送进水泥窑变废为宝。这是记者近日在海南生活垃圾处置一线看到的真实场景。通过一条串联起来的产业链，海南的生活垃圾实现了从废弃物到“城市矿山”的循环利用之旅。" data-title="海南：生活垃圾是“城市矿山”，多重利用“吃干榨尽”" data-date="12-09 20:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:04</span>
          <span class="news-item-title">海南：生活垃圾是“城市矿山”，多重利用“吃干榨尽”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/business/fed-meeting-interest-rates.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="人们普遍预计，央行将在今年的最后一次会议上再次加息。" data-title="What to Watch at the Federal Reserve’s December Meeting" data-date="12-09 18:03" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 18:03</span>
          <span class="news-item-title">What to Watch at the Federal Reserve’s December Meeting</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516185.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="构建智能的前沿，以及用智能去构建的前沿" data-title="暗讽Dario！微软CEO最新长文：光往数据中心塞天才，建不起前沿经济体" data-date="12-09 18:02" data-source="量子位">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-09 18:02</span>
          <span class="news-item-title">暗讽Dario！微软CEO最新长文：光往数据中心塞天才，建不起前沿经济体</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/business/trump-wrote-directly-to-fed-officials-to-push-for-lower-rates.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="据知情人士透露，特朗普总统于周六晚间与美联储理事会成员进行了沟通。" data-title="Trump Wrote Directly to Fed Officials to Push for Lower Rates" data-date="12-09 11:57" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 11:57</span>
          <span class="news-item-title">Trump Wrote Directly to Fed Officials to Push for Lower Rates</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/960.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，据路透社报道，英国计划禁止未满 16 岁人群使用社交媒体，涉及的平台或将涵盖 TikTok 到 Pinterest，数量多达 200 个。当地时间 7 日，英国政府表示，如果企业删除被认定有害于儿童的功能，就可以不受禁令限制。这项禁令定于 2027 年 5 月生效，监管重点将放在无限滚动、成瘾性算法以及用户之间的联系等功能上，而非直接公布受影响的企业名单。预计纳入禁令范围的平台包括 Meta 旗下的 Facebook、Instagram 和 Threads，谷歌旗下的 YouTube，以及 Snapchat、TikTok、Reddit、亚马逊旗下直播平台 Twitch、Discord 和 Pinterest。英国首相安迪 · 伯纳姆直言：“大型科技公司不能在没" data-title="英国青少年社媒禁令将涵盖 200 个平台，若想豁免就得移除“成瘾”功能" data-date="12-09 07:15" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 07:15</span>
          <span class="news-item-title">英国青少年社媒禁令将涵盖 200 个平台，若想豁免就得移除“成瘾”功能</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/957.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，受内存及其他零部件价格上涨的影响，全球智能手机市场增速放缓。这迫使手机厂商提高产品售价并下调销售目标。在这一背景下，硬件制造商 Nothing 正通过推出其首款 AI 设备来丰富产品线：这是一款售价 199 美元（IT之家注：现汇率约合 1,329 元人民币）的耳机，具备会议录音和转录功能。该公司首席执行官 Carl Pei 在简报会上表示，Nothing 希望为“专业消费者（prosumers）”打造一款具备上下文感知能力的产品。他透露，公司已经建立了成熟的供应链合作关系，并且具备足够的灵活性，可以在音频和智能手机之外探索新的硬件市场。“我认为我们得出的一个洞察是：不要强迫用户去习惯一种他们必须每天佩戴、每天充电的全新设备。我们的生活已经足够复杂了，为什么不" data-title="Nothing 推出其首款 AI 设备 Ear (note)：199 美元耳机支持会议录音转录" data-date="12-09 07:05" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 07:05</span>
          <span class="news-item-title">Nothing 推出其首款 AI 设备 Ear (note)：199 美元耳机支持会议录音转录</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745236.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网12月9日电 美国财政部网站当地时间8日发布新闻稿称，美国财政部外国资产控制办公室宣布对一个全球非法运输协助网络实施制裁，目标包括与伊朗相关网络有关联的个人、实体和船只。" data-title="涉及石油 美国财政部宣布针对伊朗新制裁" data-date="12-09 06:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 06:50</span>
          <span class="news-item-title">涉及石油 美国财政部宣布针对伊朗新制裁</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/953.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 9 日消息，新思科技今日发布 2026 财年（2025 年 11 月 1 日～2026 年 10 月 31 日）全年及第四财季（2026 年 8 月 1 日～2026 年 10 月 31 日）报告：2026 财年全年营业总收入：97.74 亿美元（IT之家注：现汇率约合 652.87 亿元人民币），同比增长 38.56%毛利润：71.58 亿美元（现汇率约合 478.16 亿元人民币），同比增长 31.81%毛利率：73.24%，同比下降 3.74 个百分点归母净利润：7.9 亿美元（现汇率约合 52.76 亿元人民币），同比下降 40.88%经营现金流：32.94 亿美元（现汇率约合 220 亿元人民币）自由现金流：30.36 亿美元（现汇率约合 202.8 亿元人民币" data-title="新思科技 2026 财年全年归母净利润 7.9 亿美元，同比下降 40.88%" data-date="12-09 06:48" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 06:48</span>
          <span class="news-item-title">新思科技 2026 财年全年归母净利润 7.9 亿美元，同比下降 40.88%</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1052007/data-center-coalition-standards" target="_blank" rel="noopener" data-cat="caijing" data-summary="数据中心联盟发布了一套由其成员负责遵守的六项标准，这是该行业为应对数据中心在美国各地社区引发的强烈不满而采取的又一项举措。该联盟的成员包括亚马逊网络服务（Amazon Web Services）。" data-title="A data center trade group set new standards for companies" data-date="12-09 02:46" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:46</span>
          <span class="news-item-title">A data center trade group set new standards for companies</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/nothings-199-notetaking-earbuds-is-the-companys-first-bet-at-ai-productivity/" target="_blank" rel="noopener" data-cat="caijing" data-summary="没有哪条规定说它选择耳机作为外形规格来满足记笔记的需求，因为人们已经习惯于随身携带耳机。" data-title="Nothing’s $199 notetaking earbuds is the company’s first bet at AI productivity" data-date="12-09 00:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 00:00</span>
          <span class="news-item-title">Nothing’s $199 notetaking earbuds is the company’s first bet at AI productivity</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745199.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网珠海12月8日电 (记者 孙自法)第十六届中国国际航空航天博览会(中国航展)12月8日进入第二天，主题为“智航行远·从心出发”的中国航发2026年通航动力品牌发布暨产品推介大会当天举行，“智航动力”全新发布，赋能低空经济发展，提供全谱系动力系统和全生命周期服务的通航动力整体解决方案。" data-title="助力低空经济发展 “智航动力”在中国航展发布" data-date="12-08 23:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:27</span>
          <span class="news-item-title">助力低空经济发展 “智航动力”在中国航展发布</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-09 21:50（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
