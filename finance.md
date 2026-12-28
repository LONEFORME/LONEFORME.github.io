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
      <span class="ticker-price ticker-down">3,553.67</span>
      <span class="ticker-change down">▼ -0.11%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-28 15:35:56（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,274.88</span>
      <span class="ticker-change down">▼ -0.34%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-28 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,194.40</span>
      <span class="ticker-change up">▲ +0.23%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-28 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">1,212.07</span>
      <span class="ticker-change down">▼ -1.83%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-28 15:35:38（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,495.72</span>
      <span class="ticker-change down">▼ -3.48%</span>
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
    <div class="ticker-quote-time">🕒 快照 2026-12-25 09:17:52（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6842</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 19:09:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,599.59 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -37.17 (-1.02%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 19:09:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥776.13 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -5.50 (-0.70%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 15:30:00（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">22,383.55</span>
      <span class="ticker-change down">▼ -1.38%</span>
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
      <span class="ticker-price ticker-up">$88.52 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change up">▲ +0.30 (+0.34%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 19:10:12（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/048/569.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 28 日消息，据央视新闻报道，今天，“无人飞卡”HH-200 航空商用无人运输系统 500 公里典型航程载物验证飞行在内蒙古鄂托克旗机场和陕西榆林靖边机场间开展，实现了国内货运无人运输系统首次低空载物全流程实践和全要素直接运行成本验证，为低空无人载物运输全流程完善和产品优化积累了实践经验和真实数据。据介绍，本次载物验证飞行的验证航程 507.2 公里，经济巡航速度 245 公里每小时，飞行海拔 3000 米，载重 1.5 吨。据IT之家此前报道，4 月 15 日，我国自主研发的 HH-200 航空商用无人运输系统在陕西蒲城完成首次飞行试验，标志着我国商用无人运输技术取得重要突破。HH-200 是一款面向支线物流市场打造的吨级货运航空产品，主要承担千公里范围内、高频次航空货" data-title="我国自研“无人飞卡”HH-200 完成 500 公里典型航程载物验证飞行" data-date="12-28 16:48" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:48</span>
          <span class="news-item-title">我国自研“无人飞卡”HH-200 完成 500 公里典型航程载物验证飞行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/566.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 28 日消息，据 21 世纪经济报道今日报道，接近 IFC 方面人士确认，国际金融公司（IFC）向追觅科技提供贷款的项目目前处于“待签署”状态，正式签署时间尚未确定。IFC 项目信息与数据门户网站显示，项目编号 50408（追觅科技苏州有限公司）状态为 Pending Signing，最后更新日期为 12 月 24 日。IFC 官网显示，“待签署”代表项目已获董事会批准，但与客户尚未签署适用的法律协议，目前尚无实际放款。IFC 披露文件显示，该项目拟提供最高 6,000 万美元（IT之家注：现汇率约合 4.01 亿元人民币） A 类贷款，支持追觅在越南、马来西亚、泰国搭建本地研发、采购、生产与分销体系，资金用于本地零部件采购、面向本地市场的产品研发、本地分销建设及越南 O" data-title="消息称追觅 IFC 6000 万美元贷款项目仍为“待签署”：已过董事会批准，尚未正式签约放款" data-date="12-28 16:48" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:48</span>
          <span class="news-item-title">消息称追觅 IFC 6000 万美元贷款项目仍为“待签署”：已过董事会批准，尚未正式签约放款</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c9zrrlmk304yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="有专家警告，目前的资料外泄浪潮只属第一波网络攻击，未来或会出现针对金融机构的第二波攻势。" data-title="香港资料外泄事故激增，AI如何改变网络攻击？" data-date="12-28 16:43" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 16:43</span>
          <span class="news-item-title">香港资料外泄事故激增，AI如何改变网络攻击？</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10755964.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="科技创新和产业创新，是发展新质生产力的基本路径。" data-title="看图学习丨“产业出题、科技答题” 开局之年总书记指引这条融合之路" data-date="12-28 16:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:16</span>
          <span class="news-item-title">看图学习丨“产业出题、科技答题” 开局之年总书记指引这条融合之路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755991.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网吕梁12月28日电(记者 范丽芳)记者从28日山西吕梁举行的“开局起步‘十五五’”系列主题新闻发布会获悉，文水县在“十五五”开局之际给出一份白酒产业有减法、农业养殖有加法、生态环保有底线的发展清单。" data-title="山西文水“十五五”起笔：“减”酒、强农、治生态" data-date="12-28 15:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:57</span>
          <span class="news-item-title">山西文水“十五五”起笔：“减”酒、强农、治生态</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10755995.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月28日电 (记者 黄钰钦)中国外交部发言人毛宁28日主持例行记者会。" data-title="外交部：中俄在包括能源在内的各领域都保持着良好合作" data-date="12-28 15:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:46</span>
          <span class="news-item-title">外交部：中俄在包括能源在内的各领域都保持着良好合作</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755952.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="给爱车充电是新能源车主的日常操作。国家能源局数据显示，截至今年11月底，我国电动汽车充电基础设施(枪)总数超过2600万个；截至今年6月底，全国新能源汽车保有量达4897万辆。" data-title="快充伤电池、充“劣质电”会自燃 这些新能源车充电传言别信" data-date="12-28 14:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 14:14</span>
          <span class="news-item-title">快充伤电池、充“劣质电”会自燃 这些新能源车充电传言别信</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmlyyv9ekldno/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="2026年，中国政坛掀起高层反腐风暴，中美关系在缓和与科技竞争之间拉锯，经济转型面临考验。回顾中国这一年的重大事件，梳理政治、经济与社会的关键变化。" data-title="2026中国年终回顾：高层反腐、习特会晤、经济与就业" data-date="12-28 08:24" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 08:24</span>
          <span class="news-item-title">2026中国年终回顾：高层反腐、习特会晤、经济与就业</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/264.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 27 日消息，据财新昨日报道，多位支付行业人士称，50 多家第三方支付机构的银企直连业务端口的结算账户遭到黑客借助 AI 工具发起的入侵，个别企业账户资金被盗划数百万元，最近的一波攻击发生在 12 月 24 日夜间。这是自今年 9 月以来，黑客借助 AI 密集攻击全球金融系统潮的首个中国大陆案例。据每日经济新闻报道，12 月 27 日，多家支付机构证实，近日确实受到了攻击。有机构人士表示，“确实有攻击，不只一天了，尤其集中在某一时间段。”另有机构人士称，“12 月以来，我们的确受到了攻击，但通过系统防控和安全认证，确保了资金和信息安全。”据悉，银企直联业务的网银接口多通过金蝶等 ERP 系统对接。日前，金蝶软件（中国）有限公司在其紧急通知中提及，“近期，网络安全风险严峻，" data-title="多家支付机构银企直联端口遭 AI 入侵？有机构回应称近期确实受到攻击" data-date="12-27 23:20" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 23:20</span>
          <span class="news-item-title">多家支付机构银企直联端口遭 AI 入侵？有机构回应称近期确实受到攻击</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/261.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 27 日消息，12 月 26 日，今日宜休创始人王腾在社交平台回复网友时透露，品牌预计将于 2027 年 1 月推出一款主打护颈功能的枕头。王腾表示，目前市面上一些热销枕头普遍偏软，有护颈需求的消费者可以等一等今日宜休的新品。关于价格，王腾称这款枕头的成本已经不止两位数，具体售价暂未公布。IT之家注意到，今日宜休此前推出 ISHO Ring 智能戒指，标准版售价 1799 元，Pro 版售价 2199 元；该产品内置光学、惯性及温度等多种传感器，可采集心率、心率变异性、血氧、呼吸率、皮肤温度及微体动等数据，并生成精力评分。王腾此前表示，依托中国优秀的工程师资源和顶级的产业链能力，目标用 5-10 年的时间打造全球领先的 AI 睡眠科技生态。" data-title="今日宜休王腾预告枕头产品下月登场：光成本就不止两位数" data-date="12-27 23:01" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 23:01</span>
          <span class="news-item-title">今日宜休王腾预告枕头产品下月登场：光成本就不止两位数</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/middleeast/yemen-aden-houthis.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="Aden has long been prized by empires and traders. Now, as Iranian-allied Houthi fighters draw closer, its residents are on edge." data-title="In Yemen, an Ancient Port City Girds for War" data-date="12-27 21:35" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 21:35</span>
          <span class="news-item-title">In Yemen, an Ancient Port City Girds for War</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755699.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网北京12月27日电 “学习贯彻党的二十届五中全会精神研讨会暨《千年丝绸之路 二十六座城》新书座谈会”26日在京举办。本次会议聚焦中国特色城市发展道路与现代化人民城市建设、城市文化传承保护与活化利用、城市文脉赓续与文明城市建设等重点领域的体系化学理化研究阐释，与会专家共同探索以党的创新理论为城市现代化建设凝心铸魂、以文化赋能经济社会发展、以城市文脉赓续助力现代化人民城市建设的新思路和新路径。" data-title="聚焦中国特色城市发展道路等，与会专家共探新思路" data-date="12-27 21:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:10</span>
          <span class="news-item-title">聚焦中国特色城市发展道路等，与会专家共探新思路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755687.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="美国国会众议院日前通过《2026年联网汽车安全法案》，禁止来自中国以及其他被美方列为“外国对手”的相关汽车进入美国市场，禁令期限至少持续至2042年。澳大利亚经济学家史蒂夫·基恩12月26日在社交媒体上分析称，美国此举戳破了其“自由贸易”说辞背后的谎言：如今自由贸易对中国有利，美国反倒关上了自由贸易的大门。" data-title="澳大利亚学者：美众议院禁止进口中国汽车戳破了“自由贸易”谎言" data-date="12-27 20:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:52</span>
          <span class="news-item-title">澳大利亚学者：美众议院禁止进口中国汽车戳破了“自由贸易”谎言</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-28 16:56（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
