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
      <span class="ticker-price ticker-up">6.6840</span>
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
    <div class="ticker-quote-time">🕒 快照 02:30:00（非实时）</div>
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
        <a class="news-item" href="https://www.ithome.com/1/041/053.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 12 日消息，12 月 12 日，2026 FIA 国际汽联年度颁奖盛典（FIA Awards）在上海西岸国际会展中心举行，这是该盛典首次落地中国。据比亚迪官方透露，活动现场，FIA 主席穆罕默德 · 本 · 苏拉耶姆（H.E. Mohammed Ben Sulayem）向比亚迪集团品牌及公关处总经理李云飞、仰望汽车总经理胡晓庆颁发仰望 U9X 极速纪录徽章和认证证书。11 月，仰望 U9X 以 503.17km/h 的极速成绩，刷新全球量产纯电汽车单向极速纪录，展现中国新能源汽车在极致性能领域的技术突破。▲ 穆罕默德 · 本 · 苏拉耶姆与比亚迪集团品牌及公关处总经理李云飞▲ 仰望汽车总经理胡晓庆与穆罕默德 · 本 · 苏拉耶姆活动现场，比亚迪集团携仰望 U9X、仰望" data-title="FIA 国际汽联主席为比亚迪仰望 U9X 颁发证书，503.17km/h 刷新全球量产纯电汽车单向极速纪录" data-date="12-12 23:06" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 23:06</span>
          <span class="news-item-title">FIA 国际汽联主席为比亚迪仰望 U9X 颁发证书，503.17km/h 刷新全球量产纯电汽车单向极速纪录</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/050.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 12 日消息，埃隆 · 马斯克旗下隧道挖掘公司 The Boring Company 今日宣布，已完成拉斯维加斯 Vegas Loop 地下交通网络的一段新隧道施工。这条隧道未来投入使用后，将为 Vegas Loop 新增两个车站，其中包括内华达大学拉斯维加斯分校（UNLV）首个设在校园内的车站。The Boring Company 今日发文称，其 Prufrock-1 隧道掘进设备已在拉斯维加斯完成贯通，这是该设备在当地完成的第 8 条隧道。马斯克随后转发了这条消息，并表示公司将在拉斯维加斯新增两个车站。公开报道显示，这座校园车站的建设计划此前经历过波折。内华达大学拉斯维加斯分校曾拒绝 The Boring Company 早期提出的校园车站方案，该校临时校长克里斯 ·" data-title="马斯克 The Boring 无聊公司打通拉斯维加斯最新隧道，UNLV 首个校园车站将加入" data-date="12-12 22:58" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 22:58</span>
          <span class="news-item-title">马斯克 The Boring 无聊公司打通拉斯维加斯最新隧道，UNLV 首个校园车站将加入</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747626.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="昨天(10日)闭幕的中央经济工作会议指出，要持续筑牢农业农村发展基础。专家表示，发展的形势越复杂，越要筑牢“三农”基本盘，增强发展底气和信心。" data-title="定调2027 中国经济这样干丨筑牢“三农”基本盘 增强发展底气和信心" data-date="12-12 22:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 22:37</span>
          <span class="news-item-title">定调2027 中国经济这样干丨筑牢“三农”基本盘 增强发展底气和信心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747607.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="｜联播+｜12月9日至10日，中央经济工作会议在北京举行，习近平总书记出席会议并发表重要讲话，总结2026年经济工作，分析当前经济形势，部署2027年任务。" data-title="联播+｜定调2027：新部署里的民生主线" data-date="12-12 21:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:49</span>
          <span class="news-item-title">联播+｜定调2027：新部署里的民生主线</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747599.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中央经济工作会议12月9日至10日在北京举行，习近平总书记出席会议并发表重要讲话，为2027年中国经济领航定向、谋篇布局。" data-title="第一观察｜多个维度领会明年经济工作要把握的重大问题" data-date="12-12 21:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:43</span>
          <span class="news-item-title">第一观察｜多个维度领会明年经济工作要把握的重大问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747584.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网十堰12月12日电 (李秀文 刘雪琴 张倩龙)新时代研学旅行大会暨2026研学产业发展会议12日在湖北武当山开幕。约300位来自政、产、学、研等领域的精英翘楚、专家学者等齐聚一堂，共同探讨研学旅行产业高质量发展新路径。" data-title="新时代研学旅行大会在湖北武当山举行" data-date="12-12 21:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:29</span>
          <span class="news-item-title">新时代研学旅行大会在湖北武当山举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747559.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="今年是中国正式加入世界贸易组织(WTO)25周年。2001年12月11日，中国正式成为世贸组织第143个成员。" data-title="全球媒体聚焦 | 美媒：中国加入世贸组织 美国是受益方" data-date="12-12 20:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 20:10</span>
          <span class="news-item-title">全球媒体聚焦 | 美媒：中国加入世贸组织 美国是受益方</span>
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

<p class="news-updated">🕐 页面生成于 2026-12-13 12:44（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
