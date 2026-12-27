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
      <span class="news-category-count">12 条精选资讯</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/167.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 27 日消息，据央视新闻今日报道，年终岁末，“两新”政策走向受到社会广泛关注。近日，多位专家表示，“两新”政策自 2024 年实施以来，对扩消费、稳投资、惠民生、促转型发挥重要支撑作用，随着当前我国消费发展阶段发生深刻变化，“两新”政策也需要动态优化。据国家信息中心经济预测部副研究员袁剑琴介绍，今年以来，传统家电、家装家居等耐用品受前期需求集中释放和高基数影响，潜在更新需求逐步消化，补贴对新增消费的撬动作用趋于减弱。1—11 月，限额以上单位家具类、家电类零售额分别下降 4.3% 和 3.7%，相关品类消费增长动能不足，普惠式补贴难以持续形成有效增量。据介绍，“两新”政策依托超长期特别国债资金实施，属于阶段性宏观调控工具。政策实施三年来，已累计安排近 5500 亿元超长期" data-title="专家分析明年“两新”政策将有进有退，建议合理确定家电、手机补贴退坡节奏" data-date="12-27 15:30" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:30</span>
          <span class="news-item-title">专家分析明年“两新”政策将有进有退，建议合理确定家电、手机补贴退坡节奏</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/162.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 27 日消息，此前的爆料显示，华为 Pura X View 阔直板手机最新销量已逼近 150 万台，周增量保持着超十万台的态势。据博主 @冯伟文 透露，当初华为内部并不看好该项目，多次评审都被毙，最终还是由余承东（华为常务董事、产品投资委员会主任、终端 BG 董事长）直接拍板推进。博主提到，这款机型一开始备货没那么多，原本首批备货准备卖两三个月的，结果 2 天就清了。参考IT之家此前报道，近日，华为董事、终端 BG CEO 何刚在脱不花主持的《长谈》节目中，披露了华为当年下定决心全面转向原生鸿蒙的经过。他称，余承东在发布会上临时宣布华为未来新机只做鸿蒙、采用单框架路线，事先并未和团队商量。该决定公布后，余承东事后解释了两点考虑：一是不给自己留退路，二是给开发者信心。去年" data-title="消息称华为内部起初不看好 Pura X View，最终还是由余承东直接拍板推进" data-date="12-27 15:17" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:17</span>
          <span class="news-item-title">消息称华为内部起初不看好 Pura X View，最终还是由余承东直接拍板推进</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755561.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="一滴水，关乎千家万户的日常生活，也关乎粮食安全、工业生产和生态底色。我国人多水少，水资源时空分布极不均衡，节水既是长远大计，也是当下之责。近期，一批节水政策标准、行业指南集中发布，我国水资源节约集约利用也交出年度成绩单。2026年，全社会用水效率持续提升，非常规水利用量超260亿立方米，节水产业产值规模超8600亿元。从车间的智能水表到城市的智慧水务，“节约用水”如何从一句倡议变成一本能算清的账？" data-title="我国节水交出年度成绩单，如何盘活每一滴水？" data-date="12-27 14:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:36</span>
          <span class="news-item-title">我国节水交出年度成绩单，如何盘活每一滴水？</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/opinion/the-year-2026-in-10-charts.html" target="_blank" rel="noopener" data-cat="caijing" data-summary="本年度最大的政治和经济趋势。" data-title="The Year 2026, in 10 Charts" data-date="12-27 14:00" data-source="纽约时报">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 14:00</span>
          <span class="news-item-title">The Year 2026, in 10 Charts</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755515.shtml" target="_blank" rel="noopener" data-cat="caijing" data-summary="中新网昆明12月27日电 (刘丽慧)“云南产业发展，短板在科技，动力和希望也在科技。”" data-title="云南省委书记缘何冀望腾冲科学家论坛“永不闭幕”？" data-date="12-27 11:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:59</span>
          <span class="news-item-title">云南省委书记缘何冀望腾冲科学家论坛“永不闭幕”？</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/986.htm" target="_blank" rel="noopener" data-cat="caijing" data-summary="IT之家 12 月 26 日消息，去中心化网络项目 Freenet 于当地时间 12 月 25 日正式发布 1.0 版本。这个最初于 1999 年在爱丁堡大学启动的项目，在经历约 25 年的演进后，终于将一套无需服务器、应用运行在用户电脑上的去中心化网络推到了“正式版”阶段。不过，Freenet 虽然是去中心化网络，但是它并不能让你匿名上网。该项目由创始人伊恩・克拉克（Ian Clarke）于 1999 年发起，旨在打造一套万维网的去中心化替代方案，让开发者无需依赖传统服务器即可创建实时应用。根据 Freenet 创始人伊恩・克拉克发布的官方公告，Freenet 采用 P2P 网络架构，不同于传统网站依赖由企业或个人控制的服务器，该网络由用户节点共同提供服务。每个节点贡献一部分带宽、存储空间" data-title="项目始于 1999 年：去中心化网络 Freenet 1.0 正式发布，用户共同贡献带宽、存储和计算能力" data-date="12-26 22:35" data-source="IT之家">
          <span class="news-cat-tag cat-caijing">💰 财经资讯</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 22:35</span>
          <span class="news-item-title">项目始于 1999 年：去中心化网络 Freenet 1.0 正式发布，用户共同贡献带宽、存储和计算能力</span>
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
  </div>
</div>


<div style="text-align: center; margin: 36px 0 20px;">
  <a href="{{ "/news" | relative_url }}" class="card-link" style="display: inline-flex; align-items: center; gap: 6px; padding: 10px 24px; font-size: 14px;">
    <span>📰 返回综合热点新闻专区</span>
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"></polyline></svg>
  </a>
</div>

---

<p class="news-updated">🕐 页面生成于 2026-12-27 15:54（北京时间）· 行情每 60 秒尝试刷新，失败时保留页面快照 · K 线按数据源交易周期展示，最新一根可能尚未收盘 · 仅供参考</p>
