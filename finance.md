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
      <span class="ticker-price ticker-up">3,610.97</span>
      <span class="ticker-change up">▲ +0.76%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-31 15:35:58（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,497.77</span>
      <span class="ticker-change up">▲ +1.68%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-31 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,227.20</span>
      <span class="ticker-change up">▲ +1.45%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-31 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,238.45</span>
      <span class="ticker-change up">▲ +1.69%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-31 15:35:40（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,528.55</span>
      <span class="ticker-change up">▲ +0.09%</span>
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
      <span class="ticker-price ticker-down">27,240.85</span>
      <span class="ticker-change down">▼ -1.14%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-31 23:37:11（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">6.6663</span>
      <span class="ticker-change up">▲ +0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 23:37:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,577.21 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +50.81 (+1.44%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 23:37:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">¥766.50 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change up">▲ +0.89 (+0.12%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 15:29:58（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,773.48</span>
      <span class="ticker-change up">▲ +0.22%</span>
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
      <span class="ticker-price ticker-up">$89.91 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +5.59 (+6.63%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 23:37:19（非实时）</div>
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
      <span class="news-category-count">13 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/050/666.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，针对网传裁员消息，小鹏汇天方面向每日经济新闻回应称，目前公司基于研发和适航进程进行跨平台、跨产品线的内部资源优化配置，并优先在公司内部进行人才流动，网传“大规模裁员”说法不属实，公司研发、适航等核心业务持续投入，主线持续推进。此前有报道称，截至 2026 年底，小鹏汇天 X3 项目飞行体 X3-F 未能取得中国民航局型号合格证（TC），量产工厂仅保持低速运行。小鹏汇天方面对此表示，公司已于今年 1 月按照民航局要求完成取证的实质性验证工作，包括民航局审定试飞，接下来将积极配合民航主管部门完成后续取证工作。IT之家注：小鹏汇天（全称广东汇天航空航天科技有限公司，前身为 2013 年创立的东莞市汇天科技有限公司）是小鹏汽车生态下的低空出行与飞行汽车企业，总部位于" data-title="小鹏汇天：网传“大规模裁员”说法不属实" data-date="12-31 23:14" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:14</span>
          <span class="news-item-title">小鹏汇天：网传“大规模裁员”说法不属实</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/664.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，据外媒 9to5Mac 于美国太平洋时间 12 月 31 日报道，继今年早些时候完成首轮赔付后，苹果 9,500 万美元（IT之家注：现汇率约合 6.34 亿元人民币） Siri 隐私和解案今天开始向符合条件的美国用户发放第二轮较小金额的和解金。报道称，如果美国用户在银行账户中看到来自“Lopez Voice Asst”的入账记录，即对应这笔针对 2025 年 Siri 隐私和解协议的二次打款。IT之家回顾事件背景了解到，2019 年的一项诉讼指控苹果对 Siri 交互进行了“非法且故意的录音”。苹果否认所有不当行为，但最终同意支付 9,500 万美元（现汇率约合 6.34 亿元人民币）达成和解，并表示此举是为了“避免进一步的诉讼，以便我们走出已在 2019" data-title="苹果 9500 万美元 Siri 隐私和解案启动第二轮赔付：每人普遍不足 10 美元" data-date="12-31 23:11" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:11</span>
          <span class="news-item-title">苹果 9500 万美元 Siri 隐私和解案启动第二轮赔付：每人普遍不足 10 美元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/662.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，中国人民银行上海市分行今日公布的行政处罚信息公示表显示，宝付支付（上海）有限公司因违规开立支付账户、未按规定开展特约商户监测两项违法行为，被罚没合计 2602.03 万元。根据行政处罚信息公示表（上海银罚字〔2026〕34 号、35 号），央行上海市分行对宝付支付予以警告、通报批评，没收违法所得 593.68 万元，并处罚款 2008.35 万元。同时，宝付支付风险管理部陈某祥因对违规开立支付账户违法行为负有直接责任，被罚款 25 万元。IT之家注意到，宝付支付的支付牌照续展申请此前已被央行中止审查。据新浪财经报道，央行 12 月 18 日公布的非银行支付机构《支付业务许可证》续展（换证）公示信息显示，因存在《中国人民银行行政许可实施办法》第二十四条规定的情" data-title="2602 万元罚单落地：“宝付支付”因违规开立支付账户等原因被罚没" data-date="12-31 22:42" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 22:42</span>
          <span class="news-item-title">2602 万元罚单落地：“宝付支付”因违规开立支付账户等原因被罚没</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758253.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社约翰内斯堡12月31日电 (记者 孙翔)2026年最后一个交易日，南非兰特兑美元汇率首次跌破18关口，最低下探至18.0685，全年兑美元贬值约9%，创2021年以来最大年度跌幅。" data-title="南非兰特汇率跌破18关口 创2021年以来最大年度跌幅" data-date="12-31 22:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:36</span>
          <span class="news-item-title">南非兰特汇率跌破18关口 创2021年以来最大年度跌幅</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/business/oil-prices-iran-war.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="Reports that President Trump is considering a resumption of attacks have jolted oil traders." data-title="Oil Prices Jump on Prospect of U.S. Strikes on Iran" data-date="12-31 21:28" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 21:28</span>
          <span class="news-item-title">Oil Prices Jump on Prospect of U.S. Strikes on Iran</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758184.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社雅加达12月31日电 (记者 李志全)东南亚最大经济体印度尼西亚经济连续多个季度保持5%以上增长。统计部门称，该国经济增长呈现加速态势。" data-title="印尼经济增长提速　多季度保持5%以上增长" data-date="12-31 20:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 20:34</span>
          <span class="news-item-title">印尼经济增长提速　多季度保持5%以上增长</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/409.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，禾赛科技今日宣布，公司第 500 万台激光雷达正式量产下线并交付客户。禾赛成为全球首个累计交付突破 500 万台的激光雷达企业，再次刷新行业纪录。据介绍，禾赛科技自建高自动化产线核心工序自动化率达 100%，每 8 秒下线一台激光雷达，禾赛激光雷达交付量已连续 9 年实现翻倍式增长。IT之家获悉，目前禾赛已获来自 45 家主机厂超过 190 个车型的量产定点；ETX 超千线激光雷达已获 7 家车企量产定点，合计订单量超 100 万台。相关阅读：《禾赛科技 2026 财年第三季度归母净利润 8079 万元，同比增长 13.7%》" data-title="禾赛：激光雷达累计交付破 500 万台刷新行业纪录，每 8 秒下线一台" data-date="12-31 16:40" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:40</span>
          <span class="news-item-title">禾赛：激光雷达累计交付破 500 万台刷新行业纪录，每 8 秒下线一台</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/398.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，据中国汽车工业协会整理的海关总署数据显示，据中国汽车工业协会整理的海关总署数据显示，2026 年 11 月，汽车整车出口 118.6 万辆，环比增长 7.1%，同比增长 45%；出口金额达 210.8 亿美元（IT之家注：现汇率约合 1,407.17 亿元人民币），环比增长 7%，同比增长 52%。2026 年 1-11 月，汽车整车出口 1092.1 万辆，同比增长 49%；出口金额达 1,906.1 亿美元（现汇率约合 1.27 万亿元人民币），同比增长 52.1%。11 月，汽车整车进口 2.4 万辆，环比增长 5.4%，同比下降 43.8%；进口金额 11.5 亿美元（现汇率约合 76.77 亿元人民币），环比下降 6.2%，同比下降 40.1%。2" data-title="中国汽车工业协会：2026 年 1-11 月汽车整车出口 1092.1 万辆，同比增长 49%" data-date="12-31 16:11" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:11</span>
          <span class="news-item-title">中国汽车工业协会：2026 年 1-11 月汽车整车出口 1092.1 万辆，同比增长 49%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757963.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网银川12月31日电(记者 于晶)12月31日，“开局起步‘十五五’建设美丽新宁夏”自治区级专项规划解读系列新闻发布会(第十场)在银川举行。宁夏回族自治区文化和旅游厅厅长马洪海在会上表示，随着旅游需求持续升级，“十五五”期间宁夏将坚持以文塑旅、以旅彰文，重点做好“山、酒、沙、河”四篇文章，做强“贺兰山麓”文旅品牌，依托数字技术培育沉浸式文旅新供给，推动旅游从休闲观光转向体验学习型生活方式。" data-title="宁夏“十五五”深耕文旅 写好“山、酒、沙、河”四篇文章" data-date="12-31 15:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:36</span>
          <span class="news-item-title">宁夏“十五五”深耕文旅 写好“山、酒、沙、河”四篇文章</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cx4gg2dnn8e2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="这项措施是华盛顿数十年来在汽车产业采取的最重大行动之一。" data-title="特朗普签署法律禁止中国电动车进口美国15年" data-date="12-31 15:27" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 15:27</span>
          <span class="news-item-title">特朗普签署法律禁止中国电动车进口美国15年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757915.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网约翰内斯堡12月31日电 (记者 孙翔)回望2026年，南非经历了一场政治、安全与外交多重交织的“压力测试”，“彩虹之国”正站在检验治理能力与提升经济韧性的十字路口。" data-title="南非2026：政坛“悬峙”、治安承压与国际角力" data-date="12-31 15:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:20</span>
          <span class="news-item-title">南非2026：政坛“悬峙”、治安承压与国际角力</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1063637/death-bets-prediction-market-law" target="_blank" rel="noopener" data-cat="caijing" data-summary="周二晚间，白宫宣布，总统已签署一项新法案，扩大了对商品期货交易委员会（CFTC）注册的预测市场（如Kalshi和Polymarket）可提供合约的禁令范围。CFTC曾" data-title="Trump signs ban on prediction market gambling involving war and death" data-date="12-31 02:25" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 02:25</span>
          <span class="news-item-title">Trump signs ban on prediction market gambling involving war and death</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/063.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 31 日消息，据工信微报，今年前 11 个月我国移动互联网流量达 4187 亿 GB，同比增长 16.7%；11 月当月户均移动互联网接入流量 25.09GB，同比增长 14%。前 11 个月，通信业整体运行平稳。电信业务总量平稳增长，新型基础设施建设有序推进，5G、千兆、物联网等用户规模持续扩大，移动互联网接入流量较快增长。前 11 个月，电信业务收入累计完成 1.57 万亿元，同比下降 2.8%。按照上年不变价计算的电信业务总量同比增长 7.1%。▲ 电信业务收入和电信业务总量累计增速IT之家从工信微报了解到，截至 11 月末，三家基础电信企业及中国广电的移动电话用户达到 18.53 亿户，比上年末净增 2658 万户。其中，5G 移动电话用户达到 13.3 亿户，比" data-title="4187 亿 GB！工信部披露我国今年前 11 个月移动互联网流量同比增长 16.7%" data-date="12-31 00:18" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 00:18</span>
          <span class="news-item-title">4187 亿 GB！工信部披露我国今年前 11 个月移动互联网流量同比增长 16.7%</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-31 23:36（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
