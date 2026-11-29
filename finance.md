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
      <span class="ticker-price ticker-up">3,606.49</span>
      <span class="ticker-change up">▲ +3.73%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000001" aria-label="查看上证指数 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>上海证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-11-27 15:35:57（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399001" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 深证成指</span>
      <span class="ticker-code">399001.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">10,814.02</span>
      <span class="ticker-change up">▲ +7.24%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399001" aria-label="查看深证成指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>深圳证券市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-11-27 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sz399006" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 创业板指</span>
      <span class="ticker-code">399006.SZ</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">2,443.96</span>
      <span class="ticker-change up">▲ +11.61%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sz399006" aria-label="查看创业板指 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>创业板市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-11-27 15:00:03（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="sh000688" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇨🇳 科创50</span>
      <span class="ticker-code">000688.SH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">1,346.25</span>
      <span class="ticker-change up">▲ +15.07%</span>
    </div>
    <button type="button" class="ticker-select" data-symbol="sh000688" aria-label="查看科创50 K 线" aria-pressed="false">查看 K 线 →</button>
    <div class="ticker-footer">
      <span>科创板核心指数</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-11-27 15:35:39（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSTECH" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生科技</span>
      <span class="ticker-code">HSTECH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">3,641.04</span>
      <span class="ticker-change up">▲ +6.54%</span>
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
      <span class="ticker-price ticker-up">26,726.39</span>
      <span class="ticker-change up">▲ +2.61%</span>
    </div>
    <div class="ticker-footer">
      <span>纳斯达克市场</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 2026-11-28 06:00:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">💱 美元/离岸人民币</span>
      <span class="ticker-code">USD/CNH</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">6.6551</span>
      <span class="ticker-change down">▼ -0 bp</span>
    </div>
    <div class="ticker-footer">
      <span>美元兑离岸人民币</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 05:59:47（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hf_XAU" data-fmt="usd" data-unit="/盎司">
    <div class="ticker-header">
      <span class="ticker-name">🪙 伦敦现货黄金</span>
      <span class="ticker-code">XAU/USD</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">$3,654.15 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/盎司</span></span>
      <span class="ticker-change up">▲ +87.89 (+2.46%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 金衡盎司</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 03:44:00（非实时）</div>
  </div>
  <div class="ticker-card">
    <div class="ticker-header">
      <span class="ticker-name">🪙 国内现货黄金</span>
      <span class="ticker-code">Au(T+D)</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-down">¥780.14 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/克</span></span>
      <span class="ticker-change down">▼ -3.21 (-0.41%)</span>
    </div>
    <div class="ticker-footer">
      <span>上海黄金交易所基准</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 02:22:53（非实时）</div>
  </div>
  <div class="ticker-card" data-tcode="hkHSI" data-fmt="idx" data-unit="">
    <div class="ticker-header">
      <span class="ticker-name">🇭🇰 恒生指数</span>
      <span class="ticker-code">HSI</span>
    </div>
    <div class="ticker-body">
      <span class="ticker-price ticker-up">22,688.68</span>
      <span class="ticker-change up">▲ +2.08%</span>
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
      <span class="ticker-price ticker-down">$90.70 <span style="font-size:12px;font-weight:normal;color:var(--color-muted);">/桶</span></span>
      <span class="ticker-change down">▼ -0.97 (-1.06%)</span>
    </div>
    <div class="ticker-footer">
      <span>美元 / 桶</span>
    </div>
    <div class="ticker-quote-time">🕒 快照 03:59:58（非实时）</div>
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
      <span class="news-category-count">12 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/034/171.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 11 月 29 日消息，据星期日泰晤士报爆料，英国文化大臣丽莎 · 南迪（Lisa Nandy）预计将在圣诞节前宣布对该国家广播公司资助模式的重大改革。若改革通过，Netflix、亚马逊 Prime Video、Disney+ 等流媒体平台的用户除订阅费外，还需缴纳 BBC 牌照费，最早 2028 年生效。报道指出，即使这些用户不观看 BBC 的节目，也可能被要求缴纳目前标准为每年 180 英镑（IT之家注：现汇率约合 1,573 元人民币）的牌照费（按家庭 / 住户为单位征收，每年 4 月还会随消费价格指数进行通胀调整）。YouTube 等视频平台以及 Instagram 和 TikTok 等社交媒体网站预计不会受到该费用的影响。一位英国政府消息人士向该媒体表示：“BBC 是至关" data-title="英国被曝拟向流媒体用户征收 BBC 牌照费：每年 180 英镑，最早 2028 年生效" data-date="11-29 17:22" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 17:22</span>
          <span class="news-item-title">英国被曝拟向流媒体用户征收 BBC 牌照费：每年 180 英镑，最早 2028 年生效</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/161.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 11 月 29 日消息，据中央广播电视总台中国之声，我国核电领域首个自主可控的三维工厂设计软件 ——“核枢龙宸”今天（29 日）正式发布。一座百万千瓦级核电机组背后，是上千人的研发设计团队，数据的一致性容不得半点差错。而有了这套软件，标志着我国拥有了核电站设计的“源头工具”，更在底层图形技术、专业设计效率、数据资产继承等多个维度实现关键突破。据介绍，这次发布的三维工厂设计软件打通了九大专业（IT之家注：工艺管道、设备、建筑、结构、暖通、电气、仪控、通信、水工）的全流程，过去靠图纸和人工反复核对，现在在电脑上就可以预先排查、把全流程先走一遍；软件生成的三维模型和设计数据，贯穿采购、建造、安装、运维，直到退役。针对核电设计的高频痛点，研发团队为九大专业量身打造了数十项技术创新。基于拥有" data-title="核电设计“源头工具”：我国核电领域首个自主可控的三维工厂设计软件“核枢龙宸”发布" data-date="11-29 16:58" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 16:58</span>
          <span class="news-item-title">核电设计“源头工具”：我国核电领域首个自主可控的三维工厂设计软件“核枢龙宸”发布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739602.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网成都11月29日电 (刘忠俊 王志奇 何谋函)11月29日，川渝1000千伏特高压交流工程芙蓉站1号主变压器送电成功，芙蓉站年度检修顺利收官。至此，川渝特高压交流工程四川段投运以来的首次年度检修全部完成，为今冬明春川西清洁能源外送和川渝电网安全稳定运行打下了基础。" data-title="川渝特高压交流工程四川段完成首次“体检”" data-date="11-29 16:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 16:56</span>
          <span class="news-item-title">川渝特高压交流工程四川段完成首次“体检”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/159.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 11 月 29 日消息，据中央广播电视总台中国之声 11 月 29 日报道，有消费者通过水滴筹捐款后被开通多份保险并遭扣费。据报道，吉林省吉林市的宋女士今年 9 月通过水滴筹为患病儿童捐款，捐款后页面频繁弹出窗口，其中出现“0 元投保”类提示。她误点后收到微信企业号发来的资料完善提醒，次日水滴保从其银行卡扣走 195.7 元。宋女士查询后得知，名下共有 4 份保险，包括两份免费保单、一份一元保单，以及一份每期扣费 195.7 元的百万医疗险。客服为她办理了百万医疗险退保，其余三份需她自行联系三家保险公司，最终四份保险全部退掉。她表示，自己未签署任何保险合同，也未授权开通免密支付。另一位山东日照的张女士今年 10 月通过水滴筹捐出 10 元，捐款后页面弹出“一元投保”提示，她随手点击" data-title="水滴筹捐个款却被买 4 份保险，多位消费者遭遇诱导投保、不知情扣费" data-date="11-29 16:53" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 16:53</span>
          <span class="news-item-title">水滴筹捐个款却被买 4 份保险，多位消费者遭遇诱导投保、不知情扣费</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739626.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="全球媒体聚焦 | 外媒关注中国经济持续向好多个积极信号" data-title="外媒关注中国经济持续向好多个积极信号" data-date="11-29 15:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 15:55</span>
          <span class="news-item-title">外媒关注中国经济持续向好多个积极信号</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c933grlrzr26o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="caijing" data-summary="由英国和以色列公司组成的合资企业即将开始勘探石油和天然气，但阿根廷以维护其主权为由试图阻止该项目。" data-title="英阿福克兰群岛争议再起 阿根廷叫停石油钻探遭驳回" data-date="11-29 12:35" data-source="BBC">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 12:35</span>
          <span class="news-item-title">英阿福克兰群岛争议再起 阿根廷叫停石油钻探遭驳回</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/business/black-friday-shopping.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="今年销售额增长了5.8%，线上和线下销售均有增长。万事达卡首席经济学家表示：“消费者确实在购物。”" data-title="Black Friday Shoppers Spend Big on Tech Despite Tight Budgets" data-date="11-29 06:43" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 06:43</span>
          <span class="news-item-title">Black Friday Shoppers Spend Big on Tech Despite Tight Budgets</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739465.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="当地时间28日，英国海上贸易行动办公室称，登上也门近海一艘货船的武装人员已离开该船。货船正驶往下一个停靠港，船员安全。" data-title="英国海上贸易行动办公室：武装人员已离开也门近海被劫持货船" data-date="11-28 23:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 23:58</span>
          <span class="news-item-title">英国海上贸易行动办公室：武装人员已离开也门近海被劫持货船</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/025.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 11 月 28 日消息，据博主 @汽车志 今日分享消息，BMW ALPINA 官方中文名为宝马阿尔宾纳，未来将由宝马集团工厂直接生产。据其透露，宝马阿尔宾纳 2027 年起将能够体验到首款车型，具体上市时间及产品规划近期公布。品牌定位方面，该系列区别于 BMW M 追求赛道极限与操控，ALPINA 更注重高速巡航、长途舒适性与豪华体验。此外，宝马 ALPINA 标志性车身配色、20 辐轮毂、椭圆形双出排气、经典车身装饰线条都将得到传承。IT之家注意到，宝马中国于今年 1 月宣布，BMW ALPINA 将作为宝马集团旗下专属独立品牌全新登场。宝马中国 5 月正式发布 Vision BMW ALPINA（宝马阿尔宾纳设计概念车）外观图，这也是该车的全球首秀。在此之前，宝马于 2022" data-title="消息称宝马 ALPINA 中文名为“阿尔宾纳”，首款车型 2027 年可体验" data-date="11-28 23:17" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 23:17</span>
          <span class="news-item-title">消息称宝马 ALPINA 中文名为“阿尔宾纳”，首款车型 2027 年可体验</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-28/10739435.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网齐齐哈尔11月28日电 (记者 田德雨)11月27日，由黑龙江省委宣传部、省数据局组织的“给力！新引擎”数字经济篇主题采访活动走进齐齐哈尔市。作为老工业基地和绿色食品基地，齐齐哈尔锚定“数字鹤城”建设，坚持场景牵引、应用优先，统筹数字产业化、产业数字化，以数字经济激活振兴新引擎。" data-title="黑龙江齐齐哈尔：老工业基地转型  “数字鹤城”启新程" data-date="11-28 21:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:25</span>
          <span class="news-item-title">黑龙江齐齐哈尔：老工业基地转型  “数字鹤城”启新程</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739433.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网天津11月28日电 第三届新时代海洋文化建设论坛日前在天津举行。论坛以“赋能海洋强国 传承蓝色文明”为主题，聚焦海洋强国建设中的文化命题，围绕海洋文化的传承创新、价值挖掘与传播推广开展研讨交流。" data-title="助力海洋文化产业培育 第三届新时代海洋文化建设论坛举行" data-date="11-28 21:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:20</span>
          <span class="news-item-title">助力海洋文化产业培育 第三届新时代海洋文化建设论坛举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-28/10739412.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新社长沙11月28日电 题：湖南千年宁乡栀子“链”出富民产业" data-title="（走进中国乡村）湖南千年宁乡栀子“链”出富民产业" data-date="11-28 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:01</span>
          <span class="news-item-title">（走进中国乡村）湖南千年宁乡栀子“链”出富民产业</span>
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

<p class="news-updated">🕐 页面生成于 2026-11-29 17:33（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
