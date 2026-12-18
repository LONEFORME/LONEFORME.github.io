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
      <span class="ticker-price ticker-up">3,619.74</span>
      <span class="ticker-change up">▲ +0.10%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">10,722.55</span>
      <span class="ticker-change down">▼ -0.84%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">2,338.39</span>
      <span class="ticker-change down">▼ -1.19%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,343.90</span>
      <span class="ticker-change up">▲ +0.28%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">3,552.74</span>
      <span class="ticker-change down">▼ -0.04%</span>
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
      <span class="ticker-price ticker-up">27,406.29</span>
      <span class="ticker-change up">▲ +4.39%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-12-18 09:17:42（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.7108</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 17:24:15（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">$3,652.25 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change down">▼ -42.40 (-1.15%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 17:24:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥792.69 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -3.68 (-0.46%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 15:30:01（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,006.64</span>
      <span class="ticker-change up">▲ +0.61%</span>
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
      <span class="ticker-price ticker-down">$86.68 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -1.03 (-1.18%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 17:24:26（非实时）</div>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750932.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="国际人士表示，习近平主席出席二十国集团领导人第二十一次峰会，把脉世界经济，共谋发展合作，为推动全球增长凝聚共识，传递信心，展现大国担当。" data-title="视频丨凝聚共识谋大势 传递信心展担当——国际人士高度评价习近平主席出席二十国集团领导人第二十一次峰会" data-date="12-18 15:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:16</span>
          <span class="news-item-title">视频丨凝聚共识谋大势 传递信心展担当——国际人士高度评价习近平主席出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/024.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，凤凰网财经今天（12 月 18 日）报道，针对安卓版微信漏洞，微信安全团队回应称在 10 月初收到报告，并快速完成全量修复，用户无需进行任何操作，请大家放心使用。多伦多大学公民实验室（The Citizen Lab）于 12 月 17 日发布深度安全研究报告，披露称商业间谍软件供应商 Candiru 借助 AI，针对安卓版微信（Wechat）客户端，开发了一套零点击远程代码执行（RCE）漏洞利用链，代号为“BADFRIEND”。攻击链共六步，涉及微信服务器端的两个漏洞和安卓客户端的四个漏洞。攻击者先在头像链接中植入非法引号，再通过好友请求触发 XML 属性注入，进而引发 SQL 注入。随后，攻击者借助路径遍历漏洞和哈希校验逻辑漏洞，向微信植入恶意版本的 XW" data-title="官方安全团队回应“AI 攻破安卓版微信”：已全量修复，请大家放心使用" data-date="12-18 15:09" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:09</span>
          <span class="news-item-title">官方安全团队回应“AI 攻破安卓版微信”：已全量修复，请大家放心使用</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/022.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 18 日消息，在今天（18 日）的中国游戏产业年会上，音数协游戏工委发布《2026 中国游戏产业未成年人保护进展报告》。数据显示，71.6% 未成年人每周游戏时长控制在 3 小时内，防沉迷新规持续见效。超时用户中，近 7 成未成年人用家长身份或账号绕开防沉迷，其中与家长共用账号未成年人占比由 2022 年的 12% 增长至 22.1%。在孩子触发人脸识别后，70.3% 家长会配合通过验证，家庭监管成防沉迷主要突破口。IT之家从数据中获悉，未成年人网络娱乐用时中，刷视频占 26.5% 位居首位；玩游戏的比重为 17.6% 位居第二，较去年下降 2.1%；听音乐占 12.2%，排第三；第四位是看短剧占 8.5%，是当前未成年人网络娱乐的新选择。消费方面，游戏消费占未成年人网络" data-title="游戏工委：未成年超时用户中，近 7 成用家长身份或账号绕开防沉迷" data-date="12-18 15:07" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:07</span>
          <span class="news-item-title">游戏工委：未成年超时用户中，近 7 成用家长身份或账号绕开防沉迷</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750956.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网临汾12月18日电 (记者 李庭耀)记者18日从山西省临汾市公安局尧都分局获悉，警方跨区域收网，打掉一个披着“企业外衣”的网贷诈骗团伙，抓获犯罪嫌疑人23名，涉诈资金268万余元。" data-title="山西临汾警方跨区域打掉“企业外衣”网贷诈骗团伙 23人落网" data-date="12-18 14:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:46</span>
          <span class="news-item-title">山西临汾警方跨区域打掉“企业外衣”网贷诈骗团伙 23人落网</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5wy44x4lep0o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="中国的《三角洲行动》玩家付费聘请非洲年轻玩家，代替他们完成游戏中枯燥乏味的部分。" data-title="中国企业为何聘请非洲年轻人打电子游戏“代跑刀”？" data-date="12-18 09:21" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 09:21</span>
          <span class="news-item-title">中国企业为何聘请非洲年轻人打电子游戏“代跑刀”？</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1058720/dreame-cancels-ces-2027-booth-reported-financial-trouble" target="_blank" rel="noopener" data-cat="caijing" data-summary="At CES this year, a Dreame PR representative told me the company had just signed the agreement for CES 2027 and would have the biggest booth in CES history. Fast forward 11 months, and the robot vacuum company, which has much grander aspirations, confirmed it has pulled out of the show, despite publicizing its attendance […]" data-title="Dreame drops out of CES 2027 amid signs of financial trouble" data-date="12-18 07:05" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 07:05</span>
          <span class="news-item-title">Dreame drops out of CES 2027 amid signs of financial trouble</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/streaming/1058778/netflix-world-cup-broadcast-rights-2030-2034" target="_blank" rel="noopener" data-cat="caijing" data-summary="Netflix is the official home of the next two World Cups. The company announced today that it has landed the exclusive English and Spanish broadcast rights in the US for the 2030 and 2034 men&#39;s World Cup events. As part of the deal, all 104 matches of both World Cups will stream on Netflix on […]" data-title="Netflix will stream the World Cup in 2030 and 2034" data-date="12-18 07:04" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 07:04</span>
          <span class="news-item-title">Netflix will stream the World Cup in 2030 and 2034</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1058254/hoto-pixeldrive-electric-screwdriver-nex-playground-deal-sale" target="_blank" rel="noopener" data-cat="caijing" data-summary="If you’re looking to expand your toolbox and tackle some projects over the holidays, Hoto’s rechargeable tools are discounted by up to 40 percent until December 24th. This includes the company’s excellent PixelDrive Cordless Screwdriver, which is currently matching its all-time low of $59.99 ($20 off) at Amazon and Hoto’s online storefront, where i" data-title="Hoto’s electric PixelDrive screwdriver is matching its lowest price to date" data-date="12-18 04:15" data-source="The Verge">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 04:15</span>
          <span class="news-item-title">Hoto’s electric PixelDrive screwdriver is matching its lowest price to date</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/consumer-ssd-prices-finally-start-falling-in-asia-japanese-brand-buffalo-slashes-external-drive-prices-by-up-to-60-percent-as-nand-pricing-falls-globally" target="_blank" rel="noopener" data-cat="caijing" data-summary="Buffalo&#39;s price cuts are exclusive to the Japanese market and only apply to external SSDs. Price cuts outside of Japan may be comparatively mild, but in any case, this is a good sign that consumer SSD pricing will fall sooner than previously expected." data-title="Consumer external SSD prices plunge by up to 60% in Japan" data-date="12-18 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 04:00</span>
          <span class="news-item-title">Consumer external SSD prices plunge by up to 60% in Japan</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/middleeast/iran-gold-economy-trade-war-us-sanctions.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="黄金是德黑兰的金融命脉。伊朗央行、军方金融机构以及与最高领袖有联系的公司大量进口这种贵金属。" data-title="How Iran Uses Billions in Gold to Evade U.S. Sanctions" data-date="12-18 01:17" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:17</span>
          <span class="news-item-title">How Iran Uses Billions in Gold to Evade U.S. Sanctions</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750730.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社布鲁塞尔12月17日电 (记者 德永健)欧盟17日对俄罗斯发起第22轮制裁，涉及能源、金融、贸易、体育、签证等多个领域，同时将针对俄罗斯的经济制裁延长至2029年12月末。" data-title="欧盟对俄罗斯发起第22轮制裁" data-date="12-18 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 00:03</span>
          <span class="news-item-title">欧盟对俄罗斯发起第22轮制裁</span>
        </a>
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
  </div>
</div>


<div style="text-align: center; margin: 36px 0 20px;">
  <a href="{{ "/news" | relative_url }}" class="card-link" style="display: inline-flex; align-items: center; gap: 6px; padding: 10px 24px; font-size: 14px;">
    <span>📰 返回综合热点新闻专区</span>
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"></polyline></svg>
  </a>
</div>

---

<p class="news-updated">🕐 页面生成于 2026-12-18 15:26（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
